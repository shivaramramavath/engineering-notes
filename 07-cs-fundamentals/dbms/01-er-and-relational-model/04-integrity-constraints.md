# Integrity Constraints (Domain, Entity, Referential, Check, Assertions)

> **Summary:** Integrity constraints are declarative rules enforced by the DBMS to ensure that data remains accurate, valid, and consistent across all inserts, updates, and deletes.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [Keys in Depth](./03-keys-in-depth.md) |
| **Interview Importance** | Editorial judgement: Core |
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
**Integrity constraints** are formal rules defined on a relational schema that restrict the valid states of a database. Whenever a transaction attempts to insert, update, or delete data, the DBMS automatically verifies these rules and rejects any operation that would leave the database in an invalid state.

## 2. Why It Exists
Application code is often written by multiple teams, updated frequently, or bypassed by ad-hoc scripts and ETL pipelines. Enforcing business and structural rules at the **database layer** guarantees that invariants—such as "an order cannot belong to a non-existent user" or "account balance cannot be negative"—hold universally regardless of which client touches the database.

## 3. Intuition & Analogy
Think of integrity constraints as **guardrails and tollbooths on a highway**:
- **Domain Constraint:** Only cars and trucks are allowed on the highway, not boats (`age INT CHECK (age >= 0)`).
- **Entity Integrity:** Every vehicle must have a unique, non-blank license plate (`PRIMARY KEY` cannot be `NULL` or duplicated).
- **Referential Integrity:** A trailer's registration must reference a valid truck in the registry (`FOREIGN KEY` with `ON DELETE CASCADE` / `RESTRICT`).
- **Assertions / Triggers:** Cross-lane traffic rules, like "the total weight of all trucks on the bridge cannot exceed 100 tons."

## 4. How It Works
The DBMS evaluates constraints at statement end (default `IMMEDIATE`) or transaction commit (`DEFERRED`, if supported and declared `DEFERRABLE`):

```mermaid
flowchart TD
    OP["DML Operation (INSERT / UPDATE / DELETE)"] --> DOM["1. Domain & NOT NULL & CHECK Constraints"]
    DOM -- "Fail" --> REJ["Reject & Rollback Statement"]
    DOM -- "Pass" --> ENT["2. Entity Integrity (PRIMARY KEY / UNIQUE)"]
    ENT -- "Fail" --> REJ
    ENT -- "Pass" --> REF["3. Referential Integrity (FOREIGN KEY)"]
    REF -- "Fail" --> ACT{"ON DELETE / ON UPDATE Action"}
    ACT -- "RESTRICT / NO ACTION" --> REJ
    ACT -- "CASCADE / SET NULL / SET DEFAULT" --> PROP["Propagate Change to Child Rows"]
    REF -- "Pass" --> OK["Commit / Proceed"]
    PROP --> OK
```

### The Four Core Constraint Categories
1. **Domain Constraints:** Restrict every attribute value to its declared data type, format, `NOT NULL`, `DEFAULT`, or `CHECK` predicate (e.g., `CHECK (price > 0)`).
2. **Entity Integrity:** Requires that no attribute of a `PRIMARY KEY` may be `NULL`, and all primary key values are unique.
3. **Referential Integrity:** Requires that a foreign key value in a child table either be `NULL` or match an existing candidate key value in the referenced parent table.
4. **Semantic / Enterprise Constraints (`CHECK`, `UNIQUE`, `ASSERTION`, Triggers):** Express arbitrary intra-table or cross-table business invariants.

### Foreign Key Referential Actions (`ON DELETE` / `ON UPDATE`)
| Action | Behavior When Parent Key Is Deleted or Updated |
| :--- | :--- |
| **`NO ACTION`** (default) | Rejects the operation if child rows reference the parent key (checked at end of statement, or end of transaction if `DEFERRABLE`). |
| **`RESTRICT`** | Rejects immediately; cannot be deferred even in PostgreSQL. |
| **`CASCADE`** | Automatically deletes matching child rows (`ON DELETE CASCADE`) or updates child FK values (`ON UPDATE CASCADE`). |
| **`SET NULL`** | Sets the child's foreign key column(s) to `NULL` (requires the FK column to be nullable). |
| **`SET DEFAULT`** | Sets the child's foreign key column(s) to their column `DEFAULT` value. |

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Domain Constraint** | Rule restricting an attribute's values to an atomic data type and allowed value set (`CHECK`, `NOT NULL`). |
| **Entity Integrity** | Guarantee that every tuple has a unique, non-null `PRIMARY KEY`. |
| **Referential Integrity** | Guarantee that foreign key values always point to valid parent tuples (or are `NULL`). |
| **Cascading Action** | Automatic propagation of a parent `DELETE` or `UPDATE` to referencing child rows (`CASCADE`, `SET NULL`, `SET DEFAULT`). |
| **Assertion (`CREATE ASSERTION`)** | SQL-92 standard cross-table constraint; rarely implemented in mainstream RDBMSs due to high evaluation cost. |
| **Deferred Constraint** | A constraint whose check is postponed until `COMMIT`, allowing temporary violations within a transaction (e.g., mutual FKs). |

## 6. Worked Example / Numerical
Consider two tables:
```sql
CREATE TABLE departments (
    dept_id   INT PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE employees (
    emp_id    INT PRIMARY KEY,
    salary    NUMERIC(10,2) NOT NULL CHECK (salary >= 30000),
    dept_id   INT REFERENCES departments(dept_id) ON DELETE SET NULL
);
```
Trace these operations against initial state `departments = {(10, 'Eng')}`, `employees = {(1, 80000, 10)}`:
1. `INSERT INTO employees VALUES (2, 25000, 10);` -> **Fails** (Domain/CHECK violation: `salary < 30000`).
2. `INSERT INTO employees VALUES (NULL, 50000, 10);` -> **Fails** (Entity Integrity violation: `emp_id` PK cannot be `NULL`).
3. `INSERT INTO employees VALUES (2, 50000, 99);` -> **Fails** (Referential Integrity violation: `dept_id = 99` does not exist in `departments`).
4. `DELETE FROM departments WHERE dept_id = 10;` -> **Succeeds** (`ON DELETE SET NULL` updates employee `1` to `(1, 80000, NULL)`).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Single source of truth for data validity; prevents orphan records; optimizer can use constraints (e.g., `NOT NULL`, `CHECK`) to eliminate impossible query branches.
- **Disadvantages:** Small write overhead (index/parent lookups on every insert/update); `ON DELETE CASCADE` can accidentally wipe large subtrees if misused; cross-table invariants are awkward without `CREATE ASSERTION`.
- **Trade-Off (DB Constraints vs Application-Only Validation):** Application validation gives rich, user-friendly error messages, while DB constraints provide an unbreakable safety net against race conditions (e.g., two concurrent requests inserting the same email) and direct DB edits. Production systems use **both**.

## 8. Comparison Table
| Constraint Type | Scope | Enforced By | Allows `NULL`? | Supported in PostgreSQL / MySQL? |
| :--- | :--- | :--- | :---: | :---: |
| **`NOT NULL`** | Single column | Metadata check | No | Both |
| **`CHECK`** | Single row (one or more columns) | Expression eval | Yes (passes if `UNKNOWN`) | PostgreSQL & MySQL 8.0.16+ |
| **`UNIQUE`** | Single table | Unique index | Yes (multiple `NULL`s) | Both |
| **`PRIMARY KEY`** | Single table | Unique index + `NOT NULL` | No | Both |
| **`FOREIGN KEY`** | Parent–child tables | Parent index lookup | Yes (unless `NOT NULL`) | Both (InnoDB in MySQL) |
| **`CREATE ASSERTION`** | Arbitrary multi-table | N/A | N/A | **Neither** (not implemented) |

## 9. Real-World Usage
- **MySQL `CHECK` History:** Prior to MySQL **8.0.16**, MySQL parsed `CHECK (...)` syntax and **silently ignored it**. Modern MySQL 8.0.16+ and all PostgreSQL versions enforce `CHECK` constraints.
- **PostgreSQL `EXCLUSION` Constraints:** Beyond `UNIQUE`, PostgreSQL supports `EXCLUDE USING gist (...)` to prevent overlapping ranges (e.g., preventing double-booking a hotel room for overlapping date ranges).
- **Soft Deletes vs `ON DELETE CASCADE`:** Many production systems avoid hard `DELETE`s (and `ON DELETE CASCADE`) on critical entities like `users` or `orders`, preferring `deleted_at` timestamps or `RESTRICT` to prevent accidental mass data loss.

## 10. Common Misconceptions
1. **"`CHECK (salary > 0)` rejects `NULL` salaries."** — False! In SQL's three-valued logic, `NULL > 0` evaluates to `UNKNOWN`. A `CHECK` constraint only rejects rows where the predicate evaluates to `FALSE`, so `NULL` **passes** unless `NOT NULL` is also specified.
2. **"`NO ACTION` and `RESTRICT` are identical."** — Subtle difference: in PostgreSQL (and standard SQL), `NO ACTION` can be `DEFERRABLE` (checked at `COMMIT`), whereas `RESTRICT` is always immediate and cannot be deferred.
3. **"`ON DELETE CASCADE` is always safe."** — Dangerous misconception: deleting one parent row can silently trigger a chain reaction deleting millions of child/grandchild rows and holding long locks.

## 11. Quick Revision
- **Domain:** Data type + `NOT NULL` + `CHECK` (note: `CHECK` passes on `UNKNOWN`/`NULL`).
- **Entity Integrity:** `PRIMARY KEY` must be `UNIQUE` and `NOT NULL`.
- **Referential Integrity:** `FOREIGN KEY` must match a parent `PK`/`UNIQUE` key or be `NULL`.
- **FK Actions:** `RESTRICT`/`NO ACTION` (reject), `CASCADE` (propagate), `SET NULL`, `SET DEFAULT`.
- **Deferred Constraints:** Checked at `COMMIT` rather than statement end (useful for circular FKs).
- **1-Minute Spoken Interview Answer:** "Integrity constraints are declarative rules enforced by the database to keep data valid regardless of which application writes to it. They fall into four main categories: domain constraints like data types, `NOT NULL`, and `CHECK`; entity integrity, which requires primary keys to be unique and non-null; referential integrity, which ensures foreign keys point to valid parent rows or are null; and broader semantic rules enforced via triggers or exclusion constraints. On foreign keys, we can choose `RESTRICT` or `NO ACTION` to block invalid parent deletes, or `CASCADE`, `SET NULL`, and `SET DEFAULT` to propagate changes."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are Entity Integrity and Referential Integrity?</summary>

- **Concise Answer (2–5 sentences):** Entity integrity states that every table must have a primary key, and no column of that primary key can be `NULL`, ensuring every row is uniquely identifiable. Referential integrity states that any non-null foreign key value in a child table must match an existing primary or unique key value in the referenced parent table, preventing orphan records.
- **Go Deeper:** Together, they guarantee that rows exist unambiguously (entity) and relationships between rows are valid (referential).
- **Likely Follow-Up:** What happens if a foreign key is `NULL`? *Answer:* Referential integrity is still satisfied—`NULL` means "no relationship" (optional participation).
- **Common Trap:** Confusing the two—saying referential integrity is about primary keys not being null.
</details>

<details>
<summary>2. [Basic] Why does a `CHECK (age >= 18)` constraint allow `NULL` values?</summary>

- **Concise Answer (2–5 sentences):** Because SQL uses three-valued logic (`TRUE`, `FALSE`, `UNKNOWN`). When `age` is `NULL`, `age >= 18` evaluates to `UNKNOWN`, and a `CHECK` constraint only fails when its condition evaluates to `FALSE`. To forbid `NULL`, you must explicitly add `NOT NULL`.
- **Go Deeper:** This is the exact opposite of `WHERE` clauses, which only keep rows where the predicate is `TRUE` (filtering out both `FALSE` and `UNKNOWN`).
- **Likely Follow-Up:** How do you enforce both? *Answer:* `age INT NOT NULL CHECK (age >= 18)`.
- **Common Trap:** Assuming `CHECK` behaves like `WHERE` and rejects `NULL`.
</details>

<details>
<summary>3. [Basic] Compare `ON DELETE CASCADE`, `ON DELETE SET NULL`, and `ON DELETE RESTRICT`.</summary>

- **Concise Answer (2–5 sentences):** `RESTRICT` blocks deleting a parent row if any child row references it. `CASCADE` automatically deletes all referencing child rows when the parent is deleted. `SET NULL` keeps the child rows but sets their foreign key column to `NULL`.
- **Go Deeper:** Use `CASCADE` for tightly owned sub-resources (e.g., `order_items` belonging to an `order`), `SET NULL` when the child has independent value (e.g., `orders` when a `promo_code` is removed, or `employees.manager_id`), and `RESTRICT` for audit/financial safety.
- **Likely Follow-Up:** When does `ON DELETE SET NULL` fail at runtime? *Answer:* If the child's foreign key column is declared `NOT NULL`.
- **Common Trap:** Using `ON DELETE CASCADE` on `users -> orders`, which can destroy accounting history if a user is deleted.
</details>

<details>
<summary>4. [Intermediate] How do you insert mutually referencing rows (e.g., Employee belongs to Department, Department has Manager who is an Employee)?</summary>

- **Concise Answer (2–5 sentences):** Either make one of the foreign keys nullable (insert with `NULL`, then `UPDATE` after both rows exist), or declare the foreign key constraint as `DEFERRABLE INITIALLY DEFERRED` so the database checks referential integrity at `COMMIT` instead of after each `INSERT`.
- **Go Deeper:** PostgreSQL supports `DEFERRABLE INITIALLY DEFERRED` natively. MySQL InnoDB does **not** support deferred foreign key checks, so in MySQL you use the nullable-then-update pattern.
- **Likely Follow-Up:** What is the difference between `NO ACTION` and `RESTRICT`? *Answer:* `NO ACTION` can be deferred to `COMMIT` if declared `DEFERRABLE`; `RESTRICT` is always immediate.
- **Common Trap:** Thinking circular foreign keys are impossible in SQL.
</details>

<details>
<summary>5. [Intermediate] Why don't PostgreSQL or MySQL implement SQL-92's `CREATE ASSERTION`?</summary>

- **Concise Answer (2–5 sentences):** `CREATE ASSERTION` allows arbitrary cross-table predicates (e.g., `CHECK (NOT EXISTS (SELECT ...))`), which are very expensive for the DBMS to evaluate incrementally on every DML statement and can require locking multiple tables to prevent concurrency anomalies. Instead, databases rely on triggers, materialized views, or application logic.
- **Go Deeper:** Even if a trigger enforces a cross-table rule under `READ COMMITTED` or `REPEATABLE READ`, concurrent transactions can still violate it via write skew unless `SERIALIZABLE` isolation or explicit parent-row locking (`SELECT ... FOR UPDATE`) is used.
- **Likely Follow-Up:** How can you enforce "no overlapping time ranges for the same room" in PostgreSQL without triggers? *Answer:* Use an `EXCLUDE USING gist (room_id WITH =, during WITH &&)` constraint.
- **Common Trap:** Trying to put a `SELECT` subquery inside a table-level `CHECK` constraint (standard SQL allows it in theory, but PostgreSQL and MySQL reject subqueries in `CHECK`).
</details>

<details>
<summary>6. [Intermediate] Should validation live in the application layer or the database layer?</summary>

- **Concise Answer (2–5 sentences):** Both: the application layer handles user-friendly formatting and multi-field UX feedback, while the database layer enforces non-negotiable invariants (`NOT NULL`, `UNIQUE`, `FK`, `CHECK`) as the final source of truth. Relying only on the application breaks under race conditions (TOCTOU) and when multiple services or scripts access the database.
- **Go Deeper:** For example, checking "does email exist?" in application code before `INSERT` is vulnerable to a race condition where two concurrent signups both pass the check; only a `UNIQUE` constraint in the DB prevents the duplicate.
- **Likely Follow-Up:** Can DB constraints ever hurt performance? *Answer:* Slightly on writes (index/FK checks), though the cost is usually negligible compared to the cost of corrupt data.
- **Common Trap:** Saying "only in the app because DB constraints are hard to change" or "only in the DB."
</details>

<details>
<summary>7. [Advanced] How does `FOREIGN KEY` checking interact with concurrency (locking)?</summary>

- **Concise Answer (2–5 sentences):** When a child row is inserted or updated, the DBMS must ensure the parent row isn't concurrently deleted before the child commits. In PostgreSQL, inserting a child row takes a `FOR KEY SHARE` row lock on the parent row; in MySQL InnoDB, it places a shared (`S`) record lock on the parent row.
- **Go Deeper:** This means inserting many child rows for the same parent can contend with `DELETE` or PK `UPDATE` on that parent, and can even participate in deadlocks if transactions update parent and child in opposite orders.
- **Likely Follow-Up:** Why does PostgreSQL use `FOR KEY SHARE` instead of `FOR SHARE`? *Answer:* So updating non-key columns on the parent (like `users.last_login`) doesn't block concurrent child inserts!
- **Common Trap:** Assuming foreign key checks are lock-free reads.
</details>

<details>
<summary>8. [Advanced] What is a `MATCH SIMPLE` vs `MATCH FULL` foreign key in SQL?</summary>

- **Concise Answer (2–5 sentences):** For a *composite* foreign key `(a, b)`, `MATCH SIMPLE` (the default) skips the foreign key check if *either* `a` or `b` is `NULL`. `MATCH FULL` requires either *all* columns of the composite FK to be `NULL`, or *none* of them to be `NULL` (and the tuple must match a parent row).
- **Go Deeper:** With `MATCH SIMPLE`, `(10, NULL)` is allowed even if `10` doesn't exist in the parent table, which can hide bugs. `MATCH FULL` prevents partial-null composite foreign keys.
- **Likely Follow-Up:** Which engines support `MATCH FULL`? *Answer:* PostgreSQL supports `MATCH FULL` and `MATCH SIMPLE`; MySQL parses `MATCH` syntax but treats it as `MATCH SIMPLE`.
- **Common Trap:** Assuming a composite FK with one non-null column and one `NULL` column still validates the non-null column against the parent.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** Write a DDL schema for `Accounts(acc_id, owner_id, balance, status)` where `balance` cannot be negative, `status` must be `'ACTIVE'` or `'FROZEN'`, and `owner_id` references `Users(user_id)` preventing deletion of a user who still has accounts.
- **Solution:**
```sql
CREATE TABLE Accounts (
    acc_id   BIGINT PRIMARY KEY,
    owner_id BIGINT NOT NULL REFERENCES Users(user_id) ON DELETE RESTRICT,
    balance  NUMERIC(12, 2) NOT NULL CHECK (balance >= 0),
    status   VARCHAR(10) NOT NULL DEFAULT 'ACTIVE' CHECK (status IN ('ACTIVE', 'FROZEN'))
);
```

**Problem 2:** What happens if you insert `(1, NULL, 100, 'ACTIVE')` into `Accounts` above?
- **Solution:** Rejected due to `owner_id NOT NULL` constraint (domain constraint).

## 14. Further Reading
- [PostgreSQL Documentation: Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [MySQL 8.4 Reference Manual: FOREIGN KEY Constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html)

---
**Navigation:** [Previous: Keys in Depth](./03-keys-in-depth.md) | [Module Index](./README.md) | [Next: Relational Algebra and Calculus](./05-relational-algebra-and-calculus.md)
