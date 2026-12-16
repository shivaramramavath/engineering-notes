# DSA with Java (`10-dsa-java/`)

> A complete, pattern-first Data Structures & Algorithms curriculum in Java — **25 modules (`00`–`24`)**, **233 topic, collection, and reference notes**, and **verified Java 17+ solutions** tested on **JDK 25.0.1 LTS**.

**Quick Links:** [Full Index](./INDEX.md) | [Study Roadmaps](./ROADMAP.md) | [A–Z Glossary](./GLOSSARY.md) | [Contributing Guide](./CONTRIBUTING.md) | [Start Here](./00-start-here/README.md) | [Quick Revise](./23-quick-revise/README.md)

---

## Track Overview

This track is built for software engineers preparing for coding interviews, competitive programming, and production Java performance work. Instead of memorizing isolated problems, every module teaches **reusable problem-solving patterns**, **JDK collection internals**, and **complexity trade-offs** backed by runnable, stress-tested Java code.

- **Java Baseline:** Solutions target **Java 17+** (`record`, `var`, `List.of`, `Map.of`, enhanced `switch`) and are compiled and verified on **Oracle JDK 25.0.1 LTS** (`javac --release 25 -Xlint:all`). Any **Java 21+** API (such as `SequencedCollection.getFirst()` or `reversed()`) is explicitly tagged `(Java 21+)` alongside its Java 17 equivalent.
- **Shared Toolbox:** Core data structures (`ListNode`, `TreeNode`, `Node`, `Pair`, `Interval`, `DSU`, `Trie`, graph builders) live in [Shared Classes](./01-java-toolbox/00-shared-classes.md) and are reused across modules without duplication.
- **Verified Code:** Every problem in the curriculum is verified outside the repository in `E:\Learning\dsa-java-scratch\` with unit tests, a randomized brute-force stress test (typically `2,000` cases with a fixed seed), and an indicative max-constraint timing check.

---

## How to Use This Track

1. **New to this repo or Java DSA?** Start with [Module 00: Start Here](./00-start-here/README.md) — specifically [How to Use This Track](./00-start-here/00-how-to-use-this-track.md), [Problem-Solving Framework](./00-start-here/01-problem-solving-framework.md), and [Pattern Recognition Guide](./00-start-here/02-pattern-recognition-guide.md).
2. **Pick a study pace:** Follow one of the four structured schedules in [ROADMAP.md](./ROADMAP.md) (**30-day**, **60-day**, **90-day**, or **7-day crash plan**).
3. **Master the Java Toolbox & Collections early:** Modules [01: Java Toolbox](./01-java-toolbox/README.md) and [02: Java Collections](./02-java-collections/README.md) prevent the most common Java interview bugs (`Integer` caching, `Comparator` overflow, `ArrayDeque` vs `Stack`, `PriorityQueue.remove(Object)` $O(n)$).
4. **Revise continuously:** Use [23: Quick Revise](./23-quick-revise/README.md) and the [Spaced Repetition Schedule](./23-quick-revise/11-spaced-repetition-schedule.md) to keep older patterns sharp.

---

## How to Practise

- **Read the signal first, not the code:** Use the collapsible *Think First — Hint Ladder* on each problem before revealing the approach.
- **Code and stress-test locally:** Follow [How to Practise and Track Progress](./00-start-here/04-how-to-practise-and-track-progress.md) and [Testing Your Own Solutions](./00-start-here/05-testing-your-own-solutions.md) to write your own brute-force vs. optimal stress tests.
- **Simulate real rounds:** Once you finish core patterns, test yourself under time pressure in [22: Mock Interviews and Problem Sets](./22-mock-interviews-and-problem-sets/README.md).

---

## How the Problem Format Works

Every practice problem follows a consistent structure defined in [`_templates/problem-template.md`](./_templates/problem-template.md):

1. **Statement, Examples & Constraints:** Written in clear, self-contained prose with realistic bounds (e.g., $1 \le n \le 10^5$).
2. **Think First — Hint Ladder:** A 3-step collapsible hint (Pattern cue -> Data structure -> Algorithm sketch).
3. **Approach & Optimal Java Solution:** Plain-English intuition followed by clean Java 17+ code using `dsa.Toolbox` where applicable.
4. **Dry Run & Complexity:** Step-by-step trace on Example 1 plus Time and Space complexity reasoning.
5. **Edge Cases, Follow-Ups & Verification:** Checklist of boundary cases, interview follow-up variations, related problems, and a `**Verified:**` summary line.

---

## Curriculum Modules (`00`–`24`)

| # | Module | Notes | Focus Area |
| :---: | :--- | :---: | :--- |
| `00` | [Start Here](./00-start-here/README.md) | 8 | Track orientation, problem-solving framework, pattern cues, fast I/O, testing |
| `01` | [Java Toolbox](./01-java-toolbox/README.md) | 8 | Shared classes (`ListNode`, `TreeNode`, `DSU`, `Trie`), overflow, `StringBuilder`, pitfalls |
| `02` | [Java Collections](./02-java-collections/README.md) | 18 | `List`, `Set`, `Map`, `HashMap` internals, `ArrayDeque`, `PriorityQueue`, `TreeMap`, `BitSet` |
| `03` | [Complexity and Analysis](./03-complexity-and-analysis/README.md) | 5 | Big-$O$/$\Theta$/$\Omega$, amortized analysis, Master Theorem, stack space, JVM constants |
| `04` | [Arrays and Strings](./04-arrays-and-strings/README.md) | 9 | In-place arrays, grids, Kadane, cyclic sort, Boyer-Moore, DNF, intervals, sweep line |
| `05` | [Hashing](./05-hashing/README.md) | 7 | Frequency maps, Two-Sum family, grouping, prefix-sum hashing, rolling hash / Rabin-Karp |
| `06` | [Two Pointers and Sliding Window](./06-two-pointers-and-sliding-window/README.md) | 8 | Opposite/same-direction pointers, fast/slow, fixed/variable windows, monotonic deque |
| `07` | [Prefix Sums and Sorting](./07-prefix-sums-and-sorting/README.md) | 7 | 1D/2D prefix sums, difference arrays, sorting algorithms, inversions, quickselect, compression |
| `08` | [Binary Search](./08-binary-search/README.md) | 7 | Classic bounds, rotated arrays, binary search on answer, matrices, floating-point, `TreeMap` bisect |
| `09` | [Linked Lists](./09-linked-lists/README.md) | 8 | Dummy nodes, reversal, Floyd cycle detection, merge/sort, random-pointer clone, LRU/LFU |
| `10` | [Stacks and Queues](./10-stacks-and-queues/README.md) | 8 | Parentheses, monotonic stack, expression parsing, histograms, deque patterns, BFS preview |
| `11` | [Heaps and Priority Queues](./11-heaps-and-priority-queues/README.md) | 7 | Heapify, Top-$K$, $K$-way merge, two heaps median, scheduling, lazy deletion, indexed heaps |
| `12` | [Trees](./12-trees/README.md) | 12 | Traversals, BFS/DFS paths, serialization, LCA, BST, diameter/tree DP, binary lifting, Euler tour |
| `13` | [Tries and String Structures](./13-tries-and-string-structures/README.md) | 8 | Prefix trie, XOR trie, suffix overview, KMP, Z-algorithm, Manacher, string hashing |
| `14` | [Graphs](./14-graphs/README.md) | 15 | Representations, BFS/DFS, multi-source BFS, topo sort, Dijkstra/Bellman-Ford, MST, DSU, SCC, flow |
| `15` | [Recursion and Backtracking](./15-recursion-and-backtracking/README.md) | 7 | Recursion mechanics, subsets/permutations, pruning, N-Queens/Sudoku, grid search, memo bridge |
| `16` | [Dynamic Programming](./16-dynamic-programming/README.md) | 19 | DP framework, 1D/2D, 0/1 & unbounded knapsack, LCS, edit distance, LIS, interval/tree/bitmask/digit DP |
| `17` | [Greedy and Divide and Conquer](./17-greedy-and-divide-and-conquer/README.md) | 7 | Exchange argument, interval scheduling, jump/gas, Huffman, D&C, closest pair |
| `18` | [Bit Manipulation and Math](./18-bit-manipulation-and-math/README.md) | 12 | Bit tricks, XOR, bitmask subsets, GCD/modular arithmetic, sieve, fast power, $nCr \bmod p$, geometry |
| `19` | [Advanced Data Structures](./19-advanced-data-structures/README.md) | 10 | Segment tree, Fenwick tree (BIT), sparse table, sqrt/Mo's, `TreeMap` tricks, skip list/Bloom, persistent, LFU/complex designs |
| `20` | [Design Problems](./20-design-problems/README.md) | 12 | LRU/LFU cache, Min/Max stack, iterators, RandomizedSet, news feed, hit counter/rate limiter, time KV store, autocomplete, undo |
| `21` | [Java Interview Questions on Collections and DSA](./21-java-interview-questions-on-collections-and-dsa/README.md) | 5 | Collections Q&A, `HashMap` deep dive, complexity Q&A, design trade-offs, output-based snippets |
| `22` | [Mock Interviews and Problem Sets](./22-mock-interviews-and-problem-sets/README.md) | 7 | Easy/Medium/Hard sets, pattern-mixed sets, 150 must-do list, weekly revision, round simulations |
| `23` | [Quick Revise](./23-quick-revise/README.md) | 12 | One-page cards, collections/complexity cheat sheets, flowchart, pitfalls, 7-day & last-day plans |
| `24` | [Extras](./24-extras/README.md) | 7 | Debugging, Java optimization, GC/memory limits, modern Java, contest tips, production & system design |
| **Total** | **25 Modules** | **233** | **Complete end-to-end Java DSA curriculum** |

---

## Cross-Links Across `engineering-notes`

- [Java Collections (Language Track)](../01-languages/java/08-collections/README.md) — Core Java language perspective on `Collection`, `List`, `Set`, and `Map`.
- [Java DSA Primer (Language Track)](../01-languages/java/27-dsa/README.md) — Language-track overview of Java DSA fundamentals.
- [System Design Track](../09-system-design/README.md) — Scaling concepts that connect directly to [Module 20: Design Problems](./20-design-problems/README.md) and [Links to System Design](./24-extras/06-links-to-system-design-and-low-level-design.md).
- [CS Fundamentals Track](../07-cs-fundamentals/README.md) — Operating systems, memory, networking, and databases underlying algorithmic performance.
- [TypeScript Typed DSA Track](../01-languages/typescript/29-typed-data-structures-and-algorithms/README.md) — Companion typed DSA reference in TypeScript.

---

**Navigation:** [Full Index](./INDEX.md) | [Study Roadmaps](./ROADMAP.md) | [Start Here](./00-start-here/README.md)
