# NULLs and Three-Valued Logic (3VL)

> **Summary:** In SQL, `NULL` represents a missing or unknown value rather than zero or empty string, causing comparisons to yield `UNKNOWN` instead of `TRUE`/`FALSE` and creating subtle traps like `NOT IN` returning zero rows.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [01: Joins Explained](./01-joins-explained.md), [03: Subqueries](./03-subqueries-and-correlated-subqueries.md) |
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
`NULL` is a special marker in SQL indicating that a data value does not exist, is unknown, or is not applicable. Because `NULL` is not a value, any standard comparison (`=`, `!=`, `<`, `>`) involving `NULL` produces **`UNKNOWN`** rather than `TRUE` or `FALSE`—giving SQL a **Three-Valued Logic (3VL)** system: `TRUE`, `FALSE`, and `UNKNOWN`.

## 2. Why It Exists
Real-world data is incomplete: a user may not have provided a phone number, an order may not have shipped yet (`shipped_at`), or an employee may have no manager (`manager_id`). Using sentinel values like `0`, `-1`, or `''` would corrupt aggregates (`AVG(salary)` would drop if missing salaries were stored as `0`) and break semantics. `NULL` cleanly separates "unknown/absent" from valid domain values.

## 3. Intuition & Analogy
Imagine two sealed envelopes with unknown numbers inside:
- Is the number in Envelope A equal to `10`? **Unknown** (`NULL = 10` -> `UNKNOWN`).
- Is the number in Envelope A equal to the number in Envelope B? **Unknown** (`NULL = NULL` -> `UNKNOWN`).
- Is Envelope A *not* equal to `10`? Still **Unknown** (`NULL != 10` -> `UNKNOWN`).
- How do you check if an envelope is empty? You don't open it to compare numbers—you check `IS NULL` or `IS NOT NULL`.

## 4. How It Works

### Three-Valued Logic Truth Tables
| `A` | `B` | `A AND B` | `A OR B` | `NOT A` |
| :--- | :--- | :--- | :--- | :--- |
| `TRUE` | `TRUE` | `TRUE` | `TRUE` | `FALSE` |
| `TRUE` | `FALSE` | `FALSE` | `TRUE` | `FALSE` |
| `TRUE` | `UNKNOWN` | **`UNKNOWN`** | **`TRUE`** | `FALSE` |
| `FALSE` | `FALSE` | `FALSE` | `FALSE` | `TRUE` |
| `FALSE` | `UNKNOWN` | **`FALSE`** | **`UNKNOWN`** | `TRUE` |
| `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | **`UNKNOWN`** |

### How Clauses Treat `UNKNOWN`
```mermaid
flowchart TD
    EXP["Predicate evaluates to UNKNOWN"] --> W{"Which SQL Clause?"}
    W -- "WHERE / HAVING / JOIN ON" --> DROP["Row is FILTERED OUT (treated like FALSE)"]
    W -- "CHECK Constraint" --> KEEP["Row is ALLOWED (only FALSE rejects)"]
```

### The `NOT IN` with `NULL`s Trap
`x NOT IN (a, b, NULL)` expands to:
$$x \ne a \;\land\; x \ne b \;\land\; x \ne \text{NULL}$$
Since $x \ne \text{NULL}$ is always `UNKNOWN`, and `TRUE AND TRUE AND UNKNOWN` is `UNKNOWN`, **every single row** fails the `WHERE` filter, and the query returns **0 rows**!

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **`NULL`** | Marker for a missing, unknown, or inapplicable value (not a data value). |
| **Three-Valued Logic (3VL)** | Boolean logic with three truth values: `TRUE`, `FALSE`, and `UNKNOWN`. |
| **`IS NULL` / `IS NOT NULL`** | The only standard predicates that test for `NULL` and return `TRUE` or `FALSE` (never `UNKNOWN`). |
| **`IS DISTINCT FROM`** | Null-safe inequality operator (`NULL IS DISTINCT FROM NULL` is `FALSE`; `1 IS DISTINCT FROM NULL` is `TRUE`). |
| **`COALESCE(a, b, ...)`** | Standard SQL function returning the first non-null argument. |
| **`NULLIF(a, b)`** | Returns `NULL` if `a = b`, otherwise returns `a` (commonly used to prevent division by zero: `x / NULLIF(y, 0)`). |

## 6. Worked Example / Numerical
Consider `Employees(id, name, dept_id)` and `Departments(id, name)`:
- `Employees`: `(1, 'Alice', 10)`, `(2, 'Bob', 20)`, `(3, 'Cara', NULL)`
- `Departments`: `(10, 'Eng')`, `(20, 'Sales')`

Suppose we want employees who are **not** in any department listed in `Excluded(dept_id)` = `{(10), (NULL)}`:

1. **Buggy query (`NOT IN`):**
```sql
SELECT name FROM Employees
WHERE dept_id NOT IN (SELECT dept_id FROM Excluded);
```
- For Bob (`dept_id = 20`): `20 != 10 AND 20 != NULL` -> `TRUE AND UNKNOWN` -> `UNKNOWN` (filtered out!).
- For Cara (`dept_id = NULL`): `NULL != 10 AND NULL != NULL` -> `UNKNOWN` (filtered out!).
- **Result:** **0 rows!**

2. **Safe query (`NOT EXISTS`):**
```sql
SELECT e.name FROM Employees e
WHERE NOT EXISTS (
    SELECT 1 FROM Excluded x WHERE x.dept_id = e.dept_id
);
```
- For Bob (`20`): `x.dept_id = 20` is `FALSE`/`UNKNOWN` for all rows in `Excluded` -> `EXISTS` is `FALSE` -> `NOT EXISTS` is `TRUE` -> **Bob returned**.
- For Cara (`NULL`): `x.dept_id = NULL` is `UNKNOWN` for all rows -> `EXISTS` is `FALSE` -> `NOT EXISTS` is `TRUE` -> **Cara returned**.
- **Result:** `Bob`, `Cara`.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Accurately models missing/inapplicable data; aggregates (`COUNT(col)`, `AVG`, `SUM`) cleanly ignore `NULL`s instead of skewing math with `0`.
- **Disadvantages:** 3VL is notoriously counterintuitive (`NOT IN` trap, `WHERE col != 'X'` silently dropping `NULL` rows, `CHECK` vs `WHERE` asymmetry).
- **Trade-Off:** Make columns `NOT NULL` by default unless missingness is genuinely meaningful; use `COALESCE` or `IS DISTINCT FROM` when comparing nullable columns.

## 8. Comparison Table
| Operation / Function | Behavior with `NULL` | Returns |
| :--- | :--- | :--- |
| `NULL = NULL`, `NULL != 1`, `NULL > 0` | Standard comparison | `UNKNOWN` |
| `NULL IS NULL` / `NULL IS NOT NULL` | Null test | `TRUE` / `FALSE` |
| `NULL IS DISTINCT FROM 1` | Null-safe `!=` (PostgreSQL / SQL:2003) | `TRUE` |
| `NULL <=> NULL` | Null-safe `=` (MySQL-specific) | `1` (`TRUE`) |
| `10 + NULL`, `'abc' \|\| NULL` | Arithmetic / string concat (standard SQL) | `NULL` |
| `COUNT(*)` | Counts all rows | Includes `NULL` rows |
| `COUNT(col)` | Counts non-null values of `col` | Ignores `NULL`s |
| `SUM(col)`, `AVG(col)`, `MIN/MAX(col)` | Ignores `NULL`s (all `NULL` -> returns `NULL`) | Ignores `NULL`s |
| `GROUP BY col` / `ORDER BY col` | Treats all `NULL`s as **one group** | Grouped together |

## 9. Real-World Usage
- **PostgreSQL & MySQL `ORDER BY` Null Placement:**
  - PostgreSQL defaults to `NULLS LAST` for `ASC` and `NULLS FIRST` for `DESC` (and supports explicit `NULLS FIRST` / `NULLS LAST`).
  - MySQL treats `NULL` as the lowest value, so `NULL`s appear **first** in `ASC` and **last** in `DESC`.
- **Preventing Division by Zero:** `SELECT revenue / NULLIF(orders, 0) FROM metrics;` avoids runtime errors by turning `0` into `NULL`, so the division cleanly yields `NULL`.
- **Anti-Join Best Practice:** Production SQL style guides ban `NOT IN (subquery)` on nullable columns and mandate `NOT EXISTS` or `LEFT JOIN ... WHERE right_col IS NULL`.

## 10. Common Misconceptions
1. **"`WHERE col != 'A'` returns rows where `col` is `NULL`."** — False! `NULL != 'A'` is `UNKNOWN`, which `WHERE` drops. You must write `WHERE col != 'A' OR col IS NULL` (or `WHERE col IS DISTINCT FROM 'A'`).
2. **"`COUNT(*)` and `COUNT(col)` always return the same number."** — False! `COUNT(*)` counts rows; `COUNT(col)` counts non-null values in `col`.
3. **"`GROUP BY` drops `NULL` rows."** — False! `GROUP BY` puts all `NULL`s into a single group.
4. **"`NOT IN` is just the opposite of `IN`."** — False when `NULL`s are present! `x IN (1, NULL)` returns `TRUE` when `x = 1`, whereas `x NOT IN (1, NULL)` **never** returns `TRUE` for *any* `x`.

## 11. Quick Revision
- `NULL` = unknown/missing, not zero or `''`.
- Any comparison with `NULL` (`=`, `!=`, `<`, `>`) yields `UNKNOWN`.
- `WHERE` / `HAVING` / `ON` keep only `TRUE` (drop `FALSE` and `UNKNOWN`).
- `CHECK` rejects only `FALSE` (allows `TRUE` and `UNKNOWN`).
- **`NOT IN` Trap:** If the subquery/list contains even one `NULL`, `NOT IN` returns **0 rows**. Always prefer `NOT EXISTS`.
- `COUNT(*)` counts all rows; `COUNT(col)`, `SUM`, `AVG` ignore `NULL`s.
- **1-Minute Spoken Interview Answer:** "In SQL, `NULL` represents an unknown or missing value, so standard comparisons like `NULL = NULL` or `NULL != 5` evaluate to `UNKNOWN` rather than `TRUE` or `FALSE`—that's SQL's Three-Valued Logic. `WHERE` clauses only keep rows that evaluate to `TRUE`, which causes two classic bugs: first, `WHERE status != 'closed'` silently drops rows where `status` is `NULL`; second, `WHERE id NOT IN (subquery)` returns zero rows if the subquery emits even a single `NULL`, because `id != NULL` makes the whole `AND` chain `UNKNOWN`. To avoid this, we use `IS NULL`, `IS DISTINCT FROM`, `COALESCE`, and `NOT EXISTS` instead of `NOT IN`."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why does `SELECT * FROM t WHERE col = NULL` return zero rows?</summary>

- **Concise Answer (2–5 sentences):** Because `NULL` is not a value, so `col = NULL` always evaluates to `UNKNOWN` (even when `col` is `NULL`). Since `WHERE` only keeps rows where the predicate is `TRUE`, every row is filtered out. You must use `WHERE col IS NULL`.
- **Go Deeper:** Similarly, `col != NULL` also evaluates to `UNKNOWN` and returns zero rows; use `WHERE col IS NOT NULL`.
- **Likely Follow-Up:** What does `SELECT NULL = NULL` return? *Answer:* `NULL` (`UNKNOWN`).
- **Common Trap:** Treating `NULL` like a normal value comparable with `=`.
</details>

<details>
<summary>2. [Basic] What is the difference between `COUNT(*)`, `COUNT(1)`, and `COUNT(col)`?</summary>

- **Concise Answer (2–5 sentences):** `COUNT(*)` and `COUNT(1)` both count all rows in the group, including rows where every column is `NULL`, and modern optimizers execute them identically. `COUNT(col)` counts only the rows where `col IS NOT NULL`.
- **Go Deeper:** Using `COUNT(1)` is an old myth that it's faster than `COUNT(*)`; in PostgreSQL and MySQL InnoDB, `COUNT(*)` is the standard idiomatic syntax and is equally fast (or faster/special-cased).
- **Likely Follow-Up:** What does `AVG(col)` do if `col` has values `[10, 20, NULL]`? *Answer:* It ignores `NULL` and computes `(10 + 20) / 2 = 15`, NOT `30 / 3 = 10`.
- **Common Trap:** Thinking `AVG(col)` treats `NULL` as `0` in the denominator.
</details>

<details>
<summary>3. [Basic] What do `COALESCE` and `NULLIF` do?</summary>

- **Concise Answer (2–5 sentences):** `COALESCE(a, b, c)` returns the first non-null argument from left to right (e.g., `COALESCE(discount, 0)`). `NULLIF(a, b)` returns `NULL` if `a = b`, otherwise it returns `a`.
- **Go Deeper:** `NULLIF(denominator, 0)` is the cleanest standard SQL way to prevent division-by-zero errors.
- **Likely Follow-Up:** How is `COALESCE` different from `IFNULL` (MySQL) or `NVL` (Oracle)? *Answer:* `COALESCE` is ANSI SQL standard and accepts 2+ arguments; `IFNULL`/`NVL` are vendor-specific and accept only 2.
- **Common Trap:** Thinking `COALESCE` converts empty strings `''` to defaults—it only checks for `NULL` (combine with `NULLIF(col, '')` if you want to treat `''` as `NULL`).
</details>

<details>
<summary>4. [Intermediate] Explain the `NOT IN` with `NULL`s trap and how to fix it.</summary>

- **Concise Answer (2–5 sentences):** `x NOT IN (a, b, NULL)` is equivalent to `x != a AND x != b AND x != NULL`. Since `x != NULL` is `UNKNOWN`, the entire `AND` expression evaluates to `UNKNOWN` (or `FALSE`), so `WHERE` filters out *all* rows and returns an empty set. Fix it by using `NOT EXISTS`, `LEFT JOIN ... WHERE right.id IS NULL`, or adding `WHERE col IS NOT NULL` inside the `NOT IN` subquery.
- **Go Deeper:** `NOT EXISTS` does not suffer from this because `EXISTS` only checks whether the correlated subquery produces at least one row—if a comparison inside yields `UNKNOWN`, no row matches, `EXISTS` is `FALSE`, and `NOT EXISTS` is `TRUE`.
- **Likely Follow-Up:** Does `IN` have the same problem with `NULL`s? *Answer:* Partially—`x IN (1, NULL)` returns `TRUE` if `x = 1`, and `UNKNOWN` otherwise (so `WHERE` still works for matching non-null values, unlike `NOT IN`).
- **Common Trap:** Writing `NOT IN (SELECT manager_id FROM employees)` without remembering `manager_id` is nullable for the CEO!
</details>

<details>
<summary>5. [Intermediate] Why do `WHERE` and `CHECK` constraints handle `UNKNOWN` differently?</summary>

- **Concise Answer (2–5 sentences):** A `WHERE` clause acts as a filter that keeps rows only when the condition is `TRUE` (dropping `FALSE` and `UNKNOWN`). A `CHECK` constraint acts as a gatekeeper that rejects rows only when the condition is `FALSE` (allowing `TRUE` and `UNKNOWN`).
- **Go Deeper:** Therefore, `CHECK (age >= 18)` allows `age = NULL` unless you also declare `NOT NULL`.
- **Likely Follow-Up:** How does `HAVING` treat `UNKNOWN`? *Answer:* Like `WHERE`—it keeps groups only when the condition is `TRUE`.
- **Common Trap:** Assuming `CHECK (x > 0)` prevents `NULL` values.
</details>

<details>
<summary>6. [Intermediate] How does `GROUP BY` handle `NULL`s vs `UNIQUE` constraints?</summary>

- **Concise Answer (2–5 sentences):** `GROUP BY` and `DISTINCT` treat all `NULL` values as equal/indistinguishable, grouping them into a single bucket. Standard `UNIQUE` constraints treat `NULL`s as distinct (`NULL != NULL`), allowing multiple `NULL` rows in a unique column (unless `UNIQUE NULLS NOT DISTINCT` is used in PostgreSQL 15+).
- **Go Deeper:** Set operations (`UNION`, `INTERSECT`, `EXCEPT`) also treat `NULL`s as equal when deduplicating or matching rows.
- **Likely Follow-Up:** What about `JOIN ON a.col = b.col` when both are `NULL`? *Answer:* They do **not** match in a standard join because `NULL = NULL` is `UNKNOWN` (use `IS NOT DISTINCT FROM` if you want `NULL`s to join).
- **Common Trap:** Assuming `GROUP BY` and `JOIN` treat `NULL`s the same way.
</details>

<details>
<summary>7. [Advanced] Can `NOT IN` and `NOT EXISTS` have different query plans even when there are no `NULL`s?</summary>

- **Concise Answer (2–5 sentences):** Yes. If the subquery column is nullable (lacks a `NOT NULL` constraint), the optimizer often cannot rewrite `NOT IN` into a fast hash/merge anti-join because of 3VL semantics, forcing a slower nested-loop plan. With `NOT EXISTS` (or `NOT NULL` on both sides), the optimizer can freely choose a Hash Anti-Join.
- **Go Deeper:** This is a major real-world reason—beyond correctness—to prefer `NOT EXISTS` over `NOT IN` in PostgreSQL, MySQL, and Oracle.
- **Likely Follow-Up:** How do you verify if the optimizer used an Anti-Join? *Answer:* Run `EXPLAIN` and look for `Hash Anti Join` or `Anti Join` in the plan.
- **Common Trap:** Thinking `NOT IN` and `NOT EXISTS` always compile to the exact same execution plan.
</details>

<details>
<summary>8. [Advanced] What is `IS DISTINCT FROM` and when is it worth using?</summary>

- **Concise Answer (2–5 sentences):** `a IS DISTINCT FROM b` is a null-safe inequality operator that returns a strict boolean (`TRUE` or `FALSE`, never `UNKNOWN`), treating two `NULL`s as equal (`FALSE`) and `NULL` vs any non-null value as different (`TRUE`). It is invaluable in `UPDATE` triggers, CDC/audit diffs, and `WHERE` clauses comparing nullable columns.
- **Go Deeper:** Without it, checking if a nullable column changed requires verbose logic: `(old.x != new.x OR (old.x IS NULL) != (new.x IS NULL))`. PostgreSQL supports `IS DISTINCT FROM` natively; MySQL uses `NOT (a <=> b)`.
- **Likely Follow-Up:** Does `IS DISTINCT FROM` use a standard B+ tree index? *Answer:* Often it prevents a simple index seek unless rewritten or supported by the engine, so use standard `=` / `IS NULL` on hot indexed lookups.
- **Common Trap:** Writing `WHERE col != 'active'` when you meant `WHERE col IS DISTINCT FROM 'active'` (and accidentally hiding `NULL` rows).
</details>

## 13. Practice Problems with Solutions
**Problem 1:** Given `T(val)` with rows `{1, 2, NULL}`, what does `SELECT COUNT(*) FROM T WHERE val != 2 OR val = 2;` return?
- **Solution:** `2` (for `1`: `TRUE OR FALSE` = `TRUE`; for `2`: `FALSE OR TRUE` = `TRUE`; for `NULL`: `UNKNOWN OR UNKNOWN` = `UNKNOWN`, which is dropped!).

**Problem 2:** Rewrite `SELECT id FROM Orders WHERE customer_id NOT IN (SELECT id FROM Blacklist);` safely assuming `Blacklist.id` could contain `NULL`.
- **Solution:**
```sql
SELECT o.id
FROM Orders o
WHERE NOT EXISTS (
    SELECT 1 FROM Blacklist b WHERE b.id = o.customer_id
);
```

## 14. Further Reading
- [PostgreSQL Documentation: Comparison Functions and Operators (3VL & IS DISTINCT FROM)](https://www.postgresql.org/docs/current/functions-comparison.html)
- [Modern SQL: Three-Valued Logic & NULL](https://modern-sql.com/concept/three-valued-logic)

---
**Navigation:** [Previous: `DELETE` vs `TRUNCATE` vs `DROP`](./06-delete-vs-truncate-vs-drop.md) | [Module Index](./README.md) | [Next: Stored Procedures, Functions, Triggers & Cursors](./08-stored-procedures-functions-triggers-cursors.md)
