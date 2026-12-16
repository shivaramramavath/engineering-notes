# Study Roadmaps (`ROADMAP.md`)

> Four structured study plans for `10-dsa-java/`: **30-Day**, **60-Day**, **90-Day**, and **Interview-in-7-Days Crash Plan**.

**Quick Links:** [Track README](./README.md) | [Full Index](./INDEX.md) | [Quick Revise](./23-quick-revise/README.md) | [Mock Interviews](./22-mock-interviews-and-problem-sets/README.md)

---

## How to Choose Your Plan

| Plan | Daily Commitment | Target Audience | Outcome |
| :--- | :---: | :--- | :--- |
| **[30-Day Plan](#1-30-day-intensive-core-plan)** | 2–3 hrs/day | Experienced devs brushing up for upcoming interviews | Solid mastery of all high-frequency interview patterns |
| **[60-Day Plan](#2-60-day-balanced-interview-plan)** | 1.5–2 hrs/day | Engineers preparing thoroughly across DSA + Java internals | Full coverage of core/intermediate patterns, design, & Java Q&A |
| **[90-Day Plan](#3-90-day-complete-mastery-plan)** | 1.5–2 hrs/day | Complete end-to-end mastery including CP/advanced topics | All 25 modules (`00`–`24`), advanced structures, and full mocks |
| **[7-Day Crash Plan](#4-interview-in-7-days-crash-plan)** | 4–6 hrs/day | Last-week triage before an interview loop | Rapid recall of templates, pitfalls, and top patterns |

---

## 1. 30-Day Intensive Core Plan

Focuses on the highest-ROI patterns (`00`–`17`, `20`, `22`, `23`). Solve 3–4 problems per topic note and review with [Quick Revise](./23-quick-revise/README.md).

### Week 1: Foundations, Collections, Arrays, & Hashing
- **Day 1:** [Module 00: Start Here](./00-start-here/README.md) + [Problem-Solving Framework](./00-start-here/01-problem-solving-framework.md) + [Complexity Cheat](./00-start-here/03-input-size-to-complexity-cheat.md)
- **Day 2:** [01: Shared Classes](./01-java-toolbox/00-shared-classes.md) + [Java Pitfalls](./01-java-toolbox/07-java-pitfalls-in-dsa.md) + [03: Big-O & Practical Performance](./03-complexity-and-analysis/README.md)
- **Day 3:** [02: Collections Map](./02-java-collections/00-collections-framework-map.md) + [HashMap Internals](./02-java-collections/03-map-hashmap-internals.md) + [Choosing the Right Collection](./02-java-collections/16-choosing-the-right-collection.md)
- **Day 4:** [04: Arrays & Strings](./04-arrays-and-strings/README.md) — [In-Place](./04-arrays-and-strings/00-array-fundamentals-and-in-place-techniques.md), [Kadane](./04-arrays-and-strings/03-kadane-and-subarray-problems.md), [DNF](./04-arrays-and-strings/06-dutch-national-flag-and-partitioning.md)
- **Day 5:** [04: Intervals](./04-arrays-and-strings/07-intervals.md) + [05: Frequency Maps](./05-hashing/00-frequency-maps-and-counting.md) + [Two-Sum Family](./05-hashing/01-two-sum-family.md)
- **Day 6:** [05: Subarray Sum with HashMap](./05-hashing/03-subarray-sum-with-hashmap.md) + [Anagrams & Grouping](./05-hashing/02-anagrams-and-grouping.md)
- **Day 7:** Review Week 1 + [22: Easy Warmups](./22-mock-interviews-and-problem-sets/00-easy-warmups.md)

### Week 2: Two Pointers, Sliding Window, Prefix Sums, Binary Search, & Linked Lists
- **Day 8:** [06: Opposite-Direction Pointers](./06-two-pointers-and-sliding-window/00-opposite-direction-two-pointers.md) + [Three-Sum Family](./06-two-pointers-and-sliding-window/07-two-pointer-on-sorted-and-three-sum-family.md)
- **Day 9:** [06: Fixed & Variable Sliding Window](./06-two-pointers-and-sliding-window/04-variable-size-window.md) + [Window with HashMap](./06-two-pointers-and-sliding-window/05-window-with-hashmap-and-counts.md)
- **Day 10:** [07: Prefix Sums](./07-prefix-sums-and-sorting/00-prefix-sums-1d-and-2d.md) + [Custom Comparators](./07-prefix-sums-and-sorting/03-custom-comparators-and-sorting-problems.md) + [Quickselect](./07-prefix-sums-and-sorting/05-quickselect-and-kth-element.md)
- **Day 11:** [08: Classic Binary Search](./08-binary-search/00-classic-binary-search-and-bounds.md) + [Rotated Arrays](./08-binary-search/01-search-on-rotated-and-special-arrays.md)
- **Day 12:** [08: Binary Search on the Answer](./08-binary-search/02-binary-search-on-the-answer.md) + [Matrices](./08-binary-search/03-binary-search-in-matrices.md)
- **Day 13:** [09: Linked Lists](./09-linked-lists/README.md) — [Dummy Nodes](./09-linked-lists/00-linked-list-basics-and-dummy-nodes.md), [Reversal](./09-linked-lists/01-reversal-patterns.md), [Floyd Cycle](./09-linked-lists/02-cycle-detection-and-floyd.md)
- **Day 14:** Review Week 2 + [22: Pattern-Mixed Sets](./22-mock-interviews-and-problem-sets/03-pattern-mixed-sets.md)

### Week 3: Stacks, Queues, Heaps, Trees, & Tries
- **Day 15:** [10: Stack Basics](./10-stacks-and-queues/00-stack-basics-and-parentheses.md) + [Monotonic Stack](./10-stacks-and-queues/01-monotonic-stack.md) + [Histograms](./10-stacks-and-queues/03-next-greater-and-histogram-problems.md)
- **Day 16:** [11: Heaps](./11-heaps-and-priority-queues/README.md) — [Top-K](./11-heaps-and-priority-queues/01-top-k-patterns.md), [K-Way Merge](./11-heaps-and-priority-queues/02-k-way-merge.md), [Two Heaps](./11-heaps-and-priority-queues/03-two-heaps-and-running-median.md)
- **Day 17:** [12: Binary Tree Traversals](./12-trees/00-binary-tree-traversals.md) + [Level-Order BFS](./12-trees/01-level-order-and-bfs-on-trees.md) + [DFS Paths](./12-trees/02-dfs-path-problems.md)
- **Day 18:** [12: LCA](./12-trees/04-lowest-common-ancestor.md) + [BST Operations](./12-trees/05-bst-operations-and-validation.md) + [Diameter & Tree DP](./12-trees/07-tree-diameter-and-tree-dp.md)
- **Day 19:** [13: Tries](./13-tries-and-string-structures/00-trie-implementation-and-variations.md) + [Word Search & Prefix](./13-tries-and-string-structures/01-word-search-and-prefix-problems.md)
- **Day 20:** [20: LRU Cache](./20-design-problems/00-lru-cache.md) + [Min/Max Stack](./20-design-problems/02-min-stack-and-max-stack.md)
- **Day 21:** Review Week 3 + [22: Medium Core Set](./22-mock-interviews-and-problem-sets/01-medium-core-set.md)

### Week 4: Graphs, Backtracking, DP, Greedy, & Final Mocks
- **Day 22:** [14: BFS & DFS](./14-graphs/01-bfs-and-dfs-patterns.md) + [Grid Flood Fill](./14-graphs/02-connected-components-and-flood-fill-on-grids.md) + [Multi-Source BFS](./14-graphs/03-multi-source-bfs-and-level-bfs.md)
- **Day 23:** [14: Topological Sort](./14-graphs/05-topological-sort.md) + [Shortest Paths](./14-graphs/06-shortest-paths.md) + [Union-Find DSU](./14-graphs/08-union-find-dsu-patterns.md)
- **Day 24:** [15: Subsets & Permutations](./15-recursion-and-backtracking/01-subsets-permutations-and-combinations.md) + [Pruning](./15-recursion-and-backtracking/02-backtracking-with-pruning.md)
- **Day 25:** [16: DP Framework](./16-dynamic-programming/00-dp-thinking-framework.md) + [1D DP](./16-dynamic-programming/01-1d-dp-and-fibonacci-style.md) + [0/1 Knapsack](./16-dynamic-programming/03-knapsack-0-1.md)
- **Day 26:** [16: Unbounded Knapsack](./16-dynamic-programming/04-unbounded-knapsack-and-coin-change.md) + [LCS](./16-dynamic-programming/06-lcs-and-string-dp.md) + [LIS](./16-dynamic-programming/08-lis-and-patience-sorting.md)
- **Day 27:** [16: Grid DP](./16-dynamic-programming/09-grid-and-path-dp.md) + [Stock & State Machine DP](./16-dynamic-programming/12-stock-and-state-machine-dp.md)
- **Day 28:** [17: Greedy](./17-greedy-and-divide-and-conquer/README.md) — [Interval Scheduling](./17-greedy-and-divide-and-conquer/01-interval-scheduling-and-activity-selection.md), [Jump/Gas](./17-greedy-and-divide-and-conquer/02-jump-game-and-gas-station-style.md)
- **Day 29:** [21: Java Collections Interview Q&A](./21-java-interview-questions-on-collections-and-dsa/README.md) + [22: Company-Style Simulations](./22-mock-interviews-and-problem-sets/06-company-style-round-simulations.md)
- **Day 30:** [23: Last-Day Revision Plan](./23-quick-revise/09-last-day-revision-plan.md) + [Common Mistakes Checklist](./23-quick-revise/05-common-mistakes-checklist.md)

---

## 2. 60-Day Balanced Interview Plan

Spreads all core and intermediate modules across 8 weeks with dedicated Java internals, design problems, and spaced repetition.

- **Days 1–7 (Week 1): Setup, Toolbox & Complexity**
  - Complete all notes in [00: Start Here](./00-start-here/README.md), [01: Java Toolbox](./01-java-toolbox/README.md), and [03: Complexity and Analysis](./03-complexity-and-analysis/README.md).
- **Days 8–14 (Week 2): Java Collections Deep Dive**
  - Work through [02: Java Collections](./02-java-collections/README.md) (`00`–`17`), focusing on `HashMap`, `LinkedHashMap`, `TreeMap`, `ArrayDeque`, `PriorityQueue`, `BitSet`, and fail-fast iterators.
- **Days 15–21 (Week 3): Arrays, Hashing, Two Pointers & Sliding Window**
  - Complete [04: Arrays and Strings](./04-arrays-and-strings/README.md), [05: Hashing](./05-hashing/README.md), and [06: Two Pointers & Sliding Window](./06-two-pointers-and-sliding-window/README.md).
- **Days 22–28 (Week 4): Prefix Sums, Sorting, Binary Search & Linked Lists**
  - Complete [07: Prefix Sums & Sorting](./07-prefix-sums-and-sorting/README.md), [08: Binary Search](./08-binary-search/README.md), and [09: Linked Lists](./09-linked-lists/README.md).
- **Days 29–35 (Week 5): Stacks, Queues, Heaps & Trees**
  - Complete [10: Stacks & Queues](./10-stacks-and-queues/README.md), [11: Heaps & Priority Queues](./11-heaps-and-priority-queues/README.md), and core [12: Trees](./12-trees/README.md) (`00`–`07`).
- **Days 36–42 (Week 6): Tries, Graphs & Backtracking**
  - Complete [13: Tries & String Structures](./13-tries-and-string-structures/README.md) (`00`–`04`), core [14: Graphs](./14-graphs/README.md) (`00`–`09`), and [15: Recursion & Backtracking](./15-recursion-and-backtracking/README.md).
- **Days 43–49 (Week 7): Dynamic Programming & Greedy**
  - Complete [16: Dynamic Programming](./16-dynamic-programming/README.md) (`00`–`12`, `18`) and [17: Greedy & Divide and Conquer](./17-greedy-and-divide-and-conquer/README.md).
- **Days 50–56 (Week 8): Bit Manipulation, Design Problems & Java Interview Q&A**
  - Cover [18: Bit Manipulation & Math](./18-bit-manipulation-and-math/README.md) (`00`–`05`), [20: Design Problems](./20-design-problems/README.md), and [21: Java Interview Questions](./21-java-interview-questions-on-collections-and-dsa/README.md).
- **Days 57–60 (Final Sprint): Mocks & Quick Revise**
  - Run [22: Mock Interviews](./22-mock-interviews-and-problem-sets/README.md) (`01`, `03`, `06`) and review [23: Quick Revise](./23-quick-revise/README.md).

---

## 3. 90-Day Complete Mastery Plan

Covers **every single note** in all 25 modules (`00`–`24`), including advanced trees, graph theory, competitive DP, segment/Fenwick trees, math, and production Java optimization.

- **Phase 1 (Days 1–18): Foundations & Java Mastery**
  - Modules `00`–`03` in full (39 notes). Build your scratch test harness using [00-start-here/05-testing-your-own-solutions.md](./00-start-here/05-testing-your-own-solutions.md).
- **Phase 2 (Days 19–36): Linear Structures & Search**
  - Modules `04`–`09` in full (46 notes). Finish [22: Easy Warmups](./22-mock-interviews-and-problem-sets/00-easy-warmups.md).
- **Phase 3 (Days 37–54): Stacks, Heaps, Trees, Tries & Graphs**
  - Modules `10`–`14` in full (50 notes), including [Binary Lifting](./12-trees/09-binary-lifting-and-tree-ancestors.md), [Euler Tour](./12-trees/11-euler-tour-and-tree-flattening.md), [KMP & Z](./13-tries-and-string-structures/04-kmp-and-z-algorithm.md), [Manacher](./13-tries-and-string-structures/05-manacher-and-palindromes.md), [Bridges & Articulation Points](./14-graphs/10-bridges-and-articulation-points.md), [SCC](./14-graphs/11-strongly-connected-components.md), and [Network Flow](./14-graphs/13-network-flow-and-matching-overview.md).
- **Phase 4 (Days 55–72): Backtracking, Full DP, Greedy & Math**
  - Modules `15`–`18` in full (45 notes), including [Tree DP](./16-dynamic-programming/13-dp-on-trees.md), [Bitmask DP](./16-dynamic-programming/14-bitmask-dp.md), [Digit DP](./16-dynamic-programming/15-digit-dp.md), [Sieve & Primes](./18-bit-manipulation-and-math/05-sieve-and-prime-factorisation.md), and [Combinatorics](./18-bit-manipulation-and-math/07-combinatorics-and-ncr-mod-p.md).
- **Phase 5 (Days 73–90): Advanced DS, Design, Mocks & Extras**
  - Modules `19`–`24` in full (50 notes): [Segment Tree](./19-advanced-data-structures/00-segment-tree.md), [Fenwick Tree](./19-advanced-data-structures/01-fenwick-tree-bit.md), [Sparse Table](./19-advanced-data-structures/02-sparse-table-and-rmq.md), [Mo's Algorithm](./19-advanced-data-structures/03-sqrt-decomposition-and-mo.md), all [Design Problems](./20-design-problems/README.md), [150 Must-Do Problems](./22-mock-interviews-and-problem-sets/04-150-must-do-problems-by-pattern.md), and [Extras](./24-extras/README.md).

---

## 4. Interview-in-7-Days Crash Plan

Designed for the final 7 days before an interview loop. Pair this with [23: 7-Day Crash Plan](./23-quick-revise/10-7-day-crash-plan.md) and [23: Pattern Chooser Flowchart](./23-quick-revise/04-pattern-chooser-flowchart.md).

| Day | Focus | Key Links |
| :---: | :--- | :--- |
| **Day 1** | Complexity, Collections & Java Pitfalls | [Collections Cheat Sheet](./23-quick-revise/01-java-collections-cheat-sheet.md), [Big-O Table](./23-quick-revise/03-big-o-of-java-collections-table.md), [Common Mistakes](./23-quick-revise/05-common-mistakes-checklist.md) |
| **Day 2** | Arrays, Hashing, Two Pointers & Sliding Window | [One-Page Cards](./23-quick-revise/00-one-page-card-per-pattern.md), [Two-Sum Family](./05-hashing/01-two-sum-family.md), [Variable Window](./06-two-pointers-and-sliding-window/04-variable-size-window.md) |
| **Day 3** | Binary Search, Linked Lists, Stacks & Heaps | [Binary Search on Answer](./08-binary-search/02-binary-search-on-the-answer.md), [Monotonic Stack](./10-stacks-and-queues/01-monotonic-stack.md), [Top-K & Two Heaps](./11-heaps-and-priority-queues/01-top-k-patterns.md) |
| **Day 4** | Trees, BSTs & Tries | [Traversals](./12-trees/00-binary-tree-traversals.md), [LCA](./12-trees/04-lowest-common-ancestor.md), [Trie](./13-tries-and-string-structures/00-trie-implementation-and-variations.md) |
| **Day 5** | Graphs & Backtracking | [BFS/DFS](./14-graphs/01-bfs-and-dfs-patterns.md), [Topo Sort](./14-graphs/05-topological-sort.md), [Shortest Paths](./14-graphs/06-shortest-paths.md), [Subsets/Permutations](./15-recursion-and-backtracking/01-subsets-permutations-and-combinations.md) |
| **Day 6** | Dynamic Programming, Greedy & Design | [DP Framework](./16-dynamic-programming/00-dp-thinking-framework.md), [Knapsack](./16-dynamic-programming/03-knapsack-0-1.md), [LRU Cache](./20-design-problems/00-lru-cache.md) |
| **Day 7** | Timed Mock + Last-Day Revision | [Round Simulations](./22-mock-interviews-and-problem-sets/06-company-style-round-simulations.md), [Last-Day Revision Plan](./23-quick-revise/09-last-day-revision-plan.md) |

---

**Navigation:** [Track README](./README.md) | [Full Index](./INDEX.md) | [A–Z Glossary](./GLOSSARY.md)
