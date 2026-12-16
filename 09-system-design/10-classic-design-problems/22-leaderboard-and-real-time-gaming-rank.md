# Leaderboard & Real-Time Gaming Rank (Classic System Design Problem)

> Sub-10ms rank lookup (`O(log N)`) and real-time score ingestion (`1M writes/sec`) across 50M players using Redis Sorted Sets, score-bucketed sharding, and tie-breaking composite scores.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [Caching](../03-caching/README.md), [Data Storage](../02-data-storage/README.md), [Scalability & Patterns](../06-scalability-and-patterns/README.md) |
| **Time to Read** | 25–30 minutes |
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
18. [Further Reading](#18-further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
1. **Score Ingestion:** Update a player's score (increment `ZINCRBY` or set high-score `ZADD GT`) in real time after matches/events.
2. **Top-K Query:** Fetch the top 100 players globally or per tournament/region.
3. **Player Rank & Relative Neighbors:** Fetch a specific player's exact rank (e.g., `#4,120`) and the `±5` players directly above/below them.
4. **Friends Leaderboard:** Rank among a player's `~200` friends.
5. **Seasons / Resets:** Support weekly/monthly resets and historical archive snapshots.

### Non-Functional Requirements
- **Latency:** Top-K and player rank `< 20 ms` p99; score ingestion `< 50 ms` p99.
- **Availability:** `99.99%` for reads; writes durable via event log.
- **Scale:** 50M DAU, 10M concurrent players, 100K active tournaments.

### Clarifying Questions to Ask
- How are ties broken? *(Earlier timestamp wins, or lexicographical `user_id`.)*
- Does a 50M-player global leaderboard need exact rank down to rank `#42,193,001`, or is exact top-10K + bucketed percentile/approximate rank sufficient beyond top-100K? *(Exact for top-100K; approximate/bucketed or sharded exact if required.)*

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (Illustrative):**
- `50M` DAU, `10M` concurrent players, `100K` active tournaments.
- Each concurrent player sends `1` score update every `10 s`.
- Rank/Top-K reads = `500,000 QPS`.
- Redis Sorted Set (`ZSET`) entry overhead (member + double score + skiplist + dict) ≈ `128 B`.

| Metric | Formula | Result |
| :--- | :--- | :--- |
| **Score Writes / Sec (1x)** | `10,000,000 / 10 s` | `1,000,000 writes/sec` |
| **Score Writes (10x / 100x)** | `1M * 10` / `1M * 100` | `10M/s` / `100M/s` |
| **Rank Reads / Sec (1x)** | Given | `500,000 reads/sec` |
| **50M-Player Global ZSET RAM** | `50,000,000 * 128 B` | `6.40 GB` (fits on a single Redis node in RAM!) |

---

## 3. API Design

```http
POST /v1/leaderboards/{board_id}/scores
{ "user_id": "u_8812", "delta": 250, "match_id": "m_991" }
-> 202 Accepted { "new_score": 14500, "approx_rank": 4120 }

GET /v1/leaderboards/{board_id}/top?limit=100
-> 200 OK { "entries": [{"rank": 1, "user_id": "u_1", "score": 99800}, ...] }

GET /v1/leaderboards/{board_id}/users/{user_id}/rank?neighbors=5
-> 200 OK { "rank": 4120, "score": 14500, "neighbors": [...] }
```

---

## 4. Data Model & Storage Choices

| Data | Store | Key / Structure | Why |
| :--- | :--- | :--- | :--- |
| **Live Rankings** | Redis 8 / Valkey Cluster | `lb:{board_id}` (`ZSET`: `user_id` -> `composite_score`) | `O(log N)` `ZADD`, `ZREVRANK`, `ZREVRANGE` in `< 1 ms`. |
| **Durable Score Log** | Kafka -> ScyllaDB / Postgres | `(board_id, user_id, match_id PK, score)` | Rebuilds Redis from scratch in minutes if a Redis shard loses RAM. |
| **User Profiles (Names/Avatars)** | Redis Hash / CDN | `user:{user_id}` | Hydrated separately via `MGET` for Top-100 display (never bloat ZSET keys with JSON). |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Game["Game Servers / Clients"] --> GW["API Gateway"]
    GW --> ScoreSvc["Score Ingestion Service"]
    GW --> ReadSvc["Leaderboard Read Service"]
    ScoreSvc --> Kafka["Kafka (match_id dedup)"]
    Kafka --> RedisWrite["Redis ZSET Writer"]
    Kafka --> DurableDB[("ScyllaDB Score Truth")]
    RedisWrite --> RedisPrim[("Redis ZSET Primary")]
    RedisPrim -->|Async Repl| RedisRep[("Redis Read Replicas")]
    ReadSvc --> TopCache["In-Memory Top-100 Cache (1s)"]
    ReadSvc --> RedisRep
```
*Legend: Score updates flow through Kafka for durability and idempotency before updating Redis ZSETs; reads hit a 1-second Top-100 cache or Redis Read Replicas.*

1. **Write Flow:** Game Server posts score -> Score Service publishes to Kafka (keyed by `board_id`) -> Consumer deduplicates `match_id`, updates ScyllaDB, and issues pipelined `ZINCRBY` / `ZADD` to Redis Primary (`6.4 GB` fits in 1 shard per board, or sharded for 1M+ writes/s).
2. **Read Flow:** Top-100 requests hit an in-process `1-second` local cache (`500K QPS -> 1 QPS` to Redis!). Personal `ZREVRANK` + `±5` neighbors hit Redis Read Replicas.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Sharding a Single 50M-Player Leaderboard Beyond 1 Redis Core
A single Redis primary handles `~100K–150K` ops/sec on one thread. At `1,000,000 writes/sec` on *one* global leaderboard, a single Redis primary saturates!
- **Option A — Hash-Sharded ZSET (Scatter-Gather for Top-K):** Split the 50M players across `S = 16` Redis shards (`hash(user_id) % 16`). Writes scale 16x (`~1.6M writes/sec`).
  - *Top-100:* Query top-100 from all 16 shards in parallel and merge-sort top-100 (`16 * 100 = 1,600` items, `< 2 ms`), cached for `1 s`.
  - *Exact Rank:* Scatter `ZCOUNT shard_i (user_score, +inf)` across 16 shards (`< 3 ms`) and sum!
- **Option B — Score-Range Buckets + Histogram (Ultra-Scale `10M+ writes/s`):** Maintain a compact score histogram (`[0..999]: 12M players`, `[1000..1999]: 8M players`, etc.) updated via `HINCRBY`, and only keep exact ZSETs for the top-100K tier. Gives instant approximate rank (`±0.1%`) at `100M writes/sec`.

### 6.2 Deterministic Tie-Breaking in IEEE 754 `double`
Redis ZSET scores are 64-bit `double`s (53 bits of exact integer precision).
- **Composite Score Encoding:** Pack `(score << 20) | (MAX_TS - elapsed_seconds)` into the 53-bit mantissa (e.g., 33 bits for score up to `8.5B`, 20 bits for inverted timestamp). Higher score wins; ties automatically break in favor of whoever reached that score *earlier*—no custom comparator needed!

### 6.3 Friends Leaderboard Without Giant ZSETs
A user has `~200` friends. Maintaining a separate ZSET per user (`50M * 200 = 10B` entries = `1.28 TB` RAM!) is wasteful.
- **Read-Time `ZMSCORE`:** Store the user's friend list (`200` IDs) in Graph/Cache, call `ZMSCORE lb:global friend_1 ... friend_200` (`O(200)` pipelined), and sort the 200 scores in memory in `< 0.5 ms`. Zero extra ZSET memory!

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Score Writes/s | Rank Reads/s | Architecture Evolution |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | `1M/s` | `500K/s` | 16-shard Redis Cluster (by `hash(user_id)` for global board, by `board_id` for 100K smaller tournaments), Top-100 1s cache. |
| **10x** | `10M/s` | `5M/s` | Batch/coalesce score increments in Flink/Kafka Streams (`1-second` micro-batches per `user_id`) before writing to Redis; add Read Replicas. |
| **100x** | `100M/s` | `50M/s` | Score-range bucket histograms for >99% of casual players + exact ZSET only for Top-100K; CDN/Edge caching for Top-1000. |
| **Multi-Region** | Regional Ingestion | Geo-Local Reads | **Regional Leaderboards + Global Rollup:** Run regional Redis clusters (`NA`, `EU`, `APAC`) for sub-10ms local rank; replicate Top-10K from each region to a Global Top-10K board via Kafka MirrorMaker. |

---

## 8. Bottlenecks & Hot Spots
1. **Top-100 Read Thundering Herd:** 500K QPS reading `ZREVRANGE 0 99` on the same key. **Mitigation:** `1-second` in-memory cache on Read Service + CDN edge cache (`s-maxage=1`).
2. **Global Season Reset (`T=00:00:00`):** Deleting or renaming a 50M-entry ZSET (`DEL`) blocks Redis's single thread for seconds! **Mitigation:** Never `DEL`—use `UNLINK` (async background free) and simply switch writes to a new versioned key `lb:global:season_43`.
3. **100K Small Tournaments:** One hot tournament (Esports Finals) gets 90% of traffic. **Mitigation:** Consistent-hash `board_id` across Redis nodes, and auto-promote any `board_id` exceeding `50K writes/s` to 16-shard mode.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **End-of-Season / Live Tournament Finale (`10x` Writes + `50x` Rank Checks):**
  - **Write Coalescing:** Kafka consumers batch multiple score updates for the same `(board_id, user_id)` within a `500 ms` window into a single `ZINCRBY` pipeline call, cutting Redis CPU by `5x–10x`.
  - **Degradation Ladder:**
    1. Increase Top-100 cache TTL from `1 s` to `5 s`.
    2. Disable `±5` neighbor hydration (avatars/names) and return `user_id + rank + score` only.
    3. For players outside Top-100K, return cached percentile/bucket rank ("Top 5%") instead of running 16-shard `ZCOUNT` scatter-gather.
- **Client Polling Storm:**
  - Enforce server-driven `Cache-Control` / jittered polling (`10–30 s`) or push rank updates only at match end rather than continuous 1s polling.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Redis Primary Shard Lost (No AOF)** | 1/16 of players' live rank | Sentinel / Cluster fail | Promote replica (`< 5 s`); if total cluster loss, replay last snapshot + Kafka offset (`last 15 min`) from ScyllaDB in `< 3 min`. |
| **Kafka Consumer Lag Spike** | Delayed rank updates | `consumer_lag > 10s` | Autoscale consumers via KEDA; enable `500 ms` per-user score coalescing. |
| **Redis Memory Full (`OOM`)** | Writes rejected | `used_memory > 85%` | Archive expired seasonal boards (`UNLINK`), evict inactive casual players (`score == 0`) to cold DB. |

---

## 11. Consistency & Correctness Choices
- **Eventual Consistency (`< 1–2 s`):** Acceptable for live leaderboards; players don't notice if a global rank updates 1 second after a match ends.
- **Idempotent Score Ingestion:** Deduplicate by `match_id` (or `event_id`) in a short-TTL Redis/Scylla table so Kafka retries never double-award points.

---

## 12. Security & Abuse Prevention
- **Server-Authoritative Scoring:** Never accept raw `score` from the game client; only signed match-result events from authoritative Game Servers (or server-verified anti-cheat replays) can increment scores.
- **Cheater Removal:** Keep an async anti-cheat pipeline; when a cheater is banned, execute `ZREM` across active boards and recompute Top-100 cache.

---

## 13. Observability & SLOs
- **SLOs:** Read availability `99.99%`, Rank lookup p99 `< 20 ms`, Score-to-rank propagation lag p95 `< 2 s`.
- **Key Metrics:** `redis_zset_ops_per_sec`, `kafka_score_ingest_lag_seconds`, `top_k_cache_hit_ratio`, `redis_memory_fragmentation_ratio`.

---

## 14. Cost & Efficiency
- **User IDs Only in ZSET:** Store compact 8-byte integer `user_id`s in Redis ZSETs (`6.4 GB` for 50M) instead of JSON strings (`> 25 GB`).
- **`UNLINK` + Cold Archival:** Export end-of-season Top-10K + player final ranks to S3/Postgres and `UNLINK` old ZSETs to reclaim 100% of Redis RAM.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why We Chose It |
| :--- | :--- | :--- |
| **Redis ZSET (16-Sharded for Global)** | PostgreSQL `ORDER BY score DESC` + `ROW_NUMBER()` | SQL `OFFSET`/rank scan on 50M rows at 500K QPS is `O(N)` and melts DB; Redis ZSET `ZREVRANK` is `O(log N)` in RAM. |
| **Read-Time `ZMSCORE` for Friends** | Per-user Friends ZSET | Saves `> 1 TB` of RAM while keeping friends rank `< 1 ms`. |
| **Composite 53-bit Tie-Breaker** | Secondary SQL tie-break query | Resolves ties natively inside Redis ZSET with zero extra round-trips. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you handle a player who hasn't played in 6 months—should they stay in the 50M-player Redis ZSET?</summary>
Only keep active seasonal players in Redis. For all-time boards, evict players below a minimum activity/score threshold to ScyllaDB, or use score-bucket histograms for the long tail so Redis RAM stays bounded.
</details>

<details>
<summary>2. What if a game has 500M players and 16 shards of `ZCOUNT` scatter-gather is too slow?</summary>
Use a **2-tier hybrid**: exact 16-sharded ZSET for the Top-100K players, and a **Score-Bucket Histogram** (e.g., 1,000 score buckets) for everyone else. Counting how many players are in higher buckets takes `O(1)` (`1000` integers summed in `< 0.1 ms`), giving accurate rank without touching 500M ZSET nodes.
</details>

<details>
<summary>3. How do you ensure a season ends at *exact* `00:00:00 UTC` without late-arriving matches counting toward the old season?</summary>
Tag every score event with `match_ended_at` and `season_id` at the Game Server. Consumers route events to `lb:{season_id}` based on the event's `season_id`, and freeze payouts 60 seconds after `00:00:00 UTC` once Kafka watermarks pass midnight.
</details>

<details>
<summary>4. How do you prevent a Redis `ZRANGE` / `ZREVRANGE` hot-key from saturating network bandwidth on a single replica?</summary>
Cache Top-100 in the stateless Read Service tier (100s of pods) for `1–2 seconds`, and/or at the CDN Edge. That reduces Redis Top-100 reads from `500K QPS` to `~100 QPS`.
</details>

<details>
<summary>5. What if two players have the exact same score AND finished at the exact same millisecond?</summary>
Append a deterministic tie-breaker (e.g., lower `user_id` or hash) if strict total ordering is required, or accept identical display rank (`T-42`) by tracking tie-counts at display time.
</details>

---

## 17. Strong vs Weak Interview Answer
- **Weak:** "Store scores in MySQL with an index on `score` and run `SELECT COUNT(*) WHERE score > my_score`." (Full index scan on 50M rows at 500K QPS collapses immediately.)
- **Strong:** Uses **Redis Sorted Sets (`O(log N)`)** with **53-bit composite tie-breaking**, **16-shard scatter-gather** (or bucket histograms) when writes exceed 1 core, **1-second Top-K caching**, **read-time `ZMSCORE`** for friends, and **Kafka + ScyllaDB** for durability and `match_id` idempotency.

---

## 18. Further Reading
- [Redis Documentation: Sorted Sets (`ZSET`)](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
- [ByteByteGo: Real-Time Gaming Leaderboard Design](https://bytebytego.com/)

---

**Navigation:** [Prev: Collaborative Document Editor](./21-collaborative-document-editor.md) | [Module Index](./README.md) | [Next: Top-K Heavy Hitters & Trending Topics](./23-top-k-heavy-hitters-trending-topics.md)
