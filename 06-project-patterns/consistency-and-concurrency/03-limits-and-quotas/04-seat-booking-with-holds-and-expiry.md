# Seat Booking with Holds and Expiry

> **Intent:** Acquire, extend, and confirm discrete seat holds (`AVAILABLE | HELD | BOOKED`) in **1 atomic SQL statement** with lazy expiry in the `WHERE` predicate so expired holds are immediately reclaimable without waiting for a reaper.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Consistency & Concurrency — Limits and Quotas |
| **Prerequisites** | [Inventory Reservation and Oversell Prevention](./03-inventory-reservation-and-oversell-prevention.md), [Optimistic vs Pessimistic Decision Guide](../02-locking/00-optimistic-vs-pessimistic-decision-guide.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite |
| **Estimated Time** | 25–35 minutes |
| **Status** | Complete |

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

Unlike fungible SKU inventory (`100` identical t-shirts), concert, cinema, flight, and stadium seats are **discrete, non-fungible resources** (`event_id = 'evt_9', seat_no = 'A12'`). When two users click Seat `A12` at the same millisecond:
1. Exactly **one** user may hold `A12` for a bounded checkout window (e.g., 7 minutes).
2. If User 1 abandons checkout and their hold expires, User 2 should be able to claim `A12` **immediately** — even if a background cleanup job is delayed.
3. User 1's late payment confirmation must **never** overwrite User 2's new hold or book an expired seat.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Two-step SELECT + UPDATE without expiry or ownership check on confirm
async function naiveHoldSeat(db, eventId, seatNo, userId) {
  const seat = await db.queryOne(
    'SELECT status, hold_expires_at FROM seats WHERE event_id = $1 AND seat_no = $2',
    [eventId, seatNo]
  );

  if (seat.status !== 'AVAILABLE') {
    throw new Error('Seat unavailable');
  }

  // Race 1: Two users both see status = 'AVAILABLE' and both overwrite held_by!
  // Race 2: If status = 'HELD' but hold_expires_at < NOW(), seat stays stuck until cron runs!
  await db.query(
    `UPDATE seats SET status = 'HELD', held_by = $1 WHERE event_id = $2 AND seat_no = $3`,
    [userId, eventId, seatNo]
  );
}
```

### Why It Fails

1. **Double-Hold Overwrite:** User A and User B both read `status = 'AVAILABLE'`. User A writes `held_by = 'A'`, then User B immediately overwrites `held_by = 'B'`. Both users think they hold `A12` and proceed to pay.
2. **Zombie Holds Between Cron Runs:** Checking only `status = 'AVAILABLE'` leaves expired `HELD` seats unbookable until a background reaper sweeps them.
3. **Unchecked Confirmation:** Confirming with `WHERE event_id = $1 AND seat_no = $2` (without checking `status = 'HELD' AND held_by = :user_id AND hold_expires_at >= CURRENT_TIMESTAMP`) lets User A confirm a seat that already expired and was re-held by User B!

---

## 3. Forces and Constraints

- **Row State Model:** Model each seat with `status` (`AVAILABLE | HELD | BOOKED`), `held_by`, `hold_expires_at`, and `version`.
- **Acquire Hold (1 hit):**
  ```sql
  UPDATE seats
  SET status = 'HELD', held_by = :user_id, hold_expires_at = :exp, version = version + 1
  WHERE event_id = :eid AND seat_no = :seat
    AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires_at < CURRENT_TIMESTAMP))
  RETURNING *;
  ```
- **Confirm Booking:**
  ```sql
  UPDATE seats
  SET status = 'BOOKED', version = version + 1
  WHERE event_id = :eid AND seat_no = :seat
    AND status = 'HELD' AND held_by = :user_id AND hold_expires_at >= CURRENT_TIMESTAMP
  RETURNING *;
  ```
- **Multi-Seat Group Booking:** When booking adjacent seats (e.g., `['A12', 'A13']`), sort `seat_no` ascending and acquire all in a single transaction, rolling back if any seat returns 0 rows.

---

## 4. The Pattern

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> HELD: "Acquire Hold (1 UPDATE)\nheld_by=user, exp=NOW()+TTL, version++"
    HELD --> HELD: "Expired Hold Reclaimed\n(hold_expires_at < NOW())\nheld_by=new_user, version++"
    HELD --> BOOKED: "Confirm Booking\n(held_by=user AND exp >= NOW(), version++)"
    HELD --> AVAILABLE: "Explicit Release or Reaper\n(held_by=NULL, exp=NULL, version++)"
    BOOKED --> [*]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION acquireSeatHold(db, eventId, seatNos, userId, holdSeconds):
  sortedSeats = SORT(UNIQUE(seatNos), ASC)
  expiresAt = NOW() + holdSeconds

  BEGIN TRANSACTION
    heldSeats = []
    FOR EACH seatNo IN sortedSeats:
      row = QUERY_ONE("
        UPDATE seats
        SET status = 'HELD',
            held_by = :userId,
            hold_expires_at = :expiresAt,
            version = version + 1
        WHERE event_id = :eventId
          AND seat_no = :seatNo
          AND (
            status = 'AVAILABLE'
            OR (status = 'HELD' AND hold_expires_at < CURRENT_TIMESTAMP)
          )
        RETURNING *
      ")
      IF row IS NULL:
        ROLLBACK
        RETURN { ok: FALSE, conflictSeat: seatNo }
      heldSeats.APPEND(row)
  COMMIT
  RETURN { ok: TRUE, seats: heldSeats }

FUNCTION confirmSeatBooking(db, eventId, seatNos, userId):
  sortedSeats = SORT(UNIQUE(seatNos), ASC)
  BEGIN TRANSACTION
    FOR EACH seatNo IN sortedSeats:
      row = QUERY_ONE("
        UPDATE seats
        SET status = 'BOOKED', version = version + 1
        WHERE event_id = :eventId
          AND seat_no = :seatNo
          AND status = 'HELD'
          AND held_by = :userId
          AND hold_expires_at >= CURRENT_TIMESTAMP
        RETURNING *
      ")
      IF row IS NULL:
        ROLLBACK
        RETURN { ok: FALSE, reason: "HOLD_EXPIRED_OR_STOLEN" }
  COMMIT
  RETURN { ok: TRUE }
```

### Clean JavaScript Implementation

```js
/**
 * Atomically acquire holds on one or more seats in 1 transaction.
 * Lazy expiry in the WHERE clause lets expired holds be reclaimed immediately.
 *
 * @param {object} pool - PostgreSQL pool
 * @param {{ eventId: string, seatNos: string[], userId: string, holdTtlSec?: number }} params
 */
export async function acquireSeatHolds(pool, { eventId, seatNos, userId, holdTtlSec = 420 }) {
  const uniqueSortedSeats = [...new Set(seatNos)].sort((a, b) => a.localeCompare(b));
  if (uniqueSortedSeats.length === 0) {
    throw new Error('At least one seatNo is required');
  }

  // Fast path: 1 seat requires only 1 SQL round trip (no explicit BEGIN/COMMIT needed)
  if (uniqueSortedSeats.length === 1) {
    const res = await pool.query(
      `UPDATE seats
       SET status = 'HELD',
           held_by = $1,
           hold_expires_at = CURRENT_TIMESTAMP + ($2 || ' seconds')::INTERVAL,
           version = version + 1
       WHERE event_id = $3
         AND seat_no = $4
         AND (
           status = 'AVAILABLE'
           OR (status = 'HELD' AND hold_expires_at < CURRENT_TIMESTAMP)
         )
       RETURNING event_id, seat_no, status, held_by, hold_expires_at, version`,
      [userId, String(holdTtlSec), eventId, uniqueSortedSeats[0]]
    );

    if (res.rowCount === 0) {
      return { acquired: false, conflictSeat: uniqueSortedSeats[0] };
    }
    return { acquired: true, seats: res.rows };
  }

  // Multi-seat path: all-or-nothing transaction with sorted lock order
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const seats = [];

    for (const seatNo of uniqueSortedSeats) {
      const res = await client.query(
        `UPDATE seats
         SET status = 'HELD',
             held_by = $1,
             hold_expires_at = CURRENT_TIMESTAMP + ($2 || ' seconds')::INTERVAL,
             version = version + 1
         WHERE event_id = $3
           AND seat_no = $4
           AND (
             status = 'AVAILABLE'
             OR (status = 'HELD' AND hold_expires_at < CURRENT_TIMESTAMP)
           )
         RETURNING event_id, seat_no, status, held_by, hold_expires_at, version`,
        [userId, String(holdTtlSec), eventId, seatNo]
      );

      if (res.rowCount === 0) {
        await client.query('ROLLBACK');
        return { acquired: false, conflictSeat: seatNo };
      }
      seats.push(res.rows[0]);
    }

    await client.query('COMMIT');
    return { acquired: true, seats };
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}

/**
 * Confirm held seats after payment succeeds.
 * Enforces ownership (held_by) and non-expiry (hold_expires_at >= CURRENT_TIMESTAMP).
 */
export async function confirmSeatBooking(pool, { eventId, seatNos, userId }) {
  const uniqueSortedSeats = [...new Set(seatNos)].sort((a, b) => a.localeCompare(b));
  const client = await pool.connect();

  try {
    await client.query('BEGIN');
    const booked = [];

    for (const seatNo of uniqueSortedSeats) {
      const res = await client.query(
        `UPDATE seats
         SET status = 'BOOKED',
             version = version + 1
         WHERE event_id = $1
           AND seat_no = $2
           AND status = 'HELD'
           AND held_by = $3
           AND hold_expires_at >= CURRENT_TIMESTAMP
         RETURNING event_id, seat_no, status, held_by, version`,
        [eventId, seatNo, userId]
      );

      if (res.rowCount === 0) {
        await client.query('ROLLBACK');
        return { confirmed: false, failedSeat: seatNo };
      }
      booked.push(res.rows[0]);
    }

    await client.query('COMMIT');
    return { confirmed: true, seats: booked };
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

### Step-by-Step Explanation

1. **Single-Hit Fast Path:** For a single seat, `acquireSeatHolds` executes **1 SQL statement** with no `BEGIN`/`COMMIT` overhead; PostgreSQL auto-commits the atomic `UPDATE ... RETURNING`.
2. **Lazy Expiry in `WHERE`:** Including `OR (status = 'HELD' AND hold_expires_at < CURRENT_TIMESTAMP)` makes expired seats immediately available to the next buyer without waiting for a reaper.
3. **Strict Confirmation Predicate:** `confirmSeatBooking` requires `status = 'HELD' AND held_by = $3 AND hold_expires_at >= CURRENT_TIMESTAMP`, guaranteeing User A cannot confirm after User B has reclaimed an expired hold.
4. **Monotonic `version` Column:** Every state transition increments `version`, giving downstream caches, WebSockets, or optimistic UI updates an unambiguous ordering token.
5. **Sorted Multi-Seat Locking:** Sorting `seatNos` prevents deadlocks when two groups overlap on a shared seat (e.g., `[A1, A2]` vs `[A2, A3]`).

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant U1 as User 1
    participant U2 as User 2
    participant DB as PostgreSQL (seats: evt_9, A12)

    U1->>DB: UPDATE seats SET status='HELD', held_by='u1', exp=10:07 WHERE ... AND (AVAILABLE OR expired)
    DB-->>U1: 1 row (HELD, version=2)
    U2->>DB: UPDATE seats SET status='HELD', held_by='u2', exp=10:07 WHERE ... AND (AVAILABLE OR expired)
    DB-->>U2: 0 rows -> 409 Conflict (Seat already held)

    Note over U1,DB: Time advances to 10:08 (hold expired!)
    U2->>DB: UPDATE seats SET status='HELD', held_by='u2', exp=10:15 WHERE ... AND (AVAILABLE OR expired)
    DB-->>U2: 1 row (HELD, held_by='u2', version=3)

    U1->>DB: Confirm: UPDATE seats SET status='BOOKED' WHERE held_by='u1' AND exp >= NOW()
    DB-->>U1: 0 rows -> Rejected (Hold expired / reclaimed by u2)
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE seats (
  event_id        TEXT NOT NULL,
  seat_no         TEXT NOT NULL,
  status          TEXT NOT NULL CHECK (status IN ('AVAILABLE', 'HELD', 'BOOKED')),
  held_by         TEXT,
  hold_expires_at TIMESTAMPTZ,
  version         INTEGER NOT NULL DEFAULT 1,
  PRIMARY KEY (event_id, seat_no),
  CONSTRAINT chk_held_fields CHECK (
    (status = 'AVAILABLE' AND held_by IS NULL AND hold_expires_at IS NULL)
    OR (status = 'HELD' AND held_by IS NOT NULL AND hold_expires_at IS NOT NULL)
    OR (status = 'BOOKED' AND held_by IS NOT NULL)
  )
);

-- Fast seat-map rendering and background cleanup of expired HELD rows
CREATE INDEX idx_seats_held_expiry
  ON seats (event_id, hold_expires_at)
  WHERE status = 'HELD';
```

---

## 8. Trace Tables (Naive vs Fixed)

Initial state: `event_id = 'E1'`, `seat_no = 'A12'`, `status = 'HELD'`, `held_by = 'u1'`, `hold_expires_at = 10:07:00`, `CURRENT_TIMESTAMP = 10:08:00`.

### Naive (Separate `SELECT` + `UPDATE` without `held_by` guard)

| Step | User 2 (Acquiring) | User 1 (Late Confirm) | Seat State |
| :--- | :--- | :--- | :--- |
| 1 | `SELECT` → `HELD` (blocked until cron!) | — | `HELD (u1)` |
| 2 | (Suppose cron resets to `AVAILABLE`) | `UPDATE status = 'BOOKED'` (no `held_by` check) | **`BOOKED (u1)` even though expired!** |

### Fixed (Lazy Expiry + Ownership Guard on Confirm)

| Step | User 2 (Acquiring at `10:08:00`) | User 1 (Late Confirm at `10:08:01`) | Seat State |
| :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE AVAILABLE OR (HELD AND exp < NOW())` | — | `HELD (u2, v=3)` |
| 2 | Returns `1 row` (`u2` holds `A12`) | `UPDATE ... WHERE status='HELD' AND held_by='u1' AND exp >= NOW()` | `HELD (u2, v=3)` |
| 3 | — | Returns **0 rows** → `409 Hold Expired` (refund payment) | **`HELD (u2, v=3)`** |

---

## 9. Round Trips, Locks & Consistency Level

- **Round Trips:** **1** SQL round trip for single-seat hold acquisition; `N` statements in 1 transaction (or 1 `ANY($4::text[])` batch update) for `N` seats.
- **Locks:** Row-level lock on `(event_id, seat_no)` held only for microseconds during `UPDATE`.
- **Consistency Level:** Safe at **`READ COMMITTED`**; `CURRENT_TIMESTAMP` is evaluated at statement/transaction start in PostgreSQL (use `clock_timestamp()` if long multi-statement transactions need intra-TX wall time).

---

## 10. Failure Modes & Edge Cases

1. **Seat Map UI Shows Stale `HELD` Seats:** Even though `acquireSeatHolds` reclaims expired holds lazily, a `SELECT` for rendering the stadium map must compute `CASE WHEN status = 'HELD' AND hold_expires_at < CURRENT_TIMESTAMP THEN 'AVAILABLE' ELSE status END` so users see expired seats as selectable immediately.
2. **User Re-Clicking Their Own Seat:** If `u1` refreshes the page and clicks `A12` again while `u1` already holds it, `status = 'HELD' AND hold_expires_at < CURRENT_TIMESTAMP` is false, so it returns 0 rows unless you allow `OR (status = 'HELD' AND held_by = :user_id)` to idempotently extend/return their existing hold.
3. **Grace Period Between Expiry and Payment:** Give payment confirmation a small clock/network buffer (e.g., display a 7-minute timer to the user, set `hold_expires_at = NOW() + 8 minutes` on the server) to minimize late-webhook conflicts.

---

## 11. Security & Privacy Notes

- **Seat-Locking Bots (Denial of Inventory):** Limit the number of active `HELD` seats per `user_id` (e.g., `SELECT COUNT(*) FROM seats WHERE event_id = $1 AND held_by = $2 AND status = 'HELD' AND hold_expires_at >= NOW()`) and require verified auth before holding.
- **Never Expose `held_by` to Other Users:** Seat-map APIs should return `{ seatNo, effectiveStatus }` (`AVAILABLE | UNAVAILABLE`), never another customer's `user_id`.

---

## 12. Datastore Variants

| Datastore | Implementation | Notes |
| :--- | :--- | :--- |
| **PostgreSQL** | Single `UPDATE ... WHERE ... RETURNING *` | Supports `RETURNING *` and partial index `WHERE status = 'HELD'` |
| **MySQL 8.0** | Same `UPDATE seats SET ... WHERE ...` + check `affectedRows === 1` | Use `UTC_TIMESTAMP()` consistently |
| **SQLite** | Same `UPDATE ... RETURNING *` (SQLite 3.35+) | Run inside `BEGIN IMMEDIATE` for concurrent requests |
| **Redis** | `SET seat:{eid}:{seat} {userId} NX EX {ttl}` (acquire) + Lua check-owner-and-persist (confirm) | Fast, but `BOOKED` state must still be durable in SQL |
| **MongoDB / DynamoDB** | `UpdateItem` with `ConditionExpression: status = :avail OR (status = :held AND exp < :now)` | Atomic per seat; use `TransactWriteItems` for multi-seat groups |
| **Client State** | Local countdown timer + optimistic seat selection highlight | Visual only; server `UPDATE` decides ownership |

---

## 13. Test Checklist

- [ ] **Concurrent Contention:** 50 parallel `acquireSeatHolds` calls for `A12`; verify 1 succeeds (`version = 2`) and 49 get `acquired: false`.
- [ ] **Lazy Expiry Reclaim:** Hold `A12` with `holdTtlSec = 1`, wait 2 seconds (with no reaper running), then acquire with `u2`; verify `u2` succeeds (`held_by = 'u2'`, `version = 3`).
- [ ] **Late Confirm Rejection:** After `u2` reclaims `A12`, call `confirmSeatBooking` as `u1`; verify `confirmed: false` and `A12` remains held by `u2`.
- [ ] **All-or-Nothing Group Booking:** Hold `A11` (`AVAILABLE`) and `A12` (`BOOKED`) together; verify `acquired: false` and `A11` rolls back to `AVAILABLE`.

---

## 14. When NOT to Use It

- **General Admission / Unassigned Seating:** If tickets have no seat numbers ("1,000 GA tickets"), use [Inventory Reservation and Oversell Prevention](./03-inventory-reservation-and-oversell-prevention.md) instead of 1,000 individual rows.

---

## 15. Related Patterns

- [Inventory Reservation and Oversell Prevention](./03-inventory-reservation-and-oversell-prevention.md) — Fungible SKU stock counts with holds and reaper.
- [Optimistic vs Pessimistic Decision Guide](../02-locking/00-optimistic-vs-pessimistic-decision-guide.md) — Using `version` columns for conflict detection.
- [Lock Ordering and Deadlock Avoidance](../02-locking/05-lock-ordering-and-deadlock-avoidance.md) — Sorting `seatNos` for group bookings.

---

## 16. Interview Questions

1. **Why include `OR (status = 'HELD' AND hold_expires_at < CURRENT_TIMESTAMP)` directly in the `Acquire Hold` `UPDATE`?**
   <details><summary>Answer</summary>
   It provides **lazy expiry**: the moment `hold_expires_at` passes, any incoming buyer can atomically reclaim the seat in 1 query without waiting for a background cron job to sweep it back to `AVAILABLE`.
   </details>

2. **What breaks if `Confirm Booking` only checks `WHERE event_id = :eid AND seat_no = :seat AND status = 'HELD'` without `held_by = :user_id` and `hold_expires_at >= CURRENT_TIMESTAMP`?**
   <details><summary>Answer</summary>
   If User A's hold expired and User B acquired a new hold (`status = 'HELD', held_by = 'B'`), User A's delayed payment webhook would see `status = 'HELD'` and erroneously book User B's seat for User A.
   </details>

3. **How do you handle a user booking 4 adjacent seats (`A10–A13`) so they never get stuck with only 2 seats if someone else grabs `A12`?**
   <details><summary>Answer</summary>
   Sort `seatNos` ascending (`A10, A11, A12, A13`) and execute the guarded `UPDATE` for each seat inside a single ACID database transaction. If any seat returns 0 rows, `ROLLBACK` immediately releases the earlier seats.
   </details>

---

## 17. Exercises

1. **Idempotent Re-Hold for Same User:** Modify `acquireSeatHolds` so if `held_by = $1` and the hold has not expired, it extends `hold_expires_at` instead of returning `acquired: false`.
2. **Batch Multi-Seat Update:** Rewrite the multi-seat loop into a single `UPDATE seats ... WHERE event_id = $3 AND seat_no = ANY($4::text[]) ... RETURNING *` statement and verify `res.rowCount === uniqueSortedSeats.length` before committing.

---

## 18. Summary

- Model discrete seats with `status` (`AVAILABLE | HELD | BOOKED`), `held_by`, `hold_expires_at`, and `version`.
- **Acquire Hold in 1 hit** with lazy expiry (`status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires_at < CURRENT_TIMESTAMP)`).
- **Confirm Booking** strictly with `status = 'HELD' AND held_by = :user_id AND hold_expires_at >= CURRENT_TIMESTAMP`.

---

## 19. Further Reading

- Martin Kleppmann: *Designing Data-Intensive Applications* (Chapter 7: Conditional Updates & Uniqueness)
- Ticketmaster Tech Blog: *Designing High-Concurrency Seat Selection Systems*

---
**Navigation:** [Previous: Inventory Reservation and Oversell Prevention](./03-inventory-reservation-and-oversell-prevention.md) | [Section Index](./README.md) | [Next: Double-Spend Prevention for Wallets](./05-double-spend-prevention-for-wallets.md)
