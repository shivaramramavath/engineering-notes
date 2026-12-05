# Cache-Aside, Write-Through, and Invalidation

> **Intent:** Speed up read-heavy workloads using Cache-Aside (`GET` cache -> on miss, query DB & `SETEX` with TTL + jitter) and invalidate via `DEL` after DB commit rather than `SET` to avoid stale overwrites under concurrent writes.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Queue vs Cache vs Database](../00-foundations/02-queue-vs-cache-vs-database-decision.md) |
| **Datastores** | Redis, Primary SQL DB (PostgreSQL / MySQL / SQLite) |
| **Estimated Time** | 25–35 min |
| **Status** | Complete |

---

## Table of Contents
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)
- [7. Data Model & Constraints Required](#7-data-model--constraints-required)
- [8. Trace Tables (Naive vs Fixed)](#8-trace-tables-naive-vs-fixed)
- [9. Round Trips, Locks & Consistency Level](#9-round-trips-locks--consistency-level)
- [10. Failure Modes & Edge Cases](#10-failure-modes--edge-cases)
- [11. Security & Privacy Notes](#11-security--privacy-notes)
- [12. Datastore Variants](#12-datastore-variants)
- [13. Test Checklist](#13-test-checklist)
- [14. When NOT to Use It](#14-when-not-to-use-it)
- [15. Related Patterns](#15-related-patterns)
- [16. Interview Questions](#16-interview-questions)
- [17. Exercises](#17-exercises)
- [18. Summary](#18-summary)
- [19. Further Reading](#19-further-reading)

---

## 1. Problem
Read-heavy endpoints (user profiles, product catalogs, feature flags, permissions) often have a 100:1 read-to-write ratio. Repeatedly querying the primary SQL database for the same immutable or slowly changing rows wastes CPU, saturates connection pools, and adds 5–30 ms of latency to every request.

However, adding a cache introduces two classic bugs:
1. **Write-Through / Cache-`SET` races:** Updating the cache with `SET` on every write causes out-of-order concurrent writers to leave stale data in Redis until the TTL expires.
2. **Pre-commit invalidation:** Deleting the cache *before* the DB transaction commits allows a concurrent reader to re-populate Redis with the old pre-commit row.

## 2. The Naive Approach (and Why It Fails)
```js
// NAIVE: Cache SET on write (out-of-order race) + no TTL jitter
export async function updateProfileNaive(db, redis, userId, name) {
  await db.query("UPDATE users SET name = $1 WHERE id = $2", [name, userId]);
  // If Request B commits AFTER Request A, but Request A's Redis SET arrives AFTER B's:
  // Redis now holds Request A's stale name while SQL holds Request B's new name!
  await redis.set(`user:${userId}`, JSON.stringify({ id: userId, name }));
}
```
**Why it fails:**
- **Out-of-order `SET` corruption:** Two concurrent updates (`A` writes `"Alice"`, `B` writes `"Bob"`) can commit in SQL order `A -> B`, but experience a network pause so Redis receives `SET B` followed by `SET A`. Redis is now permanently out of sync with SQL!
- **No TTL safety net:** Without a finite TTL (`SETEX`), a single missed invalidation (e.g., process crash between DB commit and Redis call) leaves stale data cached forever.

## 3. Forces and Constraints
- **DB is the source of truth:** Writes must commit to the primary SQL database first; Redis is strictly a derived read acceleration layer.
- **`DEL` over `SET` on writes:** Deleting the cache key after `COMMIT` is idempotent and avoids writing stale values out of order—the next reader fetches the committed truth from SQL.
- **Write-Through caveat:** Synchronous Write-Through (writing cache and DB together as one step) is rarely atomic across Redis + SQL; prefer **Cache-Aside + `DEL` after commit**.
- **Graceful Redis fallback:** If Redis is down on a read, fall back to the primary DB (with circuit breaking/rate limiting) rather than failing the request.

## 4. The Pattern
Implement **Cache-Aside with Post-Commit `DEL` Invalidation**:
1. **Read Path:** Check Redis (`GET key`). On hit, return parsed value. On miss, query the primary DB, write to Redis with `SET key val EX (baseTtl + jitter)`, and return.
2. **Write Path:** Commit the `UPDATE`/`DELETE` to the primary DB first. **After `COMMIT` succeeds**, issue `DEL key` to Redis.

```mermaid
flowchart LR
    Read["Read Request"] -->|"1. GET key"| Redis["Redis Cache"]
    Redis -->|"Hit"| Read
    Redis -->|"Miss -> 2. SELECT"| DB["Primary SQL DB"]
    DB -->|"3. SETEX (TTL + jitter)"| Redis

    Write["Write Request"] -->|"1. UPDATE + COMMIT"| DB
    Write -->|"2. DEL key (post-commit)"| Redis
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION getUserProfile(cache, repo, userId)
    key = "v1:user:" + userId
    cached = CALL cache.get(key)
    IF cached IS NOT NULL THEN
        RETURN PARSE_JSON(cached)
    END IF

    user = CALL repo.findById(userId)
    IF user IS NOT NULL THEN
        ttl = 300 + RANDOM_INT(0, 60)
        CALL cache.setEx(key, ttl, TO_JSON(user))
    END IF
    RETURN user
END FUNCTION

FUNCTION updateUserProfile(txRunner, cache, userId, patch)
    updated = CALL txRunner.inTransaction(FUNCTION(tx)
        RETURN CALL tx.updateUser(userId, patch)
    END FUNCTION)

    // Invalidate AFTER SQL COMMIT; best-effort with short TTL safety net
    CALL cache.del("v1:user:" + userId)
    RETURN updated
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Cache-Aside with post-commit DEL invalidation and TTL jitter (ES2024+)
export class UserProfileService {
  #redis;
  #userRepo;
  #baseTtlSeconds;
  #jitterSeconds;

  constructor({ redis, userRepo, baseTtlSeconds = 300, jitterSeconds = 60 }) {
    this.#redis = redis;
    this.#userRepo = userRepo;
    this.#baseTtlSeconds = baseTtlSeconds;
    this.#jitterSeconds = jitterSeconds;
  }

  #key(userId) {
    return `v1:user:${userId}:profile`;
  }

  async getProfile(userId) {
    const key = this.#key(userId);
    try {
      const cached = await this.#redis.get(key);
      if (cached !== null) {
        return JSON.parse(cached);
      }
    } catch {
      // Fail open to DB if Redis is temporarily unavailable
    }

    const user = await this.#userRepo.findById(userId);
    if (!user) {
      return null;
    }

    const ttl = this.#baseTtlSeconds + Math.floor(Math.random() * this.#jitterSeconds);
    try {
      await this.#redis.set(key, JSON.stringify(user), { exSeconds: ttl });
    } catch {
      // Cache population failure must not fail the read
    }
    return user;
  }

  async updateProfile(userId, patch) {
    // 1. Commit to primary DB first
    const updated = await this.#userRepo.updateAndCommit(userId, patch);

    // 2. Delete cache key AFTER commit (safer than SET under concurrent writes)
    try {
      await this.#redis.del(this.#key(userId));
    } catch {
      // Bounded staleness: TTL safety net ensures eventual consistency
    }
    return updated;
  }
}
```

### Step-by-Step Explanation
1. **`getProfile(userId)`** checks Redis first. If Redis returns a value, it parses and returns it in `< 1 ms` without touching SQL.
2. **Cache miss fallback** queries `userRepo.findById(userId)` and populates Redis using `SET ... EX (baseTtl + randomJitter)`. Jitter prevents bulk-warmed keys from expiring at the exact same second.
3. **Fail-open Redis `try/catch`** ensures a transient Redis blip degrades latency rather than causing HTTP `500`s.
4. **`updateProfile(userId, patch)`** commits to SQL *first*, then calls `DEL`—never `SET`—so concurrent writers cannot overwrite newer values with older payloads.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Server
    participant R as Redis
    participant D as Primary SQL DB

    Note over C,D: Read (Cache Miss)
    C->>A: GET /users/42
    A->>R: GET v1:user:42:profile
    R-->>A: nil (miss)
    A->>D: SELECT * FROM users WHERE id = 42
    D-->>A: { id: 42, name: "Alice" }
    A->>R: SET v1:user:42:profile "{...}" EX 342
    A-->>C: 200 OK

    Note over C,D: Write (Post-Commit DEL)
    C->>A: PATCH /users/42 { name: "Alicia" }
    A->>D: BEGIN; UPDATE users SET name='Alicia' WHERE id=42; COMMIT;
    D-->>A: Committed
    A->>R: DEL v1:user:42:profile
    R-->>A: 1
    A-->>C: 200 OK
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE users (
    id         BIGINT PRIMARY KEY,
    name       TEXT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```
```redis
# Cache-Aside entry with finite TTL + jitter (300s..359s)
SET v1:user:42:profile '{"id":42,"name":"Alice"}' EX 342

# Post-commit invalidation
DEL v1:user:42:profile
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Concurrent Writes with Cache `SET`):**
| Step | Writer A (`name="Alice"`) | Writer B (`name="Bob"`) | SQL `users.name` | Redis `user:42` |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Commits `"Alice"` | — | `"Alice"` | (empty) |
| 2 | Network pause before Redis `SET` | Commits `"Bob"` & runs `SET "Bob"` | `"Bob"` | `"Bob"` |
| 3 | Resumes & runs `SET "Alice"` | — | `"Bob"` | **`"Alice"` (STALE!)** |

**Fixed (Post-Commit `DEL`):**
| Step | Writer A (`name="Alice"`) | Writer B (`name="Bob"`) | SQL `users.name` | Redis `user:42` |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Commits `"Alice"` | — | `"Alice"` | `"Old"` |
| 2 | Network pause before `DEL` | Commits `"Bob"` & runs `DEL` | `"Bob"` | `(deleted)` |
| 3 | Resumes & runs `DEL` | — | `"Bob"` | `(deleted)` |
| 4 | Next Reader misses & reads SQL | — | `"Bob"` | `"Bob"` (Consistent!) |

## 9. Round Trips, Locks & Consistency Level
- **Cache hit:** 1 sub-ms Redis `GET`, 0 SQL queries, 0 SQL locks.
- **Cache miss:** 1 Redis `GET` + 1 SQL `SELECT` + 1 Redis `SET EX`.
- **Write:** 1 SQL `UPDATE` transaction + 1 Redis `DEL`.
- **Consistency:** Eventual consistency with a narrow race window (if a concurrent reader misses between `COMMIT` and `DEL`, or reads a lagging replica). Bounded by the finite TTL safety net.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Process crashes after `COMMIT`, before `DEL`** | Redis keeps stale value until TTL expires. | Always set a finite TTL (e.g., 5 min); for strict invalidation, emit an Outbox event to `DEL` asynchronously. |
| **Read-then-`SET` race during concurrent write** | Reader reads old SQL row before Writer commits, then Reader runs `SET` *after* Writer's `DEL`. | Keep TTLs short, or use [Stampede Protection](./01-stampede-protection-with-single-flight-and-jitter.md) / versioned writes (`SET` only if `version > cachedVersion`). |
| **Read from lagging SQL replica on cache miss** | Cache gets populated with stale replica data for the full TTL. | Read from primary on cache-miss rebuilds right after a write, or use short TTLs. |
| **Caching `null` / missing rows** | Repeated lookups for non-existent IDs hit SQL every time. | Pair with [Negative Caching](./02-negative-caching.md). |

## 11. Security & Privacy Notes
- **Never cache `Set-Cookie`, tokens, or cross-tenant data** in shared keys—always include `tenantId` / `userId` in the key.
- **Authorization stays on the server:** Even when serving a cached object, verify the caller has permission to view it before returning it.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis (Cache)** | `GET key` / `SET key val EX ttl` / `DEL key` | Use `UNLINK` instead of `DEL` for huge (>1 MB) cached blobs so Redis frees memory asynchronously. |
| **PostgreSQL / MySQL / SQLite** | Primary source of truth; commit `UPDATE` before calling `DEL` | Never issue `redis.del()` inside an uncommitted SQL transaction—if it rolls back or a reader races, stale data gets re-cached. |
| **MongoDB** | `findOne` on miss -> `SETEX`; `updateOne` -> `DEL` | Read with `readConcern: "majority"` / primary when rebuilding cache after a write. |
| **DynamoDB (DAX)** | DAX acts as an automatic write-through/read-through cache for DynamoDB | Write-through in DAX only updates DAX + DynamoDB; not applicable across heterogeneous SQL + Redis. |
| **Client State (TanStack Query / SWR)** | `stale-while-revalidate` + `queryClient.invalidateQueries(['user', id])` after mutation | Same Cache-Aside + Invalidate pattern on the frontend! |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **Cache miss populates Redis** | Empty Redis; call `getProfile(42)`. | Queries DB once, writes key with `TTL` in `[300, 360)`, returns user. |
| **Cache hit skips DB** | Key present in Redis; call `getProfile(42)`. | DB mock is called `0` times; returns parsed user. |
| **Update invalidates cache** | Key present in Redis; call `updateProfile(42, ...)`. | DB updates first, then `redis.del` is called with `v1:user:42:profile`. |
| **Redis outage fail-open** | Mock `redis.get` to throw `ECONNREFUSED`. | `getProfile(42)` still returns user from DB. |

## 14. When NOT to Use It
- **Write-heavy workloads (1:1 write-to-read ratio):** Constant `DEL` invalidations yield near-0% cache hit rates while adding Redis overhead.
- **Strictly linearizable reads (balances, inventory):** Never serve financial balances or stock counts from a cache that can lag behind SQL.

## 15. Related Patterns
- [Stampede Protection with Single-Flight and Jitter](./01-stampede-protection-with-single-flight-and-jitter.md) — Preventing DB overload when a hot key expires.
- [Negative Caching](./02-negative-caching.md) — Caching missing IDs safely.
- [Consistency Risks](./06-consistency-risks.md) — Deep dive into read-your-own-write and stale-cache races.
- [Cache vs No Cache](../../anti-patterns-and-decisions/15-cache-vs-no-cache.md) — Deciding whether caching is worth the complexity.

## 16. Interview Questions
<details>
<summary>1. Why is `DEL` after DB commit preferred over `SET` after DB commit in Cache-Aside?</summary>
Under concurrent writes, two requests can commit to the DB in order A then B, but reach Redis in order B then A, leaving A's stale value in Redis. `DEL` is order-independent: whichever writer runs `DEL` last leaves the key absent, so the next reader fetches the latest committed value from the DB.
</details>

<details>
<summary>2. Why should you NEVER call `redis.del(key)` *before* `UPDATE` + `COMMIT` in SQL?</summary>
If you delete the cache key before the SQL transaction commits, a concurrent reader arriving during the transaction will miss the cache, read the **old** uncommitted data from SQL, and write the stale value back into Redis—where it will sit until the TTL expires.
</details>

<details>
<summary>3. Why is true atomic Write-Through rarely used across SQL + Redis?</summary>
Redis and PostgreSQL/MySQL do not share a two-phase commit (2PC) coordinator. Without distributed transactions, updating both synchronously still risks partial failure (SQL succeeds, Redis fails, or vice versa). Cache-Aside with post-commit `DEL` + finite TTL is simpler and safer.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Trace what happens if `redis.del` fails after DB commit</summary>
```text
1. DB commits name = "Alicia".
2. redis.del("v1:user:42:profile") throws network timeout.
3. Readers see "Alice" (old value) for at most `baseTtl + jitter` seconds (e.g., <= 6 minutes).
4. Once TTL expires, next reader misses and loads "Alicia" from DB.
(Optional improvement: if strict invalidation SLA < 5s is needed, insert a `cache.invalidate` row into the Outbox table in the same SQL TX.)
```
</details>

## 18. Summary
- **Cache-Aside** is the default caching pattern: read cache -> on miss, read DB & `SET EX` with TTL + jitter.
- On writes, commit to the primary DB first and **`DEL`** the cache key after `COMMIT` (never `SET`).
- Always attach a finite TTL as a safety net for missed invalidations, and fail open to the DB if Redis is unreachable.

## 19. Further Reading
- [AWS Caching Best Practices: Lazy Loading & Write-Through](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html)
- [Redis `SET` and `DEL` Commands](https://redis.io/docs/latest/commands/set/)

---

**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: Stampede Protection with Single-Flight and Jitter](./01-stampede-protection-with-single-flight-and-jitter.md)
