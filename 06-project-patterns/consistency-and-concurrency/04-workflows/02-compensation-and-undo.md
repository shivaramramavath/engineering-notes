# Compensation and Undo

> **Intent:** Undo committed steps in distributed workflows using new, idempotent, retriable forward business actions (`issueRefund`, `releaseInventory`) rather than impossible database rollbacks.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Saga in Project Terms](./00-saga-in-project-terms.md), [Designing Idempotent Endpoints](../01-idempotency/01-designing-idempotent-endpoints.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite, Redis, MongoDB, DynamoDB |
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

Once a workflow step commits to an external API or a separate microservice (e.g., Stripe captures $120, or Warehouse deducts 2 units of SKU `A`), that change is **permanent and visible**. If a downstream step fails—such as fraud review rejecting the order or a carrier refusing the shipment—you cannot "roll back" history:
- If you issue a naive refund without an idempotency key and the network times out, retrying `issueRefund` can refund the customer **$240** on a $120 charge!
- If you release inventory by blindly running `stock = stock + 2` on every retry, a retried compensation inflates your inventory count.
- If a compensating action fails and you swallow the error, money or inventory is permanently leaked.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: non-idempotent compensation + swallowed failure
async function compensateOrderNaive(paymentApi, inventoryDb, order) {
  try {
    await paymentApi.refund(order.chargeId, order.amount); // No idempotencyKey!
  } catch (err) {
    console.error('Refund failed, continuing anyway', err); // Silent money leak!
  }
  await inventoryDb.query('UPDATE inventory SET stock = stock + $1 WHERE sku = $2', [
    order.qty,
    order.sku,
  ]); // Not idempotent: retrying adds stock twice!
}
```

**Why it fails:**
1. **Double-refund / double-restock:** Neither `paymentApi.refund` nor `stock = stock + qty` is guarded by a compensation ledger or idempotency key.
2. **Swallowed failure:** Catching and logging a failed refund leaves the customer out of pocket with no retry or alert.
3. **Deleted history:** Overwriting or deleting rows to "undo" destroys the financial/audit trail.

## 3. Forces and Constraints

- **Forward append-only ledger:** Compensation is a **new forward business event** (`REFUNDED`, `RELEASED`) recorded alongside the original action—never `DELETE FROM charges`.
- **Mandatory idempotency:** Every compensating action **must** be safe to retry if the orchestrator crashes mid-compensation.
- **Mandatory retriability:** Compensations cannot simply "give up" and roll back; transient failures must retry with backoff, and exhausted retries must land in a durable Dead-Letter Queue (DLQ) / `FAILED_COMPENSATION` alert state.

## 4. The Pattern

- A **compensation** is a new forward business action (e.g., `issueRefund`, `releaseInventory`), not a database rollback.
- Every compensating action **must be idempotent** (safe to retry if the orchestrator crashes mid-compensation) and **retriable** (never fail permanently without alerting/DLQ).

```mermaid
flowchart TD
    Fail["Downstream Step Failed"] --> Log["Record Compensation Intent (PENDING)"]
    Log --> Run["Execute Idempotent Compensation (key = sagaId:comp:step)"]
    Run --> OK{"Succeeded?"}
    OK -- Yes --> Mark["Mark Compensation COMPLETED"]
    OK -- "Transient Error" --> Retry{"Attempts < Max?"}
    Retry -- Yes --> Backoff["Backoff + Jitter & Retry"] --> Run
    Retry -- No --> DLQ["Mark FAILED_COMPENSATION + Page Ops / DLQ"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION executeIdempotentCompensation(compStore, actionName, sagaId, fn)
    compKey = sagaId + ":" + actionName
    record = compStore.insertOrGet(compKey, status='PENDING')
    IF record.status == 'COMPLETED' THEN
        RETURN record.result // Already compensated safely
    END IF

    FOR attempt = 1 TO 3
        TRY
            result = fn(idempotencyKey=compKey)
            compStore.markCompleted(compKey, result)
            RETURN result
        CATCH err
            IF NOT isTransient(err) OR attempt == 3 THEN
                compStore.markFailed(compKey, err.message)
                alertOpsDLQ(compKey, err)
                THROW CompensationFailedError(compKey, err)
            END IF
            sleepWithJitter(attempt)
        END TRY
    END FOR
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export class CompensationFailedError extends Error {
  constructor(compKey, cause) {
    super(`Compensation ${compKey} failed after retries: ${cause.message}`);
    this.name = 'CompensationFailedError';
    this.cause = cause;
  }
}

/**
 * Executes a single compensating action idempotently with bounded retries and DLQ alerting.
 */
export async function runCompensatingAction(
  { compStore, alertQueue },
  { sagaId, stepName, isTransient = () => true, maxAttempts = 3, baseDelayMs = 100 },
  actionFn
) {
  const compKey = `${sagaId}:comp:${stepName}`;

  const existing = await compStore.upsertPending(compKey);
  if (existing.status === 'COMPLETED') {
    return { alreadyCompensated: true, result: existing.result };
  }

  for (let attempt = 1; attempt <= maxAttempts; attempt += 1) {
    try {
      const result = await actionFn({ idempotencyKey: compKey });
      await compStore.markCompleted(compKey, result);
      return { alreadyCompensated: false, result };
    } catch (err) {
      const retryable = isTransient(err) && attempt < maxAttempts;
      if (!retryable) {
        await compStore.markFailed(compKey, err.message);
        await alertQueue.enqueueDeadLetter({ compKey, sagaId, stepName, error: err.message });
        throw new CompensationFailedError(compKey, err);
      }

      const delay = Math.floor(Math.random() * baseDelayMs * 2 ** (attempt - 1));
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}

/**
 * Example idempotent inventory release using a ledger table inside 1 ACID TX.
 */
export async function releaseInventoryIdempotent(txRunner, { sku, qty, idempotencyKey }) {
  return txRunner.withTransaction(async (tx) => {
    const claimed = await tx.queryOne(
      `INSERT INTO inventory_movements (idempotency_key, sku, delta, reason)
       VALUES ($1, $2, $3, 'COMPENSATION_RELEASE')
       ON CONFLICT (idempotency_key) DO NOTHING
       RETURNING id`,
      [idempotencyKey, sku, qty]
    );

    if (!claimed) {
      return { released: false, duplicate: true };
    }

    const updated = await tx.queryOne(
      `UPDATE inventory SET stock = stock + $1 WHERE sku = $2 RETURNING sku, stock`,
      [qty, sku]
    );
    return { released: true, duplicate: false, stock: updated.stock };
  });
}
```

### Step-by-Step Explanation
1. **`compStore.upsertPending(compKey)`** checks whether this exact compensation (`sagaId:comp:stepName`) already completed. If so, it returns immediately without re-executing.
2. **`actionFn({ idempotencyKey: compKey })`** passes the deterministic key to the external API (e.g., Stripe `Idempotency-Key`) or local ledger (`releaseInventoryIdempotent`).
3. **`releaseInventoryIdempotent`** inserts into `inventory_movements` with `ON CONFLICT (idempotency_key) DO NOTHING` in the same transaction as `stock = stock + $1`, guaranteeing retries never double-restock.
4. On exhausted retries or permanent errors, **`alertQueue.enqueueDeadLetter`** ensures ops/reconciliation is alerted instead of silently leaking money.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant Orch as Saga Orchestrator
    participant CS as Compensation Store
    participant Pay as Payment Gateway

    Orch->>CS: upsertPending("ord_9:comp:refund")
    CS-->>Orch: status = PENDING
    Orch->>Pay: POST /refunds (Idempotency-Key: ord_9:comp:refund)
    Pay-->>Orch: 504 Gateway Timeout (but Pay actually processed it!)
    Note over Orch: Transient failure -> Retry with same Idempotency-Key
    Orch->>Pay: POST /refunds (Idempotency-Key: ord_9:comp:refund)
    Pay-->>Orch: 200 OK (replayed original refund)
    Orch->>CS: markCompleted("ord_9:comp:refund")
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE saga_compensations (
    comp_key     TEXT PRIMARY KEY,          -- e.g. 'checkout:ord_9:comp:refund'
    status       TEXT NOT NULL CHECK (status IN ('PENDING', 'COMPLETED', 'FAILED')),
    result       JSONB,
    last_error   TEXT,
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Ledger for idempotent local inventory compensations
CREATE TABLE inventory_movements (
    id               BIGSERIAL PRIMARY KEY,
    idempotency_key  TEXT NOT NULL UNIQUE,
    sku              TEXT NOT NULL,
    delta            INTEGER NOT NULL,
    reason           TEXT NOT NULL,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (`stock = stock + qty` without idempotency key):**
| Step | Action | `inventory.stock` | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | Original reservation (`-2`) | `8` (from `10`) | 2 units held |
| 2 | Compensation runs (`+2`), response lost | `10` | Stock restored, but caller times out |
| 3 | Caller retries compensation (`+2`) | `12` | **Corrupted inventory:** phantom +2 units! |

**Fixed (Idempotent Ledger `inventory_movements` + `saga_compensations`):**
| Step | Action | `inventory_movements` | `inventory.stock` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Reservation (`-2`) | `key='ord9:res'` | `8` | 2 units held |
| 2 | Compensation #1 (`+2`) | `key='ord9:comp:rel'` inserted | `10` | Stock restored |
| 3 | Compensation retry (`+2`) | `ON CONFLICT DO NOTHING` (0 rows) | `10` | **Safe:** stock stays `10` |

## 9. Round Trips, Locks & Consistency Level

- **Round trips:** 1 `upsertPending` + 1 external/local compensation + 1 `markCompleted` (all short, independent commits).
- **Locking / Isolation:** `UNIQUE (idempotency_key)` index lock inside `releaseInventoryIdempotent` prevents concurrent duplicate compensations; safe at `READ COMMITTED`.
- **Observed verification:** Even if two recovery workers trigger the same compensation simultaneously, `ON CONFLICT (idempotency_key) DO NOTHING` ensures only one mutates `inventory.stock`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Compensating before forward step finished** | Forward `reserve` is still in flight when `release` arrives | Check/cancel forward step or use a [State Machine](./03-state-machines-for-orders-and-payments.md) guarding valid transitions |
| **External provider rejects refund (e.g., card expired / disputed)** | Permanent `4xx` error; retrying won't help | Classify `isTransient(err)` as `false`, route immediately to `FAILED` + Ops DLQ for manual/store-credit resolution |
| **Partial refund vs full refund** | Order had coupon or split payment | Pass exact `amountCents` and original `chargeId` in `comp_key` context |

## 11. Security & Privacy Notes

- **Audit trail:** Never delete rows from `payments` or `inventory_movements` to "undo" an operation; append compensating entries (`REFUND`, `COMPENSATION_RELEASE`) so financial audits remain intact.
- **DLQ payload hygiene:** Store error codes and IDs in `alertQueue`, never raw card tokens or customer PII.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT INTO inventory_movements ... ON CONFLICT (idempotency_key) DO NOTHING RETURNING id` | Pair ledger insert + stock update in one TX |
| **MySQL** | `INSERT IGNORE` + `ROW_COUNT()` or `ON DUPLICATE KEY UPDATE` | Verify `ROW_COUNT() = 1` before adding stock |
| **SQLite** | `INSERT OR IGNORE` + `changes()` (or `RETURNING id` in 3.35+) | Single-writer TX |
| **Redis** | `SET comp:<key> 1 NX EX 86400` | Volatile—only use if downstream store also enforces idempotency |
| **MongoDB** | Unique index on `idempotencyKey` in `movements` collection + multi-doc TX | Catch `E11000` duplicate key |
| **DynamoDB** | `TransactWriteItems`: `Put` ledger item (`attribute_not_exists`) + `Update` stock | Atomic all-or-nothing |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Idempotent retry | Call `runCompensatingAction` twice with same `(sagaId, stepName)` | `actionFn` runs once; second call returns `alreadyCompensated: true` |
| Transient failure recovery | Mock `actionFn` throws `503` twice then succeeds | Retries with jitter, marks `COMPLETED`, no DLQ alert |
| Permanent failure DLQ | Mock `actionFn` throws `400` (`isTransient = false`) | Marks `FAILED`, enqueues DLQ alert, throws `CompensationFailedError` |
| Inventory ledger dedupe | Call `releaseInventoryIdempotent` twice with same `idempotencyKey` | Stock increases by `qty` exactly once |

## 14. When NOT to Use It

- **Single-DB transactions:** When all state is in one SQL database, a standard `ROLLBACK` is atomic and free—no compensating actions needed.
- **Irreversible physical/external actions:** Sending an SMS/email cannot be compensated; defer notifications until after the workflow's pivot step succeeds.

## 15. Related Patterns

- [Saga in Project Terms](./00-saga-in-project-terms.md)
- [Designing Idempotent Endpoints](../01-idempotency/01-designing-idempotent-endpoints.md)
- [Timeouts and Reconciliation Jobs](./04-timeouts-and-reconciliation-jobs.md)
- [Outbox and Inbox](./01-outbox-and-inbox.md)

## 16. Interview Questions

1. **Why is a compensation NOT the same as a database rollback?**
<details>
<summary>Answer</summary>
A database rollback erases uncommitted changes before anyone else sees them. A compensation is a **new forward business action** (like issuing a refund or restocking inventory) that runs *after* earlier steps have already committed and become visible, preserving the audit trail.
</details>

2. **What happens if a compensating action fails?**
<details>
<summary>Answer</summary>
You cannot roll back a compensation or silently ignore it—doing so leaks money or inventory. Compensations must be retried with exponential backoff, and if retries are exhausted (or a permanent error occurs), persisted in a `FAILED` state and routed to a Dead-Letter Queue / Ops alert for reconciliation.
</details>

3. **Why must every compensating action be idempotent?**
<details>
<summary>Answer</summary>
Network timeouts or orchestrator crashes can happen *after* the downstream service executed the compensation (e.g., Stripe processed the refund) but *before* the orchestrator recorded completion. Re-running the compensation with the same `idempotency_key` guarantees the customer isn't refunded twice.
</details>

## 17. Exercises

1. **Email after pivot:** Design a 4-step signup/checkout saga where `SendWelcomeEmail` is non-compensatable. Show where it sits relative to `ChargeCard` and `ReserveStock`.
2. **Idempotent refund adapter:** Write a thin adapter around a mock payment gateway that sends `Idempotency-Key: <compKey>` and treats `409 Conflict (already_refunded)` as a successful idempotent compensation.

## 18. Summary

- **Compensations are forward actions:** Append ledger entries (`issueRefund`, `releaseInventory`); never erase history.
- **Idempotent + Retriable:** Always attach deterministic `idempotency_key`s and retry transient errors.
- **Never fail silently:** Route exhausted or permanent compensation failures to a DLQ + alert.

## 19. Further Reading

- [Microsoft Azure Architecture: Compensating Transaction Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction)
- [Stripe API: Idempotent Requests](https://docs.stripe.com/api/idempotent_requests)

---

**Navigation:** [Previous: Outbox and Inbox](./01-outbox-and-inbox.md) | [Section Index](./README.md) | [Next: State Machines for Orders and Payments](./03-state-machines-for-orders-and-payments.md)
