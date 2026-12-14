# Parallelism and Multicore Architecture

> **Summary:** Modern processors scale performance through instruction-level, data-level (SIMD), and thread-level (multicore) parallelism, relying on hardware cache coherence protocols like MESI to keep private caches consistent—while avoiding performance traps like false sharing.

| Attribute | Details |
| :--- | :--- |
| **Subject** | COA |
| **Level** | Advanced |
| **Prerequisites** | [Performance Metrics and Amdahl's Law](./10-performance-metrics-and-amdahl.md), [Memory Hierarchy and Cache](./07-memory-hierarchy-and-cache.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 30–40 min |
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
- **Flynn's Taxonomy:** Classifies architectures by instruction and data streams: **SISD** (single-core scalar), **SIMD** (vector/AVX/GPU), **MISD** (rare/fault-tolerant), and **MIMD** (multicore CPUs, clusters).
- **Multicore & Cache Coherence:** Multiple independent cores sharing main memory, each with private L1/L2 caches kept consistent by a hardware coherence protocol such as **MESI** (**M**odified, **E**xclusive, **S**hared, **I**nvalid).
- **False Sharing:** A severe performance degradation when two cores modify *different* variables that happen to reside on the **same 64-byte cache line**, causing constant coherence invalidations.

## 2. Why It Exists
Around 2004, **Dennard Scaling** (the rule that shrinking transistors kept power density constant) broke down, hitting a thermal **Power Wall** around 4 GHz. Architects could no longer crank clock speeds higher, so they spent the growing transistor budget on **multiple cores (MIMD)**, **wide vector units (SIMD)**, and **Simultaneous Multithreading (SMT / Hyper-Threading)** to keep scaling throughput.

## 3. Intuition & Analogy
- **MESI Cache Coherence = Shared Whiteboard with Sticky Notes:**
  - **Invalid:** Your sticky note is crossed out—check the main whiteboard or another desk before reading.
  - **Shared:** Multiple people copied the same number onto their sticky notes (read-only); anyone can read, nobody can write without yelling "invalidate!" first.
  - **Exclusive:** Only you have a clean copy; you can silently upgrade it to **Modified** if you edit it.
  - **Modified:** Only you have the edited value; if someone else wants to read it, you must first write it back / share it and downgrade to **Shared**.
- **False Sharing:** Two chefs writing two *separate* recipes on the *same* index card—even though they don't care about each other's recipe, they have to keep snatching the card back and forth!

## 4. How It Works
```mermaid
stateDiagram-v2
    [*] --> Invalid
    Invalid --> Exclusive: "PrRd (No other cache has it)"
    Invalid --> Shared: "PrRd (Another cache has it)"
    Invalid --> Modified: "PrWr (Read-For-Ownership)"
    Exclusive --> Modified: "PrWr (Silent upgrade!)"
    Exclusive --> Shared: "BusRd (Another core reads)"
    Shared --> Modified: "PrWr (Send BusUpgr/Invalidate)"
    Shared --> Invalid: "BusRdX / BusUpgr (Remote write)"
    Modified --> Shared: "BusRd (Flush dirty line)"
    Modified --> Invalid: "BusRdX (Flush & Invalidate)"
```

### Parallelism Levels
1. **ILP (Instruction-Level):** Pipelining, Superscalar (4–8 wide), Out-of-Order execution.
2. **DLP (Data-Level — SIMD):** One instruction operates on 4–16 packed values simultaneously (`AVX2`, `AVX-512`, `ARM NEON`).
3. **TLP (Thread-Level — SMT & Multicore):**
   - **SMT (Hyper-Threading):** One physical core duplicates architectural state (PC, registers) for 2 hardware threads, sharing ALUs and L1/L2 caches to hide pipeline/memory stalls.
   - **Multicore (CMP):** Separate physical cores on one die, sharing L3 cache and DRAM.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Flynn's Taxonomy** | Classification into SISD, SIMD, MISD, MIMD based on instruction and data stream multiplicity. |
| **MESI Protocol** | 4-state snooping/directory cache coherence protocol (**M**odified, **E**xclusive, **S**hared, **I**nvalid). |
| **Snooping vs. Directory** | Snooping broadcasts coherence requests on a shared bus (small core count); Directory tracks sharers in a table (scales to 64–128+ cores). |
| **False Sharing** | Coherence ping-pong caused by two threads writing independent variables within the same 64-byte cache line. |
| **SMT (Hyper-Threading)** | Running 2+ hardware threads on one physical core to utilize idle execution ports during stalls. |
| **NUMA** | Non-Uniform Memory Access; multi-socket servers where accessing local-socket DRAM is faster than remote-socket DRAM. |
| **Memory Consistency Model** | Rules defining the legal visibility order of loads/stores across cores (Sequential Consistency vs. x86 TSO vs. ARM Weak Ordering). |

## 6. Worked Example / Numerical

### Example: False Sharing Cost vs. Cache-Line Padding
Suppose 2 threads on 2 cores each increment their own counter $10^8$ times:
```text
struct Counters {
    long long a; // Core 0 writes
    long long b; // Core 1 writes (same 64-byte cache line!)
};
```
- **Without padding (False Sharing):**
  - `a` and `b` sit in the same 64-byte cache line. Every write by Core 0 invalidates Core 1's cache line (`M -> I`), and Core 1's next write must fetch the dirty line across the L3/interconnect (~40–80 ns per bounce!).
  - $10^8 \text{ bounces} \times 50\text{ ns} \approx \mathbf{5.0\text{ seconds}}$ of pure coherence stalls!
- **With padding (`alignas(64)`):**
  ```text
  struct PaddedCounters {
      alignas(64) long long a; // Cache line 0
      alignas(64) long long b; // Cache line 1
  };
  ```
  - Each core holds its own cache line in **Modified (M)** state permanently (0 coherence misses).
  - At 3 GHz, $10^8$ local L1 increments take $\sim \mathbf{0.03\text{–}0.05\text{ seconds}}$ — a **$100\times$ speedup**!

## 7. Advantages, Disadvantages & Trade-Offs
- **SMT (Hyper-Threading):**
  - *Pros:* +15–30% throughput for only ~5% extra die area (when one thread stalls on DRAM, the other uses the ALUs).
  - *Cons:* Threads contend for L1/L2 cache, BTB, and execution ports; can slightly hurt single-thread latency or create side-channel risks.
- **Snooping vs. Directory Coherence:**
  - *Snooping:* Simple, low latency for 2–8 cores, but broadcast traffic scales $O(N^2)$ with cores.
  - *Directory:* Point-to-point invalidations scale to 64–256+ cores, at the cost of directory storage overhead and extra hop latency.

## 8. Comparison Table
| Dimension | SISD | SIMD (AVX / GPU) | MIMD (Multicore) |
| :--- | :--- | :--- | :--- |
| **Instruction Streams** | 1 | 1 | Many (independent PCs) |
| **Data Streams** | 1 | Many (vector lanes) | Many |
| **Control Flow** | Scalar branches | Lockstep (masking on divergence) | Independent branches per core |
| **Best For** | Serial control logic | Matrix math, ML, graphics, video | Web servers, OS kernels, databases |

## 9. Real-World Usage
- **High-Performance Concurrency (`alignas(64)` / `@Contended`):** C++17 `std::hardware_destructive_interference_size`, Rust `crossbeam::CachePadded`, and Java's `@Contended` pad hot per-thread counters/ring-buffer pointers to prevent false sharing.
- **NUMA-Aware Databases & Allocators:** Systems like PostgreSQL, Redis, and JVM pin threads to NUMA nodes (`numactl`) and allocate memory locally to avoid 2x cross-socket latency.
- **GPUs vs. CPUs:** GPUs combine **SIMT** (32-thread warps) with massive **MIMD** streaming multiprocessors to deliver teraflops of throughput on parallel workloads.

## 10. Common Misconceptions
1. **"Cache coherence guarantees my multithreaded code is thread-safe without locks or atomics."** False! Cache coherence only ensures *all cores eventually see the same value for a single memory location*. Read-modify-write (`x++`) still races without atomic instructions (`LOCK XADD` / `LDXR+STXR`), and reordering still requires memory barriers (`std::atomic` / `acquire-release`).
2. **"Hyper-Threading (2 SMT threads) doubles CPU performance."** False—two SMT threads still share one set of execution units and L1 cache, typically yielding **15–30%** extra throughput (and sometimes 0% on dense vector/cache-bound loops).
3. **"False sharing only happens if two threads access the *same* variable."** False—false sharing specifically happens when two threads access *different* variables that share the *same* 64-byte cache line.

## 11. Quick Revision
- **Dennard Scaling ended** $\implies$ Power Wall $\implies$ shift from GHz scaling to Multicore + SIMD.
- **Flynn's Taxonomy:** SISD (scalar), SIMD (vector), MISD (rare), MIMD (multicore).
- **MESI states:** Modified (dirty, sole copy), Exclusive (clean, sole copy), Shared (clean, multiple copies), Invalid (stale).
- **False Sharing:** Fix with 64-byte alignment/padding (`alignas(64)`).
- **Coherence $\neq$ Consistency:** Coherence = order on *one* address; Consistency = visible order across *multiple* addresses.
- **1-Minute Spoken Interview Answer:** "When Dennard scaling ended around 4 GHz, CPUs shifted from clock-speed scaling to multicore MIMD and SIMD vector parallelism. To keep private L1/L2 caches consistent across cores, hardware runs a coherence protocol like MESI—tracking lines as Modified, Exclusive, Shared, or Invalid—which can cause 'false sharing' if two cores write different variables on the same 64-byte cache line. Finally, while cache coherence keeps single addresses consistent, programmers still need atomics and memory barriers to control cross-core instruction reordering under weak memory consistency models."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain Flynn's Taxonomy with one real-world example of each.</summary>

- **Concise Answer:** Flynn's Taxonomy classifies computers by instruction and data streams: **SISD** (single-core scalar CPU), **SIMD** (x86 AVX-512 or GPU vector unit), **MISD** (rare—redundant fault-tolerant flight computers), and **MIMD** (modern multicore CPUs and distributed clusters).
- **Go Deeper:** Modern processors are actually hybrids: a 16-core Intel/AMD CPU is **MIMD** across cores, and each core contains **SIMD** AVX vector units!
- **Likely Follow-Up:** Where do GPUs fit? *Answer:* GPUs use **SIMT** (Single Instruction, Multiple Threads), a hybrid of SIMD and MIMD.
- **Common Trap:** Saying modern multicore CPUs are SISD.
</details>

<details>
<summary>2. [Basic] Walk through the four states of the MESI cache coherence protocol.</summary>

- **Concise Answer:** **M (Modified):** only this cache has it, and it's dirty (differs from RAM). **E (Exclusive):** only this cache has it, and it's clean. **S (Shared):** multiple caches may have clean copies. **I (Invalid):** entry is stale/empty.
- **Go Deeper:** The **E** state is a key optimization over basic MSI: if a single-threaded program reads a variable (`I -> E`) and then writes to it (`E -> M`), it upgrades silently without broadcasting an invalidation on the bus!
- **Likely Follow-Up:** What is **MOESI** (used by AMD)? *Answer:* Adds **O (Owned)**—a dirty line can be shared directly with other caches without writing it back to DRAM first.
- **Common Trap:** Thinking a core in **S** state can write to its local cache line without broadcasting an invalidation first.
</details>

<details>
<summary>3. [Basic] What is False Sharing and how do you fix it?</summary>

- **Concise Answer:** False sharing occurs when two threads on different cores modify independent variables that happen to sit on the same 64-byte cache line, causing hardware coherence to bounce ownership back and forth (`M <-> I`) and destroy performance. Fix it by padding/aligning each thread's variable to 64 bytes (`alignas(64)`) or using thread-local accumulators.
- **Go Deeper:** Common victims: arrays of per-thread counters (`counts[tid]++`), adjacent producer/consumer indices (`head`, `tail`) in a lock-free ring buffer.
- **Likely Follow-Up:** How do you detect false sharing in production? *Answer:* Linux `perf c2c` (cache-to-cache) detects contended HITM (Hit Modified) cache lines.
- **Common Trap:** Confusing *false sharing* (independent variables, same cache line) with *true sharing* (both threads intentionally updating the same variable).
</details>

<details>
<summary>4. [Intermediate] What is the difference between Simultaneous Multithreading (SMT / Hyper-Threading) and true Multicore?</summary>

- **Concise Answer:** Multicore places independent physical cores (separate ALUs, L1/L2 caches) on one die, whereas SMT duplicates only the architectural state (PC, registers) on *one* physical core so two threads can share its ALUs and caches simultaneously.
- **Go Deeper:** When Thread 0 stalls on an L3/DRAM cache miss, Thread 1 keeps the ALUs busy—yielding ~15–30% extra throughput at minimal silicon cost, unlike a full second core (~100% throughput at ~100% core area).
- **Likely Follow-Up:** Why do some latency-sensitive HFT or HPC workloads disable Hyper-Threading? *Answer:* To eliminate L1/L2 cache thrashing and execution-port contention between sibling threads.
- **Common Trap:** Treating 8 cores / 16 threads as equivalent to 16 physical cores.
</details>

<details>
<summary>5. [Intermediate] Compare Snooping-based vs. Directory-based cache coherence.</summary>

- **Concise Answer:** In **Snooping**, every core's cache broadcasts coherence requests to all other cores over a shared bus (low latency, simple, but $O(N^2)$ traffic). In **Directory-based** coherence, a central/distributed directory tracks which cores hold each line and sends targeted point-to-point invalidations (scales to 64–256+ cores).
- **Go Deeper:** Snooping hits a bandwidth wall beyond ~8–16 cores; modern server CPUs (Intel Xeon mesh, AMD EPYC) use directory-based coherence (often combined with an inclusive snoop filter).
- **Likely Follow-Up:** What is a Snoop Filter? *Answer:* A tag-only directory in the L3/LLC that tracks which private L1/L2 caches hold a line, avoiding unnecessary snoops.
- **Common Trap:** Claiming snooping scales indefinitely.
</details>

<details>
<summary>6. [Intermediate] Distinguish Cache Coherence from Memory Consistency.</summary>

- **Concise Answer:** **Cache Coherence** defines what values can be returned by a read to a *single* memory address across cores; **Memory Consistency** defines the global ordering rules for reads and writes across *multiple* different memory addresses.
- **Go Deeper:** Even with 100% coherent MESI caches, a core's **Store Buffer** can let a younger `LOAD B` execute before an older `STORE A` becomes visible to other cores! Under **x86 TSO**, Store-Load can reorder; under **ARM/RISC-V Weak Ordering**, almost any pair can reorder without explicit memory barriers (`DMB`/`FENCE`).
- **Likely Follow-Up:** Why do CPUs use Store Buffers if they weaken memory ordering? *Answer:* To avoid stalling the core while waiting for cache-line ownership (`RFO`) on every store.
- **Common Trap:** Thinking MESI automatically gives Sequential Consistency.
</details>

<details>
<summary>7. [Advanced] What is NUMA (Non-Uniform Memory Access) and how does it impact multicore performance?</summary>

- **Concise Answer:** In multi-socket or chiplet servers, each CPU socket/die has its own local DRAM controller; accessing local DRAM is fast (~70 ns), while accessing DRAM attached to a remote socket traverses an inter-socket link (~130+ ns, lower bandwidth).
- **Go Deeper:** Under Linux's default "first-touch" policy, a physical page is allocated on the NUMA node of whichever thread writes to it *first*. If Thread 0 initializes a 10 GB array and Threads 1–31 on another socket read it, all remote reads suffer NUMA penalties.
- **Likely Follow-Up:** How do you mitigate NUMA bottlenecks? *Answer:* Parallelize initialization (first-touch on local nodes), pin threads (`numactl --cpunodebind --membind`), or interleave read-only shared tables across nodes.
- **Common Trap:** Assuming all RAM addresses have identical latency on a 2-socket server.
</details>

<details>
<summary>8. [Advanced] How do hardware atomic instructions (CAS / `LOCK CMPXCHG` or LL/SC) work with MESI?</summary>

- **Concise Answer:** An atomic Read-Modify-Write acquires the target cache line in **Exclusive/Modified** state (via Read-For-Ownership) and prevents other cores from snooping/stealing the line until the atomic update completes—avoiding a global bus lock as long as the address is aligned inside one cache line.
- **Go Deeper:** On x86, `LOCK CMPXCHG` uses a *cache lock* (cheap) if aligned, but falls back to a devastating *bus lock* ("split lock") if the operand spans two cache lines! On ARM/RISC-V, **LL/SC** (`LDXR`/`STXR`) monitors the cache line and fails the store if any remote core invalidates it in between.
- **Likely Follow-Up:** What is the ABA problem in CAS? *Answer:* A value changes `A -> B -> A` between a thread's read and its CAS, fooling CAS into succeeding; solved with versioned/tagged pointers.
- **Common Trap:** Thinking `LOCK` on x86 always freezes the entire system memory bus.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Core 0 reads address `X` (not in any cache), then Core 0 writes to `X`, then Core 1 reads `X`. Trace Core 0's MESI state for `X`.
   - **Solution:** `Invalid -> Exclusive` (Core 0 read, sole copy) $\to$ `Modified` (Core 0 silent write upgrade) $\to$ `Shared` (Core 1 reads `X`, Core 0 supplies/flushes dirty data and both hold `S`).
2. **Problem:** A struct has `int32_t counters[8]` updated by 8 threads (`counters[tid]++`). Will false sharing occur?
   - **Solution:** **Yes!** $8 \times 4\text{ bytes} = 32\text{ bytes}$, so all 8 counters sit inside a **single 64-byte cache line**. Every increment invalidates all other 7 cores.
3. **Problem:** A 16-core CPU has 2 SMT threads per core (32 logical CPUs). If SMT adds 25% throughput per core, what is the total throughput relative to 1 single-threaded core (assuming perfect scaling)?
   - **Solution:** $16 \times 1.25 = \mathbf{20\times}$ (not $32\times$).

## 14. Further Reading
- [Hennessy & Patterson — Thread-Level Parallelism & Cache Coherence (Ch. 5)](https://www.elsevier.com/books/computer-architecture/hennessy/978-0-12-811905-1)
- [Paul McKenney — Is Parallel Programming Hard, And, If So, What Can You Do About It? (Memory Barriers & Cache Coherence)](https://mirrors.edge.kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.html)
- [Herb Sutter — Eliminate False Sharing](https://www.aristeia.com/TalkNotes/ACCU2011_CPUCaches.pdf)

---
**Navigation:** [Previous: Performance Metrics and Amdahl's Law](./10-performance-metrics-and-amdahl.md) | [Module Index](./README.md) | [Next: —](#)
