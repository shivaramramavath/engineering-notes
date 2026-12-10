# Subqueries and Correlated Subqueries

> **Summary:** A subquery is a query nested inside another SQL statement; a non-correlated subquery runs independently once, whereas a correlated subquery references columns from the outer query and is logically evaluated per outer row.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [01: Joins Explained](./01-joins-explained.md), [02: Aggregation, GROUP BY, and HAVING](./02-aggregation-group-by-having.md) |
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
A **subquery** (inner query) is a `SELECT` statement nested inside another `SELECT`, `INSERT`, `UPDATE`, or `DELETE` statement. Subqueries are classified along two axes:
1. **By Dependency:**
   - **Non-Correlated (Independent) Subquery:** Self-contained; references no outer-query columns. Can be executed standalone.
   - **Correlated Subquery:** References one or more columns from the outer query. Its result depends on the current outer row.
2. **By Shape / Placement:**
   - **Scalar Subquery:** Returns at most 1 row and 1 column (used in `SELECT`, `WHERE`, `HAVING`).
   - **Row / List Subquery:** Returns 1 column with multiple rows (used with `IN`, `ANY`/`SOME`, `ALL`) or multiple columns (used with tuple comparison `(a, b) IN (...)`).
   - **Derived Table (Inline View):** Placed in `FROM` (`FROM (SELECT ...) AS sub`).
   - **Existence Subquery:** Used with `EXISTS` / `NOT EXISTS`.

## 2. Why It Exists
Many questions are multi-step: *"Find employees earning more than the company average"* (non-correlated) or *"Find employees earning more than their own department's average"* (correlated). Subqueries let you express multi-stage logic declaratively in a single atomic SQL statement without temporary tables or multiple client round-trips.

## 3. Intuition & Analogy
- **Non-Correlated Subquery:** Looking up **today's USD-to-EUR exchange rate** once in the morning, writing it on a sticky note, and converting 1,000 invoices using that single number.
- **Correlated Subquery:** Converting 1,000 invoices where each invoice has a **different historical date**, so for *each* invoice you must look up the exchange rate on *that invoice's specific date*.

## 4. How It Works

```mermaid
flowchart TD
    subgraph NonCorrelated ["Non-Correlated Subquery"]
        NC1["Run Inner Query Once"] --> NC2["Materialize Scalar / List"]
        NC2 --> NC3["Scan Outer Table & Compare"]
    end
    subgraph Correlated ["Correlated Subquery (Logical Model)"]
        C1["Pick Outer Row r"] --> C2["Pass r.dept_id into Inner Query"]
        C2 --> C3["Evaluate Inner Query for r"]
        C3 --> C4{"More Outer Rows?"}
        C4 -- "Yes" --> C1
        C4 -- "No" --> C5["Done (Optimizer may decorrelate to Hash/Semi Join)"]
    end
```

Modern query optimizers (PostgreSQL, MySQL 8.0+, SQL Server) often **decorrelate** (unnest) simple correlated `EXISTS` or aggregate subqueries into Hash Semi-Joins or `GROUP BY` + `JOIN` plans, avoiding literal $O(N \times M)$ nested loops when possible.

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Non-Correlated Subquery** | An inner query with no references to outer-table aliases; evaluated once. |
| **Correlated Subquery** | An inner query referencing outer-table columns; logically evaluated once per outer row. |
| **Scalar Subquery** | A subquery returning a single value (1 row, 1 column); returns `NULL` if 0 rows, errors if >1 row. |
| **Derived Table** | A subquery in the `FROM` clause, which requires an alias in SQL. |
| **`EXISTS` / `NOT EXISTS`** | Boolean predicates returning `TRUE` if the subquery yields at least one row (short-circuiting on first match). |
| **Subquery Decorrelation** | Optimizer transformation rewriting a correlated subquery into an equivalent join for set-based execution. |
| **`LATERAL` Join** | A `FROM`-clause subquery allowed to reference columns from preceding `FROM` tables (a correlated derived table). |

## 6. Worked Example / Numerical
Given **`employees`**:

| emp_id | name | dept_id | salary |
| :---: | :--- | :---: | :---: |
| 1 | Asha | 10 | 90000 |
| 2 | Ravi | 10 | 70000 |
| 3 | Maya | 20 | 85000 |
| 4 | Kabir | 20 | 65000 |

**1. Non-Correlated Subquery (Above Overall Average):**
```sql
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
- Inner query runs **once**: `(90000 + 70000 + 85000 + 65000) / 4 = 77500`.
- Outer query keeps rows with `salary > 77500`: **Asha (90000), Maya (85000)**.

**2. Correlated Subquery (Above Own Department Average):**
```sql
SELECT e.name, e.dept_id, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.dept_id = e.dept_id
);
```
- For `Asha (dept 10)`: Dept 10 avg = `(90000 + 70000)/2 = 80000`. `90000 > 80000` -> **Keep**.
- For `Ravi (dept 10)`: `70000 > 80000` -> Drop.
- For `Maya (dept 20)`: Dept 20 avg = `(85000 + 65000)/2 = 75000`. `85000 > 75000` -> **Keep**.
- For `Kabir (dept 20)`: `65000 > 75000` -> Drop.

*(Note: This can also be written using a CTE + `JOIN` or a window function `AVG(salary) OVER (PARTITION BY dept_id)`.)*

## 7. Advantages, Disadvantages & Trade-Offs
- **Readability vs Performance:** Correlated subqueries are concise and mirror natural language, but if the optimizer fails to decorrelate a complex correlated scalar subquery (e.g., in `SELECT` or `WHERE` with `OR`), it degrades to $O(N \times M)$ nested-loop execution.
- **CTEs (`WITH`) vs Subqueries:** CTEs improve readability for multi-step logic and prevent deeply nested parentheses. In PostgreSQL 12+, non-recursive CTEs are inlined by default unless marked `MATERIALIZED`.
- **`EXISTS` vs `IN`:** `EXISTS` short-circuits on the first matching row and handles `NULL`s cleanly; `NOT IN` is dangerous when the subquery can return `NULL` (see [07: NULLs and Three-Valued Logic](./07-nulls-and-three-valued-logic.md)).

## 8. Comparison Table

| Dimension | Non-Correlated Subquery | Correlated Subquery | `JOIN` / Window Equivalent |
| :--- | :--- | :--- | :--- |
| **Outer Reference?** | No | Yes | N/A (joined directly) |
| **Logical Evaluations** | 1 time | Once per outer row | Single set-based pass |
| **Can Run Standalone?** | Yes | No | Yes (as full query) |
| **Risk of $O(N \cdot M)$ Loop?** | Low | Moderate–High (if not decorrelated) | Low (Hash/Merge Join) |
| **Best Use Case** | Global threshold (`> AVG(...)`) | Existence check (`EXISTS`), per-row lookup | Returning columns from both tables or per-group ranks |

## 9. Real-World Usage
- **Existence Filtering (`EXISTS` / `NOT EXISTS`):** Checking if a user has any active subscription before sending a billing email.
- **Per-Tenant / Per-Category Benchmarks:** Finding products priced above their category's median/average (often rewritten with window functions for single-pass speed).
- **Top-1 Per Group (`LATERAL` Join):** Fetching the single most recent order for each customer using `CROSS JOIN LATERAL (SELECT ... WHERE o.customer_id = c.id ORDER BY created_at DESC LIMIT 1)`.
- **DML Filtering:** `DELETE FROM sessions WHERE user_id IN (SELECT id FROM users WHERE status = 'banned')`.

## 10. Common Misconceptions
1. **"Correlated subqueries are always slower than `JOIN`s."** Not always! Modern optimizers rewrite simple correlated `EXISTS`/`IN` subqueries into Semi-Joins, producing identical execution plans. However, complex correlated subqueries with `OR` or `LIMIT` can still trap the optimizer in a nested loop.
2. **"A scalar subquery returning 0 rows causes an error."** False—it returns `NULL`. It only throws a runtime error ("more than one row returned by a subquery used as an expression") if it returns **2 or more rows**.
3. **"`SELECT *` inside `EXISTS (SELECT * FROM ...)` hurts performance."** False—the optimizer ignores the `SELECT` list inside `EXISTS` (whether `*`, `1`, or `NULL`) and only checks row existence.

## 11. Quick Revision
- **Non-correlated:** Independent, runs once, can execute standalone.
- **Correlated:** References outer query, logically runs per outer row.
- **Scalar subquery:** 0 rows -> `NULL`; >1 row -> runtime error.
- Prefer **`EXISTS` / `NOT EXISTS`** over `IN` / `NOT IN` for correlated checks and nullable columns.
- Prefer **window functions** or **`JOIN` + `GROUP BY`** when you need multiple aggregated columns or better single-pass performance.
- **1-Minute Spoken Interview Answer:** "A subquery is a query nested inside another SQL statement. A non-correlated subquery has no dependency on the outer query, so it runs once and feeds its result—like a global average or ID list—to the outer query. A correlated subquery references columns from the outer query, so it logically executes once per outer row, such as checking if a customer has orders via `EXISTS` or comparing an employee's salary to their own department's average. While modern optimizers often decorrelate `EXISTS` into fast semi-joins, complex correlated subqueries can degrade to nested loops, so window functions or explicit joins are often preferred for analytics."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a correlated and a non-correlated subquery?</summary>

- **Concise Answer (2–5 sentences):** A non-correlated subquery is completely independent of the outer query and is evaluated once before the outer query uses its result. A correlated subquery references one or more columns from the outer query, so its output depends on each outer row and it is logically evaluated once per outer row.
- **Go Deeper:** Because a correlated subquery references an outer alias, highlighting and running the inner `SELECT` by itself fails with an "unknown column" error.
- **Likely Follow-Up:** How can you rewrite a correlated `AVG` comparison without a subquery? *Answer:* Use a window function `AVG(salary) OVER (PARTITION BY dept_id)` inside a CTE, or `JOIN` against a grouped derived table.
- **Common Trap:** Claiming correlated subqueries always execute row-by-row physically—optimizers frequently decorrelate them into Hash Semi-Joins.
</details>

<details>
<summary>2. [Basic] What happens if a scalar subquery returns 0 rows or 2 rows?</summary>

- **Concise Answer (2–5 sentences):** If a scalar subquery (used in `SELECT` or with `=`, `>`, `<`) returns 0 rows, it evaluates to `NULL`. If it returns 2 or more rows, the database throws a runtime cardinality error (e.g., "Subquery returns more than 1 row").
- **Go Deeper:** If you expect at most one match but duplicates are possible, you must either aggregate (`MAX`, `MIN`) or add `ORDER BY ... LIMIT 1` (or use `IN` instead of `=`).
- **Likely Follow-Up:** Why does `WHERE salary = (SELECT ...)` fail on 2 rows while `WHERE salary IN (SELECT ...)` succeeds? *Answer:* `=` expects a single scalar, whereas `IN` expects a list/set of values.
- **Common Trap:** Assuming 0 rows from a scalar subquery throws an error—it returns `NULL`!
</details>

<details>
<summary>3. [Intermediate] Compare `IN` vs `EXISTS`—when should you prefer each?</summary>

- **Concise Answer (2–5 sentences):** `IN` compares a value against a list returned by a subquery, whereas `EXISTS` checks whether a correlated subquery returns at least one row. Prefer `EXISTS` (and especially `NOT EXISTS`) when the subquery table is large, when an index exists on the join key, or when `NULL` values might appear.
- **Go Deeper:** `EXISTS` short-circuits as soon as it finds one matching row, and `NOT EXISTS` is completely immune to the `NOT IN` `NULL` trap. `IN` can be clearer for small static lists (`WHERE status IN ('paid', 'shipped')`).
- **Likely Follow-Up:** Does `SELECT 1` vs `SELECT *` inside `EXISTS` make any difference? *Answer:* No—SQL optimizers ignore the projection list inside `EXISTS`.
- **Common Trap:** Using `NOT IN (SELECT nullable_col FROM ...)` instead of `NOT EXISTS`.
</details>

<details>
<summary>4. [Intermediate] What is the difference between `ANY` (or `SOME`) and `ALL` with subqueries?</summary>

- **Concise Answer (2–5 sentences):** `x > ANY (subquery)` is `TRUE` if `x` is greater than *at least one* value in the subquery (equivalent to `x > MIN(...)` when no `NULL`s exist). `x > ALL (subquery)` is `TRUE` only if `x` is greater than *every* value in the subquery (equivalent to `x > MAX(...)` when no `NULL`s exist).
- **Go Deeper:** `= ANY (...)` is synonymous with `IN (...)`, while `!= ALL (...)` is synonymous with `NOT IN (...)`—and shares the exact same `NULL` trap!
- **Likely Follow-Up:** What does `x > ALL (empty subquery)` return? *Answer:* `TRUE` (vacuously true), whereas `x > ANY (empty subquery)` returns `FALSE`.
- **Common Trap:** Using `!= ANY (...)` thinking it means `NOT IN`—`x != ANY (1, 2)` is `TRUE` for *every* non-null `x`!
</details>

<details>
<summary>5. [Intermediate] What is a `LATERAL` join, and how does it relate to correlated subqueries?</summary>

- **Concise Answer (2–5 sentences):** A `LATERAL` join (available in PostgreSQL and MySQL 8.0.14+; called `CROSS APPLY` / `OUTER APPLY` in SQL Server) allows a derived table in the `FROM` clause to reference columns from preceding tables in the same `FROM` clause. It acts like a correlated subquery that can return multiple rows and multiple columns.
- **Go Deeper:** It is ideal for "top-N per group" when you want an index-backed `ORDER BY ... LIMIT 3` per parent row without scanning the entire child table.
- **Likely Follow-Up:** When is `LEFT JOIN LATERAL (...) ON true` needed instead of `CROSS JOIN LATERAL`? *Answer:* When you want to keep parent rows even if the lateral subquery returns 0 rows.
- **Common Trap:** Trying to reference a preceding `FROM` table in a standard derived table without the `LATERAL` keyword, which causes a syntax/scope error.
</details>

<details>
<summary>6. [Intermediate] Why is a correlated subquery in a `SELECT` list often a performance red flag?</summary>

- **Concise Answer (2–5 sentences):** A correlated scalar subquery inside `SELECT` (e.g., `SELECT c.name, (SELECT COUNT(*) FROM orders o WHERE o.cust_id = c.id) FROM customers c`) often forces a nested-loop lookup for every outer row if the optimizer cannot unnest it, turning a single hash aggregation into thousands of index probes.
- **Go Deeper:** Replacing multiple correlated subqueries in `SELECT` with a single `LEFT JOIN` against a pre-aggregated CTE (`GROUP BY cust_id`) scans `orders` once instead of once per metric per customer.
- **Likely Follow-Up:** When *can* a correlated subquery in `SELECT` be fast? *Answer:* When the outer query returns very few rows (e.g., `LIMIT 10`) and the inner query hits a covering index.
- **Common Trap:** Writing 4 separate correlated subqueries in `SELECT` to fetch 4 columns from the same child table instead of one `JOIN`.
</details>

<details>
<summary>7. [Advanced] Can you use a correlated subquery inside an `UPDATE` or `DELETE` statement? Give an example.</summary>

- **Concise Answer (2–5 sentences):** Yes—standard SQL supports correlated subqueries in `UPDATE` (`SET` and `WHERE`) and `DELETE` (`WHERE`). For example, `DELETE FROM customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.cust_id = c.id);`.
- **Go Deeper:** **MySQL Gotcha:** MySQL throws error `1093 (You can't specify target table for update in FROM clause)` if you directly subquery the *same* table being updated/deleted; you must either use `JOIN` syntax (`UPDATE t JOIN ...`) or wrap the subquery in an extra derived table. PostgreSQL allows direct self-referencing subqueries in `UPDATE`/`DELETE`.
- **Likely Follow-Up:** How do you update a column from another table portably? *Answer:* `UPDATE ... SET col = (SELECT ...)` (standard), `UPDATE ... FROM ...` (PostgreSQL), or `UPDATE t1 JOIN t2 ...` (MySQL).
- **Common Trap:** Writing `UPDATE employees SET salary = ... WHERE id IN (SELECT id FROM employees ...)` in MySQL without realizing error 1093.
</details>

<details>
<summary>8. [Advanced] What is subquery decorrelation (unnesting), and when can it fail?</summary>

- **Concise Answer (2–5 sentences):** Subquery decorrelation is an optimizer transformation that rewrites a correlated subquery into a set-based `JOIN`, `SEMI JOIN`, or `ANTI JOIN` so it can use Hash or Merge strategies. It can fail when the subquery contains `LIMIT`/`OFFSET`, `UNION`, volatile functions (`RANDOM()`), or complex `OR` predicates linking outer and inner columns.
- **Go Deeper:** Checking `EXPLAIN` for a `SubPlan` (PostgreSQL) instead of a `Hash Join` / `Hash Semi Join` reveals that decorrelation did not happen and the engine is executing the subquery per outer row.
- **Likely Follow-Up:** How do you fix a `SubPlan` bottleneck in `EXPLAIN`? *Answer:* Manually rewrite the query using a CTE + `GROUP BY` + `JOIN`, or a window function.
- **Common Trap:** Assuming the optimizer will always magically unnest every correlated query.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given `products(id, category_id, price)`, write a query to find all products whose price is strictly greater than the average price of their *own* category, using (a) a correlated subquery and (b) a window function.
**Solution:**
```sql
-- (a) Correlated subquery
SELECT p.id, p.category_id, p.price
FROM products p
WHERE p.price > (
    SELECT AVG(p2.price)
    FROM products p2
    WHERE p2.category_id = p.category_id
);

-- (b) Window function (single scan)
WITH ranked AS (
    SELECT id, category_id, price, AVG(price) OVER (PARTITION BY category_id) AS cat_avg
    FROM products
)
SELECT id, category_id, price
FROM ranked
WHERE price > cat_avg;
```

**Problem 2:** Why does `SELECT * FROM customers WHERE id NOT IN (SELECT customer_id FROM orders)` return 0 rows if `orders.customer_id` has a single `NULL`?
**Solution:** `id NOT IN (1, 2, NULL)` expands to `id != 1 AND id != 2 AND id != NULL`. Since `id != NULL` is `UNKNOWN`, the entire `AND` expression can never be `TRUE` (it is either `FALSE` or `UNKNOWN`), so `WHERE` rejects all rows. Use `NOT EXISTS` instead.

## 14. Further Reading
- [PostgreSQL Documentation: Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
- [MySQL 8.4 Reference Manual: Subqueries](https://dev.mysql.com/doc/refman/8.4/en/subqueries.html)

---
**Navigation:** [Previous: Aggregation, GROUP BY, and HAVING](./02-aggregation-group-by-having.md) | [Module Index](./README.md) | [Next: Set Operations](./04-set-operations.md)
