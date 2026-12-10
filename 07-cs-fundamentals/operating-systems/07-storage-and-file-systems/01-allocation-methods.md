# File Allocation Methods

> **Summary:** File allocation methods determine how a file system maps a file's logical byte offsets to physical disk blocks—trading off sequential throughput, random-access speed, fragmentation, and metadata overhead.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Files and Directories](./00-files-and-directories.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
**File allocation** is the strategy a file system uses to assign physical disk blocks to files and record that mapping so any logical block $i$ can be located. The three classical strategies are **contiguous allocation**, **linked allocation** (including File Allocation Table / FAT), and **indexed allocation** (single-level, multi-level, and extent-based).

## 2. Why It Exists
Files are dynamic: they are created, appended to, truncated, and deleted over time. A file system must:
- Maximize disk space utilization (avoiding both internal and external fragmentation).
- Support fast **sequential access** (streaming a video) and fast **random access** (seeking to byte $10^8$ in a database file).
- Keep block-mapping metadata compact and fast to traverse.

No single scheme optimizes all three simultaneously, leading to distinct allocation designs.

## 3. Intuition & Analogy
Imagine reserving seats in a theater for a growing group of friends:
- **Contiguous:** Insist on $N$ adjacent seats in a single row. Easy to walk down the row, but if a 6th friend arrives and the next seat is taken, the whole group must relocate (**external fragmentation**).
- **Linked:** Sit anywhere; each person holds a note with the seat number of the next friend. Zero wasted seats, but to find the 50th friend, you must walk past friends 1 through 49.
- **Indexed:** Give the group leader a single **seating roster** (index block) listing everyone's seat number. You can jump straight to the 50th friend in one lookup.

## 4. How It Works

```mermaid
flowchart TD
    subgraph Contiguous
        C1["Dir: start=2, len=3"] --> C2["Blocks 2, 3, 4"]
    end
    subgraph Linked
        L1["Dir: start=9, end=4"] --> L2["Blk 9 -> Blk 16 -> Blk 4 -> NIL"]
    end
    subgraph Indexed
        I1["Dir: index=19"] --> I2["Index Blk 19: [9, 16, 4, ...]"]
        I2 --> I3["Direct lookup to Blk 4"]
    end
```

1. **Contiguous Allocation:** Each file occupies a contiguous run of blocks `(start_block, length)`. Logical block $i$ maps directly to `start_block + i`.
2. **Linked Allocation:** Each block contains a pointer to the next block; the directory stores `start` and `end`. **FAT (File Allocation Table)** extracts these next-block pointers into a dedicated table at the start of the volume so they can be cached in RAM.
3. **Indexed Allocation:** Each file has an **index block** (or inode pointer array) storing physical block addresses. For large files, pointers use **multi-level indexing** (direct, single-indirect, double-indirect, triple-indirect) or **extents** `(logical_start, physical_start, length)`.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **External Fragmentation** | Free space is broken into small non-contiguous holes unable to satisfy a large contiguous request. |
| **Internal Fragmentation** | Wasted space *inside* an allocated block when a file's size is not an exact multiple of the block size. |
| **FAT (File Allocation Table)** | An array at the start of a volume with one entry per cluster, forming linked lists of file blocks in memory. |
| **Index Block** | A disk block containing pointers to a file's data blocks (or to further index blocks). |
| **Multi-Level Indexing** | Hierarchical block pointers (direct, single/double/triple indirect) allowing small files to stay fast while supporting huge files. |
| **Extent** | A `(start_block, length)` descriptor representing a contiguous run of blocks, reducing metadata for large files. |

## 6. Worked Example / Numerical
Suppose a file system uses **4 KiB ($4,096$ B) blocks** and **4 B block pointers**. An inode has:
- **12 direct pointers**
- **1 single-indirect pointer**
- **1 double-indirect pointer**
- **1 triple-indirect pointer**

**Calculate the maximum file size:**
1. Pointers per index block = $\frac{4,096\text{ B}}{4\text{ B}} = 1,024 = 2^{10}$.
2. **Direct:** $12 \times 4\text{ KiB} = 48\text{ KiB}$.
3. **Single-Indirect:** $1,024 \times 4\text{ KiB} = 4\text{ MiB}$.
4. **Double-Indirect:** $1,024 \times 1,024 \times 4\text{ KiB} = 2^{20} \times 4\text{ KiB} = 4\text{ GiB}$.
5. **Triple-Indirect:** $1,024^3 \times 4\text{ KiB} = 2^{30} \times 4\text{ KiB} = 4\text{ TiB}$.
6. **Total Maximum File Size:** $48\text{ KiB} + 4\text{ MiB} + 4\text{ GiB} + 4\text{ TiB} \approx 4.004\text{ TiB}$.

**Random Access Cost:** To read logical block `1,040`:
- `0..11` (12 blocks) are direct.
- `12..1035` (1,024 blocks) are in single-indirect.
- `1,040` is in **double-indirect**: requires reading the inode (if not cached), the double-indirect block, the single-indirect block, and finally the data block.

## 7. Advantages, Disadvantages & Trade-Offs
- **Contiguous:** Fastest sequential & random access ($O(1)$ math, minimal seeks), but suffers severe external fragmentation and requires knowing file size up front (or expensive reallocation/copying on growth).
- **Linked:** Zero external fragmentation and effortless file growth, but $O(N)$ random access on disk, pointer overhead inside every data block, and poor reliability if a pointer is corrupted. **FAT** fixes random-access seeks by caching the pointer chain in RAM, at the cost of RAM proportional to total volume blocks.
- **Indexed:** Supports $O(1)$ random access and zero external fragmentation, but wastes an entire index block for tiny 1-block files (solved by storing direct pointers in the inode) and incurs multiple metadata reads for huge files (solved by **extents**).

## 8. Comparison Table
| Metric | Contiguous | Linked (Disk) | FAT | Multi-Level Indexed | Extent-Based (ext4/XFS) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **External Fragmentation** | High | None | None | None | Low (tries contiguous runs) |
| **Random Access** | $O(1)$ | $O(N)$ disk reads | $O(N)$ RAM traversal, 1 disk read | $O(1)$ bounded (1–4 reads) | $O(\log E)$ extent tree |
| **Sequential Access** | Excellent | Poor (scattered) | Moderate (if cached) | Good | Excellent |
| **File Growth** | Hard (needs space ahead) | Trivial | Trivial | Easy | Easy |
| **Metadata Overhead** | Tiny (`start, len`) | Pointer per block | Global FAT table | Index blocks per file | Very small per large file |

## 9. Real-World Usage
- **Contiguous:** Read-only optical media (ISO 9660 / CD-ROM / DVD) where file sizes are fixed at creation.
- **FAT (FAT32 / exFAT):** SD cards, USB flash drives, and EFI System Partitions due to extreme simplicity and universal OS support.
- **Multi-Level Indexed:** Classic Unix FFS and Linux **ext2/ext3**.
- **Extent-Based:** Modern **ext4**, **XFS**, **Btrfs**, and **NTFS** (runs) combine indexed trees (like B+ trees of extents) with contiguous allocation heuristics to get both $O(1)$-like large-file performance and easy growth.

## 10. Common Misconceptions
- **"FAT eliminates linked allocation."** -> False. FAT *is* linked allocation; it simply moves the `next` pointers out of the data blocks into a centralized table so they can be cached in memory.
- **"Indexed allocation has zero fragmentation."** -> It has zero *external* fragmentation, but it still has **internal fragmentation** in the last block of a file and potential **file scattering** (non-contiguous data blocks) that hurts HDD sequential throughput.
- **"Larger block sizes are always better."** -> Larger blocks reduce metadata overhead and improve streaming I/O, but increase **internal fragmentation** when storing many small files.

## 11. Quick Revision
- **Contiguous:** `(start, length)` — $O(1)$ random/sequential, but external fragmentation and hard to grow.
- **Linked:** Next-block pointer in each block — no external fragmentation, but $O(N)$ random access and fragile pointers.
- **FAT:** Centralizes linked pointers in RAM — fast traversal, still no contiguous-run locality for large files unless defragmented.
- **Multi-Level Indexed:** Direct + single/double/triple indirect pointers — fast for small files, supports terabyte files, bounded $O(1)$ lookup.
- **Extents:** `(logical, physical, length)` — dramatically shrinks metadata for large contiguous files (used in ext4, XFS, NTFS).
- **1-Minute Spoken Interview Answer:** "File allocation maps logical file offsets to physical disk blocks. Contiguous allocation stores a start block and length, giving $O(1)$ random access and great sequential speed, but suffers from external fragmentation when files grow. Linked allocation chains blocks together with pointers, eliminating external fragmentation at the cost of $O(N)$ random access—though FAT improves this by caching the pointer table in RAM. Indexed allocation uses an index block or multi-level inode pointers for bounded $O(1)$ random access, and modern file systems like ext4 and XFS upgrade this to extent trees so large contiguous runs need only a single metadata descriptor."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare contiguous, linked, and indexed allocation on random access and external fragmentation.</summary>

- **Concise Answer (2–5 sentences):** Contiguous allocation gives $O(1)$ random access via simple arithmetic (`start + i`), but suffers from external fragmentation. Linked allocation eliminates external fragmentation, yet random access requires $O(N)$ sequential pointer-chasing across disk blocks. Indexed allocation eliminates external fragmentation while providing bounded $O(1)$ random access through an index block or multi-level pointer tree.
- **Go Deeper:** Internal fragmentation (wasted space in the last block of a file) exists in all three because allocation is still done in fixed-size blocks.
- **Likely Follow-Up:** Which allocation method is best for a write-once DVD? (Contiguous, because sizes never change.)
- **Common Trap:** Mixing up internal vs. external fragmentation.
</details>

<details>
<summary>2. [Basic] How does FAT improve upon basic linked allocation, and what is its main limitation?</summary>

- **Concise Answer (2–5 sentences):** Basic linked allocation stores the `next` pointer inside each data block, forcing slow disk reads just to seek to block $k$. FAT moves all `next` pointers into a dedicated File Allocation Table at the start of the disk, which the OS caches in RAM so pointer chasing happens at memory speed. Its main limitation is that the FAT table grows linearly with disk size and single-point corruption of the FAT affects the whole volume.
- **Go Deeper:** Also, FAT32 limits maximum file size to $4\text{ GiB} - 1\text{ B}$ because file size fields in directory entries are 32-bit unsigned integers (which exFAT lifts to 64-bit).
- **Likely Follow-Up:** Why do we still need a disk read if FAT is in RAM? (You traverse the chain in RAM to find the physical cluster number, then do 1 disk read to fetch the actual data.)
- **Common Trap:** Saying FAT gives $O(1)$ random access; traversing the chain in RAM is still $O(N)$ in the number of clusters, though much faster than disk seeks.
</details>

<details>
<summary>3. [Intermediate] Why do Unix inodes use a mix of direct, single-indirect, double-indirect, and triple-indirect pointers?</summary>

- **Concise Answer (2–5 sentences):** Most files in a typical OS are small (a few kilobytes), while a few files (databases, videos) are huge. Direct pointers inside the inode allow small files to be accessed with zero extra metadata reads, while indirect levels scale capacity exponentially to terabytes without bloating the fixed-size inode for small files.
- **Go Deeper:** With 12 direct pointers and 4 KiB blocks, any file up to 48 KiB requires no indirect blocks at all.
- **Likely Follow-Up:** How does an extent-based file system improve on triple-indirect pointers? (One 12-byte extent can describe up to 128 MiB of contiguous blocks in ext4, avoiding thousands of individual 4 B block pointers.)
- **Common Trap:** Thinking all files allocate triple-indirect blocks up front.
</details>

<details>
<summary>4. [Intermediate] What is an extent, and why did ext4 replace ext3's indirect block map with extent trees?</summary>

- **Concise Answer (2–5 sentences):** An extent is a compact descriptor representing a contiguous range of physical blocks (`logical_block, length, physical_start`). In ext3, a 1 GiB file with 4 KiB blocks required over 262,000 individual 4 B block pointers across many indirect blocks. In ext4, if that 1 GiB file is stored in a few contiguous runs, it needs only a handful of extents, slashing metadata size and speeding up `fsck`, deletion, and sequential reads.
- **Go Deeper:** When a file is heavily fragmented, ext4's extent tree (a shallow B+ tree rooted in the inode) gracefully falls back to smaller extents without losing $O(\log E)$ lookup.
- **Likely Follow-Up:** Where is the root of the extent tree stored? (Inside the inode's 60-byte block-pointer area.)
- **Common Trap:** Claiming extents completely eliminate fragmentation; they *reduce* metadata overhead and encourage contiguous allocation, though heavy random writes can still fragment a file into many 1-block extents.
</details>

<details>
<summary>5. [Intermediate] How does block size affect internal fragmentation and throughput?</summary>

- **Concise Answer (2–5 sentences):** Larger block sizes (e.g., 64 KiB vs. 4 KiB) increase sequential throughput and reduce metadata pointer overhead because fewer blocks represent a file. However, they worsen **internal fragmentation**—a 100-byte file wastes nearly 64 KiB in a 64 KiB block, whereas it wastes under 4 KiB in a 4 KiB block.
- **Go Deeper:** On average, each file wastes half a block ($\frac{B}{2}$) due to internal fragmentation. Some file systems (like Btrfs/ReiserFS) use tail-packing to share the last partial block among small files.
- **Likely Follow-Up:** What is the standard default block size on Linux ext4? (4 KiB, matching the x86/ARM 4 KiB virtual memory page size for seamless page-cache integration.)
- **Common Trap:** Saying larger blocks cause external fragmentation.
</details>

<details>
<summary>6. [Intermediate] What is a "sparse file," and how do indexed/extent allocation schemes support it?</summary>

- **Concise Answer (2–5 sentences):** A sparse file has large regions of logical zeros (e.g., seeking past EOF and writing 1 byte at offset 10 GiB) without allocating physical disk blocks for the unwritten holes. In indexed or extent-based allocation, unallocated ranges simply have null pointers (or absent extents); reading them returns zero bytes from the kernel without touching disk.
- **Go Deeper:** Contiguous and linked allocation cannot easily represent sparse holes without allocating physical blocks full of zeros.
- **Likely Follow-Up:** Why do VM disk images (`qcow2`, raw sparse images) use sparse files? (To thin-provision a 100 GiB virtual disk while consuming only the actually written gigabytes on the host.)
- **Common Trap:** Confusing `du` (actual allocated disk blocks) with `ls -l` (apparent logical file size) on sparse files.
</details>

<details>
<summary>7. [Advanced] Why does contiguous allocation still appear inside modern extent-based file systems via "delayed allocation" (delalloc)?</summary>

- **Concise Answer (2–5 sentences):** Delayed allocation postpones choosing physical disk blocks when a process writes to the page cache, waiting until dirty pages are flushed to disk. By accumulating multiple writes in memory first, the allocator sees the total write size and can assign one large contiguous extent instead of many scattered blocks—getting contiguous-allocation locality without pre-declaring file size.
- **Go Deeper:** Delayed allocation also avoids allocating blocks for short-lived temporary files that are deleted before flush. However, if an application doesn't call `fsync()` before a crash, delayed writes in RAM can be lost.
- **Likely Follow-Up:** Which Linux file systems use delayed allocation? (ext4, XFS, and Btrfs.)
- **Common Trap:** Thinking delayed allocation means data is never written unless `fsync` is called (the kernel flushes dirty pages periodically, e.g., every ~30 seconds).
</details>

<details>
<summary>8. [Basic] How does linked allocation handle file deletion, and why is pointer corruption dangerous?</summary>

- **Concise Answer (2–5 sentences):** To delete a linked file, the OS walks the chain from the start block and returns each block to the free list. If a single `next` pointer on disk is corrupted (e.g., points to a wrong block or zero), the rest of the file is lost—or worse, the chain could merge into another file's blocks, causing cross-linked corruption.
- **Go Deeper:** Adding a backward pointer (doubly-linked) or storing file ID + offset in each block header improves robustness at the cost of extra metadata per block.
- **Likely Follow-Up:** What tool repairs cross-linked clusters in FAT? (`chkdsk` / `fsck.vfat`.)
- **Common Trap:** Thinking linked allocation has no metadata overhead.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A file system has **2 KiB ($2,048$ B) blocks** and **4 B block addresses**. Each inode has **10 direct pointers**, **1 single-indirect**, and **1 double-indirect** pointer. What is the maximum file size?
- **Solution:**
  - Pointers per index block = $\frac{2,048}{4} = 512 = 2^9$.
  - Direct = $10 \times 2\text{ KiB} = 20\text{ KiB}$.
  - Single-Indirect = $512 \times 2\text{ KiB} = 1,024\text{ KiB} = 1\text{ MiB}$.
  - Double-Indirect = $512 \times 512 \times 2\text{ KiB} = 2^{18} \times 2^{11}\text{ B} = 2^{29}\text{ B} = 512\text{ MiB}$.
  - Total = $512\text{ MiB} + 1\text{ MiB} + 20\text{ KiB} = 513\text{ MiB} + 20\text{ KiB}$.

**Problem 2:** In a FAT32-like system with **4 KiB clusters** and **4 B FAT entries**, how much RAM is needed to hold the entire FAT for a **128 GiB** partition?
- **Solution:**
  - Number of clusters = $\frac{128\text{ GiB}}{4\text{ KiB}} = \frac{2^{37}}{2^{12}} = 2^{25} \approx 33.55\text{ million clusters}$.
  - FAT size = $2^{25} \times 4\text{ B} = 2^{27}\text{ B} = 128\text{ MiB}$.

## 14. Further Reading
- [OSTEP Chapter 40: File System Implementation](https://pages.cs.wisc.edu/~remzi/OSTEP/file-implementation.pdf)
- [Linux Kernel Ext4 Extent Documentation](https://docs.kernel.org/filesystems/ext4/dynamic.html)

---
**Navigation:** [Previous: Files and Directories](./00-files-and-directories.md) | [Module Index](./README.md) | [Next: Free Space Management](./02-free-space-management.md)
