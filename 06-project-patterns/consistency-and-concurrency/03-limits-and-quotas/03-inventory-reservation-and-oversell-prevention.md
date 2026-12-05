# Inventory Reservation and Oversell Prevention

> **Intent:** Guarantee zero overselling under flash-sale concurrency in **1 atomic SQL statement** + time-bounded reservation holds.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Consistency & Concurrency — Limits and Quotas |
| **Prerequisites** | [Quota and Credit Systems](./02-quota-and-credit-systems.md), [Lock Ordering and Deadlock Avoidance](../02-locking/05-lock-ordering-and-deadlock-avoidance.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite, Redis (optional flash-sale cache) |
| **Estimated Time** | 30–35 minutes |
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

During a flash sale or limited-edition drop, thousands of shoppers click "Checkout" on the last 5 units of a SKU simultaneously. Your system must:
1. **Never oversell** (`available` must never go below `0`).
2. **Hold stock briefly** (e.g., 10 minutes) while the user enters payment details, without permanently losing stock if the user abandons the tab.
3. **Never double-release** stock if a background expiry reaper and a manual cancellation run at the same time.
4. **Avoid deadlocks** when a single cart reserves multiple SKUs concurrently.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Check stock with SELECT, then decrement in a second query
async function naiveReserveStock(db, sku, qty) {
  const item = await db.queryOne('SELECT available FROM inventory WHERE sku = $1', [sku]);
  if (!item || item.available < qty) {
    throw new Error('Out of stock');
  }

  // Race window: 50 buyers all read available = 1 and all proceed!
  await db.query('UPDATE inventory SET available = available - $1 WHERE sku = $2', [qty, sku]);
}
```

### Why It Fails

1. **Classic Oversell Race:** Under `READ COMMITTED`, 50 concurrent checkout requests all read `available = 1`, all pass `item.available < 1`, and all decrement `available`, driving it to `-49`.
2. **Extra Round Trip:** `SELECT` + `UPDATE` doubles latency on the hottest row in the database.
3. **Abandonment Leak:** Decrementing `available` without a `reservations` record and `expires_at` means abandoned checkouts permanently vanish stock until manual intervention.
4. **Reaper Double-Credit Race:** If a naive reaper selects expired holds and then adds `qty` back to `available`, two concurrent reapers (or a reaper + user cancel) can add `qty` back twice, creating phantom inventory.

---

## 3. Forces and Constraints

- **1-Statement Atomic Reservation:**
  ```sql
  UPDATE inventory
  SET available = available - :qty, reserved = reserved + :qty
  WHERE sku = :sku AND available >= :qty
  RETURNING available, reserved;
  ```
- **Round Trips:** **1** (vs `SELECT` + `UPDATE` race).
- **Time-Bounded Holds:** Every reservation row records `(order_id, sku, qty, status = 'HELD', expires_at)`.
- **Atomic Reaper:** A background reaper releases `status = 'HELD' AND expires_at < NOW()` back to `available = available + qty` atomically in 1 transaction (using `UPDATE ... RETURNING` or `FOR UPDATE SKIP LOCKED` so a hold can only transition from `'HELD'` → `'EXPIRED'` once).
- **Multi-SKU Deadlock Prevention:** Always sort cart items by `sku ASC` before reserving.

---

## 4. The Pattern

```mermaid
stateDiagram-v2
    [*] --> HELD: "Reserve (available -= qty, reserved += qty)"
    HELD --> CONFIRMED: "Payment succeeded (reserved -= qty)"
    HELD --> RELEASED: "User cancelled (available += qty, reserved -= qty)"
    HELD --> EXPIRED: "Reaper (expires_at < NOW(): available += qty, reserved -= qty)"
    CONFIRMED --> [*]
    RELEASED --> [*]
    EXPIRED --> [*]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION reserveCart(db, orderId, items, ttlSeconds):
  ASSERT items IS NOT EMPTY
  // Sort by SKU ascending to prevent multi-SKU deadlocks
  sortedItems = SORT(items, BY sku ASC)

  BEGIN TRANSACTION
    FOR EACH item IN sortedItems:
      ASSERT item.qty > 0
      row = QUERY_ONE("
        UPDATE inventory
        SET available = available - :qty, reserved = reserved + :qty
        WHERE sku = :sku AND available >= :qty
        RETURNING available, reserved
      ")
      IF row IS NULL:
        ROLLBACK
        RETURN { ok: FALSE, failedSku: item.sku }

      EXEC("
        INSERT INTO inventory_reservations (order_id, sku, qty, status, expires_at)
        VALUES (:orderId, :sku, :qty, 'HELD', NOW() + :ttlSeconds)
      ")
  COMMIT
  RETURN { ok: TRUE }

FUNCTION reapExpiredReservations(db, batchSize):
  BEGIN TRANSACTION
    expired = QUERY_ALL("
      UPDATE inventory_reservations
      SET status = 'EXPIRED', updated_at = NOW()
      WHERE id IN (
        SELECT id FROM inventory_reservations
        WHERE status = 'HELD' AND expires_at < NOW()
        ORDER BY expires_at ASC
        LIMIT :batchSize
        FOR UPDATE SKIP LOCKED
      )
      RETURNING sku, qty
    ")

    // Aggregate by SKU and sort by SKU ASC before updating inventory
    totalsBySku = SUM_BY_SKU_SORTED(expired)
    FOR EACH (sku, totalQty) IN totalsBySku:
      EXEC("
        UPDATE inventory
        SET available = available + :totalQty, reserved = reserved - :totalQty
        WHERE sku = :sku
      ")
  COMMIT
  RETURN LENGTH(expired)
```

### Clean JavaScript Implementation

```js
/**
 * Atomically reserve 1 or more SKUs for an order with a time-bounded hold.
 * Sorts items by SKU ascending to prevent deadlocks across concurrent multi-item carts.
 *
 * @param {object} pool - PostgreSQL pool
 * @param {{ orderId: string, items: Array<{ sku: string, qty: number }>, holdTtlSec?: number }} params
 */
export async function reserveInventory(pool, { orderId, items, holdTtlSec = 600 }) {
  if (!Array.isArray(items) || items.length === 0) {
    throw new Error('items must be a non-empty array');
  }

  // Merge duplicate SKUs in the same cart and sort deterministically by sku ASC
  const merged = new Map();
  for (const { sku, qty } of items) {
    if (!Number.isInteger(qty) || qty <= 0) {
      throw new Error(`Invalid qty for sku ${sku}`);
    }
    merged.set(sku, (merged.get(sku) || 0) + qty);
  }
  const sortedItems = [...merged.entries()].sort(([a], [b]) => a.localeCompare(b));

  const client = await pool.connect();
  try {
    await client.query('BEGIN');

    for (const [sku, qty] of sortedItems) {
      const res = await client.query(
        `UPDATE inventory
         SET available = available - $1,
             reserved = reserved + $1
         WHERE sku = $2 AND available >= $1
         RETURNING available, reserved`,
        [qty, sku]
      );

      if (res.rowCount === 0) {
        await client.query('ROLLBACK');
        return { reserved: false, outOfStockSku: sku };
      }

      await client.query(
        `INSERT INTO inventory_reservations (order_id, sku, qty, status, expires_at)
         VALUES ($1, $2, $3, 'HELD', NOW() + ($4 || ' seconds')::INTERVAL)
         ON CONFLICT (order_id, sku) DO NOTHING`,
        [orderId, sku, qty, String(holdTtlSec)]
      );
    }

    await client.query('COMMIT');
    return { reserved: true };
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}

/**
 * Confirm held reservations once payment succeeds.
 * Rejects if any hold was already expired/reaped.
 */
export async function confirmInventoryReservation(pool, orderId) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');

    const held = await client.query(
      `UPDATE inventory_reservations
       SET status = 'CONFIRMED', updated_at = NOW()
       WHERE order_id = $1 AND status = 'HELD' AND expires_at >= NOW()
       RETURNING sku, qty`,
      [orderId]
    );

    if (held.rowCount === 0) {
      await client.query('ROLLBACK');
      return { confirmed: false, reason: 'HOLD_EXPIRED_OR_MISSING' };
    }

    const sorted = held.rows.sort((a, b) => a.sku.localeCompare(b.sku));
    for (const { sku, qty } of sorted) {
      await client.query(
        `UPDATE inventory
         SET reserved = reserved - $1
         WHERE sku = $2 AND reserved >= $1`,
        [qty, sku]
      );
    }

    await client.query('COMMIT');
    return { confirmed: true, items: sorted };
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}

/**
 * Background reaper: atomically expire timed-out HELD reservations and restore stock.
 */
export async function reapExpiredReservations(pool, batchSize = 100) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');

    const expired = await client.query(
      `UPDATE inventory_reservations
       SET status = 'EXPIRED', updated_at = NOW()
       WHERE id IN (
         SELECT id
         FROM inventory_reservations
         WHERE status = 'HELD' AND expires_at < NOW()
         ORDER BY expires_at ASC
         LIMIT $1
         FOR UPDATE SKIP LOCKED
       )
       RETURNING sku, qty`,
      [batchSize]
    );

    if (expired.rowCount === 0) {
      await client.query('COMMIT');
      return 0;
    }

    const totals = new Map();
    for (const row of expired.rows) {
      totals.set(row.sku, (totals.get(row.sku) || 0) + Number(row.qty));
    }

    for (const [sku, qty] of [...totals.entries()].sort(([a], [b]) => a.localeCompare(b))) {
      await client.query(
        `UPDATE inventory
         SET available = available + $1,
             reserved = reserved - $1
         WHERE sku = $2`,
        [qty, sku]
      );
    }

    await client.query('COMMIT');
    return expired.rowCount;
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

### Step-by-Step Explanation

1. **Deterministic SKU Ordering (`sort(([a], [b]) => a.localeCompare(b))`):** If Cart 1 reserves `(SKU-A, SKU-B)` and Cart 2 reserves `(SKU-B, SKU-A)`, sorting guarantees both acquire row locks in `SKU-A` → `SKU-B` order, eliminating cyclic deadlocks.
2. **1-Statement Guarded Decrement:** `UPDATE inventory SET available = available - $1, reserved = reserved + $1 WHERE sku = $2 AND available >= $1` atomically checks and moves units from `available` to `reserved` in a single round trip.
3. **Time-Bounded Hold Record:** Inserting `(order_id, sku, qty, 'HELD', expires_at)` inside the same transaction ensures that if the transaction rolls back on a later SKU in the cart, all earlier SKUs roll back too.
4. **Confirm Guard (`status = 'HELD' AND expires_at >= NOW()`):** Payment confirmation only succeeds if the hold hasn't expired; if the reaper already reclaimed the stock, confirmation fails cleanly instead of letting `reserved` go negative.
5. **Concurrent-Safe Reaper (`FOR UPDATE SKIP LOCKED`):** Multiple reaper workers can run in parallel without blocking each other or double-restoring the same expired hold.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant B1 as Buyer 1 (qty=1)
    participant B2 as Buyer 2 (qty=1)
    participant DB as PostgreSQL (inventory: available=1, reserved=0)
    participant Reaper as Expiry Reaper

    par Flash Sale Spike
        B1->>DB: UPDATE inventory SET available=available-1, reserved=reserved+1 WHERE sku='X' AND available>=1
        B2->>DB: UPDATE inventory SET available=available-1, reserved=reserved+1 WHERE sku='X' AND available>=1
    end
    DB-->>B1: 1 row (available=0, reserved=1) + INSERT HELD
    DB-->>B2: 0 rows (Out of stock!)
    Note over B1: Buyer 1 abandons checkout for 10 mins
    Reaper->>DB: UPDATE inventory_reservations SET status='EXPIRED' WHERE status='HELD' AND expires_at < NOW()
    DB-->>Reaper: Returned (sku='X', qty=1)
    Reaper->>DB: UPDATE inventory SET available=available+1, reserved=reserved-1 WHERE sku='X'
    Note over DB: Stock restored cleanly: available=1, reserved=0
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE inventory (
  sku        TEXT PRIMARY KEY,
  available  INTEGER NOT NULL CHECK (available >= 0),
  reserved   INTEGER NOT NULL DEFAULT 0 CHECK (reserved >= 0)
);

CREATE TABLE inventory_reservations (
  id          BIGSERIAL PRIMARY KEY,
  order_id    TEXT NOT NULL,
  sku         TEXT NOT NULL REFERENCES inventory (sku),
  qty         INTEGER NOT NULL CHECK (qty > 0),
  status      TEXT NOT NULL CHECK (status IN ('HELD', 'CONFIRMED', 'RELEASED', 'EXPIRED')),
  expires_at  TIMESTAMPTZ NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (order_id, sku)
);

-- Partial index keeps the expiry reaper fast even with millions of historical rows
CREATE INDEX idx_reservations_held_expires
  ON inventory_reservations (expires_at)
  WHERE status = 'HELD';
```

---

## 8. Trace Tables (Naive vs Fixed)

Initial state: `sku = 'SNEAKER-1'`, `available = 1`, `reserved = 0`. Two buyers attempt `qty = 1` simultaneously.

### Naive (`SELECT` then `UPDATE`)

| Step | Buyer 1 | Buyer 2 | `available` |
| :--- | :--- | :--- | :--- |
| 1 | `SELECT available` → `1` (`>= 1` OK) | `SELECT available` → `1` (`>= 1` OK) | `1` |
| 2 | `UPDATE available = available - 1` | — | `0` |
| 3 | — | `UPDATE available = available - 1` | **`-1` (Oversold!)** |

### Fixed (Guarded `UPDATE ... WHERE available >= qty`)

| Step | Buyer 1 | Buyer 2 | `available` | `reserved` |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE available >= 1` (gets row lock) | `UPDATE ... WHERE available >= 1` (waits) | `1` | `0` |
| 2 | Returns `1 row` (`available=0, reserved=1`), commits | Wakes up, re-evaluates `0 >= 1` → **0 rows** | `0` | `1` |
| 3 | — | Rolls back → **409 Out of Stock** | **`0`** | **`1`** |

---

## 9. Round Trips, Locks & Consistency Level

- **Round Trips:** **1** SQL statement for a single-SKU stock check-and-reserve (plus 1 `INSERT` if tracking holds in the same TX).
- **Locks:** Row-level lock on `inventory(sku)` held only during the transaction; ordered by `sku ASC` to guarantee deadlock freedom.
- **Consistency Level:** Safe under **`READ COMMITTED`** because `UPDATE` evaluates `available >= :qty` against the latest committed row version.

---

## 10. Failure Modes & Edge Cases

1. **Payment Succeeds Just After Reaper Expires the Hold:** If a payment webhook arrives at `t = 10:01` after the reaper expired the hold at `t = 10:00`, `confirmInventoryReservation` returns `HOLD_EXPIRED_OR_MISSING`. Either attempt a fresh re-reserve for `order_id` or automatically issue a payment refund.
2. **Hot-SKU Contention (10,000+ RPS on 1 SKU):** A single `inventory` row in PostgreSQL caps around a few thousand updates/sec. For mega-drops, shard the SKU into `N` inventory buckets (`sku#0..N-1`) or pre-load stock into a Redis Lua queue/counter and persist asynchronously.
3. **Partial Cart Failure:** If Item 1 succeeds and Item 2 is out of stock, `ROLLBACK` undoes Item 1 automatically because both run in one transaction.

---

## 11. Security & Privacy Notes

- **Hold-Hoarding / Denial-of-Inventory Attack:** Bots can reserve all stock in fake carts every 10 minutes without paying. Mitigate by requiring authentication (or CAPTCHA / rate limit per IP/user) before reserving, capping max `qty` per order, and keeping `holdTtlSec` short (5–10 minutes).
- **Server-Side `qty` & `sku` Validation:** Reject `qty <= 0` and enforce per-SKU max purchase limits on the server.

---

## 12. Datastore Variants

| Datastore | Implementation | Notes |
| :--- | :--- | :--- |
| **PostgreSQL** | Guarded `UPDATE ... RETURNING` + `FOR UPDATE SKIP LOCKED` reaper | Gold standard for ACID inventory + holds |
| **MySQL 8.0** | Guarded `UPDATE ... WHERE available >= ?` (`affectedRows === 1`) + `SKIP LOCKED` | Works identically; check `affectedRows` instead of `RETURNING` |
| **SQLite** | `BEGIN IMMEDIATE` + guarded `UPDATE ... RETURNING` | Great for single-node local POS; no `SKIP LOCKED` needed |
| **Redis** | Lua script decrementing `HINCRBY` when `available >= qty` + Sorted Set (`ZSET`) of `expires_at` | Ultra-high flash-sale throughput; pair with DB reconciliation |
| **MongoDB / DynamoDB** | Conditional `findOneAndUpdate` / `UpdateItem` (`available >= qty`) | Multi-SKU carts require `TransactWriteItems` (max 100 items) |
| **Client State** | Countdown timer UI showing hold expiry | UX only; server `expires_at` is authoritative |

---

## 13. Test Checklist

- [ ] **Flash-Sale Concurrency:** Start with `available = 5`. Fire 100 parallel `reserveInventory(qty = 1)` calls; verify exactly 5 succeed, 95 fail, `available = 0`, `reserved = 5`.
- [ ] **Multi-SKU Deadlock Test:** Concurrently run `reserveInventory([SKU-A, SKU-B])` and `reserveInventory([SKU-B, SKU-A])` 50 times; verify zero deadlock errors.
- [ ] **Reaper Idempotency:** Run two `reapExpiredReservations` workers concurrently on the same expired holds; verify `available` is restored **once**, never twice.
- [ ] **Late Confirm Rejection:** Expire a hold via reaper, then call `confirmInventoryReservation`; verify it returns `confirmed: false` and `reserved` stays `0`.

---

## 14. When NOT to Use It

- **Infinite / Digital Goods:** Software licenses or digital downloads with unlimited supply don't need inventory locking.
- **High-Throughput Non-Transactional Carts:** Don't reserve inventory when a user merely clicks "Add to Cart" — reserve only when they enter **Checkout** (or on order placement), otherwise idle shoppers lock up your catalog.

---

## 15. Related Patterns

- [Seat Booking with Holds and Expiry](./04-seat-booking-with-holds-and-expiry.md) — Same hold-and-expiry lifecycle applied to discrete, numbered seats.
- [Quota and Credit Systems](./02-quota-and-credit-systems.md) — Guarded expression updates for tenant usage limits.
- [Lock Ordering and Deadlock Avoidance](../02-locking/05-lock-ordering-and-deadlock-avoidance.md) — Why sorting SKUs eliminates multi-item deadlocks.
- [Timeouts and Reconciliation Jobs](../04-workflows/04-timeouts-and-reconciliation-jobs.md) — General reaper and reconciliation patterns.

---

## 16. Interview Questions

1. **Why is `UPDATE inventory SET available = available - :qty WHERE sku = :sku AND available >= :qty` better than `SELECT ... FOR UPDATE` followed by `UPDATE`?**
   <details><summary>Answer</summary>
   The guarded `UPDATE` completes in **1 network round trip** instead of 2 (`SELECT FOR UPDATE` + `UPDATE`), holds the row lock for a shorter duration, and still prevents overselling under `READ COMMITTED` because the database re-evaluates `available >= :qty` against the latest committed row.
   </details>

2. **How do you prevent two background reaper instances from double-releasing the same expired reservation?**
   <details><summary>Answer</summary>
   Transition the reservation row's status atomically from `'HELD'` to `'EXPIRED'` inside the reaper transaction using `UPDATE inventory_reservations SET status = 'EXPIRED' WHERE id IN (SELECT id FROM ... WHERE status = 'HELD' AND expires_at < NOW() LIMIT 100 FOR UPDATE SKIP LOCKED) RETURNING sku, qty`. Only the worker that successfully flips the row to `'EXPIRED'` receives it in `RETURNING` and restores `available`.
   </details>

3. **How do you avoid deadlocks when two users check out carts containing `[SKU-B, SKU-A]` and `[SKU-A, SKU-B]` at the same time?**
   <details><summary>Answer</summary>
   Sort all cart items deterministically by `sku` ascending before acquiring any row locks. When every transaction locks rows in the same global order, a circular wait cannot form.
   </details>

---

## 17. Exercises

1. **Implement `releaseInventoryReservation(pool, orderId)`:** Handle explicit user cancellation (`HELD` → `RELEASED`, restoring `available` and decrementing `reserved`).
2. **Payment Webhook Late-Arrival Handler:** Write a wrapper around `confirmInventoryReservation` that, on `HOLD_EXPIRED_OR_MISSING`, attempts a fresh `reserveInventory` and triggers a refund if stock is now gone.

---

## 18. Summary

- Prevent overselling in **1 atomic SQL statement**: `UPDATE inventory SET available = available - :qty, reserved = reserved + :qty WHERE sku = :sku AND available >= :qty RETURNING available, reserved`.
- Pair stock decrements with time-bounded `HELD` reservation rows and an atomic `FOR UPDATE SKIP LOCKED` reaper.
- Always sort multi-SKU carts by `sku ASC` to prevent deadlocks.

---

## 19. Further Reading

- PostgreSQL Documentation: *`FOR UPDATE SKIP LOCKED` for Queue/Reaper Processing*
- Shopify Engineering: *Surviving Flash Sales with Inventory Partitioning*

---
**Navigation:** [Previous: Quota and Credit Systems](./02-quota-and-credit-systems.md) | [Section Index](./README.md) | [Next: Seat Booking with Holds and Expiry](./04-seat-booking-with-holds-and-expiry.md)
