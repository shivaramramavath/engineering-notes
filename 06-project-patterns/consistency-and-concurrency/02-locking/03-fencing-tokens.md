# Fencing Tokens

> **Intent:** Prevent stale distributed lock holders (waking up after a GC pause or network partition) from corrupting storage by issuing monotonically increasing tokens validated at the storage layer.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Area** | Backend |
| **Prerequisites** | [Distributed Lock with Token and TTL](./02-distributed-lock-with-token-and-ttl.md), [Ordering and Clock Pitfalls](../00-foundations/03-ordering-and-clock-pitfalls.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite, Redis, DynamoDB, MongoDB |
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

Worker 1 acquires a distributed lock with a 5-second TTL to update a shared ledger or configuration object in storage. Immediately after acquiring the lock, Worker 1 experiences a 10-second stop-the-world GC pause (or a TCP stall). While Worker 1 is frozen:
1. Its lock TTL expires at `t = 5s`.
2. Worker 2 acquires the lock, computes a new state, and writes it to storage at `t = 6s`.
3. Worker 1 wakes up at `t = 10s`, still believing it holds the lock, and overwrites storage with its stale computation—corrupting Worker 2's committed write.

Even a 100% bug-free distributed lock with random owner tokens and Lua release scripts cannot prevent a paused client from issuing a late write to downstream storage.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: checking lock ownership in the worker before writing (TOCTOU race!)
async function writeWithNaiveCheck(lock, storage, key, value) {
  const lease = await lock.acquire(key, 5000);
  if (!lease) throw new Error('Busy');

  const computed = await computeState(value);
  // Worker checks Redis: "Do I still own it?" -> Yes!
  // ...Then a 6-second GC pause happens RIGHT HERE...
  await storage.writeUnconditionally(key, computed); // Overwrites newer writer!
}
```

**Why it fails:**
- Checking "do I still own the lock?" before calling `storage.write()` is a classic **Time-of-Check to Time-of-Use (TOCTOU)** race. A pause can occur *between* the check and the storage write, or even *in flight* inside the TCP buffer.
- The lock service cannot revoke a network packet already sent to the storage server. Only the **storage server itself** can reject stale writes.

## 3. Forces and Constraints

- **Monotonicity:** Fencing tokens must be strictly increasing across lock acquisitions (`33`, then `34`, then `35`)—never random UUIDs or wall-clock timestamps.
- **Storage participation:** The target database or object store must persist `last_fencing_token` alongside the resource and reject any write where `incoming_token <= last_fencing_token`.
- **Single-point-of-monotonicity:** If the lock service restarts (e.g., Redis loses volatile state), the token sequence must not reset below tokens already stored in the database.

## 4. The Pattern

1. The lock service issues a **monotonically increasing `fencing_token`** (`33`, then `34`) on every acquisition.
2. The worker passes `fencing_token` with every write to the storage layer.
3. Storage verifies `WHERE fencing_token < :incoming_token` (rejecting token `33` after `34` has written).

```mermaid
flowchart LR
    W1["Worker 1 (token=33)"] -->|"1. Acquire -> 33, then GC pause"| Lock["Lock Service (epoch counter)"]
    W2["Worker 2 (token=34)"] -->|"2. Acquire -> 34"| Lock
    W2 -->|"3. Write(token=34)"| DB["Storage (last_token=34)"]
    W1 -->|"4. Late Write(token=33)"| DB
    DB -->|"REJECT (33 <= 34)"| W1
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE FencedLockService
    FUNCTION acquire(resourceKey, ttlMs) RETURNS { ownerToken, fencingToken } OR NULL
END INTERFACE

INTERFACE FencedStorage
    FUNCTION writeIfFenced(resourceId, data, fencingToken) RETURNS Applied OR StaleTokenError
END INTERFACE

FUNCTION updateResourceSafely(lockSvc, storage, resourceId, computeFn)
    lease = lockSvc.acquire(resourceId, 5000)
    IF lease IS NULL THEN THROW BusyError

    TRY
        newData = computeFn()
        result = storage.writeIfFenced(resourceId, newData, lease.fencingToken)
        RETURN result
    FINALLY
        lockSvc.release(lease)
    END TRY
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)
import { randomUUID } from 'node:crypto';

export class StaleFencingTokenError extends Error {
  constructor(resourceId, incomingToken, currentToken) {
    super(
      `Rejected stale write for ${resourceId}: token ${incomingToken} <= stored ${currentToken}`
    );
    this.name = 'StaleFencingTokenError';
    this.statusCode = 409;
  }
}

/**
 * Lock service adapter issuing monotonic fencing tokens via Redis INCR + lease key.
 */
const ACQUIRE_FENCED_LUA = `
if redis.call("SET", KEYS[1], ARGV[1], "NX", "PX", ARGV[2]) then
  return redis.call("INCR", KEYS[2])
else
  return 0
end
`;

const RELEASE_FENCED_LUA = `
if redis.call("GET", KEYS[1]) == ARGV[1] then
  return redis.call("DEL", KEYS[1])
else
  return 0
end
`;

export class FencedLockService {
  constructor(redisClient) {
    this.redis = redisClient;
  }

  async acquire(resourceKey, ttlMs = 5000) {
    const ownerToken = randomUUID();
    const lockKey = `lock:${resourceKey}`;
    const seqKey = `fence_seq:${resourceKey}`;

    const fencingToken = await this.redis.eval(
      ACQUIRE_FENCED_LUA,
      2,
      lockKey,
      seqKey,
      ownerToken,
      String(ttlMs)
    );

    if (!fencingToken || fencingToken === 0) return null;
    return { lockKey, ownerToken, fencingToken: Number(fencingToken) };
  }

  async release(lease) {
    const res = await this.redis.eval(
      RELEASE_FENCED_LUA,
      1,
      lease.lockKey,
      lease.ownerToken
    );
    return res === 1;
  }
}

/**
 * Storage-side enforcement: only accept writes with a strictly higher fencingToken.
 */
export async function writeWithFencing(storagePort, { resourceId, payload, fencingToken }) {
  if (!Number.isInteger(fencingToken) || fencingToken <= 0) {
    throw new Error('Positive integer fencingToken is required');
  }

  const outcome = await storagePort.upsertIfNewerToken({
    resourceId,
    payload,
    fencingToken,
  });

  if (!outcome.applied) {
    throw new StaleFencingTokenError(resourceId, fencingToken, outcome.currentToken);
  }

  return outcome.row;
}
```

### Step-by-Step Explanation
1. **`ACQUIRE_FENCED_LUA`** atomically sets the lease key (`SET ... NX PX`) and, only on success, increments a separate persistent sequence key (`INCR fence_seq:<resource>`) to produce `fencingToken` (`33`, then `34`, ...).
2. The worker executes its computation and passes `lease.fencingToken` into **`writeWithFencing`**.
3. **`storagePort.upsertIfNewerToken`** executes a single atomic conditional write in the database (`WHERE fencing_token < $incoming`), rejecting any delayed write from an expired lease (`33 <= 34`).
4. In `finally`, **`release`** cleans up the Redis lease only if `ownerToken` still matches.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant L as Lock Service
    participant DB as Storage (last_token=32)

    W1->>L: Acquire lock
    L-->>W1: Granted (fencing_token = 33)
    Note over W1: W1 pauses 10s (TTL expires at 5s)

    W2->>L: Acquire lock
    L-->>W2: Granted (fencing_token = 34)
    W2->>DB: UPDATE ... SET val='B', fencing_token=34 WHERE fencing_token < 34
    DB-->>W2: 1 row updated (last_token is now 34)

    Note over W1: W1 wakes up and sends stale write!
    W1->>DB: UPDATE ... SET val='A', fencing_token=33 WHERE fencing_token < 33
    DB-->>W1: 0 rows updated (REJECTED: 33 < 34 is false)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE fenced_configs (
    resource_id     TEXT PRIMARY KEY,
    payload         JSONB NOT NULL,
    fencing_token   BIGINT NOT NULL DEFAULT 0,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Atomic storage-side fencing check (handles both initial insert and updates)
INSERT INTO fenced_configs (resource_id, payload, fencing_token)
VALUES ($1, $2, $3)
ON CONFLICT (resource_id) DO UPDATE
SET payload       = EXCLUDED.payload,
    fencing_token = EXCLUDED.fencing_token,
    updated_at    = NOW()
WHERE fenced_configs.fencing_token < EXCLUDED.fencing_token
RETURNING *;
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (No Fencing Token on Storage):**
| Step | Worker 1 | Worker 2 | Storage State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Acquires lock (TTL 5s) | — | `val='init'` | W1 computes `'A'` |
| 2 | Freezes 10s (TTL expires) | Acquires lock | `val='init'` | W2 computes `'B'` |
| 3 | Still frozen | Writes `'B'` | `val='B'` | W2 succeeds |
| 4 | Wakes up, writes `'A'` | — | `val='A'` | **Silent corruption:** `'B'` lost |

**Fixed (Monotonic Fencing Token Checked by Storage):**
| Step | Worker 1 | Worker 2 | Storage (`val`, `fencing_token`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Acquires lock (`token=33`) | — | `('init', 32)` | W1 computes `'A'` |
| 2 | Freezes 10s (TTL expires) | Acquires lock (`token=34`) | `('init', 32)` | W2 computes `'B'` |
| 3 | Still frozen | Writes `'B'` (`token=34`) | `('B', 34)` | `32 < 34` → Applied |
| 4 | Wakes up, writes `'A'` (`token=33`) | — | `('B', 34)` | `34 < 33` is false → **Rejected** |

## 9. Round Trips, Locks & Consistency Level

- **Round trips:** 1 to lock service (`EVAL` acquire), 1 to storage (`INSERT ... ON CONFLICT ... WHERE fencing_token < $token`), 1 to lock service (`EVAL` release).
- **Locking / Isolation:** Storage row lock is held only for the single `INSERT ... ON CONFLICT DO UPDATE` statement; safe at `READ COMMITTED`.
- **Observed verification:** PostgreSQL's `ON CONFLICT DO UPDATE ... WHERE` evaluates the `WHERE` clause against the existing locked row, guaranteeing `fencing_token` never regresses even under concurrent writes.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Redis loses `fence_seq` on restart (no AOF)** | Counter resets to `1`; all new writes rejected by storage (`34 < 1` is false) | Persist `fence_seq` in durable storage (PostgreSQL sequence / etcd Raft index) or Redis AOF `fsync=always` |
| **Worker makes multiple writes under one lease** | First write sets `fencing_token = 34`; second write with `34` would fail `34 < 34`! | Either send one batched write per lease, or use `(fencing_token, sub_seq)` / `<=` only for same `owner_token` |
| **External API has no `fencing_token` field** | Third-party API cannot enforce `fencing_token < incoming` | Check if API supports `If-Match` / `version` (e.g., Stripe/S3) or route writes through a fenced proxy |
| **Token integer overflow** | `int4` overflows at 2.1B | Always use 64-bit `BIGINT` (`9.22e18` capacity) |

## 11. Security & Privacy Notes

- **Untrusted clients:** Never accept a `fencing_token` supplied by an external browser or untrusted client; an attacker could send `fencing_token = 999999999` and permanently lock out legitimate workers. Fencing tokens are strictly server-to-server.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `ON CONFLICT DO UPDATE ... WHERE table.fencing_token < EXCLUDED.fencing_token` | Also works with a `BEFORE UPDATE` trigger to enforce across all queries |
| **MySQL** | `UPDATE tbl SET ..., fencing_token = ? WHERE id = ? AND fencing_token < ?` | Use `INSERT ... ON DUPLICATE KEY UPDATE` with `IF(fencing_token < VALUES(fencing_token), ...)` |
| **SQLite** | `ON CONFLICT(id) DO UPDATE SET ... WHERE excluded.fencing_token > fencing_token` | Supported since SQLite 3.24+ |
| **DynamoDB** | `ConditionExpression: "attribute_not_exists(fencing_token) OR fencing_token < :t"` | Native conditional write support |
| **MongoDB** | `updateOne({ _id: id, fencingToken: { $lt: token } }, { $set: { ..., fencingToken: token } })` | Ensure `fencingToken` is initialized to `0` on document creation |
| **etcd / ZooKeeper** | `mod_revision` / `zxid` acts as a built-in linearizable fencing token | No separate sequence key needed |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Normal progression | Write with `token=1`, then `token=2` | Both succeed; stored `fencing_token = 2` |
| Stale token rejection | Write `token=2` first, then `token=1` | `token=1` throws `StaleFencingTokenError`; payload remains from `token=2` |
| Same token replay | Write `token=2` twice | Second write rejected (`2 < 2` is false) |
| Concurrent fenced writes | Race `token=5` and `token=6` against DB | Final stored state is `token=6` regardless of arrival order |

## 14. When NOT to Use It

- **Single-database workflows:** If you can do the entire read-check-write inside one PostgreSQL transaction using [Row and Advisory Locks](./01-row-and-advisory-locks.md) or [Lock-Free Alternatives](./04-lock-free-alternatives.md), you don't need distributed locks or fencing tokens at all.
- **Idempotent/advisory deduplication only:** If an occasional duplicate execution is harmless (e.g., warming a cache), a simple [Distributed Lock with Token and TTL](./02-distributed-lock-with-token-and-ttl.md) is enough.

## 15. Related Patterns

- [Distributed Lock with Token and TTL](./02-distributed-lock-with-token-and-ttl.md)
- [Leader Election by Conditional Write](../../data-access/03-consume-and-claim/05-leader-election-by-conditional-write.md)
- [Ordering and Clock Pitfalls](../00-foundations/03-ordering-and-clock-pitfalls.md)
- [Optimistic vs Pessimistic Locking Decision Guide](./00-optimistic-vs-pessimistic-decision-guide.md)

## 16. Interview Questions

1. **Why can't a UUID `owner_token` in Redis serve as a fencing token?**
<details>
<summary>Answer</summary>
A fencing token must establish a total order between earlier and later lock acquisitions so storage can tell which write is newer. Random UUIDs have no ordering (`uuidA < uuidB` is meaningless). The token must be a strictly monotonically increasing integer (e.g., `33`, `34`, `35`).
</details>

2. **What happens if your Redis lock service restarts without persistence while using `INCR` for fencing tokens?**
<details>
<summary>Answer</summary>
If `fence_seq` resets to `0`, newly acquired locks will receive tokens `1, 2, 3...`, which are smaller than the `fencing_token` values already persisted in storage (e.g., `34`). Storage will reject every new write until the counter catches up or the sequence is backed by a durable store like PostgreSQL or etcd.
</details>

3. **How is a fencing token different from an optimistic `version` column?**
<details>
<summary>Answer</summary>
An optimistic `version` column checks equality (`WHERE version = 5`) and increments by 1 on each write. A fencing token checks inequality (`WHERE fencing_token < 34`) and comes from a *lock service* epoch—allowing a newer lock holder (`34`) to succeed even if the previous lock holder (`33`) crashed without ever writing to storage.
</details>

## 17. Exercises

1. **Durable PostgreSQL fencing sequence:** Replace the Redis `INCR` with a PostgreSQL `SEQUENCE` (`CREATE SEQUENCE fence_seq`) or lease table so fencing tokens survive a Redis restart.
2. **Multi-write lease:** Modify `writeWithFencing` and the SQL `WHERE` clause so a worker holding `fencing_token = 34` can perform multiple idempotent checkpoint writes during the *same* lease without rejecting itself, while still rejecting `token = 33`.

## 18. Summary

- **Locks expire; pauses happen:** Never trust a distributed lock's TTL alone to protect storage correctness.
- **Monotonic epoch:** Issue a strictly increasing `fencing_token` on every lock acquisition.
- **Storage enforces the fence:** Reject any write where `stored_fencing_token >= incoming_fencing_token`.

## 19. Further Reading

- [Martin Kleppmann: How to do distributed locking (Fencing Tokens)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [Designing Data-Intensive Applications, Ch. 8 & 9](https://dataintensive.net/)

---

**Navigation:** [Previous: Distributed Lock with Token and TTL](./02-distributed-lock-with-token-and-ttl.md) | [Section Index](./README.md) | [Next: Lock-Free Alternatives](./04-lock-free-alternatives.md)
