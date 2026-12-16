# Cache Write Patterns `[code]`

> How mutations flow through cache and storage—balancing write latency, durability, coalescing efficiency, and cross-store consistency.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching (Pattern) |
| **Level** | Intermediate -> Advanced |
| **Prerequisites** | [Read Patterns](./01-read-patterns.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Patterns & Diagram](#3-the-patterns--diagram)
4. [Deep Dive: Non-Atomicity, Durability & Coalescing](#4-deep-dive-non-atomicity-durability--coalescing)
5. [Worked Simulation: Volatile vs. Durable Write-Behind](#5-worked-simulation-volatile-vs-durable-write-behind)
6. [Comparison Table](#6-comparison-table)
7. [Implementation Sketch (Node.js)](#7-implementation-sketch-nodejs)
8. [Scaling Behaviour & Traffic Spikes (1x -> 10x -> 100x)](#8-scaling-behaviour--traffic-spikes-1x---10x---100x)
9. [Where It Breaks & Failure Modes](#9-where-it-breaks--failure-modes)
10. [Real-World Examples (DOCUMENTED / INFERRED)](#10-real-world-examples-documented--inferred)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. The Problem

When data changes, keeping the cache and the database aligned is harder than serving reads:
- Updating **both** cache and DB synchronously adds latency and introduces **non-atomic partial failure** (what if the DB write succeeds and the cache write fails, or vice versa?).
- Updating **only** the cache first for ultra-fast writes risks **catastrophic data loss** if the cache node crashes before flushing to disk.
- Writing **every** hot counter or telemetry tick directly to the DB saturates disk IOPS under `10x–100x` write spikes.

---

## 2. Forces & Constraints

- **Durability vs. write latency:** Synchronous DB commits guarantee durability (`10–50 ms`); asynchronous Write-Behind returns in `~1 ms` but requires a **durable append-only log** to avoid losing acknowledged writes.
- **No distributed atomic transactions across Redis + SQL:** Redis and PostgreSQL/MySQL do not share a cheap, low-latency 2PC transaction. Either one can fail independently.
- **Write amplification vs. cache pollution:** Writing bulk/rarely-read rows into the cache evicts hot read keys.

---

## 3. The Patterns & Diagram

```mermaid
flowchart LR
    subgraph WT["Write-Through"]
        A1["App"] -->|"1. Write"| C1["Cache"]
        C1 -->|"2. Sync Write"| D1["Origin DB"]
    end
    subgraph WB["Write-Behind (Write-Back)"]
        A2["App"] -->|"1. Write + Enqueue"| C2["Cache + Durable Log"]
        C2 -.->|"2. Async Batch Flush"| D2["Origin DB"]
    end
    subgraph WA["Write-Around"]
        A3["App"] -->|"1. Direct Write"| D3["Origin DB"]
        A3 -.->|"Optional DEL"| C3["Cache"]
    end
```

*Legend: Solid arrows are synchronous on the caller's critical path; dashed arrows are asynchronous or optional invalidations.*

1. **Write-Through:** Writes go synchronously to the cache and the DB before acknowledging the client. Reads are always warm, but write latency equals `L_cache + L_db`.
2. **Write-Behind (Write-Back):** Writes update the cache (and a durable queue/WAL) immediately (`~1 ms`), and a background worker flushes batched/coalesced updates to the DB asynchronously.
3. **Write-Around:** Writes go directly to the DB, bypassing the cache (optionally deleting an existing stale key). Reads populate the cache lazily via Cache-Aside.

---

## 4. Deep Dive: Non-Atomicity, Durability & Coalescing

### 4.1 Write-Through Non-Atomicity
Even when a wrapper executes `cache.set(k, v)` and `db.upsert(k, v)` synchronously, the two operations are **not atomic**:
- **Partial failure:** If `db.upsert` succeeds and `cache.set` times out, the cache retains stale data until TTL expiry. If `cache.set` runs first and `db.upsert` rolls back, the cache holds **phantom uncommitted data**.
- **Concurrent write reordering:** Writer A writes `v1` to DB, Writer B writes `v2` to DB, then Writer B writes `v2` to cache, and finally delayed Writer A writes `v1` to cache—leaving the DB at `v2` and the cache stuck at `v1`.
- **Rule of thumb:** Always commit to the authoritative **DB first**, and either **delete** the cache key or attach a **monotonic version** (`version` / `updated_at`) so older writes cannot overwrite newer ones.

### 4.2 Production-Grade Write-Behind Requirements
Naive Write-Behind (buffering dirty keys in an in-memory array) loses data on process crash or OOM. Production Write-Behind requires **four pillars**:
1. **Durable Queue (WAL / Kafka / Redis Streams):** Append every mutation to replicated, disk-backed storage before acknowledging the caller.
2. **Per-Key Ordering:** Partition the durable log by `key` (e.g., Kafka partition key = `entity_id`) so updates for the same entity are never reordered across workers.
3. **Write Coalescing:** If key `post:99:likes` is incremented `500` times in a `1`-second batch window, flush **1** combined update (`+500` or latest snapshot) to the DB instead of `500` SQL `UPDATE`s.
4. **Idempotent Writes & Replay Safety:** Consumers crash *after* writing to the DB and *before* committing the queue offset. DB flushes must be **idempotent** (e.g., `INSERT ... ON CONFLICT DO UPDATE` with `WHERE db.version < incoming.version`, or deduplication by `mutation_id`), and you must avoid **partial-update pitfalls** (e.g., flushing `delta: +1` twice double-counts; prefer full-state snapshots with monotonic versions or idempotent delta IDs).

---

## 5. Worked Simulation: Volatile vs. Durable Write-Behind

In our Node.js `v24.11.1` crash-recovery simulation (`sdc_results.json`, `"simulation, illustrative"`), `100` acknowledged writes are buffered for async DB flushing, and the worker crashes after processing item `40`:

| Mode | Total Acked Writes | Persisted Before Crash | Lost on Crash | Final DB Records After Recovery |
| :--- | :--- | :--- | :--- | :--- |
| **Volatile In-Memory Queue** | `100` | `40` | **`60 lost`** | `40` (permanent data loss) |
| **Durable Log + Idempotent Upsert** | `100` | `40` | **`0 lost`** | **`100`** (replays from offset `38` covering `39–40` idempotently) |

*Takeaway:* Never acknowledge a write to a user from a volatile memory buffer unless data loss is explicitly acceptable (e.g., approximate view counters).

---

## 6. Comparison Table

| Pattern | Write Latency | Read After Write | Durability Risk | DB Write Load | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Write-Through** | High (`L_cache + L_db`) | Warm hit (unless partial fail) | Low (DB committed sync) | `1:1` with app writes | Read-heavy + write-moderate entities needing warm cache |
| **Write-Behind** | Lowest (`~1 ms`) | Warm hit (cache updated first) | **High** if volatile; **Low** with durable log | **Dramatically reduced** via batching/coalescing | High-frequency counters, telemetry, gaming state, shopping carts |
| **Write-Around** | Moderate (`L_db`) | Cold miss on first read | Low (DB committed sync) | `1:1` with app writes | Bulk imports, logs, write-once/read-rarely payloads |

---

## 7. Implementation Sketch (Node.js)

> Per `SDC-ADR-001` & `SDC-ADR-003`: verified pure-logic Node.js `v24.11.1` patterns.

```js
// 1. Write-Through (DB-first + versioned cache write)
async function writeThrough(db, redis, key, payload, version) {
  await db.upsert(key, payload, version); // Authoritative commit first
  try {
    await redis.set(key, JSON.stringify({ payload, version }), 'EX', 300);
  } catch (err) {
    // Non-atomic fallback: best-effort DEL or let TTL expire; log for reconciliation
    await redis.del(key).catch(() => {});
  }
}

// 2. Write-Behind with Coalescing + Idempotent Batch Flush (abstracted durable log)
class CoalescingWriteBehind {
  constructor(durableLog, db) {
    this.durableLog = durableLog; // e.g., Kafka / Redis Streams
    this.db = db;
  }

  async write(key, snapshot, version) {
    // Persist to durable log before acknowledging caller
    await this.durableLog.append({ key, snapshot, version });
  }

  async flushBatch(records) {
    // Coalesce multiple updates for the same key, keeping highest version
    const latestByKey = new Map();
    for (const rec of records) {
      const prev = latestByKey.get(rec.key);
      if (!prev || rec.version > prev.version) {
        latestByKey.set(rec.key, rec);
      }
    }
    // Idempotent DB upsert guarded by monotonic version
    for (const rec of latestByKey.values()) {
      await this.db.upsertIfNewer(rec.key, rec.snapshot, rec.version);
    }
  }
}

// 3. Write-Around (DB write + invalidate existing cache entry)
async function writeAround(db, redis, key, payload) {
  await db.upsert(key, payload);
  await redis.del(key); // Prevent stale read if key was previously cached
}
```

---

## 8. Scaling Behaviour & Traffic Spikes (1x -> 10x -> 100x)

| Load Tier | Write-Through | Write-Behind (Durable + Coalescing) | Write-Around |
| :--- | :--- | :--- | :--- |
| **1x** | Smooth; DB handles `1:1` writes. | Smooth; batches every `100–500 ms`. | Smooth; avoids polluting cache. |
| **10x** | DB write IOPS & lock contention climb linearly. | **Coalescing shines:** `10x` writes to hot keys collapse into `~1x` DB batch upserts. | DB takes `10x` writes directly; cache hit ratio stays high for hot reads. |
| **100x (Write Spike)** | **DB primary saturates**; cache writes queue behind slow DB commits. | Durable log absorbs burst (backpressure buffer); DB flushes at steady max throughput, though **replication/flush lag grows**. | DB write pool saturates unless buffered by a queue; read cache unaffected. |

---

## 9. Where It Breaks & Failure Modes

See [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md) for canonical definitions.

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Split-Brain / Stale Cache** | Cache shows old or phantom data after Write-Through error. | Cache and DB updated non-atomically; partial failure or out-of-order writes. | Write DB first; use `DEL` or Lua version-check on cache; pair with CDC. |
| **Write-Behind Data Loss** | Recent writes vanish after pod restart/OOM. | Dirty writes buffered only in process RAM or unpersisted cache. | Back Write-Behind with Kafka / Redis Streams (`AOF everysec` + replication). |
| **Double-Applied Partial Update** | Counters jump by `2x` after worker crash. | Replaying non-idempotent `+= delta` operations on log retry. | Use full-state snapshots with monotonic versions or deduplicate by `event_id`. |
| **Cache Pollution (Missed Write-Around)** | Read hit ratio drops during bulk backfill. | Using Write-Through for bulk/cold data evicts hot working set. | Switch bulk/cold ingestion paths to **Write-Around**. |

---

## 10. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Linux Page Cache & OS Filesystems:** Classic Write-Back caching—dirty pages are marked in RAM and flushed asynchronously by kernel flush threads (`pdflush`/writeback) to disk, trading crash window (mitigated by journaling/fsync) for massive write coalescing.
- **DOCUMENTED — Database Buffer Pools (InnoDB / PostgreSQL):** Modifications hit in-memory buffer pages + append-only **Redo/WAL log** synchronously, while dirty data pages are flushed to table files asynchronously (Write-Behind with WAL durability).
- **INFERRED — Social Media Like/View Counters:** High-velocity counters increment in Redis/Kafka and coalesce in `1–5 s` windows before batch-updating the relational DB, preventing row-lock storms on viral posts.

---

## 11. Interview Questions

<details>
<summary>1. [Basic] Why would you choose Write-Around over Write-Through for a bulk data import pipeline?</summary>

- **Concise Answer:** Write-Around prevents newly imported, rarely-read rows from filling the cache and evicting the active hot working set.
- **Go Deeper:** If you import `10M` historical records via Write-Through into a `10 GB` cache, you thrash the cache and trigger misses for active users. With Write-Around, only records that users actually read get lazily cached.
- **Common Trap:** Forgetting to `DEL` an existing key during Write-Around if the bulk job *updates* records that are already cached—causing stale reads until TTL expiry.
</details>

<details>
<summary>2. [Intermediate] Write-Through updates both cache and DB. Why does it still suffer from race conditions?</summary>

- **Concise Answer:** Because cache and DB writes are not wrapped in a single atomic distributed transaction, two concurrent writers can commit to the DB in order `A -> B` and update the cache in order `B -> A`.
- **Go Deeper:** Additionally, if the DB commit succeeds and the cache `SET` fails (network blip), the cache stays stale. Using monotonic version numbers (e.g., Lua script checking `incoming.version > cached.version`) or deleting the cache key after DB commit eliminates most reordering bugs.
- **Common Trap:** Assuming "synchronous" means "atomic."
</details>

<details>
<summary>3. [Intermediate] In Write-Behind, why is `counter += 1` dangerous during crash recovery, and how do you fix it?</summary>

- **Concise Answer:** If a worker applies `counter += 1` to the DB and crashes before committing its queue offset, replaying that message applies `+1` a second time.
- **Go Deeper:** Two fixes: (1) **Idempotent snapshot + version:** cache computes the new total `42 (v=10)` and DB runs `SET count = 42 WHERE version < 10`; or (2) **Deduplication table:** record `event_id` in the same DB transaction as `count = count + delta`.
- **Common Trap:** Relying on "at-most-once" delivery to avoid double-counting—which silently drops data on crash instead.
</details>

<details>
<summary>4. [Advanced] Under a 100x write spike, your Write-Behind consumer lags by 5 minutes. What breaks for users?</summary>

- **Concise Answer:** Users reading from the cache see their latest writes (if cache is hot), **unless** the key is evicted under memory pressure—in which case a Read-Through miss loads `5`-minute-old data from the lagging DB!
- **Go Deeper:** Even worse, if the cache evicts a dirty key that hasn't flushed to the DB yet, you lose consistency between cache and DB until the flush catches up. Mitigation: never evict unflushed dirty keys (separate dirty buffer / durable log from read cache), and apply backpressure or scale partitioned consumers.
- **Common Trap:** Mixing volatile read-eviction caches with un-flushed Write-Behind dirty state.
</details>

<details>
<summary>5. [Curveball] You switch a financial ledger service to Write-Behind for 1ms writes. The interviewer asks how you guarantee zero lost transactions on a zone outage. What is your answer?</summary>

- **Concise Answer:** You can't get `1 ms` single-AZ writes *and* zero-data-loss multi-AZ durability—sync multi-AZ replication itself costs `1–3+ ms` RTT, and for a financial ledger, Write-Behind violates strict durability/consistency expectations.
- **Go Deeper:** Even with a multi-AZ synchronous Kafka log, if a write fails downstream validation (e.g., insufficient funds discovered during DB flush), you've already returned `200 OK` to the user. Financial ledgers belong on synchronous ACID writes (or Saga/outbox), not Write-Behind caches.
- **Common Trap:** Trying to engineer Write-Behind for a workload where synchronous ACID commit is non-negotiable.
</details>

---

## 12. Further Reading
- [Cache Invalidations](./04-invalidation-strategies.md)
- [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md)

---

**Navigation:** [Prev: Read Patterns](./01-read-patterns.md) | [Module Index](./README.md) | [Next: TTL Expiry and Jitter](./03-ttl-expiry-and-jitter.md)
