# Quota and Credit Systems

> **Intent:** Enforce hard daily/monthly tenant quotas and prepaid credit balances in **1 atomic guarded SQL `UPDATE ... RETURNING`** so concurrent requests can never exceed `limit_units` or drive credits negative.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Consistency & Concurrency — Limits and Quotas |
| **Prerequisites** | [Atomicity vs Isolation vs Idempotency](../00-foundations/01-atomicity-vs-isolation-vs-idempotency.md), [Lock-Free Alternatives](../02-locking/04-lock-free-alternatives.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite, Redis (soft-quota cache) |
| **Estimated Time** | 25–30 minutes |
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

SaaS platforms sell metered resources: AI tokens, SMS messages, PDF exports, or API calls per billing cycle (`10,000 units/month`). Unlike short-term rate limiting (requests/second), **quotas and prepaid credits** are financial/contractual boundaries:
- Exceeding `limit_units` leaks real money (e.g., upstream LLM or SMS provider costs you cannot bill back).
- Concurrent requests from the same tenant (e.g., 20 parallel workers) must never race past `limit_units`.
- Client retries after a network timeout must never charge the tenant's quota twice for the same logical operation.

---

## 2. The Naive Approach (and Why It Fails)

```js
// NAIVE: Read-check-write in separate SQL statements
async function naiveConsumeQuota(db, tenantId, cost) {
  const row = await db.queryOne(
    'SELECT used_units, limit_units FROM tenant_quotas WHERE tenant_id = $1',
    [tenantId]
  );

  if (!row || row.used_units + cost > row.limit_units) {
    return { ok: false, status: 402 };
  }

  // Race window: 10 concurrent requests all see used_units = 990, limit = 1000
  await db.query(
    'UPDATE tenant_quotas SET used_units = used_units + $1 WHERE tenant_id = $2',
    [cost, tenantId]
  );
  return { ok: true };
}
```

### Why It Fails

1. **Lost Update / Overshoot Race:** Under `READ COMMITTED`, two concurrent requests costing `10` units when `used_units = 990` and `limit_units = 1000` both read `990 + 10 <= 1000`, both pass the `if` check, and both execute `used_units = used_units + 10` — leaving `used_units = 1010 > 1000`.
2. **Extra Round Trip:** Paying for `SELECT` + `UPDATE` doubles database latency on every metered request.
3. **No Idempotency:** If the caller retries after a timeout, `used_units` is incremented twice.

---

## 3. Forces and Constraints

- **Hard Cap Guarantee:** `used_units` must *never* exceed `limit_units` (enforced both in the `WHERE` predicate and as a table `CHECK` constraint).
- **1-Statement Atomic Enforcement:**
  ```sql
  UPDATE tenant_quotas
  SET used_units = used_units + :cost
  WHERE tenant_id = :tid AND used_units + :cost <= limit_units
  RETURNING used_units, limit_units;
  ```
- **Immediate Rejection Contract:** **0 rows returned** → return `402 Payment Required` (for exhausted prepaid credits/plan quota) or `429 Too Many Requests` (for daily/monthly resettable quota) immediately.
- **Cost Validation:** `cost` must be a positive integer (`cost > 0`), otherwise negative costs could illegally *add* credits.

---

## 4. The Pattern

Combine a **guarded expression update** with an optional **idempotency ledger** inside a single ACID transaction:

1. Validate `cost > 0` and compute the current `period_key` (e.g., `'2026-12'` for monthly quotas or `'lifetime'` for prepaid credits).
2. Execute the guarded `UPDATE ... WHERE tenant_id = $1 AND period_key = $2 AND used_units + $3 <= limit_units RETURNING used_units, limit_units`.
3. If **0 rows** are returned, either the row doesn't exist for the current period (lazy-upsert it first if auto-provisioned) or the quota is exhausted → return `402` / `429` immediately.
4. For operations that can fail downstream (e.g., upstream SMS API rejects the request), either refund `used_units = used_units - cost` on confirmed failure or use a two-step `reserved_units` hold.

```mermaid
flowchart TD
    A["Request (tenantId, periodKey, cost, idempotencyKey)"] --> B{"cost > 0?"}
    B -- No --> C["400 Bad Request"]
    B -- Yes --> D["BEGIN TX\nInsert idempotencyKey (ON CONFLICT DO NOTHING)"]
    D --> E{"Already processed?"}
    E -- Yes --> F["Return cached quota result (no double charge)"]
    E -- No --> G["UPDATE tenant_quotas\nSET used_units = used_units + cost\nWHERE tenant_id = tid AND period_key = pk\nAND used_units + cost <= limit_units\nRETURNING used_units, limit_units"]
    G --> H{"Row returned?"}
    H -- Yes --> I["COMMIT -> 200 OK (remaining = limit - used)"]
    H -- No --> J["ROLLBACK -> 402 / 429 Quota Exceeded"]
```

---

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION consumeQuota(db, tenantId, periodKey, cost, idempotencyKey):
  ASSERT cost > 0

  BEGIN TRANSACTION
    IF idempotencyKey IS PRESENT:
      inserted = EXEC("
        INSERT INTO quota_charges (idempotency_key, tenant_id, period_key, cost)
        VALUES (:ikey, :tid, :pk, :cost)
        ON CONFLICT (idempotency_key) DO NOTHING
        RETURNING id
      ")
      IF inserted IS EMPTY:
        COMMIT
        RETURN { ok: TRUE, deduplicated: TRUE }

    row = QUERY_ONE("
      UPDATE tenant_quotas
      SET used_units = used_units + :cost, updated_at = NOW()
      WHERE tenant_id = :tid
        AND period_key = :pk
        AND used_units + :cost <= limit_units
      RETURNING used_units, limit_units
    ")

    IF row IS NULL:
      ROLLBACK
      RETURN { ok: FALSE, status: 402, error: "Quota Exceeded" }

    COMMIT
    RETURN {
      ok: TRUE,
      usedUnits: row.used_units,
      limitUnits: row.limit_units,
      remainingUnits: row.limit_units - row.used_units
    }
```

### Clean JavaScript Implementation

```js
/**
 * Atomically consume quota units for a tenant in a billing period.
 * Guarantees zero overshoot under arbitrary concurrency.
 *
 * @param {object} pool - PostgreSQL pool with .connect()
 * @param {{ tenantId: string, periodKey: string, cost: number, idempotencyKey?: string }} params
 */
export async function consumeTenantQuota(pool, { tenantId, periodKey, cost, idempotencyKey }) {
  if (!Number.isInteger(cost) || cost <= 0) {
    throw new Error('Quota cost must be a positive integer');
  }

  const client = await pool.connect();
  try {
    await client.query('BEGIN');

    if (idempotencyKey) {
      const dedupe = await client.query(
        `INSERT INTO quota_charges (idempotency_key, tenant_id, period_key, cost)
         VALUES ($1, $2, $3, $4)
         ON CONFLICT (idempotency_key) DO NOTHING
         RETURNING id`,
        [idempotencyKey, tenantId, periodKey, cost]
      );
      if (dedupe.rowCount === 0) {
        await client.query('COMMIT');
        return { allowed: true, deduplicated: true };
      }
    }

    const res = await client.query(
      `UPDATE tenant_quotas
       SET used_units = used_units + $1,
           updated_at = NOW()
       WHERE tenant_id = $2
         AND period_key = $3
         AND used_units + $1 <= limit_units
       RETURNING used_units, limit_units`,
      [cost, tenantId, periodKey]
    );

    if (res.rowCount === 0) {
      await client.query('ROLLBACK');
      return {
        allowed: false,
        httpStatus: 402,
        error: 'Quota Exceeded',
      };
    }

    await client.query('COMMIT');
    const { used_units: usedUnits, limit_units: limitUnits } = res.rows[0];
    return {
      allowed: true,
      deduplicated: false,
      usedUnits,
      limitUnits,
      remainingUnits: limitUnits - usedUnits,
    };
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}

/**
 * Compensating refund if a downstream metered call fails before completion.
 */
export async function refundTenantQuota(pool, { tenantId, periodKey, cost }) {
  if (!Number.isInteger(cost) || cost <= 0) {
    throw new Error('Refund cost must be a positive integer');
  }
  const res = await pool.query(
    `UPDATE tenant_quotas
     SET used_units = GREATEST(0, used_units - $1),
         updated_at = NOW()
     WHERE tenant_id = $2 AND period_key = $3
     RETURNING used_units, limit_units`,
    [cost, tenantId, periodKey]
  );
  return res.rows[0] || null;
}
```

### Step-by-Step Explanation

1. **Positive Integer Validation:** Rejecting `cost <= 0` or fractional floats prevents arithmetic tricks that could credit a tenant instead of debiting them.
2. **Optional Idempotency Gate (`quota_charges`):** Inserting `idempotency_key` with `ON CONFLICT DO NOTHING` ensures a client retry does not increment `used_units` a second time; if the quota check fails later, `ROLLBACK` removes the `quota_charges` row so the caller can retry after topping up.
3. **Guarded Expression Update (`used_units + $1 <= limit_units`):** PostgreSQL acquires a row-level lock on `(tenant_id, period_key)` during the `UPDATE`, evaluates `used_units + $1 <= limit_units` against the **latest committed** row version (even under `READ COMMITTED`), and atomically increments `used_units`.
4. **Zero-Row Rejection:** If `res.rowCount === 0`, the transaction rolls back and the API returns `402 Payment Required` (or `429 Too Many Requests` for periodic quotas) immediately.

---

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant W1 as Worker 1 (cost=15)
    participant W2 as Worker 2 (cost=15)
    participant DB as PostgreSQL (tenant_quotas: used=980, limit=1000)

    par Concurrent Requests
        W1->>DB: UPDATE tenant_quotas SET used=used+15 WHERE ... AND used+15 <= 1000
        W2->>DB: UPDATE tenant_quotas SET used=used+15 WHERE ... AND used+15 <= 1000
    end
    Note over DB: W1 acquires row lock first:\n980 + 15 = 995 <= 1000 -> OK
    DB-->>W1: 1 row returned (used=995, limit=1000)
    Note over DB: W2 wakes up, re-evaluates WHERE against committed used=995:\n995 + 15 = 1010 > 1000 -> FALSE!
    DB-->>W2: 0 rows returned
    W2-->>W2: Return HTTP 402 / 429 Quota Exceeded
```

---

## 7. Data Model & Constraints Required

```sql
CREATE TABLE tenant_quotas (
  tenant_id    TEXT NOT NULL,
  period_key   TEXT NOT NULL,          -- e.g. '2026-12', '2026-12-05', or 'prepaid'
  used_units   BIGINT NOT NULL DEFAULT 0,
  limit_units  BIGINT NOT NULL,
  updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (tenant_id, period_key),
  CONSTRAINT chk_used_non_negative CHECK (used_units >= 0),
  CONSTRAINT chk_used_within_limit CHECK (used_units <= limit_units)
);

CREATE TABLE quota_charges (
  id              BIGSERIAL PRIMARY KEY,
  idempotency_key TEXT NOT NULL UNIQUE,
  tenant_id       TEXT NOT NULL,
  period_key      TEXT NOT NULL,
  cost            BIGINT NOT NULL CHECK (cost > 0),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## 8. Trace Tables (Naive vs Fixed)

Initial state: `tenant_id = 't_1'`, `used_units = 980`, `limit_units = 1000`. Two concurrent jobs each request `cost = 15`.

### Naive (`SELECT` then `UPDATE`)

| Step | Worker 1 | Worker 2 | DB `used_units` |
| :--- | :--- | :--- | :--- |
| 1 | `SELECT` → `980` (`980+15 <= 1000` OK) | `SELECT` → `980` (`980+15 <= 1000` OK) | `980` |
| 2 | `UPDATE used = used + 15` | — | `995` |
| 3 | — | `UPDATE used = used + 15` | **`1010` (Overshot limit!)** |

### Fixed (Guarded `UPDATE ... WHERE used_units + cost <= limit_units`)

| Step | Worker 1 | Worker 2 | DB `used_units` |
| :--- | :--- | :--- | :--- |
| 1 | `UPDATE ... WHERE used+15 <= 1000` (acquires lock) | `UPDATE ... WHERE used+15 <= 1000` (waits on lock) | `980` |
| 2 | Evaluates `980 + 15 <= 1000` → **1 row returned (`995`)** | Waiting for Worker 1 commit | `995` |
| 3 | Commits | Re-evaluates `995 + 15 <= 1000` → **0 rows returned** → `402/429` | **`995` (Invariant preserved)** |

---

## 9. Round Trips, Locks & Consistency Level

- **Round Trips:** **1** SQL statement when no idempotency table is needed; **1** transaction (2 statements) with `quota_charges`.
- **Locks:** Row-level exclusive lock on `(tenant_id, period_key)` held only for the duration of the single `UPDATE` (or short TX).
- **Consistency Level:** Works correctly even at PostgreSQL/MySQL **`READ COMMITTED`** because `UPDATE` re-evaluates its `WHERE` predicate against the latest committed row version after acquiring the row lock.

---

## 10. Failure Modes & Edge Cases

1. **Missing Period Row at Midnight / Month Rollover:** If `tenant_quotas` doesn't have a row for `'2026-12'` yet, `UPDATE` returns 0 rows and falsely reports Quota Exceeded. Fix: lazily `INSERT ... ON CONFLICT DO NOTHING` before `UPDATE` (or pre-provision period rows).
2. **Integer Overflow:** Use `BIGINT` (`int64`) for `used_units` and `limit_units`, especially when metering LLM tokens or bytes transferred.
3. **Top-Up During Concurrent Exhaustion:** Adding prepaid credits (`SET limit_units = limit_units + :topup`) is also safe as a single guarded expression update and never conflicts with `used_units` increments.
4. **Hot-Row Contention for Mega-Tenants:** If one tenant sends >5,000 RPS against a single `tenant_quotas` row, row-lock queuing will spike latency. Fix: shard the quota row into `N` sub-buckets (`tenant_id, period_key, shard_id`) or lease chunks of 100 units into Redis.

---

## 11. Security & Privacy Notes

- **Server-Side Cost Calculation:** Never accept `cost` from client payloads (e.g., `req.body.units`); compute `cost` on the server from the actual work performed or requested tier.
- **Tenant Isolation:** Always bind `tenant_id` from the verified auth token/session, never from an unvalidated query parameter.

---

## 12. Datastore Variants

| Datastore | Implementation | Notes |
| :--- | :--- | :--- |
| **PostgreSQL** | `UPDATE ... WHERE used_units + $1 <= limit_units RETURNING used_units, limit_units` | Supports `RETURNING` natively in 1 round trip |
| **MySQL 8.0** | `UPDATE tenant_quotas SET used_units = used_units + ? WHERE ...` + check `affectedRows === 1` | MySQL lacks `UPDATE ... RETURNING`; read `affectedRows` (1 vs 0) |
| **SQLite** | `UPDATE ... WHERE used_units + ? <= limit_units RETURNING ...` (SQLite 3.35+) | Runs inside `BEGIN IMMEDIATE` for concurrent writers |
| **Redis** | Lua `EVAL` checking `tonumber(used) + cost <= limit` + `INCRBY` | Fastest, but volatile unless backed by AOF + periodic DB reconciliation |
| **MongoDB / DynamoDB** | `findOneAndUpdate` / `UpdateItem` with `used_units <= limit - cost` condition | Atomic per-document conditional write |
| **Client State** | Display cached `remainingUnits` in UI billing bar | Informational only; server enforces the real limit |

---

## 13. Test Checklist

- [ ] **Exact Boundary:** Set `limit_units = 100`, `used_units = 90`. Send `cost = 10` (succeeds, `used = 100`), then `cost = 1` (returns `402`/`429`, `used = 100`).
- [ ] **Concurrency Torture Test:** Launch 50 parallel `consumeTenantQuota(cost = 10)` calls against `limit_units = 100`; verify exactly 10 succeed and 40 return `402`/`429`.
- [ ] **Idempotent Retry:** Send the same `idempotencyKey` twice; verify `used_units` increases only once.
- [ ] **Failed-Quota Retry After Top-Up:** Fail with `402` using `idempotencyKey = 'k1'`, top up `limit_units`, then retry with `'k1'` and verify it succeeds (because the failed TX rolled back `'k1'`).

---

## 14. When NOT to Use It

- **High-Frequency Per-Second API Throttling:** Use Redis [Rate-Limiting Algorithms](./00-rate-limiting-algorithms.md) instead of hitting PostgreSQL on every millisecond-level burst.
- **Double-Entry Financial Ledgers:** When you need full auditability of every credit/debit movement between accounts, pair with an append-only ledger ([Double-Spend Prevention for Wallets](./05-double-spend-prevention-for-wallets.md)).

---

## 15. Related Patterns

- [Rate-Limiting Algorithms](./00-rate-limiting-algorithms.md) — Protecting throughput per second in Redis.
- [Inventory Reservation and Oversell Prevention](./03-inventory-reservation-and-oversell-prevention.md) — Same guarded-update principle applied to SKU stock.
- [Double-Spend Prevention for Wallets](./05-double-spend-prevention-for-wallets.md) — Adding an append-only ledger for monetary balances.
- [Lock-Free Alternatives](../02-locking/04-lock-free-alternatives.md) — Why conditional `UPDATE` outperforms `SELECT FOR UPDATE`.

---

## 16. Interview Questions

1. **Why does `UPDATE tenant_quotas SET used_units = used_units + :cost WHERE tenant_id = :tid AND used_units + :cost <= limit_units` work even under `READ COMMITTED` isolation?**
   <details><summary>Answer</summary>
   In PostgreSQL and MySQL, an `UPDATE` statement acquires a row-level lock on the target row. If another transaction just modified and committed that row, the waiting `UPDATE` re-fetches the latest committed row version and re-evaluates the `WHERE` predicate (`used_units + :cost <= limit_units`). If the new `used_units` causes the predicate to become false, 0 rows are updated.
   </details>

2. **How do you handle a metered API call (e.g., an LLM request) where you don't know the exact token cost until *after* the call finishes?**
   <details><summary>Answer</summary>
   Use a **reserve-then-settle** two-phase quota update: before calling the LLM, reserve `max_estimated_cost` atomically (`used_units + max_cost <= limit_units`). Once the LLM returns `actual_cost`, settle the difference (`used_units = used_units - (max_cost - actual_cost)`).
   </details>

3. **What happens if a single enterprise tenant sends 10,000 requests/second against one `tenant_quotas` row?**
   <details><summary>Answer</summary>
   All 10,000 requests serialize on the single row lock in PostgreSQL, creating a bottleneck. You can solve this by sharding the quota across $N$ rows (`shard_id = 0..N-1`, each with `limit_units / N`) or by leasing batches of credits (e.g., 1,000 units at a time) from SQL into Redis.
   </details>

---

## 17. Exercises

1. **Lazy Period Provisioning:** Extend `consumeTenantQuota` to lazily `INSERT INTO tenant_quotas (tenant_id, period_key, used_units, limit_units) ... ON CONFLICT DO NOTHING` from a `plans` table when a new billing month begins.
2. **Reserve-and-Settle:** Implement `reserveQuota(maxCost)` and `settleQuota(reservationId, actualCost)` for variable-cost workloads.

---

## 18. Summary

- Enforce quotas in **1 atomic guarded SQL statement**: `UPDATE tenant_quotas SET used_units = used_units + :cost WHERE tenant_id = :tid AND used_units + :cost <= limit_units RETURNING used_units, limit_units`.
- **0 rows returned** means the quota is exhausted — return **`402`** or **`429`** immediately.
- Add `CHECK (used_units <= limit_units)` and an idempotency table when retries must not double-charge.

---

## 19. Further Reading

- PostgreSQL Documentation: *Read Committed Isolation Level & Row Locking during `UPDATE`*
- Martin Kleppmann: *Designing Data-Intensive Applications* (Chapter 7: Transactions & Lost Updates)

---
**Navigation:** [Previous: Per-User and Per-IP Limits](./01-per-user-and-per-ip-limits.md) | [Section Index](./README.md) | [Next: Inventory Reservation and Oversell Prevention](./03-inventory-reservation-and-oversell-prevention.md)
