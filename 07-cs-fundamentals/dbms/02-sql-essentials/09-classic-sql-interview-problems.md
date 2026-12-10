# Classic SQL Interview Problems (Nth Highest Salary, Duplicates, Gaps, Top-N Per Group)

> **Summary:** Most SQL coding interviews test a core set of relational patterns—ranking/Nth-highest values, duplicate detection and removal, top-N per group, and gaps-and-islands—best solved cleanly using CTEs and window functions.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [01: Joins](./01-joins-explained.md), [02: Aggregation](./02-aggregation-group-by-having.md), [07: NULLs & 3VL](./07-nulls-and-three-valued-logic.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
Classic SQL interview problems are recurring analytical and data-cleaning patterns that test whether you can think in **sets and partitions** rather than loops. The four flagship patterns are:
1. **Nth Highest Salary** (handling ties & missing Nth rank)
2. **Finding & Deleting Duplicate Rows**
3. **Top-N Per Group** (e.g., top 3 earners per department)
4. **Gaps and Islands** (finding missing IDs or consecutive streaks/sessions)

## 2. Why It Exists
Anyone can write `SELECT * FROM users WHERE id = 1`. Interviewers use these four patterns to evaluate whether you understand **window functions** (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`/`LEAD`), **self-joins**, **CTEs**, **`NULL` edge cases**, and **single-pass $O(N \log N)$** query design vs $O(N^2)$ correlated subqueries.

## 3. Intuition & Analogy
Think of **window functions** as giving every row a **transparent sticky note** with its rank or neighbor's value *without* collapsing the table like `GROUP BY` does:
- `ROW_NUMBER()`: Unique ticket numbers `1, 2, 3, 4` (breaks ties arbitrarily).
- `RANK()`: Olympic medals `1, 2, 2, 4` (ties share rank, next rank is skipped).
- `DENSE_RANK()`: Tiers `1, 2, 2, 3` (ties share rank, **no gaps**—ideal for "Nth highest salary").
- **Gaps & Islands (`val - ROW_NUMBER()`):** If consecutive numbers `10, 11, 12` are paired with `1, 2, 3`, their difference `val - row_num` is constant (`9, 9, 9`)—that constant identifies an "island"!

## 4. How It Works

```mermaid
flowchart TD
    Q["SQL Problem Type"] --> P1["Nth Highest Value -> DENSE_RANK() OVER (ORDER BY val DESC)"]
    Q --> P2["Find/Delete Duplicates -> GROUP BY HAVING > 1 or ROW_NUMBER() OVER (PARTITION BY key)"]
    Q --> P3["Top-N Per Group -> DENSE_RANK()/ROW_NUMBER() OVER (PARTITION BY grp ORDER BY val DESC)"]
    Q --> P4["Gaps & Islands -> LAG()/LEAD() for gaps; (seq - ROW_NUMBER()) for consecutive islands"]
```

### Pattern 1: Nth Highest Salary (`N = 3`)
```sql
WITH ranked AS (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT MAX(salary) AS third_highest_salary
FROM ranked
WHERE rnk = 3;
```
*(Wrapping in `MAX(salary)` guarantees a single `NULL` row if fewer than 3 distinct salaries exist, instead of 0 rows.)*

### Pattern 2: Delete Duplicate Emails (Keep Lowest `id`)
```sql
-- PostgreSQL / Standard CTE approach:
WITH dupes AS (
    SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id ASC) AS rn
    FROM users
)
DELETE FROM users
WHERE id IN (SELECT id FROM dupes WHERE rn > 1);
```

### Pattern 3: Top 3 Salaries Per Department
```sql
WITH ranked AS (
    SELECT dept_id, emp_name, salary,
           DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT dept_id, emp_name, salary
FROM ranked
WHERE rnk <= 3;
```

### Pattern 4: Gaps and Islands (Consecutive Login Days)
```sql
WITH numbered AS (
    SELECT user_id, login_date,
           login_date - (ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date))::INT AS grp
    FROM (SELECT DISTINCT user_id, login_date FROM logins) d
)
SELECT user_id, MIN(login_date) AS streak_start, MAX(login_date) AS streak_end, COUNT(*) AS days
FROM numbered
GROUP BY user_id, grp;
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Window Function** | Function computing across a set of table rows related to the current row (`OVER (...)`) without collapsing rows. |
| **`PARTITION BY`** | Divides rows into independent groups for a window function (similar to `GROUP BY`, without collapsing). |
| **`ROW_NUMBER()`** | Assigns sequential integers `1, 2, 3...` within each partition; ties get distinct numbers. |
| **`RANK()`** | Assigns `1, 2, 2, 4...` (leaves gaps after ties). |
| **`DENSE_RANK()`** | Assigns `1, 2, 2, 3...` (no gaps after ties). |
| **`LAG()` / `LEAD()`** | Accesses a column value from the previous (`LAG`) or next (`LEAD`) row in the window without a self-join. |

## 6. Worked Example / Numerical
Given `Scores(id, val)` = `[(1, 100), (2, 90), (3, 90), (4, 80)]`:
| `id` | `val` | `ROW_NUMBER()` | `RANK()` | `DENSE_RANK()` |
| :-: | :-: | :-: | :-: | :-: |
| 1 | 100 | 1 | 1 | 1 |
| 2 | 90 | 2 | 2 | 2 |
| 3 | 90 | 3 | 2 | 2 |
| 4 | 80 | 4 | 4 | **3** |

- **3rd highest distinct score:** `DENSE_RANK() = 3` gives `80`. `RANK() = 3` gives **nothing**! `LIMIT 1 OFFSET 2` gives `90` (wrong!).

## 7. Advantages, Disadvantages & Trade-Offs
- **Window Functions vs Correlated Subqueries:** Window functions sort/scan the table once ($O(N \log N)$), whereas correlated subqueries (`WHERE (SELECT COUNT(DISTINCT s2.val) ...) = N - 1`) can degrade to $O(N^2)$.
- **Window Functions vs `LIMIT/OFFSET`:** `LIMIT 1 OFFSET N-1` fails on duplicate salaries and cannot do Top-N *per group* in a single flat query.
- **Deduplicating Large Tables:** Deleting 90% of rows via `DELETE` causes massive WAL/undo bloat; for huge tables, `CREATE TABLE new_t AS SELECT ...` + table swap is often faster.

## 8. Comparison Table
| Problem | Best Idiomatic Tool | Alternative | Classic Pitfall |
| :--- | :--- | :--- | :--- |
| **Nth Highest Salary** | `DENSE_RANK() OVER (ORDER BY sal DESC)` | `SELECT DISTINCT sal ... LIMIT 1 OFFSET N-1` | Using `LIMIT/OFFSET` without `DISTINCT` |
| **Find Duplicates** | `GROUP BY col HAVING COUNT(*) > 1` | `ROW_NUMBER() OVER (PARTITION BY col)` | Using `COUNT(*)` without `GROUP BY` |
| **Top-N Per Group** | `ROW_NUMBER()` or `DENSE_RANK()` + `PARTITION BY` | `LATERAL` join (fast with index!) | Trying to use `GROUP BY` + `LIMIT` |
| **Gaps (Missing IDs)** | `LEAD(id) OVER (ORDER BY id)` | `generate_series` + `LEFT JOIN` | Scanning `1..MAX(id)` when `MAX` is huge |
| **Islands (Streaks)** | `val - ROW_NUMBER() OVER (ORDER BY val)` | Recursive CTE | Forgetting to deduplicate dates first |

## 9. Real-World Usage
- **PostgreSQL `LATERAL` Join for Top-N Per Group:** When a table has 100M rows and an index on `(dept_id, salary DESC)`, `SELECT d.*, e.* FROM departments d CROSS JOIN LATERAL (SELECT * FROM employees e WHERE e.dept_id = d.id ORDER BY e.salary DESC LIMIT 3) e;` can do 100 fast index seeks instead of sorting all 100M rows!
- **MySQL 8.0+:** Finally added CTEs (`WITH`) and window functions (`ROW_NUMBER`, `DENSE_RANK`, `LAG`, `LEAD`), making all these patterns portable across PostgreSQL, MySQL 8+, SQLite 3.25+, and SQL Server.

## 10. Common Misconceptions
1. **"`WHERE ROW_NUMBER() OVER (...) <= 3` works directly."** — False! Window functions are evaluated *after* `WHERE`, `GROUP BY`, and `HAVING` (during the `SELECT` phase). You must wrap the window function in a CTE or subquery and filter in the outer `WHERE`.
2. **"`RANK()` and `DENSE_RANK()` are interchangeable for Nth highest."** — False! With ties, `RANK()` skips numbers, so `RANK() = 3` may not exist.
3. **"In Islands (`date - ROW_NUMBER()`), duplicate dates don't matter."** — False! Duplicate dates increment `ROW_NUMBER()` without incrementing `date`, breaking the constant difference. Always deduplicate `(user_id, login_date)` first!

## 11. Quick Revision
- **Execution Order:** `FROM` -> `JOIN` -> `WHERE` -> `GROUP BY` -> `HAVING` -> **Window Functions / `SELECT`** -> `DISTINCT` -> `ORDER BY` -> `LIMIT`.
- **Nth Highest:** `DENSE_RANK()` in a CTE + `MAX(salary)` if `NULL` is required on missing rank.
- **Duplicates:** `GROUP BY ... HAVING COUNT(*) > 1` to find; `ROW_NUMBER() OVER (PARTITION BY ...)` to delete.
- **Top-N Per Group:** `PARTITION BY group_col ORDER BY metric DESC` in a CTE, filter `rn <= N` outside.
- **Gaps & Islands:** `LEAD()`/`LAG()` for gaps; `seq - ROW_NUMBER()` for consecutive islands.
- **1-Minute Spoken Interview Answer:** "Most classic SQL interview problems—Nth highest salary, deduplication, top-N per group, and gaps-and-islands—are cleanly solved in $O(N \log N)$ using CTEs and window functions. For Nth highest salary, `DENSE_RANK()` handles ties without skipping ranks, unlike `RANK()` or `LIMIT/OFFSET`. For top-N per group and duplicate removal, we partition by the group or key using `ROW_NUMBER()` or `DENSE_RANK()` inside a CTE and filter in the outer `WHERE`—since window functions run after `WHERE`. For gaps and islands, `LEAD()`/`LAG()` spots missing values, while `value - ROW_NUMBER()` groups consecutive streaks into constant-keyed islands."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why can't you filter a window function directly inside a `WHERE` clause?</summary>

- **Concise Answer (2–5 sentences):** In SQL's logical execution order, `WHERE` runs before `GROUP BY`, `HAVING`, and `SELECT` (where window functions are evaluated). Because the window values don't exist yet during `WHERE`, you must compute them in a CTE or subquery and filter them in the outer `WHERE`.
- **Go Deeper:** Some engines (Snowflake, DuckDB, BigQuery) added a non-standard `QUALIFY` clause specifically to filter window functions without a CTE, though PostgreSQL and MySQL still require a CTE/subquery.
- **Likely Follow-Up:** Can you use a window function in `ORDER BY`? *Answer:* Yes, `ORDER BY` runs *after* `SELECT`.
- **Common Trap:** Writing `WHERE DENSE_RANK() OVER (...) = 2` in PostgreSQL or MySQL and hitting a syntax/runtime error.
</details>

<details>
<summary>2. [Basic] Compare `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()`.</summary>

- **Concise Answer (2–5 sentences):** For values `[100, 90, 90, 80]`, `ROW_NUMBER()` produces `[1, 2, 3, 4]` (arbitrary tie-breaking), `RANK()` produces `[1, 2, 2, 4]` (ties share rank, next rank skipped), and `DENSE_RANK()` produces `[1, 2, 2, 3]` (ties share rank, no gaps).
- **Go Deeper:** Use `DENSE_RANK()` for "Nth highest value", `ROW_NUMBER()` for exact top-K rows or deduplication, and `RANK()` for competition standings.
- **Likely Follow-Up:** How do you make `ROW_NUMBER()` deterministic on ties? *Answer:* Add a unique tie-breaker like `id` to `ORDER BY salary DESC, id ASC`.
- **Common Trap:** Using `ROW_NUMBER()` for "Top 3 salaries" when the business wants all employees tied for 3rd place.
</details>

<details>
<summary>3. [Basic] How do you find and delete duplicate rows in a table?</summary>

- **Concise Answer (2–5 sentences):** To *find* duplicates, use `SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1`. To *delete* duplicates while keeping one row (e.g., lowest `id`), use `ROW_NUMBER() OVER (PARTITION BY email ORDER BY id ASC)` in a CTE and delete where `rn > 1` (or self-join `DELETE u1 FROM users u1 JOIN users u2 ON u1.email = u2.email AND u1.id > u2.id`).
- **Go Deeper:** Note that MySQL forbids referencing the target table directly inside a `DELETE ... WHERE id IN (SELECT ... FROM users)` subquery unless wrapped in a derived table or joined.
- **Likely Follow-Up:** How do you prevent duplicates permanently afterward? *Answer:* Add `ALTER TABLE users ADD CONSTRAINT uq_email UNIQUE (email)`.
- **Common Trap:** Deleting *all* copies of a duplicate instead of keeping one!
</details>

<details>
<summary>4. [Intermediate] How do you write a query for 2nd Highest Salary that works even if the table has 0 or 1 rows?</summary>

- **Concise Answer (2–5 sentences):** Wrap the result in `MAX(...)` (or `SELECT (SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1) AS second_highest`). `MAX` returns `NULL` when no row has `rnk = 2`, whereas a bare `SELECT` returns an empty result set.
- **Go Deeper:** Many SQL coding platforms explicitly test the 1-row table case and expect a single row containing `NULL`, not 0 rows.
- **Likely Follow-Up:** How would you generalize it to the Nth highest salary? *Answer:* Replace `WHERE rnk = 2` with `WHERE rnk = N` using `DENSE_RANK()`.
- **Common Trap:** Returning 0 rows instead of `NULL` when there is no 2nd highest salary.
</details>

<details>
<summary>5. [Intermediate] How do you find employees who earn more than their manager?</summary>

- **Concise Answer (2–5 sentences):** Use a self-join matching each employee's `manager_id` to the manager's `id`, and filter where the employee's salary is greater: `SELECT e.name FROM employees e JOIN employees m ON e.manager_id = m.id WHERE e.salary > m.salary`.
- **Go Deeper:** An `INNER JOIN` is correct here because employees with `manager_id IS NULL` (like the CEO) have no manager to earn more than.
- **Likely Follow-Up:** What if we want employees who earn more than the *average* salary of their department? *Answer:* Either join with a `GROUP BY dept_id` CTE or use `AVG(salary) OVER (PARTITION BY dept_id)` in a CTE.
- **Common Trap:** Joining `e.id = m.manager_id` (backwards!).
</details>

<details>
<summary>6. [Intermediate] Explain the "Gaps and Islands" `val - ROW_NUMBER()` trick.</summary>

- **Concise Answer (2–5 sentences):** When integers (or dates) increase by 1 per step, subtracting `ROW_NUMBER()` (which also increases by 1 per step) yields a constant value for every consecutive run. Whenever there is a gap in `val`, `val` jumps by more than 1 while `ROW_NUMBER()` only increases by 1, shifting the difference to a new constant for the next "island."
- **Go Deeper:** Grouping by `(user_id, grp)` then lets you compute `MIN(date)`, `MAX(date)`, and `COUNT(*)` for every streak in a single pass.
- **Likely Follow-Up:** How do you find only the *longest* streak? *Answer:* Order the grouped result by `COUNT(*) DESC LIMIT 1` (or `DENSE_RANK()` for ties).
- **Common Trap:** Forgetting to deduplicate dates before applying `ROW_NUMBER()`.
</details>

<details>
<summary>7. [Advanced] When is a `LATERAL` join faster than `ROW_NUMBER() OVER (PARTITION BY ...)` for Top-N Per Group?</summary>

- **Concise Answer (2–5 sentences):** When you have a relatively small parent table (e.g., 500 departments) and a massive child table (e.g., 100M employees) with a composite index on `(dept_id, salary DESC)`. `ROW_NUMBER()` scans and sorts all 100M rows, whereas `CROSS JOIN LATERAL (... ORDER BY salary DESC LIMIT 3)` performs 500 tiny index seeks touching only 1,500 rows.
- **Go Deeper:** In MySQL 8.0.14+, `LATERAL` derived tables work similarly; in PostgreSQL, `LATERAL` is idiomatic for top-N per group on indexed tables.
- **Likely Follow-Up:** When is `ROW_NUMBER()` better than `LATERAL`? *Answer:* When there is no supporting index or when you are already scanning most of the child table.
- **Common Trap:** Assuming window functions are always the fastest way to compute Top-N per group.
</details>

<details>
<summary>8. [Advanced] How do you compute a 7-day rolling sum of daily revenue, even if some days have no orders?</summary>

- **Concise Answer (2–5 sentences):** First aggregate revenue by day, then either use a `RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW` window frame (supported in PostgreSQL/MySQL 8+) or generate a complete calendar spine with `generate_series` + `LEFT JOIN` + `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`.
- **Go Deeper:** Using `ROWS BETWEEN 6 PRECEDING` without a calendar spine is a classic bug: if 3 days had no sales, `6 PRECEDING` reaches back 9 calendar days! `RANGE BETWEEN INTERVAL '6 days' PRECEDING` handles missing days automatically.
- **Likely Follow-Up:** Why does `RANGE` need an `ORDER BY` on a date/numeric column? *Answer:* Because `INTERVAL '6 days'` is a value offset, not a physical row offset.
- **Common Trap:** Confusing `ROWS BETWEEN` (physical row count) with `RANGE BETWEEN` (logical value range).
</details>

## 13. Practice Problems with Solutions
**Problem 1 (Consecutive Numbers):** Given `Logs(id, num)` with sequential `id`s, find all `num`s that appear at least 3 times consecutively.
- **Solution:**
```sql
WITH cte AS (
    SELECT num,
           LAG(num, 1) OVER (ORDER BY id) AS prev1,
           LAG(num, 2) OVER (ORDER BY id) AS prev2
    FROM Logs
)
SELECT DISTINCT num AS ConsecutiveNums
FROM cte
WHERE num = prev1 AND num = prev2;
```

**Problem 2 (Missing IDs / Gaps):** Given `Items(id)` with `id`s `[1, 2, 4, 7]`, list the gap ranges `(gap_start, gap_end)`.
- **Solution:**
```sql
WITH cte AS (
    SELECT id, LEAD(id) OVER (ORDER BY id) AS next_id
    FROM Items
)
SELECT id + 1 AS gap_start, next_id - 1 AS gap_end
FROM cte
WHERE next_id - id > 1;
-- Returns: (3, 3) and (5, 6)
```

## 14. Further Reading
- [PostgreSQL Documentation: Window Functions](https://www.postgresql.org/docs/current/tutorial-window.html)
- [PostgreSQL Documentation: `WITH` Queries (CTEs)](https://www.postgresql.org/docs/current/queries-with.html)

---
**Navigation:** [Previous: Stored Procedures, Functions, Triggers & Cursors](./08-stored-procedures-functions-triggers-cursors.md) | [Module Index](./README.md) | [Next: —](.)
