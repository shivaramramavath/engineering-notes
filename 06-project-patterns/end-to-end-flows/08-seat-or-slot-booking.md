# End-to-End Flow 08: Seat or Slot Booking

> **Intent:** Reserve high-contention seats or time slots in 1 atomic conditional `UPDATE` with self-expiring holds, and confirm bookings with an ownership + expiry guard.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both (Browser, API, Primary DB) |
| **Prerequisites** | [Conditional Update (Compare-and-Set)](../data-access/02-update/01-conditional-update-compare-and-set.md), [Optimistic Locking with a Version Column](../data-access/02-update/04-optimistic-locking-with-a-version-column.md), [Select-Then-Update Anti-Pattern](../anti-patterns-and-decisions/01-select-then-update.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), Redis (optional seat-map cache) |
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

Ticketed events, appointment schedulers, and flight check-ins all face extreme contention on a single seat or time slot (`A12`):

1. **Double booking:** Two users click seat `A12` at the same second. A naive `SELECT status` -> `UPDATE status = 'HELD'` lets both users proceed to checkout for the same seat.
2. **Abandoned holds:** A user selects `A12` and closes their browser tab without paying. If holds don't expire automatically—or require a slow cron job to unlock—the seat stays unavailable for hours.
3. **Late-payment hijack:** User A's 10-minute hold expires, User B holds `A12`, and then User A's delayed payment completes and overwrites `BOOKED` for User A.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Check-then-update race + no hold expiry or ownership check on confirm
async function naiveHoldSeat(db, eventId, seatCode, userId) {
  const seat = await db.query(
    'SELECT status FROM seats WHERE event_id = $1 AND seat_code = $2',
    [eventId, seatCode]
  );
  if (seat.rows[0]?.status !== 'AVAILABLE') {
    return { status: 409, error: 'Seat unavailable' };
  }
  await db.query(
    "UPDATE seats SET status = 'HELD', held_by = $1 WHERE event_id = $2 AND seat_code = $3",
    [userId, eventId, seatCode]
  );
  return { status: 200 };
}
```

**Why this fails:**
- **Lost update race:** Two concurrent callers both see `status === 'AVAILABLE'` and both overwrite `held_by`; the second user silently steals the seat from the first!
- **Stuck holds:** Without `hold_expires_at < NOW()` in the predicate, expired holds block new buyers until a sweeper runs.
- **Unverified confirmation:** Confirming without `AND held_by = $uid AND hold_expires_at >= NOW()` lets an expired hold steal a seat.

---

## 3. Forces and Constraints

- **1-hit atomic claim:** Checking availability (including expired holds) and claiming the hold must happen in a single `UPDATE ... WHERE ... RETURNING *`.
- **Self-healing expiry:** Expired holds (`status = 'HELD' AND hold_expires_at < NOW()`) should be immediately reclaimable by the next buyer without waiting for a background sweeper.
- **Strict confirmation guard:** Transitioning `HELD -> BOOKED` must verify `held_by = :userId` and `hold_expires_at >= NOW()`.
- **Conflict UX:** When `0` rows are updated, return `409 Conflict` so the UI immediately refreshes the seat map.

---

## 4. The Pattern

1. **Hold (`POST /events/:id/seats/:code/hold`):** Run 1 conditional `UPDATE`:
   ```sql
   UPDATE seats
   SET status = 'HELD',
       held_by = $3,
       hold_expires_at = $4,
       version = version + 1
   WHERE event_id = $1
     AND seat_code = $2
     AND (
       status = 'AVAILABLE'
       OR (status = 'HELD' AND hold_expires_at < $5)
     )
   RETURNING *;
   ```
   If 0 rows are returned, return **`409 Conflict`** and prompt the browser to refresh the seat map.
2. **Confirm (`POST /events/:id/seats/:code/confirm` or inside payment webhook):** Run 1 conditional `UPDATE`:
   ```sql
   UPDATE seats
   SET status = 'BOOKED',
       booked_at = $4,
       version = version + 1
   WHERE event_id = $1
     AND seat_code = $2
     AND status = 'HELD'
     AND held_by = $3
     AND hold_expires_at >= $4
   RETURNING *;
   ```
   If 0 rows are returned, the hold expired or was claimed by someone else—return `409` (or trigger an automatic refund if payment already settled).

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> HELD: "1-hit UPDATE (held_by, expires + 10m)"
    HELD --> HELD: "Expired hold reclaimed by new user"
    HELD --> AVAILABLE: "Explicit release (Cancel)"
    HELD --> BOOKED: "Confirm WHERE held_by=uid AND expires >= NOW()"
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE SeatRepo
    tryHoldSeat(eventId, seatCode, userId, now, expiresAt) -> Seat | NULL
    tryBookSeat(eventId, seatCode, userId, now) -> Seat | NULL
    releaseHold(eventId, seatCode, userId) -> Boolean
END INTERFACE

FUNCTION holdSeat(repo, clock, eventId, seatCode, userId)
    now = CALL clock.now()
    expiresAt = now + 600 // 10-minute hold

    seat = CALL repo.tryHoldSeat(eventId, seatCode, userId, now, expiresAt)
    IF seat == NULL
        RETURN { status: 409, error: "Seat is no longer available" }
    END IF

    RETURN { status: 200, seat: seat }
END FUNCTION

FUNCTION confirmSeatBooking(repo, clock, eventId, seatCode, userId)
    now = CALL clock.now()
    seat = CALL repo.tryBookSeat(eventId, seatCode, userId, now)
    IF seat == NULL
        RETURN { status: 409, error: "Seat hold expired or not owned by user" }
    END IF

    RETURN { status: 200, seat: seat }
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Ports & Adapters implementation (ES2024+)
const HOLD_DURATION_MS = 10 * 60 * 1000;

export async function holdSeat(
  { seatRepo, clock },
  { eventId, seatCode, userId }
) {
  const now = clock.now();
  const holdExpiresAt = new Date(now.getTime() + HOLD_DURATION_MS);

  // 1 DB hit: claims AVAILABLE or expired HELD seat atomically.
  const seat = await seatRepo.tryAcquireHold({
    eventId,
    seatCode,
    userId,
    now,
    holdExpiresAt,
  });

  if (!seat) {
    return {
      status: 409,
      body: {
        error: 'Seat is currently held or booked by another user',
        code: 'SEAT_UNAVAILABLE',
      },
    };
  }

  return {
    status: 200,
    body: {
      eventId: seat.eventId,
      seatCode: seat.seatCode,
      status: seat.status,
      holdExpiresAt: seat.holdExpiresAt.toISOString(),
      version: seat.version,
    },
  };
}

export async function confirmSeatBooking(
  { seatRepo, clock },
  { eventId, seatCode, userId }
) {
  const now = clock.now();

  // 1 DB hit: transitions HELD -> BOOKED only if owned by userId and unexpired.
  const booked = await seatRepo.tryConfirmBooking({
    eventId,
    seatCode,
    userId,
    now,
  });

  if (!booked) {
    return {
      status: 409,
      body: {
        error: 'Hold has expired or belongs to another user',
        code: 'HOLD_EXPIRED',
      },
    };
  }

  return { status: 200, body: booked };
}
```

### Step-by-Step Explanation
1. **Single-query hold acquisition:** `tryAcquireHold` combines availability checking, expired-hold reclamation (`hold_expires_at < now`), and `version + 1` in one `UPDATE ... RETURNING *`.
2. **No sweeper dependency:** Even if no background job cleans up abandoned holds, any user can immediately claim a seat whose `hold_expires_at` has passed.
3. **`409 Conflict` signal:** When `seat` is `null`, the API returns `409` with `SEAT_UNAVAILABLE`, instructing the frontend to re-fetch the live seat map.
4. **Ownership + expiry check on confirm:** `tryConfirmBooking` requires `status = 'HELD' AND held_by = $userId AND hold_expires_at >= $now` so an expired hold can never overwrite a new buyer's hold.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant U1 as User 1 Browser
    participant U2 as User 2 Browser
    participant A as API
    participant D as Primary DB

    par Concurrent clicks on A12
        U1->>A: POST /events/5/seats/A12/hold
        U2->>A: POST /events/5/seats/A12/hold
    end

    A->>D: User 1: UPDATE seats SET status='HELD' WHERE ... RETURNING *
    A->>D: User 2: UPDATE seats (waits on row lock)
    D-->>A: User 1 gets 1 row (HELD, version=2)
    A-->>U1: 200 OK (holdExpiresAt = +10m)
    D-->>A: User 2 resumes -> sees status='HELD' -> 0 rows
    A-->>U2: 409 Conflict (UI refreshes seat map)

    Note over U1,D: User 1 completes payment within 10m
    U1->>A: POST /events/5/seats/A12/confirm
    A->>D: UPDATE seats SET status='BOOKED' WHERE held_by=U1 AND expires >= NOW()
    D-->>A: 1 row (BOOKED, version=3)
    A-->>U1: 200 OK
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE seats (
    event_id        BIGINT NOT NULL REFERENCES events(id),
    seat_code       TEXT NOT NULL,
    status          TEXT NOT NULL CHECK (status IN ('AVAILABLE', 'HELD', 'BOOKED')),
    held_by         BIGINT NULL REFERENCES users(id),
    hold_expires_at TIMESTAMPTZ NULL,
    booked_at       TIMESTAMPTZ NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    PRIMARY KEY (event_id, seat_code)
);

-- Fast lookup for seat map rendering & optional expired-hold sweeper
CREATE INDEX ix_seats_event_status ON seats (event_id, status, hold_expires_at);
```

---

## 8. Trace Tables (Naive vs Fixed)

**Naive (`SELECT` then `UPDATE`):**

| Step | User 1 | User 2 | `seats(A12)` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT` -> `AVAILABLE` | `SELECT` -> `AVAILABLE` | `AVAILABLE` | Both think seat is free |
| 2 | `UPDATE held_by = U1` | — | `HELD (U1)` | U1 proceeds to pay |
| 3 | — | `UPDATE held_by = U2` | **`HELD (U2)`** | **U2 silently overwrites U1!** |

**Fixed (1-Hit Conditional `UPDATE`):**

| Step | User 1 | User 2 | `seats(A12)` | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE AVAILABLE OR expired` | `UPDATE ... WHERE AVAILABLE OR expired` (blocks on row lock) | `AVAILABLE -> HELD (U1)` | U1 acquires row lock & commits |
| 2 | Returns `200` (1 row) | Resumes `UPDATE`, predicate evaluates `FALSE` | `HELD (U1)` | **U2 gets `0` rows -> `409 Conflict`** |

---

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2+ (`SELECT` + `UPDATE`).
- **Fixed round trips:** **1 DB round trip** for hold; **1 DB round trip** for confirm.
- **Locking / Isolation:** Single-row exclusive lock held only for the duration of the `UPDATE` under `READ COMMITTED`. No long-lived pessimistic `SELECT ... FOR UPDATE` across user think-time!

---

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **User 1 double-clicks Hold** | 2nd request sees `held_by = U1` and returns `409` | Include `OR (status = 'HELD' AND held_by = $3)` if you want idempotent hold refresh for the same user |
| **Payment succeeds after 10m hold expired** | `tryConfirmBooking` returns `0` rows | Never force-book; trigger automatic refund via Outbox and notify user |
| **User clicks Back / cancels checkout** | Seat remains `HELD` until 10m expiry | Expose `DELETE /events/:id/seats/:code/hold` (`WHERE held_by = $uid AND status = 'HELD'`) to release immediately |
| **Clock skew between API nodes** | `clock.now()` differs slightly across servers | Use DB `NOW()` in SQL predicates so all nodes share one authoritative clock |

---

## 11. Security & Privacy Notes

- **Authorization:** Always verify `held_by = authenticatedUserId` on release and confirmation; never accept `held_by` from the request body.
- **Hold hoarding / DoS:** Limit max concurrent active holds per user (`SELECT COUNT(*) ... WHERE held_by = $uid AND status = 'HELD' AND hold_expires_at >= NOW()`) to prevent bots from locking an entire stadium.

---

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE seats SET ... WHERE (status = 'AVAILABLE' OR hold_expires_at < NOW()) RETURNING *` | 1 round trip; use DB `NOW()` |
| **MySQL** | `UPDATE seats SET ... WHERE ...` + `SELECT` if needed (check `affectedRows === 1`) | No `UPDATE ... RETURNING` in MySQL 8.0 |
| **SQLite** | `UPDATE seats SET ... WHERE ... RETURNING *` (3.35+) | Use `datetime('now')` consistently |
| **MongoDB** | `findOneAndUpdate({ eventId, seatCode, $or: [{ status: 'AVAILABLE' }, { status: 'HELD', holdExpiresAt: { $lt: now } }] }, { $set: { ... }, $inc: { version: 1 } })` | Atomic per document |
| **DynamoDB** | `UpdateItem` with `ConditionExpression: "#s = :avail OR (#s = :held AND holdExpiresAt < :now)"` | Single-item conditional write |
| **Redis** | `SET seat:<eid>:<code> <uid> NX EX 600` (for temporary holds) + Lua CAS for confirm | Durable `BOOKED` state should still live in primary DB |

---

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Seat `AVAILABLE` -> Hold -> Confirm within 10m | Hold `200` (`version=2`), Confirm `200` (`BOOKED`, `version=3`) |
| Concurrent hold race | 10 users request `A12` simultaneously | Exactly 1 returns `200`, 9 return `409` |
| Expired hold takeover | User 1 holds `A12`; clock advances +11m; User 2 holds `A12` | User 2 succeeds (`200`, `held_by = U2`); User 1 confirm returns `409` |
| Wrong-user confirm | User 1 holds `A12`; User 2 calls `/confirm` | `409 Conflict`, seat stays `HELD` by User 1 |

---

## 14. When NOT to Use It

- **General-admission (unassigned) tickets:** Don't create 50,000 individual `seats` rows for general admission; use an atomic inventory counter (`available >= qty`) as in [Flow 06](./06-create-order-with-idempotency.md).

---

## 15. Related Patterns

- [Conditional Update (Compare-and-Set)](../data-access/02-update/01-conditional-update-compare-and-set.md)
- [Optimistic Locking with a Version Column](../data-access/02-update/04-optimistic-locking-with-a-version-column.md)
- [Conflict Handling 409/412 UI](../frontend/02-mutations/02-conflict-handling-409-412-ui.md)
- [Select-Then-Update Anti-Pattern](../anti-patterns-and-decisions/01-select-then-update.md)
- [Flow 06: Create Order with Idempotency](./06-create-order-with-idempotency.md)

---

## 16. Interview Questions

<details>
<summary>1. How do you make seat holds self-healing without relying on a cron job to unlock abandoned seats?</summary>
Include `OR (status = 'HELD' AND hold_expires_at < NOW())` directly in the hold `UPDATE`'s `WHERE` clause. Any expired hold is immediately claimable by the next buyer in 1 round trip, even if no background sweeper has run yet.
</details>

<details>
<summary>2. What happens if a user's payment webhook arrives *after* their 10-minute seat hold expired?</summary>
The `UPDATE seats SET status = 'BOOKED' WHERE ... AND held_by = $uid AND hold_expires_at >= NOW()` returns 0 rows. The system must **not** double-book the seat; instead, it emits a refund job via Outbox and notifies the customer.
</details>

<details>
<summary>3. Why use a conditional `UPDATE` instead of `SELECT ... FOR UPDATE` across the checkout flow?</summary>
Holding a database row lock while a user enters credit card details for 5 minutes would block connections and cause lock timeouts. A conditional `UPDATE` holds the row lock for microseconds and models the 10-minute hold as data (`status`, `hold_expires_at`).
</details>

---

## 17. Exercises

<details>
<summary>Exercise 1: Add an explicit "Release Hold" endpoint when the user clicks Cancel</summary>

```sql
UPDATE seats
SET status = 'AVAILABLE',
    held_by = NULL,
    hold_expires_at = NULL,
    version = version + 1
WHERE event_id = $1
  AND seat_code = $2
  AND status = 'HELD'
  AND held_by = $3
RETURNING seat_code, version;
```
</details>

---

## 18. Summary

- Claim seats in 1 conditional `UPDATE ... WHERE (status = 'AVAILABLE' OR hold_expires_at < NOW()) RETURNING *`.
- Return `409 Conflict` when 0 rows match so the client refreshes the seat map.
- Confirm bookings with `WHERE status = 'HELD' AND held_by = $uid AND hold_expires_at >= NOW()`.
- Use the database's `NOW()` to avoid API-server clock skew.

---

## 19. Further Reading

- [PostgreSQL Concurrency Control (`READ COMMITTED`)](https://www.postgresql.org/docs/current/transaction-iso.html)
- [Martin Fowler: Optimistic Offline Lock](https://martinfowler.com/eaaCatalog/optimisticOfflineLock.html)

---

**Navigation:** [Previous: Checkout and Payment Webhook](./07-checkout-and-payment-webhook.md) | [Section Index](./README.md) | [Next: File Upload and Processing](./09-file-upload-and-processing.md)
