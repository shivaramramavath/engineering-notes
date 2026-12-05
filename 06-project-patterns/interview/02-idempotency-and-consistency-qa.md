# Idempotency & Consistency Q&A

> **Intent:** Prevent duplicate side effects on retries with IETF `Idempotency-Key` semantics (`409`/`422`) and protect distributed critical sections against GC-pause stale writes using monotonic fencing tokens.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Area** | Backend |
| **Prerequisites** | [Data Access & Race Conditions Q&A](./01-data-access-and-race-conditions-qa.md), [Anti-Patterns: Retries Without Idempotency](../anti-patterns-and-decisions/07-retries-without-idempotency.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite) + Redis |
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

Distributed systems fail in two classic consistency traps:
1. **Retry Storms & Payload Reuse:** A mobile client times out on `POST /v1/charges` and retries with the same `Idempotency-Key`. Without server-side state tracking, the user is charged twice. Worse, if the client accidentally reuses an `Idempotency-Key` with a *different* amount, silently returning the old receipt hides a bug.
2. **Zombie Workers After Lease Expiry:** Two background workers coordinate via Redis `SET lock:ledger workerA NX PX 30000`. Worker A pauses for 35 seconds (JVM/Node GC pause or network stall), the Redis lock expires, Worker B acquires the lock and writes to the database, and then Worker A wakes up and overwrites Worker B's state.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive 1: Check Redis cache without in-flight state or payload hash
async function chargeNaive(req, res) {
  const cached = await redis.get(`idem:${req.headers["idempotency-key"]}`);
  if (cached) return res.status(200).json(JSON.parse(cached));
  const result = await processPayment(req.body); // Race if 2 requests arrive together!
  await redis.set(`idem:${req.headers["idempotency-key"]}`, JSON.stringify(result), "EX", 86400);
  return res.status(201).json(result);
}

// Naive 2: Redis SET NX PX without fencing token
async function writeWithUnsafeLock(resourceId, data) {
  const ok = await redis.set(`lock:${resourceId}`, "worker-1", "NX", "PX", 5000);
  if (!ok) throw new Error("LOCKED");
  await sleep(6000); // Simulates GC pause > 5000 ms!
  // Lock already expired and Worker 2 may have written newer data!
  await db.query("UPDATE ledger SET balance = $1 WHERE id = $2", [data.balance, resourceId]);
}
```

**Why it fails:**
- **No `IN_PROGRESS` lock:** Concurrent retries both miss `redis.get` and both charge the card.
- **No payload digest check:** Reusing a key with a different body silently replays the wrong response instead of rejecting with `422 Unprocessable Content`.
- **Unsafe `SET NX PX`:** Lease-based locks only provide *mutual exclusion while time hasn't elapsed*, not *fencing* against delayed writes from a paused process.

## 3. Forces and Constraints

- **IETF `Idempotency-Key` Draft Semantics:**
  - Same key + still running → **`409 Conflict`** (tells client to back off and retry).
  - Same key + different request payload hash → **`422 Unprocessable Content`**.
  - Same key + completed + matching payload hash → **Replay stored status & body**.
- **Strict Storage Correctness:** Storage itself must reject writes carrying a stale fencing token (`fencing_token < current_fencing_token`), because the lock service cannot reach into a paused worker's memory to stop its in-flight SQL packet.

## 4. The Pattern

1. **Idempotency State Machine (`IN_PROGRESS` → `COMPLETED`):** Atomically claim `(scope_id, key)` via `INSERT ... ON CONFLICT DO NOTHING`. Store `request_hash = SHA256(method + path + canonicalBody)`. Return `409` if `status = 'IN_PROGRESS'`, `422` if `request_hash` differs, or replay `response_status` + `response_body` if `COMPLETED`.
2. **Fencing Tokens on Distributed Locks:** Pair lock acquisition with a monotonically increasing counter (e.g., Redis `INCR` or ZooKeeper/etcd `zxid`). Pass the token to the storage layer, which enforces `WHERE last_fencing_token < $token`.

```mermaid
flowchart TD
    Req["POST + Idempotency-Key"] --> Hash["Compute SHA-256(payload)"]
    Hash --> Claim["1-Hit INSERT ... ON CONFLICT DO NOTHING"]
    Claim -->|"Inserted (New)"| Exec["Execute Handler + Store Response"]
    Claim -->|"Exists: IN_PROGRESS"| R409["Return 409 Conflict"]
    Claim -->|"Exists: Hash Mismatch"| R422["Return 422 Unprocessable Content"]
    Claim -->|"Exists: COMPLETED + Match"| Replay["Replay Stored Status & Body"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION handleIdempotentRequest(idemStore, scopeId, key, method, path, body, handler)
    digest = sha256(method + ":" + path + ":" + canonicalJson(body))
    record = idemStore.claimOrFetch(scopeId, key, digest)

    IF record.inserted == FALSE THEN
        IF record.request_hash != digest THEN RETURN { status: 422, body: { error: "IDEMPOTENCY_PAYLOAD_MISMATCH" } }
        IF record.status == "IN_PROGRESS" THEN RETURN { status: 409, body: { error: "REQUEST_IN_PROGRESS" } }
        RETURN { status: record.response_status, body: record.response_body }
    END IF

    TRY
        res = handler(body)
        idemStore.markCompleted(scopeId, key, res.status, res.body)
        RETURN res
    CATCH err
        idemStore.releaseInProgress(scopeId, key) // allow safe retry on transient 5xx
        THROW err
    END TRY
END FUNCTION
```

### Clean JavaScript Implementation

```js
import { createHash } from "node:crypto";

export function hashRequest(method, path, body) {
  const canonical = JSON.stringify(body ?? {});
  return createHash("sha256")
    .update(`${method.toUpperCase()}:${path}:${canonical}`)
    .digest("hex");
}

// 1. Idempotency-Key Coordinator (Ports & Adapters)
export async function executeIdempotent({
  store,
  scopeId,
  idempotencyKey,
  method,
  path,
  body,
  handler,
}) {
  if (!idempotencyKey) {
    throw new Error("MISSING_IDEMPOTENCY_KEY");
  }

  const requestHash = hashRequest(method, path, body);
  const claim = await store.claimOrFetch({ scopeId, idempotencyKey, requestHash });

  if (!claim.inserted) {
    if (claim.record.request_hash !== requestHash) {
      return { status: 422, body: { error: "IDEMPOTENCY_PAYLOAD_MISMATCH" } };
    }
    if (claim.record.status === "IN_PROGRESS") {
      return { status: 409, body: { error: "IDEMPOTENCY_CONFLICT_IN_PROGRESS" } };
    }
    return {
      status: claim.record.response_status,
      body: claim.record.response_body,
      replayed: true,
    };
  }

  try {
    const result = await handler(body);
    await store.complete({
      scopeId,
      idempotencyKey,
      responseStatus: result.status,
      responseBody: result.body,
    });
    return { ...result, replayed: false };
  } catch (err) {
    // Delete IN_PROGRESS row on unexpected crash so client can retry
    await store.abort({ scopeId, idempotencyKey });
    throw err;
  }
}

// 2. Fenced Storage Write (rejects zombie workers after lock lease expiry)
export async function writeWithFencingToken(db, resourceId, newBalance, fencingToken) {
  const sql = `
    UPDATE fenced_accounts
    SET balance = $1, last_fencing_token = $2
    WHERE id = $3 AND last_fencing_token < $2
    RETURNING id, balance, last_fencing_token;
  `;
  const { rows } = await db.query(sql, [newBalance, fencingToken, resourceId]);
  if (rows.length === 0) {
    throw new Error("STALE_FENCING_TOKEN");
  }
  return rows[0];
}
```

### Step-by-Step Explanation
1. **`hashRequest`:** Produces a deterministic SHA-256 digest of method, path, and body so key reuse with altered parameters is caught immediately.
2. **`claimOrFetch`:** Uses a 1-hit CTE (`INSERT ... ON CONFLICT (scope_id, idempotency_key) DO NOTHING RETURNING *` unioned with `SELECT`) to atomically determine if this request is the leader or a duplicate.
3. **422 vs 409 vs Replay:** Checked in strict priority order: payload mismatch (`422`) first, then still running (`409`), otherwise replay the saved response.
4. **`abort` on unhandled error:** If the handler crashes with a transient `5xx` before completing, deleting the `IN_PROGRESS` record unblocks future retries with the same key.
5. **`writeWithFencingToken`:** Even if Worker A wakes up after its Redis `SET NX PX` lease expired, its `fencingToken` (e.g., `41`) is strictly less than Worker B's `42`, so the SQL `WHERE last_fencing_token < $2` rejects Worker A's stale write.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant W1 as Worker A (Token 41)
    participant W2 as Worker B (Token 42)
    participant Lock as Lock Service (Redis)
    participant DB as Storage (SQL)

    W1->>Lock: Acquire lock -> OK (token=41, TTL=5s)
    Note over W1: GC pause for 7 seconds!<br/>Lock expires at t=5s.
    W2->>Lock: Acquire lock -> OK (token=42, TTL=5s)
    W2->>DB: UPDATE ... WHERE last_fencing_token < 42
    DB-->>W2: 1 row updated (last_fencing_token=42)
    Note over W1: Wakes up at t=7s!
    W1->>DB: UPDATE ... WHERE last_fencing_token < 41
    DB-->>W1: 0 rows updated -> STALE_FENCING_TOKEN!
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE idempotency_keys (
    scope_id         TEXT NOT NULL,
    idempotency_key  TEXT NOT NULL,
    request_hash     TEXT NOT NULL,
    status           TEXT NOT NULL CHECK (status IN ('IN_PROGRESS', 'COMPLETED')),
    response_status  INTEGER NULL,
    response_body    JSONB NULL,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at       TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (scope_id, idempotency_key)
);

CREATE INDEX idx_idem_expires_at ON idempotency_keys (expires_at);

CREATE TABLE fenced_accounts (
    id                 TEXT PRIMARY KEY,
    balance            BIGINT NOT NULL CHECK (balance >= 0),
    last_fencing_token BIGINT NOT NULL DEFAULT 0
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (`SET NX PX` without fencing token):**

| Step | Worker A | Worker B | Storage (`balance`, `token`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Acquires Redis lock (`PX 5000`) | — | `(100, —)` | A starts work |
| 2 | Pauses for 7s (lock expires at 5s) | Acquires Redis lock | `(100, —)` | Both think they own lock |
| 3 | Still paused | Writes `balance = 200` | `(200, —)` | B's write succeeds |
| 4 | Wakes up, writes `balance = 150` | — | `(150, —)` | **A silently clobbers B!** |

**Fixed (Monotonic Fencing Token + Storage Guard):**

| Step | Worker A (Token 41) | Worker B (Token 42) | Storage (`balance`, `last_token`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Acquires lock + token `41` | — | `(100, 40)` | A starts work |
| 2 | Pauses 7s (lock expires) | Acquires lock + token `42` | `(100, 40)` | Monotonic counter advances |
| 3 | Still paused | `UPDATE ... WHERE last_token < 42` | `(200, 42)` | B commits cleanly |
| 4 | Wakes up, `UPDATE ... WHERE last_token < 41` | — | `(200, 42)` | **0 rows updated; A rejected!** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2 Redis calls (`GET`, `SET`) with a wide race window.
- **Fixed round trips:** 1 SQL CTE to claim `idempotency_keys` + 1 SQL `UPDATE` to persist `COMPLETED` (or 1 transactional commit combining domain write + `idempotency_keys` update).
- **Locking / Isolation:** Primary key `(scope_id, idempotency_key)` serializes concurrent claims under `READ COMMITTED`; `last_fencing_token < $token` relies on row-level write locks in storage.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Worker crashes mid-request (`IN_PROGRESS` stuck)** | Retries keep getting `409 Conflict` | Set `expires_at` / stale `IN_PROGRESS` reaper (e.g., >60s) or `abort()` in `catch` |
| **Redis counter reset on failover** | Fencing token could jump backwards | Use persistent Raft/ZooKeeper (`etcd` `mod_revision`) or SQL `SEQUENCE` for strict monotonicity |
| **Non-deterministic JSON key order** | `{a:1,b:2}` vs `{b:2,a:1}` hashes differently | Canonicalize keys recursively before SHA-256 hashing |
| **Unbounded `idempotency_keys` table** | Table grows forever | Partition by day or run a scheduled `DELETE WHERE expires_at < NOW()` (24h–7d TTL) |

## 11. Security & Privacy Notes

- **Scope keys by authenticated tenant (`scope_id = userId` or `orgId`):** Never key only by `Idempotency-Key` globally, or User B could probe/replay User A's response by guessing a UUID.
- **Scrub sensitive fields before storing `response_body`:** Do not persist raw session tokens or secrets in `idempotency_keys` if they shouldn't sit at rest for 24 hours.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `PRIMARY KEY (scope_id, idempotency_key)` + CTE `ON CONFLICT DO NOTHING` | Combine domain write + `COMPLETED` update in 1 TX when possible |
| **MySQL** | `INSERT IGNORE` + `SELECT` or `UNIQUE` key catch `ER_DUP_ENTRY` | Use `JSON` column and `ROW_COUNT()` checks |
| **SQLite** | `INSERT ... ON CONFLICT DO NOTHING RETURNING *` | Great for single-node edge; single-writer lock |
| **Redis** | Lua script checking `HGETALL idem:{scope}:{key}` + `SET NX PX` | Volatile unless `AOF everysec` + `wait`; cannot share atomic TX with SQL |
| **MongoDB** | Unique compound index + `findOneAndUpdate` | Multi-doc ACID requires replica set transactions |
| **DynamoDB** | `PutItem` with `ConditionExpression: "attribute_not_exists(pk)"` | Native 1-hit conditional write + TTL attribute for auto-expiry |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Concurrent same key + same body | 2 simultaneous `POST` calls with `key-1` | 1 executes handler (`201`), 1 receives `409 Conflict` |
| Retry after completion | `POST` with `key-1` after first finished | Returns `201` with `replayed: true`, handler called once |
| Key reuse with different body | `POST` `{amount: 50}` then `{amount: 99}` with `key-1` | Second returns `422 Unprocessable Content` |
| Stale fencing token | Write with token `42`, then attempt write with token `41` | Token `41` throws `STALE_FENCING_TOKEN` |

## 14. When NOT to Use It

- **Naturally idempotent operations (`PUT /users/123` setting full state, `DELETE /items/5`):** These don't need an `idempotency_keys` table if they are already state-convergent.
- **Read-only `GET`/`HEAD` requests:** Never require `Idempotency-Key` on safe, read-only endpoints.

## 15. Related Patterns

- [Data Access & Race Conditions Q&A](./01-data-access-and-race-conditions-qa.md)
- [Retries Without Idempotency Anti-Pattern](../anti-patterns-and-decisions/07-retries-without-idempotency.md)
- [Locks Held Across Network Calls Anti-Pattern](../anti-patterns-and-decisions/08-locks-held-across-network-calls.md)
- [Create Order with Idempotency Flow](../end-to-end-flows/06-create-order-with-idempotency.md)

## 16. Interview Questions

<details>
<summary>1. What HTTP status codes does the `Idempotency-Key` draft use for in-flight conflicts and payload mismatches?</summary>
`409 Conflict` when a request with the same key is still in flight; `422 Unprocessable Content` when the same key is reused with a different request payload.
</details>

<details>
<summary>2. Why is a Redis `SET NX PX` lock alone insufficient for strict storage correctness?</summary>
If a worker pauses (GC or network stall) longer than `PX`, another worker acquires the lock; when the first wakes up, it can overwrite storage unless storage checks a monotonic **fencing token** (`WHERE last_fencing_token < $token`).
</details>

<details>
<summary>3. Should you store `idempotency_keys` in Redis or PostgreSQL for a payment API?</summary>
PostgreSQL (the same DB as the payment/order ledger) is preferred because you can update the `orders`/`ledger` table and mark the `idempotency_keys` row `COMPLETED` in a single ACID transaction, eliminating dual-write drift.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Write a Redis Lua script that issues a lock with a monotonic fencing token</summary>

```pseudo
// KEYS[1] = lock key (e.g. "lock:account:42")
// KEYS[2] = monotonic counter key (e.g. "fence:account:42")
// ARGV[1] = workerId, ARGV[2] = ttlMs
IF redis.call("EXISTS", KEYS[1]) == 0 THEN
    token = redis.call("INCR", KEYS[2])
    redis.call("SET", KEYS[1], ARGV[1] .. ":" .. token, "PX", ARGV[2])
    RETURN token
END IF
RETURN 0 // lock held by another worker
```
</details>

## 18. Summary

- **`Idempotency-Key` semantics:** `409 Conflict` for in-flight duplicates, `422 Unprocessable Content` for payload mismatches, and exact response replay for completed keys.
- **Scope keys by tenant/user** and canonicalize request bodies before SHA-256 hashing.
- **Distributed locks need fencing tokens:** A lease (`SET NX PX`) alone cannot stop a paused zombie worker; storage must enforce `last_fencing_token < $token`.

## 19. Further Reading

- [IETF Draft: The `Idempotency-Key` HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [Martin Kleppmann: How to do distributed locking (Fencing Tokens)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [Stripe Engineering: Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency)

---

**Navigation:** [Previous: Data Access & Race Conditions Q&A](./01-data-access-and-race-conditions-qa.md) | [Section Index](./README.md) | [Next: Frontend Patterns Q&A](./03-frontend-patterns-qa.md)
