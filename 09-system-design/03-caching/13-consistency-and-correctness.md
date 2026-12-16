# Cache Consistency and Correctness

> How to bound stale reads, prevent out-of-order cache overwrites, preserve read-your-writes guarantees, and keep the cache strictly a derived view of the source of truth.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching & Consistency |
| **Level** | Intermediate -> Advanced |
| **Prerequisites** | [Invalidation Strategies](./04-invalidation-strategies.md), [Distributed Cache Architecture](./12-distributed-cache-architecture.md) |
| **Time to Read** | 25–30 minutes |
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

Caching introduces a second copy of state. The moment state exists in two places—a **source of truth (SoT)** such as PostgreSQL and a **derived cache** such as Redis or an in-process `Map`—every concurrent read and write creates a race window.

**Cache consistency** is not a binary property; it is a spectrum of guarantees:
- **Strong consistency (linearizable):** A read after a committed write never returns the old value. True linearizability across an external cache and database requires distributed locks or synchronous two-phase coordination, which destroys the latency benefit of caching.
- **Read-your-writes (session consistency):** A user who updates their profile or posts a comment immediately sees their own update on subsequent reads, even if other users briefly see the previous version.
- **Bounded staleness:** Reads may return stale data, but only up to a known bound (for example, `<= 5 s` via TTL or CDC lag).
- **Monotonicity:** Once a client observes version `v2`, it never regresses to `v1` on a subsequent read.

---

## 2. Intuition & Mental Model

Think of a cache as a **printed snapshot of a live ledger**:
- The ledger (database) is the only authoritative record.
- Every cached entry is a **derived view** with an expiry time and, ideally, a version number.
- The hardest correctness bug in caching is **not** a missed invalidation—it is an **out-of-order fill**: a slow reader fetches `v1` from the database, gets paused by GC or network jitter, a writer commits `v2` and deletes the cache key, and then the slow reader wakes up and writes `v1` into the empty cache slot, poisoning it until the TTL expires.

### Core Correctness Invariants
1. **Never treat cache as SoT:** Any key can disappear at any microsecond due to eviction, restart, or failover.
2. **Idempotent fills:** Computing and writing a cache value must be safe to repeat without side effects.
3. **Monotonic writes or leases:** A stale fill must never overwrite a newer mutation or a newer version.

---

## 3. How It Works Inside

### 3.1 The Classic Stale-Set Race & Three Fixes

```mermaid
sequenceDiagram
    participant R as Slow Reader
    participant C as Cache (Redis)
    participant D as Database (SoT)
    participant W as Writer

    R->>C: GET item:1 (MISS)
    R->>D: SELECT item:1 -> v1
    Note over R: Paused (GC / network delay)
    W->>D: UPDATE item:1 -> v2
    W->>C: DEL item:1
    R->>C: SET item:1 = v1 (STALE OVERWRITE!)
```

*Legend: Without fencing, a slow reader's `SET` resurrects `v1` after the writer has already committed `v2` and invalidated the cache.*

Three mechanisms eliminate this race:

1. **Version Stamps & Lua Compare-and-Set (CAS):**
   Store `{ version, payload }` in the cache. A Redis Lua script compares the incoming `version` against the stored `version` and rejects writes where `incoming_version <= stored_version`. Note that if the writer *deleted* the key (`DEL`), a naive CAS sees an empty slot and still writes `v1`—which is why you pair deletion with **tombstone versions** or **leases**.

   ```lua
   -- Version-checked SET (Lua CAS in Redis)
   -- KEYS[1] = cache key, ARGV[1] = new_version, ARGV[2] = payload, ARGV[3] = ttl_ms
   local cur = redis.call("HGET", KEYS[1], "ver")
   if cur and tonumber(cur) >= tonumber(ARGV[1]) then
     return 0
   end
   redis.call("HSET", KEYS[1], "ver", ARGV[1], "val", ARGV[2])
   redis.call("PEXPIRE", KEYS[1], ARGV[3])
   return 1
   ```

2. **Facebook Memcache Leases (Nishtala et al., NSDI 2013):**
   When a read misses, Memcache issues a **64-bit lease token** bound to that key.
   - Only the holder of the active lease may populate the cache (`SET` with lease token).
   - If a writer mutates the database and sends `DELETE` to Memcache before the slow reader returns, Memcache **invalidates the outstanding lease token**.
   - When the slow reader finally arrives with the old lease token, Memcache rejects its `SET` (preventing the stale overwrite). Concurrent missers receive a brief retry/wait signal or stale value (`hot-miss`), collapsing thundering herds at the same time.

3. **Delayed Double-Delete + CDC Outbox:**
   When a writer updates the DB, it deletes the cache key, commits, and schedules a second delete (or lets a CDC stream like Debezium over Kafka/WAL emit the authoritative delete/upsert). Even if a slow reader wrote `v1` in the race window, the asynchronous CDC consumer overwrites or deletes it within milliseconds.

### 3.2 Read-Your-Writes (RYW) Patterns
- **Sticky / Primary Read Routing:** After a user writes, set a short-lived signed cookie or session flag (`ryw_until = now + 5s`) that routes that user's reads to the primary DB or bypasses stale L1 caches.
- **Write-Through for User-Owned State:** On mutation, update the DB and immediately update (or version-stamp) the user's cache entry synchronously before returning `200 OK`.
- **Client-Side Version Vector:** Return `entityVersion` in the write response; subsequent reads pass `minVersion` and reject any cached copy with `ver < minVersion`.

### 3.3 Correctness Checklist
- [ ] Every cached object carries a `schemaVersion` (or key prefix `v2:`) so rolling deploys never crash on deserialization.
- [ ] Every cache key has an explicit TTL (bounded staleness even if an invalidation message is dropped).
- [ ] Cache fills are pure and idempotent (no side-effecting DB increments inside a cache loader).
- [ ] Multi-key or authorization-sensitive queries include tenant/role/permission scope in the cache key.
- [ ] Stale-set races are mitigated via versioned CAS, leases, or CDC-driven invalidation.

---

## 4. Worked Math / Estimation / Simulation

Running a stale-set race check on **Node.js `v24.11.1`** (`E:\Learning\sdc-scratch\verify_batch4.mjs`, simulation, illustrative):
- **Scenario:** `Reader A` reads `v1` from the DB and stalls. `Writer B` updates the DB to `v2` and invalidates the cache (clearing any active lease `L1`). `Reader A` wakes up and attempts to populate `item:1` with `v1`.
- **Observed Result (`simulation, illustrative`):**
  - `naiveValue`: `"v1"` (cache silently poisoned with stale data until TTL expires).
  - `versionedValue` (lease-fenced): `"MISS_SAFE_RELOAD_V2"` (stale `SET` rejected; next reader reloads `v2` cleanly).

### Bounded Staleness Budget Math
Suppose a service targets **bounded staleness `<= 2 s`** via CDC invalidation:
- DB commit -> WAL flush: `~2–10 ms`
- CDC connector (Debezium/Kafka) -> consumer: `~20–100 ms` (p99 `~300 ms`)
- Redis `DEL` + L1 Pub/Sub fanout: `~2–10 ms`
- **Total normal invalidation lag:** `~25–120 ms` (`< 500 ms` p99), well inside the `2 s` SLA.
- If CDC lags behind during a bulk backfill (`> 2 s`), fallback TTL or RYW session bypass prevents user-visible regressions.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Baseline):** Single-region DB + Redis; invalidation completes in `< 50 ms`; stale-set races are rare.
- **10x Load:** Higher concurrency widens the race window between `SELECT` and `SET` on hot keys. **Single-flight** per app node + **lease/CAS** in L2 becomes mandatory so 10x concurrent misses don't thrash the cache with out-of-order writes.
- **100x Load (Multi-Region / Live Event):** Cross-region replication lag (`50–150 ms` transatlantic) means a global cache invalidation arrives *before* the read replica catches up. If an app in Region B misses on the invalidated cache and reads its local read replica, it will **re-populate the cache with stale data from the lagging replica**.
  - **Fix at 100x:** Never populate a global or shared cache from a lagging read replica after an invalidation—either route cache-miss fills to the primary/writer region, include a replication LSN/GTID check (`wait_for_lsn`), or keep L1/L2 caches regional and bound their TTLs tightly.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Stale-set race under spike** | Users see old data for full TTL after an update | Slow miss-fill overwrites cache after `DEL` | Use Memcache-style leases, versioned Lua CAS, or CDC delayed overwrite |
| **Replica-lag cache poisoning** | Cache holds old data right after invalidation | Cache miss reads lagging DB replica and fills cache | Fill cache from primary on recent writes (`ryw` window) or check replica LSN |
| **Dropped invalidation event** | Stale data persists until TTL | Pub/Sub message lost or consumer crashed | Always enforce finite TTL + periodic/CDC reconciliation |
| **Non-idempotent cache loader** | Double-billing, duplicate side effects on retry/stampede | Loader mutates state instead of pure read | Make loaders strictly read-only and idempotent |
| **Split-brain L1 caches** | Different app pods return different versions | Local L1 TTL too long without invalidation bus | Keep L1 TTL short (`5–30 s`) or wire Redis `CLIENT TRACKING` / Pub/Sub |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Versioned Lua CAS + Tombstone** | Works in standard Redis; prevents old versions overwriting newer ones | Requires version column in SoT and structured cache payload | Mutable entities with explicit `version` / `updated_at` |
| **Memcache Leases** | Solves both stale-set races and thundering herds in one mechanism | Native to Memcached/custom proxies; not built into stock Redis `GET/SET` | Ultra-high-QPS read-heavy systems |
| **CDC (Debezium/Kafka) Invalidation** | Decouples DB writes from cache logic; survives app crashes | Eventual consistency (`20–300 ms` lag); extra infra | Microservices / multiple writers to same DB |
| **Short TTL Only (No Invalidation)** | Zero coordination complexity; trivial failure model | Staleness equals TTL; higher DB miss rate | Catalogs, feeds, leaderboards where `5–60 s` lag is fine |

---

## 8. When to Use (and When NOT to Use)

- **Use strict consistency mechanisms (RYW, CAS, leases)** for user profiles, permissions/ACLs, inventory counts, and post-edit redirects.
- **Do NOT cache at all** for financial ledger balances, distributed lock state, or security revocation lists where even milliseconds of staleness violate correctness—read directly from the SoT (or use atomic Redis/DB transactions as the SoT).

---

## 9. Interview Questions

<details>
<summary>1. [Intermediate] How can a cache hold stale data even if every DB write immediately calls `DEL` on the cache key?</summary>

- **Concise Answer:** A concurrent slow reader can miss the cache, read `v1` from the DB, pause while the writer commits `v2` and calls `DEL`, and then wake up and execute `SET v1` into the empty cache.
- **Go Deeper:** In multi-region or primary-replica setups, a second cause is **replica lag**: the writer commits `v2` to the primary and deletes the cache, then a reader in another AZ/region misses and reads `v1` from a lagging replica, caching `v1`.
- **Common Trap:** Assuming `update DB -> delete cache` is atomic or race-free.
</details>

<details>
<summary>2. [Advanced] Explain Facebook Memcache leases and why they solve two problems at once.</summary>

- **Concise Answer:** On a cache miss, Memcache returns a 64-bit lease token to the first requester. Only that token is valid for `SET`, and any `DELETE` invalidates the token.
- **Go Deeper:** First, if concurrent misses arrive while the lease is active, Memcache tells them to wait/retry briefly instead of hitting the DB (stampede prevention). Second, if a writer invalidates the key before the slow reader finishes, the lease token is revoked so the slow reader's stale `SET` is rejected (stale-set prevention).
- **Common Trap:** Confusing leases with distributed locks—a lease is lightweight, bounded by a short timeout, and validated atomically inside the cache server.
</details>

<details>
<summary>3. [Intermediate] How do you guarantee Read-Your-Writes (RYW) when using an eventually consistent cache or read replicas?</summary>

- **Concise Answer:** Track a short-lived session/user flag (or monotonic version token) on write and route that user's reads to the primary DB (or bypass stale caches) until replication/invalidation catches up.
- **Go Deeper:** Alternatively, perform synchronous write-through for the user's own session key while letting global/fanout views update asynchronously.
- **Common Trap:** Turning off caching globally to get RYW for a single user's edits.
</details>

<details>
<summary>4. [Intermediate] Why does a pure `SET IF version > cur_version` Lua script still fail if writers use `DEL` instead of `SET`?</summary>

- **Concise Answer:** Because `DEL` removes `cur_version` from Redis, so when the delayed slow reader arrives, `cur_version` is `nil` and the Lua script happily writes the stale `v1`.
- **Go Deeper:** To make versioned CAS work with invalidation, writers must either write a **short-lived tombstone** (`ver = v2, tombstone = true`) or update the cache directly (`SET v2`) instead of deleting.
- **Common Trap:** Writing a CAS Lua script that assumes `nil` means "no newer write happened."
</details>

<details>
<summary>5. [Basic] What does "cache as a derived view" mean operationally?</summary>

- **Concise Answer:** It means the database is the single source of truth, and the cache can be wiped, flushed, or partially evicted at any time without losing committed data.
- **Go Deeper:** Operationally, this enables safe blue/green cache migrations, cold-start recovery, and fail-open degradation—provided DB load is protected by rate limiting or single-flight during rebuilds.
- **Common Trap:** Storing unpersisted user state (like shopping carts or counters) only in an unbacked `allkeys-lru` cache.
</details>

---

## 10. Further Reading
- [Scaling Memcache at Facebook — Nishtala et al. (USENIX NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
- [Redis Lua Scripting & Atomicity](https://redis.io/docs/latest/develop/interact/programmability/eval-intro/)

---

**Navigation:** [Prev: Distributed Cache Architecture](./12-distributed-cache-architecture.md) | [Module Index](./README.md) | [Next: HTTP & CDN Caching Essentials](./14-http-and-cdn-caching-essentials.md)
