# Free Space Management

> **Summary:** Free space management tracks which disk blocks are unallocated so the file system can quickly find, allocate, and reclaim storage without scanning the entire volume.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [File Allocation Methods](./01-allocation-methods.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 15–25 min |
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
**Free space management** is the set of on-disk and in-memory data structures—such as **bitmaps**, **free lists**, **grouping**, **counting**, and **B-trees of free extents**—that a file system maintains to track unallocated blocks, satisfy new allocation requests, and reclaim blocks upon file deletion.

## 2. Why It Exists
A 4 TiB disk with 4 KiB blocks contains over **1 billion blocks**. When an application writes data, the file system cannot afford to scan every inode on disk to figure out which blocks are unused. It needs a dedicated index of free blocks that:
- Finds single blocks or large **contiguous runs** quickly.
- Consumes minimal disk and memory space.
- Updates atomically on allocation and deallocation.

## 3. Intuition & Analogy
Think of a **parking garage**:
- **Bitmap:** A board at the entrance with 1 light per parking spot (`0` = empty, `1` = occupied). You can scan a whole row of lights at a glance to find 5 adjacent empty spots!
- **Linked Free List:** A clipboard holding only the number of the first empty spot; when you park there, a sign on the wall tells you the next empty spot. Great for finding 1 spot immediately, terrible for finding 5 adjacent spots.
- **Counting (Free Extents):** A whiteboard listing `(Start Spot 10, 25 empty spots)`. Tiny if spots are empty in big chunks.

## 4. How It Works

```mermaid
flowchart LR
    subgraph Bitmap
        B1["Bits: 1 1 0 0 0 1 0 1"] --> B2["Find first '000' -> blocks 2, 3, 4"]
    end
    subgraph Linked Free List
        L1["Head -> Blk 2"] --> L2["Blk 2 -> Blk 3 -> Blk 4 -> Blk 6"]
    end
    subgraph Counting / Extent
        C1["Free Tree: (2, len=3), (6, len=1)"]
    end
```

1. **Bitmap (Bit Vector):** Uses 1 bit per disk block (`0` = free, `1` = allocated, or vice versa). Finding $k$ contiguous free blocks uses fast bitwise CPU instructions (`ffs` / `ctz`) on 64-bit words.
2. **Linked Free List:** Chains all free blocks together; the superblock stores a pointer to the first free block, and each free block stores the address of the next free block.
3. **Grouping:** A modification of the linked list where the first free block stores the addresses of $N$ free blocks, and the last address points to another block holding the next $N$ free addresses.
4. **Counting (Free-Space B-Trees):** Stores pairs `(first_free_block, count)` for each contiguous run of free blocks, often indexed in a B+ tree by start block and/or length.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Bit Vector (Bitmap)** | Array of bits where bit $i$ indicates whether block $i$ is free or allocated. |
| **Block Group** | A fixed-size region of a partition (e.g., 128 MiB in ext4) containing its own local block bitmap, inode bitmap, and data blocks. |
| **Grouping** | Storing $N$ free-block pointers inside a single free block to reduce disk reads when traversing a free list. |
| **Counting / Free Extent** | Representing a contiguous run of free blocks as `(start_block, length)` instead of listing every block individually. |
| **TRIM / Discard** | An ATA/NVMe command sent by the OS to an SSD to inform its Flash Translation Layer (FTL) that freed blocks no longer hold valid data. |

## 6. Worked Example / Numerical
Consider a **1 TiB ($2^{40}$ B)** disk with **4 KiB ($2^{12}$ B)** blocks.
1. **Total number of blocks:**
   $$\frac{2^{40}}{2^{12}} = 2^{28} = 268,435,456\text{ blocks}$$
2. **Bitmap size:**
   $$\frac{2^{28}\text{ bits}}{8\text{ bits/byte}} = 2^{25}\text{ B} = 32\text{ MiB}$$
   That is just $0.003\%$ of the disk, easily cached in RAM (or split across block groups: e.g., $8,192$ block groups each with a $4\text{ KiB}$ bitmap).
3. **Linked Free List size (on-disk):**
   Uses **0 extra reserved blocks** because pointers live inside the free blocks themselves—but if the disk is 90% full, only 10% of blocks are free, and allocating 1,000 blocks requires 1,000 scattered disk reads unless grouped!
4. **Grouping:** If each 4 KiB block holds 4 B pointers, one block holds $1,024$ pointers ($1,023$ free blocks + $1$ next-group pointer), cutting disk reads by $1,023\times$.

## 7. Advantages, Disadvantages & Trade-Offs
- **Bitmap:** Fast contiguous-run search and compact fixed size, but must be kept in RAM for speed and requires scanning bits if the disk is nearly full (mitigated by per-block-group bitmaps and buddy allocators).
- **Linked Free List:** Zero reserved space overhead and $O(1)$ pop for a single block, but terrible for finding contiguous blocks and requires slow disk I/O to traverse.
- **Grouping:** Fixes free-list traversal overhead, still poor at finding contiguous runs.
- **Counting / B+ Tree of Free Extents:** Tiny metadata when free space is contiguous, supports best-fit/exact-size queries in $O(\log N)$, but grows large if free space becomes heavily fragmented into 1-block holes.

## 8. Comparison Table
| Method | Metadata Space | Single-Block Alloc | Contiguous Alloc | Fragmented Disk Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Bitmap** | Fixed ($N/8$ bytes) | $O(1)$ amortized (with hint/RAM) | Fast (word-level bit scan) | Fixed size; slower scan near 100% full |
| **Linked Free List** | $0$ extra blocks | $O(1)$ (head pop) | Very poor | Poor (scattered pointer reads) |
| **Grouping** | $0$ extra blocks | $O(1)$ amortized | Poor | Better ($N$ pointers per read) |
| **Counting / B+ Tree** | Variable (proportional to free runs) | $O(\log R)$ | Excellent (search by length) | Metadata grows as runs fragment |

## 9. Real-World Usage
- **Linux ext4:** Divides the disk into **block groups** (typically 128 MiB each), each with a 4 KiB block bitmap and inode bitmap, plus an in-memory multi-block buddy allocator for fast contiguous extent allocation.
- **XFS & Btrfs:** Use **B+ trees of free extents** (XFS maintains two B+ trees per Allocation Group: one sorted by starting block, one sorted by extent length) to find exact-size or contiguous free space in $O(\log R)$ time.
- **SSDs & TRIM (`fstrim`):** Modern file systems consult their free-space bitmaps/trees and issue `TRIM` (SATA) or `Deallocate` (NVMe) commands so the SSD controller knows which blocks can be garbage-collected early.

## 10. Common Misconceptions
- **"A bitmap wastes disk space on empty disks."** -> A 4 KiB block bitmap covers 32,768 blocks (128 MiB of data), which is only $0.003\%$ overhead—negligible compared to the speed of contiguous allocation.
- **"Freeing a file in the bitmap overwrites the data on disk with zeros."** -> False. Freeing simply flips the bitmap bit back to `0` (free). The old bytes remain on disk until overwritten, which is why deleted files can sometimes be recovered or why encryption/secure-erase is needed.
- **"Linked free lists are used in modern desktop file systems."** -> False. Modern file systems use bitmaps (ext4, NTFS) or free-extent B+ trees (XFS, Btrfs) because contiguous allocation is critical for performance.

## 11. Quick Revision
- **Free space management** tracks unallocated blocks so the OS avoids scanning the whole volume.
- **Bitmaps** use 1 bit per block: compact ($0.003\%$ for 4 KiB blocks) and great for finding contiguous runs using CPU bit-scan instructions.
- **Linked free lists** store pointers inside free blocks (zero overhead, $O(1)$ single pop, terrible for contiguous allocation).
- **Grouping** packs $N$ free-block addresses into one free block to cut I/O.
- **Counting / Free-Extent B+ Trees** store `(start, length)` pairs—ideal for large contiguous allocations (used by XFS/Btrfs).
- **Block groups** localize bitmaps and data together to reduce HDD seek times and lock contention.
- **1-Minute Spoken Interview Answer:** "Free space management tracks unallocated disk blocks without scanning the entire file system. The four classic approaches are bitmaps, linked free lists, grouping, and counting. Bitmaps use one bit per block, making them compact and very fast at finding contiguous runs using bitwise operations—ext4 uses per-block-group bitmaps. Linked free lists chain free blocks together with zero reserved space, but suffer from slow disk traversal and can't easily find contiguous space; grouping mitigates traversal by packing many pointers per block. Modern extent-based file systems like XFS also use counting—storing `(start, length)` free extents in B+ trees for fast contiguous allocation."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How does a free-space bitmap work, and how much space does it take for a 256 GiB disk with 4 KiB blocks?</summary>

- **Concise Answer (2–5 sentences):** A bitmap dedicates 1 bit per disk block (`0` for free, `1` for used). For a 256 GiB ($2^{38}$ B) disk with 4 KiB ($2^{12}$ B) blocks, there are $2^{26}$ blocks, requiring $2^{26}$ bits $= 2^{23}$ bytes $= 8\text{ MiB}$.
- **Go Deeper:** Notice that the bitmap overhead ratio is fixed at $\frac{1}{8 \times \text{block\_size}}$, which for 4 KiB blocks is $\frac{1}{32,768} \approx 0.00305\%$.
- **Likely Follow-Up:** What happens if the block size is doubled to 8 KiB? (The bitmap shrinks by half to 4 MiB.)
- **Common Trap:** Forgetting to divide bits by 8 to convert to bytes.
</details>

<details>
<summary>2. [Basic] Why are bitmaps preferred over linked free lists in modern file systems?</summary>

- **Concise Answer (2–5 sentences):** Bitmaps allow the file system to inspect thousands of blocks in a single CPU cache line and find contiguous runs of free blocks using fast bitwise instructions. Linked free lists require reading scattered free blocks from disk to traverse the list and cannot efficiently locate contiguous ranges.
- **Go Deeper:** Contiguous runs are essential for both HDDs (fewer seeks) and extent-based metadata compactness (ext4/XFS).
- **Likely Follow-Up:** What is the one advantage of a linked free list? (It consumes zero dedicated metadata blocks when the disk is full.)
- **Common Trap:** Claiming bitmaps are always smaller than free-extent lists (on a mostly empty disk, a single `(start, length)` tuple is far smaller than a bitmap).
</details>

<details>
<summary>3. [Intermediate] Explain "grouping" and "counting" in free-space management.</summary>

- **Concise Answer (2–5 sentences):** **Grouping** improves the linked free list by storing $N$ free-block addresses inside the first free block, with the last slot pointing to the next group block—reducing disk reads by a factor of $N$. **Counting** tracks contiguous runs of free blocks as `(start_block, count)` tuples rather than individual block numbers, drastically shrinking metadata when free space is contiguous.
- **Go Deeper:** XFS takes counting further by maintaining two B+ trees of free extents per Allocation Group: one indexed by block number (for merging adjacent freed extents) and one by length (for fast best-fit allocation).
- **Likely Follow-Up:** When does counting perform poorly? (When free space is heavily fragmented into alternating single-block holes, requiring one tuple per free block.)
- **Common Trap:** Confusing grouping (packing pointers into a free block) with block groups (ext4's physical partitioning of the disk).
</details>

<details>
<summary>4. [Intermediate] Why does ext4 divide a volume into "block groups" instead of using one giant bitmap?</summary>

- **Concise Answer (2–5 sentences):** Splitting a volume into fixed-size block groups (e.g., 128 MiB each) keeps each group's bitmap, inode table, and data blocks physically close together, reducing disk seek distances. It also allows multi-threaded workloads to allocate blocks in different block groups concurrently without contending on a single global bitmap lock.
- **Go Deeper:** Ext4 tries to place a file's data blocks in the same block group as its inode, and files in the same directory in nearby groups.
- **Likely Follow-Up:** How big is a block group's bitmap if the block size is 4 KiB? (4 KiB $= 32,768$ bits, covering $32,768 \times 4\text{ KiB} = 128\text{ MiB}$.)
- **Common Trap:** Thinking block groups are a RAID feature rather than a file system layout optimization.
</details>

<details>
<summary>5. [Intermediate] How does free-space management interact with SSDs (`TRIM` / `discard`)?</summary>

- **Concise Answer (2–5 sentences):** When a file is deleted, the file system marks its blocks as free in its bitmap or free-extent tree, but the SSD's internal Flash Translation Layer (FTL) does not automatically know those blocks are dead. Sending a `TRIM` (or NVMe `Deallocate`) command informs the SSD which freed blocks can be erased in the background, preventing write amplification and keeping SSD write speeds high.
- **Go Deeper:** Running `TRIM` synchronously on every `unlink()` (`mount -o discard`) can add latency spikes, so many Linux distros run periodic `fstrim` via a weekly systemd timer instead.
- **Likely Follow-Up:** Can you recover a deleted file after `TRIM`? (Typically no, because the SSD controller zeroes or stops mapping trimmed LBAs immediately.)
- **Common Trap:** Thinking the SSD can read the OS's ext4/NTFS bitmap on its own (SSDs only see raw block reads/writes, not file system semantics).
</details>

<details>
<summary>6. [Intermediate] What happens if a system crashes between allocating a block in the bitmap and linking it into an inode?</summary>

- **Concise Answer (2–5 sentences):** Without journaling or copy-on-write, a crash leaves the block marked "used" in the bitmap even though no inode points to it—a **space leak**. Worse, if the inode was written first without updating the bitmap, two files could later be allocated the same block (**cross-linked corruption**).
- **Go Deeper:** File system journaling (`ext4`, `XFS`, `NTFS`) wraps both the bitmap update and the inode update in a single atomic journal transaction to prevent this inconsistency.
- **Likely Follow-Up:** Which consistency bug is worse: a leaked block or a double-allocated block? (Double-allocated, because it corrupts two files' data.)
- **Common Trap:** Assuming bitmap updates are automatically atomic with inode updates.
</details>

<details>
<summary>7. [Advanced] Why do file systems reserve 5% of disk space (like ext4's `root` reserve)?</summary>

- **Concise Answer (2–5 sentences):** Reserving ~5% of blocks (default in ext4) prevents unprivileged processes from filling the disk to 100%, which would break root logging/recovery and cause severe **fragmentation** because the allocator has too few contiguous free runs left to choose from.
- **Go Deeper:** As free space drops below 5–10%, bitmap scans and extent allocators spend dramatically more CPU time searching for contiguous runs, degrading write throughput.
- **Likely Follow-Up:** Should you keep a 5% reserve on a 10 TiB data-only media partition? (No—500 GiB is excessive; admins often tune `-m 1` or `-m 0` on pure data volumes.)
- **Common Trap:** Thinking the 5% reserve is purely a security quota rather than also an anti-fragmentation and system-stability mechanism.
</details>

<details>
<summary>8. [Basic] How does the OS quickly find a free bit inside a 4 KiB bitmap in memory?</summary>

- **Concise Answer (2–5 sentences):** Instead of checking one bit at a time, the kernel reads the bitmap in 64-bit machine words (`uint64_t`), skips any word equal to `0xFFFFFFFFFFFFFFFF` (all allocated), and uses a hardware bit-scan instruction (such as x86 `BSF`/`TZCNT` or `ctz`) to locate the first `0` bit in $O(1)$ cycles.
- **Go Deeper:** Ext4 also builds an in-memory **buddy bitmap** hierarchy on top of the 4 KiB block bitmap so it can test for power-of-2 contiguous free runs in $O(1)$ time.
- **Likely Follow-Up:** What if the bitmap isn't cached in RAM yet? (The kernel reads the bitmap block into the buffer/page cache on demand.)
- **Common Trap:** Assuming bitmaps require a linear bit-by-bit loop in software.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A 64 GiB disk uses 8 KiB blocks. How many bytes are required for its free-space bitmap?
- **Solution:**
  - Total blocks = $\frac{64\text{ GiB}}{8\text{ KiB}} = \frac{2^{36}}{2^{13}} = 2^{23} = 8,388,608$ blocks.
  - Bitmap size = $\frac{2^{23}\text{ bits}}{8} = 2^{20}\text{ B} = 1\text{ MiB}$.

**Problem 2:** A file system uses **grouping** with 4 KiB blocks and 8-byte block addresses. How many free-block addresses can one group block track, and how many disk reads are needed to allocate 1,500 blocks?
- **Solution:**
  - Pointers per block = $\frac{4,096}{8} = 512$.
  - $511$ pointers reference free data blocks, and $1$ pointer links to the next group block.
  - To allocate $1,500$ blocks: $\lceil 1,500 / 511 \rceil = 3$ group blocks must be read ($511 + 511 + 478 = 1,500$).

## 14. Further Reading
- [OSTEP Chapter 40: File System Implementation](https://pages.cs.wisc.edu/~remzi/OSTEP/file-implementation.pdf)
- [Linux Kernel Ext4 Block and Inode Allocation](https://docs.kernel.org/filesystems/ext4/allocators.html)

---
**Navigation:** [Previous: File Allocation Methods](./01-allocation-methods.md) | [Module Index](./README.md) | [Next: Inodes, ext4, FAT, and NTFS](./03-inodes-and-ext4-fat-ntfs.md)
