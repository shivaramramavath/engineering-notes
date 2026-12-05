# Decision Guide: Cache vs No Cache

> **Intent:** Avoid premature caching complexity on fast, low-QPS, or strictly consistent SQL queries while applying Redis/CDN caching with single-flight protection to hot read-heavy (> 10:1) workloads and expensive aggregations.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [09-cache-as-source-of-truth](./09-cache-as-source-of-truth.md), [Cache-Aside, Write-Through & Invalidation](../async-and-caching/03-caching/00-cache-aside-write-through-and-invalidation.md) |
| **Datastores** | Primary SQL DB (PostgreSQL / MySQL / SQLite), Redis, CDN |
| **Estimated Time** | 20–25 min |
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
Caching is often treated as a reflex ("put Redis in front of everything"). Yet every cache introduces a second copy of data, invalidation bugs, serialization overhead, TTL tuning, and stampede risks.

Putting Redis in front of an indexed primary-key query that runs at 20 QPS in `< 2 ms` adds network hops and stale-read bugs for zero gain. Worse, caching strict real-time state like account balances or live inventory counts causes users to see stale numbers right after a mutation. Conversely, *not* caching a 400 ms analytics aggregation or a 5,000 QPS public catalog page will melt your primary SQL database.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Caching everything indiscriminately (including fast PK lookups & strict balances)
export async function getAccountSummaryNaive(db, redis, userId) {
  const key = `account:${userId}`;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached); // Stale balance right after a transfer!

  // Actually an indexed PK lookup taking 1.5ms in Postgres, now slower on misses + invalidation bugs
  const row = await db.queryOne('SELECT id, balance, status FROM accounts WHERE id = $1', [userId]);
  await redis.set(key, JSON.stringify(row), 'EX', 300);
  return row;
}
```
**Why the naive approach breaks:**
- **Stale real-time reads:** After a transfer or refund, the user refreshes and sees their old cached balance for up to 5 minutes.
- **Unnecessary complexity & latency on low-QPS PKs:** A 1.5 ms indexed SQL query already fits in PostgreSQL's shared buffer cache; adding Redis adds serialization, key management, and invalidation failure modes.
- **Thundering herd on cold/expired expensive queries:** When a genuinely expensive aggregation expires without single-flight coalescing, 200 concurrent requests all hit SQL simultaneously.

## 3. Forces and Constraints
- **Read/Write Ratio:** Caching shines when reads vastly outnumber writes (`> 10:1`) and brief staleness is acceptable.
- **Query Cost & QPS:** Optimize with SQL indexes first; cache when indexed queries still exceed latency/CPU budgets (expensive aggregations, joins, or high-QPS hot keys).
- **Consistency Requirement:** Strict real-time invariants (balances, permissions, stock checks before checkout) should read directly from SQL (or bypass cache on the mutation path).
- **Ephemeral State:** Rate-limit buckets and session lookups naturally belong in Redis because they are high-frequency, TTL-bound, and latency-sensitive.

## 4. The Pattern
Apply a concrete decision matrix before adding a cache:
- **No Cache:** Low-QPS queries already fast (`< 5 ms`) on indexed SQL tables, or data requiring strict real-time consistency (balances, stock reservation, auth revocation).
- **Cache (Redis / CDN):** Hot read-heavy data with `> 10:1` read/write ratio (product catalog, public profiles), expensive aggregations (leaderboards, dashboards), or rate-limit/session state—protected by single-flight coalescing and jittered TTLs.

```mermaid
flowchart TD
    Q1["Query / Endpoint"] --> C1{"Requires strict real-time\nconsistency (e.g. balance)?"}
    C1 -->|"Yes"| NoCache["No Cache: Read Indexed SQL"]
    C1 -->|"No"| C2{"Fast (< 5ms) indexed SQL\nAND low QPS?"}
    C2 -->|"Yes"| NoCache
    C2 -->|"No (> 10:1 R/W ratio,\nexpensive aggregation, or hot QPS)"| Cache["Use Cache (Redis / CDN)\nwith Single-Flight + Jittered TTL"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
// 1. NO CACHE: Fast indexed PK read or strict real-time balance
FUNCTION getAccountBalanceDirect(db, userId)
    RETURN db.queryOne("SELECT id, balance FROM accounts WHERE id = :id", { id: userId })
END FUNCTION

// 2. CACHE WITH SINGLE-FLIGHT: Expensive aggregation / hot read-heavy (> 10:1)
IN_FLIGHT_MAP = {}

FUNCTION getCatalogSummaryCached(db, cache, categoryId)
    key = "catalog:summary:v1:" + categoryId
    cached = cache.get(key)
    IF cached IS NOT NULL THEN RETURN parseJSON(cached)

    // Coalesce concurrent cache misses in this process (single-flight)
    IF IN_FLIGHT_MAP.has(key) THEN
        RETURN AWAIT IN_FLIGHT_MAP.get(key)
    END IF

    promise = computeAndStore(db, cache, key, categoryId)
    IN_FLIGHT_MAP.set(key, promise)
    TRY
        RETURN AWAIT promise
    FINALLY
        IN_FLIGHT_MAP.delete(key)
    END TRY
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

/**
 * No-Cache Path: Use directly for strict real-time consistency (balances)
 * or fast (< 5ms) indexed primary-key lookups at low/moderate QPS.
 */
export async function getAuthoritativeBalance(accountRepo, userId) {
  return accountRepo.findBalanceByUserId(userId);
}

/**
 * Cache-Aside Path with Single-Flight Coalescing & Jittered TTL:
 * Use for > 10:1 read/write hot data or expensive SQL aggregations.
 */
export function createCachedReader({ cache, loader, baseTtlSeconds = 120, logger }) {
  const inFlight = new Map();

  function jitteredTtl() {
    const jitter = Math.floor(Math.random() * Math.max(1, baseTtlSeconds * 0.2));
    return baseTtlSeconds + jitter;
  }

  return async function readThrough(key, ...args) {
    try {
      const hit = await cache.get(key);
      if (hit !== null) {
        return JSON.parse(hit);
      }
    } catch (err) {
      logger?.warn('cache_read_failed', { key, error: err.message });
    }

    if (inFlight.has(key)) {
      return inFlight.get(key);
    }

    const loadPromise = (async () => {
      const freshValue = await loader(...args);
      try {
        await cache.set(key, JSON.stringify(freshValue), { ttlSeconds: jitteredTtl() });
      } catch (err) {
        logger?.warn('cache_write_failed', { key, error: err.message });
      }
      return freshValue;
    })();

    inFlight.set(key, loadPromise);
    try {
      return await loadPromise;
    } finally {
      inFlight.delete(key);
    }
  };
}
```

### Step-by-Step Explanation
1. **`getAuthoritativeBalance` (No Cache):** Skips Redis completely—1 indexed SQL round trip (`< 3 ms`) with zero staleness and zero invalidation bugs.
2. **`createCachedReader` (Cache + Single-Flight):** For expensive aggregations or hot `> 10:1` reads, checks Redis first.
3. **In-process single-flight (`inFlight` Map):** If 100 concurrent requests miss the same cold/expired key in the same Node process, only **1** `loader(...args)` SQL query runs; the other 99 await the same `loadPromise`.
4. **Jittered TTL:** Adds `0–20%` random TTL jitter so keys warmed together do not expire simultaneously.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant C2 as Client 2
    participant API as API (Single-Flight)
    participant R as Redis Cache
    participant DB as SQL DB

    par Concurrent Misses on Hot Aggregation
        C1->>API: GET /dashboard/stats
        C2->>API: GET /dashboard/stats
    end
    API->>R: GET dashboard:stats:v1
    R-->>API: nil (miss)
    Note over API: Client 2 awaits Client 1's inFlight Promise
    API->>DB: SELECT ... GROUP BY ... (1 expensive query, not 2)
    DB-->>API: Aggregated stats (350ms)
    API->>R: SET dashboard:stats:v1 ... EX 134
    API-->>C1: 200 OK
    API-->>C2: 200 OK
```

## 7. Data Model & Constraints Required
Before adding a cache, verify your SQL query actually has the right index!
```sql
-- Often a covering index eliminates the need for caching altogether:
CREATE INDEX idx_orders_user_recent ON orders (user_id, created_at DESC)
INCLUDE (status, total_cents);
```
```redis
# Only cache when > 10:1 R/W ratio or expensive aggregation:
SET catalog:summary:v1:electronics '{"count":412,"topIds":[1,5,9]}' EX 134
```

## 8. Trace Tables (Naive vs Fixed)
**Scenario A — Strict Real-Time Balance (`balance = 100 -> 20`):**
| Step | Naive (Cached Balance, TTL 300s) | Fixed (No Cache, Indexed SQL) |
| :--- | :--- | :--- |
| 1 | User spends `80` in SQL (`balance = 20`) | User spends `80` in SQL (`balance = 20`) |
| 2 | User refreshes UI -> Redis returns **`100` (stale)** | User refreshes UI -> SQL returns **`20` (exact)** |

**Scenario B — Expensive 350 ms Dashboard Query at 200 QPS:**
| Step | No Cache | Fixed (Redis + Single-Flight + Jittered TTL) |
| :--- | :--- | :--- |
| 1 | 200 req/s x 350 ms = **70 active DB connections** | 1 miss runs SQL; 199 coalesce/hit Redis |
| 2 | DB CPU hits 100%, P99 > 5s | DB sees **1 query per ~120s**; P99 < 5 ms |

## 9. Round Trips, Locks & Consistency Level
- **No Cache:** 1 SQL round trip; zero staleness; relies on DB buffer pool + proper indexes.
- **Cache (Hit):** 1 Redis/CDN round trip (`< 1–2 ms`); eventual consistency bounded by TTL + invalidation.
- **Cache (Miss with Single-Flight):** 1 Redis `GET` + 1 SQL query (shared across concurrent misses) + 1 Redis `SET`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Caching `null` / 404 misses not handled** | Repeated requests for non-existent IDs bypass cache and hit SQL | Use short negative caching (`"__NULL__"` for 15–30s) on public endpoints |
| **Multi-instance stampede** | 10 API pods each run 1 miss simultaneously | Acceptable for most workloads; for ultra-heavy queries use Redis distributed lock or probabilistic early refresh |
| **Caching personalized data on shared CDN** | User A sees User B's private data | Never set `Cache-Control: public` on authenticated/user-scoped responses; use `private, no-store` |

## 11. Security & Privacy Notes
- **Tenant & user isolation in cache keys:** Always include `tenantId` or `userId` in keys for scoped data (`dash:v1:tenant:${tenantId}`), never just `dash:v1`.
- **CDN `Vary` headers:** If caching HTTP responses at a CDN, ensure `Authorization` / `Cookie` endpoints are excluded or properly scoped.

## 12. Datastore Variants
- **PostgreSQL / MySQL / SQLite:** Already caches hot pages in RAM (`shared_buffers` / `innodb_buffer_pool_size` / OS page cache). If an indexed query takes `< 5 ms` at low QPS, **do not** add Redis.
- **Redis:** Best for shared cross-pod read caches (`> 10:1` R/W), rate-limiters, and sessions.
- **CDN (Cloudflare / CloudFront):** Best for static assets and public/cacheable `GET` responses (`Cache-Control: public, max-age=60, stale-while-revalidate=30`).
- **Client State (TanStack Query / SWR):** Provides in-browser deduplication and `staleTime` caching so navigating back/forward doesn't re-hit the API.

## 13. Test Checklist
- [ ] Benchmark the SQL query with `EXPLAIN ANALYZE` *with indexes* before deciding to add Redis.
- [ ] Verify `createCachedReader` invokes `loader` only **once** when 20 concurrent calls miss the same key.
- [ ] Verify cache outages (`cache.get` / `cache.set` throwing) fall back cleanly to `loader`.
- [ ] Verify strict real-time endpoints (balances, stock check) bypass the cache.

## 14. When NOT to Use It
- **Do NOT cache** low-QPS queries already under `< 5 ms` on indexed SQL tables.
- **Do NOT cache** data requiring strict real-time consistency (balances, permissions during revocation, seat availability at checkout).
- **Do NOT cache** write-heavy data (`read/write < 5:1`) where invalidation churn outweighs cache hits.

## 15. Related Patterns
- [09-cache-as-source-of-truth](./09-cache-as-source-of-truth.md)
- [14-queue-vs-inline](./14-queue-vs-inline.md)
- [Queue vs Cache vs Database Decision](../async-and-caching/00-foundations/02-queue-vs-cache-vs-database-decision.md)
- [Cache-Aside, Write-Through & Invalidation](../async-and-caching/03-caching/00-cache-aside-write-through-and-invalidation.md)
- [Stampede Protection with Single-Flight and Jitter](../async-and-caching/03-caching/01-stampede-protection-with-single-flight-and-jitter.md)

## 16. Interview Questions
1. **Why might adding Redis in front of a `< 5 ms` indexed PostgreSQL query actually make your system *worse*?**
   <details><summary>Answer</summary>
   PostgreSQL already serves hot indexed rows from `shared_buffers` in ~1–2 ms. Adding Redis introduces another network hop, JSON serialization, cache invalidation bugs, and an extra failure mode without meaningful latency savings at low QPS.
   </details>

2. **What is cache stampede, and how do single-flight + jittered TTL prevent it?**
   <details><summary>Answer</summary>
   When a hot cached key expires, hundreds of concurrent requests miss simultaneously and run the expensive SQL query at once. Single-flight coalesces concurrent misses for the same key into 1 DB query, while jittered TTL prevents keys from expiring in lockstep.
   </details>

3. **Give two examples of data you should *always* cache (or keep in Redis) vs two you should *not* cache.**
   <details><summary>Answer</summary>
   Cache/Redis: rate-limit counters, session state, and expensive `> 10:1` read/write aggregations (leaderboards, catalog summaries). Do not cache: authoritative wallet balances and checkout inventory reservations.
   </details>

## 17. Exercises
1. **Index before cache:** Take a slow `ORDER BY created_at DESC LIMIT 20` query for a user's orders, design a composite/covering index, and compare the cost vs maintaining a Redis list cache.
2. **Negative caching:** Extend `createCachedReader` to cache `null` results for 15 seconds using a sentinel string (`"__NULL__"`) while still returning `null` to callers.

## 18. Summary
- **No Cache:** Low-QPS indexed SQL queries (`< 5 ms`) and strict real-time data (balances).
- **Cache (Redis / CDN):** Hot `> 10:1` read-heavy data, expensive aggregations, rate limits, and sessions.
- **Always protect hot caches** with single-flight coalescing and jittered TTLs.

## 19. Further Reading
- [Use The Index, Luke! (SQL Indexing Before Caching)](https://use-the-index-luke.com/)
- [Martin Fowler: Two Hard Things in Computer Science (Cache Invalidation)](https://martinfowler.com/bliki/TwoHardThings.html)

---
**Navigation:** [Previous: Queue vs Inline](./14-queue-vs-inline.md) | [Section Index](./README.md) | [Next: Backend vs Frontend Responsibility](./16-backend-vs-frontend-responsibility.md)
