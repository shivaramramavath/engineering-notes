# Pipelining and Hazards

> **Summary:** Instruction pipelining overlaps the execution of multiple instructions across sequential hardware stages to approach 1 instruction per cycle, while hazard-resolution mechanisms handle structural, data, and control dependencies.

| Attribute | Details |
| :--- | :--- |
| **Subject** | COA |
| **Level** | Intermediate |
| **Prerequisites** | [RISC vs CISC](./05-risc-vs-cisc.md) |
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
**Pipelining** splits instruction execution into $k$ independent stages (classic RISC 5-stage pipeline: **IF** $\to$ **ID** $\to$ **EX** $\to$ **MEM** $\to$ **WB**) separated by pipeline registers, allowing up to $k$ instructions to be in flight simultaneously.
**Pipeline Hazards** are conditions that prevent the next instruction from executing in its designated clock cycle:
1. **Structural Hazard:** Hardware resource conflict (e.g., single memory port accessed by IF and MEM simultaneously).
2. **Data Hazard:** Instruction depends on the result of a prior in-flight instruction (**RAW** — Read After Write; plus **WAR** / **WAW** in out-of-order pipelines).
3. **Control Hazard:** Next instruction address is unknown until a branch/jump resolves.

## 2. Why It Exists
In a non-pipelined CPU, 80% of the datapath sits idle at any moment while one instruction slowly ripples through all stages. Pipelining keeps every stage busy every cycle, multiplying **instruction throughput** by up to $k\times$ (ideal $\text{CPI} = 1.0$) without requiring a single-cycle clock to span the entire datapath.

## 3. Intuition & Analogy
Think of a **4-stage laundry assembly line** (Wash $\to$ Dry $\to$ Fold $\to$ Put Away, 30 min each):
- **Non-pipelined:** Wash, dry, fold, and put away Load #1 (2 hours) before starting Load #2. Throughput = 0.5 loads/hour.
- **Pipelined:** As soon as Load #1 moves to the Dryer, Load #2 enters the Washer. After a 2-hour startup fill, a finished load comes out **every 30 minutes** (4$\times$ throughput), even though *each individual load* still takes 2 hours!

## 4. How It Works
```mermaid
flowchart LR
    IF["IF: Instruction Fetch"] --> R1["IF/ID Reg"]
    R1 --> ID["ID: Decode & Reg Read"]
    ID --> R2["ID/EX Reg"]
    R2 --> EX["EX: ALU Execute"]
    EX --> R3["EX/MEM Reg"]
    R3 --> MEM["MEM: Data Memory"]
    MEM --> R4["MEM/WB Reg"]
    R4 --> WB["WB: Register Writeback"]
    EX -. "Data Forwarding (Bypass)" .-> EX
    MEM -. "Data Forwarding (Bypass)" .-> EX
```

### Hazard Mitigations
1. **Structural Hazards:** Split L1-I and L1-D caches (eliminates IF vs. MEM contention); split-cycle register file (write in first half-cycle, read in second half-cycle).
2. **Data Hazards (RAW):**
   - **Data Forwarding (Bypassing):** Route ALU result directly from `EX/MEM` or `MEM/WB` pipeline register back to the ALU input MUX without waiting for `WB`.
   - **Load-Use Stall (Bubble):** A `LW R1, 0(R2)` followed immediately by `ADD R3, R1, R4` cannot be forwarded backward in time (`MEM` finishes after `EX` needs it) $\implies$ **1-cycle hardware stall** (or compiler scheduling).
3. **Control Hazards:**
   - **Stall / Flush** on branch, **Static/Dynamic Branch Prediction** (Branch History Table, TAGE), **Branch Target Buffer (BTB)**, and **Speculative Execution**.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Pipeline Depth ($k$)** | Number of sequential stages; ideal speedup $= k$ for infinitely long streams. |
| **Bubble / Stall (NOP)** | Idle cycle inserted into the pipeline when a hazard cannot be resolved by forwarding. |
| **RAW (True Dependency)** | Read After Write: instruction $j$ reads a register written by earlier instruction $i$. |
| **WAR / WAW (Name Dependencies)** | Anti-dependency (Write After Read) and Output-dependency (Write After Write); resolved via **Register Renaming**. |
| **Data Forwarding (Bypassing)** | Dedicated mux paths routing `EX/MEM` or `MEM/WB` outputs directly to `EX` inputs. |
| **Branch Misprediction Penalty** | Number of pipeline cycles flushed when a predicted branch turns out to be wrong. |

## 6. Worked Example / Numerical

### CPI with Hazards and Pipeline Speedup (Verified)
Consider a 5-stage pipelined CPU with:
- Base ideal $\text{CPI} = 1.0$, clock cycle $T_{\text{pipe}} = 2\text{ ns}$.
- **20%** of instructions are `LOAD`s, and **50%** of those are followed immediately by a dependent instruction (causing a **1-cycle** load-use stall).
- **15%** of instructions are branches, **60%** of which are taken; without branch prediction, each taken branch incurs a **2-cycle** stall penalty.
- Compare against a non-pipelined CPU with $\text{CPI} = 1.0$ and $T_{\text{non-pipe}} = 8\text{ ns}$.

1. **Compute Stall Cycles per Instruction:**
   - Load-use stall $= 0.20 \times 0.50 \times 1 = 0.10\text{ cycles/inst}$
   - Branch stall $= 0.15 \times 0.60 \times 2 = 0.18\text{ cycles/inst}$
2. **Effective CPI:**
   $$\text{CPI}_{\text{eff}} = 1.0 + 0.10 + 0.18 = \mathbf{1.28}$$
3. **Compare Execution Time for $IC = 10^6$ instructions:**
   - $T_{\text{non-pipe}} = 10^6 \times 1.0 \times 8\text{ ns} = 8.0\text{ ms}$
   - $T_{\text{pipe}} = 10^6 \times 1.28 \times 2\text{ ns} = 2.56\text{ ms}$
4. **Actual Speedup:**
   $$\text{Speedup} = \frac{8.0\text{ ms}}{2.56\text{ ms}} = \mathbf{3.125\times}$$
   *(Notice: ideal speedup was $8 / 2 = 4\times$, reduced to $3.125\times$ by hazard stalls.)*

## 7. Advantages, Disadvantages & Trade-Offs
- **Shallow vs. Deep Pipelines (e.g., 5–14 stages vs. 31-stage Pentium 4 Prescott):**
  - *Deeper:* Higher clock frequency ($f_{\max}$).
  - *Trade-off:* Higher branch misprediction penalty (flushing 30 stages wastes huge work), greater pipeline register area/power, and diminishing returns from latch overhead. Modern CPUs settle around **12–19 stages**.
- **In-Order vs. Out-of-Order (OoO) Execution:**
  - *In-Order:* Low power, simple (ARM Cortex-A55), but stalls completely on a cache miss.
  - *Out-of-Order:* Uses Tomasulo's algorithm, Reservation Stations, Register Renaming, and a Reorder Buffer (ROB) to execute independent instructions around stalled ones—much higher IPC at higher power/area.

## 8. Comparison Table
| Hazard Type | Root Cause | Hardware Fix | Compiler / Software Fix |
| :--- | :--- | :--- | :--- |
| **Structural** | Two instructions need the same hardware unit simultaneously | Duplicate resources (split L1-I/D, multi-port RegFile) | Reorder instructions (rarely needed) |
| **Data (RAW)** | True data dependency between adjacent instructions | Data Forwarding + Load-Use Interlock (1-cycle stall) | Instruction scheduling (fill load delay slot) |
| **Data (WAR/WAW)** | False (name) dependency on same architectural register | Register Renaming (Physical Register File) | Allocate distinct registers |
| **Control** | Branch direction/target unknown at fetch time | Branch Predictor + BTB + Speculative Flush | Loop unrolling, branchless `cmov`, delay slots |

## 9. Real-World Usage
- **Branch Prediction (95–99% accuracy):** Modern CPUs (Intel Golden Cove, AMD Zen 4, Apple M-series) use **TAGE** (TAgged GEometric history length) predictors and Return Address Stacks (RAS) to keep 15-stage, 6-wide pipelines fed.
- **Branchless Programming:** In performance-critical C++/Rust (e.g., sorting, HFT, databases), replacing unpredictable `if` branches with `CMOV` (conditional move) or bitwise masks eliminates costly 15+ cycle branch misprediction flushes.
- **Spectre Mitigation:** Speculative execution past conditional branches created side-channel leaks (Spectre), leading to hardware/compiler barriers (`LFENCE`, `retpoline`).

## 10. Common Misconceptions
1. **"Pipelining reduces the execution time (latency) of a single instruction."** False! Pipelining increases *throughput* (instructions per second); single-instruction latency actually *increases* slightly due to pipeline register overhead and stage balancing.
2. **"Data forwarding eliminates all RAW stalls."** False. A **load-use** hazard (`LW` followed immediately by a consumer) still requires a 1-cycle stall in a 5-stage pipeline because memory data isn't ready until the end of `MEM`.
3. **"WAR and WAW hazards happen in a classic 5-stage in-order pipeline."** False. In a strict in-order 5-stage pipeline, reads always happen in `ID` and writes in `WB`, so only **RAW** can occur; WAR and WAW appear in **out-of-order** or variable-length execution pipelines.

## 11. Quick Revision
- 5-stage RISC pipeline: **IF $\to$ ID $\to$ EX $\to$ MEM $\to$ WB**.
- Speedup $= \frac{T_{\text{non-pipe}}}{T_{\text{pipe}}} = \frac{k}{1 + \text{stall cycles per instruction}}$ (if stage delays are equal).
- **Structural** $\to$ split caches/ports; **RAW** $\to$ forwarding (+1 stall for load-use); **WAR/WAW** $\to$ register renaming; **Control** $\to$ branch prediction.
- **1-Minute Spoken Interview Answer:** "Pipelining overlaps instructions across stages—Fetch, Decode, Execute, Memory, Writeback—so a new instruction finishes almost every clock cycle, boosting throughput without lowering individual instruction latency. Three hazards threaten this flow: structural hazards from shared hardware (solved by split L1 caches), data hazards like Read-After-Write (solved by forwarding and a 1-cycle load-use stall), and control hazards from branches (solved by dynamic branch prediction and speculative execution)."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the three types of pipeline hazards and how is each mitigated?</summary>

- **Concise Answer:** **Structural hazards** (hardware resource conflicts) are solved by duplicating units like split L1-I/D caches; **Data hazards** (RAW, WAR, WAW) are solved by forwarding, stalls, and register renaming; **Control hazards** (branches) are solved by branch prediction and speculative execution.
- **Go Deeper:** For example, if instruction fetch and data load shared one memory port, every `LW` would stall `IF` for 1 cycle—splitting L1 into I-Cache and D-Cache eliminates this structural hazard completely.
- **Likely Follow-Up:** Which hazard cannot be completely solved by forwarding alone? *Answer:* Load-use RAW hazard (in a classic 5-stage pipeline) and branch mispredictions.
- **Common Trap:** Confusing *data forwarding* (routing results across stages) with *register renaming* (eliminating false WAR/WAW name dependencies).
</details>

<details>
<summary>2. [Basic] Why does pipelining improve throughput but not single-instruction latency?</summary>

- **Concise Answer:** Each instruction still must pass sequentially through all $k$ stages (plus pipeline register setup/clock-to-Q overhead), so its end-to-end latency is equal to or slightly *longer* than unpipelined execution; however, $k$ instructions overlap in flight, increasing completion rate by up to $k\times$.
- **Go Deeper:** If a $10\text{ ns}$ datapath is split into 5 stages of $2\text{ ns}$ each plus $0.2\text{ ns}$ register overhead, clock period is $2.2\text{ ns}$ and single-instruction latency is $5 \times 2.2 = 11\text{ ns}$, while throughput jumps from $100\text{ MIPS}$ to $454\text{ MIPS}$.
- **Likely Follow-Up:** What determines the clock period of a pipelined CPU? *Answer:* The latency of the **slowest** pipeline stage plus pipeline register overhead.
- **Common Trap:** Saying "a 5-stage pipeline makes every instruction 5x faster."
</details>

<details>
<summary>3. [Basic] What is a load-use hazard and why can't forwarding eliminate its 1-cycle stall?</summary>

- **Concise Answer:** A load-use hazard occurs when an instruction immediately following a `LOAD` tries to use the loaded register. Because `LOAD` only retrieves data at the end of the `MEM` stage, the next instruction's `EX` stage has already started—forwarding cannot go backward in time, forcing a 1-cycle bubble.
- **Go Deeper:** After the 1-cycle stall, the `LOAD` is in `WB` while the consumer is in `EX`, so `MEM/WB -> EX` forwarding delivers the value cleanly. A compiler can fill this 1-cycle delay slot with an independent instruction.
- **Likely Follow-Up:** Does a store immediately after a load (`LW R1, ...; SW R1, ...`) always stall? *Answer:* Not if the store's data input can be forwarded from `MEM/WB` into the `MEM` stage's write-data input!
- **Common Trap:** Thinking forwarding eliminates *all* RAW hazards.
</details>

<details>
<summary>4. [Intermediate] Distinguish RAW, WAR, and WAW data dependencies. Which are true dependencies?</summary>

- **Concise Answer:** **RAW (Read After Write)** is a *true* data dependency where an instruction needs a value produced by an earlier one. **WAR (Write After Read)** and **WAW (Write After Write)** are *false (name)* dependencies caused solely by reusing the same architectural register name.
- **Go Deeper:** In an out-of-order CPU, **Register Renaming** maps architectural registers (`R1`) to distinct physical registers (`P32`, `P33`), completely eliminating WAR and WAW hazards while preserving true RAW dependencies.
- **Likely Follow-Up:** Why can't Register Renaming eliminate RAW? *Answer:* Because RAW represents an actual producer-consumer value flow that cannot be computed until the producer finishes.
- **Common Trap:** Saying WAR and WAW are eliminated by data forwarding—forwarding only helps RAW; renaming eliminates WAR/WAW.
</details>

<details>
<summary>5. [Intermediate] How does dynamic branch prediction work (1-bit vs. 2-bit saturating counter)?</summary>

- **Concise Answer:** A Branch History Table (BHT) caches recent branch outcomes; a 1-bit predictor flips its guess on every misprediction (causing two misses per loop exit/re-entry), whereas a 2-bit saturating counter requires two consecutive misses to change direction, keeping loop predictions accurate.
- **Go Deeper:** In a nested loop running 10 times, a 1-bit predictor mispredicts both the loop exit (last iteration) and the first iteration of the next outer loop; a 2-bit counter (`Strongly Taken -> Weakly Taken -> Strongly Taken`) only mispredicts the exit once.
- **Likely Follow-Up:** What is a Branch Target Buffer (BTB)? *Answer:* A small cache indexed by `PC` that stores the predicted *target address* so the CPU can fetch the target in `IF` without waiting for `ID`/`EX` to compute `PC + offset`.
- **Common Trap:** Thinking the BHT alone tells you *where* to jump—BHT predicts *taken/not-taken*; **BTB** supplies the *target address*.
</details>

<details>
<summary>6. [Intermediate] Why did ultra-deep pipelines (like Pentium 4's 31 stages) fall out of favor?</summary>

- **Concise Answer:** Deepening the pipeline increases clock speed, but beyond ~15–20 stages, pipeline register overhead, power/thermal limits (Dennard scaling ended), and massive branch misprediction penalties (flushing 30+ stages) hurt overall performance-per-watt.
- **Go Deeper:** Modern CPUs (12–19 stages) instead extract performance via **wider superscalar issue** (4–8 instructions per cycle), **out-of-order execution**, larger caches, and **multicore** scaling.
- **Likely Follow-Up:** What is the "Power Wall"? *Answer:* Dynamic power scales as $P \propto C V^2 f$; pushing $f$ higher required higher voltage, hitting thermal limits around ~4–5 GHz.
- **Common Trap:** Assuming higher GHz always means a faster CPU.
</details>

<details>
<summary>7. [Advanced] Explain how Tomasulo's Algorithm and a Reorder Buffer (ROB) enable Out-of-Order Execution with Precise Exceptions.</summary>

- **Concise Answer:** Tomasulo's algorithm uses **Reservation Stations**, **Register Renaming**, and a **Common Data Bus (CDB)** to dispatch instructions as soon as operands are ready (out of program order), while the **ROB** buffers results and commits them strictly in program order so exceptions remain precise.
- **Go Deeper:** If an older instruction causes a page fault or branch misprediction, the ROB simply discards all younger speculative entries without ever corrupting architectural registers or memory.
- **Likely Follow-Up:** What happens to `STORE` instructions in an OoO CPU? *Answer:* Stores wait in a Store Buffer and only write to L1 data cache when they reach the head of the ROB (non-speculatively).
- **Common Trap:** Confusing *execution order* (out-of-order) with *commit/retirement order* (always in-order via ROB).
</details>

<details>
<summary>8. [Advanced] Why can branchless code (`CMOV`) sometimes be slower than a predictable `if` branch?</summary>

- **Concise Answer:** `CMOV` converts a control dependency into a data dependency that forces the CPU to wait for *both* inputs and the condition to resolve without speculation, whereas a highly predictable `if` branch (99%+ accuracy) speculates past the branch at full speed.
- **Go Deeper:** Rule of thumb: use `CMOV`/branchless code when branch predictability is poor (e.g., 50/50 random data in binary search or partition), and keep normal branches when predictability is high (e.g., error checks, sorted data).
- **Likely Follow-Up:** How do you measure branch mispredictions on Linux? *Answer:* `perf stat -e branch-misses ./binary`.
- **Common Trap:** Blindly replacing all `if` statements with branchless tricks without profiling.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A 6-stage pipeline has stage delays `120, 150, 100, 180, 140, 110 ps` (plus `20 ps` register overhead per stage). What is its max clock frequency?
   - **Solution:** Bottleneck stage $= 180\text{ ps}$. $T_{\text{clk}} = 180 + 20 = 200\text{ ps} \implies f_{\max} = 1 / (200 \times 10^{-12}) = \mathbf{5.0\text{ GHz}}$.
2. **Problem:** Identify all RAW hazards in:
   ```text
   I1: ADD R1, R2, R3
   I2: SUB R4, R1, R5
   I3: AND R6, R1, R7
   ```
   - **Solution:** `I1 -> I2` (RAW on `R1`), `I1 -> I3` (RAW on `R1`). Both are resolved with zero stalls via `EX/MEM -> EX` and `MEM/WB -> EX` forwarding.
3. **Problem:** If a 10-stage pipeline has a 10% branch frequency and 90% prediction accuracy, with a 10-cycle misprediction penalty (and no other stalls), what is the CPI?
   - **Solution:** $\text{CPI} = 1.0 + (0.10 \times 0.10 \times 10) = 1.0 + 0.10 = \mathbf{1.10}$.

## 14. Further Reading
- [Hennessy & Patterson — Computer Architecture: A Quantitative Approach (Ch. 3)](https://www.elsevier.com/books/computer-architecture/hennessy/978-0-12-811905-1)
- [MIT 6.004 — Pipelining & Hazards](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/)
- [Dan Luu — Branch Prediction & Performance](https://danluu.com/branch-prediction/)

---
**Navigation:** [Previous: RISC vs CISC](./05-risc-vs-cisc.md) | [Module Index](./README.md) | [Next: Memory Hierarchy and Cache](./07-memory-hierarchy-and-cache.md)
