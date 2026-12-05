# Row and Advisory Locks

> **Intent:** Serialize concurrent database mutations using `SELECT ... FOR UPDATE` (`NOWAIT` / `SKIP LOCKED`) on existing rows or `pg_advisory_xact_lock` when no target row exists yet.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Optimistic vs Pessimistic Locking Decision Guide](./00-optimistic-vs-pessimistic-decision-guide.md), [Atomicity vs Isolation vs Idempotency](../00-foundations/01-atomicity-vs-isolation-vs-idempotency.md) |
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

Two distinct database coordination problems cannot be solved by simple `WHERE` predicates alone:

1. **Multi-worker job claiming & hot-row updates:** Ten background workers poll a `jobs` table simultaneously. Without row-level locking, multiple workers select and process the same `PENDING` job, sending duplicate emails or double-charging cards. If they use plain `FOR UPDATE`, workers pile up waiting on the same top row instead of picking the next available job.
2. **Locking something that does not have a row yet:** Two requests arrive concurrently to run a per-tenant schema migration or initialize a tenant's first monthly invoice (`INSERT ...` after checking `SELECT COUNT(*)`). Because no parent row exists to lock with `FOR UPDATE`, both transactions see `0` existing rows and race to create duplicate work.

## 2. The Naive Approach (and Why It Fails)

```sql
-- Naive 1: Plain SELECT then UPDATE for job claiming
BEGIN;
SELECT id FROM jobs WHERE status = 'PENDING' ORDER BY created_at LIMIT 1;
-- Worker A and Worker B both get job_id = 101!
UPDATE jobs SET status = 'RUNNING' WHERE id = 101;
COMMIT;
```

```sql
-- Naive 2: Checking for non-existent rows before initializing a tenant
BEGIN;
SELECT COUNT(*) FROM invoices WHERE tenant_id = 42 AND billing_month = '2026-12';
-- Returns 0 for two concurrent requests; SELECT ... FOR UPDATE locks 0 rows!
-- Both proceed to generate and charge duplicate invoices.
```

**Why it fails:**
- Plain `SELECT` acquires no write lock, so concurrent workers claim the same job.
- `SELECT ... FOR UPDATE` only locks rows that **already exist**; when the result set is empty, it locks nothing.

## 3. Forces and Constraints

- **Throughput on queues:** Workers must not block behind a locked job row; they should skip locked rows (`SKIP LOCKED`) and grab the next available job.
- **Fail-fast for interactive UX:** Interactive seat or slot claims should fail immediately (`NOWAIT`) rather than hanging behind another user's lock.
- **Transaction-scoped safety:** Advisory locks must be released automatically even if the application crashes or rolls back, so transaction-scoped `pg_advisory_xact_lock` is strongly preferred over session-scoped `pg_advisory_lock`.
- **Connection pooling (PgBouncer):** Session-scoped locks leak across pooled clients in transaction-pooling mode; transaction-scoped locks do not.

## 4. The Pattern

- **Row Locks (`SELECT ... FOR UPDATE`):** Lock specific existing rows inside a transaction; combine with `NOWAIT` (fail fast with `55P03` if locked) or `SKIP LOCKED` (queue workers skip locked rows and claim the next free one).
- **Advisory Locks (`pg_advisory_xact_lock(key)`):** Application-named integer locks managed by PostgreSQL when no single row exists yet (e.g., per-tenant migration or invoice initialization). Released automatically on `COMMIT`/`ROLLBACK` when using `_xact_`.

```mermaid
flowchart TD
    Need["Need exclusive DB access in a transaction"] --> Exists{"Does a single target row already exist?"}
    Exists -- Yes --> Mode{"Contention behavior?"}
    Mode -- "Queue worker (pick next free)" --> Skip["SELECT ... FOR UPDATE SKIP LOCKED"]
    Mode -- "Interactive (fail fast)" --> Nowait["SELECT ... FOR UPDATE NOWAIT"]
    Mode -- "Wait briefly" --> Wait["SET LOCAL lock_timeout + SELECT ... FOR UPDATE"]
    Exists -- No --> Adv["pg_advisory_xact_lock(hashKey)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION claimNextJob(tx, workerId)
    job = tx.queryOne("
        SELECT id, payload FROM jobs
        WHERE status = 'PENDING'
        ORDER BY created_at
        FOR UPDATE SKIP LOCKED
        LIMIT 1
    ")
    IF job IS NULL THEN RETURN NULL
    tx.execute("UPDATE jobs SET status = 'RUNNING', worker_id = $1 WHERE id = $2", workerId, job.id)
    RETURN job
END FUNCTION

FUNCTION runTenantMigration(tx, tenantId, migrationFn)
    lockKey = stable64BitHash("tenant_migration", tenantId)
    tx.execute("SELECT pg_advisory_xact_lock($1)", lockKey)
    RETURN migrationFn(tx, tenantId)
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export class LockUnavailableError extends Error {
  constructor(message = 'Resource is currently locked by another transaction') {
    super(message);
    this.name = 'LockUnavailableError';
    this.statusCode = 409;
  }
}

/**
 * Queue worker claim using FOR UPDATE SKIP LOCKED.
 */
export async function claimNextPendingJob(txRunner, workerId) {
  return txRunner.withTransaction(async (tx) => {
    const job = await tx.queryOne(
      `SELECT id, payload
       FROM jobs
       WHERE status = 'PENDING'
       ORDER BY created_at ASC
       FOR UPDATE SKIP LOCKED
       LIMIT 1`
    );

    if (!job) return null;

    await tx.execute(
      `UPDATE jobs
       SET status = 'RUNNING', worker_id = $1, locked_at = NOW()
       WHERE id = $2`,
      [workerId, job.id]
    );

    return job;
  });
}

/**
 * Interactive fail-fast claim using FOR UPDATE NOWAIT.
 */
export async function claimSeatNowait(txRunner, { seatId, userId }) {
  return txRunner.withTransaction(async (tx) => {
    let seat;
    try {
      seat = await tx.queryOne(
        `SELECT id, status FROM seats WHERE id = $1 FOR UPDATE NOWAIT`,
        [seatId]
      );
    } catch (err) {
      if (err.code === '55P03') {
        throw new LockUnavailableError(`Seat ${seatId} is being booked by another user`);
      }
      throw err;
    }

    if (!seat || seat.status !== 'AVAILABLE') {
      throw new LockUnavailableError(`Seat ${seatId} is not available`);
    }

    return tx.queryOne(
      `UPDATE seats SET status = 'HELD', held_by = $1 WHERE id = $2 RETURNING *`,
      [userId, seatId]
    );
  });
}

/**
 * Advisory lock for operations with no existing row (e.g., per-tenant initialization).
 */
export async function withTenantAdvisoryLock(txRunner, tenantId, fn) {
  return txRunner.withTransaction(async (tx) => {
    // Two-int4 namespace key avoids collisions across subsystems (namespace 1001 = migrations)
    await tx.execute(`SELECT pg_advisory_xact_lock(1001, $1)`, [tenantId]);
    return fn(tx);
  });
}
```

### Step-by-Step Explanation
1. **`claimNextPendingJob`** runs inside a transaction and uses `FOR UPDATE SKIP LOCKED` so Worker B immediately skips the row locked by Worker A and claims the next `PENDING` job without blocking.
2. **`claimSeatNowait`** uses `FOR UPDATE NOWAIT` and catches PostgreSQL error code `55P03` (`lock_not_available`), converting it into an HTTP `409` instead of making the user's browser spin.
3. **`withTenantAdvisoryLock`** calls `pg_advisory_xact_lock(1001, tenantId)` using a two-32-bit-integer namespace (`1001`) plus `tenantId`. The lock is automatically released when the transaction commits or rolls back—even if `fn(tx)` throws or the Node.js process crashes.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant DB as PostgreSQL (jobs)

    W1->>DB: BEGIN
    W2->>DB: BEGIN
    W1->>DB: SELECT ... WHERE status='PENDING' FOR UPDATE SKIP LOCKED LIMIT 1
    DB-->>W1: Row #101 (locked by W1)
    W2->>DB: SELECT ... WHERE status='PENDING' FOR UPDATE SKIP LOCKED LIMIT 1
    Note over DB: Row #101 is locked, so DB skips #101!
    DB-->>W2: Row #102 (locked by W2)
    W1->>DB: UPDATE jobs SET status='RUNNING' WHERE id=101; COMMIT
    W2->>DB: UPDATE jobs SET status='RUNNING' WHERE id=102; COMMIT
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE jobs (
    id          BIGSERIAL PRIMARY KEY,
    status      TEXT NOT NULL DEFAULT 'PENDING',
    payload     JSONB NOT NULL,
    worker_id   TEXT,
    locked_at   TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Partial index keeps FOR UPDATE SKIP LOCKED fast as completed jobs grow
CREATE INDEX idx_jobs_pending_created
    ON jobs (created_at ASC)
    WHERE status = 'PENDING';
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Plain `SELECT` + `UPDATE` on `jobs`):**
| Step | Worker 1 | Worker 2 | `jobs#101` State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT ... LIMIT 1` → `#101` | — | `status='PENDING'` | W1 sees `#101` |
| 2 | — | `SELECT ... LIMIT 1` → `#101` | `status='PENDING'` | W2 also sees `#101` |
| 3 | `UPDATE #101 SET status='RUNNING'` | `UPDATE #101 SET status='RUNNING'` | `status='RUNNING'` | **Double execution** of job `#101` |

**Fixed (`FOR UPDATE SKIP LOCKED`):**
| Step | Worker 1 | Worker 2 | DB Row Locks | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT ... FOR UPDATE SKIP LOCKED` | — | `#101` locked by W1 | W1 claims `#101` |
| 2 | — | `SELECT ... FOR UPDATE SKIP LOCKED` | `#101` locked by W1; `#102` locked by W2 | W2 skips `#101`, claims `#102` |
| 3 | `UPDATE #101` + `COMMIT` | `UPDATE #102` + `COMMIT` | Released | Each job processed once |

## 9. Round Trips, Locks & Consistency Level

- **Round trips:** 2–3 inside a single transaction (`BEGIN` + `SELECT ... FOR UPDATE` + `UPDATE` + `COMMIT`), or 1 round trip using a writable CTE (`WITH claimed AS (SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1) UPDATE jobs ... FROM claimed RETURNING *`).
- **Locking / Isolation:** Exclusive row-level lock (`FOR UPDATE`) or lightweight memory-only advisory lock (`pg_advisory_xact_lock`). Works at `READ COMMITTED`.
- **Observed verification:** PostgreSQL `pg_advisory_xact_lock` lives in shared memory (`pg_locks`), requires zero disk writes, and is guaranteed to release at transaction end.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Session-level `pg_advisory_lock` with PgBouncer** | Lock remains held on pooled backend connection after HTTP request ends | Always use `_xact_` variant (`pg_advisory_xact_lock`) |
| **Worker crashes after `COMMIT` (`RUNNING`)** | Job stays `RUNNING` forever | Pair with a visibility timeout / reaper job resetting stale `RUNNING` rows |
| **Advisory lock key collision** | Two features hash to same `int8` key and block each other | Use the 2-argument `(namespace_int4, entity_int4)` form |
| **Unindexed `FOR UPDATE` scan** | Postgres locks scanned candidate rows or degrades to table-wide slowdown | Always back `WHERE` + `ORDER BY` with a partial index |

## 11. Security & Privacy Notes

- **Advisory lock DoS:** Never pass raw user-controlled strings directly into a predictable advisory lock key without tenant scoping or fixed namespaces; an attacker could intentionally contend on another tenant's lock key.
- **Error leakage:** Map `55P03` (`lock_not_available`) to a generic `409 Conflict` message without exposing internal SQL table names or lock keys.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `FOR UPDATE [NOWAIT | SKIP LOCKED]`, `pg_advisory_xact_lock(ns, id)` | Best-in-class support for both row and advisory locks |
| **MySQL (8.0+)** | `FOR UPDATE [NOWAIT | SKIP LOCKED]`, `GET_LOCK('name', timeout)` | `GET_LOCK` is **session-scoped**, not transaction-scoped—must explicitly `RELEASE_LOCK` |
| **SQLite** | No row-level `FOR UPDATE`; use `BEGIN IMMEDIATE` | Serializes all writers database-wide; keep transactions < 5 ms |
| **Redis** | No SQL row locks; use `SET key token NX PX` or `LMOVE` for queues | Must handle TTL expiry and fencing tokens |
| **MongoDB** | `findOneAndUpdate({ status: 'PENDING' }, { $set: { status: 'RUNNING' } })` | Atomic per-document; replaces `SELECT ... FOR UPDATE` for queue claiming |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "#s = :pending"` | Optimistic conditional claim; no `SKIP LOCKED` |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Concurrent `SKIP LOCKED` | 5 workers claim from 3 `PENDING` jobs concurrently | 3 workers get distinct jobs `#1..#3`; 2 workers get `null` |
| `NOWAIT` contention | TX1 locks `seat#1`; TX2 runs `SELECT ... FOR UPDATE NOWAIT` | TX2 immediately throws `LockUnavailableError` (`55P03`) |
| Advisory lock serialization | Two TXs call `pg_advisory_xact_lock(1001, 42)` concurrently | TX2 blocks until TX1 commits, then proceeds sequentially |
| Rollback releases lock | TX1 acquires `pg_advisory_xact_lock` then throws | Lock is released immediately on `ROLLBACK`; TX2 unblocks |

## 14. When NOT to Use It

- **Across multiple services or external APIs:** Database row and advisory locks only protect one database cluster. For cross-service coordination, use [Distributed Lock with Token and TTL](./02-distributed-lock-with-token-and-ttl.md) or [Saga in Project Terms](../04-workflows/00-saga-in-project-terms.md).
- **Simple single-row atomic updates:** If you only need to decrement stock or transition a status, use [Lock-Free Alternatives](./04-lock-free-alternatives.md).

## 15. Related Patterns

- [Optimistic vs Pessimistic Locking Decision Guide](./00-optimistic-vs-pessimistic-decision-guide.md)
- [Distributed Lock with Token and TTL](./02-distributed-lock-with-token-and-ttl.md)
- [Lock Ordering and Deadlock Avoidance](./05-lock-ordering-and-deadlock-avoidance.md)
- [Lock-Free Alternatives](./04-lock-free-alternatives.md)

## 16. Interview Questions

1. **Why is `pg_advisory_xact_lock` safer than `pg_advisory_lock` in web applications?**
<details>
<summary>Answer</summary>
`pg_advisory_lock` is session-scoped: if an application throws an unhandled exception before calling `pg_advisory_unlock`, or if a connection pooler like PgBouncer runs in transaction-pooling mode, the lock remains held on the backend session and can deadlock future requests. `pg_advisory_xact_lock` is transaction-scoped and automatically released on `COMMIT` or `ROLLBACK`.
</details>

2. **How does `FOR UPDATE SKIP LOCKED` solve the "thundering herd" on a SQL job queue?**
<details>
<summary>Answer</summary>
With plain `FOR UPDATE`, all polling workers contend on the same oldest `PENDING` row and wait in a lock queue. With `SKIP LOCKED`, any row currently locked by another uncommitted transaction is immediately skipped, so each worker claims a distinct row in parallel without blocking.
</details>

3. **When do you need an advisory lock instead of `SELECT ... FOR UPDATE`?**
<details>
<summary>Answer</summary>
When there is no existing row to lock—for example, coordinating a per-tenant schema migration, initializing a brand-new aggregate, or serializing access to an external resource keyed by a tenant or user ID.
</details>

## 17. Exercises

1. **Single-round-trip CTE:** Rewrite `claimNextPendingJob` as a single PostgreSQL statement using `WITH next_job AS (SELECT id FROM jobs WHERE status = 'PENDING' ORDER BY created_at FOR UPDATE SKIP LOCKED LIMIT 1) UPDATE jobs SET status = 'RUNNING' FROM next_job WHERE jobs.id = next_job.id RETURNING jobs.*`.
2. **Dead-worker recovery:** Write the SQL query for a reaper job that resets `RUNNING` jobs whose `locked_at < NOW() - INTERVAL '5 minutes'` back to `PENDING`.

## 18. Summary

- **`FOR UPDATE SKIP LOCKED`** is the standard pattern for SQL-backed worker queues.
- **`FOR UPDATE NOWAIT`** gives instant `409 Conflict` feedback on contended interactive rows.
- **`pg_advisory_xact_lock(ns, id)`** serializes operations when no row exists yet and auto-releases on `COMMIT`/`ROLLBACK`.

## 19. Further Reading

- [PostgreSQL Explicit Locking: Row-Level Locks & Advisory Locks](https://www.postgresql.org/docs/current/explicit-locking.html)
- [PostgreSQL System Administration: Advisory Lock Functions](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADVISORY-LOCKS)

---

**Navigation:** [Previous: Optimistic vs Pessimistic Locking Decision Guide](./00-optimistic-vs-pessimistic-decision-guide.md) | [Section Index](./README.md) | [Next: Distributed Lock with Token and TTL](./02-distributed-lock-with-token-and-ttl.md)
