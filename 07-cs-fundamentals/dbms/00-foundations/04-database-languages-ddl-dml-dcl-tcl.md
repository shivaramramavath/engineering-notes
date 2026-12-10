# Database Languages: DDL, DML, DCL, and TCL

> **Summary:** SQL and DBMS interfaces are divided into four functional sub-languages: DDL (schema definition), DML (data reading/manipulation), DCL (permissions), and TCL (transaction boundaries).

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [Data Models Overview](./03-data-models-overview.md) |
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
Database languages—most famously **SQL**—are grouped into four (sometimes five, if **DQL** for `SELECT` is separated from DML) command categories by what layer of the DBMS they control:
1. **DDL (Data Definition Language):** Defines and modifies database structure (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`).
2. **DML (Data Manipulation Language):** Reads and modifies rows inside tables (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`). *(Note: `SELECT` is sometimes called **DQL — Data Query Language**.)*
3. **DCL (Data Control Language):** Controls user/role access and privileges (`GRANT`, `REVOKE`).
4. **TCL (Transaction Control Language):** Manages transaction boundaries and atomicity (`BEGIN` / `START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`).

## 2. Why It Exists
Separating schema definition, row manipulation, security administration, and transaction control lets a DBMS enforce **principle of least privilege** (e.g., an app service gets DML `SELECT/INSERT/UPDATE` without DDL `DROP TABLE` rights) and lets the engine treat metadata changes differently from row-level writes (such as taking schema locks or updating the system catalog).

## 3. Intuition & Analogy
Think of a **bank vault**:
- **DDL** is the architect building or demolishing the vault rooms and deposit boxes (`CREATE TABLE`, `ALTER TABLE`).
- **DML** is the teller depositing, withdrawing, or checking cash inside the boxes (`INSERT`, `UPDATE`, `SELECT`).
- **DCL** is the security chief issuing or revoking keycards (`GRANT`, `REVOKE`).
- **TCL** is the armoured-car seal protocol: either the entire batch of transfers is locked in (`COMMIT`) or the whole batch is cancelled (`ROLLBACK`).

## 4. How It Works
```mermaid
flowchart LR
    SQL["Incoming SQL Statement"] --> Classifier{"Sub-language Router"}
    Classifier -->|"CREATE / ALTER / DROP / TRUNCATE"| DDL["DDL Compiler -> Updates System Catalog"]
    Classifier -->|"SELECT / INSERT / UPDATE / DELETE"| DML["DML Optimiser & Executor -> Reads/Writes Rows"]
    Classifier -->|"GRANT / REVOKE"| DCL["Authorisation Manager -> Updates Privileges"]
    Classifier -->|"BEGIN / COMMIT / ROLLBACK"| TCL["Transaction Manager -> Controls ACID Boundaries"]
```

Notice a crucial engine-level difference across DBMSs:
- **MySQL / Oracle:** DDL statements (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`) issue an **implicit commit** before and after execution—you cannot roll back a `DROP TABLE`.
- **PostgreSQL:** Almost all DDL (except `CREATE/DROP DATABASE`, `VACUUM`, `CREATE INDEX CONCURRENTLY`) is **transactional**—you can wrap `ALTER TABLE` or `TRUNCATE` inside `BEGIN ... ROLLBACK` and undo it cleanly!

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **DDL (Data Definition Language)** | Commands that define, alter, or remove schema objects (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`). |
| **DML (Data Manipulation Language)** | Commands that query or modify table rows (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`). |
| **DQL (Data Query Language)** | Sub-classification used by some authors specifically for `SELECT`. |
| **DCL (Data Control Language)** | Commands managing access rights and roles (`GRANT`, `REVOKE`). |
| **TCL (Transaction Control Language)** | Commands managing transaction atomicity (`COMMIT`, `ROLLBACK`, `SAVEPOINT`). |
| **Implicit Commit** | Automatic commit triggered by the DBMS around certain commands (e.g., DDL in MySQL/Oracle). |
| **Savepoint** | A named marker inside a transaction allowing partial rollback (`ROLLBACK TO SAVEPOINT sp1`). |

## 6. Worked Example / Numerical
Trace a realistic deployment + order flow in PostgreSQL:
```sql
-- 1. DDL: Define schema
CREATE TABLE accounts (
    id INT PRIMARY KEY,
    balance NUMERIC(12, 2) NOT NULL CHECK (balance >= 0)
);

-- 2. DCL: Grant least-privilege DML only (no DROP/ALTER!)
GRANT SELECT, INSERT, UPDATE ON accounts TO app_user;

-- 3. TCL + DML: Atomic transfer
BEGIN;
UPDATE accounts SET balance = balance - 100.00 WHERE id = 1;
SAVEPOINT after_debit;
UPDATE accounts SET balance = balance + 100.00 WHERE id = 2;
-- Suppose id = 2 fails or validation fails:
-- ROLLBACK TO SAVEPOINT after_debit;
COMMIT;
```
- **Catalog state:** `CREATE TABLE` writes 1 entry to `pg_class` and 2 entries to `pg_attribute`.
- **Privilege state:** `app_user` can execute `UPDATE` (DML), but attempting `DROP TABLE accounts` (DDL) fails immediately with `permission denied`.

## 7. Advantages, Disadvantages & Trade-Offs
- **Clean Role Separation:** DBAs hold DDL/DCL privileges; application services hold DML/TCL only.
- **Procedural vs Non-Procedural DML:** SQL is **non-procedural (declarative)** DML—you state *what* rows you want, unlike **procedural DML** (e.g., cursor loops in PL/SQL) where you specify row-by-row navigation.
- **Trade-Off (`TRUNCATE` vs `DELETE`):** `TRUNCATE` (DDL) deallocates whole pages in O(1) metadata time without firing row-level `DELETE` triggers, whereas `DELETE` (DML) logs every deleted row, supports `WHERE`, and fires triggers—much slower for wiping millions of rows.

## 8. Comparison Table
| Category | Full Name | Scope | Common Commands | Rollback Behaviour |
| :--- | :--- | :--- | :--- | :--- |
| **DDL** | Data Definition Language | Schema & objects | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` | Implicit commit in MySQL/Oracle; transactional in PostgreSQL |
| **DML** | Data Manipulation Language | Table rows | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE` | Fully rollback-able inside a transaction |
| **DCL** | Data Control Language | Permissions | `GRANT`, `REVOKE` | Implicit commit in MySQL/Oracle; transactional in PostgreSQL |
| **TCL** | Transaction Control Language | Transaction lifecycle | `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Controls rollback/commit itself |

## 9. Real-World Usage
- **CI/CD Schema Migrations:** Tools like Flyway, Liquibase, and Alembic run **DDL** migrations during deploy pipelines using a privileged migration role, while the running web app connects with a restricted **DML-only** role.
- **Cross-Link:** Practice writing DDL, DML, DCL, and TCL statements interactively in [SQL Track](../../../01-languages/sql/README.md).

## 10. Common Misconceptions
- **"`TRUNCATE` is DML because it deletes rows."** — `TRUNCATE` is classified as **DDL** in SQL standards because it deallocates table storage pages rather than scanning and logging individual row deletions (though PostgreSQL makes `TRUNCATE` MVCC-safe and rollback-able).
- **"DDL can never be rolled back."** — True in MySQL and Oracle (implicit commit), **false in PostgreSQL**, where DDL like `CREATE TABLE` and `ALTER TABLE` can be rolled back inside a transaction!
- **"`SELECT` is never part of DML."** — Historically SQL divides into DDL, DML, DCL, TCL with `SELECT` as read-only DML; some textbooks split `SELECT` into **DQL**, so mention both in interviews.

## 11. Quick Revision
- **DDL:** `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` (schema structure).
- **DML (incl. DQL):** `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE` (table data).
- **DCL:** `GRANT`, `REVOKE` (privileges).
- **TCL:** `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` (transaction boundaries).
- **PostgreSQL** supports transactional DDL; **MySQL/Oracle** auto-commit on DDL.
- `TRUNCATE` (DDL) is fast page deallocation without `WHERE`; `DELETE` (DML) is row-by-row with `WHERE` and triggers.
- **1-Minute Spoken Interview Answer:** "Database languages are grouped into four categories: DDL (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`) defines and changes schema objects; DML (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`) queries and modifies rows—with `SELECT` sometimes called DQL; DCL (`GRANT`, `REVOKE`) manages user privileges; and TCL (`BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`) controls transaction boundaries. A key nuance is that `TRUNCATE` is DDL because it deallocates storage pages rather than deleting row by row, and while MySQL and Oracle implicitly commit around DDL, PostgreSQL supports transactional DDL that can be rolled back."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] What are DDL, DML, DCL, and TCL? Give two commands for each.</summary>

- **Concise Answer (2–5 sentences):** DDL (Data Definition Language) defines schema objects (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`). DML (Data Manipulation Language) reads and modifies rows (`SELECT`, `INSERT`, `UPDATE`, `DELETE`). DCL (Data Control Language) manages access (`GRANT`, `REVOKE`), and TCL (Transaction Control Language) controls transaction boundaries (`COMMIT`, `ROLLBACK`).
- **Go Deeper:** Some curricula separate `SELECT` into DQL (Data Query Language), leaving `INSERT/UPDATE/DELETE` as write DML.
- **Likely Follow-Up:** *Which category does `SAVEPOINT` belong to?* TCL.
- **Common Trap:** Putting `TRUNCATE` in DML instead of DDL.
</details>

<details>
<summary>2. [Basic] Why is `TRUNCATE` classified as DDL instead of DML?</summary>

- **Concise Answer (2–5 sentences):** `TRUNCATE` removes all rows by deallocating the table's data pages (or resetting the storage high-water mark) rather than scanning and deleting rows one by one. Because it alters physical storage allocation and does not accept a `WHERE` clause or fire row-level `DELETE` triggers, it is classified as DDL.
- **Go Deeper:** `TRUNCATE` also often resets auto-increment/identity sequences when `RESTART IDENTITY` is specified, and acquires an `ACCESS EXCLUSIVE` table lock.
- **Likely Follow-Up:** *Can you roll back `TRUNCATE`?* In MySQL/Oracle, no (implicit commit); in PostgreSQL, yes, if executed inside an explicit `BEGIN ... ROLLBACK` block.
- **Common Trap:** Thinking `TRUNCATE` and `DELETE FROM table` (without `WHERE`) have identical locking and logging cost.
</details>

<details>
<summary>3. [Basic] What is the difference between Procedural DML and Non-Procedural (Declarative) DML?</summary>

- **Concise Answer (2–5 sentences):** Non-procedural (declarative) DML—like standard SQL `SELECT`—specifies *what* data is needed without stating *how* to fetch it. Procedural DML—like PL/SQL loops or cursor-based code—specifies *step-by-step* how to iterate over records and compute results.
- **Go Deeper:** Declarative DML is easier to write and lets the DBMS query optimiser pick indexes and join orders dynamically as data grows.
- **Likely Follow-Up:** *When do engineers still use procedural extensions like PL/pgSQL?* For complex multi-step business workflows, trigger functions, or batch migrations that cannot be expressed cleanly in one SQL statement.
- **Common Trap:** Calling SQL a procedural language.
</details>

<details>
<summary>4. [Intermediate] Explain the difference between `ROLLBACK` and `ROLLBACK TO SAVEPOINT`.</summary>

- **Concise Answer (2–5 sentences):** `ROLLBACK` aborts the entire active transaction, undoing every change since `BEGIN` and releasing all transaction locks. `ROLLBACK TO SAVEPOINT name` undoes only the work done *after* that savepoint, keeping earlier changes and the active transaction open.
- **Go Deeper:** Savepoints are useful for "try-and-recover" logic inside a batch transaction—for instance, inserting 1,000 rows where one bad row triggers a constraint error and you roll back just that row's sub-step.
- **Likely Follow-Up:** *Do savepoints commit changes?* No—nothing is durable until the outer `COMMIT` succeeds.
- **Common Trap:** Thinking `COMMIT` inside a savepoint commits only up to the savepoint—SQL transactions are flat (unless using autonomous transactions), so `COMMIT` commits the entire transaction.
</details>

<details>
<summary>5. [Intermediate] Why should an application's database user have DML privileges without DDL privileges?</summary>

- **Concise Answer (2–5 sentences):** Following the principle of least privilege, a web service only needs to read and write rows (DML), not drop tables or alter schemas (DDL). If the app suffers a SQL injection bug or a buggy ORM command, lacking DDL privileges prevents accidental or malicious schema destruction.
- **Go Deeper:** Schema migrations are run by a separate CI/CD migration user with DDL rights, while runtime pods use the restricted DML role.
- **Likely Follow-Up:** *Should the app user also lack `TRUNCATE`?* Yes—`TRUNCATE` is DDL and bypasses row-level `DELETE` triggers, so it should generally be withheld from runtime app roles.
- **Common Trap:** Connecting production web apps as the `postgres` or `root` superuser.
</details>

<details>
<summary>6. [Intermediate] Compare `DROP TABLE`, `TRUNCATE TABLE`, and `DELETE FROM table`.</summary>

- **Concise Answer (2–5 sentences):** `DELETE` (DML) removes rows matching an optional `WHERE` clause, logs each row, fires triggers, and keeps the table structure. `TRUNCATE` (DDL) rapidly wipes *all* rows by deallocating pages without firing row triggers, keeping the empty table. `DROP` (DDL) deletes both all rows and the table's schema, indexes, and constraints from the catalog.
- **Go Deeper:** `DELETE` leaves freed space inside existing pages for future inserts (or `VACUUM`), whereas `TRUNCATE` immediately returns storage pages to the OS.
- **Likely Follow-Up:** *Which one requires re-running `CREATE TABLE` afterwards?* `DROP TABLE`.
- **Common Trap:** Saying `TRUNCATE` deletes the table definition—it leaves an empty table with all columns and indexes intact.
</details>

<details>
<summary>7. [Advanced] Why does MySQL/Oracle implicitly commit on DDL while PostgreSQL makes DDL transactional?</summary>

- **Concise Answer (2–5 sentences):** In MySQL (historically due to mixing non-transactional storage engines with the server layer) and Oracle (undo/redo separation for data dictionary locks), DDL modifies physical files and catalog metadata outside standard row-level undo, triggering an implicit commit. PostgreSQL stores its system catalog (`pg_class`, etc.) in normal MVCC tables protected by WAL, allowing DDL changes to be rolled back atomically.
- **Go Deeper:** Transactional DDL is a huge win for deployment safety: a multi-step migration script that fails on step 4 of 5 rolls back cleanly in PostgreSQL, whereas in MySQL it leaves steps 1–3 half-applied.
- **Likely Follow-Up:** *Are there any PostgreSQL DDL commands that still cannot run inside a transaction block?* Yes—`CREATE DATABASE`, `DROP DATABASE`, `CREATE INDEX CONCURRENTLY`, and `VACUUM`.
- **Common Trap:** Assuming all SQL databases behave identically for `BEGIN; DROP TABLE t; ROLLBACK;`.
</details>

<details>
<summary>8. [Advanced] What is `MERGE` (UPSERT) and which SQL sub-language does it belong to?</summary>

- **Concise Answer (2–5 sentences):** `MERGE` (or PostgreSQL `INSERT ... ON CONFLICT`, MySQL `ON DUPLICATE KEY UPDATE`) is a **DML** command that atomically inserts new rows or updates/deletes existing rows in a target table based on a join condition with source data.
- **Go Deeper:** Doing `SELECT` followed by `INSERT` or `UPDATE` in application code creates a race condition (TOCTOU) under concurrency; atomic `MERGE` / `ON CONFLICT` prevents duplicate-key errors cleanly.
- **Likely Follow-Up:** *Does `MERGE` require a unique constraint or matching key?* Yes—a deterministic match condition or unique index is needed to detect conflicts reliably.
- **Common Trap:** Treating `MERGE` as DDL because it alters table contents in bulk—it only manipulates rows, so it is pure DML.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** Classify each SQL statement as **DDL**, **DML**, **DCL**, or **TCL**:
1. `ALTER TABLE orders ADD COLUMN discount NUMERIC(5,2);`
2. `REVOKE DELETE ON orders FROM intern_role;`
3. `SAVEPOINT before_bulk_update;`
4. `DELETE FROM sessions WHERE expires_at < NOW();`
5. `TRUNCATE TABLE staging_events;`

**Solution:**
1. **DDL** (`ALTER TABLE`)
2. **DCL** (`REVOKE`)
3. **TCL** (`SAVEPOINT`)
4. **DML** (`DELETE`)
5. **DDL** (`TRUNCATE`)

## 14. Further Reading
- [PostgreSQL Documentation — SQL Commands Reference](https://www.postgresql.org/docs/current/sql-commands.html)
- [MySQL 8.4 Reference Manual — Statements That Cause an Implicit Commit](https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html)

---
**Navigation:** [Previous: Data Models Overview](./03-data-models-overview.md) | [Module Index](./README.md) | [Next: Database Users & Roles](./05-database-users-and-roles.md)
