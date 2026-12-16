# 00 — Reading Code and Debugging Techniques

> How to read unfamiliar DSA code quickly by tracking invariants, and how to isolate bugs in minutes using dry-run trace tables, invariant assertions, and randomized counterexample shrinking.

| Attribute | Value |
| :--- | :--- |
| **Level** | All Levels |
| **Prerequisites** | [Module 00 — Testing Your Own Solutions](../00-start-here/05-testing-your-own-solutions.md), [Module 01 — Java Pitfalls in DSA](../01-java-toolbox/07-java-pitfalls-in-dsa.md) |
| **Estimated Time** | 25–30 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [How to Read DSA Code Quickly](#1-how-to-read-dsa-code-quickly)
2. [The Dry-Run Trace Table](#2-the-dry-run-trace-table)
3. [Finding Bugs with Invariants & Assertions](#3-finding-bugs-with-invariants--assertions)
4. [Shrinking Failing Cases with Randomized Stress Testing](#4-shrinking-failing-cases-with-randomized-stress-testing)
5. [Common Java DSA Bug Checklist](#5-common-java-dsa-bug-checklist)
6. [Quick Revise Card](#6-quick-revise-card)

---

## 1. How to Read DSA Code Quickly

When reading an editorial solution, a teammate's PR, or your own code from last month, do **not** read line-by-line from top to bottom first. Read in four passes:

1. **Signature & Return Contract:** What are the input types, index base (`0`-indexed vs `1`-indexed), mutability assumptions, and failure sentinel (`-1`, `0`, `Optional`)?
2. **State Definition:** What does `dp[i][j]`, `windowMap`, or `[lo, hi)` mean in one sentence?
3. **Loop Bounds & Termination:** Is the binary search half-open `[lo, hi)` or closed `[lo, hi]`? Does `while (lo < hi)` guarantee progress on every branch?
4. **Update Order:** In DP or graph relaxation, are reads happening from the previous layer or the already-mutated current layer?

---

## 2. The Dry-Run Trace Table

Never trace code in your head when a loop has more than two state variables. Write a 4-column trace table on paper or in comments for a tiny input ($N = 3$ or $N = 4$).

Example: tracing `lowerBound` (first index `i` where `a[i] >= target`) on `a = [2, 4, 4, 7]`, `target = 4`:

```java
// dsa/extras/ExtrasVerification.java#lowerBound
static int lowerBound(int[] a, int target) {
    int lo = 0;
    int hi = a.length; // half-open [lo, hi)
    while (lo < hi) {
        int mid = lo + ((hi - lo) >>> 1);
        if (a[mid] < target) {
            lo = mid + 1;
        } else {
            hi = mid;
        }
    }
    return lo;
}
```

| Step | `lo` | `hi` | `mid` | `a[mid]` | Branch | Invariant (`a[0..lo-1] < 4`, `a[hi..n-1] >= 4`) |
| :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| Init | `0` | `4` | — | — | — | Both regions empty |
| 1 | `0` | `4` | `2` | `4` | `hi = mid = 2` | `a[2..3] = [4, 7] >= 4` |
| 2 | `0` | `2` | `1` | `4` | `hi = mid = 1` | `a[1..3] = [4, 4, 7] >= 4` |
| 3 | `0` | `1` | `0` | `2` | `lo = mid + 1 = 1` | `a[0..0] = [2] < 4` |
| Exit | `1` | `1` | — | — | `lo == hi` -> return `1` | First index `>= 4` is `1` |

---

## 3. Finding Bugs with Invariants & Assertions

Every tricky loop maintains an invariant. If you state it explicitly and check it on small inputs, off-by-one errors surface immediately:

- **Two Pointers / Sliding Window:** Window `[left, right]` satisfies the validity condition at the end of every outer iteration.
- **Binary Search (`[lo, hi)`):** Every index `< lo` is definitively rejected; `hi` is the earliest known valid candidate (or `n`).
- **Dijkstra:** Once a node `u` is popped with `d == dist[u]`, `dist[u]` is final (requires all edge weights $\ge 0$).

In local scratch runs, enable JVM assertions (`java -ea ...`) to catch broken invariants early:

```java
// DebugInvariantExample
assert lo >= 0 && hi <= a.length && lo <= hi : "Invalid bounds: " + lo + ", " + hi;
```

---

## 4. Shrinking Failing Cases with Randomized Stress Testing

When a solution fails on a hidden judge test with $N = 10^5$, debugging the huge case is hopeless. Instead, run a **brute-force oracle** on tiny random inputs ($N \in [0, 12]$) until it disagrees — the first mismatch is usually a 4-element counterexample you can trace in 30 seconds.

```java
// dsa/extras/ExtrasVerification.java#verifyLowerBound
static void verifyLowerBound() {
    Random rng = new Random(2026L);
    for (int t = 0; t < 2000; t++) {
        int n = rng.nextInt(50);
        int[] a = new int[n];
        for (int i = 0; i < n; i++) {
            a[i] = rng.nextInt(41) - 20;
        }
        Arrays.sort(a);
        int target = rng.nextInt(45) - 22;
        int got = lowerBound(a, target);
        int exp = lowerBoundBrute(a, target);
        if (got != exp) {
            throw new AssertionError("lowerBound mismatch: got=" + got + " exp=" + exp);
        }
    }
}
```

**Verified:** `lowerBound` vs `lowerBoundBrute` passed 2,000 randomized tests (seed `2026L`, `n` in `[0, 49]`) in `ExtrasVerification.java` on JDK 25.0.1.

---

## 5. Common Java DSA Bug Checklist

| Bug Pattern | Symptom | Fix |
| :--- | :--- | :--- |
| `(lo + hi) / 2` | Negative index / `ArrayIndexOutOfBoundsException` when `lo + hi > Integer.MAX_VALUE` | `lo + ((hi - lo) >>> 1)` |
| `(a, b) -> a - b` comparator | Wrong sort order when `a` is negative and `b` is large positive | `Integer.compare(a, b)` |
| `Integer == Integer` | Passes small tests (`[-128, 127]`), fails on larger IDs/counts | `.equals()` or unbox to `int` |
| `int` multiplication overflow | Silent wrap-around when computing `n * (n - 1) / 2` or `a * b` | `(long) a * b` before dividing/modding |
| Shared mutable `List` in backtracking | Result list contains empty or identical lists at the end | `res.add(new ArrayList<>(path))` |
| Stale `PriorityQueue` entries | Dijkstra/Prim visits a node twice or uses outdated distance | `if (d > dist[u]) continue;` |

---

## 6. Quick Revise Card

- **4-Pass Code Read:** Contract -> State meaning -> Bounds/termination -> Update order.
- **Fastest Bug Finder:** Brute-force oracle + random `n <= 10` loop (`Random(seed)`) to get a minimal counterexample.
- **Binary Search Safe Mid:** `lo + ((hi - lo) >>> 1)`.
- **Three Pitfalls:** (1) Tracing in your head instead of a 4-column table, (2) debugging $N = 10^5$ instead of shrinking to $N \le 8$, (3) forgetting `new ArrayList<>(path)` in backtracking.

---

**Navigation:** [<- Previous](../23-quick-revise/README.md) | [Module Index](./README.md) | [Next ->](./01-optimisation-checklist-for-java.md)
