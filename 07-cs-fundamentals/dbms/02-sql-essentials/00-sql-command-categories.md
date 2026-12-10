# SQL Command Categories (DDL, DML, DQL, DCL, TCL)

> **Summary:** SQL statements are grouped into five functional categories—DDL (schema), DML (data modification), DQL (data retrieval), DCL (permissions), and TCL (transactions)—based on what database layer they manipulate and how they behave under transactions.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [Module 00: DBMS Foundations](../00-foundations/README.md) |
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
SQL (Structured Query Language) is divided into five standard command sublanguages:
1. **DDL (Data Definition Language):** Defines and modifies database structure/schema (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`).
2. **DML (Data Manipulation Language):** Modifies stored data rows (`INSERT`, `UPDATE`, `DELETE`, `MERGE`).
3. **DQL (Data Query Language):** Retrieves data without modifying state (`SELECT`). Note: Many textbooks group `SELECT` under DML, while interview curricula separate it as DQL.
4. **DCL (Data Control Language):** Controls access rights and privileges (`GRANT`, `REVOKE`).
5. **TCL (Transaction Control Language):** Manages transaction boundaries and durability (`BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `SET TRANSACTION`).

For hands-on syntax practice across dialects, see the [SQL Track](../../../01-languages/sql/README.md).

## 2. Why It Exists
A relational DBMS must separate **who can touch what** (DCL), **what shape the containers have** (DDL), **what rows live inside** (DML/DQL), and **when changes become atomic and permanent** (TCL). Grouping commands this way lets the database engine enforce distinct locking, logging, privilege checking, and autocommit rules for each category.

## 3. Intuition & Analogy
Think of a **bank vault building**:
- **DDL** is the **architect and contractor**: building walls, adding safety-deposit boxes, or demolishing a room (`CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`).
- **DML** is the **bank teller**: putting cash into boxes, updating balances, or removing notes (`INSERT`, `UPDATE`, `DELETE`).
- **DQL** is the **auditor**: reading ledgers and counting balances without changing anything (`SELECT`).
- **DCL** is the **security chief**: issuing or revoking keycards (`GRANT`, `REVOKE`).
- **TCL** is the **escrow manager**: confirming a multi-step transfer is finalized (`COMMIT`) or voiding the whole batch if one step fails (`ROLLBACK`).

## 4. How It Works
When a client sends an SQL statement, the parser classifies it and routes it through privilege checks, lock acquisition, and transaction/WAL (Write-Ahead Log) handling:

```mermaid
flowchart TD
    A["SQL Statement"] --> B["Parser & Classifier"]
    B --> C["DDL: CREATE, ALTER, DROP, TRUNCATE"]
    B --> D["DML: INSERT, UPDATE, DELETE, MERGE"]
    B --> E["DQL: SELECT"]
    B --> F["DCL: GRANT, REVOKE"]
    B --> G["TCL: COMMIT, ROLLBACK, SAVEPOINT"]
    C --> H["Updates Data Dictionary / Catalog + Heavy Schema Lock"]
    D --> I["Updates Table/Index Pages + Row Locks + Undo/Redo Logs"]
    E --> J["Reads MVCC Snapshot / Shared Locks"]
    F --> K["Updates System Privilege Tables"]
    G --> L["Finalizes or Reverts Transaction Scope"]
```

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **DDL (Data Definition Language)** | Commands that define, alter, or remove schema objects stored in the system catalog. |
| **DML (Data Manipulation Language)** | Commands that insert, update, delete, or merge tuples inside existing tables. |
| **DQL (Data Query Language)** | Read-only querying (`SELECT`) that projects, filters, joins, and aggregates data. |
| **DCL (Data Control Language)** | Commands (`GRANT`, `REVOKE`) managing user/role permissions on database objects. |
| **TCL (Transaction Control Language)** | Commands (`COMMIT`, `ROLLBACK`, `SAVEPOINT`) governing ACID transaction boundaries. |
| **Implicit Commit** | Automatic `COMMIT` triggered by a DBMS (e.g., MySQL/Oracle) before/after executing DDL statements. |
| **System Catalog (Data Dictionary)** | Internal metadata tables storing schemas, columns, constraints, indexes, and privileges. |

## 6. Worked Example / Numerical
Consider a banking workflow showing how all five categories collaborate in one session:

```sql
-- 1. DDL: Define schema
CREATE TABLE accounts (
    account_id INT PRIMARY KEY,
    owner_name VARCHAR(100) NOT NULL,
    balance    NUMERIC(12, 2) NOT NULL CHECK (balance >= 0)
);

-- 2. DCL: Grant least-privilege access to app role
GRANT SELECT, INSERT, UPDATE ON accounts TO app_service;

-- 3. TCL + DML: Atomic transfer
BEGIN;
    INSERT INTO accounts (account_id, owner_name, balance)
    VALUES (1, 'Asha', 1000.00), (2, 'Ravi', 500.00);

    SAVEPOINT before_transfer;

    UPDATE accounts SET balance = balance - 200.00 WHERE account_id = 1;
    UPDATE accounts SET balance = balance + 200.00 WHERE account_id = 2;
COMMIT;

-- 4. DQL: Verify final state
SELECT account_id, owner_name, balance
FROM accounts
ORDER BY account_id;
```

**Expected Output of `SELECT`:**

| account_id | owner_name | balance |
| :---: | :--- | :---: |
| 1 | Asha | 800.00 |
| 2 | Ravi | 700.00 |

**Dialect Trap (Implicit Commit):**
In **MySQL (InnoDB)**, if you run `CREATE TABLE temp_log (id INT);` inside an open transaction before `ROLLBACK;`, MySQL issues an **implicit commit** before executing the DDL—your prior `UPDATE`s cannot be rolled back! In **PostgreSQL**, DDL is transactional, so `ROLLBACK` reverts both the `UPDATE`s and the `CREATE TABLE`.

## 7. Advantages, Disadvantages & Trade-Offs
- **Separation of Concerns:** Splitting schema (DDL) from data (DML) and permissions (DCL) enables Role-Based Access Control (RBAC)—application services get DML/DQL privileges without DDL rights, preventing accidental table drops.
- **Transactional DDL vs Implicit-Commit DDL:** PostgreSQL's transactional DDL makes schema migrations atomic and safe to roll back, at the cost of holding catalog/table locks (`ACCESS EXCLUSIVE`) until `COMMIT`. MySQL's implicit-commit DDL simplifies catalog metadata locking but requires careful migration tooling.
- **Autocommit Trade-Off:** Running DML with `autocommit = ON` is convenient for ad-hoc queries but dangerous for multi-step business logic, where forgetting `BEGIN` leaves partial updates permanent on failure.

## 8. Comparison Table

| Category | Core Commands | Target | Rollback Behavior | Typical Lock Scope |
| :--- | :--- | :--- | :--- | :--- |
| **DDL** | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` | Schema / Metadata | Engine-dependent (Transactional in PostgreSQL; Implicit commit in MySQL/Oracle) | Table / Schema-level exclusive lock |
| **DML** | `INSERT`, `UPDATE`, `DELETE`, `MERGE` | Table Rows | Fully rollbackable within a transaction | Row-level locks (plus table intention locks) |
| **DQL** | `SELECT` | Result Set (Read-only) | N/A (no state change) | Snapshot read (MVCC) or shared locks |
| **DCL** | `GRANT`, `REVOKE` | Privileges / Roles | Engine-dependent (Transactional in PostgreSQL; Implicit commit in MySQL) | System catalog / grant tables |
| **TCL** | `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Transaction State | Governs rollback itself | Releases or manages held locks |

## 9. Real-World Usage
- **CI/CD Database Migrations (Flyway, Liquibase, Alembic):** Run DDL inside versioned migration scripts with strict lock timeouts so `ALTER TABLE` does not pile up behind long-running `SELECT`s.
- **Microservice Least Privilege:** Production app credentials are granted only `SELECT`, `INSERT`, `UPDATE`, `DELETE` (DQL/DML), while a separate migration role holds DDL privileges.
- **Financial & Inventory Systems:** Wrap multi-table `INSERT`/`UPDATE` DML batches inside explicit TCL (`BEGIN` ... `COMMIT` / `ROLLBACK`) to preserve atomicity.

## 10. Common Misconceptions
1. **"DDL can never be rolled back."** False—PostgreSQL, SQL Server, and SQLite support transactional DDL. Only engines like MySQL and Oracle force implicit commits around DDL.
2. **"`TRUNCATE` is DML because it removes rows."** In standard SQL and most engines, `TRUNCATE` is classified as **DDL** because it deallocates data pages/segments rather than logging row-by-row deletions.
3. **"`SELECT` is never part of a transaction."** Under `REPEATABLE READ` or `SERIALIZABLE`, `SELECT` establishes or participates in the transaction's MVCC snapshot and holds a virtual snapshot (or predicate locks under SSI) until `COMMIT`/`ROLLBACK`.

## 11. Quick Revision
- **DDL** changes structure (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`).
- **DML** changes rows (`INSERT`, `UPDATE`, `DELETE`, `MERGE`).
- **DQL** reads data (`SELECT`).
- **DCL** manages access (`GRANT`, `REVOKE`).
- **TCL** manages atomicity (`BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`).
- **PostgreSQL** supports transactional DDL; **MySQL** triggers an implicit commit on DDL.
- **1-Minute Spoken Interview Answer:** "SQL commands fall into five categories: DDL defines schema objects like tables and indexes using `CREATE`, `ALTER`, `DROP`, and `TRUNCATE`; DML modifies rows via `INSERT`, `UPDATE`, `DELETE`, and `MERGE`; DQL retrieves data with `SELECT`; DCL controls access using `GRANT` and `REVOKE`; and TCL manages transaction boundaries with `COMMIT`, `ROLLBACK`, and `SAVEPOINT`. A key practical difference is transaction behavior: DML is always rollbackable inside a transaction, whereas DDL triggers an implicit commit in MySQL and Oracle, though PostgreSQL supports transactional DDL."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the five SQL command categories, and which commands belong to each?</summary>

- **Concise Answer (2–5 sentences):** The five categories are DDL (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`), DML (`INSERT`, `UPDATE`, `DELETE`, `MERGE`), DQL (`SELECT`), DCL (`GRANT`, `REVOKE`), and TCL (`BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`). DDL modifies schema metadata, DML modifies table rows, DQL queries data, DCL controls permissions, and TCL controls transaction boundaries.
- **Go Deeper:** The ANSI/ISO SQL standard historically grouped `SELECT` under DML, but modern curricula and interviews separate `SELECT` into DQL because it is read-only and does not generate undo/redo row modifications.
- **Likely Follow-Up:** Why is `TRUNCATE` considered DDL rather than DML? *Answer:* It deallocates pages/extents at the storage/schema level without scanning or logging individual row deletions.
- **Common Trap:** Forgetting `MERGE` (upsert) in DML or confusing `SAVEPOINT` as DML instead of TCL.
</details>

<details>
<summary>2. [Basic] What is the difference between `COMMIT`, `ROLLBACK`, and `SAVEPOINT`?</summary>

- **Concise Answer (2–5 sentences):** `COMMIT` makes all changes in the current transaction permanent and releases its locks. `ROLLBACK` undoes all uncommitted changes back to the start of the transaction. `SAVEPOINT name` creates an intermediate marker inside a transaction so `ROLLBACK TO SAVEPOINT name` can undo only the work done after that marker without aborting the entire transaction.
- **Go Deeper:** Using `SAVEPOINT` is common in complex ETL or ORM nested-transaction patterns (e.g., Django's `atomic()` blocks), where a partial failure should be recovered cleanly without discarding earlier valid steps.
- **Likely Follow-Up:** Does `ROLLBACK TO SAVEPOINT` end the transaction? *Answer:* No; the transaction remains open until `COMMIT` or full `ROLLBACK`.
- **Common Trap:** Assuming `SAVEPOINT` commits the work done up to that point—it does not; nothing is durable until `COMMIT`.
</details>

<details>
<summary>3. [Intermediate] How does DDL behave inside an active transaction in PostgreSQL vs MySQL?</summary>

- **Concise Answer (2–5 sentences):** In PostgreSQL, DDL is transactional: you can run `CREATE TABLE` or `ALTER TABLE` inside `BEGIN ... ROLLBACK` and undo the schema change completely. In MySQL (InnoDB), executing a DDL statement triggers an implicit `COMMIT` before the DDL runs, permanently committing any prior uncommitted DML in that session.
- **Go Deeper:** PostgreSQL stores catalog metadata in regular transactional heap tables using MVCC, allowing DDL rollback. MySQL's storage-engine/server split historically prevented atomic rollback of DDL with InnoDB row changes (though MySQL 8.0 added atomic DDL for individual DDL statements themselves, they still implicitly commit the preceding transaction).
- **Likely Follow-Up:** What risk does transactional DDL carry in production? *Answer:* Holding an `ACCESS EXCLUSIVE` lock for the duration of a long transaction blocks all reads and writes to that table.
- **Common Trap:** Claiming "DDL can never be rolled back in any SQL database."
</details>

<details>
<summary>4. [Intermediate] Why should production application database users have DML/DQL privileges but not DDL privileges?</summary>

- **Concise Answer (2–5 sentences):** Applying the Principle of Least Privilege limits the blast radius of application bugs or SQL injection vulnerabilities. If the application role only has `SELECT`, `INSERT`, `UPDATE`, and `DELETE`, an attacker or buggy ORM cannot `DROP TABLE`, `TRUNCATE`, or `ALTER` schema constraints.
- **Go Deeper:** Schema changes should be executed by a separate migration role in CI/CD pipelines with peer review and lock-timeout guards.
- **Likely Follow-Up:** Which SQL category manages these privileges? *Answer:* DCL (`GRANT` and `REVOKE`).
- **Common Trap:** Granting `ALL PRIVILEGES` or superuser roles to web application connection pools for convenience.
</details>

<details>
<summary>5. [Basic] What is `MERGE` in SQL, and which category does it belong to?</summary>

- **Concise Answer (2–5 sentences):** `MERGE` is a DML command (often called an "upsert") that compares a source table/query against a target table and conditionally performs `INSERT`, `UPDATE`, or `DELETE` in a single atomic statement.
- **Go Deeper:** Standard SQL defines `MERGE INTO target USING source ON condition WHEN MATCHED THEN ... WHEN NOT MATCHED THEN ...`. PostgreSQL 15+ supports standard `MERGE`, while MySQL uses `INSERT ... ON DUPLICATE KEY UPDATE` and PostgreSQL also offers `INSERT ... ON CONFLICT DO UPDATE`.
- **Likely Follow-Up:** What happens if multiple source rows match a single target row in `MERGE`? *Answer:* Standard SQL raises a cardinality violation error.
- **Common Trap:** Classifying `MERGE` as DDL or TCL.
</details>

<details>
<summary>6. [Intermediate] Does `SELECT` ever acquire locks?</summary>

- **Concise Answer (2–5 sentences):** Under MVCC (used by PostgreSQL and MySQL InnoDB), plain `SELECT` reads a consistent snapshot without blocking writers or acquiring row locks. However, locking reads like `SELECT ... FOR UPDATE` or `SELECT ... FOR SHARE` explicitly acquire row locks, and under `SERIALIZABLE` in MySQL InnoDB, plain `SELECT` acquires shared next-key locks.
- **Go Deeper:** Even in PostgreSQL MVCC, a plain `SELECT` acquires a lightweight `ACCESS SHARE` table lock so a concurrent `DROP TABLE` or `ALTER TABLE` cannot destroy the table mid-query.
- **Likely Follow-Up:** What is PostgreSQL's default isolation level? *Answer:* Read Committed (fresh MVCC snapshot per SQL statement).
- **Common Trap:** Saying "`SELECT` never takes any locks at all."
</details>

<details>
<summary>7. [Intermediate] What is `autocommit`, and how does it interact with TCL?</summary>

- **Concise Answer (2–5 sentences):** When `autocommit` is enabled (the default in most clients and PostgreSQL/MySQL), every standalone SQL statement is wrapped in its own implicit transaction and committed immediately upon success. Issuing an explicit `BEGIN` or `START TRANSACTION` suspends `autocommit` until you issue `COMMIT` or `ROLLBACK`.
- **Go Deeper:** In Python DB-API (`psycopg2` / `sqlite3`), drivers often disable autocommit by default and implicitly issue `BEGIN` on the first DML statement, which can surprise developers who forget to call `conn.commit()`.
- **Likely Follow-Up:** If `autocommit` is ON and a multi-row `UPDATE` fails halfway through, is the first half kept? *Answer:* No; a single SQL statement is still atomic, so the failed statement rolls back completely.
- **Common Trap:** Confusing statement-level atomicity with multi-statement transaction atomicity.
</details>

<details>
<summary>8. [Advanced] Why can an `ALTER TABLE` in production cause a cascading outage even if the `ALTER` itself is fast?</summary>

- **Concise Answer (2–5 sentences):** `ALTER TABLE` typically requires an `ACCESS EXCLUSIVE` (PostgreSQL) or metadata lock (MySQL). If a long-running `SELECT` is currently holding a shared/metadata lock, the `ALTER TABLE` waits in the lock queue—and every subsequent `SELECT`, `INSERT`, or `UPDATE` queues *behind* the waiting `ALTER TABLE`, stalling the entire application.
- **Go Deeper:** Production migrations mitigate this by setting `lock_timeout` (e.g., `SET lock_timeout = '2s';` in PostgreSQL) and retrying, or using online schema-change tools (`gh-ost`, `pt-online-schema-change`).
- **Likely Follow-Up:** How do you prevent a migration from hanging behind a slow analytics query? *Answer:* Set a short `lock_timeout` and `statement_timeout`, and run heavy analytics on a read replica.
- **Common Trap:** Assuming an instant metadata-only `ALTER` (like adding a nullable column without a default rewrite) cannot block traffic.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Classify each command into DDL, DML, DQL, DCL, or TCL:
1. `REVOKE INSERT ON orders FROM intern_role;`
2. `TRUNCATE TABLE audit_logs;`
3. `SAVEPOINT sp1;`
4. `MERGE INTO inventory t USING incoming s ON t.sku = s.sku WHEN MATCHED THEN UPDATE SET qty = t.qty + s.qty;`
5. `SELECT COUNT(*) FROM orders;`

**Solution:**
1. **DCL** (`REVOKE`)
2. **DDL** (`TRUNCATE`)
3. **TCL** (`SAVEPOINT`)
4. **DML** (`MERGE`)
5. **DQL** (`SELECT`)

**Problem 2:** Predict the final row count in `items` on **MySQL (InnoDB)** vs **PostgreSQL** after running:
```sql
BEGIN;
INSERT INTO items VALUES (1);
CREATE TABLE temp_notes (note TEXT);
ROLLBACK;
SELECT COUNT(*) FROM items;
```
**Solution:**
- **MySQL (InnoDB):** `1`. `CREATE TABLE` is DDL and triggers an implicit `COMMIT` before executing, so `(1)` is already committed before `ROLLBACK` runs.
- **PostgreSQL:** `0`. DDL is transactional in PostgreSQL, so `ROLLBACK` undoes both `CREATE TABLE` and `INSERT INTO items`.

## 14. Further Reading
- [PostgreSQL Documentation: SQL Commands](https://www.postgresql.org/docs/current/sql-commands.html)
- [MySQL 8.4 Reference Manual: SQL Statements](https://dev.mysql.com/doc/refman/8.4/en/sql-statements.html)
- [MySQL 8.4 Reference Manual: Statements That Cause an Implicit Commit](https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Joins Explained](./01-joins-explained.md)
