# YouTube: View Counts, Likes & Comments at Scale (`05`)

> **Case Study Part 1 (`05` of `11`)** — Handling **`50,000+` views/sec** and **`5,000+` likes/sec on a single viral video** without row-lock collapse using **sharded counters**, **worker-level write buffering**, **approximate counting (HLL)**, **bot/fraud audit pipelines**, and **sharded comment trees**.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study (Part `05`: Engagement & Counters) |
| **Level** | Advanced |
| **Prerequisites** | [03 Storage Tiering & Metadata](./03-youtube-storage-tiering-and-metadata.md), [04 Delivery with CDN](./04-youtube-delivery-with-cdn-and-adaptive-bitrate.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Source Discipline: DOCUMENTED vs INFERRED vs OUR DESIGN](#1-source-discipline-documented-vs-inferred-vs-our-design)
2. [Why Naive Counters Collapse Under Viral Load](#2-why-naive-counters-collapse-under-viral-load)
3. [Sharded Counters + Write Buffering (Simulation)](#3-sharded-counters--write-buffering-simulation)
4. [View Counting Architecture: Fast Path vs Fraud Audit Path](#4-view-counting-architecture-fast-path-vs-fraud-audit-path)
5. [Likes (Idempotent State) & Comments at Scale](#5-likes-idempotent-state--comments-at-scale)
6. [Scaling (1x -> 10x -> 100x) & Unexpected Traffic](#6-scaling-1x---10x---100x--unexpected-traffic)
7. [Curveball Follow-Up Questions](#7-curveball-follow-up-questions)
8. [Sources & Further Reading](#8-sources--further-reading)

---

## 1. Source Discipline: DOCUMENTED vs INFERRED vs OUR DESIGN

| Category | What Is Covered in This Note |
| :--- | :--- |
| **DOCUMENTED** | **YouTube's Historical "301+ Views" Mechanism:** YouTube publicly documented that views were frozen around `301` while an automated verification pipeline audited traffic for bots/spam before releasing verified counts (later modernized to continuous real-time + batch validation). **Vitess** (`https://vitess.io/docs/`) for sharded MySQL storage, and **Google SRE Book Ch. 21** (`https://sre.google/sre-book/handling-overload/`) for graceful degradation/load shedding. |
| **INFERRED** | Separation of engagement into a **fast buffered write path** (edge beacons -> event stream -> sharded counters) and an **async fraud/IVT (Invalid Traffic) reconciliation pipeline**; decoupling engagement failures so a comment/counter outage never breaks video playback. |
| **OUR DESIGN** | Exact sharded-counter + write-buffering simulation (`5,000 likes/sec -> 0.31 writes/sec/shard`), HyperLogLog unique-viewer estimation, `user_video_likes` idempotency table, and cursor-paginated comment storage. |

---

## 2. Why Naive Counters Collapse Under Viral Load

A single MySQL/Vitess row (`UPDATE videos SET view_count = view_count + 1 WHERE video_id = ?`) acquires an exclusive **row-level lock** per transaction. Even with fast NVMe SSDs, a single row saturates at roughly **`~1,000` updates/sec** due to lock serialization and group-commit latency.
- On a viral video receiving **`50,000 views/sec`** and **`5,000 likes/sec`**, an unsharded row falls behind by `4,000+` updates/sec—building a `240,000`-request backlog in 60 seconds, exhausting `VTTablet` connection pools, and threatening neighboring videos on the same shard.

---

## 3. Sharded Counters + Write Buffering (Simulation)

To eliminate single-row contention, we combine **write sharding** with **in-memory edge/worker aggregation**:

> **Simulation (`simulation, illustrative`):** Verified in `E:\Learning\SD-scratch\youtube_part1_sim.py` for a single viral video at **`5,000 likes/sec`** (`50,000 views/sec`):
> - **Naive 1-row counter:** Saturates at `~1,000/sec` -> `4,000/sec` unbounded queue growth.
> - **Unbuffered `128`-shard counter:** Splitting `(video_id, shard_id)` across `128` rows reduces load to **`39.1` row-updates/sec/shard**.
> - **Buffered `128`-shard counter (`200` ingest workers, `5 s` flush interval):** Each worker aggregates deltas in RAM for `5 s` and flushes a single batch `+= delta` to a random shard -> **`40.0` total DB writes/sec (`0.31 writes/sec/shard`)**—a **`125x`** write reduction!

### Reading the Total Count
- **Write Path:** `UPDATE video_counters SET count = count + :delta WHERE video_id = :vid AND shard_id = :rand_shard`.
- **Read Path:** `SELECT SUM(count) FROM video_counters WHERE video_id = :vid`, cached in Redis/Memcache with a `5–15 s` TTL so `100,000` watch-page reads/sec never hit Vitess.

---

## 4. View Counting Architecture: Fast Path vs Fraud Audit Path

A "view" is not just an HTTP hit—it is a **monetizable, creator-facing metric** subject to heavy bot manipulation:

```mermaid
flowchart LR
    P["Player Heartbeat (Watch > Xs)"] --> Ing["Edge Beacon Collector"]
    Ing --> Bus["Event Stream (Kafka / Pub/Sub)"]
    Bus --> Fast["Fast Aggregator (5s Window)"]
    Fast --> Shd["Sharded Counters (Bigtable / Vitess)"]
    Bus --> Aud["Fraud / IVT Audit Pipeline (Flink / Batch)"]
    Aud -->|"Reconcile / Deduct Bots"| Shd
    Shd -->|"Cached SUM"| Cache["Redis / Memcache"]
    Cache --> Watch["Watch Page API"]
```

**Legend:**
- **Fast Path (`Fast`):** Aggregates valid-looking watch heartbeats in `5 s` windows, updating sharded counters for low-latency display.
- **Audit Path (`Aud`):** Deduplicates rapid refreshes, checks IP/ASN reputation, user-agent entropy, and playback telemetry; periodically reconciles (subtracts) invalid traffic from the sharded counters.
- **Approximate Counting (`OUR DESIGN`):** For **unique viewers** and **trending detection**, **HyperLogLog (HLL)** tracks `~10^9` unique viewers per video in `~1.5 KB` of memory (`~2%` error), while a **Count-Min Sketch** identifies viral spikes in streaming memory without per-video hash maps.

---

## 5. Likes (Idempotent State) & Comments at Scale

### Likes: Preventing Double-Counting
Unlike anonymous views, a **like** must be idempotent per user (`1` user = at most `1` like, reversible):
- **State Table:** `user_video_likes (user_id, video_id, state, updated_at)` sharded by `user_id` (fast *"did I like this?"* check on watch load).
- **Count Delta:** Only when `state` transitions (`NONE -> LIKE` or `LIKE -> NONE`) does the service emit a `+1` or `-1` delta to the **sharded counter** pipeline above.

### Comments: Sharded Trees & Cursor Pagination (**OUR DESIGN**)
- **Storage:** `comments` table in Vitess/MySQL (or Bigtable) **sharded by `video_id`**, keeping all comments for one video co-located for single-shard pagination.
- **Two-Level Tree:** Restricting nesting to `Top-Level Comment -> Flat Replies` (YouTube's actual UX model) avoids recursive `CTE` tree joins.
- **Cursor Pagination (No `OFFSET`):** Queries use `(video_id, sort_score, comment_id) < (:last_score, :last_id) LIMIT 20` so scrolling to page `500` stays `O(log N)` instead of scanning `10,000` skipped rows.
- **Hot-Video Caching:** The top `20–100` "Top Comments" for viral videos are cached in Redis (`30–60 s` TTL) and refreshed asynchronously.

---

## 6. Scaling (1x -> 10x -> 100x) & Unexpected Traffic

- **1x -> 10x:** Move from direct DB `UPDATE`s to Redis `INCR` + periodic flush; cache comment page 1.
- **10x -> 100x:** Shard counters (`128+` shards) + worker-side `5 s` RAM buffering; decouple engagement via Kafka/Pub/Sub; isolate comment DB shards by `video_id`.
- **Unexpected Traffic Behaviors:**
  1. **100x Viral Celebrity Premiere ("301+ Storm"):** `500,000+` concurrent viewers generate `50,000+` likes/sec and `10,000+` comments/sec on a *single* `video_id`.
     - *Mitigation:* Write buffering absorbs the `50,000/sec` counter spike into `40 writes/sec`; if the comment shard hits `80%` CPU, `VTTablet` sheds low-priority writes (e.g., older reply threads) and serves **cached read-only top comments** while queuing new comments in Kafka for delayed drain.
  2. **Botnet View/Like Attack:** A botnet floods `100x` fake view beacons.
     - *Mitigation:* Edge rate-limiters + proof-of-work/token validation drop obvious floods before Kafka; the **async Audit Pipeline** quarantines suspicious ASNs without blocking legitimate viewers.
  3. **Dependency Outage (Counter/Comment DB Down):**
     - *Mitigation (**DOCUMENTED** SRE Principle):* Engagement is **non-critical** to video playback. Circuit breakers on the Watch Page API return cached or omitted counts/comments (`graceful degradation`) so `97+ Tbps` video streaming continues uninterrupted.

---

## 7. Curveball Follow-Up Questions

<details>
<summary>1. If an ingest worker crashes during its 5-second RAM buffering window, aren't those likes/views lost?</summary>

Yes, up to `5 seconds` of un-flushed in-memory deltas on that single worker could be lost on a hard `SIGKILL` (though graceful `SIGTERM` drains the buffer first). For **view counts**, losing `< 0.1%` of un-flushed counts during a rare node crash is an explicit, acceptable trade-off for `125x` write reduction. For **likes**, the durable `user_video_likes` row is written synchronously (or via Kafka), so a periodic reconciliation job can always recompute exact like totals from `user_video_likes` if needed.
</details>

<details>
<summary>2. How do you handle a celebrity video that needs 128 counter shards vs 100M long-tail videos that only get 5 views?</summary>

Allocating `128` rows upfront for every zero-view video wastes `128x` metadata storage. Instead, use **adaptive / lazy sharding**: every video starts with **`1` shard (`shard_id = 0`)**. Only when a video crosses a write-velocity threshold (detected by a Count-Min Sketch or `VTTablet` QPS monitor) does it dynamically expand to `16 -> 128 -> 512` shards.
</details>

<details>
<summary>3. Why does YouTube restrict comment threads to 1 level of replies instead of Reddit-style infinite nesting?</summary>

Infinite nesting requires recursive tree traversal or materialized paths, which becomes expensive to paginate and sort (`Top` vs `Newest`) across millions of comments. A **2-level model** (`parent_comment_id IS NULL` for top-level, `parent_comment_id = X` for flat replies) enables simple, index-backed cursor pagination in a single shard lookup.
</details>

<details>
<summary>4. How do you ensure a user immediately sees their *own* newly posted comment when comments are cached in Redis for 60 seconds?</summary>

**Read-your-writes (optimistic UI + short-lived user overlay):** The client renders the posted comment immediately upon `201 Created`, and the backend stores a short-TTL (`60 s`) per-user list of recently posted `comment_id`s in Redis, merging them into the cached page-1 response for that specific `user_id` until the cache refreshes.
</details>

<details>
<summary>5. What if a single video's 50,000 comments/min all go to one Vitess shard (sharded by video_id)?</summary>

If a single `video_id` saturates one MySQL primary's write capacity (`~5,000–10,000` inserts/sec), we place a **write buffer queue (Kafka)** in front of the comment shard to smooth bursts, shed/rate-limit per-user comment spam (`e.g., max 1 comment/10s`), and serve reads from `REPLICA` tablets + Redis cache so reads never compete with writes on the `PRIMARY`.
</details>

---

## 8. Sources & Further Reading
- **Vitess Official Documentation:** [https://vitess.io/docs/](https://vitess.io/docs/)
- **Google SRE Book — Handling Overload (Ch. 21):** [https://sre.google/sre-book/handling-overload/](https://sre.google/sre-book/handling-overload/)
- **Google SRE Book — Addressing Cascading Failures (Ch. 22):** [https://sre.google/sre-book/addressing-cascading-failures/](https://sre.google/sre-book/addressing-cascading-failures/)

---

**Navigation:** [Prev: 04 Delivery with CDN & ABR](./04-youtube-delivery-with-cdn-and-adaptive-bitrate.md) | [Module Index](./README.md) | [Next: 06 Search & Recommendations Architecture](./06-youtube-search-and-recommendations-architecture.md)
