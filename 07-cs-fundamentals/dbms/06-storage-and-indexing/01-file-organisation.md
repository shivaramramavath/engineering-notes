# File Organisation

> **Summary:** File organisation determines how a table's records are physically arranged across disk pages—typically as unordered heap files, key-ordered sorted files, or clustered/hash files—trading write speed against search and scan efficiency.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [Disks, Pages, and the Buffer Pool](./00-disks-pages-and-buffer-pool.md) |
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
**File organisation** is the physical strategy a DBMS uses to place a table's records onto disk pages:
- **Heap (Unordered) File:** Records are placed wherever free space exists (typically appended or placed via a Free Space Map). No physical sort order is maintained.
- **Sorted (Sequential) File:** Records are stored physically sorted by a search key (e.g., `id` or `created_at`).
- **Hash File:** Records are mapped to buckets (pages) via a hash function $h(k)$ on a hash key.
- **Clustered File (Index-Organised Table):** Records of one table (or multiple related tables) are stored directly inside the leaf pages of a B+ tree ordered by the clustering key.

## 2. Why It Exists
- Different workloads stress completely different operations: bulk-loading logs vs. point lookups vs. range scans.
- Without choosing an appropriate physical layout, even simple equality or range queries can degrade from $O(\log B)$ or $O(1)$ page I/Os to a full $O(B)$ table scan.

## 3. Intuition & Analogy
- **Heap File:** A messy inbox tray—new letters are dropped on top in $O(1)$ time, but finding a specific letter requires checking every page.
- **Sorted File:** A physical dictionary—looking up a word via binary search is fast, but inserting a new word in the middle requires shifting pages (or using overflow pages).
- **Hash File:** Cubbyholes labeled `A–Z`—you jump straight to the right cubbyhole for an exact name, but you cannot efficiently list everyone between `D` and `G`.

## 4. How It Works

```mermaid
flowchart LR
    subgraph Heap["Heap File (Unordered)"]
        H1["Page 0: id 42, 7, 19"] --> H2["Page 1: id 3, 88, 12"]
    end
    subgraph Sorted["Sorted File (Ordered by id)"]
        S1["Page 0: id 3, 7, 12"] --> S2["Page 1: id 19, 42, 88"]
    end
    subgraph Hash["Hash File h(id) mod 2"]
        B0["Bucket 0: id 42, 12, 88"]
        B1["Bucket 1: id 3, 7, 19"]
    end
```

### Heap File Space Tracking
To avoid scanning every page on `INSERT`, heap files use either:
1. **Linked List of Pages:** A header page points to a list of full pages and a list of pages with free space.
2. **Page Directory / Free Space Map (FSM):** A compact array of `(PageID, free_bytes)` entries cached in memory so an insert finds a suitable page in $O(1)$–$O(\log B)$ time.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Blocking Factor ($bfr$)** | Maximum number of records that fit in a single disk page: $bfr = \lfloor B / R \rfloor$ (ignoring header/slot overhead). |
| **Heap File** | Unordered collection of pages where records are inserted wherever free space is available. |
| **Free Space Map (FSM)** | Auxiliary structure tracking available free space per page to speed up heap inserts. |
| **Sorted File** | File whose records are physically ordered by a sort key, enabling binary search on pages. |
| **Overflow Page** | Extra page chained onto a sorted or hash bucket when the primary page is full, delaying expensive reorganization. |
| **Index-Organised Table (IOT)** | Table stored directly in the leaf pages of its primary B+ tree (e.g., InnoDB clustered index). |

## 6. Worked Example / Numerical
Suppose a table has **$N = 1{,}000{,}000$ records**, each fitting at a blocking factor of **$bfr = 40$ records/page**.
- Total pages (blocks): $b = \lceil 1{,}000{,}000 / 40 \rceil = 25{,}000$ pages.

Compare the page I/O cost of finding **one record by key**:
1. **Heap File:**
   - Average search (record found halfway): $b / 2 = 12{,}500$ page I/Os.
   - Worst case (not found): $25{,}000$ page I/Os.
   - Insert: $1$–$2$ I/Os (read target page via FSM, write back).
2. **Sorted File (ordered by search key):**
   - Binary search on pages: $\lceil \log_2(25{,}000) \rceil = 15$ page I/Os!
   - Insert into middle without overflow pages: must read and rewrite ~half the file ($12{,}500$ reads + $12{,}500$ writes), which is why pure sorted files without B+ trees or overflow pages are impractical for dynamic OLTP tables.

## 7. Advantages, Disadvantages & Trade-Offs
- **Heap File:** Fast inserts/updates (especially append-only), zero sort maintenance; terrible for point/range queries without secondary indexes.
- **Sorted File:** Fast binary search and sequential range scans on the sort key; expensive inserts/deletes due to shifting or overflow-chain degradation.
- **Hash File:** $O(1)$ equality lookups on the hash key; zero support for range queries (`BETWEEN`, `>`, `ORDER BY`).

## 8. Comparison Table
| Operation (no extra indexes) | Heap File | Sorted File (on key) | Hash File (on key) |
| :--- | :---: | :---: | :---: |
| **Full Table Scan** | $O(B)$ | $O(B)$ | $O(B)$ (may have sparse buckets) |
| **Equality Search (`=`)** | $O(B)$ | $O(\log_2 B)$ | $O(1)$ (avg) |
| **Range Search (`BETWEEN`)** | $O(B)$ | $O(\log_2 B + \text{matches})$ | $O(B)$ (useless) |
| **Insert** | $O(1)$ | $O(\log_2 B + B)$ (or overflow) | $O(1)$ |
| **Delete** | $O(B)$ search + $O(1)$ | $O(\log_2 B + B)$ | $O(1)$ |

## 9. Real-World Usage
- **PostgreSQL:** Stores every table as a **heap file** (with a `.fsm` Free Space Map and `.vm` Visibility Map). All indexes—including the primary key—are separate B+ tree structures pointing to heap `(PageID, Offset)` TIDs.
- **MySQL (InnoDB):** Stores every table as an **Index-Organised Table (clustered B+ tree)** ordered by the primary key; there is no separate heap file.
- **SQLite:** Uses B+ tree tables (`WITHOUT ROWID` or `rowid`-keyed B+ trees).

## 10. Common Misconceptions
1. **"Heap file means a binary min-heap / priority queue."** — False! In DBMS storage, "heap" simply means an **unordered pile** of pages, completely unrelated to the DSA binary-heap data structure.
2. **"PostgreSQL tables are physically sorted by Primary Key."** — False! PostgreSQL uses heap files; `CLUSTER` sorts a table once, but subsequent inserts are not kept sorted.

## 11. Quick Revision
- **Heap file:** Unordered pages + Free Space Map; $O(1)$ inserts, $O(B)$ scans without indexes.
- **Sorted file:** Physically ordered pages; $O(\log_2 B)$ binary search and fast range scans, but costly inserts unless buffered via overflow pages or B+ trees.
- **Hash file:** $O(1)$ equality lookups, no range scan support.
- **Blocking factor ($bfr$)** determines how many records fit per page, directly controlling $B = \lceil N / bfr \rceil$.
- PostgreSQL uses **heap files**; MySQL InnoDB uses **clustered B+ trees**.
- **1-Minute Spoken Interview Answer:** "File organisation defines how table rows are physically laid out across disk pages. A heap file is an unordered pile of pages tracked by a Free Space Map; it gives $O(1)$ inserts—which is what PostgreSQL uses—but requires indexes for fast lookups. A sorted file keeps rows ordered by a key, enabling $O(\log B)$ binary search and fast range scans, though inserts are expensive without overflow pages or B+ tree splits. A hash file maps keys to buckets for $O(1)$ equality lookups but cannot answer range queries."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is a heap file in a DBMS, and how does it differ from a DSA heap?</summary>

- **Concise Answer:** In a DBMS, a heap file is an unordered collection of disk pages where new records are placed wherever free space is available. It has nothing to do with a DSA binary heap (priority queue), which maintains a partial tree order.
- **Go Deeper:** Heap files rely on a Free Space Map (FSM) or page directory so `INSERT` doesn't scan the whole file to find space.
- **Likely Follow-Up:** How do you find a row quickly in a heap file? *Answer:* By building a secondary index (like a B+ tree) that stores `(key, RID)` pointers to the heap pages.
- **Common Trap:** Claiming a heap file keeps the minimum/maximum key at page 0.
</details>

<details>
<summary>2. [Basic] Why can't a hash file organisation answer range queries efficiently?</summary>

- **Concise Answer:** A hash function intentionally scatters adjacent keys across different buckets to achieve uniform distribution. Because key order is destroyed, a query like `WHERE age BETWEEN 20 AND 30` must scan all buckets.
- **Go Deeper:** Even `ORDER BY` requires a separate sort step after scanning a hash file.
- **Likely Follow-Up:** When is hash file organisation ideal? *Answer:* Pure equality-only lookups (`key = value`), such as session stores or in-memory hash joins.
- **Common Trap:** Confusing consistent hashing (used for distributed sharding) with range-preserving partitioning.
</details>

<details>
<summary>3. [Intermediate] How does a Page Directory / Free Space Map speed up heap file inserts?</summary>

- **Concise Answer:** Instead of traversing a linked list of pages to find one with enough room for a new tuple, the DBMS consults a compact Free Space Map (FSM) that stores approximate free space per page, locating a suitable page in a couple of lookups.
- **Go Deeper:** PostgreSQL stores the FSM in a separate `<relfilenode>_fsm` fork using a tree of 1-byte free-space categories.
- **Likely Follow-Up:** What happens if the FSM is slightly stale? *Answer:* The DBMS checks the page, sees it's full, updates the FSM, and checks the next candidate.
- **Common Trap:** Thinking the FSM stores exact byte-by-byte slot offsets; it only tracks coarse free-space buckets.
</details>

<details>
<summary>4. [Intermediate] Why are pure sorted files rarely used directly for OLTP tables?</summary>

- **Concise Answer:** Maintaining strict physical sort order on every `INSERT` requires shifting subsequent records/pages ($O(B)$ I/O) or chaining overflow pages that degrade search performance back toward linear scans. B+ trees solve this by allowing localized page splits.
- **Go Deeper:** Periodic reorganization (`CLUSTER` or `OPTIMIZE TABLE`) is needed if overflow chains grow long.
- **Likely Follow-Up:** Where *are* sorted files still used? *Answer:* Immutable/append-only columnar segments (Parquet, LSM-tree SSTables) where files are written sorted once and never updated in place.
- **Common Trap:** Saying sorted files have slow reads—their reads are fast; it's random writes that hurt.
</details>

<details>
<summary>5. [Intermediate] Compare PostgreSQL's heap-file storage with MySQL InnoDB's clustered B+ tree storage.</summary>

- **Concise Answer:** PostgreSQL stores rows in an unordered heap file and keeps all indexes (including the primary key) as separate structures pointing to `(PageID, Offset)`. InnoDB stores rows directly inside the primary key's B+ tree leaf pages, so primary-key lookups need no second hop, while secondary indexes store the primary key rather than a physical RID.
- **Go Deeper:** When a PostgreSQL row is updated (MVCC), its physical TID changes, requiring index updates (unless HOT—Heap-Only Tuple—applies). In InnoDB, secondary indexes don't break when a leaf splits because they store the logical PK.
- **Likely Follow-Up:** Which is better for append-only inserts with random UUID primary keys? *Answer:* PostgreSQL's heap appends sequentially at the end (only the PK index sees random inserts), whereas InnoDB suffers random page splits in the entire table's clustered B+ tree.
- **Common Trap:** Claiming InnoDB's clustered layout is universally faster for all queries.
</details>

<details>
<summary>6. [Basic] What is the blocking factor ($bfr$), and how does it affect I/O cost?</summary>

- **Concise Answer:** The blocking factor is the number of records that fit in a single disk page ($\lfloor B / R \rfloor$). Higher $bfr$ means fewer total pages $B = \lceil N / bfr \rceil$ for the same table, directly reducing the I/O cost of full scans and binary searches.
- **Go Deeper:** Storing wide/unused columns (`SELECT *` or large `TEXT` blobs inline) lowers $bfr$ and inflates I/O; vertical partitioning or TOASTing increases $bfr$.
- **Likely Follow-Up:** Does variable-length record storage have a fixed $bfr$? *Answer:* No, we use an average blocking factor based on average tuple size.
- **Common Trap:** Forgetting to take the floor $\lfloor B / R \rfloor$ when records are unspanned (cannot cross page boundaries).
</details>

<details>
<summary>7. [Intermediate] What are spanned vs. unspanned records in file organisation?</summary>

- **Concise Answer:** Unspanned records must fit entirely within a single page (leaving unused space at the end of a page if the next record doesn't fit). Spanned records can split across two pages using a continuation pointer, maximizing space utilization when records are large.
- **Go Deeper:** Most OLTP DBMSs use unspanned records for normal tuples and out-of-line overflow/TOAST pages for oversized attributes.
- **Likely Follow-Up:** Why do DBMSs avoid spanning normal rows across pages? *Answer:* Reading a single row would require two page I/Os and two buffer-pool pins.
- **Common Trap:** Assuming unspanned records waste 50% of every page; waste is at most `< 1` record per page.
</details>

<details>
<summary>8. [Advanced] How does PostgreSQL's HOT (Heap-Only Tuple) update optimize heap-file updates?</summary>

- **Concise Answer:** If an `UPDATE` does not modify any indexed columns and the new tuple version fits on the **same heap page** as the old version, PostgreSQL performs a HOT update: it chains the new tuple from the old tuple on that page and skips updating any indexes.
- **Go Deeper:** This dramatically reduces write amplification on frequently updated non-indexed columns (like `last_seen` or `login_count`), provided `fillfactor` leaves some free space on each page.
- **Likely Follow-Up:** What setting helps enable HOT updates? *Answer:* Lowering table `fillfactor` (e.g., from 100% to 80%) so pages retain room for in-page updates.
- **Common Trap:** Thinking HOT works when the new tuple spills to a different page—it requires same-page placement.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** A file has $N = 500{,}000$ fixed-length records of size $R = 200$ bytes. Page size $B = 4096$ bytes (unspanned, ignore header). Compute $bfr$, total pages $b$, and average I/O for equality search in (a) a heap file and (b) a sorted file.
   - **Solution:**
     - $bfr = \lfloor 4096 / 200 \rfloor = 20$ records/page.
     - $b = \lceil 500{,}000 / 20 \rceil = 25{,}000$ pages.
     - (a) Heap file average search = $25{,}000 / 2 = 12{,}500$ page I/Os.
     - (b) Sorted file binary search = $\lceil \log_2(25{,}000) \rceil = 15$ page I/Os.

2. **Problem:** If a table in PostgreSQL has a high rate of updates to a non-indexed `status` column, should you keep `fillfactor = 100` or lower it? Explain.
   - **Solution:** Lower `fillfactor` (e.g., to `70`–`85`). Leaving free space on each heap page allows PostgreSQL to perform **HOT (Heap-Only Tuple)** updates on the same page without updating secondary indexes.

## 14. Further Reading
- [PostgreSQL Documentation: Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/current/storage-hot.html)
- [PostgreSQL Documentation: Free Space Map](https://www.postgresql.org/docs/current/storage-fsm.html)
- [MySQL 8.4 Reference Manual: Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)

---
**Navigation:** [Previous: Disks, Pages, and the Buffer Pool](./00-disks-pages-and-buffer-pool.md) | [Module Index](./README.md) | [Next: Ordered Indexes](./02-ordered-indexes.md)
