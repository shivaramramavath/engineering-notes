# Memory Hierarchy and Cache

> **Summary:** The memory hierarchy places small, fast SRAM caches close to the CPU to exploit temporal and spatial locality, hiding the 100x latency gap to main DRAM and achieving near-cache Average Memory Access Time (AMAT).

| Attribute | Details |
| :--- | :--- |
| **Subject** | COA |
| **Level** | Intermediate |
| **Prerequisites** | [Pipelining and Hazards](./06-pipelining-and-hazards.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 35–45 min |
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
The **Memory Hierarchy** is a layered storage pyramid (Registers $\to$ L1 $\to$ L2 $\to$ L3 $\to$ Main DRAM $\to$ NVMe SSD) ordered by speed, cost per bit, and capacity. **CPU Caches** (L1/L2/L3) are hardware-managed SRAM arrays that automatically store copies of recently accessed 64-byte **cache lines** from main memory.

## 2. Why It Exists
CPU speeds improved exponentially faster than DRAM latency ("The Memory Wall"). A modern CPU executes a cycle in $\sim 0.3\text{ ns}$, whereas a DRAM access takes $\sim 60\text{–}100\text{ ns}$ (200+ wasted cycles!). Caches bridge this gap by exploiting the **Principle of Locality**:
- **Temporal Locality:** Recently accessed data is likely to be accessed again soon (e.g., loop counters).
- **Spatial Locality:** Data near a recently accessed address is likely to be accessed soon (e.g., sequential array elements `arr[i], arr[i+1]`).

## 3. Intuition & Analogy
Think of a **desk, bookshelf, and warehouse**:
- **Registers:** What you're holding in your hands (instant).
- **L1/L2 Cache:** The open notebook and books on your desk (1–4 ns).
- **DRAM:** The library stacks across the hall (100 ns).
- **SSD:** The off-site warehouse across town (100,000 ns).
When you request one page, the librarian brings the whole 64-page chapter (**spatial locality**), and you keep it on your desk until you run out of space (**temporal locality**).

## 4. How It Works
```mermaid
flowchart LR
    CPU["CPU Core"] -->|"Hit (1 ns)"| L1["L1 Cache (SRAM, 32-64 KB)"]
    L1 -->|"Miss -> Hit (10 ns)"| L2["L2 Cache (SRAM, 256 KB-1 MB)"]
    L2 -->|"Miss -> Hit (30 ns)"| L3["L3 Shared Cache (8-64 MB)"]
    L3 -->|"Miss (100 ns)"| RAM["Main Memory (DRAM, GBs)"]
```

### Address Decomposition (`Tag | Index | Block Offset`)
- **Block Offset bits:** $\log_2(\text{Block Size in bytes})$ — selects the byte within a cache line (typically 6 bits for 64 B lines).
- **Index bits:** $\log_2(\text{Number of Sets})$ — selects which cache set to check.
- **Tag bits:** $\text{Address bits} - \text{Index bits} - \text{Offset bits}$ — stored in the cache tag array to verify a match.

### Mapping Policies
1. **Direct-Mapped (1-way):** Each memory block maps to **exactly 1** cache line (`block_addr % num_lines`). Fast, zero replacement choice, but suffers from **conflict misses**.
2. **$k$-Way Set-Associative:** Cache is divided into $S = \text{Lines} / k$ sets; each memory block maps to 1 set and can sit in any of the $k$ ways. Balances hit rate and comparator cost (standard L1/L2 is 4–16 way).
3. **Fully Associative:** Any block can sit anywhere (`Index = 0` bits). Eliminates conflict misses, but requires comparing all tags in parallel (expensive; used only in small TLBs).

### Write Policies & Replacement
- **Write-Through:** Writes update both cache and lower memory immediately (simple, consistent, higher bus traffic; often paired with a Write Buffer).
- **Write-Back:** Writes update only the cache and set a **Dirty Bit**; modified line is written back only upon eviction (low traffic, standard in L1/L2/L3).
- **Write-Allocate vs. No-Write-Allocate:** On a write miss, Write-Allocate loads the block into cache first (paired with Write-Back); No-Write-Allocate writes straight to lower memory (paired with Write-Through).
- **Replacement Policies:** **LRU** (Least Recently Used), **Pseudo-LRU (PLRU)**, **FIFO**, **Random**.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Cache Line (Block)** | Minimum unit of transfer between cache and memory (typically **64 bytes** on x86/ARM). |
| **Hit Rate / Miss Rate** | Fraction of accesses found in cache ($h$) vs. missed ($m = 1 - h$). |
| **AMAT** | Average Memory Access Time: $\text{Hit Time} + \text{Miss Rate} \times \text{Miss Penalty}$. |
| **3 Cs of Cache Misses** | **Compulsory** (cold start), **Capacity** (working set $>$ cache size), **Conflict** (set collision). |
| **Dirty Bit** | Metadata bit indicating a Write-Back cache line has been modified and must be flushed on eviction. |
| **Write Buffer** | Small FIFO queue holding pending writes so the CPU doesn't stall on Write-Through or Write-Back evictions. |

## 6. Worked Example / Numerical

### Example A: Address Bit Split (Verified)
Given a **32-bit byte-addressable** machine, a **64 KB** cache, and **64-byte** blocks:
- $\text{Offset bits} = \log_2(64) = \mathbf{6\text{ bits}}$.
- $\text{Total cache blocks} = \frac{64\text{ KB}}{64\text{ B}} = \frac{65536}{64} = 1024$ blocks.
1. **Direct-Mapped:**
   - $\text{Index} = \log_2(1024) = \mathbf{10\text{ bits}}$
   - $\text{Tag} = 32 - 10 - 6 = \mathbf{16\text{ bits}}$
2. **4-Way Set-Associative:**
   - $\text{Sets} = 1024 / 4 = 256$ sets
   - $\text{Index} = \log_2(256) = \mathbf{8\text{ bits}}$
   - $\text{Tag} = 32 - 8 - 6 = \mathbf{18\text{ bits}}$
3. **Fully Associative:**
   - $\text{Sets} = 1 \implies \text{Index} = \mathbf{0\text{ bits}}$
   - $\text{Tag} = 32 - 0 - 6 = \mathbf{26\text{ bits}}$

### Example B: Multi-Level AMAT (Verified)
Suppose:
- L1 Hit Time $= 1\text{ ns}$, L1 Miss Rate $= 5\%$ ($0.05$)
- L2 Hit Time $= 10\text{ ns}$, L2 **Local** Miss Rate $= 20\%$ ($0.20$)
- Main Memory Miss Penalty $= 100\text{ ns}$

$$\text{AMAT} = \text{Hit}_{\text{L1}} + \text{MR}_{\text{L1}} \times \left(\text{Hit}_{\text{L2}} + \text{MR}_{\text{L2, local}} \times \text{MP}_{\text{Mem}}\right)$$
$$\text{AMAT} = 1 + 0.05 \times (10 + 0.20 \times 100) = 1 + 0.05 \times 30 = 1 + 1.5 = \mathbf{2.50\text{ ns}}$$

## 7. Advantages, Disadvantages & Trade-Offs
- **Increasing Associativity:** Cuts conflict misses, but increases tag comparator hardware, hit latency, and dynamic power.
- **Increasing Block Size:** Cuts compulsory misses via spatial locality, but increases miss penalty (more bytes to transfer) and can raise conflict misses (fewer total lines).
- **Write-Back vs. Write-Through:** Write-Back dramatically reduces DRAM bandwidth usage, at the cost of dirty-bit complexity and ECC/coherence requirements.

## 8. Comparison Table
| Policy / Metric | Direct-Mapped | $k$-Way Set-Associative | Fully Associative |
| :--- | :--- | :--- | :--- |
| **Ways per Set** | $1$ | $k$ (e.g., 4, 8, 16) | All lines in 1 set |
| **Tag Comparators** | 1 | $k$ | $N$ (all lines) |
| **Hit Latency & Power** | Lowest | Moderate | Highest |
| **Conflict Misses** | High | Low | Zero |
| **Typical Use** | Large off-chip caches | L1, L2, L3 CPU caches | Small TLBs, Victim Caches |

## 9. Real-World Usage
- **Data-Oriented Design & Cache-Friendly Code:** Iterating over a 2D array in **row-major order** in C/C++/Rust (`arr[i][j]`) hits sequential 64-byte cache lines; column-major traversal (`arr[j][i]`) strides across memory and causes constant cache misses.
- **B-Trees vs. Hash Maps / Binary Trees:** B-Trees pack multiple keys into a 64-byte cache line, outperforming pointer-chasing `std::map` (red-black trees) despite identical $O(\log N)$ asymptotic complexity.
- **Hardware Prefetchers:** Modern CPUs detect sequential and strided access patterns and prefetch upcoming cache lines into L1/L2 before the CPU even requests them.

## 10. Common Misconceptions
1. **"Higher associativity always makes a CPU faster."** False. Beyond 8-way or 16-way, the extra comparator delay and power outweigh the tiny reduction in conflict misses (the "2:1 cache rule of thumb": a direct-mapped cache of size $2C$ has roughly the same miss rate as a 2-way cache of size $C$).
2. **"Local miss rate and Global miss rate are the same for L2."** False! L2 **local** miss rate = $\text{L2 misses} / \text{L2 accesses}$, whereas L2 **global** miss rate = $\text{L2 misses} / \text{total CPU accesses} = \text{MR}_{\text{L1}} \times \text{MR}_{\text{L2, local}}$.
3. **"Write-Through doesn't need a cache coherence protocol."** False—other cores' caches can still hold stale copies of modified data unless invalidated/updated.

## 11. Quick Revision
- Locality: **Temporal** (reuse same item) + **Spatial** (use nearby items in 64 B line).
- Address = `Tag | Index | Offset`. Larger associativity $\implies$ fewer Index bits, more Tag bits.
- **3 Cs:** Compulsory (infinite cache still misses), Capacity (fully associative still misses), Conflict (set collision).
- **AMAT:** $\text{Hit}_1 + \text{MR}_1 \times (\text{Hit}_2 + \text{MR}_2 \times \text{MP})$.
- **Write-Back** pairs with **Write-Allocate**; **Write-Through** pairs with **No-Write-Allocate**.
- **1-Minute Spoken Interview Answer:** "CPU caches bridge the 100x latency gap between processor registers and DRAM by exploiting temporal and spatial locality using 64-byte cache lines. Addresses split into Tag, Index, and Offset; most L1/L2 caches use 4- to 16-way set-associativity with Write-Back and Pseudo-LRU to balance low hit latency against conflict misses. Performance is summarized by Average Memory Access Time: Hit Time plus Miss Rate times Miss Penalty."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain Temporal vs. Spatial Locality with a code example.</summary>

- **Concise Answer:** Temporal locality means an address accessed now will likely be accessed again soon; spatial locality means addresses *near* the current one will be accessed soon.
- **Go Deeper:** In `for (int i = 0; i < N; i++) sum += a[i];`, variables `sum` and `i` exhibit **temporal** locality (reused every iteration), while `a[0], a[1], a[2]...` exhibit **spatial** locality (consecutive elements share the same 64-byte cache line).
- **Likely Follow-Up:** Which data structure has terrible spatial locality? *Answer:* A linked list allocated across scattered heap nodes (pointer chasing).
- **Common Trap:** Confusing the two—saying sequential array traversal is temporal locality.
</details>

<details>
<summary>2. [Basic] What are the 3 Cs of cache misses and how do you reduce each?</summary>

- **Concise Answer:** **Compulsory** (first-ever access to a block; reduced by larger block sizes or prefetching), **Capacity** (working set exceeds cache size; reduced by larger caches), and **Conflict** (multiple blocks map to the same set; reduced by higher associativity).
- **Go Deeper:** Note that in multi-core systems, a **4th C — Coherence misses** (invalidations from other cores) is added.
- **Likely Follow-Up:** Which C is zero in a fully associative cache? *Answer:* Conflict misses.
- **Common Trap:** Thinking increasing associativity reduces Capacity misses—capacity misses depend only on total cache size vs. working set size.
</details>

<details>
<summary>3. [Basic] Compare Write-Through vs. Write-Back cache policies.</summary>

- **Concise Answer:** Write-Through updates both cache and lower memory on every write (simple, consistent, high memory traffic), while Write-Back updates only the cache and marks a **dirty bit**, deferring the memory write until eviction (low traffic, faster writes).
- **Go Deeper:** Write-Back coalesces repeated writes to the same variable (like a loop counter or stack frame) into a single memory write on eviction, which is why all modern L1/L2/L3 caches use Write-Back.
- **Likely Follow-Up:** What happens on a Write-Back eviction of a dirty line? *Answer:* The dirty line is pushed to a Write-Back buffer so the incoming line can be loaded immediately without waiting for DRAM.
- **Common Trap:** Thinking Write-Back is slower on writes because it has to manage a dirty bit.
</details>

<details>
<summary>4. [Intermediate] What is Thrashing in a direct-mapped cache and how does a Victim Cache help?</summary>

- **Concise Answer:** Thrashing occurs when two frequently accessed addresses map to the exact same cache index and repeatedly evict each other (100% conflict misses). A **Victim Cache** is a tiny fully-associative buffer (4–8 entries) that catches recently evicted lines, turning conflict misses into fast victim hits.
- **Go Deeper:** For example, if arrays `A` and `B` are both aligned to multiples of the cache size, `A[i] + B[i]` in a direct-mapped cache will thrash every single iteration!
- **Likely Follow-Up:** How else can software avoid set-conflict thrashing? *Answer:* Array padding (changing stride so arrays don't alias to the same cache sets).
- **Common Trap:** Thinking thrashing only happens in Virtual Memory (page thrashing)—cache set-conflict thrashing is equally devastating in tight loops.
</details>

<details>
<summary>5. [Intermediate] Why is L1 cache typically smaller (32–64 KB) and VIPT (Virtually Indexed, Physically Tagged)?</summary>

- **Concise Answer:** L1 must hit in 1–4 clock cycles, which limits its size and associativity; using **VIPT** lets the CPU index the cache with virtual address bits *in parallel* with the TLB translation, then compare the physical tag once the TLB returns the physical frame number.
- **Go Deeper:** For VIPT to avoid virtual aliasing (two virtual addresses mapping to the same physical line sitting in different sets), the index + offset bits must fit within the 4 KB page offset ($\le 12$ bits) — which is why a 4 KB page with 64 B lines allows up to $4\text{ KB} \times 8\text{-way} = 32\text{ KB}$ or $16\text{-way} = 64\text{ KB}$ L1!
- **Likely Follow-Up:** Why not use VIVT (Virtually Indexed, Virtually Tagged)? *Answer:* Requires flushing the entire cache on every context switch and breaks shared-memory aliasing.
- **Common Trap:** Not knowing *why* L1 caches stayed 32–64 KB per core for over a decade (it's tied to the 4 KB page size + VIPT constraint!).
</details>

<details>
<summary>6. [Intermediate] What is the difference between Inclusive, Exclusive, and Non-Inclusive (NINE) multi-level caches?</summary>

- **Concise Answer:** **Inclusive** L3 contains a superset of all lines in L1/L2 (simplifies snoop filtering, wastes some capacity); **Exclusive** L3 holds only lines *not* in L1/L2 (maximizes total unique capacity); **NINE** makes no guarantee either way.
- **Go Deeper:** Intel historically used Inclusive L3 so external snoops only check L3 tags instead of bothering L1/L2; AMD Zen uses Exclusive/Victim L3 to maximize effective cache capacity.
- **Likely Follow-Up:** In an inclusive cache, what happens when L3 evicts a line? *Answer:* It must send a **back-invalidation** to L1/L2 to preserve the inclusion invariant.
- **Common Trap:** Adding L1 + L2 + L3 sizes together to get total unique cached data on an *inclusive* hierarchy—on inclusive hierarchies, total unique capacity is just the L3 size.
</details>

<details>
<summary>7. [Advanced] What is a non-blocking (lockup-free) cache and what are MSHRs?</summary>

- **Concise Answer:** A non-blocking cache continues servicing subsequent cache hits (hit-under-miss) or even tracking multiple concurrent misses (miss-under-miss) while waiting on DRAM, using **Miss Status Holding Registers (MSHRs)** to record in-flight misses.
- **Go Deeper:** Essential for out-of-order CPUs: without MSHRs, one L1 miss would freeze the entire core; with 8–16 MSHRs, the CPU can issue multiple independent loads in parallel (**Memory-Level Parallelism, MLP**).
- **Likely Follow-Up:** What happens if all MSHRs are full? *Answer:* The cache stalls new misses until an MSHR entry frees up.
- **Common Trap:** Assuming all caches automatically stall the CPU on a single miss.
</details>

<details>
<summary>8. [Advanced] Why does Critical Word First / Early Restart reduce miss penalty?</summary>

- **Concise Answer:** When a 64-byte cache line misses, the memory bus transfers it in smaller chunks (e.g., 8 bytes/beat). **Critical Word First** requests the exact 8-byte word the CPU asked for *first*, and **Early Restart** unblocks the CPU as soon as that word arrives instead of waiting for all 64 bytes.
- **Go Deeper:** The remaining 56 bytes continue filling the cache line in the background while the CPU resumes execution.
- **Likely Follow-Up:** When does this not help? *Answer:* When the very next instruction immediately accesses a *different* word at the end of that same cache line before the fill completes.
- **Common Trap:** Thinking miss penalty is always the time to transfer the *entire* cache line before the CPU can resume.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A 36-bit physical address machine has a 128 KB, 8-way set-associative cache with 64-byte blocks. Find Offset, Index, and Tag bit widths.
   - **Solution:** Offset $= \log_2(64) = 6$ bits. Blocks $= 128\text{ KB} / 64\text{ B} = 2048$. Sets $= 2048 / 8 = 256$. Index $= \log_2(256) = 8$ bits. Tag $= 36 - 8 - 6 = \mathbf{22\text{ bits}}$.
2. **Problem:** Compute AMAT for a single-level cache with Hit Time $= 2\text{ ns}$, Miss Rate $= 4\%$, Miss Penalty $= 80\text{ ns}$.
   - **Solution:** $\text{AMAT} = 2 + 0.04 \times 80 = 2 + 3.2 = \mathbf{5.2\text{ ns}}$.
3. **Problem:** A direct-mapped cache has 4 blocks (0–3). Given block-address sequence `0, 4, 0, 4, 0, 4`, what is the hit rate?
   - **Solution:** `0 % 4 = 0` and `4 % 4 = 0`. They collide in block 0 every single time $\implies$ **0% hit rate** (classic conflict thrashing).

## 14. Further Reading
- [Ulrich Drepper — What Every Programmer Should Know About Memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf)
- [Hennessy & Patterson — Computer Architecture: A Quantitative Approach (Ch. 2)](https://www.elsevier.com/books/computer-architecture/hennessy/978-0-12-811905-1)
- [Gallery of Processor Cache Effects — Igor Ostrovsky](http://igoro.com/archive/gallery-of-processor-cache-effects/)

---
**Navigation:** [Previous: Pipelining and Hazards](./06-pipelining-and-hazards.md) | [Module Index](./README.md) | [Next: Virtual Memory (Hardware-OS Interface)](./08-virtual-memory-link-os.md)
