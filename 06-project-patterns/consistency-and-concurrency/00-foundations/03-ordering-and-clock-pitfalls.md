# Ordering and Clock Pitfalls

> **Intent:** Never rely on client timestamps or wall-clock `Date.now()` across distributed nodes for event ordering or lock TTLs; use monotonic clocks for durations and monotonic sequence numbers (`event_seq` / `version`) for ordering.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [At-Least-Once Delivery and Duplicates](./02-at-least-once-and-duplicates.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), Redis, Client State |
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

Distributed systems have no shared physical clock. Relying on wall-clock timestamps (`Date.now()`, `System.currentTimeMillis()`, or client-supplied `updatedAt`) causes two insidious production bugs:

1. **Out-of-order state regression:** An order transitions `CREATED` (seq 1) → `PAID` (seq 2) → `CANCELLED` (seq 3). Due to network jitter or queue partition lag, `PAID` arrives *after* `CANCELLED`. If you blindly apply `UPDATE orders SET status = $1` (or compare skewed server wall clocks), a `CANCELLED` order regresses back to `PAID` and ships for free!
2. **NTP / Wall-clock jumps:** NTP slewing or step adjustments can jump a server's `Date.now()` **backward** by seconds or **forward** by minutes. Using `Date.now()` to measure lock TTLs or rate-limit windows can prematurely expire an active lock or freeze a rate limiter.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: uses wall-clock Date.now() for both ordering and TTL measurement
export async function naiveApplyOrderEvent(db, event) {
  // Bug 1: Blind overwrite or comparing skewed wall-clock timestamps
  await db.query(
    `UPDATE orders
     SET status = $2, updated_at = $3
     WHERE id = $1 AND updated_at < $3`,
    [event.orderId, event.status, new Date(event.wallClockMs)]
  );
}

export async function naiveMeasureLeaseElapsed(workFn) {
  const start = Date.now(); // Bug 2: Wall clock can jump backward via NTP!
  await workFn();
  return Date.now() - start; // Can be negative or wildly inaccurate
}
```

**Why it fails:**
- **Clock skew between producers:** Node A's clock is 400ms ahead of Node B's clock. Even though Node B's `CANCELLED` event happened *after* Node A's `PAID` event, Node B's `wallClockMs` is smaller, so `updated_at < $3` rejects the newer `CANCELLED` event—or accepts an older one.
- **Ties at millisecond resolution:** Two rapid transitions in the same millisecond have identical `wallClockMs`, making `updated_at < $3` drop valid updates.
- **Negative durations:** If NTP steps the OS clock backward during `workFn()`, `Date.now() - start` returns a negative number, breaking lease-expiry checks.

## 3. Forces and Constraints

- **No global synchronized clock:** Even with NTP, server clocks drift by tens of milliseconds; client device clocks can be off by hours or years.
- **At-least-once + out-of-order delivery:** Multi-partition queues and webhook retries do not guarantee FIFO delivery across retries.
- **Monotonicity per entity:** Ordering only needs to be strict *per aggregate/entity* (e.g., per `order_id` or `account_id`), which a single-writer sequence or `version` column provides cheaply.
- **Elapsed time vs. calendar time:** Measuring *how long* a lock has been held requires a **monotonic clock** (`process.hrtime.bigint()` / `performance.now()`), never a wall clock (`Date.now()`).

## 4. The Pattern

Separate **duration measurement** from **event ordering**:
1. **Durations & TTLs → Monotonic Clock:** Use `performance.now()` or `process.hrtime.bigint()` for elapsed-time checks inside a process, and server-side `NOW() + INTERVAL` (or Redis `PX` TTL) for datastore expirations.
2. **State Ordering → Monotonic Sequence / Version:** Attach a producer-assigned `event_seq` (or DB `version`) and guard every update with `WHERE last_applied_seq < $event_seq`. Stale/out-of-order events match `0` rows and are safely ignored.

```mermaid
flowchart TD
    Evt["Incoming Event<br/>(orderId, status, event_seq)"] --> Update["UPDATE orders<br/>SET status = $status, last_applied_seq = $seq<br/>WHERE id = $id AND last_applied_seq < $seq"]
    Update --> Check{"rowCount == 1?"}
    Check -->|Yes| Applied["State Advanced<br/>(200 OK)"]
    Check -->|No| Stale["Stale or Duplicate Event<br/>(0 rows updated -> Safely Ignored)"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE SequenceGuardedOrderStore
    FUNCTION applyIfNewer(orderId, status, eventSeq) -> "APPLIED" | "STALE_IGNORED"
END INTERFACE

INTERFACE MonotonicClock
    FUNCTION elapsedMsSince(startNanos) -> Number
END INTERFACE

FUNCTION handleOrderEvent(store, event)
    result = CALL store.applyIfNewer(event.orderId, event.status, event.eventSeq)
    RETURN status(200, { result })
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)
export class MonotonicTimer {
  static start() {
    return process.hrtime.bigint();
  }

  static elapsedMs(startNs) {
    const diffNs = process.hrtime.bigint() - startNs;
    return Number(diffNs / 1_000_000n);
  }
}

export class PostgresSequenceGuardedStore {
  constructor(pool) {
    this.pool = pool;
  }

  // Rejects out-of-order and duplicate events in a single atomic statement
  async applyIfNewer({ orderId, status, eventSeq }) {
    const sql = `
      UPDATE orders
      SET status = $2,
          last_applied_seq = $3,
          updated_at = NOW()
      WHERE id = $1
        AND last_applied_seq < $3
      RETURNING id, status, last_applied_seq
    `;
    const { rows } = await this.pool.query(sql, [orderId, status, eventSeq]);
    if (rows.length === 0) {
      return { outcome: 'STALE_IGNORED' };
    }
    return { outcome: 'APPLIED', order: rows[0] };
  }
}

export async function processOrderEventWithLeaseCheck(store, event, leaseBudgetMs = 5000) {
  const startedAt = MonotonicTimer.start();

  // Reject work early if monotonic elapsed time already exceeded lease budget
  if (MonotonicTimer.elapsedMs(startedAt) > leaseBudgetMs) {
    return { status: 503, body: { error: 'Lease budget exhausted before DB write' } };
  }

  const result = await store.applyIfNewer(event);
  return { status: 200, body: result };
}
```

### Step-by-Step Explanation

1. **`MonotonicTimer` uses `process.hrtime.bigint()`:** Unlike `Date.now()`, `hrtime.bigint()` reads the OS monotonic clock (`CLOCK_MONOTONIC`), which never jumps backward when NTP adjusts system time.
2. **`WHERE id = $1 AND last_applied_seq < $3`:** PostgreSQL acquires the row lock on `orders(id)` and checks `last_applied_seq < $3` atomically.
3. **Out-of-order safety:** If `seq = 3 (CANCELLED)` arrives first, `last_applied_seq` becomes `3`. When `seq = 2 (PAID)` arrives late, `3 < 2` is false, `0` rows are updated, and the stale event is cleanly ignored without regressing state.
4. **Duplicate safety:** If `seq = 3 (CANCELLED)` is redelivered, `3 < 3` is false, so duplicates are also ignored automatically.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant Q as Event Stream
    participant W as Worker
    participant DB as PostgreSQL (last_applied_seq=1)

    Note over Q: Network reorders seq=3 ahead of seq=2
    Q->>W: Deliver {status: CANCELLED, seq: 3}
    W->>DB: UPDATE orders SET status=CANCELLED, last_applied_seq=3 WHERE id=10 AND last_applied_seq < 3
    DB-->>W: 1 row updated (seq=3)

    Q->>W: Deliver {status: PAID, seq: 2} (Late!)
    W->>DB: UPDATE orders SET status=PAID, last_applied_seq=2 WHERE id=10 AND last_applied_seq < 2
    DB-->>W: 0 rows updated (3 < 2 is false -> STALE_IGNORED)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE orders (
    id               BIGINT PRIMARY KEY,
    status           TEXT NOT NULL,
    last_applied_seq BIGINT NOT NULL DEFAULT 0,
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Optional audit/history table if you need to inspect rejected out-of-order events
CREATE TABLE order_event_log (
    order_id   BIGINT NOT NULL,
    event_seq  BIGINT NOT NULL,
    status     TEXT NOT NULL,
    applied    BOOLEAN NOT NULL,
    logged_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (order_id, event_seq)
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Wall-Clock `updated_at < $3` with 500ms clock skew):**
| Step | Event | `orders.status` | `orders.updated_at` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `CANCELLED` (Node B, clock `10:00:00.000`) | `CANCELLED` | `10:00:00.000` | Applied |
| 2 | `PAID` (Node A, clock `10:00:00.500`, actually older!) | `CANCELLED → PAID` | `10:00:00.500` | **State regressed to PAID!** |

**Fixed (Monotonic `last_applied_seq < $3`):**
| Step | Event | `orders.status` | `last_applied_seq` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `CANCELLED` (`seq = 3`) | `CANCELLED` | `1 → 3` | Applied |
| 2 | `PAID` (`seq = 2`, late) | `CANCELLED` | `3` | `3 < 2` false → **Safely ignored!** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 1–2 (unsafe).
- **Fixed round trips:** 1 (`UPDATE ... WHERE last_applied_seq < $3 RETURNING`).
- **Locking / Isolation:** Single-row lock under `READ COMMITTED` is sufficient. Concurrent events for the same `order_id` serialize on the row lock, and whichever commits first advances `last_applied_seq`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Gaps in `event_seq`** | If `seq 3` arrives before `seq 2`, `seq 2` is ignored when it arrives | Acceptable for "latest state wins" (LWW-register); if *every* intermediate step must run (e.g., ledger entries), require `last_applied_seq + 1 = $3` and retry `seq 3` later |
| **Multiple producers without shared sequence** | Two nodes both emit `seq = 2` | Generate `event_seq` from a single database `SEQUENCE`, Kafka partition offset, or entity `version` |
| **Client-supplied timestamps** | User's phone clock is set to year 2099 | Never trust client timestamps for ordering or expiry; always assign sequence/time on the server |
| **Long GC pause after monotonic check** | Worker passes `elapsedMs` check, then pauses 10s before DB write | Use **fencing tokens** at the DB layer (`last_applied_seq < $seq`) so even a paused worker cannot overwrite newer state |

## 11. Security & Privacy Notes

- **Client clock tampering:** Attackers can set device clocks backward to bypass client-side TTLs or forward to win naive timestamp-based "latest wins" races. Always generate authoritative sequence numbers and expiration timestamps on the server.
- **Sequence enumeration:** Do not expose raw global auto-incrementing sequences as public URLs if business volume is sensitive; keep `event_seq` scoped per entity or internal.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE ... SET seq = $2 WHERE id = $1 AND seq < $2` | Single atomic round trip under `READ COMMITTED` |
| **MySQL (InnoDB)** | `UPDATE ... SET seq = ? WHERE id = ? AND seq < ?` | Check `affectedRows === 1` |
| **SQLite** | `UPDATE ... SET seq = ? WHERE id = ? AND seq < ? RETURNING *` | Supported since SQLite 3.35+ |
| **Redis** | Lua script comparing `tonumber(redis.call('HGET', k, 'seq')) < newSeq` | Atomic; use `PEXPIRE` (server monotonic) for TTLs |
| **MongoDB** | `updateOne({ _id: id, seq: { $lt: newSeq } }, { $set: { status, seq: newSeq } })` | Check `modifiedCount === 1` |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "seq < :newSeq"` | Handle `ConditionalCheckFailedException` as `STALE_IGNORED` |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| In-order events | Apply `seq=1`, `seq=2`, `seq=3` | All 3 return `APPLIED`; final `seq=3` |
| Out-of-order events | Apply `seq=3`, then `seq=2` | `seq=3` returns `APPLIED`; `seq=2` returns `STALE_IGNORED` |
| Duplicate event | Apply `seq=3` twice | First `APPLIED`, second `STALE_IGNORED` |
| Monotonic timer | Measure elapsed time across async work | Always `>= 0`, immune to wall-clock changes |

## 14. When NOT to Use It

- **Strict sequential state machines where gaps cannot be skipped:** If `PAID` (`seq=2`) triggers a mandatory invoice before `CANCELLED` (`seq=3`), don't skip `seq=2`—either partition by `order_id` in Kafka for FIFO order or enforce `WHERE last_applied_seq = $3 - 1` and nack/retry out-of-order messages.
- **Append-only immutable logs:** Where every event is stored as a separate row rather than mutating a current-state row.

## 15. Related Patterns

- [At-Least-Once Delivery and Duplicates](./02-at-least-once-and-duplicates.md)
- [Idempotent Webhooks](../01-idempotency/04-idempotent-webhooks.md)
- [Fencing Tokens](../02-locking/03-fencing-tokens.md)
- [State Machines for Orders and Payments](../04-workflows/03-state-machines-for-orders-and-payments.md)

## 16. Interview Questions

<details>
<summary>1. Why does `Date.now()` fail for both distributed event ordering and local lock-TTL measurement?</summary>
Across nodes, `Date.now()` suffers from **clock skew** (Node A and Node B disagree by milliseconds or seconds), so an older event from a fast clock beats a newer event from a slow clock. Locally, `Date.now()` is a **wall clock** that can jump backward during NTP adjustments, causing `end - start` duration checks to go negative or miscalculate remaining TTL.
</details>

<details>
<summary>2. What is the difference between `WHERE last_applied_seq < $seq` and `WHERE last_applied_seq = $seq - 1`?</summary>
`< $seq` implements **Last-Write-Wins by sequence**: if `seq=3` arrives first, `seq=2` is dropped. `= $seq - 1` implements **strict gapless ordering**: `seq=3` is rejected/retried until `seq=2` has been applied. Choose `<` for state snapshots (e.g., latest user profile) and `= $seq - 1` for ledgers or strict workflows.
</details>

<details>
<summary>3. How do fencing tokens relate to monotonic sequence numbers?</summary>
A fencing token is a monotonically increasing number issued by a lock service every time a lock is granted. By checking `WHERE last_token < $token` on every storage write, the database rejects stale writes from a paused lock holder whose lease already expired.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Fix an out-of-order user profile sync worker</summary>
A sync worker receives profile updates `{ userId, displayName, version }` from a message bus that may reorder messages. Write the pseudocode and SQL to ensure an older `version` never overwrites a newer `version`.

```pseudo
FUNCTION syncUserProfile(db, msg)
    row = CALL db.query("
        INSERT INTO user_profiles (user_id, display_name, version)
        VALUES (:uid, :name, :ver)
        ON CONFLICT (user_id) DO UPDATE
            SET display_name = EXCLUDED.display_name,
                version = EXCLUDED.version
        WHERE user_profiles.version < EXCLUDED.version
        RETURNING user_id, version
    ", { uid: msg.userId, name: msg.displayName, ver: msg.version })

    IF row IS EMPTY THEN RETURN "STALE_IGNORED"
    RETURN "APPLIED"
END FUNCTION
```
</details>

## 18. Summary

- Never trust client timestamps or cross-node wall clocks (`Date.now()`, `NOW()`) for ordering events.
- Use **monotonic clocks** (`process.hrtime.bigint()`, `performance.now()`) for measuring elapsed durations and TTLs.
- Use **monotonic sequence numbers / versions** (`WHERE last_applied_seq < $seq`) to reject stale, out-of-order, and duplicate updates atomically.

## 19. Further Reading

- [Martin Kleppmann — How to do distributed locking (Fencing Tokens & Clocks)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [Node.js Documentation: `process.hrtime.bigint()`](https://nodejs.org/api/process.html#processhrtimebigint)
- [Google Cloud Spanner: TrueTime and External Consistency](https://cloud.google.com/spanner/docs/true-time-external-consistency)

---

**Navigation:** [Previous: At-Least-Once Delivery and Duplicates](./02-at-least-once-and-duplicates.md) | [Section Index](./README.md) | —
