# Contiguous Allocation & Fragmentation

> **Summary:** Contiguous memory allocation assigns each process a single uninterrupted block of physical RAM, leading to external fragmentation in variable-sized partitions and internal fragmentation in fixed-sized partitions.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Address Binding & MMU](./00-address-binding-and-mmu.md) |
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
**Contiguous memory allocation** places each process into a **single contiguous region** of physical RAM. There are two main variants:
- **Fixed Partitioning (MFT):** RAM is divided into fixed-size partitions; each partition holds at most one process.
- **Variable/Dynamic Partitioning (MVT):** Partitions are created dynamically to match the exact size of each arriving process, leaving free "holes" as processes terminate.

This gives rise to two types of wasted memory (**fragmentation**):
- **Internal Fragmentation:** Unused memory *inside* an allocated partition/block that is larger than the process needs (cannot be given to anyone else).
- **External Fragmentation:** Total free RAM across scattered *holes* is enough to satisfy a request, but no single contiguous hole is large enough.

## 2. Why It Exists
Contiguous allocation was the earliest multiprogramming memory model (requiring only simple `Base + Limit` MMU registers). Studying its fragmentation problems directly explains *why* modern OSes invented **paging** (non-contiguous allocation) and **compaction**.

## 3. Intuition & Analogy
Imagine parking cars along an unmarked street curb:
- **Fixed Partitioning (painted spaces of 6m each):** A tiny 3m Smart car parks in a 6m painted bay—3m inside the bay goes to waste (**internal fragmentation**).
- **Variable Partitioning (no painted lines):** Cars park tightly bumper-to-bumper. Later, two small cars leave, leaving a 2.5m gap at the front and a 2.5m gap at the back. A 4m sedan arrives: there is 5m of total free curb space, yet the sedan cannot park because the space isn't contiguous (**external fragmentation**).

## 4. How It Works

```mermaid
flowchart LR
    H["Free Holes List"] --> FF["First Fit:<br/>First hole >= size"]
    H --> BF["Best Fit:<br/>Smallest hole >= size"]
    H --> WF["Worst Fit:<br/>Largest hole >= size"]
```

When a process of size $S$ arrives in variable partitioning, the allocator searches the free-hole list using one of three classic strategies:
1. **First Fit:** Allocate the **first** hole that is large enough (scan from start, or from last-allocated position for *Next Fit*). Fast.
2. **Best Fit:** Allocate the **smallest** hole that is large enough. Minimizes immediate leftover waste, but tends to create lots of tiny unusable slivers.
3. **Worst Fit:** Allocate the **largest** hole available. Leaves a large remaining hole that might still be usable, but breaks up big holes needed by large processes.

**Compaction** resolves external fragmentation by sliding all active processes to one end of RAM to merge free holes into one large contiguous block (requires execution-time binding and is very expensive in memory bandwidth).

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Internal Fragmentation** | Wasted space *inside* an allocated block (e.g., 18 KB process in a 24 KB fixed partition wastes 6 KB). |
| **External Fragmentation** | Wasted space *between* allocated blocks; enough total free RAM exists, just not contiguously. |
| **First Fit** | Allocates the first free hole $\ge$ requested size. |
| **Best Fit** | Allocates the smallest free hole $\ge$ requested size. |
| **Worst Fit** | Allocates the largest free hole $\ge$ requested size. |
| **50-Percent Rule** | Statistical observation for First Fit: given $N$ allocated blocks, roughly $0.5N$ blocks are lost to unusable external fragmentation (about 1/3 of memory is unusable). |
| **Compaction** | Copying active processes in RAM to coalesce scattered free holes into one contiguous block. |

## 6. Worked Example / Numerical
Given memory holes (in order): **`[100 KB, 500 KB, 200 KB, 300 KB, 600 KB]`**.
Processes arrive in order: **`P1 = 212 KB`, `P2 = 417 KB`, `P3 = 112 KB`, `P4 = 426 KB`**.

**1. First Fit:**
- `P1 (212)` $\to$ `500 KB` hole (leaves `288 KB`). Holes: `[100, 288, 200, 300, 600]`.
- `P2 (417)` $\to$ `600 KB` hole (leaves `183 KB`). Holes: `[100, 288, 200, 300, 183]`.
- `P3 (112)` $\to$ `288 KB` hole (leaves `176 KB`). Holes: `[100, 176, 200, 300, 183]`.
- `P4 (426)` $\to$ **Must Wait** (largest remaining hole is `300 KB`, even though total free RAM is $100+176+200+300+183 = 959\text{ KB}$!).

**2. Best Fit:**
- `P1 (212)` $\to$ `300 KB` hole (leaves `88 KB`). Holes: `[100, 500, 200, 88, 600]`.
- `P2 (417)` $\to$ `500 KB` hole (leaves `83 KB`). Holes: `[100, 83, 200, 88, 600]`.
- `P3 (112)` $\to$ `200 KB` hole (leaves `88 KB`). Holes: `[100, 83, 88, 88, 600]`.
- `P4 (426)` $\to$ `600 KB` hole (leaves `174 KB`). **All 4 processes allocated!**

**3. Worst Fit:**
- `P1 (212)` $\to$ `600 KB` hole (leaves `388 KB`). Holes: `[100, 500, 200, 300, 388]`.
- `P2 (417)` $\to$ `500 KB` hole (leaves `83 KB`). Holes: `[100, 83, 200, 300, 388]`.
- `P3 (112)` $\to$ `388 KB` hole (leaves `276 KB`). Holes: `[100, 83, 200, 300, 276]`.
- `P4 (426)` $\to$ **Must Wait** (largest remaining hole is `300 KB`).

*(In this specific sequence, Best Fit succeeded where First Fit and Worst Fit failed—though in general benchmarks, First Fit is faster and often performs comparably or better than Best Fit.)*

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Simple hardware (`Base + Limit`), fast address translation (one addition, zero page-table walks).
  - Sequential physical access is cache- and DMA-friendly.
- **Disadvantages / Trade-Offs:**
  - Suffers from severe **external fragmentation** (variable partitions) or **internal fragmentation** (fixed partitions).
  - Hard for processes to grow dynamically (heap/stack) without copying the entire process.
  - Compaction is slow ($O(\text{RAM size})$ memory copies) and freezes processes during relocation.

## 8. Comparison Table

| Strategy | Search Cost | Leftover Hole Size | Fragmentation Tendency |
| :--- | :--- | :--- | :--- |
| **First Fit** | Fast (stops at first match) | Medium | Good overall balance; clusters small holes near start |
| **Best Fit** | Slow (scans all holes unless size-indexed) | Tiny | Creates many tiny unusable slivers |
| **Worst Fit** | Slow (scans all holes unless max-heap) | Large | Quickly destroys large contiguous blocks |

## 9. Real-World Usage
- **Contiguous Physical Allocation in DMA / Kernel Buffers:** While user-space virtual memory uses **paging** (non-contiguous), OS kernels still need contiguous physical memory for hardware DMA buffers, huge pages (`2 MB` / `1 GB`), and the Linux **Buddy Allocator** (which allocates power-of-2 contiguous page blocks and coalesces adjacent free buddies).
- **User-Space Heap Allocators (`malloc`):** Manage a contiguous virtual heap region using variants of First Fit / Best Fit / segregated free lists (where external fragmentation still matters!).

## 10. Common Misconceptions
- **Misconception:** *"Best Fit is always the best allocation algorithm."*
  - **Correction:** Best Fit is slower (must inspect all holes unless indexed) and often produces the worst external fragmentation over time by leaving behind tiny, unusable slivers. First Fit is generally faster and performs as well or better in practice.
- **Misconception:** *"Paging eliminates all fragmentation."*
  - **Correction:** Paging eliminates **external fragmentation** of physical frames, but still has **internal fragmentation** in the last page of each process/segment (on average $\frac{1}{2}$ page per region).

## 11. Quick Revision
- **Internal fragmentation:** wasted space *inside* an allocated unit (fixed partitions, paging).
- **External fragmentation:** wasted space *between* allocated units (variable partitions, segmentation, heap allocators).
- **First Fit** = first hole $\ge S$; **Best Fit** = smallest hole $\ge S$; **Worst Fit** = largest hole $\ge S$.
- **Compaction** fixes external fragmentation by moving processes, requiring execution-time binding.
- **Paging** solves external fragmentation by allowing non-contiguous physical frames.
- **1-Minute Spoken Interview Answer:** *"Contiguous allocation assigns each process one uninterrupted block of physical RAM. Fixed-size partitions cause internal fragmentation—wasted space inside an oversized block—while variable-size partitions cause external fragmentation, where total free RAM is enough for a request but split into scattered non-contiguous holes. Allocators use First Fit, Best Fit, or Worst Fit to pick holes; First Fit is fast and balanced, whereas Best Fit often leaves tiny unusable slivers. We can fix external fragmentation with expensive memory compaction, or eliminate it entirely using non-contiguous paging."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Distinguish between internal and external fragmentation with examples.</summary>

- **Concise Answer (2–5 sentences):** Internal fragmentation is unused memory *inside* an allocated block that cannot be given to another process—for example, placing a 17 KB process into a 20 KB fixed partition wastes 3 KB internally. External fragmentation is unused memory *between* allocated blocks—for example, having two separate 10 MB free holes when a 15 MB process arrives (20 MB total free, but non-contiguous).
- **Go Deeper:** Paging eliminates external fragmentation (any free frame works) but retains internal fragmentation (averaging half a page per allocated region).
- **Likely Follow-Up:** *Which type of fragmentation does `malloc` suffer from?* Both: external fragmentation between freed chunks, and internal fragmentation from alignment/size-class rounding.
- **Common Trap:** Mixing up "internal" and "external."
</details>

<details>
<summary>2. [Basic] Why does Best Fit often perform worse than First Fit in long-running systems?</summary>

- **Concise Answer (2–5 sentences):** Because Best Fit picks the tightest-fitting hole, the leftover sliver is usually tiny—too small for almost any future request. Over time, RAM fills with tiny, unusable holes, increasing external fragmentation and forcing more frequent compaction or allocation failures, while also requiring a full list scan unless holes are size-indexed.
- **Go Deeper:** Worst Fit attempts to leave large usable leftovers, but in doing so it prematurely breaks up the largest holes needed by big allocations.
- **Likely Follow-Up:** *How does Next Fit improve on First Fit?* Next Fit resumes searching from where the previous allocation ended, spreading holes evenly instead of clustering tiny fragments at the front of the list.
- **Common Trap:** Assuming "Best Fit" is literally the best in practice.
</details>

<details>
<summary>3. [Intermediate] What is compaction, and what hardware/OS requirement does it have?</summary>

- **Concise Answer (2–5 sentences):** Compaction slides all allocated processes to one end of RAM so all scattered free holes merge into a single large contiguous block, eliminating external fragmentation. It requires **execution-time address binding** (a relocation register or MMU), because processes must continue running correctly after their physical addresses change.
- **Go Deeper:** Compaction is too expensive to run frequently in an OS because copying gigabytes of RAM stalls the system; it is much more common in managed-language garbage collectors (like JVM/Go/CLR compacting GC) on smaller heaps.
- **Likely Follow-Up:** *If an OS uses compile-time or load-time binding, can it perform compaction?* No, because physical addresses are baked into the running code/pointers.
- **Common Trap:** Saying compaction fixes *internal* fragmentation (it only fixes *external* fragmentation).
</details>

<details>
<summary>4. [Intermediate] What is the 50-Percent Rule in contiguous allocation?</summary>

- **Concise Answer (2–5 sentences):** The 50-Percent Rule states that in a system using First Fit under steady-state allocation and deallocation, if there are $N$ allocated blocks, there will be roughly $0.5N$ unusable free holes lost to external fragmentation—meaning roughly one-third of total memory is unusable.
- **Go Deeper:** This rule (analyzed by Knuth) holds when coalescing adjacent free holes is enabled; without coalescing, fragmentation is even worse.
- **Likely Follow-Up:** *How do allocators coalesce adjacent free blocks?* Using boundary tags (header + footer size/free bits) so freeing a block checks its immediate left and right neighbors in $O(1)$ time.
- **Common Trap:** Thinking the 50-Percent Rule means 50% of memory is wasted (it's $0.5N$ holes per $N$ allocated blocks $\approx 1/3$ of blocks if average hole size equals average block size).
</details>

<details>
<summary>5. [Basic] How does paging eliminate external fragmentation?</summary>

- **Concise Answer (2–5 sentences):** Paging divides physical RAM into fixed-size frames and a process's virtual address space into equal-size pages. Because any virtual page can map to *any* free physical frame via the page table, a process does not need contiguous physical memory—so scattered free frames can always be used.
- **Go Deeper:** Even if a 1 MB process needs 256 frames and those 256 free frames are scattered randomly across 64 GB of RAM, paging allocates them effortlessly.
- **Likely Follow-Up:** *Does paging still have internal fragmentation?* Yes, in the last page of each segment/allocation.
- **Common Trap:** Claiming paging eliminates *all* fragmentation.
</details>

<details>
<summary>6. [Intermediate] Explain how the Linux Buddy Allocator reduces external fragmentation for contiguous physical pages.</summary>

- **Concise Answer (2–5 sentences):** The Buddy Allocator manages physical RAM in power-of-2 block sizes ($2^0, 2^1, \dots, 2^{10}$ pages). When a smaller block is needed, a larger block splits into two equal "buddies"; when both buddies are freed, they immediately coalesce back into the larger block in $O(1)$ using XOR on their addresses, preventing long-term external fragmentation while trading off some internal fragmentation.
- **Go Deeper:** Because buddy addresses differ by exactly one bit (`addr ^ size`), finding a block's buddy is a single bitwise XOR operation.
- **Likely Follow-Up:** *Why does Linux need a Buddy Allocator if it uses paging?* For kernel allocations that *must* be physically contiguous, such as DMA buffers and 2 MB huge pages.
- **Common Trap:** Thinking the Buddy Allocator has zero internal fragmentation (rounding 5 pages up to 8 pages wastes 3 pages internally).
</details>

<details>
<summary>7. [Basic] If a process grows its stack or heap dynamically, why is contiguous allocation awkward?</summary>

- **Concise Answer (2–5 sentences):** In contiguous allocation, a process is boxed in by adjacent processes in physical RAM. If its heap or stack grows past its `Limit` register and the immediately adjacent physical memory is occupied, the OS must relocate (copy) the entire process into a larger hole elsewhere in RAM.
- **Go Deeper:** Virtual memory with paging solves this trivially: the stack and heap sit at opposite ends of a huge sparse virtual address space, and physical frames are only allocated as pages are touched.
- **Likely Follow-Up:** *How did early contiguous systems mitigate stack/heap growth?* By placing the heap growing upward and stack growing downward inside a single large pre-allocated partition.
- **Common Trap:** Forgetting that dynamic growth in contiguous RAM requires copying the whole process.
</details>

<details>
<summary>8. [Intermediate] What is the difference between external fragmentation in physical RAM vs. external fragmentation in a user-space heap?</summary>

- **Concise Answer (2–5 sentences):** In physical RAM, paging eliminates external fragmentation for virtual processes because frames don't need to be contiguous. Inside a single process's user-space heap (`malloc`), however, `malloc(1024)` *must* return a contiguous 1,024-byte virtual range—so freeing scattered small objects still causes virtual external fragmentation inside the heap.
- **Go Deeper:** Modern allocators (`jemalloc`, `ptmalloc`) reduce heap external fragmentation using size-class slabs/bins so small objects don't fragment large free regions.
- **Likely Follow-Up:** *Can `malloc` return freed heap pages back to the OS?* Only if an entire page (or `mmap` chunk) becomes free, via `munmap` or `madvise(MADV_DONTNEED)`.
- **Common Trap:** Assuming paging eliminates external fragmentation inside `malloc`.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Memory holes are `[200 KB, 400 KB, 600 KB, 500 KB, 300 KB, 250 KB]`. Processes arrive in order: `357 KB, 210 KB, 468 KB, 491 KB`. Trace **First Fit**, **Best Fit**, and **Worst Fit**.

<details>
<summary>Solution</summary>

- **First Fit:**
  - `357` $\to$ `400` (leaves `43`)
  - `210` $\to$ `600` (leaves `390`)
  - `468` $\to$ `500` (leaves `32`)
  - `491` $\to$ **Fails / Waits** (remaining holes: `200, 43, 390, 32, 300, 250`)
- **Best Fit:**
  - `357` $\to$ `400` (leaves `43`)
  - `210` $\to$ `250` (leaves `40`)
  - `468` $\to$ `500` (leaves `32`)
  - `491` $\to$ `600` (leaves `109`) — **All 4 fit!**
- **Worst Fit:**
  - `357` $\to$ `600` (leaves `243`)
  - `210` $\to$ `500` (leaves `290`)
  - `468` $\to$ **Fails / Waits** (largest remaining hole is `400`, which is `< 468`)!

</details>

**Problem 2:** A fixed-partition system has 4 partitions of `100 KB, 250 KB, 400 KB, 600 KB`. Processes of sizes `80 KB, 200 KB, 350 KB, 500 KB` are loaded into them respectively. What is the total **internal fragmentation**?

<details>
<summary>Solution</summary>

- Internal fragmentation = $(100 - 80) + (250 - 200) + (400 - 350) + (600 - 500) = 20 + 50 + 50 + 100 = \mathbf{220\text{ KB}}$.

</details>

## 14. Further Reading
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Section: Contiguous Memory Allocation)
- Arpaci-Dusseau — *OSTEP*, Free-Space Management: https://pages.cs.wisc.edu/~remzi/OSTEP/vm-freespace.pdf

---
**Navigation:** [Previous: Address Binding & MMU](./00-address-binding-and-mmu.md) | [Module Index](./README.md) | [Next: Paging & Page Tables](./02-paging-and-page-tables.md)
