# Race Condition Catalogue

> **Intent:** Classify the five recurring concurrency bugs in backend systems and pair each with its single-round-trip atomic fix.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Backend |
| **Prerequisites** | [Module README](./README.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), Redis |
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

Under single-user testing, "read first, decide in application code, then write" works 100% of the time. In production—behind load balancers, mobile retries, and concurrent workers—two requests interleave between the read and the write. The result is silent data corruption:

- **Duplicate signups** when two requests register the same email simultaneously.
- **Lost updates** on wallet balances, view counters, or inventory stock.
- **Double-redeemed** one-time password-reset tokens or promo coupons.
- **Duplicate orders and double charges** when a mobile client retries a timed-out `POST /orders`.
- **Broken cross-row invariants** (e.g., all on-call doctors signing off at once) even under `REPEATABLE READ` isolation.

Every one of these bugs belongs to one of five mechanical race categories. Naming the exact race lets you pick the exact one-hit database fix instead of guessing with application-level mutexes.

## 2. The Naive Approach (and Why It Fails)

The universal anti-pattern is splitting a state transition into two separate round trips: a read (`SELECT`) followed by a blind write (`INSERT` or `UPDATE`).

```js
// Naive Check-Then-Insert + Read-Modify-Write + TOCTOU
export async function naiveSignupAndRedeem(db, email, token) {
  // 1. Check-Then-Insert race: two requests both see 0 rows
  const existing = await db.query('SELECT id FROM users WHERE email = $1', [email]);
  if (existing.rows.length > 0) throw new Error('Email taken');
  const user = await db.query('INSERT INTO users (email) VALUES ($1) RETURNING id', [email]);

  // 2. TOCTOU race: two requests both see used_at IS NULL
  const reset = await db.query(
    'SELECT id FROM promo_tokens WHERE token = $1 AND used_at IS NULL',
    [token]
  );
  if (reset.rows.length === 0) throw new Error('Invalid token');
  await db.query('UPDATE promo_tokens SET used_at = NOW() WHERE id = $1', [reset.rows[0].id]);

  // 3. Read-Modify-Write race: both read balance = 0, both write 100
  const wallet = await db.query('SELECT balance FROM wallets WHERE user_id = $1', [user.rows[0].id]);
  const nextBalance = wallet.rows[0].balance + 100;
  await db.query('UPDATE wallets SET balance = $1 WHERE user_id = $2', [nextBalance, user.rows[0].id]);
}
```

**Why it fails:**
1. **No atomicity across round trips:** Between `SELECT` and `INSERT`/`UPDATE`, another connection executes the exact same `SELECT` on the same pre-write snapshot.
2. **Application-side math:** Computing `balance + 100` in Node.js discards concurrent increments because the `UPDATE` overwrites the column with a stale absolute value instead of applying a relative delta.
3. **Default isolation (`READ COMMITTED`):** Does not prevent two concurrent transactions from reading the same uncommitted-free snapshot and then racing on writes.

## 3. Forces and Constraints

- **Multi-instance deployments:** In-memory locks (`Map`, `AsyncLock`) only protect one process; horizontal scaling renders them useless.
- **Latency budget:** Acquiring coarse table locks or `SERIALIZABLE` retries everywhere degrades throughput; each race should be solved with the lightest atomic primitive that guarantees correctness.
- **Network unreliability:** Clients retry when `200 OK` responses drop; database isolation alone cannot stop a sequential retry from creating a second row.
- **Invariant scope:** Single-row invariants (`balance >= 0`) are cheap to enforce atomically; multi-row invariants (write skew) require stronger coordination (`SERIALIZABLE` or parent-row locking).

## 4. The Pattern

Classify every concurrent mutation into one of the five canonical race archetypes and replace the multi-step read-then-write with a **single atomic statement** (or **explicit parent lock / `SERIALIZABLE`** for multi-row write skew).

| Race | Mechanism | Classic Victim | One-Hit Fix |
| :--- | :--- | :--- | :--- |
| **Check-Then-Insert** | `SELECT` → `INSERT` | Duplicate signup | `INSERT ... ON CONFLICT DO NOTHING RETURNING` |
| **Read-Modify-Write** | `SELECT` → compute → `UPDATE` | Lost counter / wallet balance | `UPDATE ... SET x = x + d WHERE ...` |
| **TOCTOU (Time-of-Check to Time-of-Use)** | Check permission/token → act later | Double-redeemed reset token | `DELETE ... RETURNING` / `UPDATE ... WHERE used_at IS NULL` |
| **Double-Submit / Retry Race** | Network retry creates 2 orders | Duplicate payment | `Idempotency-Key` + `UNIQUE` constraint |
| **Write Skew** | Two TXs read disjoint rows, write overlapping invariant | Last two on-call doctors both sign off | `SERIALIZABLE` or lock shared parent row (`FOR UPDATE`) |

```mermaid
flowchart TD
    Start["Concurrent Mutation"] --> Q1{"Single row or<br/>unique key?"}
    Q1 -->|Yes| Q2{"Creating new row<br/>or mutating existing?"}
    Q2 -->|New row| CTI["Check-Then-Insert<br/>Fix: INSERT ON CONFLICT"]
    Q2 -->|Retryable POST| DSR["Double-Submit Race<br/>Fix: Idempotency-Key + UNIQUE"]
    Q2 -->|One-time consume| TOCTOU["TOCTOU<br/>Fix: UPDATE/DELETE ... RETURNING"]
    Q2 -->|Delta / Counter| RMW["Read-Modify-Write<br/>Fix: UPDATE SET x = x + d WHERE ..."]
    Q1 -->|No: Multi-row invariant| WS["Write Skew<br/>Fix: SERIALIZABLE or Parent FOR UPDATE"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE RaceSafeStore
    FUNCTION createUniqueUser(email) -> User | "ALREADY_EXISTS"
    FUNCTION applyBalanceDelta(userId, delta) -> Balance | "INSUFFICIENT_FUNDS"
    FUNCTION redeemOneTimeToken(token) -> TokenRecord | "ALREADY_USED_OR_INVALID"
    FUNCTION signOffDoctor(shiftId, doctorId) -> "SIGNED_OFF" | "MIN_ON_CALL_REQUIRED"
END INTERFACE

FUNCTION onboardUserWithPromo(store, email, promoToken, bonusCents)
    user = CALL store.createUniqueUser(email)
    IF user == "ALREADY_EXISTS" THEN RETURN status(409, "Email already registered")

    tokenResult = CALL store.redeemOneTimeToken(promoToken)
    IF tokenResult == "ALREADY_USED_OR_INVALID" THEN RETURN status(410, "Token invalid or already redeemed")

    balance = CALL store.applyBalanceDelta(user.id, bonusCents)
    RETURN status(201, { userId: user.id, balance })
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters implementation (ES2024+)
export class PostgresRaceSafeAdapter {
  constructor(pool) {
    this.pool = pool;
  }

  // 1. Fixes Check-Then-Insert via UNIQUE constraint + ON CONFLICT
  async createUniqueUser(email) {
    const sql = `
      INSERT INTO users (email)
      VALUES ($1)
      ON CONFLICT (email) DO NOTHING
      RETURNING id, email
    `;
    const { rows } = await this.pool.query(sql, [email]);
    return rows[0] ?? null;
  }

  // 2. Fixes Read-Modify-Write via atomic relative delta + guard
  async applyBalanceDelta(userId, deltaCents) {
    const sql = `
      UPDATE wallets
      SET balance_cents = balance_cents + $2
      WHERE user_id = $1
        AND balance_cents + $2 >= 0
      RETURNING balance_cents
    `;
    const { rows } = await this.pool.query(sql, [userId, deltaCents]);
    return rows[0]?.balance_cents ?? null;
  }

  // 3. Fixes TOCTOU via conditional UPDATE ... RETURNING
  async redeemOneTimeToken(tokenHash) {
    const sql = `
      UPDATE promo_tokens
      SET used_at = NOW()
      WHERE token_hash = $1
        AND used_at IS NULL
        AND expires_at > NOW()
      RETURNING id, bonus_cents
    `;
    const { rows } = await this.pool.query(sql, [tokenHash]);
    return rows[0] ?? null;
  }

  // 4. Fixes Write Skew by locking the shared parent shift row
  async signOffDoctor(shiftId, doctorId) {
    const client = await this.pool.connect();
    try {
      await client.query('BEGIN');
      // Lock the shared parent row so concurrent sign-offs serialize here
      await client.query('SELECT id FROM shifts WHERE id = $1 FOR UPDATE', [shiftId]);

      const { rows: countRows } = await client.query(
        'SELECT COUNT(*)::int AS active FROM shift_assignments WHERE shift_id = $1 AND on_call = true',
        [shiftId]
      );
      if (countRows[0].active <= 1) {
        await client.query('ROLLBACK');
        return { ok: false, reason: 'MIN_ON_CALL_REQUIRED' };
      }

      await client.query(
        'UPDATE shift_assignments SET on_call = false WHERE shift_id = $1 AND doctor_id = $2',
        [shiftId, doctorId]
      );
      await client.query('COMMIT');
      return { ok: true };
    } catch (err) {
      await client.query('ROLLBACK');
      throw err;
    } finally {
      client.release();
    }
  }
}

export async function redeemPromoHandler(store, { userId, tokenHash }) {
  const redeemed = await store.redeemOneTimeToken(tokenHash);
  if (!redeemed) {
    return { status: 410, body: { error: 'Token invalid, expired, or already used' } };
  }
  const newBalance = await store.applyBalanceDelta(userId, redeemed.bonus_cents);
  return { status: 200, body: { balanceCents: newBalance } };
}
```

### Step-by-Step Explanation

1. **`createUniqueUser` eliminates Check-Then-Insert:** Instead of querying `SELECT` first, it attempts `INSERT ... ON CONFLICT (email) DO NOTHING RETURNING`. PostgreSQL's unique index serializes concurrent inserts on the same email; only the winner gets a row back, while the loser receives `null`.
2. **`applyBalanceDelta` eliminates Read-Modify-Write:** The arithmetic `balance_cents + $2` executes inside the database's row lock during `UPDATE`. Combined with `AND balance_cents + $2 >= 0`, it prevents both lost updates and negative balances in one round trip.
3. **`redeemOneTimeToken` eliminates TOCTOU:** Checking `used_at IS NULL AND expires_at > NOW()` and setting `used_at = NOW()` happen atomically in the same `UPDATE`. Two concurrent callers cannot both claim the same token.
4. **`signOffDoctor` eliminates Write Skew:** Because two doctors update *disjoint* rows in `shift_assignments`, row locks on those individual rows wouldn't conflict. Locking the shared parent `shifts` row with `FOR UPDATE` forces concurrent transactions on the same shift to run sequentially.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant A as Request A (Redeem)
    participant B as Request B (Redeem)
    participant DB as PostgreSQL

    Note over A,B: Both arrive simultaneously with token T1
    A->>DB: UPDATE promo_tokens SET used_at=NOW() WHERE token_hash=T1 AND used_at IS NULL RETURNING id
    B->>DB: UPDATE promo_tokens SET used_at=NOW() WHERE token_hash=T1 AND used_at IS NULL RETURNING id
    Note over DB: Row lock acquired by A; B waits on row lock
    DB-->>A: 1 row returned (id=42, bonus=500)
    Note over DB: A commits; B re-evaluates WHERE used_at IS NULL -> false
    DB-->>B: 0 rows returned
    A-->>A: 200 OK (bonus credited)
    B-->>B: 410 Gone (already used)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE users (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email       TEXT NOT NULL UNIQUE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE wallets (
    user_id       BIGINT PRIMARY KEY REFERENCES users(id),
    balance_cents BIGINT NOT NULL CHECK (balance_cents >= 0)
);

CREATE TABLE promo_tokens (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    token_hash  TEXT NOT NULL UNIQUE,
    bonus_cents INT NOT NULL CHECK (bonus_cents > 0),
    expires_at  TIMESTAMPTZ NOT NULL,
    used_at     TIMESTAMPTZ NULL
);

CREATE TABLE shifts (
    id         BIGINT PRIMARY KEY,
    shift_date DATE NOT NULL
);

CREATE TABLE shift_assignments (
    shift_id  BIGINT NOT NULL REFERENCES shifts(id),
    doctor_id BIGINT NOT NULL,
    on_call   BOOLEAN NOT NULL DEFAULT TRUE,
    PRIMARY KEY (shift_id, doctor_id)
);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (TOCTOU on `promo_tokens`):**
| Step | Request A (`T1`) | Request B (`T1`) | `promo_tokens` Row | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT ... WHERE used_at IS NULL` → found | — | `used_at = NULL` | A proceeds |
| 2 | — | `SELECT ... WHERE used_at IS NULL` → found | `used_at = NULL` | B proceeds |
| 3 | `UPDATE SET used_at = NOW()` | — | `used_at = t1` | A credits +500 |
| 4 | — | `UPDATE SET used_at = NOW()` | `used_at = t2` | B credits +500 (**Double redeem!**) |

**Fixed (Atomic `UPDATE ... WHERE used_at IS NULL RETURNING`):**
| Step | Request A (`T1`) | Request B (`T1`) | `promo_tokens` Row | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE used_at IS NULL RETURNING` | — | Locked by A, `used_at = t1` | A gets row (bonus=500) |
| 2 | — | `UPDATE ... WHERE used_at IS NULL RETURNING` | Waits for A, then sees `used_at != NULL` | B gets **0 rows** (`410 Gone`) |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2 per race (1 `SELECT` + 1 `INSERT`/`UPDATE`).
- **Fixed round trips:** 1 for single-row races (Check-Then-Insert, Read-Modify-Write, TOCTOU, Double-Submit); 3 inside a transaction for parent-row Write Skew.
- **Locking / Isolation:**
  - Single-row fixes work safely under default `READ COMMITTED` because the database acquires a row-level (or unique-index) lock and re-evaluates the `WHERE` predicate after the lock holder commits.
  - Write Skew requires either `SERIALIZABLE` (with retry on `40001`) or an explicit `SELECT ... FOR UPDATE` on a shared parent row under `READ COMMITTED`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client retry after timeout** | Even atomic `INSERT` or `UPDATE` runs twice if retried sequentially | Pair with `Idempotency-Key` on non-idempotent endpoints |
| **Partial failure between token redeem and wallet credit** | Token marked `used_at` but wallet credit fails | Wrap both statements in one `BEGIN ... COMMIT` transaction |
| **`SERIALIZABLE` serialization failure (`40001`)** | Concurrent write-skew transactions abort one caller | Implement bounded exponential-backoff retry on SQLSTATE `40001` |
| **Missing `CHECK` constraint** | Buggy negative delta drives wallet below zero | Add `CHECK (balance_cents >= 0)` at the schema level as a safety net |
| **Replica lag on read-after-write** | User signs up on primary, immediate `GET` hits stale replica | Route read-your-own-writes to primary or return created entity from `RETURNING` |

## 11. Security & Privacy Notes

- **Token storage:** Store `SHA-256(token)` in `promo_tokens.token_hash`, never the raw token, so a database dump does not leak unredeemed codes.
- **Timing & enumeration:** When `createUniqueUser` returns `null`, avoid leaking whether an email exists on public password-reset endpoints; on signup, return a generic `409` or follow your product's account-enumeration policy.
- **Negative-quantity abuse:** Always validate `deltaCents > 0` for credits and enforce `balance_cents + $2 >= 0` in SQL so tampered payloads cannot underflow balances.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT DO NOTHING RETURNING`, `UPDATE ... RETURNING`, `SERIALIZABLE` | `READ COMMITTED` re-evaluates `WHERE` after lock wait; `REPEATABLE READ` throws `40001` on concurrent update |
| **MySQL (InnoDB)** | `INSERT IGNORE` / `ON DUPLICATE KEY UPDATE`, `UPDATE ... WHERE`, `SERIALIZABLE` | No `UPDATE ... RETURNING` in MySQL 8.0; check `affectedRows === 1` |
| **SQLite** | `INSERT OR IGNORE ... RETURNING`, `UPDATE ... RETURNING` | Single-writer lock (`SQLITE_BUSY`); use `BEGIN IMMEDIATE` for multi-statement transactions |
| **Redis** | `SET key val NX EX 60`, `INCRBY`, Lua scripts | Single-threaded execution eliminates intra-key races, but lacks multi-key ACID across shards |
| **MongoDB** | `findOneAndUpdate({ token, usedAt: null }, { $set: { usedAt: new Date() } })` | Atomic per single document; multi-document invariants need multi-doc transactions |
| **DynamoDB** | `ConditionExpression: "attribute_not_exists(pk)"` or `"usedAt = :null"` | Throws `ConditionalCheckFailedException` on race loss; map to `409`/`410` |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Concurrent duplicate signup | Fire 20 parallel `createUniqueUser('a@b.com')` calls | Exactly 1 returns user row; 19 return `null` |
| Concurrent wallet increments | Start balance `0`, fire 50 parallel `+100` updates | Final balance is `5000` (zero lost updates) |
| Concurrent token redemption | Fire 10 parallel `redeemOneTimeToken(hash)` calls | Exactly 1 returns token; 9 receive `null` |
| Write skew on last doctor | 2 doctors on call, both call `signOffDoctor` concurrently | Exactly 1 succeeds; 1 fails with `MIN_ON_CALL_REQUIRED` |

## 14. When NOT to Use It

- **Append-only immutable logs:** If every event is a new row with a server-generated UUID and no uniqueness or balance invariant, plain `INSERT` has no race to fix.
- **Purely idempotent overwrites with a monotonic version:** If a client sends the full state with a `version` number, optimistic concurrency (`WHERE version = $expected`) is simpler than `FOR UPDATE`.
- **Single-user local scratch data:** In-memory state in a single-threaded UI does not need database locking.

## 15. Related Patterns

- [Atomicity vs Isolation vs Idempotency](./01-atomicity-vs-isolation-vs-idempotency.md)
- [At-Least-Once Delivery and Duplicates](./02-at-least-once-and-duplicates.md)
- [Idempotency Keys End-to-End](../01-idempotency/00-idempotency-keys-end-to-end.md)
- [Optimistic vs Pessimistic Decision Guide](../02-locking/00-optimistic-vs-pessimistic-decision-guide.md)
- [Double-Spend Prevention for Wallets](../03-limits-and-quotas/05-double-spend-prevention-for-wallets.md)

## 16. Interview Questions

<details>
<summary>1. Why doesn't PostgreSQL's default READ COMMITTED isolation prevent Check-Then-Insert or Read-Modify-Write?</summary>
Under `READ COMMITTED`, each statement gets a fresh snapshot as of the start of that statement. When two transactions run `SELECT balance` concurrently, both see the same committed value. When they subsequently run `UPDATE wallets SET balance = 200` (computed in app code), the second transaction waits for the first to commit and then overwrites `200` with `200`, losing the first increment.
</details>

<details>
<summary>2. What is the difference between a Read-Modify-Write race and Write Skew?</summary>
Read-Modify-Write happens on the **same row** (two transactions read `balance=100` and both write `150`), which `REPEATABLE READ` or atomic `UPDATE SET x = x + d` prevents. Write Skew happens across **disjoint rows** that share a multi-row invariant (e.g., two doctors reading `COUNT(*) = 2` and each updating their own row to `on_call = false`), which `REPEATABLE READ` does **not** prevent—it requires `SERIALIZABLE` or locking a shared parent row.
</details>

<details>
<summary>3. Why is `DELETE ... RETURNING` or `UPDATE ... WHERE used_at IS NULL RETURNING` better than `SELECT FOR UPDATE` for one-time tokens?</summary>
It completes in **one database round trip** instead of three (`BEGIN`, `SELECT FOR UPDATE`, `UPDATE`, `COMMIT`), holds the row lock for microseconds instead of across network round trips, and cannot forget to commit or release the lock on app-side exceptions.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Fix a naive coupon-claim endpoint with a max-redemption limit</summary>
A coupon has `max_uses = 100` and `uses = 99`. Two users redeem it at the same instant. Write the single-statement SQL and pseudocode that prevents `uses` from reaching `101`.

```pseudo
FUNCTION claimCoupon(db, couponCode)
    row = CALL db.query("
        UPDATE coupons
        SET uses = uses + 1
        WHERE code = :code
          AND uses < max_uses
        RETURNING id, discount_cents
    ", { code: couponCode })

    IF row IS NULL THEN RETURN status(409, "Coupon exhausted")
    RETURN status(200, row)
END FUNCTION
```
</details>

## 18. Summary

- Every concurrency bug in typical CRUD apps maps to one of five archetypes: **Check-Then-Insert**, **Read-Modify-Write**, **TOCTOU**, **Double-Submit**, or **Write Skew**.
- Never split a check and a mutation across two network round trips when the database can evaluate the condition inside the `INSERT`, `UPDATE`, or `DELETE` itself.
- Use `ON CONFLICT` for uniqueness, relative deltas (`x = x + d`) for counters/balances, conditional `UPDATE/DELETE ... RETURNING` for one-time tokens, `Idempotency-Key` for retries, and `SERIALIZABLE` or parent `FOR UPDATE` for multi-row write skew.

## 19. Further Reading

- [PostgreSQL Documentation: Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html)
- [Martin Kleppmann — Designing Data-Intensive Applications, Ch. 7 (Transactions)](https://dataintensive.net/)
- [PostgreSQL Wiki: SSI (Serializable Snapshot Isolation)](https://wiki.postgresql.org/wiki/SSI)

---

**Navigation:** — | [Section Index](./README.md) | [Next: Atomicity vs Isolation vs Idempotency](./01-atomicity-vs-isolation-vs-idempotency.md)
