# Set Operations (`UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`)

> **Summary:** SQL set operations combine the result sets of two or more `SELECT` queries vertically—performing union, intersection, or difference—provided they are union-compatible (same column count and compatible types).

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [01: Joins Explained](./01-joins-explained.md) |
| **Interview Importance** | Editorial judgement: Common |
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
Set operations stack rows from two (or more) `SELECT` statements vertically:
- **`UNION`**: Combines rows from both queries and **removes duplicates** (set union: $A \cup B$).
- **`UNION ALL`**: Combines all rows from both queries and **keeps duplicates** (bag/multiset union).
- **`INTERSECT`**: Returns only rows present in **both** queries, deduplicated ($A \cap B$). (`INTERSECT ALL` keeps multiplicity $\min(m_A, m_B)$.)
- **`EXCEPT`** (called `MINUS` in Oracle): Returns rows present in the **first** query but **not** in the second, deduplicated ($A - B$). (`EXCEPT ALL` subtracts multiplicity $\max(0, m_A - m_B)$.)

## 2. Why It Exists
While `JOIN`s combine tables **horizontally** (adding columns side by side), reporting and data-reconciliation tasks often need to combine similar records **vertically**—for example, merging active and archived orders, finding overlapping users across two campaigns, or diffing yesterday's snapshot against today's.

## 3. Intuition & Analogy
Imagine two playlists, **Playlist A** and **Playlist B**:
- **`UNION`**: A merged playlist with every unique song from both lists (no repeats).
- **`UNION ALL`**: Concatenating Playlist B straight onto the end of Playlist A (songs in both play twice).
- **`INTERSECT`**: Only the songs that appear on *both* playlists.
- **`EXCEPT`**: Songs on Playlist A that you haven't added to Playlist B yet.

## 4. How It Works
For any set operation to be valid, both queries must be **union-compatible**:
1. Same number of columns in each `SELECT`.
2. Corresponding columns must have compatible data types (e.g., `INT` and `BIGINT` are compatible; `INT` and `DATE` are not).
3. Output column names come from the **first** `SELECT` statement.
4. An `ORDER BY` or `LIMIT` at the end applies to the **entire combined result** (unless individual branches are wrapped in parentheses).

```mermaid
flowchart LR
    Q1["Query A (m rows)"] --> OP{"Set Operator"}
    Q2["Query B (n rows)"] --> OP
    OP -- "UNION ALL" --> R1["Stream A then B (No sort/hash): m + n rows"]
    OP -- "UNION / INTERSECT / EXCEPT" --> R2["Sort or Hash Deduplication"]
    R2 --> R3["Final Set Output"]
```

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Union Compatibility** | Requirement that two `SELECT` lists have equal column counts and pairwise compatible types. |
| **Set vs Multiset (Bag)** | `UNION`/`INTERSECT`/`EXCEPT` operate as mathematical sets (distinct rows); `ALL` variants preserve duplicate counts. |
| **`MINUS`** | Oracle's historical synonym for SQL-standard `EXCEPT`. |
| **Operator Precedence** | `INTERSECT` binds tighter than `UNION` and `EXCEPT` in standard SQL (unless parentheses override). |
| **NULL Equality in Set Ops** | Unlike `WHERE` (`NULL = NULL` is `UNKNOWN`), set operations treat two `NULL`s in the same column position as **equal** (matching `GROUP BY` / `DISTINCT`). |

## 6. Worked Example / Numerical
Given two multisets of `(id)` rows:
- **Query A:** `{1, 2, 2, 3, NULL}`
- **Query B:** `{2, 3, 4, NULL}`

| Expression | Result | Explanation |
| :--- | :--- | :--- |
| `A UNION ALL B` | `{1, 2, 2, 3, NULL, 2, 3, 4, NULL}` | Concatenates all 9 rows without deduplication. |
| `A UNION B` | `{1, 2, 3, 4, NULL}` | Deduplicates `2`, `3`, and `NULL` -> 5 rows. |
| `A INTERSECT B` | `{2, 3, NULL}` | Rows in both A and B (`NULL` matches `NULL`!) -> 3 rows. |
| `A INTERSECT ALL B` | `{2, 3, NULL}` | `2` appears twice in A and once in B -> $\min(2, 1) = 1$ copy. |
| `A EXCEPT B` | `{1}` | In A (`{1,2,3,NULL}`) minus B (`{2,3,4,NULL}`) -> `{1}`. |
| `A EXCEPT ALL B` | `{1, 2}` | `2` appears twice in A and once in B -> $2 - 1 = 1$ copy of `2` remains! |

## 7. Advantages, Disadvantages & Trade-Offs
- **`UNION ALL` vs `UNION`:** `UNION ALL` is $O(N)$ streaming with zero sorting/hashing overhead. `UNION` forces a global sort or hash table over the entire combined dataset to remove duplicates—even if the two branches are already mutually exclusive (e.g., `status = 'open'` and `status = 'closed'`).
- **Set Ops vs Joins/Subqueries:** `INTERSECT` and `EXCEPT` are concise and `NULL`-safe (they treat `NULL = NULL` as a match), whereas `NOT IN` fails on `NULL`s. However, `EXISTS` / `NOT EXISTS` can often use indexes on a single table without reading and hashing all columns of both queries.

## 8. Comparison Table

| Operator | Keeps Duplicates? | Requires Sort/Hash? | `NULL`s Treated as Equal? | MySQL 8.0+ Support? |
| :--- | :---: | :---: | :---: | :---: |
| **`UNION ALL`** | Yes | No | N/A (no dedup) | Yes |
| **`UNION`** | No | Yes | Yes | Yes |
| **`INTERSECT`** | No | Yes | Yes | Yes (8.0.31+) |
| **`EXCEPT`** | No | Yes | Yes | Yes (8.0.31+) |

*(PostgreSQL supports all four plus `UNION ALL`, `INTERSECT ALL`, and `EXCEPT ALL`.)*

## 9. Real-World Usage
- **Partitioned / Archive Merging:** `SELECT * FROM orders_2025 UNION ALL SELECT * FROM orders_2026`.
- **Recursive CTEs:** Every recursive CTE uses `anchor_query UNION ALL recursive_step` (or `UNION` to prevent cycles in graphs).
- **ETL / Data Migration Diffing:** `(SELECT * FROM prod_table EXCEPT SELECT * FROM staging_table)` to verify zero row discrepancies after migration.
- **Unpivoting Columns:** Transforming `(id, q1, q2, q3)` into `(id, quarter, value)` via `UNION ALL` (in engines without `UNPIVOT`).

## 10. Common Misconceptions
1. **"`UNION` only removes duplicates *between* Query A and Query B."** False! `UNION` deduplicates the entire combined result, including duplicates that already existed *within* Query A alone.
2. **"Set operations ignore `NULL`s like `WHERE` does."** False! `INTERSECT`, `EXCEPT`, and `UNION` treat `NULL` as equal to `NULL`.
3. **"`ORDER BY` on the first `SELECT` sorts only the first branch."** Unparenthesized `ORDER BY` before `UNION` is a syntax error in standard SQL; `ORDER BY` at the very end sorts the combined output.

## 11. Quick Revision
- **`UNION ALL`** keeps duplicates and avoids sort/hash cost—always prefer it when branches are disjoint or duplicates are wanted.
- **`UNION`**, **`INTERSECT`**, and **`EXCEPT`** remove duplicates (even within a single branch) and treat `NULL` as equal to `NULL`.
- Both queries must have the **same number of columns** and **compatible data types**; column names come from the **first** query.
- `INTERSECT` has **higher precedence** than `UNION` and `EXCEPT`.
- **1-Minute Spoken Interview Answer:** "SQL set operations—`UNION`, `UNION ALL`, `INTERSECT`, and `EXCEPT`—combine results from multiple `SELECT` statements vertically, requiring the same number of columns and compatible data types. `UNION ALL` simply concatenates rows without deduplication, making it fast and streaming, whereas `UNION`, `INTERSECT`, and `EXCEPT` perform a sort or hash step to remove duplicates and treat `NULL` values as equal. A common optimization is replacing `UNION` with `UNION ALL` whenever you know the branches are disjoint, avoiding an unnecessary deduplication pass."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between `UNION` and `UNION ALL`?</summary>

- **Concise Answer (2–5 sentences):** `UNION` combines two result sets and removes all duplicate rows, whereas `UNION ALL` combines them without removing duplicates. Because `UNION` must sort or hash the entire combined output to deduplicate, `UNION ALL` is significantly faster and uses less memory.
- **Go Deeper:** Even if Query A and Query B have no overlap with each other, `UNION` will still deduplicate rows *within* Query A itself.
- **Likely Follow-Up:** When should you use `UNION ALL` instead of `UNION`? *Answer:* Whenever duplicates are acceptable or the two branches are mutually exclusive (e.g., `WHERE year = 2024` and `WHERE year = 2025`).
- **Common Trap:** Using `UNION` by default out of habit on multi-million-row queries.
</details>

<details>
<summary>2. [Basic] What are the requirements for two `SELECT` queries to be combined with a set operator?</summary>

- **Concise Answer (2–5 sentences):** Both `SELECT` statements must return the exact same number of columns, and corresponding columns at each position must have compatible data types (e.g., `INT` with `NUMERIC`, `VARCHAR` with `TEXT`).
- **Go Deeper:** Column names do not need to match; the final result set inherits its column names and aliases from the *first* `SELECT` statement.
- **Likely Follow-Up:** What happens if the first query selects `VARCHAR(10)` and the second selects `VARCHAR(100)`? *Answer:* The engine widens the output type to accommodate both (e.g., `VARCHAR(100)` or `TEXT`).
- **Common Trap:** Assuming column names must be identical in both queries.
</details>

<details>
<summary>3. [Intermediate] How do `UNION`, `INTERSECT`, and `EXCEPT` handle `NULL` values?</summary>

- **Concise Answer (2–5 sentences):** Unlike `WHERE` or `JOIN ... ON`, where `NULL = NULL` is `UNKNOWN`, SQL set operations treat two `NULL`s in the same column position as equal (identical to `DISTINCT` and `GROUP BY`).
- **Go Deeper:** Consequently, `{1, NULL} INTERSECT {NULL, 2}` returns `{NULL}`, and `{1, NULL} EXCEPT {NULL}` returns `{1}`.
- **Likely Follow-Up:** How does `EXCEPT` compare to `NOT IN` when `NULL`s are present? *Answer:* `EXCEPT` safely matches and subtracts `NULL`s, whereas `NOT IN` breaks and returns 0 rows if the subquery contains a `NULL`.
- **Common Trap:** Thinking `NULL`s are never matched in `INTERSECT` or `EXCEPT`.
</details>

<details>
<summary>4. [Intermediate] What is the operator precedence among `UNION`, `INTERSECT`, and `EXCEPT`?</summary>

- **Concise Answer (2–5 sentences):** In ANSI/ISO SQL (and PostgreSQL/MySQL 8.0+), `INTERSECT` has higher precedence than `UNION` and `EXCEPT`, while `UNION` and `EXCEPT` have equal precedence and evaluate left-to-right.
- **Go Deeper:** For example, `A UNION B INTERSECT C` is evaluated as `A UNION (B INTERSECT C)`. Note that Oracle historically gave `UNION`, `INTERSECT`, and `MINUS` equal left-to-right precedence, so always use parentheses for clarity.
- **Likely Follow-Up:** How do you force `UNION` to evaluate before `INTERSECT`? *Answer:* Wrap `(A UNION B) INTERSECT C` in parentheses.
- **Common Trap:** Assuming all set operators evaluate strictly left-to-right without parentheses.
</details>

<details>
<summary>5. [Intermediate] How do `ORDER BY` and `LIMIT` work with `UNION`?</summary>

- **Concise Answer (2–5 sentences):** A single `ORDER BY` or `LIMIT` at the end of a `UNION` applies to the entire combined result set and must reference column names (or aliases) from the first `SELECT` (or positional numbers). To apply `ORDER BY` or `LIMIT` to an individual branch before combining, wrap that branch in parentheses.
- **Go Deeper:** For example, `(SELECT * FROM logs_a ORDER BY ts DESC LIMIT 5) UNION ALL (SELECT * FROM logs_b ORDER BY ts DESC LIMIT 5) ORDER BY ts DESC LIMIT 5;`.
- **Likely Follow-Up:** Can you `ORDER BY` a column that wasn't in the `SELECT` list of a `UNION`? *Answer:* No—because deduplication/combining happens on the projected columns, the `ORDER BY` must reference columns present in the `SELECT` list.
- **Common Trap:** Writing `SELECT a FROM t1 ORDER BY a UNION SELECT a FROM t2;` without parentheses, which is a syntax error.
</details>

<details>
<summary>6. [Intermediate] Compare `EXCEPT` vs `NOT EXISTS` vs `LEFT JOIN ... IS NULL`.</summary>

- **Concise Answer (2–5 sentences):** All three find rows in `A` not in `B`, but `EXCEPT` compares *all* projected columns, automatically deduplicates `A`, and treats `NULL = NULL` as equal. `NOT EXISTS` and `LEFT JOIN ... IS NULL` compare only the specified join keys, preserve duplicates in `A`, and let you select extra columns from `A` without comparing them.
- **Go Deeper:** If `A` has duplicate rows that you want to preserve, `EXCEPT` will silently collapse them unless you use `EXCEPT ALL` or `NOT EXISTS`.
- **Likely Follow-Up:** Which is best for comparing two entire table schemas row-for-row? *Answer:* `EXCEPT` (or symmetric difference `(A EXCEPT B) UNION ALL (B EXCEPT A)`).
- **Common Trap:** Using `EXCEPT` on a single ID column when you actually wanted to keep duplicate IDs or return additional non-compared columns.
</details>

<details>
<summary>7. [Advanced] How do you find the symmetric difference between two tables `A` and `B`?</summary>

- **Concise Answer (2–5 sentences):** The symmetric difference $(A \setminus B) \cup (B \setminus A)$ returns rows that exist in `A` or `B` but not both. You write it as `(SELECT * FROM A EXCEPT SELECT * FROM B) UNION ALL (SELECT * FROM B EXCEPT SELECT * FROM A);`.
- **Go Deeper:** An alternative single-scan approach uses `UNION ALL` with a source tag: `SELECT col1, col2 FROM (SELECT *, 'A' AS src FROM A UNION ALL SELECT *, 'B' AS src FROM B) t GROUP BY col1, col2 HAVING COUNT(DISTINCT src) = 1;`—or `FULL OUTER JOIN ... WHERE a.id IS NULL OR b.id IS NULL` when joining on a unique key.
- **Likely Follow-Up:** Why is `UNION ALL` safe between the two `EXCEPT` blocks? *Answer:* Because $(A \setminus B)$ and $(B \setminus A)$ are guaranteed to be disjoint sets.
- **Common Trap:** Writing `A EXCEPT B UNION B EXCEPT A` without parentheses—due to left-to-right evaluation, that computes `((A EXCEPT B) UNION B) EXCEPT A`, which is completely wrong!
</details>

<details>
<summary>8. [Advanced] Why do recursive CTEs require `UNION` or `UNION ALL`, and what happens if you pick the wrong one?</summary>

- **Concise Answer (2–5 sentences):** A recursive CTE (`WITH RECURSIVE`) consists of a non-recursive anchor query combined with a recursive step via `UNION` or `UNION ALL`. Using `UNION ALL` is faster because it skips deduplication at each iteration, while `UNION` deduplicates discovered rows and prevents infinite loops in cyclic graphs.
- **Go Deeper:** In a pure tree (acyclic), `UNION ALL` is preferred. In a social network or road graph with cycles, `UNION ALL` without a cycle-tracking array/depth limit will loop infinitely until hitting `max_recursion` or statement timeout.
- **Likely Follow-Up:** Can you use `INTERSECT` or `EXCEPT` in a recursive CTE? *Answer:* Standard SQL and PostgreSQL/MySQL only allow `UNION` or `UNION ALL` between the anchor and recursive term.
- **Common Trap:** Using `UNION ALL` on a cyclic graph without tracking visited nodes.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given `t1(x)` = `{1, 1, 2, NULL}` and `t2(x)` = `{1, 3, NULL}`, what is the output of:
1. `SELECT x FROM t1 UNION SELECT x FROM t2;`
2. `SELECT x FROM t1 EXCEPT SELECT x FROM t2;`
3. `SELECT x FROM t1 EXCEPT ALL SELECT x FROM t2;`

**Solution:**
1. `{1, 2, 3, NULL}` (4 rows).
2. `{2}` (1 row; `1` and `NULL` are in `t2`, so both are removed).
3. `{1, 2}` (2 rows; `t1` has two `1`s and `t2` has one `1`, so one `1` remains along with `2`).

**Problem 2:** Write a query to list all `email` addresses that appear in `newsletter_signups` OR `customers`, without duplicates, and sorted alphabetically.
**Solution:**
```sql
SELECT email FROM newsletter_signups
UNION
SELECT email FROM customers
ORDER BY email ASC;
```

## 14. Further Reading
- [PostgreSQL Documentation: Combining Queries (UNION, INTERSECT, EXCEPT)](https://www.postgresql.org/docs/current/queries-union.html)
- [MySQL 8.4 Reference Manual: Set Operations (UNION, INTERSECT, EXCEPT)](https://dev.mysql.com/doc/refman/8.4/en/set-operations.html)

---
**Navigation:** [Previous: Subqueries and Correlated Subqueries](./03-subqueries-and-correlated-subqueries.md) | [Module Index](./README.md) | [Next: Views](./05-views.md)
