# Indexing Strategies

> How B+Tree, composite, covering (`INCLUDE`), partial, and GIN/GiST indexes accelerate reads from `O(N)` to `O(log N)`—and how over-indexing triggers write amplification under 10x–100x write spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [Data Modeling for Scale](./12-data-modeling-for-scale.md), [SQL](../../01-languages/sql/README.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Plain-English Definition:** An **index** is an auxiliary sorted/hashed data structure that maps column values to physical row locations (or stores the row directly), letting the database find matching records in milliseconds without scanning the entire table.
- **Why It Exists:** Full sequential table scans scale linearly `O(N)`—fine for 10,000 rows, catastrophic for 100 million rows under concurrent traffic. Indexes trade extra disk/RAM space and **write amplification** for logarithmic `O(log N)` reads.

---

## 2. Intuition & Mental Model
Think of a 2,000-page textbook:
- **No index:** To find every mention of `"MVCC"`, you read all 2,000 pages.
- **B+Tree index:** The sorted alphabetical index at the back of the book. You jump to `M` $\rightarrow$ `MVCC` $\rightarrow$ pages `412, 891`, then flip to those exact pages (**heap fetch**).
- **Covering index:** The back-of-the-book index prints the one-sentence definition right next to `"MVCC"`, so you don't even flip to page `412` (**Index-Only Scan**).
- **Write amplification:** Every time you edit a chapter, you must also update 5 different index appendices at the back of the book.

> **Core Invariant:** Every index speeds up matching `SELECT`s and slows down **every** `INSERT`, `UPDATE`, and `DELETE` on that table.

---

## 3. How It Works Inside

```mermaid
flowchart TD
    Q["Query: WHERE tenant_id = 7 AND status = 'OPEN'"] --> R["B+Tree Root Page (in RAM)"]
    R -->|"Branch"| I["Internal Page (in RAM)"]
    I -->|"Leaf Lookup"| L["Leaf Page: (7, 'OPEN') -> Tuple Ptr (heap_page, offset)"]
    L -->|"Normal Index Scan"| H["Heap Table Fetch (Random I/O)"]
    L -->|"Covering Index (INCLUDE amount)"| D["Index-Only Scan (Skip Heap!)"]
```
*Legend: B+Tree traversal from root to leaf, contrasting a standard index scan (requires heap fetch) against a covering index-only scan.*

### Index Types & Mechanics
1. **B+Tree (Default in PostgreSQL / InnoDB):**
   - Balanced tree with high fanout (`~400–500` keys per 8 KB/16 KB page). All values live in doubly-linked **leaf pages**, making both `=` and range scans (`<`, `>`, `BETWEEN`, `ORDER BY`) fast.
   - **Leftmost-Prefix Rule:** A composite index on `(tenant_id, status, created_at)` accelerates queries filtering on `(tenant_id)`, `(tenant_id, status)`, or `(tenant_id, status, created_at)`, but *not* `(status)` alone (unless using PostgreSQL 18's B-tree skip scan on low-cardinality prefixes).
   - **Equality before Range:** Put `=` columns first, range (`>`, `<`) columns last.
2. **Covering Index (`INCLUDE`):**
   - `CREATE INDEX idx ON orders (user_id, created_at) INCLUDE (total_cents, status);`
   - Stores non-key payload columns in leaf pages so the query finishes via an **Index-Only Scan** without touching the heap table.
3. **Partial Index:**
   - `CREATE INDEX idx_pending ON jobs (created_at) WHERE status = 'PENDING';`
   - Indexes only the `1%` of rows that are active/pending instead of 100M completed historical rows—shrinking index RAM footprint by 99x!
4. **GIN (Generalized Inverted Index) & GiST (Generalized Search Tree):**
   - **GIN:** Maps elements *inside* composite values (arrays, `JSONB` keys, full-text `tsvector` tokens) to posting lists of row IDs. Fast reads, **expensive writes** (often buffered in a `pending list` that causes sudden latency spikes when flushed).
   - **GiST:** Lossy balanced tree for overlapping ranges, geospatial (`PostGIS` bounding boxes), and `pg_trgm` fuzzy matching.

---

## 4. Worked Math / Estimation / Simulation

### Example 1: B+Tree Height & Fanout (Why 44 Billion Rows Take Only 4 Hops)
Assumptions:
- Page size: `8 KiB` (`8,192 B`), `~90%` fill factor $\rightarrow$ `~7,372 B` usable per internal page.
- Entry size: `8 B` key (`BIGINT`/`UUID` prefix) + `8 B` child page pointer = `16 B`.
- Fanout `F = 7,372 / 16 ≈ 460` children per node.

Maximum keys by tree height:
- Height `1`: `460` keys
- Height `2`: `460^2 = 211,600` keys
- Height `3`: `460^3 = 97,336,000` keys (`~97M` rows)
- Height `4`: `460^4 = 44,774,560,000` keys (`~44.7B` rows)
- Since the top 2–3 levels (`< 100 MB`) stay pinned in the **buffer pool (RAM)**, even a 10-billion-row lookup needs **at most 1–2 NVMe page reads**!

### Example 2: Write Amplification of Over-Indexing
Assumptions:
- Table has `1` primary key + `5` secondary indexes (`6` B+Trees total).
- Baseline write rate: `10,000` `INSERT`s/sec $\rightarrow$ `10,000 * 6 = 60,000` index leaf updates/sec.
- **10x traffic spike (`100,000` writes/s):** `100,000 * 6 = 600,000` index updates/sec + random leaf page splits + WAL logging! Dropping 3 unused indexes cuts write IOPS in half.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Normal):** Working set of hot B+Tree pages fits in RAM (`shared_buffers` / InnoDB buffer pool); writes batch cleanly in WAL.
- **10x (Spike):**
  - Random UUIDv4 primary keys scatter inserts across *all* leaf pages $\rightarrow$ buffer pool misses explode, causing **cache thrashing** and random NVMe writes.
  - **Adaptation:** Use time-ordered primary keys (**UUIDv7** / Snowflake) so inserts append sequentially to the rightmost leaf page!
- **100x (Flash Crowd / Bulk Ingestion):**
  - Secondary index maintenance (especially GIN indexes) saturates primary CPU and disk IOPS; `HOT` (Heap-Only Tuple) updates fail when indexed columns change.
  - **Adaptation:** Drop redundant/overlapping indexes, convert broad indexes to **partial indexes**, offload search/JSONB queries to OpenSearch/ClickHouse, and shard writes.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Random UUIDv4 B+Tree thrashing** | Write throughput collapses 5x–10x as table outgrows RAM | Random keys dirty random leaf pages across the entire tree | Use **time-ordered keys** (`uuidv7()` in PostgreSQL 18, ULID, Snowflake) |
| **GIN pending-list stall** | Occasional 500 ms–2 s write stalls on `JSONB`/full-text tables | PostgreSQL GIN buffers writes in a pending list and flushes synchronously on one unlucky writer | Lower `gin_pending_list_limit` or tune `autovacuum` / offload to OpenSearch |
| **`CREATE INDEX` locks table** | 100% API downtime during deployment | Standard `CREATE INDEX` acquires a `SHARE` lock, blocking all writes | Always use `CREATE INDEX CONCURRENTLY` (PostgreSQL) or online DDL (`gh-ost`/InnoDB `ALGORITHM=INPLACE`) |
| **Planner ignores index (seq scan)** | Sudden CPU 100% spike when data distribution shifts | Stale table statistics (`ANALYZE`) or low selectivity (`> 10–15%` of table matches) | Run `ANALYZE`, use **partial/composite** indexes, check `EXPLAIN (ANALYZE, BUFFERS)` |

---

## 7. Trade-Offs & Alternatives

| Index Type | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **B+Tree** | Fast `=` and range scans, `ORDER BY` without sort | `O(log N)` random write cost on non-sequential keys | General-purpose OLTP lookups & ranges |
| **Covering (`INCLUDE`)** | Eliminates heap fetch (Index-Only Scan) | Larger index size; blocks `HOT` updates if included column changes | Hot read queries fetching 2–4 columns |
| **Partial** | Tiny footprint (fits in RAM); zero write cost for excluded rows | Only used when query `WHERE` matches predicate | Active queues (`WHERE status = 'OPEN'`), soft-deletes (`WHERE deleted_at IS NULL`) |
| **GIN** | Fast inverted lookup on `JSONB`, arrays, full-text | High write amplification; larger size | Moderate-write `JSONB`/tag filtering (`< 5k` writes/s) |
| **Hash** | `O(1)` equality lookup, compact for long strings | No range scans, no sorting | Exact-match lookups on long URLs/hashes |

---

## 8. When to Use (and When NOT to Use)
- **Use indexes when:** Queries filter/sort selectively (`< 5–10%` of rows) on large tables (`> 10k` rows).
- **Do NOT add an index when:**
  - The table is tiny (`< 1,000` rows—sequential scan is 1 page read).
  - The column has very low cardinality (`boolean` without a partial index) or the table is write-heavy and the query runs once a month in BI (run it on a read replica/OLAP store).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does column order matter in a composite B+Tree index `(a, b)`?</summary>

- **Concise Answer:** A B+Tree sorts by `a` first, then `b` within ties of `a`. Queries filtering on `a` or `(a, b)` can binary-search the tree; queries filtering on `b` alone cannot use the top-level sort order cleanly.
- **Go Deeper:** Put **equality (`=`)** columns before **range (`>`, `<`, `BETWEEN`)** columns. Once a range condition is hit on `a`, `b` values across the matching range are no longer globally sorted.
- **Common Trap:** Creating `(created_at, tenant_id)` for `WHERE tenant_id = 42 AND created_at > '2026-01-01'`—flip it to `(tenant_id, created_at)`!
</details>

<details>
<summary>2. [Intermediate] Why do random UUIDv4 primary keys hurt write performance at scale, and what should you use instead?</summary>

- **Concise Answer:** Random UUIDv4 inserts land on random leaf pages across the entire B+Tree, causing constant buffer-pool cache misses, random disk I/O, and 50%-full page splits.
- **Go Deeper:** Use **time-ordered keys** like **UUIDv7** (native `uuidv7()` in PostgreSQL 18), ULID, or Snowflake IDs so new inserts append sequentially to the hot rightmost leaf pages in RAM.
- **Common Trap:** Thinking UUIDv4 is fine because "SSDs have fast random I/O"—random writes still thrash the RAM buffer pool and trigger massive WAL full-page writes.
</details>

<details>
<summary>3. [Intermediate] What is a Partial Index, and give a real production example?</summary>

- **Concise Answer:** A partial index indexes only rows matching a `WHERE` predicate (e.g., `CREATE INDEX ON orders (created_at) WHERE status = 'PENDING'`).
- **Go Deeper:** If 99.9% of 500M orders are `'COMPLETED'`, indexing only `'PENDING'` orders shrinks the index from ~15 GB to ~15 MB—fitting entirely in L3/RAM and avoiding index writes for completed orders.
- **Common Trap:** Forgetting to include the exact `WHERE status = 'PENDING'` predicate in your application `SELECT`—the query planner won't use the partial index without it.
</details>

<details>
<summary>4. [Advanced] How does a Covering Index (`INCLUDE`) speed up reads, and what is its hidden write-path cost in PostgreSQL?</summary>

- **Concise Answer:** Including payload columns in the index leaf lets PostgreSQL satisfy the query via an **Index-Only Scan** without fetching the heap page (assuming the visibility map bit is set).
- **Go Deeper:** The hidden cost is that modifying an `INCLUDE`d column prevents **HOT (Heap-Only Tuple)** updates, forcing PostgreSQL to insert new entries into *all* indexes on that table.
- **Common Trap:** Blindly `INCLUDE`-ing 10 columns on a frequently updated table, bloating index size and destroying update throughput.
</details>

<details>
<summary>5. [Advanced] Under a 10x write spike, a table with a GIN index on a `JSONB` metadata column experiences periodic 2-second latency freezes. Why?</summary>

- **Concise Answer:** PostgreSQL's GIN `fastupdate` buffers new entries in a `pending list` and flushes them in bulk when the list hits `gin_pending_list_limit` (default 4 MB)—stalling whichever client write triggers the flush.
- **Go Deeper:** Mitigate by disabling `fastupdate` (paying steady small cost per write), lowering the pending list limit, or offloading arbitrary JSONB search to OpenSearch.
- **Common Trap:** Blaming network or lock contention without checking `pg_stat_activity` wait events for GIN pending-list cleanup.
</details>

---

## 10. Further Reading
- [PostgreSQL 18 Indexes Documentation](https://www.postgresql.org/docs/18/indexes.html)
- [Use The Index, Luke! (Markus Winand)](https://use-the-index-luke.com/)

---

**Navigation:** [Prev: Data Modeling for Scale](./12-data-modeling-for-scale.md) | [Module Index](./README.md) | [Next: Transactions & Isolation](./14-transactions-and-isolation.md)
