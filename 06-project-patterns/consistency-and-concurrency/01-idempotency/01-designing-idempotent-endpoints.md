# Designing Idempotent Endpoints

> **Intent:** Choose the right idempotency mechanism per HTTP method (`PUT`/`DELETE` natural semantics, natural composite keys, or client-generated `Idempotency-Key` for `POST`/`PATCH`).

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Both (API Design + Client) |
| **Prerequisites** | [Idempotency Keys End-to-End](./00-idempotency-keys-end-to-end.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), Client State |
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

Not every endpoint needs an `idempotency_keys` table, and not every endpoint can rely on HTTP `PUT` semantics. Teams often make two opposite mistakes:
1. **Using `POST` for everything** without `Idempotency-Key` or natural keys, making retries unsafe.
2. **Generating the `Idempotency-Key` on the server** (or inside a retry wrapper on *each* attempt!), which gives every retry a brand-new UUID and completely defeats deduplication.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive Client: generates a NEW UUID inside the retry loop!
export async function naiveFetchWithRetry(url, body) {
  for (let attempt = 1; attempt <= 3; attempt++) {
    const res = await fetch(url, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Idempotency-Key': crypto.randomUUID(), // BUG: new key per retry!
      },
      body: JSON.stringify(body),
    });
    if (res.ok) return res.json();
  }
}
```

**Why it fails:**
- **Key per attempt instead of key per user intent:** If attempt 1 succeeds on the server and times out on the client, attempt 2 sends a *different* `Idempotency-Key`, creating a duplicate resource.
- **Server-generated keys:** If the server assigns the key when receiving `POST /orders`, it has no way to know whether an incoming `POST /orders` is a new user intent or a retry of the previous one.
- **Relative `PUT` / `DELETE` traps:** Writing `PUT /wallets/1` with `{ addAmount: 50 }` violates `PUT` semantics (relative deltas are not idempotent).

## 3. Forces and Constraints

- **RFC 9110 contract:** `PUT` (full state replacement) and `DELETE` (remove by ID) are defined as idempotent; `POST` and `PATCH` are not.
- **User intent lifecycle:** On the frontend, a key must be generated **once when the user initiates an action** (e.g., opening the checkout form or clicking Submit) and **rotated only after a definitive final outcome** (`201`, or user edits the cart).
- **Natural keys vs. synthetic keys:** When a domain already has a unique natural key (e.g., `(order_id, step)` or `(user_id, course_id)` for enrollment), a composite `UNIQUE` constraint is simpler than an `idempotency_keys` table.

## 4. The Pattern

Pick the lightest idempotency mechanism that matches the endpoint's semantics:

| HTTP Method / Operation | Mechanism | Example |
| :--- | :--- | :--- |
| **`PUT /resources/:id`** | Full replacement (`UPSERT`) + optional `version` | `PUT /profiles/42` replaces full profile |
| **`DELETE /resources/:id`** | Idempotent delete (`204` or `404`, no extra side effects) | `DELETE /items/123` |
| **`POST` with natural uniqueness** | Composite `UNIQUE` constraint (`ON CONFLICT DO NOTHING`) | `POST /orders/:id/steps` with `UNIQUE (order_id, step)` |
| **`POST` / `PATCH` creating new actions** | Client-generated `Idempotency-Key` (one UUID per intent) | `POST /payments` with `Idempotency-Key: <uuid>` |

```mermaid
flowchart TD
    Op["Endpoint Design"] --> M{"HTTP Method?"}
    M -->|"DELETE by ID"| Del["Idempotent Delete<br/>(204 on 1st, 204/404 on retry)"]
    M -->|"PUT full state"| Put["Full Replacement UPSERT<br/>(Optional If-Match / version)"]
    M -->|"POST / PATCH"| Nat{"Natural Unique Key<br/>exists? e.g. (order_id, step)"}
    Nat -->|Yes| Comp["UNIQUE Constraint +<br/>ON CONFLICT DO NOTHING"]
    Nat -->|No| ClientKey["Client-Generated Idempotency-Key<br/>(1 UUID per user intent)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
// Client-side intent manager
FUNCTION submitCheckoutForm(intentStore, apiClient, cart)
    key = CALL intentStore.getOrCreateKeyForIntent("checkout", cart.hash)
    TRY
        response = CALL apiClient.postWithRetry("/orders", cart, headers: { "Idempotency-Key": key })
        CALL intentStore.clearKey("checkout")
        RETURN response
    CATCH permanentValidationError
        CALL intentStore.clearKey("checkout")
        THROW permanentValidationError
    END TRY
    // On network timeout, keep `key` so the user's manual retry reuses the same key!
END FUNCTION
```

### Clean JavaScript Implementation

```js
// 1. Client-side: one UUID per user intent, reused across automatic AND manual retries
export class IntentKeyManager {
  constructor() {
    this.keys = new Map();
  }

  getOrCreateKey(intentId) {
    if (!this.keys.has(intentId)) {
      this.keys.set(intentId, crypto.randomUUID());
    }
    return this.keys.get(intentId);
  }

  rotateKey(intentId) {
    this.keys.delete(intentId);
  }
}

export async function postWithIntentRetry(fetchFn, url, payload, intentManager, intentId, maxAttempts = 3) {
  const idempotencyKey = intentManager.getOrCreateKey(intentId);

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      const res = await fetchFn(url, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Idempotency-Key': idempotencyKey,
        },
        body: JSON.stringify(payload),
      });

      if (res.status >= 200 && res.status < 300) {
        intentManager.rotateKey(intentId);
        return res;
      }
      if (res.status === 409 || res.status >= 500) {
        await new Promise((r) => setTimeout(r, 100 * 2 ** (attempt - 1)));
        continue;
      }
      // 400 / 422: permanent client error — rotate key only if user changes payload
      return res;
    } catch {
      if (attempt === maxAttempts) throw new Error('Network failure; key preserved for manual retry');
      await new Promise((r) => setTimeout(r, 100 * 2 ** (attempt - 1)));
    }
  }
}

// 2. Server-side: Natural composite key for workflow steps (no idempotency_keys table needed)
export async function recordOrderStep(pool, { orderId, stepName, metadata }) {
  const sql = `
    INSERT INTO order_steps (order_id, step_name, metadata)
    VALUES ($1, $2, $3)
    ON CONFLICT (order_id, step_name) DO NOTHING
    RETURNING id, order_id, step_name, created_at
  `;
  const { rows } = await pool.query(sql, [orderId, stepName, JSON.stringify(metadata)]);
  if (rows.length === 0) {
    const existing = await pool.query(
      'SELECT id, order_id, step_name, created_at FROM order_steps WHERE order_id = $1 AND step_name = $2',
      [orderId, stepName]
    );
    return { status: 200, body: { step: existing.rows[0], deduplicated: true } };
  }
  return { status: 201, body: { step: rows[0], deduplicated: false } };
}

// 3. Server-side: Naturally idempotent DELETE
export async function deleteItem(pool, itemId) {
  const { rowCount } = await pool.query('DELETE FROM items WHERE id = $1', [itemId]);
  // Returning 204 (or 404) without side effects keeps retries safe
  return { status: rowCount > 0 ? 204 : 404 };
}
```

### Step-by-Step Explanation

1. **`IntentKeyManager` binds the UUID to the user intent:** The key is created once *outside* the retry loop. If all 3 automatic retries time out and the user clicks "Try Again" 10 seconds later, `getOrCreateKey(intentId)` still returns the **same** UUID.
2. **Rotate only on definitive success:** `rotateKey(intentId)` runs only after a `2xx` response, preventing a subsequent *new* order from reusing the old key.
3. **Natural composite key (`recordOrderStep`):** Because `(order_id, step_name)` is naturally unique, `ON CONFLICT (order_id, step_name) DO NOTHING` makes `POST /orders/:id/steps` idempotent without a separate `idempotency_keys` table.
4. **Idempotent `DELETE`:** `DELETE FROM items WHERE id = $1` deletes at most once; a retry returns `404` (or `204`) with zero additional side effects.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant UI as Browser / Mobile App
    participant IM as IntentKeyManager
    participant API as Backend API

    Note over UI: User opens Checkout (Cart #55)
    UI->>IM: getOrCreateKey("checkout-55")
    IM-->>UI: uuid-abc-123

    UI->>API: POST /orders (Idempotency-Key: uuid-abc-123)
    API--xUI: Network Timeout!

    Note over UI: Retry loop reuses SAME key
    UI->>API: POST /orders (Idempotency-Key: uuid-abc-123)
    API-->>UI: 201 Created (Replayed)
    UI->>IM: rotateKey("checkout-55")
```

## 7. Data Model & Constraints Required

```sql
-- Natural composite unique key example
CREATE TABLE order_steps (
    id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id   BIGINT NOT NULL,
    step_name  TEXT NOT NULL,
    metadata   JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (order_id, step_name)
);

-- Full-replacement PUT example
CREATE TABLE user_profiles (
    user_id      BIGINT PRIMARY KEY,
    display_name TEXT NOT NULL,
    bio          TEXT NOT NULL,
    version      INT NOT NULL DEFAULT 1
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (UUID generated inside retry loop):**
| Step | Client Action | `Idempotency-Key` Sent | Server State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Attempt 1 | `uuid-1` | Order #101 created | `201` lost on network |
| 2 | Attempt 2 (retry) | `uuid-2` (new!) | Order #102 created | **Duplicate order!** |

**Fixed (UUID bound to user intent):**
| Step | Client Action | `Idempotency-Key` Sent | Server State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Attempt 1 | `uuid-1` | Order #101 created | `201` lost on network |
| 2 | Attempt 2 (retry) | `uuid-1` (reused!) | Replays Order #101 | **1 order, 201 replayed!** |
| 3 | User starts *new* order | `uuid-3` (rotated) | Order #102 created | New order succeeds |

## 9. Round Trips, Locks & Consistency Level

- **Natural `PUT` / `DELETE`:** 1 SQL round trip (`INSERT ... ON CONFLICT DO UPDATE` or `DELETE ... WHERE id = $1`).
- **Natural composite key `POST`:** 1 SQL round trip on first insert; 2 on conflict (`INSERT` + `SELECT` existing).
- **Locking / Isolation:** Unique index lock on `(order_id, step_name)` or primary key lock on `id` under `READ COMMITTED`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **User edits cart after timeout** | Reuses old `uuid-1` with new cart total → `422 Mismatch` | Include a hash of the payload in `intentId` (e.g., `checkout-${cartHash}`) so editing the cart generates a fresh key |
| **Client forgets to rotate key after `201`** | Second legitimate purchase replays first order | Always call `rotateKey()` on `2xx` completion |
| **`PUT` used with relative delta** | `PUT /wallet { add: 10 }` adds 10 on every retry | `PUT` must send absolute state (`{ balance: 110, expectedVersion: 4 }`), or use `POST` + `Idempotency-Key` |
| **`DELETE` triggers non-idempotent side effect** | `DELETE /orders/1` refunds wallet every time it's called | Guard refund with `WHERE status != 'CANCELLED'` inside the same TX |

## 11. Security & Privacy Notes

- **Never derive `Idempotency-Key` from predictable sequential IDs:** Use `crypto.randomUUID()` (122 bits of entropy) so keys are unguessable.
- **Authorization before idempotency replay:** Always authenticate the user and verify `tenant_id` ownership *before* looking up or replaying `idempotency_keys`.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT (order_id, step_name) DO NOTHING` | Cleanest for natural composite keys |
| **MySQL (InnoDB)** | `INSERT IGNORE INTO order_steps ...` | Check `affectedRows === 0`, then `SELECT` |
| **SQLite** | `INSERT OR IGNORE ...` | Same as Postgres for single-node apps |
| **Client State (Browser/Mobile)** | `sessionStorage` or in-memory `Map` keyed by intent + payload hash | Persist in `localStorage` if retries must survive tab reload |
| **MongoDB** | `updateOne({ orderId, stepName }, { $setOnInsert: ... }, { upsert: true })` | Atomic single-document upsert |
| **DynamoDB** | `PutItem` with `ConditionExpression: "attribute_not_exists(pk)"` | Natural composite key `(orderId, stepName)` as `PK` + `SK` |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Client retry on `503` | Mock first `fetch` to return `503`, second `201` | Both requests send the **exact same** `Idempotency-Key` |
| Intent key rotation | Complete `201`, then submit a second order | Second order uses a **new** `Idempotency-Key` |
| `DELETE` twice | Call `DELETE /items/123` twice | First `204`, second `404` (or `204`), 0 rows left |
| Natural key duplicate | Call `recordOrderStep(10, 'PACKED')` twice | First `201`, second `200 { deduplicated: true }` |

## 14. When NOT to Use It

- **Read-only endpoints (`GET`):** Naturally safe and idempotent; do not require `Idempotency-Key`.
- **Append-only telemetry/analytics:** High-volume clickstream events where occasional duplicates are acceptable don't need client-managed idempotency keys.

## 15. Related Patterns

- [Idempotency Keys End-to-End](./00-idempotency-keys-end-to-end.md)
- [Dedupe Windows and Expiry](./02-dedupe-windows-and-expiry.md)
- [Storing and Replaying Responses](./03-storing-and-replaying-responses.md)
- [Race Condition Catalogue](../00-foundations/00-race-condition-catalogue.md)

## 16. Interview Questions

<details>
<summary>1. Why must the client—never the server—generate the `Idempotency-Key`?</summary>
If the server generates the key upon receiving a `POST` request, it cannot distinguish a network retry of an earlier request from a brand-new user request—every retry would be given a fresh key and executed again. Only the client knows that two HTTP calls represent the same single user intent.
</details>

<details>
<summary>2. When is a `PUT` endpoint NOT idempotent in practice?</summary>
When it performs a relative update (e.g., `PUT /counter { increment: 1 }`), lacks a version check against concurrent overwrites, or triggers a non-idempotent side effect (like sending an email) on every call without checking whether state actually changed.
</details>

<details>
<summary>3. When should you use a natural composite unique key instead of an `idempotency_keys` table?</summary>
When the business entity itself has a natural uniqueness invariant—such as `(user_id, course_id)` for course enrollment or `(order_id, step_name)` for workflow steps. Enforcing `UNIQUE (order_id, step_name)` directly on the domain table avoids an extra `idempotency_keys` table and works even across different clients.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Fix a React/JS checkout submit handler that double-charges on slow networks</summary>
A checkout button disables itself while `loading` is true, but if the request times out after 10s, `loading` resets to `false` and the user clicks **Pay** again. Write the client pseudocode that prevents a double charge.

```pseudo
// Bind key to (cartId, cartTotalCents) outside the submit handler
intentKey = getOrCreateIntentKey(cartId, cartTotalCents)

FUNCTION onPayClick()
    setLoading(true)
    TRY
        res = CALL api.post("/payments", { cartId, amount: cartTotalCents }, { "Idempotency-Key": intentKey })
        IF res.status IN [200, 201] THEN
            clearIntentKey(cartId)
            navigateToSuccess(res.body)
        END IF
    CATCH timeoutOrNetworkErr
        // Do NOT clear intentKey! User's next click will reuse the same key.
        showBanner("Network timeout. Click Pay again safely.")
    FINALLY
        setLoading(false)
    END TRY
END FUNCTION
```
</details>

## 18. Summary

- `PUT` (full state replacement) and `DELETE` (by ID) are naturally idempotent per RFC 9110.
- `POST` and `PATCH` require either a **natural composite `UNIQUE` key** or a **client-generated `Idempotency-Key`**.
- Generate the `Idempotency-Key` **once per user intent** (never inside a retry loop and never on the server), and rotate it only after a definitive `2xx` completion or payload change.

## 19. Further Reading

- [RFC 9110: Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2)
- [Google Cloud API Design Guide: Standard Methods](https://cloud.google.com/apis/design/standard_methods)
- [Stripe: Idempotent Requests](https://docs.stripe.com/api/idempotent_requests)

---

**Navigation:** [Previous: Idempotency Keys End-to-End](./00-idempotency-keys-end-to-end.md) | [Section Index](./README.md) | [Next: Dedupe Windows and Expiry](./02-dedupe-windows-and-expiry.md)
