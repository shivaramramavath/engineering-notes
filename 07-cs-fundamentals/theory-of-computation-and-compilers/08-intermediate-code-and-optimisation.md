# Intermediate Code and Optimisation

> **Summary:** Intermediate Representations (like ASTs, Three-Address Code, and SSA form) provide a clean, target-independent IR on which middle-end passes perform optimizations such as constant folding, copy propagation, loop-invariant code motion, and dead-code elimination.

| Attribute | Details |
| :--- | :--- |
| **Subject** | TOC & Compilers |
| **Level** | Intermediate |
| **Prerequisites** | [Symbol Tables and Semantic Analysis](./07-symbol-tables-and-semantic-analysis.md) |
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
**Intermediate Representation (IR)** is the compiler's internal representation of a program between the front-end and back-end. The three most common forms are:
1. **Abstract Syntax Tree (AST):** Tree reflecting source expressions and control flow.
2. **Three-Address Code (TAC):** Linear sequence of simple instructions with at most one operator and three operands (`x = y op z`, `if x goto L`), partitioned into **Basic Blocks** inside a **Control-Flow Graph (CFG)**.
3. **Static Single Assignment (SSA) Form:** A refinement of TAC where **every variable is assigned exactly once**, using **$\phi$ (phi) nodes** at control-flow merge points to select the right version of a variable.

**Middle-End Optimization** transforms IR $\to$ IR to reduce execution time, code size, or memory traffic while preserving observable behavior.

## 2. Why It Exists
- **Simplifying Dataflow Analysis:** In raw ASTs or mutable TAC, tracking where a variable was last modified requires complex reaching-definitions analysis across loops and branches. In **SSA**, every variable has a single definition, making use-def chains trivial ($O(1)$ lookup)!
- **Enabling Composable Optimizations:** Simple passes (Constant Folding, Copy Propagation, Dead-Code Elimination) feed into one another in a fixed-point loop to drastically simplify code—especially code generated from abstractions like C++ templates, Rust iterators, or inline functions.

## 3. Intuition & Analogy
Think of **cleaning up a messy recipe before cooking**:
- **Three-Address Code** breaks complex sentences ("preheat, chop onions, and sauté while boiling water") into atomic one-step instructions (`t1 = chop(onions)`).
- **SSA Form** is like **never reusing the same bowl name**: instead of overwriting `bowl` five times, you label them `bowl_1`, `bowl_2`, `bowl_3`. If two branches of the recipe merge ("if spicy use `bowl_1`, else `bowl_2`"), a **`phi` node** says `bowl_3 = phi(bowl_1, bowl_2)`. Because `bowl_1` is never overwritten, you immediately know what's inside it anywhere in the recipe!

## 4. How It Works
Source code is lowered to a CFG of Basic Blocks in SSA form, then optimized iteratively:

```mermaid
flowchart LR
    AST["AST / HIR"] -->|"Lower expressions"| TAC["Three-Address Code<br/>(Basic Blocks + CFG)"]
    TAC -->|"Rename vars + insert phi()"| SSA["SSA Form<br/>(Def-Use Chains)"]
    SSA -->|"Loop: Const Fold, CSE, LICM, DCE"| OPT["Optimised SSA IR"]
    OPT -->|"De-SSA (phi elimination)"| BE["Back-End Code Gen"]
```

### Core Middle-End Optimizations
- **Constant Folding & Propagation:** Evaluate `2 * 3` at compile time (`6`), and substitute known constants (`x = 6; y = x + 1` $\to$ `y = 7`).
- **Common Subexpression Elimination (CSE):** If `a + b` is computed twice with neither `a` nor `b` modified, reuse the first result.
- **Dead-Code Elimination (DCE):** Remove instructions whose results are never used (dead stores) and unreachable basic blocks (e.g., `if (false) { ... }`).
- **Loop-Invariant Code Motion (LICM):** Hoist computations inside a loop whose operands don't change across iterations to the loop pre-header.
- **Function Inlining:** Replace a call site with the callee's body, eliminating call overhead and exposing cross-function constant folding/DCE.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Three-Address Code (TAC)** | Linear IR with instructions of the form `dst = src1 op src2`. |
| **Basic Block** | Maximal straight-line sequence of instructions with **one entry** (first instruction) and **one exit** (last instruction, e.g., branch/return). |
| **Control-Flow Graph (CFG)** | Directed graph where nodes are Basic Blocks and edges represent possible jumps/branches. |
| **SSA (Static Single Assignment)** | IR property where every variable has **exactly one static assignment** in the entire function. |
| **$\phi$ (Phi) Function** | Pseudo-instruction `x3 = phi(x1, x2)` at a CFG merge block that selects `x1` or `x2` depending on which predecessor block executed. |
| **Dominance Frontier** | The set of blocks where a node $d$'s dominance ends—exact locations where $\phi$ nodes must be placed during SSA construction. |
| **Dead-Code Elimination (DCE)** | Removing unreachable blocks or instructions whose computed values have zero live uses. |
| **Peephole Optimization** | Sliding a small window (2–5 instructions) to replace local patterns (e.g., `x = x + 0` $\to$ nothing, `x * 2` $\to$ `x << 1`). |

## 6. Worked Example / Numerical
**Problem:** Convert the code below into **SSA form**, then apply **Constant Propagation + Dead-Code Elimination (DCE)**:
```text
x = 5;
y = 1;
if (cond) {
    x = x + 2;
} else {
    y = 10;
}
z = x + y;
w = z * 0;
return z;
```

**Step 1: Lower to SSA Form (with $\phi$ nodes at the merge block)**
```text
B0 (entry):
    x1 = 5
    y1 = 1
    if cond goto B1 else goto B2

B1 (then):
    x2 = x1 + 2        // x2 = 5 + 2
    goto B3

B2 (else):
    y2 = 10
    goto B3

B3 (merge):
    x3 = phi(B1: x2, B2: x1)
    y3 = phi(B1: y1, B2: y2)
    z1 = x3 + y3
    w1 = z1 * 0
    return z1
```

**Step 2: Constant Propagation & Folding**
- In `B1`: `x2 = 5 + 2` $\to$ `x2 = 7`.
- In `B3`: `w1 = z1 * 0` $\to$ `w1 = 0`.

**Step 3: Dead-Code Elimination (DCE)**
- `w1` is never used anywhere (not returned, no side effects) $\to$ **delete `w1 = 0`!**
- Final optimized SSA:
  - `B1`: `x2 = 7`
  - `B2`: `y2 = 10`
  - `B3`: `x3 = phi(7, 5)`, `y3 = phi(1, 10)`, `z1 = x3 + y3`, `return z1`.

## 7. Advantages, Disadvantages & Trade-Offs
- **SSA Advantages:** Makes constant propagation, dead-code elimination, and global value numbering dramatically simpler and faster ($O(n)$ via def-use chains); removes false anti/output dependencies.
- **SSA Disadvantages:** Extra step to construct (computing dominator trees & dominance frontiers) and extra step to **destruct** (lowering $\phi$ nodes into register copies before machine code generation, which can hit the "lost copy" or "swap" problem on parallel copies).
- **Optimization Trade-Offs:** Aggressive inlining and loop unrolling increase speed but cause **code bloat** (hurting instruction-cache locality) and longer compile times.

## 8. Comparison Table
| IR Type | Structure | Best For | Used By |
| :--- | :--- | :--- | :--- |
| **AST (High-Level)** | Tree | Parsing, type checking, refactoring | Clang AST, `tsc`, Babel |
| **Three-Address Code (TAC)** | Linear list in Basic Blocks | Simple codegen, educational compilers | Classic Dragon Book, early GCC |
| **SSA Form (Mid-Level)** | CFG of Basic Blocks + $\phi$ nodes | Dataflow & scalar optimizations | **LLVM IR**, **GCC GIMPLE**, **Go SSA**, **V8 TurboFan** |
| **Stack-Based Bytecode** | Implicit operand stack | Compact transmission, portable VMs | JVM Bytecode, WebAssembly, CPython |

## 9. Real-World Usage
- **LLVM IR:** Typed, SSA-based three-address IR used by Clang, Rust, Swift, Julia, and Zig. Every optimization pass (`instcombine`, `sroa`, `gvn`, `dce`, `licm`) operates on LLVM IR.
- **V8 TurboFan / HotSpot C2:** Modern JIT compilers use a **Sea-of-Nodes** SSA graph (combining dataflow and control-flow edges in one graph) for rapid optimization.
- **WebAssembly (Wasm):** A portable stack-based IR designed for compact binary size and fast validation/JIT compilation in browsers.

## 10. Common Misconceptions
1. **"SSA means a variable can only be assigned once at *runtime* (no loops!)."** — **False!** SSA means **Static** Single Assignment (once in the *program text*). Inside a loop, the same static instruction `i2 = i1 + 1` executes on every iteration, with a $\phi$ node `i1 = phi(entry: 0, loop_body: i2)` at the loop header!
2. **"`phi` nodes are real CPU instructions."** — **False!** A $\phi$ node is a conceptual IR construct. Before emitting assembly, the compiler **lowers** $\phi$ nodes by placing `mov` copies at the ends of predecessor blocks (or coalescing them into the same register).
3. **"Dead-code elimination removes *all* unused code, even if it has side effects."** — **False!** If `f()` writes to disk or modifies global state, `x = f()` cannot be deleted even if `x` is unused—only the dead *assignment* can be ignored if `f()`'s side effects are preserved.
4. **"Running optimization passes once is enough."** — False! Optimizations unlock each other (e.g., inlining exposes constants $\to$ constant folding makes a branch `if (false)` $\to$ DCE removes the dead branch $\to$ a variable now has only one use $\to$ more folding), so compilers run passes in a **pass pipeline / fixed-point loop**.

## 11. Quick Revision
- **IR Spectrum:** AST (high-level) $\to$ TAC (linear, basic blocks) $\to$ SSA (single static def per var + $\phi$ nodes) $\to$ Machine IR.
- **Basic Block:** Single-entry, single-exit straight-line code; nodes in a **CFG**.
- **SSA Benefits:** Instant def-use chains; eliminates false dependencies; simplifies DCE, GVN, and Sparse Conditional Constant Propagation (SCCP).
- **Classic Optimizations:** Constant folding, CSE, Copy propagation, DCE, LICM, Inlining, Strength reduction (`x * 8` $\to$ `x << 3`).
- **1-Minute Spoken Interview Answer:** "Intermediate representations bridge the front-end and back-end, with Three-Address Code and Static Single Assignment—or SSA—being the workhorses of modern optimizers. In TAC, expressions are broken into atomic instructions grouped into single-entry, single-exit Basic Blocks inside a Control-Flow Graph. SSA refines TAC so every variable is assigned statically once, using phi nodes at control-flow merge points to select the incoming version. Because every variable has a single definition, optimizations like constant propagation, common subexpression elimination, loop-invariant code motion, and dead-code elimination become much faster and cleaner."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is a Basic Block and a Control-Flow Graph (CFG)?</summary>

- **Concise Answer (2–5 sentences):** A **Basic Block** is a maximal straight-line sequence of instructions with a **single entry point** (the first instruction) and a **single exit point** (the last instruction, such as a jump, branch, or return). If the first instruction executes, all instructions in the block execute sequentially. A **Control-Flow Graph (CFG)** is a directed graph whose nodes are basic blocks and whose edges represent possible control transfers between them.
- **Go Deeper:** Basic blocks are identified using **leaders**: (1) the first instruction, (2) any target of a jump/branch, and (3) any instruction immediately following a jump/branch.
- **Likely Follow-Up:** *Why do compilers split code into basic blocks?* Local optimizations (like local CSE and peephole) are trivial inside a basic block because there are no internal branches.
- **Common Trap:** Allowing a jump target in the *middle* of a basic block—that splits it into two basic blocks!
</details>

<details>
<summary>2. [Basic] What is Static Single Assignment (SSA) form, and what problem do $\phi$ nodes solve?</summary>

- **Concise Answer (2–5 sentences):** In **SSA form**, every variable in the IR is assigned **at most once** in the static program text (e.g., `x1`, `x2` instead of reassigning `x`). When control flow merges from two branches (like after an `if/else`) that assigned different versions `x1` and `x2`, a **$\phi$ (phi) node** `x3 = phi(x1, x2)` selects whichever version came from the predecessor block that actually executed.
- **Go Deeper:** Without $\phi$ nodes, you couldn't maintain the single-assignment rule across branches or loops.
- **Likely Follow-Up:** *How do $\phi$ nodes become machine code?* During SSA destruction (just before/after register allocation), $\phi$ nodes are replaced by copy (`mov`) instructions in the respective predecessor blocks (or eliminated if coalesced into the same physical register).
- **Common Trap:** Thinking SSA means a variable can only be assigned once at *runtime* (forgetting that loops execute the same static assignment multiple times).
</details>

<details>
<summary>3. [Intermediate] Explain Constant Folding vs. Constant Propagation vs. Dead-Code Elimination.</summary>

- **Concise Answer (2–5 sentences):** **Constant Folding** evaluates constant expressions at compile time (e.g., `3 * 4` $\to$ `12`). **Constant Propagation** substitutes a known constant value of a variable into its uses (`x = 12; y = x + 1` $\to$ `y = 12 + 1`). **Dead-Code Elimination (DCE)** deletes unreachable blocks and instructions whose results have no live uses (and no side effects).
- **Go Deeper:** Combining all three with CFG reachability in SSA gives **Sparse Conditional Constant Propagation (SCCP)**, which simultaneously folds constants and prunes unreachable branches (e.g., `if (x == 5)` when `x` is proven `5`).
- **Likely Follow-Up:** *Why can't DCE delete a call to `printf("hi")` even if its return value is unused?* Because `printf` has observable side effects (I/O).
- **Common Trap:** Confusing constant folding (computing `3 * 4`) with constant propagation (replacing `x` with `12`).
</details>

<details>
<summary>4. [Intermediate] What is Loop-Invariant Code Motion (LICM), and when is it unsafe to hoist an expression out of a loop?</summary>

- **Concise Answer (2–5 sentences):** **LICM** detects computations inside a loop whose operands do not change across iterations (loop-invariant) and moves them to a **loop pre-header** before the loop begins, turning $N$ evaluations into 1. It is **unsafe** to hoist if the expression has side effects, could trap/fault (e.g., division by zero or null dereference) when the loop might execute 0 times, or modifies memory aliased inside the loop.
- **Go Deeper:** For example, hoisting `x = a / b` out of `while (cond) { ... }` when `cond` is initially `false` and `b == 0` would introduce a crash that never happened in the original program!
- **Likely Follow-Up:** *How do compilers safely hoist invariant code out of `while` loops?* By transforming `while (cond) { body }` into `if (cond) { do { body } while (cond); }` (**loop inversion**), guaranteeing the pre-header only runs if the loop runs at least once.
- **Common Trap:** Hoisting any invariant expression blindly without checking 0-trip count safety and potential exceptions.
</details>

<details>
<summary>5. [Intermediate] Why is Alias Analysis critical for middle-end optimizations?</summary>

- **Concise Answer (2–5 sentences):** In languages with pointers or references (C, C++, Java), two different pointer expressions (`*p` and `*q`) might point to the **same memory address** (aliasing). Without proving `*p` and `*q` cannot alias, the compiler cannot safely keep `*p` in a register across a write to `*q`, nor reorder loads/stores.
- **Go Deeper:** This is why C has the `restrict` keyword (and Rust's `&mut T` guarantees **no aliasing** by type system!), unlocking aggressive vectorization and load/store elimination that C/C++ compilers otherwise cannot prove.
- **Likely Follow-Up:** *What is Strict Aliasing in C/C++?* The rule that pointers of unrelated types (e.g., `int*` and `float*`) are assumed not to alias, allowing the optimizer to skip redundant reloads.
- **Common Trap:** Assuming SSA automatically tracks memory/heap locations—SSA only gives single-assignment names to *virtual registers/scalars*, not arbitrary pointer-dereferenced memory (unless using MemorySSA).
</details>

<details>
<summary>6. [Intermediate] Why is Function Inlining often called the "mother of all optimizations"?</summary>

- **Concise Answer (2–5 sentences):** Function inlining not only removes call/return overhead (stack frame setup, register saves, branch prediction miss), but more importantly **exposes the callee's body to the caller's context**. Once inlined, constant arguments propagate into the callee, branches fold away, and dead code disappears.
- **Go Deeper:** For example, calling `sort(arr, cmp)` with a known comparator function allows inlining `cmp`, eliminating indirect function-pointer calls and enabling loop vectorization.
- **Likely Follow-Up:** *What is the main risk of aggressive inlining?* **Code bloat** (icache misses, larger binaries) and increased compile time—so compilers use cost-model heuristics (callee size, call-site hotness).
- **Common Trap:** Thinking inlining only saves the `call`/`ret` instruction overhead.
</details>

<details>
<summary>7. [Advanced] Where are $\phi$ nodes placed when converting a CFG into Minimal SSA form?</summary>

- **Concise Answer (2–5 sentences):** A $\phi$ node for variable `v` is placed at the **Iterated Dominance Frontier ($\text{DF}^+$)** of all blocks that assign to `v`. Intuitively, block `B` dominates block `Y` if every path from entry to `Y` goes through `B`; the **dominance frontier** of `B` is the set of blocks just where `B`'s dominance stops (where another path merges in).
- **Go Deeper:** Cytron et al.'s algorithm computes the dominator tree in near-linear time (Lengauer-Tarjan), computes dominance frontiers, places $\phi$ nodes, and then does a single DFS pass over the dominator tree to rename variables using per-variable version stacks.
- **Likely Follow-Up:** *What is "Pruned SSA"?* Minimal SSA may place $\phi$ nodes for variables that are dead at the merge point; Pruned SSA runs liveness analysis first and omits $\phi$ nodes for dead variables.
- **Common Trap:** Saying "place $\phi$ nodes at *every* merge block for *every* variable"—that's valid but horrendously wasteful compared to dominance frontiers.
</details>

<details>
<summary>8. [Advanced] What is Strength Reduction, and how does it optimize loops?</summary>

- **Concise Answer (2–5 sentences):** **Strength Reduction** replaces an expensive operation with a mathematically equivalent cheaper one—most famously replacing integer multiplication by a power of two (`x * 8`) with a bit-shift (`x << 3`), or inside loops, replacing an **induction-variable multiplication** (`i * 4` on every iteration) with an **addition** (`p += 4`).
- **Go Deeper:** In array indexing `a[i]` inside `for (i = 0; i < n; i++)`, the address `base + i * 4` is strength-reduced to a pointer `p` initialized to `base` and incremented by `4` each iteration, eliminating the multiply instruction inside the loop body.
- **Likely Follow-Up:** *What if `i` is signed and could overflow in C?* Because signed integer overflow is UB in C, the optimizer can safely assume `i` doesn't wrap and perform induction-variable strength reduction.
- **Common Trap:** Only mentioning bit-shifts (`x << 1`) and missing loop induction-variable strength reduction.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Identify the **leaders** and **Basic Blocks** in the following Three-Address Code:
```text
1: i = 0
2: if i >= n goto 6
3: t1 = a[i]
4: sum = sum + t1
5: i = i + 1
6: goto 2
7: return sum
```
*(Correction: standard loop has `6: goto 2` before `7: return sum`, where line 2 jumps to `7` on exit.)*
Assuming `2: if i >= n goto 7`:
- **Solution:**
  - Leaders:
    - Line `1` (first instruction)
    - Line `2` (target of `goto 2` at line 6)
    - Line `3` (immediately follows conditional branch at line 2)
    - Line `7` (target of branch at line 2, and follows `goto 2` at line 6)
  - Basic Blocks:
    - `B1`: `[1]`
    - `B2`: `[2]`
    - `B3`: `[3, 4, 5, 6]`
    - `B4`: `[7]`

**Problem 2:** Apply **Dead-Code Elimination** and **Constant Folding** to:
```text
a = 10
b = a + 5
c = b * 2
d = a + 1
return c
```
- **Solution:**
  1. Constant fold/propagate: `a = 10`, `b = 15`, `c = 30`, `d = 11`, `return 30`.
  2. `a`, `b`, `c`, `d` are all unused after `return 30`!
  3. DCE eliminates everything except **`return 30`**.

## 14. Further Reading
- [LLVM Language Reference Manual (SSA IR)](https://llvm.org/docs/LangRef.html)
- [Cytron et al. (1991) — Efficiently Computing Static Single Assignment Form](https://en.wikipedia.org/wiki/Static_single-assignment_form)
- [Cooper & Torczon — Engineering a Compiler (Ch. 8–10)](https://en.wikipedia.org/wiki/Engineering_a_Compiler)

---
**Navigation:** [Previous: Symbol Tables and Semantic Analysis](./07-symbol-tables-and-semantic-analysis.md) | [Module Index](./README.md) | [Next: Code Generation Overview](./09-code-generation-overview.md)
