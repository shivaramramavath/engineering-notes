# 00 — How to Use This Track

> How this Java DSA curriculum is organized, what Java version it targets, and how to move from foundations to interview readiness without wasting time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Foundation |
| **Prerequisites** | Basic Java syntax (classes, loops, arrays, generics) |
| **Estimated Time** | 15–20 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [Track Architecture](#1-track-architecture)
2. [Recommended Study Paths](#2-recommended-study-paths)
3. [Java Version Policy](#3-java-version-policy)
4. [Anatomy of Each Note](#4-anatomy-of-each-note)
5. [Non-Negotiable Java Rules in This Track](#5-non-negotiable-java-rules-in-this-track)
6. [Quick Revise Card](#6-quick-revise-card)

---

## 1. Track Architecture

The curriculum is split into **25 modules** (`00`–`24`) designed to build your intuition layer by layer:

| Phase | Modules | Goal |
| :--- | :--- | :--- |
| **Phase 1: Foundations & Java Core** | `00` Start Here, `01` Java Toolbox, `02` Java Collections, `03` Complexity & Analysis | Know your JDK containers, complexity bounds, and testing setup cold |
| **Phase 2: Linear & Search Patterns** | `04` Arrays & Strings, `05` Hashing, `06` Two Pointers & Sliding Window, `07` Prefix Sums & Sorting, `08` Binary Search | Master the 80% of interview problems built on arrays, maps, and search |
| **Phase 3: Linked & Hierarchical Data** | `09` Linked Lists, `10` Stacks & Queues, `11` Heaps, `12` Trees, `13` Tries | Pointer manipulation, monotonic structures, heaps, and tree traversals |
| **Phase 4: Graphs, Recursion & DP** | `14` Graphs, `15` Recursion & Backtracking, `16` Dynamic Programming, `17` Greedy & Divide-and-Conquer | State-space search, shortest paths, DAGs, and optimal substructure |
| **Phase 5: Specialized & Synthesis** | `18` Bit & Math, `19` Advanced DS, `20` Design, `21` Java Collection Q&A, `22` Mock Interviews, `23` Quick Revise, `24` Extras | Segment trees, OOP/LRU design, timed mocks, and rapid revision |

## 2. Recommended Study Paths

- **Full Mastery (10–14 weeks):** Follow `00` $\rightarrow$ `24` in order. Read one topic note, implement its template from memory, then solve at least 3–5 graded problems in that note before moving on.
- **Interview Sprint (4–6 weeks):**
  1. Complete `00` (`01`, `02`, `03`, `05`) and `01-java-toolbox/`.
  2. Skim `02-java-collections/` focusing on `ArrayList`, `HashMap`, `ArrayDeque`, `PriorityQueue`, and `TreeMap`.
  3. Work through `04`–`16` focusing on the core templates and `Easy` + `Medium` problems.
  4. Finish with `20-design-problems/`, `22-mock-interviews-and-problem-sets/`, and `23-quick-revise/`.
- **Competitive Programming Focus:** Pay special attention to [Fast I/O and Contest Template](./06-fast-io-and-contest-template-in-java.md), `03-complexity-and-analysis/`, `14-graphs/`, `16-dynamic-programming/`, `18-bit-manipulation-and-math/`, and `19-advanced-data-structures/`.

## 3. Java Version Policy

- **Baseline:** All code uses **Java 17+** features (`record`, `var`, enhanced `switch`, `List.of`, `Map.of`) and is compiled and verified on **JDK 25.0.1 LTS** (`javac --release 25`).
- **Java 21+ APIs:** Newer APIs such as `SequencedCollection.getFirst()`, `getLast()`, and `reversed()` are tagged `(Java 21+)` with their Java 17 equivalent (`list.get(0)`, `list.get(list.size() - 1)`) shown right beside them so your code works on any judge or interview IDE.
- **Shared Toolbox:** Common data-structure classes (`ListNode`, `TreeNode`, `Pair`, `DSU`, `Trie`) are defined once in `01-java-toolbox/` and reused everywhere without redefinition.

## 4. Anatomy of Each Note

Every topic note follows a predictable layout:
1. **Recognition & Intuition:** Problem-statement signals and visual diagrams.
2. **Java Toolbox & Templates:** Exact JDK classes to use and a clean, reusable template.
3. **Variations & Complexity:** How the template adapts and exact time/space bounds.
4. **Graded Practice Problems:** Original problems (`Easy` $\rightarrow$ `Medium` $\rightarrow$ `Hard`) with brute-force vs. optimal solutions, walkthroughs, and `**Verified:**` test summaries.
5. **Quick Revise Card:** A 10-line template, three pitfalls, a 60-second spoken recap, and flashcards.

## 5. Non-Negotiable Java Rules in This Track

These habits prevent silent bugs and TLEs (Time Limit Exceeded) in both interviews and contests:
1. **Never use `Stack` or `Vector`** — use `ArrayDeque` (unsynchronized, faster, no legacy lock overhead).
2. **Never write `(left + right) / 2`** — use `left + (right - left) / 2` or `(left + right) >>> 1` to avoid integer overflow.
3. **Never subtract in a `Comparator`** — `(a, b) -> a - b` overflows on `Integer.MIN_VALUE`; always use `Integer.compare(a, b)`.
4. **Never compare `Integer` objects with `==`** outside `[-128, 127]` — use `.equals()` or unbox to `int`.
5. **Never concatenate `String` in a loop** — use `StringBuilder` ($O(n)$ vs. $O(n^2)$).
6. **Never mutate a collection during an enhanced `for` loop** — use `Iterator.remove()` or `removeIf()`.

## 6. Quick Revise Card

- **Track Goal:** Pattern-first Java DSA mastery with verified, runnable code.
- **Study Loop:** Read template $\rightarrow$ code from memory $\rightarrow$ solve `Easy` to `Hard` $\rightarrow$ review with Quick Revise card.
- **Golden Rule:** Never jump straight to coding; always match $N$ to a complexity budget first.

---

**Navigation:** [<- Previous](../README.md) | [Module Index](./README.md) | [Next ->](./01-problem-solving-framework.md)
