# Disks, Pages, and the Buffer Pool

> **Summary:** Databases persist data on block-addressed storage in fixed-size pages and cache hot pages in an in-memory buffer pool using replacement and pinning policies to minimize slow disk I/O.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [DBMS Foundations](../00-foundations/README.md) |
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
Storage in a relational DBMS is organized hierarchically across three layers:
1. **Secondary Storage (HDD / SSD / NVMe):** Non-volatile block devices where data is read and written in fixed-size blocks (typically 4 KB to 16 KB), never individual bytes.
2. **Database Pages (Blocks):** Fixed-size logical containers (e.g., 8 KB in PostgreSQL, 16 KB in MySQL InnoDB) structured internally—commonly as **slotted pages**—to hold variable-length tuples, metadata headers, and free space.
3. **Buffer Pool (Buffer Manager):** A pre-allocated region of main memory (RAM) divided into **frames** of the same size as disk pages. The buffer manager loads pages from disk into frames on demand, tracks dirty (modified) pages and active pins, and evicts pages using a replacement policy when frames are full.

## 2. Why It Exists
- **Bridging the Speed Gap:** RAM access takes ~100 nanoseconds, whereas NVMe SSD random reads take ~10–100 microseconds and HDD seeks take ~5–10 milliseconds (orders of magnitude slower). Minimizing disk I/O is the primary performance goal of a storage engine.
- **Amortizing I/O Overhead:** Reading a 4 KB–16 KB page in one I/O amortizes seek/controller overhead across dozens or hundreds of rows and exploits spatial locality.
- **Why Not Just OS Page Cache?** Databases manage their own buffer pool instead of relying solely on the OS page cache because the DBMS knows query semantics (e.g., sequential scan vs. index lookup), must enforce **Write-Ahead Logging (WAL)** ordering (flush log before dirty data page), and must **pin** pages in memory during concurrent access.

## 3. Intuition & Analogy
Think of a **university library**:
- **Disk** is the massive underground archive where books (pages) are stored in numbered boxes. Fetching a box takes minutes.
- **Buffer Pool** is the reading-room desk with a limited number of slots (frames).
- **Pinning** is placing a "Do Not Remove — Currently Reading" bookmark on a book so the librarian does not return it to the archive while you are using it.
- **Dirty Page** is a book where you made pencil annotations (updates) that have not yet been copied back to the archival master copy.
- **Replacement Policy (LRU / Clock)** decides which unpinned book on the desk goes back to the archive when a new book arrives and the desk is full.

## 4. How It Works

### Slotted Page Layout
A slotted page separates fixed-size slot pointers (growing forward from the header) from variable-length tuples (growing backward from the end of the page):

```text
+-------------------------------------------------------------------+
| Page Header (LSN, free space pointers, slot count, flags)         |
+-------------------------------------------------------------------+
| Slot 0 (offset, len) | Slot 1 (offset, len) | ...  -->            |
+-------------------------------------------------------------------+
|                        Free Space                                 |
+-------------------------------------------------------------------+
|            <--  | Tuple 1 (var len)    | Tuple 0 (var len)        |
+-------------------------------------------------------------------+
```

Because external indexes reference `(PageID, SlotNumber)` (a **RID / Tuple ID**), the DBMS can compact free space inside a page by moving tuples without updating any external index pointers—only the local slot offset changes.

### Buffer Pool Request Flow
```mermaid
flowchart TD
    A["Execution Engine requests Page P"] --> B{"Page P in Buffer Pool Page Table?"}
    B -- Yes --> C["Increment pin_count; return frame address"]
    B -- No --> D{"Free frame available?"}
    D -- Yes --> G["Allocate free frame"]
    D -- No --> E["Run replacement policy (Clock / LRU-K) to pick unpinned victim (pin_count == 0)"]
    E --> F{"Is victim dirty?"}
    F -- Yes --> F1["Flush WAL up to page LSN, then write victim page to disk"]
    F1 --> G
    F -- No --> G
    G --> H["Read Page P from disk into frame; pin_count = 1; update Page Table"]
    H --> C
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Page / Block** | Fixed-size unit of storage and disk-to-memory transfer (e.g., 8 KB in PostgreSQL, 16 KB in InnoDB). |
| **Slotted Page** | Page organization storing a header, an array of `(offset, length)` slot pointers, and variable-length tuples growing inward from opposite ends. |
| **Buffer Pool** | In-memory cache of fixed-size frames managed by the DBMS to hold disk pages. |
| **Frame** | A single page-sized slot in the buffer pool RAM array. |
| **Pin Count** | Reference counter tracking how many active transactions/threads are currently accessing a frame; a pinned page (`pin_count > 0`) cannot be evicted. |
| **Dirty Bit** | Flag indicating that a frame has been modified in memory and differs from its copy on disk. |
| **Clock (Second-Chance) Algorithm** | Low-overhead approximation of LRU using a circular buffer and a single reference bit per frame. |
| **Sequential Flooding** | Cache pollution where a large sequential scan evicts all hot working-set pages from a naive LRU buffer pool. |

## 6. Worked Example / Numerical

### Numerical 1: Slotted-Page Tuple Capacity
Suppose PostgreSQL uses an **8,192-byte** (8 KB) page with:
- Page header = **24 bytes**
- Slot (line pointer) = **4 bytes** per tuple
- Tuple size = **120 bytes** (including tuple header, aligned)

How many tuples fit on a single page?

$$\text{Available space} = 8192 - 24 = 8168 \text{ bytes}$$

Each tuple requires $120 + 4 = 124$ bytes (tuple + its slot pointer):

$$N_{\text{tuples}} = \left\lfloor \frac{8168}{124} \right\rfloor = 65 \text{ tuples}$$

- Space used = $24 + 65 \times (120 + 4) = 24 + 8060 = 8084$ bytes.
- Remaining free space = $8192 - 8084 = 108$ bytes (not enough for another 124-byte tuple + slot).

### Numerical 2: Buffer Pool Effective Access Time (EAT)
Suppose a RAM frame access takes $t_{\text{mem}} = 100\text{ ns}$ and a disk page read (miss) takes $t_{\text{disk}} = 100\,\mu\text{s} = 100{,}000\text{ ns}$ (NVMe SSD).
Compare hit ratio $h = 99\%$ vs. $h = 90\%$:

$$\text{EAT} = h \cdot t_{\text{mem}} + (1 - h) \cdot (t_{\text{mem}} + t_{\text{disk}})$$

- At $h = 0.99$: $\text{EAT} = 0.99(100) + 0.01(100{,}100) = 99 + 1{,}001 = 1{,}100\text{ ns} \approx 1.1\,\mu\text{s}$.
- At $h = 0.90$: $\text{EAT} = 0.90(100) + 0.10(100{,}100) = 90 + 10{,}010 = 10{,}100\text{ ns} \approx 10.1\,\mu\text{s}$.

A drop of 9 percentage points in hit ratio increases average page access latency by **> 9x**.

## 7. Advantages, Disadvantages & Trade-Offs
- **Larger Page Sizes (e.g., 16 KB vs. 4 KB):**
  - *Pros:* Higher B+ tree fan-out, better compression, fewer I/Os for sequential scans.
  - *Cons:* More read/write amplification for small random point lookups; higher risk of **torn pages** (partial writes on power loss, requiring doublewrite buffers or full-page writes in WAL).
- **DBMS Buffer Pool vs. OS Page Cache:**
  - *Pros:* Prevents double-buffering (when using `O_DIRECT`), enables WAL-before-data flushing, supports scan-resistant replacement (LRU-K, 2Q, Clock-sweep).
  - *Cons:* Complex memory tuning (`shared_buffers` / `innodb_buffer_pool_size`) and custom concurrency latching.

## 8. Comparison Table
| Policy / Mechanism | How It Works | Resistant to Sequential Flooding? | Overhead |
| :--- | :--- | :--- | :--- |
| **LRU (Least Recently Used)** | Evicts page with oldest last access | No (one full scan wipes cache) | High (mutex/list move on every hit) |
| **Clock (Second-Chance)** | Circular sweep; clears `ref_bit=1` to `0`, evicts first `0` | No (unless combined with scan rings) | Very low (1 bit, no global lock per hit) |
| **LRU-K (e.g., LRU-2)** | Tracks timestamps of last $K$ accesses | Yes (single-access scan pages stay cold) | Moderate |
| **2Q / Midpoint Insertion (InnoDB)** | New pages enter midpoint/probation list; promoted to hot list only on re-access | Yes | Low–Moderate |

## 9. Real-World Usage
- **PostgreSQL:** Uses 8 KB pages by default, a `shared_buffers` pool managed by a **Clock-sweep** algorithm, and a small **ring buffer** for bulk sequential scans/VACUUM so they reuse a few frames instead of evicting the entire `shared_buffers`. It also relies on the OS page cache (buffered I/O).
- **MySQL (InnoDB):** Uses 16 KB pages by default, manages `innodb_buffer_pool_size` with a **midpoint-insertion LRU** (3/8 old sublist, 5/8 young sublist) to defeat sequential flooding, and typically uses `O_DIRECT` to bypass the OS page cache.

## 10. Common Misconceptions
1. **"Larger buffer pool is always better, so set it to 95% of RAM."** — Setting `shared_buffers` or `innodb_buffer_pool_size` too high starves the OS, query sort/hash memory (`work_mem`), and connection buffers, causing OS swapping that destroys performance.
2. **"SSD random I/O is as fast as RAM, so buffer pools no longer matter."** — Even fast NVMe SSDs are 100x–1,000x slower than DRAM, and SSDs have finite write endurance; buffer pools remain critical.
3. **"Pinning a page means locking the row for a transaction."** — A **pin** is a physical memory-management reference count (preventing eviction), whereas a **lock** is a logical concurrency-control mechanism (preventing conflicting reads/writes).

## 11. Quick Revision
- Disks transfer data in fixed-size **pages/blocks** (4 KB–16 KB), not individual rows.
- **Slotted pages** store `(offset, length)` slots at the front and variable-length tuples at the back so intra-page compaction never breaks external `(PageID, Slot)` RIDs.
- The **Buffer Pool** caches pages in RAM frames, tracking `pin_count` and `dirty` bits.
- Pinned pages (`pin_count > 0`) cannot be evicted; dirty victim pages must obey WAL ordering before disk flush.
- Naive LRU suffers from **sequential flooding**; real DBMSs use **Clock-sweep + ring buffers** (PostgreSQL) or **midpoint-insertion LRU / LRU-K** (InnoDB).
- **1-Minute Spoken Interview Answer:** "Databases read and write storage in fixed-size pages—typically 8 KB or 16 KB—using slotted-page layouts so tuples can be compacted locally without invalidating external index pointers. Because disk and even NVMe I/O is orders of magnitude slower than RAM, the DBMS maintains an in-memory buffer pool of page-sized frames. Each frame tracks a pin count—so active queries don't have their pages evicted—and a dirty bit so modified pages are flushed to disk while respecting Write-Ahead Logging order. When the pool is full, a scan-resistant replacement policy like Clock-sweep with ring buffers or midpoint-insertion LRU chooses an unpinned victim."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is a database page, and why don't DBMSs read individual rows from disk?</summary>

- **Concise Answer:** A database page is a fixed-size block of storage (typically 4 KB–16 KB) that serves as the atomic unit of I/O between disk and memory. Disks and SSDs are block-addressed, so reading 1 byte still transfers a full hardware sector/page; grouping rows into pages amortizes I/O latency and exploits spatial locality.
- **Go Deeper:** Pages also carry metadata (LSN for recovery, checksums for corruption detection, free-space pointers).
- **Likely Follow-Up:** What happens if a single row is larger than a page? *Answer:* Systems use overflow/TOAST (PostgreSQL) or off-page storage (InnoDB) to store large columns out-of-line and keep a small pointer in the main page.
- **Common Trap:** Confusing a database page with an OS virtual memory page (typically 4 KB); they are distinct layers even when aligned.
</details>

<details>
<summary>2. [Basic] Explain the difference between pinning a page and locking a row/page.</summary>

- **Concise Answer:** Pinning (`pin_count > 0`) is a physical buffer-pool mechanism that prevents a frame from being evicted from RAM while a thread is actively reading or modifying it. Locking is a logical concurrency-control mechanism (like 2PL) held for a transaction's duration to ensure isolation.
- **Go Deeper:** A thread pins a page for microseconds during a latch-protected read/write, then unpins it; transaction locks are held until commit/abort.
- **Likely Follow-Up:** What is a latch vs. a lock? *Answer:* Latches are lightweight, short-lived physical mutexes protecting in-memory data structures (like a B+ tree node or buffer frame); locks are logical transaction-level primitives with deadlock detection.
- **Common Trap:** Saying pinned pages cannot be modified by other transactions—other threads can pin the same page concurrently; latches coordinate physical access.
</details>

<details>
<summary>3. [Intermediate] How does a slotted page handle variable-length records and deletions without breaking external indexes?</summary>

- **Concise Answer:** A slotted page stores a slot array `(offset, length)` growing forward from the header and variable-length tuples growing backward from the end of the page. External indexes reference `(PageID, SlotNumber)`, so when a tuple is deleted or updated, the page can compact free space internally by shifting tuples and updating only the local slot offsets.
- **Go Deeper:** Deleted slots are marked as tombstones/reusable rather than shifting subsequent slot numbers, preserving existing RIDs.
- **Likely Follow-Up:** What if an updated tuple grows larger than the free space on its current page? *Answer:* It moves to another page, leaving a forwarding pointer (or in MVCC/PostgreSQL, a new tuple version is inserted and indexes are updated).
- **Common Trap:** Thinking external B+ tree indexes store raw byte offsets into a page—that would make intra-page compaction impossible.
</details>

<details>
<summary>4. [Intermediate] Why do databases manage their own buffer pool instead of relying solely on the OS page cache?</summary>

- **Concise Answer:** The OS page cache does not understand database semantics: it cannot enforce WAL ordering (flushing log records before dirty data pages), cannot pin pages against eviction, and uses generic replacement policies that get polluted by large sequential scans.
- **Go Deeper:** Bypassing the OS cache with `O_DIRECT` (as InnoDB often does) also avoids double-buffering the same page in both OS RAM and DBMS RAM.
- **Likely Follow-Up:** Does PostgreSQL use `O_DIRECT` by default? *Answer:* No, PostgreSQL uses buffered OS I/O by default (typically sizing `shared_buffers` around 25% of RAM so the OS cache handles the rest), though direct I/O options exist in newer versions.
- **Common Trap:** Claiming the OS page cache is always slower—for read-heavy workloads, OS cache hits are fast, but it lacks durability ordering guarantees.
</details>

<details>
<summary>5. [Intermediate] What is sequential flooding, and how do real DBMSs prevent it?</summary>

- **Concise Answer:** Sequential flooding occurs when a full-table scan reads many pages once, causing a naive LRU buffer pool to evict all hot working-set pages. Real DBMSs prevent it using scan-resistant policies like **LRU-K**, **midpoint insertion** (InnoDB puts new pages in the "old" sublist and promotes them only on a second hit), or **ring buffers** (PostgreSQL).
- **Go Deeper:** In a ring buffer, a sequential scan cycles through a tiny fixed set of frames (e.g., 256 KB), leaving the main buffer pool untouched.
- **Likely Follow-Up:** Does Clock-sweep alone prevent sequential flooding? *Answer:* No, Clock approximates LRU; it needs a ring buffer or usage-count threshold to resist scans.
- **Common Trap:** Confusing sequential flooding with thrashing due to an undersized buffer pool on random OLTP traffic.
</details>

<details>
<summary>6. [Intermediate] What must the buffer manager do before evicting a dirty page?</summary>

- **Concise Answer:** Before evicting a dirty page, the buffer manager must write the modified page back to disk, and under Write-Ahead Logging (WAL), it must first ensure all log records up to the page's `pageLSN` have been flushed to stable log storage.
- **Go Deeper:** If a crash occurred after writing the dirty page to disk but before flushing the WAL, the recovery manager could not undo uncommitted changes.
- **Likely Follow-Up:** Can a dirty page be flushed asynchronously in the background? *Answer:* Yes—background writer / checkpointer threads flush dirty pages proactively so foreground queries find clean victims immediately.
- **Common Trap:** Forgetting the WAL flush requirement before dirty page eviction.
</details>

<details>
<summary>7. [Advanced] What is a torn page, and how do databases protect against it?</summary>

- **Concise Answer:** A torn page happens when a crash or power failure interrupts a multi-sector database page write (e.g., 16 KB DB page across four 4 KB hardware sectors), leaving a half-new, half-old corrupted page on disk. Databases prevent this using a **doublewrite buffer** (InnoDB) or **full-page writes** in the WAL after each checkpoint (PostgreSQL).
- **Go Deeper:** In PostgreSQL, the first modification to a page after a checkpoint logs the entire 8 KB page image in the WAL so crash recovery can overwrite the torn page cleanly.
- **Likely Follow-Up:** Why doesn't a standard incremental WAL record fix a torn page? *Answer:* Incremental redo records assume the underlying page is in a consistent before-image state; applying a delta to a half-written page produces garbage.
- **Common Trap:** Assuming hardware atomic 512 B/4 KB sector writes guarantee atomic 16 KB database page writes.
</details>

<details>
<summary>8. [Advanced] Why does the Clock algorithm scale better under high concurrency than strict LRU?</summary>

- **Concise Answer:** Strict LRU requires moving a node to the head of a doubly-linked list on every single page hit, creating severe lock/latch contention on hot pages. Clock only sets a per-frame reference bit (`ref_bit = 1`) on a hit, avoiding global list mutations until an eviction is actually needed.
- **Go Deeper:** PostgreSQL extends Clock with a `usage_count` (0–5) incremented on hits and decremented by the clock hand.
- **Likely Follow-Up:** What is the downside of Clock compared to LRU-2? *Answer:* A single Clock bit provides coarser recency/frequency resolution than LRU-2.
- **Common Trap:** Thinking Clock has worse time complexity for eviction—worst-case sweep is $O(N)$ frames, but amortized cost is $O(1)$.
</details>

## 13. Practice Problems with Solutions

1. **Problem:** A database uses 16 KB (16,384 B) pages with a 64 B header and 4 B slots. If each tuple is 250 B, how many tuples fit per page, and how much internal fragmentation remains?
   - **Solution:** Available = $16{,}384 - 64 = 16{,}320\text{ B}$. Per tuple + slot = $250 + 4 = 254\text{ B}$. $\lfloor 16{,}320 / 254 \rfloor = 64$ tuples. Used = $64 + 64 \times 254 = 16{,}320\text{ B}$. Remaining space = $16{,}384 - 16{,}320 = 64\text{ B}$ (exact fit with 64 B left over).

2. **Problem:** A buffer pool has 4 frames and uses Clock replacement (hand starts at Frame 0, all initially empty). Access sequence: `P1, P2, P3, P4, P1, P5, P2`. Which page is evicted when `P5` arrives, and is `P2` a hit or miss at the end?
   - **Solution:**
     - `P1, P2, P3, P4` load into Frames 0–3 with `ref = 1`. Hand wraps to 0.
     - `P1` hits Frame 0 (`ref` stays 1).
     - `P5` arrives (miss): Hand sweeps Frame 0 (`1->0`), Frame 1 (`1->0`), Frame 2 (`1->0`), Frame 3 (`1->0`), wraps to Frame 0 (now `0`) -> **evicts `P1`**, loads `P5` (`ref=1`), hand moves to Frame 1.
     - `P2` arrives -> **hit** in Frame 1 (`ref=1`).

## 14. Further Reading
- [PostgreSQL Documentation: Database Page Layout](https://www.postgresql.org/docs/current/storage-page-layout.html)
- [PostgreSQL Documentation: Buffer Manager (`src/backend/storage/buffer/README`)](https://git.postgresql.org/gitweb/?p=postgresql.git;a=blob;f=src/backend/storage/buffer/README)
- [MySQL 8.4 Reference Manual: The InnoDB Buffer Pool](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool.html)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: File Organisation](./01-file-organisation.md)
