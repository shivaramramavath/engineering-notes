# Eviction Policies

> When a finite-memory cache reaches capacity, eviction policies decide which keys to discard to keep hit ratios high without stalling writes or causing OOM crashes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Intermediate |
| **Prerequisites** | [01 — Cache Fundamentals](./00-why-where-and-what-to-cache.md), [04 — Invalidation Strategies](./04-invalidation-strategies.md) |
| **Time to Read** | 20–25 minutes |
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

An **eviction policy** is the deterministic or probabilistic rule a cache uses to reclaim memory when a write would push `used_memory` past `maxmemory`.

Because RAM is orders of magnitude smaller and more expensive than disk, a cache cannot retain every key indefinitely. Relying solely on **TTL (Time-To-Live)** expiration is not enough: a sudden burst of new keys or larger payloads can fill memory long before existing TTLs expire. Without a well-chosen eviction policy, a cache either:
- **Rejects writes** (`OOM command not allowed when used memory > 'maxmemory'`), breaking upstream services, or
- **Evicts hot keys**, collapsing hit ratios and triggering a downstream database stampede.

---

## 2. Intuition & Mental Model

Think of a restaurant kitchen's prep counter (RAM) versus its walk-in freezer (the database):
- **Recency (LRU)** keeps ingredients you just used on the counter.
- **Frequency (LFU)** keeps salt and oil on the counter even if you stepped away for five minutes, while kicking out a specialty spice used once.
- **TTL-based (`volatile-ttl`)** throws out whatever expires soonest.
- **No eviction (`noeviction`)** is a strict pantry: if the counter is full, the chef refuses to accept new deliveries rather than throwing anything away—essential when the "cache" is actually holding durable queues or sessions.

---

## 3. How It Works Inside

### 3.1 All 8 Redis `maxmemory-policy` Values

Per [Redis 8 / Valkey documentation](https://redis.io/docs/latest/operate/oss_and_stack/reference/eviction/) (documented behavior; not run against a live Redis daemon locally):

| Policy | Scope | Victim Selection Rule | Typical Use Case |
| :--- | :--- | :--- | :--- |
| `noeviction` | N/A | Returns errors on write commands that allocate memory (reads & `DEL` still work) | Queues, distributed locks, or primary stores where silent data loss is unacceptable |
| `allkeys-lru` | All keys | Approximated Least Recently Used across every key | General-purpose cache with power-law (Zipf) access and no strict TTL requirement |
| `allkeys-lfu` | All keys | Approximated Least Frequently Used across every key | Skewed workloads where long-lived hot items must survive one-off scans |
| `allkeys-random` | All keys | Uniformly random key | Flat/uniform access distributions where tracking recency/frequency adds no value |
| `volatile-lru` | Keys with an `EXPIRE` set | Approximated LRU among keys with a TTL | Mixed instance holding both permanent config keys and evictable cache keys |
| `volatile-lfu` | Keys with an `EXPIRE` set | Approximated LFU among keys with a TTL | Mixed instance where permanent keys must never be evicted, but hot TTL keys should stay |
| `volatile-random` | Keys with an `EXPIRE` set | Uniformly random among keys with a TTL | Mixed instance with uniform access across expirable keys |
| `volatile-ttl` | Keys with an `EXPIRE` set | Evicts keys with the shortest remaining TTL | Short-lived session/token caches where oldest-expiring data is least valuable |

> **Critical Gotcha:** If you configure `volatile-*` and none of your keys have a TTL set (or all TTL keys have already been evicted), `volatile-*` behaves identically to `noeviction` and starts failing writes.

### 3.2 Redis Approximated LRU & LFU Internals

True global LRU requires a doubly linked list across every key, adding 16 bytes of pointer overhead per key and lock/pointer-chasing overhead. Redis instead stores a **24-bit clock/counter field** inside every `redisObject` header (`lru` field) and runs **sampled eviction**:

```mermaid
flowchart LR
    W["Write > maxmemory"] --> C{"Policy?"}
    C -->|noeviction| ERR["Return OOM Error"]
    C -->|allkeys / volatile| S["Sample N=5 random keys\n(maxmemory-samples)"]
    S --> P["Insert into 16-entry\neviction pool"]
    P --> E["Evict lowest score\n(oldest idle or lowest freq)"]
    E --> M{"used_memory <= maxmemory?"}
    M -->|No| S
    M -->|Yes| OK["Execute Write"]
```

*Legend: Redis eviction loop triggered inline on memory-allocating writes.*

- **Approximated LRU (`maxmemory-samples=5`):** On eviction, Redis samples `N` random keys (default `5`), compares their idle time against a small 16-entry sorted eviction pool, and evicts the key with the longest idle time. Increasing `maxmemory-samples` to `10` closely approximates true LRU at slightly higher CPU cost per eviction.
- **Approximated LFU (Morris Counter + Decay):** Documented in Redis 8 / Valkey 9.2 docs, LFU repurposes the 24-bit `lru` field into:
  - **16 bits:** Last decrement timestamp (in minutes).
  - **8 bits:** Logarithmic frequency counter (`0` to `255`), initialized to `5` on new keys so fresh keys aren't immediately evicted.
  - **`lfu-log-factor` (default `10`):** Controls how fast the 8-bit counter saturates. With factor `10`, reaching counter `255` takes ~1 million hits; with `0`, it saturates at 255 hits.
  - **`lfu-decay-time` (default `1` minute):** Every `lfu-decay-time` minutes of inactivity, the counter is halved (if > 10) or decremented by 1, preventing once-popular keys from squatting in RAM forever (`0` disables decay).

### 3.3 Separating Queues & Sessions into Dedicated Instances

Never co-locate **evictable cache keys** with **sessions, rate-limit counters, distributed locks, or job queues** on the same Redis instance:
- If you use `allkeys-*`, a cache fill-up silently evicts active user sessions or in-flight queue jobs.
- If you use `volatile-*` without TTLs on queues, cache keys can exhaust memory or queues can block cache writes.
- **Rule:** Run dedicated Redis instances (or clusters) per workload class:
  1. **Cache tier:** `allkeys-lfu` or `allkeys-lru` (eviction is normal and expected).
  2. **Session / Auth / Queue tier:** `noeviction` + persistence (`AOF` / replication) + capacity alerts at 70% memory.

### 3.4 Memcached Slab Allocator & `slab_automove`

Memcached avoids heap fragmentation (`malloc`/`free` overhead) by pre-allocating memory into **1 MB pages** divided into **slab classes** of fixed chunk sizes (e.g., 96 B, 120 B, 152 B, ..., up to 1 MB, growing by a factor of `1.25x`).
- **Slab Calcification:** If your workload initially writes 200 B objects (filling Slab Class 5) and later shifts to 2 KB objects (Slab Class 14), Slab Class 5 retains all its 1 MB pages while Slab Class 14 starves and evicts hot 2 KB items prematurely.
- **`slab_automove`:** Modern Memcached (`-o slab_automove=1` or `2`) detects slab classes with high eviction rates and zero-hit pages, automatically reassigning 1 MB pages from idle slab classes to pressured ones.

### 3.5 Monitoring Evictions

Track these metrics continuously:
- **`evicted_keys` (rate/sec):** Zero is normal if `maxmemory` exceeds working set; a sudden spike indicates working-set growth, payload bloat, or a scan workload.
- **`keyspace_hits / (keyspace_hits + keyspace_misses)`:** If hit ratio drops simultaneously with rising `evicted_keys`, the cache is **thrashing** (evicting hot items before they are reused).
- **`used_memory / maxmemory` & `mem_fragmentation_ratio`:** Fragmentation `> 1.5` means the OS allocator (`jemalloc`) holds freed pages that aren't returned; `< 1.0` means the process is swapping to disk (catastrophic latency).

---

## 4. Worked Math / Estimation / Simulation

Suppose a Redis cache instance has `maxmemory = 16 GiB` (`16 * 1024 = 16,384 MiB`), leaving `~20%` headroom for replication buffers and fragmentation (`~13,100 MiB` usable for keys).
- **Average item size** (key + value + Redis `robj`/dict overhead ~96 B): `1 KiB` total.
- **Capacity:** `13,100 MiB * 1,024 KiB/MiB ≈ 13.4 million keys`.
- **Steady-state working set:** `10 million` active keys (`75%` utilization -> `0` evictions).
- **10x new-key ingestion spike:** A batch job or viral event introduces `500,000` new unique keys/minute.
  - Free headroom (`3.4M` keys) fills in `3.4M / 0.5M = 6.8 minutes`.
  - After 6.8 minutes, Redis enters continuous eviction at `~8,333 evictions/sec`.
  - Under `allkeys-lru`, a sequential scan of 500k keys/min flushes `3.4M` warm keys in ~7 minutes; under `allkeys-lfu`, new keys start at counter `5` and are evicted first unless accessed repeatedly, protecting the hot working set.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | Memory & Eviction Behaviour | Architectural Adaptation |
| :--- | :--- | :--- |
| **1x (Baseline)** | Working set fits in `70%` of `maxmemory`; `evicted_keys ≈ 0`. | Single primary + replica; `allkeys-lru` or `allkeys-lfu`. |
| **10x Spike** | New unique keys or payload growth push `used_memory` to `100%`; `evicted_keys` climbs linearly with write rate. | Switch from `allkeys-lru` to `allkeys-lfu` if scans pollute cache; scale out horizontally via Redis Cluster sharding. |
| **100x Spike** | Single-threaded Redis CPU saturates on eviction sampling + network I/O; hit ratio collapses; DB melts from miss amplification. | Multi-shard cluster + local L1 cache in app tier + admission filter / negative caching to stop one-hit wonders from entering L2. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Cache Thrashing (100x working set)** | `evicted_keys/s` equals `set_ops/s`; hit ratio plunges `< 20%` | Working set exceeds `maxmemory`; items evicted before second access | Increase shard count/RAM, compress values, or use LFU / admission control |
| **Scan Pollution under LRU** | Hit ratio drops sharply after a batch export or crawler | One-time sequential reads push hot keys out of LRU tail | Switch to `allkeys-lfu` or W-TinyLFU (L1); bypass cache for batch jobs |
| **Co-located Queue OOM / Silent Loss** | Jobs vanish (`allkeys-*`) or cache writes fail (`noeviction`) | Cache and queue/session data share one Redis `maxmemory` pool | Isolate queues/sessions into dedicated `noeviction` instances |
| **Memcached Slab Calcification** | High evictions despite `40%` free RAM overall | Object sizes shifted; old slab classes hoard 1 MB pages | Enable `slab_automove=1` (or `2` aggressive) |
| **`volatile-*` Deadlock** | `OOM command not allowed` despite `volatile-lru` | Keys written without `EXPIRE`; zero eligible victims exist | Audit `TTL` on all writes or switch cache tier to `allkeys-*` |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **`allkeys-lru`** | Simple, adapts fast to shifting hot sets | Vulnerable to scan pollution | Recency-dominated workloads (news feeds, timelines) |
| **`allkeys-lfu`** | Scan-resistant; protects long-term hot keys | Slower to adapt if `lfu-decay-time` is too high | Power-law / Zipf workloads (product catalogs, profiles) |
| **`volatile-ttl`** | Predictable expiry ordering | Fails writes if non-TTL keys fill RAM | Ephemeral token/OTP caches with strict TTLs |
| **`noeviction`** | Zero silent data loss | Rejects writes at `maxmemory` | Queues, locks, rate limiters, sessions |

---

## 8. When to Use (and When NOT to Use)

- **Use `allkeys-lfu`** for read-heavy, skewed caches where a core set of popular items must survive traffic scans.
- **Use `allkeys-lru`** when popularity shifts rapidly over minutes (e.g., breaking news, live sports).
- **Use `noeviction`** for any state that cannot be reconstructed from a database (queues, sessions, locks).
- **Do NOT use `volatile-*`** unless you explicitly mix permanent keys and expirable keys in one instance *and* monitor non-expiring memory usage.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What happens if you set Redis to volatile-lru and forget to attach a TTL to your keys?</summary>

- **Concise Answer:** Redis cannot evict keys without an `EXPIRE` set, so `volatile-lru` effectively degrades into `noeviction` and returns OOM errors on writes once `maxmemory` is reached.
- **Go Deeper:** Even if *some* keys have TTLs, once those are evicted, the remaining permanent keys will fill `maxmemory` and block all further writes.
- **Common Trap:** Assuming `volatile-lru` falls back to evicting non-TTL keys when no TTL keys remain—it does not.
</details>

<details>
<summary>2. [Intermediate] Why does Redis use approximated LRU instead of a true doubly linked list?</summary>

- **Concise Answer:** A true doubly linked list requires two 8-byte pointers (`prev` and `next`) per key (16 bytes overhead) plus pointer updates on every read. Redis instead stores a 24-bit clock in each `redisObject` and samples `maxmemory-samples` (default `5`) keys on eviction.
- **Go Deeper:** With `maxmemory-samples=5` and a 16-entry eviction pool, approximated LRU achieves accuracy within a few percent of true LRU while saving ~160 MB per 10 million keys.
- **Common Trap:** Thinking `maxmemory-samples=5` means Redis only ever checks 5 keys total; it maintains a persistent 16-entry candidate pool across samples.
</details>

<details>
<summary>3. [Intermediate] How does Redis LFU prevent a key that was viral last month from staying in memory forever?</summary>

- **Concise Answer:** Redis LFU pairs its 8-bit logarithmic counter with a 16-bit timestamp and `lfu-decay-time` (default `1` minute), decrementing/halving inactive counters over time.
- **Go Deeper:** When a key is accessed or sampled for eviction, Redis checks elapsed minutes since its last decrement and reduces the counter accordingly. Setting `lfu-decay-time 0` disables decay.
- **Common Trap:** Assuming LFU is a raw integer hit count—an 8-bit raw counter would overflow at 255 in milliseconds on a hot key; Redis uses a probabilistic Morris counter tuned by `lfu-log-factor`.
</details>

<details>
<summary>4. [Advanced] Your Memcached cluster has 35% free memory, yet eviction rates are spiking and hit ratio is falling. Why?</summary>

- **Concise Answer:** Slab calcification. Memcached pre-allocates 1 MB pages to fixed-size slab classes, and if your payload sizes shifted, old slab classes hold unused/cold pages while the new size's slab class is starved.
- **Go Deeper:** Enable `slab_automove=1` (or `2` for aggressive page reassignment) so Memcached moves 1 MB pages from idle slab classes to pressured ones, or restart nodes in a rolling fashion.
- **Common Trap:** Blaming network saturation or key TTLs when the actual issue is per-slab memory partitioning.
</details>

<details>
<summary>5. [Advanced] Under a 100x crawler/scan spike, why does allkeys-lfu outperform allkeys-lru, and where does LFU still struggle?</summary>

- **Concise Answer:** `allkeys-lfu` initializes new keys at counter `5` and requires multiple hits to climb, so one-hit scan keys are evicted before entrenched hot keys (`counter > 20`). However, LFU struggles if a *new* legitimate viral item appears and gets evicted before accumulating enough hits (cold-start starvation), or if a bursty workload shifts faster than `lfu-decay-time`.
- **Go Deeper:** Modern in-process caches like Caffeine solve both using **W-TinyLFU** (a small LRU admission window + Count-Min Sketch frequency filter + Segmented LRU main space).
- **Common Trap:** Treating LFU as strictly superior to LRU for every workload; rapidly shifting recency workloads (like live chat or breaking news) can suffer under slow-decaying LFU.
</details>

---

## 10. Further Reading
- [Redis Eviction Policies Documentation](https://redis.io/docs/latest/operate/oss_and_stack/reference/eviction/)
- [Memcached Slab Automove Documentation](https://github.com/memcached/memcached/wiki/ConfiguringServer#slab-automover)
- [06 — LRU, LFU & Modern Admission Policies](./06-lru-lfu-and-modern-admission-policies.md)

---

**Navigation:** [Prev: Invalidation Strategies](./04-invalidation-strategies.md) | [Module Index](./README.md) | [Next: LRU, LFU & Modern Admission Policies](./06-lru-lfu-and-modern-admission-policies.md)
