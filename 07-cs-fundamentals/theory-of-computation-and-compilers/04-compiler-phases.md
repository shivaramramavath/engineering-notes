# Compiler Phases: Front-End, Middle-End, and Back-End

> **Summary:** A compiler translates high-level source code into machine code through a modular pipeline divided into a language-specific front-end (analysis), a target-independent middle-end (IR optimization), and a hardware-specific back-end (synthesis).

| Attribute | Details |
| :--- | :--- |
| **Subject** | TOC & Compilers |
| **Level** | Beginner |
| **Prerequisites** | [Complexity Classes: P, NP, NP-Complete, NP-Hard](./03-complexity-classes-p-np.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–30 min |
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
A **compiler** is a program that translates source code written in a high-level language (e.g., C, Rust, TypeScript) into an equivalent lower-level target representation (e.g., x86-64 machine code, WebAssembly, JVM bytecode). Rather than doing this in one monolithic step, modern compilers split the job into three major stages—**Front-End**, **Middle-End**, and **Back-End**—spanning six classic phases:
1. **Front-End (Analysis):** Lexical Analysis $\to$ Syntax Analysis (Parsing) $\to$ Semantic Analysis $\to$ IR Generation.
2. **Middle-End (Optimization):** Machine-independent optimizations on Intermediate Representation (IR), such as constant folding, dead-code elimination, and loop-invariant code motion.
3. **Back-End (Synthesis):** Instruction Selection $\to$ Register Allocation $\to$ Instruction Scheduling $\to$ Machine Code Emission.

## 2. Why It Exists
- **Solving the $M \times N$ Problem:** Without a shared IR and clean front-end/back-end separation, supporting $M$ languages across $N$ CPU architectures would require $M \times N$ separate compilers. With a common IR (like LLVM IR), it requires only **$M + N$** components ($M$ front-ends + $N$ back-ends).
- **Separation of Concerns:** Language semantics (type rules, scoping) are decoupled from hardware quirks (register count, SIMD instructions, pipeline latencies).
- **Reusability of Optimizations:** Optimizations written once in the middle-end benefit every language and every target CPU.

## 3. Intuition & Analogy
Think of **translating technical books across languages using an international standard blueprint (Esperanto/diagram)**:
- **Front-End (Reader):** Reads Japanese text, breaks sentences into words (lexer), diagrams grammar (parser), checks that terms make logical sense (semantic analyzer), and writes a clean universal outline (IR).
- **Middle-End (Editor):** Tightens the universal outline—removes redundant paragraphs and simplifies repetitive examples—without knowing whether the final book will be printed in English or Spanish.
- **Back-End (Translator/Typesetter):** Converts the polished outline into idiomatic Spanish (instruction selection), fits it neatly onto page margins (register allocation), and prints the final book (machine code).

## 4. How It Works
The complete compilation pipeline, showing how the **Symbol Table** and **Error Handler** interact with every phase:

```mermaid
flowchart LR
    SRC["Source Code"] --> LEX["1. Lexical Analysis<br/>(Tokens)"]
    LEX --> PAR["2. Syntax Analysis<br/>(Parse Tree / AST)"]
    PAR --> SEM["3. Semantic Analysis<br/>(Type Check + Symbol Table)"]
    SEM --> IRG["4. IR Generation<br/>(TAC / SSA IR)"]
    IRG --> OPT["5. Middle-End Optimiser<br/>(Machine-Independent IR)"]
    OPT --> CG["6. Back-End Code Gen<br/>(Inst Select, Reg Alloc, Sched)"]
    CG --> OBJ["Target Machine Code"]
```

- **Front-End:** Checks *validity* (lexical, syntactic, semantic errors) and produces IR. Depends on the **source language**, independent of the target CPU.
- **Middle-End:** Transforms IR $\to$ IR to improve speed, code size, or energy without changing observable behavior. Independent of *both* source language and target CPU.
- **Back-End:** Maps IR to target ISA instructions, allocates finite CPU registers, schedules instructions for the CPU pipeline, and emits assembly/object code. Depends on the **target CPU**, independent of the source language.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Front-End** | Phases that analyze source code (lexing, parsing, semantic checks) and emit IR. |
| **Middle-End** | Machine-independent optimization passes operating on IR (e.g., LLVM `opt`). |
| **Back-End** | Target-specific phases that generate assembly/machine code (instruction selection, register allocation). |
| **IR (Intermediate Representation)** | Internal data structure (AST, Three-Address Code, SSA) bridging front-end and back-end. |
| **Symbol Table** | Data structure tracking identifiers, their types, scopes, and memory offsets across phases. |
| **Pass vs. Phase** | A *phase* is a logical stage (e.g., parsing); a *pass* is one complete traversal over the program representation (multiple phases can be combined in one pass). |
| **AOT vs. JIT** | **Ahead-of-Time** compiles before execution (GCC, Rustc); **Just-In-Time** compiles hot code paths at runtime (V8, JVM HotSpot). |
| **Linker & Assembler** | Post-compiler tools: assembler turns `.s` into `.o` object files; linker resolves external symbols into an executable. |

## 6. Worked Example / Numerical
**Problem:** Trace the statement `position = initial + rate * 60;` (where `position`, `initial`, `rate` are `float`s) through all compiler phases.

1. **Lexical Analysis (Tokens):**
   `[ID("position"), ASSIGN, ID("initial"), PLUS, ID("rate"), MUL, INT_LIT(60), SEMI]`
2. **Syntax Analysis (AST):**
   `Assign(position, Add(initial, Mul(rate, 60)))` (respecting `*` higher precedence than `+`).
3. **Semantic Analysis (Type Checking & Coercion):**
   Looks up `position`, `initial`, `rate` in the Symbol Table $\to$ all `float`. Inserts implicit conversion `int_to_float(60)`:
   `Assign(position, Add(initial, Mul(rate, int_to_float(60))))`
4. **IR Generation (Three-Address Code):**
   ```text
   t1 = int_to_float(60)
   t2 = rate * t1
   t3 = initial + t2
   position = t3
   ```
5. **Middle-End Optimization (Constant Folding & Copy Propagation):**
   ```text
   t1 = rate * 60.0
   position = initial + t1
   ```
6. **Back-End Code Generation (x86-64-like pseudocode):**
   ```text
   MULSS xmm0, [rate], [const_60_0]
   ADDSS xmm0, [initial]
   MOVSS [position], xmm0
   ```

## 7. Advantages, Disadvantages & Trade-Offs
- **3-Stage Architecture Advantage:** $M + N$ modularity; clean separation between language rules and CPU details; reusable middle-end optimizations.
- **Disadvantage:** Memory and compile-time overhead from building and lowering multiple IRs (e.g., Clang AST $\to$ LLVM IR $\to$ SelectionDAG $\to$ MachineInstr).
- **Single-Pass vs. Multi-Pass:** Single-pass compilers (like classic Pascal or TCC) are blazingly fast ($O(n)$ memory/time) but cannot perform global optimizations (like loop-invariant code motion or global register allocation). Multi-pass compilers produce much faster executables at the cost of slower compilation.

## 8. Comparison Table
| Aspect | Front-End | Middle-End | Back-End |
| :--- | :--- | :--- | :--- |
| **Depends On** | Source Language | Neither (IR-to-IR) | Target Architecture (ISA) |
| **Primary Goal** | Validate syntax/types & lower to IR | Improve performance/size safely | Map IR to fast native instructions |
| **Key Data Structures** | Tokens, Parse Tree/AST, Symbol Table | CFG, SSA IR, Dominator Tree | DAG, Interference Graph, MachineInstr |
| **Example Failure** | Syntax error, Type mismatch | (Rarely fails; internal assertions) | Out of registers (spills), unsupported ISA |
| **Examples** | `clang`, `rustc` front-end, `javac` | LLVM `opt` passes, GCC GIMPLE | LLVM `llc` (x86/ARM), GCC RTL |

## 9. Real-World Usage
- **LLVM Architecture:** Clang (C/C++), `rustc` (Rust), Swift, and Julia all act as **front-ends** emitting **LLVM IR**, sharing the exact same middle-end optimizers and x86/ARM/RISC-V/WebAssembly **back-ends**.
- **GCC Architecture:** Uses GENERIC $\to$ **GIMPLE** (middle-end SSA IR) $\to$ **RTL** (Register Transfer Language back-end).
- **JIT Compilers (V8, HotSpot, PyPy):** Start with an interpreter or fast baseline compiler (minimal middle-end) and promote hot functions to an optimizing compiler (Sea-of-Nodes / SSA IR) using runtime profiling feedback.
- **Transpilers (Babel, `tsc`):** Source-to-source compilers that stop after AST/semantic analysis and emit another high-level language (JS) instead of machine code.

## 10. Common Misconceptions
1. **"A compiler always outputs machine code directly."** — False! Compilers can target bytecode (JVM, Python `.pyc`, WebAssembly), another high-level language (transpilers), or assembly text (`.s`) handed to an assembler.
2. **"Phase and Pass mean the same thing."** — False! A *phase* is a conceptual step (lexing, parsing, type-checking). A *pass* is one traversal over the code. A single-pass compiler runs lexing, parsing, and codegen in one interleaved pass.
3. **"The middle-end is optional—or is part of the front-end."** — In toy compilers it may be skipped, but in production compilers (GCC, LLVM) the middle-end is where 80%+ of performance gains happen.
4. **"Interpreter vs. Compiler is a strict binary."** — Modern runtimes (JVM, V8, .NET CLR) are **hybrids**: they parse to bytecode, interpret initially, and JIT-compile hot loops to native machine code.

## 11. Quick Revision
- **3 Stages:** Front-End (source-dependent), Middle-End (IR-to-IR, target-independent), Back-End (target-dependent).
- **6 Phases:** Lexing $\to$ Parsing $\to$ Semantic Analysis $\to$ IR Gen $\to$ Optimization $\to$ Code Gen.
- **$M + N$ Benefit:** Shared IR avoids writing $M \times N$ compilers.
- **Symbol Table & Error Handler:** Span across all front-end/middle-end phases.
- **1-Minute Spoken Interview Answer:** "A compiler translates high-level code to machine code in three main stages: the front-end, middle-end, and back-end. The front-end is language-specific and performs lexical analysis, parsing, and semantic type checking to build an Intermediate Representation, or IR. The middle-end is both language- and hardware-independent, running optimizations like dead-code elimination and constant folding on the IR. Finally, the back-end is hardware-specific, performing instruction selection, register allocation, and scheduling to emit native machine code. Splitting into these stages turns an M-languages-times-N-targets problem into an M-plus-N architecture, which is how frameworks like LLVM support Rust, Swift, and C++ on x86 and ARM."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the six phases of a compiler, and how are they grouped into front-end, middle-end, and back-end?</summary>

- **Concise Answer (2–5 sentences):** The front-end comprises (1) Lexical Analysis, (2) Syntax Analysis (Parsing), (3) Semantic Analysis, and (4) IR Generation. The middle-end performs (5) Machine-Independent Optimization on the IR. The back-end performs (6) Target Code Generation (instruction selection, register allocation, and scheduling).
- **Go Deeper:** The Symbol Table and Error Handler interact with nearly every phase—especially the front-end, where identifiers are declared, looked up, and type-checked.
- **Likely Follow-Up:** *Which phase catches `int x = "hello";`?* Semantic Analysis (type checking)—syntactically it is valid `type id = expr;`.
- **Common Trap:** Putting type checking in the Parser (CFG syntax rules cannot easily express "variable must be declared before use with matching type").
</details>

<details>
<summary>2. [Basic] Why do modern compilers use an Intermediate Representation (IR) instead of compiling directly to assembly?</summary>

- **Concise Answer (2–5 sentences):** A shared IR solves the $M \times N$ problem: supporting $M$ languages on $N$ CPU architectures only requires $M$ front-ends and $N$ back-ends ($M + N$ total) instead of $M \times N$ custom compilers. It also lets all languages share the same middle-end optimization passes.
- **Go Deeper:** Additionally, source-level ASTs are too high-level for dataflow optimizations, while assembly is too low-level and tied to fixed registers—IR hits the sweet spot.
- **Likely Follow-Up:** *Give an example of a real-world IR.* LLVM IR (SSA-based), GCC GIMPLE, JVM Bytecode, or WebAssembly.
- **Common Trap:** Thinking IR is only for interpreted/VM languages like Java—AOT native compilers like Clang and `rustc` rely heavily on IR.
</details>

<details>
<summary>3. [Basic] What is the difference between a compiler and an interpreter, and how does JIT compilation bridge them?</summary>

- **Concise Answer (2–5 sentences):** A compiler translates the entire program ahead-of-time into target code before execution, whereas an interpreter executes source/bytecode directly statement by statement. A **JIT (Just-In-Time)** compiler starts by interpreting (fast startup) and compiles frequently executed "hot" functions into native machine code at runtime using live profiling data.
- **Go Deeper:** Because a JIT sees actual runtime types and branch frequencies, it can sometimes perform speculative optimizations (like devirtualization and inline caching) that an AOT compiler cannot prove statically.
- **Likely Follow-Up:** *What is the downside of a JIT?* Warmup latency, higher memory usage (storing both IR/compiler and generated code), and runtime compilation pauses.
- **Common Trap:** Claiming interpreted languages are always slower than compiled languages in every scenario without mentioning JITs.
</details>

<details>
<summary>4. [Intermediate] What is the difference between a compiler "phase" and a compiler "pass"?</summary>

- **Concise Answer (2–5 sentences):** A **phase** is a logical transformation stage (e.g., lexing, parsing, type checking). A **pass** is a single complete traversal over the program's source or IR. Multiple phases can be combined into a single pass, or a single phase (like optimization) can take dozens of passes.
- **Go Deeper:** For example, a single-pass compiler runs lexing, parsing, and codegen in lockstep (the parser calls `nextToken()` on the lexer and emits code during reductions), whereas LLVM runs 50+ optimization passes in the middle-end alone.
- **Likely Follow-Up:** *Why can't a pure single-pass compiler easily handle forward references in C or Java?* Because calling a function before its declaration requires either forward prototypes (like C) or a second pass over the AST (like Java/Rust).
- **Common Trap:** Using "phase" and "pass" interchangeably.
</details>

<details>
<summary>5. [Intermediate] Which compiler phase catches each of these errors: (a) `int 123abc;`, (b) `if (x > 5 {`, (c) `x + "str"`, (d) division by zero at runtime?</summary>

- **Concise Answer (2–5 sentences):** (a) `123abc` is a **lexical error** (invalid identifier token). (b) Missing `)` in `if (x > 5 {` is a **syntax error** (caught by the parser). (c) `x + "str"` (assuming `x` is `int`) is a **semantic error** (type mismatch). (d) Division by zero with a runtime variable is generally a **runtime error** (though constant `1 / 0` may trigger a semantic/optimization warning).
- **Go Deeper:** Notice the hierarchy: lexical errors violate regular token rules; syntax errors violate context-free grammar rules; semantic errors violate context-sensitive rules (types, scopes, definiteness).
- **Likely Follow-Up:** *Can a compiler catch all division-by-zero bugs statically?* No, by Rice's Theorem / Halting Problem, exact runtime reachability and values are undecidable in general.
- **Common Trap:** Calling a type mismatch a "syntax error."
</details>

<details>
<summary>6. [Intermediate] Why do compilers have multiple IRs (e.g., High-level IR, Mid-level IR, Low-level IR) instead of just one?</summary>

- **Concise Answer (2–5 sentences):** Different optimizations need different levels of abstraction. High-level AST/HIR preserves language constructs (loops, generics, borrow-checking in Rust) needed for semantic checks; Mid-level SSA IR (like LLVM IR) is ideal for target-independent dataflow optimizations; Low-level IR (like MachineInstr) exposes physical registers and addressing modes for back-end scheduling.
- **Go Deeper:** For example, `rustc` uses HIR (desugared syntax) $\to$ THIR $\to$ MIR (borrow checking & Rust-specific optimizations) $\to$ LLVM IR $\to$ Machine Code.
- **Likely Follow-Up:** *Why couldn't Rust run its borrow checker directly on LLVM IR?* By the time code reaches LLVM IR, high-level lifetime and ownership semantics have been erased into raw pointers.
- **Common Trap:** Assuming every compiler has only one IR.
</details>

<details>
<summary>7. [Advanced] What is the difference between Link-Time Optimization (LTO) and normal per-file compilation?</summary>

- **Concise Answer (2–5 sentences):** Normally, each `.c`/`.rs` translation unit is compiled independently to machine code `.o` files, so the optimizer cannot inline functions or propagate constants across file boundaries. With **LTO**, the front-end/middle-end emits IR bitcode inside `.o` files, and the linker invokes the middle-end optimizer across the *entire program* before running the back-end.
- **Go Deeper:** Full LTO can be slow and memory-heavy on huge codebases, so modern toolchains use **ThinLTO**, which summarizes call graphs to parallelize cross-module inlining.
- **Likely Follow-Up:** *Why can't the linker optimize regular machine-code `.o` files as effectively?* High-level control flow, types, and SSA value relationships are lost once lowered to native assembly.
- **Common Trap:** Thinking the linker always performs full inlining and dead-code elimination by default without LTO enabled.
</details>

<details>
<summary>8. [Advanced] Why must compiler optimizations preserve "observable behavior," and what does the "as-if" rule mean?</summary>

- **Concise Answer (2–5 sentences):** Under the **"as-if" rule**, a compiler is free to transform, reorder, or delete any code as long as the program's *observable behavior* (I/O, `volatile` accesses, and defined return values) remains identical to unoptimized execution. Undefined behavior (UB) in languages like C/C++ has no guaranteed observable behavior, allowing optimizers to assume UB never happens.
- **Go Deeper:** For example, if `x + 1 > x` uses signed 32-bit integers in C (where signed overflow is UB), the compiler may fold it to `true`—even if `INT_MAX + 1` would wrap at the hardware level!
- **Likely Follow-Up:** *Why does `volatile` prevent certain optimizations?* Reading/writing a `volatile` memory address is treated as observable I/O, preventing the compiler from caching it in a register or eliminating repeated reads.
- **Common Trap:** Thinking the optimizer must execute every statement in the exact order written in source code.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Suppose a company wants to support 5 programming languages (C, Rust, Go, Swift, Zig) on 4 CPU architectures (x86-64, ARM64, RISC-V, WebAssembly). How many front-ends and back-ends are needed **with** a shared IR vs. **without** a shared IR?
- **Solution:**
  - *Without shared IR:* $5 \times 4 = 20$ full compilers.
  - *With shared IR:* $5 + 4 = 9$ components (5 front-ends + 4 back-ends), plus 1 shared middle-end.

**Problem 2:** Identify the earliest compiler phase that detects each issue in a C-like language:
1. `float x = 3.14.15;`
2. `return x + ;`
3. `int a = 5; int a = 6;`
- **Solution:**
  1. **Lexical Analysis** (malformed floating-point literal token).
  2. **Syntax Analysis / Parsing** (unexpected `;` after `+`).
  3. **Semantic Analysis** (duplicate declaration of `a` in the same scope, tracked in the Symbol Table).

## 14. Further Reading
- [LLVM Architecture — The Architecture of Open Source Applications](https://aosabook.org/en/v1/llvm.html)
- [Aho, Lam, Sethi, Ullman — Compilers: Principles, Techniques, and Tools (Dragon Book)](https://en.wikipedia.org/wiki/Compilers:_Principles,_Techniques,_and_Tools)
- [Crafting Interpreters — A Map of the Territory](https://craftinginterpreters.com/a-map-of-the-territory.html)

---
**Navigation:** [Previous: Complexity Classes (P, NP, NP-Complete, NP-Hard)](./03-complexity-classes-p-np.md) | [Module Index](./README.md) | [Next: Lexical Analysis](./05-lexical-analysis.md)
