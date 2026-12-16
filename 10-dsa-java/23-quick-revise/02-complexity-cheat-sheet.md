# 02 — Complexity Cheat Sheet

> Constraint-to-complexity mapping, Master Theorem, amortized vs worst-case analysis, and recursion space rules.

---

## 1. Input Size ($n$) to Target Complexity

Assuming ~ $10^7$–$10^8$ simple operations per second in Java:

| Max $n$ | Max Acceptable Time | Typical Patterns |
| :--- | :--- | :--- |
| $n \le 10$ | $O(n!)$ | Permutations, TSP brute force |
| $n \le 20$ | $O(2^n)$ or $O(n \cdot 2^n)$ | Subsets, bitmask DP, meet-in-the-middle ($n \le 40 \to 2^{20}$) |
| $n \le 100$ | $O(n^3)$ | Floyd-Warshall, interval DP, matrix multiplication |
| $n \le 500$–$1000$ | $O(n^2)$ | 2D DP, all-pairs checks, $O(V^2)$ dense graph |
| $n \le 10^4$ | $O(n^2)$ (tight) or $O(n \log^2 n)$ | Simple inner loops without heavy allocation |
| $n \le 10^5$ | $O(n \log n)$ | Sorting, binary search, heaps, Fenwick/Segment tree, Dijkstra |
| $n \le 10^6$ | $O(n)$ | Two pointers, sliding window, prefix sum, monotonic stack, BFS/DFS |
| $n \le 10^{18}$ | $O(\log n)$ or $O(1)$ | Binary search on answer, math/bit tricks, matrix exponentiation |

---

## 2. Complexity Hierarchy (Fastest to Slowest)

$$O(1) < O(\alpha(n)) < O(\log \log n) < O(\log n) < O(\sqrt{n}) < O(n) < O(n \log n) < O(n^2) < O(n^3) < O(2^n) < O(n!)$$

- $\alpha(n)$: Inverse Ackermann function (DSU with path compression + union by rank; $\alpha(n) \le 4$ for all practical $n$).
- $O(n \log \log n)$: Sieve of Eratosthenes.

---

## 3. Master Theorem Quick Reference

For recurrences of the form $T(n) = a\,T(n / b) + O(n^d)$ where $a \ge 1, b > 1$:

| Condition | Result | Classic Example |
| :--- | :--- | :--- |
| $d < \log_b a$ | $O(n^{\log_b a})$ | Binary tree traversal ($a=2, b=2, d=0 \implies O(n)$); Karatsuba ($O(n^{1.585})$) |
| $d = \log_b a$ | $O(n^d \log n)$ | Merge sort ($a=2, b=2, d=1 \implies O(n \log n)$); Binary search ($a=1, b=2, d=0 \implies O(\log n)$) |
| $d > \log_b a$ | $O(n^d)$ | Work dominated by root split |

For **decrease-and-conquer**:
- $T(n) = T(n - 1) + O(1) \implies O(n)$ (linear recursion)
- $T(n) = T(n - 1) + O(n) \implies O(n^2)$ (naive selection/insertion)
- $T(n) = 2\,T(n - 1) + O(1) \implies O(2^n)$ (naive Fibonacci / subsets)

---

## 4. Amortized vs Worst-Case Complexity

| Operation / Structure | Amortized | Worst-Case (Single Call) | Why |
| :--- | :--- | :--- | :--- |
| `ArrayList.add(e)` | $O(1)$ | $O(n)$ | Resize + `Arrays.copyOf` when capacity fills (~1.5x growth) |
| `ArrayDeque.addLast(e)` | $O(1)$ | $O(n)$ | Circular array doubles when full |
| `HashMap.get` / `put` | $O(1)$ average | $O(\log n)$ (treeified) / $O(n)$ (non-`Comparable` collisions) | Rehashing on load $> 0.75$; bucket treeifies at $\ge 8$ if capacity $\ge 64$ |
| Monotonic stack/deque loop | $O(1)$ per step ($O(n)$ total) | $O(n)$ on a single step | Inner `while` pops at most $n$ elements across entire run |
| DSU `find` / `union` | $O(\alpha(n))$ | $O(\log n)$ (without path compression) | Path compression flattens trees over repeated queries |

---

## 5. Space Complexity Rules

1. **Auxiliary Space vs Total Space:** Interviews usually ask for **auxiliary space** (extra memory beyond the input, excluding output if specified—clarify both!).
2. **Recursion Stack:** Depth $d$ costs $O(d)$ stack frames:
   - Balanced binary tree: $O(\log n)$; skewed tree: $O(n)$.
   - Quicksort: $O(\log n)$ average, $O(n)$ worst-case without tail-call / smaller-partition-first.
   - Grid DFS on $R \times C$ grid: up to $O(R \cdot C)$ stack frames (prefer BFS or iterative DFS if $R \cdot C \ge 10^5$ to avoid `StackOverflowError`).
3. **String Immutability:** Concatenating `s += ch` inside an $n$-iteration loop allocates $O(n^2)$ characters total—always use `StringBuilder` for $O(n)$ time and space.

---

**Navigation:** [<- Previous](./01-java-collections-cheat-sheet.md) | [Module Index](./README.md) | [Next ->](./03-big-o-of-java-collections-table.md)
