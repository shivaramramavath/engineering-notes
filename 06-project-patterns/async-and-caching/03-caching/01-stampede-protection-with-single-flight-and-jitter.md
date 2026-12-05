# Stampede Protection with Single-Flight and Jitter

> **Intent:** Prevent thundering-herd database outages when a hot cache key expires by combining in-process single-flight coalescing, distributed Redis leases (`SET NX PX`), and randomized TTL jitter.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Cache-Aside, Write-Through, and Invalidation](./00-cache-aside-write-through-and-invalidation.md) |
| **Datastores** | Redis, Primary SQL DB, In-Process Memory |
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
A homepage config, trending leaderboard, or viral post sits in Redis with a 5-minute TTL, serving 4,000 requests per second. At `t = 300s`, the key expires. Within the next 50 milliseconds, 200 concurrent requests across 20 app servers all get a cache miss (`nil`) simultaneously.

Every one of those 200 requests runs the same expensive SQL aggregation (`JOIN` + `GROUP BY`) at the exact same instant. Database CPU spikes to 100%, queries slow from 20 ms to 3 seconds, more keys expire while requests pile up, and the entire database collapses in a **cache stampede** (thundering herd).

A second variant occurs when a deploy or nightly batch warms 10,000 keys with an identical `TTL = 3600s`—causing all 10,000 keys to expire at the exact same second an hour later.

## 2. The Naive Approach (and Why It Fails)
```js
// NAIVE: Every concurrent miss queries the DB; identical fixed TTL
export async function getTrendingNaive(redis, db) {
  const cached = await redis.get("trending:posts");
  if (cached) return JSON.parse(cached);

  // 200 concurrent requests all execute this expensive query at once!
  const rows = await db.query("SELECT ... FROM posts JOIN ... LIMIT 50");
  await redis.set("trending:posts", JSON.stringify(rows), { EX: 300 }); // Fixed TTL!
  return rows;
}
```
**Why it fails:**
- **No coalescing:** 200 concurrent misses on the same Node.js instance launch 200 identical SQL queries instead of sharing 1 in-flight Promise.
- **Cross-instance herd:** Even with in-process coalescing, 20 app servers still launch 20 simultaneous heavy queries unless coordinated by a distributed lease.
- **Synchronized expiry:** Fixed `EX: 300` causes bulk-warmed keys to expire together in periodic spikes.

## 3. Forces and Constraints
- **Three layers of defense:**
  1. **In-Process Single-Flight:** Coalesce concurrent misses for the same key on the same server into 1 shared Promise.
  2. **Distributed Lease (`SET lock:<key> <token> NX PX 3000`):** Ensure only 1 app server across the fleet rebuilds the expired key; others briefly wait/retry or serve a stale copy.
  3. **TTL Jitter (`baseTtl + random(0, 60s)`):** Desynchronize expirations across keys.
- **Safe lock release:** Only the lease owner (matching `<token>`) may `DEL` the lock, using a Lua compare-and-delete script so a slow rebuild never deletes another server's newer lock.
- **Bounded wait:** Waiters must never spin forever if the lease holder crashes; cap retries and fall back to DB or stale data.

## 4. The Pattern
Combine **Single-Flight** (in-process), **Distributed Lease** (cross-process), and **TTL Jitter**:
1. Check Redis (`GET key`). On hit, return.
2. Wrap the rebuild in an in-process `inflight` Map keyed by `cacheKey` so 50 local requests share 1 Promise.
3. Inside the single-flight leader, attempt `SET lock:<key> <token> NX PX 3000`.
   - **Won lease:** Query DB, `SET <key> <val> EX (baseTtl + jitter)`, and safely release lock via Lua `DEL` if token matches.
   - **Lost lease:** Sleep briefly (e.g., 50–100 ms with jitter) and re-read Redis; if still missing after max attempts, fall back to DB.

```mermaid
flowchart TD
    Req["N Concurrent Misses"] --> SF["In-Process Single-Flight Map"]
    SF -->|"1 Leader per Server"| Lease{"SET lock:key tok NX PX 3000"}
    Lease -->|"Won (1 Server)"| DB["Query Primary DB"]
    DB -->|"SET key EX base+jitter"| Redis["Redis Cache"]
    Redis -->|"Lua Release Lock"| Done["Resolve All Waiters"]
    Lease -->|"Lost (Other Servers)"| Wait["Sleep 50-100ms & Retry GET"]
    Wait -->|"Hit"| Done
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
MAP inflight = EMPTY_MAP

FUNCTION getWithStampedeProtection(redis, loader, key, baseTtl, jitterSec)
    cached = CALL redis.get(key)
    IF cached IS NOT NULL THEN RETURN PARSE(cached)

    IF inflight.HAS(key) THEN
        RETURN AWAIT inflight.GET(key)
    END IF

    promise = ASYNC_CALL rebuildWithLease(redis, loader, key, baseTtl, jitterSec)
    inflight.SET(key, promise)
    TRY
        RETURN AWAIT promise
    FINALLY
        inflight.DELETE(key)
    END TRY
END FUNCTION

FUNCTION rebuildWithLease(redis, loader, key, baseTtl, jitterSec)
    lockKey = "lock:" + key
    token = RANDOM_UUID()

    FOR attempt = 1 TO 5 DO
        acquired = CALL redis.setIfNotExists(lockKey, token, PX=3000)
        IF acquired THEN
            TRY
                val = CALL loader()
                ttl = baseTtl + RANDOM_INT(0, jitterSec)
                CALL redis.setEx(key, ttl, STRINGIFY(val))
                RETURN val
            FINALLY
                CALL redis.releaseLockIfOwner(lockKey, token)
            END TRY
        END IF

        CALL SLEEP(50 + RANDOM_INT(0, 40))
        cached = CALL redis.get(key)
        IF cached IS NOT NULL THEN RETURN PARSE(cached)
    END FOR

    // Fallback if lease holder stalled
    RETURN CALL loader()
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Stampede protection: In-Process Single-Flight + Distributed Redis Lease + Jitter (ES2024+)
export class StampedeProtectedCache {
  #redis;
  #inflight = new Map();

  constructor({ redis }) {
    this.#redis = redis;
  }

  async getOrLoad(key, loader, { baseTtlSeconds = 300, jitterSeconds = 60 } = {}) {
    const cached = await this.#redis.get(key);
    if (cached !== null) {
      return JSON.parse(cached);
    }

    // 1. In-process single-flight: coalesce concurrent misses on this server
    if (this.#inflight.has(key)) {
      return this.#inflight.get(key);
    }

    const promise = this.#rebuildWithLease(key, loader, baseTtlSeconds, jitterSeconds)
      .finally(() => {
        this.#inflight.delete(key);
      });

    this.#inflight.set(key, promise);
    return promise;
  }

  async #rebuildWithLease(key, loader, baseTtlSeconds, jitterSeconds) {
    const lockKey = `lock:${key}`;
    const token = crypto.randomUUID();

    // 2. Distributed lease across app servers
    for (let attempt = 0; attempt < 5; attempt += 1) {
      const acquired = await this.#redis.setNxPx(lockKey, token, 3000);
      if (acquired) {
        try {
          const value = await loader();
          // 3. TTL Jitter prevents synchronized bulk expirations
          const ttl = baseTtlSeconds + Math.floor(Math.random() * jitterSeconds);
          await this.#redis.set(key, JSON.stringify(value), { exSeconds: ttl });
          return value;
        } finally {
          await this.#redis.releaseLockIfMatch(lockKey, token);
        }
      }

      // Another server holds the lease: brief jittered backoff, then check cache
      await new Promise((r) => setTimeout(r, 50 + Math.floor(Math.random() * 40)));
      const populated = await this.#redis.get(key);
      if (populated !== null) {
        return JSON.parse(populated);
      }
    }

    // Bounded fallback if lease holder crashed or exceeded 3s
    return loader();
  }
}
```

### Step-by-Step Explanation
1. **Fast path (`redis.get`)** returns immediately on cache hits without touching the `inflight` Map or locks.
2. **In-process `inflight` Map** ensures that if 100 requests hit the same Node.js process on a miss, only 1 enters `#rebuildWithLease`, while the other 99 await the exact same Promise.
3. **Distributed Lease (`setNxPx(lockKey, token, 3000)`)** ensures that across 20 app servers, only 1 server acquires the 3-second lease to run `loader()`.
4. **TTL Jitter (`baseTtlSeconds + random(0, jitterSeconds)`)** spreads out future expirations across a 60-second window.
5. **Safe `releaseLockIfMatch`** uses a Lua script (`if redis.call("GET", KEYS[1]) == ARGV[1] then return redis.call("DEL", KEYS[1]) end`) so a slow server never deletes another server's lock after its 3s lease expired.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C1 as Server 1 (50 reqs)
    participant C2 as Server 2 (50 reqs)
    participant R as Redis
    participant DB as Primary SQL DB

    par Concurrent Misses
        C1->>R: GET trending:posts -> nil
        C2->>R: GET trending:posts -> nil
    end

    Note over C1: 50 local reqs share 1 Promise
    Note over C2: 50 local reqs share 1 Promise

    C1->>R: SET lock:trending:posts tok1 NX PX 3000 -> OK
    C2->>R: SET lock:trending:posts tok2 NX PX 3000 -> nil

    C1->>DB: SELECT ... (Only 1 DB query!)
    Note over C2: Sleeps 65ms
    DB-->>C1: Result rows
    C1->>R: SET trending:posts "[...]" EX 341
    C1->>R: Lua release lock (tok1)
    C2->>R: GET trending:posts -> Hit!
```

## 7. Data Model & Constraints Required
```redis
# 1. Distributed lease acquisition (atomic NX + PX)
SET lock:trending:posts "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d" NX PX 3000

# 2. Safe lease release (Lua script)
# KEYS[1] = lockKey, ARGV[1] = token
# if redis.call("GET", KEYS[1]) == ARGV[1] then
#   return redis.call("DEL", KEYS[1])
# end
# return 0

# 3. Jittered cache write (base 300s + random 0..59s)
SET trending:posts "[...]" EX 341
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (100 Concurrent Requests Across 2 Servers on Expiry):**
| Step | Server 1 (50 reqs) | Server 2 (50 reqs) | DB Queries Executed | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 50 misses -> 50 SQL queries | 50 misses -> 50 SQL queries | **100 heavy queries** | DB CPU 100%, timeouts |

**Fixed (Single-Flight + Distributed Lease + Jitter):**
| Step | Server 1 (50 reqs) | Server 2 (50 reqs) | DB Queries Executed | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 1 leader acquires `lock:key`; 49 await local Promise | 1 leader fails `SET NX`; 49 await local Promise | 0 | 98 requests coalesced in memory |
| 2 | Server 1 queries DB & sets `EX 341` | Server 2 sleeps 65 ms | **1 heavy query** | DB stays cool |
| 3 | Resolves all 50 reqs on Server 1 | Server 2 reads cache hit & resolves all 50 reqs | 0 | 100 requests served with 1 DB hit |

## 9. Round Trips, Locks & Consistency Level
- **Naive DB queries on stampede:** `N` (equal to total concurrent requests).
- **Fixed DB queries on stampede:** `1` across the entire cluster.
- **Locking / Isolation:** Zero SQL locks. Redis lease uses `NX PX 3000` (auto-expires in 3s if the holder crashes).
- **Memory safety:** `inflight.delete(key)` runs in `.finally()`, guaranteeing no memory leak even if `loader()` rejects.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **`loader()` throws an exception** | All 50 coalesced callers receive the rejection. | `finally` deletes `key` from `#inflight` and releases the Redis lease so the next request can retry cleanly. |
| **`loader()` takes > 3,000 ms** | Redis lease expires early; Server 2 acquires a new lease. | Set `PX` > `p99` query duration, and use Lua compare-and-delete so Server 1 doesn't delete Server 2's lock. |
| **Stale-while-revalidate alternative** | Even 1 slow rebuild adds 200 ms latency to the first waiter. | Store `{ value, softExpireAt }` inside a longer Redis TTL and refresh asynchronously in the background when `now > softExpireAt`. |
| **Redis down** | Lease cannot be acquired. | Catch Redis errors and fall back to in-process single-flight -> DB directly. |

## 11. Security & Privacy Notes
- **Tenant isolation in `#inflight`:** The `key` used in `#inflight` MUST include `tenantId` / `userId` if the data is private, so User A's coalesced Promise is never returned to User B.
- **Unbounded `#inflight` growth:** Only cache bounded, validated keys (never raw arbitrary query strings) so attackers cannot bloat the `inflight` Map.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Node.js (In-Process)** | `Map<string, Promise<any>>` with `.finally(() => map.delete(key))` | Always clean up in `finally` to prevent permanent poison promises on error. |
| **Redis (Lease)** | `SET lock:<key> <uuid> NX PX 3000` + Lua `GET`/`DEL` | Never use `DEL` without comparing `<uuid>`. |
| **PostgreSQL / MySQL / SQLite** | Protected downstream by the cache; receives `1` query instead of `N` | Combine with statement timeouts (`SET LOCAL statement_timeout = '2000ms'`) on heavy loader queries. |
| **CDN / HTTP (`stale-while-revalidate`)** | `Cache-Control: public, max-age=60, stale-while-revalidate=300` | Offloads stampede protection to the CDN edge for public endpoints. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **In-process single-flight** | Fire 20 concurrent `getOrLoad("k", loader)` calls on 1 instance. | `loader` is invoked **1** time; all 20 callers resolve with identical data. |
| **Error cleanup** | `loader` rejects on first batch; call `getOrLoad("k", loader)` again. | `#inflight` is cleared; second call invokes `loader` again and succeeds. |
| **Distributed lease contention** | Mock `setNxPx` returning `false` on attempt 0, and `redis.get` returning value after 60 ms. | Waiter does not call `loader`; returns cached value. |
| **TTL jitter** | Call `getOrLoad` 50 times with `baseTtl=300, jitter=60`. | Recorded TTLs vary across `[300, 359]`. |

## 14. When NOT to Use It
- **Cheap, fast primary-key lookups (`< 1 ms`):** If the DB query is a simple indexed PK lookup on a lightly loaded DB, distributed Redis leases add unnecessary complexity—in-process single-flight + jitter alone is plenty.
- **Per-user unshared keys:** If a key is only ever requested by 1 user at 1 req/sec, distributed stampede protection is overkill; TTL jitter is enough.

## 15. Related Patterns
- [Cache-Aside, Write-Through, and Invalidation](./00-cache-aside-write-through-and-invalidation.md) — The base caching pattern.
- [Negative Caching](./02-negative-caching.md) — Preventing stampedes on *non-existent* keys.
- [Polling Storms](../../anti-patterns-and-decisions/10-polling-storms.md) — Another cause of synchronized traffic spikes.

## 16. Interview Questions
<details>
<summary>1. Why do you need BOTH in-process single-flight AND a distributed Redis lease?</summary>
In-process single-flight collapses 100 concurrent misses on one server down to 1 request, but if you have 30 app servers behind a load balancer, 30 servers would still hit the DB simultaneously. Adding a distributed Redis lease (`SET NX PX`) collapses those 30 servers down to 1.
</details>

<details>
<summary>2. Why must a distributed lease be released with a Lua compare-and-delete script instead of a plain `DEL`?</summary>
If Server 1 pauses (e.g., GC pause) for longer than the 3,000 ms lease TTL, Redis expires the lock and Server 2 acquires it with a new token. If Server 1 wakes up and runs a plain `DEL lock:key`, it would delete Server 2's active lock. Comparing `GET lock:key == token` atomically in Lua prevents this.
</details>

<details>
<summary>3. What problem does TTL jitter solve?</summary>
If 10,000 keys are populated during a batch job or service startup with an identical `TTL = 300s`, all 10,000 keys expire at the exact same second, creating a synchronized stampede. Adding `random(0, 60s)` spreads expirations smoothly over a 1-minute window.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Add probabilistic early expiration (PER / XFetch) or soft-TTL refresh</summary>
```pseudo
// Soft-TTL pattern: store { data, refreshAfterMs } inside a longer hard TTL
FUNCTION getWithSoftTtl(redis, loader, key)
    raw = CALL redis.get(key)
    IF raw IS NOT NULL THEN
        entry = PARSE(raw)
        IF NOW_MS() > entry.refreshAfterMs THEN
            // Trigger background refresh with SET NX lock; return stale data immediately!
            ASYNC CALL tryBackgroundRefresh(redis, loader, key)
        END IF
        RETURN entry.data
    END IF
    RETURN AWAIT getWithStampedeProtection(redis, loader, key)
END FUNCTION
```
</details>

## 18. Summary
- **Single-Flight** coalesces concurrent misses on the same app instance into 1 Promise.
- **Distributed Lease (`SET lock:<key> <tok> NX PX 3000`)** ensures only 1 app server rebuilds an expired hot key, with Lua compare-and-delete release.
- **TTL Jitter (`baseTtl + random(0, 60s)`)** prevents bulk-warmed keys from expiring simultaneously.

## 19. Further Reading
- [Redis Distributed Locks (`SET NX PX`)](https://redis.io/docs/latest/develop/use/patterns/distributed-locks/)
- [Go `singleflight` Package Design](https://pkg.go.dev/golang.org/x/sync/singleflight)

---

**Navigation:** [Previous: Cache-Aside, Write-Through, and Invalidation](./00-cache-aside-write-through-and-invalidation.md) | [Section Index](./README.md) | [Next: Negative Caching](./02-negative-caching.md)
