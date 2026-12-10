# Paging & Page Tables

> **Summary:** Paging divides virtual memory into fixed-size pages and physical RAM into equal-size frames, using a per-process page table to translate virtual page numbers to physical frame numbers without external fragmentation.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Contiguous Allocation & Fragmentation](./01-contiguous-allocation-and-fragmentation.md) |
| **Interview Importance** | Editorial judgement: Core |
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
**Paging** is a non-contiguous memory management scheme where:
- **Physical memory (RAM)** is divided into fixed-size blocks called **frames**.
- **Logical (virtual) memory** is divided into equal-size blocks called **pages** (typically `4 KB` on x86-64/ARM64).
- Every virtual address $V$ is split into two bitfields: a **Virtual Page Number (`VPN` / $p$)** and a **Page Offset ($d$)**.
- A **Page Table** (stored in RAM, pointed to by the MMU's Page Table Base Register, e.g., `CR3`) maps each `VPN` to its **Physical Frame Number (`PFN` / $f$)** along with protection and status bits (Valid/Present, Read/Write, User/Supervisor, Dirty, Accessed, NX).

## 2. Why It Exists
Contiguous allocation suffers from external fragmentation and makes dynamic memory growth or sharing between processes difficult. Paging allows a process's virtual address space to look completely contiguous to the program while its physical frames are scattered anywhere in RAM—eliminating **external fragmentation** and enabling **virtual memory** and **page-level protection**.

## 3. Intuition & Analogy
Imagine a 200-page novel (**process**) that needs to be stored in a library where every shelf slot holds exactly 1 page (**frame**):
- Instead of needing 200 *adjacent* empty slots on one shelf, you can place Page 1 in Shelf Slot 42, Page 2 in Shelf Slot 917, Page 3 in Shelf Slot 12, and so on.
- You keep a **Page Table** (an index card): `Page 1 -> Slot 42`, `Page 2 -> Slot 917`, `Page 3 -> Slot 12`.
- To find word #15 on Page 2, you look up `Page 2 -> Slot 917` and read word #15 (**offset** unchanged!).

## 4. How It Works

```mermaid
flowchart LR
    VA["Virtual Address:<br/>[ VPN (p bits) | Offset (d bits) ]"] --> PT["Page Table[VPN]<br/>(Base in CR3)"]
    PT --> CHK{"Present / Perm<br/>bits valid?"}
    CHK -- "No" --> FLT["Trap to OS:<br/>Page Fault / Protection Fault"]
    CHK -- "Yes" --> PFN["Extract PFN (f bits)"]
    PFN --> PA["Physical Address:<br/>[ PFN (f bits) | Offset (d bits) ]"]
    VA -->|"Offset d copied unchanged"| PA
```

1. Given page size $P = 2^d$ bytes, the **low $d$ bits** of the virtual address form the **offset $d$**, and the **upper bits** form the **VPN $p$**.
2. The MMU indexes into the Page Table at entry `VPN` (address = `PTBR + VPN * PTE_size`).
3. It checks the **Present/Valid** bit and **R/W/X/U** permission bits. If invalid, it traps to the OS.
4. Otherwise, it extracts the **PFN $f$** and concatenates it with the **unchanged offset $d$**:
   $$\text{Physical Address} = (\text{PFN} \times \text{Page Size}) + \text{Offset}$$

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Page** | Fixed-size block of virtual memory (e.g., 4 KB = 4,096 B). |
| **Frame** | Fixed-size block of physical RAM, always equal in size to a page. |
| **Page Offset ($d$)** | Low $\log_2(\text{Page Size})$ bits of an address; identical in virtual and physical addresses. |
| **Page Table Entry (PTE)** | One row in a page table containing PFN + flags (Present, R/W, User, Accessed, Dirty, NX). |
| **Valid / Present Bit** | `1` if the page is currently mapped in physical RAM; `0` if unmapped or swapped out. |
| **Dirty (Modified) Bit** | Set by hardware when a page is written to; tells the OS whether it must be written back to disk on eviction. |
| **Accessed (Reference) Bit** | Set by hardware on any read/write; used by page replacement algorithms (like Clock/LRU). |
| **NX (No-Execute) Bit** | Prevents code execution from data pages (heap/stack), defending against buffer-overflow shellcode. |

## 6. Worked Example / Numerical
**Problem:** A 32-bit virtual address space uses **4 KB** pages (`4,096` B) and **4-byte** Page Table Entries (PTEs). Physical RAM is **1 GB**.
1. **Offset bits ($d$):** $4\text{ KB} = 2^{12}\text{ B} \implies d = \mathbf{12\text{ bits}}$.
2. **VPN bits ($p$):** $32 - 12 = \mathbf{20\text{ bits}} \implies 2^{20} = 1,048,576$ virtual pages (~1M pages).
3. **PFN bits ($f$):** $1\text{ GB} = 2^{30}\text{ B}$. Number of physical frames = $2^{30} / 2^{12} = 2^{18} \implies f = \mathbf{18\text{ bits}}$.
4. **Physical address width:** $f + d = 18 + 12 = \mathbf{30\text{ bits}}$.
5. **Single-level Page Table size (per process):**
   $$\text{Entries} \times \text{PTE size} = 2^{20} \times 4\text{ B} = 4\text{ MB per process}$$
6. **Translation Example:** Suppose `VPN 2 -> PFN 5`, and CPU accesses virtual address `9000`:
   - `VPN` = $\lfloor 9000 / 4096 \rfloor = 2$, `Offset` = $9000 \bmod 4096 = 808$.
   - Physical address = $(5 \times 4096) + 808 = 20480 + 808 = \mathbf{21,288}$.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - **Zero external fragmentation** in physical RAM.
  - Easy **memory sharing** (two processes map different VPNs to the same PFN for shared libraries or IPC).
  - Fine-grained **page-level protection** (Read-Only code, RW+NX stack/heap).
- **Disadvantages / Trade-Offs:**
  - **Internal fragmentation:** Last page of a region wastes on average $\frac{1}{2}$ page.
  - **Memory overhead:** Single-level page tables are huge for sparse or 64-bit spaces (solved by multilevel/inverted page tables).
  - **Extra memory access:** Without a TLB, every data access requires 2 RAM accesses (1 for PTE + 1 for data).

## 8. Comparison Table

| Page Size Choice | Internal Fragmentation | Page Table Size | TLB Reach (`TLB entries × Page Size`) | I/O Efficiency |
| :--- | :--- | :--- | :--- | :--- |
| **Small (e.g., 4 KB)** | Low (~2 KB/region) | Large (more PTEs) | Smaller | Slower per-byte disk paging |
| **Large / Huge (e.g., 2 MB)** | High (~1 MB/region) | Tiny (fewer PTEs) | **512× larger** (fewer TLB misses) | Fast bulk I/O |

## 9. Real-World Usage
- **x86-64 & ARM64:** Standard base page size is **4 KB** (4,096 B), with hardware support for **Huge Pages** (`2 MB` and `1 GB` on x86-64; `2 MB` / `64 KB` / `1 GB` on ARM64).
- **Databases & JVMs:** PostgreSQL, Oracle, and the JVM often enable Linux **HugePages** (`2 MB`) to dramatically shrink page table size and boost **TLB hit rates** for multi-gigabyte buffer pools.
- **Security (`NX` / `W^X`):** Modern OSes enforce **Write XOR Execute**—code pages are `R+X` (never `W`), and stack/heap pages are `R+W` (with `NX=1`).

## 10. Common Misconceptions
- **Misconception:** *"A page and a frame can have different sizes."*
  - **Correction:** A page and a frame **must** be the exact same size so that the offset bits copy directly without arithmetic.
- **Misconception:** *"Page tables live inside the CPU registers."*
  - **Correction:** Page tables can be megabytes per process, so they live in **main memory (RAM)**. Only the root pointer (`CR3`) and the **TLB** (a small cache of recent PTEs) live on the CPU.

## 11. Quick Revision
- **Page** (virtual) and **Frame** (physical) have identical size $2^d$.
- Virtual address = `[VPN | Offset]`; Physical address = `[PFN | Offset]` (offset never changes!).
- Paging eliminates **external fragmentation**, leaving only **internal fragmentation** (average $\frac{1}{2}$ page per allocated segment).
- Each PTE stores **PFN + Present + R/W + User + Accessed + Dirty + NX**.
- **1-Minute Spoken Interview Answer:** *"Paging solves external fragmentation by splitting virtual memory into fixed-size pages and physical RAM into equal-size frames, typically 4 KB. A virtual address is divided into a Virtual Page Number and a Page Offset; the MMU looks up the VPN in a per-process Page Table stored in RAM to get the Physical Frame Number, and concatenates it with the unchanged offset. Each Page Table Entry also holds protection and status bits like Present, Read/Write, Dirty, Accessed, and No-Execute. Paging enables isolated address spaces and easy memory sharing, at the cost of internal fragmentation in the last page and extra memory lookups—which we accelerate using a TLB."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is the page offset identical in both virtual and physical addresses?</summary>

- **Concise Answer (2–5 sentences):** Because pages and frames are the exact same size ($2^d$ bytes) and aligned to $2^d$ boundaries. Address translation only maps which *frame* holds a *page*; byte $k$ within a page is always at byte $k$ within its backing frame, so the low $d$ bits pass through unchanged.
- **Go Deeper:** This hardware shortcut avoids an adder on the critical translation path—the MMU simply concatenates `PFN || Offset`.
- **Likely Follow-Up:** *What happens if page size is 8 KB instead of 4 KB?* The offset grows from 12 bits to 13 bits, and the VPN shrinks by 1 bit.
- **Common Trap:** Trying to add or shift the offset during translation.
</details>

<details>
<summary>2. [Basic] What information is stored inside a Page Table Entry (PTE)?</summary>

- **Concise Answer (2–5 sentences):** Besides the Physical Frame Number (PFN), a PTE stores control and protection bits: **Present/Valid** (in RAM or not), **Read/Write**, **User/Supervisor** (ring 3 vs. ring 0), **Accessed** (set on any read/write), **Dirty** (set on write), **NX** (No-Execute), and caching flags (like write-through/uncacheable).
- **Go Deeper:** On x86-64, a PTE is 8 bytes (64 bits): 12 low bits for flags, ~40 bits for the PFN (up to 52-bit physical addresses), and the top bit (bit 63) is the NX bit.
- **Likely Follow-Up:** *Who sets the Dirty and Accessed bits—the OS or the hardware?* The MMU hardware sets them automatically on writes/reads; the OS clears them periodically during page replacement sweeps.
- **Common Trap:** Thinking a PTE stores the Virtual Page Number (VPN)—the VPN is the *index* into the table, not stored inside the entry!
</details>

<details>
<summary>3. [Intermediate] How do you calculate the size of a single-level page table?</summary>

- **Concise Answer (2–5 sentences):** Multiply the total number of virtual pages ($2^{\text{VA bits} - \text{offset bits}}$) by the size of one PTE. For a 32-bit virtual address space with 4 KB ($2^{12}$) pages and 4-byte PTEs, there are $2^{20}$ pages, so the page table is $2^{20} \times 4\text{ B} = 4\text{ MB}$ per process.
- **Go Deeper:** For a 64-bit space with 4 KB pages and 8-byte PTEs, a flat single-level page table would be $2^{52} \times 8\text{ B} = 32\text{ PB}$ (petabytes)—completely impossible, which is why 64-bit CPUs use 4- or 5-level page tables!
- **Likely Follow-Up:** *Does physical RAM size change the number of entries in a per-process page table?* No! The number of entries depends on the *virtual* address space size, while physical RAM size only determines how many bits are needed for the PFN inside each PTE.
- **Common Trap:** Using physical RAM size instead of virtual address space size to compute the number of page table entries.
</details>

<details>
<summary>4. [Intermediate] Why don't we just use huge pages (e.g., 2 MB or 1 GB) for everything?</summary>

- **Concise Answer (2–5 sentences):** Large pages dramatically reduce page table size and increase TLB coverage, but they cause massive **internal fragmentation** (a tiny 10 KB process or shared library would waste nearly 2 MB of RAM) and slow down demand paging/swapping because each page fault must load 2 MB from disk instead of 4 KB.
- **Go Deeper:** Linux uses **Transparent Huge Pages (THP)** or explicit `hugetlbfs` selectively for large contiguous heap regions (like databases) while keeping 4 KB pages for small allocations and binaries.
- **Likely Follow-Up:** *What is TLB Reach?* $\text{Number of TLB entries} \times \text{Page Size}$—the amount of memory directly addressable without a TLB miss.
- **Common Trap:** Claiming huge pages have zero downsides.
</details>

<details>
<summary>5. [Basic] How does paging enable two processes to share memory safely?</summary>

- **Concise Answer (2–5 sentences):** The OS sets PTEs in both processes' page tables to point to the **same Physical Frame Numbers (PFNs)**. One process can have the pages mapped read-write while another has them mapped read-only, or both can share read-only executable pages of a shared library like `libc.so` even at different virtual addresses.
- **Go Deeper:** Notice that sharing works at page granularity (`4 KB`) without violating isolation for any other pages in either process.
- **Likely Follow-Up:** *If two processes share a library at different virtual addresses, why doesn't the code crash on jumps/pointers?* Because shared libraries are compiled as Position-Independent Code (`-fPIC`) using PC-relative addressing.
- **Common Trap:** Thinking shared memory requires both processes to use the exact same virtual addresses.
</details>

<details>
<summary>6. [Intermediate] What is the difference between the Dirty bit and the Present bit?</summary>

- **Concise Answer (2–5 sentences):** The **Present (Valid)** bit tells the MMU whether the page is currently in physical RAM (`1`) or not (`0`, triggering a page fault). The **Dirty (Modified)** bit tells the OS whether a page *in RAM* has been written to since it was loaded; if `0`, the OS can evict it by simply discarding it, whereas if `1`, the OS must flush it to disk/swap first.
- **Go Deeper:** Clean pages (like read-only code or unmodified file-backed pages) are much cheaper to evict than dirty anonymous pages.
- **Likely Follow-Up:** *Can a page have `Present = 0` and `Dirty = 1`?* No—if it's not in RAM, it can't be dirty in RAM (though OSes sometimes repurpose non-present PTE bits to store swap offsets).
- **Common Trap:** Confusing Dirty (modified) with Valid/Present (in RAM).
</details>

<details>
<summary>7. [Intermediate] A system has 4 KB pages, and a process has 3 segments: Code (10 KB), Data (6 KB), and Stack (2 KB). How much internal fragmentation occurs?</summary>

- **Concise Answer (2–5 sentences):** Each segment occupies an integer number of 4 KB pages: Code needs $\lceil 10/4 \rceil = 3$ pages (12 KB, 2 KB wasted), Data needs $\lceil 6/4 \rceil = 2$ pages (8 KB, 2 KB wasted), and Stack needs $\lceil 2/4 \rceil = 1$ page (4 KB, 2 KB wasted). Total internal fragmentation = $2 + 2 + 2 = 6\text{ KB}$.
- **Go Deeper:** Because Code, Data, and Stack have different permissions (`R-X`, `RW-`, `RW-`) and live in separate virtual regions, they cannot share the same page.
- **Likely Follow-Up:** *What is the worst-case internal fragmentation for a single region?* `Page Size - 1` bytes (e.g., 4,095 bytes if the region is `4,097` bytes).
- **Common Trap:** Adding $10 + 6 + 2 = 18\text{ KB}$ and dividing by $4\text{ KB}$ as if they were packed into one region.
</details>

<details>
<summary>8. [Advanced] Why does x86-64 only use 48 (or 57) bits of a 64-bit virtual address?</summary>

- **Concise Answer (2–5 sentences):** A full 64-bit virtual address space ($16\text{ exabytes}$) is far larger than any physical machine needs today, and translating 64 bits would require 6 or 7 page-table levels—adding extra memory accesses on every TLB miss. Limiting virtual addresses to **48 bits** (256 TB, 4-level paging) or **57 bits** (128 PB, 5-level paging) keeps page-table walks shallower and faster.
- **Go Deeper:** On x86-64, unused upper bits `[63:48]` must be sign-extended copies of bit 47 (**canonical addresses**); any non-canonical address triggers a General Protection Fault.
- **Likely Follow-Up:** *What happens if a user program tries to dereference a non-canonical 64-bit pointer?* The CPU raises `#GP` (General Protection Fault), and the OS sends `SIGSEGV`.
- **Common Trap:** Assuming all 64 bits of a `void*` pointer are translated by the MMU today.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A machine has **36-bit virtual addresses**, **32-bit physical addresses**, and **8 KB** pages. Each PTE is **4 bytes**.
1. How many bits are in the Page Offset, VPN, and PFN?
2. What is the maximum size of a single-level page table?

<details>
<summary>Solution</summary>

1. Page size = $8\text{ KB} = 2^{13}\text{ B} \implies \text{Offset} = \mathbf{13\text{ bits}}$.
   - $\text{VPN} = 36 - 13 = \mathbf{23\text{ bits}}$.
   - $\text{PFN} = 32 - 13 = \mathbf{19\text{ bits}}$.
2. Number of virtual pages = $2^{23}$.
   - Page table size = $2^{23} \times 4\text{ B} = 2^{25}\text{ B} = \mathbf{32\text{ MB}}$.

</details>

**Problem 2:** With 1 KB (`1,024` B) pages, `VPN 0 -> PFN 4`, `VPN 1 -> PFN 7`, `VPN 2 -> PFN 1`. Translate virtual address `2,500` to its physical address.

<details>
<summary>Solution</summary>

- `VPN` = $\lfloor 2500 / 1024 \rfloor = 2$, `Offset` = $2500 \bmod 1024 = 452$.
- Look up `VPN 2` $\to$ `PFN 1`.
- Physical address = $(1 \times 1024) + 452 = \mathbf{1,476}$.

</details>

## 14. Further Reading
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Section: Paging)
- Arpaci-Dusseau — *OSTEP*, Paging: Introduction: https://pages.cs.wisc.edu/~remzi/OSTEP/vm-paging.pdf

---
**Navigation:** [Previous: Contiguous Allocation & Fragmentation](./01-contiguous-allocation-and-fragmentation.md) | [Module Index](./README.md) | [Next: Multilevel, Hashed & Inverted Page Tables](./03-multilevel-hashed-and-inverted-page-tables.md)
