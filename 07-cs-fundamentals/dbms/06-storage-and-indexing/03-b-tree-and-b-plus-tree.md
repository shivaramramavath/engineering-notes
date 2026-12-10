# B-Tree and B+ Tree

> **Summary:** A B+ tree is a self-balancing, high-fan-out multiway search tree that keeps all data/record pointers in a doubly-linked leaf level, enabling $O(\log_p N)$ point lookups and fast sequential range scans in just 3–4 disk I/Os for millions of rows.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Ordered Indexes](./02-ordered-indexes.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 30–35 min |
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
- **B-Tree:** A balanced $m$-way search tree where every node (both internal and leaf) stores `(key, data_pointer)` pairs along with child pointers. Keys are not duplicated across levels.
- **B+ Tree:** A variant of the B-tree optimized for block-based DBMS storage:
  - **Internal nodes** store *only* routing keys and child block pointers (no record/data pointers), maximizing **fan-out**.
  - **Leaf nodes** store *all* keys and record pointers (or full rows in a clustered index) at the exact same depth, and are linked together in a **doubly-linked list** for fast range scans.

## 2. Why It Exists
- Binary trees (AVL, Red-Black) have a branching factor of 2, requiring $\log_2(10^7) \approx 24$ pointer hops—far too many random disk I/Os.
- Aligning a node to a **4 KB–16 KB disk page** gives a B+ tree a fan-out of **hundreds** of children per node, shrinking a 10-million-row index to a height of **3 levels** (only 3 I/Os, and the root + level-1 are usually pinned in the buffer pool!).
- B+ trees improve on B-trees by packing more keys into internal nodes (no data pointers there) and eliminating tree backtracking during range queries.

## 3. Intuition & Analogy
Think of a **multi-volume encyclopedia with a master index**:
- The **B-tree** puts full articles inside the master index pages too—so each index page fits fewer headings, and reading a range of topics means jumping up and down between volumes.
- The **B+ tree** keeps internal levels strictly as lightweight **signposts** ("A–M left, N–Z right") and puts all actual entries on the bottom **shelf of leaves**, linked side-by-side so a range scan simply walks along the shelf from left to right.

## 4. How It Works

```text
                     [ 30 | 60 ]                 <-- Internal Root (keys + child ptrs only)
                    /     |     \
       +-----------+      |      +-----------+
       v                  v                  v
  [10|20|*] <====> [30|40|50|*] <====> [60|70|80|*]   <-- Doubly-linked Leaf Pages
   |  |             |  |  |             |  |  |           (keys + record/data ptrs)
  (rows)           (rows)              (rows)
```

### B+ Tree Node Invariants (Order $p$ internal, $p_{\text{leaf}}$ leaf)
- **Root:** At least 2 children (unless the tree has only 1 node).
- **Internal node:** Between $\lceil p/2 \rceil$ and $p$ child pointers (and $c - 1$ keys for $c$ children).
- **Leaf node:** Between $\lceil p_{\text{leaf}}/2 \rceil$ and $p_{\text{leaf}}$ `(key, record_ptr)` entries, plus sibling pointer(s).
- **All leaves** sit at the exact same depth $h$.

### Insert & Split Mechanics
```mermaid
flowchart TD
    A["Search from root to target leaf L"] --> B{"Does L have space?"}
    B -- Yes --> C["Insert (key, ptr) in sorted order in L"]
    B -- No --> D["Allocate new leaf L'; split entries evenly"]
    D --> E["Update leaf sibling pointers (L <-> L')"]
    E --> F["Copy smallest key of L' up to parent internal node"]
    F --> G{"Parent full?"}
    G -- No --> H["Done"]
    G -- Yes --> I["Split parent internal node; PUSH middle key up (not copied)"]
```

Notice the subtle difference on splits:
- **Leaf split:** The split key is **copied** up to the parent (it stays in the leaf too, because leaves must contain every key).
- **Internal node split:** The middle key is **pushed** up to the parent (it moves out of the child, because internal keys are only routing dividers).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Order ($p$)** | Maximum number of child block pointers an internal node can hold. |
| **Fan-Out** | Number of children of a node; higher fan-out means shorter tree height. |
| **Fill Factor** | Percentage of each leaf page populated during index creation (leaving room for future inserts without immediate splits). |
| **Page Split** | Dividing an overflowing node into two ~50%-full nodes and promoting a separator key to the parent. |
| **Merge / Redistribution** | Rebalancing when a node drops below minimum occupancy ($\lceil p/2 \rceil$) after a delete. |
| **Latch Crabbing (Coupling)** | Concurrency protocol that acquires a latch on a child node and releases the parent's latch only once the child is verified safe (won't split/merge). |

## 6. Worked Example / Numerical

### Block-Size, Order, and Height Calculation (Verified)
Suppose a B+ tree is built on a disk with:
- **Block (page) size:** $B = 4096\text{ bytes}$
- **Search key size:** $k = 10\text{ bytes}$
- **Block pointer size:** $P_b = 6\text{ bytes}$
- **Record pointer size:** $P_r = 8\text{ bytes}$

#### Step 1: Maximum Internal Node Order ($p$)
An internal node holds $p$ block pointers and $(p - 1)$ keys:

$$p \cdot P_b + (p - 1) \cdot k \le B$$

$$p(6) + (p - 1)(10) \le 4096 \implies 16p - 10 \le 4096 \implies 16p \le 4106 \implies p = \left\lfloor \frac{4106}{16} \right\rfloor = \mathbf{256}$$

Check: $256 \times 6 + 255 \times 10 = 1536 + 2550 = 4086\text{ B} \le 4096\text{ B}$.

#### Step 2: Maximum Leaf Node Entries ($p_{\text{leaf}}$)
A leaf node holds $p_{\text{leaf}}$ `(key, record_ptr)` pairs plus 1 next-leaf block pointer $P_b$:

$$p_{\text{leaf}} \cdot (k + P_r) + P_b \le B$$

$$p_{\text{leaf}}(10 + 8) + 6 \le 4096 \implies 18\,p_{\text{leaf}} \le 4090 \implies p_{\text{leaf}} = \left\lfloor \frac{4090}{18} \right\rfloor = \mathbf{227}$$

Check: $227 \times 18 + 6 = 4086 + 6 = 4092\text{ B} \le 4096\text{ B}$.

#### Step 3: Compare with a Classic B-Tree Order ($p_B$)
A B-tree stores record pointers in *every* node: $p_B \cdot P_b + (p_B - 1)(k + P_r) \le B$:

$$6\,p_B + 18(p_B - 1) \le 4096 \implies 24\,p_B \le 4114 \implies p_B = \left\lfloor \frac{4114}{24} \right\rfloor = \mathbf{171}$$

The B+ tree internal fan-out (**256**) is **~50% higher** than the B-tree (**171**)!

#### Step 4: Height and Record Capacity
Using $h$ = number of levels (root at level 1, leaves at level $h$, so a lookup takes $h$ page accesses):
- Minimum internal children = $\lceil 256 / 2 \rceil = 128$; minimum leaf entries = $\lceil 227 / 2 \rceil = 114$.

| Height ($h$) | Max Records ($p^{h-1} \cdot p_{\text{leaf}}$) | Min Records ($2 \cdot 128^{h-2} \cdot 114$ for $h \ge 2$) |
| :---: | :---: | :---: |
| **1** | $227$ | $1$ |
| **2** | $256 \times 227 = 58{,}112$ | $228$ |
| **3** | $256^2 \times 227 = \mathbf{14{,}876{,}672}$ | $2 \times 128 \times 114 = 29{,}184$ |
| **4** | $256^3 \times 227 = \mathbf{3{,}808{,}428{,}032}$ | $2 \times 128^2 \times 114 = 3{,}735{,}552$ |

**Takeaway:** With just **3 levels** (3 page reads, where the root is 1 page and level 1 is at most 256 pages = 1 MB, easily cached in RAM), a 4 KB-page B+ tree indexes **nearly 15 million rows**! At 4 levels, it indexes **3.8 billion rows**.

## 7. Advantages, Disadvantages & Trade-Offs
- **Pros:**
  - Guaranteed $O(\log_p N)$ height (typically 3–4) for all lookups, inserts, and deletes.
  - Doubly-linked leaves make range scans (`BETWEEN`, `>=`, `ORDER BY`) sequential and fast.
  - High internal fan-out keeps upper levels pinned in the buffer pool.
- **Cons:**
  - Random-key inserts (e.g., UUIDv4) cause frequent 50% page splits, lowering average page occupancy to ~69% and increasing write amplification.
  - Worse write throughput than **LSM-trees** for heavy, high-ingestion write workloads.

## 8. Comparison Table
| Feature | B-Tree | B+ Tree | LSM-Tree (Log-Structured Merge) |
| :--- | :--- | :--- | :--- |
| **Where Data/Record Ptrs Live** | Internal + Leaf nodes | **Leaf nodes only** | MemTable + immutable SSTables |
| **Leaf Sibling Pointers** | No | **Yes (doubly-linked)** | N/A (sorted runs merged) |
| **Internal Fan-Out** | Lower | **Higher** | N/A |
| **Point Lookup** | Can terminate early at root/internal | Always reaches leaf (predictable) | May check bloom filters + multiple SSTables |
| **Range Scan** | Slow (requires in-order tree traversal) | **Fast** (scan linked leaves) | Moderate (merge-iterate across levels) |
| **Random Write Throughput** | Moderate (in-place splits) | Moderate (in-place splits) | **Very High** (append-only sequential I/O) |

## 9. Real-World Usage
- **PostgreSQL:** `CREATE INDEX ... USING btree` (default) implements a **Lehman-Yao B+ tree** (adds a "high key" and right-link per page for lock-free concurrent reads).
- **MySQL (InnoDB):** Uses B+ trees for both the clustered primary key index and all secondary indexes.
- **SQLite, SQL Server, Oracle:** All use B+ trees as their primary general-purpose index.
- **Filesystems:** NTFS, XFS, Btrfs, and ext4 (HTree) use B-tree/B+ tree variants for directory and extent indexing.

## 10. Common Misconceptions
1. **"B-tree and B+ tree are the same thing."** — **False!** Real-world DBMSs say "B-tree index" in SQL syntax (`USING btree`), but they almost universally implement **B+ trees** (data pointers only in leaves, linked leaves).
2. **"A B-tree is faster because it can stop early at an internal node."** — In practice, almost all keys (~99.6% in a 3-level tree) sit at the leaf level anyway, and omitting data pointers from internal nodes shrinks tree height, making B+ trees faster overall.
3. **"Deleting rows from a B+ tree immediately shrinks disk file size."** — Usually false; DBMSs often leave underfull pages or mark deleted entries (e.g., PostgreSQL dead tuples / InnoDB delete-mark) and reclaim space asynchronously via `VACUUM` / purge threads.

## 11. Quick Revision
- **B+ tree** keeps *only* routing keys + child pointers in internal nodes, and *all* keys + record pointers in doubly-linked leaf nodes.
- **Leaf split:** copy separator key up. **Internal split:** push middle key up.
- **Internal order $p$:** $p \cdot P_b + (p-1)k \le B$. **Leaf entries $p_{\text{leaf}}$:** $p_{\text{leaf}}(k + P_r) + P_b \le B$.
- A 3-level B+ tree with 4 KB pages indexes **~15 million** rows; 4 levels index **billions**.
- **1-Minute Spoken Interview Answer:** "A B+ tree is a self-balancing multiway search tree tailored for disk pages. Unlike a classic B-tree that stores record pointers in every node, a B+ tree keeps only routing keys and child pointers in internal nodes and places all keys and record pointers in a doubly-linked leaf level. That gives internal nodes a much higher fan-out—often 200 to 500 children per 4 KB or 8 KB page—so a table with tens of millions of rows has a height of only 3 or 4, with the top levels cached in the buffer pool. Plus, the linked leaf list makes range queries fast without backtracking up the tree."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why do databases use B+ trees instead of classic B-trees?</summary>

- **Concise Answer:** B+ trees omit record pointers from internal nodes, allowing more keys and child pointers per page (higher fan-out, shorter height). They also link all leaf nodes together, making range scans sequential without traversing back up and down the tree.
- **Go Deeper:** Uniform leaf depth also gives predictable lookup latency and simplifies concurrency control (Lehman-Yao high keys).
- **Likely Follow-Up:** Does a B-tree have any advantage over a B+ tree? *Answer:* A B-tree can occasionally find a very hot key in the root/internal node without reading a leaf, though in large trees >99% of keys are in leaves anyway.
- **Common Trap:** Saying B+ trees are binary trees.
</details>

<details>
<summary>2. [Basic] Why do databases use B+ trees instead of Red-Black or AVL trees?</summary>

- **Concise Answer:** Red-Black and AVL trees have a branching factor of 2, requiring $\sim 24$ hops for 10 million rows—each potentially a slow disk I/O. A B+ tree aligns each node to a 4 KB–16 KB page, achieving a fan-out of hundreds and reducing height to 3–4.
- **Go Deeper:** Even in memory, B+ trees have superior CPU cache-line locality compared to pointer-chasing binary trees.
- **Likely Follow-Up:** When *is* a Red-Black tree used? *Answer:* In-memory kernel structures (Linux `vma` / CFS scheduler) or in-memory index structures where node size isn't tied to disk pages.
- **Common Trap:** Claiming Red-Black trees are unbalanced—they are balanced, just binary (fan-out 2).
</details>

<details>
<summary>3. [Intermediate] What happens during a B+ tree leaf split vs. an internal node split?</summary>

- **Concise Answer:** When a leaf overflows, it splits in two and **copies** the smallest key of the right leaf up to the parent (so the key remains in the leaf). When an internal node overflows, it splits and **pushes** the middle key up to the parent (removing it from the child).
- **Go Deeper:** In the worst case, splits cascade all the way up to the root, increasing tree height by 1.
- **Likely Follow-Up:** What is the average page occupancy of a B+ tree under random inserts? *Answer:* Roughly $\ln(2) \approx 69\%$.
- **Common Trap:** Pushing (removing) the key out of a leaf during a leaf split, which would lose that key from the leaf level.
</details>

<details>
<summary>4. [Intermediate] How does a B+ tree handle duplicate search keys?</summary>

- **Concise Answer:** Real DBMSs make every key unique internally by appending the Row ID (RID or Primary Key) as a tie-breaker: `(search_key, RID)`. Alternatively, a leaf stores the key once followed by a variable-length list of RIDs.
- **Go Deeper:** Appending `RID` keeps leaf entries fixed/uniform and avoids giant overflow lists on low-cardinality columns.
- **Likely Follow-Up:** What if a column has only 2 distinct values (e.g., `boolean`)? *Answer:* A B+ tree has poor selectivity there; a bitmap index or partial index is often better.
- **Common Trap:** Saying B+ trees cannot index non-unique columns.
</details>

<details>
<summary>5. [Intermediate] Why is a sequential primary key (like `BIGINT` identity or UUIDv7) much faster to insert into a B+ tree than random `UUIDv4`?</summary>

- **Concise Answer:** Sequential keys always append to the rightmost leaf page, keeping that single hot leaf in the buffer pool and packing pages nearly 100% full. Random `UUIDv4` keys scatter inserts across all leaf pages, causing frequent 50% page splits, cache thrashing, and random disk writes.
- **Go Deeper:** PostgreSQL/InnoDB both suffer B+ tree fragmentation from random UUIDs, though InnoDB suffers more because the entire table is clustered in that B+ tree.
- **Likely Follow-Up:** How can you mitigate page splits if you must use random keys? *Answer:* Use time-ordered UUIDv7, or tune `fillfactor` if updates/inserts cluster locally.
- **Common Trap:** Thinking UUIDv4 is only slower because it's 16 bytes vs. 8 bytes—the real killer is **loss of locality**.
</details>

<details>
<summary>6. [Intermediate] Explain latch crabbing (coupling) in concurrent B+ tree operations.</summary>

- **Concise Answer:** A thread latches the parent node, latches the child node, and releases the parent's latch immediately if the child is "safe" (for insert: not full; for delete: above half-full). This prevents locking the entire tree from the root on every operation.
- **Go Deeper:** Optimistic latch crabbing takes shared latches down to the leaf and only restarts with exclusive latches if the leaf actually needs a split/merge.
- **Likely Follow-Up:** How does PostgreSQL's Lehman-Yao B+ tree improve on latch crabbing? *Answer:* By adding a right-link and high-key per node, readers never hold two latches simultaneously—if a split occurs mid-search, the reader simply follows the right-link.
- **Common Trap:** Confusing B+ tree page latches with transaction-level row locks.
</details>

<details>
<summary>7. [Advanced] Compare B+ trees with LSM-trees (used in RocksDB, Cassandra).</summary>

- **Concise Answer:** B+ trees update pages in place, giving predictable, fast reads but higher random write amplification on splits. LSM-trees buffer writes in memory (MemTable) and flush sequentially to immutable sorted files (SSTables), delivering far higher write throughput at the cost of background compaction and slightly higher read amplification.
- **Go Deeper:** LSM-trees use Bloom filters to avoid reading SSTables that don't contain a lookup key.
- **Likely Follow-Up:** Which is better for read-heavy OLTP with strict tail-latency SLAs? *Answer:* Usually B+ trees, because compaction pauses and multi-SSTable reads can add tail latency in LSM-trees.
- **Common Trap:** Claiming LSM-trees are always faster than B+ trees—they trade read/space amplification for write throughput.
</details>

<details>
<summary>8. [Advanced] How does prefix compression (or suffix truncation) increase B+ tree fan-out?</summary>

- **Concise Answer:** Internal nodes only need enough key bytes to distinguish between two subtrees (suffix truncation) and can factor out common leading bytes on a page (prefix compression). Shorter keys allow more child pointers per internal page, increasing fan-out and reducing tree height.
- **Go Deeper:** For example, separating `"apple_pie"` and `"apricot"` in an internal node only requires the routing key `"apr"`.
- **Likely Follow-Up:** Can you do suffix truncation on leaf nodes? *Answer:* No—leaf nodes must store the full keys (though prefix compression still works).
- **Common Trap:** Thinking internal keys must always be exact copies of full leaf keys.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** A B+ tree uses block size $B = 1024$ bytes, search key $k = 8$ bytes, block pointer $P_b = 4$ bytes, and record pointer $P_r = 8$ bytes. Compute the internal order $p$, leaf capacity $p_{\text{leaf}}$, and maximum records stored in height $h = 3$.
   - **Solution:**
     - Internal: $4p + 8(p - 1) \le 1024 \implies 12p \le 1032 \implies p = \mathbf{86}$.
     - Leaf: $p_{\text{leaf}}(8 + 8) + 4 \le 1024 \implies 16\,p_{\text{leaf}} \le 1020 \implies p_{\text{leaf}} = \mathbf{63}$.
     - Max records at $h = 3$: $p^2 \cdot p_{\text{leaf}} = 86^2 \times 63 = 7396 \times 63 = \mathbf{465{,}948}$ records.

2. **Problem:** Insert keys `10, 20, 30, 40, 50` into an empty B+ tree where each node holds at most **3 keys** (4 pointers). Show the tree after `40` and after `50`.
   - **Solution:**
     - After `10, 20, 30`: single leaf `[10, 20, 30]`.
     - Insert `40`: leaf overflows (`[10, 20, 30, 40]`), splits into `[10, 20]` and `[30, 40]`, copying `30` up to new root:
       - Root: `[30]`, Leaves: `[10, 20] <-> [30, 40]`.
     - Insert `50`: fits into right leaf -> Root: `[30]`, Leaves: `[10, 20] <-> [30, 40, 50]`.

## 14. Further Reading
- [PostgreSQL Documentation: B-Tree Implementation (`nbtree`)](https://www.postgresql.org/docs/current/btree-implementation.html)
- [MySQL 8.4 Reference Manual: The Physical Structure of an InnoDB Index](https://dev.mysql.com/doc/refman/8.4/en/innodb-physical-structure.html)
- [CMU 15-445: B+ Trees Lecture Notes](https://15445.courses.cs.cmu.edu/)

---
**Navigation:** [Previous: Ordered Indexes](./02-ordered-indexes.md) | [Module Index](./README.md) | [Next: Hashing (Static and Extendible)](./04-hashing-static-and-extendible.md)
