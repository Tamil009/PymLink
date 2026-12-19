# PymLink


A horizontally scalable URL shortening service designed for **~40 creates/sec and ~4,000 redirects/sec average (12-20K peak)**, with a 100:1 read-to-write ratio.

> **Status:** replace this line with e.g. "Deployed at https://your-domain.example" or "Runs locally via Docker Compose".

## Table of contents

- [Features](https://claude.ai/new?incognito#features)
- [Capacity estimates](https://claude.ai/new?incognito#capacity-estimates)
- [Architecture](https://claude.ai/new?incognito#architecture)
- [Design decisions](https://claude.ai/new?incognito#design-decisions)
- [API](https://claude.ai/new?incognito#api)
- [Data model](https://claude.ai/new?incognito#data-model)
- [Failure modes and recovery](https://claude.ai/new?incognito#failure-modes-and-recovery)
- [Load test results](https://claude.ai/new?incognito#load-test-results)
- [Running locally](https://claude.ai/new?incognito#running-locally)
- [Future work](https://claude.ai/new?incognito#future-work)

## Features

- Create a short link from a long URL
- Fast redirects with a cache-first read path
- Collision-free key generation across multiple app servers
- Optional link expiry
- Rate limiting on the create endpoint
- Designed to survive a Redis restart without reissuing IDs

## Capacity estimates

Design target: 100M new URLs per month.

|Metric|Calculation|Result|
|---|---|---|
|Creates (avg)|100M / (30 × 86,400 s)|~40 /sec|
|Redirects (avg)|40 × 100 (read:write ratio)|~4,000 /sec|
|Redirects (peak)|3-5× average|~12-20K /sec|
|Storage per month|100M × 500 B (conservative row size)|~50 GB|
|Storage over 5 years|50 GB × 12 × 5|~3 TB|
|Key space|62^7|~3.5 trillion keys|

The 500 B row size is deliberately conservative. A realistic row (key, URL, timestamps, owner, index overhead) is closer to 250-400 B, so actual storage would be ~1.5-2.5 TB.

Takeaway: the workload is **read-heavy**, so caching matters most. Write volume is low, so the hard problem is generating unique keys across multiple servers, not raw write throughput.

## Architecture

The system has three flows: start-up/ID assignment, create, and redirect.

### 1. App start-up and ID block assignment

Each app server requests a block of 1,000 IDs from a Redis counter (`INCRBY`) and hands them out locally from memory. Each allocation is recorded in the database so the counter can be reseeded after data loss.

```mermaid
flowchart LR
    subgraph Apps[App servers]
        S1[APP-S1]
        S2[APP-S2]
        S3[APP-S3]
    end
    R[(Redis-counter<br/>AOF persistence)]
    D[(DB: block_alloc<br/>server_id, start, end)]
    Apps -- "1. INCRBY 1000" --> R
    Apps -- "2. record block" --> D
    D -. "3. reseed counter from MAX(block_end)<br/>after Redis data loss" .-> R
```

### 2. Create short URL (write path)

The app server inserts into the database **before** responding, so a failed insert never leaves the client holding a dead link.

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Load balancer<br/>(rate limiter)
    participant A as App server
    participant DB as Database

    C->>LB: POST /api/shorten {long_url}
    LB->>A: forward
    A->>A: next ID from local block
    A->>A: base62-encode ID to short key
    A->>DB: INSERT (short_key, long_url, ...)
    DB-->>A: committed
    A-->>C: 201 {short_url}
```

### 3. Redirect (read path)

Cache first, then the database on a miss. Unknown keys return 404 and are negatively cached briefly so bad keys do not hammer the database.

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Load balancer
    participant A as App server
    participant RC as Redis-cache
    participant DB as DB replica

    C->>LB: GET /abc1234
    LB->>A: forward
    A->>RC: GET abc1234
    alt cache hit
        RC-->>A: long_url
    else cache miss
        A->>DB: SELECT long_url WHERE short_key = 'abc1234'
        DB-->>A: long_url (or not found)
        A->>RC: SET abc1234 (TTL)
    end
    alt found
        A-->>C: 302 Location: long_url
    else not found
        A-->>C: 404 (negatively cached)
    end
```

## Design decisions

### Key generation: counter + base62 + range allocation

- A single Redis `INCR`/`INCRBY` counter is atomic, so no two IDs are ever issued twice and **no collision checks are needed**.
- The numeric ID is base62-encoded (`a-z A-Z 0-9`). 7 characters give ~3.5 trillion keys.
- **Range allocation:** each app server claims a block of 1,000 IDs at once and serves them from memory. This cuts Redis calls by ~1000×, removes the counter from the hot path, and lets servers keep creating links for a short while if Redis is briefly unavailable.
- At the target of 40 creates/sec on a single server, a block lasts ~25 seconds. At this scale range allocation is more about resilience than throughput; it becomes a real performance win with many servers or higher write rates.
- Gaps from crashed servers or failed inserts are harmless given the size of the key space.

Alternatives considered: hashing the long URL (needs collision handling and retries), pre-generated key service (more moving parts), UUIDs (too long for a short link).

### Two separate Redis roles

||Redis-counter|Redis-cache|
|---|---|---|
|Purpose|Issue unique ID blocks|Cache `short_key -> long_url`|
|Durability|Required (AOF `everysec`)|Not required, can be wiped and refilled|
|Failure impact|Could cause duplicate IDs if reset|Slower reads until warm|

### 302 instead of 301

A 301 is cached permanently by browsers, so repeat clicks skip the server and cannot be counted. A 302 keeps every click visible for analytics, at the cost of more redirect traffic.

### Insert before respond

The create path commits to the database before returning the short URL. This avoids returning a link that does not exist if the insert fails.

### Database unique constraint as a backstop

`short_key` is the primary key. Even if the counter were ever reset incorrectly, the database rejects a duplicate instead of silently overwriting a link.

### IDs are never reclaimed

Unused or retired IDs are deliberately not recycled. Reclaiming isn't needed:

- The key space is 62^7 ≈ 3.5 trillion. At 100M new URLs/month (1.2B/year), that lasts roughly 2,900 years. After 5 years only about 0.17% of it is used.
- The gaps come from crashed servers losing the unused part of a block, and from failed inserts. Even at thousands of wasted IDs per restart, the loss is negligible.
- Reclaiming would add real complexity: tracking which IDs are free, a free-list that must itself be durable and concurrency-safe, and a way to tell "never used" from "used and deleted".

Reusing keys is also risky. Old links shared in emails, documents or QR codes could silently start pointing to a different destination, which is a phishing vector, and analytics for the old and new links would get mixed together. Expiry is therefore handled as a cleanup of rows, not of IDs: a scheduled job deletes or archives expired rows, and the key is retired permanently.

## API

### Create a short URL

```http
POST /api/shorten
Content-Type: application/json

{
  "long_url": "https://example.com/some/very/long/path?with=params",
  "expires_at": "2027-01-01T00:00:00Z"   // optional
}
```

Response:

```http
201 Created
{
  "short_url": "https://short.example/abc1234",
  "short_key": "abc1234"
}
```

### Redirect

```http
GET /abc1234

302 Found
Location: https://example.com/some/very/long/path?with=params
```

Returns `404` for unknown or expired keys.

## Data model

```sql
CREATE TABLE urls (
    short_key   VARCHAR(7)   PRIMARY KEY,
    long_url    TEXT         NOT NULL,
    created_at  TIMESTAMP    NOT NULL DEFAULT now(),
    expires_at  TIMESTAMP    NULL,
    user_id     BIGINT       NULL
);

CREATE TABLE block_alloc (
    id           BIGSERIAL   PRIMARY KEY,
    server_id    VARCHAR(64) NOT NULL,
    block_start  BIGINT      NOT NULL,
    block_end    BIGINT      NOT NULL,
    allocated_at TIMESTAMP   NOT NULL DEFAULT now()
);
```

Adjust types and syntax to match your database.

## Failure modes and recovery

|Failure|Impact|Mitigation|
|---|---|---|
|Redis-counter restarts|Counter could roll back and reissue IDs|AOF persistence; reseed from `MAX(block_end)` in `block_alloc`; unique constraint on `short_key`|
|Redis-counter unavailable|Cannot claim new blocks|Servers continue until their current block is exhausted (~25 s at 40 creates/sec)|
|App server crashes|Unused IDs in its block are lost|Acceptable; key space is ~3.5 trillion|
|Insert fails after ID issued|ID is skipped|Acceptable; no rollback needed|
|Redis-cache down or cold|Higher DB read load, higher latency|Reads fall back to the DB replica; cache refills with TTL|
|Request for unknown key|Wasted DB reads|Negative caching of 404s for a short TTL|

## Load test results

> Fill this section in with your own measurements. Real numbers are the most valuable part of this README.

- Tool: k6 / Locust
- Environment: _e.g. 1 app instance (2 vCPU, 4 GB), Postgres, Redis_
- Workload: _e.g. 100:1 read:write, Zipf-distributed key popularity_

|Scenario|Throughput|p50|p99|Cache hit rate|
|---|---|---|---|---|
|Redirects (warm cache)|_X req/s_|_X ms_|_X ms_|_X %_|
|Redirects (cold cache)|_X req/s_|_X ms_|_X ms_|_X %_|
|Creates|_X req/s_|_X ms_|_X ms_|n/a|

## Running locally

> Replace with your actual commands.

```bash
git clone https://github.com/<you>/<repo>.git
cd <repo>
docker compose up --build
```

Then:

```bash
curl -X POST http://localhost:8080/api/shorten \
  -H "Content-Type: application/json" \
  -d '{"long_url": "https://example.com"}'
```

## Future work

- Key obfuscation: apply a reversible permutation to the counter value so keys are not sequential and guessable
- Click analytics via async event pipeline (queue + batch writes)
- DB read replicas and sharding by `short_key` hash
- Link expiry cleanup job and per-user link management
- CDN or edge caching for the hottest links
- Custom aliases with collision handling
