# Covering and Composite Indexes

> **Summary:** A composite index orders entries lexicographically across multiple columns—governed by the leftmost-prefix rule—while a covering index includes every column a query needs so the DBMS can answer via an index-only scan without touching table pages.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [B-Tree and B+ Tree](./03-b-tree-and-b-plus-tree.md) |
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
- **Composite (Multi-Column) Index:** A single B+ tree index defined on two or more columns `(col1, col2, col3)`, sorted lexicographically: first by `col1`, ties broken by `col2`, ties broken by `col3`.
- **Covering Index:** Any index (single-column, composite, or using `INCLUDE (...)`) that contains **all** columns referenced by a query (`SELECT`, `WHERE`, `JOIN`, `ORDER BY`). It enables an **Index-Only Scan**, completely bypassing heap/clustered table lookups.

## 2. Why It Exists
- Queries rarely filter on just one column; maintaining separate single-column indexes on `a`, `b`, and `c` wastes write I/O and forces expensive index intersections or heap filtering.
- Even with a fast index lookup, fetching 10,000 matching rows from random heap pages can cause 10,000 random disk I/Os. A **covering index** eliminates those heap reads altogether.

## 3. Intuition & Analogy
- **Composite Index (Leftmost Prefix):** A **printed telephone book** sorted by `(LastName, FirstName)`:
  - Finding all `"Smith"`s? Easy—contiguous block.
  - Finding `"Smith, Alice"`? Easy—contiguous inside `"Smith"`.
  - Finding all `"Alice"`s regardless of last name? **Impossible** without scanning the whole book, because `"Alice"` is scattered under every last name!
- **Covering Index:** The phone book already prints `(LastName, FirstName, PhoneNumber)`. If you only need the phone number, you never have to drive to their house (the table heap) to ask.

## 4. How It Works

### Leftmost-Prefix Rule on `INDEX (a, b, c)`
Entries are sorted as tuples `(a, b, c)`:
```text
(1, 10, 100)
(1, 10, 200)
(1, 20, 100)
(2, 10, 100)
(2, 30, 100)
```
- `WHERE a = 1 AND b = 10` -> **Uses `(a, b)`** (contiguous!).
- `WHERE a = 1 AND c = 100` -> **Uses `a` only** (values with `c = 100` are *not* contiguous across `b = 10, 20`), then filters `c = 100`.
- `WHERE a > 1 AND b = 10` -> **Range on `a` stops index filtering for `b`!** Inside `a > 1`, `b` is no longer globally contiguous (`(2, 10)` vs `(2, 30)` vs `(3, 10)`). Rule of thumb: **Equality columns first, Range column last.**
- `WHERE b = 10` -> **Cannot use standard B+ tree range/lookup** (skips leftmost column `a`).

### Index Scan vs. Index-Only Scan
```mermaid
flowchart LR
    subgraph IS["Standard Index Scan"]
        I1["1. Traverse B+ tree"] --> I2["2. Read leaf (key, RID/PK)"]
        I2 --> I3["3. Random hop to Heap / Clustered PK page"]
    end
    subgraph IOS["Index-Only Scan (Covering)"]
        C1["1. Traverse B+ tree"] --> C2["2. Read leaf (key + INCLUDE cols)"]
        C2 --> C3["3. Return directly (skip Heap!)"]
    end
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Composite Index** | Index on multiple columns `(c1, c2, ...)` ordered lexicographically. |
| **Leftmost-Prefix Rule** | A B+ tree on `(a, b, c)` can directly serve queries filtering on `(a)`, `(a, b)`, or `(a, b, c)`, stopping after the first range condition or missing column. |
| **Covering Index** | An index containing every column required by a query (`SELECT`, `WHERE`, `ORDER BY`). |
| **Index-Only Scan** | Execution plan that satisfies a query solely from index leaf pages without reading table heap/clustered pages. |
| **`INCLUDE` Columns** | Non-key payload columns stored only in B+ tree leaf pages (PostgreSQL 11+, SQL Server) to make an index covering without bloating internal nodes or uniqueness keys. |
| **Visibility Map (VM)** | PostgreSQL structure tracking whether all tuples on a heap page are visible to all transactions—required for true zero-heap-fetch Index-Only Scans. |

## 6. Worked Example / Numerical

Suppose we have an `orders` table (10M rows, 200 B/row, 40 rows/page = 250,000 heap pages) and run:
```sql
SELECT total_amount FROM orders WHERE customer_id = 42 AND status = 'PAID';
```
Assume customer `42` has **500** `PAID` orders scattered across 500 different heap pages.

1. **Non-Covering Composite Index `INDEX (customer_id, status)`:**
   - B+ tree traversal to first matching leaf: ~3–4 I/Os (root/internal cached -> ~1–2 leaf I/Os).
   - Fetch 500 scattered heap pages: up to **~500 random page I/Os**.
   - Total: **~502 I/Os**.

2. **Covering Index `INDEX (customer_id, status) INCLUDE (total_amount)`:**
   - Leaf entry size is small (~24 B), so ~250 entries fit per 8 KB leaf page -> 500 entries span just **2–3 contiguous leaf pages**.
   - With PostgreSQL's Visibility Map showing pages are all-visible, **0 heap pages** are read!
   - Total: **~4 I/Os** (**>100x fewer I/Os!**).

## 7. Advantages, Disadvantages & Trade-Offs
- **Pros:**
  - Dramatically reduces random heap I/O via Index-Only Scans.
  - Eliminates extra `Sort` steps when `ORDER BY` matches the composite index suffix (e.g., `WHERE a = 1 ORDER BY b`).
- **Cons:**
  - Wider leaf entries reduce B+ tree fan-out (though `INCLUDE` keeps internal nodes narrow).
  - Adding payload columns to `INCLUDE` means **updates** to those columns can no longer skip index maintenance (and in PostgreSQL, break HOT updates if the column is now indexed!).
  - Over-indexing many column permutations hurts write throughput.

## 8. Comparison Table
| Strategy | Internal Node Keys | Leaf Node Contents | Enforces Uniqueness On | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Single-Column `(a)`** | `a` | `a + RID/PK` | `a` | Simple `WHERE a = ?` |
| **Composite `(a, b, c)`** | `a, b, c` | `a, b, c + RID/PK` | `(a, b, c)` | Multi-column `WHERE`/`ORDER BY` |
| **`(a, b) INCLUDE (c)`** | `a, b` | `a, b, c + RID/PK` | `(a, b)` | Covering index without inflating internal nodes |

## 9. Real-World Usage
- **PostgreSQL (11+):** Supports `CREATE INDEX idx ON t (a, b) INCLUDE (c);`. Its `Index Only Scan` checks the **Visibility Map (VM)**; if a page is marked all-visible, it skips the heap completely (otherwise it checks the heap for MVCC visibility, so `VACUUM` keeps Index-Only Scans fast!).
- **MySQL (InnoDB):** Every secondary index *implicitly* includes the Primary Key in its leaf, so `SELECT pk FROM t WHERE secondary_col = ?` is automatically an Index-Only Scan (`Using index` in `EXPLAIN`).

## 10. Common Misconceptions
1. **"Put the highest-cardinality column first in a composite index."** — **Not always!** Equality vs. range matters more: **Equality columns must come before Range columns** (`WHERE status = 'OPEN' AND created_at > ...` needs `(status, created_at)`, even though `status` has low cardinality and `created_at` has high cardinality!). Only when all columns are equality predicates should you put the more selective/frequently queried column first.
2. **"An Index-Only Scan in PostgreSQL never touches the heap."** — **False!** Because PostgreSQL B+ trees do not store MVCC transaction visibility (`xmin`/`xmax`), an `Index Only Scan` consults the **Visibility Map**; if a page has recent un-vacuumed writes, PostgreSQL must still fetch that heap page (`Heap Fetches > 0` in `EXPLAIN ANALYZE`).

## 11. Quick Revision
- **Composite index `(a, b, c)`** sorts lexicographically: serves `(a)`, `(a, b)`, `(a, b, c)` via the **leftmost-prefix rule**.
- **Column ordering rule:** **Equality (`=`) columns first, Range (`>`, `<`, `BETWEEN`) column last** (and `ORDER BY` after equality).
- **Covering index** contains all columns a query needs -> **Index-Only Scan** (skips table heap).
- **`INCLUDE (col)`** puts non-key columns in leaves only, keeping internal nodes small and `UNIQUE` constraints scoped to key columns.
- PostgreSQL `Index Only Scan` relies on the **Visibility Map** (maintained by `VACUUM`).
- **1-Minute Spoken Interview Answer:** "A composite index orders rows lexicographically across multiple columns, so it follows the leftmost-prefix rule: an index on `(a, b, c)` accelerates queries on `(a)`, `(a, b)`, and `(a, b, c)`, and the golden rule for column order is equality predicates first and range predicates last. A covering index goes a step further by including all columns a query selects or filters on—either as key columns or via `INCLUDE`—allowing the database to perform an index-only scan without random I/O to the table heap. In PostgreSQL, keeping the Visibility Map up to date via `VACUUM` is what makes those index-only scans truly skip the heap."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain the leftmost-prefix rule with an example.</summary>

- **Concise Answer:** In a composite index `(a, b, c)`, entries are sorted first by `a`, then `b`, then `c`. Therefore, queries filtering on `(a)`, `(a, b)`, or `(a, b, c)` match contiguous index ranges, whereas a query filtering only on `(b)` or `(b, c)` cannot use a standard B+ tree lookup because `b` is not globally sorted.
- **Go Deeper:** Similarly, `WHERE a = 1 AND c = 5` can only use `a = 1` for the tree seek and must filter `c = 5` across all `a = 1` entries.
- **Likely Follow-Up:** Can a query ever use `(a, b, c)` when `a` is missing? *Answer:* Some engines (Oracle/MySQL 8.0+ "Index Skip Scan") can jump across distinct values of `a` if `a` has very low cardinality, though it's still slower than a proper leftmost index.
- **Common Trap:** Thinking column order in `WHERE b = 2 AND a = 1` breaks the index—the query optimizer reorders `AND` predicates automatically; it's the *index definition* order that matters.
</details>

<details>
<summary>2. [Intermediate] For `WHERE status = 'ACTIVE' AND created_at >= '2026-01-01'`, should the index be `(created_at, status)` or `(status, created_at)`?</summary>

- **Concise Answer:** `(status, created_at)`—**equality first, range last**. With `(status, created_at)`, the engine jumps directly to `'ACTIVE'` and scans a contiguous slice of `created_at >= '2026-01-01'`. With `(created_at, status)`, it must scan every row since Jan 1 across *all* statuses and filter `status = 'ACTIVE'` one by one.
- **Go Deeper:** Once a range condition appears (`>=`, `BETWEEN`, `LIKE 'abc%'`), subsequent columns in the index key are no longer contiguous in sort order.
- **Likely Follow-Up:** What if the query also has `ORDER BY created_at DESC`? *Answer:* `(status, created_at)` already satisfies `ORDER BY created_at` for a fixed `status = 'ACTIVE'`, avoiding a sort!
- **Common Trap:** Blindly putting `created_at` first because it has higher cardinality than `status`.
</details>

<details>
<summary>3. [Intermediate] What is a covering index, and how does `INCLUDE` differ from adding a column to the index key?</summary>

- **Concise Answer:** A covering index holds all columns a query needs so the DBMS can run an Index-Only Scan without reading table pages. Using `INCLUDE (col)` stores `col` *only* in the B+ tree leaf pages, keeping internal nodes compact and excluding `col` from `UNIQUE` checks or sort keys.
- **Go Deeper:** In PostgreSQL, `INCLUDE` also supports non-B-tree-sortable types (like `JSONB` or `bytea`) as payload columns.
- **Likely Follow-Up:** Does `INCLUDE (col)` still have write overhead when `col` is updated? *Answer:* Yes—the index leaf must still be updated whenever `col` changes.
- **Common Trap:** Putting every column of a wide table into `INCLUDE`—which essentially duplicates the whole table into the index and ruins fan-out.
</details>

<details>
<summary>4. [Intermediate] Why might PostgreSQL report `Heap Fetches: 5000` during an `Index Only Scan`?</summary>

- **Concise Answer:** PostgreSQL indexes do not store MVCC transaction visibility metadata (`xmin`/`xmax`). When the Visibility Map bit for a heap page is unset (because rows were recently inserted/updated and `VACUUM` hasn't marked the page all-visible yet), PostgreSQL must still fetch the heap page to verify tuple visibility.
- **Go Deeper:** Running `VACUUM` (or tuning autovacuum) updates the Visibility Map and drops `Heap Fetches` toward `0`.
- **Likely Follow-Up:** Does MySQL InnoDB need a Visibility Map for Index-Only Scans? *Answer:* InnoDB stores transaction IDs in clustered index records, and secondary index pages track a `MAX_TRX_ID`; if the current transaction's read view is newer than `MAX_TRX_ID`, InnoDB skips the clustered index lookup.
- **Common Trap:** Assuming `Index Only Scan` in PostgreSQL guarantees zero heap I/O under heavy writes.
</details>

<details>
<summary>5. [Intermediate] How can a composite index eliminate an expensive `ORDER BY` sort?</summary>

- **Concise Answer:** Because a B+ tree already stores entries sorted by `(col1, col2)`, a query like `WHERE col1 = 5 ORDER BY col2 LIMIT 10` simply walks the first 10 matching leaf entries in order and stops—avoiding an $O(N \log N)$ sort of all matching rows.
- **Go Deeper:** Mixed sort directions (`ORDER BY col1 ASC, col2 DESC`) require the index to match (`(col1 ASC, col2 DESC)`), because B+ tree leaves are doubly-linked and can only reverse *both* directions together.
- **Likely Follow-Up:** What if the query has `WHERE col1 IN (1, 2) ORDER BY col2`? *Answer:* Across two different `col1` values (`1` and `2`), `col2` is not globally sorted, so a sort step is usually required.
- **Common Trap:** Forgetting that `ORDER BY` optimization breaks if a range predicate precedes the `ORDER BY` column.
</details>

<details>
<summary>6. [Basic] Does the order of conditions in a SQL `WHERE` clause (`WHERE b = 2 AND a = 1`) affect whether `INDEX (a, b)` is used?</summary>

- **Concise Answer:** No. SQL is declarative—the query optimizer parses `AND` predicates and matches them against `INDEX (a, b)` regardless of how they are ordered in the SQL text. Only the **column order inside `CREATE INDEX`** matters.
- **Go Deeper:** The same applies to `WHERE a = 1 AND b = 2` vs `WHERE b = 2 AND a = 1`.
- **Likely Follow-Up:** What about `OR` (`WHERE a = 1 OR b = 2`)? *Answer:* A single composite index `(a, b)` cannot serve `b = 2` directly; the planner either does a full scan or combines two separate single-column indexes via a `BitmapOr`.
- **Common Trap:** Rewriting `WHERE` clauses thinking SQL evaluates `AND` predicates strictly left-to-right for index selection.
</details>

<details>
<summary>7. [Advanced] Why does InnoDB automatically get covering scans on `SELECT id FROM t WHERE email = ?`?</summary>

- **Concise Answer:** In InnoDB, every secondary index leaf entry stores `(secondary_key, primary_key)` as its pointer to the clustered index. Because the primary key `id` is already present in the secondary index leaf, `SELECT id` needs no clustered-index lookup.
- **Go Deeper:** This also applies to `SELECT id, email FROM t WHERE email = ?`.
- **Likely Follow-Up:** Does PostgreSQL do the same for `SELECT id FROM t WHERE email = ?`? *Answer:* No—PostgreSQL secondary indexes store physical `ctid` `(PageID, Offset)`, not `id`, so you need `(email) INCLUDE (id)` for an Index-Only Scan.
- **Common Trap:** Adding `id` explicitly to an InnoDB secondary index `(email, id)`—it's redundant (unless you need `ORDER BY id` on `email = ?`, though InnoDB already orders equal secondary keys by `id`).
</details>

<details>
<summary>8. [Intermediate] When is maintaining two single-column indexes `(a)` and `(b)` better than one composite index `(a, b)`?</summary>

- **Concise Answer:** When queries frequently filter on `a` alone, `b` alone, or `a OR b` independently, rather than `a AND b` together. A single `(a, b)` index cannot efficiently serve `WHERE b = ?`.
- **Go Deeper:** If you need both `(a, b)` and `(b)` queries, `(a, b)` + `(b)` covers `a`, `a AND b`, and `b` with only two indexes instead of three.
- **Likely Follow-Up:** Why not keep `(a)`, `(b)`, and `(a, b)`? *Answer:* `(a)` is redundant because `(a, b)` already serves all `WHERE a = ?` queries via the leftmost prefix!
- **Common Trap:** Keeping a redundant single-column index `(a)` alongside `(a, b)`.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** Given `INDEX idx_emp (dept_id, salary, hire_date)`, which of these queries can use the index for (i) full key lookup, (ii) partial prefix lookup, or (iii) cannot use it effectively?
   - (a) `WHERE dept_id = 10 AND salary > 50000 AND hire_date = '2025-01-01'`
   - (b) `WHERE salary = 60000 AND dept_id = 10`
   - (c) `WHERE salary = 60000`
   - **Solution:**
     - (a) **Partial prefix:** Uses `(dept_id, salary)` for seek/range, then filters `hire_date` (because `salary > 50000` is a range predicate).
     - (b) **Partial prefix (full `(dept_id, salary)`):** Optimizer reorders `AND` -> uses `(dept_id, salary)`.
     - (c) **Cannot use effectively:** Missing leftmost column `dept_id`.

2. **Problem:** Design the single best index for:
   ```sql
   SELECT order_id, total FROM orders
   WHERE tenant_id = ? AND status = 'SHIPPED' AND created_at >= ?
   ORDER BY created_at DESC LIMIT 20;
   ```
   - **Solution:**
     ```sql
     CREATE INDEX idx_orders_tenant_status_created
     ON orders (tenant_id, status, created_at DESC)
     INCLUDE (order_id, total);
     ```
     Equality columns (`tenant_id, status`) first, range/`ORDER BY` column (`created_at DESC`) last, and `SELECT` payload (`order_id, total`) in `INCLUDE` for an Index-Only Scan with zero sort.

## 14. Further Reading
- [PostgreSQL Documentation: Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html)
- [PostgreSQL Documentation: Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html)
- [Use The Index, Luke: Composite & Covering Indexes](https://use-the-index-luke.com/sql/where-clause/the-equals-operator/concatenated-keys)

---
**Navigation:** [Previous: Bitmap and Specialised Indexes](./05-bitmap-and-specialised-indexes.md) | [Module Index](./README.md) | [Next: When Indexes Hurt](./07-when-indexes-hurt.md)
