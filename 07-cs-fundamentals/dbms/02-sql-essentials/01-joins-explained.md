# Joins Explained (Inner, Outer, Cross, Self, Natural, Semi/Anti)

> **Summary:** A SQL `JOIN` combines rows from two or more relations based on a matching predicate (or Cartesian pairing), enabling normalized tables to be reconstructed into unified query results.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [00: SQL Command Categories](./00-sql-command-categories.md), [Module 01: ER & Relational Model](../01-er-and-relational-model/README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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
A **join** is a relational operation that pairs tuples from two tables (a left input and a right input) when a join condition evaluates to `TRUE` (or unconditionally in a `CROSS JOIN`).
The main join forms in SQL are:
- **`INNER JOIN`**: Returns only matching pairs.
- **`LEFT [OUTER] JOIN`**: Returns all left rows plus matching right rows (`NULL`-padded if no match).
- **`RIGHT [OUTER] JOIN`**: Returns all right rows plus matching left rows (`NULL`-padded if no match).
- **`FULL [OUTER] JOIN`**: Returns all rows from both sides, `NULL`-padded where unmatched.
- **`CROSS JOIN`**: Cartesian product ($|A| \times |B|$ rows).
- **`SELF JOIN`**: A table joined to itself using aliases (e.g., employee–manager hierarchies).
- **`NATURAL JOIN`**: Implicitly joins on all identically named columns (discouraged in production).
- **Semi-Join / Anti-Join**: Logical patterns (`EXISTS` / `NOT EXISTS`, `LEFT JOIN ... WHERE right.key IS NULL`) that test for existence or non-existence without duplicating left rows.

## 2. Why It Exists
Normalization splits entities into separate tables (`users`, `orders`, `products`) to eliminate redundancy and update anomalies. Joins reassemble these normalized relations on demand at query time using primary/foreign keys.

## 3. Intuition & Analogy
Imagine two guest lists at a conference: **List A (Registered)** and **List B (Checked In)**:
- **`INNER JOIN`**: People on *both* lists.
- **`LEFT JOIN`**: Everyone Registered, with check-in details if they arrived (blank/`NULL` if no-show).
- **`FULL OUTER JOIN`**: Everyone Registered *and* everyone Checked In (including walk-ins not on List A).
- **`CROSS JOIN`**: Every possible pair `(Person from A, Person from B)`—like pairing every shirt with every pair of pants.
- **Anti-Join**: People on List A who are *not* on List B (the no-shows).

## 4. How It Works
Logically, SQL evaluates `FROM A JOIN B ON condition` as:
1. Form pairs `(a, b)` from `A` and `B`.
2. Evaluate the `ON` predicate for each pair (`TRUE`, `FALSE`, or `UNKNOWN`).
3. For `INNER JOIN`, keep only pairs where `ON` is `TRUE`.
4. For `LEFT OUTER JOIN`, keep all `TRUE` pairs, and for any `a` with zero `TRUE` matches, emit `(a, NULL, ..., NULL)`.
5. Apply `WHERE` *after* the outer join completes.

```mermaid
flowchart LR
    A["Left Table A"] --> J["Join Engine: Nested Loop / Hash / Merge"]
    B["Right Table B"] --> J
    J --> M{"ON Predicate TRUE?"}
    M -- "Yes" --> OUT1["Emit (a, b)"]
    M -- "No (INNER)" --> DROP["Discard"]
    M -- "No match for a (LEFT)" --> OUT2["Emit (a, NULLs)"]
    OUT1 --> W["Apply WHERE Filter"]
    OUT2 --> W
```

*(Physical execution uses Nested Loop Join, Hash Join, or Sort-Merge Join chosen by the query optimizer.)*

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Equi-Join** | A join whose `ON` predicate uses equality (`=`), the most common join type. |
| **Theta Join** | A general join using any comparison operator (`<`, `<=`, `>`, `BETWEEN`, `!=`). |
| **Cartesian Product** | Every combination of rows from two tables ($|A| \times |B|$ rows), produced by `CROSS JOIN`. |
| **NULL-Padding** | Filling unmatched columns of the optional side in an outer join with `NULL`. |
| **Semi-Join** | Returns rows from `A` that have at least one match in `B`, without duplicating `A` rows. |
| **Anti-Join** | Returns rows from `A` that have zero matches in `B`. |
| **Join Cardinality** | Multiplicity of matches (1:1, 1:N, M:N); an M:N join multiplies row counts. |

## 6. Worked Example / Numerical
Given two tables:

**`employees`**

| emp_id | name | dept_id |
| :---: | :--- | :---: |
| 1 | Asha | 10 |
| 2 | Ravi | 20 |
| 3 | Maya | NULL |

**`departments`**

| dept_id | dept_name |
| :---: | :--- |
| 10 | Engineering |
| 30 | Finance |

1. **`INNER JOIN` (`e.dept_id = d.dept_id`) -> 1 row:**
   `(1, Asha, 10, Engineering)` — Ravi (`20`), Maya (`NULL`), and Finance (`30`) have no match.
2. **`LEFT JOIN` -> 3 rows:**
   - `(1, Asha, 10, Engineering)`
   - `(2, Ravi, NULL, NULL)`
   - `(3, Maya, NULL, NULL)`
3. **`RIGHT JOIN` -> 2 rows:**
   - `(1, Asha, 10, Engineering)`
   - `(NULL, NULL, 30, Finance)`
4. **`FULL OUTER JOIN` -> 4 rows:**
   All 3 employees + Finance with `NULL` employee columns.
5. **`CROSS JOIN` -> $3 \times 2 = 6$ rows:** Every employee paired with every department.

**Critical `ON` vs `WHERE` Trap on `LEFT JOIN`:**
```sql
-- Query A: Filter in WHERE (turns LEFT JOIN into INNER JOIN!)
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.dept_id
WHERE d.dept_name = 'Engineering';
-- Result: Only Asha (1 row), because NULL = 'Engineering' is UNKNOWN!

-- Query B: Filter in ON (preserves all employees)
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d
  ON e.dept_id = d.dept_id AND d.dept_name = 'Engineering';
-- Result: Asha (Engineering), Ravi (NULL), Maya (NULL) (3 rows).
```

## 7. Advantages, Disadvantages & Trade-Offs
- **`INNER JOIN`:** Smallest intermediate result and fastest optimizer flexibility (optimizer can freely reorder `A JOIN B` vs `B JOIN A`).
- **`LEFT JOIN`:** Preserves driving-table rows, but constrains join reordering in the optimizer and risks accidental row multiplication if the right side has duplicates (1:N).
- **`CROSS JOIN`:** Essential for generating matrices (e.g., all `(date, store)` combinations), but catastrophic if triggered accidentally by omitting an `ON` clause on large tables ($10^5 \times 10^5 = 10^{10}$ rows).
- **`NATURAL JOIN`:** Concise in textbooks, dangerous in production—adding a `created_at` or `updated_at` column to both tables silently changes the join condition!

## 8. Comparison Table

| Join Type | Unmatched Left | Unmatched Right | Output Rows (Max) | Typical Use Case |
| :--- | :---: | :---: | :---: | :--- |
| **`INNER JOIN`** | Dropped | Dropped | $|A| \times |B|$ | Matching parent-child records |
| **`LEFT JOIN`** | Kept (`NULL` right) | Dropped | $\max(|A|, |A|\cdot|B|)$ | "All customers, with orders if any" |
| **`RIGHT JOIN`** | Dropped | Kept (`NULL` left) | $\max(|B|, |A|\cdot|B|)$ | Rarely used (prefer `LEFT JOIN` by swapping order) |
| **`FULL OUTER JOIN`** | Kept (`NULL` right) | Kept (`NULL` left) | $|A| \times |B|$ | Reconciling two datasets / diffing |
| **`CROSS JOIN`** | All pairs | All pairs | $|A| \times |B|$ | Calendar/matrix generation |
| **Semi-Join (`EXISTS`)** | Kept once | Dropped | $|A|$ | "Customers who placed >=1 order" |
| **Anti-Join (`NOT EXISTS`)** | Kept (`NULL`-free) | Dropped | $|A|$ | "Customers with 0 orders" |

## 9. Real-World Usage
- **Org Charts & Hierarchies (`SELF JOIN`):** `employees e LEFT JOIN employees m ON e.manager_id = m.emp_id`.
- **Orphan / Missing Record Detection (Anti-Join):** Finding users who have never logged in or orders missing payment records.
- **Data Reconciliation (`FULL OUTER JOIN`):** Comparing a billing ledger against a payment-gateway export to spot discrepancies on either side.
- **Time-Series Gap Filling (`CROSS JOIN` + `LEFT JOIN`):** `dates CROSS JOIN products LEFT JOIN daily_sales` to report `0` sales instead of missing rows.

## 10. Common Misconceptions
1. **"`LEFT JOIN` always returns the exact same number of rows as the left table."** False! If a left row matches $k$ right rows, it appears $k$ times in the output.
2. **"Putting a right-table filter in `WHERE` vs `ON` is the same for `LEFT JOIN`."** False! Filtering right-table columns in `WHERE` eliminates `NULL`-padded rows and silently converts a `LEFT JOIN` into an `INNER JOIN`.
3. **"`MySQL` supports `FULL OUTER JOIN` natively."** False—MySQL does not have `FULL OUTER JOIN` syntax; you emulate it with `LEFT JOIN ... UNION ALL ... RIGHT JOIN ... WHERE left.key IS NULL` (or `UNION`).

## 11. Quick Revision
- `INNER JOIN` keeps only matches; `OUTER JOIN` preserves unmatched rows with `NULL` padding.
- `LEFT JOIN` can **multiply** rows when the right side has multiple matches per key.
- Filter the optional table in `ON`, not `WHERE`, or you turn a `LEFT JOIN` into an `INNER JOIN`.
- Avoid `NATURAL JOIN` in production; use explicit `ON` (or `USING`).
- Use `EXISTS` (semi-join) instead of `INNER JOIN` + `DISTINCT` when you only need to check existence.
- **1-Minute Spoken Interview Answer:** "Joins combine rows from multiple tables using a matching condition. `INNER JOIN` returns only matching pairs, while `LEFT`, `RIGHT`, and `FULL OUTER` joins preserve unmatched rows from one or both sides by padding missing columns with `NULL`. `CROSS JOIN` produces a Cartesian product, and a `SELF JOIN` joins a table to itself for hierarchies. Two key gotchas are that a `LEFT JOIN` can still duplicate left rows if the right side has 1-to-many matches, and filtering a right-table column in `WHERE` instead of `ON` silently turns a `LEFT JOIN` into an `INNER JOIN`."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between `INNER JOIN` and `LEFT OUTER JOIN`?</summary>

- **Concise Answer (2–5 sentences):** `INNER JOIN` returns only rows where the join condition matches in both tables. `LEFT OUTER JOIN` returns every row from the left table, along with matching rows from the right table; if a left row has no match, its right-table columns are filled with `NULL`.
- **Go Deeper:** `LEFT JOIN` is asymmetric (`A LEFT JOIN B` $\neq$ `B LEFT JOIN A`), whereas `INNER JOIN` is commutative and associative, allowing the query optimizer to reorder tables freely.
- **Likely Follow-Up:** Does `LEFT JOIN` guarantee the output has the same row count as the left table? *Answer:* No—if a left row matches multiple right rows, it is repeated once per match.
- **Common Trap:** Assuming `LEFT JOIN` deduplicates the right side.
</details>

<details>
<summary>2. [Intermediate] Why does putting `WHERE right_table.col = 'x'` after a `LEFT JOIN` break the outer join?</summary>

- **Concise Answer (2–5 sentences):** Because SQL evaluates `WHERE` *after* the `LEFT JOIN` has produced `NULL`-padded rows for unmatched left records. Comparing `NULL = 'x'` evaluates to `UNKNOWN`, which `WHERE` discards—effectively converting the `LEFT JOIN` into an `INNER JOIN`.
- **Go Deeper:** To keep unmatched left rows while filtering which right rows qualify for matching, move the condition into the `ON` clause (`ON a.id = b.a_id AND b.col = 'x'`).
- **Likely Follow-Up:** What if the `WHERE` clause is `WHERE right_table.id IS NULL`? *Answer:* That is the intentional anti-join pattern used to find unmatched left rows.
- **Common Trap:** Moving `WHERE right_table.id IS NULL` into `ON`—that breaks the anti-join because `LEFT JOIN` still emits all left rows!
</details>

<details>
<summary>3. [Basic] What is a `SELF JOIN`, and when would you use one?</summary>

- **Concise Answer (2–5 sentences):** A `SELF JOIN` joins a table to itself by assigning two distinct aliases (e.g., `employees e` and `employees m`). It is used when rows within the same table reference each other, such as employee–manager hierarchies or comparing consecutive events.
- **Go Deeper:** For arbitrary-depth hierarchies (e.g., full management chain), a single self-join only goes one level deep; you need a recursive CTE (`WITH RECURSIVE`).
- **Likely Follow-Up:** Which join type should you use for employee–manager so the CEO (with `manager_id IS NULL`) is still included? *Answer:* `LEFT JOIN`.
- **Common Trap:** Forgetting table aliases, which causes an ambiguous column name error.
</details>

<details>
<summary>4. [Intermediate] How do you write an anti-join, and which approaches handle `NULL`s safely?</summary>

- **Concise Answer (2–5 sentences):** An anti-join finds rows in table `A` with no matching row in table `B`. The two `NULL`-safe ways are `WHERE NOT EXISTS (SELECT 1 FROM B WHERE B.id = A.id)` and `LEFT JOIN B ON A.id = B.id WHERE B.id IS NULL` (assuming `B.id` is `NOT NULL` or checking a `NOT NULL` column).
- **Go Deeper:** Avoid `WHERE A.id NOT IN (SELECT B.id FROM B)`: if `B.id` contains even a single `NULL`, `NOT IN` evaluates to `UNKNOWN` for every row and returns zero rows!
- **Likely Follow-Up:** Which performs better: `NOT EXISTS` or `LEFT JOIN ... IS NULL`? *Answer:* Modern optimizers (PostgreSQL, SQL Server) often compile both to the same Hash Anti Join or Merge Anti Join plan; `NOT EXISTS` is clearer in intent and immune to `NULL` traps.
- **Common Trap:** Using `NOT IN` on a nullable column.
</details>

<details>
<summary>5. [Basic] Why is `NATURAL JOIN` discouraged in production SQL?</summary>

- **Concise Answer (2–5 sentences):** `NATURAL JOIN` automatically joins on all columns that share the exact same name in both tables without explicitly listing them. If someone later adds a column with a common name like `updated_at` or `status` to one of the tables, the join predicate silently changes and breaks query correctness.
- **Go Deeper:** Explicit `ON a.dept_id = b.dept_id` (or `USING (dept_id)`) documents the exact relationship and fails loudly if a column is renamed.
- **Likely Follow-Up:** What is the difference between `ON` and `USING`? *Answer:* `USING (col)` merges the two identically named join columns into one in the output, whereas `ON` keeps both.
- **Common Trap:** Thinking `NATURAL JOIN` uses foreign key definitions—it does not; it only matches column names!
</details>

<details>
<summary>6. [Intermediate] How do you emulate `FULL OUTER JOIN` in MySQL?</summary>

- **Concise Answer (2–5 sentences):** MySQL lacks `FULL OUTER JOIN` syntax, so you emulate it by combining a `LEFT JOIN` with a `RIGHT JOIN` that excludes already-matched rows: `SELECT ... FROM A LEFT JOIN B ON ... UNION ALL SELECT ... FROM A RIGHT JOIN B ON ... WHERE A.key IS NULL`.
- **Go Deeper:** Using `UNION ALL` with `WHERE A.key IS NULL` is faster and more accurate than `UNION` (which deduplicates legitimate duplicate rows from `A` or `B`).
- **Likely Follow-Up:** Why not just use `UNION` without `WHERE A.key IS NULL`? *Answer:* `UNION` removes all duplicate rows, even valid duplicates that existed in the base tables, and adds a costly sort/hash deduplication step.
- **Common Trap:** Using `UNION` and accidentally deleting legitimate duplicate rows.
</details>

<details>
<summary>7. [Intermediate] What is a semi-join, and how does it differ from an `INNER JOIN`?</summary>

- **Concise Answer (2–5 sentences):** A semi-join (`A SEMI JOIN B`) returns rows from `A` that have at least one match in `B`, but outputs each matching row of `A` at most once and includes no columns from `B`. In SQL, it is written using `EXISTS` or `IN`.
- **Go Deeper:** Replacing `SELECT DISTINCT a.* FROM a JOIN b ON a.id = b.a_id` with `SELECT * FROM a WHERE EXISTS (SELECT 1 FROM b WHERE b.a_id = a.id)` avoids row multiplication and an expensive `DISTINCT` sort/hash, and allows the engine to stop scanning `B` on the first match.
- **Likely Follow-Up:** Can you return columns from `B` in a semi-join? *Answer:* No—if you need columns from `B`, you need a regular join (or lateral/windowed join).
- **Common Trap:** Using `INNER JOIN` without `DISTINCT` when counting parent entities that have children.
</details>

<details>
<summary>8. [Advanced] What are the three physical join algorithms a query optimizer chooses from?</summary>

- **Concise Answer (2–5 sentences):** Optimizers primarily choose among **Nested Loop Join** (best for small outer inputs with an index on the inner join key, or non-equi joins), **Hash Join** (best for large unsorted equi-joins that fit in memory), and **Sort-Merge Join** (best when both inputs are already sorted by the join key, e.g., via B+ tree indexes).
- **Go Deeper:** For example, `CROSS JOIN` or `theta` joins (`a.ts BETWEEN b.start AND b.end`) cannot use a standard Hash Join and typically fall back to Nested Loop or range-based plans.
- **Likely Follow-Up:** When does a Hash Join spill to disk? *Answer:* When the hash table built on the smaller input exceeds `work_mem` (PostgreSQL) or `join_buffer_size` / memory limits, triggering Grace Hash Join partitioning.
- **Common Trap:** Thinking `INNER JOIN` always executes as a nested loop.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given `users(id, name)` with 4 rows (`id`: 1, 2, 3, 4) and `orders(id, user_id)` with 3 rows (`user_id`: 1, 1, 2), how many rows does each query return?
1. `SELECT * FROM users u INNER JOIN orders o ON u.id = o.user_id;`
2. `SELECT * FROM users u LEFT JOIN orders o ON u.id = o.user_id;`
3. `SELECT * FROM users u WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);`

**Solution:**
1. **3 rows** (user 1 matches twice, user 2 matches once).
2. **5 rows** (user 1 twice, user 2 once, user 3 with `NULL`, user 4 with `NULL`).
3. **2 rows** (semi-join returns user 1 once and user 2 once).

**Problem 2:** Write a query to find all employees who earn *more* than their direct manager from `employees(id, name, salary, manager_id)`.
**Solution:**
```sql
SELECT e.name AS employee_name, e.salary, m.name AS manager_name, m.salary AS manager_salary
FROM employees e
INNER JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

## 14. Further Reading
- [PostgreSQL Documentation: Joined Tables](https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-JOIN)
- [MySQL 8.4 Reference Manual: JOIN Clause](https://dev.mysql.com/doc/refman/8.4/en/join.html)

---
**Navigation:** [Previous: SQL Command Categories](./00-sql-command-categories.md) | [Module Index](./README.md) | [Next: Aggregation, GROUP BY, and HAVING](./02-aggregation-group-by-having.md)
