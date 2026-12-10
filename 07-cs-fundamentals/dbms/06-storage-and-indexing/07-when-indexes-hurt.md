# When Indexes Hurt

> **Summary:** Indexes are not free: every index adds write amplification, storage and buffer-pool bloat, and optimizer overhead—and low-selectivity or non-SARGable queries often run slower with an index than with a sequential scan.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Covering and Composite Indexes](./06-covering-and-composite-indexes.md) |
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
**When indexes hurt** refers to the workloads, query patterns, and schema designs where creating or using an index **degrades** overall system performance instead of improving it:
1. **Write Amplification:** Every `INSERT`, `DELETE`, and indexed-column `UPDATE` must modify **every** affected B+ tree index in addition to the table and WAL.
2. **Low Selectivity (High Match Ratio):** When a query matches a large fraction of rows (e.g., >10%–20%), random index-to-heap I/O is far slower than a sequential table scan.
3. **Buffer Pool Pollution & Storage Bloat:** Unused or redundant indexes consume gigabytes of disk, backups, and precious RAM frames in the buffer pool.
4. **Tiny Tables & Lock/Latch Contention:** Scanning a 1-page table is faster than traversing a 2-level index + 1 heap page; hot monotonically increasing index leaf pages can also create latch contention.

## 2. Why It Exists
- Beginners often treat `CREATE INDEX` as a magic "make query fast" button, indexing every column on a table.
- Understanding the **read-vs-write** and **random-vs-sequential I/O** trade-offs separates production-grade database engineering from cargo-cult indexing.

## 3. Intuition & Analogy
Think of a **library catalog**:
- If you have **10 books** on a shelf, walking directly to the shelf (sequential scan) is faster than looking up a card catalog first.
- If you want to read **half the books** in the library, following 5,000 random catalog cards back and forth is slower than just walking down the aisles once in order.
- And if the library buys 1,000 new books every minute, maintaining **15 different cross-referenced card catalogs** brings the librarians (writes) to a grinding halt.

## 4. How It Works

```mermaid
flowchart TD
    Q["Query matches F% of table rows"] --> C{"How selective is F?"}
    C -- "F < ~1-5% (High selectivity)" --> IS["Index Scan: few random heap I/Os -> FAST"]
    C -- "F ~ 5-20% (Medium)" --> BS["Bitmap Heap Scan: sort matching PageIDs -> sequential heap reads"]
    C -- "F > ~20% (Low selectivity)" --> SS["Sequential Scan: read pages once in order -> FASTER than Index Scan!"]
```

### Why Non-SARGable Predicates Bypass Indexes
Even when an index exists, wrapping the indexed column in an expression prevents B+ tree range seeking:
- `WHERE YEAR(created_at) = 2026` -> **Non-SARGable** (must compute `YEAR()` on every row).
- `WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01'` -> **SARGable** (uses B+ tree range scan).
- `WHERE name LIKE '%smith'` -> **Non-SARGable** in a B+ tree (leading wildcard destroys prefix order).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Write Amplification** | Multiplier on disk/WAL writes caused by updating multiple indexes for a single logical row write. |
| **Selectivity** | Fraction of rows matching a predicate (`matching_rows / total_rows`); **high selectivity** means a *small* fraction (e.g., 0.1%). |
| **Sequential vs. Random I/O** | Reading contiguous pages sequentially benefits from OS/SSD prefetching; jumping randomly across heap pages via an index incurs far higher per-row cost. |
| **SARGable** | **S**earch **ARG**ument **able**—a predicate written so the engine can use an index seek (bare column on one side of `=`, `<`, `>`, `BETWEEN`, prefix `LIKE`). |
| **Index Bloat** | Wasted empty/dead space inside index pages left by deletes/updates, lowering fan-out and wasting buffer pool RAM. |
| **Redundant Index** | An index whose leftmost prefix is already covered by another index (e.g., `(a)` when `(a, b)` exists). |

## 6. Worked Example / Numerical
Suppose a table has **$1{,}000{,}000$ rows** across **$20{,}000$ heap pages** (50 rows/page).
Query: `SELECT * FROM users WHERE country = 'US';` where **30% of rows** (300,000 rows) have `country = 'US'`, uniformly distributed.

1. **Sequential Scan:**
   - Reads every page once in contiguous order: **$20{,}000$ sequential I/Os**.
2. **Naive Index Scan on `country`:**
   - Reads ~1,000 index leaf pages + performs up to **300,000 random heap lookups** (hitting almost every one of the 20,000 heap pages ~15 times each!).
   - Even with buffer pool caching, pinning/latching 300,000 heap accesses + random disk reads on cold pages is **much slower** than 20,000 sequential page reads—which is why the cost-based optimizer **rejects** the index and chooses a Sequential Scan!

## 7. Advantages, Disadvantages & Trade-Offs
- **Adding an Index:**
  - *Read Gain:* Turns $O(N)$ scans into $O(\log_p N)$ lookups for selective queries.
  - *Write Cost:* Each extra index adds B+ tree traversal + page modification + WAL logging on every `INSERT`/`DELETE` (and blocks PostgreSQL **HOT updates** if an updated column is indexed).
  - *Memory Cost:* Active index pages compete with table pages in the buffer pool.
  - *Optimizer Cost:* Too many indexes increase query planning time.

## 8. Comparison Table
| Scenario | Use Index? | Why |
| :--- | :---: | :--- |
| **Lookup by unique `email` (1 / 10M rows)** | **Yes** | Ultra-high selectivity (0.00001%); ~4 I/Os vs. full scan. |
| **Filter `is_active = true` (85% of rows)** | **No** (unless partial `WHERE is_active = false` for the 15%!) | Low selectivity; sequential scan is much faster. |
| **Write-heavy audit/log table (zero reads on col)** | **No** | Pure write amplification; use BRIN only on `created_at` if queried. |
| **Small config table (50 rows, 1 page)** | **No** (beyond PK/UNIQUE) | Sequential scan of 1 page beats 2+ index/heap I/Os. |
| **Redundant `(a)` when `(a, b)` exists** | **Drop `(a)`** | `(a, b)` already serves all `WHERE a = ?` queries. |

## 9. Real-World Usage
- **Bulk Loading (`COPY` / ETL):** Production pipelines routinely **drop** secondary indexes before bulk-loading millions of rows, load the table sequentially, and run `CREATE INDEX` afterward (building a B+ tree bottom-up via external sort is **5x–10x faster** and produces 100%-packed pages with zero splits!).
- **PostgreSQL `pg_stat_user_indexes`:** DBAs monitor `idx_scan = 0` to find and drop unused indexes that silently slow down writes and bloat backups.

## 10. Common Misconceptions
1. **"If the optimizer ignores my index and does a Sequential Scan, the optimizer is broken."** — **Usually false!** For low-selectivity filters or tiny tables, a Sequential Scan *is* genuinely faster than an Index Scan. (Check `ANALYZE` statistics if estimates are wrong.)
2. **"Indexes only slow down `INSERT` and `DELETE`, not `UPDATE`."** — **False!** Updating an indexed column requires deleting the old key and inserting the new key in that index—and in PostgreSQL, updating *any* indexed column disables **HOT updates**, forcing **all** indexes on the table to be updated!

## 11. Quick Revision
- Every index incurs **write amplification**, **storage/RAM bloat**, and **planning overhead**.
- **Low selectivity** (matching >10–20% of rows) makes random index-to-heap I/O slower than a sequential scan.
- **Tiny tables** (< a few pages) are faster with sequential scans.
- **Non-SARGable predicates** (`FUNC(col) = ...`, `LIKE '%x'`) bypass standard B+ trees.
- **Drop redundant indexes** (`(a)` when `(a, b)` exists) and **unused indexes** (`idx_scan = 0`).
- For bulk loads, **drop -> load -> rebuild** indexes bottom-up.
- **1-Minute Spoken Interview Answer:** "Indexes speed up selective reads, but every index adds write amplification, storage and buffer-pool bloat, and maintenance overhead on inserts, deletes, and indexed-column updates. Indexes also hurt—or are rightly skipped by the optimizer—when a query has low selectivity (matching more than ~10–20% of rows, where sequential scans beat random heap I/O), when a table is tiny, or when predicates are non-SARGable like `YEAR(col) = 2026`. In write-heavy or bulk-load workloads, dropping unused or redundant indexes—and rebuilding indexes after bulk loads—is essential for throughput."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why would a database ignore an index and choose a Full Table / Sequential Scan instead?</summary>

- **Concise Answer:** When a query matches a large percentage of rows (low selectivity) or the table is very small, reading pages sequentially once is far faster than performing thousands of random index-to-heap I/Os. The cost-based optimizer also skips indexes if predicates are non-SARGable or table statistics are stale.
- **Go Deeper:** Sequential reads trigger OS/controller read-ahead prefetching, whereas random index lookups do not.
- **Likely Follow-Up:** How do you fix stale statistics? *Answer:* Run `ANALYZE table_name;` (PostgreSQL) or `ANALYZE TABLE table_name;` (MySQL).
- **Common Trap:** Forcing index hints in production without checking whether the sequential scan was actually faster.
</details>

<details>
<summary>2. [Basic] How do indexes affect `INSERT`, `UPDATE`, and `DELETE` performance?</summary>

- **Concise Answer:** Every `INSERT` and `DELETE` must update the table *and* every index on that table, multiplying random page writes, latch contention, and WAL volume. An `UPDATE` to an indexed column must update that index—and in PostgreSQL, prevents HOT updates so *all* indexes must be updated.
- **Go Deeper:** On a table with 10 indexes, 1 logical row insert can cause 11+ physical page modifications.
- **Likely Follow-Up:** What is the fastest way to bulk-insert 50 million rows into an indexed table? *Answer:* Drop secondary indexes, bulk-load (`COPY`), then recreate indexes (sorted bottom-up build).
- **Common Trap:** Thinking `UPDATE` only touches the index of the modified column in MVCC heap engines like PostgreSQL.
</details>

<details>
<summary>3. [Intermediate] What makes a query predicate "non-SARGable", and how do you fix it?</summary>

- **Concise Answer:** A predicate is non-SARGable when it wraps the indexed column in a function, arithmetic, or leading wildcard (e.g., `WHERE LOWER(email) = ...`, `WHERE price * 1.1 > 100`, `WHERE name LIKE '%foo'`), preventing B+ tree seek. Fix it by isolating the bare column (`price > 100 / 1.1`) or creating an expression/trigram index.
- **Go Deeper:** Implicit type casting (e.g., comparing a `VARCHAR` column to an integer literal `WHERE phone = 12345`) can also silently disable index usage!
- **Likely Follow-Up:** How can you index `LIKE '%foo%'`? *Answer:* Use a trigram GIN index (`pg_trgm` in PostgreSQL) or a full-text inverted index.
- **Common Trap:** Assuming the optimizer will algebraically invert arbitrary functions like `YEAR(created_at) = 2026`.
</details>

<details>
<summary>4. [Intermediate] How do too many indexes hurt *read* performance too?</summary>

- **Concise Answer:** Index pages compete with hot table pages inside the fixed-size buffer pool RAM. Bloated or excessive indexes evict hot working-set data, lowering buffer-pool hit ratios and causing more disk I/O—and also increase query-planning time.
- **Go Deeper:** Furthermore, redundant indexes `(a)` alongside `(a, b)` waste RAM if different queries happen to pick different ones.
- **Likely Follow-Up:** How do you identify unused indexes in PostgreSQL? *Answer:* Query `pg_stat_user_indexes` for indexes with `idx_scan = 0` (excluding `UNIQUE` constraint indexes) over a representative workload window.
- **Common Trap:** Thinking unused indexes have zero runtime cost if they are never queried.
</details>

<details>
<summary>5. [Intermediate] Why is a partial index often better than a full index for skewed boolean/status columns?</summary>

- **Concise Answer:** If 99% of rows have `status = 'PROCESSED'` and 1% have `status = 'FAILED'`, a full index wastes space on the 99% that queries never seek via index. A partial index `WHERE status = 'FAILED'` is 100x smaller and incurs zero write overhead for `'PROCESSED'` rows.
- **Go Deeper:** Once a failed job is retried and updated to `'PROCESSED'`, it is removed from the partial index, keeping it permanently small.
- **Likely Follow-Up:** Does MySQL support partial indexes? *Answer:* Not directly like PostgreSQL, though you can emulate them with generated `NULL`able columns or functional indexes in MySQL 8.0+.
- **Common Trap:** Building a full B+ tree on a `boolean` column.
</details>

<details>
<summary>6. [Advanced] Why is building a B+ tree after a bulk load faster than inserting into an existing B+ tree?</summary>

- **Concise Answer:** Inserting row-by-row into an existing B+ tree causes random page lookups, frequent 50% page splits, and ~69% average fill factor. Building afterward sorts all keys externally in bulk and writes leaf and internal pages sequentially from left to right at ~90–100% fill factor.
- **Go Deeper:** Sequential writes also generate far less WAL overhead and buffer-pool thrashing.
- **Likely Follow-Up:** What is `fillfactor` used for when rebuilding an index? *Answer:* Setting `fillfactor = 80` leaves 20% free space on each leaf page so subsequent OLTP inserts don't immediately trigger page splits.
- **Common Trap:** Thinking `CREATE INDEX` inserts rows one-by-one into the tree.
</details>

<details>
<summary>7. [Intermediate] Explain index bloat and how it degrades performance.</summary>

- **Concise Answer:** Over time, `DELETE`s and `UPDATE`s leave behind dead tuples and mostly-empty leaf pages that aren't immediately returned to the OS. This increases the number of leaf pages (and sometimes tree height) for the same number of live rows, slowing range scans and wasting buffer-pool RAM.
- **Go Deeper:** In PostgreSQL, `VACUUM` marks space reusable within pages, while `REINDEX CONCURRENTLY` (or `pg_repack`) compacts bloated indexes without blocking reads/writes.
- **Likely Follow-Up:** Why not run `VACUUM FULL` in production? *Answer:* `VACUUM FULL` takes an `ACCESS EXCLUSIVE` lock, blocking all reads and writes on the table until it finishes.
- **Common Trap:** Confusing `VACUUM` (non-blocking space reuse) with `VACUUM FULL` (table-locking rewrite).
</details>

<details>
<summary>8. [Basic] Identify the redundant indexes in this set: `(a)`, `(a, b)`, `(b)`, `(a, b, c)`.</summary>

- **Concise Answer:** `(a)` and `(a, b)` are redundant (unless one of them enforces a `UNIQUE` constraint that `(a, b, c)` does not). `(a, b, c)` already covers all leftmost-prefix queries for `(a)` and `(a, b)`. Keep `(a, b, c)` and `(b)`.
- **Go Deeper:** Note that `(a, b, c)` is slightly wider than `(a, b)`, so if `(a, b, c)` is huge and `c` is rarely queried, you'd check the trade-off—but in almost all cases, dropping `(a)` and `(a, b)` is a clear win.
- **Likely Follow-Up:** Is `(b)` redundant with `(a, b, c)`? *Answer:* No, because `b` is not the leftmost column of `(a, b, c)`.
- **Common Trap:** Dropping `(b)` thinking `(a, b, c)` covers it.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** Rewrite each non-SARGable query so it can use a B+ tree index on the column:
   - (a) `WHERE DATE_TRUNC('day', created_at) = '2026-12-10'`
   - (b) `WHERE age + 5 > 30`
   - **Solution:**
     - (a) `WHERE created_at >= '2026-12-10 00:00:00' AND created_at < '2026-12-11 00:00:00'`
     - (b) `WHERE age > 25`

2. **Problem:** An `events` table receives 50,000 inserts/sec and has 8 secondary indexes. Insert latency is spiking. Give three concrete indexing optimizations.
   - **Solution:**
     1. Audit `pg_stat_user_indexes` / usage stats and drop unused or redundant indexes.
     2. Replace dense B+ tree on `created_at` with a **BRIN** index (near-zero write cost).
     3. Convert broad indexes on skewed flags to **partial indexes** (e.g., `WHERE is_error = true`).

## 14. Further Reading
- [Use The Index, Luke: Slow Indexes & SARGability](https://use-the-index-luke.com/sql/where-clause/functions)
- [PostgreSQL Documentation: Routine Reindexing & Bloat](https://www.postgresql.org/docs/current/routine-reindex.html)
- [PostgreSQL Documentation: Monitoring Index Usage](https://www.postgresql.org/docs/current/monitoring-stats.html)

---
**Navigation:** [Previous: Covering and Composite Indexes](./06-covering-and-composite-indexes.md) | [Module Index](./README.md) | Next: —
