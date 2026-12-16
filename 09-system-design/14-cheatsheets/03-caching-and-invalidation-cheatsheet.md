# 03 — Caching & Invalidation Cheatsheet

> Read/write strategies, eviction policies, Redis 8 / Valkey baselines, and defenses against stampedes, penetration, and hot keys.

---

## 1. Caching Patterns Comparison

| Pattern | Read Path | Write Path | Consistency | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Cache-Aside (Lazy)** | App checks cache -> on miss, reads DB -> populates cache | App writes DB -> invalidates (deletes) cache key | Eventual (brief stale window) | General-purpose read-heavy workloads |
| **Read-Through** | Cache library/proxy fetches DB on miss transparently | Same as Cache-Aside or Write-Through | Eventual | Standardized data-access layers |
| **Write-Through** | Read from cache | App writes cache -> cache sync-writes DB | Strong (cache & DB match) | Read-heavy + low write-latency tolerance |
| **Write-Behind (Back)** | Read from cache | App writes cache -> cache async-batches to DB | Eventual (risk of data loss on crash) | Counters, likes, telemetry, high-write bursts |
| **Refresh-Ahead** | Serve from cache; async refresh before TTL expires | Normal write + invalidate | Near-real-time | Predictable hot keys with expensive DB queries |

---

## 2. Caching Decision Tree

```mermaid
flowchart TD
    A["Need < 5 ms reads or DB offload?"] --> B{"Static / public asset?"}
    B -->|Yes| CDN["Edge CDN (CloudFront / Cloudflare)<br/>Cache-Control + Surrogate-Key"]
    B -->|No| C{"Per-pod hot key (< 100 MB)?"}
    C -->|Yes| L1["L1 In-Process Cache (Caffeine / LRU)<br/>Short TTL (1-10 s)"]
    C -->|No| D{"Shared state / > 100 MB?"}
    D -->|Yes| R["L2 Distributed Cache (Redis 8 / Valkey)<br/>Cache-Aside + Singleflight"]
    L1 --> R
```
*Legend: Combine L1 in-process cache (sub-microsecond, protects L2 from hot keys) with L2 Redis/Valkey for shared state.*

---

## 3. Eviction Policies & Tech Baseline (2026)

| Policy | How It Works | Use Case |
| :--- | :--- | :--- |
| **LRU** (Least Recently Used) | Evicts oldest accessed key | General workloads; vulnerable to sequential-scan pollution |
| **LFU** (Least Frequently Used) | Evicts lowest access-count key | Skewed Zipfian distributions (celebrity/hot-item feeds) |
| **W-TinyLFU** (e.g., Caffeine) | Admission filter + segmented LRU | Best-in-class hit ratio for L1 in-process caches |
| **TTL + Jitter** | `TTL_base + rand(0, 0.2 * TTL_base)` | Prevents synchronized mass expiration |

- **Redis 8 / Valkey (2026):** Redis 8 is tri-licensed (`AGPLv3`, `SSPLv1`, `RSALv2`) and bundles JSON, Time Series, and vector sets; **Valkey** is the Linux Foundation BSD-3 fork. Single-node throughput: `~100K ops/s`, `< 1 ms` same-AZ RTT.

---

## 4. The 4 Classic Cache Failure Modes (10x–100x Traffic)

| Failure Mode | Cause | Impact Under 10x–100x Spike | Defense |
| :--- | :--- | :--- | :--- |
| **Cache Stampede (Dogpile)** | Hot key TTL expires; 10,000 concurrent requests miss & hit DB | DB CPU spikes to 100%, cascading timeout | **Singleflight** (coalesce misses), **probabilistic early expiration**, **stale-while-revalidate** |
| **Cache Penetration** | Requests for non-existent keys (`id = -1`) bypass cache every time | 100% of malicious/buggy spike hits DB | **Bloom Filter** in front of cache, or **cache null values** with short TTL (`30–60 s`) |
| **Cache Avalanche** | Whole Redis cluster restarts or 1M keys share exact same TTL | Entire read traffic slams DB at once | **Jittered TTLs**, multi-AZ replicas, L1 fallback, circuit breaker on DB |
| **Hot Key Saturation** | 1 celebrity key gets `500K QPS` on a single Redis shard (`100K` limit) | Single shard saturates NIC/CPU; tail latency explodes | **L1 in-process cache** (`1–5 s` TTL) + **key replication** (`key#0..N` across shards) |

---

## 5. Quick Failure-Mode Checklist
- **Updating cache instead of deleting on DB write?** Concurrent writes race and leave permanent stale data; **delete (invalidate)** on write, or use versioned keys.
- **No `maxmemory-policy` set?** Redis defaults to `noeviction` and fails all writes with OOM once full; set `allkeys-lru` or `allkeys-lfu` for pure caches.
- **Cold cache after deploy?** Warm critical keys from snapshot/replay or ramp traffic gradually via canary weights.

---

**Navigation:** [Previous: 02 Database Selection Decision Tree](./02-database-selection-decision-tree.md) | [Module Index](./README.md) | [Next: 04 Distributed Systems & Consistency Cheatsheet](./04-distributed-systems-and-consistency-cheatsheet.md)
