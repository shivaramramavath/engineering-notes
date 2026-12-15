# Twitter / X: Timeline & Celebrity Fanout (Real-World Case Study)

> Real-time microblogging and timeline platform solving the asymmetric fanout problem—where a single 100M-follower celebrity tweet can trigger a write storm—via hybrid fanout, Redis timeline caches, Snowflake IDs, and multi-stage ML ranking ("For You").

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Module Index](./README.md), [Instagram & Facebook Feed](./13-instagram-and-facebook-feed.md), [SD Conventions](../SD_CONVENTIONS.md) |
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

### Functional Requirements (`OUR DESIGN`)
- **Post Tweet:** Publish text/media up to 280+ chars with @mentions, hashtags, and replies; appear in followers' timelines within seconds.
- **Home Timeline:** Support both **Following** (reverse-chronological) and **For You** (ML-ranked in-network + out-of-network discovery).
- **Real-Time Search & Trends:** Index tweets within seconds for keyword/hashtag search.

### Non-Functional Requirements (`OUR DESIGN`)
- **Latency:** Home timeline read `< 250 ms` p95; tweet publish ack `< 200 ms` p95.
- **Fanout SLA:** `< 5 s` p99 delivery for normal users; zero blocking of the write path for 100M-follower celebrities.
- **Availability:** `99.99%` for timeline reads.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative (`OUR DESIGN`)** for a global microblogging platform, verified in Python.

**Assumptions:**
- Daily Active Users (DAU): `250M`
- Tweets written per day: `500M`
- Average followers per normal user: `200`
- Celebrity account example: `100M` followers
- Timeline reads per DAU per day: `30`
- Redis timeline cache depth: `800` tweet IDs per active user (`8 bytes` per Snowflake ID = `6.4 KB/user`)

**Calculations:**
- **Tweet Write QPS (Avg):** `500,000,000 / 86,400 s = 5,787 QPS`
- **Average Fanout Writes/sec (Normal Users):** `5,787 × 200 = 1,157,407 writes/sec`
- **Celebrity Pure Fanout-on-Write Cost:** `100,000,000` followers `@ 1M Redis writes/sec = 100 seconds` of queue backlog for *one* tweet! (Hence hybrid fanout is mandatory.)
- **Timeline Read QPS (Avg):** `(250,000,000 × 30) / 86,400 s = 86,806 QPS`
  - Peak (5x): `434,028 QPS`
  - **10x Breaking News Spike:** `868,060 QPS`
  - **100x Viral Event / World Cup Final:** `8.68M QPS` at edge/API tier.
- **Redis Timeline Cache RAM (Active Users):**
  `250,000,000 × 800 × 8 bytes = 1,600 GB (1.60 TB)` across sharded Redis nodes (excluding replication/overhead).

---

## 3. API Design

```http
POST /v2/tweets
Idempotency-Key: <client-uuid>
{ "text": "Hello world #systemdesign", "reply_to_id": null }
-> 201 Created
{ "tweet_id": "1868329104829104128", "created_at": "2026-12-15T15:00:00Z" }
```

```http
GET /v2/timelines/home?mode=following&cursor=<snowflake_id>&limit=50
-> 200 OK
{ "tweets": [...], "next_cursor": "1868328000000000000" }
```

---

## 4. Data Model & Storage Choices

| Data Domain | Store (`DOCUMENTED` / `OUR DESIGN`) | Why |
| :--- | :--- | :--- |
| **Tweet IDs** | **Snowflake** (64-bit: 41-bit timestamp + 10-bit worker/DC + 12-bit sequence) (`DOCUMENTED`) | Time-sortable without central DB auto-increment lock; `k`-ordered for range scans. |
| **Tweets & User Profiles** | **Manhattan** (Twitter's distributed KV store) / Cassandra-class KV (`DOCUMENTED`) | High write availability, multi-DC replication, low-latency point lookups by `tweet_id`. |
| **Home Timeline Cache (In-Network)** | **Redis** (replicated in-memory lists of `tweet_id`s) (`DOCUMENTED`) | Sub-ms `LPUSH` / `LRANGE` for pre-materialized user timelines. |
| **Real-Time Search & Trends** | **Earlybird** (Lucene-based real-time inverted index) (`DOCUMENTED`) | Indexes tweets within seconds for keyword search and out-of-network retrieval. |
| **Social Graph** | **FlockDB / GraphJet** (`DOCUMENTED`) | Fast adjacency queries (`followers`, `following`, real-time co-engagement). |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Client["Client App"] -->|1. Post Tweet| WriteAPI["Tweet Ingest & Snowflake ID"]
    WriteAPI -->|2. Persist| Manhattan["Manhattan / Tweet KV Store"]
    WriteAPI -->|3. Publish Event| Kafka["Kafka"]
    Kafka -->|Normal User| Fanout["Fanout Workers"]
    Fanout -->|LPUSH tweet_id| Redis["Redis Timeline Cache"]
    Kafka -->|Real-Time Index| Earlybird["Earlybird Search Index"]
    Client -->|4. Read Timeline| ReadAPI["Timeline Mixer & Navi ML Ranker"]
    ReadAPI -->|In-Network| Redis
    ReadAPI -->|Celebrity Fanout-on-Read| CelebStore["Celebrity Tweet Cache"]
    ReadAPI -->|Out-of-Network| Earlybird
    ReadAPI -->|Hydrate| Manhattan
```

*Legend: Solid lines = synchronous read/write; Kafka decouples persistence from fanout and search indexing.*

---

## 6. Deep Dives (Hardest Parts)

### A. Hybrid Fanout (The Celebrity Problem) (`DOCUMENTED`)
- **Fanout-on-Write (Push):** When a normal user (e.g., `< 10k` followers) tweets, async workers push the 64-bit `tweet_id` into each active follower's Redis timeline list. Reads are `O(1)` (`LRANGE`).
- **Fanout-on-Read (Pull):** When a celebrity (`100M` followers) tweets, we **do not** push to 100M Redis lists. Instead, the tweet is stored in a dedicated `Celebrity Tweet Cache`. When a follower loads their timeline, the Timeline Service fetches their pre-computed Redis list *and* merges recent tweets from any celebrities they follow, sorting by Snowflake ID (or ML score).
- **Dormant User Eviction:** Only active users (e.g., logged in within 14–30 days) keep a hot Redis timeline. Dormant users rebuild their timeline on login via pull.

### B. Snowflake ID Generation (`DOCUMENTED`)
A 64-bit integer: `1 bit unused | 41 bits ms timestamp (~69 years) | 10 bits datacenter+machine | 12 bits per-ms sequence (4096 IDs/ms/node)`.
- **Why it matters:** Timelines sort natively by `tweet_id DESC` without extra timestamp indexes, and ID generation requires zero cross-node coordination. (Clock skew/NTP backward jumps must be guarded by refusing IDs or waiting until the clock catches up.)

### C. "For You" ML Ranking Pipeline (`DOCUMENTED`, Twitter 2023 Open Source)
1. **Candidate Sourcing (~1,500 tweets):** 50% In-Network (Redis + Celebrity pull) + 50% Out-of-Network (**SimClusters** community embeddings + **GraphJet** co-engagement + **Earlybird**).
2. **Heavy Ranking (`Navi` in Rust):** Scores all 1,500 candidates using multi-task engagement probabilities (reply, retweet, like, negative feedback).
3. **Product Mixer:** Applies visibility/safety filters, author diversity, and ad injection.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Bottleneck | Architectural Evolution |
| :--- | :--- | :--- |
| **1x** | Single MySQL `JOIN` on `follows` + `tweets` | Redis timeline cache + async workers. |
| **10x** | Celebrity write amplification | **Hybrid fanout** (pull for high-follower accounts); **Snowflake IDs**; **Manhattan** KV. |
| **100x** | Redis RAM & ML ranker CPU | Evict dormant users from Redis; **Navi** Rust ML serving; multi-region read replicas + edge caching. |

---

## 8. Bottlenecks & Hot Spots

1. **Viral Tweet Reply/Like Contention:** A single breaking-news tweet receives 500k likes/min.
   - *Mitigation:* Sharded/buffered counters in Redis/Kafka flushed periodically to Manhattan.
2. **Celebrity Follow/Unfollow Edge:** A celebrity gains 1M followers/day.
   - *Mitigation:* Dynamically promote/demote accounts across the fanout-on-write vs fanout-on-read threshold without downtime.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (World Cup Goal / Breaking News):**
  - **Write Path:** Tweet ingest + Kafka absorb bursts; fanout workers prioritize active online users and shed/delay fanout for users inactive > 24h.
  - **Read Path:** Edge CDN caches unauthenticated/public tweet views; Timeline Mixer caches hydrated celebrity tweet objects in local L1 memory for 1–2 seconds.
- **100x Spike (Major Global Outage Recovery / Retry Storm):**
  - **Graceful Degradation:** Bypass the `Navi` heavy ML ranker and serve the raw **Following** (reverse-chronological) Redis timeline, cutting compute cost per read by ~10x.
  - **Load Shedding:** Drop out-of-network candidate sourcing and non-critical engagement counts; preserve core tweet read/post.

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Redis Timeline Shard Lost** | ~1/N active users' cached inbox | Redis sentinel / miss spike | Rebuild timeline on-demand via pull from Manhattan + Earlybird. |
| **Fanout Queue Backlog (Kafka lag)** | Delayed tweet delivery | Consumer lag > 5 s | Auto-scale consumers; skip fanout for dormant users (>7d inactive). |
| **Navi ML Ranker Overload** | "For You" latency spike | p99 > 200 ms | Circuit breaker falls back to lightweight heuristic or chronological feed. |

---

## 11. Consistency & Correctness Choices

- **Author Read-Your-Own-Writes:** Immediately prepend the newly created `tweet_id` to the author's own Redis timeline synchronously (or merge from Manhattan) so the user sees their tweet right away even if fanout lags.
- **Engagement Counts (Likes/Retweets):** Eventual consistency (approximate counters are fine).

---

## 12. Security & Abuse Prevention

- **Rate Limiting:** Per-user & per-IP token buckets on `POST /v2/tweets` and follow actions to stop spam bots.
- **Trust & Safety Filtering:** Post-ranking visibility filter in **Product Mixer** strips blocked, muted, or policy-violating tweets before response serialization.

---

## 13. Observability & SLOs

- **SLOs:** Home timeline p95 `< 250 ms`, Tweet publish `< 200 ms`, Fanout p99 `< 5 s`.
- **Key Metrics:** Fanout queue lag, Redis memory/eviction rate, `Navi` inference latency, hydrated tweet cache hit ratio.

---

## 14. Cost & Efficiency

- **Dormant User Eviction:** Keeping Redis timelines only for users active in the last 14–30 days cuts Redis RAM by 50–70%.
- **Rust ML Serving (`Navi`):** Replacing JVM/Python inference with Rust reduces tail latency and server count significantly.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Timeline Assembly** | **Hybrid Fanout** | Pure Push or Pure Pull | Slight complexity in merging two sources at read time, but avoids 100s celebrity write stalls and slow pull-all reads. |
| **ID Generation** | **Snowflake (64-bit)** | UUIDv4 or DB sequence | Requires NTP clock discipline, but gives zero-coordination `k`-ordered IDs. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What happens when a normal user suddenly goes viral and crosses from 5,000 followers to 500,000 followers in an hour?</summary>

The user crosses the dynamic celebrity threshold (e.g., `50k` followers). The fanout service marks `is_celebrity = true` on their profile metadata. New tweets immediately switch to **fanout-on-read** (Celebrity Tweet Cache), while older tweets remain in followers' Redis lists until naturally aged out.
</details>

<details>
<summary>2. How does Snowflake handle a server clock jumping backward due to NTP?</summary>

Each Snowflake worker tracks `last_timestamp`. If `current_ms < last_timestamp`, the worker either waits for the clock to catch up (if drift is `< 5 ms`) or refuses to issue IDs and alerts/rotates out of the pool to prevent duplicate IDs.
</details>

<details>
<summary>3. If a user follows 20 celebrities, doesn't fanout-on-read become slow?</summary>

No, because fetching 20 small lists from a replicated in-memory `Celebrity Tweet Cache` in parallel takes `< 5 ms`, and merging 20 sorted lists (k-way merge of top 50 IDs each) in memory is trivial (`O(N log k)`).
</details>

<details>
<summary>4. How do you compute "Trending Topics" in real time without scanning all tweets?</summary>

Stream processing (Kafka -> Flink/Heron) maintains sliding-window **Count-Min Sketch** / HyperLogLog sketches per region over hashtag/entity streams, comparing current 5-minute velocity against historical baseline velocity to detect anomalous spikes.
</details>

<details>
<summary>5. Why store only `tweet_id` (8 bytes) in Redis instead of the full JSON tweet (~1 KB)?</summary>

Storing full JSON would multiply Redis RAM by `125x` (`1.6 TB -> 200 TB`) and make edits/deletes/like-count updates impossible to propagate across millions of timelines. Storing IDs keeps RAM small and hydrates fresh tweet state at read time.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Use fanout-on-write for everyone into Redis." (Breaks down completely when a 100M-follower celebrity tweets.)
- **Strong Answer:** Explains **Hybrid Fanout** with dynamic threshold, **64-bit Snowflake IDs**, **Redis timeline cache** with dormant-user eviction, **Earlybird/Manhattan**, and **ML ranker fallback** to chronological timeline under 10x–100x spikes.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - **Timelines at Scale & Hybrid Fanout:** Raffi Krikorian (*Timelines at Scale*, 2013); Twitter open-source *The Algorithm* (`twitter/the-algorithm`, March 2023 — Candidate Sourcing, SimClusters, GraphJet, Earlybird, Navi in Rust, Product Mixer).
  - **Snowflake IDs & Manhattan:** Twitter Engineering Blog (2010–2014).
- **INFERRED:**
  - Exact follower threshold separating push vs pull (`~10k–100k`), exact dormant-user Redis TTL.
- **OUR DESIGN:**
  - Illustrative `250M` DAU / `1.6 TB` Redis / `86k–8.6M QPS` math and 10x/100x degradation blueprint.

---

## 19. Sources & Further Reading

- Twitter Engineering — [The Algorithm (GitHub, 2023)](https://github.com/twitter/the-algorithm)
- Twitter Engineering — [Snowflake IDs (2010)](https://blog.x.com/engineering/en_us/a/2010/announcing-snowflake)
- Raffi Krikorian — *Timelines at Scale* (InfoQ / QCon 2013)

---

**Navigation:** [Prev: Instagram & Facebook Feed](./13-instagram-and-facebook-feed.md) | [Module Index](./README.md) | [Next: WhatsApp & Telegram Messaging](./15-whatsapp-and-telegram-messaging.md)
