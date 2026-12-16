# 02 — Memory Limits and GC Considerations

> How to budget 256 MB / 512 MB judge memory limits in Java: object header overhead, primitive vs boxed memory math, rolling DP arrays, GC pause avoidance, and JVM stack limits.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [01 — Optimisation Checklist for Java](./01-optimisation-checklist-for-java.md), [01 — Recursion Depth & Iterative Conversion](../01-java-toolbox/05-recursion-depth-and-converting-to-iterative.md) |
| **Estimated Time** | 25–30 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [JVM Object & Array Memory Math](#1-jvm-object--array-memory-math)
2. [Memory Footprint Comparison ($N = 10^6$)](#2-memory-footprint-comparison-n--106)
3. [Reducing Allocation & GC Pressure](#3-reducing-allocation--gc-pressure)
4. [Rolling Arrays for DP Space Compression](#4-rolling-arrays-for-dp-space-compression)
5. [Heap vs Stack (`StackOverflowError`)](#5-heap-vs-stack-stackoverflowerror)
6. [Quick Revise Card](#6-quick-revise-card)

---

## 1. JVM Object & Array Memory Math

On 64-bit HotSpot with Compressed OOPs (default for heaps $< 32$ GB):
- **Object header:** **12 bytes** (mark word + compressed class pointer), padded up to a **multiple of 8 bytes**.
- **Array header:** **16 bytes** (12-byte object header + 4-byte `length`), plus elements, padded to 8 bytes.
- **`Integer` object:** 12-byte header + 4-byte `int` = **16 bytes** per boxed integer, plus a 4-byte reference in an `Integer[]` or `ArrayList` backing `Object[]` = **20 bytes/element** (vs **4 bytes/element** in `int[]`).
- **`HashMap.Node<K,V>`:** 12-byte header + `int hash` (4) + `key` ref (4) + `val` ref (4) + `next` ref (4) = **28 -> 32 bytes** per entry, *plus* the boxed key/value objects and the `Node[]` table array.

---

## 2. Memory Footprint Comparison ($N = 10^6$)

| Structure ($10^6$ `int`s) | Approx. Heap Usage | Fits in 256 MB? | Notes |
| :--- | :---: | :---: | :--- |
| `int[1_000_000]` | **~4 MB** | Easily | Contiguous; zero GC scanning of elements |
| `long[1_000_000]` | **~8 MB** | Easily | Ideal for prefix sums / packed pairs |
| `Integer[1_000_000]` (distinct) | **~20 MB** | Yes | 4 MB ref array + 16 MB `Integer` objects |
| `HashMap<Integer, Integer>` ($10^6$ entries) | **~64–80 MB** | Tight | `Node` (32 B) + 2 `Integer`s (32 B) + table array |
| `int[5000][5000]` | **~100 MB** | Tight | 5,000 `int[]` objects; watch multi-test-case reuse |
| `int[10000][10000]` | **~400 MB** | **MLE (256 MB)** | Exceeds 256 MB limit -> `OutOfMemoryError` |

> **Rule of thumb:** On a 256 MB judge limit, keep total live primitive allocations under **~150 MB** to leave headroom for JVM metaspace, GC, and I/O buffers.

---

## 3. Reducing Allocation & GC Pressure

Even when peak live memory is small, **allocation rate** inside tight loops triggers frequent young-gen GC pauses:

1. **Avoid per-iteration `new int[]{u, v}` or `new Pair<>(u, v)`** inside $10^6$-iteration BFS/DFS loops when two parallel `int[]` queues or a packed `long` (`((long) u << 32) | (v & 0xFFFF_FFFFL)`) works.
2. **Reuse scratch buffers across test cases:** If there are $T = 10^4$ test cases with $\sum N \le 2 \times 10^5$, allocate `new int[n]` **per test case** of size `n` (not `new int[200_000]` $T$ times, which allocates $8$ GB of garbage and causes TLE/MLE!).
3. **Clear only touched indices** when reusing a single global array across test cases.
4. **Compact Strings (Java 9+, JEP 254):** ASCII/Latin-1 `String`s store 1 byte/char (`byte[]` + `coder`), half the size of `char[]` (2 bytes/char). Still, if you mutate characters repeatedly, use a single `char[]` or `byte[]` instead of creating millions of `String` substrings.

---

## 4. Rolling Arrays for DP Space Compression

If a 2D DP `dp[N][W]` with $N = 5{,}000, W = 20{,}000$ uses `long[5001][20001]` ($\approx 800$ MB -> MLE), check if `dp[i][w]` only depends on `dp[i - 1][...]`:

```java
// dsa/extras/RollingKnapsack.java
static long knapsack1D(int[] wt, int[] val, int cap) {
    long[] dp = new long[cap + 1];
    for (int i = 0; i < wt.length; i++) {
        // Iterate backwards so each item is used at most once (0/1 knapsack)
        for (int w = cap; w >= wt[i]; w--) {
            dp[w] = Math.max(dp[w], dp[w - wt[i]] + val[i]);
        }
    }
    return dp[cap];
}
```
This drops memory from **800 MB** ($O(NW)$) to **160 KB** ($O(W)$) and improves L1/L2 cache hit rate.

---

## 5. Heap vs Stack (`StackOverflowError`)

- **JVM thread stack (`-Xss`)** is typically **512 KB – 1 MB** by default on Linux/Windows judges.
- Each recursive Java call frame consumes ~48–96 bytes depending on local variables, so recursion depth $> 5{,}000$–$10{,}000$ risks `StackOverflowError` on a skewed tree or path graph ($N = 10^5$).
- **Fix:** Convert deep DFS/tree traversals to an explicit `ArrayDeque<Integer>` on the **heap** (which has 256+ MB available).

---

## 6. Quick Revise Card

- **Sizes:** `int` = 4 B, `long` = 8 B, boxed `Integer` = 16 B + 4 B ref, `HashMap` entry $\approx$ 64–80 B total.
- **256 MB Safe Cap:** $\le 3 \times 10^7$ `int`s (~120 MB) or $\le 1.5 \times 10^7$ `long`s.
- **Anti-GC Habits:** Never allocate `new int[MAXN]` inside a $T$-test-case loop; size to `n` or reuse and reset touched indices.
- **Recursion > 5,000:** Use heap-allocated `ArrayDeque` to prevent `StackOverflowError`.

---

**Navigation:** [<- Previous](./01-optimisation-checklist-for-java.md) | [Module Index](./README.md) | [Next ->](./03-modern-java-for-dsa.md)
