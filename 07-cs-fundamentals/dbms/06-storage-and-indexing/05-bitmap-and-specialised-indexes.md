# Bitmap and Specialised Indexes

> **Summary:** Beyond general-purpose B+ trees, specialised indexes—such as Bitmap, GIN, GiST, BRIN, and Full-Text inverted indexes—accelerate low-cardinality analytics, multi-value arrays/JSON, spatial data, and massive append-only tables.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [B-Tree and B+ Tree](./03-b-tree-and-b-plus-tree.md) |
| **Interview Importance** | Editorial judgement: Common |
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
Specialised indexes trade general-purpose OLTP balance for dramatic speedups on specific data types or query patterns:
1. **Bitmap Index:** Stores a bit array (1 bit per row) for each distinct value of a low-cardinality column; multi-column `AND`/`OR`/`NOT` filters become fast CPU bitwise operations.
2. **Inverted Index (GIN — Generalized Inverted Index):** Maps each element/token (words in text, keys in JSONB, elements in an array) to a sorted posting list of matching Row IDs.
3. **Spatial / Tree Index (GiST / R-Tree):** Balances overlapping bounding boxes or predicates for 2D/geo coordinates, ranges, and nearest-neighbor queries.
4. **BRIN (Block Range Index):** Stores `(min, max)` summary metadata per contiguous range of disk blocks (sparse index for huge, naturally ordered tables).
5. **Partial & Expression Indexes:** Index only rows matching a `WHERE` predicate (e.g., `WHERE deleted_at IS NULL`) or precomputed expressions (e.g., `LOWER(email)`).

## 2. Why It Exists
- A B+ tree excels at scalar 1D comparisons (`=`, `<`, `>`), but struggles with:
  - **Low-cardinality analytical filters** combined with `AND`/`OR` (`WHERE gender='F' AND region='EU' AND tier='PRO'`).
  - **Multi-valued columns** (`JSONB`, `TEXT[]`, full-text search) where one row contains dozens of searchable tokens.
  - **2D+ geometry** (`ST_Contains`, `distance < 5 km`) where no 1D total order preserves 2D proximity.
  - **Multi-terabyte append-only logs** where a dense B+ tree is larger than RAM.

## 3. Intuition & Analogy
- **Bitmap Index:** A **school attendance grid**—columns are days/statuses, rows are students, and each cell is a single checkmark (`1`) or blank (`0`). Finding students who were *Present* on Monday **AND** *Absent* on Tuesday is just laying two transparent grids on top of each other.
- **Inverted Index (GIN):** The **glossary at the back of a cookbook**—listing each ingredient (`garlic`, `basil`) followed by every recipe page where it appears.
- **BRIN:** Signs on **highway mile-marker exits** ("Exits 100–150")—tiny signs that let you skip entire stretches of highway if your exit isn't in that range.

## 4. How It Works

### Bitmap Index Bitwise Filtering
```text
RowID | Region | Tier       Bitmap Region:          Bitmap Tier:
  0   | EU     | PRO        EU: 1 0 1 0 1           PRO:  1 1 0 0 1
  1   | US     | PRO        US: 0 1 0 1 0           FREE: 0 0 1 1 0
  2   | EU     | FREE
  3   | US     | FREE       Query: WHERE Region = 'EU' AND Tier = 'PRO'
  4   | EU     | PRO        Bitwise AND:  10101 & 11001 = 10001  --> Rows {0, 4}
```

### Inverted Index (GIN) Flow
```mermaid
flowchart LR
    Q["Query: tags @> ARRAY['dbms', 'sql']"] --> G1["Lookup 'dbms' -> Posting List [1, 4, 9, 42]"]
    Q --> G2["Lookup 'sql' -> Posting List [2, 4, 15, 42]"]
    G1 --> I["Intersect sorted posting lists -> [4, 42]"]
    G2 --> I
    I --> H["Fetch heap rows 4 and 42"]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Cardinality** | Number of distinct values in a column (low cardinality = few distinct values, e.g., `status`, `country`). |
| **Bitmap Index** | Index representing each distinct key value as a bit-vector of length $N$ rows (often compressed via Roaring Bitmaps or WAH). |
| **Posting List** | Sorted list of Row IDs containing a specific token/element in an inverted index. |
| **GIN (Generalized Inverted Index)** | PostgreSQL's inverted index for composite/multi-valued types (`JSONB`, arrays, `tsvector` full-text). |
| **GiST (Generalized Search Tree)** | Balanced tree framework supporting custom geometric/range predicates (`&&`, `<->` nearest neighbor). |
| **BRIN (Block Range Index)** | Tiny sparse index storing `(min, max)` per block range (e.g., 128 pages). |
| **Partial Index** | B+ tree (or other index) built only over rows satisfying a `WHERE` filter, shrinking index size and write cost. |

## 6. Worked Example / Numerical

### Bitmap Index Size vs. B+ Tree Size
Suppose a data warehouse fact table has **$N = 10{,}000{,}000$ rows** and a `status` column with **cardinality $C = 4$** (`PENDING`, `PAID`, `SHIPPED`, `CANCELLED`).

1. **Uncompressed Bitmap Index:**
   - Each bit-vector needs $10{,}000{,}000\text{ bits} = 1{,}250{,}000\text{ bytes} \approx 1.19\text{ MB}$.
   - Total for 4 distinct values: $4 \times 1{,}250{,}000 = 5{,}000{,}000\text{ bytes} \approx \mathbf{4.77\text{ MB}}$!
   - With compression (e.g., Roaring Bitmaps or Run-Length Encoding), sparse or clustered bitmaps shrink even further.
   - `COUNT(*) WHERE status = 'PAID'` simply runs a CPU `POPCNT` (population count) instruction over 1.19 MB in RAM—taking **under a millisecond** without touching table rows!

2. **Standard B+ Tree Index (for comparison):**
   - Each leaf entry stores at least `status` + `RID/PK` + slot/overhead (~16–24 bytes per row).
   - At 70% fill factor: $10{,}000{,}000 \times 20 / 0.70 \approx \mathbf{285\text{ MB}}$—roughly **60x larger** than the uncompressed bitmap!

## 7. Advantages, Disadvantages & Trade-Offs
- **Bitmap Index:**
  - *Pros:* Tiny size for low-cardinality columns; blazingly fast multi-column `AND`/`OR`/`COUNT` via bitwise CPU instructions.
  - *Cons:* **Terrible for concurrent OLTP writes**—modifying a single row locks an entire compressed bitmap chunk/segment, causing severe lock contention; explodes in size on high-cardinality columns.
- **GIN / Inverted Index:**
  - *Pros:* Fast containment (`@>`), array overlap, and full-text search.
  - *Cons:* Expensive synchronous updates (one row insert may update 50 tokens); often mitigated via a `pending list` (`fastupdate` in PostgreSQL).
- **BRIN:**
  - *Pros:* Kilobytes instead of gigabytes; almost zero write overhead.
  - *Cons:* Only effective when physical row order correlates strongly with the indexed column.

## 8. Comparison Table
| Index Type | Best Workload | Cardinality / Data Type | Concurrent OLTP Write Cost | Storage Footprint |
| :--- | :--- | :--- | :--- | :--- |
| **B+ Tree** | General OLTP point & range | High / Scalar | Moderate | Moderate–Large |
| **Bitmap** | OLAP multi-filter `AND`/`OR`, `COUNT` | **Low** (e.g., 2–1,000) | **Very Poor** (lock contention) | **Very Small** (low card.) |
| **GIN (Inverted)** | Full-text, `JSONB`, arrays | Multi-valued / Tokens | High (buffered via pending list) | Moderate–Large |
| **GiST / R-Tree** | Geo/Spatial, ranges, KNN | 2D+ / Overlapping intervals | Moderate | Moderate |
| **BRIN** | Append-only time-series / logs | Physically correlated | **Near Zero** | **Tiny** (KB) |

## 9. Real-World Usage
- **Oracle & Data Warehouses (ClickHouse, Druid, Snowflake):** Use bitmap / roaring-bitmap indexes extensively for read-mostly OLAP star schemas.
- **PostgreSQL:**
  - Does **not** store persistent bitmap indexes on disk; instead, its query planner builds **in-memory transient Bitmaps** on the fly from B+ tree scans (`Bitmap Index Scan` + `BitmapAnd`/`BitmapOr` + `Bitmap Heap Scan`) to combine multiple indexes!
  - Uses **GIN** for `JSONB`/`tsvector`/`ARRAY`, **GiST** (and SP-GiST) for PostGIS geometry and `EXCLUDE` range constraints, and **BRIN** for multi-TB time-series tables.
- **Elasticsearch / Lucene:** Built fundamentally on **inverted indexes** + FSTs + roaring bitmaps (for filter caching).

## 10. Common Misconceptions
1. **"Bitmap indexes are great for OLTP `status` columns in PostgreSQL/MySQL."** — **False!** Neither PostgreSQL nor MySQL InnoDB even offers persistent on-disk bitmap indexes because concurrent OLTP updates on bitmap segments cause terrible lock contention. (PostgreSQL *does* build temporary in-memory bitmaps during `Bitmap Heap Scan`.)
2. **"GIN indexes are always better than B+ trees for `JSONB`."** — If you only ever query one specific scalar path (`data->>'user_id'`), an **expression B+ tree** on `(data->>'user_id')` is smaller and faster than indexing the entire `JSONB` document with GIN.

## 11. Quick Revision
- **Bitmap indexes** shine on **low-cardinality OLAP** columns (`AND`/`OR`/`COUNT`), but suffer severe **write lock contention** in OLTP.
- **Inverted indexes (GIN)** map tokens/elements to posting lists—ideal for full-text, `JSONB`, and arrays.
- **GiST / R-Tree** handle 2D spatial data, intervals, and nearest-neighbor (`<->`) queries.
- **BRIN** stores `(min, max)` per block range—tiny and near-zero write cost for physically ordered time-series tables.
- **Partial indexes** (`WHERE ...`) shrink index size and write amplification by indexing only the hot subset of rows.
- **1-Minute Spoken Interview Answer:** "While B+ trees handle most 1D scalar queries, specialised indexes solve workloads where B+ trees struggle. Bitmap indexes store one bit-vector per distinct value, turning multi-column OLAP filters and counts into fast bitwise CPU operations—though they're bad for OLTP writes due to lock contention. Inverted indexes like PostgreSQL's GIN map tokens to posting lists for full-text, arrays, and JSONB. GiST handles 2D spatial and range overlap queries, and BRIN stores min-max summaries per block range for massive append-only time-series tables."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why are persistent bitmap indexes used in OLAP data warehouses but avoided in OLTP systems?</summary>

- **Concise Answer:** In OLAP, data is bulk-loaded and read-mostly, so bitmap indexes compress well and evaluate complex `AND`/`OR` filters via fast bitwise operations. In OLTP, updating a single row's bit requires locking a whole compressed bitmap segment, creating severe concurrency bottlenecks.
- **Go Deeper:** High-cardinality OLTP columns (like `user_id`) would also create millions of bit-vectors, wasting massive space unless heavily compressed.
- **Likely Follow-Up:** Does PostgreSQL use bitmaps at all? *Answer:* Yes—transient in-memory **Bitmap Index Scans** combine results from multiple B+ trees before visiting heap pages in physical page order.
- **Common Trap:** Recommending a bitmap index for a high-concurrency OLTP `orders.status` column.
</details>

<details>
<summary>2. [Basic] What is an inverted index, and what queries does it accelerate?</summary>

- **Concise Answer:** An inverted index maps each content element (a word, JSON key-value pair, or array tag) to a sorted posting list of Row/Document IDs containing it. It accelerates full-text search, array containment (`@>`), and `JSONB` queries.
- **Go Deeper:** In PostgreSQL, this is implemented as **GIN** (Generalized Inverted Index).
- **Likely Follow-Up:** Why is it called "inverted"? *Answer:* A normal ("forward") index maps `Document -> Words`; an inverted index flips it to map `Word -> Documents`.
- **Common Trap:** Using a standard B+ tree on a `TEXT` column expecting `LIKE '%keyword%'` to use the index (B+ trees only support prefix `LIKE 'keyword%'`).
</details>

<details>
<summary>3. [Intermediate] Explain PostgreSQL's `Bitmap Index Scan` + `Bitmap Heap Scan`.</summary>

- **Concise Answer:** When a query filters on multiple B+ tree indexes (or a moderately selective index), PostgreSQL scans the index(es) to build an in-memory bitmap of matching heap PageIDs/offsets, combines them with bitwise `AND`/`OR`, and then reads the heap pages in **sequential physical order** (`Bitmap Heap Scan`) to avoid random I/O.
- **Go Deeper:** If the bitmap exceeds `work_mem`, it becomes "lossy" (tracking only PageIDs instead of exact tuple offsets), requiring a recheck of tuples on those pages.
- **Likely Follow-Up:** Why is `Bitmap Heap Scan` faster than `Index Scan` for medium selectivity (e.g., 5% of rows)? *Answer:* An `Index Scan` jumps randomly back and forth to heap pages (often revisiting the same page multiple times); a `Bitmap Heap Scan` visits each matching page once in ascending order.
- **Common Trap:** Confusing PostgreSQL's transient runtime `Bitmap Index Scan` with an on-disk Oracle-style bitmap index.
</details>

<details>
<summary>4. [Intermediate] When should you use a Partial Index?</summary>

- **Concise Answer:** Use a partial index (`CREATE INDEX ... ON orders(created_at) WHERE status = 'PENDING'`) when queries consistently target a small, well-defined subset of rows (e.g., active/unprocessed items or non-null values). It keeps the index tiny, RAM-resident, and avoids index write overhead for all other rows.
- **Go Deeper:** Partial `UNIQUE` indexes are also great for soft-delete schemas (`UNIQUE(email) WHERE deleted_at IS NULL`).
- **Likely Follow-Up:** Why might the query planner ignore a partial index? *Answer:* If the query's `WHERE` clause does not logically imply the index's `WHERE` predicate.
- **Common Trap:** Forgetting to include the exact predicate (or a stricter one) in the query `WHERE` clause.
</details>

<details>
<summary>5. [Intermediate] How does a BRIN index work, and when does it fail?</summary>

- **Concise Answer:** BRIN divides a table into contiguous ranges of disk pages (e.g., 128 pages) and stores only the `(min, max)` values for each range. It excels on huge append-only tables where physical order matches the column (e.g., `created_at`), but fails if rows are randomly ordered or updated/moved across pages.
- **Go Deeper:** A BRIN index on a 1 TB table might be only a few hundred kilobytes.
- **Likely Follow-Up:** Does BRIN eliminate reading irrelevant heap pages? *Answer:* Yes—if a range's `[min, max]` doesn't overlap the query filter, the entire 128-page range is skipped.
- **Common Trap:** Using BRIN on a `UUID` or randomly distributed `user_id` column.
</details>

<details>
<summary>6. [Intermediate] Compare GIN vs. GiST in PostgreSQL.</summary>

- **Concise Answer:** GIN is an inverted index optimized for multi-valued containment (`JSONB`, arrays, full-text) with very fast reads and slower writes. GiST is a balanced search-tree framework optimized for geometric/spatial data, range overlaps (`daterange`), and nearest-neighbor (`<->`) queries, with faster updates than GIN.
- **Go Deeper:** For full-text search, GIN is ~3x faster to query than GiST, while GiST is smaller and faster to update.
- **Likely Follow-Up:** Which index supports `EXCLUDE USING ...` constraints for non-overlapping hotel bookings? *Answer:* **GiST** (e.g., `EXCLUDE USING gist (room_id WITH =, during WITH &&)`).
- **Common Trap:** Using GIN for 2D PostGIS geometry queries.
</details>

<details>
<summary>7. [Advanced] How does PostgreSQL's `fastupdate` pending list mitigate GIN write amplification?</summary>

- **Concise Answer:** Instead of immediately inserting 50 tokens into the main GIN B+ tree on every row insert, `fastupdate` appends new entries to an unsorted **pending list** and merges them into the main GIN tree in bulk when the list fills (`gin_pending_list_limit`) or during `VACUUM`.
- **Go Deeper:** The trade-off is that read queries must scan the unsorted pending list in addition to the main GIN tree, and the query that triggers a full pending-list cleanup can experience a latency spike.
- **Likely Follow-Up:** When would you turn `fastupdate = off`? *Answer:* On read-latency-sensitive workloads with moderate write rates where predictable query latency matters more than peak insert speed.
- **Common Trap:** Assuming GIN writes are always as cheap as B+ tree writes.
</details>

<details>
<summary>8. [Basic] How can you index a case-insensitive email lookup (`WHERE LOWER(email) = 'a@b.com'`)?</summary>

- **Concise Answer:** Create an **expression (functional) index** on `LOWER(email)`: `CREATE INDEX idx_users_email_lower ON users (LOWER(email))`. A plain index on `email` is skipped because wrapping a column in a function prevents standard B+ tree range/equality matching.
- **Go Deeper:** In PostgreSQL, you can also use a case-insensitive collation or `citext`, while MySQL's default collations (e.g., `utf8mb4_0900_ai_ci`) are already case-insensitive.
- **Likely Follow-Up:** Does `WHERE id + 1 = 10` use an index on `id`? *Answer:* Usually no—rewrite predicates to keep the indexed column bare (`WHERE id = 9`) so the query is **SARGable**.
- **Common Trap:** Creating an index on `email` and wondering why `WHERE LOWER(email) = ...` still does a sequential scan.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** A `logs` table has 2 billion rows (~1.5 TB), appended strictly in `timestamp` order. Storage is tight, and queries always filter `WHERE timestamp >= NOW() - INTERVAL '1 hour'`. Which index type should you choose and why?
   - **Solution:** A **BRIN** index on `timestamp`. Because the table is physically ordered by `timestamp`, BRIN will take only a few megabytes (vs. ~40+ GB for a B+ tree), add near-zero write overhead, and skip 99.9%+ of block ranges.

2. **Problem:** A `users` table has 50M rows, of which only 200,000 have `is_vip = true`. Queries frequently run `SELECT id, email FROM users WHERE is_vip = true AND last_login > ...`. What index is optimal?
   - **Solution:** A **partial composite covering index**:
     ```sql
     CREATE INDEX idx_vip_login ON users (last_login) INCLUDE (email) WHERE is_vip = true;
     ```
     It indexes only the 200K VIP rows (0.4% of the table) and supports index-only scans.

## 14. Further Reading
- [PostgreSQL Documentation: Index Types (B-Tree, Hash, GiST, SP-GiST, GIN, BRIN)](https://www.postgresql.org/docs/current/indexes-types.html)
- [PostgreSQL Documentation: Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
- [Roaring Bitmaps Specification](https://roaringbitmap.org/)

---
**Navigation:** [Previous: Hashing (Static and Extendible)](./04-hashing-static-and-extendible.md) | [Module Index](./README.md) | [Next: Covering and Composite Indexes](./06-covering-and-composite-indexes.md)
