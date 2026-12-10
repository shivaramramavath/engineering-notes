# Views (Standard vs Materialized Views)

> **Summary:** A view is a named, stored SQL query exposed as a virtual table; standard views compute results dynamically on each read, whereas materialized views physically persist the query result on disk and require explicit refreshes.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [00: SQL Command Categories](./00-sql-command-categories.md), [01: Joins Explained](./01-joins-explained.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–25 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
A **view** is a saved `SELECT` query stored in the database catalog that users can query like a table:
- **Standard (Virtual) View:** Stores *only the query definition* (no row data). Every `SELECT` against the view re-executes (or merges) the underlying query against live base tables.
- **Materialized View:** Stores *both the query definition and the computed result rows* on disk. Reads are fast because they scan precomputed data (and can have their own indexes), at the cost of staleness until refreshed.

## 2. Why It Exists
Views provide **logical data independence**, **security**, and **query reuse**:
1. **Security (Row/Column Hiding):** Expose `public_employees(id, name, dept)` without exposing `salary` or `ssn`.
2. **Abstraction:** Refactor or split a base table while keeping a legacy view interface intact for older apps.
3. **Simplification:** Hide complex 6-table joins behind a clean `v_order_summary` interface.
4. **Performance (Materialized Views):** Precompute expensive multi-million-row aggregations for dashboards.

## 3. Intuition & Analogy
- **Standard View:** A **live security camera feed**—it stores no video, just points a lens at the room. Whenever you look at the monitor, you see what is happening *right now*.
- **Materialized View:** A **printed photograph**—it takes up physical space and shows the room exactly as it looked when the photo was snapped. Looking at it is instant, but you must take a new photo (`REFRESH`) to see recent changes.

## 4. How It Works

```mermaid
flowchart TD
    Q["SELECT * FROM v_sales WHERE region = 'East'"] --> T{"View Type?"}
    T -- "Standard View" --> R["Query Rewrite / Merge with Base Query"]
    R --> P["Push Predicate region = 'East' into Base Tables"]
    P --> L["Read Live Base Tables (Always Fresh)"]
    T -- "Materialized View" --> M["Read Stored Snapshot Table on Disk"]
    M --> I["Can Use Indexes Built on Materialized View"]
    I --> S["Fast Read (Stale Until REFRESH)"]
```

In **standard views**, the optimizer usually performs **view merging** (inlining the view's `SELECT` into the outer query and pushing down `WHERE` predicates to use base-table indexes). However, if the view contains `GROUP BY`, `DISTINCT`, `LIMIT`, or window functions, predicate pushdown may be restricted.

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Virtual View** | A standard view storing no physical rows; evaluated dynamically at query time. |
| **Materialized View** | A view whose result set is physically stored on disk and refreshed periodically or on demand. |
| **Updatable View** | A simple view (1 base table, no aggregates/`DISTINCT`/`GROUP BY`) through which `INSERT`/`UPDATE`/`DELETE` pass to the base table. |
| **`WITH CHECK OPTION`** | A view constraint preventing `INSERT`/`UPDATE` through the view if the resulting row would violate the view's `WHERE` clause. |
| **`REFRESH MATERIALIZED VIEW`** | PostgreSQL command to recompute a materialized view (`CONCURRENTLY` allows reads during refresh if a unique index exists). |
| **View Merging** | Optimizer technique that flattens a view into the outer query for joint optimization. |

## 6. Worked Example / Numerical
Suppose `orders` has 10,000,000 rows (`status`, `region`, `amount`).

```sql
-- 1. Standard View: Security + Simplicity (0 extra storage)
CREATE VIEW v_completed_orders AS
SELECT order_id, customer_id, region, amount
FROM orders
WHERE status = 'completed';

-- 2. Materialized View (PostgreSQL): Precomputed summary
CREATE MATERIALIZED VIEW mv_regional_sales AS
SELECT region, COUNT(*) AS order_count, SUM(amount) AS total_revenue
FROM orders
WHERE status = 'completed'
GROUP BY region;

CREATE UNIQUE INDEX idx_mv_region ON mv_regional_sales (region);

-- Fast dashboard read (scans ~5 rows instead of 10,000,000!)
SELECT * FROM mv_regional_sales WHERE region = 'East';

-- Refresh without blocking concurrent readers (requires unique index)
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_regional_sales;
```

**Performance Trade-Off:**
- Querying `v_completed_orders` with `GROUP BY region` scans millions of rows on every dashboard load.
- Querying `mv_regional_sales` reads ~5 precomputed rows in < 1 ms, but reflects data only as of the last `REFRESH`.

## 7. Advantages, Disadvantages & Trade-Offs
- **Standard Views:**
  - *Pros:* Zero storage overhead, always 100% real-time, enforces column/row-level access control.
  - *Cons:* Nesting views inside views ("view-on-view-on-view") often hides expensive joins and prevents the optimizer from simplifying redundant joins, causing severe latency.
- **Materialized Views:**
  - *Pros:* Turns multi-second aggregations into sub-millisecond reads; supports its own indexes.
  - *Cons:* Consumes disk space, introduces data staleness, and `REFRESH` consumes heavy CPU/I/O (PostgreSQL does full recomputation; MySQL lacks native materialized views and requires trigger/cron-maintained summary tables).

## 8. Comparison Table

| Feature | Standard (Virtual) View | Materialized View | Base Table |
| :--- | :---: | :---: | :---: |
| **Stores Data on Disk?** | No (definition only) | Yes (snapshot of rows) | Yes (source of truth) |
| **Data Freshness** | Always live | Stale until refreshed | Always live |
| **Read Speed (Complex Aggs)** | Slow (recomputes each time) | Fast (precomputed) | N/A |
| **Can Have Own Indexes?** | No (uses base table indexes) | Yes | Yes |
| **Directly Updatable?** | Only simple 1-table views | No (read-only snapshot) | Yes |
| **Native MySQL 8.4 Support?** | Yes | No (emulated via summary tables) | Yes |

## 9. Real-World Usage
- **Multi-Tenant / PII Isolation:** Creating `v_users_public` omitting `password_hash`, `email`, and `phone` and granting analytics teams `SELECT` only on the view.
- **BI Dashboards:** PostgreSQL/Oracle materialized views refreshed every 15 minutes via `pg_cron` or Airflow for executive KPI boards.
- **Zero-Downtime Schema Refactoring:** Renaming or splitting a table while exposing a view with the old table's name and columns so legacy microservices keep working during migration.

## 10. Common Misconceptions
1. **"Creating a standard view makes the query faster."** False! A standard view is just a saved macro/query—it runs the exact same underlying work (and sometimes worse if nested poorly). Only *materialized* views cache results.
2. **"All views are read-only."** False—simple single-table views without `GROUP BY`, `DISTINCT`, aggregates, or `UNION` are updatable in standard SQL, PostgreSQL, and MySQL.
3. **"Materialized views update automatically in PostgreSQL when base tables change."** False—PostgreSQL requires explicit `REFRESH MATERIALIZED VIEW` (unlike Oracle's `ON COMMIT` fast-refresh materialized views).

## 11. Quick Revision
- **Standard view** = virtual table (stores SQL definition only, always live, 0 storage).
- **Materialized view** = physical snapshot (stores rows on disk, fast reads, supports indexes, stale until `REFRESH`).
- **`WITH CHECK OPTION`** blocks `INSERT`/`UPDATE` through an updatable view if the modified row would disappear from the view.
- **`REFRESH MATERIALIZED VIEW CONCURRENTLY`** in PostgreSQL avoids blocking reads, but requires a `UNIQUE` index.
- Avoid deeply nested views-on-views; they hide join complexity and hurt query plans.
- **1-Minute Spoken Interview Answer:** "A standard view is a saved `SELECT` query that acts like a virtual table—it stores no data and always reflects live base-table changes, making it great for column-level security and simplifying complex joins. A materialized view physically stores the query's result set on disk so expensive aggregations can be read in milliseconds and even indexed, at the trade-off of extra storage and stale data until an explicit `REFRESH`. Standard views can also be updatable when they map cleanly to a single base table without grouping or aggregates, and `WITH CHECK OPTION` ensures updates through the view still satisfy its `WHERE` filter."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a standard view and a materialized view?</summary>

- **Concise Answer (2–5 sentences):** A standard view stores only the SQL query definition and computes results dynamically from base tables on every read, so it uses no extra storage and is always up to date. A materialized view physically stores the computed rows on disk, making reads very fast (and indexable) at the cost of storage space and eventual staleness until refreshed.
- **Go Deeper:** PostgreSQL and Oracle support materialized views natively, whereas MySQL does not—in MySQL, teams emulate them using regular summary tables updated via scheduled jobs or triggers.
- **Likely Follow-Up:** Does a standard view improve query performance? *Answer:* No—it only improves modularity and security; it does not cache data.
- **Common Trap:** Confusing a standard view with a cached table.
</details>

<details>
<summary>2. [Basic] When is a standard view updatable, and when is it not?</summary>

- **Concise Answer (2–5 sentences):** A view is generally updatable if it selects from a single base table and does not use `GROUP BY`, `HAVING`, `DISTINCT`, `UNION`/`INTERSECT`/`EXCEPT`, window functions, `LIMIT`, or aggregate functions. If each view row cannot map unambiguously back to a single base-table row, updates are rejected.
- **Go Deeper:** In PostgreSQL, you can still make complex multi-table views "updatable" by attaching an `INSTEAD OF` trigger that routes `INSERT`/`UPDATE`/`DELETE` to the appropriate base tables.
- **Likely Follow-Up:** What happens if a base table has a `NOT NULL` column with no default that is excluded from the view? *Answer:* `UPDATE` and `DELETE` on existing rows still work, but `INSERT` through the view will fail.
- **Common Trap:** Assuming all views are strictly read-only.
</details>

<details>
<summary>3. [Intermediate] What does `WITH CHECK OPTION` do on a view?</summary>

- **Concise Answer (2–5 sentences):** `WITH CHECK OPTION` prevents any `INSERT` or `UPDATE` through an updatable view that would produce a row no longer visible in that view (i.e., violating the view's `WHERE` clause).
- **Go Deeper:** For example, if `v_active_users` has `WHERE status = 'active' WITH CHECK OPTION`, running `UPDATE v_active_users SET status = 'banned' WHERE id = 5` is rejected with a check-option violation instead of silently making row 5 vanish from the view.
- **Likely Follow-Up:** What is the difference between `LOCAL` and `CASCADED` check options? *Answer:* `CASCADED` (the default) checks the view's `WHERE` clause *and* all underlying views' `WHERE` clauses; `LOCAL` checks only the current view (unless underlying views also specify check options).
- **Common Trap:** Thinking `WITH CHECK OPTION` validates `SELECT` queries—it only applies to `INSERT` and `UPDATE` through the view.
</details>

<details>
<summary>4. [Intermediate] How does `REFRESH MATERIALIZED VIEW CONCURRENTLY` work in PostgreSQL?</summary>

- **Concise Answer (2–5 sentences):** Normally, `REFRESH MATERIALIZED VIEW` acquires an `ACCESS EXCLUSIVE` lock, blocking all `SELECT` queries while recomputing. Adding `CONCURRENTLY` computes the new snapshot in the background, diffs it against the old snapshot, and applies only the changes—allowing concurrent reads to proceed without blocking.
- **Go Deeper:** `CONCURRENTLY` requires at least one `UNIQUE` index on the materialized view (with no `WHERE` clause) so PostgreSQL can match old and new rows during the diff. It takes longer than a non-concurrent refresh because of the diff step.
- **Likely Follow-Up:** Can `REFRESH MATERIALIZED VIEW CONCURRENTLY` run on an unpopulated view (`WITH NO DATA`)? *Answer:* No—the initial population must be a regular `REFRESH MATERIALIZED VIEW`.
- **Common Trap:** Trying `CONCURRENTLY` without creating a `UNIQUE` index first.
</details>

<details>
<summary>5. [Intermediate] How do views improve database security?</summary>

- **Concise Answer (2–5 sentences):** Views enforce column-level and row-level security by exposing only specific columns and `WHERE`-filtered rows to restricted roles. You can revoke `SELECT` on the base table from a role and grant `SELECT` only on the view.
- **Go Deeper:** In PostgreSQL, views run with the permissions of the view *owner* by default (unless `security_invoker = true` in PG 15+), so a restricted user can read the view without having direct access to the underlying table. Note: Also set `security_barrier = true` if untrusted users can pass malicious functions in `WHERE` that might leak hidden rows via side-channel errors (e.g., division by zero).
- **Likely Follow-Up:** What is Row-Level Security (RLS), and how does it compare to views? *Answer:* RLS (`CREATE POLICY`) attaches tenant/user filters directly to the base table itself, avoiding the need to maintain separate views per role.
- **Common Trap:** Forgetting to revoke direct `SELECT` on the base table after creating the restricted view.
</details>

<details>
<summary>6. [Intermediate] Why can nesting views inside other views hurt query performance?</summary>

- **Concise Answer (2–5 sentences):** Deeply nested views hide table joins and aggregations behind layers of abstraction. Developers query a "simple" view without realizing it triggers 8 joins underneath, and optimizers can struggle to push predicates or eliminate unused joins across complex view boundaries (especially when views use `DISTINCT`, `GROUP BY`, or `LEFT JOIN`).
- **Go Deeper:** A classic anti-pattern is joining `v_customer_summary` to `v_customer_orders` when both views internally join `customers` and `orders`—causing the base tables to be scanned twice.
- **Likely Follow-Up:** How do you diagnose a slow query on a view? *Answer:* Run `EXPLAIN (ANALYZE, BUFFERS)` on the query; the plan expands the underlying base-table scans and joins.
- **Common Trap:** Treating views like encapsulation in OOP without checking the expanded execution plan.
</details>

<details>
<summary>7. [Advanced] What happens to a view if you `ALTER TABLE` on its underlying base table?</summary>

- **Concise Answer (2–5 sentences):** In PostgreSQL, views bind to base column OIDs at creation time, so you *cannot* `DROP COLUMN` or change a column's type on a base table if a view references it (unless you `DROP ... CASCADE` the view). In MySQL, `ALTER TABLE` succeeds, but querying the view afterward fails at runtime if referenced columns were removed.
- **Go Deeper:** Also, `CREATE VIEW v AS SELECT * FROM t` expands `*` at view creation time—if you later `ADD COLUMN c` to `t`, `v` will *not* automatically include `c` until recreated.
- **Likely Follow-Up:** Does `SELECT *` in a view dynamically pick up newly added columns? *Answer:* No—the column list is frozen when `CREATE VIEW` runs.
- **Common Trap:** Assuming `CREATE VIEW v AS SELECT * FROM t` automatically updates when `t` gains new columns.
</details>

<details>
<summary>8. [Advanced] When would you choose a Materialized View vs an in-memory cache (like Redis)?</summary>

- **Concise Answer (2–5 sentences):** Choose a materialized view when the data is relational, queried with ad-hoc SQL filters/sorts/joins, and benefits from transactional consistency with other tables inside the same DB. Choose Redis when you need sub-millisecond key-value lookups, ultra-high read QPS, per-key TTLs, or want to offload read traffic completely from the database server.
- **Go Deeper:** Materialized views keep everything inside SQL (no dual-write or cache-invalidation code in the app), while Redis scales horizontally for hot keys.
- **Likely Follow-Up:** How can you emulate incremental refresh for a materialized view in PostgreSQL or MySQL? *Answer:* Maintain a summary table updated by triggers or change-data-capture (CDC) streams (e.g., Debezium) rather than full-table recomputation.
- **Common Trap:** Using full-refresh materialized views for data that must be fresh within 100 ms.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** You have `employees(id, name, dept, salary)`. Create a view `v_eng_staff` that shows only Engineering staff (`id`, `name`, `dept`) and blocks any `UPDATE` through the view that tries to move an employee out of `'Engineering'`.
**Solution:**
```sql
CREATE VIEW v_eng_staff AS
SELECT id, name, dept
FROM employees
WHERE dept = 'Engineering'
WITH CHECK OPTION;
```

**Problem 2:** You create `CREATE VIEW v_all AS SELECT * FROM items;` when `items` has columns `(id, name)`. Later you run `ALTER TABLE items ADD COLUMN price INT;`. What columns does `SELECT * FROM v_all;` return?
**Solution:** Only `(id, name)`. Views expand `SELECT *` into explicit column references at `CREATE VIEW` time.

## 14. Further Reading
- [PostgreSQL Documentation: CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html)
- [PostgreSQL Documentation: Materialized Views](https://www.postgresql.org/docs/current/rules-materializedviews.html)
- [MySQL 8.4 Reference Manual: Views](https://dev.mysql.com/doc/refman/8.4/en/views.html)

---
**Navigation:** [Previous: Set Operations](./04-set-operations.md) | [Module Index](./README.md) | [Next: DELETE vs TRUNCATE vs DROP](./06-delete-vs-truncate-vs-drop.md)
