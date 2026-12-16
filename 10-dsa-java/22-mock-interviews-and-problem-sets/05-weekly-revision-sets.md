# Weekly Revision Sets

> An 8-week structured revision cadence that pairs new pattern mastery with 1-3-7-14 day spaced repetition, timed mixed sets, and an actionable error log.

| Attribute | Value |
| :--- | :--- |
| **Level** | All Levels |
| **Prerequisites** | [04-150-must-do-problems-by-pattern.md](./04-150-must-do-problems-by-pattern.md), [Spaced Repetition Schedule](../23-quick-revise/11-spaced-repetition-schedule.md) |
| **Estimated Time** | 6–8 hours per week |
| **Java Version** | Java 17+ (JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Weekly Cadence Template (5 Active Days + 1 Mock + 1 Rest)

| Day | Focus | Time | Output |
| :--- | :--- | :---: | :--- |
| **Mon** | New Pattern Theory + 2 Easy/Medium drills | 60–75 min | Template memorized + 2 solved problems |
| **Tue** | Core Mediums (2–3 problems) | 75 min | Clean Java solutions + edge-case check |
| **Wed** | Spaced Repetition (re-solve Day-3 & Day-7 misses) | 60 min | Zero-hint re-solves |
| **Thu** | Stretch Medium / 1 Hard problem | 75 min | Full complexity proof + dry run |
| **Fri** | Java Collections & Pitfalls Review | 45 min | [Module 21](../21-java-interview-questions-on-collections-and-dsa/README.md) + [Common Mistakes](../23-quick-revise/05-common-mistakes-checklist.md) |
| **Sat** | **Timed Mixed Set or Mock Round** | 60 min | [03-pattern-mixed-sets.md](./03-pattern-mixed-sets.md) or [06-company-style-round-simulations.md](./06-company-style-round-simulations.md) |
| **Sun** | Rest / Light Flashcard Skim | 15 min | [Flashcards by Topic](../23-quick-revise/08-flashcards-by-topic.md) |

---

## 8-Week Mastery & Revision Plan

### Week 1: Arrays, Hashing & Two Pointers
- **Core Notes:** [Arrays & Strings](../04-arrays-and-strings/00-array-fundamentals-and-in-place-techniques.md), [Intervals](../04-arrays-and-strings/07-intervals.md), [Two Sum Family](../05-hashing/01-two-sum-family.md), [Opposite-Direction Two Pointers](../06-two-pointers-and-sliding-window/00-opposite-direction-two-pointers.md)
- **Drill Set:** [00-easy-warmups.md](./00-easy-warmups.md) Problems 1–2 + 6 problems from [150 Must-Do §1–§2](./04-150-must-do-problems-by-pattern.md)
- **Checkpoint:** Solve any 2-pointer or frequency-map problem in $\le 18$ minutes without hints.

### Week 2: Sliding Window, Prefix Sums & Sorting
- **Core Notes:** [Variable-Size Window](../06-two-pointers-and-sliding-window/04-variable-size-window.md), [Window with HashMap](../06-two-pointers-and-sliding-window/05-window-with-hashmap-and-counts.md), [Prefix Sums](../07-prefix-sums-and-sorting/00-prefix-sums-1d-and-2d.md), [Custom Comparators](../07-prefix-sums-and-sorting/03-custom-comparators-and-sorting-problems.md)
- **Drill Set:** [01-medium-core-set.md](./01-medium-core-set.md) Problem 1 + [Mixed Set A](./03-pattern-mixed-sets.md#mixed-set-a-linear--window-thinking-45-min--2-problems)
- **Checkpoint:** Distinguish when negative numbers forbid sliding window (must use Prefix Sum + HashMap).

### Week 3: Binary Search & Linked Lists
- **Core Notes:** [Classic Binary Search](../08-binary-search/00-classic-binary-search-and-bounds.md), [Rotated Arrays](../08-binary-search/01-search-on-rotated-and-special-arrays.md), [Binary Search on Answer](../08-binary-search/02-binary-search-on-the-answer.md), [Linked List Reversal](../09-linked-lists/01-reversal-patterns.md), [Floyd's Cycle](../09-linked-lists/02-cycle-detection-and-floyd.md)
- **Drill Set:** [00-easy-warmups.md](./00-easy-warmups.md) Problem 4 + [01-medium-core-set.md](./01-medium-core-set.md) Problem 3 + [Mixed Set B](./03-pattern-mixed-sets.md#mixed-set-b-search--intervals-50-min--2-problems)
- **Checkpoint:** Write half-open `[left, right)` binary search with `left + (right - left) / 2` on the first try.

### Week 4: Stacks, Queues & Heaps
- **Core Notes:** [Parentheses](../10-stacks-and-queues/00-stack-basics-and-parentheses.md), [Monotonic Stack](../10-stacks-and-queues/01-monotonic-stack.md), [Top-K Patterns](../11-heaps-and-priority-queues/01-top-k-patterns.md), [Two Heaps](../11-heaps-and-priority-queues/03-two-heaps-and-running-median.md)
- **Drill Set:** [00-easy-warmups.md](./00-easy-warmups.md) Problem 3 + [01-medium-core-set.md](./01-medium-core-set.md) Problem 2 + [02-hard-set.md](./02-hard-set.md) Problem 1
- **Checkpoint:** Explain why `ArrayDeque` replaces `Stack` and why `PriorityQueue.remove(Object)` is $O(n)$.

### Week 5: Trees & Tries
- **Core Notes:** [Binary Tree Traversals](../12-trees/00-binary-tree-traversals.md), [Level-Order BFS](../12-trees/01-level-order-and-bfs-on-trees.md), [LCA](../12-trees/04-lowest-common-ancestor.md), [BST Validation](../12-trees/05-bst-operations-and-validation.md), [Trie Implementation](../13-tries-and-string-structures/00-trie-implementation-and-variations.md)
- **Drill Set:** [00-easy-warmups.md](./00-easy-warmups.md) Problem 5 + 8 problems from [150 Must-Do §8–§9](./04-150-must-do-problems-by-pattern.md)
- **Checkpoint:** Handle `null` roots and skewed $10^5$-node trees without `StackOverflowError`.

### Week 6: Graphs (BFS, DFS, Topo Sort, Shortest Paths, DSU)
- **Core Notes:** [Grid Flood Fill](../14-graphs/02-connected-components-and-flood-fill-on-grids.md), [Multi-Source BFS](../14-graphs/03-multi-source-bfs-and-level-bfs.md), [Topological Sort](../14-graphs/05-topological-sort.md), [Shortest Paths](../14-graphs/06-shortest-paths.md), [Union-Find DSU](../14-graphs/08-union-find-dsu-patterns.md)
- **Drill Set:** [01-medium-core-set.md](./01-medium-core-set.md) Problem 4 + [02-hard-set.md](./02-hard-set.md) Problem 2 + [Mixed Set C](./03-pattern-mixed-sets.md#mixed-set-c-trees-heaps--graphs-60-min--2-problems)
- **Checkpoint:** Mark grid cells visited *on enqueue* (not dequeue) and skip stale Dijkstra heap entries.

### Week 7: Backtracking & Dynamic Programming
- **Core Notes:** [Subsets & Permutations](../15-recursion-and-backtracking/01-subsets-permutations-and-combinations.md), [1D DP](../16-dynamic-programming/01-1d-dp-and-fibonacci-style.md), [0/1 Knapsack](../16-dynamic-programming/03-knapsack-0-1.md), [LCS & String DP](../16-dynamic-programming/06-lcs-and-string-dp.md), [Interval DP](../16-dynamic-programming/10-matrix-chain-and-interval-dp.md)
- **Drill Set:** [01-medium-core-set.md](./01-medium-core-set.md) Problem 5 + [02-hard-set.md](./02-hard-set.md) Problem 3 + [Mixed Set D](./03-pattern-mixed-sets.md#mixed-set-d-dp--design-stretch-60-min--2-problems)
- **Checkpoint:** Derive state, recurrence, base case, and space-optimization direction before coding.

### Week 8: Greedy, Bit/Math, Design & Full Mock Rounds
- **Core Notes:** [Interval Scheduling](../17-greedy-and-divide-and-conquer/01-interval-scheduling-and-activity-selection.md), [XOR Patterns](../18-bit-manipulation-and-math/01-xor-patterns-and-single-number.md), [LRU Cache](../20-design-problems/00-lru-cache.md), [Rate Limiter](../20-design-problems/06-hit-counter-and-rate-limiter-design.md)
- **Drill Set:** Complete all 4 rounds in [06-company-style-round-simulations.md](./06-company-style-round-simulations.md) + [02-hard-set.md](./02-hard-set.md) Problem 4.
- **Checkpoint:** Consistently score $\ge 34 / 40$ on blind 60-minute simulations.

---

## Error-Log Template (Track Every Miss)

| Date | Problem | Pattern | Failure Mode (`Logic` / `Edge Case` / `TLE` / `Java API`) | Root Fix | Re-Solve Due (`+3d`, `+7d`) |
| :--- | :--- | :--- | :--- | :--- | :---: |
| *YYYY-MM-DD* | *Example: Min Effort Grid* | *Dijkstra* | *Stale PQ entry not skipped* | *Add `if (eff > effort[r][c]) continue;`* | *Done* |

---

**Navigation:** [<- Previous](./04-150-must-do-problems-by-pattern.md) | [Module Index](./README.md) | [Next ->](./06-company-style-round-simulations.md)
