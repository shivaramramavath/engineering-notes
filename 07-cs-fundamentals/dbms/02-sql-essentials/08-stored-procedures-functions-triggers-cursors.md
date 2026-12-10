# Stored Procedures, Functions, Triggers, and Cursors

> **Summary:** Procedural SQL objects—stored procedures, user-defined functions, triggers, and cursors—embed imperative control flow and event-driven hooks directly inside the database engine, trading application-tier portability for reduced network round-trips and centralized enforcement.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [00: SQL Command Categories](./00-sql-command-categories.md), [06: `DELETE` vs `TRUNCATE` vs `DROP`](./06-delete-vs-truncate-vs-drop.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–30 min |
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
Standard SQL is declarative and set-based, but databases also provide four **procedural SQL objects** stored inside the database catalog:
- **Stored Procedure:** A precompiled block of SQL + imperative logic (`IF`, loops, transactions) invoked with `CALL` that performs actions and may return zero, one, or multiple result sets / `OUT` parameters.
- **User-Defined Function (UDF):** A reusable routine that accepts parameters, computes a value (scalar or table), and **must return a value**; callable directly inside `SELECT`, `WHERE`, and `JOIN` expressions.
- **Trigger:** An event-driven callback automatically fired by the DBMS `BEFORE`, `AFTER`, or `INSTEAD OF` a DML/DDL event (`INSERT`, `UPDATE`, `DELETE`).
- **Cursor:** A server-side stateful pointer that iterates over a query's result set **one row at a time** (RBAR — Row-By-Agonizing-Row).

## 2. Why It Exists
Moving multi-step data logic close to the data eliminates network round-trips between app servers and the DB, guarantees audit/invariant hooks fire even on ad-hoc SQL edits (triggers), and lets complex computations be reused across multiple services (functions/procedures).

## 3. Intuition & Analogy
Think of a **warehouse**:
- **Stored Procedure:** A **Standard Operating Procedure (SOP)** checklist ("Pick item, deduct inventory, log shipment, commit") triggered by a single `CALL` command.
- **Function:** A **calculator** on the desk—give it inputs (`price`, `tax_rate`), and it hands back a single result (`total`) without rearranging the warehouse.
- **Trigger:** A **motion-sensor alarm/camera**—whenever someone opens the vault (`UPDATE accounts`), it automatically snaps an audit photo (`INSERT INTO audit_log`).
- **Cursor:** A **worker walking down an aisle with a clipboard**, reading and processing **one box at a time** instead of using a forklift (set-based SQL).

## 4. How It Works

```mermaid
flowchart LR
    APP["Application / Client"] -- "CALL transfer_funds(1, 2, 100)" --> PROC["Stored Procedure"]
    PROC -- "UPDATE accounts ..." --> TBL["Table (accounts)"]
    TBL -- "AFTER UPDATE (FOR EACH ROW)" --> TRG["Audit Trigger"]
    TRG -- "INSERT INTO audit_log" --> AUD["Table (audit_log)"]
    Q["SELECT calc_tax(price) FROM orders"] --> UDF["User-Defined Function"]
```

### Trigger Timing & Granularity
- **Timing:**
  - `BEFORE`: Runs before the row is written; can modify `NEW` values (e.g., normalize email to lowercase) or abort the operation.
  - `AFTER`: Runs after the row and constraints are applied; ideal for writing audit logs or updating summary tables.
  - `INSTEAD OF`: Used on non-updatable **Views** to translate view DML into base-table writes.
- **Granularity:**
  - `FOR EACH ROW`: Fires once per affected row (accesses `OLD` and `NEW` row images).
  - `FOR EACH STATEMENT`: Fires once per SQL statement, even if 0 rows matched.

### Cursor Lifecycle
1. `DECLARE cur CURSOR FOR SELECT ...;`
2. `OPEN cur;` (executes or prepares query)
3. `FETCH NEXT FROM cur INTO var;` (loop until `NOT FOUND`)
4. `CLOSE cur;` (releases memory/locks)

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Stored Procedure** | Named procedural routine invoked via `CALL`; can manage transactions (in some engines) and mutate state. |
| **Function (UDF)** | Routine returning a scalar or table value; usable inside `SELECT`/`WHERE`; generally forbidden from side effects. |
| **Trigger** | Event-driven routine automatically executed on `INSERT`/`UPDATE`/`DELETE` (or DDL). |
| **Cursor** | Stateful iterator for row-by-row processing of a query result set. |
| **`OLD` / `NEW`** | Pseudo-records inside row-level triggers representing the row before (`OLD`) and after (`NEW`) modification. |
| **RBAR** | "Row-By-Agonizing-Row"—anti-pattern of using cursors/loops where a single set-based SQL query would be 10–100x faster. |

## 6. Worked Example / Numerical
**Audit Trigger (PostgreSQL PL/pgSQL):**
```sql
CREATE OR REPLACE FUNCTION log_salary_change()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.salary IS DISTINCT FROM OLD.salary THEN
        INSERT INTO salary_audit(emp_id, old_sal, new_sal, changed_at)
        VALUES (OLD.emp_id, OLD.salary, NEW.salary, NOW());
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_salary_audit
AFTER UPDATE ON employees
FOR EACH ROW
EXECUTE FUNCTION log_salary_change();
```
Notice the use of `IS DISTINCT FROM` so changes from `NULL` to `50000` are still logged!

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Fewer network round-trips; enforces audit/security invariants regardless of client; fine-grained permission encapsulation (`SECURITY DEFINER`).
- **Disadvantages:** Hard to version-control, unit-test, and debug compared to application code; vendor lock-in (PL/pgSQL vs T-SQL vs MySQL syntax); triggers create "invisible" side effects and hidden latency; DB CPU is expensive to scale horizontally.
- **Trade-Off:** Modern backend architectures keep **business logic in the application tier** and use DB procedures/triggers sparingly—mainly for **data-level auditing, `updated_at` timestamps, materialized-view refreshes, or high-throughput batch mutations**.

## 8. Comparison Table
| Feature | Stored Procedure | Function (UDF) | Trigger | Cursor |
| :--- | :--- | :--- | :--- | :--- |
| **How Invoked** | Explicit (`CALL proc()`) | Inside SQL (`SELECT fn()`) | Implicit (on DML/DDL event) | Explicit (`OPEN`/`FETCH`/`CLOSE`) |
| **Return Value** | Optional (`OUT` params / result sets) | **Mandatory** (scalar or table) | None (returns `NEW`/`NULL` in PG) | Fetches rows into variables |
| **Side Effects (DML)** | Allowed | Disallowed/restricted in most engines | Allowed (careful of recursion) | Allowed inside loop |
| **Transaction Control (`COMMIT`/`ROLLBACK`)** | Allowed in PG 11+ & MySQL procs | **Forbidden** | **Forbidden** | Runs within caller's txn |
| **Used in `SELECT`/`WHERE`** | **No** | **Yes** | **No** | **No** |

## 9. Real-World Usage
- **PostgreSQL `BEFORE UPDATE` `updated_at` Trigger:** Very common lightweight trigger to automatically stamp `NEW.updated_at = NOW()`.
- **ORM / Application-Tier Migration:** Large microservices teams avoid heavy stored procedures because scaling stateless app pods is far cheaper than scaling a primary database's CPU.
- **Trigger Pitfall with `TRUNCATE`:** Remember that `TRUNCATE` does **not** fire `ON DELETE` row-level triggers! (PostgreSQL supports `ON TRUNCATE` statement-level triggers separately; MySQL does not).

## 10. Common Misconceptions
1. **"Stored procedures and functions are basically the same."** — False. Functions *must* return a value, can be embedded in `SELECT`/`WHERE`, and cannot commit/rollback transactions; procedures are invoked via `CALL` and cannot be used inside `SELECT`.
2. **"Triggers are always fast and invisible."** — False. A row-level trigger on a bulk `UPDATE` of 1M rows executes 1M times, turning a 200ms query into a 30-second bottleneck.
3. **"Cursors are the best way to process large tables in SQL."** — False. Set-based SQL (`UPDATE ... SET ... WHERE ...` or window functions) is almost always orders of magnitude faster than a cursor loop.

## 11. Quick Revision
- **Procedure:** `CALL`, optional returns, can do DML & `COMMIT`/`ROLLBACK` (PG 11+), not usable in `SELECT`.
- **Function:** Must return scalar/table, usable in `SELECT`/`WHERE`, no transaction control, avoid side effects.
- **Trigger:** Automatic on `INSERT`/`UPDATE`/`DELETE`; `BEFORE` (modify `NEW`) vs `AFTER` (audit); `FOR EACH ROW` vs `FOR EACH STATEMENT`.
- **Cursor:** `DECLARE` -> `OPEN` -> `FETCH` -> `CLOSE`; row-by-row processing (avoid when set-based SQL works).
- **1-Minute Spoken Interview Answer:** "Stored procedures, functions, triggers, and cursors are procedural objects stored inside the database. A stored procedure is invoked with `CALL`, can perform writes and even manage transactions, and optionally returns result sets, whereas a function must return a value, can be used directly inside `SELECT` or `WHERE`, and shouldn't manage transactions. A trigger fires automatically before or after a DML event—great for audit logs or `updated_at` timestamps, though overusing them hides side effects and slows bulk writes. Finally, a cursor iterates over a result set one row at a time; it's useful for streaming large results or unavoidable row-by-row admin tasks, but set-based SQL is almost always far faster."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a Stored Procedure and a Function?</summary>

- **Concise Answer (2–5 sentences):** A function must return a value (scalar or table) and can be called directly inside SQL statements like `SELECT` or `WHERE`, whereas a stored procedure is invoked explicitly via `CALL` and does not have to return a value. Additionally, procedures can manage transactions (`COMMIT`/`ROLLBACK` in PostgreSQL 11+ and MySQL), while functions cannot.
- **Go Deeper:** Functions are also generally restricted from performing side-effecting DML in `SELECT` queries (MySQL forbids modifying tables inside a function; PostgreSQL allows it in PL/pgSQL functions only if marked `VOLATILE`, though it's discouraged).
- **Likely Follow-Up:** Can a function call a stored procedure? *Answer:* Generally no (especially if the procedure manages transactions).
- **Common Trap:** Saying "procedures can't return anything"—they can return `OUT` parameters or result sets, they just don't have a `RETURN` value usable in expressions.
</details>

<details>
<summary>2. [Basic] When would you use a `BEFORE` trigger vs an `AFTER` trigger?</summary>

- **Concise Answer (2–5 sentences):** Use a `BEFORE` trigger when you need to validate or mutate the incoming row (`NEW`) before it is written to disk—such as setting `NEW.updated_at = NOW()` or normalizing text. Use an `AFTER` trigger when you need to react after the row is safely persisted and constraints have passed—such as writing to an audit log or updating another table.
- **Go Deeper:** Modifying `NEW` in an `AFTER` trigger is impossible (or ignored) because the row has already been written.
- **Likely Follow-Up:** What does returning `NULL` from a PostgreSQL `BEFORE` row trigger do? *Answer:* It silently skips the DML operation for that row without throwing an error.
- **Common Trap:** Writing an audit log in a `BEFORE` trigger—if a `CHECK` or `UNIQUE` constraint fails right after, the audit entry rolls back too, or worse, creates confusion.
</details>

<details>
<summary>3. [Basic] What is a Cursor, and why is it usually considered a last resort?</summary>

- **Concise Answer (2–5 sentences):** A cursor is a database pointer that lets you fetch and process a query's result set one row at a time. It is a last resort for data manipulation because row-by-row processing (RBAR) incurs heavy loop/context-switch overhead and prevents the query optimizer from using efficient set-based algorithms like hash joins or bulk updates.
- **Go Deeper:** Cursors *are* legitimately useful on the client/driver side (server-side cursors) to stream millions of rows in batches of 1,000 without blowing up application RAM.
- **Likely Follow-Up:** How do you replace a cursor that computes a running total? *Answer:* Use a window function: `SUM(amount) OVER (ORDER BY id)`.
- **Common Trap:** Using a cursor in an interview SQL problem when a `JOIN`, `CTE`, or window function solves it in one query.
</details>

<details>
<summary>4. [Intermediate] What are the risks of using Triggers heavily in production?</summary>

- **Concise Answer (2–5 sentences):** Heavy trigger use creates hidden side effects that developers can't see in application code, slows down bulk `INSERT`/`UPDATE`/`DELETE` operations, complicates debugging, and risks infinite trigger recursion (e.g., Table A trigger updates Table B, whose trigger updates Table A).
- **Go Deeper:** Triggers also run inside the same transaction as the triggering statement, holding locks longer and increasing deadlock risk.
- **Likely Follow-Up:** Does `TRUNCATE` fire `AFTER DELETE` triggers? *Answer:* No—`TRUNCATE` deallocates pages without scanning rows, so row-level `DELETE` triggers do not fire.
- **Common Trap:** Assuming triggers run asynchronously in the background—they run synchronously within the caller's transaction!
</details>

<details>
<summary>5. [Intermediate] What is the difference between `FOR EACH ROW` and `FOR EACH STATEMENT` triggers?</summary>

- **Concise Answer (2–5 sentences):** A `FOR EACH ROW` trigger executes once for every individual row modified by the DML statement and has access to `OLD` and `NEW` row values. A `FOR EACH STATEMENT` trigger executes only once per SQL statement regardless of how many rows were affected (even 0 rows) and does not have `OLD`/`NEW` single-row variables.
- **Go Deeper:** PostgreSQL 10+ supports `REFERENCING OLD TABLE AS ... NEW TABLE AS ...` transition tables on statement-level triggers, letting you audit 10,000 updated rows in a single set-based `INSERT`!
- **Likely Follow-Up:** Does MySQL support `FOR EACH STATEMENT` triggers? *Answer:* No, MySQL only supports `FOR EACH ROW` triggers.
- **Common Trap:** Assuming a statement-level trigger doesn't fire if `UPDATE ... WHERE false` matches 0 rows—it *does* fire once!
</details>

<details>
<summary>6. [Intermediate] Why is putting business logic in Stored Procedures controversial in modern microservices?</summary>

- **Concise Answer (2–5 sentences):** While stored procedures reduce network round-trips and centralize data logic, they are harder to version-control, unit-test, CI/CD deploy, and profile than application code, and they shift CPU load onto the database—the hardest tier to scale horizontally.
- **Go Deeper:** In contrast, stateless application servers can autoscale horizontally behind a load balancer, while a primary RDBMS is vertically scaled.
- **Likely Follow-Up:** When *are* stored procedures still the right choice? *Answer:* High-volume ETL/data-warehouse batch jobs, legacy monoliths with many disparate clients, or security-isolated `SECURITY DEFINER` APIs.
- **Common Trap:** Giving a dogmatic "always use" or "never use" answer instead of discussing the scaling/maintainability trade-offs.
</details>

<details>
<summary>7. [Advanced] How can a User-Defined Function (UDF) cause a severe performance regression in a `WHERE` clause?</summary>

- **Concise Answer (2–5 sentences):** Calling a UDF on a column in `WHERE my_func(col) = 'X'` makes the predicate **non-SARGable** (cannot use a B+ tree index on `col`), forcing a full table scan. Worse, if the function is marked `VOLATILE` (the default in PostgreSQL) or queries another table, it executes once per row and blocks query parallelization.
- **Go Deeper:** In PostgreSQL, marking pure functions `IMMUTABLE` lets the optimizer evaluate constant arguments once and even build functional indexes (`CREATE INDEX ON t(my_func(col))`).
- **Likely Follow-Up:** What is SQL Server / PostgreSQL "inlineable" scalar functions? *Answer:* Simple SQL-language functions (or SQL Server 2019+ scalar UDF inlining) can be inlined into the query plan so the optimizer sees through them.
- **Common Trap:** Wrapping indexed columns in custom functions inside `WHERE` and wondering why the query slowed down 100x.
</details>

<details>
<summary>8. [Advanced] What is `SECURITY DEFINER` vs `SECURITY INVOKER` in PostgreSQL functions/procedures?</summary>

- **Concise Answer (2–5 sentences):** `SECURITY INVOKER` (the default) executes the routine with the privileges of the user who *calls* it. `SECURITY DEFINER` executes the routine with the privileges of the user who *created* it—allowing controlled privilege escalation (e.g., letting a read-only user call a procedure that inserts an audit row).
- **Go Deeper:** `SECURITY DEFINER` functions must explicitly set `SET search_path = pg_catalog, public` (or safe schemas) to prevent search-path hijacking attacks.
- **Likely Follow-Up:** What is the MySQL equivalent? *Answer:* `SQL SECURITY DEFINER` (default in MySQL) vs `SQL SECURITY INVOKER`.
- **Common Trap:** Using `SECURITY DEFINER` without pinning `search_path`.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** Write a PostgreSQL `BEFORE INSERT OR UPDATE` trigger function that automatically trims whitespace and lowercases `NEW.email`.
- **Solution:**
```sql
CREATE OR REPLACE FUNCTION normalize_email()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.email IS NOT NULL THEN
        NEW.email := LOWER(TRIM(NEW.email));
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_normalize_email
BEFORE INSERT OR UPDATE ON users
FOR EACH ROW EXECUTE FUNCTION normalize_email();
```

**Problem 2:** Convert a cursor-based loop that gives every employee in `'Eng'` a 10% raise into a set-based SQL statement.
- **Solution:**
```sql
UPDATE employees
SET salary = salary * 1.10
WHERE dept = 'Eng';
```

## 14. Further Reading
- [PostgreSQL Documentation: Triggers](https://www.postgresql.org/docs/current/triggers.html)
- [PostgreSQL Documentation: PL/pgSQL Control Structures & Cursors](https://www.postgresql.org/docs/current/plpgsql-cursors.html)

---
**Navigation:** [Previous: NULLs and Three-Valued Logic](./07-nulls-and-three-valued-logic.md) | [Module Index](./README.md) | [Next: Classic SQL Interview Problems](./09-classic-sql-interview-problems.md)
