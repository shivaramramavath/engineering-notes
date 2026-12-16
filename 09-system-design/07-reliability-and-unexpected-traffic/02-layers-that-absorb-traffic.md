# Layers That Absorb Traffic (System Design Pattern)

> Never let a 100x spike reach your origin database; design concentric absorption rings—Edge/WAF, CDN, Origin Shield, L1/L2 Cache, and Async Queues—so each layer strips an order of magnitude of load.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability & Unexpected Traffic |
| **Level** | Intermediate |
| **Prerequisites** | [Anatomy of a Traffic Spike](./00-anatomy-of-a-traffic-spike.md), [Detecting Spikes Early](./01-detecting-spikes-early.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow](#4-step-by-step-flow)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem
Stateless compute tiers can scale horizontally, but **stateful origins** (primary relational databases, distributed locks, payment ledgers) scale much more slowly and expensively—often hitting a hard ceiling on IOPS, connection counts, or row-level locks. If a `100x` spike travels unfiltered from the internet all the way to the database, the database collapses first and takes every service down with it.

The solution is **defense-in-depth traffic absorption**: placing progressively cheaper, higher-concurrency layers in front of the origin so that only a tiny, smoothed fraction of requests ever reaches stateful storage.

---

## 2. Forces & Constraints
- **Cost & Capacity Asymmetry:** Serving a cached byte at a CDN edge PoP costs fractions of a penny and scales to `Tbps`; executing an uncached SQL join on a primary DB costs orders of magnitude more CPU and locks.
- **Freshness vs. Absorption:** Aggressive caching absorbs `99%` of read spikes, but stale data is unacceptable for inventory counts, balances, or auth revocations.
- **Read vs. Write Paths:** CDNs and Origin Shields absorb *reads*; **Async Queues** and **Write-Behind Buffers** absorb *writes* by decoupling ingestion from processing.
- **Cache Bypass Hazards:** Query-string cache busting (`?v=random`), `Cache-Control: no-cache`, or personalized cookies can punch holes straight through CDN and cache layers.

---

## 3. The Pattern & Diagram
Structure the architecture as **five concentric absorption layers**, ordered from highest capacity / lowest cost to lowest capacity / highest statefulness:

```mermaid
flowchart LR
    U["100x User Spike"] --> WAF["1. Edge / WAF / Anycast"]
    WAF -->|"Drop bots/DDoS"| Drop1["Blocked"]
    WAF --> CDN["2. CDN Edge PoPs (200+ cities)"]
    CDN -->|"90-99% Read Hits"| U
    CDN -->|"Cache Misses"| Shield["3. Origin Shield + Coalescing"]
    Shield -->|"Deduplicated Misses"| App["4. App + L1/L2 Cache (Redis/Local)"]
    App -->|"Writes / Async"| Q["5. Durable Queue (Kafka/SQS)"]
    Q -->|"Smoothed Rate"| DB["Origin DB"]
```

**Legend:** Each layer reduces concurrency before the next tier: WAF drops malicious floods, CDN absorbs static/public reads, Origin Shield collapses multi-PoP misses, L1/L2 caches absorb dynamic reads, and Queues smooth writes.

---

## 4. Step-by-Step Flow
1. **Layer 1 — Edge / Anycast / WAF:**
   - Terminates TLS close to the user, drops L3/L4 SYN floods via Anycast scrubbing, and blocks L7 bot floods using IP reputation, TLS fingerprinting, and edge rate limits.
2. **Layer 2 — CDN Edge PoPs:**
   - Serves static assets, media segments (HLS/DASH), and cacheable public API responses (`s-maxage`, `stale-while-revalidate`, `stale-if-error` per RFC 5861) across hundreds of global PoPs.
   - Even a `1–5 second` micro-cache (`Cache-Control: public, max-age=2`) collapses a `100,000 QPS` spike on a breaking-news endpoint down to `~1 QPS per PoP`.
3. **Layer 3 — Origin Shield (Tiered Caching & Coalescing):**
   - Without an Origin Shield, `200` CDN PoPs experiencing a simultaneous cache miss send `200` identical requests to origin.
   - An Origin Shield sits between edge PoPs and your origin, using collapsed forwarding / [request coalescing](../03-caching/08-stampede-and-breakdown-protection.md) to turn `200` PoP misses into **1** origin fetch.
4. **Layer 4 — Application L1 (In-Process) + L2 (Distributed Cache):**
   - **L1 (in-memory W-TinyLFU / LRU):** Zero network hops (`< 0.1 ms` lookup); absorbs extreme **hot keys** (`celebrity_profile`) that would otherwise saturate a single Redis shard's NIC.
   - **L2 (Redis 8 / Valkey 9.2 / Memcached):** Absorbs working-set dynamic reads (`~0.5–2 ms` same-AZ RTT) before hitting disk-backed databases, protected against **stampedes and breakdowns** via single-flight, token-owned distributed locks, or XFetch ([Why, Where, and What to Cache](../03-caching/00-why-where-and-what-to-cache.md), [Stampede & Breakdown Protection](../03-caching/08-stampede-and-breakdown-protection.md)).
5. **Layer 5 — Durable Queue / Log (Write Absorption):**
   - Accepts bursty writes (analytics events, notifications, order intake) at `100,000+ msg/s` into append-only logs (Kafka) and lets worker pools drain at a steady, DB-safe rate.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
Suppose an unshielded origin DB can sustain **1,000 QPS** max. Consider a **100x spike = 231,481 QPS** (from our `10M` DAU baseline `2,314.8` avg QPS in `E:\Learning\SD-scratch\sim_results.json`):

| Layer | Input QPS | Absorption Mechanism | Output QPS to Next Layer |
| :--- | :---: | :--- | :---: |
| **1. Edge / WAF** | `231,481` | Drops `20%` bot/scraper/invalid traffic | `185,185` |
| **2. CDN Edge (`200` PoPs)** | `185,185` | `95%` cache hit rate (public/micro-cached) | `9,259` |
| **3. Origin Shield** | `9,259` | Coalesces multi-PoP misses (`90%` reduction) | `926` |
| **4. L1 + L2 Cache** | `926` | `70%` hit rate on dynamic/session reads | `278` |
| **5. Async Queue (Writes)** | `278` | `50%` writes offloaded; drained at steady rate | **`139` sync DB QPS** |

- **Under 10x Load (`23,148 QPS`):** Origin DB sees only `~14 QPS` sync load—completely insulated.
- **Under 100x Load (`231,481 QPS`):** Origin DB sees `~139 QPS` (well below its `1,000 QPS` ceiling).
- **Zipf Cache Effect (from `sim_results.json`, `simulation, illustrative`):** For `10,000` items with a `10%` cache (`1,000` items), an LRU cache achieves **`43.18%`** hit rate at `alpha=0.8`, **`66.72%`** at `alpha=1.0`, and **`85.81%`** at `alpha=1.2`—meaning the more viral/skewed the spike (`alpha >= 1.2`), the higher the cache absorption!

---

## 6. Where It Breaks
- **Uncacheable Personalized Traffic:** If every request carries a unique `Authorization` header or `Cookie` and the CDN is configured to `Vary: Cookie` or bypass cache on cookies, Layer 2 & 3 absorption drops to `0%`.
- **Cold Cache After Deploy or Flush (Cache Avalanche):** Flushing Redis or deploying empty L1 caches during peak traffic sends `100%` of misses straight to the DB simultaneously. Prevent with staggered warm-up, jittered TTLs, and [Stampede & Breakdown Protection](../03-caching/08-stampede-and-breakdown-protection.md).
- **Synchronous Write-Heavy Spikes:** If `100x` traffic is `100%` synchronous writes requiring immediate strong consistency (e.g., seat booking), Layers 2–4 cannot absorb it; you must use [Virtual Waiting Rooms](./07-virtual-waiting-rooms-and-queueing-users.md) and [Load Shedding](./04-load-shedding-and-admission-control.md).

---

## 7. Variants & Combining with Other Patterns
- **Micro-Caching (`1–5s` TTL) + `stale-while-revalidate`:** Turns dynamic "near-real-time" endpoints (leaderboards, live scores, stock tickers) into CDN-absorbable traffic.
- **Combine with:** [Request Coalescing & Single-Flight](./03-request-coalescing-and-single-flight.md) and [Stampede & Breakdown Protection](../03-caching/08-stampede-and-breakdown-protection.md) at the Origin Shield and L2 cache layers, [Why, Where, and What to Cache](../03-caching/00-why-where-and-what-to-cache.md) for working-set sizing across tiers, and [Virtual Waiting Rooms](./07-virtual-waiting-rooms-and-queueing-users.md) for uncacheable write spikes.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Scaling Memcache at Facebook, Nishtala et al., NSDI 2013):** Facebook documents multi-tier caching, lease-based miss coalescing, and regional cache pools to protect MySQL shards from massive read fan-out.
- **DOCUMENTED (Netflix Open Connect):** Netflix places CDN appliances directly inside ISP networks to absorb massive video streaming bandwidth at the edge rather than traversing transit or origin infrastructure (`https://netflixtechblog.com/`).
- **INFERRED:** News sites during breaking events enable `1–10s` CDN micro-caching on their homepage APIs so millions of concurrent readers hit edge PoPs instead of CMS databases.

---

## 9. Interview Questions
<details>
<summary>1. Why isn't a CDN alone enough to protect your origin during a cache-miss spike?</summary>

A global CDN has `100–300+` independent edge PoPs. When a popular item's TTL expires (or a new viral URL is published), every PoP experiences a cache miss simultaneously and forwards a request to your origin. Adding an **Origin Shield** (tiered cache) collapses those `200+` PoP misses into `1` origin request.
</details>

<details>
<summary>2. How can you cache "real-time" data like a live election map or sports score without serving stale data for minutes?</summary>

Use **micro-caching** (`max-age=1` or `2` seconds) combined with `stale-while-revalidate=5`. Users see data that is at most 1–2 seconds old (imperceptible for a live scoreboard), while the origin only sees `1 req/sec` per Origin Shield instead of `100,000 req/sec`.
</details>

<details>
<summary>3. Your Redis L2 cache has plenty of memory, yet it is dropping packets during a viral event. Why?</summary>

**Single-key / single-shard NIC saturation.** A single hot key lives on one Redis shard (single-threaded command loop + single network interface). Even if the cluster has 50 shards, `100,000 QPS` to one key overwhelms that one shard. Fix it with an **L1 in-process cache** in your app servers (with a short `1–5s` TTL) or **key salting/replication**.
</details>

<details>
<summary>4. What happens if an attacker appends `?rand=981234` to every URL during a spike?</summary>

By default, many CDNs include query strings in the cache key, causing a `100%` cache miss rate (**cache-busting attack**). Mitigate by configuring CDN **cache-key normalization** to strip unknown/tracking query parameters and only include an explicit allowlist of parameters in the cache key.
</details>

<details>
<summary>5. When should you NOT put an async queue in front of your database?</summary>

When the caller **synchronously requires the committed result** (e.g., user login, balance check before withdrawal, double-spend prevention) or when queue backlog latency would exceed the user's patience/SLA without a clear async UX (like "Order received, we'll email confirmation").
</details>

---

## 10. Further Reading
- [Why, Where, and What to Cache](../03-caching/00-why-where-and-what-to-cache.md)
- [Stampede & Breakdown Protection](../03-caching/08-stampede-and-breakdown-protection.md)
- [Scaling Memcache at Facebook (NSDI 2013)](https://research.facebook.com/publications/scaling-memcache-at-facebook/)
- [Prev: Detecting Spikes Early](./01-detecting-spikes-early.md) | [Next: Request Coalescing & Single-Flight](./03-request-coalescing-and-single-flight.md)

---

**Navigation:** [Prev: 01 Detecting Spikes Early](./01-detecting-spikes-early.md) | [Module Index](./README.md) | [Next: 03 Request Coalescing & Single-Flight](./03-request-coalescing-and-single-flight.md)
