# Invalidation Strategies

> "There are only two hard things in Computer Science: cache invalidation and naming things." — Choosing between TTL, explicit purge, and CDC-driven invalidation determines how fast stale data disappears and how safely your system survives out-of-order events.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Intermediate |
| **Prerequisites** | [Cache Patterns](./01-cache-patterns.md) |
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
- **Plain-English Definition:** Cache invalidation is the mechanism that removes or updates cached entries when the underlying source-of-truth data changes.
- **Formal Precision:** Given a backing store $DB$ undergoing state transitions $v_0 \to v_1 \to \dots$, an invalidation protocol bounds the **staleness window** $\Delta t$ (time-based) or **version skew** (event-based) between $C(k)$ and $DB(k)$.
- **Why It Exists:** Without invalidation, updates in the database remain invisible to readers until eviction. Conversely, naive invalidation across distributed services introduces race conditions where stale writes overwrite newer cache entries.

---

## 2. Intuition & Mental Model
- **TTL (Time-To-Live):** A printed newspaper—everyone reads today's edition until midnight, even if breaking news happens at 2 PM. Simple, zero coordination, bounded staleness.
- **Explicit Purge (App-Driven Delete):** Calling every branch office to shred an outdated memo the moment a policy changes. Fast when it works, but fragile if a phone call drops or arrives late.
- **CDC-Driven Invalidation (Change Data Capture):** A security camera watching the database's official ledger (WAL / binlog) and automatically broadcasting every committed change to a cache-invalidation worker.
- **Event-Bus Race:** Two couriers leave the building at different times; the slower courier carrying yesterday's memo arrives *after* the faster courier carrying today's memo and pins yesterday's memo back on the board.

---

## 3. How It Works Inside

### 1. CDC-Driven Invalidation Architecture
Instead of asking every microservice to remember to `DEL key` after every `UPDATE`, **Debezium** (or DynamoDB Streams / Postgres logical replication) tails the database **Write-Ahead Log (WAL)**, publishes ordered change events to Kafka, and a dedicated invalidation consumer deletes or updates L2 cache keys.

```mermaid
flowchart LR
    APP[Write Service] -->|1. COMMIT| DB[(Primary DB)]
    DB -->|2. WAL / Binlog| CDC[CDC Connector]
    CDC -->|3. Partitioned by key| K[Kafka Topic]
    K -->|4. Ordered Consume| INV[Invalidation Worker]
    INV -->|5. DEL / Versioned SET| L2[L2 Cache: Redis / Valkey]
```

*Legend: CDC-driven invalidation decouples writes from cache purges and preserves per-key commit order via WAL + partitioned Kafka topics.*

### 2. The Event-Bus Race Condition (Dual-Write Hazard)
If your app updates the DB and then publishes an invalidation event (or calls `cache.del(k)`) *without* WAL ordering:
1. **Thread A** updates `DB(k) = v1`, pauses (GC / network delay).
2. **Thread B** updates `DB(k) = v2`, calls `cache.set(k, v2)` (or `del(k)` + reader caches `v2`).
3. **Thread A** wakes up and calls `cache.set(k, v1)`—**permanently corrupting the cache with stale `v1`** until TTL expires.

---

## 4. Worked Math / Estimation / Simulation

### Staleness Window vs. Origin Miss Load (TTL Tuning)
Suppose a product catalog has **100,000 items**, queried at **10,000 QPS** total (uniformly for worst-case miss bound, though skewed in practice).
- **Short TTL (`10s`):** Max staleness is `10s`, but if `100,000` keys expire every `10s`, background/read misses can reach up to `100,000 / 10 = 10,000` DB queries/sec in the worst case (zero cache benefit on long-tail!).
- **Long TTL (`3600s` = 1 hour) + Event/CDC Purge:** Steady-state expiration misses drop to at most `100,000 / 3600 = 27.8` DB queries/sec (**360x lower**), while actual edits propagate in **`< 100 ms`** via CDC invalidation.

### CDC Invalidation Throughput Sizing
If your DB handles `5,000` writes/sec (`1 KB` WAL event each):
- CDC stream bandwidth = `5,000 * 1 KB = 5 MB/s` (`40 Mbps`), easily handled by a single Kafka partition group and 2–4 lightweight invalidation workers pipelining Redis `DEL` commands.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x Load:** Short TTLs (`30–300s`) + best-effort `cache.del(k)` after DB commit are simple and sufficient.
- **10x Load:**
  - **What saturates first:** Dual-write race conditions surface under higher concurrency; `KEYS *` / wildcard purges freeze Redis.
  - **Adaptation:** Replace wildcard purges with **tag/versioned keys** or explicit key lists; move to **CDC-driven invalidation** for core entities.
- **100x Load:**
  - **What saturates first:** Cross-region invalidation lag and fan-out storms when 1 entity edit invalidates 10,000 derived cache keys (e.g., an author updates their name, invalidating 10,000 cached article pages).
  - **Adaptation:** Normalize cached objects (cache `author` separately from `article_body` and assemble at edge/app), or use **surrogate keys / cache tags** at the CDN (Fastly/Cloudflare) and **versioned keys** in L2.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Event-Bus Out-of-Order Race** | Stale data persists in cache long after write | Concurrent writes race between DB commit and cache update | Use **CDC (WAL order)**, **versioned keys** (`SET k v` only if `ver > cached_ver`), or `DEL` + short TTL safety net |
| **Mass Purge Storm (Wildcard `DEL`)** | Redis stalls for seconds; DB melts from simultaneous misses | Admin/deploy triggers `FLUSHALL` or deletes millions of keys at once | Never `FLUSHALL` in prod; use **key versioning** (bump prefix `v2:` and let `v1:` expire naturally) or staggered soft-purges |
| **CDC Lag Spike During Bulk DB Migration** | Cache stays stale for minutes during `UPDATE` backfill | Batch SQL migration floods WAL/Kafka with millions of non-user-facing events | Rate-limit backfills; filter irrelevant columns in CDC; keep TTL as an upper bound |
| **CDN Purge Rate-Limit Exhausted** | Edge serves stale content during rapid edits | Calling CDN purge API on every DB write exceeds vendor rate limits | Batch purges, use `stale-while-revalidate`, or purge by **Surrogate-Key** tag |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **TTL Only** | Zero write-path complexity; self-healing | Bounded staleness (`TTL`); short TTLs hurt hit rate | Feeds, recommendations, analytics, metrics |
| **App-Driven Explicit `DEL`** | Low latency (`< 5 ms`); no extra infra | Dual-write failure & race hazards; every writer must remember | Simple monoliths with low write concurrency |
| **CDC-Driven Invalidation** | Follows exact DB commit order; decouples writers from cache | Extra infra (Debezium + Kafka); replication lag (`50–500 ms`) | Microservices sharing DB state; high-consistency caches |
| **Versioned Keys (No Delete)** | Zero race conditions; instant atomic cutover | Old versions occupy RAM until TTL/LRU eviction | Configs, feature flags, immutable snapshots, ML models |

---

## 8. When to Use (and When NOT to Use)
- **Always** attach a **TTL** as a safety net, even when using explicit purge or CDC (if an invalidation message is lost, the TTL guarantees eventual self-healing).
- **Use CDC-driven invalidation** when multiple services or batch jobs mutate the same DB tables and you cannot trust every writer to invalidate caches cleanly.
- **Do NOT use `KEYS *` or `FLUSHALL`** in production Redis/Valkey—`KEYS *` blocks the single-threaded event loop `O(N)`.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should you always set a TTL even if you explicitly delete cache keys on every database write?</summary>

- **Concise Answer:** Explicit deletes can fail (network drop, app crash between DB commit and Redis `DEL`, or an ad-hoc SQL admin edit), so TTL acts as a bounded self-healing safety net.
- **Go Deeper:** Without a TTL, a single missed invalidation leaves corrupted/stale data in cache until LRU happens to evict it—which for a hot key might be never.
- **Common Trap:** Setting identical TTLs (e.g., `3600s`) on a bulk-loaded dataset, causing synchronized expiration stampedes an hour later—always add **random jitter** (e.g., `3600s ± 10%`).
</details>

<details>
<summary>2. [Intermediate] How does CDC-driven invalidation solve the dual-write problem?</summary>

- **Concise Answer:** The application only writes to one system (the DB), and the DB's Write-Ahead Log (WAL) serves as the single ordered source of truth for cache invalidation events.
- **Go Deeper:** Because Debezium/CDC reads the WAL in exact commit sequence and publishes to a Kafka topic partitioned by primary key, invalidations arrive at the cache in commit order. Even if the invalidation worker crashes, Kafka offsets let it replay from the last checkpoint without losing events.
- **Common Trap:** Assuming CDC gives synchronous read-your-own-writes—CDC has `50–500 ms` of async lag, so the writer itself might still read stale cache immediately after committing unless you handle read-your-writes separately.
</details>

<details>
<summary>3. [Intermediate] You have 10,000 cached article pages that embed the author's display name. When the author renames themselves, how do you invalidate without scanning 10,000 keys?</summary>

- **Concise Answer:** Either normalize the cache (cache `author:{id}` separately from `article:{id}` and compose them) or use **Surrogate Keys / Cache Tags** (or an indirection version key `author:{id}:ver`).
- **Go Deeper:** With **versioned keys**, `article:{id}` is stored under `article:{id}:author_v{N}` or embeds a lightweight lookup, or CDN/Varnish tags every article response with `Surrogate-Key: author-42` so a single `PURGE author-42` invalidates all 10,000 pages in `O(1)` at the edge.
- **Common Trap:** Running `SCAN` over millions of Redis keys on every author profile update.
</details>

<details>
<summary>4. [Advanced] Explain the "Delete-Before-Write vs. Delete-After-Write" debate in Cache-Aside.</summary>

- **Concise Answer:** Both have a race window; **Delete-After-Write** (write DB, then `DEL` cache) has a much smaller race window and is preferred when paired with a short TTL or delayed double-delete.
- **Go Deeper:** In *Delete-Before-Write* (`DEL` cache, then write DB), a concurrent reader immediately misses, reads the *old* DB value before the write commits, and writes the stale value back into cache—a very common race under load. In *Delete-After-Write*, the race only happens if a reader misses *before* the DB write commits AND its `cache.set(old)` arrives *after* the writer's `cache.del()`. Because DB writes are usually slower than cache `SET`s, that interleaving is rare—and can be eliminated completely with **Facebook-style leases** or **versioned writes**.
- **Common Trap:** Claiming "write DB then `DEL` cache" is 100% race-free.
</details>

<details>
<summary>5. [Advanced / Spike] A bulk pricing update modifies 500,000 SKUs in 10 seconds, and your CDC invalidation worker deletes all 500,000 cache keys. Seconds later, the DB crashes. What happened?</summary>

- **Concise Answer:** You triggered a **self-inflicted cache stampede**: 500,000 hot keys were invalidated simultaneously, forcing all incoming read traffic straight to the DB at once.
- **Go Deeper:** Instead of deleting 500,000 keys at once during a bulk update, either: (1) **write-through / warm** the new values into cache asynchronously in rate-limited batches, (2) use **Refresh-Ahead / stale-while-revalidate** so readers get the slightly stale price while a single-flight worker refreshes, or (3) throttle the bulk update itself.
- **Common Trap:** Treating invalidation as free—every `DEL` on a hot key converts future cache hits into origin DB reads.
</details>

---

## 10. Further Reading
- [Debezium Documentation — Outbox & CDC Cache Invalidation](https://debezium.io/documentation/)
- [Scaling Memcache at Facebook (Nishtala et al., NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)

---

**Navigation:** [Prev: 02 Eviction Policies](./02-eviction-policies.md) | [Module Index](./README.md) | [Next: 04 Cache Stampede & Thundering Herd](./04-cache-stampede-and-thundering-herd.md)
