# TLB & Effective Access Time

> **Summary:** The Translation Lookaside Buffer (TLB) is a small, ultra-fast hardware associative cache of recent virtual-to-physical page translations that cuts average memory latency—quantified by Effective Access Time (EAT).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Multilevel, Hashed & Inverted Page Tables](./03-multilevel-hashed-and-inverted-page-tables.md) |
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
The **Translation Lookaside Buffer (TLB)** is a small, high-speed hardware associative cache inside the MMU that stores recent `(VPN -> PFN, flags)` translations.
- **TLB Hit:** The requested `VPN` is found in the TLB in ~1 CPU cycle (~0.5–10 ns), avoiding any RAM page-table lookup.
- **TLB Miss:** The `VPN` is not in the TLB, so the MMU (or OS) walks the page table in RAM, retrieves the PTE, and caches it in the TLB before accessing the actual data.

**Effective Access Time (EAT)** is the weighted average time to complete a memory access given TLB hit ratio $\alpha$, TLB lookup time $t_{\text{TLB}}$, and main memory access time $t_{\text{mem}}$:
- **Sequential (TLB first, then RAM) with 1-level page table:**
  $$\text{EAT} = \alpha (t_{\text{TLB}} + t_{\text{mem}}) + (1 - \alpha)(t_{\text{TLB}} + 2 \cdot t_{\text{mem}})$$
- **With $k$-level page table:**
  $$\text{EAT} = \alpha (t_{\text{TLB}} + t_{\text{mem}}) + (1 - \alpha)\big(t_{\text{TLB}} + (k + 1) \cdot t_{\text{mem}}\big)$$

## 2. Why It Exists
Because page tables live in RAM, every single instruction fetch or data load would otherwise require 2 RAM accesses (1-level) or 5 RAM accesses (4-level)—a 2× to 5× slowdown. Thanks to **spatial and temporal locality**, a tiny 64–2048 entry TLB achieves **98%–99.9% hit rates**, keeping EAT almost equal to a single memory access.

## 3. Intuition & Analogy
Imagine calling friends from a 10,000-page phone book (**Page Table in RAM**):
- Looking up a number in the heavy phone book before every call takes 60 seconds (**RAM page walk**).
- Instead, you keep a sticky note on your desk (**TLB**) with your 20 most-called friends' numbers.
- 99% of the time, the number is right on the sticky note (**TLB Hit**, 1 second!). Only 1% of the time do you open the big phone book (**TLB Miss**) and copy the new number onto your sticky note.

## 4. How It Works

```mermaid
flowchart LR
    VA["CPU generates VA (VPN | Offset)"] --> TLB{"Lookup VPN in TLB"}
    TLB -- "TLB Hit (α)" --> PFN1["Get PFN in t_TLB"] --> RAM1["Access Data in RAM (t_mem)"]
    TLB -- "TLB Miss (1-α)" --> PT["Walk Page Table in RAM (k * t_mem)"] --> UPD["Update TLB"] --> RAM2["Access Data in RAM (t_mem)"]
```

- **Context Switches & ASIDs/PCIDs:**
  - Without Address Space Identifiers, switching processes requires **flushing the TLB** (invalidating all entries) so Process B doesn't use Process A's `VPN -> PFN` mappings.
  - With **ASID** (ARM) or **PCID** (x86-64), each TLB entry is tagged with `(ASID, VPN) -> PFN`, avoiding costly TLB flushes on context switches.
- **TLB Shootdown:** On multicore CPUs, if the OS unmaps or modifies a shared page (e.g., `munmap` or Copy-on-Write), it must send an Inter-Processor Interrupt (IPI) to other cores to invalidate stale TLB entries.

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **TLB** | Fast associative hardware cache of recent `VPN -> PFN` translations inside the MMU. |
| **Hit Ratio ($\alpha$)** | Fraction of memory references whose `VPN` is found in the TLB (e.g., `0.98`). |
| **Effective Access Time (EAT)** | Expected memory access latency averaging TLB hits and TLB misses. |
| **ASID / PCID** | Address Space ID / Process-Context ID tagging TLB entries per process to avoid flushes on context switch. |
| **TLB Shootdown** | Cross-core IPI invalidation of stale TLB entries when a page table entry is modified or unmapped. |
| **TLB Reach** | $\text{TLB Entries} \times \text{Page Size}$ (amount of memory covered without TLB misses). |

## 6. Worked Example / Numerical
*(Verified via `E:\Learning\cs-scratch\verify_os_numericals.py`)*

**Given:**
- TLB lookup time: $t_{\text{TLB}} = 10\text{ ns}$
- Main memory access time: $t_{\text{mem}} = 100\text{ ns}$
- TLB hit ratio: $\alpha = 90\% = 0.90$

**Case A: Single-Level Page Table (Sequential Lookup)**
- **TLB Hit (0.90):** $10\text{ ns (TLB)} + 100\text{ ns (Data)} = 110\text{ ns}$.
- **TLB Miss (0.10):** $10\text{ ns (TLB)} + 100\text{ ns (PTE)} + 100\text{ ns (Data)} = 210\text{ ns}$.
- **EAT:**
  $$\text{EAT} = 0.90 \times 110 + 0.10 \times 210 = 99 + 21 = \mathbf{120.0\text{ ns}}$$
  *(20% overhead over raw 100 ns RAM; at $\alpha = 0.99$, EAT drops to $111\text{ ns}$).*

**Case B: Two-Level Page Table (Sequential Lookup)**
- **TLB Hit (0.90):** $10 + 100 = 110\text{ ns}$.
- **TLB Miss (0.10):** $10\text{ ns (TLB)} + 2 \times 100\text{ ns (2-level walk)} + 100\text{ ns (Data)} = 310\text{ ns}$.
- **EAT:**
  $$\text{EAT} = 0.90 \times 110 + 0.10 \times 310 = 99 + 31 = \mathbf{130.0\text{ ns}}$$

*(Note: If a problem states TLB lookup happens **in parallel** with cache/page lookup or $t_{\text{TLB}} \approx 0$ is negligible, check whether $t_{\text{TLB}}$ is included on hits/misses as stated in the problem.)*

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Makes multilevel paging fast enough for modern CPUs.
  - Hardware-managed (on x86/ARM) with zero OS intervention on hits.
- **Disadvantages / Trade-Offs:**
  - Fully associative CAM hardware is power-hungry and area-expensive, limiting L1 TLB size to ~64–128 entries (backed by a larger set-associative L2 TLB of ~1,024–2,048 entries).
  - **TLB Shootdowns** across 64+ cores can become a scalability bottleneck when threads frequently `mmap`/`munmap`.

## 8. Comparison Table

| Cache Type | Key Indexed By | Value Stored | On Context Switch (No ASID) |
| :--- | :--- | :--- | :--- |
| **TLB** | Virtual Page Number (`VPN`) | Physical Frame Number (`PFN`) + permissions | Flushed (unless ASID/PCID used) |
| **CPU L1/L2/L3 Data Cache** | Physical (or Virtual) Address | Actual memory data bytes (64-byte cache line) | Not flushed (if physically tagged) |

## 9. Real-World Usage
- **Intel/AMD x86-64:** Split L1 iTLB (instructions) and L1 dTLB (data, ~64 entries), backed by a unified L2 STLB (~1,536–2,048 entries), with **PCID** support enabled in Linux (`CONFIG_X86_PCID`).
- **VIPT (Virtually Indexed, Physically Tagged) L1 Caches:** Modern CPUs index the L1 cache using the **page offset bits** (which are identical in virtual and physical addresses!) *in parallel* with the TLB lookup, then compare the physical tag once the TLB returns the PFN—hiding TLB latency completely on L1 hits!

## 10. Common Misconceptions
- **Misconception:** *"A TLB miss is a page fault."*
  - **Correction:** A **TLB miss** simply means the translation isn't in the TLB cache; the page is usually still in RAM and the hardware page walker resolves it in tens of nanoseconds without bothering the OS. A **page fault** happens only when the PTE says the page is *not* in RAM (`Present = 0`).
- **Misconception:** *"The TLB caches data values."*
  - **Correction:** The TLB caches **address translations (`VPN -> PFN`)**, never application data.

## 11. Quick Revision
- **TLB** = associative hardware cache of recent `VPN -> PFN` mappings.
- **EAT (1-level):** $\alpha(t_{\text{TLB}} + t_{\text{mem}}) + (1 - \alpha)(t_{\text{TLB}} + 2 t_{\text{mem}})$.
- **EAT ($k$-level):** $\alpha(t_{\text{TLB}} + t_{\text{mem}}) + (1 - \alpha)(t_{\text{TLB}} + (k + 1) t_{\text{mem}})$.
- **ASID/PCID** prevents TLB flushes on process context switches.
- **TLB miss $\ne$ Page fault.**
- **1-Minute Spoken Interview Answer:** *"The TLB is a small, fast associative cache inside the MMU that stores recent virtual-to-physical page translations. Without it, every memory access under 4-level paging would require five RAM reads—four for the page walk plus one for the data. With a TLB hit rate of 98–99%, Effective Access Time stays close to a single memory access. On a context switch between processes, we either flush the TLB or tag entries with an ASID/PCID so processes don't see stale translations. And importantly, a TLB miss is not a page fault: on a TLB miss, the hardware simply walks the page table in RAM, whereas a page fault means the page itself isn't in RAM."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a TLB miss and a page fault?</summary>

- **Concise Answer (2–5 sentences):** A TLB miss means the virtual-to-physical translation isn't currently cached in the TLB, so the hardware page-table walker looks it up in the page table in RAM (taking nanoseconds, with zero OS involvement on x86/ARM). A page fault is a hardware trap to the OS that occurs when the PTE itself has `Present = 0` (meaning the page isn't mapped in RAM yet or is swapped out).
- **Go Deeper:** You can have a TLB miss *without* a page fault (common), and you can also have a TLB miss *followed by* a page fault (when the walked PTE has `Present = 0`). You cannot have a page fault on a TLB hit (because the TLB only caches valid/present entries).
- **Likely Follow-Up:** *Does a TLB miss cause a context switch?* No, on hardware-walked architectures (x86/ARM), the CPU handles it in hardware without trapping to the kernel.
- **Common Trap:** Confusing TLB misses with page faults.
</details>

<details>
<summary>2. [Basic] Write the Effective Access Time (EAT) formula for a 1-level page table and compute it for $\alpha = 0.95$, $t_{\text{TLB}} = 5\text{ ns}$, $t_{\text{mem}} = 80\text{ ns}$.</summary>

- **Concise Answer (2–5 sentences):** $\text{EAT} = \alpha(t_{\text{TLB}} + t_{\text{mem}}) + (1 - \alpha)(t_{\text{TLB}} + 2 t_{\text{mem}})$. Plugging in the numbers: $0.95(5 + 80) + 0.05(5 + 160) = 0.95(85) + 0.05(165) = 80.75 + 8.25 = \mathbf{89\text{ ns}}$.
- **Go Deeper:** Notice how sensitive EAT is to $\alpha$: dropping $\alpha$ from $0.95$ to $0.80$ raises EAT to $0.80(85) + 0.20(165) = 101\text{ ns}$.
- **Likely Follow-Up:** *How does the formula change for a 3-level page table?* The miss term becomes $(t_{\text{TLB}} + 4 t_{\text{mem}})$: 3 accesses for the page walk + 1 for the data.
- **Common Trap:** Forgetting to count the actual data access (`+1 * t_mem`) in the miss term.
</details>

<details>
<summary>3. [Intermediate] Why must the TLB be flushed on a process context switch (unless ASID/PCID is used), but NOT on a thread context switch?</summary>

- **Concise Answer (2–5 sentences):** Two different processes have different page tables, so the same `VPN` (e.g., `0x400000`) maps to different physical frames in each process. Without ASID/PCID tags, keeping Process A's TLB entries would let Process B read/corrupt Process A's physical memory. Threads of the same process share the exact same page table (`CR3`), so their TLB entries remain valid across thread switches.
- **Go Deeper:** With PCID/ASID, each TLB entry stores `(PCID, VPN) -> PFN`, so the CPU only matches entries belonging to the currently active PCID, eliminating costly flushes.
- **Likely Follow-Up:** *Is the TLB flushed on a system call (user-to-kernel mode switch)?* Historically no (kernel pages were marked `Global` in the TLB), until **KPTI** (Kernel Page Table Isolation) was introduced to mitigate Meltdown, which switched page tables on syscalls unless PCID was used.
- **Common Trap:** Thinking thread switches flush the TLB.
</details>

<details>
<summary>4. [Intermediate] What is TLB Reach, and how can you increase it?</summary>

- **Concise Answer (2–5 sentences):** TLB Reach is the total amount of virtual memory accessible through the TLB without incurring a TLB miss: $\text{TLB Reach} = \text{Number of TLB entries} \times \text{Page Size}$. You can increase it either by adding more TLB entries (expensive in hardware power/area) or by using **larger page sizes** (e.g., 2 MB or 1 GB huge pages).
- **Go Deeper:** A 64-entry TLB with 4 KB pages only covers $64 \times 4\text{ KB} = 256\text{ KB}$! With 2 MB huge pages, the same 64 entries cover $128\text{ MB}$ (512× more).
- **Likely Follow-Up:** *Why do database servers like PostgreSQL recommend huge pages?* Because a 64 GB buffer pool with 4 KB pages thrashing a 1,500-entry L2 TLB suffers constant TLB misses; huge pages keep the working set within TLB Reach.
- **Common Trap:** Thinking TLB size alone determines coverage without multiplying by page size.
</details>

<details>
<summary>5. [Intermediate] What is a TLB Shootdown, and why is it expensive on multicore servers?</summary>

- **Concise Answer (2–5 sentences):** Because each CPU core has its own private TLB, if Core 0 modifies or unmaps a shared page (e.g., `munmap` or CoW), Cores 1..N might still hold stale translations in their TLBs. Core 0 must send Inter-Processor Interrupts (IPIs) to all affected cores, wait for them to flush their TLBs and acknowledge, and only then proceed—causing expensive cross-core synchronization stalls.
- **Go Deeper:** Batching `munmap` calls or using `madvise` lazily reduces shootdown IPI storms in high-throughput multithreaded allocators like `jemalloc`/`tcmalloc`.
- **Likely Follow-Up:** *Do cores share a single TLB?* No, each core (and often each hardware thread/SMT) has private L1/L2 TLBs.
- **Common Trap:** Assuming hardware cache coherence automatically updates TLBs across cores (on x86, cache coherence applies to data caches, not TLBs—though newer ARM/x86 extensions like `INVLPGB` help).
</details>

<details>
<summary>6. [Advanced] Explain how a VIPT (Virtually Indexed, Physically Tagged) L1 cache hides TLB latency.</summary>

- **Concise Answer (2–5 sentences):** In a VIPT cache, the L1 cache set index is taken from the **page offset bits** (which are identical in virtual and physical addresses), allowing the CPU to start reading the L1 cache way *in parallel* with the TLB lookup. Once the TLB outputs the PFN, it is compared against the cache's physical tags in the same cycle—achieving zero extra latency on an L1 + TLB hit.
- **Go Deeper:** This works cleanly as long as the cache index + block offset bits fit inside the 12-bit 4 KB page offset (e.g., a 32 KB, 8-way associative cache has $32\text{ KB}/8 = 4\text{ KB}$ per way, needing exactly 12 bits!).
- **Likely Follow-Up:** *What happens if you make a VIPT L1 cache 64 KB with 8 ways?* Index bits spill into the VPN (synonyms/aliasing), requiring hardware or OS page-coloring fixes.
- **Common Trap:** Thinking TLB lookup and L1 cache lookup must always happen sequentially.
</details>

<details>
<summary>7. [Basic] Why are TLBs typically small (64–2,048 entries) compared to L3 caches (megabytes)?</summary>

- **Concise Answer (2–5 sentences):** L1 TLBs must be searched in ~1 CPU cycle on every memory instruction, requiring **fully associative** (or high-associativity) Content-Addressable Memory (CAM) that compares the VPN against all entries simultaneously. CAM circuits consume high power, silicon area, and heat, limiting L1 TLBs to ~64–128 entries.
- **Go Deeper:** To bridge the gap, CPUs add a larger, slightly slower set-associative L2 TLB (1,024–2,048 entries) before falling back to a RAM page walk.
- **Likely Follow-Up:** *What replacement policy does a TLB use when full?* Typically hardware pseudo-LRU or FIFO/random.
- **Common Trap:** Thinking TLB size is limited by RAM cost rather than CAM power/latency physics.
</details>

<details>
<summary>8. [Intermediate] If TLB hit ratio is 98%, TLB time is 2 ns, and memory time is 100 ns (1-level page table), what is the percentage slowdown compared to no paging?</summary>

- **Concise Answer (2–5 sentences):** $\text{EAT} = 0.98(2 + 100) + 0.02(2 + 200) = 0.98(102) + 0.02(202) = 99.96 + 4.04 = 104.0\text{ ns}$. Compared to $100\text{ ns}$ raw memory access, the slowdown is only **4%**.
- **Go Deeper:** Without the TLB ($\alpha = 0$), EAT would be $200\text{ ns}$ (a 100% slowdown).
- **Likely Follow-Up:** *What if it's a 4-level page table with the same 98% hit ratio?* $\text{EAT} = 0.98(102) + 0.02(2 + 500) = 99.96 + 10.04 = 110.0\text{ ns}$ (only 10% slowdown).
- **Common Trap:** Dropping the `t_TLB` term on misses.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Compute the Effective Access Time (EAT) for a **2-level page table** where TLB lookup is `15 ns`, RAM access is `120 ns`, and TLB hit ratio is `92%`.

<details>
<summary>Solution</summary>

- Hit (0.92): $15 + 120 = 135\text{ ns}$.
- Miss (0.08): $15 + 2(120) + 120 = 15 + 360 = 375\text{ ns}$.
- $\text{EAT} = 0.92(135) + 0.08(375) = 124.2 + 30.0 = \mathbf{154.2\text{ ns}}$.

</details>

**Problem 2:** A CPU has a 64-entry TLB and uses 4 KB pages. What is its TLB Reach? If we switch to 2 MB huge pages, what is the new TLB Reach?

<details>
<summary>Solution</summary>

- With 4 KB pages: $64 \times 4\text{ KB} = \mathbf{256\text{ KB}}$.
- With 2 MB pages: $64 \times 2\text{ MB} = \mathbf{128\text{ MB}}$.

</details>

## 14. Further Reading
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Section: Translation Look-Aside Buffer)
- Arpaci-Dusseau — *OSTEP*, Paging: Faster Translations (TLBs): https://pages.cs.wisc.edu/~remzi/OSTEP/vm-tlbs.pdf

---
**Navigation:** [Previous: Multilevel, Hashed & Inverted Page Tables](./03-multilevel-hashed-and-inverted-page-tables.md) | [Module Index](./README.md) | [Next: Segmentation](./05-segmentation.md)
