# Cache Patterns

> Choosing between Cache-Aside, Read-Through, Write-Through, Write-Behind, and Refresh-Ahead determines your read/write latency, consistency window, and failure blast radius.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Beginner |
| **Prerequisites** | [Why & Where to Cache](./00-why-and-where-to-cache.md) |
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
- **Plain-English Definition:** Cache patterns define *who* talks to the database (the application or the cache itself) and *when* data moves between cache and database on reads and writes.
- **Formal Precision:** A caching topology specifies the control-plane and data-plane coordination protocol across three actors—**Client/Application ($A$)**, **Cache ($C$)**, and **Origin Store ($DB$)**—governing miss hydration, write propagation, and durability guarantees.
- **Why It Exists:** No single pattern fits all workloads. A read-heavy social profile needs lazy loading (Cache-Aside), a financial ledger needs synchronous durability (Write-Through), and an IoT telemetry counter needs batched write absorption (Write-Behind).

---

## 2. Intuition & Mental Model
- **Cache-Aside (Lazy Loading):** You check your notebook first; if it's blank, you walk to the archive, read the book, and copy the answer into your notebook for next time.
- **Read-Through:** You ask the librarian (the cache); if the librarian doesn't have it on their desk, *they* fetch it from the archive and hand it to you.
- **Write-Through:** Every time you update a record, you write it to the desk copy *and* wait for the archive to stamp it before walking away.
- **Write-Behind (Write-Back):** You jot updates on a fast notepad and say "done!" immediately; a courier batches and delivers them to the archive every few seconds.
- **Refresh-Ahead:** A smart assistant notices a popular page is about to expire and fetches a fresh copy *before* anyone asks for it.

---

## 3. How It Works Inside

### 1. Cache-Aside vs. Read-Through (Read Path)
In **Cache-Aside**, the application orchestrates both Cache and DB. In **Read-Through**, the application only talks to the Cache, which has a loader plugin to query the DB on a miss.

```mermaid
flowchart LR
    subgraph CacheAside[Cache-Aside]
        A1[App] -->|1. GET k| C1[Cache]
        A1 -->|2. On Miss: SELECT| D1[(DB)]
        A1 -->|3. SET k| C1
    end
    subgraph ReadThrough[Read-Through]
        A2[App] -->|1. GET k| C2[Cache Provider]
        C2 -->|2. On Miss: Load| D2[(DB)]
    end
```

*Legend: Cache-Aside puts miss-handling logic in the application; Read-Through delegates DB loading to the cache layer.*

### 2. Write-Through vs. Write-Behind (Write Path)
- **Write-Through:** `App -> Cache -> (sync) DB -> ack`. Cache and DB stay synchronized on writes, at the cost of higher write latency (`Cache RTT + DB RTT`).
- **Write-Behind (Write-Back):** `App -> Cache -> ack`, then `Cache -> (async batch) DB`. Dramatically reduces DB write QPS via coalescing (e.g., 1,000 counter increments become 1 DB `UPDATE`), but risks **data loss** if the cache node crashes before flushing.

### 3. Refresh-Ahead
- When a cached key with `TTL = T` is read within the refresh window (e.g., remaining TTL `< 0.2 * T`), the cache returns the current value immediately (`< 1 ms`) and **asynchronously** refreshes it from the DB in the background.

---

## 4. Worked Math / Estimation / Simulation

### Write Amplification & Coalescing Math (Write-Through vs. Write-Behind)
Suppose a live video stream receives **50,000 "like" clicks/sec** across **500 active streams** (`100` writes/sec per stream).
- **Write-Through:** Every click writes to Cache (`0.5 ms`) + DB (`5 ms`):
  - DB Write Load = `50,000` writes/sec. At ~`5,000` TPS per primary DB, you need **10 sharded DB primaries** just for like counters.
- **Write-Behind (5-second flush batching):** Cache increments an in-memory counter (`INCR`) and flushes dirty keys to DB every `5s`:
  - Max dirty keys per flush = `500` active streams.
  - DB Write Load = `500 / 5s = 100` batch updates/sec (**500x reduction** in DB write QPS).
  - **Trade-off:** Up to `5s` of counter increments could be lost if the cache node dies without replication.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x Load:** Cache-Aside works cleanly for almost all CRUD workloads; simple to debug and framework-agnostic.
- **10x Load:**
  - **Cache-Aside:** Misses on cold keys can cause duplicate DB reads; add single-flight coalescing.
  - **Write-Through:** DB write latency becomes the bottleneck on write-heavy endpoints.
  - **Write-Behind:** Batching absorbs 10x write bursts, provided the flush queue does not grow unboundedly.
- **100x Load:**
  - **Cache-Aside + Refresh-Ahead:** Hot keys never expire synchronously on the user's critical path; background workers refresh them before TTL expiry.
  - **Write-Behind:** Must be backed by a durable append-only log (e.g., Kafka or Redis AOF + replicas) if data loss is unacceptable, effectively evolving into an **event-sourced write pipeline**.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Cache-Aside Concurrent Write Race** | Stale value stuck in cache until TTL | Thread A reads old DB value, pauses, then overwrites Thread B's newer cache write | Delete cache key on write instead of updating it; use versioned keys or leases |
| **Write-Behind Node Crash** | Recent writes vanish permanently | Dirty buffer in cache RAM lost before async DB flush | Enable synchronous cache replication (or WAL/Kafka) for critical writes; use Write-Behind only for loss-tolerant counters/telemetry |
| **Write-Through Cold Cache Pollution** | Cache fills with write-once data | Writing every new row to cache evicts hot read keys | Only populate cache on write if the key is likely to be read soon (or use separate admission filter) |
| **Refresh-Ahead Thundering Background Jobs** | DB overwhelmed by background refreshes | Too many keys enter the refresh window simultaneously during a burst | Cap concurrent background refresh workers and add jitter to TTLs |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Cache-Aside** | Simple; resilient to cache outage (falls back to DB); only caches read keys | First read misses; 3 network trips on miss; race conditions on concurrent writes | General-purpose read-heavy web apps (80% of use cases) |
| **Read-Through** | Cleaner app code; centralized loading logic | Requires cache provider plugin support; still misses on cold keys | Standardized data-access layers (e.g., JVM Caffeine/Hazelcast, DynamoDB DAX) |
| **Write-Through** | Cache rarely stale for written keys; durable on ack | Higher write latency (`2x` hops); pollutes cache with unread writes | Read-after-write consistency needed with moderate write volume |
| **Write-Behind** | Ultra-low write latency; massive DB write coalescing | Risk of data loss; complex recovery and ordering | High-frequency counters, view counts, IoT telemetry, leaderboards |
| **Refresh-Ahead** | Near-zero p99 tail latency for hot keys (no sync miss) | Wasted DB refreshes if key popularity drops; complex tuning | Predictably hot keys with strict p99 latency SLAs |

---

## 8. When to Use (and When NOT to Use)
- **Use Cache-Aside** as your default starting point for read-heavy services.
- **Use Write-Through** when you already have Read-Through and cannot tolerate stale reads immediately after a write.
- **Use Write-Behind** only when you can tolerate losing the last few seconds of writes (e.g., analytics, view counters) *or* have durable replication.
- **Do NOT use Write-Behind** for financial transactions, inventory decrements, or auth state.
- **Do NOT use Refresh-Ahead** on millions of long-tail keys—you will waste DB capacity refreshing keys nobody reads again.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is Cache-Aside more resilient to a cache outage than Read-Through?</summary>

- **Concise Answer:** In Cache-Aside, the application owns the fallback path to the database, so it can bypass an unreachable cache; in Read-Through, if the cache service is down, the app's read path is blocked unless it has a fallback circuit breaker.
- **Go Deeper:** In both patterns, a total cache outage can still overload the DB if you don't shed load. However, Cache-Aside makes it trivial to toggle caching off via a feature flag or circuit breaker in the app.
- **Common Trap:** Assuming Read-Through automatically protects the DB during a cache outage—if the cache process itself crashes, the app cannot reach the DB through it.
</details>

<details>
<summary>2. [Intermediate] In Cache-Aside, why is it usually safer to DELETE the cache key on a DB write rather than UPDATE it?</summary>

- **Concise Answer:** Updating the cache on concurrent writes can leave stale data indefinitely if two writes execute in opposite order between the DB and the cache.
- **Go Deeper:** Suppose Writer 1 writes `v1` to DB, Writer 2 writes `v2` to DB, then Writer 2 updates Cache to `v2`, and finally Writer 1 (delayed by GC/network) updates Cache to `v1`. Now DB has `v2` and Cache has `v1` until TTL expires. Deleting the key forces the next read to fetch the latest committed state (though read-write races still exist—see [06-cache-consistency-and-versioned-keys.md](./06-cache-consistency-and-versioned-keys.md)).
- **Common Trap:** Thinking `DELETE` eliminates all race conditions—a concurrent reader can still read stale DB state before a write commits and write it back to the empty cache.
</details>

<details>
<summary>3. [Intermediate] When does Write-Through hurt cache hit rates?</summary>

- **Concise Answer:** When your workload writes many records that are rarely or never read (e.g., audit logs, cold user signups), Write-Through pollutes the cache and evicts hot read keys.
- **Go Deeper:** Combine Write-Through with an eviction policy that resists write-once pollution (like W-TinyLFU) or only update the cache on write *if the key already exists in cache* (Write-Update / Write-Invalidate).
- **Common Trap:** Enabling Write-Through globally on a table where 90% of writes are historical records.
</details>

<details>
<summary>4. [Advanced] How would you design a Write-Behind pipeline for a viral "view counter" that cannot lose more than 1% of counts during a node failure?</summary>

- **Concise Answer:** Buffer increments in Redis/Valkey with `AOF` + asynchronous replica, or shard increments into Kafka and flush aggregated batches to the DB every few seconds.
- **Go Deeper:** Pure in-memory Write-Behind inside a single app pod loses everything on pod eviction/OOM. Using Kafka or Redis Streams gives durable batching: consumers aggregate 5-second windows in memory and issue `UPDATE videos SET views = views + delta` idempotently using offset/window IDs.
- **Common Trap:** Issuing `SET views = X` instead of `views = views + delta` from multiple workers, which causes lost updates.
</details>

<details>
<summary>5. [Advanced / Spike] You enabled Refresh-Ahead on 10 million user profiles, and DB CPU jumped 3x during off-peak hours. Why?</summary>

- **Concise Answer:** Any read near the end of a key's TTL triggers a background refresh, so even infrequent bot/crawler scans keep refreshing millions of cold profiles.
- **Go Deeper:** Refresh-Ahead should only trigger for **hot keys** (e.g., keys with `> N` hits in the last window) or use a tiny bounded worker pool. Otherwise, a search-engine crawler hitting 5M cold profiles triggers 5M background DB queries.
- **Common Trap:** Treating Refresh-Ahead as a free optimization without gating it on access frequency.
</details>

---

## 10. Further Reading
- [AWS ElastiCache — Caching Strategies (Lazy Loading, Write-Through)](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html)
- [Caffeine Cache Wiki — Refresh-Ahead & Loading](https://github.com/ben-manes/caffeine/wiki/Refresh)

---

**Navigation:** [Prev: 00 Why & Where to Cache](./00-why-and-where-to-cache.md) | [Module Index](./README.md) | [Next: 02 Eviction Policies](./02-eviction-policies.md)
