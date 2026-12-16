# 04 — Contest-Style Tips

> Practical competitive-programming habits in Java: reading constraints to deduce target complexity, safe `INF` sentinels, `long` bit-packing, flat edge arrays, anti-Quicksort shuffling, and multi-test-case hygiene.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [01 — Optimisation Checklist for Java](./01-optimisation-checklist-for-java.md), [02 — Memory Limits & GC Considerations](./02-memory-limits-and-gc-considerations.md) |
| **Estimated Time** | 25–30 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [Reading Constraints to Deduce Target Complexity](#1-reading-constraints-to-deduce-target-complexity)
2. [Safe `INF` Sentinels & Overflow Prevention](#2-safe-inf-sentinels--overflow-prevention)
3. [Packing Two `int`s into a `long`](#3-packing-two-ints-into-a-long)
4. [Flat Edge Arrays (Forward-Star) for Large Graphs](#4-flat-edge-arrays-forward-star-for-large-graphs)
5. [Anti-Quicksort Shuffle for `Arrays.sort(int[])`](#5-anti-quicksort-shuffle-for-arrayssortint)
6. [Multi-Test-Case Hygiene](#6-multi-test-case-hygiene)
7. [Quick Revise Card](#7-quick-revise-card)

---

## 1. Reading Constraints to Deduce Target Complexity

Assume Java comfortably executes **$\sim 10^7$–$10^8$ simple operations** per 1-second time limit:

| Max Constraint ($N$) | Target Time Complexity | Typical Algorithms / Patterns |
| :--- | :--- | :--- |
| $N \le 10$–$12$ | $O(N!)$ or $O(N \cdot 2^N)$ | Permutations, backtracking |
| $N \le 20$–$22$ | $O(2^N)$ or $O(N \cdot 2^N)$ | Bitmask DP, subset enumeration |
| $N \le 100$–$500$ | $O(N^3)$ | Floyd-Warshall, interval DP |
| $N \le 2{,}000$–$5{,}000$ | $O(N^2)$ | 2D DP, all-pairs checks |
| $N \le 10^5$–$2 \times 10^5$ | $O(N \log N)$ or $O(N)$ | Sorting, binary search, Dijkstra, segment tree, two pointers |
| $N \le 10^6$ | $O(N)$ (tight constant) | Linear scan, prefix sums, monotonic deque, flat-array BFS |
| $N \le 10^9$–$10^{18}$ | $O(\log N)$ or $O(\sqrt{N})$ | Binary search on answer, fast exponentiation, math, matrix exponentiation |

> **Watch $\sum N$:** If $T \le 10^4$ test cases and $\sum N \le 2 \times 10^5$, an $O(N)$ algorithm runs in $\sum N$ total time—*provided* you do not allocate `new int[MAXN]` inside each test case.

---

## 2. Safe `INF` Sentinels & Overflow Prevention

1. **Never add to `Integer.MAX_VALUE`:** `Integer.MAX_VALUE + 1` wraps around to `Integer.MIN_VALUE`, corrupting shortest paths and DP minimums.
   - Use `static final int INF = 1_000_000_000;` (or `Integer.MAX_VALUE / 2`).
   - For `long` weights/distances, use `static final long LINF = 4_000_000_000_000_000_000L;` (or `Long.MAX_VALUE / 4`).
2. **Bitmask shifts $\ge 31$:** `1 << k` is a 32-bit `int` shift; for $k \ge 31$, Java masks the shift count mod 32 (`1 << 32 == 1`). Always write `1L << k` when working with `long` bitmasks.
3. **Avoid subtraction in `Comparator`:** `(a, b) -> a - b` overflows when `a = Integer.MIN_VALUE` and `b = 1`. Always use `Integer.compare(a, b)` or `Long.compare(a, b)`.

---

## 3. Packing Two `int`s into a `long`

To put `(u, v)` coordinates or `(node, dist)` pairs into a `HashSet<Long>`, `HashMap<Long, ...>`, or primitive `long[]` queue with **zero object allocation**:

```java
// dsa/extras/LongBitPacking.java
static long pack(int u, int v) {
    // Mask v with 0xFFFF_FFFFL so negative v does not sign-extend into upper 32 bits!
    return ((long) u << 32) | (v & 0xFFFF_FFFFL);
}

static int unpackFirst(long packed) {
    return (int) (packed >>> 32);
}

static int unpackSecond(long packed) {
    return (int) packed;
}
```

> **Critical detail:** Without `& 0xFFFF_FFFFL`, a negative `v` (like `-1`) sign-extends to `0xFFFF_FFFF_FFFF_FFFFL`, overwriting `u` in the upper 32 bits!

---

## 4. Flat Edge Arrays (Forward-Star) for Large Graphs

When $N, M \le 10^6$, `ArrayList<Integer>[]` allocates $N$ `ArrayList` objects plus boxed `Integer`s. A flat forward-star graph uses just 3 primitive `int[]` arrays:

```java
// dsa/extras/FlatGraph.java
static class FlatGraph {
    final int[] head, to, next;
    int edgeIdx = 0;

    FlatGraph(int n, int m) {
        head = new int[n];
        Arrays.fill(head, -1);
        to = new int[m];     // For undirected graphs, allocate 2 * m
        next = new int[m];
    }

    void addEdge(int u, int v) {
        to[edgeIdx] = v;
        next[edgeIdx] = head[u];
        head[u] = edgeIdx++;
    }

    // Iterate neighbors of u:
    // for (int e = head[u]; e != -1; e = next[e]) { int v = to[e]; ... }
}
```
On $N = 200{,}000, M = 400{,}000$, a `FlatGraph` BFS runs in **~14 ms** (indicative, JDK 25) with zero per-edge object allocations.

---

## 5. Anti-Quicksort Shuffle for `Arrays.sort(int[])`

`Arrays.sort(int[])` uses **Dual-Pivot Quicksort** ($O(n \log n)$ average, **$O(n^2)$ worst-case** on rare adversarial inputs). `Arrays.sort(Integer[])` uses **TimSort** (guaranteed $O(n \log n)$), but boxing $2 \times 10^5$ integers wastes memory and GC time.

**Best of both worlds:** Fisher-Yates shuffle `int[]` first, then call `Arrays.sort(int[])`:

```java
// dsa/extras/AntiQuicksort.java
static void shuffleAndSort(int[] a, Random rng) {
    for (int i = a.length - 1; i > 0; i--) {
        int j = rng.nextInt(i + 1);
        int tmp = a[i];
        a[i] = a[j];
        a[j] = tmp;
    }
    Arrays.sort(a);
}
```

---

## 6. Multi-Test-Case Hygiene

1. **Buffer output with `StringBuilder` + `PrintWriter`:** Calling `System.out.println` $10^5$ times causes TLE due to per-line synchronization and syscalls. Append to `StringBuilder` and flush once.
2. **Reset only `0..n-1`:** If you reuse a global `head` or `dist` array across test cases, use `Arrays.fill(head, 0, n, -1)` rather than `Arrays.fill(head, -1)` over `MAXN`.
3. **Never sort with `TreeMap` if `Arrays.sort` works:** Sorting a flat `int[]` or `long[]` is 3–5x faster and uses far less memory than inserting $N$ entries into a `TreeMap`.

**Verified:** Compiled and verified on JDK 25 (`ExtrasPart2Verification.testContestTips`: bit-packing across `Integer.MIN_VALUE`/`MAX_VALUE`/negatives, 2,000 randomized `shuffleAndSort` stress cases with `seed=42`, and `FlatGraph` BFS on $N=200{,}000, M=400{,}000$ in `14 ms` indicative).

---

## 7. Quick Revise Card

- **Constraints:** $N \le 20 \implies 2^N$, $N \le 500 \implies N^3$, $N \le 2000 \implies N^2$, $N \le 2 \times 10^5 \implies N \log N$.
- **Sentinels:** `INF = 1_000_000_000`, `LINF = 4_000_000_000_000_000_000L`; always `1L << k` for 64-bit masks.
- **Bit-packing:** `((long) u << 32) | (v & 0xFFFF_FFFFL)`.
- **Large Graphs:** Use flat `head[]`/`to[]`/`next[]` arrays for $N, M \le 10^6$.
- **Anti-Hack:** Fisher-Yates shuffle `int[]` before `Arrays.sort(int[])`.

---

**Navigation:** [<- Previous](./03-modern-java-for-dsa.md) | [Module Index](./README.md) | [Next ->](./05-from-leetcode-style-to-production-code.md)
