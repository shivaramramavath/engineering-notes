# Cache Failure Modes Taxonomy

> A canonical classification of the eight primary cache failure modes—distinguishing single-key concurrency spikes from multi-key expiry storms and non-existent key floods—so engineers pick the right defence on the first try.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching / Reliability |
| **Level** | Intermediate |
| **Prerequisites** | [Cache Fundamentals](./00-why-where-and-what-to-cache.md), [LRU, LFU & Modern Admission Policies](./06-lru-lfu-and-modern-admission-policies.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [Canonical Failure-Mode Definitions & Triage Flowchart](#3-canonical-failure-modes-definitions--triage-flowchart)
4. [Worked Math / Blast-Radius Comparison](#4-worked-math--blast-radius-comparison)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Defence Selection Matrix](#7-trade-offs--defence-selection-matrix)
8. [When to Use Which Defence](#8-when-to-use-which-defence)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists

In system design interviews and production post-mortems, teams often call every cache-induced database outage a "cache stampede." That imprecision leads to the wrong fix: adding TTL jitter does nothing for a single-key breakdown, and adding single-flight coalescing does nothing when attackers probe 100,000 non-existent user IDs per second.

Separating cache failures into **eight distinct modes**—**Stampede (Dogpile)**, **Breakdown**, **Penetration**, **Avalanche**, **Poisoning**, **Big Keys**, **Hot Keys**, and **Inconsistency**—maps each symptom directly to its root cause and primary mitigation (`SDC-ADR-002`).

---

## 2. Intuition & Mental Model

Think of your cache as a floodgate protecting a downstream database:
- **Stampede / Breakdown** is a crowd pushing through **one unlocked door** at the exact millisecond its lock resets.
- **Penetration** is a crowd rattling **locked doors that lead to empty rooms** (the cache never locks them because nothing exists behind them).
- **Avalanche** is **all doors swinging open simultaneously** at midnight, or the entire floodgate collapsing.
- **Hot Keys** is **everyone trying to walk through one tiny turnstile** even while the door is open (hit-path saturation, not miss-path).
- **Big Keys** is **one person driving a semi-truck through the turnstile**, blocking everyone behind them in the single-threaded event loop.
- **Poisoning** is **someone hanging a fake sign on the door** so every visitor gets wrong or malicious data.
- **Inconsistency** is **the sign on the door saying "Open" while the room inside was demolished** (stale or torn state across cache and origin).

---

## 3. Canonical Failure-Mode Definitions & Triage Flowchart

### Canonical Definitions Table

| Failure Mode | Precise Definition | Trigger / Root Cause | Primary Blast Radius | Primary Defences |
| :--- | :--- | :--- | :--- | :--- |
| **Stampede (Dogpile)** | Many concurrent requests miss on the **same key** (often after expiry or cold start) and simultaneously query the origin to rebuild it. | Concurrent misses without request coalescing. | Origin DB CPU/connections spike for that key's query. | Single-flight, distributed lock + bounded wait, SWR, XFetch. |
| **Breakdown** | A **single ultra-hot key** (e.g., celebrity profile, flash-sale item) expires or is evicted under heavy traffic, causing an immediate origin overload. | High-QPS single key hits TTL `0` or LRU/LFU eviction. | Instantaneous origin saturation from one key. | Logical expiry + async refresh, never-expire + out-of-band update, XFetch, lease/token lock. |
| **Penetration** | Requests for **keys that do not exist** in either the cache or the origin bypass the cache on every call and hammer the origin. | Malicious ID enumeration, crawler bugs, or deleted-entity traffic. | Origin DB wasted reads; negative-result queries saturate IOPS. | Negative caching (sentinel + short TTL), Bloom/Cuckoo filter, input validation, rate limiting. |
| **Avalanche** | **Many distinct keys expire simultaneously** (synchronized TTLs) or an **entire cache tier fails**, sending a massive aggregate miss wave to the origin. | Bulk warm-up with fixed TTL; Redis cluster/node outage. | Total origin collapse and cascading retry storms. | TTL jitter, staggered warm-up, multi-level cache (L1+L2), circuit breaker + `stale-if-error`. |
| **Poisoning** | **Corrupted, partial, error, or attacker-crafted values** are stored in the cache and served to subsequent users. | Caching HTTP 5xx/empty error responses, unkeyed header injection (CDN), or race-torn writes. | Widespread wrong responses, security leaks, or user-visible outages. | Never cache errors/partials, strict cache-key normalization (`Vary`), schema validation, versioned keys. |
| **Big Keys** | A single cached value is **oversized** (e.g., > 100 KB–10 MB string, or a million-element hash/list), stalling single-threaded Redis or saturating NIC bandwidth. | Unbounded list/set growth, storing full serialized blobs/pages. | High p99 tail latency for **all** keys on that shard; OOM/network saturation. | Compress (`zstd`/`lz4`), split into chunks/pages, store pointers + CDN, cap collection sizes. |
| **Hot Keys** | A single key (or tiny key set) receives **disproportionate QPS**, saturating a single cache shard's CPU or NIC even at a 100% cache hit rate. | Viral event, breaking news, global config/feature-flag key. | Single Redis shard hits 100% CPU while sibling shards sit idle. | L1 in-process cache + short TTL/invalidation, key splitting (replicated suffixes), read replicas. |
| **Inconsistency** | Cached data **diverges from the source of truth** beyond the acceptable staleness bound. | Missed invalidations, dual-write races, read-repair overwrite, replication lag. | Stale prices/inventory, phantom reads, authorization bugs. | Cache-Aside + delete-on-write, transactional outbox/CDC invalidation, fencing tokens/versions. |

### Triage Decision Flowchart

```mermaid
flowchart TD
    S["Cache / Origin Incident"] --> Q1{"Origin QPS spiking?"}
    Q1 -- "No (Cache CPU/NIC high)" --> Q2{"One shard hot or high p99?"}
    Q2 -- "Single key high QPS" --> HK["Hot Key"]
    Q2 -- "Large payload / collection" --> BK["Big Key"]
    Q1 -- "Yes (Misses hitting DB)" --> Q3{"Keys exist in DB?"}
    Q3 -- "No (Mostly 404/empty)" --> PEN["Penetration"]
    Q3 -- "Yes" --> Q4{"How many keys missing?"}
    Q4 -- "1 ultra-hot key" --> BRK["Breakdown"]
    Q4 -- "1 key, concurrent misses" --> STP["Stampede (Dogpile)"]
    Q4 -- "Many keys / node down" --> AVA["Avalanche"]
    Q1 -- "Wrong or stale data served" --> Q5{"Corrupt/5xx or stale?"}
    Q5 -- "Corrupt / 5xx / injected" --> POI["Poisoning"]
    Q5 -- "Outdated vs DB" --> INC["Inconsistency"]
```

*Legend: Triage starts by checking whether the origin DB is receiving excess misses (`Q1`). Hit-path saturation points to **Hot Keys** or **Big Keys**; miss-path spikes split by key existence (`Q3`) and cardinality (`Q4`); correctness bugs split into **Poisoning** vs **Inconsistency** (`Q5`).*

---

## 4. Worked Math / Blast-Radius Comparison

To see why misclassifying a failure mode wastes capacity, compare the **origin QPS blast radius** under identical baseline traffic (`10,000 req/s` total, `50 ms` DB query latency):

1. **Stampede / Breakdown (1 hot key at 5,000 req/s, 50 ms DB query):**
   - Without coalescing, during the `50 ms` window while the cache is empty, `5,000 req/s * 0.05 s = 250` concurrent DB queries launch before the first one finishes and populates the cache.
   - With single-flight or a distributed lock, **1** query hits the DB (`99.6%` reduction in DB concurrency).
2. **Avalanche (10,000 keys warmed at `t=0` with fixed `TTL = 300 s`):**
   - At `t = 300 s`, all `10,000` keys expire in the same 1-second bucket -> `10,000` origin rebuilds/s.
   - Adding `+/-20%` TTL jitter spreads expirations across `[240 s, 359 s]` (`120` buckets), reducing peak expiry rate from `10,000/s` to `109/s` (`91.7x` reduction, verified in `E:\Learning\sdc-scratch\sdc_results.json`, simulation, illustrative).
3. **Big Key (1 MB value read at 5,000 req/s):**
   - Network egress from a single Redis shard = `5,000 * 1 MB = 5 GB/s = 40 Gbps`, saturating a standard `10 Gbps` or `25 Gbps` NIC even at **100% cache hit ratio**.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | What Fails First | Why Simple Fixes Break | Architectural Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | Occasional single-key stampedes on cold keys. | No coalescing; DB absorbs small bursts. | Per-process single-flight + basic TTLs. |
| **10x (Spike)** | Breakdown on viral keys; synchronized TTL avalanche; single-shard hot keys. | Per-process single-flight still sends `N` origin queries across `N` app pods; fixed TTLs synchronize after batch jobs. | Cross-pod distributed lock / XFetch; TTL jitter; L1 in-process cache for top hot keys. |
| **100x (Flash Crowd / Attack)** | Penetration floods; Big Key NIC saturation; retry storms amplifying avalanche into full outage. | Negative cache without Bloom filter bloats Redis memory with millions of junk keys; retries double/triple origin load. | Edge Bloom/Cuckoo filter + WAF rate limits; split/compress Big Keys; `stale-if-error` + circuit breakers + load shedding. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Retry Storm During Avalanche** | Origin QPS jumps `3x–5x` above normal traffic even after cache recovers. | Clients/gateways retry timed-out requests without backoff or jitter. | Exponential backoff + full jitter, retry budgets (cap retries at <= 10% of traffic), `stale-if-error`. |
| **Negative-Cache Memory Exhaustion** | Valid hot keys get evicted during a penetration attack. | Attackers send random IDs; caching every `NULL` sentinel fills `maxmemory`. | Put a Bloom filter in front of Redis; cap negative-cache TTL (`10–30 s`) or isolate in a separate namespace/tier. |
| **Lock-Holder Crash During Breakdown** | All readers block until lock timeout, then stampede again. | Distributed lock acquired without a short TTL or bounded wait/fallback. | Lease TTL + renewal heartbeat + bounded wait + `stale-while-revalidate` fallback. |
| **Single-Shard Stalls from Big Keys** | Unrelated keys on the same Redis shard time out. | Single-threaded Redis spends milliseconds serializing/deleting a multi-MB key. | `UNLINK` (async free) instead of `DEL`; split/compress values; move blobs to object storage/CDN. |

---

## 7. Trade-Offs & Defence Selection Matrix

| Failure Mode | Primary Defence | Memory Overhead | Origin Protection | Complexity |
| :--- | :--- | :--- | :--- | :--- |
| **Stampede / Breakdown** | Single-flight + XFetch / Lock | Negligible | Very High (`1` query per pod or cluster) | Low–Medium |
| **Penetration** | Bloom Filter + Negative Cache | ~`11.43 MB` per 10M keys (`1%` FP) | Near-total (`0` DB hits for true negatives) | Medium |
| **Avalanche** | TTL Jitter + L1 + `stale-if-error` | Low (L1 subset) | High (`~90x` peak expiry reduction) | Low–Medium |
| **Hot Keys** | L1 Cache + Key Splitting | Low (duplicated hot keys) | N/A (protects cache shard) | Medium |
| **Big Keys** | Compression + Chunking | Lower memory usage | N/A (protects cache latency/NIC) | Medium |
| **Poisoning** | Strict Keying + Schema Check | None | Prevents bad data propagation | Low |
| **Inconsistency** | Cache-Aside + CDC/Outbox | None | Bounded staleness | Medium–High |

---

## 8. When to Use Which Defence

- **Every read-through/cache-aside service** should enable **TTL jitter** (`+/-10–20%`) and **never cache 5xx/partial errors** by default—these are near-zero-cost hygiene.
- **Add single-flight** in-process whenever multiple concurrent requests in the same service instance can miss on the same key.
- **Add distributed locks, SWR, or XFetch** when a single key's miss query is expensive (`> 20 ms` or heavy joins) or shared across dozens of pods.
- **Add Bloom filters + negative caching** when public endpoints accept arbitrary IDs (user profiles, short URLs, product SKUs).
- **Add L1 caching or key splitting** only when monitoring (`HOTKEYS` / `OBJECT FREQ`) confirms a skewed shard CPU hotspot.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between a cache stampede, a breakdown, and an avalanche?</summary>

- **Concise Answer:** A **stampede** is many concurrent misses on the same key; a **breakdown** is the extreme case where one ultra-hot key expires and immediately overloads the origin; an **avalanche** is many distinct keys expiring at once (or an entire cache tier failing).
- **Go Deeper:** Stampede and breakdown are **single-key** concurrency problems solved by request coalescing (single-flight, distributed locks, XFetch). Avalanche is an **aggregate-volume** problem solved by desynchronizing expirations (TTL jitter), staggered warm-ups, multi-level caching, and circuit breakers.
- **Common Trap:** Answering "add TTL jitter" to fix a celebrity-profile breakdown—jittering one key's TTL still leaves it expiring at *some* single instant where thousands of concurrent readers miss together.
</details>

<details>
<summary>2. [Intermediate] How do Hot Keys and Big Keys both hurt Redis, and why are their fixes opposite?</summary>

- **Concise Answer:** Both overload a single Redis shard's single-threaded event loop and NIC, but **Hot Keys** overload via *request count* (`QPS`), whereas **Big Keys** overload via *payload size* (`bytes/op`).
- **Go Deeper:** Hot Keys are fixed by **fanning out** (L1 in-process copies or splitting `key:1..N` across shards). Big Keys are fixed by **shrinking or chunking** the value (compression, pagination, or moving blobs to object storage + CDN). Splitting a Big Key into `N` chunks without L1 caching can actually increase round-trips if not bounded.
- **Common Trap:** Trying to fix a Hot Key by adding more Redis Cluster master shards—consistent hashing still maps that single key to exactly one master shard.
</details>

<details>
<summary>3. [Intermediate] Why is negative caching alone insufficient against a determined penetration attack?</summary>

- **Concise Answer:** If attackers generate unique random keys on every request, negative caching still forwards the *first* miss of each key to the DB and fills cache memory with useless `NULL` entries, evicting real data.
- **Go Deeper:** Pairing a **Bloom filter** (e.g., `11.43 MB` for 10M valid keys at `1%` false-positive rate) in front of the cache drops `99%` of non-existent keys before touching Redis or the DB, while short-TTL negative caching handles the remaining `1%` false positives and newly deleted keys.
- **Common Trap:** Setting a long TTL (e.g., 24 hours) on negative-cache entries without invalidating them when that ID is later created.
</details>

<details>
<summary>4. [Advanced] How does an Avalanche trigger a retry storm, and how do you break the feedback loop?</summary>

- **Concise Answer:** When many keys expire or a cache node dies, origin latency spikes; clients time out and immediately retry, multiplying incoming QPS (`2x–5x`) and preventing the origin from recovering even after the cache comes back.
- **Go Deeper:** Break the loop at three layers: (1) serve stale data (`stale-if-error`, RFC 5861) instead of failing open to the origin; (2) enforce client-side exponential backoff with full jitter and per-service **retry budgets**; (3) trip a circuit breaker / shed non-critical load so the origin only processes what it can complete within SLA.
- **Common Trap:** Increasing client timeouts during an outage—this holds worker threads/connections open longer and worsens resource exhaustion.
</details>

<details>
<summary>5. [Advanced] Can a cache hit cause an outage? Explain with two failure modes.</summary>

- **Concise Answer:** Yes—**Hot Keys** and **Cache Poisoning** both cause severe outages at a 100% cache hit ratio.
- **Go Deeper:** A viral Hot Key can saturate a single Redis shard's CPU or NIC (`100%` hit rate, `0` DB queries, yet `504` timeouts across that shard). Cache Poisoning happens when an upstream `500` or attacker-injected response is cached and faithfully served at `100%` hit rate to every user until the TTL expires.
- **Common Trap:** Assuming cache health equals `hit_ratio > 95%`—you must also monitor per-shard CPU/NIC skew, payload sizes, and response status codes.
</details>

<details>
<summary>6. [Advanced] Why does `DEL` on a Big Key stall Redis, and what should you use instead?</summary>

- **Concise Answer:** `DEL` frees memory synchronously on Redis's main command thread; freeing a multi-million-element hash or multi-MB string can block all other clients for tens of milliseconds.
- **Go Deeper:** Use `UNLINK` (or `lazyfree-lazy-expire yes` / `lazyfree-lazy-eviction yes` in Redis configuration, documented in Redis 8) so Redis unlinks the key from the dictionary in `O(1)` and reclaims the memory asynchronously in a background thread.
- **Common Trap:** Remembering `UNLINK` for explicit deletes but forgetting that TTL expiration and `maxmemory` eviction also run synchronously unless lazy-freeing is enabled.
</details>

---

## 10. Further Reading

- [Redis Eviction & Lazy Freeing Docs](https://redis.io/docs/latest/operate/oss_and_stack/reference/eviction/)
- [Valkey 9.2 Hot Keys Detection](https://valkey.io/)
- [RFC 5861: HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861)
- [Scaling Memcache at Facebook (NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)

---

**Navigation:** [Prev: LRU, LFU & Modern Admission Policies](./06-lru-lfu-and-modern-admission-policies.md) | [Module Index](./README.md) | [Next: Stampede & Breakdown Protection](./08-stampede-and-breakdown-protection.md)
