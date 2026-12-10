# Ordered Indexes (Dense, Sparse, Clustered, Non-Clustered)

> **Summary:** Ordered indexes store sorted `(search_key, pointer)` entries to accelerate lookups; they are classified as dense or sparse by entry coverage, and as clustered or non-clustered by whether the table's physical row order matches the index order.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [File Organisation](./01-file-organisation.md) |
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
An **ordered index** is an auxiliary sorted structure of `(search_key, pointer)` pairs used to locate rows without scanning the entire data file. It is categorized along two independent axes:
1. **Density:**
   - **Dense Index:** Contains an index entry for **every search-key value** (or every record) in the data file.
   - **Sparse Index:** Contains an index entry for **only some search-key values**—typically one entry per data page (pointing to the first/smallest key on that page). Requires the data file to be physically sorted on that key.
2. **Physical Ordering (Clustering):**
   - **Clustered (Primary) Index:** The physical order of rows in the data file matches the sort order of the index. A table can have **at most one** clustered index.
   - **Non-Clustered (Secondary) Index:** The index is sorted by its search key, but the underlying data rows are **not** physically ordered by that key (e.g., an index on `email` when rows are ordered by `id` or stored in a heap). A table can have **many** non-clustered indexes.

> **Important Note:** A **clustered index is NOT "faster for everything."** While it excels at range scans on the clustering key and avoids an extra RID hop on primary-key lookups, it can be **slower** than a non-clustered covering index for narrow queries (fewer keys fit per leaf page because full rows live in the leaves) and suffers expensive page splits on random inserts (e.g., UUIDv4 primary keys).

## 2. Why It Exists
- Index entries `(key, pointer)` are much smaller than full table rows, so far more entries fit per page—shrinking binary-search or tree height dramatically.
- Separating **clustered** vs. **non-clustered** lets a table optimize one physical order (often the primary key or time-series key) while still supporting fast lookups on many other columns.

## 3. Intuition & Analogy
- **Dense Index:** The **index at the back of a textbook** listing every single topic and its exact page number—larger, but you know immediately if a topic exists without opening the chapter.
- **Sparse Index:** The **chapter Table of Contents** listing only the first topic/page of each chapter—tiny, works only because chapters are in sorted order; to find a specific sub-topic, you jump to the chapter's start page and scan forward.
- **Clustered vs. Non-Clustered:** A **dictionary** is physically clustered alphabetically (`A`–`Z`). An index of "words by origin language" at the back is **non-clustered**—the index is sorted by language, but the definitions themselves are scattered throughout the dictionary.

## 4. How It Works

```text
SPARSE (Clustered) INDEX               DENSE (Non-Clustered) INDEX
Data file MUST be sorted on key        Data file is unordered (heap)

Index Page        Data Page 0          Index Page        Heap Page 0
+----+-----+      +----+--------+      +----+-------+    +----+--------+
| 10 | P0  | ---> | 10 | Alice  |      | 10 | (P0,0)| -> | 10 | Alice  |
| 30 | P1  | --+  | 20 | Bob    |      | 20 | (P1,1)|-+  | 40 | Dave   |
+----+-----+   |  +----+--------+      | 30 | (P1,0)| |  +----+--------+
               |  Data Page 1          | 40 | (P0,1)| |  Heap Page 1
               +> +----+--------+      +----+-------+ |  +----+--------+
                  | 30 | Carol  |                     |  | 30 | Carol  |
                  | 40 | Dave   |                     +> | 20 | Bob    |
                  +----+--------+                        +----+--------+
```

### Multi-Level Indexes
When even a single-level sparse or dense index grows to hundreds or thousands of pages, we build an index *on top of* the index (always sparse above level 1), forming a **multi-level index**—which naturally generalizes into a **B+ tree**.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Dense Index** | Index with an entry for every record/key value in the table; works on both sorted and unsorted data files. |
| **Sparse Index** | Index with entries for only a subset of keys (e.g., one per data block); requires the data file to be physically sorted on the index key. |
| **Clustered Index** | Index whose key order dictates the physical order of rows in the data file (at most one per table). |
| **Non-Clustered Index** | Separate index whose order differs from the physical row order; leaf entries hold pointers (RID or PK) to the data rows. |
| **Primary Index** | Textbook term for a sparse index on the ordering key (usually unique) of a sequential file. |
| **Secondary Index** | Textbook term for a dense, non-clustered index on a non-ordering field. |

## 6. Worked Example / Numerical
Using our table from the previous note:
- $N = 1{,}000{,}000$ records, blocking factor $bfr = 40 \implies b = 25{,}000$ data pages.
- Page size $B = 4096$ bytes.
- Index entry size = $10\text{ B (key)} + 6\text{ B (pointer)} = 16\text{ B}$.
- Index blocking factor: $bfr_{\text{idx}} = \lfloor 4096 / 16 \rfloor = 256$ entries/page.

Compare **Dense** vs. **Sparse** single-level index:
1. **Dense Index:**
   - Entries needed = $1{,}000{,}000$ (one per record).
   - Index pages = $\lceil 1{,}000{,}000 / 256 \rceil = 3{,}907$ pages.
   - Binary search on index = $\lceil \log_2(3{,}907) \rceil = 12$ page I/Os + $1$ data page I/O = **13 I/Os**.
2. **Sparse Index (1 entry per data page):**
   - Entries needed = $25{,}000$ (one per data page).
   - Index pages = $\lceil 25{,}000 / 256 \rceil = 98$ pages.
   - Binary search on index = $\lceil \log_2(98) \rceil = 7$ page I/Os + $1$ data page I/O = **8 I/Os**.

Notice how a sparse index is **~40x smaller** ($98$ vs. $3{,}907$ pages) and saves **5 I/Os**—and if we add a second level on top ($\lceil 98 / 256 \rceil = 1$ root page), it drops to **3 I/Os total**!

## 7. Advantages, Disadvantages & Trade-Offs
- **Dense Index:**
  - *Pros:* Can answer existence checks (`COUNT`, `EXISTS`) from the index alone without touching data pages; works on unclustered/heap files.
  - *Cons:* Larger storage footprint; every insert/delete must update the index.
- **Sparse Index:**
  - *Pros:* Tiny footprint, fewer I/Os, lower write overhead (only updated when a new page is allocated or the first key on a page changes).
  - *Cons:* Requires physically sorted data; cannot answer `EXISTS` without reading the data page.
- **Clustered vs. Non-Clustered:**
  - *Clustered Pros:* Zero extra RID/PK lookup hop for PK queries; contiguous disk pages for range scans on the clustering key.
  - *Clustered Cons:* Only one per table; random-key inserts (e.g., UUIDv4) cause page splits and fragmentation; full rows in B+ tree leaves reduce fan-out for wide tables.

## 8. Comparison Table
| Property | Dense Index | Sparse Index | Clustered Index | Non-Clustered Index |
| :--- | :--- | :--- | :--- | :--- |
| **Entries** | One per record/key | One per data page | Typically 1 per row (InnoDB) or 1 per page | One per row |
| **Requires Sorted Data?** | No | Yes | Yes (defines physical order) | No |
| **Max per Table** | Multiple | Multiple (if data order matches, practically 1) | **1** | Many |
| **Space Overhead** | Larger | Much smaller | Low (data *is* the leaf) | Additional structure |
| **Point Lookup** | Index + data hop | Index + data hop | Direct to data in leaf | Index + RID/PK hop (unless covering) |

## 9. Real-World Usage
- **MySQL (InnoDB):** Every table has **one clustered B+ tree** (the primary key). Secondary indexes are **non-clustered dense B+ trees** whose leaf entries store `(secondary_key, primary_key)`—meaning a non-covering secondary index lookup does two B+ tree traversals (secondary -> PK).
- **PostgreSQL:** All B-tree indexes are **non-clustered dense indexes** pointing to heap `(PageID, Offset)` TIDs. `BRIN` (Block Range Index) is a **sparse** index storing `(min, max)` per block range.
- **SQL Server:** Explicitly lets you choose `CREATE CLUSTERED INDEX` (at most one) and `CREATE NONCLUSTERED INDEX` (many).

## 10. Common Misconceptions
1. **"A clustered index is always faster for every query."** — **False!** A clustered index is faster for range scans on the clustering key and PK point lookups, *not* for everything. If you scan a narrow column (`SELECT email FROM users`) on a wide table, a non-clustered index on `email` packs far more entries per page and reads fewer I/Os than scanning the wide clustered table. Also, random inserts into a clustered index (e.g., UUIDv4 PK) cause severe page-split overhead.
2. **"Primary key and clustered index are the exact same thing."** — **False!** In PostgreSQL, the PK is a *non-clustered* index on a heap table. In SQL Server, you can make a non-PK column the clustered index and keep the PK non-clustered. Only InnoDB forces the PK to be clustered.
3. **"A sparse index can be built on a heap file."** — **False!** If the data file is unsorted, a key between two sparse entries could be anywhere on disk, making a sparse index invalid.

## 11. Quick Revision
- **Dense index:** Entry for every key; works on unsorted data; supports index-only existence checks.
- **Sparse index:** Entry per data block; requires physically sorted data; much smaller.
- **Clustered index:** Defines physical row order (max 1 per table); **not** faster for everything (suffers on random inserts and wide-table scans of non-key columns).
- **Non-clustered index:** Separate sorted structure pointing to rows via RID (PostgreSQL) or PK (InnoDB).
- **1-Minute Spoken Interview Answer:** "Ordered indexes are classified by density and clustering. A dense index has an entry for every record and works on any file, while a sparse index has one entry per data page—making it much smaller—but requires the data file to be physically sorted. Separately, a clustered index dictates the physical sort order of the table itself, so a table can have at most one, whereas non-clustered indexes are separate structures holding pointers to the rows. A clustered index isn't faster for everything: it shines on clustering-key range scans and PK lookups, but random inserts cause page splits and wide rows reduce leaf density compared to a narrow non-clustered covering index."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a dense index and a sparse index?</summary>

- **Concise Answer:** A dense index contains an entry for every search-key value (or record) in the data file, whereas a sparse index contains entries for only some keys—typically one per data page. Sparse indexes are much smaller but require the data file to be physically sorted on the index key.
- **Go Deeper:** Because a dense index has every key, it can determine whether a key exists without reading the data file.
- **Likely Follow-Up:** Can you build a sparse index on a non-clustering column? *Answer:* No, because the data file isn't physically sorted by that column.
- **Common Trap:** Thinking a sparse index is simply a dense index with some keys deleted randomly.
</details>

<details>
<summary>2. [Basic] Why can a table have at most one clustered index?</summary>

- **Concise Answer:** A clustered index determines the actual physical sort order of the table's rows on disk. Since a set of rows can only be physically stored in one order at a time, only one clustered index is possible per table.
- **Go Deeper:** To support fast queries on other columns, you create non-clustered (secondary) indexes, which maintain their own sorted order and point back to the rows.
- **Likely Follow-Up:** How do you physically order a table by two different keys? *Answer:* You can't on one table; you'd have to maintain a materialized view or duplicate projection table ordered by the second key.
- **Common Trap:** Confusing a composite clustered index `(a, b)` (which is still *one* order: lexicographical on `(a, b)`) with having two clustered indexes.
</details>

<details>
<summary>3. [Intermediate] Is a clustered index always faster than a non-clustered index? Give counterexamples.</summary>

- **Concise Answer:** No—a clustered index is not faster for everything. It is slower than a narrow non-clustered covering index when scanning a small subset of columns on a wide table, and it incurs higher write overhead on random-key inserts (like UUIDv4) due to page splits.
- **Go Deeper:** In InnoDB, every secondary index stores the clustering key in its leaf. If your clustered PK is a wide `VARCHAR(100)`, every secondary index becomes bloated too.
- **Likely Follow-Up:** When *is* a clustered index clearly faster? *Answer:* Range queries (`WHERE id BETWEEN 1000 AND 2000`) and single-row PK lookups that need multiple columns from the row.
- **Common Trap:** Answering "Yes, clustered is always faster because there's no pointer lookup."
</details>

<details>
<summary>4. [Intermediate] Compare how InnoDB and PostgreSQL implement secondary (non-clustered) index lookups.</summary>

- **Concise Answer:** PostgreSQL secondary indexes store physical `(PageID, Slot)` TIDs pointing directly to the heap page (1 hop after the index). InnoDB secondary indexes store the logical Primary Key, requiring a second B+ tree traversal through the clustered index to fetch the row.
- **Go Deeper:** InnoDB's design avoids updating all secondary indexes when a clustered leaf page splits, whereas PostgreSQL must update indexes on non-HOT updates when a row moves.
- **Likely Follow-Up:** How can InnoDB avoid that second B+ tree lookup? *Answer:* With a covering index (index-only scan) where all needed columns are in the secondary index.
- **Common Trap:** Assuming all DBMSs store physical RIDs in secondary indexes.
</details>

<details>
<summary>5. [Intermediate] Why are multi-level indexes always sparse at level 2 and above?</summary>

- **Concise Answer:** Level 1 (the bottom index level) is already physically sorted by the search key across its index pages. Therefore, level 2 only needs one entry per level-1 index page, making all upper levels sparse and drastically shrinking total height.
- **Go Deeper:** This is exactly how internal nodes of a B+ tree work—they act as sparse routing levels above the leaf level.
- **Likely Follow-Up:** How many entries are in a level-2 index for a level-1 index of 1,000 pages? *Answer:* 1,000 entries (one per level-1 page).
- **Common Trap:** Thinking a multi-level dense index repeats every record key at the root level.
</details>

<details>
<summary>6. [Basic] What is the difference between a Primary Key and a Clustered Index?</summary>

- **Concise Answer:** A Primary Key is a logical integrity constraint (`UNIQUE` + `NOT NULL`), while a Clustered Index is a physical storage layout that orders table rows on disk. They often coincide (and InnoDB forces the PK to be clustered), but in PostgreSQL the PK is non-clustered and in SQL Server they can be on different columns.
- **Go Deeper:** Choosing a sequential surrogate key (`BIGINT GENERATED ALWAYS AS IDENTITY`) as the clustered key prevents page splits on insert.
- **Likely Follow-Up:** What happens in InnoDB if you create a table with no Primary Key? *Answer:* InnoDB picks the first `UNIQUE NOT NULL` index, or generates a hidden 6-byte `ROW_ID` clustered index.
- **Common Trap:** Using the two terms interchangeably across all DBMSs.
</details>

<details>
<summary>7. [Intermediate] When would you choose a sparse index (like PostgreSQL BRIN) over a dense B+ tree?</summary>

- **Concise Answer:** When a multi-terabyte table is naturally append-only or physically correlated with a column (like `created_at` on an IoT log table). A sparse BRIN index stores only `(min, max)` per 128-page range, taking kilobytes instead of gigabytes while still skipping irrelevant ranges.
- **Go Deeper:** BRIN has near-zero insert overhead because it only updates a summary entry if a new row expands the block range's min/max.
- **Likely Follow-Up:** What happens if rows are inserted with random `created_at` values? *Answer:* Every block range's `[min, max]` widens to cover almost everything, and BRIN becomes ineffective.
- **Common Trap:** Using BRIN on an unordered column like `user_id` or `email`.
</details>

<details>
<summary>8. [Advanced] Why does a wide clustered key hurt secondary indexes in InnoDB?</summary>

- **Concise Answer:** Because every InnoDB secondary index leaf stores `(secondary_key, clustered_key)` as its row pointer, a wide clustered key (e.g., 36-byte UUID string) bloats every secondary index on the table, reducing their fan-out and increasing buffer-pool pressure.
- **Go Deeper:** Using an 8-byte `BIGINT` or binary-packed UUIDv7 (time-ordered) keeps both the clustered index sequential and secondary indexes compact.
- **Likely Follow-Up:** Does PostgreSQL have this exact secondary-index bloat issue with wide PKs? *Answer:* No, PostgreSQL secondary indexes store a fixed 6-byte `ctid` regardless of PK width.
- **Common Trap:** Ignoring secondary index size when choosing a string/UUID primary key in MySQL.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** A sorted data file has $b = 10{,}000$ blocks and $N = 200{,}000$ records. Page size $B = 4096$ B, key = $12$ B, pointer = $4$ B. How many blocks does (a) a single-level sparse index and (b) a single-level dense index occupy?
   - **Solution:**
     - Index blocking factor $bfr_{\text{idx}} = \lfloor 4096 / (12 + 4) \rfloor = 256$ entries/block.
     - (a) Sparse index (1 entry per data block): $\lceil 10{,}000 / 256 \rceil = 40$ blocks.
     - (b) Dense index (1 entry per record): $\lceil 200{,}000 / 256 \rceil = 782$ blocks.

2. **Problem:** You have a 500M-row `events(id UUIDv4 PK, user_id BIGINT, created_at TIMESTAMPTZ, payload JSONB)` table in InnoDB. Queries mostly filter by `created_at` range and `user_id`. Why is `UUIDv4` a poor clustered key here?
   - **Solution:** Random `UUIDv4` inserts cause random page splits across the entire 500M-row clustered B+ tree (poor buffer-pool locality, heavy disk I/O), and the 16–36 B UUID bloats the secondary indexes on `user_id` and `created_at`. A sequential `BIGINT` (or time-ordered `UUIDv7`) is far better.

## 14. Further Reading
- [MySQL 8.4 Reference Manual: Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)
- [PostgreSQL Documentation: BRIN Indexes](https://www.postgresql.org/docs/current/brin-intro.html)
- [PostgreSQL Documentation: Index Types](https://www.postgresql.org/docs/current/indexes-types.html)

---
**Navigation:** [Previous: File Organisation](./01-file-organisation.md) | [Module Index](./README.md) | [Next: B-Tree and B+ Tree](./03-b-tree-and-b-plus-tree.md)
