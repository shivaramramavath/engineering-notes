# Theory of Computation & Compilers (`theory-of-computation-and-compilers/`)

> **Scope:** Automata & regular expressions (DFA/NFA/Pumping Lemma), context-free grammars & PDAs (CNF, CYK), Turing machines & decidability (Church-Turing, Halting Problem, Rice's Theorem), complexity classes (P, NP, NP-Complete, NP-Hard), compiler phases, lexical analysis, LL(1) & LR/LALR parsing, symbol tables & semantic analysis, SSA IR & optimizations, code generation (register allocation & instruction selection), 65+ interview Q&As, and cheatsheets.

## Contents
| # | Topic | Description | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-finite-automata-and-regular-expressions.md`](./00-finite-automata-and-regular-expressions.md) | DFA, NFA, $\epsilon$-NFA, Subset Construction, Minimization, Pumping Lemma, Myhill-Nerode | Complete |
| 01 | [`01-context-free-grammars-and-pda.md`](./01-context-free-grammars-and-pda.md) | CFGs, Ambiguity, CNF, CYK, DPDA vs. NPDA, CFL Pumping Lemma, Closure Properties | Complete |
| 02 | [`02-turing-machines-and-decidability.md`](./02-turing-machines-and-decidability.md) | Turing Machines, Church-Turing Thesis, Decidable vs. RE, Halting Problem, Rice's Theorem, Reductions | Complete |
| 03 | [`03-complexity-classes-p-np.md`](./03-complexity-classes-p-np.md) | P, NP, co-NP, NP-Complete, NP-Hard, Cook-Levin, Pseudo-Polynomial Time, Ladner's Theorem | Complete |
| 04 | [`04-compiler-phases.md`](./04-compiler-phases.md) | Front-End vs. Middle-End vs. Back-End, $M + N$ Architecture, Passes vs. Phases, AOT/JIT/LTO | Complete |
| 05 | [`05-lexical-analysis.md`](./05-lexical-analysis.md) | Tokens/Lexemes/Patterns, Maximal Munch, Input Buffering, Hand-Written vs. Generated Lexers | Complete |
| 06 | [`06-parsing-top-down-bottom-up.md`](./06-parsing-top-down-bottom-up.md) | Left-Recursion Elimination, LL(1) FIRST/FOLLOW, LR(0)/SLR/LALR/LR(1) Shift-Reduce, Pratt/GLR | Complete |
| 07 | [`07-symbol-tables-and-semantic-analysis.md`](./07-symbol-tables-and-semantic-analysis.md) | Scoped Symbol Tables, Static vs. Dynamic Scoping, Type Systems, Attribute Grammars, Closures | Complete |
| 08 | [`08-intermediate-code-and-optimisation.md`](./08-intermediate-code-and-optimisation.md) | AST, Three-Address Code, Basic Blocks & CFG, SSA & $\phi$ Nodes, DCE, LICM, CSE, Alias Analysis | Complete |
| 09 | [`09-code-generation-overview.md`](./09-code-generation-overview.md) | Instruction Selection (Maximal Munch/BURS), Register Allocation (Graph Coloring/Linear Scan), Scheduling | Complete |
| 10 | [`10-interview-bank/`](./10-interview-bank/README.md) | 65+ graded TOC & Compilers interview Q&As + 30 rapid-fire one-liners | Complete |
| 11 | [`11-cheatsheets/`](./11-cheatsheets/README.md) | Chomsky Hierarchy, Closure Properties, LL(1)/LR Comparison, SSA/Optimization & Codegen Quick Reference | Complete |

## Learning Outcomes
- Classify languages across the Chomsky Hierarchy (Regular, Context-Free, Decidable, RE) and prove non-membership or undecidability.
- Distinguish $\text{P}$, $\text{NP}$, $\text{co-NP}$, $\text{NP-Complete}$, and $\text{NP-Hard}$, and construct polynomial-time reductions.
- Trace a program end-to-end through all compiler phases: Lexing $\to$ Parsing $\to$ Semantic Analysis $\to$ SSA IR $\to$ Optimization $\to$ Code Generation.
- Build LL(1) FIRST/FOLLOW tables, trace LR shift-reduce actions, convert TAC to SSA with $\phi$ nodes, and perform graph-coloring register allocation.

## Prerequisites
- Discrete Mathematics (sets, graphs, induction, proof by contradiction).
- Basic Algorithms & Data Structures (trees, hash tables, DAGs, dynamic programming).

## Next Module
- Explore sibling CS Fundamentals modules under [`../`](../README.md) (e.g., [Operating Systems](../operating-systems/README.md) or [Computer Networks](../computer-networks/README.md)).
