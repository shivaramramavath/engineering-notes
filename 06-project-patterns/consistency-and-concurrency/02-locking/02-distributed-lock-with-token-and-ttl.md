# Distributed Lock with Token and TTL

> **Intent:** Coordinate mutually exclusive access across independent worker processes using a Redis `SET ... NX PX` lease with a unique owner token and atomic Lua check-and-delete release.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Row and Advisory Locks](./01-row-and-advisory-locks.md), [Ordering and Clock Pitfalls](../00-foundations/03-ordering-and-clock-pitfalls.md) |
| **Datastores** | Redis, PostgreSQL, DynamoDB, MongoDB |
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

A fleet of 20 stateless Node.js workers runs scheduled billing syncs against a third-party ERP API that forbids concurrent writes for the same customer (`customer:42`). Because the work spans an external HTTP call rather than a single database transaction, a local SQL row lock cannot be held. You need a lightweight, cross-process mutex that:
1. Prevents two workers from syncing `customer:42` simultaneously.
2. Automatically expires if a worker crashes (`SIGKILL` / OOM) mid-sync so the customer is not locked forever.
3. Never lets a slow worker accidentally delete a *different* worker's active lock.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: separate SETNX + EXPIRE, and unconditional DEL on release
async function withNaiveLock(redis, key, fn) {
  const acquired = await redis.setnx(key, '1');
  if (!acquired) throw new Error('Locked');
  await redis.expire(key, 5); // Crash here = permanent deadlock!
  try {
    return await fn();
  } finally {
    await redis.del(key); // BUG: deletes another worker's lock if TTL expired!
  }
}
```

**Why it fails:**
1. **Non-atomic `SETNX` + `EXPIRE`:** If the process crashes between `SETNX` and `EXPIRE`, the key has no TTL and locks `customer:42` forever.
2. **Unconditional `DEL`:** If Worker A acquires the lock with a 5-second TTL, pauses for 6 seconds (GC pause or slow ERP call), Worker B acquires the lock at `t = 5s`. When Worker A wakes up and runs `DEL`, it deletes **Worker B's** lock, allowing Worker C to enter concurrently!

## 3. Forces and Constraints

- **Crash safety:** Every distributed lock must have a bounded TTL (`PX` milliseconds) so crashed holders never cause permanent deadlocks.
- **Ownership verification:** Release (and TTL renewal) must atomically verify `GET(key) == myToken` before mutating or deleting the key.
- **Efficiency vs correctness:** A single-node Redis lock is an *advisory lease* for efficiency (avoiding duplicate work), not an absolute safety guarantee if storage itself does not validate [Fencing Tokens](./03-fencing-tokens.md).

## 4. The Pattern

```redis
-- Acquire with random owner token + millisecond TTL
SET lock:resource:42 <random_owner_token> NX PX 5000

-- Release ONLY if still owned (atomic Lua/script check)
-- IF GET(KEYS[1]) == ARGV[1] THEN DEL(KEYS[1]) ELSE RETURN 0
```

- **Rule:** Never `DEL` a lock unconditionally—if your TTL expired during a GC pause, you would delete *another* worker's lock!

```mermaid
flowchart LR
    W["Worker"] -->|"1. SET lock:42 token NX PX 5000"| R["Redis"]
    R -->|"OK"| Work["Run critical section"]
    Work -->|"2. Lua: if GET == token then DEL"| R
    R -->|"NIL (already locked)"| Skip["Fail fast or backoff"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION acquireLock(redis, lockKey, ttlMs)
    token = randomUUID()
    ok = redis.set(lockKey, token, NX=true, PX=ttlMs)
    IF ok THEN RETURN token ELSE RETURN NULL
END FUNCTION

FUNCTION releaseLock(redis, lockKey, token)
    lua = "
        IF redis.call('GET', KEYS[1]) == ARGV[1] THEN
            RETURN redis.call('DEL', KEYS[1])
        ELSE
            RETURN 0
        END
    "
    RETURN redis.eval(lua, keys=[lockKey], args=[token]) == 1
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)
import { randomUUID } from 'node:crypto';

const RELEASE_LUA = `
if redis.call("GET", KEYS[1]) == ARGV[1] then
  return redis.call("DEL", KEYS[1])
else
  return 0
end
`;

const EXTEND_LUA = `
if redis.call("GET", KEYS[1]) == ARGV[1] then
  return redis.call("PEXPIRE", KEYS[1], ARGV[2])
else
  return 0
end
`;

export class LockNotAcquiredError extends Error {
  constructor(key) {
    super(`Could not acquire distributed lock for ${key}`);
    this.name = 'LockNotAcquiredError';
  }
}

export class DistributedLock {
  constructor(redisClient) {
    this.redis = redisClient;
  }

  async acquire(resourceKey, ttlMs = 5000) {
    if (!Number.isInteger(ttlMs) || ttlMs <= 0) {
      throw new Error('ttlMs must be a positive integer');
    }
    const token = randomUUID();
    const key = `lock:${resourceKey}`;
    const result = await this.redis.set(key, token, 'NX', 'PX', ttlMs);
    if (result !== 'OK') {
      return null;
    }
    return { key, token, ttlMs };
  }

  async release(lease) {
    const deleted = await this.redis.eval(RELEASE_LUA, 1, lease.key, lease.token);
    return deleted === 1;
  }

  async extend(lease, extraTtlMs = lease.ttlMs) {
    const extended = await this.redis.eval(
      EXTEND_LUA,
      1,
      lease.key,
      lease.token,
      String(extraTtlMs)
    );
    return extended === 1;
  }

  async withLock(resourceKey, ttlMs, fn) {
    const lease = await this.acquire(resourceKey, ttlMs);
    if (!lease) throw new LockNotAcquiredError(resourceKey);

    try {
      return await fn(lease);
    } finally {
      await this.release(lease);
    }
  }
}
```

### Step-by-Step Explanation
1. **`acquire`** generates a cryptographically random `token` (`randomUUID()`) and executes `SET lock:<resource> <token> NX PX <ttlMs>` in a single atomic Redis command.
2. **`release`** runs a Lua script (`RELEASE_LUA`) on the Redis server, which executes atomically: it checks `GET KEYS[1] == ARGV[1]` and only calls `DEL` if the caller still owns the lock.
3. **`extend`** provides an atomic heartbeat (`PEXPIRE`) for long-running jobs, also gated by token equality so an expired worker cannot extend a successor's lease.
4. **`withLock`** guarantees `release` is called in `finally`, returning `false` harmlessly if the TTL had already expired before completion.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant W1 as Worker 1
    participant R as Redis
    participant W2 as Worker 2

    W1->>R: SET lock:resource:42 tok1 NX PX 5000
    R-->>W1: OK
    Note over W1: W1 hits 6s GC pause (TTL expires at 5s!)
    W2->>R: SET lock:resource:42 tok2 NX PX 5000
    R-->>W2: OK (W2 now owns lock)
    W1->>R: EVAL "if GET==tok1 then DEL" (tok1)
    R-->>W1: 0 (tok1 != tok2, W2's lock preserved!)
    W2->>R: EVAL "if GET==tok2 then DEL" (tok2)
    R-->>W2: 1 (Released cleanly)
```

## 7. Data Model & Constraints Required

```redis
# Key naming convention:
# lock:<entity_type>:<entity_id> -> "<uuid_v4_owner_token>"
# Example:
SET lock:customer:42 "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d" NX PX 5000
```

- **Value:** Cryptographically random UUID or 128-bit hex token (never a static string like `"1"` or a bare hostname, which can collide across restarts).
- **TTL (`PX`):** Millisecond precision, sized to `2x–3x` the p99 critical section duration (or paired with a renewal heartbeat).

## 8. Trace Tables (Naive vs Fixed)

**Naive (`DEL` without token check):**
| Step | Worker 1 | Worker 2 | Redis `lock:42` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SETNX` + `EXPIRE 5s` | — | `"1"` (TTL 5s) | W1 holds lock |
| 2 | Pauses 6s (TTL expires) | `SETNX` + `EXPIRE 5s` | `"1"` (TTL 5s) | W2 holds lock |
| 3 | Wakes up, calls `DEL` | — | *(deleted)* | **W2's lock is destroyed!** |
| 4 | — | Still running | *(empty)* | Worker 3 enters concurrently |

**Fixed (Token + Atomic Lua Check-and-Delete):**
| Step | Worker 1 (`tok1`) | Worker 2 (`tok2`) | Redis `lock:42` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SET ... tok1 NX PX 5000` | — | `"tok1"` (TTL 5s) | W1 holds lock |
| 2 | Pauses 6s (TTL expires) | `SET ... tok2 NX PX 5000` | `"tok2"` (TTL 5s) | W2 holds lock |
| 3 | Runs Lua `GET == tok1 -> DEL` | — | `"tok2"` | Returns `0`; W2's lock untouched |
| 4 | — | Runs Lua `GET == tok2 -> DEL` | *(empty)* | Returns `1`; clean release |

## 9. Round Trips, Locks & Consistency Level

- **Round trips:** 1 to acquire (`SET ... NX PX`), 1 to release (`EVAL` Lua script).
- **Locking / Isolation:** Single-key atomic lease in Redis's single-threaded command loop.
- **Observed verification:** Redis guarantees that a Lua script executes atomically without interleaving any other command between `GET` and `DEL`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Redis primary failover** | Primary acks `SET` then crashes before replicating to replica; replica promotes without the lock | Acceptable for efficiency locks; for strict correctness use [Fencing Tokens](./03-fencing-tokens.md) or consensus-backed locks (etcd/ZooKeeper) |
| **GC pause / clock jump** | Worker wakes up after TTL expired and writes to downstream DB | Redis lock alone cannot stop stale writes; enforce [Fencing Tokens](./03-fencing-tokens.md) on the target store |
| **Critical section > TTL** | Lock expires while worker is still healthy | Renew with `extend()` every `TTL / 3`, or size TTL conservatively |
| **Lua script not cached** | `EVAL` sends script body every time | Use `EVALSHA` (or `defineCommand` in `ioredis`) |

## 11. Security & Privacy Notes

- **Predictable tokens:** Using `pid` or `"worker-1"` as the lock value allows a restarted worker or another process to accidentally match and release the wrong lock. Always use `crypto.randomUUID()`.
- **Key injection:** Sanitize or validate `resourceKey` segments so user input cannot craft `lock:*` keys colliding with internal system locks.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **Redis** | `SET key token NX PX 5000` + Lua `GET == token -> DEL` | Asynchronous replication can lose a lock on failover |
| **PostgreSQL** | Lease table `INSERT ... ON CONFLICT (key) DO UPDATE ... WHERE expires_at < NOW()` | Strong durability; no Redis dependency, slightly higher latency |
| **DynamoDB** | `PutItem` with `attribute_not_exists(pk) OR expires_at < :now` | Strongly consistent reads/writes; clock skew between app servers requires safety margin |
| **MongoDB** | `findOneAndUpdate` on TTL-indexed collection with `token` + `expiresAt` | Background TTL monitor runs every ~60s, so always check `expiresAt < now` in the query |
| **etcd / ZooKeeper** | Ephemeral leases / sequential nodes with Raft/Zab consensus | Linearizable; higher operational complexity |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Mutual exclusion | Two workers call `acquire('res:1', 5000)` concurrently | Exactly one gets a lease; the other gets `null` |
| Crash / TTL expiry | Acquire with `ttlMs = 100`, do not release, wait `150ms` | Next `acquire` succeeds |
| Stale owner release | W1 acquires (`tok1`), TTL expires, W2 acquires (`tok2`), W1 calls `release` | `release(tok1)` returns `false`; `tok2` remains intact |
| Extend lease | Acquire with `ttlMs = 200`, call `extend` at `100ms` | Lock remains held at `250ms` |

## 14. When NOT to Use It

- **Single-database operations:** If all state lives in one PostgreSQL database, use [Row and Advisory Locks](./01-row-and-advisory-locks.md) instead of introducing Redis.
- **Strict correctness without fencing:** If a stale lock holder waking up after a GC pause would corrupt financial or inventory data, a Redis TTL lock without [Fencing Tokens](./03-fencing-tokens.md) is **not** sufficient.

## 15. Related Patterns

- [Fencing Tokens](./03-fencing-tokens.md)
- [Row and Advisory Locks](./01-row-and-advisory-locks.md)
- [Ordering and Clock Pitfalls](../00-foundations/03-ordering-and-clock-pitfalls.md)
- [Idempotency Keys End-to-End](../01-idempotency/00-idempotency-keys-end-to-end.md)

## 16. Interview Questions

1. **Why is `GET` followed by `DEL` in application code still unsafe even if you check the token?**
<details>
<summary>Answer</summary>
Between your application's `GET` returning `tok1` and your `DEL` arriving at Redis, the TTL can expire and another worker can acquire the lock with `tok2`. Your `DEL` would then delete `tok2`. Putting `GET` and `DEL` inside a single Redis Lua script guarantees atomic execution with no interleaving.
</details>

2. **Does a Redis distributed lock with `token` and `TTL` guarantee mutual exclusion during a GC pause?**
<details>
<summary>Answer</summary>
No. The token prevents Worker 1 from deleting Worker 2's lock in Redis, but it does not stop Worker 1 from waking up after its pause and writing to a downstream database or API. To protect storage from stale lock holders, pair the lock with monotonically increasing fencing tokens validated by the storage layer.
</details>

3. **Why use `PX` (milliseconds) in the same `SET` command as `NX` instead of `SETNX` + `EXPIRE`?**
<details>
<summary>Answer</summary>
`SETNX` followed by `EXPIRE` is two round trips. If the client crashes or loses network connectivity after `SETNX`, the key has no expiration and remains locked indefinitely. `SET key token NX PX 5000` is a single atomic command.
</details>

## 17. Exercises

1. **Background renewal loop:** Write a `withAutoRenewingLock(lock, key, ttlMs, fn)` helper that starts a `setInterval` at `ttlMs / 3` calling `lock.extend(lease, ttlMs)` and clears the interval in `finally`.
2. **PostgreSQL lease table:** Write the single `INSERT ... ON CONFLICT DO UPDATE` SQL query that implements this exact token+TTL lease in PostgreSQL using `NOW()`.

## 18. Summary

- **Acquire atomically:** `SET lock:id <random_token> NX PX <ttl_ms>`.
- **Release atomically:** Use a Lua script that deletes the key **only if** `GET == token`.
- **Know the limit:** Token+TTL protects the lock key itself; add [Fencing Tokens](./03-fencing-tokens.md) when correctness requires protecting downstream storage from paused holders.

## 19. Further Reading

- [Redis Documentation: Distributed Locks with Redis](https://redis.io/docs/latest/develop/use/patterns/distributed-locks/)
- [Martin Kleppmann: How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)

---

**Navigation:** [Previous: Row and Advisory Locks](./01-row-and-advisory-locks.md) | [Section Index](./README.md) | [Next: Fencing Tokens](./03-fencing-tokens.md)
