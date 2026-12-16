# 10 — 7-Day Crash Plan

> Focused 7-day sprint to rebuild speed and accuracy across all high-frequency DSA patterns (~3 hours/day).

---

## 1. Daily 3-Hour Structure

| Block | Time | Activity |
| :--- | :---: | :--- |
| **1. Template & Concept Warm-Up** | 45 min | Read the day's pattern cards in [00-one-page-card-per-pattern.md](./00-one-page-card-per-pattern.md) and write the core template in [07-templates-on-one-page-per-topic.md](./07-templates-on-one-page-per-topic.md) from memory. |
| **2. Timed Problem Sprint** | 90 min | Solve **3 medium problems** (25–30 min cap each). If stuck at 15 min, read the pattern hint only—not the code. |
| **3. Post-Mortem & Flashcards** | 45 min | Log every bug in your error log, check [05-common-mistakes-checklist.md](./05-common-mistakes-checklist.md), and drill 15 topic flashcards from [08-flashcards-by-topic.md](./08-flashcards-by-topic.md). |

---

## 2. Day-by-Day Curriculum

### Day 1 — Arrays, Hashing, Two Pointers & Sliding Window
- **Patterns:** Frequency maps, Prefix Sum + `HashMap`, Opposite-End Two Pointers, Variable Sliding Window (`atMost(k) - atMost(k - 1)`).
- **Drill Focus:** Handling negative numbers (Prefix Sum vs Sliding Window), skipping duplicates in 3Sum, `long` prefix accumulators.
- **Exit Check:** Can write variable sliding window and prefix-sum-count from memory in under 3 minutes.

### Day 2 — Binary Search, Sorting & Greedy Intervals
- **Patterns:** Lower/upper bound, Rotated Sorted Array, Binary Search on Answer Space, Interval Merging & Activity Selection.
- **Drill Focus:** Safe midpoint `lo + (hi - lo) / 2`, choosing `while (lo < hi)` vs `while (lo <= hi)`, overflow-safe `Integer.compare` in interval sorting.
- **Exit Check:** Correctly derive `lo`, `hi`, and `feasible(mid)` for a "minimize the maximum" problem.

### Day 3 — Linked Lists, Stacks, Monotonic Structures & Heaps
- **Patterns:** Dummy head, Fast/Slow pointers, In-place reversal, Monotonic Stack (NGE/Histogram), Monotonic Deque (Window Max), Top-$K$ / Two-Heaps.
- **Drill Focus:** `ArrayDeque` API (`push`/`pop`/`peek` vs `offerLast`/`pollFirst`), min-heap of size $k$ for $k$-th largest, lazy deletion.
- **Exit Check:** Zero `NullPointerException` or `Stack`/`Vector` usage.

### Day 4 — Trees, BSTs & Tries
- **Patterns:** Pre/In/Post-order DFS, Level-order BFS, Diameter/Max Path Sum (return vs global update), BST validation (`(min, max)` bounds), LCA, Trie insert/search.
- **Drill Focus:** Separating what a recursive helper *returns* to its parent from the *global answer* it updates.
- **Exit Check:** Solve 1 tree path problem and 1 BST/LCA problem without looking at notes.

### Day 5 — Graphs: BFS/DFS, Topological Sort, DSU & Dijkstra
- **Patterns:** Grid 4-dir BFS, Multi-Source BFS, Kahn's Topological Sort, Union-Find (`DSU`), Dijkstra with lazy deletion.
- **Drill Focus:** Marking `visited` on **enqueue**, handling disconnected components, `INF = Long.MAX_VALUE / 4`.
- **Exit Check:** Implement Kahn's algorithm and Dijkstra cleanly from memory.

### Day 6 — Backtracking & Dynamic Programming
- **Patterns:** Subsets/Combinations/Permutations with duplicate skipping, 1D DP (House Robber/Coin Change), 2D Grid/LCS DP, 0/1 vs Unbounded Knapsack.
- **Drill Focus:** Defining `dp` state clearly in one sentence before writing transitions; backward vs forward capacity loop.
- **Exit Check:** Convert one top-down memoized solution into a space-optimized bottom-up loop.

### Day 7 — Timed Mock Simulation & Weak-Spot Repair
- **Morning (90 min):** 2–3 unseen medium/hard problems back-to-back under strict interview conditions (no notes, speak aloud, dry-run before running).
- **Afternoon (90 min):** Re-solve the 3 hardest problems you missed during Days 1–6 cold, then run a final pass over [05-common-mistakes-checklist.md](./05-common-mistakes-checklist.md).

---

## 3. Readiness Self-Check

You are ready for interviews when:
- You recognize the primary pattern within **2 minutes** of reading a medium problem.
- You write bug-free boilerplate (BFS, Binary Search, Sliding Window, DSU) **without IDE autocomplete**.
- You catch overflow, comparator, and edge-case bugs **during your own dry-run** before hitting submit.

---

**Navigation:** [<- Previous](./09-last-day-revision-plan.md) | [Module Index](./README.md) | [Next ->](./11-spaced-repetition-schedule.md)
