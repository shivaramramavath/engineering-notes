# Multi-Core & Hyper-Threading (SMT)

> **Summary:** Multi-core processors place independent physical execution cores on one die for true parallel execution, while Simultaneous Multithreading (SMT / Hyper-Threading) duplicates architectural register state so one physical core exposes two logical CPUs to hide pipeline stalls.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [User-Level vs. Kernel-Level Threads](./02-user-vs-kernel-threads.md) |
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
- **Multi-Core CPU:** A single processor package containing `N` independent **physical cores**, each with its own ALUs, FPUs, instruction decoder, L1/L2 caches, and execution pipeline—typically sharing a larger L3 cache and memory controller.
- **Simultaneous Multithreading (SMT) / Intel Hyper-Threading (HT):** A hardware feature where **one physical core** maintains **two (or more) sets of architectural registers** (program counters, general-purpose registers, APICs) and presents itself to the OS as **two logical CPUs (hardware threads)** sharing the same physical ALUs, FPUs, and L1/L2 caches.
- **Concurrency vs. Parallelism:**
  - **Concurrency:** Dealing with multiple tasks making interleaved progress (possible on 1 core via time-slicing).
  - **Parallelism:** Executing multiple instructions at the **exact same instant** in hardware (requires multiple cores or SMT execution units).

## 2. Why It Exists
- **Why Multi-Core Exists:** Around 2004, single-core clock speeds hit the **Power Wall** (`P ∝ C * V^2 * f`) and **Instruction-Level Parallelism (ILP) Wall**—pushing clock frequencies past ~4 GHz generated unmanageable heat. Vendors scaled performance by putting multiple slower cores on one chip.
- **Why SMT Exists:** A single thread frequently stalls waiting for slow DRAM loads (cache misses ~200+ cycles) or branch mispredictions, leaving 60–75% of the core's execution units idle. SMT lets a second hardware thread use those idle ALUs/FPUs during the first thread's stalls.

## 3. Intuition & Analogy
- **Multi-Core:** Building **4 separate kitchens** in a restaurant—4 chefs can cook 4 meals completely independently at 100% speed.
- **Hyper-Threading (SMT):** Giving **1 chef two sets of recipe books and two cutting boards (2 register sets)** sharing **one stove and one oven (execution units & L1 cache)**. While Soup A simmers on the stove (L3/RAM cache miss), the chef chops vegetables for Salad B—boosting total output by ~15–30%, *not* 100%!

## 4. How It Works
Hardware resource sharing in a 2-Core CPU with 2-way SMT (exposing 4 Logical CPUs to the OS):

```mermaid
flowchart TB
    subgraph Die["CPU Package (Shared L3 Cache & Memory Controller)"]
        subgraph C0["Physical Core 0"]
            R0["Arch State 0 (Logical CPU 0)"] --> EU0["Shared Core 0: ALUs, FPUs, L1/L2 Cache"]
            R1["Arch State 1 (Logical CPU 1)"] --> EU0
        end
        subgraph C1["Physical Core 1"]
            R2["Arch State 2 (Logical CPU 2)"] --> EU1["Shared Core 1: ALUs, FPUs, L1/L2 Cache"]
            R3["Arch State 3 (Logical CPU 3)"] --> EU1
        end
    end
```

How the OS scheduler (e.g., Linux CFS) treats SMT:
- The OS sees 4 logical CPUs (`cpu0..cpu3`).
- An **SMT-aware scheduler** prefers spreading two runnable threads across **Physical Core 0 (`cpu0`) and Physical Core 1 (`cpu2`)** first, rather than packing both onto `cpu0` and `cpu1` (which would fight over Core 0's ALUs and L1 cache!).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Physical Core** | Complete hardware execution engine with dedicated ALUs, pipelines, and L1/L2 cache. |
| **Logical CPU (vCPU / Hardware Thread)** | An architectural thread context exposed to the OS; 2-way SMT yields `2 * Physical Cores` logical CPUs. |
| **SMT (Simultaneous Multithreading)** | Microarchitectural technique allowing multiple hardware threads to issue instructions into one core's execution units in the same cycle. |
| **Concurrency vs. Parallelism** | Concurrency = structured interleaving of tasks; Parallelism = simultaneous physical execution. |
| **False Sharing** | Cache-coherency ping-pong when two cores modify *different* variables that happen to sit on the *same* 64-byte cache line. |
| **NUMA (Non-Uniform Memory Access)** | Multi-socket server architecture where accessing RAM attached to a remote CPU socket is slower than local RAM. |

## 6. Worked Example / Numerical
**Scenario — Speedup on 8 Physical Cores / 16 Logical CPUs (2-way SMT):**
Suppose a workload has `T_1 = 100 seconds` single-thread runtime, and `10%` of the program is strictly serial (cannot be parallelized), while `90%` is perfectly parallelizable (**Amdahl's Law**):
`Speedup(N) = 1 / ((1 - p) + p / N)`
1. **With `N = 8` Physical Cores (no SMT contention):**
   - `Speedup(8) = 1 / (0.10 + 0.90 / 8) = 1 / (0.10 + 0.1125) = 1 / 0.2125 ≈ 4.71x` -> Time = `21.25 s`.
2. **If you run `16` Threads using SMT (assuming SMT adds `+25%` effective throughput per core, i.e. `N_eff = 8 * 1.25 = 10`):**
   - `Speedup_SMT = 1 / (0.10 + 0.90 / 10) = 1 / (0.10 + 0.09) = 1 / 0.19 ≈ 5.26x` -> Time = `19.0 s`.
3. **Key Takeaway:** Even with 16 logical CPUs, doubling from 8 to 16 threads gives ~10–25% gain (and for heavy AVX/cache-bound loops, SMT can even be *0% or negative* due to L1 cache thrashing!).

## 7. Advantages, Disadvantages & Trade-Offs
- **Multi-Core Pros:** Linear scaling for parallelizable code, strong cache isolation per core (L1/L2).
- **Multi-Core Cons:** Requires thread synchronization, cache coherence overhead (MESI protocol), and Amdahl's Law limits from serial sections.
- **SMT / Hyper-Threading Pros:** +15–30% throughput on stall-heavy/mixed workloads (databases, web servers, compilation) for ~5% extra die area.
- **SMT / Hyper-Threading Cons:**
  - Sibling threads compete for **L1/L2 cache capacity** and **execution ports** (can hurt latency-sensitive or heavy SIMD/HPC tasks).
  - **Side-channel security risk:** Sibling hardware threads share microarchitectural state (L1, branch predictors), enabling Spectre/MDS/L1TF side-channel leaks in untrusted multi-tenant clouds (why some cloud/security workloads disable SMT).

## 8. Comparison Table
| Feature | Multi-Core (e.g., 2 Physical Cores) | Hyper-Threading / SMT (1 Core, 2 Threads) |
| :--- | :--- | :--- |
| **Execution Units (ALUs/FPUs)** | **Dedicated** per core | **Shared** between sibling threads |
| **L1 / L2 Cache** | **Dedicated** per core | **Shared** (halved effective capacity under load) |
| **Architectural Registers** | Dedicated per core | **Duplicated** (one set per logical CPU) |
| **Typical Throughput Gain** | ~`1.8x – 2.0x` (for parallel code) | ~`1.15x – 1.30x` (stall-heavy workloads) |
| **Single-Thread Latency** | Full core speed | Can slightly degrade if sibling thrashes L1 |
| **OS Visibility** | 2 Logical CPUs | 2 Logical CPUs (marked as SMT siblings in topology) |

## 9. Real-World Usage
- **Linux Topology Inspection:** `lscpu` shows `Thread(s) per core: 2`, `Core(s) per socket`, and `CPU(s)` (logical CPUs). `/sys/devices/system/cpu/cpu0/topology/thread_siblings_list` shows which logical CPUs share a physical core.
- **Cloud vCPUs:** On AWS/GCP/Azure, `1 vCPU` on x86 is typically **1 Hyper-Thread (logical CPU)**, not a full physical core (so an `8 vCPU` VM usually has `4` physical cores).
- **Disabling SMT:** HPC clusters and high-security multi-tenant environments sometimes disable SMT (`nosmt` kernel boot parameter) for deterministic cache performance and side-channel mitigation.
- See [Linux](../../../04-devops/linux/README.md) for `lscpu`, `taskset`, and `numactl`.

## 10. Common Misconceptions
1. **"Hyper-Threading doubles your CPU speed (2x cores)."** — **False!** A 4-core/8-thread CPU does *not* equal an 8-core CPU. SMT typically yields **15–30%** extra throughput on stall-heavy workloads, and ~0% (or worse) if one thread already saturates the core's ALUs and L1 cache.
2. **"Concurrency and Parallelism mean the same thing."** — **False!** Concurrency is *composition* (managing multiple tasks that overlap in time—even on 1 core); Parallelism is *simultaneous hardware execution* (2+ tasks running at the exact same instant on multiple cores).
3. **"Adding more threads always speeds up a parallel loop."** — False due to **Amdahl's Law**, lock contention, and **false sharing** across CPU caches.

## 11. Quick Revision
- **Multi-Core:** Multiple independent physical cores on one chip -> true ~2x/core scaling.
- **SMT / Hyper-Threading:** 1 physical core with 2 register sets -> 2 logical CPUs sharing ALUs and L1/L2 cache -> ~15–30% boost by hiding memory stalls.
- **OS Scheduler:** Must be SMT-aware so it schedules across idle *physical* cores before pairing siblings.
- **Amdahl's Law:** Serial fraction `(1 - p)` caps maximum parallel speedup at `1 / (1 - p)`.
- **False Sharing:** Two cores modifying distinct variables on the same 64-byte cache line causes severe cache-coherency stalls.
- **1-Minute Spoken Interview Answer:** "Multi-core processors place multiple independent physical cores—each with its own execution units and L1/L2 caches—on a single chip, enabling true hardware parallelism. Hyper-Threading, or Simultaneous Multithreading (SMT), duplicates only the architectural register state inside a single physical core so the OS sees two logical CPUs sharing the same ALUs and L1/L2 caches. While one hardware thread stalls on a RAM cache miss, the other can use the idle execution units—giving a typical 15 to 30 percent throughput boost rather than 2x. OS schedulers are SMT-aware so they spread work across idle physical cores first, and performance engineers must also watch out for Amdahl's Law and false sharing across 64-byte cache lines."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Concurrency and Parallelism?</summary>

- **Concise Answer (2–5 sentences):** **Concurrency** is about *dealing with* multiple tasks at once by interleaving their execution (which works even on a single CPU core via time-slicing). **Parallelism** is about *doing* multiple tasks at the exact same physical instant, which requires multiple CPU cores (or SIMD/SMT hardware).
- **Go Deeper:** Rob Pike's classic phrasing: "Concurrency is about structure; parallelism is about execution." A single-core OS running an editor and music player is concurrent, not parallel.
- **Likely Follow-Up:** Can a program be concurrent without being parallel? *Answer:* Yes—an `async` event loop on 1 core is concurrent but not parallel.
- **Common Trap:** Using "concurrent" and "parallel" as synonyms.
</details>

<details>
<summary>2. [Basic] How does Hyper-Threading (SMT) work, and why doesn't it double performance?</summary>

- **Concise Answer (2–5 sentences):** Hyper-Threading duplicates the architectural register state (program counter, general registers) on one physical core so it appears as two logical CPUs to the OS, while both hardware threads **share** the core's ALUs, FPUs, and L1/L2 caches. It improves throughput by ~15–30% by utilizing idle execution units during cache misses, not 100%, because both threads still compete for the same compute units and cache.
- **Go Deeper:** If both threads are tight integer/SIMD loops that never miss L1 cache, they contend for the exact same execution ports and can run slower than running serially.
- **Likely Follow-Up:** How should an OS scheduler treat two SMT sibling CPUs? *Answer:* Spread threads onto empty physical cores first before co-scheduling onto an occupied core's SMT sibling.
- **Common Trap:** Treating 8 logical HT CPUs as equivalent to 8 physical cores in capacity planning.
</details>

<details>
<summary>3. [Basic] What is Amdahl's Law, and what does it say about multi-core scaling?</summary>

- **Concise Answer (2–5 sentences):** Amdahl's Law states that the maximum speedup of a program from parallelization is limited by its sequential (non-parallelizable) fraction: `Speedup = 1 / ((1 - p) + p / N)`. Even with infinite CPU cores (`N -> ∞`), if `10%` of the program is serial, maximum speedup is capped at **`1 / 0.10 = 10x`**.
- **Go Deeper:** Serial bottlenecks include single-threaded initialization, global mutexes, and single-writer disk/network bottlenecks.
- **Likely Follow-Up:** What is Gustafson's Law? *Answer:* It observes that in practice, as we get more cores, we often scale *problem size* (work per unit time) rather than keeping problem size fixed.
- **Common Trap:** Assuming adding 64 cores will give 64x speedup regardless of locks or serial code.
</details>

<details>
<summary>4. [Intermediate] What is "False Sharing," and how do you fix it?</summary>

- **Concise Answer (2–5 sentences):** False sharing occurs when two threads on different CPU cores independently modify **different variables** that happen to reside on the **same 64-byte CPU cache line**. Because cache coherence (MESI) operates at cache-line granularity, each write invalidates the other core's cache line, causing massive L1/L2 cache-miss ping-ponging despite zero logical data sharing.
- **Go Deeper:** Common example: an array of per-thread counters `int counts[8];` where each thread increments `counts[tid]`.
- **Likely Follow-Up:** How do you fix false sharing? *Answer:* Pad or align each thread's hot variable to a 64-byte boundary (`alignas(64)` in C++ or padding structs in Go/Java `@Contended`).
- **Common Trap:** Confusing false sharing (performance bug on disjoint variables) with a **data race** (correctness bug on the *same* variable).
</details>

<details>
<summary>5. [Intermediate] Why is an SMT-aware OS scheduler important?</summary>

- **Concise Answer (2–5 sentences):** If a 4-core/8-thread CPU has only 2 runnable threads and a naive scheduler places both on `CPU 0` and `CPU 1` (two SMT siblings of Physical Core 0), they fight over Core 0's ALUs and L1 cache while Cores 1, 2, and 3 sit completely idle. An SMT-aware scheduler (like Linux CFS) checks core topology to pick an idle *physical* core first.
- **Go Deeper:** Similarly, Linux's `sched_mc_power_savings` / energy-aware scheduling balances performance spreading against power-saving core consolidation.
- **Likely Follow-Up:** How can you manually pin a latency-sensitive thread to specific cores in Linux? *Answer:* Using `taskset` or `sched_setaffinity()`.
- **Common Trap:** Assuming all logical CPUs reported by `/proc/cpuinfo` are equal and independent.
</details>

<details>
<summary>6. [Intermediate] What is NUMA (Non-Uniform Memory Access), and how does it affect multi-threaded servers?</summary>

- **Concise Answer (2–5 sentences):** In multi-socket servers, each CPU socket has its own directly attached RAM bank (a NUMA node). Accessing local RAM is fast, while accessing RAM attached to a *remote* socket must cross an interconnect (UPI/Infinity Fabric), adding latency and reducing bandwidth. If a thread migrates to Socket 1 while its memory stays on Socket 0, performance degrades.
- **Go Deeper:** Linux uses a "first-touch" page allocation policy (allocating physical RAM on the NUMA node of the thread that first touches the page).
- **Likely Follow-Up:** How do databases like PostgreSQL or Redis handle NUMA? *Answer:* Pinning processes/threads to specific NUMA nodes (`numactl --cpunodebind=0 --membind=0`) or using `interleave=all` for shared memory.
- **Common Trap:** Assuming all RAM accesses have identical latency on multi-socket servers.
</details>

<details>
<summary>7. [Advanced] Why do some security-sensitive or cloud environments disable Hyper-Threading (SMT)?</summary>

- **Concise Answer (2–5 sentences):** Two SMT sibling threads share L1 data caches, TLBs, store buffers, and branch predictors on the same physical core. Speculative execution side-channel attacks (such as L1TF, MDS, and Spectre variants) can allow a malicious VM or container on one logical CPU to infer secret data (like cryptographic keys) processed by its SMT sibling on the same physical core.
- **Go Deeper:** Cloud providers either disable SMT (`nosmt`) or use **core scheduling** (`CONFIG_SCHED_CORE` in Linux), which ensures two untrusted tenants never co-run on SMT siblings of the same physical core simultaneously.
- **Likely Follow-Up:** Does disabling SMT hurt all workloads equally? *Answer:* No—compute/SIMD-heavy workloads barely lose (or even gain from uncontended L1), while web/DB workloads lose ~15–25% peak throughput.
- **Common Trap:** Thinking VM hypervisors isolate L1 cache and branch predictors between SMT siblings.
</details>

<details>
<summary>8. [Advanced] Explain how CPU cache coherence (e.g., MESI) limits multi-core scaling on shared counters.</summary>

- **Concise Answer (2–5 sentences):** When 32 cores atomically increment a single shared counter (`atomic_fetch_add`), the cache line holding that counter must transition to **Modified (M)** exclusively in one core's L1 cache at a time, invalidating all other cores' copies. The cores serialize on cache-line ownership transfers over the interconnect, making the atomic counter **slower** as you add more cores!
- **Go Deeper:** This is why scalable systems (and the Linux kernel's `percpu_counter`) use **sharded / per-CPU counters** and only sum them lazily when read.
- **Likely Follow-Up:** Does `atomic` avoid the serialization cost of a `mutex`? *Answer:* It avoids OS blocking/syscalls, *but* under high multi-core write contention on one cache line, an atomic still serializes at the hardware cache-coherence bus!
- **Common Trap:** Believing "lock-free atomic" means "scales linearly to 128 cores on a single hot variable."
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A program takes `100 s` on 1 core. `20%` of the execution is strictly serial, and `80%` is perfectly parallelizable. What is the runtime on `4` physical cores, and what is the theoretical maximum speedup with `∞` cores?
   - **Solution:** On 4 cores: `Speedup = 1 / (0.20 + 0.80 / 4) = 1 / (0.20 + 0.20) = 2.5x`, so runtime = `100 / 2.5 = 40 s`. With `∞` cores: `Max Speedup = 1 / 0.20 = 5x` (`20 s`).
2. **Problem:** Two threads run on Core 0 and Core 1, incrementing `struct { long a; long b; } s;` (`s.a` by Thread 0, `s.b` by Thread 1). Both are `8 bytes` (`16 bytes` total), well under a `64-byte` cache line. Why is this slow, and how do you fix it in C/C++?
   - **Solution:** False sharing! `s.a` and `s.b` share the same 64-byte cache line, causing MESI invalidations on every write. Fix: `alignas(64) long a; alignas(64) long b;` (placing them on separate 64-byte cache lines).

## 14. Further Reading
- [Intel — Hyper-Threading / SMT Architecture Overview](https://www.intel.com/content/www/us/en/gaming/resources/hyper-threading.html)
- [Linux Kernel Documentation — Core Scheduling (`sched-core`)](https://www.kernel.org/doc/html/latest/admin-guide/hw-vuln/core-scheduling.html)
- [OSTEP — Multi-Processor Scheduling (SMP & Cache Affinity)](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-multi.pdf)

---
**Navigation:** [Previous: User-Level vs. Kernel-Level Threads](./02-user-vs-kernel-threads.md) | [Module Index](./README.md) | [Next: Thread Safety Basics](./04-thread-safety-basics.md)
