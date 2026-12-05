# Anti-Pattern: Cache as Source of Truth

> **Intent:** Prevent silent data loss and authorization drift by keeping the primary durable database as the authoritative source of truth while treating caches as disposable, rebuildable projections.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [02-dual-writes](./02-dual-writes.md), [Cache-Aside, Write-Through & Invalidation](../async-and-caching/03-caching/00-cache-aside-write-through-and-invalidation.md) |
| **Datastores** | Primary SQL DB (PostgreSQL / MySQL / SQLite), Redis |
| **Estimated Time** | 20–30 min |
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
Teams often reach for Redis to speed up hot reads or writes—and gradually start storing authoritative state **only** in Redis without durable SQL backing. Typical victims are wallet balances, loyalty points, feature entitlements, user roles/permissions, or active subscription quotas.

When Redis hits `maxmemory` and triggers LRU/LFU eviction, restarts without AOF `fsync=always`, or suffers a primary failover before async replication completes, those keys vanish. Worse, if a `TTL` was accidentally attached or a `FLUSHDB` runs during maintenance, balances reset to `0`, paid entitlements disappear, or revoked permissions silently vanish. Unlike a cache miss that can be recomputed from PostgreSQL, there is nothing underneath to rebuild from.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Authoritative credit balance stored ONLY in Redis
export async function grantCreditsNaive(redis, userId, amount) {
  const key = `wallet:balance:${userId}`;
  const newBalance = await redis.incrby(key, amount);
  // No SQL ledger row, no durable constraint, no audit trail.
  // If Redis evicts this key or fails over, the user's purchased credits are gone forever.
  return { userId, balance: newBalance };
}

export async function spendCreditsNaive(redis, userId, cost) {
  const key = `wallet:balance:${userId}`;
  const current = Number((await redis.get(key)) ?? 0);
  if (current < cost) {
    throw new Error('INSUFFICIENT_FUNDS');
  }
  return redis.decrby(key, cost); // Race condition + lost if evicted!
}
```
**Why the naive approach breaks:**
- **Eviction = permanent data loss:** Under memory pressure (`allkeys-lru` or `volatile-lru`), Redis treats keys as disposable. Losing a balance or RBAC grant cannot be recovered.
- **No relational invariants or audit trail:** Redis cannot enforce foreign keys (`user_id REFERENCES users(id)`), `CHECK (balance >= 0)` alongside an immutable `ledger_entries` table, or transactional rollback with an order record.
- **Failover window loss:** Redis replication is asynchronous by default; a primary crash drops recently acknowledged `INCRBY` writes.
- **Check-then-act race:** `GET` followed by `DECRBY` lets two concurrent requests both observe `current >= cost` and drive the balance negative.

## 3. Forces and Constraints
- **Durability vs. Latency:** Financial balances, permissions, and entitlements require ACID durability (`fsync` on commit), while reads may still need sub-5 ms latency under heavy traffic.
- **Rebuildability:** Any cache entry must be safe to delete (`DEL`) at any moment without losing business state.
- **Explicit Exceptions:** Ephemeral state with explicit acceptable loss (online presence, sliding-window rate limits, or debounced `view_count` write-behind counters) *may* live in Redis temporarily.
- **Consistency Window:** Permissions and balances must reflect revocations or debits promptly; stale cache hits must never authorize a spend or an admin action.

## 4. The Pattern
Assign **one** durable primary datastore (SQL database) as the System of Record for all authoritative state. Writes go directly to the SQL database inside an ACID transaction (with constraints and ledger/audit rows), then **invalidate** (delete) or **version-bump** the cache key. Reads use cache-aside: check Redis first, and on a miss, query the SQL database and repopulate Redis with a bounded TTL.

```mermaid
flowchart LR
    Client["Client Request"] --> API["API Service"]
    API -->|"Authoritative Write (TX)"| SQL[("Primary SQL DB\n(Source of Truth)")]
    API -->|"Read Miss Fallback"| SQL
    API -->|"Read Hit / Invalidate"| Redis[("Redis Cache\n(Disposable Projection)")]
    SQL -.->|"Outbox / Reconciliation\n(If Async Cache Sync)"| Redis
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE WalletRepository
    FUNCTION spendWithLedger(userId, amount, idempotencyKey) -> Result
    FUNCTION getBalance(userId) -> Integer
END INTERFACE

INTERFACE CachePort
    FUNCTION get(key) -> String OR NULL
    FUNCTION set(key, value, ttlSeconds)
    FUNCTION del(key)
END INTERFACE

FUNCTION getWalletBalance(repo, cache, userId)
    cacheKey = "wallet:v1:" + userId
    cached = cache.get(cacheKey)
    IF cached IS NOT NULL THEN
        RETURN parseInt(cached)
    END IF

    // Cache miss or eviction: safely rebuild from SQL source of truth
    balance = repo.getBalance(userId)
    cache.set(cacheKey, toString(balance), ttlSeconds = 60)
    RETURN balance
END FUNCTION

FUNCTION spendCredits(repo, cache, userId, amount, idempotencyKey)
    // 1. Mutate authoritative SQL DB atomically (with CHECK balance >= amount)
    result = repo.spendWithLedger(userId, amount, idempotencyKey)
    // 2. Best-effort cache invalidation (never store truth only in cache)
    TRY
        cache.del("wallet:v1:" + userId)
    CATCH CacheError
        // Bounded TTL ensures eventual convergence; log metric
    END TRY
    RETURN result
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export class InsufficientFundsError extends Error {
  constructor(userId, balance, requested) {
    super(`User ${userId} has ${balance}, cannot spend ${requested}`);
    this.name = 'InsufficientFundsError';
    this.statusCode = 409;
  }
}

/**
 * Reads wallet balance using cache-aside.
 * Redis is strictly a disposable read cache; SQL owns the authoritative balance.
 */
export async function getWalletBalance({ walletRepo, cache }, userId) {
  const cacheKey = `wallet:v1:${userId}`;

  try {
    const cached = await cache.get(cacheKey);
    if (cached !== null) {
      return { balance: Number(cached), source: 'cache' };
    }
  } catch {
    // Redis outage degrades gracefully to SQL rather than failing the request
  }

  const balance = await walletRepo.getAuthoritativeBalance(userId);

  try {
    await cache.set(cacheKey, String(balance), { ttlSeconds: 60 });
  } catch {
    // Cache population failure is non-fatal
  }

  return { balance, source: 'database' };
}

/**
 * Spends credits against the primary SQL database first, then invalidates cache.
 * Mutations NEVER trust or mutate the cache as the authoritative balance.
 */
export async function spendCredits(
  { walletRepo, cache, logger },
  { userId, amount, idempotencyKey }
) {
  if (!Number.isInteger(amount) || amount <= 0) {
    throw new RangeError('amount must be a positive integer');
  }

  // Authoritative atomic SQL debit + ledger insert
  const updated = await walletRepo.debitAtomically({
    userId,
    amount,
    idempotencyKey,
  });

  if (!updated) {
    const current = await walletRepo.getAuthoritativeBalance(userId);
    throw new InsufficientFundsError(userId, current, amount);
  }

  // Delete cache key so next read rebuilds from SQL (avoid writing stale values)
  try {
    await cache.del(`wallet:v1:${userId}`);
  } catch (err) {
    logger?.warn('cache_invalidation_failed', { userId, error: err.message });
  }

  return { userId, newBalance: updated.balance, ledgerId: updated.ledgerId };
}
```

### Step-by-Step Explanation
1. **Graceful cache degradation on reads:** `getWalletBalance` wraps `cache.get` and `cache.set` in `try/catch` so a Redis restart or network blip falls back cleanly to `walletRepo.getAuthoritativeBalance(userId)`.
2. **Authoritative write path:** `spendCredits` validates input and immediately delegates to `walletRepo.debitAtomically`, which executes a single atomic SQL update + ledger insert guarded by `WHERE balance >= :amount`.
3. **Invalidation over cache-write:** After SQL commits, we `DEL` the cache key instead of `SET`ting the new value. Deleting prevents two concurrent writes from leaving the slower writer's older balance in Redis.
4. **Bounded TTL safety net:** Even if `cache.del` fails during a transient Redis blip, the 60-second TTL guarantees stale cached balances expire automatically.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Service
    participant R as Redis (Cache)
    participant DB as Primary SQL DB (Truth)

    C->>A: POST /wallet/spend (amount=50)
    A->>DB: BEGIN; UPDATE wallets SET balance = balance - 50 WHERE balance >= 50; INSERT ledger; COMMIT
    DB-->>A: newBalance = 150
    A->>R: DEL wallet:v1:42
    R-->>A: 1 (or timeout - non-fatal)
    A-->>C: 200 OK { newBalance: 150 }

    Note over R,DB: Later, Redis restarts and loses all keys
    C->>A: GET /wallet/balance
    A->>R: GET wallet:v1:42
    R-->>A: nil (cache miss)
    A->>DB: SELECT balance FROM wallets WHERE user_id = 42
    DB-->>A: 150
    A->>R: SET wallet:v1:42 "150" EX 60
    A-->>C: 200 OK { balance: 150, source: "database" }
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE wallets (
    user_id     BIGINT PRIMARY KEY,
    balance     BIGINT NOT NULL DEFAULT 0 CHECK (balance >= 0),
    version     BIGINT NOT NULL DEFAULT 1,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE wallet_ledger (
    id              BIGSERIAL PRIMARY KEY,
    user_id         BIGINT NOT NULL REFERENCES wallets(user_id),
    delta           BIGINT NOT NULL,
    idempotency_key TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, idempotency_key)
);
```
```redis
# Disposable cache key — safe to evict or FLUSHDB at any time
# Key: wallet:v1:<user_id>  Value: "150"  TTL: 60s
SET wallet:v1:42 "150" EX 60
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Redis-Only Balance + Eviction):**
| Step | Action | Redis State | SQL State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | User buys 500 credits | `wallet:balance:42 = 500` | *(none)* | User sees 500 credits |
| 2 | Redis hits `maxmemory`, evicts key | *(evicted)* | *(none)* | Key silently disappears |
| 3 | User checks balance | `nil` -> treated as `0` | *(none)* | **500 purchased credits lost permanently** |

**Fixed (SQL Source of Truth + Disposable Cache):**
| Step | Action | Redis State | SQL State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | User buys 500 credits | `DEL wallet:v1:42` | `balance = 500`, ledger `+500` | Durable commit + cache invalidated |
| 2 | Redis hits `maxmemory`, evicts key | *(evicted)* | `balance = 500` | No data loss; SQL intact |
| 3 | User checks balance | Miss -> `SET "500" EX 60` | `SELECT` returns `500` | **Rebuilt cleanly; user sees 500 credits** |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 1–2 Redis calls (no durability, no cross-check).
- **Fixed round trips:**
  - **Write:** 1 SQL transaction + 1 async/best-effort Redis `DEL`.
  - **Read (hit):** 1 Redis `GET`.
  - **Read (miss):** 1 Redis `GET` + 1 SQL `SELECT` + 1 Redis `SET`.
- **Locking / Isolation:** SQL `UPDATE ... WHERE balance >= :amount` acquires a brief row-level exclusive lock under `READ COMMITTED`, preventing negative balances.
- **Consistency:** Authoritative writes and permission checks read/write SQL directly (strong consistency); non-critical balance displays via cache are eventually consistent within the TTL window.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Redis `DEL` fails after SQL commit** | Cache serves stale balance until TTL expires | Keep TTL short (e.g., 30–60s) or bypass cache on mutation-critical paths |
| **Cache stampede on popular key** | 500 concurrent misses hit SQL at once | Use single-flight coalescing + jittered TTL |
| **Stale cache read before spend** | UI shows 100 credits, actual SQL balance is 40 | SQL `WHERE balance >= :amount` rejects the spend safely with `409 Conflict` |
| **Redis completely down** | Cache reads/writes throw connection errors | Catch cache errors and fall back to SQL with circuit breaker |
| **Write-behind counter loss** | Ephemeral `view_count` buffer in Redis is lost on crash | Only use write-behind for data with **explicit acceptable loss**, never balances or RBAC |

## 11. Security & Privacy Notes
- **Never cache authorization decisions indefinitely:** If a user's admin role or API key is revoked in SQL, a long-lived Redis permission cache allows continued unauthorized access. Either check SQL/short-TTL tokens or push explicit revocation events (`DEL` / versioned key bump).
- **Avoid caching raw PII unnecessarily:** Store minimal derived state (e.g., `role_version` or `balance` integer) rather than full user profiles with emails/addresses in shared Redis instances.
- **Namespace & ACLs:** Use Redis ACLs and key prefixes (`wallet:v1:`) so unrelated services cannot accidentally overwrite or flush authoritative-looking keys.

## 12. Datastore Variants
- **PostgreSQL / MySQL / SQLite:** Primary System of Record. Use `CHECK (balance >= 0)` and `UNIQUE (user_id, idempotency_key)` on the ledger table.
- **Redis:** Disposable cache (`EX` TTL) or ephemeral state with explicit acceptable loss (rate-limit buckets, online presence heartbeats, debounced `last_seen` / `view_count` write-behind).
- **MongoDB / DynamoDB:** Can serve as the primary durable document/KV store if configured with `w: "majority"` (MongoDB) or strongly consistent reads (`ConsistentRead: true` in DynamoDB), paired with DAX/Redis only as a read cache.
- **Client State:** Browser `localStorage` / Redux / React Query is **never** a source of truth for balances or permissions; always treat it as a UI projection of the backend SQL state.

## 13. Test Checklist
- [ ] Flush/clear Redis completely (`FLUSHDB`) during a test run and verify all balances, permissions, and entitlements rebuild identically from SQL.
- [ ] Simulate Redis connection timeout on `GET` and `DEL` and verify reads/writes succeed against SQL.
- [ ] Run two concurrent `spendCredits` calls for 80 credits each on a 100-credit wallet; verify exactly one succeeds and one throws `InsufficientFundsError`.
- [ ] Verify `wallet_ledger` contains an exact audit trail matching `wallets.balance`.
- [ ] Verify permission revocation invalidates or bypasses the cache immediately.

## 14. When NOT to Use It
You **do not** need a backing SQL write on every update when the data is inherently ephemeral and has **explicit acceptable loss**:
- **Online presence / typing indicators:** Losing 5 seconds of "User is typing" on Redis restart is harmless.
- **Sliding-window rate limiters:** Resetting a 60-second rate-limit counter on failover is an acceptable trade-off for sub-millisecond performance.
- **High-frequency non-financial counters:** Article `view_count` or `last_seen` timestamps coalesced in Redis and flushed to SQL every 30 seconds via write-behind.

## 15. Related Patterns
- [02-dual-writes](./02-dual-writes.md)
- [15-cache-vs-no-cache](./15-cache-vs-no-cache.md)
- [Queue vs Cache vs Database Decision](../async-and-caching/00-foundations/02-queue-vs-cache-vs-database-decision.md)
- [Cache-Aside, Write-Through & Invalidation](../async-and-caching/03-caching/00-cache-aside-write-through-and-invalidation.md)
- [Reconciliation & Acceptable Loss](../async-and-caching/02-write-behind/03-reconciliation-and-acceptable-loss.md)
- [When Not to Defer](../async-and-caching/02-write-behind/04-when-not-to-defer.md)

## 16. Interview Questions
1. **Why is Redis AOF (`appendfsync everysec`) still dangerous if Redis is your only store for user balances?**
   <details><summary>Answer</summary>
   Even with AOF `everysec`, up to 1 second of committed writes can be lost on crash, and Redis lacks relational constraints (`CHECK`, foreign keys, multi-table ACID transactions) and still risks accidental `TTL` or `maxmemory` eviction misconfiguration.
   </details>

2. **If you update SQL first and then `DEL` Redis, what happens if a concurrent reader reads SQL *before* your commit and writes the old value to Redis *after* your `DEL`?**
   <details><summary>Answer</summary>
   That is a classic cache-aside race condition leaving a stale value in Redis until TTL expires. Mitigations include short TTLs, versioned cache keys (`wallet:v{version}:{userId}`), or reading from SQL directly for mutation-critical paths.
   </details>

3. **Which types of data *are* okay to store exclusively in Redis?**
   <details><summary>Answer</summary>
   Ephemeral state with explicit acceptable loss: rate-limit counters, online presence heartbeats, distributed locks/leases, and debounced non-financial write-behind counters like `view_count` or `last_seen`.
   </details>

## 17. Exercises
1. **Audit your keys:** List 5 Redis keys in a typical web app (e.g., `session:*`, `ratelimit:*`, `wallet:*`, `rbac:*`, `views:*`) and classify each as *Authoritative (must be backed by SQL)* or *Ephemeral (acceptable loss)*.
2. **Versioned invalidation:** Modify `getWalletBalance` and `spendCredits` to include `wallet.version` in the cache key (`wallet:${userId}:v${version}`) so stale concurrent reads can never overwrite newer cache entries.

## 18. Summary
- **Primary SQL DB owns truth** for balances, permissions, entitlements, and anything with financial, legal, or security impact.
- **Redis is a disposable projection** (cache-aside with bounded TTL and best-effort `DEL` on write).
- **Ephemeral exceptions** (presence, rate limits, write-behind counters) are only allowed when data loss is explicitly acceptable.

## 19. Further Reading
- [Redis Persistence & Durability Trade-offs](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [Facebook Memcache Scaling Paper (Cache-Aside & Leases)](https://research.facebook.com/publications/scaling-memcache-at-facebook/)

---
**Navigation:** [Previous: Locks Held Across Network Calls](./08-locks-held-across-network-calls.md) | [Section Index](./README.md) | [Next: Polling Storms](./10-polling-storms.md)
