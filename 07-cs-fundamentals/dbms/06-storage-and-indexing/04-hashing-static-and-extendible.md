# Hashing (Static and Extendible)

> **Summary:** Hash indexing maps keys to buckets via a hash function for $O(1)$ equality lookups; static hashing uses a fixed bucket count with overflow chains, while dynamic schemes like extendible hashing double a directory on demand without full-file rehashing.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [File Organisation](./01-file-organisation.md), [B-Tree and B+ Tree](./03-b-tree-and-b-plus-tree.md) |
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
- **Static Hashing:** Computes `bucket = h(key) mod M` over a fixed number $M$ of primary buckets. When a bucket fills up, extra records are placed in linked **overflow pages**.
- **Extendible Hashing (Dynamic):** Uses a power-of-two **directory** of size $2^{d_G}$ (where $d_G$ is the **global depth**) pointing to data buckets, each tracking a **local depth** $d_L \le d_G$. Only an overflowing bucket is split; the directory doubles only when $d_L = d_G$.
- **Linear Hashing (Dynamic):** Grows the number of buckets one bucket at a time in round-robin order using a split pointer and two hash functions ($h_i$, $h_{i+1}$), eliminating the directory entirely.

## 2. Why It Exists
- For pure equality lookups (`WHERE id = 42`), hashing avoids $O(\log_p N)$ tree traversal and targets the bucket in $O(1)$ I/O.
- Static hashing fails as tables grow (long overflow chains degrade $O(1)$ to $O(N)$) or shrink (wasted empty buckets); full-table rehashing locks and rewrites the entire file. Dynamic hashing grows gracefully one bucket at a time.

## 3. Intuition & Analogy
- **Static Hashing:** A coat check with **100 numbered hooks**. If 500 guests arrive, you tie extra coats onto long chains hanging from each hook—slow to search.
- **Extendible Hashing:** A **loose-leaf binder index** (`00, 01, 10, 11`) where multiple tabs can point to the same pocket until that pocket fills up. When a pocket overflows, you split just that pocket in two—and only double the index tabs when a single pocket needs more bits to distinguish its entries.

## 4. How It Works

```text
Global Depth d_G = 2
Directory (2^2 = 4 entries)        Buckets (Capacity = 2)
+------+--------+                  +-------------------+
|  00  |  ------+----------------> | Bucket A (d_L=1)  |  keys ending in ...0
+------+--------+               +> |   [ 4 (0100), 8 (1000) ]
|  01  |  ------+------------+  |  +-------------------+
+------+--------+            |  |
|  10  |  ------+------------+--+
+------+--------+            |     +-------------------+
|  11  |  ------+---------+  +---> | Bucket B (d_L=2)  |  keys ending in ...01
+------+--------+         |        |   [ 1 (0001), 5 (0101) ]
                          |        +-------------------+
                          |        +-------------------+
                          +------> | Bucket C (d_L=2)  |  keys ending in ...11
                                   |   [ 3 (0011) ]    |
                                   +-------------------+
```

### Extendible Hashing Insert Algorithm
```mermaid
flowchart TD
    A["Compute h(k); take lowest d_G bits as directory index"] --> B["Follow pointer to Bucket B (local depth d_L)"]
    B --> C{"Space in B?"}
    C -- Yes --> D["Insert k into B; Done"]
    C -- No --> E{"Is d_L < d_G?"}
    E -- Yes --> F["Split B into B0, B1 with d_L + 1; rehash B's keys; update existing directory pointers"]
    E -- No (d_L == d_G) --> G["Double directory (d_G = d_G + 1); copy pointers; then split B into B0, B1"]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Bucket** | Storage unit (typically one disk page) holding records/pointers that hash to the same slot. |
| **Overflow Chain** | Linked list of extra pages attached to a full bucket in static hashing. |
| **Global Depth ($d_G$)** | Number of bits of $h(k)$ used to index the extendible hashing directory (size $= 2^{d_G}$). |
| **Local Depth ($d_L$)** | Number of bits shared by all keys inside a specific bucket ($d_L \le d_G$). |
| **Directory Doubling** | Increasing $d_G$ by 1 and doubling the in-memory/on-disk pointer array when a bucket with $d_L = d_G$ overflows. |
| **Linear Hashing** | Directory-less dynamic hashing that splits buckets sequentially (`0, 1, 2, ...`) when load factor exceeds a threshold. |

## 6. Worked Example / Numerical

### Extendible Hashing Step-by-Step Trace
Suppose bucket capacity = **2**, and we use the **least significant $d_G$ bits** of the 4-bit key `k` as `h(k)`.
Start with $d_G = 1$, Bucket 0 ($d_L = 1$), Bucket 1 ($d_L = 1$):
- **Insert `4` (`0100`), `1` (`0001`), `8` (`1000`), `5` (`0101`):**
  - `0` -> Bucket 0 (`d_L=1`): `[4 (0100), 8 (1000)]` (full)
  - `1` -> Bucket 1 (`d_L=1`): `[1 (0001), 5 (0101)]` (full)
- **Insert `12` (`1100`):**
  - Directory lookup on last 1 bit (`0`) -> Bucket 0 (`[4, 8]`) is **full**, and $d_L (1) == d_G (1)$.
  - **Double directory** to $d_G = 2$ (entries `00, 01, 10, 11`).
  - **Split Bucket 0** into Bucket 00 (`d_L=2`) and Bucket 10 (`d_L=2`):
    - `4 (0100)` -> ends in `00` -> Bucket 00
    - `8 (1000)` -> ends in `00` -> Bucket 00
    - `12 (1100)` -> ends in `00` -> **Still overflows Bucket 00!**
  - Wait: all three (`4, 8, 12`) end in `00`, and Bucket 00 now has $d_L(2) == d_G(2)$! So it **doubles again** to $d_G = 3$ and splits Bucket 00 into `000` and `100`:
    - `8 (1000)` -> `000`
    - `4 (0100)`, `12 (1100)` -> `100`
  - Meanwhile, Bucket 1 (`d_L=1`, holding `[1, 5]`) did **not** split—all directory entries ending in `1` (`001, 011, 101, 111`) still point to it!

This illustrates both how extendible hashing avoids splitting untouched buckets *and* its edge case (skewed/colliding keys forcing extra directory doublings).

## 7. Advantages, Disadvantages & Trade-Offs
- **Static Hashing:**
  - *Pros:* Zero directory overhead; 1 I/O if no overflow.
  - *Cons:* Overflow chains degrade performance; resizing requires full-file rehash.
- **Extendible Hashing:**
  - *Pros:* No overflow chains (unless > bucket capacity keys have identical hash); guaranteed $\le 2$ I/Os (1 directory + 1 bucket, or 1 I/O if directory is in RAM).
  - *Cons:* Directory can double to huge sizes on skewed/colliding hashes; cannot do range queries.
- **Linear Hashing:**
  - *Pros:* No directory needed; smooth incremental growth.
  - *Cons:* Allows short temporary overflow chains between splits.

## 8. Comparison Table
| Feature | Static Hashing | Extendible Hashing | Linear Hashing | B+ Tree |
| :--- | :--- | :--- | :--- | :--- |
| **Equality Lookup** | $O(1)$ + overflow | $O(1)$ (1–2 I/Os) | $O(1)$ + short overflow | $O(\log_p N)$ (3–4 I/Os) |
| **Range Query (`BETWEEN`)** | Not supported | Not supported | Not supported | **Fast** (linked leaves) |
| **Directory Needed?** | No | Yes ($2^{d_G}$ pointers) | No | Internal tree nodes |
| **Overflow Pages?** | Yes (grows unbounded) | No (unless all keys collide) | Temporary short chains | No |
| **Resizing Cost** | Full rehash | Split 1 bucket (+ rare dir double) | Split 1 bucket in order | Local leaf/internal split |

## 9. Real-World Usage
- **PostgreSQL:** `CREATE INDEX ... USING hash` implements a **dynamic linear-hashing-inspired** on-disk hash index (WAL-logged and crash-safe since PostgreSQL 10), though B+ trees remain the default.
- **MySQL (Memory / InnoDB Adaptive Hash Index):** InnoDB automatically builds an internal in-memory **Adaptive Hash Index (AHI)** over hot B+ tree pages to turn repeated equality lookups into $O(1)$ hash lookups.
- **In-Memory Databases & Hash Joins:** Redis, Memcached, and DBMS **Hash Join** operators rely heavily on hash tables.

## 10. Common Misconceptions
1. **"Hash indexes are always better than B+ trees for primary keys."** — False! A hash index cannot answer `ORDER BY id`, `id > 100`, `MIN(id)`, or composite prefix queries `(a = 1)`. And for a 3-level B+ tree whose upper levels sit in the buffer pool, the B+ tree lookup is already 1 leaf I/O—virtually matching a hash index without losing range support.
2. **"In extendible hashing, every bucket split doubles the directory."** — False! The directory doubles **only** when the overflowing bucket has $d_L = d_G$. If $d_L < d_G$, multiple directory slots already point to that bucket and we just split the bucket and re-point half of them.

## 11. Quick Revision
- **Static hashing:** Fixed $M$ buckets; overflow chains degrade lookups; resizing requires full rehash.
- **Extendible hashing:** Directory of $2^{d_G}$ pointers + per-bucket local depth $d_L$. Doubles directory only when $d_L = d_G$.
- **Linear hashing:** Grows one bucket at a time without a directory; tolerates brief overflow chains.
- **Limitation of all hash indexes:** $O(1)$ equality only—useless for `<`, `>`, `BETWEEN`, `LIKE 'abc%'`, or `ORDER BY`.
- **1-Minute Spoken Interview Answer:** "Hash indexes map search keys to buckets using a hash function for $O(1)$ equality lookups. Static hashing uses a fixed number of buckets, which degrades into slow overflow chains as data grows. Dynamic schemes like extendible hashing avoid full-file rehashing by using a directory of size $2^{d_G}$ and per-bucket local depths $d_L$, splitting only the overflowing bucket and doubling the directory only when $d_L$ equals $d_G$. However, because hashing destroys key order, hash indexes cannot support range queries or sorting—which is why B+ trees remain the default in relational databases."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why are B+ trees the default index in relational databases instead of hash indexes?</summary>

- **Concise Answer:** Hash indexes only support exact equality (`=`) lookups and cannot answer range queries (`<`, `>`, `BETWEEN`), prefix searches (`LIKE 'ab%'`), or `ORDER BY` without a separate sort. B+ trees support both equality and range queries in 3–4 I/Os with upper levels cached.
- **Go Deeper:** In composite keys `(a, b)`, a hash index on `(a, b)` cannot even answer `WHERE a = 1`, whereas a B+ tree can.
- **Likely Follow-Up:** When is a hash index actually useful? *Answer:* High-throughput exact-match lookups on wide string keys (like URLs or SHA-256 hashes) where a hash index stores smaller 4-byte hashes instead of full strings, or in-memory hash joins.
- **Common Trap:** Saying hash indexes are slower at equality lookups than B+ trees.
</details>

<details>
<summary>2. [Basic] What is the main problem with static hashing?</summary>

- **Concise Answer:** Because the number of primary buckets $M$ is fixed, inserting more records than planned creates long linked lists of overflow pages, degrading $O(1)$ lookups toward $O(N)$. Fixing it requires locking and rehashing the entire file into a larger $M$.
- **Go Deeper:** Conversely, if a table shrinks significantly, static hashing wastes disk space on mostly empty buckets.
- **Likely Follow-Up:** How does dynamic hashing solve this? *Answer:* By allowing the bucket count to grow and shrink incrementally (via a directory in extendible hashing or a split pointer in linear hashing).
- **Common Trap:** Confusing open-addressing in-memory hash tables with disk-based bucket hashing.
</details>

<details>
<summary>3. [Intermediate] In extendible hashing, when does the directory double, and how many buckets are split?</summary>

- **Concise Answer:** The directory doubles (increasing global depth $d_G$ by 1) only when a bucket overflows and its local depth $d_L$ equals $d_G$. Even then, only that single overflowing bucket is split into two; all other buckets remain untouched and are simply pointed to by two directory entries each.
- **Go Deeper:** If $d_L < d_G$ when a bucket overflows, the bucket splits without doubling the directory.
- **Likely Follow-Up:** What if all keys in an overflowing bucket share the exact same hash value? *Answer:* Splitting cannot separate them (even after doubling the directory up to the hash bit-width), so an overflow page must be used as a fallback.
- **Common Trap:** Thinking directory doubling splits *all* buckets in the file.
</details>

<details>
<summary>4. [Intermediate] Compare Extendible Hashing vs. Linear Hashing.</summary>

- **Concise Answer:** Extendible hashing uses a $2^{d_G}$ directory and avoids overflow chains, but can suffer sudden directory-doubling spikes on skewed data. Linear hashing has no directory—it splits buckets sequentially (`0, 1, 2, ...`) when load factor rises—and trades brief overflow chains for smooth, predictable growth.
- **Go Deeper:** Linear hashing uses two hash functions $h_i(k) = h(k) \bmod 2^i N$ and $h_{i+1}(k) = h(k) \bmod 2^{i+1} N$, using $h_{i+1}$ for buckets already split in the current round.
- **Likely Follow-Up:** Which is better if the directory no longer fits in RAM? *Answer:* Linear hashing, because it avoids an extra disk I/O for the directory.
- **Common Trap:** Thinking linear hashing means linear probing (open addressing).
</details>

<details>
<summary>5. [Intermediate] How does a DBMS use hashing inside query execution even when no hash index exists?</summary>

- **Concise Answer:** Query engines use ephemeral in-memory/partitioned **hash tables** for **Hash Joins** and **Hash Aggregation** (`GROUP BY`, `DISTINCT`). They hash the smaller relation's join/group key into buckets in RAM (spilling partitions to disk if memory overflows) and probe with the larger relation.
- **Go Deeper:** Grace Hash Join partitions both relations into disk buckets using hash function $h_1$, then builds in-memory hash tables per partition using $h_2$.
- **Likely Follow-Up:** When does the optimizer prefer Sort-Merge Join over Hash Join? *Answer:* When inputs are already sorted (e.g., from B+ tree indexes) or output must be sorted.
- **Common Trap:** Confusing persistent hash indexes with transient hash-join tables.
</details>

<details>
<summary>6. [Advanced] What is InnoDB's Adaptive Hash Index (AHI), and why can it sometimes be disabled in production?</summary>

- **Concise Answer:** InnoDB's AHI monitors frequent equality lookups on B+ tree pages and automatically builds an in-memory hash index mapping search keys directly to leaf pages, bypassing tree traversal. However, under heavy write or mixed workloads, AHI latch contention can become a bottleneck, leading DBAs to disable or partition it.
- **Go Deeper:** AHI is purely in-memory and never persisted to disk or WAL.
- **Likely Follow-Up:** Does AHI help range scans? *Answer:* No, only exact prefix/equality lookups.
- **Common Trap:** Thinking AHI is a user-created `CREATE INDEX ... USING HASH` in InnoDB (InnoDB converts `USING HASH` syntax to B+ tree for persistent indexes).
</details>

<details>
<summary>7. [Basic] Why should extendible hashing use the least significant bits (or a good mixing hash) rather than raw key values?</summary>

- **Concise Answer:** Using a strong hash function $h(k)$ distributes keys uniformly across bit patterns. Using raw keys directly (e.g., sequential IDs or powers of 2) causes severe bit clustering, triggering repeated directory doublings and mostly empty buckets.
- **Go Deeper:** Note that whether you inspect the $d_G$ **least** significant bits or **most** significant bits of a well-mixed hash, both distribute uniformly, though LSBs make directory doubling simply duplicate the array rather than interleaving slots.
- **Likely Follow-Up:** What is the expected directory size for $N$ keys with bucket capacity $b$? *Answer:* Roughly $O(N^{1 + 1/b} / b)$ under uniform hashing.
- **Common Trap:** Thinking `key mod 2^d` without a hash function works well for arbitrary keys.
</details>

<details>
<summary>8. [Intermediate] Why were PostgreSQL hash indexes historically discouraged before PostgreSQL 10?</summary>

- **Concise Answer:** Prior to PostgreSQL 10, hash index operations were **not WAL-logged**, meaning they were not crash-safe and were not replicated to standbys—requiring manual `REINDEX` after a crash. Since PostgreSQL 10, hash indexes are WAL-logged, crash-safe, and replicated.
- **Go Deeper:** Even today, B+ trees support index-only scans, uniqueness constraints, and sorting, so hash indexes remain niche.
- **Likely Follow-Up:** Can a PostgreSQL hash index enforce a `UNIQUE` constraint? *Answer:* No, PostgreSQL only supports `UNIQUE` constraints on B-tree indexes.
- **Common Trap:** Repeating outdated advice that PostgreSQL hash indexes are still not crash-safe.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** An extendible hash index has bucket capacity $b = 3$, initial $d_G = 1$, and buckets `B0` ($d_L=1$) and `B1` ($d_L=1$). Using the **lowest $d_G$ bits** of `h(k) = k`, insert `2, 3, 5, 7, 11, 13`. Show the final directory and buckets.
   - **Solution:**
     - `2 (0010)` -> `0` -> B0: `[2]`
     - `3 (0011)` -> `1` -> B1: `[3]`
     - `5 (0101)` -> `1` -> B1: `[3, 5]`
     - `7 (0111)` -> `1` -> B1: `[3, 5, 7]` (full, $d_L=1$)
     - `11 (1011)` -> `1` -> B1 overflows! $d_L(1) == d_G(1)$, so double directory to $d_G=2$ (`00, 01, 10, 11`).
       Split B1 into `01` (`d_L=2`) and `11` (`d_L=2`):
       - `5 (0101)` -> `01`: `[5]`
       - `3 (0011), 7 (0111), 11 (1011)` -> `11`: `[3, 7, 11]` (full)
       - `00` and `10` both still point to B0 (`d_L=1`, `[2]`).
     - `13 (1101)` -> `01` -> fits in `01`: `[5, 13]`.
     - Final: `d_G = 2`; `00, 10 -> B0(d_L=1): [2]`; `01 -> B01(d_L=2): [5, 13]`; `11 -> B11(d_L=2): [3, 7, 11]`.

2. **Problem:** A static hash file has $10{,}000$ buckets, each holding 50 records. After inserting $1{,}000{,}000$ records uniformly, what is the expected number of records per bucket and how many overflow pages (capacity 50 each) per bucket?
   - **Solution:** Average records per bucket = $1{,}000{,}000 / 10{,}000 = 100$ records. Since primary bucket holds 50, each bucket averages **1 overflow page** (2 I/Os per lookup instead of 1).

## 14. Further Reading
- [PostgreSQL Documentation: Hash Indexes](https://www.postgresql.org/docs/current/hash-index.html)
- [MySQL 8.4 Reference Manual: Adaptive Hash Index](https://dev.mysql.com/doc/refman/8.4/en/innodb-adaptive-hash.html)
- [CMU 15-445: Hash Tables Lecture Notes](https://15445.courses.cs.cmu.edu/)

---
**Navigation:** [Previous: B-Tree and B+ Tree](./03-b-tree-and-b-plus-tree.md) | [Module Index](./README.md) | [Next: Bitmap and Specialised Indexes](./05-bitmap-and-specialised-indexes.md)
