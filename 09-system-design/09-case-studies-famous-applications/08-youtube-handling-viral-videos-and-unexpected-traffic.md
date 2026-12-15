# YouTube: Handling Viral Videos and Unexpected Traffic (Case Study Part 2.8)

> End-to-end defense against 100x flash crowds, cache stampedes, and retry storms across Edge CDN, Origin Shield, single-flight coalescing, Vitess connection pooling, sharded counters, and graceful degradation.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [07-youtube-live-streaming-and-premieres.md](./07-youtube-live-streaming-and-premieres.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity & Spike Simulation (Worked Math)](#2-capacity-estimation--spike-simulation)
3. [API Design & Backpressure Contracts](#3-api-design--backpressure-contracts)
4. [Data Model & Hot-Key Isolation](#4-data-model--hot-key-isolation)
5. [High-Level Architecture & Spike Flow](#5-high-level-architecture--spike-flow)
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

### The Scenario
A video goes from 100 views/minute to **10,000,000 requests in 60 seconds** (e.g., surprise album drop, emergency broadcast, or viral push notification). Simultaneously, a downstream service experiences a brief hiccup, threatening a retry storm.

### Non-Functional Requirements
- **Zero Origin Collapse:** Origin storage and primary metadata databases (Vitess/MySQL) must see $O(1)$ or $O(\text{PoPs})$ load regardless of viewer count on a single `video_id`.
- **No Cascading Failure:** A spike on one viral video must not degrade playback or metadata reads for the other 99.99% of videos.
- **Graceful Degradation:** Shed non-critical features (comments, live view count precision, personalized recommendations) before failing video playback.

---

## 2. Capacity Estimation & Spike Simulation

> **Note:** Output below is from a deterministic simulation (`simulation, illustrative`) modeling a 100,000 req/s flash crowd hitting 100 Edge PoPs for a single hot video manifest/segment with a 2s TTL and 50ms origin fetch latency.

- **Incoming Flash Crowd:** $100{,}000\text{ req/s}$ across 100 Edge PoPs ($1{,}000\text{ req/s}$ per PoP)
- **Without Coalescing (Cold Miss / TTL Expiry):**
  $$\text{Concurrent Origin Fetches} = 100{,}000\text{ req/s} \times 0.05\text{ s} = 5{,}000\text{ concurrent origin fetches}$$
- **With Edge Single-Flight Coalescing -> 10 Origin Shields:**
  $$\text{PoP-to-Shield Rate} = \frac{100\text{ PoPs}}{2.0\text{ s}} = 50.0\text{ req/s}$$
- **With Origin Shield Single-Flight Coalescing -> Origin:**
  $$\text{Shield-to-Origin Rate} = \frac{10\text{ Shields}}{2.0\text{ s}} = 5.0\text{ req/s}$$

**Result (`simulation, illustrative`):** Two-tier single-flight coalescing compresses a **5,000-concurrent-fetch thundering herd** down to **5.0 req/s** at the origin—a **1,000x+ reduction** in origin pressure.

---

## 3. API Design & Backpressure Contracts

- **Client Retry Policy:** Exponential backoff with **full jitter** (`sleep = random(0, min(cap, base * 2^attempt))`) and a **retry budget** (max 10% extra traffic).
- **Load-Shedding Headers:** Backends return `503 Service Unavailable` with `Retry-After` or `X-Shed-Load: true` when queues saturate; clients do **not** retry shedded non-critical calls (e.g., comments, view-count polling).

---

## 4. Data Model & Hot-Key Isolation

- **Metadata (`video_id`):** Read-heavy; served from multi-tier caches (Edge -> Origin Shield -> Regional Memcached -> Vitess `vttablet`).
- **View/Like Counters:** Never `UPDATE videos SET views = views + 1 WHERE id = X` on the hot row. Instead, use **sharded counters** (e.g., 100–1,000 sub-shards per hot `video_id`) or streaming log aggregation flushed in batches.

---

## 5. High-Level Architecture & Spike Flow

```mermaid
flowchart LR
    V[100k req/s Flash Crowd] --> EDGE[100 Edge PoPs: Single-Flight]
    EDGE -->|50 req/s| SH[10 Origin Shields: Single-Flight]
    SH -->|5 req/s| OR[Origin Storage / Metadata]
    V -->|Writes: Views/Comments| Q[Kafka / Log Buffer]
    Q --> SHC[Sharded Counters]
    SHC --> VT[Vitess: vttablet Pool + Row Limiter]
```

**Legend:** Read spikes are collapsed by two-tier single-flight coalescing (`EDGE` -> `SH`). Write spikes (views, likes) are buffered in `Q` and aggregated into `SHC` before hitting `VT` (`vttablet` connection pool).

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Single-Flight Request Coalescing & Stale-While-Revalidate
- **Single-Flight (Collapsed Forwarding):** When 1,000 requests for `/segment_42.m4s` arrive at an Edge PoP during a cache miss, only **1** upstream request is dispatched; the other 999 await its in-flight future and share the response bytes.
- **Stale-While-Revalidate (SWR):** Serve the slightly stale cached manifest/metadata immediately (`0 ms` wait) while 1 background thread refreshes it, completely eliminating TTL-expiry latency spikes.

### 6.2 Vitess Connection Pooling & Query Protection (**DOCUMENTED**)
- **DOCUMENTED (Vitess Docs):** Vitess sits in front of MySQL (`vttablet`) and provides:
  - **Connection Pooling:** Multiplexes tens of thousands of stateless app connections onto a small, bounded pool of MySQL connections (e.g., 100–500), preventing `max_connections` exhaustion.
  - **Hot-Row / Transaction Protection:** Enforces **query timeouts**, **max result-set row limits**, and **transaction pool limits** so a single runaway query or hot-row lock contention cannot starve the entire MySQL shard.

### 6.3 Sharded View Counters & Write Coalescing (**OUR DESIGN**)
- **Write Buffering:** View pings go to an append-only event log (Kafka/PubSub), are pre-aggregated in memory per edge/regional collector over a 5–10s window, and flushed as `views = views + delta` to randomly chosen counter shards `(video_id, shard_0..99)`.

### 6.4 Graceful Degradation Ladder (**OUR DESIGN** + **DOCUMENTED** SRE Principles)
When a viral spike pushes a region past capacity (**DOCUMENTED:** Google SRE Book Ch. 21 *Handling Overload*):
1. **Tier 0 (Normal):** Full playback, personalized Watch-Next, live comments, real-time view counts.
2. **Tier 1 (10x Spike):** Serve cached Watch-Next slates; increase metadata cache TTLs from 30s to 5m; batch view flushes.
3. **Tier 2 (50x Spike):** Shed non-critical features—disable live comment posting/sorting, freeze displayed view counts, serve anonymous trending Watch-Next.
4. **Tier 3 (100x Emergency):** Prioritize **video segment delivery** (`200 OK`) above everything else; drop auxiliary APIs at GFE/gateway.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x:** Standard Edge + Origin Shield + Vitess read replicas.
- **10x:** Hot-key detection promotes viral `video_id` into gateway L1 RAM; Vitess read-only replicas absorb metadata misses.
- **100x:** Edge PoPs lock hot segments in RAM (bypassing LRU eviction by long-tail content); Origin Shields absorb 99.99% of misses; auxiliary features shed.
- **Multi-Region:** Viral video chunks are proactively pushed/replicated to all continental Origin Shields before regional peaks hit.

---

## 8. Bottlenecks & Hot Spots

1. **LRU Cache Pollution:** A viral spike causes millions of requests, but if the cache is shared naively, long-tail scans can evict hot segments (or vice versa). **Mitigation:** Segmented LRU (SLRU) or TinyLFU admission policy.
2. **Vitess `vttablet` Transaction Pool Exhaustion:** Long-running transactions holding locks on a hot row. **Mitigation:** Vitess strict transaction killer (`queryserver-config-transaction-timeout`) + moving hot counters out of synchronous MySQL transactions.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **Retry Storms:** **DOCUMENTED (Google SRE Book Ch. 22):** If clients retry failed requests aggressively without jitter or budgets, a brief 2-second blip becomes a self-inflicted 10x–100x sustained outage. **Mitigation:** Per-client retry budgets (stop retrying if >10% of requests are retries) + adaptive concurrency limits.
- **Cache Stampede on Deploy/Flush:** Never flush caches globally; use versioned keys and staggered TTLs (`TTL + random(0, 20%)`).

---

## 10. Failure Scenarios Table

| Failure | Impact | Mitigation |
| :--- | :--- | :--- |
| **Origin Shield Node Dies** | Cache misses spike to Origin | Consistent hashing routes to backup shield; single-flight limits origin burst |
| **Vitess Primary Shard Slow** | Metadata writes/reads stall | Shed writes, route reads to `replica`/`rdonly` tablets, serve stale cache |
| **Client Retry Storm** | 10x load on gateways | GFE/proxy rejects excess retries early (`503` + `Retry-After`) |
| **Hot-Key Redis Shard Saturated** | Metadata latency spikes | Replicate hot key to gateway L1 RAM with 5s TTL |

---

## 11. Consistency & Correctness Choices

- **Metadata & Counters:** Eventual consistency (seconds to minutes) is explicitly traded for $O(1)$ origin load during 100x spikes.
- **Strong Consistency Reserved For:** Billing/Super Chats, creator video deletion/privacy toggles (must propagate rapidly via cache invalidation).

---

## 12. Security & Abuse Prevention

- **DDoS Masquerading as Viral Spike:** Distinguish real viewers (valid playback telemetry, diverse ASNs/cookies) from botnets at GFE/Edge; challenge or tarpit abusive IPs before they reach Origin Shield.

---

## 13. Observability & SLOs

- **Key Signals:** Origin Shield hit ratio (`> 99.9%` during spike), Vitess `vttablet` queue wait time, retry ratio (`< 5%`), and feature-shedding tier status.

---

## 14. Cost & Efficiency

- **Shedding Saves Money & Uptime:** Dropping heavy ML recommendations and live comments during a 100x spike cuts compute/DB cost by >80% while keeping core video playback 100% available.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why Chosen |
| :--- | :--- | :--- |
| **Two-Tier Single-Flight** | Direct Edge-to-Origin | Without Origin Shield, 100+ PoPs still create 100x origin misses |
| **Sharded Async Counters** | Synchronous `UPDATE` | Synchronous row locks serialize at ~1k–5k TPS and crash MySQL |
| **Feature Shedding** | Auto-scaling everything 100x | Provisioning 100x DB capacity for rare spikes is economically impossible |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What if a viral video is deleted by the creator (or DMCA'd) while cached across 100 Edge PoPs with a 1-hour TTL?</summary>

Maintain an asynchronous **cache-invalidation / purge pub-sub** channel from the control plane to all Edge PoPs and Origin Shields for `DELETE` / `PRIVATE` events, plus a lightweight `video_status` check on manifest/playback authorization so deleted videos stop playing within seconds even if media chunks remain in edge RAM.
</details>

<details>
<summary>2. How does single-flight coalescing fail if the 1 in-flight origin request hangs for 30 seconds?</summary>

All 1,000 waiting requests would stall for 30s! **Fix:** Set a strict upstream timeout (e.g., `2s`), use **hedged requests** (fire a second request to a backup shield if the first takes >200ms), and limit max waiters per single-flight key.
</details>

<details>
<summary>3. Why does Vitess help during a spike if MySQL underneath still has the same disk IOPS?</summary>

**DOCUMENTED (Vitess Docs):** Without Vitess, 10,000 app servers opening connections exhaust MySQL's `max_connections` and cause context-switch thrashing. Vitess's `vttablet` pools connections, deduplicates/limits queries, enforces timeouts, and routes read-only traffic to replicas—keeping MySQL in its optimal concurrency sweet spot.
</details>

<details>
<summary>4. How do you prevent a retry storm from turning a 5-second network blip into a 2-hour outage?</summary>

**DOCUMENTED (Google SRE Book Ch. 22):** Combine (1) exponential backoff with full jitter, (2) per-client **retry budgets** (e.g., max 10% retries), (3) **server-side load shedding** that fails fast (`< 1 ms`) when overloaded, and (4) **no retries across multiple layers** (retry only at the outermost client or gateway, never at every microservice hop).
</details>

<details>
<summary>5. What happens if 100x traffic hits a brand-new video that hasn't been transcoded to all ABR rungs yet?</summary>

Serve the source/baseline 480p/720p rungs that finish first (progressive transcoding) while higher-res rungs (1080p/4K/AV1) are prioritized in the transcode queue based on real-time view velocity.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "We just put a CDN in front and auto-scale the database." (Ignores cache stampedes on miss, retry storms, MySQL connection exhaustion, and hot-row lock contention.)
- **Strong Answer:** Traces the exact **5,000 -> 5.0 req/s** compression via **two-tier single-flight coalescing + SWR**, explains **Vitess `vttablet` pooling/timeouts**, **sharded async counters**, **retry budgets**, and a concrete **4-tier graceful degradation ladder**.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:** Vitess `vttablet` connection pooling, query timeouts, and row limits (`vitess.io/docs/`). Overload handling, retry storms, and cascading failure mitigations (Google SRE Book Ch. 21 & 22).
- **INFERRED:** Multi-tier Edge + Origin Shield collapsed forwarding and sharded/buffered view counting for viral hot keys.
- **OUR DESIGN:** Deterministic spike simulation (`5,000` -> `50.0` -> `5.0 req/s`, `simulation, illustrative`), 4-tier graceful degradation ladder, and Vitess + Kafka write-buffering integration.

---

## 19. Sources & Further Reading
- Google SRE Book — *Handling Overload (Ch. 21)*: https://sre.google/sre-book/handling-overload/
- Google SRE Book — *Addressing Cascading Failures (Ch. 22)*: https://sre.google/sre-book/addressing-cascading-failures/
- Vitess Documentation — *Tablet & Connection Pooling*: https://vitess.io/docs/

---

**Navigation:** [Prev: Live Streaming and Premieres](./07-youtube-live-streaming-and-premieres.md) | [Module Index](./README.md) | [Next: Reliability and Global Routing](./09-youtube-reliability-and-global-routing.md)
