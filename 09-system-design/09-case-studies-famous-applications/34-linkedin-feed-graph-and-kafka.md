# LinkedIn: Feed, Economic Graph, and Kafka (Real-World Case Study)

> How LinkedIn combines its Economic Graph, Apache Kafka event backbone, FollowFeed indexing, and Venice derived-data store to assemble ML-ranked professional feeds under heavy bursty traffic.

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
1. **Personalized Home Feed:** Rank and serve updates from 1st-degree connections, followed creators/companies, hashtags, and viral/recommended posts—including "X liked Y's post" social proof.
2. **Economic Graph Queries:** Fast 1-hop and 2-hop lookups across members, companies, schools, jobs, and skills.
3. **Real-Time Event Streaming:** Publish posts, reactions, comments, and impressions to drive nearline feed indexing, notifications, and ML feature updates.
4. **Low-Latency ML Feature Serving:** Serve precomputed member embeddings, author affinity scores, and CTR features during online feed ranking.

### Non-Functional Requirements
- **Latency:** `p95 < 250 ms` for full ML-ranked feed assembly; `< 10 ms` for Venice feature lookups; `< 5 ms` for graph 1-hop queries.
- **Availability:** `99.99%` for feed reads (fallback to cached/popular feed if ranker degrades).
- **Scale Target (Illustrative):** 150M DAU, 1B total members, 300B graph edges, 3B feed reads/day, 2.11B Kafka events/day.

---

## 2. Capacity Estimation (Worked Math)

> All figures below are **OUR DESIGN** illustrative estimates verified in `E:\Learning\SD-scratch\verify_33_39.py`.

### Assumptions
- **DAU:** 150M users/day, 20 feed loads/user/day = `3B` feed reads/day
- **Graph:** 1B members, avg 300 connections/follows = `300B` directed edges
- **Kafka Stream:** 110M user actions/day + 2B impression/tracking events/day = `2.11B` events/day (avg `1.5 KB`/event)
- **Ranking Fan-Out:** 50 candidate posts scored per feed request

### QPS, Bandwidth & Storage
| Metric | Average | 4x Daily Peak | 10x Spike | 100x Viral Spike |
| :--- | ---: | ---: | ---: | ---: |
| **Feed Read QPS** | `34,722` | `138,889` | `347,222` | `3,472,222` |
| **Kafka Events/sec** | `24,421` | `97,685` | `244,213` | `2,442,130` |
| **Venice Feature Lookups/sec** | `1,736,111` | `6,944,444` | `17,361,111` | `173,611,110` |

- **Economic Graph Footprint:** $300 \times 10^9 \text{ edges} \times 16\text{ B (CSR src+dst)} = \mathbf{4.37\text{ TB}}$ raw (with bidirectional adjacency + metadata/indexes $\approx 15\text{ TB}$ in distributed RAM/NVMe).
- **Kafka Storage:** $2.11 \times 10^9 \times 1.5\text{ KB} = \mathbf{2.95\text{ TB/day}}$ raw; with 3x replication factor = **`8.84 TB/day`** (7-day retention $\approx 62\text{ TB}$).

---

## 3. API Design

```http
GET /v1/feed?cursor={opaque_token}&count=20
  -> 200 OK { items: [{ urn, actor_urn, activity, score, social_context }], next_cursor }

POST /v1/shares
  Headers: Idempotency-Key: <uuid>
  Body: { "author_urn": "urn:li:member:123", "text": "...", "visibility": "PUBLIC" }
  -> 201 Created { "urn": "urn:li:share:999" }

GET /v1/graph/connections/{member_id}?degree=1&limit=500
  -> 200 OK { edges: ["urn:li:member:456", ...] }
```

---

## 4. Data Model & Storage Choices

| Component | Technology | Key / Partitioning | Purpose |
| :--- | :--- | :--- | :--- |
| **Event Backbone** | **Apache Kafka** (KRaft in 4.0) | Partitioned by `actor_urn` or `post_urn` | Decouples writes from feed indexing, notifications, and ML pipelines. |
| **Economic Graph** | Distributed In-Memory Graph Engine (partitioned adjacency lists) | Hash-partitioned by `entity_urn` | Sub-5ms 1-hop/2-hop traversal for connections, follows, and companies. |
| **Feed Index** | **FollowFeed** (RocksDB-backed sharded index) | Partitioned by `member_id` or `author_id` | Stores recent activity IDs for fast candidate retrieval. |
| **Derived ML Data** | **Venice** (Kafka-fed KV store) | `member_id`, `post_urn` | Serves offline Spark/Hadoop + nearline Flink/Samza features at `< 10 ms`. |
| **Post Content** | Espresso / Sharded Document Store | `post_urn` | Source of truth for post text, media metadata, and edit history. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    U["Client"] --> GW["API Gateway"]
    GW -->|"POST /shares"| PS["Post Service"]
    PS -->|"Publish"| K["Apache Kafka"]
    K --> FF["FollowFeed Indexer"]
    K --> SP["Spark / Samza / Flink"]
    SP -->|"Batch + Stream Push"| VN["Venice Feature Store"]
    GW -->|"GET /feed"| FS["Feed Mixer Service"]
    FS -->|"1. Edges"| EG["Economic Graph"]
    FS -->|"2. Candidates"| FF
    FS -->|"3. Features"| VN
    FS -->|"4. Score"| ML["ML Ranker"]
```
*Legend: Write path publishes to Kafka, feeding FollowFeed (online index) and Venice (ML features). Read path fans out to Economic Graph, FollowFeed, and Venice before ML ranking.*

---

## 6. Deep Dives (Hardest Parts)

### Deep Dive 1: FollowFeed & Hybrid Fan-Out (Celebrity / Mega-Influencer Problem)
A pure **fan-out-on-write** (pushing a post ID into every follower's RocksDB inbox) breaks when an influencer with 10M followers posts—10M writes per post.
- **Hybrid Model:**
  - Normal users (`< 10K` followers): Fan-out-on-write into followers' **FollowFeed** RocksDB partitions.
  - Mega-influencers / Companies (`>= 10K` followers): **Fan-out-on-read**—the post is indexed only under the author's outbox; at feed read time, the Feed Mixer queries the Economic Graph for the viewer's followed influencers and merges their recent outboxes with the viewer's pre-materialized inbox.

### Deep Dive 2: Venice — Bridging Batch/Nearline ML and Online Serving
LinkedIn's feed ranker needs hundreds of features (e.g., `member_embedding`, `author_affinity`, `post_virality_5min`) that cannot be computed in SQL at read time.
- **Push-to-Serve Architecture:** Offline Spark jobs compute bulk embeddings daily and push them via Kafka into **Venice** (using a dual-versioned store so bulk loads never stall live reads). Simultaneously, nearline stream processors (Samza/Flink) compute real-time engagement counters (likes/comments in the last 5 minutes) and stream deltas into the same Venice dataset via Kafka.
- **Result:** Online rankers query Venice with a single batched `multiGet` (`< 10 ms` remote, `< 1 ms` with local L1 cache) and get unified batch + nearline features.

### Deep Dive 3: Feed Deduplication & "Social Proof" Aggregation
If 15 of your connections like the same viral post, you must see it **once** ("Alice, Bob, and 13 others liked this"), not 15 times.
- FollowFeed groups activities by `root_object_urn` at retrieval/mixer time and caps stored actor references per post (e.g., top 3 high-affinity actors + total count).

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Stage | Feed Read QPS | Key Architectural Shift |
| :--- | :--- | :--- |
| **1x (Baseline)** | `34.7K` | Single-region Kafka, FollowFeed (RocksDB), Venice, and Economic Graph. |
| **10x** | `347K` | Partitioned FollowFeed + Venice read replicas; two-stage ML ranking (lightweight L1 scorer filters 1,000 -> 100 candidates, heavy deep neural net scores top 50). |
| **100x** | `3.47M` | Precomputed feed snapshots cached in Redis/Memcached per active user (TTL `2–5 min`); local L1 caching in Venice clients; shed heavy deep-learning ranker for lightweight heuristic/cached scores. |
| **Multi-Region** | Global | Active-active regions with **Kafka MirrorMaker / multi-region replication**; local Economic Graph + Venice replicas in every region so `GET /feed` never crosses an ocean. |

---

## 8. Bottlenecks & Hot Spots

1. **Monday Morning / Breaking News "Viral Share" Storm:** A post by a mega-influencer or CEO goes viral, causing millions of `Venice` lookups for the exact same `post_urn` and `author_urn`.
2. **Kafka Partition Skew:** Partitioning Kafka by `actor_urn` or `post_urn` means a viral post's reactions all hit one partition, creating consumer lag for that partition.
3. **ML Ranker GPU/CPU Saturation:** Heavy deep-ranking models (hundreds of features $\times$ 500 candidates) are the #1 CPU/latency bottleneck under spikes.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

### 10x & 100x Spike Simulation (`simulation, illustrative`)
- **Scenario:** Major industry layoff/acquisition news or a Monday 9 AM global login wave drives **10x** (`347K` feed QPS) to **100x** (`3.47M` feed QPS) traffic.
- **Without Protection:** ML Ranker threads block waiting on Venice/Graph timeouts -> `p99` jumps from `250 ms` to `10+ s` -> API gateway thread pools exhaust -> cascading 503s.
- **With Protection:**
  1. **Strict Stage Budgets & Hedged Reads:** Feed Mixer enforces a `40 ms` timeout on FollowFeed, `20 ms` on Venice, and `80 ms` on ML Ranker; slow Venice shards trigger hedged reads to replica nodes.
  2. **Graceful Degradation Ladder:**
     - *10x:* Reduce candidate pool from `500 -> 150` per request; drop 2nd-degree "X liked Y" network expansions; extend precomputed feed cache TTL to `5 min`.
     - *100x:* Bypass heavy deep neural ranker (`ML Ranker`) and fall back to **L1 lightweight linear/cached ranking** (`simulation, illustrative`: cuts CPU per feed request by **~80%**); serve stale cached feeds (`up to 30 min`) for returning users.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Mitigation & Recovery |
| :--- | :--- | :--- | :--- |
| **Venice Store Partition Slow/Down** | Missing ML features | `p99 > 20 ms` on Venice client | Serve default/zero-imputed feature vector + fallback to L1 heuristic ranker; route to healthy replica. |
| **Kafka Broker / Cluster Lag** | Delayed feed indexing & nearline features | Consumer lag > threshold | Auto-scale stateless Samza/Flink consumers; prioritize `posts` topic over `impressions` analytics topic. |
| **FollowFeed Shard Unavailability** | Partial candidate list | Shard RPC error rate | Return partial candidates from remaining shards + top trending posts (never fail entire feed). |
| **Economic Graph Node Crash** | Missing 1-hop/2-hop edges | Heartbeat / RPC timeout | Failover to replica; short-TTL edge cache in Feed Mixer masks transient blips. |

---

## 11. Consistency & Correctness Choices

- **Post Creation:** **Read-Your-Own-Writes** via synchronous write to Espresso/Post Store + immediate injection of the new `post_urn` into the author's own feed cache.
- **Feed Ranking & Counts:** **Eventual consistency** (`1–30s` lag for reactions/comments via Kafka -> Venice is completely acceptable).
- **Visibility & Privacy:** Enforced at **both** FollowFeed index time (don't fan out private/connections-only posts to non-connections) and Feed Mixer read time (re-check blocklist/connection status before returning).

---

## 12. Security & Abuse Prevention

- **Engagement Pods & Spam Bots:** Nearline Flink/Samza jobs detect coordinated commenting/liking rings in real time via graph velocity anomalies and down-rank or shadow-ban spam shares before they propagate in FollowFeed.
- **Scraping Protection:** Cursor pagination tokens are HMAC-signed and tied to `member_id` + rate limits (`token bucket` per member and ASN) to block automated profile/feed scraping.

---

## 13. Observability & SLOs

- **SLOs:**
  - Feed Read Availability: `99.99%`
  - Feed Latency: `p95 < 250 ms`, `p99 < 500 ms`
  - Post-to-Feed Visibility Lag: `p95 < 5 s`
- **Key Metrics:** Venice `multiGet` tail latency, ML ranker fallback rate (% of requests hitting lightweight ranker), Kafka end-to-end lag per topic priority, and RocksDB compaction stall time in FollowFeed.

---

## 14. Cost & Efficiency

- **Two-Stage Ranking:** Running a heavy deep-learning model on 2,000 candidates per user is prohibitively expensive. Filtering 2,000 -> 150 with a cheap L1 model and scoring only the top 150 with the deep model cuts compute cost by **> 10x**.
- **Venice Compression & Local Cache:** Dictionary/Zstd compression on embeddings + RocksDB block cache reduces RAM/NVMe footprint while keeping hot member embeddings in-memory.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Feed Architecture** | Hybrid fan-out (FollowFeed) + Venice ML | Pure fan-out-on-write (push) | Pure push fails on 10M-follower influencers and cannot re-rank dynamically with fresh ML features. |
| **Feature Serving** | Venice (Kafka-fed KV store) | Querying Spark/Data Warehouse or Redis-only | Venice unifies bulk batch + nearline stream updates natively without dual-pipeline drift. |
| **Event Bus** | Apache Kafka (KRaft) | Point-to-point RPCs | Kafka adds `~5–20 ms` async hop but completely decouples producers from 10+ downstream consumers. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why did LinkedIn build Venice instead of just using Redis or Cassandra for ML features?</summary>

- Redis holds everything in RAM (costly for 1B member embeddings) and lacks native bulk-push versioning from Hadoop/Spark. Cassandra struggles with massive daily bulk overwrites (tombstone/compaction storms). **Venice** is purpose-built for **derived data**: it ingests bulk Spark snapshots *and* real-time Kafka streams into RocksDB with zero-downtime version swaps.

</details>

<details>
<summary>2. How do you handle "X liked Y's post" when Y has 5M followers and X has 500 connections?</summary>

- X's *like* is an activity on X's outbox/inbox, not Y's. It fans out only to X's 500 connections (cheap), while the Feed Mixer checks visibility (e.g., whether Y's post is `PUBLIC`) before showing it to X's connections.

</details>

<details>
<summary>3. If Kafka is down or lagging by 10 minutes, what happens to the homepage feed?</summary>

- Reads continue normally (`99.99%` availability) because **FollowFeed** and **Venice** serve from their local RocksDB stores. Users simply see posts from 10 minutes ago and slightly stale engagement counts until Kafka drains.

</details>

<details>
<summary>4. How do you avoid showing the exact same feed on every refresh?</summary>

- Feed Mixer tracks recently seen `post_urn`s in a per-user **seen-set** (Bloom filter or short-TTL Redis set) and applies a freshness/diversity penalty in the ML ranker so refreshed feeds surface unseen candidates.

</details>

<details>
<summary>5. How does LinkedIn prevent a single viral post's reactions from overloading one Kafka partition?</summary>

- For high-fanout reaction/impression topics, partition by `(post_urn, random_salt_0_to_N)` (sharded keys) rather than `post_urn` alone, then aggregate partial counts in a downstream Flink/Samza stage.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Store connections in SQL, query `JOIN posts WHERE user_id IN (connections) ORDER BY created_at DESC`, and add Kafka somewhere." (O(N) SQL joins fail at 1B users, and chronological sort ignores ML ranking.)
- **Strong Answer:** Articulates **Kafka** as the central event log, **Economic Graph** for fast adjacency lookups, **FollowFeed** hybrid fan-out (push for normal users, pull for influencers), **Venice** unifying batch + nearline ML features, and **graceful ranker degradation** under 10x/100x load.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

| Category | Details |
| :--- | :--- |
| **DOCUMENTED** | - **Apache Kafka** created at LinkedIn as the unified event-streaming backbone (LinkedIn Engineering / Kreps et al., 2011; [Apache Kafka](https://kafka.apache.org/)).<br>- **FollowFeed** for social activity indexing and feed retrieval using RocksDB (LinkedIn Engineering Blog, *FollowFeed: LinkedIn's Feed Architecture*, 2016–2019).<br>- **Venice** as LinkedIn's distributed derived-data serving platform fed by Kafka for batch + stream ML features ([VeniceDB](https://venicedb.org/), open-sourced 2022).<br>- **Economic Graph** mapping members, companies, jobs, and connections (LinkedIn Engineering). |
| **INFERRED** | - Exact threshold separating push vs. pull fan-out in FollowFeed (e.g., `10K` followers) and exact two-stage ML candidate counts.<br>- Specific seen-set Bloom filter sizing and per-stage latency budgets in Feed Mixer. |
| **OUR DESIGN** | - Complete illustrative capacity math (`150M DAU`, `34.7K` avg / `3.47M` 100x feed QPS, `4.37 TB` CSR graph, `8.84 TB/day` Kafka), API contracts, and 10x/100x degradation ladder. |

---

## 19. Sources & Further Reading
- [VeniceDB Official Documentation](https://venicedb.org/)
- [Apache Kafka Documentation](https://kafka.apache.org/)
- [LinkedIn Engineering Blog](https://engineering.linkedin.com/blog)

---

**Navigation:** [Prev: 33 Reddit Trees, Votes & Caching](./33-reddit-trees-votes-and-caching.md) | [Module Index](./README.md) | [Next: 35 Pinterest Visual Discovery & Sharding](./35-pinterest-visual-discovery-and-sharding.md)
