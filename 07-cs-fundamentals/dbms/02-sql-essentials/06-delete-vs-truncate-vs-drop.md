# `DELETE` vs `TRUNCATE` vs `DROP`

> **Summary:** `DELETE` removes selected rows via row-by-row DML logging, `TRUNCATE` rapidly empties an entire table via DDL page deallocation, and `DROP` permanently removes both the data and the table's schema definition.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [00: SQL Command Categories](./00-sql-command-categories.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–20 min |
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
Three SQL commands remove data or tables at different levels of granularity:
- **`DELETE FROM table [WHERE ...]` (DML):** Removes specific rows (or all rows if `WHERE` is omitted) one row at a time, firing `DELETE` triggers and logging each row deletion.
- **`TRUNCATE TABLE table` (DDL):** Removes *all* rows from a table instantaneously by deallocating/resetting its storage pages, keeping the empty table structure intact.
- **`DROP TABLE table` (DDL):** Completely destroys the table's rows, indexes, triggers, constraints, and schema entry from the data dictionary.

## 2. Why It Exists
Deleting 50 million rows with `DELETE FROM big_table` generates massive undo/redo WAL logs, bloats indexes/dead tuples, and can take minutes or hours. `TRUNCATE` provides an $O(1)$-style storage reset when you want to wipe a table clean, while `DROP` cleans up the schema object itself.

## 3. Intuition & Analogy
Imagine a **filing cabinet** full of folders:
- **`DELETE`**: Opening the drawer, reading labels, and shredding specific folders one by one (slow, leaves shredded paper/free space inside the drawer, keeps the cabinet).
- **`TRUNCATE`**: Dumping the entire drawer out in one motion and putting a fresh empty liner in (fast, empty drawer ready for reuse, keeps the cabinet).
- **`DROP`**: Throwing the entire filing cabinet into the dumpster (no folders, no drawer, no cabinet).

## 4. How It Works

```mermaid
flowchart TD
    CMD["Command"] --> D["DELETE (DML)"]
    CMD --> T["TRUNCATE (DDL)"]
    CMD --> R["DROP (DDL)"]
    D --> D1["Scan rows matching WHERE"]
    D1 --> D2["Acquire Row Locks + Fire Row Triggers"]
    D2 --> D3["Write Row-Level Undo/Redo WAL"]
    T --> T1["Acquire Table Exclusive Lock"]
    T1 --> T2["Deallocate Data Pages + Reset Identity (optional)"]
    T2 --> T3["Minimal Metadata WAL"]
    R --> R1["Acquire Table Exclusive Lock"]
    R1 --> R2["Drop Data Pages + Indexes + Catalog Metadata"]
```

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **WAL (Write-Ahead Log)** | Durable transaction log recording changes before data pages are flushed. |
| **High-Water Mark (HWM)** | Boundary of allocated blocks in a table; `DELETE` leaves HWM high, `TRUNCATE` resets it. |
| **Dead Tuple / Fragmentation** | Space left behind by `DELETE` (e.g., MVCC dead tuples in PostgreSQL) requiring `VACUUM` to reclaim for OS/new pages. |
| **Identity / Auto-Increment Reset** | Resetting sequence/auto-increment counters back to 1 (default in MySQL `TRUNCATE`; optional `RESTART IDENTITY` in PostgreSQL). |
| **Implicit Commit** | Automatic commit triggered by DDL (`TRUNCATE`/`DROP`) in MySQL and Oracle, making them non-rollbackable there. |

## 6. Worked Example / Numerical
Suppose `logs` has **10,000,000 rows** (~2 GB on disk) and an `AUTO_INCREMENT` / `SERIAL` column `id` currently at `10,000,000`:

1. **`DELETE FROM logs;` (no `WHERE`):**
   - Logs 10M row deletions to WAL/undo log.
   - Takes seconds to minutes; table still occupies ~2 GB on disk until `VACUUM FULL` / `OPTIMIZE TABLE`.
   - Next `INSERT` gets `id = 10,000,001`.
   - Can be rolled back with `ROLLBACK;` in **both** PostgreSQL and MySQL.
2. **`TRUNCATE TABLE logs;`:**
   - Unlinks/deallocates the 2 GB data file in milliseconds.
   - Reclaims ~2 GB back to the OS immediately.
   - **MySQL:** Automatically resets `AUTO_INCREMENT` to `1` and triggers an implicit commit (cannot roll back).
   - **PostgreSQL:** Keeps sequence at `10,000,001` unless you write `TRUNCATE TABLE logs RESTART IDENTITY;`, and *can* be rolled back inside `BEGIN ... ROLLBACK`.
3. **`DROP TABLE logs;`:**
   - Removes the 2 GB data file, all indexes, constraints, and the `logs` entry from the catalog.
   - Subsequent `SELECT * FROM logs;` fails with `relation "logs" does not exist`.

## 7. Advantages, Disadvantages & Trade-Offs
- **`DELETE`:**
  - *Pros:* Supports `WHERE`, fires row-level triggers, fully transactional/rollbackable everywhere, only locks affected rows.
  - *Cons:* Slow for huge tables, heavy WAL/undo bloat, leaves fragmented space/dead tuples.
- **`TRUNCATE`:**
  - *Pros:* Near-instantaneous regardless of row count, immediately frees disk space, minimal logging.
  - *Cons:* Cannot filter with `WHERE`, requires an exclusive table lock (blocks all readers/writers), bypasses `ON DELETE` row triggers, and cannot be rolled back in MySQL/Oracle.
- **`DROP`:**
  - *Pros:* Completely cleans up unused tables and dependencies (`CASCADE`).
  - *Cons:* Destructive—requires `CREATE TABLE` + index rebuilds to recreate.

## 8. Comparison Table

| Dimension | `DELETE` | `TRUNCATE` | `DROP` |
| :--- | :--- | :--- | :--- |
| **Command Category** | DML | DDL | DDL |
| **Supports `WHERE`?** | Yes | No | No |
| **Table Structure Kept?** | Yes | Yes | No |
| **Fires `ON DELETE` Row Triggers?** | Yes | No (PostgreSQL supports `ON TRUNCATE` triggers) | No |
| **Rollback Inside Transaction?** | Yes (All engines) | PostgreSQL: Yes / MySQL & Oracle: No | PostgreSQL: Yes / MySQL & Oracle: No |
| **Speed on Large Table** | Slow ($O(N)$) | Very fast ($O(1)$ page dealloc) | Very fast ($O(1)$) |
| **Reclaims Disk Space Immediately?** | No (marks free/dead) | Yes | Yes |
| **Resets Auto-Increment / Sequence?** | No | MySQL: Yes / PG: Optional (`RESTART IDENTITY`) | N/A (table gone) |
| **Lock Scope** | Row locks | Table exclusive lock | Table exclusive lock |

## 9. Real-World Usage
- **`DELETE` (Batched):** Purging old records in production (`DELETE FROM events WHERE created_at < '2024-01-01' LIMIT 10000` in a loop) to avoid long locks and replication lag.
- **`TRUNCATE`:** Resetting staging/ETL tables between nightly data loads, or clearing test databases between integration test suites.
- **`DROP`:** Removing temporary tables or retiring deprecated feature tables after a safe deprecation window.

## 10. Common Misconceptions
1. **"`TRUNCATE` can never be rolled back in any database."** False! In **PostgreSQL** and **SQL Server**, `TRUNCATE` is transactional and can be rolled back inside an explicit `BEGIN ... ROLLBACK` block. It is non-rollbackable in MySQL and Oracle due to implicit commits.
2. **"`TRUNCATE` is faster because it doesn't log anything."** Slightly misleading—even `TRUNCATE` writes minimal metadata/page-deallocation records to the WAL/redo log so crash recovery stays consistent; it is faster because it doesn't log *individual rows*.
3. **"`DELETE FROM table` frees disk space back to the operating system."** False—it marks space reusable inside the table (or creates dead tuples for `VACUUM` in PostgreSQL), leaving the file size unchanged unless you run `VACUUM FULL` or `OPTIMIZE TABLE`.

## 11. Quick Revision
- **`DELETE`** = DML, row-by-row, supports `WHERE`, fires triggers, slow on big tables, always rollbackable.
- **`TRUNCATE`** = DDL, all rows, no `WHERE`, fast page deallocation, frees space, skips `ON DELETE` triggers.
- **`DROP`** = DDL, deletes data + schema + indexes + constraints.
- **PostgreSQL** can roll back `TRUNCATE` and `DROP` inside a transaction; **MySQL** cannot (implicit commit).
- **1-Minute Spoken Interview Answer:** "`DELETE`, `TRUNCATE`, and `DROP` differ in scope, speed, and logging. `DELETE` is a DML command that removes rows matching an optional `WHERE` clause one by one, firing row triggers and generating full undo/redo logs, which makes it slower on large tables and leaves space fragmented. `TRUNCATE` is a DDL command that wipes all rows at once by deallocating data pages, immediately reclaiming disk space and skipping `ON DELETE` row triggers. `DROP` is also DDL, but removes the entire table definition, indexes, and constraints from the catalog. Note that while DML `DELETE` is rollbackable everywhere, `TRUNCATE` and `DROP` trigger an implicit commit in MySQL, whereas PostgreSQL supports rolling them back inside a transaction."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the core difference between `DELETE`, `TRUNCATE`, and `DROP`?</summary>

- **Concise Answer (2–5 sentences):** `DELETE` removes specific rows (or all rows) using row-level DML logging while keeping the table. `TRUNCATE` removes all rows via fast DDL page deallocation while keeping the empty table. `DROP` removes both all data and the table's schema, indexes, and constraints from the database.
- **Go Deeper:** Because `DELETE` logs each row, it is ideal for selective removals (`WHERE`), whereas `TRUNCATE` is meant for resetting an entire table.
- **Likely Follow-Up:** Which category does each belong to? *Answer:* `DELETE` is DML; `TRUNCATE` and `DROP` are DDL.
- **Common Trap:** Calling `TRUNCATE` a DML command.
</details>

<details>
<summary>2. [Basic] Why is `TRUNCATE` much faster than `DELETE` without a `WHERE` clause?</summary>

- **Concise Answer (2–5 sentences):** `DELETE` scans the table, acquires row locks, fires `DELETE` triggers, updates every index entry, and writes undo/redo log records for every single row. `TRUNCATE` acquires a table-level lock, deallocates the table's data and index pages in bulk, and writes only minimal metadata to the transaction log.
- **Go Deeper:** On a 50-million-row table, `DELETE` can take minutes and bloat the WAL, while `TRUNCATE` finishes in milliseconds.
- **Likely Follow-Up:** Does `TRUNCATE` fire `ON DELETE` triggers? *Answer:* No—because it doesn't process individual rows.
- **Common Trap:** Saying `TRUNCATE` writes zero transaction logs at all—it still logs page/file deallocation for crash safety.
</details>

<details>
<summary>3. [Intermediate] Can `TRUNCATE` be rolled back?</summary>

- **Concise Answer (2–5 sentences):** It depends on the DBMS. In **PostgreSQL** and **SQL Server**, `TRUNCATE` is transactional and can be rolled back if executed inside an explicit `BEGIN ... ROLLBACK` block. In **MySQL** and **Oracle**, `TRUNCATE` is DDL that issues an implicit commit, so it cannot be rolled back.
- **Go Deeper:** In PostgreSQL, `TRUNCATE` creates new empty storage files (`relfilenode`) and only unlinks the old files upon `COMMIT`; if `ROLLBACK` runs, it simply discards the new empty file and keeps the old one.
- **Likely Follow-Up:** What about `DROP TABLE`? *Answer:* Same rule—rollbackable inside a transaction in PostgreSQL, implicit commit in MySQL/Oracle.
- **Common Trap:** Giving a blanket "No, `TRUNCATE` can never be rolled back" answer without distinguishing PostgreSQL from MySQL/Oracle.
</details>

<details>
<summary>4. [Intermediate] How do `DELETE` and `TRUNCATE` affect `AUTO_INCREMENT` / `SERIAL` counters?</summary>

- **Concise Answer (2–5 sentences):** `DELETE` never resets the auto-increment or sequence counter—the next inserted row continues from the previous maximum. `TRUNCATE` in MySQL automatically resets `AUTO_INCREMENT` to `1`, whereas PostgreSQL's `TRUNCATE` preserves the sequence value unless you explicitly add `RESTART IDENTITY`.
- **Go Deeper:** In PostgreSQL, `TRUNCATE t RESTART IDENTITY` resets owned sequences; `CONTINUE IDENTITY` is the default.
- **Likely Follow-Up:** Why might resetting an ID counter in production be dangerous? *Answer:* External logs, caches, or soft-referenced systems may still hold old IDs, causing ID collisions.
- **Common Trap:** Assuming PostgreSQL `TRUNCATE` resets `SERIAL`/`IDENTITY` automatically like MySQL does.
</details>

<details>
<summary>5. [Intermediate] What happens when you run `TRUNCATE` on a parent table referenced by a Foreign Key?</summary>

- **Concise Answer (2–5 sentences):** Both PostgreSQL and MySQL reject `TRUNCATE` on a table referenced by a foreign key from another table, even if the child table is currently empty. In PostgreSQL, you must either truncate both tables together or use `TRUNCATE parent CASCADE` (which also truncates all referencing child tables!).
- **Go Deeper:** In MySQL InnoDB, `TRUNCATE` is blocked whenever any foreign key references the table unless `FOREIGN_KEY_CHECKS = 0` is set (which is risky because it can leave orphan rows).
- **Likely Follow-Up:** Why does `TRUNCATE` block even if the child table is empty? *Answer:* Because `TRUNCATE` is a DDL metadata operation that does not scan rows to verify referential integrity.
- **Common Trap:** Running `TRUNCATE ... CASCADE` in PostgreSQL without realizing it will wipe child tables too!
</details>

<details>
<summary>6. [Intermediate] How do you delete 50 million old rows from a live production table without causing downtime?</summary>

- **Concise Answer (2–5 sentences):** Never run a single huge `DELETE`—it holds row locks for minutes, fills the undo/WAL log, and causes replication lag. Instead, delete in small batches (e.g., 5,000–10,000 rows per transaction using primary-key ranges or `LIMIT`) with short pauses between batches, or if keeping only a small fraction, copy the kept rows to a new table and swap names.
- **Go Deeper:** For time-series data (logs, events), use **table partitioning** (e.g., monthly partitions) so expiring old data is an instant `DROP TABLE` or `DETACH PARTITION` instead of `DELETE`.
- **Likely Follow-Up:** After batch-deleting 50M rows in PostgreSQL, how do you reclaim disk space? *Answer:* Regular `VACUUM` marks space reusable internally; `VACUUM FULL` or `pg_repack` shrinks the OS file (with `pg_repack` avoiding long exclusive locks).
- **Common Trap:** Running `DELETE FROM big_table WHERE created_at < ...` in one giant transaction during peak traffic.
</details>

<details>
<summary>7. [Advanced] Why does `TRUNCATE` sometimes hang in production even though it is an $O(1)$ operation?</summary>

- **Concise Answer (2–5 sentences):** `TRUNCATE` requires an exclusive table lock (`ACCESS EXCLUSIVE` in PostgreSQL, metadata lock in MySQL). If any long-running `SELECT` query is currently reading that table, `TRUNCATE` must wait for the `SELECT` to finish—and while it waits, all new `SELECT`s and `INSERT`s queue up behind it.
- **Go Deeper:** Always set a `lock_timeout` before running `TRUNCATE` or `DROP` in production so it fails fast rather than blocking the connection pool.
- **Likely Follow-Up:** Which lock does `DELETE` take on the table? *Answer:* `ROW EXCLUSIVE` (PostgreSQL) / intention-exclusive (MySQL), which does *not* block concurrent `SELECT`s under MVCC.
- **Common Trap:** Assuming fast execution time means zero locking impact.
</details>

<details>
<summary>8. [Advanced] What is the difference between `DROP TABLE` and `TRUNCATE TABLE` for dependent views, indexes, and permissions?</summary>

- **Concise Answer (2–5 sentences):** `TRUNCATE TABLE` preserves all indexes, constraints, triggers, `GRANT` permissions, and dependent views. `DROP TABLE` permanently deletes all indexes, triggers, constraints, and permissions on that table, and either fails if views depend on it (PostgreSQL without `CASCADE`) or breaks those views at runtime (MySQL).
- **Go Deeper:** If you `DROP` and recreate a table, you must remember to re-apply all `GRANT` privileges, foreign keys, and indexes—forgetting `GRANT`s is a common post-deployment outage cause.
- **Likely Follow-Up:** How do you safely drop a table and everything depending on it in PostgreSQL? *Answer:* `DROP TABLE name CASCADE` (inspect dependencies first!).
- **Common Trap:** Dropping and recreating a table to empty it, accidentally losing all indexes and `GRANT` permissions.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** You want to empty `staging_imports` (5 million rows) every night before loading fresh CSV data, while keeping its indexes and `GRANT` permissions intact. Should you use `DELETE`, `TRUNCATE`, or `DROP`?
**Solution:** **`TRUNCATE TABLE staging_imports;`** — It empties the table in milliseconds, preserves indexes and permissions, and immediately reclaims disk space.

**Problem 2:** In PostgreSQL, you run:
```sql
BEGIN;
TRUNCATE TABLE orders;
ROLLBACK;
SELECT COUNT(*) FROM orders;
```
Assuming `orders` had 100 rows before `BEGIN`, what does `SELECT COUNT(*)` return in PostgreSQL vs MySQL?
**Solution:**
- **PostgreSQL:** `100` (transactional `TRUNCATE` is rolled back).
- **MySQL:** `0` (`TRUNCATE` triggers an implicit commit before/as DDL executes, so `ROLLBACK` does nothing).

## 14. Further Reading
- [PostgreSQL Documentation: TRUNCATE](https://www.postgresql.org/docs/current/sql-truncate.html)
- [PostgreSQL Documentation: DELETE](https://www.postgresql.org/docs/current/sql-delete.html)
- [MySQL 8.4 Reference Manual: TRUNCATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/truncate-table.html)

---
**Navigation:** [Previous: Views](./05-views.md) | [Module Index](./README.md) | [Next: NULLs and Three-Valued Logic](./07-nulls-and-three-valued-logic.md)
