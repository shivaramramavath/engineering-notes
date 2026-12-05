# Patterns Fundamentals Q&A

> **Intent:** Master the two foundational architectural habits tested in backend interviews: collapsing check-then-act races into one-database-hit statements and isolating business logic behind Port interfaces.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Anti-Patterns: Check-Then-Insert](../anti-patterns-and-decisions/00-check-then-insert.md), [Anti-Patterns: Select-Then-Update](../anti-patterns-and-decisions/01-select-then-update.md) |
| **Datastores** | SQL (PostgreSQL / MySQL / SQLite), In-Memory Fakes |
| **Estimated Time** | 20–25 min |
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

In system-design and coding interviews, candidates frequently write service methods that:
1. **Perform check-then-act** (`SELECT` to check if a record exists or has enough balance, then `INSERT` or `UPDATE` in a second query).
2. **Hard-code datastore or vendor SDKs** (importing `pg`, `sqlite3`, or `stripe` directly inside domain logic).

Under `READ COMMITTED` (the default isolation level in PostgreSQL and most OLTP databases), two concurrent requests executing check-then-act both observe the pre-write state, pass the application-level check, and corrupt invariants (duplicate accounts, negative balances, double-claimed coupons). Simultaneously, coupling business rules to a concrete driver makes unit testing slow and swapping PostgreSQL for SQLite—or Stripe for a test fake—require rewriting core logic.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: tightly coupled to `pg` AND vulnerable to check-then-act race
import { pool } from "./db.js";

export async function claimCouponNaive(userId, code) {
  const existing = await pool.query(
    "SELECT id, claimed_by FROM coupons WHERE code = $1",
    [code]
  );
  if (existing.rows.length === 0) throw new Error("NOT_FOUND");
  if (existing.rows[0].claimed_by !== null) throw new Error("ALREADY_CLAIMED");

  // Race window: another request can claim the same coupon right here!
  await pool.query(
    "UPDATE coupons SET claimed_by = $1, claimed_at = NOW() WHERE code = $2",
    [userId, code]
  );
  return { claimed: true, code };
}
```

**Why it fails:**
- **TOCTOU Race (Time-of-Check to Time-of-Use):** Under `READ COMMITTED`, Request A and Request B both run `SELECT` and see `claimed_by IS NULL`. Both proceed to `UPDATE`, and Request B silently overwrites Request A's claim.
- **Extra Network Round Trips:** Every call pays at least 2 DB round trips (or 4 if wrapped in `BEGIN`/`COMMIT` without row locking).
- **Zero Portability / Hard to Test:** `claimCouponNaive` imports `pool` directly, forcing tests to spin up a live Postgres instance instead of running against an in-memory fake or SQLite.

## 3. Forces and Constraints

- **Concurrency:** Hundreds of workers or HTTP handlers may race on the same key under default `READ COMMITTED`.
- **Latency Budget:** Halving DB round trips (2+ → 1) directly cuts p99 latency and connection-pool hold time.
- **Testability & Portability:** Domain services must be testable in milliseconds with deterministic fakes, and swappable across Postgres, SQLite, or MySQL without changing business rules.
- **Explicit Failure Semantics:** Callers need to distinguish "not found" from "already claimed" even when combined into one atomic statement.

## 4. The Pattern

Combine **One-Database-Hit Atomicity** with **Ports & Adapters (Hexagonal Architecture)**:
1. **Push the guard into the write statement:** Replace `SELECT` + `INSERT`/`UPDATE` with `INSERT ... ON CONFLICT DO NOTHING RETURNING *` or a guarded `UPDATE ... WHERE <invariant> RETURNING *`.
2. **Depend only on a Port interface:** The domain service accepts a `couponStore` port (e.g., `claimAtomically(code, userId)`). Concrete adapters (PostgreSQL, SQLite, or an in-memory test fake) implement that contract.

```mermaid
flowchart LR
    Handler["HTTP Handler"] --> Service["CouponService (Domain)"]
    Service -->|"Depends on Port"| Port["CouponStore Interface"]
    Port -.->|"Prod Adapter"| PG["PostgreSQL (1-hit UPDATE ... WHERE)"]
    Port -.->|"Local / Edge Adapter"| SQLite["SQLite (1-hit UPDATE ... WHERE)"]
    Port -.->|"Unit Test Adapter"| Fake["InMemoryCouponStore"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
INTERFACE CouponStore
    FUNCTION claimAtomically(code, userId, now) -> ClaimResult
        // Executes single atomic guarded write; returns { status: "CLAIMED" | "CONFLICT" | "NOT_FOUND", coupon }
END INTERFACE

FUNCTION claimCoupon(store, userId, code, clock)
    IF code IS EMPTY THEN RETURN Error("INVALID_CODE")
    result = store.claimAtomically(code, userId, clock.now())
    IF result.status == "NOT_FOUND" THEN THROW NotFoundError(code)
    IF result.status == "CONFLICT" THEN THROW ConflictError("Coupon already claimed")
    RETURN result.coupon
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Domain Service: zero database or vendor imports (depends only on Port)
export class CouponService {
  /**
   * @param {{ claimAtomically: (code: string, userId: string, now: Date) => Promise<{ status: string, coupon?: object }> }} couponStore
   * @param {{ now: () => Date }} clock
   */
  constructor(couponStore, clock = { now: () => new Date() }) {
    this.couponStore = couponStore;
    this.clock = clock;
  }

  async claim(userId, code) {
    const normalizedCode = String(code ?? "").trim().toUpperCase();
    if (!normalizedCode) {
      throw new Error("INVALID_CODE");
    }

    const result = await this.couponStore.claimAtomically(
      normalizedCode,
      userId,
      this.clock.now()
    );

    if (result.status === "NOT_FOUND") {
      throw new Error("COUPON_NOT_FOUND");
    }
    if (result.status === "CONFLICT") {
      throw new Error("COUPON_ALREADY_CLAIMED");
    }
    return result.coupon;
  }
}

// Adapter 1: PostgreSQL One-Hit Adapter
export function createPgCouponStore(pool) {
  return {
    async claimAtomically(code, userId, now) {
      const sql = `
        WITH updated AS (
          UPDATE coupons
          SET claimed_by = $1, claimed_at = $2
          WHERE code = $3 AND claimed_by IS NULL
          RETURNING code, claimed_by, claimed_at
        )
        SELECT 'CLAIMED' AS status, code, claimed_by, claimed_at FROM updated
        UNION ALL
        SELECT 'CONFLICT' AS status, c.code, c.claimed_by, c.claimed_at
        FROM coupons c
        WHERE c.code = $3 AND NOT EXISTS (SELECT 1 FROM updated)
        LIMIT 1;
      `;
      const { rows } = await pool.query(sql, [userId, now.toISOString(), code]);
      if (rows.length === 0) return { status: "NOT_FOUND" };
      if (rows[0].status === "CONFLICT") return { status: "CONFLICT" };
      return { status: "CLAIMED", coupon: rows[0] };
    },
  };
}

// Adapter 2: In-Memory Test Fake (mirrors exact atomic contract)
export function createInMemoryCouponStore(initialCoupons = []) {
  const map = new Map(initialCoupons.map((c) => [c.code, { ...c }]));
  return {
    async claimAtomically(code, userId, now) {
      const row = map.get(code);
      if (!row) return { status: "NOT_FOUND" };
      if (row.claimed_by !== null) return { status: "CONFLICT" };
      row.claimed_by = userId;
      row.claimed_at = now.toISOString();
      return { status: "CLAIMED", coupon: { ...row } };
    },
  };
}
```

### Step-by-Step Explanation
1. **`CouponService` depends only on `couponStore` and `clock`:** It has no `pg`, `sqlite`, or `Date.now()` coupling, making it deterministic and portable.
2. **Input normalization happens in the service:** Trimming and uppercasing `code` ensures consistent keys before hitting storage.
3. **Single-statement CTE (`updated` + fallback `SELECT`):** In PostgreSQL, the `UPDATE ... WHERE claimed_by IS NULL RETURNING` acquires a row-level lock on the matching row and atomically transitions `claimed_by` from `NULL` to `userId`.
4. **Disambiguating `CONFLICT` vs `NOT_FOUND` in 1 round trip:** If `updated` returns 0 rows, the `UNION ALL` branch checks whether the coupon exists at all. Zero rows overall means `NOT_FOUND`; a row from the second branch means `CONFLICT`.
5. **Swappable fake:** `createInMemoryCouponStore` obeys the exact same port signature, allowing instant unit tests without Docker or a database.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant U1 as User A
    participant U2 as User B
    participant S as CouponService (Port)
    participant DB as PostgreSQL (1-Hit)

    par Concurrent Claims
        U1->>S: claim("u1", "SAVE20")
        U2->>S: claim("u2", "SAVE20")
    end

    S->>DB: UPDATE coupons SET claimed_by='u1' WHERE code='SAVE20' AND claimed_by IS NULL
    S->>DB: UPDATE coupons SET claimed_by='u2' WHERE code='SAVE20' AND claimed_by IS NULL
    Note over DB: Row lock serializes U1 & U2.<br/>U1 commits claimed_by='u1'.<br/>U2 re-evaluates WHERE claimed_by IS NULL -> false!
    DB-->>S: U1 -> status='CLAIMED'
    DB-->>S: U2 -> status='CONFLICT'
    S-->>U1: 200 OK (coupon)
    S-->>U2: 409 Conflict (COUPON_ALREADY_CLAIMED)
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE coupons (
    code        TEXT PRIMARY KEY,
    discount_bp INTEGER NOT NULL CHECK (discount_bp > 0 AND discount_bp <= 10000),
    claimed_by  TEXT NULL,
    claimed_at  TIMESTAMPTZ NULL,
    CONSTRAINT chk_claim_pair CHECK (
        (claimed_by IS NULL AND claimed_at IS NULL) OR
        (claimed_by IS NOT NULL AND claimed_at IS NOT NULL)
    )
);

-- For one-hit idempotent inserts (e.g. user signup):
CREATE TABLE users (
    id          UUID PRIMARY KEY,
    email       TEXT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX uq_users_email_lower ON users (LOWER(email));
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (`SELECT` then `UPDATE` under `READ COMMITTED`):**

| Step | Request A (`u1`) | Request B (`u2`) | DB Row (`SAVE20`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `SELECT` -> `claimed_by=NULL` | — | `claimed_by=NULL` | Both see unclaimed |
| 2 | — | `SELECT` -> `claimed_by=NULL` | `claimed_by=NULL` | Race window open |
| 3 | `UPDATE SET claimed_by='u1'` | — | `claimed_by='u1'` | A thinks it won |
| 4 | — | `UPDATE SET claimed_by='u2'` | `claimed_by='u2'` | **B overwrites A!** |

**Fixed (One-Hit Guarded `UPDATE ... WHERE claimed_by IS NULL`):**

| Step | Request A (`u1`) | Request B (`u2`) | DB Row (`SAVE20`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE claimed_by IS NULL` | — | Row locked by A | A updates `claimed_by='u1'` |
| 2 | — | `UPDATE ... WHERE claimed_by IS NULL` | Blocked on A's row lock | B waits for A |
| 3 | Commits (`RETURNING` 1 row) | — | `claimed_by='u1'` | **A gets `CLAIMED`** |
| 4 | — | Re-checks `WHERE claimed_by IS NULL` -> 0 rows | `claimed_by='u1'` | **B gets `CONFLICT`** |

## 9. Round Trips, Locks & Consistency Level

- **Naive round trips:** 2+ (1 `SELECT` + 1 `UPDATE`, or 4 with explicit `BEGIN`/`COMMIT`).
- **Fixed round trips:** 1 (single CTE statement with `RETURNING`).
- **Locking / Isolation:** Works safely under `READ COMMITTED` because PostgreSQL's `UPDATE` acquires an exclusive row lock and re-evaluates the `WHERE` predicate against the latest committed row version once the lock holder commits.
- **Portability:** Business logic in `CouponService` is 100% isolated from SQL syntax; only the adapter knows about CTEs or `ON CONFLICT`.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Concurrent duplicate** | Two workers race on the same coupon | Guarded `UPDATE ... WHERE claimed_by IS NULL` ensures at most one winner |
| **Non-existent key** | `UPDATE` affects 0 rows | Fallback `SELECT` in CTE distinguishes `NOT_FOUND` from `CONFLICT` |
| **Port contract drift** | Fake returns `null`, Postgres throws | Write a shared contract test suite run against both Fake and Real adapters |
| **Clock skew** | App servers disagree on `now()` | Use DB `NOW()` for expiration checks (`hold_expires_at < NOW()`) |
| **Replica lag** | Reading from a follower right after write | Route read-after-write or claim checks to primary |

## 11. Security & Privacy Notes

- **Never leak internal DB errors:** Map adapter errors (constraint violations, connection resets) to domain errors (`COUPON_ALREADY_CLAIMED`) inside the adapter before returning to callers.
- **Authorization lives in the service/use-case, not just the UI:** Always pass `userId` from a verified server session, never from a client-supplied body field.
- **Avoid PII in logs:** Log `code` and `status`, never raw emails or tokens.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `WITH updated AS (UPDATE ... WHERE ... RETURNING *) ...` or `INSERT ... ON CONFLICT DO NOTHING RETURNING *` | `ON CONFLICT DO NOTHING` returns 0 rows on conflict; use CTE if you need existing row |
| **MySQL** | `UPDATE coupons SET claimed_by = ? WHERE code = ? AND claimed_by IS NULL` + check `affectedRows` | No `RETURNING` on `UPDATE` (until/unless `SELECT` follows); `affectedRows === 1` signals win |
| **SQLite** | `UPDATE ... WHERE ... RETURNING *` (SQLite 3.35+) | Single-writer lock serializes writes; keep transactions short |
| **Redis** | `SET coupon:SAVE20 u1 NX` or Lua script checking hash field | Needs `AOF` persistence if coupon state is authoritative |
| **MongoDB** | `findOneAndUpdate({ code, claimed_by: null }, { $set: { claimed_by: u1 } })` | Atomic per-document; check returned document for `null` |
| **Client State** | Disable button while pending + `Idempotency-Key` | UI disable is UX only; server must still enforce atomic DB guard |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | Unclaimed coupon `SAVE20` | Returns `CLAIMED`, `claimed_by = userId` |
| Concurrent duplicate | `Promise.all([claim('u1', 'SAVE20'), claim('u2', 'SAVE20')])` | Exactly 1 `CLAIMED`, 1 `CONFLICT` |
| Missing coupon | `claim('u1', 'NOPE')` | Throws `COUPON_NOT_FOUND` |
| Adapter swap | Run same contract tests against `InMemoryCouponStore` and `PgCouponStore` | Identical behavior for all cases |

## 14. When NOT to Use It

- **Multi-row, cross-aggregate workflows with external HTTP calls:** Do not cram a Stripe API call inside a single SQL statement or long-held DB transaction; use a local DB transaction + Transactional Outbox instead.
- **Trivial read-only scripts:** One-off CLI migration scripts do not need full Ports & Adapters ceremony.

## 15. Related Patterns

- [Check-Then-Insert Anti-Pattern](../anti-patterns-and-decisions/00-check-then-insert.md)
- [Select-Then-Update Anti-Pattern](../anti-patterns-and-decisions/01-select-then-update.md)
- [One Statement vs Transaction](../anti-patterns-and-decisions/12-one-statement-vs-transaction.md)
- [Data Access & Race Conditions Q&A](./01-data-access-and-race-conditions-qa.md)

## 16. Interview Questions

<details>
<summary>1. Why do we prefer One-Database-Hit patterns over check-then-act?</summary>
Check-then-act (`SELECT` then `INSERT`/`UPDATE`) takes 2+ round trips and races under `READ COMMITTED`. Combining check + write in 1 statement (`ON CONFLICT DO NOTHING RETURNING`, guarded `UPDATE ... WHERE`) eliminates the race and halves latency.
</details>

<details>
<summary>2. Why should services depend only on Interfaces (Ports)?</summary>
Swapping PostgreSQL for SQLite, or Stripe for a test fake, requires zero changes to business logic, and unit tests run in milliseconds without external infrastructure.
</details>

<details>
<summary>3. How do you ensure an in-memory test fake doesn't diverge from PostgreSQL behavior?</summary>
Write a **Port Contract Test Suite**: a single set of test cases parameterized by store factory (`createInMemoryCouponStore` vs `createPgCouponStore` in CI) so both adapters are verified against identical edge cases.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Convert a check-then-insert user signup into a 1-hit Port method</summary>

```pseudo
INTERFACE UserStore
    FUNCTION createIfAbsent(id, email, passwordHash) -> { created: Boolean, user: User }
END INTERFACE

// PostgreSQL Adapter SQL:
// WITH ins AS (
//   INSERT INTO users (id, email, password_hash)
//   VALUES ($1, LOWER($2), $3)
//   ON CONFLICT (LOWER(email)) DO NOTHING
//   RETURNING id, email, created_at
// )
// SELECT TRUE AS created, id, email, created_at FROM ins
// UNION ALL
// SELECT FALSE AS created, id, email, created_at FROM users WHERE LOWER(email) = LOWER($2)
// LIMIT 1;
```
</details>

## 18. Summary

- **Never check-then-act in application code** under `READ COMMITTED`; push the invariant into `WHERE` or `UNIQUE` constraints.
- **One-database-hit statements** eliminate TOCTOU races and cut round-trip latency in half.
- **Depend on Ports, not drivers:** Inject store and vendor interfaces so domain logic stays pure, fast to test, and datastore-agnostic.

## 19. Further Reading

- [PostgreSQL Documentation: `UPDATE` & Concurrency Control](https://www.postgresql.org/docs/current/transaction-iso.html)
- [Alistair Cockburn: Hexagonal Architecture (Ports and Adapters)](https://alistair.cockburn.us/hexagonal-architecture/)
- [Martin Fowler: Patterns of Enterprise Application Architecture](https://martinfowler.com/eaaCatalog/)

---

**Navigation:** — | [Section Index](./README.md) | [Next: Data Access & Race Conditions Q&A](./01-data-access-and-race-conditions-qa.md)
