# Aggregation, `GROUP BY`, and `HAVING`

> **Summary:** Aggregation collapses multiple rows into summary values (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`), while `GROUP BY` partitions rows into buckets and `HAVING` filters those buckets after aggregation.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [01: Joins Explained](./01-joins-explained.md) |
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
- **Aggregate Functions:** Compute a single scalar from a multiset of values: `COUNT(*)`, `COUNT(col)`, `COUNT(DISTINCT col)`, `SUM(col)`, `AVG(col)`, `MIN(col)`, `MAX(col)`.
- **`GROUP BY`:** Partitions input rows into groups sharing identical values for the grouping expressions, producing one summary row per group.
- **`HAVING`:** Filters *groups* after `GROUP BY` and aggregate functions have been evaluated (unlike `WHERE`, which filters individual rows *before* grouping).

## 2. Why It Exists
Raw transactional tables store individual events (orders, clicks, payments). Analytics, reporting, and business rules ("departments with average salary > 100k", "customers with >= 3 orders") require summarizing rows by category and filtering on those summaries.

## 3. Intuition & Analogy
Imagine sorting a deck of receipts by **Department** into separate baskets:
1. **`WHERE`**: Before putting receipts into baskets, throw away any receipt from last year.
2. **`GROUP BY dept`**: Put remaining receipts into one basket per department.
3. **Aggregates (`SUM`, `COUNT`)**: Calculate the total and receipt count for each basket.
4. **`HAVING total > 5000`**: Keep only the baskets whose total exceeds \$5,000.

## 4. How It Works
Understanding SQL's **logical query execution order** explains why `WHERE` cannot reference aggregates and why `SELECT` aliases cannot be used in `WHERE` (or `HAVING` in standard SQL):

```mermaid
flowchart LR
    A["1. FROM / JOIN"] --> B["2. WHERE (row filter)"]
    B --> C["3. GROUP BY (bucket rows)"]
    C --> D["4. Aggregates + HAVING (group filter)"]
    D --> E["5. SELECT (expressions & aliases)"]
    E --> F["6. DISTINCT"]
    F --> G["7. ORDER BY"]
    G --> H["8. LIMIT / OFFSET"]
```

Under the hood, the engine executes `GROUP BY` using either **Hash Aggregation** (builds an in-memory hash table keyed by group columns—fast, unsorted) or **Group/Sort Aggregation** (sorts or scans an index in group order and streams aggregates with $O(1)$ extra memory).

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Aggregate Function** | A function taking a set/multiset of rows and returning a single value per group. |
| **Grouping Key** | The column(s) or expression(s) listed in `GROUP BY`. |
| **Logical Execution Order** | The conceptual order in which SQL clauses take effect (`FROM` -> `WHERE` -> `GROUP BY` -> `HAVING` -> `SELECT` -> `ORDER BY` -> `LIMIT`). |
| **`COUNT(*)` vs `COUNT(col)`** | `COUNT(*)` counts all rows including `NULL`s; `COUNT(col)` counts only rows where `col IS NOT NULL`. |
| **Functional Dependency in `GROUP BY`** | Standard SQL allows selecting a non-grouped column only if it is functionally dependent on the `GROUP BY` primary key. |
| **`GROUPING SETS` / `ROLLUP` / `CUBE`** | SQL extensions that compute multiple `GROUP BY` levels (e.g., subtotals + grand total) in one scan. |

## 6. Worked Example / Numerical
Given table **`sales`**:

| sale_id | region | category | amount |
| :---: | :--- | :--- | :---: |
| 1 | East | Books | 100 |
| 2 | East | Books | 200 |
| 3 | East | Music | NULL |
| 4 | West | Books | 50 |
| 5 | West | Music | 300 |

Run:
```sql
SELECT
    region,
    COUNT(*)      AS total_rows,
    COUNT(amount) AS non_null_amounts,
    SUM(amount)   AS total_sales,
    AVG(amount)   AS avg_sales
FROM sales
WHERE category IN ('Books', 'Music')
GROUP BY region
HAVING COUNT(*) >= 2 AND SUM(amount) > 250
ORDER BY total_sales DESC;
```

**Step-by-step trace:**
1. **`WHERE`**: All 5 rows match.
2. **`GROUP BY region`**:
   - `East`: rows `{1 (100), 2 (200), 3 (NULL)}`
   - `West`: rows `{4 (50), 5 (300)}`
3. **Aggregates:**
   - `East`: `total_rows = 3`, `non_null_amounts = 2`, `total_sales = 300`, `avg_sales = (100 + 200) / 2 = 150` *(NOT 300/3!)*
   - `West`: `total_rows = 2`, `non_null_amounts = 2`, `total_sales = 350`, `avg_sales = 175`
4. **`HAVING`**: Both groups have `COUNT(*) >= 2` and `SUM(amount) > 250`.
5. **`ORDER BY total_sales DESC`**: `West` first, then `East`.

| region | total_rows | non_null_amounts | total_sales | avg_sales |
| :--- | :---: | :---: | :---: | :---: |
| West | 2 | 2 | 350 | 175 |
| East | 3 | 2 | 300 | 150 |

## 7. Advantages, Disadvantages & Trade-Offs
- **`WHERE` vs `HAVING` Performance:** Filtering non-aggregate conditions in `WHERE` shrinks the dataset *before* grouping/hashing. Putting a non-aggregate condition like `HAVING region = 'East'` forces the engine to group all regions first and discard them afterward.
- **Hash Aggregation vs Sort Aggregation:** Hash Aggregation is faster ($O(N)$) when the number of distinct groups fits in memory, but spills to disk if cardinality is huge; Sort Aggregation leverages existing B+ tree indexes to stream results with minimal RAM.
- **SQL `ONLY_FULL_GROUP_BY`:** Strict SQL mode rejects `SELECT region, category, SUM(amount) FROM sales GROUP BY region` because `category` is ambiguous per `region`. Legacy MySQL without `ONLY_FULL_GROUP_BY` silently picked an arbitrary value, causing subtle data bugs.

## 8. Comparison Table

| Feature | `WHERE` | `HAVING` |
| :--- | :--- | :--- |
| **Execution Stage** | Before `GROUP BY` | After `GROUP BY` and aggregates |
| **Operates On** | Individual rows | Grouped buckets |
| **Aggregate Functions Allowed?** | No | Yes |
| **Can Filter Non-Grouped Columns?** | Yes (any table column) | Only if grouped or inside an aggregate |
| **Performance Tip** | Put row-level filters here to reduce group work | Reserve strictly for aggregate conditions |

## 9. Real-World Usage
- **Cohort & Funnel Analytics:** Grouping users by `signup_month` and counting conversions.
- **Fraud & Anomaly Detection:** `GROUP BY user_id HAVING COUNT(*) > 10` within a 1-minute window.
- **Duplicate Detection:** `GROUP BY email HAVING COUNT(*) > 1` to find duplicate accounts.
- **Conditional Aggregation (Pivot Pattern):** `SUM(CASE WHEN status = 'paid' THEN amount ELSE 0 END)` to compute multiple metrics in a single table scan.

## 10. Common Misconceptions
1. **"`AVG(col)` divides by total rows, treating `NULL` as `0`."** False! All standard aggregates except `COUNT(*)` ignore `NULL`s. `AVG(col)` divides `SUM(col)` by `COUNT(col)`.
2. **"`COUNT(*)` is slower than `COUNT(1)`."** False in modern optimizers (PostgreSQL, MySQL InnoDB, SQL Server)—both compile to the exact same row-counting plan. `COUNT(nullable_col)` is different because it must check each row for `NULL`.
3. **"A query with an aggregate and no `GROUP BY` returns 0 rows on an empty table."** False! `SELECT COUNT(*) FROM empty_table` returns `1 row` (`0`), and `SELECT SUM(amount) FROM empty_table` returns `1 row` (`NULL`). Adding `GROUP BY` makes an empty table return `0 rows`.

## 11. Quick Revision
- Logical order: `FROM` -> `JOIN` -> `WHERE` -> `GROUP BY` -> `HAVING` -> `SELECT` -> `DISTINCT` -> `ORDER BY` -> `LIMIT`.
- `WHERE` filters **rows** before grouping; `HAVING` filters **groups** after aggregation.
- Every non-aggregated column in `SELECT` must appear in `GROUP BY` (or be functionally dependent on it).
- `COUNT(*)` counts `NULL`s; `COUNT(col)`, `SUM`, `AVG`, `MIN`, `MAX` ignore `NULL`s.
- `GROUP BY` treats all `NULL`s in the grouping column as **equal** (forming one `NULL` group).
- **1-Minute Spoken Interview Answer:** "`GROUP BY` partitions rows into buckets based on shared column values so aggregate functions like `COUNT`, `SUM`, and `AVG` can summarize each bucket. In SQL's logical execution order, `WHERE` runs before `GROUP BY` to filter individual rows, whereas `HAVING` runs after `GROUP BY` to filter the aggregated groups. Two key rules to remember are that aggregates other than `COUNT(*)` ignore `NULL`s—so `AVG` only divides by non-null values—and `GROUP BY` groups all `NULL` keys together into a single bucket."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between `WHERE` and `HAVING`?</summary>

- **Concise Answer (2–5 sentences):** `WHERE` filters individual rows *before* `GROUP BY` and cannot reference aggregate functions. `HAVING` filters groups *after* `GROUP BY` and aggregation have been computed, so it can reference conditions like `HAVING COUNT(*) > 5`.
- **Go Deeper:** Even if a query has no `GROUP BY`, `HAVING` still works on the single implicit group (e.g., `SELECT SUM(x) FROM t HAVING SUM(x) > 10`), though `WHERE` should always be used for row-level predicates so the engine filters early.
- **Likely Follow-Up:** Can you put `WHERE` and `HAVING` in the same query? *Answer:* Yes—`WHERE` narrows the rows first, `GROUP BY` buckets them, and `HAVING` filters the buckets.
- **Common Trap:** Putting a non-aggregate filter like `HAVING status = 'active'` instead of `WHERE status = 'active'`, which wastes CPU/memory grouping inactive rows.
</details>

<details>
<summary>2. [Basic] What is the difference between `COUNT(*)`, `COUNT(1)`, and `COUNT(col)`?</summary>

- **Concise Answer (2–5 sentences):** `COUNT(*)` and `COUNT(1)` both count all rows in the group, including rows where every column is `NULL`, and modern optimizers treat them identically. `COUNT(col)` counts only rows where `col IS NOT NULL`.
- **Go Deeper:** `COUNT(DISTINCT col)` counts unique non-null values in `col`, which requires a hash/sort deduplication step and is more expensive.
- **Likely Follow-Up:** What does `SELECT COUNT(*) FROM empty_table` return? *Answer:* `0` (1 row). What does `SELECT SUM(col) FROM empty_table` return? *Answer:* `NULL` (1 row).
- **Common Trap:** Claiming `COUNT(1)` is faster than `COUNT(*)` because it "doesn't read all columns"—optimizers rewrite `COUNT(*)` without materializing column values.
</details>

<details>
<summary>3. [Intermediate] How does `GROUP BY` handle `NULL` values?</summary>

- **Concise Answer (2–5 sentences):** Although `NULL = NULL` evaluates to `UNKNOWN` in `WHERE` and `ON` clauses, `GROUP BY` (like `DISTINCT`) treats all `NULL`s as equal and places them into a single `NULL` group.
- **Go Deeper:** If a `region` column has 5 rows with `NULL`, `GROUP BY region` produces one row with `region = NULL` and `COUNT(*) = 5`.
- **Likely Follow-Up:** What if you `GROUP BY region` and want to exclude the `NULL` group? *Answer:* Filter `WHERE region IS NOT NULL` before grouping.
- **Common Trap:** Thinking `GROUP BY` drops `NULL` rows or puts each `NULL` into its own separate group.
</details>

<details>
<summary>4. [Intermediate] Why can't you use a `SELECT` column alias in `WHERE` (or standard `HAVING`), even though you can in `ORDER BY`?</summary>

- **Concise Answer (2–5 sentences):** Because of SQL's logical execution order: `WHERE` and `HAVING` are evaluated *before* `SELECT`, so the alias does not exist yet when those clauses run. `ORDER BY` runs *after* `SELECT`, so it can see `SELECT` aliases.
- **Go Deeper:** MySQL and PostgreSQL have minor dialect quirks (MySQL allows `SELECT` aliases in `HAVING` and `GROUP BY` as an extension, whereas PostgreSQL strictly forbids `SELECT` aliases in `WHERE` and `HAVING` per the SQL standard).
- **Likely Follow-Up:** How do you reuse a complex expression from `SELECT` in `WHERE` cleanly? *Answer:* Wrap the query in a CTE (`WITH cte AS (...)`) or subquery.
- **Common Trap:** Writing `SELECT price * qty AS total FROM orders WHERE total > 100` in PostgreSQL and expecting it to work.
</details>

<details>
<summary>5. [Intermediate] What does `ONLY_FULL_GROUP_BY` enforce, and why does it matter?</summary>

- **Concise Answer (2–5 sentences):** `ONLY_FULL_GROUP_BY` enforces the SQL standard rule that every expression in `SELECT`, `HAVING`, or `ORDER BY` must either be in `GROUP BY`, be inside an aggregate function, or be functionally dependent on the `GROUP BY` columns. Without it, a query could return nondeterministic column values from arbitrary rows in each group.
- **Go Deeper:** PostgreSQL enforces this strictly by default. MySQL 5.7+ enabled `ONLY_FULL_GROUP_BY` by default after years of bugs in older versions.
- **Likely Follow-Up:** Is `SELECT u.id, u.name, COUNT(o.id) FROM users u JOIN orders o ON u.id = o.user_id GROUP BY u.id` valid under strict SQL? *Answer:* Yes in PostgreSQL and MySQL 8+, because `u.name` is functionally dependent on `u.id` (the primary key of `users`).
- **Common Trap:** Assuming any non-grouped column is always forbidden even when `GROUP BY` includes the table's primary key.
</details>

<details>
<summary>6. [Intermediate] What is conditional aggregation, and why is it useful?</summary>

- **Concise Answer (2–5 sentences):** Conditional aggregation places a `CASE WHEN ...` (or PostgreSQL `FILTER (WHERE ...)`) inside an aggregate function, such as `SUM(CASE WHEN status = 'failed' THEN 1 ELSE 0 END)`. It lets you compute multiple filtered metrics or pivot a table in a single table scan instead of running multiple queries or self-joins.
- **Go Deeper:** In PostgreSQL, `COUNT(*) FILTER (WHERE status = 'failed')` is cleaner and standard SQL:2003 syntax for the same pattern.
- **Likely Follow-Up:** What happens if you omit `ELSE 0` in `COUNT(CASE WHEN ... THEN 1 END)`? *Answer:* `CASE` defaults to `ELSE NULL`, which `COUNT(...)` ignores—so `COUNT(CASE WHEN cond THEN 1 END)` works, whereas `SUM(CASE WHEN cond THEN amount END)` returns `NULL` if no rows match unless you wrap in `COALESCE(..., 0)`.
- **Common Trap:** Using `COUNT(CASE WHEN cond THEN 1 ELSE 0 END)`—that counts `0` as non-null and counts every row!
</details>

<details>
<summary>7. [Advanced] Compare `GROUP BY` + `HAVING` vs Window Functions (`OVER (PARTITION BY ...)`).</summary>

- **Concise Answer (2–5 sentences):** `GROUP BY` collapses all rows in each group into a single summary row, losing individual row details. Window functions compute aggregates over a `PARTITION BY` frame while preserving every original row.
- **Go Deeper:** Use `GROUP BY` when you want one row per entity (e.g., total sales per department). Use window functions when you need both row-level and group-level data together (e.g., each employee's salary alongside their department's average salary).
- **Likely Follow-Up:** Can a query have both `GROUP BY` and window functions? *Answer:* Yes—window functions evaluate *after* `GROUP BY` and `HAVING`, so you can rank aggregated groups (e.g., `RANK() OVER (ORDER BY SUM(sales) DESC)`).
- **Common Trap:** Trying to select individual row columns alongside `GROUP BY` when a window function is what's actually needed.
</details>

<details>
<summary>8. [Advanced] What are `ROLLUP`, `CUBE`, and `GROUPING SETS`?</summary>

- **Concise Answer (2–5 sentences):** They are `GROUP BY` extensions that compute multiple grouping granularities in a single query. `GROUPING SETS` specifies an explicit list of groupings; `ROLLUP (a, b)` generates `(a, b)`, `(a)`, and `()` (hierarchical subtotals + grand total); `CUBE (a, b)` generates all $2^n$ subsets: `(a, b)`, `(a)`, `(b)`, and `()`.
- **Go Deeper:** The `GROUPING(col)` function returns `1` when `col` is `NULL` due to a subtotal/rollup row and `0` when `col` is a real data value (including a real `NULL` in the data).
- **Likely Follow-Up:** Why use `ROLLUP` instead of `UNION ALL` of separate `GROUP BY` queries? *Answer:* `ROLLUP` reads the base table once instead of scanning it multiple times.
- **Common Trap:** Confusing a subtotal `NULL` with a genuine `NULL` value in the base table without using `GROUPING()`.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given `orders(order_id, customer_id, status, amount)`, write a single query that returns each `customer_id` who has at least 2 `'completed'` orders, along with their total completed spend and total cancelled count.
**Solution:**
```sql
SELECT
    customer_id,
    SUM(CASE WHEN status = 'completed' THEN amount ELSE 0 END) AS completed_spend,
    COUNT(CASE WHEN status = 'cancelled' THEN 1 END) AS cancelled_count
FROM orders
GROUP BY customer_id
HAVING COUNT(CASE WHEN status = 'completed' THEN 1 END) >= 2;
```

**Problem 2:** What does `SELECT AVG(score) FROM (VALUES (10), (20), (NULL)) AS t(score);` return?
**Solution:** `15` (because `AVG` ignores `NULL` and computes $(10 + 20) / 2 = 15$, not $30 / 3 = 10$).

## 14. Further Reading
- [PostgreSQL Documentation: Aggregate Functions & GROUP BY](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP)
- [MySQL 8.4 Reference Manual: GROUP BY Handling](https://dev.mysql.com/doc/refman/8.4/en/group-by-handling.html)

---
**Navigation:** [Previous: Joins Explained](./01-joins-explained.md) | [Module Index](./README.md) | [Next: Subqueries and Correlated Subqueries](./03-subqueries-and-correlated-subqueries.md)
