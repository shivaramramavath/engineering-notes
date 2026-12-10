# Virtual Memory & Demand Paging

> **Summary:** Virtual memory decouples a process's logical address space from physical RAM by loading pages lazily on demand—where a page fault is NOT an error, but the normal OS mechanism that brings a needed page into RAM.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Segmentation](./05-segmentation.md) |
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
**Virtual memory** is an abstraction that gives every process the illusion of a huge, private, contiguous memory space (e.g., 256 TB on x86-64) that can exceed physical RAM, backed by secondary storage (SSD/HDD/swap).

**Demand paging** is the primary implementation of virtual memory: pages are **not** loaded into physical RAM when a program starts; instead, a page is loaded **only when the program first accesses it**. When the CPU accesses a page whose PTE has `Present = 0`, the MMU raises a **page fault**—which is **NOT an error**, but a normal hardware trap that asks the OS to allocate a frame, load the page (from disk, swap, or zero-fill), update the PTE to `Present = 1`, and **restart** the interrupted instruction.

## 2. Why It Exists
Programs rarely touch all of their code and data at once (error-handling paths, unused features, large sparse arrays). Loading an entire 500 MB binary into RAM at `exec()` wastes memory and startup time. Demand paging speeds up process launch, increases multiprogramming degree (more processes fit in RAM simultaneously), and allows programs larger than physical RAM to run.

## 3. Intuition & Analogy
Imagine studying a 1,000-page reference manual at a small desk (**RAM**) that only holds 20 open sheets at a time, while the full binder sits on a nearby bookshelf (**Disk/Swap**):
- You don't carry all 1,000 sheets to the desk before starting.
- Whenever you need Page 342 and it's not on the desk, you pause (**page fault — NOT an error!**), fetch Page 342 from the bookshelf (putting an unused sheet back if the desk is full), and resume reading the exact same sentence.

## 4. How It Works

```mermaid
flowchart TD
    A["1. CPU references virtual address"] --> B["2. MMU checks TLB / PTE"]
    B --> C{"Present bit == 1?"}
    C -- "Yes" --> D["Normal RAM access (fast)"]
    C -- "No (Page Fault Trap)" --> E["3. OS checks VMA:<br/>Is address legally mapped?"]
    E -- "No" --> F["Invalid reference!<br/>Send SIGSEGV (Actual Error)"]
    E -- "Yes" --> G["4. Find free physical frame<br/>(or evict a victim page)"]
    G --> H["5. Load page from disk/swap<br/>(or zero-fill anonymous page)"]
    H --> I["6. Update PTE: PFN, Present=1"]
    I --> J["7. Restart exact instruction"]
```

**Three Types of Page Faults:**
1. **Minor (Soft) Page Fault:** The page is *already* in physical RAM (e.g., in the OS page cache, shared library, or newly allocated zero-filled page), or needs a Copy-on-Write split; the OS just updates the PTE with **zero disk I/O**.
2. **Major (Hard) Page Fault:** The page is **not** in RAM and must be read from disk (executable binary, `mmap` file, or swap space)—takes milliseconds on HDD or tens/hundreds of microseconds on NVMe SSD.
3. **Invalid Page Fault (Segmentation Fault):** The virtual address is unmapped or violates R/W/X permissions $\implies$ OS sends `SIGSEGV` and terminates the process.

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Virtual Memory** | Separation of logical user memory from physical RAM, backed by disk/swap. |
| **Demand Paging** | Loading a page into a physical frame only when it is first referenced. |
| **Page Fault** | Hardware trap raised when accessing a page with `Present = 0`. **Not an error** for valid mappings! |
| **Minor Page Fault** | Page fault resolved without disk I/O (e.g., page already in RAM cache, or anonymous zero-fill). |
| **Major Page Fault** | Page fault requiring slow disk/SSD I/O to read the page into RAM. |
| **Pure Demand Paging** | Starting a process with **zero** pages in RAM, faulting in every page on first touch. |
| **Page-Fault Service Time ($S$)** | Total time to trap, find frame, (optionally) write dirty victim, read page from disk, update PTE, and restart instruction. |

## 6. Worked Example / Numerical
*(Verified via `E:\Learning\cs-scratch\verify_os_numericals.py`)*

**Demand Paging Effective Access Time (EAT):**
Let $ma$ = memory access time, $p$ = page-fault probability ($0 \le p \le 1$), and $S$ = page-fault service time.
$$\text{EAT} = (1 - p) \cdot ma + p \cdot S$$

**Numerical:** Suppose $ma = 200\text{ ns}$ and $S = 8\text{ ms} = 8,000,000\text{ ns}$.
1. **If $p = 0.000001$ (1 fault per 1,000,000 accesses):**
   $$\text{EAT} = (1 - 10^{-6})(200) + 10^{-6}(8,000,000) \approx 200 + 8 = \mathbf{208\text{ ns}}\text{ (4\% slowdown)}$$
2. **What is the maximum page-fault rate $p$ to keep performance degradation $\le 10\%$?**
   - Target: $\text{EAT} \le 1.10 \times 200 = 220\text{ ns}$.
   - $(1 - p)(200) + p(8,000,000) \le 220 \implies p(7,999,800) \le 20$.
   - $p \le \frac{20}{7,999,800} \approx \mathbf{0.0000025}$ (**less than 1 page fault in ~400,000 memory accesses**!).
   - *Key takeaway:* Because disk/SSD I/O is $10,000\times$–$40,000\times$ slower than RAM, $p$ must be kept tiny!

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Fast process startup (`exec()` maps metadata without reading the whole file).
  - Higher multiprogramming degree; processes can exceed physical RAM size.
  - Zero-fill-on-demand (`calloc` / `brk`) avoids allocating RAM for unused heap arrays.
- **Disadvantages / Trade-Offs:**
  - Major page faults cause huge latency spikes (microseconds to milliseconds).
  - Requires hardware support to **restart** any interrupted instruction cleanly (even multi-word string moves or auto-increment instructions).
  - Overcommitting virtual memory can trigger the **OOM Killer** if physical RAM + swap is exhausted.

## 8. Comparison Table

| Fault Type | In RAM Already? | Disk I/O Required? | Typical Latency | Outcome |
| :--- | :---: | :---: | :--- | :--- |
| **Minor Page Fault** | Yes (or zero-page) | **No** | ~1–10 µs | PTE updated, instruction restarts |
| **Major Page Fault** | No (on disk/swap) | **Yes** | ~50 µs (NVMe) – 10 ms (HDD) | Page read from disk, PTE updated |
| **Invalid Reference (`SIGSEGV`)** | N/A | No | Trap | Process terminated (`SIGSEGV`) |

## 9. Real-World Usage
- **Linux `malloc` / `calloc`:** Calling `malloc(1 GB)` only reserves virtual address space (`VMA`); physical RAM frames are allocated lazily one 4 KB page at a time via **minor page faults** as your program writes to the buffer!
- **Observing Faults in Linux:** `ps -eo pid,minflt,majflt,comm` or `/usr/bin/time -v` reports **minor** vs. **major** page faults for any process.
- **Swap & `zram`:** Desktop/mobile OSes (Android/ChromeOS/Linux) often use compressed RAM swap (`zram`) so evicted pages are compressed in RAM rather than hitting slow flash storage.

## 10. Common Misconceptions
- **Misconception:** *"A page fault is an error / crash."*
  - **Correction:** A **page fault is NOT an error**! Every healthy process triggers thousands of minor (and some major) page faults during normal startup and execution. Only an *invalid* address or permission violation causes a crash (`SIGSEGV`).
- **Misconception:** *"Calling `malloc(100 MB)` immediately consumes 100 MB of physical RAM."*
  - **Correction:** Because of demand paging, `malloc` only consumes virtual address space until those pages are actually touched (written/read).

## 11. Quick Revision
- **Virtual memory** separates logical address space from physical RAM.
- **Demand paging** loads pages lazily on first access.
- **A page fault is NOT an error:** it is a normal hardware trap handled by the OS to load a missing valid page and restart the instruction.
- **Minor fault** = no disk I/O; **Major fault** = disk/swap I/O; **Invalid fault** = `SIGSEGV`.
- **EAT:** $(1 - p)\cdot ma + p \cdot S$; because $S \gg ma$, $p$ must be $< 10^{-5}$ to avoid severe slowdown.
- **1-Minute Spoken Interview Answer:** *"Virtual memory lets processes use a large, isolated address space independent of physical RAM size, and demand paging implements it by loading pages lazily only when first accessed. Crucially, a page fault is not an error—it's a normal hardware trap when a valid page has its Present bit set to zero. The OS handles it by finding a free frame, loading the page from disk or zero-filling it, updating the page table, and restarting the exact instruction. Minor faults require no disk I/O, major faults hit disk or swap, and only illegal addresses trigger a segmentation fault. Because disk I/O is orders of magnitude slower than RAM, Effective Access Time requires keeping the page-fault rate tiny."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Is a page fault an error? Explain what happens when one occurs.</summary>

- **Concise Answer (2–5 sentences):** No, a page fault is **not** an error—it is a normal, expected hardware trap in demand-paged virtual memory. When a process accesses a valid virtual page whose PTE has `Present = 0`, the MMU traps to the OS, which verifies the address is legal, allocates a physical frame, loads the page from disk (or zero-fills it), sets `Present = 1`, and restarts the instruction.
- **Go Deeper:** Only if the OS checks its virtual memory area (VMA) table and sees the address is unmapped or violates R/W/X permissions does it treat the trap as an error and send `SIGSEGV`.
- **Likely Follow-Up:** *What is the difference between a minor and a major page fault?* Minor faults are resolved without disk I/O (e.g., zero-fill or page already in OS page cache); major faults require reading from disk/swap.
- **Common Trap:** Calling every page fault a crash or error.
</details>

<details>
<summary>2. [Basic] If a C program calls `malloc(100 * 1024 * 1024)` (100 MB) and exits without writing to it, how much physical RAM did it use?</summary>

- **Concise Answer (2–5 sentences):** Virtually zero physical RAM (just a few bytes for kernel VMA metadata). Under demand paging, `malloc` (via `mmap`/`brk`) only reserves 100 MB of *virtual* address space; physical RAM frames are allocated lazily via minor page faults only when pages are actually touched.
- **Go Deeper:** On Linux, if you *read* untouched zero-initialized `mmap` pages, Linux can even map all of them to a single shared read-only physical **Zero Page** until you *write* to them!
- **Likely Follow-Up:** *What happens if you allocate more virtual memory across processes than physical RAM + swap?* This is **memory overcommit**; if processes actually touch all that memory, the Linux **OOM Killer** terminates a process to reclaim RAM.
- **Common Trap:** Thinking `malloc` immediately zeroes and allocates 100 MB of physical frames.
</details>

<details>
<summary>3. [Intermediate] Why must the CPU be able to restart the exact instruction that caused a page fault?</summary>

- **Concise Answer (2–5 sentences):** Because the page fault happened *in the middle* of executing an instruction (e.g., a `LOAD` or `ADD [rax], 1` whose operand wasn't in RAM yet). Once the OS brings the page into RAM, the CPU re-executes that instruction from the beginning so the program sees seamless execution.
- **Go Deeper:** Complex CISC instructions (like x86 `REP MOVSB` or old VAX auto-increment addressing) that modify registers before faulting must either save intermediate state or undo register side effects so restarting doesn't double-increment.
- **Likely Follow-Up:** *What if the instruction itself spans two pages (e.g., 2 bytes on Page 1, 2 bytes on Page 2) and Page 2 faults?* The CPU restarts the entire instruction fetch once Page 2 is loaded.
- **Common Trap:** Thinking execution resumes at the *next* instruction after a page fault (that would skip the memory access!).
</details>

<details>
<summary>4. [Intermediate] Compute the Effective Access Time (EAT) if memory access time is `100 ns`, page-fault service time is `5 ms`, and 1 in 500,000 accesses causes a page fault.</summary>

- **Concise Answer (2–5 sentences):** $p = 1 / 500,000 = 2 \times 10^{-6}$, $ma = 100\text{ ns}$, $S = 5\text{ ms} = 5,000,000\text{ ns}$. $\text{EAT} = (1 - 2\times 10^{-6})(100) + (2\times 10^{-6})(5,000,000) \approx 100 + 10 = \mathbf{110\text{ ns}}$ (a 10% slowdown).
- **Go Deeper:** Notice how even a tiny $p = 0.0002\%$ adds 10% overhead! If $p$ rises to $0.1\%$ ($10^{-3}$), EAT explodes to $5,100\text{ ns}$ (a 51× slowdown).
- **Likely Follow-Up:** *How does an SSD vs. HDD change this calculation?* An NVMe SSD cuts $S$ from ~8 ms to ~50–100 µs (roughly 100× faster), tolerating a higher fault rate before thrashing, though still 500× slower than RAM.
- **Common Trap:** Mixing nanoseconds and milliseconds without converting units!
</details>

<details>
<summary>5. [Intermediate] What is the difference between swapping and paging?</summary>

- **Concise Answer (2–5 sentences):** Historically, **swapping** meant moving an *entire* process out of RAM to disk and back, whereas **paging** moves individual fixed-size 4 KB pages between RAM and disk on demand. Today, people often casually say "swap space" to mean the disk partition/file where the OS pages out individual anonymous pages.
- **Go Deeper:** Modern Linux/Windows rarely swap out entire processes at once; instead, the page-out daemon (`kswapd`) evicts individual cold pages.
- **Likely Follow-Up:** *Which pages need to be written to swap space when evicted?* Only **dirty anonymous** pages (heap/stack); clean file-backed pages (like code) can simply be discarded and re-read from their original file later.
- **Common Trap:** Thinking modern Linux copies whole processes to swap.
</details>

<details>
<summary>6. [Basic] What is "Pure Demand Paging"?</summary>

- **Concise Answer (2–5 sentences):** Pure demand paging starts a process with **zero** pages loaded in RAM: the OS sets `PC` to the entry point, and the very first instruction immediately triggers a page fault to load the first code page, followed by faults for the stack and data as needed.
- **Go Deeper:** In practice, OSes optimize slightly with **prepaging** (prefetching a few sequential pages around the faulted page) to amortize disk seek/read latency.
- **Likely Follow-Up:** *What is the risk of aggressive prepaging?* Wasting RAM and I/O bandwidth loading pages the process never uses.
- **Common Trap:** Confusing pure demand paging with preloading the whole binary.
</details>

<details>
<summary>7. [Advanced] Why do real-time systems (e.g., avionics, high-frequency trading) often disable demand paging / swapping using `mlockall()`?</summary>

- **Concise Answer (2–5 sentences):** Demand paging introduces unpredictable latency spikes (microseconds to milliseconds) whenever a major page fault occurs. Real-time and ultra-low-latency systems use `mlock()` / `mlockall(MCL_CURRENT | MCL_FUTURE)` to fault in and **pin** all pages in physical RAM upfront so the OS can never evict them or stall a critical thread on disk I/O.
- **Go Deeper:** Pinning memory also protects sensitive cryptographic keys from ever being written unencrypted to a disk swap file.
- **Likely Follow-Up:** *Can any unprivileged user `mlock` unlimited RAM?* No—Linux enforces `RLIMIT_MEMLOCK` so a user process cannot pin all physical RAM and starve the OS.
- **Common Trap:** Ignoring latency predictability (tail latency) when discussing demand paging.
</details>

<details>
<summary>8. [Intermediate] Why is it cheaper to evict a clean page than a dirty page during a page fault?</summary>

- **Concise Answer (2–5 sentences):** A **clean** page (`Dirty = 0`) is identical to its copy on disk (or swap), so the OS can simply discard it and overwrite its frame immediately (1 disk I/O total to read the new page). A **dirty** page (`Dirty = 1`) has been modified in RAM, so the OS must first write it out to disk/swap before reading the new page (2 disk I/Os total).
- **Go Deeper:** That's why OSes run background writeback threads (`flush` / `kswapd`) to asynchronously clean dirty pages before memory pressure hits.
- **Likely Follow-Up:** *How does the OS know if a page is dirty?* The MMU hardware automatically sets the `Dirty` bit in the PTE on the first write to that page.
- **Common Trap:** Assuming every page eviction requires writing to disk.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Memory access time is `150 ns`, and page-fault service time is `6 ms`. If we want Effective Access Time to be at most `210 ns`, what is the maximum acceptable page-fault rate $p$?

<details>
<summary>Solution</summary>

- Convert $S = 6\text{ ms} = 6,000,000\text{ ns}$.
- $\text{EAT} = (1 - p)(150) + p(6,000,000) \le 210$.
- $150 + p(6,000,000 - 150) \le 210 \implies p(5,999,850) \le 60$.
- $p \le \frac{60}{5,999,850} \approx \mathbf{1.000025 \times 10^{-5}}$ (at most **1 fault per 100,000 accesses**).

</details>

**Problem 2:** A process experiences 1,200 minor page faults and 3 major page faults during execution. How many times did it have to read a page from disk?

<details>
<summary>Solution</summary>

- **3 times.** Minor page faults require zero disk I/O; only the 3 major page faults read from disk.

</details>

## 14. Further Reading
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Chapter: Virtual Memory — Demand Paging)
- Arpaci-Dusseau — *OSTEP*, Beyond Physical Memory: Mechanisms: https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys.pdf
- Linux `mlock(2)` man page: https://man7.org/linux/man-pages/man2/mlock.2.html

---
**Navigation:** [Previous: Segmentation](./05-segmentation.md) | [Module Index](./README.md) | [Next: Page Replacement](./07-page-replacement.md)
