# Double-Spend Prevention for Wallets

> **Intent:** Combine **3 defense-in-depth layers**—an `Idempotency-Key` `UNIQUE` constraint, a guarded `UPDATE ... WHERE balance >= :amt` with `CHECK (balance >= 0)`, and an append-only ledger entry in the same ACID transaction—so concurrent withdrawals or retries can never spend funds twice.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Consistency & Concurrency — Limits and Quotas |
| **Prerequisites** | [Idempotency Keys End-to-End](../01-idempotency/00-idempotency-keys-end-to-end.md), [Quota and Credit Systems](./02-quota-and-credit-systems.md), [Lock Ordering and Deadlock Avoidance](../02-locking/05-lock-ordering-and-deadlock-avoidance.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite |
| **Estimated Time** | 30–40 minutes |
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

A user has `100` units in their digital wallet and fires two `60`-unit withdrawal requests simultaneously (or their mobile app retries a `60`-unit request after a 5G drop). Both requests hit different API workers at the exact same millisecond.

If your withdrawal handler fails to serialize balance checks or deduplicate retries, the user successfully withdraws `120` units from a `100`-unit wallet — a **double-spend** vulnerability that directly loses money and corrupts accounting.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Read balance, check in JS, update in a second query, no idempotency key
async function naiveWithdraw(db, walletId, amountCents) {
  const wallet = await db.queryOne('SELECT balance FROM wallets WHERE id = $1', [walletId]);
  if (!wallet || wallet.balance < amountCents) {
    throw new Error('Insufficient funds');
  }

  // Race window: Two 60-unit withdrawals from a 100-unit wallet both see balance=100!
  await db.query('UPDATE wallets SET balance = balance - $1 WHERE id = $2', [amountCents, walletId]);
}
```

### Why It Fails

1. **Concurrent Double-Spend (TOCTOU):** Two parallel `60`-unit withdrawals on a `100`-unit balance both read `balance = 100`, both pass `100 < 60 === false`, and both subtract `60`, leaving `balance = -20` (or `40` if using `SET balance = 100 - 60`!).
2. **Retry Double-Spend:** Even with `SELECT ... FOR UPDATE`, if the client times out after commit and retries the same `60`-unit withdrawal when `balance = 150`, the server withdraws `60` twice (`150 → 90 → 30`).
3. **No Audit Trail:** Updating `wallets.balance` in place without an append-only ledger makes it impossible to reconcile how `balance` reached its current value.

---

## 3. Forces and Constraints

Combine **3 layers** so concurrent withdrawals can never spend money twice:

1. **`Idempotency-Key` (`UNIQUE` constraint)** to deduplicate client/webhook retries (and reject key reuse with mismatched amount/wallet).
2. **Guarded Expression Update** (`UPDATE wallets SET balance = balance - :amt WHERE id = :wid AND balance >= :amt RETURNING balance`) + `CHECK (balance >= 0)` at the schema level.
3. **Append-Only Ledger Entry** (`ledger_entries(id, wallet_id, delta, idempotency_key UNIQUE)`) inside the same ACID transaction.

- **Integer Minor Units Only:** Store balances and amounts as `BIGINT` minor units (cents, paise, satoshis) — never IEEE-754 floats.
- **Observed SQLite 3.50.4:** Two `60`-unit withdrawals from a `100`-unit wallet returned `(40,)` then `None` (rejected cleanly).

---

## 4. The Pattern

```mermaid
flowchart TD
    A["POST /withdraw (walletId, amount, Idempotency-Key)"] --> B{"amount > 0 integer?"}
    B -- No --> C["400 Bad Request"]
    B -- Yes --> D["BEGIN ACID TX"]
    D --> E["Layer 1: INSERT INTO ledger_entries\n(wallet_id, delta=-amount, idempotency_key)\nON CONFLICT (idempotency_key) DO NOTHING"]
    E --> F{"Inserted new row?"}
    F -- No --> G["Fetch existing ledger entry\nVerify wallet_id & delta match\nROLLBACK/COMMIT -> Replay result"]
    F -- Yes --> H["Layer 2: UPDATE wallets\nSET balance = balance - amount\nWHERE id = walletId AND balance >= amount\nRETURNING balance"]
    H --> I{"Row returned?"}
    I -- No --> J["ROLLBACK -> 409/422 Insufficient Funds"]
    I -- Yes --> K["Layer 3: COMMIT (wallet + ledger atomic)"]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION withdrawFromWallet(db, walletId, amountMinor, idempotencyKey):
  ASSERT amountMinor > 0 AND IS_INTEGER(amountMinor)
  ASSERT idempotencyKey IS NON_EMPTY

  BEGIN TRANSACTION
    // Layer 1 + 3: Claim idempotency key in append-only ledger
    inserted = QUERY_ONE("
      INSERT INTO ledger_entries (wallet_id, delta, idempotency_key)
      VALUES (:walletId, -:amountMinor, :idempotencyKey)
      ON CONFLICT (idempotency_key) DO NOTHING
      RETURNING id, wallet_id, delta, balance_after
    ")

    IF inserted IS NULL:
      existing = QUERY_ONE("
        SELECT id, wallet_id, delta, balance_after
        FROM ledger_entries WHERE idempotency_key = :idempotencyKey
      ")
      COMMIT
      IF existing.wallet_id != walletId OR existing.delta != -amountMinor:
        RETURN { ok: FALSE, status: 422, error: "IDEMPOTENCY_KEY_MISMATCH" }
      RETURN { ok: TRUE, deduplicated: TRUE, balanceAfter: existing.balance_after }

    // Layer 2: Guarded expression update + CHECK (balance >= 0)
    wallet = QUERY_ONE("
      UPDATE wallets
      SET balance = balance - :amountMinor, updated_at = NOW()
      WHERE id = :walletId AND balance >= :amountMinor
      RETURNING balance
    ")

    IF wallet IS NULL:
      ROLLBACK   // Also rolls back the uncommitted ledger_entries row!
      RETURN { ok: FALSE, status: 409, error: "INSUFFICIENT_FUNDS" }

    EXEC("
      UPDATE ledger_entries SET balance_after = :balance WHERE id = :entryId
    ", { balance: wallet.balance, entryId: inserted.id })

  COMMIT
  RETURN { ok: TRUE, deduplicated: FALSE, balanceAfter: wallet.balance }
```

### Clean JavaScript Implementation

```js
/**
 * Withdraw funds from a wallet with 3-layer double-spend protection:
 * 1) UNIQUE idempotency_key deduplication
 * 2) Guarded SQL UPDATE (balance >= amount) + CHECK (balance >= 0)
 * 3) Append-only ledger_entries row in the same ACID transaction
 *
 * @param {object} pool - PostgreSQL pool
 * @param {{ walletId: string, amountMinor: number, idempotencyKey: string }} params
 */
export async function withdrawFromWallet(pool, { walletId, amountMinor, idempotencyKey }) {
  if (!Number.isSafeInteger(amountMinor) || amountMinor <= 0) {
    throw new Error('amountMinor must be a positive safe integer');
  }
  if (!idempotencyKey || typeof idempotencyKey !== 'string') {
    throw new Error('idempotencyKey is required');
  }

  const client = await pool.connect();
  try {
    await client.query('BEGIN');

    // Layer 1 & 3: Insert ledger entry first to serialize/dedupe on idempotency_key
    const ledgerInsert = await client.query(
      `INSERT INTO ledger_entries (wallet_id, delta, idempotency_key)
       VALUES ($1, $2, $3)
       ON CONFLICT (idempotency_key) DO NOTHING
       RETURNING id`,
      [walletId, -amountMinor, idempotencyKey]
    );

    if (ledgerInsert.rowCount === 0) {
      const existing = await client.query(
        `SELECT id, wallet_id, delta, balance_after
         FROM ledger_entries
         WHERE idempotency_key = $1`,
        [idempotencyKey]
      );
      await client.query('COMMIT');

      const row = existing.rows[0];
      if (!row) {
        // Concurrent in-flight request with the same key has not committed yet
        return { ok: false, httpStatus: 409, error: 'REQUEST_IN_PROGRESS' };
      }
      if (row.wallet_id !== walletId || Number(row.delta) !== -amountMinor) {
        return { ok: false, httpStatus: 422, error: 'IDEMPOTENCY_KEY_MISMATCH' };
      }
      return {
        ok: true,
        deduplicated: true,
        ledgerEntryId: row.id,
        balanceAfter: Number(row.balance_after),
      };
    }

    const entryId = ledgerInsert.rows[0].id;

    // Layer 2: Guarded expression update on wallet balance
    const walletUpdate = await client.query(
      `UPDATE wallets
       SET balance = balance - $1,
           updated_at = NOW()
       WHERE id = $2 AND balance >= $1
       RETURNING balance`,
      [amountMinor, walletId]
    );

    if (walletUpdate.rowCount === 0) {
      // Rolls back both the wallet attempt and the tentative ledger_entries row
      await client.query('ROLLBACK');
      return { ok: false, httpStatus: 409, error: 'INSUFFICIENT_FUNDS' };
    }

    const balanceAfter = Number(walletUpdate.rows[0].balance);
    await client.query(
      `UPDATE ledger_entries SET balance_after = $1 WHERE id = $2`,
      [balanceAfter, entryId]
    );

    await client.query('COMMIT');
    return {
      ok: true,
      deduplicated: false,
      ledgerEntryId: entryId,
      balanceAfter,
    };
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

### Step-by-Step Explanation

1. **Positive Safe-Integer Guard:** Rejects negative amounts (which would silently turn a withdrawal into a deposit) and floats.
2. **Idempotency Claim via `ON CONFLICT (idempotency_key) DO NOTHING`:** Attempts to insert the debit into `ledger_entries` first. If the key already exists and committed, it replays `balance_after` without touching `wallets`. If the same key is still in-flight in another transaction, `existing.rows[0]` is empty and returns `409 REQUEST_IN_PROGRESS` for safe retry.
3. **Payload Mismatch Protection:** If a client reuses `idempotencyKey` with a different `walletId` or `amountMinor`, the function returns `422 IDEMPOTENCY_KEY_MISMATCH` instead of silently replaying the wrong transfer.
4. **Guarded Balance Update:** `UPDATE wallets SET balance = balance - $1 WHERE id = $2 AND balance >= $1 RETURNING balance` acquires the row lock on `wallets(id)` and atomically checks and debits the balance.
5. **Atomic Rollback on Insufficient Funds:** If `walletUpdate.rowCount === 0`, `ROLLBACK` discards the tentative `ledger_entries` row as well, leaving zero orphan entries.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant C1 as Client Req 1 (amt=60, key=k1)
    participant C2 as Client Req 2 (amt=60, key=k2)
    participant DB as PostgreSQL (wallet balance=100)

    par Concurrent Withdrawals
        C1->>DB: BEGIN + INSERT ledger (k1) + UPDATE wallets SET balance=balance-60 WHERE balance>=60
        C2->>DB: BEGIN + INSERT ledger (k2) + UPDATE wallets SET balance=balance-60 WHERE balance>=60
    end
    Note over DB: Req 1 locks wallet row first:\n100 >= 60 -> balance=40
    DB-->>C1: COMMIT -> balanceAfter: 40
    Note over DB: Req 2 wakes up, sees committed balance=40:\n40 >= 60 is FALSE!
    DB-->>C2: 0 rows -> ROLLBACK (removes k2 ledger row) -> 409 INSUFFICIENT_FUNDS
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE wallets (
  id          TEXT PRIMARY KEY,
  balance     BIGINT NOT NULL DEFAULT 0,
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  CONSTRAINT chk_wallet_balance_non_negative CHECK (balance >= 0)
);

CREATE TABLE ledger_entries (
  id              BIGSERIAL PRIMARY KEY,
  wallet_id       TEXT NOT NULL REFERENCES wallets (id),
  delta           BIGINT NOT NULL CHECK (delta <> 0),
  balance_after   BIGINT,
  idempotency_key TEXT NOT NULL UNIQUE,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_ledger_entries_wallet_created
  ON ledger_entries (wallet_id, created_at DESC);
```

---

## 8. Trace Tables (Naive vs Fixed)

Initial state: `wallet_id = 'w1'`, `balance = 100`. Two concurrent `60`-unit withdrawals (`k1`, `k2`).

### Naive (`SELECT` then `UPDATE`)

| Step | Request 1 (`amt=60`) | Request 2 (`amt=60`) | `wallets.balance` |
| :--- | :--- | :--- | :--- |
| 1 | `SELECT` → `100` (`>= 60` OK) | `SELECT` → `100` (`>= 60` OK) | `100` |
| 2 | `UPDATE balance = balance - 60` | — | `40` |
| 3 | — | `UPDATE balance = balance - 60` | **`-20` (Double-Spend!)** |

### Fixed (3-Layer Guarded Update + Ledger; matches observed SQLite 3.50.4 behavior)

| Step | Request 1 (`amt=60, key=k1`) | Request 2 (`amt=60, key=k2`) | `wallets.balance` | `ledger_entries` |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT ledger (k1)` + `UPDATE ... WHERE balance >= 60` | `INSERT ledger (k2)` (waits on wallet row lock) | `100` | `(k1)` uncommitted |
| 2 | Returns `(40,)`, updates `balance_after=40`, `COMMIT` | Wakes up, re-evaluates `40 >= 60` → **`None` (0 rows)** | `40` | `k1: -60 (bal 40)` |
| 3 | Returns `200 OK (balanceAfter: 40)` | `ROLLBACK` → `409 INSUFFICIENT_FUNDS` | **`40`** | **`k1` only** |

---

## 9. Round Trips, Locks & Consistency Level

- **Round Trips:** 1 ACID transaction (`BEGIN`, `INSERT ledger`, `UPDATE wallet`, `UPDATE ledger`, `COMMIT`).
- **Locks:** Row-level lock on `wallets(id)` held only after `ledger_entries` unique check passes. For wallet-to-wallet transfers, always lock the two `wallets` rows in **`id ASC` order** to prevent deadlocks.
- **Consistency Level:** Safe under **`READ COMMITTED`** in PostgreSQL/MySQL and **`BEGIN IMMEDIATE`** in SQLite.

---

## 10. Failure Modes & Edge Cases

1. **In-Flight Duplicate Request (`REQUEST_IN_PROGRESS`):** If Request 1 inserted `idempotency_key = 'k1'` and hasn't committed yet, Request 2's `INSERT ... ON CONFLICT DO NOTHING` blocks on the unique index until Request 1 commits or rolls back. In PostgreSQL `READ COMMITTED`, if Request 1 commits, Request 2 sees `rowCount = 0` and then `SELECT` finds the committed row cleanly! Only if Request 1 *rolled back* (e.g., transient error) should Request 2 retry.
2. **Wallet-to-Wallet Transfer Deadlock:** If Alice transfers to Bob while Bob transfers to Alice, sorting `[fromWalletId, toWalletId].sort()` before locking prevents cyclic deadlocks.
3. **Ledger Reconciliation Drift:** Periodically verify `SELECT w.id, w.balance, COALESCE(SUM(l.delta), 0) FROM wallets w LEFT JOIN ledger_entries l ON l.wallet_id = w.id GROUP BY w.id HAVING w.balance <> COALESCE(SUM(l.delta), 0)` returns 0 rows.

---

## 11. Security & Privacy Notes

- **Authorization Check Inside Business Logic:** Verify the authenticated `userId` owns `walletId` before debiting.
- **Never Trust Client-Supplied `delta` Sign:** Accept positive `amountMinor` only and negate it server-side (`-amountMinor`).
- **Immutable Ledger:** Revoke `UPDATE` (except setting `balance_after` on creation, or compute `balance_after` before inserting by doing `UPDATE wallets` first and `INSERT ledger` second!) and `DELETE` privileges on `ledger_entries` in production.

---

## 12. Datastore Variants

| Datastore | Implementation | Notes |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT DO NOTHING` + `UPDATE wallets ... WHERE balance >= $1 RETURNING balance` | Full ACID + `CHECK (balance >= 0)` |
| **MySQL 8.0** | `INSERT IGNORE` (or duplicate-key catch) + `UPDATE wallets ... WHERE balance >= ?` (`affectedRows === 1`) | Use InnoDB; `CHECK` constraints enforced since MySQL 8.0.16 |
| **SQLite (3.35+)** | `BEGIN IMMEDIATE` + `UPDATE wallets ... WHERE balance >= ? RETURNING balance` | Observed on SQLite 3.50.4: two 60-unit withdrawals from 100 returned `(40,)` then `None` |
| **Redis** | **Do not use as primary wallet store** | Volatile memory/async replication risks losing committed financial state |
| **MongoDB / DynamoDB** | Multi-document ACID transaction / `TransactWriteItems` (`ConditionExpression: balance >= :amt` + `attribute_not_exists(idempotencyKey)`) | Works well when wallet + ledger item fit within transaction limits |
| **Client State** | Optimistic balance display + client-generated UUID `Idempotency-Key` | Client generates the UUID once per user click and reuses it across retries |

---

## 13. Test Checklist

- [ ] **Concurrent Double-Spend:** Seed `balance = 100`. Fire two concurrent `withdrawFromWallet(amountMinor = 60, key = k1 / k2)` calls; verify one returns `balanceAfter: 40` and the other returns `INSUFFICIENT_FUNDS`, with final `balance = 40` and 1 ledger row.
- [ ] **Idempotent Retry:** Fire `withdrawFromWallet(amountMinor = 60, key = k1)` twice sequentially; verify `deduplicated: true` on the second call and final `balance = 40`.
- [ ] **Idempotency Key Mismatch:** Reuse `k1` with `amountMinor = 20`; verify `422 IDEMPOTENCY_KEY_MISMATCH`.
- [ ] **Ledger Sum Invariant:** After 100 random deposits/withdrawals/failures, verify `wallets.balance === SUM(ledger_entries.delta)`.

---

## 14. When NOT to Use It

- **Approximate Analytics / View Counters:** Don't pay for an append-only ACID ledger and unique idempotency index just to count page views or likes.
- **High-Frequency Ephemeral Rate Limits:** Use Redis [Rate-Limiting Algorithms](./00-rate-limiting-algorithms.md) instead of SQL wallet transactions.

---

## 15. Related Patterns

- [Idempotency Keys End-to-End](../01-idempotency/00-idempotency-keys-end-to-end.md) — Designing and scoping `Idempotency-Key` headers.
- [Quota and Credit Systems](./02-quota-and-credit-systems.md) — Guarded updates for non-monetary tenant quotas.
- [Lock Ordering and Deadlock Avoidance](../02-locking/05-lock-ordering-and-deadlock-avoidance.md) — Deadlock-free wallet-to-wallet transfers.
- [State Machines for Orders and Payments](../04-workflows/03-state-machines-for-orders-and-payments.md) — Coordinating wallet debits with external payment gateways.

---

## 16. Interview Questions

1. **Why aren't `UPDATE wallets SET balance = balance - :amt WHERE id = :wid AND balance >= :amt` and `CHECK (balance >= 0)` enough by themselves to prevent double-spending?**
   <details><summary>Answer</summary>
   The guarded `UPDATE` prevents *concurrent* requests from driving `balance` negative, but it does **not** prevent a client or webhook retry from executing a second withdrawal when enough balance remains (e.g., retrying a $60 withdrawal on a $150 wallet). You need an `Idempotency-Key` with a `UNIQUE` constraint in the same transaction to deduplicate retries.
   </details>

2. **Why put `ledger_entries` inside the *same* ACID transaction as `UPDATE wallets` instead of publishing a Kafka event after committing?**
   <details><summary>Answer</summary>
   If you commit `UPDATE wallets` and crash before publishing the Kafka event, the wallet balance and ledger diverge permanently. Writing both `wallets` and `ledger_entries` in the same ACID transaction guarantees `wallets.balance == SUM(ledger_entries.delta)` at all times.
   </details>

3. **How do you prevent deadlocks in a peer-to-peer transfer (`withdraw(A)` + `deposit(B)`)?**
   <details><summary>Answer</summary>
   Sort the two wallet IDs lexicographically (`minId`, `maxId`) and always acquire row locks on `wallets` in ascending `id` order before updating balances.
   </details>

---

## 17. Exercises

1. **Swap Statement Order for Immutable Ledger:** Refactor `withdrawFromWallet` so `UPDATE wallets ... RETURNING balance` runs *first* (getting `balanceAfter` immediately) and `INSERT INTO ledger_entries (..., balance_after)` runs *second*, removing the need for a follow-up `UPDATE ledger_entries`. (Ensure `idempotency_key` `UNIQUE` constraint still triggers rollback/replay cleanly!)
2. **Deadlock-Free `transferBetweenWallets`:** Implement `transfer(pool, fromId, toId, amountMinor, idempotencyKey)` locking `min(fromId, toId)` before `max(fromId, toId)` and writing two balanced `ledger_entries` rows (`-amountMinor` and `+amountMinor`).

---

## 18. Summary

- Combine **3 layers** to eliminate wallet double-spends:
  1. **`Idempotency-Key` (`UNIQUE`)** to deduplicate retries.
  2. **Guarded Expression `UPDATE`** (`balance >= :amt`) + **`CHECK (balance >= 0)`** to serialize concurrent debits.
  3. **Append-Only Ledger Entry** inside the same ACID transaction for full auditability.
- Store money in **`BIGINT` minor units**, never floating-point numbers.

---

## 19. Further Reading

- Stripe Engineering: *Designing Robust and Predictable APIs with Idempotency*
- Martin Kleppmann: *Designing Data-Intensive Applications* (Chapter 7: Transactions & Skew)
- TigerBeetle Docs: *Financial Accounting & Double-Entry Ledgers*

---
**Navigation:** [Previous: Seat Booking with Holds and Expiry](./04-seat-booking-with-holds-and-expiry.md) | [Section Index](./README.md) | Next: —
