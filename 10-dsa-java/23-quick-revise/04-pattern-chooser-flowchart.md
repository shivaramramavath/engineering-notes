# 04 — Pattern Chooser Flowchart

> Rapidly map problem structure and constraints to the right algorithmic pattern in under 30 seconds.

---

## 1. Decision Flowchart

```mermaid
flowchart TD
    S["Analyze Input & Goal"] --> D1{"Input Type?"}
    D1 -->|"Array / String"| A1{"Contiguous Subarray?"}
    D1 -->|"Tree / Graph / Grid"| G1{"Weighted Shortest Path?"}
    D1 -->|"Generate All / Small n <= 20"| B1["Backtracking or Bitmask DP"]
    D1 -->|"Optimize / Count Ways"| DP1{"Monotonic Binary Search?"}

    A1 -->|"Yes + Non-negative / Monotonic"| SW["Sliding Window"]
    A1 -->|"Yes + Negatives / Exact Sum"| PS["Prefix Sum + HashMap"]
    A1 -->|"No + Sorted / Pair"| TP["Two Pointers"]
    A1 -->|"Next Greater / Span"| MS["Monotonic Stack / Deque"]

    G1 -->|"Yes (Non-negative)"| DJ["Dijkstra (PriorityQueue)"]
    G1 -->|"Unweighted / Level Order"| BFS["BFS (ArrayDeque)"]
    G1 -->|"Dependencies / Cycles"| TOPO["Topological Sort / DSU"]

    DP1 -->|"Yes (Min-Max / Max-Min)"| BS["Binary Search on Answer"]
    DP1 -->|"No (Local Choice Optimal?)"| GR["Greedy / Intervals"]
    DP1 -->|"No (Overlapping Subproblems)"| DP["Dynamic Programming"]
```

---

## 2. Constraint & Keyword Decision Table

| Problem Signal / Keyword | Primary Pattern | Fallback / Alternative |
| :--- | :--- | :--- |
| Sorted array, pair/triplet sum, palindrome | **Two Pointers** | Binary Search |
| Longest/shortest contiguous subarray (non-negative / freq) | **Sliding Window** | Prefix Sum |
| Subarray sum = $k$ (with negatives), divisible by $k$ | **Prefix Sum + HashMap** | — |
| Sorted / rotated array, "minimize the maximum" | **Binary Search (Index / Answer)** | — |
| Next greater/smaller element, histogram, window max | **Monotonic Stack / Deque** | — |
| $k$-th largest/smallest, merge $k$ lists, streaming median | **Heap (`PriorityQueue`) / Two Heaps** | Quickselect ($O(n)$ avg) |
| Shortest path in unweighted graph / grid | **BFS (`ArrayDeque`)** | Multi-source BFS |
| Shortest path with non-negative weights | **Dijkstra (`PriorityQueue`)** | 0-1 BFS (weights in $\{0, 1\}$) |
| Shortest path with negative weights | **Bellman-Ford / SPFA** | Floyd-Warshall ($V \le 400$) |
| Dynamic connectivity, cycle in undirected graph, MST | **Union-Find (`DSU`) / Kruskal** | DFS components |
| Course schedule, build order, longest path in DAG | **Topological Sort (Kahn's BFS)** | DFS + post-order |
| Prefix matching, autocomplete, max XOR pair | **Trie / Bitwise Trie** | `HashSet` (fixed length) |
| Range sum/min/max with point/range updates | **Fenwick Tree (BIT) / Segment Tree** | Prefix sum (if static) |
| All subsets, permutations, combinations ($n \le 20$) | **Backtracking** | Bitmask iteration |
| Count ways, min/max cost with choices & overlapping states | **Dynamic Programming** | Memoized DFS |
| Activity selection, merge intervals, jump/gas station | **Greedy / Interval Sort** | DP (if greedy fails) |

---

**Navigation:** [<- Previous](./03-big-o-of-java-collections-table.md) | [Module Index](./README.md) | [Next ->](./05-common-mistakes-checklist.md)
