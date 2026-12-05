# Idempotency Checklist

> **Intent:** Guarantee that retried HTTP mutations, webhooks, and queue deliveries execute their side effects at most once by binding an idempotency key and payload hash to the same ACID transaction.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Module Index](./README.md), [Retries Without Idempotency](../anti-patterns-and-decisions/07-retries-without-idempotency.md) |
| **Datastores** | Primary SQL DB (PostgreSQL / MySQL / SQLite), Redis (optional fast-path) |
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
Networks drop responses after the server has already committed a mutation, mobile users tap "Pay" twice on flaky cellular connections, and webhook/queue providers guarantee at-least-once delivery. Without idempotency, every automatic retry or user double-tap creates duplicate orders, double charges, or repeated emails.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: In-memory Set or Redis check without TX binding or payload hash check
const seenKeys = new Set();

export async function createOrderNaive(db, req) {
  const key = req.headers['idempotency-key'];
  if (seenKeys.has(key)) {
    return { status: 200, cached: true }; // Loses original body & breaks across instances
  }
  const order = await db.insertOrder(req.body); // Crash after this leaves seenKeys empty!
  seenKeys.add(key);
  return { status: 201, order };
}
```
**Why the naive approach breaks:**
- **Process-local state:** `seenKeys` fails behind a load balancer and vanishes on restart.
- **Crash window (dual-write):** If the server crashes after `db.insertOrder` but before recording the key, the retry executes the order a second time.
- **Missing `request_hash` check:** Reusing the same `Idempotency-Key` with a different dollar amount silently returns the old order instead of rejecting with `422 Unprocessable Content`.
- **In-flight race:** Two concurrent requests with the same key both pass `seenKeys.has(key) === false` before either finishes.

## 3. Forces and Constraints
- **Client key lifecycle:** Client generates **1 `Idempotency-Key` UUID per user action** and reuses it across retries, generating a fresh UUID only when the user initiates a new action.
- **Tenant isolation:** Keys must be scoped to `(tenant_id, idempotency_key)` with a `PRIMARY KEY` / `UNIQUE` constraint so tenants cannot collide or probe each other's keys.
- **Atomic commit:** The saved HTTP status and response body must be committed in the **same ACID transaction** as the business mutation.
- **Inbox deduplication:** Asynchronous webhooks and queue consumers must deduplicate via `inbox_messages (message_id PK)` in the same transaction as their state change.

## 4. The Pattern
Enforce a 5-point operational checklist across client, API, database, and async consumers:
- [ ] Client generates 1 `Idempotency-Key` UUID per user action and reuses it across retries.
- [ ] Server stores `(tenant_id, idempotency_key)` with `PRIMARY KEY` / `UNIQUE` constraint.
- [ ] `request_hash` checked: mismatch returns `422 Unprocessable Content`; in-flight returns `409 Conflict`.
- [ ] Saved response committed in the **same ACID transaction** as the business mutation.
- [ ] Webhooks & queue consumers deduplicate via `inbox_messages (message_id PK)`.

```mermaid
flowchart TD
    Req["POST + Idempotency-Key"] --> Claim["INSERT INTO idempotency_keys (status='IN_PROGRESS') ON CONFLICT DO NOTHING"]
    Claim -->|"Inserted (Winner)"| Biz["Run Business Mutation + UPDATE idempotency_keys (status='COMPLETED', response) in 1 TX"]
    Claim -->|"Conflict (Existing Row)"| CheckHash{"request_hash matches?"}
    CheckHash -->|"No"| R422["422 Unprocessable Content"]
    CheckHash -->|"Yes"| CheckState{"status == COMPLETED?"}
    CheckState -->|"No (IN_PROGRESS)"| R409["409 Conflict (Retry-After)"]
    CheckState -->|"Yes"| Replay["Replay Saved Status & Body"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE IdempotencyStore
    FUNCTION tryClaimKey(tenantId, key, requestHash) -> { claimed: BOOLEAN, existing: Record | NULL }
    FUNCTION completeInTx(tx, tenantId, key, statusCode, responseBody)
    FUNCTION releaseInProgress(tenantId, key)
    FUNCTION tryRecordInbox(tx, messageId) -> BOOLEAN
END INTERFACE

FUNCTION handleIdempotentMutation(store, txRunner, tenantId, key, payload, handler)
    reqHash = SHA256(canonicalJson(payload))
    claim = CALL store.tryClaimKey(tenantId, key, reqHash)
    IF NOT claim.claimed THEN
        IF claim.existing.request_hash != reqHash THEN
            RETURN { status: 422, error: "IDEMPOTENCY_KEY_PAYLOAD_MISMATCH" }
        END IF
        IF claim.existing.status == "IN_PROGRESS" THEN
            RETURN { status: 409, error: "REQUEST_IN_PROGRESS" }
        END IF
        RETURN { status: claim.existing.status_code, body: claim.existing.response_body }
    END IF

    TRY
        result = TRANSACTION txRunner
            res = CALL handler(tx, payload)
            CALL store.completeInTx(tx, tenantId, key, res.status, res.body)
            RETURN res
        END TRANSACTION
        RETURN result
    CATCH err
        CALL store.releaseInProgress(tenantId, key)
        RETHROW err
    END TRY
END FUNCTION
```

### Clean JavaScript Implementation
```js
import { createHash } from 'node:crypto';

export function hashCanonicalPayload(payload) {
  const sorted = JSON.stringify(payload, Object.keys(payload ?? {}).sort());
  return createHash('sha256').update(sorted).digest('hex');
}

export async function withIdempotency({ store, txRunner, tenantId, idempotencyKey, payload, execute }) {
  if (!idempotencyKey) {
    return { status: 400, body: { error: 'Missing Idempotency-Key header' } };
  }

  const requestHash = hashCanonicalPayload(payload);
  const claim = await store.tryClaim(tenantId, idempotencyKey, requestHash);

  if (!claim.claimed) {
    const existing = claim.record;
    if (existing.requestHash !== requestHash) {
      return { status: 422, body: { error: 'Idempotency-Key reused with different payload' } };
    }
    if (existing.status === 'IN_PROGRESS') {
      return { status: 409, headers: { 'Retry-After': '1' }, body: { error: 'Request still in progress' } };
    }
    return { status: existing.statusCode, body: existing.responseBody, replayed: true };
  }

  try {
    return await txRunner.inTransaction(async (tx) => {
      const outcome = await execute(tx);
      await store.markCompleted(tx, tenantId, idempotencyKey, outcome.status, outcome.body);
      return outcome;
    });
  } catch (err) {
    // Release lock so client can safely retry after transient 5xx failure
    await store.deleteInProgress(tenantId, idempotencyKey);
    throw err;
  }
}

export async function processWebhookInbox({ txRunner, inboxStore, messageId, handleEvent }) {
  return txRunner.inTransaction(async (tx) => {
    const inserted = await inboxStore.insertIfAbsent(tx, messageId);
    if (!inserted) {
      return { status: 'DUPLICATE_SKIPPED' };
    }
    await handleEvent(tx);
    return { status: 'PROCESSED' };
  });
}
```

### Step-by-Step Explanation
1. **`hashCanonicalPayload`**: Computes a deterministic `SHA-256` digest of the request body so payload tampering or accidental key reuse is detected immediately.
2. **`store.tryClaim`**: Executes `INSERT INTO idempotency_keys (...) ON CONFLICT (tenant_id, idempotency_key) DO NOTHING`. Only one concurrent caller wins the insert.
3. **Conflict branching**: Losers inspect the existing row. A `requestHash` mismatch yields `422 Unprocessable Content`; an `IN_PROGRESS` status yields `409 Conflict` with `Retry-After`; a `COMPLETED` status replays the exact saved response.
4. **Same-TX commit**: `execute(tx)` and `store.markCompleted(tx, ...)` commit together. Either both the business row and the saved response persist, or neither does.
5. **`processWebhookInbox`**: Uses `INSERT INTO inbox_messages (message_id) VALUES ($1) ON CONFLICT DO NOTHING` inside the consumer's transaction to guarantee at-most-once webhook/queue processing.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Server
    participant DB as SQL DB (Orders + Idempotency)

    C->>A: POST /orders (Idempotency-Key: k1, body: $50)
    A->>DB: INSERT idempotency_keys (k1, hash($50), IN_PROGRESS)
    DB-->>A: 1 row inserted (Claimed)
    A->>DB: BEGIN TX: INSERT order ($50) + UPDATE idempotency_keys (COMPLETED, 201) + COMMIT
    Note over A,C: Network drops before 201 reaches Client!
    C->>A: Retry POST /orders (Idempotency-Key: k1, body: $50)
    A->>DB: INSERT idempotency_keys ... ON CONFLICT DO NOTHING
    DB-->>A: 0 rows (Existing: COMPLETED, hash($50), 201)
    A-->>C: 201 Created (Replayed from DB, 0 duplicate orders)
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE idempotency_keys (
    tenant_id UUID NOT NULL,
    idempotency_key TEXT NOT NULL,
    request_hash CHAR(64) NOT NULL,
    status TEXT NOT NULL CHECK (status IN ('IN_PROGRESS', 'COMPLETED')),
    status_code INT,
    response_body JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, idempotency_key)
);

CREATE INDEX idx_idempotency_expires ON idempotency_keys (expires_at);

CREATE TABLE inbox_messages (
    message_id TEXT PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (No `request_hash` or TX-bound key):**
| Step | Request 1 (`k1`, `$50`) | Request 2 (`k1`, `$90` or retry) | DB Orders | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Inserts `$50` order | — | 1 order (`$50`) | Crash before saving key |
| 2 | — | Retry arrives | 2 orders (`$50`, `$50`) | **Double charge** |

**Fixed (ACID `idempotency_keys` + `request_hash`):**
| Step | Request 1 (`k1`, `$50`) | Request 2 (`k1`, `$90`) | `idempotency_keys` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Claims `k1` (`IN_PROGRESS`) | — | `(k1, hash($50), IN_PROGRESS)` | R1 executes TX |
| 2 | — | `tryClaim` conflicts | `(k1, hash($50), IN_PROGRESS)` | `hash($90) != hash($50)` -> `422` |
| 3 | Commits order + `COMPLETED` | — | `(k1, hash($50), COMPLETED, 201)` | R1 returns `201` |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 2+ uncoordinated writes.
- **Fixed round trips:** 1 claim (`INSERT ... ON CONFLICT DO NOTHING`) + 1 ACID transaction (`business write + UPDATE idempotency_keys`).
- **Locking / Isolation:** Unique index lock on `(tenant_id, idempotency_key)` serializes concurrent claims; no long-lived row lock is held across external calls if `IN_PROGRESS` is committed immediately before running the handler.
- **Consistency level:** Linearizable per `(tenant_id, idempotency_key)` on the primary SQL database.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Worker crashes mid-request** | Row stays `IN_PROGRESS` forever, returning `409` to all retries | Add `locked_until` / `created_at` TTL so stale `IN_PROGRESS` rows (> 60s) can be reclaimed or deleted. |
| **External payment call fails** | Business TX rolls back, `idempotency_keys` remains `IN_PROGRESS` if not cleaned | Delete the `IN_PROGRESS` row in `catch` for transient `5xx` errors so the client can retry with the same key. |
| **Deterministic 4xx business error** | e.g., `402 Payment Required` or `409 Insufficient Stock` | Persist deterministic `4xx` responses as `COMPLETED` so retries replay the exact `4xx` instead of re-running. |
| **Table bloat** | `idempotency_keys` grows unboundedly | Set `expires_at = NOW() + INTERVAL '24 hours'` and purge expired rows in batches. |
| **Non-deterministic JSON key order** | `{a:1, b:2}` vs `{b:2, a:1}` produces different hashes | Canonicalize JSON (recursive key sorting) before `SHA-256`. |

## 11. Security & Privacy Notes
- **Tenant scoping:** Always include `tenant_id` in the primary key; otherwise Tenant B guessing Tenant A's UUID key could replay Tenant A's response.
- **PII in `response_body`:** Do not store raw secrets (API keys, reset tokens) inside `response_body` if `idempotency_keys` has a 24-hour retention; mask or exclude sensitive fields on replay.
- **Key entropy:** Require clients to send a UUIDv4/v7 (or >= 128-bit random string) to prevent trivial key-guessing.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT (tenant_id, idempotency_key) DO NOTHING RETURNING *` | Cleanest support; `JSONB` stores `response_body` natively. |
| **MySQL 8.0+** | `INSERT IGNORE INTO idempotency_keys ...` followed by `ROW_COUNT()` | Must `SELECT` existing row on `ROW_COUNT() = 0`. |
| **SQLite** | `INSERT INTO idempotency_keys ... ON CONFLICT DO NOTHING RETURNING *` (3.35+) | Single-writer lock means `tryClaim` and `markCompleted` should be kept ultra-fast. |
| **Redis** | `SET idemp:{tenant}:{key} "IN_PROGRESS" NX EX 86400` | Cannot share an ACID transaction with SQL; only use as a fast-path cache in front of SQL, or for Redis-only state. |
| **MongoDB** | `insertOne` with unique index on `{ tenantId: 1, key: 1 }` | Multi-document transaction needed to commit business doc + idempotency doc atomically. |
| **DynamoDB** | `PutItem` with `ConditionExpression: attribute_not_exists(pk)` | Use `TransactWriteItems` to commit the business item and idempotency completion atomically. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path + retry | Send `POST` with `k1`, then replay exact `POST` with `k1` | Both return `201` with identical body; DB has 1 business row |
| Payload mismatch | Send `k1` with `$50`, then send `k1` with `$90` | Second request returns `422 Unprocessable Content` |
| Concurrent in-flight | Hold first request open; send second with `k1` | Second returns `409 Conflict` with `Retry-After` |
| Cross-tenant isolation | Tenant A and Tenant B both send `k1` | Both succeed independently without colliding |
| Webhook duplicate | Deliver same `message_id` twice to `processWebhookInbox` | First processes; second returns `DUPLICATE_SKIPPED` |

## 14. When NOT to Use It
- **Naturally idempotent `GET` / `HEAD` / `PUT`:** Read endpoints and full-resource `PUT` with `If-Match` ETag already have idempotent semantics without an `idempotency_keys` table.
- **High-volume ephemeral telemetry:** Metrics or `last_seen` pings do not justify a primary-DB `idempotency_keys` write per event.

## 15. Related Patterns
- [Retries Without Idempotency](../anti-patterns-and-decisions/07-retries-without-idempotency.md)
- [Create Order with Idempotency](../end-to-end-flows/06-create-order-with-idempotency.md)
- [Double-Submit Prevention with Idempotency Keys](../frontend/02-mutations/01-double-submit-prevention-with-idempotency-keys.md)
- [Receiving Webhooks](../api-patterns/02-integrations/00-receiving-webhooks.md)
- [Job Idempotency](../async-and-caching/01-queues-and-workers/04-job-idempotency.md)

## 16. Interview Questions
<details>
<summary>1. Why must the saved idempotency response be committed in the same ACID transaction as the business mutation?</summary>
If the business mutation commits first and the process crashes before saving the idempotency response, a retry will see no completed record and execute the business mutation a second time. Conversely, if the idempotency record is saved first and the business mutation fails, retries will falsely replay success.
</details>

<details>
<summary>2. What should the server return when a client reuses an `Idempotency-Key` with a different request body, vs. when the first request is still running?</summary>
Return `422 Unprocessable Content` when the `request_hash` differs (client bug / mismatched payload), and `409 Conflict` (optionally with `Retry-After`) when the key matches but the first request is still `IN_PROGRESS`.
</details>

<details>
<summary>3. Why isn't Redis `SET NX` alone sufficient for payment idempotency?</summary>
Redis `SET NX` cannot participate in an ACID transaction with a relational database. A crash between committing the SQL payment and updating Redis (or Redis eviction/failover) breaks the exactly-once side-effect guarantee.
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Stale `IN_PROGRESS` recovery</summary>
Write a SQL statement that safely reclaims an `IN_PROGRESS` idempotency row if its owner crashed more than 60 seconds ago.

```sql
UPDATE idempotency_keys
SET created_at = CURRENT_TIMESTAMP, request_hash = $3
WHERE tenant_id = $1
  AND idempotency_key = $2
  AND status = 'IN_PROGRESS'
  AND created_at < CURRENT_TIMESTAMP - INTERVAL '60 seconds'
RETURNING idempotency_key;
```
</details>

## 18. Summary
- Client generates 1 `Idempotency-Key` UUID per user action and reuses it across retries.
- Server enforces uniqueness on `(tenant_id, idempotency_key)` and validates `request_hash` (`422` on mismatch, `409` while in-flight).
- Saved response commits in the same ACID transaction as the business mutation; async consumers deduplicate via `inbox_messages (message_id PK)`.

## 19. Further Reading
- [Stripe Engineering: Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [IETF Draft: The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)

---

**Navigation:** [Previous: One-Round-Trip SQL Recipes](./00-one-round-trip-sql-recipes.md) | [Section Index](./README.md) | [Next: Race-Condition Checklist](./02-race-condition-checklist.md)
