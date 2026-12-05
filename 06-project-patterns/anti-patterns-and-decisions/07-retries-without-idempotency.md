# Anti-Pattern: Retries Without Idempotency

> **Intent:** Prevent duplicate charges, double orders, and repeated side effects during network timeouts by requiring a client-generated `Idempotency-Key` backed by a `UNIQUE` server-side idempotency table.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Idempotency Key Table](../data-access/03-consume-and-claim/03-idempotency-key-table.md), [Double-Submit Prevention with Idempotency Keys](../frontend/02-mutations/01-double-submit-prevention-with-idempotency-keys.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), Redis, DynamoDB |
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

A customer clicks **Pay $49.00**. The mobile app sends `POST /payments`. The server charges the customer's card and commits the payment, but the customer walks into an elevator and the HTTP `201` response drops before reaching the phone. The app's retry logic (or the user tapping **Pay** again) sends a second `POST /payments`. Without an `Idempotency-Key`, the server treats it as a brand-new payment request and charges the customer **$98.00**.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: Retrying a non-idempotent POST /payments without an Idempotency-Key
async function payWithRetryNaive(api, payload) {
  for (let attempt = 1; attempt <= 3; attempt++) {
    try {
      return await api.post('/payments', payload); // Each attempt creates a NEW charge!
    } catch (err) {
      if (!isNetworkOr5xx(err) || attempt === 3) throw err;
    }
  }
}
```

Why this fails:

1. **Ambiguous timeouts:** When a `POST` times out, the client cannot tell whether the request failed *before* reaching the server or *after* the server already committed the charge. Retrying blindly executes the side effect twice.
2. **Concurrent double-submits:** Two identical requests arriving simultaneously (e.g., user double-click or eager retry before the first finishes) both execute unless an atomic lock/claim exists for that key.
3. **Key reuse with different payloads:** Even if a server checks an idempotency key, failing to compare a hash of the request payload allows a buggy client reusing an old key for a `$99` order to silently receive the cached `$10` response.

## 3. Forces and Constraints

- **Client-generated key per logical action:** The client generates one UUIDv4 `Idempotency-Key` when the user initiates checkout, and reuses that exact key across retries of *that* action (generating a fresh key only for a *new* checkout).
- **Scoped uniqueness:** Keys must be scoped by `(tenant_id / user_id, route, idempotency_key)` so one user's key cannot collide with or leak another user's response.
- **Payload fingerprint (`request_hash`):** Reject key reuse with a mismatched body (`422` or `409`).
- **In-flight concurrency:** If Retry #2 arrives while Attempt #1 is still processing, Retry #2 must receive `409 Conflict (Request in progress)` (or wait) rather than running a second charge.

## 4. The Pattern

Attach a client-generated `Idempotency-Key` header. On the server, atomically claim the key in a `UNIQUE`-indexed `idempotency_keys` table (`INSERT ... ON CONFLICT DO NOTHING RETURNING *`), execute the payment once, and persist the HTTP status and response body in the same table so subsequent retries replay the exact stored response.

```mermaid
flowchart LR
    Req["POST /payments (Idempotency-Key: k1)"] --> Claim["INSERT INTO idempotency_keys (key=k1, status='IN_PROGRESS') ON CONFLICT DO NOTHING"]
    Claim -->|"Inserted (owner)"| Exec["Execute Payment + Save Result (status='COMPLETED')"]
    Exec --> Res1["Return 201 Created"]
    Claim -->|"Conflict (already exists)"| Check["Read existing row"]
    Check -->|"hash != requestHash"| Err422["422 Unprocessable Entity (Key reused with different body)"]
    Check -->|"status == IN_PROGRESS"| Err409["409 Conflict (Retry-After: 1s)"]
    Check -->|"status == COMPLETED"| Replay["Replay stored status + JSON body"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE IdempotencyStore
    FUNCTION tryClaimKey(scopeKey, idempotencyKey, requestHash) -> ClaimResult
    FUNCTION saveCompletedResponse(scopeKey, idempotencyKey, statusCode, body) -> Void
    FUNCTION releaseInProgressKey(scopeKey, idempotencyKey) -> Void
END INTERFACE

FUNCTION handleIdempotentPayment(store, paymentGateway, scopeKey, idempotencyKey, requestBody)
    IF idempotencyKey IS EMPTY THEN
        RETURN Error(400, "Idempotency-Key header is required")
    END IF

    requestHash = SHA256(canonicalJson(requestBody))
    claim = store.tryClaimKey(scopeKey, idempotencyKey, requestHash)

    IF claim.status == "EXISTING" THEN
        IF claim.record.requestHash != requestHash THEN
            RETURN Error(422, "Idempotency-Key reused with different payload")
        END IF
        IF claim.record.state == "IN_PROGRESS" THEN
            RETURN Error(409, "Request already in progress; retry shortly")
        END IF
        RETURN Response(claim.record.responseStatus, claim.record.responseBody)
    END IF

    TRY
        payment = paymentGateway.charge(requestBody, idempotencyKey)
        responseBody = { paymentId: payment.id, status: payment.status }
        store.saveCompletedResponse(scopeKey, idempotencyKey, 201, responseBody)
        RETURN Response(201, responseBody)
    CATCH transientError
        // Release claim on transient failure so client can safely retry with same key
        store.releaseInProgressKey(scopeKey, idempotencyKey)
        THROW transientError
    END TRY
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)
import { createHash } from 'node:crypto';

export class IdempotencyPayloadMismatchError extends Error {
  constructor() {
    super('Idempotency-Key was reused with a different request payload.');
    this.name = 'IdempotencyPayloadMismatchError';
    this.statusCode = 422;
  }
}

export class RequestInProgressError extends Error {
  constructor() {
    super('A request with this Idempotency-Key is currently in progress.');
    this.name = 'RequestInProgressError';
    this.statusCode = 409;
  }
}

function hashPayload(payload) {
  return createHash('sha256')
    .update(JSON.stringify(payload))
    .digest('hex');
}

/**
 * Executes a payment operation at-most-once per (scopeKey, idempotencyKey).
 * @param {{
 *   tryClaim: (scopeKey: string, key: string, requestHash: string) => Promise<{ acquired: boolean, existing?: { state: string, requestHash: string, responseStatus: number, responseBody: object } }>,
 *   complete: (scopeKey: string, key: string, status: number, body: object) => Promise<void>,
 *   abort: (scopeKey: string, key: string) => Promise<void>
 * }} idempotencyStore
 * @param {(input: object, idempotencyKey: string) => Promise<{ id: string, amountCents: number, status: string }>} chargeFn
 */
export async function executeIdempotentPayment(
  idempotencyStore,
  chargeFn,
  { scopeKey, idempotencyKey, payload },
) {
  if (!idempotencyKey || typeof idempotencyKey !== 'string') {
    throw new Error('Idempotency-Key is required.');
  }

  const requestHash = hashPayload(payload);
  const claim = await idempotencyStore.tryClaim(scopeKey, idempotencyKey, requestHash);

  if (!claim.acquired) {
    const rec = claim.existing;
    if (rec.requestHash !== requestHash) {
      throw new IdempotencyPayloadMismatchError();
    }
    if (rec.state === 'IN_PROGRESS') {
      throw new RequestInProgressError();
    }
    return {
      statusCode: rec.responseStatus,
      body: rec.responseBody,
      replayed: true,
    };
  }

  try {
    const result = await chargeFn(payload, idempotencyKey);
    const body = {
      paymentId: result.id,
      amountCents: result.amountCents,
      status: result.status,
    };
    await idempotencyStore.complete(scopeKey, idempotencyKey, 201, body);
    return { statusCode: 201, body, replayed: false };
  } catch (err) {
    await idempotencyStore.abort(scopeKey, idempotencyKey);
    throw err;
  }
}
```

### Step-by-Step Explanation

1. **Payload fingerprinting:** `hashPayload` computes a SHA-256 digest of the request body so key reuse with a modified amount is caught immediately.
2. **Atomic claim (`tryClaim`):** Uses `INSERT INTO idempotency_keys ... ON CONFLICT DO NOTHING RETURNING *`. Only one concurrent request can win the insert (`acquired: true`).
3. **Replay vs In-Progress vs Mismatch:** Losers read the existing row. If `requestHash` differs, throw `422`. If `IN_PROGRESS`, throw `409` with `Retry-After`. If `COMPLETED`, return the exact saved `responseStatus` and `responseBody` with `replayed: true`.
4. **Forward key to downstream PSP:** Passing `idempotencyKey` into `chargeFn(payload, idempotencyKey)` ensures that even if the app crashes *after* Stripe charges the card but *before* `complete()` runs, the next retry sends the same key to Stripe so Stripe itself deduplicates the charge.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Mobile Client
    participant API as Payment API
    participant DB as idempotency_keys Table
    participant PSP as Stripe / Payment Gateway

    C->>API: POST /payments (Idempotency-Key: k1)
    API->>DB: INSERT (k1, IN_PROGRESS, hash) ON CONFLICT DO NOTHING
    DB-->>API: Acquired (1 row)
    API->>PSP: Charge $49 (Idempotency-Key: k1)
    PSP-->>API: 200 OK (ch_123)
    API->>DB: UPDATE SET state='COMPLETED', status=201, body={...}
    API--xC: Network timeout! Response lost

    Note over C: Client retries with SAME Idempotency-Key: k1
    C->>API: POST /payments (Idempotency-Key: k1)
    API->>DB: INSERT (k1) ON CONFLICT DO NOTHING -> 0 rows; SELECT existing
    DB-->>API: { state: 'COMPLETED', status: 201, body: { paymentId: 'ch_123' } }
    Note over API: Skips PSP call completely
    API-->>C: 201 Created (replayed: true)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE idempotency_keys (
    scope_key       TEXT NOT NULL, -- e.g. 'user_42:POST:/payments'
    idempotency_key TEXT NOT NULL,
    request_hash    TEXT NOT NULL,
    state           TEXT NOT NULL CHECK (state IN ('IN_PROGRESS', 'COMPLETED')),
    response_status INT NULL,
    response_body   JSONB NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ NOT NULL,

    PRIMARY KEY (scope_key, idempotency_key)
);

-- Supports periodic cleanup of expired keys (e.g., > 24 hours old)
CREATE INDEX idempotency_keys_expires_idx ON idempotency_keys (expires_at);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Retry without `Idempotency-Key`):**

| Step | Client | Server / Stripe | Total Charged |
| :--- | :--- | :--- | :--- |
| 1 | `POST /payments ($49)` | Charges `$49` (`ch_1`), response drops | `$49` |
| 2 | Retries `POST /payments ($49)` | Charges `$49` (`ch_2`), returns `201` | **`$98` (DOUBLE CHARGE)** |

**Fixed (With `Idempotency-Key: k1`):**

| Step | Client | `idempotency_keys` | Server / Stripe | Total Charged |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `POST /payments (k1)` | `k1: IN_PROGRESS` -> `COMPLETED` | Charges `$49` (`ch_1`), response drops | `$49` |
| 2 | Retries `POST /payments (k1)` | `k1: COMPLETED` (hit!) | Skips Stripe; replays `ch_1` | **`$49` (EXACTLY ONCE)** |

## 9. Round Trips, Locks & Consistency Level

- **DB round trips:** 1 (`tryClaim`) + 1 (`complete`) on first execution; 1 (`tryClaim` + `SELECT` in a single CTE or 2 queries) on replay.
- **Locking / Isolation:** No long-held DB locks! `tryClaim` commits `IN_PROGRESS` immediately so the external PSP call runs *outside* any database transaction (avoiding [Locks Held Across Network Calls](./08-locks-held-across-network-calls.md)).

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Crash while `IN_PROGRESS`** | Key stays stuck in `IN_PROGRESS` forever, blocking retries with `409`. | Store `locked_until` / `created_at` and allow reclaiming stale `IN_PROGRESS` keys after a timeout (e.g., 60 s), while forwarding `idempotencyKey` to the PSP. |
| **Client generates a new key on retry** | Defeats deduplication completely. | Generate the `Idempotency-Key` once when the checkout form opens / button is clicked, and persist it in retry state until a terminal response arrives. |
| **4xx validation error** | Saving a `400` permanently could block the user if they fix the form and forget to rotate the key (unless payload changed -> `422`). | Only persist `2xx` (and deterministic business `4xx` if desired), or delete the key on `400` validation failures. |
| **Table growth** | `idempotency_keys` grows forever. | Set `expires_at = NOW() + INTERVAL '24 hours'` and purge expired rows via a scheduled job. |

## 11. Security & Privacy Notes

- **Scope keys to `userId` / `tenantId`:** Never use `idempotency_key` alone as the primary key; otherwise User B guessing User A's key could replay User A's response.
- **Sensitive response fields:** Avoid caching raw secrets or full card details in `response_body`.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT INTO idempotency_keys (...) ON CONFLICT (scope_key, idempotency_key) DO NOTHING RETURNING *` | Cleanly separates claim from execution without holding row locks across HTTP calls. |
| **MySQL** | `INSERT IGNORE` + `ROW_COUNT()` or catch `ER_DUP_ENTRY` (`1062`), then `SELECT` | Works in InnoDB; use `JSON` column for `response_body`. |
| **SQLite** | `INSERT INTO idempotency_keys (...) ON CONFLICT DO NOTHING RETURNING *` | Ideal for single-node / edge services. |
| **Redis** | `SET idem:{scope}:{key} "IN_PROGRESS" NX EX 86400` | Fast, automatic TTL expiry, but volatile if Redis restarts without AOF persistence. |
| **DynamoDB** | `PutItem` with `ConditionExpression: "attribute_not_exists(pk)"` + TTL attribute | Native TTL automatically deletes expired keys at zero cost. |
| **Client State** | Store `idempotencyKey` per pending mutation in memory / IndexedDB offline queue | Rotate key only after mutation succeeds or user starts a brand-new action. |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | New `Idempotency-Key: k1` | `chargeFn` called once; returns `201` with `replayed: false`. |
| Retry after response loss | Same `k1` and identical payload sent again | `chargeFn` NOT called a second time; returns `201` with `replayed: true`. |
| Concurrent duplicate | Two parallel requests with `k1` | One executes `chargeFn`; the second gets `RequestInProgressError` (`409`). |
| Payload mismatch | Same `k1` with `amountCents: 9900` instead of `4900` | Rejects with `422` (`IdempotencyPayloadMismatchError`). |

## 14. When NOT to Use It

- **Naturally idempotent `GET`, `PUT`, `DELETE`:** `GET /orders/123` or `PUT /users/me/timezone` (`SET timezone = 'UTC'`) is already idempotent without an `idempotency_keys` table.
- **Conditional state transitions:** If `POST /orders/123/cancel` simply runs `UPDATE orders SET status = 'CANCELLED' WHERE id = $1 AND status IN ('PENDING', 'CANCELLED')`, the state guard itself makes retries safe.

## 15. Related Patterns

- [Idempotency Key Table](../data-access/03-consume-and-claim/03-idempotency-key-table.md)
- [Double-Submit Prevention with Idempotency Keys](../frontend/02-mutations/01-double-submit-prevention-with-idempotency-keys.md)
- [Job Idempotency](../async-and-caching/01-queues-and-workers/04-job-idempotency.md)
- [Anti-Pattern: Locks Held Across Network Calls](./08-locks-held-across-network-calls.md)

## 16. Interview Questions

1. **Why shouldn't you wrap the `idempotency_keys` check + Stripe API call inside a single `BEGIN ... COMMIT` database transaction?**
   <details><summary>Answer</summary>Holding a DB transaction open while calling Stripe holds a database connection and row lock for 500–3,000 ms (or longer on timeouts), exhausting the connection pool. Instead, commit the `IN_PROGRESS` claim in a fast 2 ms transaction, call Stripe outside the transaction (passing the same idempotency key to Stripe), and then commit `COMPLETED` in a second fast transaction.</details>

2. **What happens if a client retries with the same `Idempotency-Key` but changes `amountCents` from `1000` to `5000`?**
   <details><summary>Answer</summary>The server computes `SHA256(canonicalBody)` and compares it against the stored `request_hash`. Because they differ, the server rejects the request with `422 Unprocessable Entity` (or `409 Conflict`) instead of silently replaying the `$10` response for a `$50` request.</details>

3. **How long should you retain `idempotency_keys` records?**
   <details><summary>Answer</summary>Long enough to cover all realistic client/webhook retry windows—typically 24 to 72 hours (Stripe uses 24 hours). After that, expire and purge them via TTL or a scheduled cleanup job.</details>

## 17. Exercises

1. **Stale `IN_PROGRESS` recovery:** Update `tryClaim` so that if an `IN_PROGRESS` row is older than 60 seconds (e.g., worker crashed mid-flight), a retry can reclaim it atomically using `UPDATE ... WHERE state = 'IN_PROGRESS' AND updated_at < NOW() - INTERVAL '60 seconds'`.
2. **Client retry wrapper:** Write a `fetchWithIdempotency(url, body)` helper in JS that generates one `crypto.randomUUID()` per call and retries up to 3 times with exponential backoff on `503` or `409`.

## 18. Summary

- Never retry non-idempotent `POST` mutations (`payments`, `orders`, `transfers`) without an `Idempotency-Key`.
- Claim the key atomically in a `UNIQUE`-constrained `idempotency_keys` table before executing side effects, and store the `request_hash` and response.
- Forward the key to downstream payment/external APIs so even crashes between external success and local persistence remain safe.

## 19. Further Reading

- Stripe Engineering: [Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- IETF Draft: [The `Idempotency-Key` HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)

---

**Navigation:** [Previous: Anti-Pattern: Unbounded Queries](./06-unbounded-queries.md) | [Section Index](./README.md) | [Next: Anti-Pattern: Locks Held Across Network Calls](./08-locks-held-across-network-calls.md)
