# Shadow Paging

> **Summary:** Shadow paging is a copy-on-write recovery technique that maintains two page tables—a persistent shadow table and a mutable current table—switching atomically at commit to achieve NO-UNDO / NO-REDO recovery without a write-ahead log.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Write-Ahead Logging](./00-write-ahead-logging.md), [Disks, Pages, and the Buffer Pool](../06-storage-and-indexing/00-disks-pages-and-buffer-pool.md) |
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
**Shadow Paging** is a log-free crash recovery mechanism based on **Copy-on-Write (CoW)**. Instead of modifying database pages in place, the DBMS maintains two directory structures:
1. **Shadow Page Table:** Points to the last committed, consistent set of pages on disk. It is **never modified** during a transaction.
2. **Current Page Table:** Starts as a copy of the shadow page table. Whenever a transaction modifies a page, a **new physical page** is allocated on disk, the update is written to the new copy, and the current page table is updated to point to it.

Commit is a single atomic pointer swap: once all new pages and the current page table are flushed to disk, the root pointer switches from the shadow table to the current table.

## 2. Why It Exists
- **Zero-Log Recovery:** Eliminates the complexity of Write-Ahead Logging, LSNs, Redo scans, and Undo rollbacks.
- **Instant Crash Recovery:** If a crash occurs before commit, the shadow page table on disk is untouched—recovery simply discards the unreferenced new pages.
- **Free Snapshot Isolation:** Because old pages are never overwritten in place, concurrent readers can read the shadow tree without blocking writers.

## 3. Intuition & Analogy
Imagine editing a crucial printed report:
- Instead of erasing sentences on the original master copy (in-place update), you photocopy the pages you want to change, make edits on the new photocopies, and clip them into a **draft binder** (Current Page Table).
- Unchanged pages still point to the original sheets in the **master binder** (Shadow Page Table).
- When you finish, you swap the "Official Copy" label onto the new binder in one motion. If a fire alarm interrupts you mid-edit, the original binder is still 100% intact.

## 4. How It Works
```mermaid
flowchart TD
    ROOT["Master Root Pointer (Disk)"] -->|"Before Commit"| SPT["Shadow Page Table"]
    ROOT -.->|"Atomic Swap on Commit"| CPT["Current Page Table"]
    SPT --> P1["Page 1 (Original)"]
    SPT --> P2["Page 2 (Original - Unmodified)"]
    SPT --> P3["Page 3 (Original)"]
    CPT --> P1_NEW["Page 1' (Modified Copy)"]
    CPT --> P2
    CPT --> P3_NEW["Page 3' (Modified Copy)"]
```

### Step-by-Step Mechanics
1. **Transaction Start:** Copy the Shadow Page Table into the Current Page Table. Both point to the same physical disk blocks.
2. **Page Modification (Copy-on-Write):** When modifying logical page `i`:
   - If logical page `i` has not been copied yet in this transaction, allocate a free physical block `B_new`, copy the page contents, apply the modification, and set `Current[i] = B_new`.
   - `Shadow[i]` still points to `B_old`.
3. **Commit:**
   - Flush all newly written data pages (`B_new`) to disk (`fsync`).
   - Flush the Current Page Table to disk (`fsync`).
   - Atomically update the single **DB Master Root Pointer** on disk to point to the Current Page Table (making it the new Shadow Page Table), then `fsync`.
   - Reclaim old physical blocks (`B_old`) that are no longer referenced by any active snapshot.
4. **Abort / Crash Recovery:**
   - Discard the Current Page Table and free any newly allocated blocks. The Shadow Page Table remains valid—**NO-UNDO and NO-REDO** are required.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Shadow Page Table** | Immutable page directory on disk representing the last committed consistent database state. |
| **Current Page Table** | Mutable page directory used by an active transaction to track copy-on-write page locations. |
| **Copy-on-Write (CoW)** | Strategy of allocating and writing to a new physical block rather than overwriting an existing block in place. |
| **Garbage Collection (Free-Page Reclamation)** | Process of identifying and freeing old physical blocks no longer referenced by the current root or any active reader snapshot. |
| **Write Amplification (Tree CoW)** | Cascading rewrites up a B+ tree (leaf → internal → root) when any single leaf is copied-on-write. |

## 6. Worked Example / Numerical
**Scenario:** A database has 1,000 logical pages (`4 KB` each) indexed by a 3-level CoW B+ tree (Root → 10 Internal → 1,000 Leaves). A transaction updates **1 row** on Leaf Page #42, then commits.
1. **Shadow Paging / CoW B+ Tree:**
   - Leaf Page #42 cannot be overwritten in place → write `Leaf #42'` (`4 KB`).
   - Its parent Internal Page #1 points to `#42`, so its child pointer changes → write `Internal #1'` (`4 KB`).
   - Root Page points to `Internal #1`, so its child pointer changes → write `Root'` (`4 KB`).
   - Write new Superblock / Master Root Pointer (`4 KB`).
   - **Total written for 1 row update:** $4 \times 4\text{ KB} = 16\text{ KB}$ (plus `fsync` barriers), even if the row change was only 20 bytes!
2. **Compare with WAL (In-Place):**
   - Append ~100 bytes to sequential WAL + `fsync`, while the dirty page remains in RAM and coalesces future updates.
   - **Result:** For small random OLTP updates, shadow paging causes significantly higher write amplification and fragments contiguous pages across disk.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - **NO-UNDO / NO-REDO recovery:** Instant restart after crash—just mount the last valid root pointer.
  - **No torn-page risk on committed data:** Old pages are never overwritten in place before the root swaps.
  - **Lock-free read snapshots:** Readers traverse an immutable tree without interfering with a concurrent writer.
- **Disadvantages:**
  - **Data Fragmentation:** Logical neighbors (e.g., pages 1, 2, 3) get scattered physically across disk over time, hurting sequential scan performance (especially on HDDs).
  - **High Commit Overhead & Write Amplification:** Every commit must flush modified pages, page table/tree path, and the root pointer synchronously (`FORCE`-like behavior).
  - **Limited Write Concurrency:** Classic shadow paging serializes writers (single-writer, multiple-reader) because two concurrent writers would produce conflicting page tables.
  - **Garbage Collection Overhead:** Requires tracking and reclaiming unreferenced old pages.

## 8. Comparison Table
| Dimension | Shadow Paging (CoW) | Write-Ahead Logging (WAL / ARIES) |
| :--- | :--- | :--- |
| **Update Style** | Out-of-place (Copy-on-Write) | In-place (buffered in RAM) |
| **Recovery Logic** | NO-UNDO / NO-REDO | UNDO + REDO (ARIES) |
| **Crash Restart Time** | Instant ($O(1)$) | Proportional to WAL since last checkpoint |
| **Write Concurrency** | Typically 1 writer at a time | High (row-level locking + group commit) |
| **Disk Locality** | Fragments over time | Preserves physical clustering |
| **Small-Update Cost** | High (cascading page/tree writes + syncs) | Low (sequential WAL append + group commit) |

## 9. Real-World Usage
- **LMDB (Lightning Memory-Mapped Database):** Uses CoW B+ trees with dual meta-pages (ping-pong root pointers), supporting single-writer / multi-reader MVCC with zero WAL and instant crash recovery.
- **Filesystems (ZFS, Btrfs, APFS):** Use CoW tree-based shadow paging at the filesystem block layer to provide atomic snapshots and crash consistency.
- **Historical & Analytical Systems:** Early System R prototypes tested shadow paging before IBM moved to WAL/ARIES for OLTP; modern analytical/embedded engines (e.g., DuckDB's checkpointed block storage) use CoW-style metadata/block updates for bulk-oriented workloads.

## 10. Common Misconceptions
- *"Shadow paging is completely obsolete."* — False. While WAL won for high-concurrency OLTP databases, CoW/shadow-paging thrives in **embedded KV stores (LMDB)**, **modern filesystems (ZFS, Btrfs)**, and **single-writer analytical engines**.
- *"Shadow paging requires zero disk syncs."* — False. Commit still requires strict `fsync()` ordering: new pages and page table *must* hit stable storage **before** the root pointer swaps.
- *"Shadow paging supports multiple concurrent writers out of the box."* — False. Classic shadow paging struggles with concurrent writers modifying the same page table, usually restricting writes to one writer at a time (or requiring complex page-table merging).

## 11. Quick Revision
- Shadow paging uses **two page tables**: immutable **Shadow** (last committed) and mutable **Current** (Copy-on-Write).
- Commit atomically swaps the **Master Root Pointer** after flushing new pages and the current table.
- Recovery is **NO-UNDO / NO-REDO** (instantaneous).
- Major OLTP drawbacks: **disk fragmentation**, **cascading tree write amplification**, **synchronous commit flushes**, and **single-writer concurrency**.
- **1-Minute Spoken Interview Answer:** "Shadow paging is a copy-on-write recovery technique that avoids Write-Ahead Logging by never overwriting committed pages in place. It keeps a persistent Shadow Page Table and a Current Page Table; modified pages are written to new disk blocks, and commit is an atomic root-pointer swap. This gives instant NO-UNDO/NO-REDO recovery and free read snapshots, which is why systems like LMDB and ZFS use it. However, for high-concurrency OLTP databases, WAL won because shadow paging fragments sequential data, causes cascading page-table writes on small updates, and limits write concurrency."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How does shadow paging achieve NO-UNDO and NO-REDO crash recovery?</summary>

- **Concise Answer (2–5 sentences):** Because a transaction never overwrites committed pages in place, the Shadow Page Table on disk always points to a consistent committed state—so no **Undo** is needed if a crash happens before commit. And because all new pages and the Current Page Table are flushed to disk *before* the root pointer swaps at commit, no **Redo** is needed after commit.
- **Go Deeper:** On restart, the engine simply reads the active root pointer; any orphaned pages from an interrupted transaction are eventually reclaimed as free space.
- **Likely Follow-Up:** What if a crash happens *while* writing the new root pointer? *Answer:* Engines use two alternating meta-pages (ping-pong headers) with checksums and generation numbers, falling back to the older valid meta-page if the newer one has a bad checksum.
- **Common Trap:** Saying shadow paging uses a redo log for committed pages.
</details>

<details>
<summary>2. [Basic] Why did Write-Ahead Logging replace shadow paging in mainstream OLTP databases?</summary>

- **Concise Answer (2–5 sentences):** Shadow paging suffers from three OLTP bottlenecks: (1) **fragmentation** destroys sequential scan locality, (2) **write amplification** forces full page/directory flushes on every small update instead of group-committing tiny log records, and (3) **poor write concurrency** because merging concurrent page-table changes is complex.
- **Go Deeper:** In OLTP, hundreds of transactions per second update 100-byte rows; WAL turns those into sequential appends, whereas shadow paging turns each into multiple random page writes.
- **Likely Follow-Up:** When is shadow paging *better* than WAL? *Answer:* Read-heavy or single-writer workloads where instant restart, zero log management, and lock-free snapshots matter (e.g., LMDB, ZFS).
- **Common Trap:** Claiming shadow paging is slower at *recovery* than WAL—shadow paging is actually faster at recovery, just slower at *normal OLTP writes*.
</details>

<details>
<summary>3. [Intermediate] What is the "cascading update" problem in Copy-on-Write B+ trees?</summary>

- **Concise Answer (2–5 sentences):** In a CoW B+ tree, modifying a single leaf page requires writing a new copy of that leaf at a new physical address. Because its parent internal node holds the leaf's old address, the parent must also be copied-on-write, which forces its grandparent to be copied, all the way up to the root page.
- **Go Deeper:** A 4-level B+ tree with 16 KB pages writes $4 \times 16\text{ KB} = 64\text{ KB}$ just to update one 50-byte row (unless batched across many updates in one transaction).
- **Likely Follow-Up:** How do CoW engines mitigate this? *Answer:* By batching multiple updates into larger transactions or buffering writes in memory and flushing them together in a single tree-rewrite pass.
- **Common Trap:** Thinking only the modified leaf page needs to be copied.
</details>

<details>
<summary>4. [Intermediate] How does garbage collection work in shadow paging?</summary>

- **Concise Answer (2–5 sentences):** When a transaction commits and swaps the root pointer, the old physical pages replaced by CoW are no longer needed by future transactions—*unless* an older active read snapshot is still referencing them. A garbage collector (or free-list tracker) reclaims old pages only after no active reader holds a snapshot older than the commit that replaced them.
- **Go Deeper:** Long-running read transactions in CoW systems (like LMDB) prevent old pages from being reused, causing the database file to grow rapidly—similar to how long transactions block `VACUUM` in PostgreSQL.
- **Likely Follow-Up:** What happens if the system crashes before reclaiming orphaned pages from an uncommitted transaction? *Answer:* A free-space scan (or persistent free-list/allocator tree) identifies unreferenced pages on startup or lazily.
- **Common Trap:** Assuming old pages can be immediately overwritten the instant a transaction commits, ignoring active readers.
</details>

<details>
<summary>5. [Intermediate] Why does shadow paging cause data fragmentation?</summary>

- **Concise Answer (2–5 sentences):** Even if a table's pages are initially laid out contiguously on disk (pages 1, 2, 3, 4), updating page 2 forces it to be written to a new free block (say, block 950). Over thousands of updates, logically adjacent pages become physically scattered across the disk, degrading range-scan performance.
- **Go Deeper:** While SSDs have much lower random-read penalties than HDDs, fragmentation still hurts prefetching/read-ahead and OS page-cache efficiency.
- **Likely Follow-Up:** How do WAL-based engines avoid this? *Answer:* WAL updates data pages *in place*, preserving their original physical block positions.
- **Common Trap:** Thinking fragmentation only affects memory, not disk layout.
</details>

<details>
<summary>6. [Intermediate] How does SQLite's default rollback journal compare to shadow paging?</summary>

- **Concise Answer (2–5 sentences):** SQLite's rollback journal is *not* shadow paging; it updates the main database file **in place** after first copying original before-images into a separate `-journal` file. Deleting the journal file is the atomic commit point. Shadow paging never modifies the old pages in place at all.
- **Go Deeper:** SQLite's `-wal` mode, by contrast, appends new page images to a `-wal` file and later checkpoints them back into the main file.
- **Likely Follow-Up:** Which is faster for concurrent readers: rollback journal or WAL mode? *Answer:* WAL mode, because readers can read committed state while a writer appends to `-wal`.
- **Common Trap:** Confusing rollback journals with shadow paging.
</details>

<details>
<summary>7. [Advanced] Why is achieving multi-writer concurrency difficult in shadow paging?</summary>

- **Concise Answer (2–5 sentences):** If two transactions `T1` and `T2` both clone the Shadow Page Table and modify different rows—even on *different* pages—they produce two independent Current Page Tables. Swapping the root pointer to `T1`'s table would lose `T2`'s changes, requiring complex page-table merging or fine-grained latching that defeats the simplicity of shadow paging.
- **Go Deeper:** Merging two CoW B+ trees concurrently without conflicts essentially requires either a central coordinator or falling back to logical logging/redo.
- **Likely Follow-Up:** How does LMDB handle writes? *Answer:* LMDB enforces a strict **single-writer** lock (one write transaction at a time), while allowing unlimited lock-free concurrent readers.
- **Common Trap:** Claiming shadow paging naturally supports high-concurrency multi-writer OLTP.
</details>

<details>
<summary>8. [Advanced] Explain the two `fsync()` barriers required for safe shadow-paging commit.</summary>

- **Concise Answer (2–5 sentences):** Barrier 1: All newly allocated CoW data pages and the new Current Page Table must be `fsync()`ed to stable storage **before** writing the new Master Root Pointer; otherwise, a crash could leave the root pointing to uninitialized garbage blocks. Barrier 2: The Master Root Pointer write itself must be `fsync()`ed before returning `COMMIT` success to the client to guarantee Durability.
- **Go Deeper:** Without Barrier 1, disk write reordering in the OS or drive cache can persist the root pointer before the leaf pages.
- **Likely Follow-Up:** Why do CoW engines use two alternating root slots (meta-page A and meta-page B)? *Answer:* So a crash while overwriting one root slot never corrupts the previous valid root slot.
- **Common Trap:** Thinking a single `fsync()` at the end is enough if the OS reorders writes.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A CoW B+ tree has height 4 (root + 2 internal levels + leaf level) with 8 KB pages. A single-writer transaction updates 3 tuples on 3 different leaf pages that share the same internal parent, then commits. How many KB of tree pages + meta-page (8 KB) must be written?
   - **Solution:** 3 leaves (`24 KB`) + 1 shared internal parent (`8 KB`) + 1 grandparent (`8 KB`) + 1 root (`8 KB`) + 1 meta-page (`8 KB`) = $7 \times 8\text{ KB} = 56\text{ KB}$.
2. **Problem:** Suppose `Shadow[5] = Block 12`. Transaction `T1` updates logical page 5 twice before committing. How many new physical blocks are allocated?
   - **Solution:** **One** new physical block (e.g., `Block 88`). The first update copies `Block 12` to `Block 88` and sets `Current[5] = 88`; the second update within the *same* uncommitted transaction can modify `Block 88` in place because no committed shadow table points to `Block 88` yet.

## 14. Further Reading
- [LMDB Technical Design (Symas)](https://www.symas.com/mdb)
- [Gray et al. (1981): The Recovery Manager of the System R Database Manager (discusses Shadow Paging vs. Logging)](https://dl.acm.org/doi/10.1145/356842.356847)

---
**Navigation:** [Previous: ARIES Overview](./02-aries-overview.md) | [Module Index](./README.md) | [Next: Backup and Point-in-Time Recovery](./04-backup-and-point-in-time-recovery.md)
