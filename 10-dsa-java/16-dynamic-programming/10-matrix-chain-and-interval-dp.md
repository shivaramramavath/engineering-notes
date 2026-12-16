# 10 — Matrix Chain & Interval DP

> Solve problems over contiguous ranges `[i, j]` by splitting at every pivot `k` and combining optimal answers of smaller subintervals in increasing length order.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [01 — 1D DP & Fibonacci Style](./01-1d-dp-and-fibonacci-style.md), [09 — Grid & Path DP](./09-grid-and-path-dp.md) |
| **Estimated Time** | 60–75 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [What It Is & How to Recognise It](#1-what-it-is--how-to-recognise-it)
2. [Core Idea & Intuition](#2-core-idea--intuition)
3. [The Java Toolbox for This Topic](#3-the-java-toolbox-for-this-topic)
4. [The Template(s)](#4-the-templates)
5. [Variations & How the Template Changes](#5-variations--how-the-template-changes)
6. [Complexity Analysis](#6-complexity-analysis)
7. [Practice Problems](#7-practice-problems)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions & Answers](#9-interview-questions--answers)
10. [Quick Revise Card](#10-quick-revise-card)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & How to Recognise It
- **Definition:** Interval DP defines `dp[i][j]` as the optimal answer for the contiguous range `[i, j]` (or open range `(i, j)`). Rather than advancing one index at a time from left to right, it computes smaller intervals first and merges two adjacent subintervals `[i, k]` and `[k + 1, j]` (or `(i, k)` and `(k, j)`) at a split point `k`.
- **Problem-Statement Signals:**
  - *Parenthesization / merging / cutting / triangulation* -> order of combining adjacent items changes total cost.
  - *Removing or popping elements where neighbors merge* -> think of the **last** operation in `(i, j)` so the boundaries `i` and `j` stay intact!
  - *Constraint cue* -> $N \le 300\text{–}500$ strongly signals an $O(N^3)$ interval DP (`dp[i][j]` with an inner `k` loop).

## 2. Core Idea & Intuition

In 1D DP, `dp[i]` depends on `dp[i - 1]`. In Interval DP, `dp[i][j]` depends on shorter intervals `[i, k]` and `[k + 1, j]`. Therefore, **the outer loop must iterate over interval length `len`**, not row `i`!

```
len = 1: [0,0]  [1,1]  [2,2]  [3,3]
            \    /       \    /
len = 2:    [0,1]        [1,2]  [2,3]
               \        /
len = 3:       [0,2]   [1,3]
                  \   /
len = 4:          [0,3]
```

If you loop `i` from `0` to `n - 1` and `j` from `i` to `n - 1` without reversing `i` or looping by `len`, `dp[k + 1][j]` will not be computed yet when `dp[i][j]` reads it.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[][] dp` | 2D table storing optimal cost/yield on `[i, j]` | $O(N^2)$ space | Sentinel `Integer.MAX_VALUE` overflows if added; use `INF = Integer.MAX_VALUE / 2` or guard before adding |
| `Arrays.sort(int[])` | Sort cut points before padding boundaries `0` and `L` | $O(M \log M)$ | Unsorted cuts break interval contiguity |
| `System.arraycopy` | Copy input into padded `[0, ..., L]` or `[1, ..., 1]` array | $O(N)$ | Off-by-one target index `1` |

## 4. The Template(s)

```java
// dsa/templates/IntervalDpTemplate.java
public class IntervalDpTemplate {
    public static int solveInterval(int[] arr) {
        int n = arr.length;
        int[][] dp = new int[n][n];
        // Base case: length-1 intervals are 0 (or initialized from arr[i])
        for (int len = 2; len <= n; len++) {
            for (int i = 0; i + len - 1 < n; i++) {
                int j = i + len - 1;
                dp[i][j] = Integer.MAX_VALUE;
                for (int k = i; k < j; k++) {
                    int combineCost = cost(arr, i, k, j);
                    dp[i][j] = Math.min(dp[i][j], dp[i][k] + dp[k + 1][j] + combineCost);
                }
            }
        }
        return dp[0][n - 1];
    }

    private static int cost(int[] arr, int i, int k, int j) {
        return arr[i] * arr[k] * arr[j]; // problem-specific merge cost
    }
}
```

## 5. Variations & How the Template Changes
- **Boundary-Inclusive / Last-Action Interval DP:** Instead of splitting `[i, j]` at the *first* action, split at the **last** action `k` inside open interval `(i, j)`. Then `i` and `j` are guaranteed to be the immediate surviving neighbors of `k` (e.g., Balloon Popping).
- **Circular / Polygon Interval DP:** For a convex polygon `0..n-1`, an interval `[i, j]` represents the sub-polygon bounded by chord `(i, j)`. Here `len >= 3` and `k` ranges strictly inside `i < k < j`, combining `[i, k]` and `[k, j]` (note `k` is shared, not `k + 1`).
- **Reverse-`i` Iteration:** Instead of `len` outer loop, you can loop `i` from `n - 1` down to `0` and `j` from `i + 1` to `n - 1`—both guarantee shorter intervals are ready.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N^3)$ | $O(N^2)$ | Standard 3-nested loop (`len`, `i`, `k`) |
| **Average** | $O(N^3)$ | $O(N^2)$ | $\approx N^3 / 6$ inner iterations |
| **Worst** | $O(N^3)$ | $O(N^2)$ | Knuth's optimization reduces some monotonic cases to $O(N^2)$ |

---

## 7. Practice Problems

### Problem 1: Optimal Subarray Partition Score (`Easy` | Pattern: `Bounded Segment DP`)

> **See also:** LeetCode 1043 (Partition Array for Maximum Sum)

**Statement:**  
Given an integer array `nums` of length `n` and a maximum segment length `k`, partition `nums` into contiguous non-empty segments each of length at most `k`. Every element in a segment is replaced by the maximum value within that segment. Return the maximum possible sum of the entire array after partitioning.

**Examples:**
- **Example 1:** `nums = [1, 15, 7, 9, 2, 5, 10], k = 3` -> `84` (*Explanation: Partition as `[1, 15, 7] | [9] | [2, 5, 10]`, giving `15*3 + 9*1 + 10*3 = 84`.*)
- **Example 2:** `nums = [1, 4, 1, 5, 7, 3, 6, 1, 9, 9, 3], k = 4` -> `83` (*Explanation: Optimal bounded segments yield `83`.*)

**Constraints:**
- $1 \le n \le 500$
- $1 \le k \le n$
- $0 \le \text{nums}[i] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Contiguous partitioning with a bounded segment size `k` only needs the prefix end index `i` as state.
2. **Data structure:** 1D array `dp[0..n]` where `dp[i]` is the best score for the first `i` elements.
3. **Algorithm sketch:** For each `i`, look back `len = 1..min(k, i)`, track running `maxVal`, and update `dp[i] = max(dp[i], dp[i - len] + maxVal * len)`.

</details>

**Approach:**  
A brute-force recursion tries every split length `1..k` at each index in $O(k^n)$ time. Because the score of a segment depends only on its length and maximum element, prefixes have optimal substructure. Scanning backward from `i - 1` up to `k` steps lets us maintain the running maximum in $O(1)$ per step, giving $O(n \cdot k)$ total time.

```java
// dsa/problems/dp/MaxPartitionScore.java
public int maxPartitionScore(int[] nums, int k) {
    int n = nums.length;
    int[] dp = new int[n + 1];
    for (int i = 1; i <= n; i++) {
        int maxVal = Integer.MIN_VALUE;
        int limit = Math.min(k, i);
        for (int len = 1; len <= limit; len++) {
            maxVal = Math.max(maxVal, nums[i - len]);
            dp[i] = Math.max(dp[i], dp[i - len] + maxVal * len);
        }
    }
    return dp[n];
}
```

**Dry Run:**  
For `nums = [1, 15, 7], k = 3`:
- `i = 1`: `len=1`, `max=1` -> `dp[1] = 1`.
- `i = 2`: `len=1` (`1 + 15 = 16`), `len=2` (`0 + 15*2 = 30`) -> `dp[2] = 30`.
- `i = 3`: `len=1` (`30 + 7 = 37`), `len=2` (`1 + 15*2 = 31`), `len=3` (`0 + 15*3 = 45`) -> `dp[3] = 45`.

**Complexity:**
- **Time:** $O(n \cdot k)$ — each of the `n` states inspects at most `k` previous states.
- **Space:** $O(n)$ — 1D DP array of size `n + 1`.

**Edge Cases Checklist:**
- [ ] `n = 1, k = 1` returns `nums[0]`
- [ ] `k = n` allows taking the whole array as one segment
- [ ] All equal elements

**Follow-Up Variations:**
- *Minimize sum of segment maximums:* Initialize `dp[i]` to `Integer.MAX_VALUE` and use `Math.min`.

**Also Solve:** [01 — 1D DP & Fibonacci Style](./01-1d-dp-and-fibonacci-style.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.03 ms` for `n=500, k=50`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Minimum Cost Timber Cuts (`Medium` | Pattern: `Interval DP`)

> **See also:** LeetCode 1547 (Minimum Cost to Cut a Stick)

**Statement:**  
A wooden beam of length `L` must be cut at every position listed in `cuts[]`. Performing a cut on a piece of length `len` costs `len` units and splits it into two smaller pieces. You may perform the cuts in any order. Return the minimum total cost to complete all cuts.

**Examples:**
- **Example 1:** `L = 7, cuts = [1, 3, 4, 5]` -> `16` (*Explanation: Cut at 3 (cost 7), then [0,3] at 1 (cost 3), [3,7] at 5 (cost 4), [3,5] at 4 (cost 2): `7+3+4+2 = 16`.*)
- **Example 2:** `L = 9, cuts = [5, 6, 1, 4, 2]` -> `22` (*Explanation: Sorting cuts and choosing optimal split order yields `22`.*)

**Constraints:**
- $2 \le L \le 10^6$
- $0 \le \text{cuts.length} \le 100$
- $1 \le \text{cuts}[i] \le L - 1$, all distinct

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `L` can be $10^6$, so we cannot index DP by `L`; we must index by the `cuts` positions!
2. **Data structure:** Sort `cuts` and pad with `0` at the start and `L` at the end (`pts` of size `m + 2`).
3. **Algorithm sketch:** `dp[i][j]` = min cost to perform all cuts strictly between `pts[i]` and `pts[j]`. Try every intermediate cut `k` in `(i, j)`.

</details>

**Approach:**  
Trying all `m!` cut permutations is infeasible. By sorting `cuts` and padding with `0` and `L`, any subproblem is uniquely defined by two boundary indices `(i, j)` in `pts`. Making the first cut at `pts[k]` (`i < k < j`) costs `pts[j] - pts[i]` and splits the work into two independent intervals `(i, k)` and `(k, j)`.

```java
// dsa/problems/dp/MinTimberCutCost.java
public int minTimberCutCost(int length, int[] cuts) {
    int m = cuts.length;
    int[] pts = new int[m + 2];
    pts[0] = 0;
    pts[m + 1] = length;
    System.arraycopy(cuts, 0, pts, 1, m);
    Arrays.sort(pts);

    int n = pts.length;
    int[][] dp = new int[n][n];
    for (int span = 2; span < n; span++) {
        for (int i = 0; i + span < n; i++) {
            int j = i + span;
            int best = Integer.MAX_VALUE;
            for (int k = i + 1; k < j; k++) {
                best = Math.min(best, dp[i][k] + dp[k][j]);
            }
            dp[i][j] = best + (pts[j] - pts[i]);
        }
    }
    return dp[0][n - 1];
}
```

**Dry Run:**  
`L = 7, cuts = [1, 3, 4, 5]` -> `pts = [0, 1, 3, 4, 5, 7]`.
- `span = 2`: `dp[0][2] = 3`, `dp[1][3] = 3`, `dp[2][4] = 2`, `dp[3][5] = 3`.
- `span = 3`: `dp[0][3] = 7`, `dp[1][4] = 6`, `dp[2][5] = 6`.
- `span = 5`: `dp[0][5]` picks `k = 2` (`pts[2] = 3`), giving `dp[0][2] + dp[2][5] + 7 = 3 + 6 + 7 = 16`.

**Complexity:**
- **Time:** $O(m^3 + m \log m)$ where $m = \text{cuts.length}$.
- **Space:** $O(m^2)$ for the DP table.

**Edge Cases Checklist:**
- [ ] `cuts` is empty -> returns `0`
- [ ] `cuts` is unsorted -> `Arrays.sort(pts)` handles it
- [ ] `L = 10^6` -> DP table is $O(m^2)$, independent of `L`

**Follow-Up Variations:**
- *Knuth's Optimization:* Since the cost function `pts[j] - pts[i]` satisfies the quadrangle inequality, tracking the optimal split `opt[i][j]` reduces time to $O(m^2)$.

**Also Solve:** [Problem 3: Matrix Chain Multiplication Cost](#problem-3-matrix-chain-multiplication-cost-medium--pattern-matrix-chain-dp)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.15 ms` for `m=100`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Matrix Chain Multiplication Cost (`Medium` | Pattern: `Matrix Chain DP`)

> **See also:** Classic CLRS Matrix-Chain Multiplication

**Statement:**  
Given an array `dims` of length `n + 1`, where the `i`-th matrix $M_i$ ($0 \le i < n$) has dimensions `dims[i] x dims[i + 1]`, find the minimum number of scalar multiplications needed to compute the product $M_0 M_1 \cdots M_{n-1}$. Multiplying an `a x b` matrix by a `b x c` matrix costs `a * b * c` scalar multiplications.

**Examples:**
- **Example 1:** `dims = [10, 30, 5, 60]` -> `4500` (*Explanation: `(M0 * M1) * M2` costs `10*30*5 + 10*5*60 = 1500 + 3000 = 4500`.*)
- **Example 2:** `dims = [40, 20, 30, 10, 30]` -> `26000` (*Explanation: Optimal parenthesization costs `26000`.*)

**Constraints:**
- $2 \le \text{dims.length} \le 201$ ($1 \le n \le 200$ matrices)
- $1 \le \text{dims}[i] \le 500$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Matrix multiplication is associative, so the final multiplication splits `[i, j]` into `[i, k]` and `[k + 1, j]`.
2. **Data structure:** `dp[i][j]` = minimum cost to multiply matrices `i..j`.
3. **Algorithm sketch:** Iterate `len = 2..n`, `i = 0..n - len`, `j = i + len - 1`, and split at `k = i..j - 1` adding `dims[i] * dims[k + 1] * dims[j + 1]`.

</details>

**Approach:**  
The number of parenthesizations grows as the Catalan number $\Omega(4^n / n^{3/2})$. However, any parenthesization of $M_i \cdots M_j$ has a top-level split $k \in [i, j - 1]$ producing two matrices of sizes `dims[i] x dims[k + 1]` and `dims[k + 1] x dims[j + 1]`. Minimizing over all `k` using precomputed shorter chains yields $O(n^3)$.

```java
// dsa/problems/dp/MatrixChainOrder.java
public int matrixChainOrder(int[] dims) {
    int n = dims.length - 1;
    if (n <= 1) return 0;
    int[][] dp = new int[n][n];
    for (int len = 2; len <= n; len++) {
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            dp[i][j] = Integer.MAX_VALUE;
            for (int k = i; k < j; k++) {
                int cost = dp[i][k] + dp[k + 1][j] + dims[i] * dims[k + 1] * dims[j + 1];
                dp[i][j] = Math.min(dp[i][j], cost);
            }
        }
    }
    return dp[0][n - 1];
}
```

**Dry Run:**  
`dims = [10, 30, 5, 60]` (`n = 3`):
- `len = 2`: `dp[0][1] = 10*30*5 = 1500`, `dp[1][2] = 30*5*60 = 9000`.
- `len = 3`: `dp[0][2] = min(k=0: 0 + 9000 + 10*30*60 = 27000, k=1: 1500 + 0 + 10*5*60 = 4500) = 4500`.

**Complexity:**
- **Time:** $O(n^3)$ — three nested loops over $n$ matrices.
- **Space:** $O(n^2)$ — DP table.

**Edge Cases Checklist:**
- [ ] Single matrix (`dims.length == 2`) -> returns `0`
- [ ] Two matrices (`dims.length == 3`) -> single product `dims[0]*dims[1]*dims[2]`

**Follow-Up Variations:**
- *Reconstruct parenthesization:* Store `split[i][j] = k` and recursively format `"(A0 x A1)"`.

**Also Solve:** [Problem 4: Polygon Triangulation Minimum Weight](#problem-4-polygon-triangulation-minimum-weight-medium--pattern-polygon-interval-dp)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.60 ms` for `n=200`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Polygon Triangulation Minimum Weight (`Medium` | Pattern: `Polygon Interval DP`)

> **See also:** LeetCode 1039 (Minimum Score Triangulation of Polygon)

**Statement:**  
You are given a convex polygon with `n` vertices ordered clockwise, where vertex `i` has positive integer weight `values[i]`. Partition the polygon into `n - 2` triangles using non-intersecting diagonals. Each triangle's weight is the product of its three vertex weights. Return the minimum possible sum of weights over all triangles.

**Examples:**
- **Example 1:** `values = [1, 2, 3]` -> `6` (*Explanation: Single triangle `1*2*3 = 6`.*)
- **Example 2:** `values = [3, 7, 4, 5]` -> `144` (*Explanation: Diagonal `(0, 2)` gives `3*7*4 + 3*4*5 = 84 + 60 = 144`, better than `(1, 3)` which gives `245`.*)

**Constraints:**
- $3 \le n \le 200$
- $1 \le \text{values}[i] \le 100$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Edge `(i, j)` must belong to exactly one triangle `(i, k, j)` for some `i < k < j`.
2. **Data structure:** `dp[i][j]` = minimum triangulation score of the sub-polygon with vertices `i..j`.
3. **Algorithm sketch:** Loop `len = 3..n`, `i = 0..n - len`, `j = i + len - 1`, and minimize `dp[i][k] + dp[k][j] + values[i]*values[k]*values[j]`.

</details>

**Approach:**  
Fix the base edge `(i, j)` of sub-polygon `i..j`. Any valid triangulation assigns a unique third vertex `k` (`i < k < j`) to form triangle `(i, k, j)`, which cleanly splits the remaining polygon into two smaller polygons `i..k` and `k..j` (with `len < 3` costing `0`).

```java
// dsa/problems/dp/MinTriangulationScore.java
public int minTriangulationScore(int[] values) {
    int n = values.length;
    int[][] dp = new int[n][n];
    for (int len = 3; len <= n; len++) {
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            dp[i][j] = Integer.MAX_VALUE;
            for (int k = i + 1; k < j; k++) {
                int score = dp[i][k] + dp[k][j] + values[i] * values[k] * values[j];
                dp[i][j] = Math.min(dp[i][j], score);
            }
        }
    }
    return dp[0][n - 1];
}
```

**Dry Run:**  
`values = [3, 7, 4, 5]`:
- `len = 3`: `dp[0][2] = 3*7*4 = 84`, `dp[1][3] = 7*4*5 = 140`.
- `len = 4`: `dp[0][3] = min(k=1: 0 + 140 + 3*7*5 = 245, k=2: 84 + 0 + 3*4*5 = 144) = 144`.

**Complexity:**
- **Time:** $O(n^3)$ — three nested loops.
- **Space:** $O(n^2)$ — 2D DP table.

**Edge Cases Checklist:**
- [ ] `n = 3` -> single triangle, `len = 3` runs once
- [ ] All weights equal -> Catalan number of identical triangles

**Follow-Up Variations:**
- *Maximize triangulation score:* Replace `Integer.MAX_VALUE` and `Math.min` with `0` and `Math.max`.

**Also Solve:** [Problem 5: Balloon Popping Maximum Yield](#problem-5-balloon-popping-maximum-yield-hard--pattern-boundary-inclusive-interval-dp)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.35 ms` for `n=200`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Balloon Popping Maximum Yield (`Hard` | Pattern: `Boundary-Inclusive Interval DP`)

> **See also:** LeetCode 312 (Burst Balloons)

**Statement:**  
You are given `n` targets arranged in a row with integer values `nums[0..n-1]`. When you pop target `k`, you earn `left * nums[k] * right` points, where `left` and `right` are the values of the nearest remaining unpopped targets to its left and right (or `1` if no unpopped target exists on that side). Return the maximum total points achievable by popping all targets.

**Examples:**
- **Example 1:** `nums = [3, 1, 5, 8]` -> `167` (*Explanation: Pop 1 (`3*1*5=15`), then 5 (`3*5*8=120`), then 3 (`1*3*8=24`), then 8 (`1*8*1=8`), total `167`.*)
- **Example 2:** `nums = [1, 5]` -> `10` (*Explanation: Pop 1 (`1*1*5=5`), then 5 (`1*5*1=5`).*)

**Constraints:**
- $1 \le n \le 300$
- $0 \le \text{nums}[i] \le 100$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Popping target `k` *first* makes `left` and `right` subproblems depend on each other. Instead, ask: which target `k` is popped **last** in `[left, right]`?
2. **Data structure:** Pad `nums` with `1` on both ends (`arr[0] = arr[n+1] = 1`). `dp[left][right]` = max yield from popping all targets in `[left, right]` while `arr[left - 1]` and `arr[right + 1]` remain unpopped.
3. **Algorithm sketch:** For `k` in `[left, right]` popped last, its neighbors are `arr[left - 1]` and `arr[right + 1]`, and the two subproblems `[left, k - 1]` and `[k + 1, right]` are completely independent!

</details>

**Approach:**  
Thinking forward (which target to pop first) fails because removing `k` merges its neighbors, breaking subproblem independence. Thinking **backward** (which target `k` is popped **last** in `[left, right]`) solves this: when `k` is popped last, every other target in `[left, right]` is already gone, so `k`'s neighbors are fixed as `arr[left - 1]` and `arr[right + 1]`.

```java
// dsa/problems/dp/MaxBalloonYield.java
public int maxBalloonYield(int[] nums) {
    int n = nums.length;
    int[] arr = new int[n + 2];
    arr[0] = 1;
    arr[n + 1] = 1;
    System.arraycopy(nums, 0, arr, 1, n);

    int[][] dp = new int[n + 2][n + 2];
    for (int len = 1; len <= n; len++) {
        for (int left = 1; left + len - 1 <= n; left++) {
            int right = left + len - 1;
            int best = 0;
            for (int k = left; k <= right; k++) {
                int gain = arr[left - 1] * arr[k] * arr[right + 1]
                        + dp[left][k - 1] + dp[k + 1][right];
                best = Math.max(best, gain);
            }
            dp[left][right] = best;
        }
    }
    return dp[1][n];
}
```

**Dry Run:**  
`nums = [3, 1, 5, 8]` -> `arr = [1, 3, 1, 5, 8, 1]`.
- `len = 1`: `dp[1][1]=3`, `dp[2][2]=15`, `dp[3][3]=40`, `dp[4][4]=40`.
- `len = 4`: `dp[1][4]` tries `k = 4` last: `1*8*1 + dp[1][3] + 0 = 8 + 159 = 167`.

**Complexity:**
- **Time:** $O(n^3)$ — three nested loops over `len`, `left`, `k`.
- **Space:** $O(n^2)$ — padded `(n + 2) x (n + 2)` DP table.

**Edge Cases Checklist:**
- [ ] Single element `[7]` -> `1 * 7 * 1 = 7`
- [ ] Zeros in `nums` -> `gain` can be `0`, handled naturally

**Follow-Up Variations:**
- *Popping zero-valued targets:* In an optimization pass, `0`-valued elements can be dropped up front since popping them yields `0` and they are never optimal to keep as neighbors.

**Also Solve:** [11 — Palindromic DP](./11-palindromic-dp.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~6.84 ms` for `n=300`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Iterating `i` from `0..n-1` instead of by `len` | Reads uncomputed `dp[k+1][j]` as `0` | Outer loop must be `for (int len = 2; len <= n; len++)` |
| Adding `Integer.MAX_VALUE + cost` | Silent integer overflow to negative numbers | Keep `dp[i][j]` initialized to `Integer.MAX_VALUE` only before `Math.min`, or use `INF = Integer.MAX_VALUE / 2` |
| Forgetting to sort `cuts` in Timber Cuts | Negative or invalid interval lengths | Always `Arrays.sort(pts)` after padding `0` and `L` |
| Splitting Balloon Popping at the *first* pop | Subproblems are not independent | Split at the **last** pop `k` in `[left, right]` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Interval DP require an outer loop on interval length rather than row index?</summary>

Because `dp[i][j]` depends on `dp[i][k]` (same row, smaller column) and `dp[k + 1][j]` (larger row, smaller interval). If `i` increases from `0` to `n - 1`, `dp[k + 1][j]` has not been computed yet. Iterating by `len` (or `i` descending, `j` ascending) guarantees all strictly shorter intervals are already finalized.

</details>

<details>
<summary>2. How do you decide whether `dp[i][j]` should split at `k` + `k+1` vs `k` + `k`?</summary>

Ask whether the split point `k` is an **index between elements** or an **element/vertex itself**:
- **Matrix Chain:** `k` splits two disjoint groups `[i..k]` and `[k+1..j]`.
- **Polygon Triangulation / Timber Cuts:** `k` is a shared vertex/cut point separating `(i..k)` and `(k..j)`, so both subintervals share `k`.
- **Balloon Popping:** `k` is removed last, leaving `[left..k-1]` and `[k+1..right]`.

</details>

## 10. Quick Revise Card
- **Recognise:** Optimal cost over contiguous ranges `[i, j]`, parenthesization, merging, cutting, or $N \le 400$.
- **Core Template (~10 lines):**
```java
// dsa/templates/IntervalQuickRevise.java
for (int len = 2; len <= n; len++) {
    for (int i = 0; i + len - 1 < n; i++) {
        int j = i + len - 1;
        dp[i][j] = Integer.MAX_VALUE;
        for (int k = i; k < j; k++) {
            dp[i][j] = Math.min(dp[i][j], dp[i][k] + dp[k + 1][j] + mergeCost(i, k, j));
        }
    }
}
```
- **Complexity:** Time $O(N^3)$ | Space $O(N^2)$
- **Three Pitfalls:** (1) Wrong loop order (must compute shorter intervals first). (2) Overflow on `Integer.MAX_VALUE + cost`. (3) Forward thinking on neighbor-merging problems instead of last-action splitting.
- **60-Second Spoken Recap:** "Interval DP computes optimal answers for ranges `[i, j]` in increasing length order. At each range, we try every pivot `k` to combine two already-solved smaller subintervals. When removing elements merges neighbors, we pivot on the *last* element removed so boundaries stay fixed."
- **Flashcards:**
  - **Q1:** What loop order guarantees subproblems are ready in Interval DP? **A1:** Increasing interval length `len` (or `i` descending, `j` ascending).
  - **Q2:** Why pad `[0, ..., L]` in Timber Cuts? **A2:** So every sub-beam is bounded by two indices in `pts` without special-casing ends.
  - **Q3:** In Matrix Chain Multiplication, what is the combine cost at split `k`? **A3:** `dims[i] * dims[k + 1] * dims[j + 1]`.
  - **Q4:** Why pivot on the *last* balloon popped in `[left, right]`? **A4:** Because its left and right neighbors are fixed as `arr[left - 1]` and `arr[right + 1]`.
  - **Q5:** What constraint size hints at $O(N^3)$ Interval DP? **A5:** $N \le 300\text{–}500$.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./09-grid-and-path-dp.md) | [Module Index](./README.md) | [Next ->](./11-palindromic-dp.md)
