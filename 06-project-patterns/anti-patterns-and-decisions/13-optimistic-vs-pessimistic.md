# Decision Guide: Optimistic vs Pessimistic Locking

> **Intent:** Choose between optimistic concurrency control (`version` / `ETag` CAS) for web CRUD and multi-step human edits, and pessimistic row locking (`FOR UPDATE` / `SKIP LOCKED`) for high-contention hot rows, queue workers, and multi-row financial transfers.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [01-select-then-update](./01-select-then-update.md), [12-one-statement-vs-transaction](./12-one-statement-vs-transaction.md) |
| **Datastores** | Primary SQL DB (PostgreSQL / MySQL / SQLite), MongoDB / DynamoDB |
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
Two users open the same document or ticket in a browser, edit different fields, and click **Save** 5 seconds apart. Without concurrency control, the second `PUT` silently overwrites the first user's changes (**lost update**).

Conversely, on a hot row—such as 500 concurrent workers claiming jobs from an `outbox_events` table or 100 concurrent transfers hitting a popular merchant settlement account—optimistic retries thrash (`409` -> retry -> `409` -> retry), wasting CPU and DB I/O. Choosing the wrong locking strategy causes either silent lost updates, deadlocks across HTTP think time, or retry storms.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: Unconditional overwrite (lost update) OR holding FOR UPDATE across HTTP think time
export async function updateDocumentNaive(db, docId, { title, body }) {
  // No version/ETag check: User B silently overwrites User A's edits!
  return db.queryOne(
    'UPDATE documents SET title = $1, body = $2 WHERE id = $3 RETURNING *',
    [title, body, docId]
  );
}
```
**Why the naive approach breaks:**
- **Lost updates:** When Alice and Bob both `GET /docs/9` at `version = 3`, Alice saves `v4`, and Bob's blind `PUT` overwrites `v4` without knowing it changed.
- **Holding `FOR UPDATE` across human think time is impossible/catastrophic:** You cannot hold a database transaction open while a user edits a form for 2 minutes—it exhausts the connection pool and blocks all readers/writers.
- **Using optimistic CAS on a 500-worker queue:** 499 workers fail with `version` mismatch on every poll cycle, creating massive retry thrashing.

## 3. Forces and Constraints
- **Lock Duration:** Database row locks (`FOR UPDATE`) must only be held for milliseconds inside a single backend transaction—never across HTTP requests or external network calls.
- **Contention Profile:** Low contention favors optimistic CAS (`version` / `ETag`); high contention on hot rows favors pessimistic serialization (`FOR UPDATE` / `SKIP LOCKED`).
- **UX Semantics:** Web CRUD needs clear `409 Conflict` / `412 Precondition Failed` responses so the UI can show a merge/reload prompt.

## 4. The Pattern
Use **Optimistic Locking** as the default for web CRUD and multi-step `GET -> edit -> PUT` flows, and **Pessimistic Locking** for high-contention hot rows, queue workers, and multi-row financial transfers:

```mermaid
flowchart TD
    Start["Concurrent Mutation"] --> Q{"Crosses HTTP think time\nor low contention?"}
    Q -->|"Yes (Web CRUD / GET->edit->PUT)"| Opt["Optimistic Locking\n(WHERE id = $1 AND version = $2\nReturn 409/412 on 0 rows)"]
    Q -->|"No (Short backend TX)"| Q2{"Queue worker or\nhot multi-row transfer?"}
    Q2 -->|"Queue Worker"| Skip["Pessimistic: FOR UPDATE SKIP LOCKED"]
    Q2 -->|"Hot Row / Transfer"| Lock["Pessimistic: SELECT ... FOR UPDATE\n(Ordered by PK to prevent deadlocks)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
// 1. OPTIMISTIC: Web CRUD (GET -> edit -> PUT with version / ETag)
FUNCTION updateDocumentOptimistic(db, docId, expectedVersion, patch)
    updated = db.queryOne(
        "UPDATE documents
         SET title = :title, body = :body, version = version + 1
         WHERE id = :id AND version = :expectedVersion
         RETURNING *",
        { id: docId, expectedVersion, title: patch.title, body: patch.body }
    )
    IF updated IS NULL THEN
        latest = db.queryOne("SELECT id, version FROM documents WHERE id = :id", { id: docId })
        IF latest IS NULL THEN THROW NotFoundError()
        THROW ConflictError("Stale version", latestVersion = latest.version)
    END IF
    RETURN updated
END FUNCTION

// 2. PESSIMISTIC: Multi-row financial transfer (deadlock-free PK ordering)
FUNCTION transferPessimistic(db, fromId, toId, amount)
    firstId, secondId = MIN(fromId, toId), MAX(fromId, toId)
    RETURN db.transaction(FUNCTION (tx)
        // Lock both rows in deterministic PK order inside short TX
        rows = tx.queryAll(
            "SELECT id, balance FROM accounts WHERE id IN (:first, :second) ORDER BY id ASC FOR UPDATE",
            { first: firstId, second: secondId }
        )
        // Validate balance and apply debit + credit
        ...
    END FUNCTION)
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

export class OptimisticConflictError extends Error {
  constructor(resourceId, expectedVersion, currentVersion) {
    super(`Conflict on ${resourceId}: expected v${expectedVersion}, found v${currentVersion}`);
    this.name = 'OptimisticConflictError';
    this.statusCode = 409;
    this.currentVersion = currentVersion;
  }
}

/**
 * Optimistic Locking: Default for HTTP GET -> edit -> PUT flows.
 * Uses a monotonic `version` column (mapped to HTTP ETag / If-Match).
 */
export async function updateDocumentOptimistic(db, { docId, expectedVersion, title, body }) {
  const updated = await db.queryOne(
    `UPDATE documents
     SET title = $1, body = $2, version = version + 1, updated_at = NOW()
     WHERE id = $3 AND version = $4
     RETURNING id, title, body, version`,
    [title, body, docId, expectedVersion]
  );

  if (updated) {
    return updated;
  }

  const existing = await db.queryOne('SELECT id, version FROM documents WHERE id = $1', [docId]);
  if (!existing) {
    const err = new Error(`Document ${docId} not found`);
    err.statusCode = 404;
    throw err;
  }

  throw new OptimisticConflictError(docId, expectedVersion, existing.version);
}

/**
 * Pessimistic Locking: Queue worker claim using FOR UPDATE SKIP LOCKED.
 * Avoids retry thrashing when 50 workers poll the same job table concurrently.
 */
export async function claimNextJobsPessimistic(db, workerId, batchSize = 10) {
  return db.transaction(async (tx) => {
    return tx.queryAll(
      `WITH next_jobs AS (
         SELECT id
         FROM job_queue
         WHERE status = 'pending' AND run_at <= NOW()
         ORDER BY run_at ASC, id ASC
         LIMIT $1
         FOR UPDATE SKIP LOCKED
       )
       UPDATE job_queue j
       SET status = 'processing', locked_by = $2, locked_at = NOW()
       FROM next_jobs
       WHERE j.id = next_jobs.id
       RETURNING j.id, j.payload`,
      [batchSize, workerId]
    );
  });
}
```

### Step-by-Step Explanation
1. **Optimistic (`updateDocumentOptimistic`):** Increments `version` atomically only if `WHERE id = $3 AND version = $4` matches. If 0 rows are updated, a lightweight lookup distinguishes `404 Not Found` from `409 Conflict` (and returns `currentVersion` so the UI can help the user merge or reload).
2. **Pessimistic (`claimNextJobsPessimistic`):** Uses `FOR UPDATE SKIP LOCKED` inside a short transaction so multiple workers never block each other or fight over the same pending job row—each worker immediately claims a disjoint batch.
3. **No cross-network locks:** Neither function holds a database lock while waiting for a user or external HTTP call.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant A as Alice (Browser)
    participant B as Bob (Browser)
    participant API as API Service
    participant DB as SQL DB

    A->>API: GET /docs/9 -> { version: 3 }
    B->>API: GET /docs/9 -> { version: 3 }
    A->>API: PUT /docs/9 (If-Match: "3")
    API->>DB: UPDATE ... WHERE id=9 AND version=3 -> version=4
    DB-->>API: 1 row updated (v4)
    API-->>A: 200 OK (ETag: "4")

    B->>API: PUT /docs/9 (If-Match: "3")
    API->>DB: UPDATE ... WHERE id=9 AND version=3 -> 0 rows
    DB-->>API: null (current version is 4)
    API-->>B: 409 Conflict { currentVersion: 4 }
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE documents (
    id         BIGSERIAL PRIMARY KEY,
    title      TEXT NOT NULL,
    body       TEXT NOT NULL,
    version    BIGINT NOT NULL DEFAULT 1,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE job_queue (
    id        BIGSERIAL PRIMARY KEY,
    status    TEXT NOT NULL DEFAULT 'pending',
    run_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    locked_by TEXT,
    locked_at TIMESTAMPTZ,
    payload   JSONB NOT NULL
);

CREATE INDEX idx_job_queue_pending ON job_queue (run_at, id) WHERE status = 'pending';
```

## 8. Trace Tables (Naive vs Fixed)
**Optimistic (`GET -> edit -> PUT`, initial `version = 3`):**
| Step | Alice | Bob | DB `version` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `GET` sees `v3` | `GET` sees `v3` | `3` | Both edit locally |
| 2 | `PUT` with `version = 3` | — | `3 -> 4` | Alice succeeds (`ETag: "4"`) |
| 3 | — | `PUT` with `version = 3` | `4` | **0 rows updated -> Bob gets `409 Conflict` (no lost update)** |

**Pessimistic Queue Claim (2 Workers, Jobs `#1` & `#2` pending):**
| Step | Worker 1 | Worker 2 | DB Lock State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT ... LIMIT 1 FOR UPDATE SKIP LOCKED` | — | Job `#1` locked by W1 | W1 claims Job `#1` |
| 2 | *(still committing)* | `SELECT ... LIMIT 1 FOR UPDATE SKIP LOCKED` | Job `#1` skipped; `#2` locked by W2 | **W2 claims Job `#2` with 0 wait & 0 retries** |

## 9. Round Trips, Locks & Consistency Level
- **Optimistic:** 1 SQL round trip on happy path (`UPDATE ... WHERE version = $4 RETURNING *`); row lock held for microseconds; `READ COMMITTED` safe.
- **Pessimistic (`FOR UPDATE` / `SKIP LOCKED`):** 1–3 round trips inside a short `BEGIN ... COMMIT`; row locks held until `COMMIT` (must be `< 50 ms`).
- **Deadlock avoidance:** Whenever locking 2+ rows pessimistically (e.g., `from_account` and `to_account`), always acquire locks in deterministic `ORDER BY id ASC`.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client omits `version` / `If-Match`** | Reverts to blind overwrite | Require `If-Match` or `version` in DTO validation (`428 Precondition Required` if missing) |
| **Deadlock in pessimistic multi-row lock** | TX1 locks A then B; TX2 locks B then A | Sort locked IDs ascending (`ORDER BY id ASC`) and retry on SQLSTATE `40P01` |
| **Long-running `FOR UPDATE` blocks readers/writers** | Pool stalls behind held lock | Set `SET LOCAL lock_timeout = '2000ms'` and never do network I/O inside TX |
| **Worker crashes after claiming `SKIP LOCKED` job** | Job stays `processing` forever | Add `locked_at` visibility timeout + reaper job to reset stale `processing` rows |

## 11. Security & Privacy Notes
- **Never trust client-supplied `version` alone for authorization:** Always include `AND tenant_id = $tenantId` in the `WHERE` clause.
- **Opaque ETags:** If `version` leaks business volume (e.g., edit count), wrap it in an HMAC or weak ETag hash if needed, though simple integer `ETag: "3"` is standard for internal CRUD.

## 12. Datastore Variants
- **PostgreSQL:** `WHERE version = $v RETURNING *` (optimistic); `SELECT ... FOR UPDATE [SKIP LOCKED | NOWAIT]` (pessimistic).
- **MySQL (InnoDB):** `WHERE version = ?` + check `affectedRows === 1` (optimistic); `SELECT ... FOR UPDATE [SKIP LOCKED]` in MySQL 8.0+ (pessimistic).
- **SQLite:** Single-writer model; optimistic uses `WHERE version = ?`; pessimistic uses `BEGIN IMMEDIATE` (locks the whole DB file briefly for writes).
- **MongoDB:** `updateOne({ _id, __v: expectedVersion }, { $set: ..., $inc: { __v: 1 } })`.
- **DynamoDB:** `ConditionExpression: "version = :expected"` with `ADD version :one`.

## 13. Test Checklist
- [ ] Simulate two concurrent `updateDocumentOptimistic` calls with `expectedVersion = 1`; assert one succeeds (`version = 2`) and one throws `OptimisticConflictError` (`409`).
- [ ] Run two concurrent `claimNextJobsPessimistic` calls on 4 pending jobs with `batchSize = 2`; assert disjoint job IDs and zero errors.
- [ ] Verify missing `docId` throws `404` rather than `409`.
- [ ] Verify multi-row pessimistic transfer locks accounts in ascending ID order.

## 14. When NOT to Use It
- **Do NOT use Optimistic Locking** on high-contention hot rows (queue claims, flash-sale single-SKU counters, settlement accounts) where 90%+ of requests would fail and retry.
- **Do NOT use Pessimistic Locking (`FOR UPDATE`)** across HTTP boundaries, user think time, or external API calls.

## 15. Related Patterns
- [01-select-then-update](./01-select-then-update.md)
- [08-locks-held-across-network-calls](./08-locks-held-across-network-calls.md)
- [12-one-statement-vs-transaction](./12-one-statement-vs-transaction.md)
- [CRUD with Conflict Semantics](../api-patterns/01-resources/00-crud-with-conflict-semantics.md)
- [ETags and Conditional Requests](../api-patterns/01-resources/08-etags-and-conditional-requests.md)
- [Worker Loop](../async-and-caching/01-queues-and-workers/01-worker-loop.md)

## 16. Interview Questions
1. **Why is optimistic locking the default for web CRUD (`GET -> edit -> PUT`)?**
   <details><summary>Answer</summary>
   Because human editing takes seconds or minutes, and you cannot hold a database row lock across an HTTP request/response cycle. A `version` column or HTTP `ETag` (`If-Match`) detects concurrent edits at save time with zero lock contention.
   </details>

2. **How does `FOR UPDATE SKIP LOCKED` solve queue worker contention?**
   <details><summary>Answer</summary>
   Instead of blocking on rows locked by other workers (like plain `FOR UPDATE`) or failing and retrying (like optimistic CAS), `SKIP LOCKED` skips already-locked rows and immediately returns the next unlocked pending jobs to each worker.
   </details>

3. **How do you prevent deadlocks when locking two accounts with `FOR UPDATE`?**
   <details><summary>Answer</summary>
   Acquire locks in a consistent global order—typically `ORDER BY id ASC` (`MIN(fromId, toId)` then `MAX(fromId, toId)`). That eliminates circular wait conditions.
   </details>

## 17. Exercises
1. **HTTP `If-Match` middleware:** Map `OptimisticConflictError` to HTTP `412 Precondition Failed` (when `If-Match` fails) or `409 Conflict` (when body `version` mismatches) and include the latest `ETag` in the response header.
2. **Deadlock-safe transfer:** Implement `transferFunds(db, fromId, toId, amount)` using `SELECT ... FOR UPDATE` ordered by `id ASC` and test two concurrent opposite transfers (`A -> B` and `B -> A`).

## 18. Summary
- **Optimistic (`version` / `ETag`):** Default for web CRUD, low contention, and `GET -> edit -> PUT`.
- **Pessimistic (`FOR UPDATE` / `SKIP LOCKED`):** Best for high-contention hot rows, queue workers, and multi-row financial transfers inside short transactions.

## 19. Further Reading
- [PostgreSQL Explicit Locking (`FOR UPDATE`, `SKIP LOCKED`)](https://www.postgresql.org/docs/current/explicit-locking.html)
- [MDN: HTTP `If-Match` Conditional Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/If-Match)

---
**Navigation:** [Previous: One Statement vs Explicit Transaction](./12-one-statement-vs-transaction.md) | [Section Index](./README.md) | [Next: Queue vs Inline](./14-queue-vs-inline.md)
