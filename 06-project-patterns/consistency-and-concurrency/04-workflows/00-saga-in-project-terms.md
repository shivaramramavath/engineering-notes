# Saga in Project Terms

> **Intent:** Coordinate multi-step workflows across external APIs or separate services (`ReserveStock -> ChargeCard -> CreateShipment`) using local ACID transactions and reverse-order idempotent compensations instead of distributed 2PC locks.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Idempotency Keys End-to-End](../01-idempotency/00-idempotency-keys-end-to-end.md), [Atomicity vs Isolation vs Idempotency](../00-foundations/01-atomicity-vs-isolation-vs-idempotency.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite, Redis, MongoDB, DynamoDB |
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

A checkout workflow must perform three operations across distinct boundaries:
1. **Reserve inventory** in the Warehouse service / PostgreSQL DB.
2. **Charge the customer's card** via Stripe (external HTTP API).
3. **Create a shipping label** via FedEx/Shippo (external HTTP API).

You cannot wrap Stripe, FedEx, and your PostgreSQL database in a single ACID transaction or Two-Phase Commit (2PC). If step 2 succeeds (card is charged) and step 3 fails (shipping API is down or address is undeliverable), you cannot `ROLLBACK` Stripe—the customer has been charged for an order that cannot ship, or inventory remains locked forever.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: wrapping external HTTP calls inside a DB transaction without durable step state
async function checkoutNaive(db, stripe, shipper, order) {
  await db.query('BEGIN');
  await db.query('UPDATE inventory SET stock = stock - 1 WHERE sku = $1', [order.sku]);
  await stripe.charge(order.cardToken, order.total); // Slow HTTP call inside DB TX!
  await shipper.createLabel(order.address);           // If this throws:
  await db.query('COMMIT');                           // DB rolls back, BUT Stripe charge remains!
}
```

**Why it fails:**
1. **Phantom charge on rollback:** When `shipper.createLabel` throws, `ROLLBACK` restores `inventory.stock` in PostgreSQL, but Stripe already captured the customer's money.
2. **Connection pool exhaustion:** Holding a PostgreSQL transaction open across two external HTTP calls pins the DB connection for seconds.
3. **Crash amnesia:** If the Node.js process restarts after `stripe.charge` succeeds, there is no durable record of which steps completed, making recovery impossible.

## 3. Forces and Constraints

- **No distributed 2PC:** External HTTP APIs (Stripe, Twilio, FedEx) do not speak XA/2PC protocols.
- **Crash durability:** The saga orchestrator must persist step progress (`PENDING -> RESERVED -> CHARGED -> SHIPPED`) in a local ACID database *before* and *after* each external call.
- **Eventual consistency (ACD without global I):** Intermediate states (e.g., stock reserved while card is being charged) are temporarily visible to other transactions.
- **Idempotency everywhere:** Every forward step $T_i$ and compensating action $C_i$ must carry a deterministic `idempotency_key` (`sagaId:stepName`) so crashes and retries never double-charge or double-refund.

## 4. The Pattern

- Run each step $T_1, T_2, \dots, T_n$ as a **local ACID transaction** (or idempotent external call) and durably record step state (`PENDING -> RESERVED -> CHARGED`).
- On failure at step $k$, execute **idempotent compensating actions** ($C_{k-1} \dots C_1$) in reverse order to semantically undo prior committed steps.

```mermaid
flowchart LR
    Start["PENDING"] -->|"T1: ReserveStock"| Res["RESERVED"]
    Res -->|"T2: ChargeCard"| Chg["CHARGED"]
    Chg -->|"T3: CreateShipment"| Done["COMPLETED"]
    Chg -->|"T3 Failed"| C2["C2: RefundCard"]
    C2 -->|"C1: ReleaseStock"| Comp["COMPENSATED"]
    Res -->|"T2 Failed"| C1b["C1: ReleaseStock"]
    C1b --> Comp
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION runCheckoutSaga(sagaStore, inventoryPort, paymentPort, shippingPort, order)
    saga = sagaStore.createOrLoad(order.id)
    completedSteps = []

    TRY
        IF saga.step < 'RESERVED' THEN
            inventoryPort.reserve(order.sku, order.qty, key=saga.id + ":reserve")
            sagaStore.markStep(saga.id, 'RESERVED')
        END IF
        completedSteps.push('RESERVE')

        IF saga.step < 'CHARGED' THEN
            paymentPort.charge(order.userId, order.amount, key=saga.id + ":charge")
            sagaStore.markStep(saga.id, 'CHARGED')
        END IF
        completedSteps.push('CHARGE')

        IF saga.step < 'SHIPPED' THEN
            shippingPort.createLabel(order.address, key=saga.id + ":ship")
            sagaStore.markStep(saga.id, 'COMPLETED')
        END IF
        RETURN sagaStore.load(saga.id)
    CATCH err
        sagaStore.markStep(saga.id, 'COMPENSATING', err.message)
        FOR step IN REVERSE(completedSteps)
            IF step == 'CHARGE' THEN paymentPort.refund(saga.id + ":charge", key=saga.id + ":refund")
            IF step == 'RESERVE' THEN inventoryPort.release(order.sku, order.qty, key=saga.id + ":release")
        END FOR
        sagaStore.markStep(saga.id, 'COMPENSATED')
        THROW err
    END TRY
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export async function runCheckoutSaga(
  { sagaStore, inventory, payments, shipping },
  order
) {
  const saga = await sagaStore.createOrGet({
    sagaId: `checkout:${order.orderId}`,
    initialState: 'PENDING',
    payload: order,
  });

  if (saga.status === 'COMPLETED' || saga.status === 'COMPENSATED') {
    return saga;
  }

  const executed = [];

  try {
    // Step 1: Local or remote inventory reservation
    await inventory.reserve({
      sku: order.sku,
      qty: order.qty,
      idempotencyKey: `${saga.id}:reserve`,
    });
    executed.push('reserve');
    await sagaStore.transition(saga.id, 'RESERVED');

    // Step 2: External payment capture (outside any DB lock!)
    const charge = await payments.charge({
      customerId: order.customerId,
      amountCents: order.amountCents,
      idempotencyKey: `${saga.id}:charge`,
    });
    executed.push({ step: 'charge', chargeId: charge.id });
    await sagaStore.transition(saga.id, 'CHARGED', { chargeId: charge.id });

    // Step 3: External shipment creation
    const shipment = await shipping.createLabel({
      address: order.address,
      idempotencyKey: `${saga.id}:ship`,
    });
    await sagaStore.transition(saga.id, 'COMPLETED', { shipmentId: shipment.id });

    return { sagaId: saga.id, status: 'COMPLETED', shipmentId: shipment.id };
  } catch (err) {
    await sagaStore.transition(saga.id, 'COMPENSATING', { error: err.message });

    // Execute compensations in strict reverse order
    for (const item of [...executed].reverse()) {
      const stepName = typeof item === 'string' ? item : item.step;
      if (stepName === 'charge') {
        await payments.refund({
          chargeId: item.chargeId,
          idempotencyKey: `${saga.id}:refund`,
        });
      } else if (stepName === 'reserve') {
        await inventory.release({
          sku: order.sku,
          qty: order.qty,
          idempotencyKey: `${saga.id}:release`,
        });
      }
    }

    await sagaStore.transition(saga.id, 'COMPENSATED');
    throw err;
  }
}
```

### Step-by-Step Explanation
1. **`sagaStore.createOrGet`** persists a durable saga row keyed by `checkout:${order.orderId}` before any side effects run, making the orchestrator safe to re-invoke after a crash.
2. **No long DB transaction:** Each `sagaStore.transition` is a tiny, independent local ACID commit; external HTTP calls (`payments.charge`, `shipping.createLabel`) run completely outside DB transactions.
3. **Deterministic idempotency keys:** Every forward call and compensation derives its key from `${saga.id}:<step>` so retries never double-charge or double-release.
4. **Reverse-order compensation:** On any failure, `executed` is reversed so `charge` is refunded before `reserve` is released.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant O as Saga Orchestrator
    participant DB as Saga & Inventory DB
    participant P as Payment API
    participant S as Shipping API

    O->>DB: Reserve stock (TX 1) & mark RESERVED
    DB-->>O: OK
    O->>P: Charge card (key=saga:charge)
    P-->>O: 200 OK (charge_99)
    O->>DB: Mark CHARGED (TX 2)
    O->>S: Create label (key=saga:ship)
    S-->>O: 503 Service Unavailable
    Note over O: Step 3 failed -> Compensate in reverse!
    O->>DB: Mark COMPENSATING
    O->>P: Refund charge_99 (key=saga:refund)
    P-->>O: 200 OK
    O->>DB: Release stock (key=saga:release) & mark COMPENSATED
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE sagas (
    id          TEXT PRIMARY KEY,          -- e.g. 'checkout:ord_123'
    status      TEXT NOT NULL CHECK (status IN (
                    'PENDING', 'RESERVED', 'CHARGED',
                    'COMPLETED', 'COMPENSATING', 'COMPENSATED', 'FAILED_COMPENSATION'
                )),
    payload     JSONB NOT NULL,
    context     JSONB NOT NULL DEFAULT '{}'::jsonb,
    version     INTEGER NOT NULL DEFAULT 1,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Index for the reconciliation/recovery job to find stuck sagas
CREATE INDEX idx_sagas_stuck
    ON sagas (updated_at)
    WHERE status IN ('PENDING', 'RESERVED', 'CHARGED', 'COMPENSATING');
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Single DB TX wrapping Stripe + Shipping):**
| Step | Inventory DB | Stripe API | Shipping API | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `BEGIN`, `stock - 1` (uncommitted) | — | — | DB connection pinned |
| 2 | Still pinned | `charge()` → `$50` captured | — | External money moved |
| 3 | Still pinned | — | `createLabel()` → `503 Error` | Throws exception |
| 4 | `ROLLBACK` (`stock` restored) | `$50` **still charged!** | No shipment | **Inconsistent state:** customer charged, no order |

**Fixed (Saga with Local TXs + Reverse Compensation):**
| Step | Saga State | Inventory DB | Stripe API | Shipping API | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `RESERVED` | `stock - 1` committed | — | — | Stock held |
| 2 | `CHARGED` | `stock - 1` | `charge()` → `ch_99` | — | Payment captured |
| 3 | `COMPENSATING` | `stock - 1` | `ch_99` | `503 Error` | Triggers reverse undo |
| 4 | `COMPENSATED` | `stock + 1` committed | `refund(ch_99)` → OK | — | **Consistent:** stock & money restored |

## 9. Round Trips, Locks & Consistency Level

- **Round trips:** 1 local DB commit per state transition (`PENDING -> RESERVED -> CHARGED -> COMPLETED`), zero DB locks held during external HTTP calls.
- **Locking / Isolation:** Each local step runs at `READ COMMITTED` with guarded `WHERE id = $1 AND status = $expected` updates.
- **Consistency model:** **Eventual consistency** across services; **Pivot transaction** (the point of no return, or last compensatable step) determines when forward-only recovery vs compensation applies.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Orchestrator crashes mid-saga** | Saga row stays in `RESERVED` or `COMPENSATING` | A [Timeout & Reconciliation Job](./04-timeouts-and-reconciliation-jobs.md) resumes stuck sagas using their persisted `status` and `context` |
| **Compensation itself fails** | `payments.refund` times out | Retry with exponential backoff; if exhausted, transition to `FAILED_COMPENSATION` and alert/DLQ (never silently swallow!) |
| **Dirty reads between steps** | Customer sees `RESERVED` inventory briefly before compensation | Use explicit status (`PENDING` / `CONFIRMED`) or temporary holds with expiry |
| **Choreography event spaghetti** | 6 services emit/listen to events with no single view of workflow state | Prefer **Orchestration** (explicit saga coordinator) for multi-step business flows |

## 11. Security & Privacy Notes

- **PCI / PII in `sagas.payload`:** Never store raw credit card numbers, CVVs, or full PII in `sagas.payload` JSONB; store only tokenized payment method IDs (`pm_...`) and order references.
- **Authorization:** Only the saga orchestrator or authorized internal worker role should write to `sagas`; never allow client requests to directly set `status = 'COMPLETED'`.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `sagas` table + [Outbox](./01-outbox-and-inbox.md) for async step dispatch | Ideal for orchestrator state + business entity in one TX |
| **MySQL** | Same `sagas` table with `JSON` context column | Use `affectedRows === 1` for guarded status transitions |
| **SQLite** | Local `sagas` table for single-node desktop/edge workflows | Keep external HTTP calls strictly outside `BEGIN IMMEDIATE` |
| **Redis** | Ephemeral cache only—**not** recommended as sole saga log | Volatile memory loss breaks crash recovery |
| **MongoDB** | `sagas` collection with atomic `findOneAndUpdate({ _id, status })` | Good fit for variable step `context` documents |
| **DynamoDB** | `sagas` table + Step Functions or Lambda orchestrator | Use `ConditionExpression` on `status` transitions |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | All 3 steps succeed | Saga ends in `COMPLETED` with `shipmentId` |
| Step 2 failure | `payments.charge` throws `CardDeclined` | `inventory.release` called once; saga ends in `COMPENSATED` |
| Step 3 failure | `shipping.createLabel` throws `503` | `payments.refund` then `inventory.release` called in reverse order; saga ends in `COMPENSATED` |
| Crash & resume | Re-run `runCheckoutSaga` on `COMPLETED` saga | No-op; returns existing `COMPLETED` state without re-charging |

## 14. When NOT to Use It

- **All data lives in one SQL database:** If inventory, orders, and ledger are in the same PostgreSQL cluster, use a single local ACID transaction with [Lock Ordering and Deadlock Avoidance](../02-locking/05-lock-ordering-and-deadlock-avoidance.md) instead of a Saga.
- **Non-compensatable external side effects:** Sending an email or firing a webhook cannot be "undone"—place non-compensatable notifications *after* the pivot step (e.g., via [Outbox and Inbox](./01-outbox-and-inbox.md)).

## 15. Related Patterns

- [Saga Pattern (Abstract Design Pattern)](../../../08-solid-design-patterns/11-distributed-and-cloud-patterns/07-saga-pattern.md)
- [Outbox and Inbox](./01-outbox-and-inbox.md)
- [Compensation and Undo](./02-compensation-and-undo.md)
- [State Machines for Orders and Payments](./03-state-machines-for-orders-and-payments.md)
- [Timeouts and Reconciliation Jobs](./04-timeouts-and-reconciliation-jobs.md)

## 16. Interview Questions

1. **Why can't you use a single PostgreSQL transaction to coordinate inventory, Stripe, and FedEx?**
<details>
<summary>Answer</summary>
External HTTP APIs do not participate in your database's transaction or 2PC protocol. A database `ROLLBACK` cannot undo a committed Stripe charge, and holding a DB transaction open during external network calls exhausts your connection pool.
</details>

2. **What is the difference between Orchestration and Choreography in Sagas?**
<details>
<summary>Answer</summary>
In **Orchestration**, a central coordinator (`runCheckoutSaga`) explicitly tells each service what to do next and handles reverse compensations. In **Choreography**, services react to domain events from a broker without a central controller. Orchestration is easier to debug, test, and reason about for workflows with > 3 steps or complex compensation paths.
</details>

3. **Why must every saga step AND every compensating action be idempotent?**
<details>
<summary>Answer</summary>
If the orchestrator crashes after calling `payments.refund` but before updating the saga row to `COMPENSATED`, the recovery job will re-run the compensation. Without idempotency keys (`${saga.id}:refund`), the customer could be refunded twice.
</details>

## 17. Exercises

1. **Resume from `RESERVED`:** Extend `runCheckoutSaga` so that if a crashed saga is loaded in status `RESERVED`, it skips Step 1 (`inventory.reserve`), resumes at Step 2 (`payments.charge`), and still knows to compensate `reserve` if Step 2 fails.
2. **Pivot step placement:** Suppose `shipping.createLabel` is non-cancellable once created, while `payments.charge` *is* refundable. Which order should the steps run in, and why?

## 18. Summary

- **Local ACID steps:** Never hold DB locks across external API calls.
- **Durable saga log:** Persist step transitions (`PENDING -> RESERVED -> CHARGED -> COMPLETED`) so crashes are recoverable.
- **Reverse-order idempotent compensation:** Undo committed steps $C_{k-1} \dots C_1$ when step $k$ fails.

## 19. Further Reading

- [Microservices.io: Pattern: Saga](https://microservices.io/patterns/data/saga.html)
- [Hector Garcia-Molina & Kenneth Salem: Sagas (1987)](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)

---

**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: Outbox and Inbox](./01-outbox-and-inbox.md)
