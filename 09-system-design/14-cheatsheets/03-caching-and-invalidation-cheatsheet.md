# 03 — Caching & Invalidation Cheatsheet

> One-page reference for read/write patterns, Redis 8 / Valkey 9.2 eviction, TTL + jitter, canonical failure modes (Stampede, Breakdown, Penetration, Avalanche), and production monitoring.

---

## 1. Read & Write Patterns Comparison

| Pattern | Read Path | Write Path | Consistency | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Cache-Aside (Lazy)** | App checks cache -> on miss, reads DB -> populates cache | App writes DB -> deletes (invalidates) cache key | Eventual (brief stale window) | General-purpose read-heavy workloads ([01](../03-caching/01-read-patterns.md)) |
| **Read-Through** | Cache provider/proxy fetches DB on miss transparently | Same as Cache-Aside or Write-Through | Eventual | Standardized data-access layers ([01](../03-caching/01-read-patterns.md)) |
| **Refresh-Ahead** | Serve from cache; async refresh before TTL expires | Normal write + invalidate | Near-real-time | Predictable hot keys with expensive DB queries ([01](../03-caching/01-read-patterns.md)) |
| **Write-Through** | Read from cache | App writes cache -> cache sync-writes DB | Strong (cache & DB match) | Read-heavy + low write-latency tolerance ([02](../03-caching/02-write-patterns.md)) |
| **Write-Behind (Back)** | Read from cache | App writes cache -> async-batched flush to DB | Eventual (loss risk on crash) | Counters, likes, telemetry, high-write bursts ([02](../03-caching/02-write-patterns.md)) |
| **Write-Around** | Read from cache (miss loads from DB) | App writes DB directly, bypassing cache | Eventual | Write-once / rarely re-read data (logs, archives) ([02](../03-caching/02-write-patterns.md)) |

---

## 2. Caching Hierarchy Decision Tree

```mermaid
flowchart TD
    A["Need < 5 ms reads or DB offload?"] --> B{"Static / public asset?"}
    B -->|Yes| CDN["Edge CDN (CloudFront / Cloudflare)<br/>Cache-Control + Surrogate-Key"]
    B -->|No| C{"Per-pod hot key (< 100 MB)?"}
    C -->|Yes| L1["L1 In-Process Cache (W-TinyLFU / Caffeine)<br/>Short TTL (1-10 s)"]
    C -->|No| D{"Shared state / > 100 MB?"}
    D -->|Yes| R["L2 Distributed Cache (Redis 8 / Valkey 9.2)<br/>Cache-Aside + Single-Flight"]
    L1 --> R
```
*Legend: Combine L1 in-process cache (sub-microsecond, protects L2 from hot keys) with L2 Redis/Valkey for shared state ([00](../03-caching/00-why-where-and-what-to-cache.md), [11](../03-caching/11-local-distributed-and-multi-level-caches.md)).*

---

## 3. Eviction Policies (Redis 8 / Valkey 9.2) & TTL + Jitter

| Policy / Mechanism | How It Works | Use Case / Gotcha |
| :--- | :--- | :--- |
| **`allkeys-lru` / `allkeys-lfu`** | Sampled LRU (`maxmemory-samples=5`) or 8-bit Morris-counter LFU (`lfu-log-factor`, `lfu-decay-time`) across **all** keys | General cache (`lru`) or skewed Zipfian hot-key cache (`lfu`). Separate from queues/locks ([05](../03-caching/05-eviction-policies.md)). |
| **`volatile-lru` / `volatile-lfu` / `volatile-ttl`** | Evicts only keys with `EXPIRE` set (by LRU, LFU, or shortest remaining TTL) | Mixed instances; **gotcha:** behaves like `noeviction` (OOM errors) if no keys have a TTL. |
| **`allkeys-random` / `volatile-random`** | Uniformly random victim selection | Flat/uniform access patterns where tracking recency/frequency adds no value. |
| **`noeviction`** | Rejects memory-allocating writes with OOM error | Durable queues, distributed locks, or session stores where silent eviction is fatal. |
| **W-TinyLFU (L1)** | Count-Min Sketch admission filter + segmented LRU (e.g., Caffeine) | Best-in-class hit ratio for L1 in-process caches; scan-resistant ([06](../03-caching/06-lru-lfu-and-modern-admission-policies.md)). |
| **TTL + Jitter** | `TTL_base * (1 +/- rand(0, 0.2))` (e.g., `+/-10–20%`) | Desynchronizes batch-loaded expirations to prevent **Avalanche** ([03](../03-caching/03-ttl-expiry-and-jitter.md)). |
| **SWR / XFetch** | Soft TTL + async refresh (`SWR`), or probabilistic early refresh `ttl < -delta * beta * ln(rand())` | Eliminates blocking miss waves on warm hot keys ([08](../03-caching/08-stampede-and-breakdown-protection.md)). |

- **Tech Baseline (2026):** **Redis 8** (`AGPLv3`/`SSPLv1`/`RSALv2`, bundles JSON/TimeSeries/Vector Sets, `lazyfree-lazy-expire yes` + `UNLINK`) and **Valkey 9.2** (Linux Foundation BSD-3 fork, native `HOTKEYS` command). Single-node throughput: `~100K ops/s`, `< 1 ms` same-AZ RTT.

---

## 4. Canonical Failure Modes (10x–100x Traffic)

| Failure Mode | Precise Definition & Trigger | Blast Radius | Primary Defences |
| :--- | :--- | :--- | :--- |
| **Stampede (Dogpile)** | Many concurrent requests miss on the **same key** (cold start or expiry) without coalescing. | Origin DB CPU/connections spike for that key's query. | Per-pod **single-flight**, token-owned **distributed lock** + Lua CAD, **SWR**, **XFetch** ([08](../03-caching/08-stampede-and-breakdown-protection.md)). |
| **Breakdown** | A **single ultra-hot key** (celebrity, flash sale) expires or is evicted under heavy QPS. | Instantaneous origin saturation from one key. | Logical expiry + async refresh, **XFetch**, lease/token lock + bounded wait, **L1** fallback ([08](../03-caching/08-stampede-and-breakdown-protection.md)). |
| **Penetration** | Requests for **non-existent keys** (`id = -1`, random UUIDs) bypass cache on every call. | Wasted DB reads; negative-query IOPS saturation. | **Bloom/Cuckoo filter** (`~11.43 MB` / 10M keys at `1%` FP) + **negative cache** (`NULL` sentinel, `15–45 s` jittered TTL) + validation ([09](../03-caching/09-penetration-and-avalanche-defences.md)). |
| **Avalanche** | **Many distinct keys** expire at once (synchronized TTLs) or an **entire cache tier fails**. | Total origin collapse + cascading retry storms. | **TTL jitter** (`+/-20%`), staggered warm-up, **L1+L2**, **circuit breaker** + `stale-if-error` ([09](../03-caching/09-penetration-and-avalanche-defences.md)). |
| **Hot Keys / Big Keys** | Single key gets disproportionate QPS (**Hot**) or oversized payload `> 100 KB` (**Big**) on one shard. | Hit-path single-shard CPU/NIC saturation or `p99` stalls. | **Hot:** L1 cache + key splitting (`key#0..N`). **Big:** compress/chunk + `UNLINK` ([10](../03-caching/10-hot-keys-and-big-keys.md)). |

*(See [Cache Failure Modes Taxonomy](../03-caching/07-cache-failure-modes-taxonomy.md) for **Poisoning** and **Inconsistency**.)*

---

## 5. Monitoring & Quick Failure-Mode Checklist

| Signal | What to Watch | Action / Threshold |
| :--- | :--- | :--- |
| **Miss Ratio (`1 - hit_ratio`)** | Per-prefix miss rate (`99% -> 90%` hit = **10x DB load**) | Page if miss ratio doubles baseline or approaches DB capacity ([15](../03-caching/15-operations-and-observability.md)). |
| **Evictions & Memory** | `evicted_keys/s`, `used_memory / maxmemory`, `mem_fragmentation_ratio` | Keep `used_memory < 75%` (COW headroom); page if frag `> 1.5` or `< 1.0` (swap). |
| **Latency & Hot Keys** | `p99/p999` (`> 2–5 ms`), `SLOWLOG`, Valkey 9.2 `HOTKEYS` / `redis-cli --hotkeys` | Never leave `MONITOR` on in prod; promote hot keys to L1 or split keys. |
| **Circuit Breaker & Fail-Open** | Tight cache timeout (`5–20 ms`), CB open rate, DB bulkhead rejections | Always pair fail-open read caches with DB rate limits / concurrency bulkheads. |

- **Delete, don't update, on DB write:** Concurrent writes race and leave permanent stale data; invalidate (`DEL`/`UNLINK`) on write, or use versioned keys / CDC outbox ([04](../03-caching/04-invalidation-strategies.md)).
- **Explicit `maxmemory-policy`:** Never leave pure caches on default `noeviction`; never co-locate evictable cache keys with locks/queues.

---

**Navigation:** [Previous: 02 Database Selection Decision Tree](./02-database-selection-decision-tree.md) | [Module Index](./README.md) | [Next: 04 Distributed Systems & Consistency Cheatsheet](./04-distributed-systems-and-consistency-cheatsheet.md)
