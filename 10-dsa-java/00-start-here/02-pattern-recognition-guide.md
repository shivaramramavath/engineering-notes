# 02 — Pattern Recognition Guide

> How to map problem-statement keywords, data shapes, and constraints directly to the right DSA pattern in under 60 seconds.

| Attribute | Value |
| :--- | :--- |
| **Level** | Foundation |
| **Prerequisites** | [01 — Problem-Solving Framework](./01-problem-solving-framework.md) |
| **Estimated Time** | 30–35 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [Decision Flowchart](#1-decision-flowchart)
2. [Keyword-to-Pattern Cheat Table](#2-keyword-to-pattern-cheat-table)
3. [Data-Shape Signals](#3-data-shape-signals)
4. [Disambiguating Similar Patterns](#4-disambiguating-similar-patterns)
5. [Quick Revise Card](#5-quick-revise-card)

---

## 1. Decision Flowchart

Use this high-level decision tree during the **Optimise** step of the framework:

```mermaid
flowchart TD
    A["Read Problem & Check N"] --> B{"Input is Graph or Grid?"}
    B -- Yes --> C{"Weighted or Shortest Path?"}
    C -- Unweighted --> D["BFS / DFS / Union-Find"]
    C -- Weighted --> E["Dijkstra / Bellman-Ford / MST"]
    B -- No --> F{"Input is Tree?"}
    F -- Yes --> G["DFS (Recursion) / BFS (Level Order)"]
    F -- No --> H{"Sorted or Monotonic?"}
    H -- Yes --> I["Binary Search / Two Pointers"]
    H -- No --> J{"Contiguous Subarray / Substring?"}
    J -- Yes --> K["Sliding Window / Prefix Sum"]
    J -- No --> L{"All Combos or Optimal Choice?"}
    L -- "All Combos (N <= 20)" --> M["Backtracking / Bitmask"]
    L -- "Optimal / Count Ways" --> N["DP / Greedy / Heap"]
```

*(14 nodes — kept deliberately compact so you can recall it in an interview.)*

## 2. Keyword-to-Pattern Cheat Table

| Problem Statement Signal | Primary Pattern(s) | Typical Java Toolbox |
| :--- | :--- | :--- |
| *"Sorted array"*, *"find target"*, *"minimum/maximum X such that..."* | Binary Search (standard or on answer) | `Arrays.binarySearch`, custom `lo`/`hi` loop |
| *"Pair/triplet with target sum"*, *"sorted"*, *"in-place"* | Two Pointers | Two indices `l`, `r` |
| *"Longest/shortest contiguous subarray/substring with condition..."* | Sliding Window | `l`, `r` + `int[128]` or `HashMap` |
| *"Number of subarrays with sum = k"*, *"range sum queries"* | Prefix Sum + `HashMap` | `long[] pref`, `HashMap<Long, Integer>` |
| *"Next greater/smaller element"*, *"valid parentheses"*, *"histogram"* | Monotonic Stack / Stack | `ArrayDeque<Integer>` |
| *"Top K"*, *"Kth largest/smallest"*, *"merge K sorted"*, *"running median"* | Heap / Two Heaps | `PriorityQueue<T>` |
| *"Connected components"*, *"cycle"*, *"redundant edge"*, *"equivalence"* | Union-Find (DSU) or DFS/BFS | `DSU`, `List<List<Integer>>` |
| *"Shortest path in unweighted graph"*, *"minimum steps/moves"* | BFS | `ArrayDeque<Integer>` + `boolean[]` |
| *"Shortest path with non-negative weights"* | Dijkstra | `PriorityQueue<long[]>` |
| *"Prerequisites"*, *"course schedule"*, *"dependency order"* | Topological Sort (Kahn's BFS) | `int[] indegree`, `ArrayDeque` |
| *"Prefix matching"*, *"autocomplete"*, *"word dictionary"* | Trie | `TrieNode` (`children[26]`) |
| *"Generate all subsets / permutations / combinations"* | Backtracking | Recursive `dfs` + `List<T>` |
| *"Maximum/minimum cost"*, *"count ways"*, *"overlapping subproblems"* | Dynamic Programming | `dp[]` / `dp[][]` |
| *"Interval scheduling"*, *"merge intervals"*, *"minimum arrows/rooms"* | Sort + Greedy / Min-Heap | `Arrays.sort` + `PriorityQueue` |

## 3. Data-Shape Signals

- **Linked List:** Almost always **Fast & Slow Pointers** (cycle, middle), **Dummy Head** (insert/delete head cleanly), or **Iterative Reversal** (`prev`, `curr`, `next`).
- **Binary Tree:** Almost always **DFS** (return value from children to parent, or pass state top-down) or **BFS** (`ArrayDeque` for level-by-level).
- **2D Grid:** Treat as an implicit graph where each cell `(r, c)` has 4 neighbors. Use `int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}}` for BFS/DFS, or **2D DP** if movement is restricted to `right` and `down`.
- **String:** If lowercase English letters only (`'a'..'z'`), prefer `int[26]` over `HashMap<Character, Integer>` for speed and zero boxing.

## 4. Disambiguating Similar Patterns

### Sliding Window vs. Prefix Sum + `HashMap`
- **Sliding Window** works when expanding right *monotonically* increases (or decreases) the window metric (e.g., all positive numbers, character frequencies).
- **Prefix Sum + `HashMap`** is required when **negative numbers** are present in a subarray-sum problem, because shrinking the window no longer guarantees the sum decreases.

### Greedy vs. Dynamic Programming
- **Greedy** works when a local optimal choice never needs to be undone (e.g., sorting intervals by end time). Always test if you can construct a counterexample!
- **DP** is required when local choices interact with future choices (e.g., 0/1 Knapsack, Coin Change with arbitrary denominations).

### BFS vs. DFS
- **BFS** guarantees the **shortest path** in an unweighted graph.
- **DFS** is simpler for **exhaustive search**, **connected components**, **cycle detection**, and **tree properties** (height, diameter, LCA).

## 5. Quick Revise Card

- **First 3 Questions:** (1) Is it a Graph/Tree/Grid? (2) Is it sorted or contiguous? (3) Does $N$ force $O(N)$, $O(N \log N)$, or allow $O(2^N)$?
- **Classic Traps:** Sliding window on negative numbers (use Prefix Sum + `HashMap`); Greedy without checking counterexamples (might need DP).
- **60-Second Spoken Recap:** *"I classify problems by data shape and constraint first: graphs use BFS/DFS/Dijkstra/DSU, sorted inputs point to Binary Search or Two Pointers, contiguous subarrays point to Sliding Window or Prefix Sum, and choice/counting problems split between Backtracking ($N \le 20$), Greedy, and DP."*

---

**Navigation:** [<- Previous](./01-problem-solving-framework.md) | [Module Index](./README.md) | [Next ->](./03-input-size-to-complexity-cheat.md)
