# When NOT to Defer

> **Intent:** Enforce a strict architectural boundary: never use Redis write-behind for money, inventory, permissions, session revocations, or compliance audit logs—use synchronous ACID commits (plus Transactional Outbox for downstream work).

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Non-Urgent Database Updates via Redis](./00-non-urgent-database-updates-via-redis.md), [Enqueue via Outbox](../01-queues-and-workers/00-enqueue-via-outbox.md) |
| **Datastores** | Primary SQL DB (PostgreSQL / MySQL / SQLite), Outbox |
| **Estimated Time** | 15–20 min |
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
After seeing how fast Redis write-behind makes `views` and `last_seen_at`, teams are often tempted to defer *all* writes to Redis: "Let's decrement `inventory.stock` in Redis and flush to Postgres every 5 seconds!" or "Let's buffer audit logs / balance transfers in Redis!"

This causes catastrophic business bugs:
- **Overselling & negative balances:** Two users read stale SQL stock (`1` left) or Redis drops 3 seconds of decrements on failover, selling the same concert seat twice.
- **Security bypasses:** Deferring a password change, permission revocation, or session logout means a revoked attacker retains access during the flush window—or permanently if the Redis node restarts.
- **Compliance violations:** Missing audit log entries invalidate SOC2/PCI-DSS trails.

## 2. The Naive Approach (and Why It Fails)
```js
// NAIVE: Deferring inventory reservation to Redis write-behind
export async function reserveSeatNaive(redis, seatId, userId) {
  const remaining = await redis.decr(`seat_stock:${seatId}`);
  if (remaining < 0) {
    await redis.incr(`seat_stock:${seatId}`);
    throw new Error("Sold out");
  }
  // Buffered for async SQL flush — crash or eviction loses the reservation!
  await redis.hSet("pending_reservations", seatId, userId);
  return { status: "reserved" };
}
```
**Why it fails:**
- **Volatile source of truth:** If Redis restarts, fails over to a lagging replica, or evicts keys under memory pressure (`allkeys-lru`), the reservation disappears even though the user already received `{ status: "reserved" }`.
- **Split-brain with SQL:** Any query joining `seats` and `orders` in SQL sees stale stock until the worker flushes.

## 3. Forces and Constraints
- **Zero RPO for critical invariants:** Financial balances, inventory, seat reservations, auth/permissions, and compliance audit logs require `RPO = 0`—once the API returns `200 OK`, the state must survive any single-node crash.
- **Atomic constraint enforcement:** Overdrafts and overselling must be prevented by the primary database (`CHECK (stock >= 0)`, `UNIQUE` constraints, conditional `UPDATE`).
- **Async side effects without data loss:** Downstream work (sending a receipt email, updating search indexes) *can* be deferred, but only via a **Transactional Outbox** committed in the same ACID transaction as the primary mutation.

## 4. The Pattern
Classify every mutation before designing its write path:
- **Never Defer (Synchronous ACID Commit):** Financial balances, payments, invoices, inventory/seat reservations, password changes, permission grants/revocations, session revocations, and compliance audit logs. Execute in **one atomic SQL transaction** (plus Outbox insert if downstream async work is needed).
- **Safe to Defer (Write-Behind):** Telemetry, `last_seen_at`, view counts, non-critical activity feeds.

```mermaid
flowchart TD
    Write["Incoming Mutation"] --> Check{"Money, Inventory, Auth, or Audit Log?"}
    Check -->|"YES (Zero RPO)"| SyncTX["Synchronous ACID SQL TX + Outbox"]
    Check -->|"NO (Tolerates Lag/Loss)"| WriteBehind["Redis Write-Behind Buffer"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
FUNCTION reserveInventorySafely(txRunner, itemId, qty, userId)
    RETURN CALL txRunner.inTransaction(FUNCTION(tx)
        // Atomic conditional update enforced by primary SQL DB
        updated = CALL tx.queryOne(
            "UPDATE inventory SET stock = stock - ? WHERE id = ? AND stock >= ? RETURNING stock",
            qty, itemId, qty
        )
        IF updated IS NULL THEN
            THROW ConflictError("Insufficient stock")
        END IF

        CALL tx.insert("reservations", { itemId, userId, qty })
        // Downstream email/webhook goes to Outbox in the SAME transaction
        CALL tx.insert("outbox", { event: "inventory.reserved", itemId, userId, qty })
        RETURN updated
    END FUNCTION)
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Synchronous ACID commit + Outbox for non-deferrable invariants (ES2024+)
export class CriticalMutationService {
  #txRunner;

  constructor({ txRunner }) {
    this.#txRunner = txRunner;
  }

  async reserveStock({ itemId, userId, qty }) {
    if (!Number.isInteger(qty) || qty <= 0) {
      throw new Error("Quantity must be a positive integer");
    }

    return this.#txRunner.inTransaction(async (tx) => {
      // Single atomic conditional update: no check-then-act, no Redis write-behind
      const updated = await tx.queryOne(
        `UPDATE inventory
         SET    stock = stock - $1
         WHERE  id = $2 AND stock >= $1
         RETURNING id, stock`,
        [qty, itemId, qty]
      );

      if (!updated) {
        const err = new Error("Insufficient stock");
        err.code = "INSUFFICIENT_STOCK";
        throw err;
      }

      await tx.execute(
        `INSERT INTO reservations (item_id, user_id, qty) VALUES ($1, $2, $3)`,
        [itemId, userId, qty]
      );

      // Enqueue downstream receipt/notification inside the same ACID commit
      await tx.execute(
        `INSERT INTO outbox (event_type, payload) VALUES ($1, $2)`,
        ["inventory.reserved", JSON.stringify({ itemId, userId, qty })]
      );

      return { itemId: updated.id, remainingStock: updated.stock };
    });
  }
}
```

### Step-by-Step Explanation
1. **Input validation** rejects non-positive `qty` before opening a transaction.
2. **Single-statement conditional `UPDATE ... WHERE stock >= $1 RETURNING`** atomically checks and decrements inventory inside PostgreSQL/SQLite, eliminating check-then-act races.
3. **Reservation + Outbox in the same transaction** guarantees that if the HTTP request returns `200 OK`, the stock decrement, reservation record, and downstream notification event are all durably committed together.
4. **No Redis write-behind** is involved on the critical path; if Redis is down, reservations still succeed safely.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Server
    participant DB as Primary SQL DB
    participant OB as Outbox Worker

    C->>API: POST /reserve (item=5, qty=1)
    API->>DB: BEGIN
    API->>DB: UPDATE inventory SET stock = stock - 1 WHERE id=5 AND stock >= 1 RETURNING stock
    DB-->>API: { stock: 0 }
    API->>DB: INSERT INTO reservations ...
    API->>DB: INSERT INTO outbox ('inventory.reserved', ...)
    API->>DB: COMMIT
    DB-->>API: Committed (Durable!)
    API-->>C: 200 OK { remainingStock: 0 }

    Note over OB,DB: Async, zero data loss
    OB->>DB: Poll outbox -> send confirmation email
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE inventory (
    id    BIGINT PRIMARY KEY,
    stock INTEGER NOT NULL CHECK (stock >= 0) -- Hard invariant at DB layer
);

CREATE TABLE reservations (
    id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    item_id    BIGINT NOT NULL REFERENCES inventory(id),
    user_id    BIGINT NOT NULL,
    qty        INTEGER NOT NULL CHECK (qty > 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE outbox (
    id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_type   TEXT NOT NULL,
    payload      TEXT NOT NULL,
    processed_at TIMESTAMPTZ
);
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Redis Write-Behind for Stock = 1):**
| Step | User A | User B | Redis `stock` | SQL `inventory.stock` | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `DECR` -> `0` (Reserved!) | — | `0` | `1` (not flushed yet) | User A gets 200 OK |
| 2 | — | Redis restarts! Reloads `1` from SQL | `1` | `1` | Buffered reservation lost! |
| 3 | — | `DECR` -> `0` (Reserved!) | `0` | `1` | **Oversold!** Both Users A and B think they own the last seat |

**Fixed (Synchronous ACID `UPDATE ... WHERE stock >= 1`):**
| Step | User A | User B | SQL `inventory.stock` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE stock >= 1` | Waits on row lock | `1 -> 0` (committed) | User A gets 200 OK; durable in WAL |
| 2 | — | `UPDATE ... WHERE stock >= 1` | `0` (0 rows matched) | User B gets `409 Conflict` ("Insufficient stock") |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 2 Redis calls (broken durability).
- **Fixed round trips:** 1 SQL transaction (3 statements pipelined or 1 CTE/stored procedure) with `READ COMMITTED` + row-level exclusive lock on `inventory(id)` during the `UPDATE`.
- **Consistency:** Strict ACID serializability on the single `inventory` row; `RPO = 0`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client retries `POST /reserve` after timeout** | Without idempotency, the same user reserves twice! | Require an `Idempotency-Key` column with a `UNIQUE` index on `reservations` inside the same TX. |
| **Downstream email/webhook fails** | User's reservation is still durably saved; Outbox worker retries the email safely. | Never roll back a committed reservation because an email provider timed out. |
| **Audit log insertion omitted on error path** | Compliance gap on failed auth attempts. | For security audit logs (e.g., failed login/permission denied), commit the audit row in an independent synchronous TX. |

## 11. Security & Privacy Notes
- **Permission & session revocations:** When an admin revokes a user's role or a user clicks "Log out all devices," the revocation must be committed synchronously (and any cached permission/session key in Redis must be `DEL`eted immediately, never deferred).
- **Password changes:** Must synchronously update `password_hash` and `token_version` in the primary DB so old sessions are invalidated immediately.

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE ... WHERE stock >= $1 RETURNING stock` + `outbox` in same TX | `CHECK (stock >= 0)` acts as a second safety net. |
| **MySQL** | `UPDATE inventory SET stock = stock - ? WHERE id = ? AND stock >= ?` + check `affectedRows === 1` | MySQL lacks `RETURNING` on `UPDATE`; check `affectedRows`. |
| **SQLite** | `BEGIN IMMEDIATE; UPDATE ... WHERE stock >= ? RETURNING stock; INSERT ...; COMMIT;` | Use `BEGIN IMMEDIATE` to acquire the write lock upfront. |
| **Redis** | **Do not use as source of truth** for money/inventory/auth | Only use Redis as a read-through cache or rate-limiter alongside ACID SQL. |
| **MongoDB** | `findOneAndUpdate({ _id: itemId, stock: { $gte: qty } }, { $inc: { stock: -qty } })` inside a multi-doc session if inserting `outbox` | Requires a replica set for multi-document ACID transactions. |
| **DynamoDB** | `TransactWriteItems` with `Update` (`ConditionExpression: "stock >= :qty"`) + `Put` (`reservations` + `outbox`) | Max 100 items per transaction; costs 2x WCU. |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| **Last item race** | `stock = 1`; fire 10 concurrent `reserveStock` calls. | Exactly 1 succeeds; 9 throw `INSUFFICIENT_STOCK`; `stock === 0`. |
| **DB crash after commit** | Simulate process kill immediately after `COMMIT`. | Reservation and `outbox` row both exist on restart. |
| **Negative quantity** | Pass `qty = -5`. | Rejected immediately before opening a transaction. |

## 14. When NOT to Use It
- **High-frequency telemetry (`views`, `last_seen_at`):** Requiring synchronous ACID commits for every page view needlessly bottlenecks your DB; use [Non-Urgent Database Updates via Redis](./00-non-urgent-database-updates-via-redis.md) instead.

## 15. Related Patterns
- [Enqueue via Outbox](../01-queues-and-workers/00-enqueue-via-outbox.md) — How to defer downstream side effects safely after an ACID commit.
- [Non-Urgent Database Updates via Redis](./00-non-urgent-database-updates-via-redis.md) — When write-behind *is* appropriate.
- [Cache as Source of Truth](../../anti-patterns-and-decisions/09-cache-as-source-of-truth.md) — Why volatile caches must never hold authoritative state.
- [Dual Writes](../../anti-patterns-and-decisions/02-dual-writes.md) — Why DB + Redis/Queue without Outbox causes split-brain.

## 16. Interview Questions
<details>
<summary>1. Give four categories of data that must NEVER use Redis write-behind.</summary>
1) Financial balances, payments, and invoices; 2) Inventory and seat reservations; 3) Password changes, permission grants, and session revocations; 4) Compliance audit logs. All four require synchronous ACID commits.
</details>

<details>
<summary>2. How do you keep an API fast if a critical mutation also needs to send an email or update Elasticsearch?</summary>
Commit the primary mutation AND an `outbox` row inside the **same** synchronous ACID SQL transaction, then return `200 OK` to the client. A separate Outbox worker asynchronously delivers the email or updates Elasticsearch with at-least-once guarantees.
</details>

<details>
<summary>3. Why isn't Redis AOF (`appendfsync always`) enough to replace SQL ACID for payments?</summary>
Even with `appendfsync always`, Redis lacks multi-entity relational foreign keys, rich SQL `CHECK` constraints, and multi-row ACID rollback semantics, and Redis replication is asynchronous by default (so a primary failover can still drop acknowledged writes).
</details>

## 17. Exercises
<details>
<summary>Exercise 1: Classify 6 operations into "Synchronous ACID" vs "Redis Write-Behind"</summary>
```text
1. User clicks "Revoke API Key"         -> Synchronous ACID (+ immediate Redis cache DEL)
2. User views a blog post               -> Redis Write-Behind
3. User transfers $50 to another user   -> Synchronous ACID (+ Outbox for receipt)
4. User updates typing indicator        -> Redis Ephemeral / Debounced
5. Admin exports compliance audit log   -> Synchronous ACID (written synchronously at event time)
6. User scrolls to 60% of an article    -> Redis Write-Behind (Coalesced)
```
</details>

## 18. Summary
- **Never defer** financial balances, inventory/seat reservations, auth/permission/session revocations, or compliance audit logs.
- Enforce critical invariants with **synchronous ACID commits** and database constraints (`CHECK`, `UNIQUE`, conditional `UPDATE`).
- Use the **Transactional Outbox** pattern when a critical synchronous commit must trigger asynchronous downstream side effects.

## 19. Further Reading
- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [Microservices.io: Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)

---

**Navigation:** [Previous: Reconciliation and Acceptable Loss](./03-reconciliation-and-acceptable-loss.md) | [Section Index](./README.md) | [Next: —](—)
