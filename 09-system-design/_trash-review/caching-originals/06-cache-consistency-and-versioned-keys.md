# Cache Consistency & Versioned Keys

> Under concurrent reads and writes, naive cache-aside (`DEL` + `SET`) can permanently trap stale values in cache—solved cleanly in production by versioned keys and Facebook's Memcache lease pattern.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Advanced |
| **Prerequisites** | [Invalidation Strategies](./03-invalidation-strategies.md), [Cache Stampede & Thundering Herd](./04-cache-stampede-and-thundering-herd.md) |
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
- **Plain-English Definition:** Cache consistency mechanisms guarantee that concurrent database updates and cache fills never leave an older version stuck in the cache overwriting a newer database commit.
- **Formal Precision:** In a non-transactional Cache-Aside architecture ($DB$ and $C$ are separate systems without 2PC), **stale-set races** violate eventual consistency when a slow reader's `C.set(k, v_old)` arrives after a writer's `C.delete(k)` for `v_new`. **Leases** and **monotonically versioned keys** enforce linearizable cache-fill ordering.
- **Why It Exists:** At low QPS, stale-set races happen once a month and go unnoticed. At `50,000` QPS, GC pauses and network jitter trigger them daily—causing users to see reverted profiles, old prices, or missing edits until TTL expires.

---

## 2. Intuition & Mental Model
- **The Stale-Set Race:** Alice checks the bulletin board (empty), walks to the archive, and reads "Meeting at 2 PM." While she's walking back, Bob updates the archive to "Meeting at 4 PM" and wipes the bulletin board clean. Then Alice arrives and writes "Meeting at 2 PM" onto the clean board!
- **Facebook's Lease Pattern (The Voided Ticket):** When Alice sees an empty board, the clerk hands her **Ticket #101**. When Bob wipes the board for his update, the clerk **voids Ticket #101**. When Alice returns with "2 PM" and Ticket #101, the clerk sees the ticket is void and refuses to post her stale note!
- **Versioned Keys:** Instead of overwriting the same slot `user:42`, you publish `user:42:v8` (or store `{version: 8, data: ...}` and reject writes where `incoming_ver <= current_ver`). Older versions can never overwrite newer ones.

---

## 3. How It Works Inside

### 1. The Facebook Memcache Lease Pattern (Nishtala et al., NSDI 2013)
In *Scaling Memcache at Facebook*, **leases** solve *both* **stale sets** and **thundering herds** with one 64-bit token:

```mermaid
sequenceDiagram
    participant R as Reader (Miss)
    participant W as Writer (DB Update)
    participant C as Memcache (Lease)
    participant DB as Origin DB

    R->>C: GET k
    C-->>R: MISS + Lease Token #101
    R->>DB: SELECT k (reads v1)
    W->>DB: UPDATE k = v2
    W->>C: DELETE k (invalidates Lease #101)
    R->>C: SET k = v1 with Lease #101
    C-->>R: REJECTED (Lease #101 voided!)
```

*Legend: Memcache issues a 64-bit lease token on a miss and voids it if a `DELETE` arrives before the reader's `SET`, preventing stale-set corruption.*

- **How it also stops thundering herds:** Memcache only issues a valid lease token **once every 10 seconds** per key (or returns a "wait/stale" signal to other concurrent misses). If another reader misses within that window, Memcache tells it to wait briefly (`~10 ms`) and retry `GET` rather than querying the DB.

### 2. Versioned Keys & Monotonic Compare-And-Set (Redis Lua)
When using Redis/Valkey (which lacks built-in Memcache leases):
- **Option A — Version in Key Name (`item:42:v{ver}`):**
  - Store the current version number in a tiny metadata record or DB row (`v8`). Reads fetch `item:42:v8`. Because `v8` is immutable, `v7` can never overwrite `v8`.
- **Option B — Versioned Value + Lua CAS:**
  - Store `{ver: 8, payload: ...}` in Redis. A Lua script on `SET` checks `if incoming_ver > existing_ver then SET ...` atomically on the Redis main thread.

---

## 4. Worked Math / Estimation / Simulation

### Probability & Frequency of Stale-Set Races Under Load
Suppose a hot key has a `20 ms` DB read window (`T_read`) and receives `50` writes/sec (`lambda_w`) and `1,000` reads/sec.
- Whenever a cache miss overlaps with a DB write + `DEL` within `T_read = 0.02s`, a stale-set race can occur.
- Overlap probability per miss = `1 - e^(-lambda_w * T_read) ≈ lambda_w * T_read = 50 * 0.02 = 1.0` (nearly **every** miss on a rapidly mutated key overlaps a write!).
- Without leases or versioned keys, **~50% of those overlaps** (depending on network ordering) leave stale data in cache for the entire TTL (`e.g., 300s`), serving `300 * 1,000 = 300,000` stale reads per incident.
- With **leases** or **versioned CAS**, stale sets drop to **0**.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x Load:** Standard `write DB -> DEL cache` with short TTLs (`30–60s`) rarely triggers visible races.
- **10x Load:**
  - **What saturates first:** Concurrent edits on popular items (inventory, prices, social posts) trigger frequent stale-set races.
  - **Adaptation:** Introduce **Redis Lua versioned `SET`** (monotonic `version` / `updated_at` timestamp check) or **key versioning**.
- **100x Load:**
  - **What saturates first:** Cross-region replication lag (`50–200 ms`) between primary DB and regional caches causes regional readers to hydrate stale replica data into regional caches!
  - **Adaptation:** In *Scaling Memcache at Facebook*, regional read-replicas run **Mcrouter + remote-marker** invalidation: if a user writes in Region A, a `remote` marker is set so Region B's cache misses route to Region A's primary DB until replication catches up (**read-your-writes** across regions).

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Stale-Set After DB Write** | User edits profile, refreshes, sees old profile for 10 minutes | Slow reader's `SET` arrived after writer's `DEL` | Use **Facebook leases**, **Redis Lua monotonic version check**, or **versioned keys** |
| **Cross-Region Replica Lag Hydration** | Regional cache locks in stale data from lagging DB read replica | Reader queried lagging replica on miss and cached old row for 1 hour | Route post-write misses to primary DB (`remote` marker) or include `replica_lsn >= write_lsn` check |
| **Clock Skew in Timestamp Versioning** | Newer writes rejected by cache CAS | App servers used wall-clock `Date.now()` with NTP drift instead of DB sequence | Always use **DB-generated monotonic version** (`BIGSERIAL` / `xmin` / `version = version + 1`), never app wall-clock time |
| **Versioned Key RAM Bloat** | Memory hits `maxmemory` during rapid updates | Every update creates a new `k:v{N}` key while `k:v{N-1}` lingers | Set short TTLs on old keys, or actively `DEL k:v{N-1}` after `v{N}` is populated |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Facebook Leases** | Fixes *both* stale sets and stampedes in 1 protocol | Requires Memcache lease support (or custom Redis Lua emulation) | High-concurrency Cache-Aside clusters |
| **Versioned Keys (`k:v{N}`)** | Immutable entries; zero race conditions; instant rollback | Extra lookup for current `N` (unless `N` is in parent object/URL); old keys linger | Configs, feature flags, static assets, derived views |
| **Lua Monotonic CAS (`SET if ver > old`)** | Works in standard Redis/Valkey; keeps single key name | Requires every record to carry a monotonic DB `version`; doesn't stop `DEL` races unless using tombstones | Entities with a DB `version` column (optimistic locking) |
| **Read-Your-Writes Bypass** | Simple; guarantees writer sees own edit | Doesn't protect *other* users from seeing stale cache | Single-user profile/settings edits |

---

## 8. When to Use (and When NOT to Use)
- **Use Versioned Keys or Lua CAS** whenever an entity has frequent concurrent reads + writes and stale cache data causes user-visible bugs (e.g., e-commerce prices, inventory status, user permissions).
- **Use DB monotonic version numbers** (never app wall-clock timestamps) for versioned comparisons.
- **Do NOT over-engineer leases** for append-only or immutable data (e.g., historical logs, immutable media)—immutable data never has stale-set races!

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can't you use app-server timestamps (`System.currentTimeMillis()`) to version cache writes?</summary>

- **Concise Answer:** Different app servers have clock skew (NTP drift of milliseconds to seconds), so a later write on Server B can have an older timestamp than an earlier write on Server A.
- **Go Deeper:** Always use a **single-source monotonic version** generated by the database (`version = version + 1`, WAL LSN, or `updated_at` generated inside the DB transaction) so ordering is strictly consistent with DB commit order.
- **Common Trap:** Assuming NTP keeps all servers synchronized to the microsecond.
</details>

<details>
<summary>2. [Intermediate] How does Facebook's Memcache lease pattern solve two problems at once?</summary>

- **Concise Answer:** A lease token both **prevents stale sets** (Memcache voids the token if a `DELETE` happens before `SET`) and **prevents thundering herds** (Memcache throttles issuing new tokens to once per 10 seconds per key).
- **Go Deeper:** Additionally, Memcache can return a "stale value" flagged with the lease-wait response so waiting readers can serve slightly stale data immediately instead of blocking.
- **Common Trap:** Thinking Memcache leases require distributed locks held by clients—the lease state lives entirely inside the Memcache server for that key.
</details>

<details>
<summary>3. [Intermediate] If you use Redis instead of Memcache, how do you prevent stale-set races?</summary>

- **Concise Answer:** Store a monotonic DB `version` alongside the cached value and use a **Redis Lua script** on `SET` that only writes if `new_version > current_version` (or if the key is absent/tombstoned).
- **Go Deeper:** Note one subtle edge case: if a writer `DEL`s the key, `current_version` is gone, so a slow reader could still `SET` an old version into the empty slot! To close that final gap, use a **short-lived tombstone** (`{ver: N, deleted: true}` for `5s`) instead of `DEL`, or keep the key and update it via CDC/write-through.
- **Common Trap:** Forgetting that `DEL` erases the `current_version` metadata needed for CAS comparison.
</details>

<details>
<summary>4. [Advanced] How do you guarantee "Read-Your-Own-Writes" in a multi-region cached system with DB read-replica lag?</summary>

- **Concise Answer:** Route the writer's own reads (or any read within a short post-write window) to the primary DB/region, or track a session's `write_lsn` / `remote` marker so lagging replicas are bypassed until caught up.
- **Go Deeper:** In *Scaling Memcache at Facebook*, when a regional web server writes to the primary DB, it sets a `remote` marker in its local regional Memcache; for the next few seconds, misses in that region read from the primary region's DB instead of the local lagging replica.
- **Common Trap:** Invalidating the cache in Region B immediately after writing to Region A, only for a reader in Region B to miss, query Region B's lagging read replica, and re-cache the old data!
</details>

<details>
<summary>5. [Advanced / Spike] During a flash sale, inventory drops from 10 to 0 in 50 ms. Users keep seeing "In Stock (5)" for 10 minutes even though you call `cache.del()`. Why?</summary>

- **Concise Answer:** A concurrent reader missed while inventory was `5`, got stalled during the `50 ms` burst, and wrote `5` back into the cache *after* the final `cache.del()` ran when inventory hit `0`.
- **Go Deeper:** For fast-mutating inventory counts, either: (1) don't use Cache-Aside `DEL`—use **Write-Through / CDC** with monotonic version checks, (2) use **leases/tombstones**, or (3) bypass the read cache for the final checkout stock check (always read authoritative DB/Redis atomic counter).
- **Common Trap:** Relying on `cache.del()` under high-concurrency mutations without version checks or leases.
</details>

---

## 10. Further Reading
- [Scaling Memcache at Facebook (Nishtala et al., NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)

---

**Navigation:** [Prev: 05 Hot Keys & Hot Partitions](./05-hot-keys-and-hot-partitions.md) | [Module Index](./README.md) | [Next: 07 Distributed Caches & Consistent Hashing](./07-distributed-caches-and-consistent-hashing.md)
