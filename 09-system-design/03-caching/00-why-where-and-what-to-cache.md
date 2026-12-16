# Why, Where, and What to Cache

> Caching trades a small amount of memory and controlled staleness for orders-of-magnitude lower latency and origin-database load—provided you cache the right working set at the right layer.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Beginner -> Intermediate |
| **Prerequisites** | [Data Storage Overview](../02-data-storage/README.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside: The Caching Hierarchy](#3-how-it-works-inside-the-caching-hierarchy)
4. [What to Cache & Cacheability Checklist](#4-what-to-cache--cacheability-checklist)
5. [Worked Math: Hit Ratio, Effective Latency & Working-Set Sizing](#5-worked-math-hit-ratio-effective-latency--working-set-sizing)
6. [Scaling Behaviour (1x -> 10x -> 100x)](#6-scaling-behaviour-1x---10x---100x)
7. [Failure Modes & Traffic Spike Behaviour](#7-failure-modes--traffic-spike-behaviour)
8. [Trade-Offs & Alternatives](#8-trade-offs--alternatives)
9. [When to Use (and When NOT to Use)](#9-when-to-use-and-when-not-to-use)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & Why It Exists

A **cache** is a high-speed, bounded-capacity data store positioned closer to the consumer than the authoritative system of record (origin database, object store, or compute service). It stores a subset of previously fetched or computed results so future requests for the same key can be served without repeating expensive I/O, network hops, or CPU work.

Caching exists for three structural reasons:
1. **Latency reduction:** Reading from local RAM (`~100 ns`–`0.1 ms`) or a same-AZ distributed cache (`~0.5–2 ms`) is **10x–500x faster** than a disk-backed relational query, cross-region RPC, or complex aggregation (`20–200 ms`).
2. **Throughput & cost amplification:** Databases are expensive to scale horizontally for writes and complex joins. Offloading `90%–99%` of reads to a cache lets a single primary database serve `10x–100x` more user traffic.
3. **Resilience under spikes:** A well-warmed cache absorbs viral read bursts without passing the spike to origin storage.

---

## 2. Intuition & Mental Model

Think of a chef's prep station:
- **Authoritative Pantry / Walk-in Freezer (Origin DB):** Holds every ingredient, durable and consistent, but takes a long walk to reach.
- **Prep Counter (Distributed L2 Cache — Redis/Valkey):** Holds the ingredients needed for tonight's dinner service. Fast to grab, shared by all line cooks.
- **Knife-Hand Reach (L1 In-Process Cache):** Salt and oil right next to the cutting board—zero walking, but private to one cook and tiny.

**Core invariants of caching:**
- **Locality of reference:** Real-world traffic is heavily skewed (often Zipfian)—a tiny fraction of keys receives the vast majority of reads.
- **Bounded capacity:** Because fast memory is expensive, caches must evict or expire entries; a cache is never the system of record.
- **Staleness budget:** Every cached copy introduces a window where it may lag behind the origin. Good cache design makes that window explicit and bounded.

---

## 3. How It Works Inside: The Caching Hierarchy

Requests pass through multiple caching tiers from the user's device down to the database storage engine. Each tier trades **closeness to the user** against **shared consistency and capacity**.

```mermaid
flowchart LR
    U["Client / Browser"] -->|"Cache-Control"| CDN["CDN / Edge PoP"]
    CDN -->|"Origin Miss"| GW["API Gateway / Edge"]
    GW --> L1["L1 App In-Memory"]
    L1 -->|"L1 Miss"| L2["L2 Distributed Cache (Redis/Valkey)"]
    L2 -->|"L2 Miss"| DB["Origin DB + Buffer Pool"]
```

*Legend: Requests short-circuit at the earliest tier with a fresh hit. Only misses propagate rightward toward the origin DB.*

| Tier | Typical Latency | Scope / Sharing | Typical Capacity | Primary Control Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **1. Browser / Client** | `0 ms` (memory/disk) | Single user/device | Tens–hundreds of MB | HTTP `Cache-Control`, `ETag`, `Expires` (RFC 9111) |
| **2. CDN (PoP)** | `5–30 ms` (edge RTT) | Regional users near PoP | TBs per PoP | `Cache-Control: s-maxage`, `Vary`, surrogate keys |
| **3. Edge / API Gateway** | `1–10 ms` | Edge region / PoP | GBs per edge cluster | Response cache, rate-limit counters, auth JWKS |
| **4. L1 App In-Memory** | `< 0.1 ms` | Single app process/pod | `100 MB–4 GB` per pod | Process heap (`Map`, Caffeine, Guava) + invalidation bus |
| **5. L2 Distributed Cache** | `0.5–2 ms` (same AZ) | All app pods in cluster | `10 GB–10+ TB` sharded | Redis / Valkey / Memcached clusters |
| **6. DB Buffer Pool** | `0.1–2 ms` (inside DB) | Single DB instance | `50%–80%` of DB RAM | InnoDB Buffer Pool / PostgreSQL `shared_buffers` |

> **Key architectural rule:** Never skip straight to L2 if L1 or CDN can absorb the read, and never put per-user private data in a shared CDN tier without proper `Vary` / `Cache-Control: private` isolation.

---

## 4. What to Cache & Cacheability Checklist

Not every piece of data benefits from caching. Caching highly mutable, unshared, or uncacheable payloads wastes RAM and creates invalidation bugs.

### Good Candidates vs. Poor Candidates

| Good Candidates | Poor Candidates |
| :--- | :--- |
| High read-to-write ratio (`>= 10:1`), e.g., product catalog, user profiles, config | Write-heavy or write-once logs/telemetry (`read:write <= 1:1`) |
| Expensive origin queries (multi-table joins, aggregations, ML feature vectors) | Trivially cheap primary-key lookups already served from DB buffer pool |
| Hot-key / skewed distributions (trending posts, viral video metadata) | Uniformly random, one-time access keys (zero reuse before eviction) |
| Static or semi-static assets (images, JS/CSS bundles, public API responses) | Strongly consistent financial balances or inventory decrement locks |

### Pre-Flight Cacheability Checklist
Before adding a cache layer for a keyspace, verify all five gates:
1. **Access skew / reuse:** Will the same key be read multiple times before it changes or is evicted?
2. **Staleness tolerance:** Can the product tolerate `T` seconds of staleness (or eventual consistency)? If zero staleness is required, you need synchronous invalidation/versioning or shouldn't cache at the app tier.
3. **Payload & cardinality fit:** Does `hot_working_set_keys × avg_value_bytes` fit comfortably in your memory budget with `20%–30%` headroom?
4. **Security & tenant isolation:** Are keys scoped by `tenant_id` / `user_id` / `auth_role` so private data never leaks across users?
5. **Failure blast radius:** If the cache is flushed or unavailable, can the origin survive—or do you have single-flight, rate limiting, and fallback?

---

## 5. Worked Math: Hit Ratio, Effective Latency & Working-Set Sizing

### 5.1 Effective Latency Formula

$$\text{Effective Latency} = H \times L_{\text{cache}} + (1 - H) \times L_{\text{origin}}$$

where $H$ is the cache hit ratio ($0 \le H \le 1$), $L_{\text{cache}}$ is cache hit latency, and $L_{\text{origin}}$ is origin miss latency (including cache fill overhead).

Assume $L_{\text{cache}} = 1.0\text{ ms}$ (same-AZ Redis/Valkey) and $L_{\text{origin}} = 50.0\text{ ms}$ (DB query + serialization):

| Hit Ratio ($H$) | Miss Ratio ($1 - H$) | Calculation | Effective Latency | Origin QPS Saved (at `10,000` req/s) |
| :--- | :--- | :--- | :--- | :--- |
| **`50%`** ($0.50$) | `50%` | $0.50(1.0) + 0.50(50.0)$ | **`25.5 ms`** | `5,000` req/s hit origin |
| **`90%`** ($0.90$) | `10%` | $0.90(1.0) + 0.10(50.0)$ | **`5.9 ms`** | `1,000` req/s hit origin |
| **`99%`** ($0.99$) | `1%` | $0.99(1.0) + 0.01(50.0)$ | **`1.49 ms`** | `100` req/s hit origin |

*Verified via Node.js `v24.11.1` calculation (`sdc_results.json`: `25.5`, `5.9`, `1.49`).*

Notice the non-linear payoff: moving from **`90%` to `99%`** hit ratio cuts **origin load by `10x`** (`1,000` -> `100` req/s) and cuts effective latency by **`~4x`** (`5.9 ms` -> `1.49 ms`). Conversely, a drop from `99%` to `90%` increases origin DB load by **`10x`**.

### 5.2 Working-Set Sizing & Zipf Access Patterns

You rarely need to cache `100%` of your database. Real-world workloads follow a **Zipfian distribution** where request probability for rank $r$ is proportional to $1 / r^\alpha$:

- **Illustrative sizing example:** Suppose a catalog has `100M` items (`1 KB` each = `100 GB` total), and `10%` of items (`10M` keys) represent the active daily working set.
  - Raw payload: $10^7 \times 1\text{ KB} \approx 10\text{ GB}$.
  - With Redis/Valkey key + metadata overhead (~`100 bytes/key` = `1 GB`) and `30%` fragmentation/spike headroom: $(10 + 1) \times 1.3 \approx \mathbf{14.3\text{ GB}}$ RAM.
- **Zipf simulation (`alpha = 0.99`, `simulation, illustrative`):** On a `1,000`-key universe with a cache capacity of only **`100` keys (`10%` of universe)** over `10,000` operations (`sdc_results.json`):
  - **LRU hit ratio:** `56.37%` (`0.5637`)
  - **LFU hit ratio:** `64.20%` (`0.642`)
  - When a `500`-key sequential scan interrupts traffic, LRU drops to `53.42%` while LFU holds `60.91%`.

---

## 6. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | What Holds | What Saturates First | Architectural Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | Single L2 node (`Redis/Valkey`) + DB buffer pool handle traffic easily. | Nothing; `< 20%` CPU and NIC utilization. | Standard Cache-Aside with jittered TTLs. |
| **10x (Growth / Campaign)** | L2 cache CPU/NIC still comfortable if sharded, **unless** a single hot key pins one shard. | **Single-shard NIC/CPU** on hot keys; origin DB connection pool on cache misses. | Add **L1 in-process cache** for top hot keys; add read replicas; enable **single-flight** coalescing. |
| **100x (Viral Spike / Flash Crowd)** | CDN + L1 absorb static/hot reads; uncached dynamic paths collapse. | **L2 network bandwidth**, **origin DB** (if hit ratio dips even `5%`), and **ephemeral ports**. | Push cacheability outward to **CDN/Edge**; serve **Stale-While-Revalidate / Stale-If-Error**; shed non-critical miss traffic. |

---

## 7. Failure Modes & Traffic Spike Behaviour

A cache does not just speed up normal traffic—it changes how systems fail under unexpected spikes. See [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md) for canonical definitions and mitigations.

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Cache Stampede** | Origin CPU `100%` right after a popular key expires. | Many concurrent requests miss the same key and all query the DB simultaneously. | Single-flight coalescing, distributed lease/lock, or XFetch early refresh. |
| **Hot-Key Breakdown** | One cache shard hits `100%` CPU/NIC while other shards are idle. | Celebrity/viral key hashes to a single L2 shard. | L1 in-process cache + short TTL, or key replication (`key#0..N`). |
| **Cache Penetration** | Persistent high DB QPS despite healthy cache hit ratio on valid keys. | Requests for non-existent IDs bypass the cache on every call. | Negative caching (short TTL) + Bloom filter pre-check. |
| **Cache Avalanche** | Sudden DB collapse across the entire keyspace. | Synchronized TTL expiry or total L2 cluster outage. | TTL jitter (`±20%`), multi-AZ replicas, circuit breaker + stale fallback. |

---

## 8. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Multi-tier Caching (CDN + L1 + L2)** | Lowest latency, absorbs `100x` spikes, protects origin | Complex invalidation across tiers, higher operational overhead | High-traffic consumer apps, global read-heavy workloads |
| **L2 Distributed Cache Only** | Simple mental model, shared consistency across app pods | Network hop (`~1 ms`) per read; hot keys can saturate one shard | Moderate scale (`< 50k` RPS/shard) with dynamic per-user data |
| **DB Read Replicas + Buffer Pool** | Zero cache-invalidation bugs, strong SQL semantics | Higher cost per QPS, slower than RAM cache for complex joins | Write-light SQL workloads where `5–15 ms` DB reads are acceptable |
| **Materialized Views / Precomputation** | Pre-joined results stored in DB/search index | Refresh lag, storage duplication | Complex analytics/reporting dashboards |

---

## 9. When to Use (and When NOT to Use)

**Use caching when:**
- Read traffic dominates (`>= 5:1` read:write) and follows skewed/Zipfian access.
- Origin latency or cost per query is high (joins, external APIs, ML inference).
- Brief staleness is acceptable or invalidation paths are well-defined.

**Do NOT use caching when:**
- Every request requires strict linearizability (e.g., bank ledger debit, seat reservation lock).
- Access pattern is uniform random with no key reuse (hit ratio `< 20%`—adds latency and complexity for no gain).
- Your origin DB already serves the entire working set from its buffer pool well within your latency SLA.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] If your cache hit ratio drops from 99% to 90%, why do DBAs panic even though 90% sounds high?</summary>

- **Concise Answer:** Because miss traffic—not hit traffic—is what hits the database. Dropping from `99%` to `90%` increases miss traffic from `1%` to `10%`, which is a **10x jump in origin DB load**.
- **Go Deeper:** Using our worked numbers (`1 ms` cache, `50 ms` origin), effective latency jumps from `1.49 ms` to `5.9 ms` (`~4x` worse), and at `100,000` RPS total, origin QPS jumps from `1,000` to `10,000` RPS—often enough to exhaust DB connection pools and trigger cascading timeouts.
- **Common Trap:** Reporting cache health by hit ratio alone instead of tracking **miss QPS** and **origin latency**.
</details>

<details>
<summary>2. [Intermediate] Why add an L1 in-process cache if you already have a fast Redis/Valkey L2 cluster?</summary>

- **Concise Answer:** L2 still pays a network round-trip, serialization cost, and single-shard throughput ceiling (`~100k` ops/s per core). L1 serves ultra-hot keys in `< 0.1 ms` with zero network I/O, protecting L2 shards from hot-key saturation.
- **Go Deeper:** L1 is private to each app pod, so it amplifies invalidation complexity—you either accept ultra-short L1 TTLs (`1–5 s`) or subscribe to an invalidation bus (Redis Pub/Sub or `CLIENT TRACKING`).
- **Common Trap:** Putting large or unbounded datasets in L1, causing JVM/Node.js GC pauses or OOM kills.
</details>

<details>
<summary>3. [Intermediate] When is caching in the DB buffer pool better than adding Redis?</summary>

- **Concise Answer:** When queries are simple primary-key/index lookups, the working set fits in DB RAM, and your DB CPU/connection count isn't the bottleneck.
- **Go Deeper:** Adding Redis introduces a second distributed system, serialization overhead, and cache-invalidation race conditions. Redis wins when you need to cache **expensive derived results** (multi-table joins, rendered HTML, external API responses) or scale reads far beyond what DB vertical scaling allows.
- **Common Trap:** Reflexively adding Redis in front of every table before profiling whether `shared_buffers` / InnoDB buffer pool already has a `99%` hit rate.
</details>

<details>
<summary>4. [Advanced] Your CDN hit ratio is 95%, yet a viral marketing link takes down your origin. How?</summary>

- **Concise Answer:** Cache-busting query parameters (e.g., `?utm_source=twitter&fbclid=...`) fragment the CDN cache key so every click looks like a unique miss, collapsing the CDN hit ratio for the viral URL to `0%`.
- **Go Deeper:** Additionally, if the viral link triggers `Set-Cookie` or `Authorization` headers, CDNs bypass caching by default. Mitigation requires stripping/ignoring marketing query parameters in the CDN cache key and enforcing `Vary` hygiene.
- **Common Trap:** Assuming a `95%` global CDN hit ratio protects against a specific viral path with unnormalized query strings.
</details>

<details>
<summary>5. [Curveball] You size Redis for the 10% hot working set, and hit ratio is 90%. Suddenly a batch job scans 100% of your 100M keys through the API. What happens?</summary>

- **Concise Answer:** Under LRU, the sequential scan pollutes the cache and evicts the `10%` hot working set, cratering hit ratio and causing an origin spike once normal traffic resumes.
- **Go Deeper:** In our Zipf simulation (`simulation, illustrative`), a `500`-key scan dropped LRU hit ratio from `56.37%` to `53.42%`; in production with large scans, LRU can drop far lower. Mitigations include **LFU / W-TinyLFU** eviction (which resists one-hit scans), bypassing the cache for batch/internal clients (`Cache-Control: no-store` or `X-Bypass-Cache`), or isolating batch traffic to a dedicated read replica.
- **Common Trap:** Assuming "more traffic = cache warms up faster" when the traffic is a one-time sequential scan.
</details>

---

## 11. Further Reading
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [Scaling Memcache at Facebook (NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
- [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md)

---

**Navigation:** [Prev: Data Storage](../02-data-storage/README.md) | [Module Index](./README.md) | [Next: Read Patterns](./01-read-patterns.md)
