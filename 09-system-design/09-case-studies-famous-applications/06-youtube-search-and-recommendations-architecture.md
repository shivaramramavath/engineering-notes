# YouTube Search and Recommendations Architecture (Case Study Part 2.6)

> Two-stage candidate generation and multitask ranking at planetary scale, balancing engagement, satisfaction, and freshness under 10x–100x traffic bursts.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [00-foundations/README.md](../00-foundations/README.md), [05-youtube-view-counts-likes-and-comments-at-scale.md](./05-youtube-view-counts-likes-and-comments-at-scale.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Feature Store](#4-data-model--feature-store)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Freshness Choices](#11-consistency--freshness-choices)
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
- **Home Feed & Watch-Next Recommendations:** Given `(user_id, context, seed_video_id?)`, return a personalized slate of ~20–50 ranked videos from a corpus of billions.
- **Search:** Given `(query, user_id, filters)`, return relevant videos combining lexical/semantic retrieval with personalization and freshness.
- **Freshness & Cold Start:** Newly uploaded breaking-news or viral videos must enter candidate pools within seconds to minutes.
- **Multi-Objective Quality:** Optimize not only clicks, but expected watch time, user satisfaction (likes, shares, surveys), and diversity.

### Non-Functional Requirements
- **Latency:** `< 150–200 ms` p99 end-to-end for recommendation slate generation; `< 20 ms` for ANN candidate retrieval.
- **Availability:** `99.99%`; if ML ranking or feature stores degrade, fall back to cached/popular slates rather than returning an empty feed.
- **Scale & Spikes:** Handle 10x–100x bursts on trending topics, breaking news, or global events.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative** capacity estimates for a YouTube-scale recommendation service, not official Google/YouTube internal metrics.

### Assumptions (Illustrative)
- **DAU:** $1\times 10^9$ (1B DAU)
- **Home/Watch-Next loads per user per day:** 5
- **Diurnal peak factor:** 3x average
- **Candidates scored per request in Ranking:** 500

### Worked Math
1. **Average QPS:**
   $$\text{QPS}_{\text{avg}} = \frac{10^9 \times 5}{86{,}400\text{ s}} \approx 57{,}870\text{ req/s}$$
2. **Peak QPS (3x):**
   $$\text{QPS}_{\text{peak}} = 57{,}870 \times 3 \approx 173{,}611\text{ req/s}$$
3. **10x & 100x Spike QPS:**
   - **10x:** $\approx 1{,}736{,}111\text{ req/s}$
   - **100x:** $\approx 17{,}361{,}111\text{ req/s}$
4. **Ranking Candidate Scoring Throughput (at 1x Peak):**
   $$173{,}611\text{ req/s} \times 500\text{ candidates/req} \approx 86{,}805{,}556\text{ candidate scorings/s}$$

That ~86.8M scorings/sec at normal peak explains why a single monolithic neural network over the entire corpus is impossible: **two-stage retrieval + ranking** is mandatory.

---

## 3. API Design

```http
POST /v1/recommendations/slate
Content-Type: application/json
{
  "user_id": "u_98123",
  "surface": "WATCH_NEXT",
  "seed_video_id": "v_abc123",
  "context": { "device": "mobile", "locale": "en-US", "network": "4g" },
  "page_size": 24,
  "cursor": "opaque_token"
}
```
- **Idempotency & Pagination:** `cursor` encodes already-impressed `video_ids` (or a Bloom filter) so scrolling does not repeat videos.
- **Graceful Degradation Header:** Internal responses carry `X-Serving-Tier: full-mmoe | lightweight-ranker | cached-trending` so callers know when load shedding kicked in.

---

## 4. Data Model & Feature Store

| Store / Tier | What It Holds | Access Pattern | Latency Target |
| :--- | :--- | :--- | :--- |
| **User Profile Store (KV)** | Watch history sequence, subscribed channels, user embedding | Point lookup by `user_id` | `< 5 ms` |
| **Video Feature Store (KV/In-Mem)** | Video embeddings, upload age, duration, category, creator stats | Batch `MGET` for 500 candidate IDs | `< 10 ms` |
| **Real-Time Streaming Counters** | 1m / 5m / 1h impressions, clicks, watch-time velocity | Sliding-window aggregates (Flink/Beam) | `< 10 s` freshness |
| **ANN Vector Index (Sharded)** | Quantized video embeddings (e.g., ScaNN / IVF-PQ) | Top-$K$ dot-product / cosine search | `< 15 ms` |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    U[Client Request] --> G[Recs Gateway]
    G --> CG[Candidate Gen: ANN + Graph + Fresh]
    CG --> FS[Batch Feature Store]
    FS --> RK[Multitask Ranker: MMoE]
    RK --> RR[Re-Ranker: Diversity & Policy]
    RR --> U
    ST[Watch/Click Stream] --> FS
```

**Legend:** `CG` narrows billions of videos to ~500–1,000 candidates; `FS` hydrates user + video + real-time features; `RK` scores engagement & satisfaction; `RR` applies diversity, deduplication, and policy rules.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Two-Stage Architecture (**DOCUMENTED** — Covington et al., RecSys 2016)
1. **Candidate Generation (Recall):**
   - **DOCUMENTED:** Covington et al. (2016) describe a deep neural network trained as an extreme multiclass classifier predicting the next watched video. User history (watched video IDs, search tokens) is averaged into embeddings and concatenated with demographic/context features to produce a user vector; nearest-neighbor search (ANN) retrieves top hundreds of videos in milliseconds.
   - **OUR DESIGN:** Combine multiple recall sources in parallel: (a) Two-tower ANN retrieval, (b) Co-watch graph / collaborative filtering, (c) Subscriptions & channel notifications, and (d) Real-time trending/freshness bucket.
2. **Ranking (Precision):**
   - **DOCUMENTED:** Zhao et al. (RecSys 2019) describe YouTube's Watch-Next multitask ranking system using **Multi-gate Mixture-of-Experts (MMoE)** to jointly optimize competing *engagement* (clicks, watch time) and *satisfaction* (likes, surveys, dismissals) objectives, plus a **shallow tower** taking presentation/position features to isolate and remove selection/position bias during training.

### 6.2 Search Architecture (**INFERRED** + **OUR DESIGN**)
- **Query Understanding:** Spell correction, entity/intent classification (navigational vs. topical), and query embedding.
- **Hybrid Retrieval:** Inverted index (title, tags, captions/ASR transcript) + dense semantic ANN retrieval, merged and passed to a learning-to-rank (LTR) model that weights relevance, freshness, and authority.

### 6.3 Freshness & Cold-Start Feedback Loop
- New videos have zero watch history. **OUR DESIGN** routes uploads with zero impressions into an **exploration quota** (e.g., 2–5% of slate slots for matching topic/subscriber cohorts) and updates video velocity features via streaming aggregation every few seconds.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x (Baseline):** Sharded ANN clusters + replicated Feature Store + GPU/TPU inference pools per region.
- **10x (Regional Event):** Autoscale stateless gateways and inference workers; pre-warm hot user/video feature caches; shrink `candidates_per_req` from 500 to 200 to cut inference FLOPs by 60%.
- **100x (Global Flash Crowd):** Bypass per-request ANN + heavy MMoE for anonymous/logged-out users and serve precomputed regional/cohort slates from edge/gateway cache; shed non-essential cross-features.
- **Multi-Region:** Replicate video embeddings and feature stores asynchronously across regions; route user requests to the nearest regional serving stack (`< 50 ms` RTT).

---

## 8. Bottlenecks & Hot Spots

1. **Feature Store `MGET` Fan-Out:** Scoring 500 candidates per request creates a 500x read amplification on the video feature store. **Mitigation:** Request-local L1 cache + regional L2 Redis/Memcached for top 1% hot videos.
2. **Inference Tail Latency (p99):** Batching requests for GPU/TPU throughput increases latency variance. **Mitigation:** Dynamic micro-batching with strict `5 ms` queue timeout + hedged requests.
3. **Feedback Loops / Rich-Get-Richer:** Popular videos dominate ANN neighborhoods. **Mitigation:** Exploration slots + position-bias shallow tower (Zhao et al., 2019).

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

| Threat | Impact | Mitigation |
| :--- | :--- | :--- |
| **Breaking News / Viral Spike (10x–100x)** | Feature store hot-key saturation; inference queue buildup | Cache hot video feature vectors in gateway RAM; cap candidate pool size dynamically |
| **Retry Storm on Timeout** | 3x–10x amplification on ranking GPUs | Strict client/gateway retry budgets (<=10% retries) + circuit breakers |
| **Model Server Overload** | Tail latency breaches 200 ms SLO | **Graceful Degradation Ladder:** (1) Full MMoE (500 cands) -> (2) Lightweight two-tower dot product (100 cands) -> (3) Cached user/cohort slate -> (4) Regional trending list |

---

## 10. Failure Scenarios Table

| Failure | Detection | Automated Recovery |
| :--- | :--- | :--- |
| **ANN Index Shard Down** | Missing shard response > 20 ms | Proceed with partial recall from remaining shards + graph/trending fallback |
| **Feature Store Node Failure** | Timeout > 10 ms | Serve stale cached features or default zero-imputed embeddings |
| **MMoE GPU Pool Saturated** | Queue depth > threshold | Shed to lightweight linear/dot-product ranker at gateway |
| **Streaming Feature Pipeline Lag** | Watermark lag > 60 s | Fall back to hourly batch video stats; disable velocity boost |

---

## 11. Consistency & Freshness Choices

- **Eventual Consistency Everywhere:** Recommendations tolerate seconds-to-minutes of staleness for watch history and view velocity.
- **Exception (Negative Feedback):** "Not interested" / "Don't recommend channel" signals must be applied synchronously in a lightweight **user-blocklist filter** in the Re-Ranker so the user never sees a dismissed video on immediate refresh.

---

## 12. Security & Abuse Prevention

- **Engagement Manipulation (Click Farms / Bots):** Real-time velocity features must filter bot-flagged traffic before feeding ranking models, otherwise bots can force spam into trending slates.
- **Policy & Safety Filtering:** Re-Ranker enforces hard policy gates (age restriction, DMCA, misinformation demotion) independent of ML score.

---

## 13. Observability & SLOs

- **SLOs:** `p99 <= 200 ms`, `availability >= 99.99%`, `fallback_rate < 0.1%` in steady state.
- **Online Metrics:** Watch-time per impression, survey satisfaction score, diversity (unique channels per slate), and fresh-video impression share.

---

## 14. Cost & Efficiency

- **Inference Cost Dominates:** Scoring 86.8M candidates/sec at peak is CPU/GPU intensive.
- **Optimizations:** Quantized int8 embeddings for ANN, early-exit cascade (cheap linear scorer prunes 1,000 -> 200 before MMoE), and caching slates for repeat refreshes within 60 seconds.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why Chosen |
| :--- | :--- | :--- |
| **Two-Stage (ANN + MMoE)** | Single end-to-end transformer | Single stage cannot scan billions of items in `< 150 ms` |
| **MMoE Multitask** | Single watch-time objective | Pure watch-time over-indexes clickbait; MMoE balances satisfaction |
| **Approximate NN (ANN)** | Exact $k$-NN scan | Exact scan is $O(N)$ per query; ANN gives `< 15 ms` sublinear recall |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What happens if a celebrity uploads a video and 10M users get a push notification at the exact same second?</summary>

The push notification deep-links directly to `/watch?v=...`, bypassing Search/Home for the initial click, but **Watch-Next** still fires 10M requests in seconds. The seed video's feature vector becomes a massive hot key. Gateway L1 RAM caches the seed video's features, and Watch-Next caches the top-level co-watch slate for `(seed_video_id, anonymous/cohort)` so 99% of Watch-Next calls don't hit the MMoE ranker.
</details>

<details>
<summary>2. How do you prevent position bias from poisoning your training data?</summary>

**DOCUMENTED (Zhao et al., 2019):** Use a **shallow tower** in the ranking neural network that takes presentation features (such as display position and device type) as input during training and adds its logit to the main model's logit. At serving time, position is unknown/fixed, isolating the true unbiased user preference in the main tower.
</details>

<details>
<summary>3. Why not train on raw clicks alone?</summary>

Clicks are noisy and reward clickbait (high CTR, 5-second abandon). Weighting training examples by **expected watch time** (Covington et al., 2016) and adding **satisfaction tasks** (likes, shares, survey ratings via MMoE in Zhao et al., 2019) aligns ranking with long-term user retention.
</details>

<details>
<summary>4. How do you serve recommendations if the user's watch-history store is completely down?</summary>

Degrade gracefully: use context features (`locale`, `device`, `time_of_day`, `seed_video_id`) plus cached regional trending and topic clusters. Never fail the Home or Watch-Next page with a 500 error.
</details>

<details>
<summary>5. How do you keep the ANN index fresh when 500+ hours of video are uploaded every minute?</summary>

Maintain a **two-tier ANN index**: a large, periodically rebuilt/compacted main index (hours/daily) and a small, mutable **in-memory delta index** (or streaming HNSW) holding the last few hours of uploads, queried in parallel and merged at candidate generation.
</details>

<details>
<summary>6. What if an ML model deployment introduces a silent regression (e.g., recommends only 10-second Shorts)?</summary>

Automated **canary guardrails** compare online engagement, satisfaction, diversity, and watch-time distributions on 1% traffic against control, automatically rolling back if any guardrail metric breaches bounds before 100% rollout.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "We put all videos in a database, run a neural network to score them for the user, and return the top 20." (Ignores $O(N)$ latency impossibility, feature store fan-out, position bias, and degradation under spikes.)
- **Strong Answer:** Explicitly designs a **two-stage funnel** (multi-source candidate generation -> batch feature hydration -> MMoE multitask ranking -> policy/diversity re-ranking), cites Covington et al. (2016) & Zhao et al. (2019) for **DOCUMENTED** patterns, quantifies candidate-scoring QPS, and defines a **graceful degradation ladder** for 10x–100x spikes.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:** Two-stage deep learning recommendation architecture (Candidate Generation + Ranking) and weighted logistic/expected watch-time training (Covington et al., RecSys 2016). Multitask ranking with MMoE and shallow-tower selection/position bias correction (Zhao et al., RecSys 2019).
- **INFERRED:** Hybrid lexical + dense semantic search pipeline, multi-tier streaming + batch feature store architecture, and regional index sharding.
- **OUR DESIGN:** Illustrative QPS/scoring math (1B DAU -> ~173.6k peak QPS -> ~86.8M candidate scorings/s), 4-step graceful degradation ladder, and gateway L1 hot-key caching for 10x–100x spikes.

---

## 19. Sources & Further Reading
- Covington, P., Adams, J., & Sargin, E. (2016). *Deep Neural Networks for YouTube Recommendations*. ACM RecSys 2016. https://dl.acm.org/doi/10.1145/2959100.2959190
- Zhao, Z., Hong, L., Wei, L., Chen, J., Nath, A., Andrews, S., Kumthekar, A., Sathiamoorthy, M., Yi, X., & Chi, E. (2019). *Recommending What Video to Watch Next: A Multitask Ranking System*. ACM RecSys 2019. (Published by Google Research)
- Google SRE Book — *Handling Overload*: https://sre.google/sre-book/handling-overload/

---

**Navigation:** [Prev: View Counts, Likes, and Comments at Scale](./05-youtube-view-counts-likes-and-comments-at-scale.md) | [Module Index](./README.md) | [Next: Live Streaming and Premieres](./07-youtube-live-streaming-and-premieres.md)
