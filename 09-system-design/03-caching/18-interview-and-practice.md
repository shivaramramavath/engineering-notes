# Caching Interview and Practice

> Side-by-side pattern comparison tables, 26 interview Q&As, production scenario drills, and a hands-on practice roadmap with worked solutions.

| Metadata | Value |
| :--- | :--- |
| **Category** | Interview Preparation & Practice |
| **Level** | Beginner -> Advanced |
| **Prerequisites** | [Module Index](./README.md) |
| **Time to Read** | 40–50 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Pattern Comparison Tables](#1-pattern-comparison-tables)
2. [Decision Flowchart (1x -> 10x -> 100x)](#2-decision-flowchart-1x---10x---100x)
3. [26 Interview Questions & Answers](#3-26-interview-questions--answers)
4. [Scenario Drills (With Worked Solutions)](#4-scenario-drills-with-worked-solutions)
5. [Practice Roadmap & Exercises](#5-practice-roadmap--exercises)
6. [Further Reading](#6-further-reading)

---

## 1. Pattern Comparison Tables

### 1.1 Read Patterns: Cache-Aside vs Read-Through

| Dimension | Cache-Aside (Lazy Loading) | Read-Through |
| :--- | :--- | :--- |
| **Who calls the DB?** | Application code checks cache, queries DB on miss, writes cache. | Cache library/proxy transparently loads from DB on miss. |
| **Resilience if cache dies** | App can fail-open to DB (with bulkhead). | Tightly coupled to cache provider unless fallback exists. |
| **Data model flexibility** | High (cache derived DTOs, joins, computed views). | Usually 1:1 with underlying entity/row. |
| **Stampede risk** | High unless paired with single-flight / XFetch. | Easier to centralize single-flight inside the cache loader. |
| **Best for** | Most microservices and custom APIs. | Uniform entity/ORM caches (e.g., Caffeine, DAX). |

### 1.2 Write Patterns: Write-Through vs Write-Behind vs Write-Around

| Dimension | Write-Through | Write-Behind (Write-Back) | Write-Around |
| :--- | :--- | :--- | :--- |
| **Write path** | App -> Cache -> Sync DB | App -> Cache -> Async Queue -> DB | App -> DB (bypass cache; load on read) |
| **Write latency** | Higher (`cache + DB` RTT). | Lowest (`cache` RTT only). | Normal (`DB` RTT). |
| **Durability risk** | Low (DB committed synchronously). | **High** if cache/queue is volatile before flush. | Low (DB committed synchronously). |
| **Write amplification** | Medium (every write updates cache). | Lowest (coalesces/batches multiple writes). | Zero cache churn for cold writes. |
| **Best for** | Read-heavy + strict consistency (sessions, profiles). | High-frequency counters, telemetry, likes. | Logs, bulk imports, rarely-read writes. |

### 1.3 Canonical Failure-Mode Taxonomy

| Failure Mode | Trigger | Blast Radius | Primary Defences |
| :--- | :--- | :--- | :--- |
| **Stampede (Dogpile)** | Many concurrent misses on the same expiring key | DB connection/CPU spike on that query | Single-flight coalescing, XFetch, SWR, mutex/lease |
| **Breakdown** | Expiry of a **single ultra-hot key** (celebrity/viral) | Total DB saturation from one key | L1 local cache, key replication, SWR, never-expire + async refresh |
| **Penetration** | Requests for **non-existent keys** (bots/scans/bad IDs) | Every request misses cache and hits DB | Bloom filter / Cuckoo filter, short negative caching (`404` TTL `15–30 s`), input validation |
| **Avalanche** | **Mass simultaneous expiry** or full cache cluster outage | Entire DB collapses under 100% miss rate | TTL jitter (`±10–20%`), tiered/staggered warm-up, circuit breaker + DB load shedding |

---

## 2. Decision Flowchart (1x -> 10x -> 100x)

```mermaid
flowchart TD
    Q[Incoming Read] --> E{Public / Static?}
    E -->|Yes| CDN[CDN + SWR / Immutable]
    E -->|No| Hot{Ultra-Hot Key?}
    Hot -->|Yes| L1[L1 Bounded LRU + L2]
    Hot -->|No| L2[L2 Redis + Single-Flight]
    L2 -->|Miss| Pen{Exists in Bloom?}
    Pen -->|No| Neg[Return 404 Fast]
    Pen -->|Yes| DB[(DB + Bulkhead)]
```

*Legend: At 10x–100x spikes, push public reads to CDN/SWR, ultra-hot keys to L1, and non-existent keys to Bloom filters so only genuine coalesced misses reach the DB.*

---

## 3. 26 Interview Questions & Answers

### Fundamentals & Read/Write Patterns

<details>
<summary>1. [Basic] When should you NOT cache a piece of data?</summary>

- **Concise Answer:** When data is write-heavy with near-zero repeat reads, requires strict linearizability (financial ledger balances), or contains raw unencrypted secrets.
- **Go Deeper:** Caching low-reuse data wastes RAM, adds network + serialization overhead, and evicts genuinely hot items.
- **Common Trap:** Caching every DB query by default.
</details>

<details>
<summary>2. [Basic] Compare Cache-Aside and Read-Through.</summary>

- **Concise Answer:** In Cache-Aside, the application manages both cache and DB calls; in Read-Through, the cache layer itself fetches from the DB on a miss.
- **Go Deeper:** Cache-Aside lets you cache complex aggregated DTOs and fail-open easily; Read-Through centralizes single-flight coalescing cleanly.
- **Common Trap:** Calling Cache-Aside "Read-Through" because a helper function wraps `get/set`.
</details>

<details>
<summary>3. [Intermediate] What is Write-Behind's biggest failure mode, and how do you mitigate it?</summary>

- **Concise Answer:** Data loss if the cache node crashes before flushing dirty entries to the DB.
- **Go Deeper:** Mitigate by backing the write-behind buffer with a durable log (Kafka, SQS, Redis Streams with AOF `everysec`) and making DB consumers idempotent.
- **Common Trap:** Using volatile in-memory write-behind for financial or order state.
</details>

<details>
<summary>4. [Intermediate] Why use Write-Around for bulk data imports or chat history archives?</summary>

- **Concise Answer:** Because writing millions of cold records directly to the cache evicts the hot working set (cache pollution) for data that may never be read soon.
- **Go Deeper:** Only populate the cache lazily on the first actual read.
- **Common Trap:** Using Write-Through during a 10M-row backfill and wiping out the production cache.
</details>

### TTL, Invalidation & Eviction

<details>
<summary>5. [Basic] Why must you add jitter to TTLs?</summary>

- **Concise Answer:** To prevent **Cache Avalanche**, where thousands of keys populated at the same time (e.g., on startup or batch job) expire at the exact same second.
- **Go Deeper:** Adding `±10–20%` random jitter spreads expiry evenly across time, turning a sharp DB spike into flat background traffic.
- **Common Trap:** Using round-number TTLs (`3600 s`) for batch-warmed caches.
</details>

<details>
<summary>6. [Intermediate] Explain how Redis approximates LRU and LFU without tracking a full global linked list.</summary>

- **Concise Answer:** Redis samples `maxmemory-samples` (default `5`) random keys and evicts the best candidate among the sample.
- **Go Deeper:** For LFU (`allkeys-lfu`), Redis stores an 8-bit logarithmic frequency counter (`0–255`) in the object header, tuned by `lfu-log-factor` and `lfu-decay-time`.
- **Common Trap:** Assuming Redis LRU is exact `O(1)` doubly-linked-list LRU across all keys.
</details>

<details>
<summary>7. [Intermediate] Why does W-TinyLFU (used in Caffeine) beat plain LRU on Zipf + scan workloads?</summary>

- **Concise Answer:** A small admission window + Count-Min Sketch frequency filter rejects one-hit-wonder scan keys from evicting genuinely frequent items in the main Segmented LRU.
- **Go Deeper:** Plain LRU suffers **scan pollution**: a single sequential scan flushes the entire cache.
- **Common Trap:** Using plain LRU for caches exposed to periodic batch scans or crawlers.
</details>

<details>
<summary>8. [Intermediate] How do you invalidate 100,000 keys belonging to one category in O(1)?</summary>

- **Concise Answer:** Use **namespace/generation versioning**: store a small version key `cat:42:gen = 7` and embed `7` in every item key (`cat:42:v7:item:1`).
- **Go Deeper:** Incrementing `cat:42:gen` to `8` logically invalidates all 100,000 keys instantaneously without running `KEYS` or huge `DEL` batches; old `v7` keys expire via TTL.
- **Common Trap:** Running `KEYS cat:42:*` in production Redis (blocks the single-threaded event loop).
</details>

### Failure Modes & 10x–100x Spikes

<details>
<summary>9. [Intermediate] Distinguish Stampede, Breakdown, Penetration, and Avalanche.</summary>

- **Concise Answer:** **Stampede** = concurrent misses on an expiring key; **Breakdown** = single ultra-hot key expires under heavy load; **Penetration** = queries for non-existent keys; **Avalanche** = mass simultaneous expiry or cache outage.
- **Go Deeper:** Each needs a distinct fix: single-flight/XFetch (Stampede), L1 + key replication (Breakdown), Bloom filter + negative cache (Penetration), TTL jitter + circuit breaker (Avalanche).
- **Common Trap:** Treating all four as "just add a lock."
</details>

<details>
<summary>10. [Advanced] How does XFetch prevent stampedes without distributed locks?</summary>

- **Concise Answer:** Each reader probabilistically triggers an early background/single refresh before TTL expires when `remaining_ttl < -delta * beta * ln(rand())`, where `delta` is recompute time.
- **Go Deeper:** As `remaining_ttl` approaches `0` (and for expensive `delta` keys), refresh probability smoothly approaches `1`, so one lucky reader refreshes before expiry.
- **Common Trap:** Using XFetch with fixed `delta` when DB latency varies wildly under load.
</details>

<details>
<summary>11. [Intermediate] How do you stop a cache penetration attack (millions of random non-existent IDs)?</summary>

- **Concise Answer:** Place a **Bloom filter** (or Cuckoo filter) in front of the cache/DB to reject non-existent IDs in memory, plus short-TTL **negative caching** (`404` for `15–30 s`) for repeated misses.
- **Go Deeper:** A 10M-item Bloom filter at `1%` false-positive rate takes only `~11.43 MiB` of RAM (`k = 7` hashes) and blocks `99%` of invalid-ID DB queries.
- **Common Trap:** Caching negative results with a huge TTL (hides newly created records) or skipping input validation (e.g., negative/non-UUID IDs).
</details>

<details>
<summary>12. [Intermediate] How do you mitigate a hot key (`100k RPS` on one key) hitting a single Redis shard?</summary>

- **Concise Answer:** Cache it in **in-process L1** (`5–30 s` TTL) and/or **replicate the key** across `N` shards (`hotkey#0..hotkey#N-1`) with random client suffix selection.
- **Go Deeper:** Valkey 9.2+ (`HOTKEYS`) or client-side Count-Min Sketch detects hot keys automatically so only hot keys are promoted to L1/replicated.
- **Common Trap:** Adding more shards to Redis Cluster—consistent hashing still routes `hotkey` to the exact same single shard!
</details>

<details>
<summary>13. [Advanced] Why are "big keys" (e.g., a 50 MB Hash or 5M-item List) dangerous in Redis?</summary>

- **Concise Answer:** Reading or deleting a big key blocks Redis's single-threaded command loop for tens of milliseconds, spiking `p99` latency for all other keys and saturating NIC bandwidth.
- **Go Deeper:** Split big objects into smaller chunks/sub-keys, compress large values (`zstd`/`lz4`), and always use `UNLINK` (async free) instead of `DEL`.
- **Common Trap:** Using `DEL` or `HGETALL` on unbounded user/feed collections.
</details>

### Distributed Caching, Multi-Level & Consistency

<details>
<summary>14. [Intermediate] Why use Consistent Hashing with virtual nodes instead of `hash(key) % N`?</summary>

- **Concise Answer:** `hash(key) % N` remaps almost `100%` of keys when `N` changes (causing a cold-cache avalanche), whereas consistent hashing remaps only `~1/N` of keys.
- **Go Deeper:** Virtual nodes (`100–200` vnodes per physical host) prevent uneven key distribution and hot spots when cluster size is small.
- **Common Trap:** Forgetting virtual nodes and getting a 3x data skew across shards.
</details>

<details>
<summary>15. [Intermediate] Compare Redis Cluster hash slots (`CRC16 % 16384`) with Memcached client-side consistent hashing.</summary>

- **Concise Answer:** Redis Cluster uses server-aware `16384` hash slots with `MOVED`/`ASK` redirects and built-in primary-replica failover; Memcached uses independent nodes with client-side (or proxy like Mcrouter) consistent hashing.
- **Go Deeper:** Redis Cluster supports multi-key ops only when keys share a `{hash_tag}`, whereas Memcached has no server-side clustering/replication.
- **Common Trap:** Putting `{global}` hash tags on every key in Redis Cluster and pinning all data to one shard.
</details>

<details>
<summary>16. [Advanced] Explain how a slow reader causes a stale-set race, and how Memcache leases fix it.</summary>

- **Concise Answer:** A slow reader fetches `v1` from DB, pauses while a writer commits `v2` and deletes the cache, then wakes up and writes `v1` into the cache. Memcache leases issue a 64-bit token on miss that is invalidated on `DELETE`, rejecting the stale `SET`.
- **Go Deeper:** Alternatively, use versioned Lua CAS + tombstones or a CDC (Debezium) stream to overwrite stale fills.
- **Common Trap:** Believing `update DB -> delete cache` is race-free.
</details>

<details>
<summary>17. [Intermediate] How does Redis `CLIENT TRACKING` keep L1 in-process caches fresh?</summary>

- **Concise Answer:** Redis records which keys each client read and pushes invalidation messages when those keys are modified or evicted, allowing the app to evict its L1 entry immediately.
- **Go Deeper:** In `BCAST` mode with key prefixes, Redis doesn't even need per-key client tracking tables—it broadcasts prefix invalidations at low memory cost.
- **Common Trap:** Enabling `CLIENT TRACKING` without bounding L1 or handling reconnects (on disconnect, flush L1!).
</details>

<details>
<summary>18. [Intermediate] How do you preserve Read-Your-Writes (RYW) with an eventually consistent cache?</summary>

- **Concise Answer:** Set a short-lived user session flag (`ryw_until`) on write that routes that user's reads to the primary DB (or updates their session cache synchronously) for a few seconds.
- **Go Deeper:** Keep global/shared caches eventually consistent while giving the writing user immediate feedback.
- **Common Trap:** Disabling caching for all users to fix RYW for the author.
</details>

### HTTP/CDN, Operations & Pitfalls

<details>
<summary>19. [Basic] What is the difference between `Cache-Control: no-cache` and `no-store`?</summary>

- **Concise Answer:** `no-cache` stores the response but must revalidate (`ETag`) before serving; `no-store` forbids storing it in any cache.
- **Go Deeper:** Use `no-cache` for `index.html` and `no-store` for auth tokens/PII.
- **Common Trap:** Using `no-cache` on sensitive endpoints thinking it prevents disk/proxy storage.
</details>

<details>
<summary>20. [Intermediate] How do `s-maxage` and `stale-while-revalidate` work together at a CDN?</summary>

- **Concise Answer:** `s-maxage` controls CDN freshness; once expired, `stale-while-revalidate` lets the CDN serve the stale response immediately while refreshing asynchronously from origin.
- **Go Deeper:** Add `stale-if-error` so origin `5xx` outages don't break cached edge routes.
- **Common Trap:** Combining `must-revalidate` with `stale-if-error` (`must-revalidate` blocks serving stale on error).
</details>

<details>
<summary>21. [Intermediate] Why is a hit-ratio drop from 99% to 90% a potential outage?</summary>

- **Concise Answer:** Because DB load is proportional to **miss ratio** (`1 - hit_ratio`), which jumped from `1%` to `10%`—a **10x** increase in DB traffic.
- **Go Deeper:** Always alert on miss QPS per prefix and `evicted_keys/s`, not just global hit %.
- **Common Trap:** Setting a hit-ratio alert at `< 80%`.
</details>

<details>
<summary>22. [Intermediate] Why must Redis `maxmemory` leave 25–40% RAM headroom?</summary>

- **Concise Answer:** To accommodate allocator fragmentation (`mem_fragmentation_ratio`), replication buffers, and Linux Copy-on-Write (COW) memory during `BGSAVE`/resync `fork()`.
- **Go Deeper:** A write-heavy workload during `fork()` can nearly double physical RAM usage.
- **Common Trap:** Sizing `maxmemory` to 95% of host RAM.
</details>

<details>
<summary>23. [Intermediate] Why should you wrap Redis calls in a short timeout + circuit breaker?</summary>

- **Concise Answer:** So a slow or partitioned Redis node doesn't hang app threads for seconds and cascade into an API-wide thread-pool exhaustion.
- **Go Deeper:** Use `5–20 ms` timeouts, open the circuit on high error rate, and fail-open only through a DB concurrency bulkhead.
- **Common Trap:** Using default 30-second TCP timeouts on cache calls.
</details>

<details>
<summary>24. [Basic] What happens if you cache `null` on a downstream DB timeout?</summary>

- **Concise Answer:** A brief transient blip becomes a full-TTL outage for every user requesting that key.
- **Go Deeper:** Only negative-cache verified `404`s (short TTL); never cache `5xx`/timeouts.
- **Common Trap:** Swallowing exceptions inside `getOrLoad` and returning `null`.
</details>

<details>
<summary>25. [Intermediate] How do you prevent Web Cache Poisoning on a public CDN?</summary>

- **Concise Answer:** Strip or normalize unkeyed forwarding headers (`X-Forwarded-Host`, `X-Original-URL`) at the edge and never reflect unkeyed headers into cacheable responses.
- **Go Deeper:** Ensure error responses (`4xx`/`5xx`) aren't accidentally cached globally unless intended.
- **Common Trap:** Trusting `X-Forwarded-Host` to build canonical links on a `public` page.
</details>

<details>
<summary>26. [Advanced] How do you safely warm a cold Redis cluster without crashing the primary DB?</summary>

- **Concise Answer:** Pre-warm top-K hot keys offline/from a read replica snapshot, enable single-flight coalescing, and ramp traffic gradually with DB load shedding enabled.
- **Go Deeper:** In multi-level setups, keep L1 warm during L2 blue/green cutovers so L1 absorbs hot traffic while L2 fills organically.
- **Common Trap:** Swapping to a fresh empty Redis cluster at peak hour with 100% traffic.
</details>

---

## 4. Scenario Drills (With Worked Solutions)

### Drill 1: The Midnight Batch Avalanche
- **Scenario:** Every night at `00:00 UTC`, a cron job refreshes 500,000 product prices in PostgreSQL and sets Redis keys with `TTL = 86400 s` (24 hours). Every night at `00:00 UTC`, DB CPU hits 100% for 8 minutes.
- **Diagnosis:** All 500,000 keys expire simultaneously at `00:00 UTC` (**Cache Avalanche**), triggering 500k concurrent cache misses.
- **Solution:** Add `±15%` TTL jitter (`73,440–99,360 s`), warm keys via a rate-limited pipeline *before* expiry (or use `SET` overwrite instead of `DEL`), and enable single-flight coalescing on the app tier.

### Drill 2: The Celebrity Live-Stream Breakdown
- **Scenario:** A single creator goes live; `GET /stream/creator_99` jumps from `200 RPS` to `200,000 RPS` (`100x` spike). Even with Redis, the single Redis shard holding `stream:creator_99` hits 100% CPU and `p99` jumps to `400 ms`.
- **Diagnosis:** **Hot-Key Saturation** on a single Redis shard (consistent hashing routes one key to one shard).
- **Solution:** Put `Cache-Control: public, s-maxage=5, stale-while-revalidate=15` at the CDN for public metadata, and add an **in-process L1 LRU** (`TTL = 5 s`) + **single-flight** in the API tier. `200k RPS` collapses to `~1 RPS` per PoP/pod.

### Drill 3: The Stale Price After Flash Sale Ends
- **Scenario:** A merchant ends a flash sale and updates `price` from `$10` to `$50`. The app updates DB and calls `redis.del('item:42')`. Ten minutes later, some users still see `$10`.
- **Diagnosis:** Either a **stale-set race** (a slow reader fetched `$10` before the update and wrote it after `DEL`) or **replica lag** (a miss read `$10` from a lagging read replica).
- **Solution:** Include `version` in the cache payload with a Lua CAS + short tombstone (or Memcache lease), and route cache-miss fills to the primary DB (or verify replica LSN) for `5 s` after a write.

---

## 5. Practice Roadmap & Exercises

1. **Exercise 1 (Single-Flight & Jitter):** Implement `getOrLoad(key, loader, { ttlMs, jitterPct })` in your preferred language and fire 100 concurrent calls on a cold key. Verify `loader` runs once. *(Reference: [Note 17](./17-reference-design-multi-level-cache-module.md))*
2. **Exercise 2 (Bloom Filter Sizing):** Compute optimal bit-array size `m` and hash count `k` for `50M` keys at `0.5%` false-positive rate (`m ≈ 551.4M bits ≈ 65.7 MiB`, `k = 8`).
3. **Exercise 3 (Capacity & Miss-Rate Math):** Given `50,000 RPS` total traffic and a DB limit of `2,500 QPS`, calculate the minimum required cache hit ratio (`95%`) and what happens if hit ratio drops to `90%` (`5,000 QPS` = `2x` DB overload).
4. **Exercise 4 (HTTP Headers):** Design `Cache-Control` headers for: (a) `app.8f3a1.js`, (b) `index.html`, (c) `/api/public/feed`, (d) `/api/me/billing`.
   - *Solution:* (a) `public, max-age=31536000, immutable`; (b) `public, no-cache`; (c) `public, max-age=10, s-maxage=60, stale-while-revalidate=120, stale-if-error=3600`; (d) `private, no-store`.

---

## 6. Further Reading
- [Module Index](./README.md)
- [Distributed Systems Theory](../04-distributed-systems-theory/README.md)

---

**Navigation:** [Prev: Reference Design — Multi-Level Cache Module](./17-reference-design-multi-level-cache-module.md) | [Module Index](./README.md) | [Next: Distributed Systems Theory](../04-distributed-systems-theory/README.md)
