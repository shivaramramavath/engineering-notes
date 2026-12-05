# Optimistic vs Pessimistic Locking Decision Guide

> **Intent:** Choose between optimistic version/ETag checks and pessimistic database row locks based on contention, transaction boundaries, and user interaction span.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Race Condition Catalogue](../00-foundations/00-race-condition-catalogue.md), [Atomicity vs Isolation vs Idempotency](../00-foundations/01-atomicity-vs-isolation-vs-idempotency.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite, Redis, MongoDB, DynamoDB, Client State |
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

Two common workflows both suffer from lost updates when concurrent actors modify the same record:

1. **Multi-request human editing (`GET -> think -> PUT`):** Two support agents open customer ticket `#481` at 10:00 AM. Agent A edits the priority and saves at 10:02; Agent B edits the assignee and saves at 10:03 using the stale state from 10:00. Agent A's priority change is silently overwritten.
2. **High-contention flash-sale checkout:** 500 shoppers attempt to claim the last 3 units of SKU `GPU-5090` within the same second. Optimistic retries cause 497 failed transactions and wasted database CPU, whereas holding a database lock across an HTTP think-time would exhaust the connection pool in seconds.

Picking the wrong locking strategy creates either silent data corruption, connection-pool exhaustion, or a retry storm.

## 2. The Naive Approach (and Why It Fails)

Teams frequently reach for one of two broken extremes:

```js
// Naive 1: Unconditional overwrite across HTTP requests (lost update)
async function saveTicketNaive(db, ticketId, patch) {
  await db.query(
    'UPDATE tickets SET priority = $1, assignee = $2 WHERE id = $3',
    [patch.priority, patch.assignee, ticketId]
  );
}
```

```sql
-- Naive 2: Holding a pessimistic DB lock while waiting on external HTTP/human input
BEGIN;
SELECT * FROM tickets WHERE id = 481 FOR UPDATE;
-- Application now waits 30 seconds for user input or calls a slow third-party API!
-- Connection stays pinned, blocking all other writers and draining the pool.
```

**Why both fail:**
- Unconditional `UPDATE` overwrites concurrent changes with no conflict detection.
- Holding `SELECT ... FOR UPDATE` across network I/O or user think-time pins a database connection and transaction slot, causing lock queues, `deadlock` cascades, and `503 Service Unavailable` pool exhaustion.

## 3. Forces and Constraints

- **Contention profile:** Low-to-moderate contention favors optimistic concurrency control (OCC); hot rows (flash sales, ledger balances) favor pessimistic locking or atomic single-statement updates.
- **Transaction boundary:** A database lock can only live inside a short-lived local transaction (< 50 ms), never across HTTP `GET -> edit -> PUT` think-time.
- **Failure semantics:** Optimistic locking surfaces `409 Conflict` / `412 Precondition Failed` to callers; pessimistic locking serializes callers up to `lock_timeout` and risks deadlocks (`40P01`).
- **Throughput vs fairness:** Under extreme contention, OCC wastes work on rolled-back attempts; pessimistic queuing serializes access cleanly if transactions are brief.

## 4. The Pattern

Use a structured decision matrix to select **Optimistic (`version` / `ETag`)** when spanning user think-time or experiencing low contention, and **Pessimistic (`SELECT ... FOR UPDATE`)** only inside short, bounded local transactions on hot records.

| Dimension | Optimistic (`version` / `ETag`) | Pessimistic (`SELECT ... FOR UPDATE`) |
| :--- | :--- | :--- |
| **Contention** | Low–Moderate | High (hot inventory, seat holds) |
| **Across HTTP `GET -> edit -> PUT`** | **Yes** (`If-Match` / `version`) | **Never** hold DB locks across HTTP requests! |
| **Failure Mode** | `409`/`412` conflict → retry or merge | Lock wait timeouts / deadlocks |

```mermaid
flowchart TD
    Start["Concurrent write to shared entity"] --> Span{"Spans HTTP think-time or external I/O?"}
    Span -- Yes --> Opt["Use Optimistic Locking (version / ETag + If-Match)"]
    Span -- No --> Hot{"High contention on same row?"}
    Hot -- No --> OptOrAtomic["Use Optimistic CAS or 1-statement atomic SQL"]
    Hot -- Yes --> Pess["Use Pessimistic Row Lock (SELECT ... FOR UPDATE) inside short TX"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE TicketRepository
    FUNCTION updateWithVersion(id, expectedVersion, patch) RETURNS UpdatedRow OR Conflict
    FUNCTION lockAndDebitAccount(id, amount) RETURNS NewBalance OR InsufficientFunds
END INTERFACE

FUNCTION updateTicketOptimistic(repo, ticketId, ifMatchVersion, patch)
    result = repo.updateWithVersion(ticketId, ifMatchVersion, patch)
    IF result IS Conflict THEN
        RETURN HTTP_412_PRECONDITION_FAILED
    END IF
    RETURN HTTP_200_OK(result)
END FUNCTION

FUNCTION debitAccountPessimistic(txManager, accountId, amount)
    RETURN txManager.runInShortTransaction(tx =>
        row = tx.selectForUpdate(accountId)
        IF row.balance < amount THEN
            THROW InsufficientFunds
        END IF
        RETURN tx.updateBalance(accountId, row.balance - amount)
    )
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export class ConflictError extends Error {
  constructor(message = 'Version mismatch: resource was modified concurrently') {
    super(message);
    this.name = 'ConflictError';
    this.statusCode = 412;
  }
}

export class InsufficientFundsError extends Error {
  constructor(message = 'Insufficient balance') {
    super(message);
    this.name = 'InsufficientFundsError';
    this.statusCode = 422;
  }
}

/**
 * Optimistic path: safe across HTTP GET -> edit -> PUT think-time.
 */
export async function updateTicketOptimistic(ticketStore, { ticketId, expectedVersion, patch }) {
  if (!Number.isInteger(expectedVersion) || expectedVersion < 1) {
    throw new Error('Valid positive integer expectedVersion (If-Match) is required');
  }

  const updated = await ticketStore.compareAndSwap({
    ticketId,
    expectedVersion,
    patch,
  });

  if (!updated) {
    throw new ConflictError(`Ticket ${ticketId} is no longer at version ${expectedVersion}`);
  }

  return updated;
}

/**
 * Pessimistic path: strictly bounded inside a short DB transaction.
 */
export async function debitWalletPessimistic(txRunner, { accountId, amount }) {
  if (amount <= 0) throw new Error('Debit amount must be positive');

  return txRunner.withTransaction({ lockTimeoutMs: 1500 }, async (tx) => {
    const account = await tx.selectAccountForUpdate(accountId);
    if (!account) throw new Error(`Account ${accountId} not found`);
    if (account.balance < amount) throw new InsufficientFundsError();

    return tx.setBalance(accountId, account.balance - amount);
  });
}
```

### Step-by-Step Explanation
1. **`updateTicketOptimistic`** validates that the caller supplied an integer `expectedVersion` (typically parsed from an HTTP `If-Match: "3"` header).
2. **`ticketStore.compareAndSwap`** executes a single atomic `UPDATE ... WHERE id = $1 AND version = $2 RETURNING *`. No row lock is held while the user edits in the browser.
3. If zero rows are returned, **`ConflictError` (HTTP `412`)** is thrown so the client can fetch the latest state and merge or re-submit.
4. **`debitWalletPessimistic`** wraps the read-check-write inside `txRunner.withTransaction` with an explicit `lockTimeoutMs: 1500` so a congested hot row fails fast instead of stalling worker threads.
5. **`selectAccountForUpdate`** acquires the row lock only for the sub-millisecond duration of the balance check and update, releasing it immediately on `COMMIT`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant A as Agent A (Browser)
    participant B as Agent B (Browser)
    participant API as API Server
    participant DB as Database

    A->>API: GET /tickets/481
    API->>DB: SELECT * FROM tickets WHERE id = 481
    DB-->>API: { priority: "low", version: 5 }
    API-->>A: 200 OK (ETag: "5")

    B->>API: GET /tickets/481
    API->>DB: SELECT * FROM tickets WHERE id = 481
    DB-->>API: { priority: "low", version: 5 }
    API-->>B: 200 OK (ETag: "5")

    A->>API: PUT /tickets/481 (If-Match: "5", priority: "high")
    API->>DB: UPDATE tickets SET priority='high', version=6 WHERE id=481 AND version=5
    DB-->>API: 1 row updated (version=6)
    API-->>A: 200 OK (ETag: "6")

    B->>API: PUT /tickets/481 (If-Match: "5", assignee: "bob")
    API->>DB: UPDATE tickets SET assignee='bob', version=6 WHERE id=481 AND version=5
    DB-->>API: 0 rows updated
    API-->>B: 412 Precondition Failed
```

## 7. Data Model & Constraints Required

```sql
-- Optimistic locking table: integer version column bumped on every write
CREATE TABLE tickets (
    id          BIGINT PRIMARY KEY,
    priority    TEXT NOT NULL,
    assignee    TEXT,
    version     INTEGER NOT NULL DEFAULT 1,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Optimistic CAS statement
UPDATE tickets
SET priority = $1,
    version = version + 1,
    updated_at = NOW()
WHERE id = $2
  AND version = $3
RETURNING *;

-- Pessimistic locking table: bounded short-TX usage
CREATE TABLE wallets (
    account_id  BIGINT PRIMARY KEY,
    balance     BIGINT NOT NULL CHECK (balance >= 0)
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Unconditional `UPDATE` across HTTP edits):**
| Step | Agent A | Agent B | DB State (`tickets#481`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `GET` ticket | — | `priority='low', assignee=NULL` | Reads initial state |
| 2 | — | `GET` ticket | `priority='low', assignee=NULL` | Reads initial state |
| 3 | `PUT priority='high'` | — | `priority='high', assignee=NULL` | Saved |
| 4 | — | `PUT assignee='bob', priority='low'` | `priority='low', assignee='bob'` | **Lost update:** A's priority wiped |

**Fixed (Optimistic `version` CAS):**
| Step | Agent A | Agent B | DB State (`tickets#481`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `GET` (`version=5`) | `GET` (`version=5`) | `priority='low', version=5` | Both hold `ETag: "5"` |
| 2 | `PUT` (`If-Match: 5`) | — | `priority='high', version=6` | `200 OK`, version bumped |
| 3 | — | `PUT` (`If-Match: 5`) | `priority='high', version=6` | `0 rows` matched → `412` |
| 4 | — | `GET` (`version=6`) & retry | `priority='high', assignee='bob', version=7` | Both edits preserved |

## 9. Round Trips, Locks & Consistency Level

- **Optimistic round trips:** 1 `UPDATE ... WHERE version = $v` on write (plus the initial `SELECT` when loading the form).
- **Pessimistic round trips:** 3–4 within one transaction (`BEGIN`, `SELECT ... FOR UPDATE`, `UPDATE`, `COMMIT`).
- **Locking / Isolation:** Optimistic works safely even at `READ COMMITTED` because the `UPDATE` statement acquires a brief row lock and re-evaluates `WHERE version = $v` against the latest committed row. Pessimistic `SELECT ... FOR UPDATE` acquires an exclusive row lock until `COMMIT`/`ROLLBACK`.
- **Observed verification:** PostgreSQL `READ COMMITTED` re-evaluates `WHERE` predicates after waiting for a concurrent writer to commit, guaranteeing that two concurrent `WHERE version = 5` updates never both succeed.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client omits `If-Match`** | Server cannot detect stale state; silent overwrite | Reject `PUT`/`PATCH` with `428 Precondition Required` |
| **Deleted row vs stale version** | Both return `0` rows from `UPDATE ... WHERE id=$1 AND version=$2` | Distinguish `404` vs `412` with a secondary `EXISTS` check on `0` rows |
| **Pessimistic lock timeout** | High contention exceeds `lock_timeout` | Return `409` or `503` with `Retry-After` jitter; never wait unboundedly |
| **External API inside TX** | Payment gateway stall pins DB connection | Move HTTP call outside TX; use [Saga](./../04-workflows/00-saga-in-project-terms.md) or [Outbox](./../04-workflows/01-outbox-and-inbox.md) |
| **ABA on non-monotonic token** | Using `updated_at` timestamp at 1-second resolution misses two writes in the same second | Always use a strictly monotonic integer `version` column |

## 11. Security & Privacy Notes

- **ETag / version leakage:** Sequential `version` integers reveal edit frequency on a resource; if that is sensitive, HMAC-sign or hash `(id, version)` into an opaque `ETag` while keeping the integer `version` internal.
- **Authorization before version check:** Always verify tenant/user ownership in the `WHERE` clause (`WHERE id = $1 AND tenant_id = $2 AND version = $3`) so an unauthorized caller cannot probe whether a resource exists or what version it is on via `404` vs `412`.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | Optimistic: `WHERE version = $v`; Pessimistic: `SELECT ... FOR UPDATE` | Set `SET LOCAL lock_timeout = '1500ms'` on pessimistic TXs |
| **MySQL (InnoDB)** | Same SQL; `innodb_lock_wait_timeout` controls wait | `SELECT ... FOR UPDATE` can lock gap ranges under `REPEATABLE READ` |
| **SQLite** | Optimistic `WHERE version = ?`; Pessimistic `BEGIN IMMEDIATE` | Single-writer database lock; keep write transactions tiny |
| **Redis** | Optimistic: `WATCH key` + `MULTI/EXEC` | `EXEC` returns `nil` on concurrent modification; retry loop required |
| **MongoDB** | `findOneAndUpdate({ _id, version }, { $set: ..., $inc: { version: 1 } })` | No native multi-row pessimistic lock outside multi-doc transactions |
| **DynamoDB** | `ConditionExpression: "version = :v"` with `UpdateItem` | Returns `ConditionalCheckFailedException`; no pessimistic row locks |
| **Client State** | Store `etag` / `version` in form state; send `If-Match` header | On `412`, show a diff/merge modal rather than wiping user input |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path optimistic | Update with matching `version = 1` | `200 OK`, returned row has `version = 2` |
| Concurrent stale edit | Two requests both send `version = 1` | First gets `200 OK`; second gets `412 Precondition Failed` |
| Missing `If-Match` | Send `PUT` without `If-Match` | `428 Precondition Required` |
| Pessimistic lock timeout | TX1 holds `FOR UPDATE` > `lock_timeout`; TX2 attempts `FOR UPDATE` | TX2 fails cleanly with lock-timeout error (`55P03`), pool stays healthy |
| Non-existent record | `PUT` for deleted `id` with `version = 1` | `404 Not Found` (not `412`) |

## 14. When NOT to Use It

- **Append-only / commutative operations:** For counters, stock decrements, or idempotent inserts, a 1-statement atomic SQL update (`SET stock = stock - 1 WHERE stock >= 1`) avoids both version-retry loops and explicit `FOR UPDATE` locks. See [Lock-Free Alternatives](./04-lock-free-alternatives.md).
- **Cross-service workflows:** Neither optimistic `version` nor a single DB row lock can coordinate an external payment gateway and an inventory database; use [Saga in Project Terms](../04-workflows/00-saga-in-project-terms.md).

## 15. Related Patterns

- [Row and Advisory Locks](./01-row-and-advisory-locks.md)
- [Lock-Free Alternatives](./04-lock-free-alternatives.md)
- [Lock Ordering and Deadlock Avoidance](./05-lock-ordering-and-deadlock-avoidance.md)
- [Race Condition Catalogue](../00-foundations/00-race-condition-catalogue.md)

## 16. Interview Questions

1. **Why must you never hold `SELECT ... FOR UPDATE` across an HTTP `GET -> edit -> PUT` flow?**
<details>
<summary>Answer</summary>
HTTP requests are stateless and user think-time is unbounded (seconds to hours). Holding a database transaction and row lock open across requests pins a limited DB connection pool slot, blocks concurrent readers/writers depending on lock mode, and causes cascading timeouts if the user closes their browser tab. Use optimistic `version` / `ETag` (`If-Match`) instead.
</details>

2. **Under `READ COMMITTED` isolation, why is `UPDATE items SET version = version + 1 WHERE id = $1 AND version = $2` still safe against lost updates?**
<details>
<summary>Answer</summary>
In PostgreSQL and MySQL `READ COMMITTED`, if Transaction B tries to `UPDATE` a row currently locked by uncommitted Transaction A, B waits for A to commit or roll back. Once A commits `version = 6`, B re-evaluates its `WHERE version = 5` predicate against the newly committed row, finds it false, and updates 0 rows.
</details>

3. **When does optimistic locking perform worse than pessimistic locking?**
<details>
<summary>Answer</summary>
Under high contention on a single hot row (e.g., 200 concurrent threads updating the same inventory SKU or ledger balance), optimistic locking causes most threads to read, compute, fail the `WHERE version = $v` check, and retry—wasting CPU and creating a retry storm. Pessimistic `SELECT ... FOR UPDATE` (or an atomic `UPDATE ... WHERE stock >= qty`) serializes access without wasted rollbacks.
</details>

## 17. Exercises

1. **Distinguish `404` vs `412`:** Modify `updateTicketOptimistic` so that when `compareAndSwap` returns `null`, it checks whether the ticket exists and throws `NotFoundError (404)` vs `ConflictError (412)`.
2. **Bounded retry helper:** Write a `withOptimisticRetry(fn, maxAttempts = 3)` wrapper with exponential backoff + jitter for internal background jobs (where no human is editing).

## 18. Summary

- **Optimistic (`version` / `ETag`):** Default choice for low contention and mandatory for human `GET -> edit -> PUT` flows.
- **Pessimistic (`SELECT ... FOR UPDATE`):** Reserved for high-contention hot rows inside strictly short, bounded local transactions.
- **Always enforce `lock_timeout`** on pessimistic transactions and **`If-Match` / `412`** on optimistic HTTP endpoints.

## 19. Further Reading

- [PostgreSQL Explicit Locking Documentation](https://www.postgresql.org/docs/current/explicit-locking.html)
- [MDN: HTTP `If-Match` Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/If-Match)
- [Martin Fowler: Optimistic Offline Lock](https://martinfowler.com/eaaCatalog/optimisticOfflineLock.html)

---

**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: Row and Advisory Locks](./01-row-and-advisory-locks.md)
