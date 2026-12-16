# News Feed & Timeline (Classic System Design Problem)

> Design a social news feed serving `300M DAU` (`86.8K read QPS` peak, `347K fan-out writes/sec` peak) using hybrid push/pull fan-out, Redis timeline caches, cursor-based pagination, and hot-key protection for celebrity traffic spikes.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [Caching & Hot Keys](../06-scalability-and-patterns/README.md), [Kafka & Fan-Out](../03-messaging-and-streaming/README.md), [Unique ID Generator (Snowflake)](./02-unique-id-generator-snowflake-uuidv7.md) |
| **Time to Read** | 30–35 minutes |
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
1. **Publish Post:** Users create text, image, or video posts (`post_id`, `author_id`, `content`, `media_urls`, `created_at`).
2. **Home Timeline (News Feed):** Users view a reverse-chronological or ML-ranked feed of posts from accounts they follow, with infinite-scroll pagination.
3. **User Profile Timeline:** View all posts authored by a specific user.
4. **Social Graph:** Follow / unfollow users (asymmetric follow model like X/Instagram; or symmetric friendships).

### Non-Functional Requirements
- **Low Read Latency:** `p99 <= 200 ms` for fetching a 20-post feed page.
- **Freshness (Fan-out SLA):** New posts from normal users appear in followers' feeds within `<= 5 seconds`.
- **High Availability (AP):** A stale feed is strongly preferred over an error page.
- **Scale:** `300M DAU`, `50:1` read:write ratio, supporting celebrities with `50M+` followers.

### Key Clarifying Questions to Ask
- *Chronological or ML-ranked feed?* Start with chronological (Snowflake ID ordering) and layer in ML candidate ranking for top-K posts.
- *Do we support edits/deletes?* Yes—store only `(post_id, author_id, score)` in timelines and hydrate full post bodies from a Post Cache/DB so edits/deletes reflect immediately.

---

## 2. Capacity Estimation (Worked Math)

Assumptions: `300M DAU`, avg user reads feed `5x/day` (`1.5B reads/day`), `10%` of DAU post `1x/day` (`30M posts/day`), avg `200` followers per normal user, `5x` peak factor, `200` cached post IDs (`8 B` Snowflake ID each) per DAU in Redis, `2 KB` post metadata (`20 KB` per 20-post hydrated feed response).

| Metric | Formula | Value |
| :--- | :--- | :--- |
| **Feed Read QPS (Avg / Peak 5x)** | `1.5B / 86,400` (`* 5`) | **`17,361 QPS`** / **`86,806 QPS`** |
| **Post Write QPS (Avg / Peak 5x)** | `30M / 86,400` (`* 5`) | **`347 QPS`** / **`1,736 QPS`** |
| **Fan-Out Write QPS (Avg / Peak 5x)** | `(30M * 200) / 86,400` (`* 5`) | **`69,444/s`** / **`347,222/s`** |
| **10x / 100x Read Spike QPS** | `86,806 * 10` / `* 100` | **`868K QPS`** / **`8.68M QPS`** |
| **Timeline Cache RAM (Redis)** | `300M DAU * 200 IDs * 8 B` | **`480 GB`** (provision `~600 GB` across shards) |
| **Post Storage (Text/Meta)** | `30M * 2 KB` | **`60 GB/day`** (`21.9 TB/year`; media in S3+CDN) |
| **Peak Egress Bandwidth** | `86,806 * 20 KB * 8 bits` | **`14.22 Gbps`** |

---

## 3. API Design

| Endpoint | Method | Purpose |
| :--- | :--- | :--- |
| `/v1/posts` | `POST` | Create post (`content`, `media_ids`, `visibility`, `idempotency_key`) -> returns `post_id` |
| `/v1/feed/home?cursor={ts_id}&limit=20` | `GET` | Cursor-paginated home timeline -> returns hydrated posts + `next_cursor` |
| `/v1/users/{id}/posts?cursor={ts_id}` | `GET` | User profile timeline |
| `/v1/users/{id}/follow` | `POST`/`DELETE` | Follow or unfollow target user |

---

## 4. Data Model & Storage Choices

- **Posts Table (ScyllaDB / Sharded Postgres by `post_id`):**
  - `posts(post_id PK, author_id, text, media_urls, created_at, is_deleted)`
  - Cached in Redis/Memcached (`post:{post_id}`) with high hit rate (`> 98%`).
- **Social Graph (Graph DB / Sharded MySQL or Redis Sets):**
  - `followers(followee_id PK, follower_id CK, created_at)` and `following(follower_id PK, followee_id CK)`.
  - Maintain `follower_count` and `is_celebrity` flag (`follower_count >= 10,000`).
- **Home Timeline Cache (Redis 8 Sorted Sets / Lists):**
  - `timeline:{user_id}` -> ZSET of `(post_id, score=timestamp)` capped at latest `800` posts (`ZREMRANGEBYRANK` to bound RAM).
  - Inactive users (`> 7 days` offline) are evicted via LRU/TTL and rebuilt on demand on next login.

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    U["Client"] --> GW["API Gateway / LB"]
    GW -->|"POST /posts"| PS["Post Service"]
    PS --> PDB[("Post DB + Cache")]
    PS --> K["Kafka: post-created"]
    K --> FW["Fan-Out Workers"]
    FW -->|"Normal (<10K)"| Graph["Social Graph DB"]
    FW -->|"ZADD post_id"| TC[("Redis Timeline Cache")]
    GW -->|"GET /feed/home"| FS["Feed Reader Service"]
    FS -->|"1. Read ZSET"| TC
    FS -->|"2. Pull Celebs"| Celeb[("Celeb Outbox Cache")]
    FS -->|"3. Hydrate + Rank"| PDB
```

**Legend:** On write, Post Service persists the post and emits to Kafka. Fan-Out Workers push `post_id` into followers' Redis timelines for normal users, while celebrity posts (`>= 10K` followers) are written only to the celebrity's Outbox Cache. On read, Feed Reader merges the user's pre-computed timeline with followed celebrities' outboxes, ranks/dedups, and hydrates post objects from Post Cache.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Hybrid Fan-Out (Push vs. Pull)
- **Fan-out on Write (Push):** When a normal user (`< 10K` followers) posts, workers look up followers and `ZADD` the `post_id` to each follower's Redis `timeline:{user_id}`. Reads are `O(1)` (`ZREVRANGE`).
  - *Why it fails for celebrities:* A celebrity with `50M` followers posting once triggers `50M` Redis writes—saturating Kafka and Redis for minutes (the "Justin Bieber / Taylor Swift problem").
- **Fan-out on Read (Pull):** For celebrities (`>= 10K` followers), skip follower fan-out. Append `post_id` only to the celebrity's `outbox:{celeb_id}` (and User Profile DB). At read time, Feed Reader fetches the user's followed celebrities (usually `< 50`), pulls their latest posts from `outbox:{celeb_id}`, and merges them in memory with the user's pre-computed Redis timeline.

### 6.2 Cursor-Based Pagination (Why `OFFSET` Fails)
Using `LIMIT 20 OFFSET 20` causes duplicate or skipped posts whenever new posts arrive while the user is scrolling.
- **Solution:** Use **Snowflake IDs** (64-bit time-sortable IDs) as the cursor (`cursor=last_seen_post_id`). Query `ZREVRANGEBYSCORE timeline:{user_id} (cursor -inf LIMIT 0 20`. Because Snowflake IDs embed millisecond timestamps + sequence, pagination is deterministic and immune to new inserts.

### 6.3 ML Ranking Integration
Chronological feeds don't maximize engagement.
- **Two-Stage Retrieval + Ranking:**
  1. **Candidate Generation:** Fetch top `200` recent `post_id`s from Redis timeline + followed celebrity outboxes.
  2. **Lightweight Scorer:** Hydrate metadata + user/author affinity features from Feature Store, score in `< 30 ms` (e.g., logistic regression / small GBDT), and return top `20` to the client.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x (`86.8K read QPS`):** 12-node Redis Cluster (`600 GB` RAM) for timelines, 16-partition Kafka, stateless Feed Reader pods.
- **10x (`868K read QPS`):** Add **read replicas** to Redis timeline shards; introduce **local L1 in-memory cache** (`2s` TTL) on Feed Reader pods for celebrity outboxes and viral posts; pipeline `MGET` hydration calls.
- **100x (`8.68M read QPS`):** **Edge/CDN caching** for unauthenticated or trending feeds; **active-inactive user tiering** (only push to followers active in the last 24h; lazy-pull for returning users); drop ML re-ranking under extreme load and serve raw chronological Redis timelines.
- **Multi-Region:** Geo-routed reads to nearest region. Posts are written to home region and asynchronously replicated via cross-region Kafka MirrorMaker/CDC to all regions; each region runs its own local Fan-Out Workers against local Redis timeline caches.

---

## 8. Bottlenecks & Hot Spots

1. **Celebrity Post Hydration Hot Key:** When a celebrity posts, `10M` users simultaneously call `GET post:{celeb_post_id}`, melting a single Redis shard. *Mitigation:* **Local in-process L1 cache** (`5s–30s` TTL) on Feed Reader servers + **key replication** (`post:{id}#0..N`) across `N` Redis shards.
2. **Thundering Herd on Cold Cache Rebuild:** If a Redis timeline shard restarts, thousands of concurrent reads trigger simultaneous DB fan-out pulls. *Mitigation:* **Singleflight** request coalescing per `user_id` + staggered TTLs.
3. **Follow/Unfollow Churn:** Unfollowing a user shouldn't require scanning `timeline:{user_id}` to delete old posts; filter muted/unfollowed `author_id`s at read time.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

| Scenario | Impact at 10x / 100x | Mitigation & Graceful Degradation |
| :--- | :--- | :--- |
| **Breaking News / Viral Celebrity Post** | `10x–100x` read spike on `outbox:{celeb_id}` and `post:{id}` | L1 in-memory cache on Feed Readers absorbs `99%` of reads; key-salting across Redis replicas |
| **Live Event (World Cup / Elections)** | Simultaneous `50x` write + read surge | **Adaptive celebrity threshold:** dynamically lower push threshold from `10K` to `1K` followers during spikes to shed fan-out write load |
| **ML Ranking Service Overload** | Ranking latency spikes from `20 ms` to `2 s`, cascading to Feed Reader | **Circuit breaker** on ML Ranker: fall back to **pure chronological order** (`< 10 ms`) |
| **Inactive User Returning After Months** | Empty Redis timeline triggers expensive DB pull | Cap backfill window to last `7 days` and `100` posts; return partial feed immediately and warm asynchronously |

---

## 10. Failure Scenarios Table

| Failure Mode | Detection | Blast Radius | Automated Recovery |
| :--- | :--- | :--- | :--- |
| **Redis Timeline Shard Loss** | Heartbeat timeout | `1/N` of users have empty cache | Failover to Redis replica; lazy-rebuild on read from Post DB + Social Graph |
| **Fan-Out Worker Lag Spike** | Kafka consumer lag > 30s | Delayed feed updates (`> 5s`) | **KEDA** scales Fan-Out Workers; lower celebrity push threshold |
| **Post Cache Miss Storm** | Cache hit ratio < 80% | High read load on Post DB | Singleflight coalescing + read replicas + rate-limit backfill |
| **ML Ranker Timeout** | `p99 > 50 ms` | Feed read latency breaches SLO | Bypass ranker via circuit breaker; serve chronological timeline |

---

## 11. Consistency & Correctness Choices

- **Eventual Consistency:** A post may appear in Follower A's feed at `t+1s` and Follower B's feed at `t+4s`. **Read-your-own-writes** is guaranteed by synchronously inserting the author's new `post_id` into their own `timeline:{author_id}` (or querying their profile outbox) before returning `201 Created`.
- **Deletes:** Soft-delete in Post DB (`is_deleted = true`) and delete `post:{id}` from Post Cache; Feed Reader skips missing/deleted posts during hydration.

---

## 12. Security & Abuse Prevention

- **Visibility & Privacy Checks:** Private accounts must never be cached in public CDN/L1 caches without `viewer_id` authorization checks; Feed Reader verifies `is_following` or `visibility == PUBLIC` before returning private posts.
- **Spam & Bot Posting:** Rate-limit `POST /v1/posts` per `user_id` and IP; run async trust-and-safety classifiers on `post-created` Kafka events to shadow-ban/quarantine spam before fan-out.

---

## 13. Observability & SLOs

- **SLOs:** `GET /v1/feed/home` `p99 <= 200 ms`, `99.95%` availability; fan-out freshness `p95 <= 5s`.
- **Key Metrics:** Fan-out Kafka lag, Redis timeline hit ratio, celebrity outbox L1 hit ratio, hydration batch size, ML ranker fallback rate.

---

## 14. Cost & Efficiency

- **RAM is the #1 cost driver:** Caching `800` posts for `1B` total users would cost `6.4 TB` of Redis RAM. Storing timelines **only for active DAU (`300M`)** and capping at `200` IDs (`480 GB`) cuts RAM cost by `> 90%`.
- **Store IDs, not full JSON, in timelines:** Saves `100x` RAM (`8 B` Snowflake ID vs `1 KB` post JSON) and avoids stale edits.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why We Chose This |
| :--- | :--- | :--- |
| **Hybrid Push + Pull** | Pure Push or Pure Pull | Pure Push breaks on 50M-follower celebrities; Pure Pull is too slow (`O(following)`) on reads |
| **Store `post_id` in Redis ZSET** | Store full post JSON in timeline | `100x` less RAM and automatic consistency on post edits/deletes |
| **Snowflake cursor pagination** | SQL `OFFSET` pagination | Prevents duplicate/skipped items when new posts arrive mid-scroll |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What if a user follows 5,000 celebrities—doesn't Fan-out-on-Read become slow?</summary>

Yes! Pulling `5,000` celebrity outboxes on every read is too slow. Mitigation: cap or tier celebrity pulls—either maintain a **per-user "active celeb" list** (only pull from the top 50 celebrities the user actually engages with, or those who posted in the last 24h using a global `active_celebs_24h` Bloom filter/bitmap), or use a dedicated **async pull-aggregator** that refreshes the user's merged cache every few minutes.
</details>

<details>
<summary>2. What happens when a user with 9,999 followers crosses 10,000 (or vice versa)?</summary>

Transitioning from normal to celebrity is smooth: future posts go to `outbox:{id}` instead of fan-out, and readers immediately start pulling `outbox:{id}` because `is_celebrity` is true in the Social Graph. Old posts are already in followers' timelines and age out naturally.
</details>

<details>
<summary>3. How do you handle "Seen" state so users don't see the same 20 posts every time they refresh?</summary>

Maintain a compact **Bloom filter** or **Redis Bitmap / recent-seen ID set** (`seen:{user_id}`, TTL 7 days) of `post_id`s already served to the user. During Feed Reader ranking/filtering, filter out seen IDs (or demote them below unseen posts).
</details>

<details>
<summary>4. How do you support "Reposts / Retweets" without duplicating post storage?</summary>

Store a lightweight pointer: `timeline:{user_id}` holds `(post_id, actor_id, is_repost, score)`. Hydration fetches `post:{post_id}` once and renders `"Alice reposted"` using `actor_id`.
</details>

<details>
<summary>5. How do you backfill a user's timeline when they follow a new account?</summary>

Option A (lazy): On `POST /follow`, merge the followee's latest 20 posts from their User Profile DB into `timeline:{follower_id}` asynchronously via a background worker. Option B: Do nothing and only show new posts going forward (cheaper, common in high-scale feeds).
</details>

<details>
<summary>6. How do you avoid hot partitions in Kafka when a celebrity posts?</summary>

A celebrity post is a **single** message on `post-created` (`key=post_id`), which is evenly distributed. The fan-out explosion happens *inside* the Fan-Out Worker if it's not skipped—which is why we bypass fan-out for `>= 10K` followers! For mid-tier users (`1K–10K` followers), split the follower list into chunks of `500` and enqueue sub-tasks to a secondary `fanout-chunks` Kafka topic so one worker isn't blocked.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Store all posts in SQL and run `SELECT * FROM posts WHERE author_id IN (SELECT followee_id FROM follows WHERE follower_id = ?) ORDER BY created_at DESC LIMIT 20`." (Dies on joins and `ORDER BY` at `86K QPS`.)
- **Strong Answer:** Proposes **hybrid push/pull fan-out** with explicit celebrity threshold, **Snowflake IDs** in capped **Redis ZSET timelines** (`8 B/entry`), **separate hydration** from Post Cache, **L1 caching + key salting** for viral celebrity posts, and **circuit-breaker fallback** from ML ranking to chronological order under 10x–100x spikes.

---

## 18. Further Reading

- [Unique ID Generator (Snowflake & UUIDv7)](./02-unique-id-generator-snowflake-uuidv7.md)
- [Distributed Cache Service](./28-distributed-cache-service.md)
- [Scaling Memcache at Facebook (Nishtala et al., NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)

---

**Navigation:** [Prev: 04 Multi-Channel Notification System](./04-notification-system-multi-channel.md) | [Module Index](./README.md) | [Next: 06 Chat & Presence System](./06-chat-and-presence-system.md)
