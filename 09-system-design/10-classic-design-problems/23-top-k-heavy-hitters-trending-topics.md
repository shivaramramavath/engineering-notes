# Top-K Heavy Hitters & Trending Topics (Classic System Design Problem)

> Design a real-time Top-K heavy-hitter and trending-topics engine capable of ingesting millions of events per second, tracking frequency over sliding time windows, and detecting sudden velocity spikes without blowing up memory on long-tail cardinality.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Project Patterns](../../06-project-patterns/README.md) |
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
- **Event Ingestion:** Accept a continuous stream of item/topic events (`topic_id`, `user_id`, `region`, `timestamp`).
- **Top-K Query:** Return the top $K$ (e.g., $K = 10$ to $100$) most frequent items over configurable sliding windows (`1m`, `5m`, `1h`, `24h`), optionally scoped by `region` or `category`.
- **Trending / Velocity Mode:** Distinguish *perpetually popular* items (e.g., `#news`, `#music`) from *suddenly trending* items whose current window rate is anomalously higher than their historical baseline.
- **Deduplication (Optional/Per-User):** Prevent a single user or bot from inflating a topic count via rapid-fire repeats.

### Non-Functional Requirements
- **High Write Throughput:** Millions of events/sec globally; ingestion must never block on downstream aggregation.
- **Low Read Latency:** Top-K query p99 `< 20 ms` (served from pre-aggregated cache/store).
- **Freshness:** End-to-end visibility lag `< 5–15 seconds`.
- **Bounded Memory:** Cardinality of distinct topics can reach hundreds of millions (hashtags, search queries, URLs); exact hash maps per window will OOM. Bounded sub-linear memory with tunable error ($\epsilon, \delta$) is acceptable for Top-K.
- **High Availability:** `99.99%` read availability; graceful degradation to slightly stale rankings during outages.

### Clarifying Questions to Ask in an Interview
1. *"Do we need exact counts, or is approximate Top-K (e.g., within 0.01% error) acceptable?"* (Almost always approximate is fine and unlocks Count-Min Sketch / Space-Saving.)
2. *"Is 'Trending' raw frequency (Heavy Hitters) or rate-of-change / anomaly score (Trending)?"*
3. *"What is the cardinality of distinct items, and how many regions/slices do we query?"*

---

## 2. Capacity Estimation (Worked Math)

### Assumptions (Illustrative)
- **Scale:** 500M DAU, averaging 100 topic/view/search events per user per day $\rightarrow$ **50B events/day**.
- **Peak-to-Average Factor:** 5x during major global events.
- **Event Payload:** 256 bytes (`topic_id`, `user_id`, `region`, `timestamp`, `source`).
- **Read QPS:** 50,000 QPS peak (client feeds polling `/trending`, mostly cached at edge/CDN).

### Worked Math
- **Average Write QPS:**
  $$\frac{50 \times 10^9\text{ events}}{86{,}400\text{ s}} \approx 578{,}704\text{ events/s}$$
- **Peak Write QPS (5x):**
  $$578{,}704 \times 5 \approx 2{,}893{,}519\text{ events/s} \approx 2.9\text{M events/s}$$
- **10x Spike Write QPS:** $\approx 28.9\text{M events/s}$.
- **100x Spike Write QPS:** $\approx 289.4\text{M events/s}$.
- **Peak Ingestion Bandwidth:**
  $$2{,}893{,}519\text{ events/s} \times 256\text{ B} \times 8\text{ bits} \approx 5{,}925.9\text{ Mbps} \approx 5.9\text{ Gbps}\text{ (}740.7\text{ MB/s)}$$
- **Count-Min Sketch (CMS) Memory per Partition/Window:**
  - Target error $\epsilon = 0.0001$ (0.01% of window total), confidence $1 - \delta = 0.999$ ($\delta = 0.001$):
  - Width $w = \lceil e / \epsilon \rceil = \lceil 2.71828 / 0.0001 \rceil = 27{,}183$ counters.
  - Depth $d = \lceil \ln(1 / \delta) \rceil = \lceil \ln(1000) \rceil = 7$ hash rows.
  - Memory with 64-bit (`8 B`) counters: $27{,}183 \times 7 \times 8\text{ B} = 1{,}522{,}248\text{ B} \approx 1{,}486.6\text{ KB} \approx 1.45\text{ MB}$ per window!
- **Simulation (illustrative):** Streaming 100,000 Zipf($1.2$) events across 10,000 topics with a sudden 15% viral topic injection (`topic_viral_breaking` after event 50,000) into a **Space-Saving** sketch ($k = 200$ capacity) yielded **100% Top-10 Recall** (`exact = 7,516`, `Space-Saving = 7,618`, bounded overestimate $\le 1.4\%$).

---

## 3. API Design

### Ingestion (Internal / Collector)
```text
POST /v1/events/batch
Body: { "events": [ { "topic": "#worldcup", "user_id": "u_123", "region": "US", "ts_ms": 1765800000123 } ] }
Response: 202 Accepted { "ingested": 500, "dropped": 0 }
```

### Query Top-K / Trending
```text
GET /v1/trending?region=US&window=5m&mode=velocity&k=20
Response: 200 OK
Cache-Control: public, max-age=5, stale-while-revalidate=30
{
  "region": "US",
  "window": "5m",
  "mode": "velocity",
  "as_of_ms": 1765800005000,
  "items": [
    { "rank": 1, "topic": "#worldcup", "approx_count": 482100, "z_score": 14.8 },
    { "rank": 2, "topic": "#eclipse",  "approx_count": 310400, "z_score": 9.2 }
  ]
}
```

---

## 4. Data Model & Storage Choices

| Layer | Technology Choice | Purpose | Why This Choice |
| :--- | :--- | :--- | :--- |
| **Event Bus** | Apache Kafka 4.0 (KRaft) | Durable, partitioned event log | Absorbs 3M–30M/s bursts; decouples ingest from stream compute; supports replay. |
| **Stream Compute** | Apache Flink | Stateful windowed aggregation | Native tumbling/sliding windows, event-time watermarks, RocksDB state backend + checkpoints. |
| **In-Memory Sketch** | Space-Saving + Count-Min Sketch | Bounded-memory heavy-hitter tracking | $O(k)$ or $O(w \cdot d)$ memory regardless of 100M+ tail cardinality. |
| **Serving Store** | Redis 8 (Sorted Sets / JSON) | Pre-computed Top-K per `(region, window)` | Sub-millisecond reads (`ZREVRANGE`), atomic swap of Top-K snapshots every 5s. |
| **Baseline History** | ClickHouse / Time-Series DB | Historical per-topic 7-day EMA & variance | Needed for *velocity/z-score* trending without overloading Redis. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C["Clients / Producers"] -->|"1. Events"| EDGE["API Gateway / Edge"]
    EDGE -->|"2. Batch + Local Pre-Agg"| KAFKA["Kafka 4.0 (KRaft)"]
    KAFKA -->|"3. Partitioned Stream"| FLINK_L1["Flink L1: Local Sketch (CMS + Space-Saving)"]
    FLINK_L1 -->|"4. Top-M Partial Merge (every 5s)"| FLINK_L2["Flink L2: Global Top-K + Z-Score"]
    BASE["Baseline Store (7d EMA)"] -->|"Baseline Stats"| FLINK_L2
    FLINK_L2 -->|"5. Atomic Write"| REDIS["Redis 8 Serving Cache"]
    READERS["Read Clients"] -->|"6. GET /trending"| CDN["CDN / Edge Cache"]
    CDN -->|"Cache Miss (5s TTL)"| REDIS
```

**Legend:**
- **Two-Stage Aggregation (`L1 -> L2`):** L1 tasks consume Kafka partitioned by `random/round-robin` or `user_id` (avoiding hot-key skew on `#viral_topic`!) and emit only their local Top-$M$ ($M = 500$) every 5 seconds to L2, which merges into the global Top-$K$.
- **CDN / Edge Cache:** Absorbs 99%+ of read traffic (`max-age=5s`), isolating Redis from read storms.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Heavy Hitters vs. Trending (Velocity Detection)
Raw frequency surfaces evergreen topics (`#music`, `#weather`). True **Trending** requires comparing current window frequency $c_t$ against an exponentially weighted moving average (EWMA) baseline $\mu_t$ and standard deviation $\sigma_t$:
$$z_t = \frac{c_t - \mu_t}{\max(\sigma_t, \sigma_{\min})}$$
- $\sigma_{\min}$ (e.g., 100 events) prevents low-volume noise (`0 -> 5` events) from producing infinite $z$-scores.
- **Damping / Decay:** Update $\mu_t = \alpha c_t + (1 - \alpha)\mu_{t-1}$ only *after* scoring, or freeze baseline updates during anomalous spikes so a 2-hour event stays trending instead of normalizing itself in 10 minutes.

### 6.2 Sliding Windows Without Re-Scanning Everything
- Maintain **1-minute tumbling buckets** (each with a compact Space-Saving summary of size $M = 500$).
- A **1-hour sliding window** is simply the merge of the last 60 1-minute summaries (using `Space-Saving` merge or `CMS` element-wise addition).
- Memory for 60 buckets $\times$ 500 items $\approx 30{,}000$ entries—tiny and fast to merge every 5–15 seconds.

### 6.3 Solving Hot-Key Partition Skew
If Kafka or Flink partitions by `topic_id`, a single viral topic (`#superbowl` at 500k events/s) saturates one Kafka partition and one Flink task.
- **Solution:** Partition Kafka by `hash(user_id)` or `salt + topic_id` (random salt `0..N-1`). L1 Flink workers maintain *local* sketches and periodically emit only the Top-$M$ heavy hitters to L2. L2 receives $P \times M$ summaries instead of $3\text{M}$ raw events/s—completely eliminating hot-key skew.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x (3M events/s):** 100–150 Kafka partitions, ~50 Flink TaskManagers, 3-node Redis cluster behind CDN.
- **10x (30M events/s):** Enable **edge/collector pre-aggregation**: API Gateway / sidecar collectors aggregate counts in memory for 1–2 seconds and emit `(topic, count)` deltas to Kafka, cutting Kafka volume by 5x–20x for hot topics.
- **100x (300M events/s):** Hierarchical regional aggregation. Each region computes regional Top-$M$ sketches locally; only compact 5-second Top-$M$ summaries cross WAN to the global L2 aggregator.
- **Multi-Region:** Active-active regional ingestion; global Top-K merges regional Top-$M$ sketches asynchronously. Regional `/trending` reads stay strictly local.

---

## 8. Bottlenecks & Hot Spots

1. **Hot-Topic Partition Skew:** Solved via salted/random partitioning + two-stage `L1 -> L2` partial aggregation.
2. **State Backend Blowup (Cardinality Attack):** Attackers generate millions of unique random hashtags (`#rand_918273`). Exact hash maps OOM; **Space-Saving + CMS** caps memory strictly at $O(k)$ / $O(w \cdot d)$.
3. **Read Thundering Herd on Cache Expiry:** Solved via CDN `stale-while-revalidate` and singleflight/request coalescing at the API tier.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x–100x Viral Spike:** Because ingestion is decoupled via Kafka and salted, a viral topic spikes CPU on *no single node*. Edge pre-aggregation collapses 1M identical `#viral` events into ~100 delta records/sec.
- **Retry Storms from Clients:** Clients polling `/trending` must use `Cache-Control` + jittered polling; API gateways enforce per-IP token buckets and serve cached stale snapshots (`5s–60s` old) rather than returning `503`.
- **Graceful Degradation:**
  1. Increase L1 emit interval (`5s -> 15s`) to reduce L2 merge load.
  2. Drop long-tail `1m` window updates, prioritize `5m` and `1h` windows.
  3. At extreme overload, apply **uniform probabilistic sampling** (e.g., sample 10% of events, multiply sketch increments by 10)—Heavy Hitters remain statistically accurate!

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Flink L1 Worker Crash** | 1/N of stream temporarily | Flink heartbeat / checkpoint lag | Restart from last incremental RocksDB checkpoint; 5–10s lag spike. |
| **Kafka Broker Loss** | Partition leader failover | Under-replicated partitions metric | KRaft elects new ISR leader in `< 5s`; producers retry with backoff. |
| **Redis Serving Node Down** | Read cache misses | Health check / latency spike | CDN serves `stale-while-revalidate` (30s); Redis Sentinel/Cluster promotes replica. |
| **Baseline DB Unreachable** | Velocity Z-score unavailable | Query timeout circuit breaker | Fallback to cached 1h-old baselines or pure Heavy-Hitter frequency mode. |

---

## 11. Consistency & Correctness Choices

- **Eventual Consistency + Approximate Counts:** Exact global linearizability is unnecessary for trending topics. A 5–15 second lag and $\le 0.01\%$ count error are acceptable trade-offs for 100x scalability.
- **Event Time vs. Processing Time:** Use **event time** with a short watermark (e.g., 10s allowed lateness) so network delays don't create false spikes when delayed batches flush.

---

## 12. Security & Abuse Prevention

- **Bot / Sybil Inflation:** A botnet spamming `#scam_coin` can hijack trends. Mitigate via:
  1. Per-user/per-IP **HyperLogLog** or **Bloom Filter** dedup per `(user_id, topic, window)` so 1 user = max 1 vote per window.
  2. Trust-weighted counting (new/unverified accounts contribute weight `0.1`, established accounts `1.0`).
- **Content Moderation Blocklist:** Apply a fast in-memory filter at L2 before publishing to Redis so banned/NSFW/hate terms never appear on public `/trending` endpoints.

---

## 13. Observability & SLOs

- **SLOs:** Read availability `99.99%`, Read p99 `< 20 ms`, End-to-end freshness lag `< 15 s`.
- **Key Metrics:** Kafka consumer lag, Flink checkpoint duration, watermark lag, L1-to-L2 message rate, CDN cache hit ratio (`> 99%`), and Top-K churn rate (sudden 100% churn indicates a bug or attack).

---

## 14. Cost & Efficiency

- **Biggest Cost Driver:** Raw event ingestion into Kafka + Flink compute at 3M+ events/s.
- **Cost Optimizations:**
  1. **Edge Pre-Aggregation** reduces Kafka broker count and cross-AZ network transfer by 5x–10x.
  2. **Probabilistic Sketches** cut RAM by >95% compared to exact `HashMap<String, Long>` in Flink/Redis.
  3. **Probabilistic Sampling** during 10x spikes avoids over-provisioning peak compute by 10x.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Data Structure** | Space-Saving + CMS | Exact HashMap / Redis `ZINCRBY` | Bounded memory & immune to cardinality attacks vs. small $\epsilon$ approximation error. |
| **Partitioning** | Random/User-salted L1 -> L2 | Partition by `topic_id` | Eliminates viral hot-key skew vs. extra L2 merge hop (+1–2s latency). |
| **Trending Metric** | EWMA Z-score with $\sigma_{\min}$ | Raw count | Surfaces sudden spikes over evergreen topics vs. needs historical baseline store. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What if the interviewer says: "We need EXACT counts for billing or compliance, not approximate sketches"?</summary>

Then drop CMS/Space-Saving and use **salted exact aggregation** in Flink (`topic_id + salt` -> partial `SUM` -> global `SUM` per `topic_id`), backed by RocksDB state with TTL. Memory and disk scale linearly with distinct topics, so you must enforce strict per-tenant cardinality quotas and shard RocksDB across more TaskManagers.

</details>

<details>
<summary>2. How do you prevent a topic that is trending in one small country from dominating the global list, or vice versa?</summary>

Maintain separate `(region, window)` sketches at L1/L2. For global trending, compute Z-scores *per region* or weight by regional DAU so a localized spike in a 1M-user region doesn't drown out a 100M-user region—or surface both `Global` and `Local` tabs.

</details>

<details>
<summary>3. How do you handle "personalized" trending topics (e.g., Top-K within a user's interest graph)?</summary>

You cannot maintain a CMS per user. Instead, maintain Top-1000 trending topics per **coarse interest category** (e.g., 500 topics/categories), and at read time intersect/re-rank those candidate lists with the user's interest vector in the feed ranker.

</details>

<details>
<summary>4. What happens if a Flink job falls 30 minutes behind during a 100x spike and then catches up?</summary>

If you use *processing time*, the catch-up burst looks like a massive fake spike. Using **event time** windows ensures delayed events are bucketed into their true historical minutes. For real-time trending, configure a **max lateness** (e.g., 2 minutes) and drop/route older backlog events to batch analytics so live trends recover immediately.

</details>

<details>
<summary>5. How do you deduplicate `(user_id, topic)` at 3M events/sec without blowing up RAM?</summary>

Partition the dedup stage by `hash(user_id)` (not `topic_id`) so all events for a user hit one shard. Maintain a rotating **Bloom Filter** (or Cuckoo Filter) per 15-minute window per shard. At 3M events/s, 15 minutes = 2.7B events; a Bloom filter at $p=0.01$ takes ~3.2 GB RAM distributed across 50 shards (~64 MB/shard).

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** *"Put every event into a Redis Sorted Set with `ZINCRBY` and call `ZREVRANGE 0 9`."* (Fails immediately at 3M/s due to single-shard hot-key contention on `#viral`, OOMs on long-tail cardinality, and lacks sliding-window/velocity semantics.)
- **Strong Answer:** Identifies **hot-key skew** and **unbounded cardinality** as the two core challenges; proposes **salted two-stage aggregation** (`L1 -> L2`) over Kafka + Flink, **Count-Min Sketch / Space-Saving** for bounded memory, **1-minute tumbling buckets** merged for sliding windows, **Z-score velocity** over raw counts, and **edge pre-aggregation + sampling** for 10x–100x spikes.

---

## 18. Further Reading
- Cormode & Muthukrishnan, *An Improved Data Stream Summary: The Count-Min Sketch and Its Applications* (Journal of Algorithms, 2005).
- Metwally et al., *Efficient Computation of Frequent and Top-k Elements in Data Streams* (Space-Saving, ICDT 2005).
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Leaderboard & Real-Time Gaming Rank](./22-leaderboard-and-real-time-gaming-rank.md) | [Module Index](./README.md) | [Next: Proximity Service & Geofencing](./24-proximity-service-and-geofencing.md)
