# Eviction Policies

> When a cache reaches its memory ceiling, eviction policies—LRU, LFU, TTL, ARC, and W-TinyLFU—decide which keys survive and whether a single scan or viral spike wipes out your hot working set.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Intermediate |
| **Prerequisites** | [Why & Where to Cache](./00-why-and-where-to-cache.md), [Cache Patterns](./01-cache-patterns.md) |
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
- **Plain-English Definition:** An eviction policy is the rule a cache uses to choose which existing item to delete when memory is full and a new item arrives.
- **Formal Precision:** Given a finite cache capacity $M$ and a request stream $\sigma = (k_1, k_2, \dots)$, an online eviction algorithm decides on each miss which item(s) to evict (or whether to admit the incoming item) to maximize the **hit ratio** without knowing future requests (Bélády's optimal offline algorithm `MIN` is the theoretical upper bound).
- **Why It Exists:** Cache RAM is bounded and expensive. A poor eviction policy—like pure FIFO or unguarded LRU during a sequential scan—can drop your hit rate from `90%` to `10%`, causing a 9x surge in database load.

---

## 2. Intuition & Mental Model
- **LRU (Least Recently Used):** A stack of papers on your desk—every time you read a paper, you move it to the top. When the desk is full, you throw away the bottom paper. *Weakness:* If someone hands you 1,000 junk flyers (a sequential scan), they push all your important papers off the bottom!
- **LFU (Least Frequently Used):** A popularity leaderboard—each paper has a tally mark. You throw away the paper with the fewest tallies. *Weakness:* Yesterday's viral meme with 1,000,000 tallies squats on the desk forever, blocking today's trending topic.
- **TTL (Time-To-Live):** A freshness expiration date—milk expires after 7 days regardless of how popular it is.
- **ARC (Adaptive Replacement Cache):** Two desks—one for "seen once recently" and one for "seen multiple times." It automatically resizes the two desks based on which desk is missing more often.
- **W-TinyLFU (Window TinyLFU):** A bouncer at the club door. Newcomers wait in a tiny 1% **Window**; to enter the 99% **Main** room, the newcomer's estimated frequency (via a compact Count-Min Sketch) must beat the victim's frequency.

---

## 3. How It Works Inside

### W-TinyLFU Admission & Eviction Flow
W-TinyLFU (used in Java's **Caffeine** and Go's **Ristretto**) combines a small LRU admission window with a segmented LRU (SLRU) main cache gated by a **Count-Min Sketch** frequency filter.

```mermaid
flowchart LR
    REQ[New Item k] --> WIN[Window Cache: 1% LRU]
    WIN -->|Evicted from Window| FILT{TinyLFU Filter: freq_k > freq_victim?}
    FILT -->|Yes| MAIN[Main Cache: 99% SLRU]
    FILT -->|No| DROP[Discard k]
    MAIN -->|Evicted Victim| DROP
```

*Legend: W-TinyLFU absorbs bursty recency in the 1% Window and uses a compact Count-Min Sketch to block one-hit-wonder scans from polluting the 99% Main cache.*

### Classic Policies at a Glance
- **Exact LRU:** Hash map + doubly linked list (`O(1)` get/put). High pointer overhead (`~16–24` bytes/entry) and lock contention on every read.
- **Approximated LRU (Redis `allkeys-lru`):** Samples $N$ random keys (default `5–10`) and evicts the oldest among the sample. Zero doubly-linked-list pointer overhead; within ~1% of exact LRU hit rate.
- **Decaying LFU (Redis `allkeys-lfu`):** Stores an 8-bit logarithmic Morris counter + 16-bit last-decrement timestamp in the 24-bit `lru` field of each object. Periodically halves counters so old viral keys eventually decay.

---

## 4. Worked Math / Estimation / Simulation

### Memory Overhead: Exact LRU vs. Redis Approximated LRU (10M Keys)
Suppose you cache **10 million keys**, each with a `100-byte` payload.
- Raw data size: `10M * 100 B = 1.0 GB`.
- **Exact LRU** (doubly linked list `prev` + `next` 64-bit pointers + node wrapper): `~24 bytes/entry` extra = `240 MB` (**24% overhead**) just for eviction pointers, plus global mutex contention on every `GET`.
- **Redis Approximated LRU/LFU:** Reuses a **24-bit** field already inside the `robj` header = **`0 bytes` extra per-key pointer overhead**, and samples `5` random keys on eviction (`O(1)` without a global lock).

### Count-Min Sketch Sizing in W-TinyLFU
A Count-Min Sketch with `4` hash functions and `1M` 4-bit counters (halved periodically for aging) uses:
- `4 * 1,000,000 * 0.5 bytes = 2 MB` total RAM to track frequency across **millions** of distinct keys, preventing one-hit scans from evicting hot keys.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x Load:** Exact LRU or Redis `allkeys-lru` works well; working set fits comfortably in RAM.
- **10x Load:**
  - **What saturates first:** Global LRU lock contention in multi-threaded in-process caches (Go/JVM), or cache pollution from batch/crawler scans.
  - **Adaptation:** Switch in-process caches to **striped/batched ring buffers + W-TinyLFU** (Caffeine/Ristretto); in Redis, tune `maxmemory-samples 10` or switch to `allkeys-lfu`.
- **100x Load:**
  - **What saturates first:** Memory bandwidth and eviction storms when a sudden keyspace expansion triggers continuous synchronous evictions on the write path.
  - **Adaptation:** Partition caches by **workload class** (sessions vs. catalog vs. negative-cache) so a 100x burst in one keyspace cannot evict another's working set, and pre-evict asynchronously below `90%` memory watermark.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Scan Pollution (Batch / Bot)** | Hit rate collapses from `85%` to `< 20%` during crawler spike | Pure LRU admits every one-hit key and evicts hot items | Use **W-TinyLFU** or **ARC** (scan-resistant) instead of pure LRU |
| **Stale LFU Squatting** | New viral item constantly evicted while old dead item stays cached | Naive LFU without frequency decay | Use **aging/decaying LFU** (Redis `lfu-decay-time`) or W-TinyLFU periodic halving |
| **TTL-Only Memory Exhaustion (OOM)** | Cache crashes with `OOM` during traffic spike | Policy set to `noeviction` or `volatile-lru` while keys lack TTLs | Always set a fallback eviction policy (`allkeys-lru` / `allkeys-lfu`) for pure caches |
| **Eviction Storm / CPU Spike** | Latency jumps 10x when memory hits `100%` | Synchronous eviction of many expired/large keys on every `SET` | Set `maxmemory` with 10–15% headroom; enable lazy/async freeing (`lazyfree-lazy-eviction`) |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **LRU (Exact / Sampled)** | Simple, fast, adapts instantly to sudden recency shifts | Vulnerable to sequential scan pollution | General web caching with strong temporal locality and few scans |
| **Decaying LFU** | Protects consistently hot Zipfian keys from scans | Slower to adapt to sudden shifts if decay is too slow | Highly skewed Zipfian workloads (media, product catalogs) |
| **FIFO** | Lowest CPU/memory overhead; lock-free ring buffer | Ignores popularity; poor hit rates on skewed data | Simple bounded queues or ultra-low-overhead buffers |
| **ARC** | Scan-resistant, self-tuning between recency and frequency | Complex implementation; patent history (expired, now safe) | Storage buffer pools (ZFS) and mixed recency/frequency workloads |
| **W-TinyLFU** | Near-optimal hit rates; scan-resistant; low lock contention | Slightly higher CPU on miss admission check | In-process L1/L2 caches (Caffeine, Ristretto) under heavy mixed traffic |

---

## 8. When to Use (and When NOT to Use)
- **Use `allkeys-lfu` or W-TinyLFU** when your workload has heavy Zipfian skew *and* periodic batch scans or bot traffic.
- **Use `allkeys-lru`** when recency dominates (e.g., active user sessions, recent chat messages).
- **Use `noeviction`** *only* when the store is a primary database/queue (e.g., distributed locks, idempotency keys) where silent eviction causes correctness bugs.
- **Do NOT rely on TTL alone** for memory bounding—a 10x spike in unique keys within the TTL window will OOM the cache.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does pure LRU perform poorly when a background job scans a large table through the cache?</summary>

- **Concise Answer:** A sequential scan touches many keys once, pushing the genuinely hot working set to the bottom of the LRU list and evicting them.
- **Go Deeper:** If your cache holds `100K` keys and a batch job reads `100K` cold keys once, LRU replaces 100% of the hot cache with one-hit wonders. Scan-resistant policies like **W-TinyLFU** (1% admission window) or **SLRU** (Probationary + Protected segments) keep the hot 99% safe.
- **Common Trap:** Increasing cache size slightly to "fix" scan pollution—if the scan is larger than the cache, LRU still thrashes.
</details>

<details>
<summary>2. [Intermediate] How does Redis implement LRU and LFU without paying the memory cost of a doubly linked list?</summary>

- **Concise Answer:** Redis stores a 24-bit metadata field in every object (`robj.lru`) and uses **randomized sampling** (`maxmemory-samples`, default 5) on eviction instead of maintaining a global sorted list.
- **Go Deeper:** On eviction, Redis picks 5 random keys and evicts the one with the oldest idle time (LRU) or lowest 8-bit logarithmic Morris counter (LFU). Increasing `maxmemory-samples` to 10 approximates exact LRU within ~1% at negligible CPU cost.
- **Common Trap:** Assuming Redis `allkeys-lru` is exact `O(1)` doubly-linked-list LRU—it is approximated sampled LRU.
</details>

<details>
<summary>3. [Intermediate] What is the difference between `volatile-lru` and `allkeys-lru` in Redis, and when can `volatile-lru` cause an outage?</summary>

- **Concise Answer:** `volatile-lru` only evicts keys that have an explicit `EXPIRE`/TTL set; `allkeys-lru` can evict any key.
- **Go Deeper:** If a developer forgets to set a TTL on a new key pattern while using `volatile-lru`, those non-expiring keys accumulate until no evictable keys remain, causing Redis to return `OOM` errors on writes just like `noeviction`.
- **Common Trap:** Using `volatile-lru` as a lazy way to mix "persistent" and "cache" keys in one Redis instance—instead, separate persistent state and ephemeral cache into distinct instances.
</details>

<details>
<summary>4. [Advanced] Explain how W-TinyLFU achieves both scan resistance and fast adaptation to newly viral items.</summary>

- **Concise Answer:** It pairs a 1% LRU **Window** (for recency/bursts) with a 99% **Main** SLRU, gated by an aging **Count-Min Sketch** admission filter.
- **Go Deeper:** New items enter the Window so immediate repeat reads hit. Only items evicted from the Window are tested against the Count-Min Sketch: if the candidate's frequency exceeds the Main cache victim's frequency, it is admitted. Periodic halving of all sketch counters ensures old viral items age out and newly viral items can take over.
- **Common Trap:** Confusing Count-Min Sketch (approximate frequency) with a Bloom filter (approximate set membership).
</details>

<details>
<summary>5. [Advanced / Spike] During a 50x flash crowd of unique anonymous users, your Redis cache hits `maxmemory` and p99 latency spikes from 1 ms to 80 ms. Why?</summary>

- **Concise Answer:** Every `SET` for a new user triggers synchronous eviction and memory freeing (especially painful if large values are freed on Redis's single main thread).
- **Go Deeper:** Fix by: (1) enabling `lazyfree-lazy-eviction yes` so large objects are freed on background threads; (2) avoiding caching huge blobs (`> 100 KB`) in Redis; (3) capping per-user session TTLs or using a separate tier so anonymous spikes don't evict core application state.
- **Common Trap:** Ignoring object size variance—freeing a single `10 MB` list synchronously blocks the Redis event loop for milliseconds.
</details>

---

## 10. Further Reading
- [Redis Eviction Policies Documentation](https://redis.io/docs/latest/develop/reference/eviction/)
- [Caffeine Cache — TinyLFU / W-TinyLFU Design](https://github.com/ben-manes/caffeine/wiki/Efficiency)

---

**Navigation:** [Prev: 01 Cache Patterns](./01-cache-patterns.md) | [Module Index](./README.md) | [Next: 03 Invalidation Strategies](./03-invalidation-strategies.md)
