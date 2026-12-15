# TikTok: Short Video Feed, Streaming & Real-Time Ranking (Real-World Case Study)

> Designing a global short-video platform serving 100B+ daily views with sub-second video start times and a real-time recommendation loop that adapts to user swipes within seconds.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [YouTube Recommendations](./06-youtube-search-and-recommendations-architecture.md), [YouTube CDN Delivery](./04-youtube-delivery-with-cdn-and-adaptive-bitrate.md) |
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
- **"For You" Feed:** Infinite vertical-swipe feed of 15–60s videos personalized in real time based on watch time, completion rate, rewatches, skips, likes, and shares.
- **Instant Playback & Prefetching:** Zero-buffering swipe transitions (`< 200 ms` start time).
- **Creator Upload & Transcoding:** Upload vertical video, transcode into multiple bitrates/codecs (H.264/H.265/AV1), extract audio/visual features, and run safety/copyright moderation.
- **Engagement:** Likes, comments, shares, and creator follow graphs.

### Non-Functional Requirements
- **Ultra-Low Feed Latency:** `< 250 ms` p99 for feed generation; `< 150 ms` p99 for video first-frame render (via client prefetching).
- **Real-Time Concept Drift Adaptation:** User signals (e.g., skipping 3 cooking videos, lingering on a car video) must influence the *next* feed batch within seconds to minutes, not overnight.
- **Viral Spike Resilience:** Handle a single video jumping from 100 views to 50M views in an hour.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** Figures below are **illustrative** for a global 1B-DAU short-video platform.

| Metric | Assumption / Formula | Result |
| :--- | :--- | :--- |
| **DAU & Daily Views** | `1B DAU * 100 videos/day` | `100.00B views/day` |
| **Video Playback QPS** | `100B / 86,400` avg; `3x` peak | `1.16M QPS` avg, `3.47M QPS` peak |
| **Feed API QPS** | Batch of `10` videos/call -> `10B calls/day` | `115.74K QPS` avg, `347.22K QPS` peak |
| **CDN Video Egress** | `100B views * 3 MB` avg per 15s clip | `300.0 PB/day` |
| **Creator Uploads** | `30M videos/day / 86,400` | `347 uploads/s` avg (`~1K/s` peak) |
| **Interaction Events** | Impressions + watch-time + likes (~5x views) | `~5.8M events/s` avg (`17M/s` peak) |

---

## 3. API Design

```http
# 1. Fetch Personalized Feed Batch
POST /v1/feed/foryou
Headers: Authorization: Bearer <jwt>
Body: { "cursor": "cur_991", "count": 10, "network_type": "5G", "client_signals": [...] }
Response 200: {
  "items": [
    { "video_id": "v_123", "play_urls": ["https://cdn.../v_123_720p.mp4"], "preload_kb": 512, "author_id": "u_9" }
  ]
}

# 2. Stream Telemetry / Implicit Feedback (Batched)
POST /v1/events/batch
Body: { "events": [ { "video_id": "v_123", "watch_ms": 14200, "duration_ms": 15000, "action": "COMPLETE" } ] }
Response 202 Accepted
```

---

## 4. Data Model & Storage Choices

| Data | Storage Engine | Rationale |
| :--- | :--- | :--- |
| **Video Blobs & Transcoded Segments** | Object Storage (S3/GCS) + Multi-CDN | Massive `300 PB/day` egress; CDN edge caches hot viral clips. |
| **Video & User Metadata** | Distributed KV / Wide-Column (Cassandra / ScyllaDB) + Redis | High-throughput point lookups for `video_id` and `author_id`. |
| **Sparse Embedding Tables (ML)** | **Monolith** Collisionless Cuckoo Hash Table (in-memory Parameter Servers) | Avoids hash collisions that degrade recommendation quality; expires rare/cold IDs to bound RAM. |
| **Real-Time Event Stream** | Apache Kafka + Apache Flink | Joins user actions with video features in real time for online ML training. |
| **Candidate Vector Index** | Distributed ANN (HNSW / ScaNN / Faiss) | Sub-20ms retrieval of top-K candidates from hundreds of millions of videos. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart TB
    CLI[Mobile Client + Prefetcher] -->|Play Video| CDN[Multi-CDN Edge]
    CLI -->|POST /feed/foryou| FEED[Feed Orchestrator]
    FEED --> RET[Candidate Retrieval: ANN + Follow]
    RET --> RANK[Deep Ranking Service]
    RANK -->|Lookup Embeddings| PS[Monolith Parameter Servers]
    FEED --> DEDUP[Seen-Video Bloom/KV Filter]
    CLI -->|Watch-Time & Likes| ING[Event Gateway]
    ING --> KAF[Kafka Action & Feature Queues]
    KAF --> FLK[Apache Flink Stream Join]
    FLK --> TRN[Online Trainer]
    TRN -->|Async Param Sync| PS
```

**Legend:**
- **Feed Orchestrator:** Runs multi-stage funnel (Retrieval -> Pre-ranking -> Ranking -> Re-ranking/Diversity) in `< 150 ms`.
- **Monolith Online Loop:** Kafka + Flink join live watch-time events and push updated embedding parameters to Parameter Servers within seconds/minutes.
- **Client Prefetcher:** Downloads the first `500 KB` of the next 2–3 videos in the background so swipes feel instantaneous.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Multi-Stage Recommendation Funnel & Cold Start
1. **Candidate Generation (Retrieval):** Narrow 100M+ videos down to ~1,000 candidates using multiple towers: Two-Tower ANN vector search, collaborative filtering, trending/viral pool, and followed creators.
2. **Pre-Ranking:** Lightweight distilled model scores 1,000 -> 200 candidates.
3. **Full Ranking:** Heavy Deep Neural Network (multi-task: predicts `P(finish)`, `P(like)`, `P(share)`, `P(skip)`) scores 200 -> 10.
4. **Cold-Start Exploration:** Every newly uploaded video is injected into a small **exploration traffic pool** (e.g., 200–500 impressions to matched interest cohorts). If completion rate and rewatch ratio exceed a threshold, it graduates to larger pools (10K -> 100K -> 1M+); otherwise it stops receiving organic distribution.

### 6.2 Online Training & Collisionless Embeddings (ByteDance Monolith)
- **Why Batch Training Fails:** Overnight batch models miss sudden interest shifts (concept drift) within a single 15-minute user session.
- **Collisionless Cuckoo Hashing:** Standard hashing maps billions of sparse `user_id`/`video_id` keys into a fixed table, causing collisions that corrupt gradients. Monolith uses **Cuckoo Hashing** with **frequency filtering** (ignore IDs seen fewer than $k$ times) and **TTL expiration** (evict inactive videos) so memory stays bounded.
- **Async Parameter Sync:** Training workers push delta updates to serving Parameter Servers asynchronously—trading strict transactional consistency for real-time learning speed.

### 6.3 Seen-Video Deduplication & Client Prefetching
- Never show the same video twice in a session. Maintain a per-user **Cuckoo/Bloom filter** (or sliding-window Redis set of last 5,000 seen `video_id`s) checked during re-ranking.
- **Prefetching Trade-Off:** Prefetching the full 10-video batch wastes `30 MB` if the user closes the app after 2 videos. Instead, prefetch only the **first `512 KB`** (first ~2–3 seconds) of the next 2 videos, and fetch the rest only when the user actually swipes to that video.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (1M DAU)** | Single-region feed API, batch-trained nightly recommendations, single CDN. |
| **10x (100M DAU)** | Two-Tower ANN retrieval + GPU ranking cluster, client-side range-request prefetching, multi-CDN. |
| **100x (1B+ DAU)** | Monolith online streaming training (Kafka + Flink + Parameter Servers), collisionless Cuckoo embeddings, regional ANN shards, edge-cached viral video pools. |
| **Multi-Region** | User feeds and online trainers run in regional clusters (US, EU, APAC) for `< 50 ms` network RTT; viral video blobs replicate asynchronously across global CDN origins. |

---

## 8. Bottlenecks & Hot Spots

1. **Viral Video Hot Key (Metadata & Counters):** A video with 50M views in an hour hammers `video_id` metadata and like counters. **Mitigation:** Local in-memory L1 cache (10s TTL) on Feed/Video services + sharded write counters (write to 100 sub-counters, aggregate async).
2. **Parameter Server Network Bandwidth:** Syncing gigabytes of dense embeddings every minute. **Mitigation:** Only sync **sparse touched embeddings** (delta updates) rather than full model snapshots.
3. **GPU Ranking Saturation:** Heavy DNN ranking saturates GPU inference during evening peak (`347K` feed QPS). **Mitigation:** Dynamic batching on Triton/TensorRT, int8 quantization, and fallback to Pre-Ranking scores if GPU queue depth > threshold.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x / 100x Viral Video Spike:** Multi-CDN absorbs `99.9%` of video byte delivery; local L1 caches absorb metadata reads.
- **Feed API Overload / GPU Saturation:**
  1. **Degrade Ranking:** Skip heavy DNN stage and serve Pre-Ranking or cached trending/cohort feeds.
  2. **Increase Batch Size:** Return 20 videos per `/feed/foryou` call instead of 10 to cut Feed QPS by 50%.
  3. **Shed Non-Critical Telemetry:** Sample non-completion analytics events while keeping core `watch_ms` feedback intact.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Mitigation |
| :--- | :--- | :--- | :--- |
| **Ranking GPU Cluster Down** | Personalization quality drops | Inference `p99 > 200 ms` or `5xx` | Circuit-break to lightweight CPU pre-ranker + regional trending/interest-bucket fallback feed. |
| **Kafka / Flink Online Trainer Lag** | Model stops adapting in real time | Flink checkpoint / lag > 5 min | Serving continues seamlessly on last synced Parameter Server weights; auto-catchup when lag clears. |
| **CDN PoP Outage** | Video buffering in one ISP/region | Client startup latency > 1s | Client player switches to secondary CDN URL provided in `play_urls` array. |
| **Seen-Filter Store Down** | Users may see duplicate videos | Redis/KV timeout | Fallback to client-side local seen-ID ring buffer (last 500 videos) sent in `/feed/foryou` request. |

---

## 11. Consistency & Correctness Choices

- **Video Feed & Ranking:** *Eventual / Best-Effort.* Dropping a single feedback packet or serving a 30-second-stale embedding is harmless.
- **Like / View Counts:** *Eventual Consistency* via sharded counters / Kafka aggregation.
- **Video Moderation / Takedown:** *Fast Propagation (< 5s).* Takedown events bypass normal caches via high-priority invalidation stream to Feed Orchestrator and CDN purge API.

---

## 12. Security & Abuse Prevention

- **Upload Safety Pipeline:** Hash-matching (CSAM/copyright), automated ASR/vision classifiers, and human review before graduating out of cold-start pool.
- **Click-Farm / View-Bot Detection:** Anomaly detection on device fingerprints, watch-time distributions, and IP velocity before feeding events into Monolith (prevents poisoning the recommender).
- **Signed CDN URLs:** Prevent scraping/hotlinking of raw `.mp4` streams.

---

## 13. Observability & SLOs

- **SLOs:** Feed API `p99 < 250 ms`; Video First-Frame Render `< 200 ms` (with prefetch); Rebuffer rate `< 0.5%`.
- **ML Health Metrics:** Online AUC, parameter sync lag, cold-start graduation rate, diversity/echo-chamber entropy.

---

## 14. Cost & Efficiency

- **300 PB/day Egress Optimization:** Aggressive transcoding to **HEVC / AV1** for supported devices cuts video bitrate by `30–40%`, saving petabytes of CDN egress daily.
- **Partial Prefetching:** Fetching only the first `512 KB` (instead of full 3 MB) of upcoming videos saves `~50–100 PB/day` of wasted bandwidth on skipped clips.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **ML Training** | Online streaming (Monolith) | Daily/hourly batch training | Online captures concept drift in seconds, but requires complex Flink joins and collisionless parameter servers. |
| **Prefetching** | First `512 KB` of next 2 videos | Full video or no prefetch | Balances instant swipe UX against wasted CDN bandwidth on fast-skipped videos. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you prevent "popularity bias" where viral videos hog 99% of impressions and new creators never get discovered?</summary>

**Answer:** Explicitly reserve a percentage of feed slots (e.g., 5–10%) for **exploration / cold-start traffic**, and normalize engagement scores by impression count and creator follower count during retrieval/re-ranking.

</details>

<details>
<summary>2. What if a user has no login or zero watch history (brand-new install)?</summary>

**Answer:** Use contextual signals (country, language, device OS, time of day) to serve a high-engagement regional onboarding pool spanning diverse categories (comedy, sports, food, music). Within the first 5–10 swipes, implicit watch-time signals rapidly specialize the session embedding.

</details>

<details>
<summary>3. Why does Monolith use Cuckoo Hashing instead of standard MurmurHash modulo table size?</summary>

**Answer:** Modulo hashing causes hash collisions between unrelated sparse IDs (e.g., a niche knitting video and a trending gaming video sharing the same embedding vector), which introduces noise and degrades CTR/watch-time prediction accuracy.

</details>

<details>
<summary>4. How do you handle a user rapidly swiping through 20 videos in 10 seconds?</summary>

**Answer:** Cancel in-flight HTTP range requests for skipped videos immediately on swipe, prioritize downloading the first `512 KB` of the *next* unseen video, and emit `FAST_SKIP` negative feedback events to the online trainer so the next batch pivots away from that topic.

</details>

<details>
<summary>5. How do you prevent feedback loops from poisoning the online model during a bot attack?</summary>

**Answer:** Run a real-time fraud/bot filter in Flink *before* events reach the online trainer, down-weighting or dropping events from flagged IPs/devices so bots cannot artificially boost spam videos.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Store videos in S3 + CloudFront, run a nightly Spark collaborative filtering job, and return a list of videos." (Fails on instant swipe UX via prefetching, fails on real-time concept drift, and ignores cold-start exploration.)
- **Strong Answer:** Combines **media delivery** (range-request `512 KB` client prefetching, multi-CDN, AV1/HEVC), **multi-stage ranking** (ANN retrieval -> pre-rank -> GPU DNN -> diversity/seen-filter), **cold-start traffic pools**, and **ByteDance Monolith-style online training** (Kafka + Flink + collisionless Cuckoo embeddings).

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - ByteDance's **Monolith** paper (*"Monolith: Real Time Recommendation System With Collisionless Embedding Table"*, Liu et al., arXiv 2022, https://arxiv.org/abs/2209.07663) documents using **Cuckoo Hashing** for collisionless embedding tables, frequency filtering + expirable embeddings, **Kafka + Apache Flink** for real-time action/feature joins, and asynchronous parameter synchronization trading strict reliability for real-time learning speed.
- **INFERRED:**
  - Exact multi-stage candidate counts (1,000 -> 200 -> 10), specific prefetch byte thresholds, and internal CDN vendor splits are inferred from standard short-video industry practices.
- **OUR DESIGN:**
  - The 1B DAU / `100B` daily views / `300 PB/day` worked math, `512 KB` partial prefetching trade-off, and GPU-saturation degradation ladder are our first-principles design.

---

## 19. Sources & Further Reading
- Monolith: Real Time Recommendation System With Collisionless Embedding Table (ByteDance, 2022): https://arxiv.org/abs/2209.07663
- ByteDance Monolith Open Source: https://github.com/bytedance/monolith

---

**Navigation:** [Prev: Flipkart Big Billion Days](./28-flipkart-big-billion-days-flash-sale.md) | [Module Index](./README.md) | [Next: Twitch Live Ingest, Chat & Drops](./30-twitch-live-ingest-chat-and-drops.md)
