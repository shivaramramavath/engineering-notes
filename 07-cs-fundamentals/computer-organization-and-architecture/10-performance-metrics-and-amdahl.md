# Performance Metrics and Amdahl's Law

> **Summary:** CPU performance is governed by the Iron Law ($\text{Time} = \text{IC} \times \text{CPI} \times T_{\text{clk}}$) rather than clock speed alone, while Amdahl's Law bounds the maximum speedup achievable by optimizing only a fraction of a workload.

| Attribute | Details |
| :--- | :--- |
| **Subject** | COA |
| **Level** | Intermediate |
| **Prerequisites** | [Pipelining and Hazards](./06-pipelining-and-hazards.md) |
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
- **The Iron Law of Processor Performance:**
  $$\text{CPU Execution Time} = \text{Instruction Count (IC)} \times \text{CPI} \times \text{Clock Cycle Time } (T_{\text{clk}}) = \frac{\text{IC} \times \text{CPI}}{\text{Clock Rate } (f)}$$
- **Amdahl's Law:** Quantifies the overall speedup $S_{\text{overall}}$ when a fraction $f$ of execution time is improved by a factor $s$:
  $$S_{\text{overall}} = \frac{1}{(1 - f) + \frac{f}{s}}$$

## 2. Why It Exists
Marketing metrics like **GHz** (clock rate) or **MIPS** (Millions of Instructions Per Second) routinely mislead engineers because a CPU with a higher clock rate can be *slower* if it has a worse CPI or needs more instructions. The Iron Law and Amdahl's Law give architects a rigorous, quantitative framework to evaluate trade-offs and focus optimization on the true bottleneck ("Make the Common Case Fast").

## 3. Intuition & Analogy
**Amdahl's Law (Road Trip):** Suppose a trip consists of a **2-hour** drive to the airport (unimprovable) and a **3-hour** flight ($f = 60\%$). Even if you invent a teleportation jet that makes the flight take $0.001$ seconds ($s \to \infty$), the total trip still takes **2 hours**—so your maximum possible speedup is $5\text{ hr} / 2\text{ hr} = \mathbf{2.5\times}$! The unimproved serial fraction $(1 - f)$ always dominates at scale.

## 4. How It Works
```mermaid
flowchart LR
    IC["Instruction Count (Algorithm, Compiler, ISA)"] --> TIME["CPU Time = IC * CPI * T_clk"]
    CPI["CPI (Pipeline, Cache, Branch Pred)"] --> TIME
    CLK["T_clk = 1/f (Silicon Process, Pipeline Depth)"] --> TIME
    TIME --> AMDAHL["Amdahl's Law: S = 1 / ((1 - f) + f/s)"]
```

### Key Formulas
1. **Weighted Average CPI:** $\text{CPI}_{\text{avg}} = \sum_{i} (\text{CPI}_i \times \text{Fraction}_i)$.
2. **IPC (Instructions Per Cycle):** $\text{IPC} = 1 / \text{CPI}$.
3. **MIPS:** $\text{MIPS} = \frac{\text{IC}}{\text{CPU Time} \times 10^6} = \frac{f}{\text{CPI} \times 10^6}$.
4. **Amdahl's Asymptotic Limit ($s \to \infty$):** $S_{\max} = \frac{1}{1 - f}$.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Latency (Response Time)** | Time from start to completion of a single task (e.g., seconds per query). |
| **Throughput (Bandwidth)** | Number of tasks completed per unit time (e.g., requests/sec, FLOPS). |
| **CPI / IPC** | Cycles Per Instruction / Instructions Per Cycle ($\text{IPC} = 1/\text{CPI}$). |
| **MIPS / MFLOPS** | Millions of Instructions (or Floating-Point Ops) Per Second; flawed for cross-ISA comparison. |
| **SPEC Benchmarks** | Standardized real-world CPU benchmark suites (SPEC CPU int/fp) aggregated via **geometric mean**. |
| **Gustafson's Law** | Companion to Amdahl's Law: as core count grows, problem size scales up so the parallel fraction grows ($S(N) = N - \alpha(N - 1)$). |

## 6. Worked Example / Numerical

### Example A: Iron Law & MIPS (Verified)
A program executes $IC = 2 \times 10^9$ instructions on a $3\text{ GHz}$ CPU with $\text{CPI} = 1.5$.
1. **CPU Execution Time:**
   $$T_{\text{CPU}} = \frac{2 \times 10^9 \times 1.5}{3 \times 10^9\text{ Hz}} = \mathbf{1.00\text{ s}}$$
2. **MIPS Rating:**
   $$\text{MIPS} = \frac{3 \times 10^9}{1.5 \times 10^6} = \mathbf{2000\text{ MIPS}}$$

### Example B: Amdahl's Law (Verified)
Suppose **60%** ($f = 0.60$) of a program's runtime is floating-point math, and a hardware FPU speeds up floating-point math by **$4\times$** ($s = 4.0$). The remaining **40%** ($1 - f = 0.40$) is unchanged.
1. **Overall Speedup:**
   $$S_{\text{overall}} = \frac{1}{(1 - 0.60) + \frac{0.60}{4.0}} = \frac{1}{0.40 + 0.15} = \frac{1}{0.55} \approx \mathbf{1.8182\times}$$
2. **Theoretical Ceiling ($s \to \infty$):**
   $$S_{\max} = \frac{1}{1 - 0.60} = \frac{1}{0.40} = \mathbf{2.50\times}$$

## 7. Advantages, Disadvantages & Trade-Offs
- **Iron Law:**
  - *Pros:* Exact identity—every CPU optimization must improve at least one of $\text{IC}, \text{CPI}, T_{\text{clk}}$ without hurting the others more.
  - *Cons:* Does not directly model I/O wait time or multi-core contention unless folded into wall-clock time.
- **Amdahl's Law vs. Gustafson's Law:**
  - *Amdahl (Strong Scaling):* Fixes problem size; shows why adding 1000 cores stalls if 5% of code is serial ($S_{\max} = 20\times$).
  - *Gustafson (Weak Scaling):* Scales problem size with core count (e.g., higher-resolution weather simulation), showing near-linear speedup.

## 8. Comparison Table
| Metric | Formula | Good For | Pitfall / Trap |
| :--- | :--- | :--- | :--- |
| **Execution Time** | $\text{IC} \times \text{CPI} \times T_{\text{clk}}$ | **Gold standard** for comparing two machines on the same workload | None—always compare total runtime |
| **Clock Rate (GHz)** | $1 / T_{\text{clk}}$ | Comparing identical microarchitectures | Useless across different architectures (Megahertz Myth) |
| **MIPS** | $f / (\text{CPI} \times 10^6)$ | Rough instruction rate on one ISA | Penalizes rich instructions (CISC/SIMD); varies by program |
| **Speedup** | $T_{\text{old}} / T_{\text{new}}$ | Measuring relative improvement | Can be gamed by picking a weak baseline |

## 9. Real-World Usage
- **Profiling Before Optimizing (Amdahl in Practice):** Using `perf`, `pprof`, or FlameGraphs to find the hot 80% of runtime before micro-optimizing a cold function.
- **Asymmetric / Heterogeneous Cores (big.LITTLE, Apple P+E cores):** Because serial bottlenecks limit $N$-core scaling (Amdahl), modern SoCs pair a few massive high-IPC **Performance cores** (to crush the serial fraction) with many **Efficiency cores** (for parallel throughput).
- **SPEC CPU Geometric Mean:** Benchmark suites aggregate speedups across programs using the **geometric mean** so results are invariant to which machine is chosen as the reference baseline.

## 10. Common Misconceptions
1. **"Higher GHz always means a faster CPU."** False (the *Megahertz Myth*). A $3\text{ GHz}$ core with $\text{IPC} = 4$ outperforms a $5\text{ GHz}$ core with $\text{IPC} = 1.5$ ($12\text{ B ops/s}$ vs. $7.5\text{ B ops/s}$).
2. **"Adding `NOP`s or splitting 1 instruction into 2 raises MIPS, so the program is faster."** False! Higher MIPS from higher $\text{IC}$ actually makes total runtime *worse* or unchanged.
3. **"Amdahl's Law proves multicore CPUs are useless past 8 cores."** False—Amdahl assumes a *fixed* problem size; in practice (web servers, ML training, video rendering), workloads scale up with cores (Gustafson's Law).

## 11. Quick Revision
- **Iron Law:** $\text{Time} = \text{IC} \times \text{CPI} \times T_{\text{clk}}$.
- **Amdahl's Law:** $S = \frac{1}{(1-f) + f/s}$; max speedup as $s \to \infty$ is $\frac{1}{1-f}$.
- **Latency** = time per task; **Throughput** = tasks per unit time.
- Never compare **MIPS** across different ISAs (RISC vs. CISC vs. SIMD).
- Use **Geometric Mean** for normalized benchmark ratios (SPEC); **Arithmetic Mean** for raw execution times.
- **1-Minute Spoken Interview Answer:** "Processor performance is defined by the Iron Law: Execution Time equals Instruction Count times CPI times Clock Cycle Time, meaning clock frequency alone is meaningless without knowing IPC and instruction count. When optimizing any system, Amdahl's Law—$1 / ((1 - f) + f/s)$—reminds us that overall speedup is strictly capped by $1/(1-f)$, the unimproved serial fraction. That's why we profile first to target the biggest bottleneck and why modern chips pair high-IPC performance cores with parallel efficiency cores."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] State the Iron Law of Processor Performance and what affects each term.</summary>

- **Concise Answer:** $\text{CPU Time} = \text{IC} \times \text{CPI} \times T_{\text{clk}}$. Instruction Count ($\text{IC}$) depends on the algorithm, compiler, and ISA; $\text{CPI}$ depends on the microarchitecture (pipelining, caches, branch prediction); $T_{\text{clk}}$ depends on silicon process technology and pipeline stage depth.
- **Go Deeper:** Notice how tightly coupled the three terms are: a compiler optimization might reduce $\text{IC}$ using complex instructions, which could raise $\text{CPI}$. Only the product tells you if the CPU got faster.
- **Likely Follow-Up:** How does SIMD (AVX2/NEON) affect the Iron Law? *Answer:* It dramatically reduces $\text{IC}$ (1 instruction processes 8–16 floats) for a huge net speedup.
- **Common Trap:** Optimizing one term (e.g., shrinking $T_{\text{clk}}$ via a 31-stage pipeline) without checking if $\text{CPI}$ blew up from branch mispredictions.
</details>

<details>
<summary>2. [Basic] Explain Amdahl's Law and its main takeaway for software/hardware optimization.</summary>

- **Concise Answer:** Amdahl's Law states $S_{\text{overall}} = \frac{1}{(1-f) + f/s}$, where $f$ is the fraction of time spent in the enhanced part and $s$ is its speedup factor. Its key takeaway is that overall speedup is strictly limited by the unimproved fraction: $S_{\max} = \frac{1}{1-f}$.
- **Go Deeper:** If a lock serializes just 10% of a program ($1-f = 0.10$), even an infinite number of CPU cores ($s \to \infty$) can never speed up the program by more than $10\times$.
- **Likely Follow-Up:** How does this guide profiling? *Answer:* Always optimize the largest fraction $f$ first; making a 5% function $100\times$ faster yields at most a $5.2\%$ overall gain.
- **Common Trap:** Using the *static* fraction of lines of code instead of the *dynamic* fraction of execution time for $f$.
</details>

<details>
<summary>3. [Basic] Why is MIPS a flawed metric for comparing two different architectures?</summary>

- **Concise Answer:** MIPS ignores how much work each instruction does—a CISC or SIMD instruction can do the work of 4–8 RISC instructions, so a machine with lower MIPS can actually finish the program in *less* wall-clock time.
- **Go Deeper:** Worse, MIPS varies across programs on the *same* CPU (an integer-heavy loop has higher MIPS than a cache-miss-heavy pointer chase), and adding useless `NOP`s artificially inflates MIPS!
- **Likely Follow-Up:** What is the only completely reliable metric? *Answer:* Total wall-clock **execution time** on representative real workloads.
- **Common Trap:** Comparing x86 MIPS directly against ARM MIPS.
</details>

<details>
<summary>4. [Intermediate] Distinguish Latency vs. Throughput and give an example where they trade off.</summary>

- **Concise Answer:** **Latency** is the time to complete a single task from start to finish; **Throughput** is the total number of tasks completed per unit time. Increasing pipeline depth or batch size often increases throughput while slightly *increasing* single-task latency.
- **Go Deeper:** In a GPU vs. CPU: a CPU minimizes **latency** for a single thread (huge caches, OoO, branch prediction), whereas a GPU maximizes **throughput** across thousands of threads (tiny per-thread cache, high memory latency hidden by warp switching).
- **Likely Follow-Up:** Does improving latency always improve throughput? *Answer:* Usually yes (if tasks run sequentially), unless resource contention increases.
- **Common Trap:** Using "performance" ambiguously without specifying latency vs. throughput.
</details>

<details>
<summary>5. [Intermediate] How does Gustafson's Law complement Amdahl's Law?</summary>

- **Concise Answer:** Amdahl's Law assumes a fixed workload size (strong scaling), whereas Gustafson's Law observes that in practice, users scale the problem size up when given more cores (weak scaling), keeping the parallel fraction high: $S(N) = N - \alpha(N - 1)$.
- **Go Deeper:** If a 1-core machine renders a 720p frame with 5% serial overhead, a 64-core machine doesn't render 720p $64\times$ faster—instead, it renders **4K** in the same frame time, where the serial setup stays small relative to the expanded parallel work.
- **Likely Follow-Up:** When does Amdahl's Law still bite? *Answer:* Latency-bound single requests (e.g., a single database query or lock-contended critical section) where you cannot just make the request bigger.
- **Common Trap:** Thinking Gustafson's Law "disproves" Amdahl's Law—they simply measure different scaling regimes (fixed problem vs. fixed time).
</details>

<details>
<summary>6. [Intermediate] Why do benchmark suites like SPEC use the Geometric Mean instead of the Arithmetic Mean for speedup ratios?</summary>

- **Concise Answer:** For normalized ratios (speedups relative to a reference machine), the geometric mean is **consistent regardless of which machine is chosen as the reference**, whereas the arithmetic mean of ratios can reverse rankings depending on the baseline!
- **Go Deeper:** $\text{GM} = \left(\prod_{i=1}^n r_i\right)^{1/n}$ satisfies $\text{GM}(A/B) = 1 / \text{GM}(B/A)$ and $\text{GM}(A/C) = \text{GM}(A/B) \times \text{GM}(B/C)$, which arithmetic mean of ratios violates.
- **Likely Follow-Up:** When *should* you use Arithmetic Mean? *Answer:* When averaging raw execution times (in seconds) of a weighted workload mix.
- **Common Trap:** Using **Harmonic Mean** for raw times (Harmonic Mean is for *rates* like MIPS/FPS, not times).
</details>

<details>
<summary>7. [Advanced] Can a program achieve Super-Linear Speedup ($S > P$ on $P$ cores)?</summary>

- **Concise Answer:** Theoretically no for identical work, but in practice **yes**—primarily because $P$ cores bring $P\times$ the total private L1/L2 cache capacity, allowing the partitioned working set to fit in cache and avoid DRAM misses!
- **Go Deeper:** Another cause is parallel search (e.g., branch-and-bound), where one of $P$ workers stumbles onto the solution much earlier than a single sequential DFS would.
- **Likely Follow-Up:** Does super-linear speedup violate Amdahl's Law? *Answer:* No—Amdahl's Law assumes the *work per unit* is unchanged, whereas fitting in cache changes the effective CPI of the parallel portion.
- **Common Trap:** Saying super-linear speedup is mathematically impossible in real hardware.
</details>

<details>
<summary>8. [Advanced] You have a 10% serial bottleneck and 90% parallelizable work. Is it better to double the speed of all 8 cores, or add 8 more cores (16 total)?</summary>

- **Concise Answer:** Doubling the speed of the existing 8 cores improves *both* the 10% serial part and the 90% parallel part ($2\times$ overall), whereas going from 8 to 16 cores only speeds up the parallel part and yields only $\sim 1.36\times$ overall!
- **Go Deeper:**
  - Baseline (8 cores): $T = 0.10 + 0.90/8 = 0.2125$.
  - 16 cores (same speed): $T = 0.10 + 0.90/16 = 0.15625 \implies 0.2125 / 0.15625 = \mathbf{1.36\times}$.
  - 8 cores ($2\times$ faster clock/IPC): $T = 0.05 + 0.45/8 = 0.10625 \implies \mathbf{2.0\times}$.
- **Likely Follow-Up:** How does Intel/Apple exploit this? *Answer:* Asymmetric cores (P-cores for single-thread serial speed, E-cores for parallel throughput).
- **Common Trap:** Guessing 16 cores gives $2\times$ speedup.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A program runs in $10\text{ s}$ on CPU A ($2\text{ GHz}$). We want it to run in $6\text{ s}$ on CPU B. CPU B's clock can be increased, but its CPI increases by $1.2\times$ (same IC). What clock rate must CPU B have?
   - **Solution:** $T_A = \frac{\text{IC} \cdot \text{CPI}_A}{2\text{ GHz}} = 10 \implies \text{IC} \cdot \text{CPI}_A = 20 \times 10^9$.
     $T_B = \frac{\text{IC} \cdot 1.2\text{ CPI}_A}{f_B} = 6 \implies f_B = \frac{1.2 \times 20 \times 10^9}{6} = \mathbf{4.0\text{ GHz}}$.
2. **Problem:** 75% of a program is parallelizable. What is the speedup on 5 cores? What is the max speedup on $\infty$ cores?
   - **Solution:** $S(5) = \frac{1}{0.25 + 0.75/5} = \frac{1}{0.40} = \mathbf{2.5\times}$. Max ($s \to \infty$) $= \frac{1}{0.25} = \mathbf{4.0\times}$.
3. **Problem:** Instruction mix: 50% ALU (1 cycle), 30% Load/Store (3 cycles), 20% Branch (2 cycles). Find average CPI.
   - **Solution:** $\text{CPI} = 0.50(1) + 0.30(3) + 0.20(2) = 0.5 + 0.9 + 0.4 = \mathbf{1.8}$.

## 14. Further Reading
- [Hennessy & Patterson — Quantitative Principles of Computer Design (Ch. 1)](https://www.elsevier.com/books/computer-architecture/hennessy/978-0-12-811905-1)
- [Gene Amdahl — Validity of the Single Processor Approach (1967)](https://dl.acm.org/doi/10.1145/1465482.1465560)
- [SPEC CPU Benchmark Methodology](https://www.spec.org/cpu2017/Docs/overview.html)

---
**Navigation:** [Previous: I/O Organisation and DMA](./09-io-organisation-and-dma.md) | [Module Index](./README.md) | [Next: Parallelism and Multicore Architecture](./11-parallelism-and-multicore.md)
