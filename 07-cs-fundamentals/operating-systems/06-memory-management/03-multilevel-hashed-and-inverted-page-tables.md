# Multilevel, Hashed & Inverted Page Tables

> **Summary:** Multilevel, hashed, and inverted page tables solve the massive memory overhead of flat page tables by either paging the page table as a sparse tree or indexing by physical frame rather than virtual page.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Paging & Page Tables](./02-paging-and-page-tables.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 25–30 min |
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
A flat single-level page table allocates a contiguous array for *every* possible virtual page in an address space—even unused ones. Three structures solve this:
1. **Multilevel (Hierarchical) Page Table:** Splits the `VPN` into $k$ sub-indices forming a **sparse tree** (e.g., 2-level on 32-bit x86, 4-level/5-level on 64-bit x86-64). Sub-tables are allocated only for virtual regions actually in use.
2. **Hashed Page Table:** Maps `VPN` using a hash function into a hash table with chaining (used in some 64-bit architectures like PowerPC/IA-64).
3. **Inverted Page Table (IPT):** Maintains **one global table** for the entire system with **one entry per physical RAM frame** (`[PID, VPN]`), sizing the table by physical RAM instead of virtual address space.

## 2. Why It Exists
A flat page table for a 32-bit process takes 4 MB *per process* (400 MB for 100 processes, mostly empty!). For a 64-bit address space (even 48-bit = 256 TB), a flat page table would need $2^{36} \times 8\text{ B} = \mathbf{512\text{ GB}}$ *per process*—completely impossible. Hierarchical and inverted tables shrink this to kilobytes for small processes.

## 3. Intuition & Analogy
Imagine a 1,000,000-chapter encyclopedia where a single author only wrote Chapters 1 and 999,999:
- **Flat Page Table:** Printing a 1,000,000-line Table of Contents where 999,998 lines say *"Blank"*.
- **Multilevel Page Table:** A **2-level index**: a 1,000-line Master Index pointing to 1,000-line Section Indexes. Only 2 Section Indexes are ever printed; the other 998 are marked *"Empty"* in the Master Index.
- **Inverted Page Table:** Instead of indexing by chapter number, keep a **100-line sticky-note list on the 100 physical bookshelves** saying *"Shelf 1 holds Author A's Chapter 1"*.

## 4. How It Works

```mermaid
flowchart LR
    VA["48-bit Virtual Address (x86-64 4-level)<br/>[ PML4 (9b) | PDPT (9b) | PD (9b) | PT (9b) | Offset (12b) ]"] --> L1["CR3 -> PML4<br/>(512 entries)"]
    L1 --> L2["PDPT<br/>(512 entries)"]
    L2 --> L3["Page Directory (PD)<br/>(512 entries)"]
    L3 --> L4["Page Table (PT)<br/>(512 entries)"]
    L4 --> PA["Physical Address:<br/>[ PFN | Offset (12b) ]"]
```

1. **Multilevel Page Table:**
   - Each table level fits cleanly inside **one 4 KB page** (e.g., $4096 / 8 = 512 = 2^9$ entries on 64-bit $\implies 9$ bits per level; or $4096 / 4 = 1024 = 2^{10}$ entries on 32-bit $\implies 10$ bits per level).
   - If an upper-level entry is `Present = 0`, the entire subtree beneath it does not exist in RAM.
   - *Cost:* A TLB miss requires $k$ sequential RAM reads (page-table walk) instead of 1.
2. **Hashed Page Table:**
   - Computes `h(VPN)` to index a bucket; walks a linked list comparing `(VPN, PFN)` pairs.
   - *Clustered Page Table* variant stores e.g. 16 consecutive `PFN`s per node to cut pointer overhead.
3. **Inverted Page Table (IPT):**
   - One global table of size = `Number of Physical Frames`. Entry `i` stores `(PID, VPN)` currently occupying frame `i`.
   - Lookup requires searching by `(PID, VPN)` (usually accelerated with a **hash anchor table** so lookup is $O(1)$ average instead of $O(\text{RAM frames})$).
   - *Drawback:* Hard to share memory across processes because each physical frame has only one `(PID, VPN)` slot in the IPT!

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Multilevel Page Table** | Tree of page tables where each level's table fits in one page, skipping unmapped virtual subtrees. |
| **Page-Table Walk** | Hardware (or software) traversal of all $k$ levels of a multilevel page table on a TLB miss. |
| **PML4 / PDPT / PD / PT** | The 4 levels of x86-64 paging (9 + 9 + 9 + 9 + 12 = 48 bits). |
| **Inverted Page Table (IPT)** | Single system-wide table indexed by PFN, storing `(PID, VPN)` per physical frame. |
| **Hashed Page Table** | Hash table keyed on `VPN` with chained buckets holding `(VPN, PFN)` pairs. |

## 6. Worked Example / Numerical
**Example 1: 32-bit 2-Level Paging (`10-10-12` split)**
- Virtual address: 32 bits, Page size: 4 KB ($2^{12}$), PTE size: 4 B.
- Each page table page holds $4096 / 4 = 1,024 = 2^{10}$ entries $\implies 10$ bits per level.
- Split: `[Outer PDE (10 bits) | Inner PTE (10 bits) | Offset (12 bits)]`.
- Suppose a small process only uses **1 code page** (at `0x00000000`) and **1 stack page** (at `0xBFFFF000`):
  - Flat page table: **4,096 KB (4 MB)**.
  - 2-level page table: 1 Outer Page Directory (`4 KB`) + 2 Inner Page Tables (`2 × 4 KB = 8 KB`) = **12 KB total** (a **99.7% reduction**!).

**Example 2: 64-bit x86-64 4-Level Paging (`9-9-9-9-12` split)**
- 48-bit canonical virtual address, 4 KB ($2^{12}$) pages, 8-byte PTEs.
- Entries per table = $4096 / 8 = 512 = 2^9 \implies 9$ bits per level.
- Split: `9 (PML4) + 9 (PDPT) + 9 (PD) + 9 (PT) + 12 (Offset) = 48 bits`.

**Example 3: Inverted Page Table Size**
- System has **16 GB** of physical RAM, **4 KB** pages, and **8-byte** IPT entries (storing PID + VPN + flags).
- Number of physical frames = $16\text{ GB} / 4\text{ KB} = 2^{34} / 2^{12} = 2^{22} = 4,194,304$ frames.
- Total global IPT size (for **all** processes combined) = $2^{22} \times 8\text{ B} = 2^{25}\text{ B} = \mathbf{32\text{ MB}}$.

## 7. Advantages, Disadvantages & Trade-Offs
- **Multilevel:**
  - *Pros:* Huge memory savings for sparse address spaces; native hardware page-table walker; easy memory sharing.
  - *Cons:* $k$ memory accesses on a TLB miss (can be 4–5× slower without TLB; even worse inside VMs with 2D nested paging: $4 \times 4 + 4 + 4 = 24$ accesses!).
- **Inverted:**
  - *Pros:* Memory overhead is $O(\text{RAM})$ independent of virtual address size or number of processes.
  - *Cons:* Slow lookup without a hash table; **shared memory is difficult** because one frame only maps to one `(PID, VPN)` entry.

## 8. Comparison Table

| Property | Flat Page Table | Multilevel Page Table | Hashed Page Table | Inverted Page Table |
| :--- | :--- | :--- | :--- | :--- |
| **Table Size Scales With** | Virtual space × Processes | **Used virtual memory** × Processes | Used virtual memory | **Physical RAM** (global) |
| **Memory Accesses per TLB Miss** | 1 | $k$ (e.g., 2, 4, or 5) | 1 + chain length | 1 + hash chain |
| **Shared Memory Support** | Easy | Easy | Easy | **Hard** (1 entry per frame) |
| **Real-World Adoption** | Rarely (tiny spaces) | **x86, x86-64, ARM, RISC-V** | PowerPC (historically), IA-64 | PowerPC, UltraSPARC (historically) |

## 9. Real-World Usage
- **x86-64 (Linux/Windows):** Uses **4-level** paging (48-bit VA, 256 TB) by default, and **5-level** paging (`LA57`, 57-bit VA, 128 PB) on modern Xeon/EPYC servers.
- **ARM64 (AArch64):** Uses 4-level paging (`9-9-9-9-12` for 4 KB pages).
- **Virtualization (Intel EPT / AMD RVI):** Nested 4-level guest paging inside 4-level host paging can require up to **24 memory accesses** on a worst-case TLB miss—making TLB hits and huge pages critical in cloud VMs.

## 10. Common Misconceptions
- **Misconception:** *"Multilevel paging makes memory access faster."*
  - **Correction:** Multilevel paging actually makes a TLB miss **slower** (2 to 5 RAM reads instead of 1). Its purpose is **saving RAM** by not allocating page tables for unused virtual memory.
- **Misconception:** *"An inverted page table has one table per process."*
  - **Correction:** There is **one global** inverted page table shared by the entire OS, with one entry per physical frame.

## 11. Quick Revision
- **Multilevel paging** saves RAM for sparse virtual spaces by organizing the page table as a tree; each node fits in 1 page (`4 KB`).
- **x86-64 4-level:** `9 + 9 + 9 + 9 + 12 = 48 bits` (512 entries of 8 B per level).
- **Inverted page table:** 1 global table indexed by PFN, size = $\text{Frames} \times \text{Entry Size}$, uses a hash table to avoid linear scan, struggles with shared memory.
- **Trade-off:** Multilevel trades **time** (extra RAM reads on TLB miss) for **space** (compact sparse tables).
- **1-Minute Spoken Interview Answer:** *"Flat page tables don't scale to 64-bit address spaces because they allocate entries for unused virtual addresses. Multilevel page tables solve this by splitting the VPN into a tree—for example, x86-64 uses four 9-bit levels plus a 12-bit offset—so unmapped virtual regions don't allocate child tables, at the cost of extra memory reads on a TLB miss. Inverted page tables take the opposite approach: one global table with one entry per physical frame storing (PID, VPN), which bounds memory overhead to physical RAM size regardless of process count, though it requires hashing for fast lookup and makes shared memory harder."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why do 64-bit operating systems use multilevel page tables instead of a single flat page table?</summary>

- **Concise Answer (2–5 sentences):** A flat page table for a 48-bit virtual address space with 4 KB pages and 8-byte PTEs would require $2^{36} \times 8\text{ B} = 512\text{ GB}$ of contiguous RAM *for every single process*, even a tiny "Hello World" program. A multilevel page table turns this into a sparse tree where sub-tables are only allocated for virtual regions actually in use, reducing a small process's page tables to a few kilobytes.
- **Go Deeper:** In addition, each individual page-table node is exactly 4 KB (one physical frame), eliminating the need to find contiguous multi-megabyte RAM blocks for the page table itself.
- **Likely Follow-Up:** *What is the downside of multilevel paging?* On a TLB miss, the MMU must perform $k$ sequential RAM lookups (e.g., 4 on x86-64) instead of 1.
- **Common Trap:** Saying multilevel paging speeds up translation (it saves *space*, not *time*).
</details>

<details>
<summary>2. [Intermediate] Explain the `9-9-9-9-12` bit split in x86-64 4-level paging.</summary>

- **Concise Answer (2–5 sentences):** With 4 KB ($2^{12}$) pages, the low 12 bits are the page offset. Since each PTE is 8 bytes, one 4 KB page holds $4096 / 8 = 512 = 2^9$ entries, so each page-table level is indexed by 9 bits. Four levels (PML4, PDPT, PD, PT) cover $4 \times 9 = 36$ VPN bits, giving $36 + 12 = 48$ virtual address bits.
- **Go Deeper:** Intel/AMD's 5-level paging (`LA57`) simply adds one more 9-bit level (PML5), extending virtual addresses to $48 + 9 = 57$ bits (128 PB).
- **Likely Follow-Up:** *How does a 2 MB huge page work in this hierarchy?* The Page Directory (PD, level 3) entry sets the `PS` (Page Size) bit, pointing directly to a 2 MB frame and skipping the final PT level ($9 + 12 = 21$ offset bits)!
- **Common Trap:** Forgetting that 8-byte PTEs hold 512 entries per 4 KB page ($9$ bits), whereas 4-byte PTEs (32-bit) hold 1,024 entries ($10$ bits).
</details>

<details>
<summary>3. [Basic] What is an Inverted Page Table, and how does its size scale?</summary>

- **Concise Answer (2–5 sentences):** An Inverted Page Table (IPT) is a single global table with one entry per **physical RAM frame** rather than per virtual page, storing the `(PID, VPN)` currently occupying that frame. Its size scales strictly with **physical RAM size** and is completely independent of virtual address space width or the number of running processes.
- **Go Deeper:** Because searching the table linearly by `(PID, VPN)` would be $O(\text{RAM frames})$, real IPTs pair the table with a hash anchor table for $O(1)$ average lookup.
- **Likely Follow-Up:** *Why is shared memory difficult with an IPT?* Because each physical frame has only one slot in the IPT, so it can only record one `(PID, VPN)` pair—not multiple processes mapping the same frame.
- **Common Trap:** Saying an IPT is per-process.
</details>

<details>
<summary>4. [Intermediate] How does an OS handle a TLB miss in a 4-level page table without taking 400 ns every time?</summary>

- **Concise Answer (2–5 sentences):** First, the CPU's L1/L2/L3 data caches cache page-table entries just like normal memory, so upper levels (PML4, PDPT) are almost always hot in L1/L2 cache (~1–4 ns instead of 100 ns DRAM). Second, modern CPUs include **Paging-Structure Caches** (like Intel's PML4/PDPT/PD caches) that skip upper levels of the walk.
- **Go Deeper:** Huge pages (`2 MB` / `1 GB`) also terminate the page walk early and increase TLB reach.
- **Likely Follow-Up:** *Who performs the page-table walk on x86-64 vs. MIPS?* x86-64 and ARM64 use a **hardware** page-table walker; classic MIPS/SPARC used a **software** TLB-miss handler in the OS.
- **Common Trap:** Assuming every level of a 4-level walk always hits slow DRAM.
</details>

<details>
<summary>5. [Intermediate] Compare memory overhead of a 32-bit 2-level page table vs. a flat page table for a process using only 1 MB of virtual memory.</summary>

- **Concise Answer (2–5 sentences):** With 4 KB pages and 4-byte PTEs, a flat page table always costs $4\text{ MB}$ regardless of how little memory the process uses. A 2-level (`10-10-12`) page table needs 1 outer Page Directory (`4 KB`) plus 1 inner Page Table (covering $1024 \times 4\text{ KB} = 4\text{ MB}$, enough for our 1 MB), totaling just **$8\text{ KB}$**—512× smaller.
- **Go Deeper:** Even if the 1 MB is split into Code, Heap, and Stack in 3 different 4 MB regions, it only takes $1 + 3 = 4$ pages = $16\text{ KB}$.
- **Likely Follow-Up:** *When does a 2-level page table use MORE memory than a flat page table?* When a process uses nearly 100% of its 4 GB virtual space: it needs all 1,024 inner tables (4 MB) *plus* the 4 KB outer directory = $4\text{ MB} + 4\text{ KB}$.
- **Common Trap:** Thinking multilevel tables are always smaller even for a completely full address space.
</details>

<details>
<summary>6. [Basic] What is a Hashed Page Table, and when is it used?</summary>

- **Concise Answer (2–5 sentences):** A Hashed Page Table hashes the Virtual Page Number (`VPN`) into a bucket containing a linked list of `(VPN, PFN)` pairs, walking the chain until a match is found. It is used in sparse 64-bit architectures (like PowerPC or IA-64) where virtual addresses are huge, avoiding deep multi-level trees.
- **Go Deeper:** A **Clustered Page Table** stores multiple consecutive `PFN`s (e.g., 16) in each hash node, reducing pointer overhead and improving spatial locality.
- **Likely Follow-Up:** *How does a hashed page table handle hash collisions?* Via separate chaining (linked list) in each bucket.
- **Common Trap:** Confusing a Hashed Page Table (keyed by `VPN`) with an Inverted Page Table (indexed by `PFN`).
</details>

<details>
<summary>7. [Advanced] Why are TLB misses especially expensive inside a virtual machine (nested / 2D paging)?</summary>

- **Concise Answer (2–5 sentences):** Under hardware-assisted virtualization (Intel EPT / AMD NPT), every guest virtual address must go through a 4-level guest page table, and *each* of those 4 guest page-table accesses is itself a guest physical address that must be walked through the 4-level host EPT! In the worst case, a single TLB miss triggers $(4 + 1) \times (4 + 1) - 1 = \mathbf{24}$ memory accesses.
- **Go Deeper:** This is why enabling huge pages in both guest and host (or shadow page tables) can yield dramatic speedups for VM workloads.
- **Likely Follow-Up:** *Does a TLB hit inside a VM still pay that 24-access cost?* No! A TLB hit caches the direct `GVA -> HPA` (Guest Virtual to Host Physical) translation in 1 cycle.
- **Common Trap:** Thinking 2D paging only doubles the walk from 4 to 8 accesses ($4 + 4$ instead of $4 \times 5 + 4$).
</details>

<details>
<summary>8. [Intermediate] Why must each level of a multilevel page table fit into a single page frame?</summary>

- **Concise Answer (2–5 sentences):** Fitting each page-table node into one 4 KB frame means the OS can allocate and free page-table nodes using the exact same single-frame physical allocator as user pages, with zero external fragmentation and no need for multi-frame contiguous allocation.
- **Go Deeper:** This is why 32-bit uses 1024 × 4 B = 4 KB (10 bits) and 64-bit uses 512 × 8 B = 4 KB (9 bits).
- **Likely Follow-Up:** *Can a process's page tables themselves be paged out to disk?* Usually kernels keep active page tables pinned in RAM so the MMU hardware walker never faults while walking a page table.
- **Common Trap:** Thinking page-table node size is arbitrary.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A 32-bit CPU uses 4 KB pages and 2-level paging (`10-10-12`). A process maps 12 MB contiguously starting at `0x00000000`. How many bytes of page tables does it need (assume 4-byte PTEs)?

<details>
<summary>Solution</summary>

- 1 inner page table covers $1024 \times 4\text{ KB} = 4\text{ MB}$.
- 12 MB requires $12 / 4 = 3$ inner page tables.
- Plus 1 outer Page Directory.
- Total pages = $1 + 3 = 4$ pages = $4 \times 4\text{ KB} = \mathbf{16\text{ KB}}$.

</details>

**Problem 2:** A machine has **64 GB** of RAM, **4 KB** pages, and uses an **Inverted Page Table** where each entry is **16 bytes**. What is the total size of the Inverted Page Table?

<details>
<summary>Solution</summary>

- Physical frames = $64\text{ GB} / 4\text{ KB} = 2^{36} / 2^{12} = 2^{24}$ frames (~16.7 million).
- IPT size = $2^{24} \times 16\text{ B} = 2^{28}\text{ B} = \mathbf{256\text{ MB}}$.

</details>

## 14. Further Reading
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Section: Structure of the Page Table)
- Arpaci-Dusseau — *OSTEP*, Smaller Tables: https://pages.cs.wisc.edu/~remzi/OSTEP/vm-smalltables.pdf
- Linux Kernel Documentation — x86 5-Level Paging: https://docs.kernel.org/arch/x86/x86_64/5level-paging.html

---
**Navigation:** [Previous: Paging & Page Tables](./02-paging-and-page-tables.md) | [Module Index](./README.md) | [Next: TLB & Effective Access Time](./04-tlb-and-effective-access-time.md)
