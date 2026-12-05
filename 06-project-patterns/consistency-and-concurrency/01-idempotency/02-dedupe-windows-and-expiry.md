# Dedupe Windows and Expiry

> **Intent:** Choose a 24–72 hour retention window for `idempotency_keys`, scope keys per tenant, and purge expired rows in bounded batches without locking production traffic.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Designing Idempotent Endpoints](./01-designing-idempotent-endpoints.md) |
| **Datastores** | SQL (PostgreSQL, MySQL, SQLite), Redis, MongoDB, DynamoDB |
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

Idempotency keys cannot be kept forever, nor can they expire in 60 seconds:
- **Too short (e.g., 5 minutes):** A mobile app goes offline in an elevator and retries 2 hours later, or a webhook provider retries with exponential backoff over 48 hours—the key has already been purged, causing a duplicate charge.
- **Forever (no expiry):** An `idempotency_keys` table storing JSON response bodies grows to hundreds of gigabytes, slowing down B-tree index inserts and bloating backups.
- **Unbounded cleanup (`DELETE FROM idempotency_keys WHERE expires_at < NOW()`):** Deleting millions of expired rows in one transaction holds row locks, spikes WAL/redo I/O, and causes autovacuum/replication lag that stalls live checkout requests.

## 2. The Naive Approach (and Why It Fails)

```sql
-- Naive 1: Global key without tenant_id (cross-tenant collision!)
CREATE TABLE idempotency_keys (
    idempotency_key TEXT PRIMARY KEY,
    response_body   JSONB
);

-- Naive 2: Unbounded nightly DELETE that locks and stalls production
DELETE FROM idempotency_keys WHERE expires_at < NOW();
```

**Why it fails:**
1. **Cross-tenant collision & data leak:** If Tenant A sends `Idempotency-Key: "order-1"` (or a deterministic key), Tenant B sending `"order-1"` hits Tenant A's cached response!
2. **Unbounded `DELETE` stalls:** Deleting 5,000,000 rows in a single statement generates massive WAL volume, saturates disk IOPS, and can lock out concurrent inserts/vacuums.
3. **Expired-but-not-yet-deleted row:** If the cleanup job hasn't run yet and a row's `expires_at` has passed, a naive `INSERT` still hits a primary-key conflict instead of treating the expired key as reclaimable.

## 3. Forces and Constraints

- **Retry horizon:** Mobile offline queues typically flush within 24 hours; webhook providers (Stripe, GitHub, Shopify) retry for up to **72 hours**.
- **Storage budget:** Storing full `response_body` JSON for 72 hours at 1,000 RPS ≈ 259M rows unless expired rows are continuously pruned or partitioned.
- **Cleanup latency:** Background purges must yield between small batches (`LIMIT 1000`) so live `POST` transactions never wait on cleanup locks.
- **Tenant isolation:** Key uniqueness must be scoped to `(tenant_id, idempotency_key)`.

## 4. The Pattern

1. **Tenant-scoped primary key:** Use `PRIMARY KEY (tenant_id, idempotency_key)` and set `expires_at = NOW() + INTERVAL '24 hours'` (or `'72 hours'` for webhooks).
2. **Expiry-aware acquisition:** Ignore or overwrite rows where `expires_at <= NOW()` even before the background cleaner deletes them.
3. **Batched cleanup (or daily partitions):** Index `expires_at` and delete in bounded batches (`DELETE ... WHERE ctid IN (SELECT ctid ... LIMIT 1000)`) with a short sleep between batches, or drop daily time partitions (`DROP TABLE idempotency_keys_2026_12_01`).

```mermaid
flowchart LR
    Write["Live POST Request"] --> Key["PRIMARY KEY (tenant_id, idempotency_key)<br/>expires_at = NOW() + 24h..72h"]
    Cron["Background Cleaner<br/>(Every 5 min)"] --> Batch["SELECT id WHERE expires_at < NOW()<br/>LIMIT 1000"]
    Batch -->|"Rows > 0"| Del["DELETE WHERE id = ANY($ids)"]
    Del --> Sleep["Sleep 100ms (Yield I/O)"]
    Sleep --> Batch
    Batch -->|"0 rows"| Done["Idle until next tick"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
FUNCTION purgeExpiredIdempotencyKeys(db, batchSize = 1000, maxBatches = 50)
    totalDeleted = 0
    FOR batch = 1 TO maxBatches
        deleted = CALL db.query("
            DELETE FROM idempotency_keys
            WHERE id IN (
                SELECT id FROM idempotency_keys
                WHERE expires_at < NOW()
                ORDER BY expires_at ASC
                LIMIT :batchSize
            )
        ", { batchSize })

        totalDeleted = totalDeleted + deleted
        IF deleted < batchSize THEN BREAK
        SLEEP(100ms)
    END FOR
    RETURN totalDeleted
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)
export class PostgresIdempotencyMaintenanceAdapter {
  constructor(pool) {
    this.pool = pool;
  }

  // Batched cleanup that never holds long locks or spikes WAL
  async purgeExpiredBatch(batchSize = 1000) {
    const sql = `
      WITH doomed AS (
        SELECT id
        FROM idempotency_keys
        WHERE expires_at < NOW()
        ORDER BY expires_at ASC
        LIMIT $1
        FOR UPDATE SKIP LOCKED
      )
      DELETE FROM idempotency_keys
      WHERE id IN (SELECT id FROM doomed)
    `;
    const { rowCount } = await this.pool.query(sql, [batchSize]);
    return rowCount;
  }

  // Expiry-aware acquire: if an old key expired before cleanup ran, reclaim it
  async acquireOrReclaim(tenantId, key, reqHash, ttlHours = 24) {
    const sql = `
      INSERT INTO idempotency_keys (tenant_id, idempotency_key, request_hash, status, expires_at)
      VALUES ($1, $2, $3, 'IN_PROGRESS', NOW() + ($4 || ' hours')::INTERVAL)
      ON CONFLICT (tenant_id, idempotency_key) DO UPDATE
        SET request_hash = EXCLUDED.request_hash,
            status = 'IN_PROGRESS',
            response_code = NULL,
            response_body = NULL,
            expires_at = EXCLUDED.expires_at
        WHERE idempotency_keys.expires_at <= NOW()
      RETURNING id
    `;
    const { rowCount } = await this.pool.query(sql, [tenantId, key, reqHash, String(ttlHours)]);
    return rowCount === 1;
  }
}

export async function runBoundedCleanupJob(store, { batchSize = 1000, maxBatches = 100, pauseMs = 100 } = {}) {
  let totalDeleted = 0;

  for (let i = 0; i < maxBatches; i++) {
    const deleted = await store.purgeExpiredBatch(batchSize);
    totalDeleted += deleted;
    if (deleted < batchSize) break;
    await new Promise((r) => setTimeout(r, pauseMs));
  }

  return { totalDeleted };
}
```

### Step-by-Step Explanation

1. **`FOR UPDATE SKIP LOCKED` in `purgeExpiredBatch`:** If multiple cleaner workers run concurrently, they skip rows locked by another worker instead of blocking each other or live traffic.
2. **Bounded `LIMIT $1` + `pauseMs`:** Deleting 1,000 rows per transaction keeps lock duration under a few milliseconds and lets autovacuum and replication keep pace.
3. **`acquireOrReclaim` handles the "expired but not yet purged" window:** If a key's `expires_at <= NOW()` and the cleaner hasn't deleted it yet, `ON CONFLICT ... DO UPDATE WHERE idempotency_keys.expires_at <= NOW()` atomically reclaims the slot.
4. **No `ORDER BY` bottleneck:** Because `idx_idempotency_expires_at` indexes `expires_at`, `WHERE expires_at < NOW() ORDER BY expires_at ASC LIMIT 1000` performs a fast index scan.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Cleanup Cron
    participant DB as PostgreSQL
    participant API as Live Checkout API

    loop Every 100ms up to maxBatches
        C->>DB: WITH doomed AS (SELECT id WHERE expires_at < NOW() LIMIT 1000 FOR UPDATE SKIP LOCKED) DELETE ...
        API->>DB: INSERT (tenant_1, uuid_99) ON CONFLICT ...
        Note over DB: Non-overlapping rows -> zero lock contention!
        DB-->>API: 201 Created
        DB-->>C: 1000 rows deleted
    end
```

## 7. Data Model & Constraints Required

```sql
CREATE TABLE idempotency_keys (
    id              BIGINT GENERATED ALWAYS AS IDENTITY,
    tenant_id       TEXT NOT NULL,
    idempotency_key TEXT NOT NULL,
    request_hash    TEXT NOT NULL,
    status          TEXT NOT NULL CHECK (status IN ('IN_PROGRESS', 'COMPLETED')),
    response_code   INT NULL,
    response_body   JSONB NULL,
    expires_at      TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, idempotency_key)
);

-- Required for fast batched expiry scans
CREATE INDEX idx_idempotency_expires_at ON idempotency_keys (expires_at);
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (Global Key + Unbounded `DELETE`):**
| Step | Action | State | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | Tenant A sends `key = "pay-1"` | `("pay-1": $10 receipt)` | Saved |
| 2 | Tenant B sends `key = "pay-1"` | Matches Tenant A's row! | **Tenant B sees Tenant A's receipt (Data Leak!)** |
| 3 | Nightly `DELETE WHERE expires_at < NOW()` | Locks 4M rows | **Checkout API times out for 45 seconds** |

**Fixed (Tenant-Scoped PK + Batched Cleanup):**
| Step | Action | State | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | Tenant A sends `key = "pay-1"` | `(A, "pay-1"): $10` | Saved with `expires_at = +24h` |
| 2 | Tenant B sends `key = "pay-1"` | `(B, "pay-1"): $50` | **Independent key; no collision!** |
| 3 | Cleaner deletes `LIMIT 1000` per batch | 1,000 rows deleted in ~4ms | **Live traffic unaffected** |

## 9. Round Trips, Locks & Consistency Level

- **Live request round trips:** Same as standard idempotency (1 `INSERT ... ON CONFLICT`).
- **Cleanup round trips:** 1 per batch of 1,000 expired rows.
- **Locking / Isolation:** `FOR UPDATE SKIP LOCKED` ensures cleanup never blocks on active rows and never conflicts with a second cleaner instance.

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Cleanup falls behind high write volume** | Table bloats and index degrades | Increase `maxBatches`, run cleaner more frequently, or switch to **daily range partitioning** (`DROP TABLE` is $O(1)$) |
| **Retry arrives *after* 24h window** | Key expired/purged; retry executes as a new request | Choose 72h for webhooks/offline mobile; combine with natural unique keys (e.g., `order_id`) for permanent business invariants |
| **DB server clock vs. app server clock** | App computes `expires_at` with skewed clock | Always use database `NOW() + INTERVAL '24 hours'` |

## 11. Security & Privacy Notes

- **Cross-tenant isolation:** `PRIMARY KEY (tenant_id, idempotency_key)` is mandatory in multi-tenant systems to prevent IDOR / cross-tenant response replay.
- **GDPR / PII retention:** Keeping `response_body` for 24–72 hours is usually operationally justifiable, but do not keep `idempotency_keys` indefinitely if `response_body` contains user PII.

## 12. Datastore Variants

| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `WITH doomed AS (... LIMIT 1000 FOR UPDATE SKIP LOCKED) DELETE` or native daily partitioning | Partitioning avoids `VACUUM` bloat at >10M rows/day |
| **MySQL (InnoDB)** | `DELETE FROM idempotency_keys WHERE expires_at < NOW() LIMIT 1000` | MySQL supports `DELETE ... LIMIT` directly |
| **SQLite** | `DELETE FROM idempotency_keys WHERE id IN (SELECT id FROM idempotency_keys WHERE expires_at < datetime('now') LIMIT 1000)` | Run during low-traffic windows to minimize write-lock contention |
| **Redis** | `SET idem:{tenant}:{key} val NX EX 86400` | Native lazy + active TTL expiration; zero cleanup job needed |
| **MongoDB** | `db.idempotency_keys.createIndex({ expiresAt: 1 }, { expireAfterSeconds: 0 })` | Built-in background TTL monitor runs every 60s |
| **DynamoDB** | Enable DynamoDB TTL on `expiresAt` (Unix epoch seconds) | Free background deletion (can lag up to 48h, so still check `expiresAt > now` in reads) |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Tenant isolation | Tenant A and Tenant B both send `Idempotency-Key: k1` | Both execute independently; neither sees the other's response |
| Expired key reclaim | Insert `k1` with `expires_at = NOW() - 1m`, call `acquireOrReclaim` | Returns `true` and resets key to `IN_PROGRESS` |
| Batched cleanup | Insert 2,500 expired rows + 500 active rows; run `purgeExpiredBatch(1000)` | 3 batches delete 1000, 1000, 500; 500 active rows remain untouched |

## 14. When NOT to Use It

- **Permanent uniqueness invariants:** An `idempotency_keys` window (24–72h) is for *transport retries*, not permanent business uniqueness. A user's email uniqueness or "one review per `(user_id, product_id)`" belongs in a permanent `UNIQUE` constraint on the domain table.
- **Redis-backed keys:** Redis handles `EX` TTL expiration natively, so you don't need a manual batched `DELETE` job.

## 15. Related Patterns

- [Idempotency Keys End-to-End](./00-idempotency-keys-end-to-end.md)
- [Storing and Replaying Responses](./03-storing-and-replaying-responses.md)
- [Idempotent Webhooks](./04-idempotent-webhooks.md)
- [Timeouts and Reconciliation Jobs](../04-workflows/04-timeouts-and-reconciliation-jobs.md)

## 16. Interview Questions

<details>
<summary>1. Why is 24–72 hours the standard dedupe window for `idempotency_keys`?</summary>
24 hours covers mobile offline queues and same-day user retries, while 72 hours covers standard webhook exponential-backoff schedules (e.g., Stripe retries for up to 3 days). Keeping keys much longer bloats the table and indexes without meaningful retry benefit.
</details>

<details>
<summary>2. Why is `DELETE FROM idempotency_keys WHERE expires_at < NOW()` dangerous in production, and how do you fix it?</summary>
An unbounded `DELETE` can lock millions of rows, saturate disk I/O and WAL/replication, and leave huge dead-tuple bloat for `VACUUM`. Fix it by deleting in bounded batches (`LIMIT 1000` with `FOR UPDATE SKIP LOCKED` and short sleeps) or by using daily time-based table partitions (`DROP TABLE` is instantaneous).
</details>

<details>
<summary>3. Why must `tenant_id` be part of the primary key of `idempotency_keys`?</summary>
If two tenants happen to use the same key (for example `"test-key-1"` or a deterministic client key), a global `idempotency_key` primary key would cause Tenant B to receive Tenant A's cached HTTP response—a severe cross-tenant data leak.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Design a daily-partitioned `idempotency_keys` table for high throughput (50M requests/day)</summary>
At 50M rows/day, even batched `DELETE`s generate heavy `VACUUM` overhead. Write the PostgreSQL declarative partitioning DDL for `idempotency_keys` so expired days can be dropped instantaneously.

```sql
CREATE TABLE idempotency_keys (
    tenant_id       TEXT NOT NULL,
    idempotency_key TEXT NOT NULL,
    request_hash    TEXT NOT NULL,
    status          TEXT NOT NULL,
    response_code   INT NULL,
    response_body   JSONB NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, idempotency_key, created_at)
) PARTITION BY RANGE (created_at);

-- Drop expired partitions in O(1) without VACUUM overhead:
-- DROP TABLE idempotency_keys_2026_12_01;
```
</details>

## 18. Summary

- Retain `idempotency_keys` for **24–72 hours** to cover mobile offline retries and webhook backoff schedules.
- Always scope uniqueness to **`(tenant_id, idempotency_key)`** to prevent cross-tenant collisions and data leaks.
- Index `expires_at` and purge in **bounded batches (`LIMIT 1000`)**—or use daily partitions—so cleanup never stalls live traffic.

## 19. Further Reading

- [PostgreSQL Documentation: Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [Stripe Engineering: Idempotency Key Retention](https://docs.stripe.com/api/idempotent_requests)
- [MongoDB Documentation: Expire Data from Collections with TTL](https://www.mongodb.com/docs/manual/core/index-ttl/)

---

**Navigation:** [Previous: Designing Idempotent Endpoints](./01-designing-idempotent-endpoints.md) | [Section Index](./README.md) | [Next: Storing and Replaying Responses](./03-storing-and-replaying-responses.md)
