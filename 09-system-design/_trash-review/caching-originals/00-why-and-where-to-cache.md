# Why & Where to Cache

> Caching trades a small amount of memory and bounded staleness to absorb read amplification, cut tail latency by orders of magnitude, and shield stateful origin databases from 10x–100x traffic spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Beginner |
| **Prerequisites** | [Numbers Every Engineer Should Know](../00-foundations/04-numbers-every-engineer-should-know.md), [Back-of-the-Envelope Estimation](../00-foundations/03-back-of-the-envelope-estimation.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Plain-English Definition:** Caching stores the result of an expensive computation or slow storage read in a faster, closer layer so future identical requests are served in microseconds or milliseconds instead of hitting the origin again.
- **Formal Precision:** A cache is a bounded-capacity associative store $C$ placed in front of a backing store $B$ that exploits **temporal locality** (recently accessed keys are likely to be accessed again soon) and **popularity skew** (a small fraction of keys accounts for the majority of reads, typically following a Zipfian distribution).
- **Why It Exists:**
  1. **Latency reduction:** Reading from local RAM (`~70–100 ns` DDR5) or a same-DC cache (`~500 us` RTT) is 10x–1,000x faster than executing a relational join on NVMe (`20–150 us` per random 4KB page) or crossing a transatlantic link (`~150 ms`).
  2. **Throughput amplification & cost control:** Stateless cache nodes scale horizontally far more cheaply than primary relational databases. A 95% cache hit rate reduces origin database QPS by 20x.
  3. **Spike absorption:** During viral events or flash crowds, traffic skews heavily toward a tiny set of hot objects. A properly layered cache absorbs 99%+ of that spike before it touches the database.

---

## 2. Intuition & Mental Model
- **Everyday Analogy:** Think of a reference desk vs. a personal notebook vs. a sticky note on your monitor.
  - **Sticky note on monitor (L1 In-Process Cache):** Instant (`< 1 us`), zero network hops, tiny capacity, private to you.
  - **Shared whiteboard in the room (L2 Distributed Cache — Redis/Valkey/Memcached):** Fast (`~500 us`), shared across all coworkers, medium capacity.
  - **Local branch library (CDN / Edge Cache):** Close to customers geographically (`1–20 ms`), absorbs static and public-cacheable reads before they reach your city.
  - **National archive (Origin Database):** Authoritative, durable, huge capacity, slow and expensive to query on every single question.
- **Core Invariant:** Every cache layer sits closer to the caller and farther from the source of truth. Moving left (closer to user) improves **latency and fan-out absorption**, while moving right (closer to DB) improves **freshness and shared hit rate**.

---

## 3. How It Works Inside

Requests traverse a **cache hierarchy**. A cache hit at any layer short-circuits the request and returns immediately without touching downstream layers.

```mermaid
flowchart LR
    U[Client / Browser] --> CDN[CDN / Edge PoP]
    CDN -->|Cache Miss| LB[API Gateway / LB]
    LB --> APP[App Server + L1 Cache]
    APP -->|L1 Miss| L2[L2 Distributed Cache: Redis / Valkey / Memcached]
    L2 -->|L2 Miss| DB[(Origin DB + Buffer Pool)]
```

*Legend: Request path from client through Browser/CDN, App L1, Distributed L2, and Origin DB Buffer Pool; each miss falls through to the next rightward layer.*

### The Six Caching Layers

| Layer | Typical Tech | Typical Latency | Shared Scope | Best Suited For |
| :--- | :--- | :--- | :--- | :--- |
| **1. Browser / Client** | HTTP `Cache-Control`, ETag, IndexedDB | `0 ms` (local) | Single user/device | Immutable assets, user profile prefs, offline state |
| **2. CDN (PoP)** | Cloudflare, CloudFront, Fastly | `1–20 ms` | Regional users | Images, video segments (HLS/DASH), public API JSON |
| **3. Edge / Reverse Proxy** | Varnish, Nginx, Envoy | `1–5 ms` | Cluster ingress | Micro-cached HTML/API responses (`1–10s` TTL), rate-limit state |
| **4. App L1 (In-Process)** | Caffeine, Guava, Go `sync.Map`/Ristretto | `100 ns–10 us` | Single app process | Hot config, feature flags, ultra-hot keys (`1–5s` TTL) |
| **5. Distributed L2** | Redis 8, Valkey, Memcached | `0.5–2 ms` | All app instances | Sessions, user timelines, computed objects, counters |
| **6. DB Buffer Pool** | PostgreSQL `shared_buffers`, InnoDB pool | `10–100 us` (RAM hit) | Single DB instance | Hot B-tree index pages and heap pages |

---

## 4. Worked Math / Estimation / Simulation

### A. Effective Hit-Rate Latency & Origin Load Math
Suppose an origin DB query takes `40 ms` at p95 and costs 1 DB connection slot. A distributed L2 cache hit takes `1 ms`.
- At **0% hit rate** (no cache), 10,000 QPS requires `10,000` DB QPS and `L = 10,000 * 0.040 = 400` concurrent DB connections (by Little's Law).
- At **95% hit rate**, only `5%` (`500` QPS) hits the DB:
  - Concurrent DB connections drop from `400` to `500 * 0.040 = 20`.
  - Average latency drops from `40 ms` to `0.95 * 1 ms + 0.05 * 40 ms = 2.95 ms` (a **13.5x speedup**).

### B. Zipfian Skew & 10% Cache Size Simulation
Real-world workloads rarely access keys uniformly; they follow a **Zipfian distribution** ($P(\text{rank } k) \propto 1/k^{\alpha}$). Even caching only **10% of the keyspace** yields dramatic hit rates as skew ($\alpha$) increases.

From `E:\Learning\SD-scratch\sim_results.json` (`zipf_lru_10pct_cache`, `"simulation, illustrative"`):

| Zipf Skew ($\alpha$) | Cache Size (% of Keyspace) | Policy | Simulated Hit Rate (`"simulation, illustrative"`) | Origin Load Reduction |
| :--- | :--- | :--- | :--- | :--- |
| `0.8` (moderate skew) | `10%` | LRU | `0.4318` (43.18%) | `1.76x` |
| `1.0` (classic web skew) | `10%` | LRU | `0.6672` (66.72%) | `3.00x` |
| `1.2` (heavy viral skew) | `10%` | LRU | `0.8581` (85.81%) | `7.05x` |

> **Takeaway:** A small cache (`10%` of total keys) is weak on uniform traffic (`10%` hit rate) but absorbs **66.72% to 85.81%** of traffic under Zipfian skew (`simulation, illustrative`).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x Load (Baseline):** A single Redis/Valkey primary + replica (`~100K` ops/sec) and standard DB buffer pool comfortably serve traffic.
- **10x Load:**
  - **What saturates first:** Network bandwidth or single-threaded Redis CPU on large payloads, plus DB connection pools during cold misses.
  - **Adaptation:** Offload static/public responses to **CDN/Edge** (`Cache-Control: s-maxage=60, stale-while-revalidate=30`), compress payloads, and shard L2 across multiple nodes.
- **100x Load:**
  - **What saturates first:** L2 network NICs and single-shard hot keys (e.g., a celebrity post hit at `500K` QPS).
  - **Adaptation:** Add **L1 in-process caching** (5–10s TTL) on app servers to absorb hot keys before they hit L2, enable **CDN request coalescing** at edge PoPs, and isolate cache tiers per workload so a noisy tenant cannot evict critical session data.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Cold Cache After Restart** | Origin DB CPU spikes 10x–20x, p99 latency jumps to seconds | L2 restarted empty; all reads miss simultaneously | Warm critical keys before shifting traffic; use persistent snapshots (RDB/AOF) or dual-write warm standby |
| **Flash Crowd on Uncached Path** | CDN/L2 bypassed; DB saturates | Query string variations (`?utm_source=...`) or `Cache-Control: no-store` bust cache keys | Strip tracking query params at CDN/edge; normalize cache keys |
| **L2 Cache Outage (Total Miss)** | Cascading failure into origin DB | App falls back to DB for 100% of traffic (`20x` sudden DB load) | Shed non-critical reads, serve stale L1 if available, rate-limit DB fallback per pod |
| **Network Partition to L2** | App threads block waiting on cache timeout | High cache client timeout (`> 500 ms`) exhausts app worker pool | Set aggressive cache timeouts (`5–20 ms`), use circuit breakers to fast-fail cache calls |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Browser / CDN Cache** | Zero origin compute; lowest user latency | Hardest to purge instantaneously; public/non-sensitive data only | Static assets, media segments, public read-heavy APIs |
| **L1 In-Process Cache** | Sub-microsecond; zero network hops; absorbs hot keys | Per-pod memory duplication; inconsistent across pods | Ultra-hot keys, feature flags, immutable lookup tables |
| **L2 Distributed Cache** | Shared hit rate across fleet; large aggregate RAM; rich data structures | Network hop (`0.5–2 ms`); hot-key bottleneck on single shard | User sessions, feeds, rate limiters, shared computed views |
| **DB Read Replicas (No App Cache)** | Strong schema/query flexibility; no extra cache invalidation code | Slower than RAM-only cache; expensive to scale for key-value lookups | Complex ad-hoc SQL filters that cannot be keyed cleanly |

---

## 8. When to Use (and When NOT to Use)
- **Use caching when:**
  - Read-to-write ratio is high (`>= 5:1`) or computation is expensive (joins, ML inference, LLM prompts).
  - Data exhibits Zipfian popularity skew or temporal locality.
  - Bounded staleness (milliseconds to minutes) is acceptable.
- **Do NOT use caching when:**
  - Data requires strict linearizable reads on every request (e.g., bank account balance before debit—though you can still cache metadata).
  - Keys are accessed once and never again (write-once/read-once streaming logs)—caching just burns RAM and CPU for zero hits.
  - Payload size is huge and network bandwidth to L2 is slower than local NVMe.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why have both an L1 in-process cache and an L2 distributed cache instead of just one?</summary>

- **Concise Answer:** L2 provides a high shared hit rate across all app servers, while L1 eliminates network hops and protects L2 from hot-key saturation.
- **Go Deeper:** In a 100-pod fleet, L2 holds gigabytes of shared state (`10M` keys). However, if one viral key receives `500K` QPS, a single Redis shard (`~100K` ops/sec) melts. Putting a `1–5s` TTL L1 cache in each pod's RAM reduces L2 traffic for that hot key to `100 pods / 5s = 20 QPS`.
- **Common Trap:** Storing large datasets in L1 across 100 pods, which multiplies RAM cost by 100x and causes severe cross-pod staleness.
</details>

<details>
<summary>2. [Basic] How does a 99% cache hit rate vs. a 90% hit rate affect the origin database?</summary>

- **Concise Answer:** Dropping from 99% to 90% hit rate increases origin database load by **10x** (from 1% miss rate to 10% miss rate).
- **Go Deeper:** Always reason in terms of **miss rate** (`1 - hit_rate`), not hit rate. If total traffic is `100,000` QPS, `99%` hit rate = `1,000` DB QPS; `90%` hit rate = `10,000` DB QPS. A small drop in cache efficiency can instantly overwhelm a DB sized for the steady-state miss rate.
- **Common Trap:** Sizing the origin database for average cache hit rate without headroom for a 5–10% hit-rate drop during deployments or evictions.
</details>

<details>
<summary>3. [Intermediate] What happens when your distributed L2 cache cluster suddenly restarts empty during peak traffic?</summary>

- **Concise Answer:** You experience a **cold-cache cascading failure**: 100% of reads miss and slam the origin database simultaneously, exhausting DB connections and CPU.
- **Go Deeper:** Mitigations include: (1) keeping DB capacity or read-replicas + circuit breakers/load shedding ready so the DB degrades gracefully instead of crashing; (2) pre-warming top-K keys from an access log or snapshot before routing traffic; (3) using `stale-while-revalidate` at the CDN/L1 layer to buy time.
- **Common Trap:** Assuming auto-scaling the DB will save you—RDS/database replicas take minutes to provision, whereas a cold-cache spike kills the DB in seconds.
</details>

<details>
<summary>4. [Intermediate] Where should you cache personalized vs. public data in a multi-layer architecture?</summary>

- **Concise Answer:** Public data belongs in **CDN/Edge** (`Cache-Control: public, s-maxage=...`), while personalized data belongs in **L2 Distributed Cache** (or Browser `private` cache) keyed by `user_id`.
- **Go Deeper:** Never cache personalized responses at a shared CDN/Edge without `Vary` or strict key isolation, or you risk cross-user data leaks. For semi-personalized feeds (e.g., "Top news in US-East"), segment by coarse bucket (`region`) at the CDN and hydrate user-specific flags (likes/bookmarks) from L2.
- **Common Trap:** Putting `Set-Cookie` or `Authorization` headers on CDN-cached responses without stripping them or separating endpoints.
</details>

<details>
<summary>5. [Advanced / Spike] During a 100x viral traffic spike, a CDN is returning 504s even though static assets are cached. Why?</summary>

- **Concise Answer:** Either cache-busting query parameters are bypassing the CDN cache key, or the origin is overwhelmed by uncoalesced misses on a single newly published object.
- **Go Deeper:** Marketing links often append unique tracking params (`?fbclid=...`, `?ref=...`), turning 1 object into millions of distinct cache keys (`0%` hit rate). Alternatively, if `Cache-Control` is missing or `Vary: *` is set, the CDN forwards all 100x traffic to origin. Fix by normalizing cache keys (allowlisting query params) and enabling **origin shield / request collapsing** at the CDN.
- **Common Trap:** Blaming CDN capacity instead of inspecting the **cache key cardinality** and `X-Cache: MISS` headers.
</details>

---

## 10. Further Reading
- [Latency Numbers & Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
- [MDN Web Docs — HTTP Caching (`Cache-Control`, `Vary`, `stale-while-revalidate`)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
- [Redis Documentation](https://redis.io/docs/latest/)

---

**Navigation:** [Prev Module: 02 Data Storage](../02-data-storage/README.md) | [Module Index](./README.md) | [Next: 01 Cache Patterns](./01-cache-patterns.md)
