# State Machines for Orders and Payments

> **Intent:** Prevent illegal lifecycle transitions (e.g., `REFUNDED -> PAID` or `CANCELLED -> SHIPPED`) by enforcing an explicit transition table and a 1-hit guarded `UPDATE ... WHERE id = :id AND status = :expected_from_status RETURNING *`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Lock-Free Alternatives](../02-locking/04-lock-free-alternatives.md), [Idempotent Webhooks](../01-idempotency/04-idempotent-webhooks.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite, MongoDB, DynamoDB, Client State |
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

In an order/payment system, multiple actors mutate the same `orders` row concurrently:
- The user clicks **Cancel** in the browser (`PENDING -> CANCELLED`).
- Stripe delivers a **PaymentCaptured** webhook (`AUTHORIZED -> PAID`).
- A delayed retry of an earlier **PaymentAuthorized** webhook arrives *after* the order was already `PAID` or `REFUNDED`!
- A background timeout job sweeps expired `PENDING` orders.

Without an explicit state machine enforced at the database write boundary, out-of-order webhooks or concurrent user actions can regress a `PAID` or `REFUNDED` order back to `AUTHORIZED` or `CANCELLED`, causing free shipments, unrecorded refunds, or duplicate fulfillment triggers.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: unconditional status overwrite, or check-then-act in JS
async function handleWebhookNaive(db, orderId, newStatus) {
  const order = await db.queryOne('SELECT status FROM orders WHERE id = $1', [orderId]);
  if (order.status === 'CANCELLED') return; // Stale read!

  // Race window: user cancels right here!
  await db.query('UPDATE orders SET status = $1 WHERE id = $2', [newStatus, orderId]);
}
```

**Why it fails:**
1. **TOCTOU race:** Between `SELECT status` and `UPDATE`, another request can cancel or refund the order; the unconditional `UPDATE` silently overwrites it.
2. **Out-of-order webhook regression:** If `charge.succeeded` (`PAID`) arrives before `payment_intent.created` (`PENDING`) due to network delays, an unguarded `UPDATE` regresses `PAID` back to `PENDING`.

## 3. Forces and Constraints

- **Explicit allowed transitions:** Only declared `(fromStatus -> toStatus)` edges are legal; all others must be rejected.
- **Single-statement enforcement:** The `WHERE status = :expected_from_status` guard must execute atomically inside the `UPDATE` statement itself.
- **Idempotency on duplicate events:** Re-delivering `PaymentCaptured` when the order is already `PAID` should be treated as an idempotent no-op (not a `500` crash), whereas `CANCELLED -> PAID` must trigger an anomaly/refund alert!

## 4. The Pattern

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> AUTHORIZED: PaymentAuthorized
    AUTHORIZED --> PAID: PaymentCaptured
    PENDING --> CANCELLED: Expired / UserCancelled
    PAID --> REFUNDED: RefundCompleted
```

- Enforce every transition via **1-hit guarded `UPDATE`** (`WHERE id = :id AND status = :expected_from_status RETURNING *`).

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
CONSTANT ALLOWED_TRANSITIONS = {
    PENDING:    ['AUTHORIZED', 'CANCELLED'],
    AUTHORIZED: ['PAID', 'CANCELLED'],
    PAID:       ['REFUNDED'],
    CANCELLED:  [],
    REFUNDED:   []
}

FUNCTION transitionOrder(db, orderId, fromStatus, toStatus)
    IF toStatus NOT IN ALLOWED_TRANSITIONS[fromStatus] THEN
        THROW IllegalTransitionError(fromStatus, toStatus)
    END IF

    updated = db.queryOne("
        UPDATE orders
        SET status = $1, updated_at = NOW()
        WHERE id = $2 AND status = $3
        RETURNING *
    ", toStatus, orderId, fromStatus)

    IF updated IS NOT NULL THEN
        RETURN { transitioned: true, order: updated }
    END IF

    // 0 rows updated: inspect current state to distinguish idempotent replay vs conflict
    current = db.queryOne("SELECT id, status FROM orders WHERE id = $1", orderId)
    IF current IS NULL THEN THROW NotFoundError(orderId)
    IF current.status == toStatus THEN RETURN { transitioned: false, alreadyInTargetState: true, order: current }
    THROW ConflictError(current.status, toStatus)
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export const ORDER_TRANSITIONS = Object.freeze({
  PENDING: Object.freeze(['AUTHORIZED', 'CANCELLED']),
  AUTHORIZED: Object.freeze(['PAID', 'CANCELLED']),
  PAID: Object.freeze(['REFUNDED']),
  CANCELLED: Object.freeze([]),
  REFUNDED: Object.freeze([]),
});

export class IllegalTransitionError extends Error {
  constructor(fromStatus, toStatus) {
    super(`Illegal order transition: ${fromStatus} -> ${toStatus}`);
    this.name = 'IllegalTransitionError';
    this.statusCode = 409;
  }
}

export class OrderNotFoundError extends Error {
  constructor(orderId) {
    super(`Order ${orderId} not found`);
    this.name = 'OrderNotFoundError';
    this.statusCode = 404;
  }
}

/**
 * Transitions an order using an explicit transition table + 1-hit guarded SQL UPDATE.
 */
export async function transitionOrderStatus(orderStore, { orderId, fromStatus, toStatus, metadata = {} }) {
  const allowed = ORDER_TRANSITIONS[fromStatus];
  if (!allowed || !allowed.includes(toStatus)) {
    throw new IllegalTransitionError(fromStatus, toStatus);
  }

  const updated = await orderStore.guardedUpdate({
    orderId,
    expectedFromStatus: fromStatus,
    toStatus,
    metadata,
  });

  if (updated) {
    return { transitioned: true, idempotentReplay: false, order: updated };
  }

  // Only hit SELECT on the 0-row path to disambiguate 404 vs idempotent replay vs conflict
  const existing = await orderStore.findById(orderId);
  if (!existing) {
    throw new OrderNotFoundError(orderId);
  }
  if (existing.status === toStatus) {
    return { transitioned: false, idempotentReplay: true, order: existing };
  }

  throw new IllegalTransitionError(existing.status, toStatus);
}
```

### Step-by-Step Explanation
1. **`ORDER_TRANSITIONS`** defines the finite state machine as an immutable adjacency map. Illegal edges (like `REFUNDED -> PAID`) fail immediately before touching the database.
2. **`orderStore.guardedUpdate`** executes `UPDATE orders SET status = $1, updated_at = NOW() WHERE id = $2 AND status = $3 RETURNING *` in 1 atomic round trip.
3. If a row is returned, the caller knows **it won the race** and can safely emit downstream events (e.g., insert into `outbox` inside the same transaction).
4. If `null` is returned, **`findById`** checks whether the order was missing (`404`), already in `toStatus` (safe idempotent replay), or moved to a conflicting state like `CANCELLED` (`409`).

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant User as User (Cancel)
    participant WH as Payment Webhook (Capture)
    participant DB as Database (status=AUTHORIZED)

    par Concurrent Requests
        User->>DB: UPDATE orders SET status='CANCELLED' WHERE id=42 AND status='AUTHORIZED' RETURNING *
        WH->>DB: UPDATE orders SET status='PAID' WHERE id=42 AND status='AUTHORIZED' RETURNING *
    end

    Note over DB: User's UPDATE acquires row lock first
    DB-->>User: 1 row updated (status='CANCELLED')
    Note over DB: WH's UPDATE re-evaluates WHERE status='AUTHORIZED' -> false!
    DB-->>WH: 0 rows updated
    WH->>DB: SELECT status FROM orders WHERE id=42 -> 'CANCELLED'
    Note over WH: Conflict detected! Trigger automatic refund / alert instead of fulfilling.
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE orders (
    id          BIGINT PRIMARY KEY,
    status      TEXT NOT NULL CHECK (status IN (
                    'PENDING', 'AUTHORIZED', 'PAID', 'CANCELLED', 'REFUNDED'
                )),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Optional append-only audit log of every transition
CREATE TABLE order_status_history (
    id           BIGSERIAL PRIMARY KEY,
    order_id     BIGINT NOT NULL REFERENCES orders(id),
    from_status  TEXT NOT NULL,
    to_status    TEXT NOT NULL,
    actor        TEXT NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Unconditional `UPDATE` on Webhook & User Cancel):**
| Step | User Cancel | Payment Webhook (`PAID`) | `orders#42.status` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Reads `AUTHORIZED` | Reads `AUTHORIZED` | `AUTHORIZED` | Both think order is active |
| 2 | `UPDATE SET status='CANCELLED'` | — | `CANCELLED` | User sees "Order Cancelled" |
| 3 | — | `UPDATE SET status='PAID'` | `PAID` | **Ghost fulfillment:** cancelled order ships & charges! |

**Fixed (1-Hit Guarded `UPDATE ... WHERE status = :from`):**
| Step | User Cancel | Payment Webhook (`PAID`) | `orders#42.status` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE status='AUTHORIZED'` | — | `CANCELLED` | User wins (`1 row`) |
| 2 | — | `UPDATE ... WHERE status='AUTHORIZED'` | `CANCELLED` | Webhook gets `0 rows` → detects `CANCELLED` → auto-refunds |

## 9. Round Trips, Locks & Consistency Level

- **Happy path round trips:** **1** single `UPDATE ... WHERE id = $1 AND status = $2 RETURNING *`.
- **Conflict path round trips:** 2 (`UPDATE` returning 0 rows + `SELECT status` to disambiguate).
- **Locking / Isolation:** No explicit `FOR UPDATE` needed; works at `READ COMMITTED`.
- **Observed verification:** PostgreSQL re-evaluates `WHERE status = $2` after any concurrent writer commits, guaranteeing at most one caller ever sees `transitioned: true` for a given state edge.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Webhook `PAID` arrives while order is `CANCELLED`** | User cancelled just before payment captured | On `IllegalTransitionError('CANCELLED', 'PAID')`, trigger an automatic refund or ops alert |
| **Out-of-order `AUTHORIZED` after `PAID`** | `PENDING -> AUTHORIZED` fails with `0` rows because order is already `PAID` | Check `STATUS_RANK`: ignore older-rank webhooks as stale no-ops |
| **Side effect emitted twice** | Caller sends confirmation email even on `idempotentReplay: true` | Only emit side effects/outbox events when `result.transitioned === true`! |

## 11. Security & Privacy Notes

- **Client-supplied `fromStatus`:** Never trust a `fromStatus` sent by a browser; derive `fromStatus` from the server-side command or event handler (`capturePayment` always expects `AUTHORIZED`).
- **Role-based transitions:** Enforce who can trigger which edge (e.g., only an admin or payment webhook can transition `PAID -> REFUNDED`, never a regular user endpoint).

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE orders SET status=$1 WHERE id=$2 AND status=$3 RETURNING *` | Combine with `INSERT INTO order_status_history` in a writable CTE or TX |
| **MySQL** | `UPDATE orders SET status=? WHERE id=? AND status=?` + check `affectedRows === 1` | No `RETURNING` on `UPDATE`; follow with `SELECT` only when needed |
| **SQLite (3.35+)** | `UPDATE orders SET status=? WHERE id=? AND status=? RETURNING *` | Same single-statement atomicity |
| **MongoDB** | `findOneAndUpdate({ _id: id, status: from }, { $set: { status: to } }, { returnDocument: 'after' })` | Atomic per-document |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "#s = :from"` | Throws `ConditionalCheckFailedException` if state doesn't match |
| **Client State** | Explicit reducer / XState machine disabling invalid UI buttons | UI state machine is UX only—server **must** still enforce the guarded `UPDATE` |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Valid transition | `PENDING` → `AUTHORIZED` | `transitioned: true`, DB row is `AUTHORIZED` |
| Illegal edge | `PENDING` → `REFUNDED` | Throws `IllegalTransitionError` before hitting DB |
| Concurrent race | Race `AUTHORIZED -> CANCELLED` and `AUTHORIZED -> PAID` | Exactly 1 returns `transitioned: true`; the other throws `IllegalTransitionError` |
| Idempotent replay | Order is `PAID`; call `AUTHORIZED -> PAID` | Returns `{ transitioned: false, idempotentReplay: true }` |

## 14. When NOT to Use It

- **Free-form / non-lifecycle fields:** Updating a user's display name or bio doesn't have a finite state machine; use [Optimistic Locking (version/ETag)](../02-locking/00-optimistic-vs-pessimistic-decision-guide.md) instead.

## 15. Related Patterns

- [Lock-Free Alternatives](../02-locking/04-lock-free-alternatives.md)
- [Timeouts and Reconciliation Jobs](./04-timeouts-and-reconciliation-jobs.md)
- [Idempotent Webhooks](../01-idempotency/04-idempotent-webhooks.md)
- [Saga in Project Terms](./00-saga-in-project-terms.md)

## 16. Interview Questions

1. **Why is `UPDATE orders SET status = 'PAID' WHERE id = $1 AND status = 'AUTHORIZED' RETURNING *` better than `SELECT status` followed by `UPDATE`?**
<details>
<summary>Answer</summary>
It eliminates the TOCTOU race condition between `SELECT` and `UPDATE` and reduces the happy path from 2+ round trips to 1 atomic database statement. Under concurrent requests, only one caller can match `status = 'AUTHORIZED'` and receive the updated row.
</details>

2. **What should happen if a `PaymentCaptured` webhook arrives for an order that a user just `CANCELLED`?**
<details>
<summary>Answer</summary>
The guarded `UPDATE` returns 0 rows because `status` is `CANCELLED`, not `AUTHORIZED`. The handler must NOT overwrite `CANCELLED` to `PAID`—instead, it detects the conflict and triggers a compensating refund (or flags the order for reconciliation) so the customer is not charged for a cancelled order.
</details>

3. **Why should downstream side effects (like sending a receipt email) only run when `transitioned === true`?**
<details>
<summary>Answer</summary>
If a webhook is delivered twice, the second delivery may see `idempotentReplay: true` (the order is already `PAID`). Gating side effects on `transitioned === true` (and writing to an `outbox` inside the same transaction) guarantees the receipt email is triggered exactly once.
</details>

## 17. Exercises

1. **Audit history in 1 TX:** Wrap `guardedUpdate` and an `INSERT INTO order_status_history` in a single PostgreSQL CTE (`WITH moved AS (UPDATE orders ... RETURNING *) INSERT INTO order_status_history ... SELECT ... FROM moved RETURNING *`).
2. **Webhook rank check:** Add a `STATUS_RANK` map (`PENDING: 1, AUTHORIZED: 2, PAID: 3, REFUNDED: 4`) so an out-of-order `AUTHORIZED` webhook arriving when the order is already `PAID` returns `{ staleIgnored: true }` instead of throwing `409`.

## 18. Summary

- **Model transitions explicitly:** Define an immutable `ALLOWED_TRANSITIONS` map in code and a `CHECK` constraint in SQL.
- **Enforce in 1 hit:** `UPDATE ... WHERE id = :id AND status = :expected_from_status RETURNING *`.
- **Gate side effects:** Only trigger downstream events/emails for the caller that won the transition.

## 19. Further Reading

- [PostgreSQL `UPDATE ... RETURNING` Documentation](https://www.postgresql.org/docs/current/sql-update.html)
- [Stripe: PaymentIntents Lifecycle & Webhooks](https://docs.stripe.com/payments/paymentintents/lifecycle)

---

**Navigation:** [Previous: Compensation and Undo](./02-compensation-and-undo.md) | [Section Index](./README.md) | [Next: Timeouts and Reconciliation Jobs](./04-timeouts-and-reconciliation-jobs.md)
