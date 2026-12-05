# Idempotency Keys End-to-End

> **Intent:** Make non-idempotent `POST`/`PATCH` endpoints safe to retry across network drops and double-clicks using the `Idempotency-Key` header (`draft-ietf-httpapi-idempotency-key-header`).

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Client generates key, Backend enforces) |
| **Prerequisites** | [Atomicity vs Isolation vs Idempotency](../00-foundations/01-atomicity-vs-isolation-vs-idempotency.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), Redis |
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

HTTP `POST` and `PATCH` requests are not naturally idempotent. When a user clicks **Pay Now** on a checkout page:
- A double-click fires two concurrent `POST /charges` requests 30ms apart.
- Or the first `POST /charges` succeeds on the server, the `201 Created` response is lost in a cellular dead zone, and the client's retry loop sends `POST /charges` again 3 seconds later.

Without an end-to-end idempotency protocol, the customer is charged twice and receives two orders.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: checks a cache before running, writes to cache after running (no lock, no payload check)
export async function naiveIdempotentPost(cache, req, createCharge) {
  const key = req.headers['idempotency-key'];
  const cached = await cache.get(key);
  if (cached) return cached;

  const result = await createCharge(req.body);
  await cache.set(key, result);
  return result;
}
```

**Why it fails:**
1. **Concurrent race (Check-Then-Act):** If two identical requests arrive 10ms apart, both call `cache.get(key)`, both see `null`, and both execute `createCharge()`.
2. **Silent payload mismatch:** If a buggy client reuses `k1` with `{ amount: 9999 }` after `{ amount: 100 }`, the naive cache silently returns the `$1.00` response instead of rejecting with `422`.
3. **Stuck lock on crash / transient error:** If you naively set `IN_PROGRESS` in Redis and the server crashes during `createCharge()`, subsequent retries are blocked forever unless the state is rolled back or expired.

## 3. Forces and Constraints

- **Concurrent vs. sequential duplicates:** Must handle *both* simultaneous double-clicks (`409 Conflict` while `IN_PROGRESS`) and delayed network retries (replaying `201 Created` when `COMPLETED`).
- **Payload integrity:** Reusing an `Idempotency-Key` with a different request body must fail loudly (`422 Unprocessable Entity`), never silently return the old response.
- **Transient vs. permanent errors:** On a transient error (`503` DB timeout), release the `IN_PROGRESS` lock so retries can succeed; on a deterministic business result (`201` or `402`), store and replay it.
- **Multi-tenant isolation:** Keys must be scoped by `(tenant_id, idempotency_key)` so different users/tenants never collide.

## 4. The Pattern

Implement a 3-state machine (`ACQUIRED` / `IN_PROGRESS` / `COMPLETED`) backed by a `UNIQUE` constraint on `(tenant_id, idempotency_key)` and a SHA-256 `request_hash`:

1. **Acquire:** Atomically `INSERT` the key with status `IN_PROGRESS` and `request_hash`.
2. **Classify conflict:** If the key already exists:
   - `request_hash !== incomingHash` → return **`422 Unprocessable Entity`**.
   - `status === 'IN_PROGRESS'` → return **`409 Conflict`** (with `Retry-After`).
   - `status === 'COMPLETED'` → replay stored **`(response_code, response_body)`**.
3. **Execute & Complete (or Release):** Run the business logic, persist `(COMPLETED, response_code, response_body)` atomically, or release the key on transient failure.

```mermaid
stateDiagram-v2
    [*] --> IN_PROGRESS: "tryAcquire() inserts key + reqHash"
    IN_PROGRESS --> IN_PROGRESS: "Concurrent retry -> 409 Conflict"
    IN_PROGRESS --> MISMATCH_422: "Different reqHash -> 422 Unprocessable"
    IN_PROGRESS --> COMPLETED: "complete(statusCode, body)"
    IN_PROGRESS --> [*]: "releaseOnTransientError()"
    COMPLETED --> COMPLETED: "Retry with same reqHash -> Replay stored response"
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE IdempotencyStore
    FUNCTION tryAcquire(tenantId, key, reqHash, expiresAt) -> "ACQUIRED" | "IN_PROGRESS" | "MISMATCH" | CompletedRecord
    FUNCTION complete(tenantId, key, statusCode, body)
    FUNCTION releaseOnTransientError(tenantId, key)
END INTERFACE

FUNCTION handleIdempotentPost(store, hasher, clock, tenantId, idempotencyKey, payload, work)
    IF idempotencyKey IS EMPTY THEN RETURN status(400, "Idempotency-Key header required")

    reqHash = CALL hasher.sha256(CANONICAL_JSON(payload))
    state = CALL store.tryAcquire(tenantId, idempotencyKey, reqHash, CALL clock.now() + HOURS(24))

    IF state == "IN_PROGRESS" -> RETURN status(409, "Request still in flight")
    IF state == "MISMATCH"    -> RETURN status(422, "Idempotency-Key reused with different payload")
    IF state IS CompletedRecord -> RETURN status(state.statusCode, state.body)

    TRY
        result = CALL work(payload)
        CALL store.complete(tenantId, idempotencyKey, result.statusCode, result.body)
        RETURN result
    CATCH transientErr
        CALL store.releaseOnTransientError(tenantId, idempotencyKey)
        THROW transientErr
    END TRY
END FUNCTION
```

### Clean JavaScript Implementation

```js
import { createHash } from 'node:crypto';

export function canonicalSha256(payload) {
  const sortDeep = (val) => {
    if (Array.isArray(val)) return val.map(sortDeep);
    if (val && typeof val === 'object') {
      return Object.keys(val)
        .sort()
        .reduce((acc, k) => {
          acc[k] = sortDeep(val[k]);
          return acc;
        }, {});
    }
    return val;
  };
  return createHash('sha256').update(JSON.stringify(sortDeep(payload))).digest('hex');
}

export class PostgresIdempotencyStore {
  constructor(pool) {
    this.pool = pool;
  }

  async tryAcquire(tenantId, key, reqHash, expiresAt) {
    const insertSql = `
      INSERT INTO idempotency_keys (tenant_id, idempotency_key, request_hash, status, expires_at)
      VALUES ($1, $2, $3, 'IN_PROGRESS', $4)
      ON CONFLICT (tenant_id, idempotency_key) DO NOTHING
      RETURNING id
    `;
    const inserted = await this.pool.query(insertSql, [tenantId, key, reqHash, expiresAt]);
    if (inserted.rowCount === 1) return { kind: 'ACQUIRED' };

    const selectSql = `
      SELECT request_hash, status, response_code, response_body
      FROM idempotency_keys
      WHERE tenant_id = $1 AND idempotency_key = $2
    `;
    const { rows } = await this.pool.query(selectSql, [tenantId, key]);
    if (rows.length === 0) {
      // Edge case: expired/released between INSERT and SELECT; caller can retry
      return { kind: 'IN_PROGRESS' };
    }

    const row = rows[0];
    if (row.request_hash !== reqHash) return { kind: 'MISMATCH' };
    if (row.status === 'IN_PROGRESS') return { kind: 'IN_PROGRESS' };
    return { kind: 'COMPLETED', statusCode: row.response_code, body: row.response_body };
  }

  async complete(tenantId, key, statusCode, body) {
    await this.pool.query(
      `UPDATE idempotency_keys
       SET status = 'COMPLETED', response_code = $3, response_body = $4
       WHERE tenant_id = $1 AND idempotency_key = $2`,
      [tenantId, key, statusCode, JSON.stringify(body)]
    );
  }

  async releaseOnTransientError(tenantId, key) {
    await this.pool.query(
      `DELETE FROM idempotency_keys
       WHERE tenant_id = $1 AND idempotency_key = $2 AND status = 'IN_PROGRESS'`,
      [tenantId, key]
    );
  }
}

export async function handleIdempotentPost(store, { tenantId, idempotencyKey, payload, ttlMs = 86_400_000 }, work) {
  if (!idempotencyKey) {
    return { statusCode: 400, body: { error: 'Idempotency-Key header is required' } };
  }

  const reqHash = canonicalSha256(payload);
  const expiresAt = new Date(Date.now() + ttlMs);
  const state = await store.tryAcquire(tenantId, idempotencyKey, reqHash, expiresAt);

  if (state.kind === 'IN_PROGRESS') {
    return { statusCode: 409, body: { error: 'Request still in flight' } };
  }
  if (state.kind === 'MISMATCH') {
    return { statusCode: 422, body: { error: 'Idempotency-Key reused with different payload' } };
  }
  if (state.kind === 'COMPLETED') {
    return { statusCode: state.statusCode, body: state.body };
  }

  try {
    const result = await work(payload);
    await store.complete(tenantId, idempotencyKey, result.statusCode, result.body);
    return result;
  } catch (err) {
    await store.releaseOnTransientError(tenantId, idempotencyKey);
    throw err;
  }
}
```

### Step-by-Step Explanation

1. **Canonical hashing (`canonicalSha256`):** Recursively sorts object keys before `JSON.stringify` so `{ a: 1, b: 2 }` and `{ b: 2, a: 1 }` produce the exact same SHA-256 digest.
2. **Atomic lock acquisition (`tryAcquire`):** Uses `INSERT ... ON CONFLICT DO NOTHING RETURNING id`. Only one concurrent caller receives `rowCount === 1` (`ACQUIRED`).
3. **Conflict classification:** Losers read the existing row to distinguish `IN_PROGRESS` (`409`), `MISMATCH` (`422`), or `COMPLETED` (replay stored response).
4. **Transient error cleanup:** If `work(payload)` throws an unhandled/transient error (e.g., network timeout), `releaseOnTransientError` deletes the `IN_PROGRESS` row so the client's retry can try again. (Note: for pure local DB mutations, wrapping `work` and `complete` in one SQL transaction is even stronger—see [Storing and Replaying Responses](./03-storing-and-replaying-responses.md).)

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Server
    participant S as IdempotencyStore
    participant W as Business Work

    C->>API: POST /charges (Key: k1)
    API->>S: tryAcquire(k1, reqHash)
    S-->>API: ACQUIRED (k1 = IN_PROGRESS)

    par Concurrent Retry
        C->>API: POST /charges (Key: k1)
        API->>S: tryAcquire(k1, reqHash)
        S-->>API: IN_PROGRESS
        API-->>C: 409 Conflict (Request still in flight)
    and Original Execution
        API->>W: chargeCustomer(payload)
        W-->>API: 201 { chargeId: "ch_99" }
        API->>S: complete(k1, 201, body)
        API-->>C: 201 { chargeId: "ch_99" }
    end

    Note over C: Later network retry with k1
    C->>API: POST /charges (Key: k1)
    API->>S: tryAcquire(k1, reqHash)
    S-->>API: COMPLETED (201, { chargeId: "ch_99" })
    API-->>C: 201 { chargeId: "ch_99" } (Replayed)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE idempotency_keys (
    id              BIGINT GENERATED ALWAYS AS IDENTITY,
    tenant_id       TEXT NOT NULL,
    idempotency_key TEXT NOT NULL,
    request_hash    TEXT NOT NULL,
    status          TEXT NOT NULL CHECK (status IN ('IN_PROGRESS', 'COMPLETED')),
    response_code   INT NULL,
    response_body   JSONB NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, idempotency_key)
);

CREATE INDEX idx_idempotency_expires_at ON idempotency_keys (expires_at);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Read-then-Write Cache):**
| Step | Request A (`k1`) | Request B (`k1` concurrent) | Cache State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `cache.get(k1)` → `null` | — | Empty | A runs `createCharge()` |
| 2 | — | `cache.get(k1)` → `null` | Empty | B runs `createCharge()` |
| 3 | `cache.set(k1, ch_1)` | `cache.set(k1, ch_2)` | `ch_2` | **Double charge!** |

**Fixed (`tryAcquire` + `complete`):**
| Step | Request A (`k1`) | Request B (`k1` retry) | Store State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT k1 ('IN_PROGRESS')` | — | `k1: IN_PROGRESS` | A proceeds |
| 2 | — | `INSERT k1` conflicts | `k1: IN_PROGRESS` | B gets **`409 Conflict`** |
| 3 | Commits order + `k1 = COMPLETED (201)` | — | `k1: COMPLETED` | A gets `201` |
| 4 | — | Retries `k1` | `k1: COMPLETED` | B replays **`201`** (no duplicate order!) |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2 (`GET` + `SET`) — unsafe.
- **Fixed round trips:** 2 (`tryAcquire` + `complete`) when `work` calls an external API; or 1 combined transaction if `work` is purely local SQL.
- **Locking / Isolation:** Primary key `(tenant_id, idempotency_key)` serializes concurrent acquisitions under `READ COMMITTED`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Server crashes (`SIGKILL`) during `work()`** | `releaseOnTransientError` never runs; key stays `IN_PROGRESS` | Add `locked_until` / `stale_after` timestamp (e.g., 60s) so abandoned `IN_PROGRESS` keys can be reclaimed |
| **Crash after `work()` external call, before `complete()`** | External payment succeeded, `k1` released, retry charges again | Persist an `outbox` or pass `idempotencyKey` downstream to the payment provider too |
| **Key reused with different payload** | Client sends different body with same `k1` | Return `422 Unprocessable Entity` |
| **Missing `Idempotency-Key` header** | Client omits header on `POST` | Reject with `400 Bad Request` on critical mutating endpoints |

## 11. Security & Privacy Notes

- **Tenant scoping:** Always include `tenant_id` in the primary key so Tenant A cannot replay or probe Tenant B's responses by guessing UUIDs.
- **Key validation:** Enforce max length (e.g., 128 chars) and allowed characters (UUIDv4 / ULID) to prevent oversized-key DoS.
- **Sensitive fields:** Redact secrets or raw card data before saving `response_body`.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT (tenant_id, idempotency_key) DO NOTHING RETURNING` | Can wrap local DB work + `complete()` in one ACID TX |
| **MySQL (InnoDB)** | `INSERT IGNORE INTO idempotency_keys` (`affectedRows === 1`) | Use `JSON` column for `response_body` |
| **SQLite** | `INSERT OR IGNORE ... RETURNING id` | Single writer; keep `work()` fast if inside TX |
| **Redis** | `SET idem:{tenant}:{key} <hash>:IN_PROGRESS NX EX 86400` + Lua script for `COMPLETED` | Fast, built-in TTL, but not atomic with SQL DB |
| **MongoDB** | `insertOne` catching duplicate key `11000` | Use TTL index on `expiresAt` for automatic cleanup |
| **DynamoDB** | `PutItem` with `ConditionExpression: "attribute_not_exists(pk)"` | Enable DynamoDB TTL on `expiresAt` |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| First request | `POST` with `k1`, payload P1 | `201`, `work` called once |
| Concurrent duplicate | 2 parallel `POST` with `k1`, P1 | 1 gets `201`, 1 gets `409 Conflict` |
| Sequential replay | `POST` with `k1`, P1 after completion | `201` with identical body, `work` NOT called again |
| Payload mismatch | `POST` with `k1`, P2 after P1 | `422 Unprocessable Entity` |
| Transient error | `work` throws `Error('timeout')` | Error propagated, `k1` released, next retry succeeds |

## 14. When NOT to Use It

- **Natural `PUT` / `DELETE` endpoints:** Full resource replacement (`PUT /users/1`) or deletion (`DELETE /users/1`) is already idempotent by resource ID.
- **Read-only `GET` / `HEAD` / `OPTIONS`:** Safe methods have no side effects to deduplicate.

## 15. Related Patterns

- [Atomicity vs Isolation vs Idempotency](../00-foundations/01-atomicity-vs-isolation-vs-idempotency.md)
- [Designing Idempotent Endpoints](./01-designing-idempotent-endpoints.md)
- [Dedupe Windows and Expiry](./02-dedupe-windows-and-expiry.md)
- [Storing and Replaying Responses](./03-storing-and-replaying-responses.md)

## 16. Interview Questions

<details>
<summary>1. Why return `409 Conflict` when a duplicate request arrives while the first is still `IN_PROGRESS`?</summary>
Because the first request has not finished yet, there is no `response_code` or `response_body` to replay. Returning `409 Conflict` (optionally with `Retry-After: 1`) prevents the second request from executing duplicate work and tells the client to retry shortly to receive the completed response.
</details>

<details>
<summary>2. Why hash the request payload and store `request_hash` alongside the `Idempotency-Key`?</summary>
If a client bug reuses the same `Idempotency-Key` for two *different* requests (e.g., `$10` then `$100`), silently returning the `$10` response would mislead the client into thinking the `$100` request succeeded. Comparing `request_hash` catches the bug immediately with `422 Unprocessable Entity`.
</details>

<details>
<summary>3. What is the difference between handling a transient error (`500`/`503`) vs. a deterministic business error (`402`/`422`)?</summary>
On a transient error (DB connection dropped), we release the `IN_PROGRESS` key so the client can safely retry. On a deterministic business error (e.g., `402 Insufficient Funds`), the mutation did not happen and the outcome is final for that attempt, so we store `COMPLETED (402)` and replay it on retries.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add a stale-lock timeout to `tryAcquire`</summary>
If a Node.js process crashes (`SIGKILL`) while `status = 'IN_PROGRESS'`, `releaseOnTransientError` never runs. Modify `tryAcquire` to allow reclaiming a key if `status = 'IN_PROGRESS'` and `locked_until < NOW()`.

```pseudo
FUNCTION tryAcquireWithLease(db, tenantId, key, reqHash, now, leaseSeconds)
    // 1. Try fresh insert OR reclaim expired IN_PROGRESS lock
    row = CALL db.query("
        INSERT INTO idempotency_keys (tenant_id, idempotency_key, request_hash, status, locked_until, expires_at)
        VALUES (:t, :k, :h, 'IN_PROGRESS', :now + :lease, :now + HOURS(24))
        ON CONFLICT (tenant_id, idempotency_key) DO UPDATE
            SET locked_until = EXCLUDED.locked_until,
                request_hash = EXCLUDED.request_hash
            WHERE idempotency_keys.status = 'IN_PROGRESS'
              AND idempotency_keys.locked_until < :now
              AND idempotency_keys.request_hash = EXCLUDED.request_hash
        RETURNING id
    ", { t: tenantId, k: key, h: reqHash, now, lease: leaseSeconds })

    IF row IS NOT EMPTY THEN RETURN "ACQUIRED"
    // Otherwise SELECT existing row and return MISMATCH / IN_PROGRESS / COMPLETED
END FUNCTION
```
</details>

## 18. Summary

- Use the `Idempotency-Key` header on non-idempotent `POST`/`PATCH` endpoints to survive network drops and double-clicks.
- Track three states (`IN_PROGRESS`, `COMPLETED`, plus `request_hash` mismatch) using an atomic `INSERT ... ON CONFLICT DO NOTHING`.
- Return `409` while in flight, `422` on payload mismatch, replay the stored response on `COMPLETED`, and release `IN_PROGRESS` on transient errors.

## 19. Further Reading

- [IETF Draft: The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [Stripe API Reference: Idempotent Requests](https://docs.stripe.com/api/idempotent_requests)
- [AWS Builders' Library: Making Retries Safe with Idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-apis/)

---

**Navigation:** — | [Section Index](./README.md) | [Next: Designing Idempotent Endpoints](./01-designing-idempotent-endpoints.md)
