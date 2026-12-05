# Anti-Pattern: Giant Transactions

> **Intent:** Prevent connection pool exhaustion, lock contention, WAL bloat, and deadlocks by preparing CPU-heavy work before `BEGIN`, chunking bulk writes into bounded batches (e.g., 500 rows), and deferring external side effects via an outbox.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [08-locks-held-across-network-calls](./08-locks-held-across-network-calls.md), [Enqueue via Outbox](../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md) |
| **Datastores** | Primary SQL DB (PostgreSQL / MySQL / SQLite), Outbox / Queue |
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
Developers frequently wrap an entire business workflow—such as importing 100,000 CSV users, running Argon2id password hashing, generating PDFs, and sending welcome emails—inside a single `BEGIN ... COMMIT` transaction.

A transaction that stays open for seconds or minutes holds a dedicated database connection out of the pool, accumulates row-level locks across thousands of rows, prevents PostgreSQL `VACUUM` from reclaiming dead tuples (bloat), and risks hitting `lock_timeout` or `statement_timeout`. Worse, if row #99,999 fails or an email SMTP call times out, the database spends minutes rolling back 99,999 rows—while other endpoints stall waiting for connections.

## 2. The Naive Approach (and Why It Fails)
```js
// ❌ NAIVE: 100k rows + Argon2id CPU hashing + SMTP email inside ONE giant transaction
export async function importUsersNaive(db, hasher, mailer, rawUsers) {
  return db.transaction(async (tx) => {
    for (const user of rawUsers) {
      // 1. CPU-heavy Argon2id (~80ms each -> 8,000 seconds for 100k rows!) while holding a DB connection
      const passwordHash = await hasher.hash(user.tempPassword);
      // 2. Row-by-row round trip inside the same long-lived transaction
      await tx.query(
        'INSERT INTO users (email, password_hash) VALUES ($1, $2)',
        [user.email, passwordHash]
      );
      // 3. External network call while holding DB locks & connection
      await mailer.sendWelcome(user.email);
    }
  });
}
```
**Why the naive approach breaks:**
- **Connection pool starvation:** One import ties up a precious DB connection for minutes or hours, starving all unrelated API traffic.
- **CPU + I/O inside `BEGIN ... COMMIT`:** Argon2id hashing and SMTP calls keep the transaction idle-in-transaction or actively holding locks far longer than needed.
- **Massive rollback & WAL spikes:** A single constraint violation at row 85,000 rolls back 85,000 inserts, generating huge undo/WAL volume.
- **Deadlocks & vacuum freeze:** Long-running transactions pin `xmin` in MVCC databases (PostgreSQL), blocking `VACUUM` across the entire cluster.

## 3. Forces and Constraints
- **Short Lock & Transaction Windows:** Keep every `BEGIN ... COMMIT` strictly under ~50–200 ms, containing only fast SQL statements.
- **CPU Preparation Before `BEGIN`:** Perform validation, normalization, and Argon2id hashing *before* acquiring a database connection/transaction.
- **Bounded Batching:** Split 100k bulk imports into idempotent chunks of ~500 rows, each in its own short transaction with `ON CONFLICT DO NOTHING` (or `DO UPDATE`).
- **Deferred Side Effects:** Write an `outbox_events` row inside each batch transaction so emails/webhooks run asynchronously after commit.

## 4. The Pattern
Restructure long workflows into three phases:
1. **Prepare (outside TX):** Validate input, compute Argon2id hashes, and build deterministic payloads in memory (or in a streaming batch).
2. **Commit in Chunks (short TXs of ~500 rows):** For each chunk, open a short transaction, bulk-insert users (`UNNEST` / multi-row `VALUES` + `ON CONFLICT`), and insert corresponding `outbox_events` rows, then `COMMIT` immediately.
3. **Dispatch Async (worker):** A background worker reads `outbox_events` and sends welcome emails independently.

```mermaid
flowchart LR
    Input["100k Rows"] --> Chunk["Split into Chunks of 500"]
    Chunk --> Prep["1. CPU Prep Outside TX\n(Validate + Argon2id Hash)"]
    Prep --> TX["2. Short TX (< 50ms)\nBulk INSERT + Outbox INSERT -> COMMIT"]
    TX -.->|"More Chunks"| Chunk
    TX -->|"After Commit"| Worker["3. Outbox Worker\nSend Welcome Emails"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE UserBatchRepository
    FUNCTION upsertChunkWithOutbox(preparedUsers, outboxEvents) -> InsertedCount
END INTERFACE

FUNCTION importUsersInBatches(repo, hasher, rawUsers, batchSize = 500)
    totalInserted = 0

    FOR chunk IN splitIntoChunks(rawUsers, batchSize)
        // Phase 1: Do all CPU-intensive work BEFORE opening any DB transaction
        prepared = []
        FOR user IN chunk
            hash = hasher.hash(user.tempPassword)
            prepared.APPEND({ email: normalizeEmail(user.email), passwordHash: hash })
        END FOR

        // Phase 2: Short atomic transaction for this 500-row chunk + outbox events
        events = MAP(prepared, u => { type: "user.welcome_email", payload: { email: u.email } })
        inserted = repo.upsertChunkWithOutbox(prepared, events)
        totalInserted = totalInserted + inserted
    END FOR

    RETURN totalInserted
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)

function* chunkArray(items, size) {
  for (let i = 0; i < items.length; i += size) {
    yield items.slice(i, i + size);
  }
}

/**
 * Imports a large user list without giant transactions:
 * 1) Hashes passwords in bounded concurrency BEFORE opening a DB transaction.
 * 2) Commits each 500-row batch + outbox events in its own short transaction.
 * 3) Relies on idempotent ON CONFLICT so failed batches can be safely retried.
 */
export async function importUsersSafely(
  { userBatchRepo, passwordHasher, logger },
  rawUsers,
  { batchSize = 500, hashConcurrency = 4 } = {}
) {
  let totalProcessed = 0;
  let totalInserted = 0;
  let batchIndex = 0;

  for (const chunk of chunkArray(rawUsers, batchSize)) {
    batchIndex += 1;

    // Phase 1: CPU-heavy Argon2id hashing happens OUTSIDE any DB transaction
    const preparedUsers = [];
    for (let i = 0; i < chunk.length; i += hashConcurrency) {
      const slice = chunk.slice(i, i + hashConcurrency);
      const hashedSlice = await Promise.all(
        slice.map(async (u) => ({
          email: u.email.trim().toLowerCase(),
          passwordHash: await passwordHasher.hash(u.tempPassword),
        }))
      );
      preparedUsers.push(...hashedSlice);
    }

    // Build outbox events for welcome emails (sent asynchronously by worker)
    const outboxEvents = preparedUsers.map((u) => ({
      eventType: 'user.imported',
      dedupeKey: `welcome:${u.email}`,
      payload: { email: u.email },
    }));

    // Phase 2: Short, single-round-trip bulk transaction (typically < 30ms)
    const { insertedCount } = await userBatchRepo.upsertBatchWithOutbox(
      preparedUsers,
      outboxEvents
    );

    totalProcessed += preparedUsers.length;
    totalInserted += insertedCount;
    logger?.info('batch_committed', { batchIndex, insertedCount, totalProcessed });
  }

  return { totalProcessed, totalInserted, batches: batchIndex };
}
```

### Step-by-Step Explanation
1. **Chunking (`batchSize = 500`):** Splits arbitrarily large inputs (e.g., 100,000 rows) into small, predictable batches so each transaction touches at most 500 rows.
2. **CPU work before `BEGIN`:** `passwordHasher.hash` (Argon2id) runs in bounded `hashConcurrency` groups *before* `userBatchRepo.upsertBatchWithOutbox` is called, so zero DB locks or connections are held during CPU hashing.
3. **Outbox instead of inline SMTP:** `outboxEvents` are inserted in the same short transaction as the 500 users. If a batch rolls back, no phantom emails are sent; once committed, a worker sends emails asynchronously.
4. **Idempotent retries:** Because the repository uses `ON CONFLICT (email) DO NOTHING` (and `dedupeKey` on outbox), resuming an interrupted 100k import from batch 140 is completely safe.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant J as Import Job
    participant H as Argon2id Hasher
    participant DB as Primary SQL DB
    participant Q as Outbox Worker

    loop For each chunk of 500 users
        J->>H: Hash 500 passwords (no DB connection held)
        H-->>J: 500 passwordHashes
        J->>DB: BEGIN; Bulk INSERT 500 users ON CONFLICT DO NOTHING; Bulk INSERT outbox_events; COMMIT
        DB-->>J: Committed (~25ms)
    end
    Q->>DB: Poll/claim outbox_events (SKIP LOCKED)
    Q->>Q: Send welcome emails asynchronously
```

## 7. Data Model & Constraints Required
```sql
CREATE TABLE users (
    id            BIGSERIAL PRIMARY KEY,
    email         TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE outbox_events (
    id          BIGSERIAL PRIMARY KEY,
    event_type  TEXT NOT NULL,
    dedupe_key  TEXT NOT NULL UNIQUE,
    payload     JSONB NOT NULL,
    status      TEXT NOT NULL DEFAULT 'pending',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```
```sql
-- Inside each 500-row batch transaction (PostgreSQL UNNEST bulk insert):
INSERT INTO users (email, password_hash)
SELECT * FROM UNNEST($1::text[], $2::text[])
ON CONFLICT (email) DO NOTHING
RETURNING email;
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (100k Rows in 1 Giant Transaction):**
| Time | Action | DB Connection | Locks Held | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| `0s` | `BEGIN` | Held by import | 0 | Pool loses 1 connection |
| `600s` | Hashing + inserting row 7,500 | Still held | 7,500 row locks | `VACUUM` blocked; API pool under pressure |
| `1200s` | SMTP timeout at row 15,000 | Rollback triggered | 15,000 locks until rollback finishes | **All 15,000 rows lost; 20 min wasted** |

**Fixed (Prepare Outside TX + 500-Row Chunks + Outbox):**
| Time | Action | DB Connection | Locks Held | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| `0–40s` | Hash 500 passwords | **Not held** | **0** | API traffic completely unaffected |
| `40.03s` | `BEGIN` -> Bulk `INSERT` 500 + Outbox -> `COMMIT` | Held **30 ms** | 500 rows for **30 ms** | Batch 1 durable; connection released |
| `40.04s` | Outbox worker sends emails | Separate worker | 1 outbox row | **Fault-isolated; resumable per chunk** |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** 100,000+ sequential SQL round trips + 100,000 SMTP round trips inside **1** giant transaction.
- **Fixed round trips:** 1 bulk `INSERT` + 1 bulk outbox `INSERT` per 500-row batch (~200 short transactions total for 100k rows).
- **Locking / Isolation:** Each batch holds row locks for `< 50 ms` under `READ COMMITTED`.
- **Consistency:** Per-batch atomicity (users + their outbox events commit together), with eventual consistency for email delivery.

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Crash after 40 of 200 batches** | First 20,000 users are committed; remaining 80,000 are not | Track batch cursor/checkpoint and resume; `ON CONFLICT DO NOTHING` skips already-imported rows |
| **Duplicate emails inside the same chunk** | `ON CONFLICT` in bulk `INSERT` can fail if same key appears twice in one statement | Deduplicate `chunk` by normalized `email` in memory before SQL `INSERT` |
| **Batch size too large (e.g., 50,000)** | Exceeds parameter limit (`65535` in PG) or spikes WAL | Keep `batchSize` between `200` and `1000` (500 is a sweet spot) |
| **Outbox table grows unboundedly** | Polling slows down | Archive/delete `sent` outbox rows older than 7 days in small batches |

## 11. Security & Privacy Notes
- **Never log `tempPassword` or `passwordHash`:** Keep batch progress logs strictly to counts and `batchIndex`.
- **Argon2id memory limits:** When running `hashConcurrency = 4` in parallel, ensure `4 * argon2MemoryCost` fits comfortably inside container RAM to avoid OOM kills.
- **Statement timeouts:** Set `SET LOCAL statement_timeout = '5000ms'` inside batch transactions so a runaway query fails fast rather than wedging the pool.

## 12. Datastore Variants
- **PostgreSQL:** Use `UNNEST($1::text[], $2::text[])` for single-statement 500-row bulk inserts, or `COPY` for staging tables followed by `INSERT ... SELECT ... ON CONFLICT`.
- **MySQL:** Use multi-row `INSERT INTO users (email, password_hash) VALUES (...), (...) ON DUPLICATE KEY UPDATE id = id` (or `INSERT IGNORE`), keeping `innodb_lock_wait_timeout` low.
- **SQLite:** SQLite serializes all writers; wrapping 500 rows in a single `BEGIN IMMEDIATE ... COMMIT` is **dramatically faster** than 500 autocommit transactions while still keeping write-lock duration under ~20 ms.
- **MongoDB / DynamoDB:** Use `bulkWrite` (MongoDB, `ordered: false`, chunks of 500) or `BatchWriteItem` (DynamoDB, max 25 items per call with `UnprocessedItems` retry).

## 13. Test Checklist
- [ ] Verify `passwordHasher.hash` completes *before* `userBatchRepo.upsertBatchWithOutbox` is invoked.
- [ ] Test a 1,250-row import with `batchSize = 500` and verify 3 separate batch commits (`500`, `500`, `250`).
- [ ] Simulate failure on batch 2 and verify batch 1 remains committed and re-running skips batch 1 via `ON CONFLICT`.
- [ ] Verify duplicate emails within the input do not crash the batch.
- [ ] Verify outbox events are created atomically with the users in the same batch transaction.

## 14. When NOT to Use It
- **Strict all-or-nothing 100k rollback requirement:** If business rules forbid partial import visibility (e.g., an atomic accounting ledger swap), stage the 100k rows into a temporary/staging table in batches first, then perform **one** fast metadata pointer swap or validated merge.
- **Single small write (1–10 rows):** No chunking needed; just ensure CPU hashing and network calls stay outside `BEGIN ... COMMIT`.

## 15. Related Patterns
- [08-locks-held-across-network-calls](./08-locks-held-across-network-calls.md)
- [12-one-statement-vs-transaction](./12-one-statement-vs-transaction.md)
- [14-queue-vs-inline](./14-queue-vs-inline.md)
- [Enqueue via Outbox](../async-and-caching/01-queues-and-workers/00-enqueue-via-outbox.md)
- [Partial Failure in Bulk Endpoints](../api-patterns/01-resources/03-partial-failure-in-bulk-endpoints.md)

## 16. Interview Questions
1. **Why does a single 10-minute transaction hurt unrelated queries in PostgreSQL even if it only touches one table?**
   <details><summary>Answer</summary>
   First, it holds a connection from the pool for 10 minutes. Second, PostgreSQL MVCC cannot vacuum dead tuples created after that transaction's snapshot `xmin`, causing table and index bloat across the database.
   </details>

2. **How do you make a 100k-row import resumable if batch #120 fails halfway through?**
   <details><summary>Answer</summary>
   Use idempotent bulk inserts (`ON CONFLICT DO NOTHING` or `DO UPDATE`) paired with a progress checkpoint (e.g., job offset or cursor). On retry, already-committed batches are safely skipped.
   </details>

3. **Why shouldn't you send welcome emails inside the batch transaction?**
   <details><summary>Answer</summary>
   SMTP/HTTP calls are slow and unreliable, holding DB locks across network I/O, and if the transaction later rolls back, you cannot "unsend" the email. Writing to an `outbox_events` table inside the batch transaction guarantees at-least-once delivery only after commit.
   </details>

## 17. Exercises
1. **Staging table swap:** Design a two-phase bulk import where 100k rows are loaded into `users_staging` in 500-row batches, validated with a single SQL query, and promoted into `users` atomically.
2. **Deadlock-safe ordering:** Explain why sorting each 500-row chunk by `email` (or primary key) before `INSERT ... ON CONFLICT DO UPDATE` prevents deadlocks when two concurrent bulk imports overlap.

## 18. Summary
- **Never** run Argon2id hashing, PDF generation, or SMTP/HTTP calls inside `BEGIN ... COMMIT`.
- **Chunk bulk operations** into ~500-row idempotent transactions (`ON CONFLICT`).
- **Defer side effects** via an `outbox_events` table committed in the same short transaction.

## 19. Further Reading
- [PostgreSQL Documentation: Populating a Database](https://www.postgresql.org/docs/current/populate.html)
- [Brandur Leach: Transactionally Staged Job Drains (Outbox Pattern)](https://brandur.org/job-drain)

---
**Navigation:** [Previous: Polling Storms](./10-polling-storms.md) | [Section Index](./README.md) | [Next: One Statement vs Explicit Transaction](./12-one-statement-vs-transaction.md)
