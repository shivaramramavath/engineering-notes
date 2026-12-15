# Reddit: Trees, Votes, and Caching (Real-World Case Study)

> How Reddit serves deeply nested comment trees, high-throughput voting, and hot-sorted feeds at massive read-heavy scale while surviving viral front-page flash crowds without melting its backing stores.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Project Patterns](../../06-project-patterns/README.md) |
| **Time to Read** | 35–45 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [DOCUMENTED / INFERRED / OUR DESIGN](#18-documented--inferred--our-design)
19. [Sources & Further Reading](#19-sources--further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
1. **Subreddit & Front-Page Feeds:** Render ranked listings (`Hot`, `New`, `Top`, `Rising`) for individual subreddits and aggregated home/all feeds.
2. **Deeply Nested Comment Trees:** Support arbitrary-depth comment threads (10–100+ levels deep) with collapsible subtrees, `"load more comments"` pagination, and multiple sort orders (`Best`/Wilson score, `Top`, `New`, `Controversial`).
3. **High-Throughput Voting:** Upvote/downvote posts and comments with idempotent per-user state (preventing double-voting) and near-real-time score updates.
4. **Content Submission:** Create text/link/media posts and replies with moderation/spam filtering.

### Non-Functional Requirements
- **Read-Heavy Skew:** ~99:1 read-to-write ratio on content; ~20:1 read-to-vote ratio.
- **Latency:** `p95 < 150 ms` for cached feed/comment-tree reads; `p99 < 400 ms`; vote ack `< 50 ms` (async aggregation).
- **Availability:** `99.99%` for read paths (degraded/stale cache preferred over 5xx); `99.9%` for writes.
- **Scale Target (Illustrative):** 100M DAU, 10B reads/day, 500M votes/day, 50M posts/comments/day.

---

## 2. Capacity Estimation (Worked Math)

> All figures below are **OUR DESIGN** illustrative estimates verified in `E:\Learning\SD-scratch\verify_33_39.py`.

### Assumptions
- **DAU:** 100M users/day
- **Reads:** 100 feed/thread views per DAU/day = $10^{10}$ reads/day
- **Content Writes:** 5M posts/day + 45M comments/day = 50M writes/day (avg 1 KB serialized JSON/metadata each)
- **Votes:** 500M votes/day
- **Peak Factor:** 4x average for normal daily peaks; 10x–100x for viral `r/all` or breaking-news threads.

### QPS & Bandwidth
| Metric | Average | 4x Daily Peak | 10x Spike | 100x Viral Spike |
| :--- | ---: | ---: | ---: | ---: |
| **Read QPS** | `115,741` | `462,963` | `1,157,407` | `11,574,074` |
| **Vote Write QPS** | `5,787` | `23,148` | `57,870` | `578,704` |
| **Post/Comment QPS** | `579` | `2,315` | `5,787` | `57,870` |

### Storage & Memory
- **Content Storage:** $50 \times 10^6 \times 1\text{ KB} = 47.68\text{ GB/day} \approx 17.00\text{ TB/year}$ (raw text before 3x replication and secondary indexes).
- **Viral Comment Tree Size:** A normal post has ~50 comments ($\sim 50\text{ KB}$). A viral AMA with 50,000 comments at 1 KB/comment is **`48.83 MB`**—far exceeding Memcached's default `1 MB` slab item limit if stored as a single blob!

---

## 3. API Design

```http
GET /v1/r/{subreddit}/hot?after={fullname}&limit=25
  -> 200 OK { items: [...], after: "t3_abc123" }

GET /v1/comments/{post_id}?sort=best&limit=200&depth=8
  -> 200 OK { post: {...}, tree: [...], more_ids: ["t1_xyz", ...] }

POST /v1/vote
  Headers: Idempotency-Key: <uuid>
  Body: { "thing_id": "t1_xyz", "dir": 1 }  // 1, 0 (unvote), -1
  -> 202 Accepted { "status": "queued" }

POST /v1/comment
  Body: { "parent_id": "t1_xyz", "post_id": "t3_abc", "body": "..." }
  -> 201 Created { "thing_id": "t1_new" }
```

---

## 4. Data Model & Storage Choices

### The "Thing" Model (Documented Pattern)
Reddit's classic **ThingDB** (built atop PostgreSQL) avoids cross-entity relational joins by generalizing posts (`t3_`), comments (`t1_`), users (`t2_`), and subreddits (`t5_`) into two tables per type:
1. **`thing` table:** Fixed global columns (`thing_id`, `ups`, `downs`, `created_utc`, `deleted`, `spam`).
2. **`data` table:** Key-value attribute rows (`thing_id`, `key`, `value`) for flexible metadata.

### Storage Partitioning in Our Design
| Data | Store | Partition Key | Why |
| :--- | :--- | :--- | :--- |
| **Posts & Comments (Source of Truth)** | PostgreSQL (sharded) or Cassandra | `post_id` (co-locates thread!) | Fetching a thread hits 1 shard, not $N$ shards. |
| **Per-User Vote Ledger** | Cassandra / DynamoDB | `(user_id, thing_id)` | High write throughput + idempotent check ("did user already vote?"). |
| **Precomputed Trees & Listings** | Memcached / Redis | `tree:{post_id}:{sort}:page_{k}` | Sub-millisecond reads; absorbs 99% of traffic. |
| **Vote & Ranking Stream** | Apache Kafka | `thing_id` | Decouples `POST /vote` from DB & ranking recalculation. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C["Clients / CDN"] --> GW["API Gateway / Edge"]
    GW -->|"Read Feed / Tree"| RS["Read Service"]
    RS -->|"1. Check L1/L2"| MC["Memcached / Redis Cluster"]
    MC -.->|"Miss (Coalesced)"| DB[("Sharded Postgres / Cassandra")]
    GW -->|"2. POST /vote"| VS["Vote Service"]
    VS -->|"3. Produce"| K["Kafka (thing_id)"]
    K --> VW["Vote & Rank Workers"]
    VW -->|"4. Batch Update"| DB
    VW -->|"5. Invalidate / Refresh"| MC
```
*Legend: Solid lines = synchronous request path; dashed lines = cache-miss fallback; async workers update ThingDB/Cassandra and refresh precomputed Memcached trees.*

---

## 6. Deep Dives (Hardest Parts)

### Deep Dive 1: Precomputed Comment Trees & The 1 MB Slab Problem
Rebuilding a 10,000-node comment tree from adjacency-list rows (`parent_id`) on every read is $O(N \log N)$ CPU and destroys DB latency.
- **Precomputation:** Background workers maintain a **serialized tree cache** per `(post_id, sort_order)` containing the top $K$ comments (e.g., top 500) by rank.
- **Chunking Large Threads:** Because a 50,000-comment AMA is `48.83 MB`, we never store the entire tree in one Memcached key. Instead:
  - Store `tree:{post_id}:best:root` ($\le 250\text{ KB}$, top 200 comments + `"more"` stub IDs).
  - Store `subtree:{comment_id}:best` for collapsed branches, fetched lazily on click.
- **Per-User Vote State:** Never bake `user_has_voted` into the shared cached tree! Fetch the shared tree from Memcached, and overlay the viewer's own votes via a single batched lookup `votes:{user_id}:{post_id}` (or client-side local state).

### Deep Dive 2: Ranking Algorithms (Hot vs. Best)
- **Hot (Posts):** Time-decayed logarithmic score:
  $$\text{Hot}(s, t) = \text{sign}(s) \cdot \log_{10}(\max(|s|, 1)) + \frac{t - t_0}{45000}$$
  Notice that the first 10 votes have the same weight as the next 90, and the next 900—preventing early-vote runaway while letting newer posts overtake stale ones every ~12.5 hours (`45,000s`).
- **Best (Comments):** **Wilson Score Lower Bound** (95% confidence) on $(u, d)$ rather than raw `u - d`. A comment with 10 upvotes and 0 downvotes ranks higher than one with 100 upvotes and 50 downvotes, preventing early-bird bias.

### Deep Dive 3: Vote Aggregation & Hot-Key Contention
If 50,000 users upvote the same viral `r/all` post in 10 seconds, updating a single PostgreSQL row causes severe row-lock contention.
- **Kafka Partitioning + Micro-Batching:** `POST /vote` writes the idempotent `(user_id, thing_id, dir)` to the vote ledger / Kafka partitioned by `thing_id`. Workers **micro-batch** deltas in memory over 1–5 seconds (e.g., `+420 ups, +15 downs`) and issue a single atomic `UPDATE thing SET ups = ups + 420` + rank update.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Stage | Read QPS | Key Architectural Shift |
| :--- | :--- | :--- |
| **1x (Baseline)** | `116K` | Single-region sharded Postgres (ThingDB), Memcached cluster, Kafka vote workers. |
| **10x** | `1.16M` | CDN edge caching (`s-maxage=30, stale-while-revalidate=60`) for logged-out/anonymous traffic (~60% of reads); Mcrouter / consistent-hashed Memcached pools; read replicas. |
| **100x** | `11.6M` | Multi-copy hot-key replication in Memcached + in-process L1 LRU cache on API nodes; request coalescing (`singleflight`); shedding personalized overlays on extreme load. |
| **Multi-Region** | Global | Active-active read regions with local Memcached + CDN; cross-region Kafka replication for votes/comments; regional write forwarding or CRDT-like counter deltas (`ups_region_a + ups_region_b`). |

---

## 8. Bottlenecks & Hot Spots

1. **Single Viral Post (`r/all` #1):** 100x traffic hits one `post_id` -> one Memcached shard NIC saturates (`> 10 Gbps` or `> 1M RPS` per node).
2. **Cache Stampede on Tree Expiry/Invalidation:** When a hot post receives a new top-level comment, naive cache invalidation causes 50,000 concurrent readers to miss Memcached and slam Postgres simultaneously.
3. **Celebrity / Bot Vote Brigading:** Coordinated bursts of 50k votes/sec on one `thing_id` stall a single Kafka consumer partition.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

### 10x & 100x Spike Simulation (`simulation, illustrative`)
- **Scenario:** Breaking news hits `r/worldnews`; read QPS on `t3_breaking` jumps **100x** (`500K RPS` on a single key) while comment writes jump **20x**.
- **Without Protection:** Single Memcached node drops packets -> timeouts -> client retries (**retry storm** multiplies load 3x) -> DB connection pool exhausted -> cascading 503s across unrelated subreddits.
- **With Protection:**
  1. **L1 In-Process Cache + Jittered TTL:** API servers cache keys with `> 1,000 RPS` locally for `2–5s` (`simulation, illustrative`: cuts Memcached hot-shard QPS by **95–98%**).
  2. **Singleflight / Lease-Based Refill:** Only 1 request per API node (or 1 lease holder in Memcached) rebuilds an expired tree; others receive `stale-while-revalidate` data.
  3. **Graceful Degradation Ladder:**
     - *10x:* Extend anonymous CDN TTL (`30s -> 120s`); debounce tree rebuilds to max once per `5s` per post.
     - *100x:* Shed non-essential overlays (online user counts, live typing indicators, personalized awards); serve static/cached `Best` sort only (disable expensive `Controversial`/`New` uncached queries).

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Mitigation & Recovery |
| :--- | :--- | :--- | :--- |
| **Memcached Shard Down** | Cache miss spike on `1/N` keys | `mcrouter` healthcheck / miss rate alert | Consistent hashing + **Mcrouter shadow/warm-up**; `singleflight` protects DB; auto-provision replacement shard. |
| **Kafka Vote Lag > 60s** | Stale scores on front page | Consumer group lag metric | Scale KEDA/HPA vote workers; increase micro-batch window (`1s -> 5s`) to reduce DB write IOPS. |
| **Postgres Primary Failover** | Write outage for `10–30s` | Patroni/Orchestrator heartbeat | Votes queue safely in Kafka; reads served from Memcached + read replicas. |
| **Retry Storm from Mobile Clients** | 3x–5x amplified read QPS | Edge 5xx + client retry headers | Return `429` / `503` with `Retry-After` + jitter; enable adaptive concurrency limits at API gateway. |

---

## 11. Consistency & Correctness Choices

- **Votes & Scores:** **Eventual consistency** (`1–5s` lag is invisible to users; fuzzing scores is even intentional for anti-spam).
- **Per-User Vote Deduplication:** **Strong per-user idempotency** (`(user_id, thing_id)` primary key + `Idempotency-Key`) so a user never sees their own upvote vanish on refresh (**Read-Your-Own-Writes** via short-lived user-local cache).
- **Comment Creation:** **Read-Your-Own-Writes** by merging the user's newly created comment (from `POST /comment` response or a `30s` per-user Redis key) into the cached tree client-side or at the API edge until the next tree rebuild.

---

## 12. Security & Abuse Prevention

- **Vote Manipulation & Brigading:** Async fraud pipeline checks IP velocity, account age, device fingerprint, and graph anomalies; shadow-bans/discards fraudulent votes before they hit `thing.ups`.
- **Rate Limiting:** Token bucket per `user_id` and IP at API Gateway (`POST /comment`: e.g., 5/min for new accounts; `POST /vote`: 60/min).
- **Deep Nesting DoS:** Cap render depth (`depth=10`) and payload size (`10 KB` markdown) to prevent OOM/CPU exhaustion during tree serialization.

---

## 13. Observability & SLOs

- **SLOs:**
  - Feed & Thread Read Availability: `99.99%`
  - Feed/Thread Read Latency: `p95 < 150 ms`, `p99 < 400 ms`
  - Vote-to-Score Freshness: `p95 < 5 s`
- **Golden Signals:** Memcached hit ratio (`> 98%`), `singleflight` coalescing ratio, Kafka consumer lag, DB connection pool saturation, and per-key hotness (top-K heavy-hitters via Count-Min Sketch).

---

## 14. Cost & Efficiency

- **Memory vs. Compute:** Precomputing and caching serialized trees trades cheap RAM (`Memcached`) for expensive CPU/DB IOPS, cutting database fleet size by ~10x–20x.
- **Cold Thread Eviction:** 95% of Reddit threads receive zero reads after 48 hours; LRU eviction in Memcached + cold storage in Postgres/Cassandra keeps RAM footprint bounded to the active 48-hour working set.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Tree Storage** | Adjacency list in DB + precomputed tree in Memcached | Materialized Path / Nested Sets in SQL | Nested Sets make writes/re-parenting $O(N)$ locks; precomputed cache gives fast reads AND fast writes. |
| **Schema** | ThingDB (schemaless EAV in Postgres) + Cassandra | Rigid normalized SQL tables | EAV avoids `ALTER TABLE` locks on 100M+ row tables, at the cost of no DB-enforced foreign keys. |
| **Vote Path** | Async Kafka + micro-batched DB updates | Synchronous `UPDATE` on `POST /vote` | Async absorbs 100x spikes without row locks; trades `1–5s` score staleness. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why not use Materialized Paths or Nested Sets in PostgreSQL for comment trees?</summary>

- **Nested Sets** require rewriting `lft`/`rgt` values for ~half the table on every new comment—catastrophic lock contention on viral threads.
- **Materialized Paths** (`001.004.012`) work well for reads, but sorting by **Wilson Score (`Best`)** dynamically changes as votes arrive, so static path order still requires re-sorting in memory. Storing `parent_id` + `post_id` in DB and precomputing sorted tree blobs in Memcached handles dynamic re-ranking cleanly.

</details>

<details>
<summary>2. How do you show a user their own newly posted comment immediately if the tree is cached for 30 seconds?</summary>

- **Read-Your-Own-Writes:** On `POST /comment`, return the full comment object to the client (optimistic UI insert) AND write the comment ID into a short-TTL (`60s`) per-user Redis list `pending_comments:{user_id}:{post_id}`. When that user refreshes, the API merges those few pending comments into the cached tree before returning.

</details>

<details>
<summary>3. A viral AMA has 50,000 comments (~49 MB). How do you avoid Memcached's 1 MB item limit?</summary>

- Never cache the entire 50,000-comment tree as one key. Cap the root tree at the top ~200–500 comments (`~250 KB`) and replace truncated branches with `"more"` stub objects containing child IDs. Collapsed branches are cached as separate `subtree:{comment_id}` keys and loaded lazily on user expansion.

</details>

<details>
<summary>4. What happens if a single `post_id` receives 500K RPS on one Memcached shard?</summary>

- Consistent hashing routes all 500K RPS to one Memcached node, saturating its NIC/CPU. Fix with **L1 in-process caching** (2–5s TTL on API servers) + **key salting/replication** (`tree:{post_id}:copy_{0..k}` where readers pick a random copy `0..k`), spreading load across `k` Memcached shards.

</details>

<details>
<summary>5. How do you prevent a "upvote -> refresh -> see old count -> upvote again" race?</summary>

- Idempotency is enforced on `(user_id, thing_id)` in the Vote Ledger (e.g., Cassandra `INSERT/UPDATE` with `dir in {-1, 0, 1}`). Even if the user clicks twice, the delta emitted to Kafka is `new_dir - old_dir` (`1 - 1 = 0`), so the counter never double-increments.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Store posts and comments in SQL with `parent_id`, run a recursive CTE on every page load, and put Redis in front. Increment `score = score + 1` in SQL on every vote." (Fails on recursive CTE latency, 1 MB cache limits, cache stampedes, and row-lock contention on viral votes.)
- **Strong Answer:** Separates **source of truth** (sharded by `post_id`), **precomputed chunked trees** in Memcached (with `singleflight` + L1 hot-key protection), **overlaying per-user vote state** separately, **Wilson score** ranking, and **Kafka micro-batched vote aggregation** with graceful degradation under 100x spikes.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

| Category | Details |
| :--- | :--- |
| **DOCUMENTED** | - **ThingDB** (`thing` + `data` tables on PostgreSQL) as Reddit's core schemaless persistence model, **Memcached** for front-line object/listing caching, **Cassandra** for scale-out workloads, and **async queues** (RabbitMQ/Kafka) for vote/ranking decoupling (Reddit Engineering Talks / *Architecture of Reddit*, 2013–2017; [Reddit Engineering Blog](https://www.reddit.com/r/RedditEng/)).<br>- **Wilson Score** confidence interval for `Best` comment sorting (Reddit blog / Randall Munroe & Evan Miller, 2009). |
| **INFERRED** | - Chunking viral AMA comment trees into root + lazy `"more"` subtrees to respect Memcached's 1 MB slab limit.<br>- Micro-batching vote deltas per `thing_id` in Kafka consumers to avoid PostgreSQL row-lock contention during `r/all` spikes. |
| **OUR DESIGN** | - Complete illustrative capacity math (`100M DAU`, `115.7K` avg / `11.57M` 100x read QPS, `48.83 MB` AMA tree), API contracts, L1 + key-salting hot-key protection, and the 10x/100x degradation ladder. |

---

## 19. Sources & Further Reading
- [Reddit Engineering (`r/RedditEng`)](https://www.reddit.com/r/RedditEng/)
- [How Not to Sort by Average Rating (Wilson Score) — Evan Miller (2009)](https://www.evanmiller.org/how-not-to-sort-by-average-rating.html)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: 32 Gmail & Large-Scale Email](./32-gmail-and-large-scale-email.md) | [Module Index](./README.md) | [Next: 34 LinkedIn Feed, Graph & Kafka](./34-linkedin-feed-graph-and-kafka.md)
