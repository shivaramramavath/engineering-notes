# Caching

> **Summary:** Caching stores frequently accessed data in fast, high-throughput memory (RAM) so future requests are served in microseconds instead of hitting slower disks or databases.

| Attribute | Details |
| :--- | :--- |
| **Subject** | System Design |
| **Level** | Beginner |
| **Prerequisites** | [Scalability Basics](./00-scalability-basics.md), [Load Balancing](./01-load-balancing.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
A **cache** is a temporary, high-speed storage layer (typically in-memory like Redis or Memcached, or at the network edge via a CDN) that holds a subset of data—often computed results or hot database rows—so subsequent reads avoid expensive recomputation or disk/network I/O.

---

## 2. Why It Exists
1. **Latency Reduction:** RAM access takes nanoseconds to sub-milliseconds, whereas disk/DB queries take milliseconds to tens of milliseconds.
2. **Database Protection:** Read-heavy workloads (often 90:10 or 99:1 read-to-write) can be absorbed by a cache, preventing the primary database from saturating.
3. **Cost Efficiency:** Scaling an in-memory cache for reads is far cheaper than scaling a transactional RDBMS.
4. **Network Offload:** CDNs cache static assets and API responses near users, cutting cross-continent round-trips.

---

## 3. Intuition & Analogy
Think of a librarian working at a desk:
- The **Database** is the giant multi-floor book archive in the basement (slow to walk to, holds everything).
- The **Cache** is a small shelf right on the librarian's desk (holds only ~20 books, instant access).
- When someone asks for a popular book on the desk (**Cache Hit**), it's handed over in 1 second. If it's not on the desk (**Cache Miss**), the librarian walks to the basement, brings it up, hands a copy to the reader, and leaves it on the desk. When the desk fills up, the librarian sends the least-recently-used book back to the basement (**Eviction**).

---

## 4. How It Works
Caching involves **read/write strategies**, **eviction policies**, and **failure-mode protections** (stampede, penetration, avalanche).

```mermaid
flowchart TD
    App["Application"] -->|"1. Read key"| Cache["Cache (Redis)"]
    Cache -->|"2a. Hit -> Return"| App
    Cache -->|"2b. Miss"| DB["Database"]
    DB -->|"3. Return data"| App
    App -->|"4. Populate cache + TTL"| Cache
```

### Core Caching Patterns
1. **Cache-Aside (Lazy Loading):** App checks cache first; on miss, reads DB and writes to cache. Only requested data is cached, and cache failure doesn't break reads (falls back to DB).
2. **Read-Through:** Cache sits inline in front of the DB; on miss, the cache itself fetches from the DB and returns it to the app.
3. **Write-Through:** App writes to cache, and the cache synchronously writes to the DB before returning. Strong consistency, higher write latency.
4. **Write-Behind (Write-Back):** App writes to cache and returns immediately; cache flushes to DB asynchronously in batches. Ultra-fast writes, but risks data loss if cache crashes before flushing.
5. **Write-Around:** Writes go directly to DB, bypassing cache (prevents flooding cache with write-once data).

### Eviction Policies
- **LRU (Least Recently Used):** Evicts the item not accessed for the longest time (great general-purpose default).
- **LFU (Least Frequently Used):** Evicts the item with the fewest accesses (protects long-term hot items from one-time scans).
- **FIFO / Random:** Simple, low overhead, occasionally useful for uniform workloads.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Cache Hit Ratio** | $\frac{\text{Hits}}{\text{Hits} + \text{Misses}}$; measures cache effectiveness (often >90% for hot workloads). |
| **TTL (Time To Live)** | Expiration duration after which a cached key is automatically invalidated. |
| **Cache Stampede (Thundering Herd)** | Many concurrent requests miss on an expired hot key simultaneously and slam the DB. |
| **Cache Penetration** | Repeated queries for non-existent keys bypass the cache and hit the DB every time. |
| **Cache Avalanche** | Massive number of keys expire at the exact same time, overwhelming the DB. |
| **CDN (Content Delivery Network)** | Geographically distributed edge cache for static and cacheable HTTP responses. |

---

## 6. Worked Example / Numerical
**Scenario:** A read-heavy service handles **10,000 RPS**.
- Cache hit latency = $1\text{ ms}$
- Database query latency = $40\text{ ms}$
- Cache Hit Ratio ($h$) = $95\%$ ($0.95$), Miss Ratio = $5\%$ ($0.05$)

1. **Average Read Latency:**
   $$\text{Avg Latency} = (0.95 \times 1\text{ ms}) + (0.05 \times 40\text{ ms}) = 0.95 + 2.00 = 2.95\text{ ms}$$
   *(Note: If cache misses also pay 1 ms for the failed cache lookup, add 1 ms to the miss branch -> $3.00\text{ ms}$.)*
2. **Database Load Reduction:**
   - Without cache: $10{,}000\text{ QPS}$ to DB.
   - With 95% hit ratio: $10{,}000 \times 0.05 = 500\text{ QPS}$ to DB (a **20x** load reduction!).
3. **Cache Memory Sizing (80/20 Rule):**
   Suppose total DB dataset = $500\text{ GB}$, and 20% of keys serve 80%+ of traffic:
   $$\text{Cache RAM needed} \approx 500\text{ GB} \times 0.20 = 100\text{ GB}$$

---

## 7. Advantages, Disadvantages & Trade-Offs
| Pattern | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **Cache-Aside** | Resilient to cache failure; only caches actually read data. | First request is slow (cold miss); risk of stale data between DB write and TTL expiry. |
| **Write-Through** | Cache and DB stay consistent; reads never miss for recently written data. | Higher write latency (2 sequential writes); caches rarely-read writes unless paired with TTL. |
| **Write-Behind** | Blazing-fast writes; coalesces multiple updates into one DB write. | Risk of data loss on cache crash; complex recovery logic. |

---

## 8. Comparison Table
| Feature | Local In-Process Cache | Distributed Cache (Redis/Memcached) | Edge CDN (Cloudflare/CloudFront) |
| :--- | :--- | :--- | :--- |
| **Latency** | Nanoseconds (~100 ns) | Sub-millisecond (~0.5–1 ms) | Low ms (nearest PoP to user) |
| **Consistency Across Nodes** | Hard (each node has its own copy) | Shared single source of truth | Eventual (TTL / purge API) |
| **Capacity** | Limited to single server RAM | Scales horizontally across cluster | Massive global storage |
| **Best For** | Immutable config, hot metadata | User sessions, shared objects, rate limits | Images, JS/CSS, public API pages |

---

## 9. Real-World Usage
- **Social Feeds & Profiles:** Caching user profiles and precomputed timeline IDs in Redis/Memcached so page loads don't join dozens of SQL tables.
- **Database Query & Object Caching:** Caching rendered HTML fragments or expensive aggregation results with short TTLs (e.g., 30–60s) + jitter.
- **Anti-Penetration:** Bloom filters in front of caches to reject non-existent user/product IDs in O(1) memory before touching the DB.

---

## 10. Common Misconceptions
1. **"Caching makes data 100% consistent."**
   - *Reality:* Caching inherently trades freshness for speed. Even cache-aside with delete-on-write can hit race conditions under concurrent reads/writes.
2. **"Put everything in the cache with a huge TTL."**
   - *Reality:* Caching unbounded or rarely-read data wastes expensive RAM and evicts genuinely hot items.
3. **"If a key expires, only one request goes to the DB."**
   - *Reality:* Under high concurrency, hundreds of requests see the miss simultaneously—causing a **cache stampede**.

---

## 11. Quick Revision
- **Cache-Aside:** App checks cache -> on miss, reads DB -> writes cache.
- **Write-Through:** Sync write to cache + DB; **Write-Behind:** Async DB flush (fast, risky).
- **Eviction:** LRU (recency), LFU (frequency), TTL (expiration).
- **3 Classic Failures:**
  - *Stampede:* Hot key expires -> mutex/singleflight or early refresh.
  - *Penetration:* Missing keys -> cache `null` short TTL or Bloom filter.
  - *Avalanche:* Mass expiry -> add random jitter to TTLs.
- **1-Minute Spoken Interview Answer:** "Caching stores hot data in fast memory to cut latency and shield the database from read load. The most common pattern is cache-aside, where the app checks Redis first and falls back to the database on a miss. The main trade-off is managing staleness and failure modes: we add random jitter to TTLs to prevent cache avalanches, use singleflight/mutex locks to prevent cache stampedes on hot keys, and use Bloom filters or negative caching to stop cache penetration."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain Cache-Aside vs. Write-Through vs. Write-Behind caching.</summary>

- **Concise Answer (2–5 sentences):** In Cache-Aside, the application manages both cache and DB: it checks the cache on reads, loads from the DB on a miss, and typically invalidates the cache on writes. In Write-Through, writes go synchronously to the cache and then the DB, keeping them consistent at the cost of write latency. In Write-Behind, writes go only to the cache and are flushed asynchronously to the DB, maximizing write speed at the risk of data loss.
- **Go Deeper:** Cache-Aside is the default for read-heavy web apps because it is resilient if the cache dies. Write-Behind is great for write-heavy counters (like view counts or game leaderboards) where losing a few seconds of updates on crash is acceptable.
- **Likely Follow-Up:** *On a DB update in Cache-Aside, should you update the cache or delete the cache key?* Answer: Usually **delete (invalidate)** the key—updating it risks out-of-order concurrent writes leaving stale data permanently until TTL expiry, and lazy loading avoids caching unrequested writes.
- **Common Trap:** Using Write-Behind for financial transactions where losing un-flushed cache data is unacceptable.
</details>

<details>
<summary>2. [Basic] What is a cache eviction policy, and how do LRU and LFU differ?</summary>

- **Concise Answer (2–5 sentences):** When a cache reaches its memory limit, an eviction policy decides which item to remove to make room for new data. LRU (Least Recently Used) evicts the item that hasn't been accessed for the longest time, while LFU (Least Frequently Used) evicts the item with the lowest total access count.
- **Go Deeper:** LRU is implemented in $O(1)$ using a hash map + doubly linked list, making it fast and effective for temporal locality. However, a one-time batch scan can flush out hot items in LRU—LFU (or W-TinyLFU) resists scan pollution by tracking frequency.
- **Likely Follow-Up:** *How does Redis approximate LRU without paying full linked-list memory overhead?* Answer: Redis samples a small random pool of keys (e.g., 5–10) and evicts the oldest one among the sample.
- **Common Trap:** Forgetting that TTL expiration and memory eviction are separate mechanisms—keys can be evicted *before* their TTL expires if memory fills up.
</details>

<details>
<summary>3. [Intermediate] What is a Cache Stampede (Thundering Herd) and how do you prevent it?</summary>

- **Concise Answer (2–5 sentences):** A cache stampede occurs when a very popular key expires or is evicted, and hundreds of concurrent requests simultaneously miss the cache and hit the database at once. You prevent it using request coalescing (`singleflight` / distributed mutex) so only one request queries the DB while others wait, or by refreshing hot keys asynchronously before their TTL expires.
- **Go Deeper:** Another clever technique is **probabilistic early expiration** (XFetch): as a key approaches its TTL, requests have a small increasing probability of recomputing it early in the background while still serving the valid value.
- **Likely Follow-Up:** *What if the single request holding the lock crashes?* Answer: Always set a short lease/TTL on the mutex lock so waiters don't deadlock forever.
- **Common Trap:** Thinking setting a longer TTL solves stampedes—it only delays them, and when the key finally expires under peak traffic, the impact is the same.
</details>

<details>
<summary>4. [Intermediate] Differentiate Cache Penetration vs. Cache Avalanche and how to mitigate each.</summary>

- **Concise Answer (2–5 sentences):** Cache penetration happens when clients repeatedly query keys that don't exist in either the cache or the DB, bypassing the cache every time. Cache avalanche happens when a huge batch of keys expires simultaneously (or the cache cluster crashes), slamming the DB. Mitigation: use Bloom filters or cache `null` values (short TTL) for penetration; add random jitter to TTLs and use circuit breakers for avalanche.
- **Go Deeper:** For example, if you import 1 million products at midnight with a fixed 1-hour TTL, all 1 million keys expire at 1:00 AM sharp. Adding `TTL = 3600 + random(0, 300)` spreads expirations smoothly over 5 minutes.
- **Likely Follow-Up:** *What is the downside of caching `null` values?* Answer: An attacker querying millions of random non-existent IDs could fill cache memory with `null` entries—so pair negative caching with a short TTL or a Bloom filter.
- **Common Trap:** Confusing stampede (one hot key) with avalanche (many keys / whole cache).
</details>

<details>
<summary>5. [Intermediate] How can Cache-Aside still serve stale data even if you delete the cache on write?</summary>

- **Concise Answer (2–5 sentences):** A classic race condition occurs when Thread A reads a cache miss and fetches old value $V_1$ from the DB, pauses, and meanwhile Thread B writes $V_2$ to the DB and deletes the cache key; then Thread A wakes up and writes stale $V_1$ into the cache. It stays stale until the next write or TTL expiry.
- **Go Deeper:** While rare (because reads are usually faster than writes), you can mitigate it with short TTLs as a safety net, delayed double-deletion, or versioning/compare-and-set when populating the cache.
- **Likely Follow-Up:** *Why do some teams use Change Data Capture (CDC) like Debezium to invalidate caches?* Answer: Streaming DB binlog updates asynchronously to invalidate/update Redis decouples app writes from cache logic and avoids app-level race conditions.
- **Common Trap:** Assuming "delete on write" guarantees strong consistency between cache and database.
</details>

<details>
<summary>6. [Intermediate] What is a "hot key" problem in a distributed cache, and how do you solve it?</summary>

- **Concise Answer (2–5 sentences):** In a sharded cache (like Redis Cluster), a single viral key (e.g., a celebrity's profile) hashes to one specific shard, overwhelming that shard's CPU/network while other shards are idle. Solutions include adding a small local in-process cache (L1) on app servers, or replicating the hot key across $N$ shards with a random suffix (`key#1` .. `key#N`).
- **Go Deeper:** With L1 + L2 (two-tier caching), app servers cache the top 0.1% hottest keys in local RAM for 1–5 seconds, absorbing 99% of network calls to Redis.
- **Likely Follow-Up:** *How do you detect hot keys in production?* Answer: Redis `hotkeys` monitoring, client-side sampling, or tracking top key prefixes in metrics.
- **Common Trap:** Scaling out the Redis cluster by adding more shards—a single key still lives on only one shard unless replicated!
</details>

<details>
<summary>7. [Advanced] Compare Redis and Memcached for system design interviews.</summary>

- **Concise Answer (2–5 sentences):** Memcached is a simple, multi-threaded, pure key-value in-memory cache with low memory overhead for small strings. Redis is primarily single-threaded for command execution, offers rich data structures (Lists, Sets, Sorted Sets, Hashes, Streams), optional persistence (RDB/AOF), replication, and Lua scripting. Use Memcached for simple, ultra-high-throughput string caching; use Redis when you need data structures, leaderboards, rate limiting, or persistence.
- **Go Deeper:** Because Memcached is multi-threaded, it can saturate many CPU cores on a single large box easily; Redis scales across cores by running multiple shards/processes (Redis Cluster).
- **Likely Follow-Up:** *Can Redis be used as a primary database?* Answer: Rarely for durable financial/core data (AOF can still lose ~1s of writes unless `fsync always` hurts performance), though it's great for ephemeral or reconstructible state.
- **Common Trap:** Saying Redis is *only* a cache—its Sorted Sets and atomic Lua scripts make it a staple for rate limiters, distributed locks, and leaderboards.
</details>

<details>
<summary>8. [Advanced] How does consistent hashing help when scaling a distributed cache?</summary>

- **Concise Answer (2–5 sentences):** Modulo hashing (`hash(key) % N`) remaps almost every key when a cache node is added or removed ($N \to N+1$), causing a massive cache miss storm against the database. Consistent hashing arranges nodes and keys on a hash ring so adding or removing a node only remaps roughly $1/N$ of the keys.
- **Go Deeper:** Using virtual nodes (vnodes) ensures keys are evenly distributed around the ring even with a small number of physical cache servers.
- **Likely Follow-Up:** *What happens if a cache node dies in consistent hashing?* Answer: Its keys automatically fall through to the next clockwise node on the ring; only $1/N$ of keys miss and repopulate from the DB.
- **Common Trap:** Forgetting virtual nodes—with only 3 physical nodes on a ring, hash distribution can be heavily skewed without vnodes.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A service receives 20,000 RPS. Cache hit rate is 90%. Cache hit takes 0.8 ms; cache miss + DB query takes 35 ms. What is the average latency and the DB QPS?
   - **Solution:**
     - Avg latency = $(0.90 \times 0.8) + (0.10 \times 35) = 0.72 + 3.50 = 4.22\text{ ms}$.
     - DB QPS = $20{,}000 \times 0.10 = 2{,}000\text{ QPS}$.

2. **Problem:** You need to cache 50 million user session objects, each averaging 1.5 KB (including key + Redis overhead). How much RAM do you need, and how many 32 GB cache nodes (keeping 25% headroom) should you provision?
   - **Solution:**
     - Total data = $50{,}000{,}000 \times 1{,}500\text{ B} = 75{,}000{,}000{,}000\text{ B} \approx 75\text{ GB}$.
     - Usable RAM per 32 GB node = $32 \times 0.75 = 24\text{ GB}$.
     - Nodes needed = $\lceil 75 / 24 \rceil = 4\text{ nodes}$ (plus replicas if HA is required).

---

## 14. Further Reading
- [Redis Documentation — Caching Patterns & Eviction](https://redis.io/docs/latest/develop/use/patterns/)
- [Meta Engineering — Scaling Memcache at Facebook](https://research.facebook.com/publications/scaling-memcache-at-facebook/)
- [AWS — Database Caching Strategies Using Redis](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/welcome.html)

---
**Navigation:** [Previous: Load Balancing](./01-load-balancing.md) | [Module Index](./README.md) | [Next: Databases at Scale](./03-databases-at-scale.md)
