# 03 — Input Size to Complexity Cheat Sheet

> How to read $N$ in the constraints and immediately know the slowest Big-O that will pass in Java.

| Attribute | Value |
| :--- | :--- |
| **Level** | Foundation |
| **Prerequisites** | [02 — Pattern Recognition Guide](./02-pattern-recognition-guide.md) |
| **Estimated Time** | 15–20 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [The Java Operations Budget](#1-the-java-operations-budget)
2. [$N$ to Allowed Complexity Table](#2-n-to-allowed-complexity-table)
3. [Constant-Factor Rules in Java](#3-constant-factor-rules-in-java)
4. [Quick Sanity Examples](#4-quick-sanity-examples)
5. [Quick Revise Card](#5-quick-revise-card)

---

## 1. The Java Operations Budget

Online judges typically give **1 to 2 seconds** per test case. In Java (after HotSpot JIT warmup on tight loops), a safe rule of thumb is:

$$\text{Safe budget per second} \approx 10^7 \text{ to } 5 \times 10^7 \text{ simple operations}$$

Aim for **$\le 10^7$–$10^8$ total operations** as your ceiling. If your rough operation count exceeds $10^8$, expect a Time Limit Exceeded (TLE), especially when using boxed objects (`Integer`, `HashMap`) instead of primitives (`int[]`).

## 2. $N$ to Allowed Complexity Table

| Max Input Size ($N$) | Worst Allowed Complexity | Typical Patterns & Algorithms |
| :--- | :--- | :--- |
| $N \le 10$ | $O(N!)$ or $O(N \cdot N!)$ | Permutations, N-Queens, brute-force TSP |
| $N \le 20$ | $O(2^N)$ or $O(N \cdot 2^N)$ | Subsets, backtracking, Bitmask DP |
| $N \le 100$ | $O(N^4)$ | 4-sum brute force, small grid/interval DP |
| $N \le 400$–$500$ | $O(N^3)$ | Floyd-Warshall, matrix multiplication, interval DP |
| $N \le 2{,}000$–$5{,}000$ | $O(N^2)$ | Nested loops, 2D DP, simple graph all-pairs BFS |
| $N \le 10^5$ | $O(N \log N)$ | Sorting, Binary Search, Heap, Segment Tree / Fenwick, Dijkstra |
| $N \le 10^6$ | $O(N)$ | Two Pointers, Sliding Window, Prefix Sum, Monotonic Stack, Linear DP, `HashMap` (with fast I/O) |
| $N \le 10^9$ | $O(\sqrt{N})$ or $O(\log N)$ | Primality / divisors ($O(\sqrt{N})$), Binary Search, Matrix Exponentiation ($O(\log N)$) |
| $N \le 10^{18}$ | $O(\log N)$ or $O(1)$ | Binary Search on answer, GCD, modular exponentiation, closed-form math |

## 3. Constant-Factor Rules in Java

Big-O hides constant factors that matter in Java:

1. **Primitive arrays vs. Boxed Collections:** `int[]` is contiguous in memory and cache-friendly. `ArrayList<Integer>` or `HashMap<Integer, Integer>` allocates `Integer` objects and chases pointers, often **3x–10x slower** at $N = 10^6$.
2. **I/O matters at $N \ge 10^5$:** `java.util.Scanner` can take >1 second just to read $2 \times 10^5$ integers. Use `BufferedReader` + `StringTokenizer` or a byte scanner (see [06 — Fast I/O](./06-fast-io-and-contest-template-in-java.md)).
3. **Recursion depth:** The default JVM stack holds roughly **5,000 to 15,000** frames depending on local variables and OS. If $N = 10^5$ and a tree or graph can be a straight line (skewed), recursive DFS can throw `StackOverflowError` — convert to iterative DFS with `ArrayDeque`.
4. **Memory budget:** A typical 256 MB limit holds roughly $6 \times 10^7$ `int`s or $3 \times 10^7$ `long`s. A `new int[10_000][10_000]` allocates 400 MB and causes `OutOfMemoryError`.

## 4. Quick Sanity Examples

- **$N = 2 \times 10^5$, time limit 1s:** $O(N^2) = 4 \times 10^{10}$ ops (TLE). Must be $O(N \log N) \approx 3.5 \times 10^6$ or $O(N)$.
- **$N = 18$, array values up to $10^9$:** $O(2^N \cdot N) \approx 4.7 \times 10^6$ ops (passes easily — think Bitmask DP or Backtracking).
- **$N = 10^9$, find $k$-th valid number:** Cannot even allocate an array of size $N$. Must use $O(\log N)$ Binary Search or $O(1)$ math.

## 5. Quick Revise Card

- **Budget:** Target $\le 10^7$–$10^8$ operations per second in Java.
- **Key Thresholds:** $N \le 20 \to 2^N$; $N \le 500 \to N^3$; $N \le 5{,}000 \to N^2$; $N \le 10^5 \to N \log N$; $N \le 10^6 \to N$; $N \ge 10^9 \to \log N$ or $\sqrt{N}$.
- **Java Traps:** `Scanner` TLEs at $10^5$; recursive DFS overflows stack on skewed $N = 10^5$ chains; `int[10_000][10_000]` exceeds 256 MB.

---

**Navigation:** [<- Previous](./02-pattern-recognition-guide.md) | [Module Index](./README.md) | [Next ->](./04-how-to-practise-and-track-progress.md)
