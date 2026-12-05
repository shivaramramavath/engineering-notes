# Consistency Risks in Caching

> **Intent:** Never use a cache as the source of truth for permissions, balances, or stock; accept bounded staleness (`TTL`) for read caches or combine explicit post-commit invalidation with a finite TTL safety net and monotonic version guards.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Cache-Aside, Write-Through, and Invalidation](./00-cache-aside-write-through-and-invalidation.md), [When NOT to Defer](../02-write-behind/04-when-not-to-defer.md) |
| **Datastores** | Redis, Primary SQL DB, Read Replicas |
| **Estimated Time** | 25–30 min |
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
Once a team introduces Redis caching, subtle consistency bugs appear that are notoriously hard to reproduce in local testing:
1. **Read-then-write cache poisoning:** Reader A misses Redis, reads `v1` from SQL (or a lagging read replica), pauses briefly, and runs `SET v1` *after* Writer B committed `v2` and ran `DEL`. Redis now holds `v1` for the entire TTL!
2. **Stale authorization / permission checks:** An admin revokes User 99's `ADMIN` role in SQL, but cached permissions (`TTL = 1 hour`) allow User 99 to keep performing admin actions for 59 minutes.
3. **Cache as source of truth:** Storing the only copy of a user's quota, balance, or stock in Redis results in silent data corruption on eviction (`allkeys-lru`) or failover.

## 2. The Naive Approach (and Why It Fails)
```js
// NAIVE: Blindly overwriting Redis on miss without version check, + reading from lagging replica
export async function getPermissionsNaive(redis, readReplicaDb, userId) {
  const cached = await redis.get(`perms:${userId}`);
  if (cached) return JSON.parse(cached);

  // Bug 1: Read replica may lag behind primary by 200ms after a role revocation!
  // Bug 2: Blind SET can overwrite a newer invalidation with an older snapshot!
  const perms = await readReplicaDb.query("SELECT role, version FROM user_perms WHERE user_id = $1", [userId]);
  await redis.set(`perms:${userId}`, JSON.stringify(perms), { EX: 3600 }); // 1-hour TTL!
  return perms;
}
```
**Why it fails:**
- **Replica-lag poisoning:** Caching a lagging replica's stale `ADMIN` row for `3600s` turns a 200 ms replica lag into a 1-hour security vulnerability!
- **Blind `SET` race:** Without comparing `version`, a slow reader can re-populate Redis with `version = 1` after a writer already committed `version = 2` and deleted the cache.

## 3. Forces and Constraints
- **Never use cache as source of truth:** Authoritative state (balances, stock, permissions) must live in the primary ACID database.
- **Accept bounded staleness or invalidate + verify:**
  - For non-critical reads (profiles, catalogs): accept bounded staleness via short TTL + post-commit `DEL`.
  - For security-sensitive reads (permissions, token revocation): either query primary DB directly, or cache with a **versioned monotonic Lua `SET`** + immediate post-commit `DEL` + short TTL safety net (e.g., 60s).
- **Rebuild from Primary, not Replica:** On a cache miss, read from the **primary** DB (or check `version`) so replica lag never gets pinned in Redis for the full TTL.

## 4. The Pattern
Apply three safeguards to bound and eliminate cache consistency risks:
1. **Explicit Domain Classification:** Never cache balances or inventory; only cache read models that tolerate bounded staleness.
2. **Monotonic Versioned Cache Writes (Lua CAS):** Store `{ version, data }` in Redis and use a Lua script on `SET` so a slower reader with `version = 1` **cannot** overwrite a newer `version = 2` already in Redis (or a tombstone).
3. **Post-Commit `DEL` + Short TTL Safety Net:** Always `DEL` after `COMMIT` and keep a finite TTL (`60–300s`) so missed invalidations self-heal.

```mermaid
flowchart TD
    Read["Cache Miss -> Query Primary DB"] --> Got["Row { version: 1, data }"]
    Got --> Lua{"Lua CAS: cached.version < 1 or nil?"}
    Lua -->|"Yes"| Set["SET { version: 1, data } EX 60"]
    Lua -->|"No (Newer v2 already cached!)"| Keep["Keep Newer v2"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION getPermissionsSafe(redis, primaryDb, userId)
    key = "v1:perms:" + userId
    cached = CALL redis.get(key)
    IF cached IS NOT NULL THEN
        RETURN PARSE_JSON(cached)
    END IF

    // Read from PRIMARY DB on cache miss to avoid pinning replica lag
    row = CALL primaryDb.queryOne("SELECT role, version FROM user_perms WHERE user_id = ?", userId)
    IF row IS NULL THEN RETURN NULL

    // Monotonic Lua write: only SET if key is absent or existing.version < row.version
    CALL redis.setIfNewerVersion(key, row.version, TO_JSON(row), ttlSeconds=60)
    RETURN row
END FUNCTION

FUNCTION revokePermission(txRunner, redis, userId, newRole)
    updated = CALL txRunner.inTransaction(FUNCTION(tx)
        RETURN CALL tx.queryOne(
            "UPDATE user_perms SET role = ?, version = version + 1 WHERE user_id = ? RETURNING version",
            newRole, userId
        )
    END FUNCTION)

    // Immediate post-commit invalidation; 60s TTL acts as safety net
    CALL redis.del("v1:perms:" + userId)
    RETURN updated
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Monotonic version-guarded cache reader + post-commit invalidation (ES2024+)
export class ConsistentPermissionCache {
  #redis;
  #primaryRepo;
  #ttlSeconds;

  constructor({ redis, primaryRepo, ttlSeconds = 60 }) {
    this.#redis = redis;
    this.#primaryRepo = primaryRepo;
    this.#ttlSeconds = ttlSeconds;
  }

  #key(userId) {
    return `v1:perms:${userId}`;
  }

  async getPermissions(userId) {
    const key = this.#key(userId);
    const cached = await this.#redis.get(key);
    if (cached !== null) {
      return JSON.parse(cached);
    }

    // Query primary DB (never a lagging replica) on cache miss
    const row = await this.#primaryRepo.findByUserId(userId);
    if (!row) {
      return null;
    }

    // Monotonic CAS write in Redis: rejects stale version <= cached.version
    await this.#redis.setIfNewerVersion(
      key,
      row.version,
      JSON.stringify(row),
      this.#ttlSeconds
    );
    return row;
  }

  async updateRole(userId, newRole) {
    const updated = await this.#primaryRepo.updateRoleBumpVersion(userId, newRole);
    // Invalidate immediately after SQL COMMIT
    await this.#redis.del(this.#key(userId));
    return updated;
  }
}
```

### Step-by-Step Explanation
1. **Primary DB on miss (`primaryRepo.findByUserId`)** prevents replica lag from being cached for the entire TTL.
2. **`version` column in SQL** increments atomically on every permission change (`SET version = version + 1`).
3. **`setIfNewerVersion` (Lua script)** stores the payload alongside `version` (e.g., via a Redis Hash `{ version, payload }` or JSON) and only overwrites if the existing cached `version < row.version`.
4. **Short TTL (`60s`) + post-commit `DEL`** ensures that even if `redis.del` fails after a DB commit, staleness is strictly bounded to 60 seconds.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant R1 as Slow Reader (v1)
    participant W as Writer (Revokes Admin -> v2)
    participant DB as Primary SQL DB
    participant R as Redis

    R1->>R: GET v1:perms:99 -> nil
    R1->>DB: SELECT role='ADMIN', version=1
    Note over R1: GC pause before Redis SET!

    W->>DB: UPDATE user_perms SET role='USER', version=2; COMMIT;
    W->>R: DEL v1:perms:99
    Note over R: Next fast reader populates { role:'USER', version:2 }

    R1->>R: Lua setIfNewerVersion(version=1, role='ADMIN')
    R-->>R1: Rejected (cached version 2 >= 1)!
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE user_perms (
    user_id    BIGINT PRIMARY KEY,
    role       TEXT NOT NULL,
    version    BIGINT NOT NULL DEFAULT 1,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Atomic role update with version bump
UPDATE user_perms
SET    role = $1, version = version + 1, updated_at = NOW()
WHERE  user_id = $2
RETURNING user_id, role, version;
```
```redis
-- Redis Lua script: monotonic versioned cache write
-- KEYS[1] = key, ARGV[1] = newVersion, ARGV[2] = jsonPayload, ARGV[3] = ttlSec
local cur = redis.call("GET", KEYS[1])
if cur then
  local ok, decoded = pcall(cjson.decode, cur)
  if ok and decoded.version and tonumber(decoded.version) >= tonumber(ARGV[1]) then
    return 0 -- Reject older or equal version
  end
end
redis.call("SET", KEYS[1], ARGV[2], "EX", tonumber(ARGV[3]))
return 1
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Blind `SET` + Lagging Replica):**
| Step | Slow Reader | Writer | SQL Primary | Redis `perms:99` |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Reads `ADMIN (v1)` from replica | — | `ADMIN (v1)` | `(empty)` |
| 2 | Pauses | Commits `USER (v2)` & `DEL` | `USER (v2)` | `(deleted)` |
| 3 | Fast reader populates `USER (v2)` | — | `USER (v2)` | `USER (v2)` |
| 4 | Resumes & blind `SET ADMIN (v1)` | — | `USER (v2)` | **`ADMIN (v1)` (Poisoned!)** |

**Fixed (Primary on Miss + Monotonic Lua `SET`):**
| Step | Slow Reader | Writer | SQL Primary | Redis `perms:99` |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Reads `ADMIN (v1)` from primary | — | `ADMIN (v1)` | `(empty)` |
| 2 | Pauses | Commits `USER (v2)` & `DEL` | `USER (v2)` | `(deleted)` |
| 3 | Fast reader sets `USER (v2)` | — | `USER (v2)` | `USER (v2)` |
| 4 | Resumes & runs Lua `setIfNewerVersion(v1)` | — | `USER (v2)` | **`USER (v2)` (Protected!)** |

## 9. Round Trips, Locks & Consistency Level
- **Cache hit:** 1 Redis `GET`, 0 SQL queries.
- **Cache miss:** 1 primary SQL `SELECT` + 1 atomic Lua `EVALSHA`.
- **Consistency:** Monotonic reads once populated; bounded staleness (`<= ttlSeconds`) if a `DEL` fails over the network. For zero-staleness authorization (e.g., immediate session revocation), bypass cache or check a synchronous revocation list / `token_version` in DB.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Delayed-double-delete alternative** | If you don't have a `version` column, a slow reader can poison Redis right after `DEL`. | Either add a `version` column + Lua CAS (best), or schedule a second `DEL` 500 ms later (Outbox/delay queue). |
| **Redis eviction wipes keys (`allkeys-lru`)** | If Redis was mistakenly used as source of truth, data is permanently lost. | Never store authoritative state only in Redis; every cached key must be rebuildable from SQL. |
| **Outbox invalidation failure** | Network blip drops `redis.del` right after SQL commit. | Emit a `cache.invalidate` row in the `outbox` table inside the same SQL TX if strict invalidation SLA is required. |

## 11. Security & Privacy Notes
- **Authorization & billing invariants:** Never trust a stale cache for:
  - Account suspension / ban flags
  - Password / API-key revocation
  - Financial balances or spend limits
- **Fail-closed on security checks:** If Redis is unreachable during an auth/revocation check, query the primary SQL DB (or fail closed with `503`), never fail open to "allow."

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis** | Lua `cjson.decode` version check + `SET EX` | Keep `cjson.decode` payload small (`< 10 KB`) so Lua execution stays sub-millisecond. |
| **PostgreSQL / MySQL / SQLite** | `version BIGINT NOT NULL DEFAULT 1` incremented on every `UPDATE` | Read from primary (not async replica) during cache-miss rebuilds. |
| **MongoDB** | `readConcern: "majority"` on primary + `__v` version field | Avoid reading from secondaries (`secondaryPreferred`) when populating a long-TTL cache. |
| **DynamoDB** | Strongly consistent read (`ConsistentRead: true`) on cache miss | Costs 2x RCU compared to eventually consistent read, but avoids pinning stale replica state. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **Stale version rejected** | Redis holds `{ version: 2, role: "USER" }`; call `setIfNewerVersion` with `version: 1`. | Lua script returns `0`; Redis retains `version: 2`. |
| **Newer version accepted** | Redis holds `{ version: 1 }`; call `setIfNewerVersion` with `version: 2`. | Lua script returns `1`; Redis updates to `version: 2`. |
| **Post-commit invalidation** | Update role in DB -> call `redis.del`. | Next `getPermissions` misses Redis and loads `version: 2` from primary DB. |

## 14. When NOT to Use It
- **Zero-staleness invariants (money, stock, immediate bans):** Do not cache at all—read directly from the primary ACID database inside a transaction.

## 15. Related Patterns
- [Cache-Aside, Write-Through, and Invalidation](./00-cache-aside-write-through-and-invalidation.md) — Core Cache-Aside pattern.
- [Cache as Source of Truth](../../anti-patterns-and-decisions/09-cache-as-source-of-truth.md) — Why volatile caches must never be authoritative.
- [When NOT to Defer](../02-write-behind/04-when-not-to-defer.md) — Synchronous ACID boundaries.
- [Dual Writes](../../anti-patterns-and-decisions/02-dual-writes.md) — Handling DB + cache/queue failures safely.

## 16. Interview Questions
<details>
<summary>1. Why is reading from a SQL read replica on a cache miss dangerous?</summary>
If a write just committed to the primary DB and invalidated Redis, a read 50 ms later can miss Redis and hit a read replica that hasn't replicated the write yet. The app then caches the **stale** replica row in Redis for the entire TTL (turning 50 ms of replica lag into minutes of stale cache). Rebuild misses from the primary DB or use versioned CAS writes.
</details>

<details>
<summary>2. How does a monotonic version guard (`setIfNewerVersion`) prevent cache poisoning?</summary>
Every DB row carries an incrementing `version` integer. When a slow reader finally tries to populate Redis with `version = 1` after a writer already committed `version = 2` (and another reader populated `version = 2`), the Lua script compares `cached.version >= newVersion` and rejects the stale write.
</details>

<details>
<summary>3. What is the "cache as source of truth" anti-pattern?</summary>
Treating Redis as the only persistent store for authoritative state (like balances, quotas, or permissions). Because caches can evict keys (`allkeys-lru`), restart, or lose writes on async failover, any data that cannot be reconstructed from a durable primary store does not belong exclusively in a cache.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Trace a "delayed double-delete" when you cannot add a `version` column to a legacy table</summary>
```pseudo
FUNCTION updateLegacyEntity(db, redis, delayQueue, id, patch)
    // 1. Delete cache before/after? Always commit DB first!
    CALL db.updateAndCommit(id, patch)
    CALL redis.del("legacy:" + id)
    // 2. Schedule a second DEL 500ms later to wipe any in-flight stale read that raced
    CALL delayQueue.enqueueAfter(500, { action: "DEL", key: "legacy:" + id })
END FUNCTION
```
</details>

## 18. Summary
- **Never** use a cache as the source of truth for permissions, balances, or stock.
- Accept bounded staleness (`TTL`) for read caches, or pair **post-commit `DEL`** with a **short TTL safety net**.
- Rebuild cache misses from the **primary DB** (not lagging replicas) and use **monotonic `version` CAS** writes to prevent slow readers from poisoning Redis.

## 19. Further Reading
- [Facebook: Scaling Memcache at Facebook (Leases & Stale Set Prevention)](https://research.facebook.com/publications/scaling-memcache-at-facebook/)
- [Redis Lua Scripting](https://redis.io/docs/latest/develop/interact/programmability/eval-intro/)

---

**Navigation:** [Previous: Layered Caching](./05-layered-caching.md) | [Section Index](./README.md) | [Next: —](—)
