# Code Generation Overview

> **Summary:** The compiler back-end lowers target-independent IR into fast native machine code through three core problems: instruction selection, register allocation, and instruction scheduling.

| Attribute | Details |
| :--- | :--- |
| **Subject** | TOC & Compilers |
| **Level** | Intermediate |
| **Prerequisites** | [Complexity Classes: P, NP, NP-Complete, NP-Hard](./03-complexity-classes-p-np.md), [Intermediate Code and Optimisation](./08-intermediate-code-and-optimisation.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 25–35 min |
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
**Code Generation** is the final stage (the **back-end**) of a compiler. It takes optimized target-independent IR (which assumes infinitely many virtual registers and abstract operations) and produces executable **target assembly / machine code** for a specific CPU architecture (e.g., x86-64, ARM64, RISC-V).

It consists of three interconnected NP-Hard subproblems solved via fast heuristics:
1. **Instruction Selection:** Choosing which target CPU instructions implement each IR operation (e.g., mapping `a + b * 4` to a single x86 `LEA` instruction).
2. **Register Allocation:** Mapping infinitely many **virtual registers** to a small, fixed set of **physical CPU registers** (e.g., 16 GPRs on x86-64), **spilling** excess values to the stack.
3. **Instruction Scheduling:** Reordering instructions (without changing semantics) to hide memory/ALU latencies and keep CPU pipelines full.

## 2. Why It Exists
- **Bridging Infinite IR to Finite Hardware:** Middle-end IR uses unlimited virtual registers and generic ops; real CPUs have 16–32 registers, strict calling conventions (ABIs), and complex addressing modes.
- **Massive Performance Impact:** Poor register allocation causes frequent stack spills (slow L1 cache accesses instead of 0-cycle registers); poor instruction scheduling stalls out-of-order/in-order pipelines.

## 3. Intuition & Analogy
Think of **a chef working in a tiny kitchen with only 4 burners (registers)**:
- **Instruction Selection:** Choosing the right multi-purpose tool (e.g., a food processor that chops *and* mixes in one step, like an x86 `LEA` or `FMA` fused multiply-add).
- **Register Allocation:** You have 10 ingredients (virtual registers) needed across the recipe, but only **4 burners** (physical registers). If two ingredients are needed at the *same time*, they cannot share a burner! If 5 are needed simultaneously, you **spill** one to the fridge (the stack) and bring it back later.
- **Instruction Scheduling:** Starting the slow oven roast *before* chopping salad so you aren't standing idle waiting for the oven (hiding latency).

## 4. How It Works
The back-end pipeline lowers IR through target-specific passes:

```mermaid
flowchart LR
    IR["Optimized SSA IR<br/>(Infinite Virtual Regs)"] --> ISEL["1. Instruction Selection<br/>(Tree/DAG Pattern Matching)"]
    ISEL --> SCHED1["2. Pre-RA Scheduling<br/>(Expose Parallelism)"]
    SCHED1 --> RA["3. Register Allocation<br/>(Graph Coloring / Linear Scan)"]
    RA --> SCHED2["4. Post-RA Scheduling<br/>(Hide Spill & Pipeline Latency)"]
    SCHED2 --> EMIT["5. Code Emission<br/>(ABI Prologue/Epilogue + Machine Code)"]
```

1. **Instruction Selection (Maximal Munch / Dynamic Programming):**
   - Represents IR expressions as a tree or DAG (e.g., LLVM's `SelectionDAG` or `GlobalISel`).
   - Tiles the tree with target instruction patterns—either greedily (**Maximal Munch**: pick the largest matching tile at the root) or optimally on trees (**BURS / dynamic programming**, e.g., `x86` `MOV` with `[base + index*scale + offset]`).
2. **Register Allocation:**
   - **Liveness Analysis:** Compute which variables are "live" (will be read in the future) at each program point.
   - **Interference Graph:** Each virtual register is a node; an edge $(u, v)$ exists if $u$ and $v$ are live at the same time (so they *cannot* share a physical register).
   - **Chaitin-Briggs Graph Coloring:** Attempt to $K$-color the graph (for $K$ physical registers). Repeatedly remove nodes with degree $< K$ onto a stack; if all remaining nodes have degree $\ge K$, pick a low-cost node to **spill** to stack memory; then pop and assign colors.
   - **Linear Scan:** Compute live intervals `[start, end]`, sort by start, and greedily assign registers in $O(n \log n)$ time (favored by JITs).
3. **Instruction Scheduling:**
   - Builds a **Data Dependence DAG** (RAW, WAR, WAW hazards) and uses **List Scheduling** to prioritize instructions on the critical path.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Virtual vs. Physical Register** | IR uses unlimited virtual registers; the CPU provides a fixed set of physical registers (e.g., `rax`, `x0`). |
| **Liveness Analysis** | Backward dataflow analysis determining which variables hold values needed later in execution. |
| **Interference Graph** | Undirected graph where nodes are live ranges and edges connect simultaneously live ranges. |
| **Spilling** | Storing a virtual register in a stack frame slot (memory) when physical registers are exhausted. |
| **Register Coalescing** | Merging two nodes connected by a `mov` copy (`a = b`) if they don't interfere, eliminating the `mov`. |
| **ABI / Calling Convention** | Rules specifying which registers pass arguments, return values, and are caller-saved vs. callee-saved. |
| **Peephole Optimization** | Local pass replacing short instruction sequences (e.g., `MOV r1, r2; MOV r2, r1` $\to$ `MOV r1, r2`). |
| **Maximal Munch (ISel)** | Greedy top-down tree tiling picking the largest instruction pattern covering the root. |

## 6. Worked Example / Numerical
**Problem:** Perform **Graph-Coloring Register Allocation** with **$K = 2$ physical registers** (`R1`, `R2`) on the following code:
```text
1: a = 1
2: b = 2
3: c = a + b     // a and b are dead after line 3!
4: d = c + 1
5: e = c + d     // c and d are dead after line 5!
6: return e
```

**Step 1: Liveness Analysis (Live sets after each line)**
- After 1: `{a}`
- After 2: `{a, b}` $\implies$ `a` and `b` interfere!
- After 3: `{c}` (`a` and `b` are dead)
- After 4: `{c, d}` $\implies$ `c` and `d` interfere!
- After 5: `{e}` (`c` and `d` are dead)
- After 6: `{}`

**Step 2: Build Interference Graph**
- Nodes: `{a, b, c, d, e}`
- Edges: `(a, b)`, `(c, d)` (`e` has degree 0!)

**Step 3: Simplify & Color ($K = 2$)**
- Every node has degree $\le 1 < K = 2$, so **zero spills** are needed!
- Pop & assign colors (`R1`, `R2`):
  - `a = R1`, `b = R2`
  - `c = R1`, `d = R2` (reuses `R1`, `R2`!)
  - `e = R1`

**Resulting Assembly (uses only 2 registers!):**
```text
MOV R1, 1
MOV R2, 2
ADD R1, R1, R2    // c = a + b
ADD R2, R1, 1     // d = c + 1
ADD R1, R1, R2    // e = c + d
RET R1
```

## 7. Advantages, Disadvantages & Trade-Offs
- **Graph Coloring vs. Linear Scan:**
  - *Graph Coloring:* Produces tighter register assignments and fewer spills (especially in loops), with **register coalescing** removing redundant `mov`s; **Trade-off:** $O(V^2)$ worst-case compile time.
  - *Linear Scan:* $O(n \log n)$ compile time; **Trade-off:** More spills on complex control flow.
- **Pre-RA vs. Post-RA Scheduling:** Scheduling *before* register allocation exposes parallelism, which *increases* register pressure (more values live simultaneously, risking spills!). Scheduling *after* register allocation cannot cause spills, but is constrained by false dependencies on reused physical registers. Compilers often run **both**.

## 8. Comparison Table
| Subproblem | Input | Output | Complexity (Exact) | Practical Algorithm |
| :--- | :--- | :--- | :--- | :--- |
| **Instruction Selection** | IR Tree / DAG | Target Machine Ops | NP-Hard on DAGs ($O(n)$ on trees) | Maximal Munch / BURS / SelectionDAG |
| **Register Allocation** | Virtual Regs + CFG | Physical Regs + Stack Spills | NP-Complete ($K$-Coloring) | Chaitin-Briggs Graph Coloring / Linear Scan |
| **Instruction Scheduling** | Machine Ops + Hazards | Reordered Machine Ops | NP-Hard | List Scheduling on Dependence DAG |

## 9. Real-World Usage
- **LLVM Back-End:** Uses `SelectionDAG` (or faster `GlobalISel` for `-O0`/JIT), **Greedy Register Allocator** (live-range splitting + coalescing, faster than pure Chaitin-Briggs), and `MachineScheduler`.
- **V8 (JavaScript) / HotSpot (Java):** Tier-1 baseline JITs skip heavy allocation; top-tier optimizing JITs use **Linear Scan** (HotSpot C1, V8) or graph coloring (HotSpot C2) for fast compile-time/runtime balance.
- **x86-64 vs. ARM64:** ARM64 has 31 general-purpose registers (far fewer spills than x86-64's 16 GPRs), making register allocation much easier on RISC architectures.

## 10. Common Misconceptions
1. **"Instruction selection, register allocation, and scheduling are independent."** — False! This is the famous **Phase-Ordering Problem**: scheduling early increases register pressure (causing spills); allocating registers early introduces false dependencies (restricting scheduling).
2. **"Spilling means deleting a variable."** — False! Spilling means storing a variable in a **stack slot in memory** and inserting `load`/`store` instructions around its uses.
3. **"Graph coloring requires an exponential algorithm in compilers."** — False! Compilers use Chaitin-Briggs's *polynomial-time heuristic* ($O(V + E)$ simplification + spill heuristics), never exponential exact coloring.
4. **"The CPU executes instructions strictly in the order the compiler emits them."** — Modern out-of-order CPUs (x86, Apple M-series) reorder instructions in hardware, but compiler scheduling still matters for **in-order** cores (embedded ARM, GPUs) and for keeping the CPU's reorder buffer fed.

## 11. Quick Revision
- **Three Back-End Stages:** Instruction Selection $\to$ Register Allocation $\to$ Instruction Scheduling.
- **Instruction Selection:** Tree/DAG tiling (Maximal Munch, BURS) to exploit complex instructions (`LEA`, `FMA`).
- **Register Allocation:** Liveness analysis $\to$ Interference graph $\to$ $K$-coloring heuristic (Chaitin-Briggs) or Linear Scan; excess variables **spill** to the stack.
- **Phase-Ordering Problem:** Scheduling vs. Register Allocation trade off parallelism against register pressure.
- **1-Minute Spoken Interview Answer:** "The compiler back-end turns optimized IR into native machine code through three main steps: instruction selection, register allocation, and instruction scheduling. Instruction selection tiles the IR graph with target CPU instructions using pattern matching like maximal munch or dynamic programming. Register allocation maps unlimited virtual registers onto the CPU's finite physical registers by running liveness analysis, building an interference graph, and applying Chaitin-Briggs graph coloring—or linear scan in JITs—spilling excess values to the stack. Finally, instruction scheduling reorders operations along a data-dependence DAG to hide pipeline and memory latencies without violating program semantics."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the three main tasks of a compiler back-end?</summary>

- **Concise Answer (2–5 sentences):** The three main tasks are: (1) **Instruction Selection** (mapping IR operations to target ISA instructions), (2) **Register Allocation** (mapping unlimited virtual registers to finite physical CPU registers, spilling excess to the stack), and (3) **Instruction Scheduling** (reordering instructions to avoid pipeline stalls and hide latencies).
- **Go Deeper:** In addition, the back-end emits function prologues/epilogues obeying the platform's ABI (calling convention) and encodes assembly into object machine code.
- **Likely Follow-Up:** *Which of these three is most critical for performance on register-scarce CPUs like x86?* Register allocation, because spilling to stack memory is much slower than keeping values in registers.
- **Common Trap:** Forgetting instruction scheduling or ABI prologue/epilogue generation.
</details>

<details>
<summary>2. [Basic] What is Liveness Analysis and how does it build an Interference Graph?</summary>

- **Concise Answer (2–5 sentences):** **Liveness Analysis** is a backward dataflow analysis that determines, at each program point, which variables hold values that may be read in the future before being overwritten. Two variables **interfere** if they are simultaneously live at the same point. The **Interference Graph** has one node per variable and an edge between every interfering pair, meaning they cannot share the same physical register.
- **Go Deeper:** The classic dataflow equations for a block $B$ are: $\text{LiveOut}[B] = \bigcup_{S \in \text{succ}(B)} \text{LiveIn}[S]$ and $\text{LiveIn}[B] = \text{Use}[B] \cup (\text{LiveOut}[B] \setminus \text{Def}[B])$.
- **Likely Follow-Up:** *If `a` is defined on line 1 and never read again, is `a` live after line 1?* No—it's dead, so it doesn't interfere with anything (and DCE can delete it).
- **Common Trap:** Running liveness analysis *forward* instead of *backward*, or thinking two variables interfere just because they appear in the same function.
</details>

<details>
<summary>3. [Intermediate] Explain Chaitin-Briggs Graph-Coloring Register Allocation.</summary>

- **Concise Answer (2–5 sentences):** Given $K$ physical registers, Chaitin-Briggs repeatedly looks for a node in the interference graph with **degree $< K$**, removes it, and pushes it onto a stack—because no matter what colors its neighbors get, at least one color will remain for it. When all remaining nodes have degree $\ge K$ (a **potential spill**), it heuristically picks a low-cost node to push/mark for spilling, then pops nodes off the stack and assigns valid colors.
- **Go Deeper:** Notice Briggs's *optimistic coloring* improvement: a node pushed as a "potential spill" might still get a valid color when popped if two of its neighbors ended up sharing the same color! Only if no color is available does it become an *actual spill*.
- **Likely Follow-Up:** *How do you choose which node to spill?* Minimize `spill_cost / degree`, where `spill_cost` weights uses inside loops higher (e.g., $10^{\text{loop\_depth}}$).
- **Common Trap:** Assuming Chaitin-Briggs is an exact exponential solver—it is a fast heuristic.
</details>

<details>
<summary>4. [Intermediate] Compare Graph Coloring vs. Linear Scan Register Allocation.</summary>

- **Concise Answer (2–5 sentences):** **Graph Coloring** builds a full interference graph and colors it, yielding high-quality register assignments and easy **coalescing** of copy instructions, at $O(V^2)$ worst-case cost. **Linear Scan** flattens the CFG into linear intervals `[start, end]` and greedily assigns registers in a single pass ($O(n \log n)$), making it much faster for JIT compilers at the cost of slightly more spills.
- **Go Deeper:** LLVM's default `RegAllocGreedy` is actually a hybrid: it works on live intervals like linear scan, but prioritizes hot/short intervals and supports **live-range splitting** rather than spilling an entire variable across a whole function.
- **Likely Follow-Up:** *Why do JITs prefer Linear Scan?* Because compilation happens at runtime on the user's critical path, where a 10x faster allocator beats a 2% runtime speedup.
- **Common Trap:** Thinking Linear Scan cannot handle loops—it extends each variable's interval to cover the entire loop body so values aren't overwritten on back-edges.
</details>

<details>
<summary>5. [Intermediate] What is the Phase-Ordering Problem between Register Allocation and Instruction Scheduling?</summary>

- **Concise Answer (2–5 sentences):** Scheduling *before* register allocation reorders independent instructions to execute in parallel, which keeps more values alive simultaneously—**increasing register pressure** and causing more stack spills. Allocating registers *before* scheduling reuses the same physical registers for unrelated variables, creating **false (WAR/WAW) dependencies** that block the scheduler from reordering them.
- **Go Deeper:** Production compilers solve this by running **two scheduling passes**: a pre-RA scheduler (tuned to be register-pressure-aware) and a post-RA scheduler (cleaning up pipeline stalls and spill loads).
- **Likely Follow-Up:** *Why does SSA help pre-RA scheduling?* Because in SSA, there are no false anti-dependencies (WAR) or output-dependencies (WAW)—only true data dependencies (RAW)!
- **Common Trap:** Thinking the back-end phases can be run in any order with identical results.
</details>

<details>
<summary>6. [Intermediate] How does Instruction Selection work with Maximal Munch vs. Dynamic Programming (BURS)?</summary>

- **Concise Answer (2–5 sentences):** Given an expression tree (e.g., `MEM[ADD(r1, MUL(r2, 4))]`), **Maximal Munch** starts at the root and greedily picks the largest target instruction tile that matches, then recurses on leftover subtrees. **Dynamic Programming (BURS)** computes the minimum-cost tiling bottom-up across the entire tree, finding the globally optimal instruction selection in $O(n)$ time.
- **Go Deeper:** Maximal Munch can miss a cheaper overall tiling if a slightly smaller root tile enables a much larger combined instruction below it, though in practice both perform well on RISC/CISC trees.
- **Likely Follow-Up:** *Why is instruction selection NP-Hard on DAGs instead of trees?* Because shared subexpressions in a DAG force decisions about whether to materialize a shared node into a register or recompute it inside multiple tiles.
- **Common Trap:** Confusing Maximal Munch in *lexing* (longest token) with Maximal Munch in *instruction selection* (largest tree tile)—same greedy principle, different domain.
</details>

<details>
<summary>7. [Advanced] What is Caller-Saved vs. Callee-Saved in an ABI, and how does Register Allocation use them?</summary>

- **Concise Answer (2–5 sentences):** Under a platform ABI (like System V AMD64), **caller-saved (volatile)** registers may be clobbered by any function call, so the caller must save them if needed after the call. **Callee-saved (non-volatile)** registers must be preserved by any function that uses them (saving/restoring them in its prologue/epilogue).
- **Go Deeper:** A smart register allocator places variables that are **live across a function call** into **callee-saved** registers (avoiding save/restore around every call inside a loop), and short-lived variables *between* calls into **caller-saved** registers (avoiding prologue/epilogue overhead).
- **Likely Follow-Up:** *How is this modeled in the interference graph?* A function call instruction is treated as **defining (clobbering)** all caller-saved physical registers, so any variable live across the call automatically interferes with all caller-saved registers!
- **Common Trap:** Thinking all registers must be saved on every function call.
</details>

<details>
<summary>8. [Advanced] Why is Register Allocation in SSA form theoretically easier (chordal graphs)?</summary>

- **Concise Answer (2–5 sentences):** A remarkable theorem (Hack, 2006) shows that the interference graph of a program in **SSA form** is always a **chordal graph** (no induced cycle of length $\ge 4$). While $K$-coloring arbitrary graphs is NP-Complete, optimal $K$-coloring of a chordal graph is solvable in **polynomial time** ($O(V + E)$) using Maximum Cardinality Search!
- **Go Deeper:** Even though coloring an SSA interference graph without spills is in P, deciding *which* variables to spill (or insert spill/reload code) to minimize runtime cost when chromatic number $> K$ remains NP-Hard.
- **Likely Follow-Up:** *If SSA coloring is in P, why do we still get spills?* Because if 20 variables are simultaneously live on a 16-register CPU, the graph's clique size is 20 $> 16$—no 16-coloring exists without spilling or splitting live ranges.
- **Common Trap:** Claiming chordal graph coloring eliminates the need for spilling heuristics.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given $K = 2$ registers (`R1`, `R2`), can the interference graph with edges `(a, b), (b, c), (c, d), (d, a)` (a 4-cycle) be colored without spilling? What about `(a, b), (b, c), (c, a)` (a triangle)?
- **Solution:**
  - **4-cycle:** **Yes!** Assign `a = R1, b = R2, c = R1, d = R2`. (Even cycles are 2-colorable / bipartite. Note: Chaitin-Briggs simplification gets stuck because all degrees are 2, so it picks one potential spill—and optimistic coloring succeeds!)
  - **Triangle ($K_3$):** **No!** A 3-clique requires 3 colors; with $K = 2$, at least one variable must spill to the stack.

**Problem 2:** In x86-64, suppose `x` is used before and after a `call foo()` inside a hot loop. Should the register allocator prefer a caller-saved register (`rcx`) or a callee-saved register (`rbx`) for `x`?
- **Solution:** Prefer **`rbx` (callee-saved)**, because `rbx` is saved/restored once in the enclosing function's prologue/epilogue rather than on every iteration of the hot loop around `call foo()`.

## 14. Further Reading
- [Cooper & Torczon — Engineering a Compiler (Ch. 11–13)](https://en.wikipedia.org/wiki/Engineering_a_Compiler)
- [LLVM Code Generator Documentation](https://llvm.org/docs/CodeGenerator.html)
- [Wikipedia — Register Allocation & Chaitin's Algorithm](https://en.wikipedia.org/wiki/Register_allocation)

---
**Navigation:** [Previous: Intermediate Code and Optimisation](./08-intermediate-code-and-optimisation.md) | [Module Index](./README.md) | [Next: —](#)
