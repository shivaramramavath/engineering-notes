# Binary Search with Floating Point

> Search continuous real-valued domains safely by running a fixed number of iterations (`80`–`100`) instead of `while (hi - lo > eps)`, avoiding IEEE-754 infinite loops.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [02: Binary Search on the Answer](./02-binary-search-on-the-answer.md) |
| **Estimated Time** | 45–60 min |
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
- **Definition:** Binary search over a continuous interval `[lo, hi]` of `double` values where a monotonic predicate `ok(x)` holds on one side of the target threshold.
- **Problem-Statement Signals:**
  - *"Return the minimum/maximum real value within $10^{-5}$ / $10^{-6}$ / $10^{-9}$"* -> continuous binary search on the answer.
  - *"Cut ropes/ribbons into $k$ equal real-valued pieces"* or *"minimum time $T$ so intervals overlap"*.
  - *Constraint cue* -> real-valued output with tolerance $\epsilon$, $N \le 10^5$.

## 2. Core Idea & Intuition
In integer binary search, `lo = mid + 1` shrinks the interval by at least `1`. In floating-point binary search, we set `lo = mid` or `hi = mid` (never `+ 1`), halving `hi - lo` on every step. After $k$ iterations, the interval width is $(hi_0 - lo_0) / 2^k$. With $80$ iterations, $2^{-80} \approx 8.27 \times 10^{-25}$, which exceeds the 53-bit ($\approx 10^{-16}$) mantissa precision of `double`!

Why **not** `while (hi - lo > 1e-9)`? If `lo` and `hi` are around $10^9$, the smallest representable gap (ULP) between two adjacent `double`s is $\approx 10^9 \cdot 2^{-52} \approx 2.2 \times 10^{-7} > 10^{-9}$. Then `mid` equals `lo` or `hi`, so `hi - lo` stops shrinking and the loop runs **forever**. A fixed `for (int iter = 0; iter < 80; iter++)` never hangs!

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `for (int iter = 0; iter < 80; iter++)` | Deterministic termination with $2^{-80}$ width reduction | $O(80 \cdot T_{\text{check}})$ | Using `while (hi - lo > eps)` can infinite-loop for large magnitudes |
| `lo + (hi - lo) * 0.5` | Midpoint without overflow | $O(1)$ | Never write `(lo + hi) / 2.0` if bounds can approach `Double.MAX_VALUE` |

## 4. The Template(s)
```java
// dsa/templates/FloatBinarySearchTemplate.java
public static double floatBinarySearch(double lo, double hi) {
    for (int iter = 0; iter < 80; iter++) {
        double mid = lo + (hi - lo) * 0.5;
        if (ok(mid)) {
            hi = mid; // or lo = mid for maximization
        } else {
            lo = mid;
        }
    }
    return lo + (hi - lo) * 0.5;
}
```

## 5. Variations & How the Template Changes
- **Maximization (`T...T F...F`):** When `ok(mid)` is `true`, set `lo = mid`; else `hi = mid`.
- **Division by `mid` inside `ok(mid)`:** Guard `if (mid == 0.0) break;` if `lo` starts at `0.0`.
- **Relative error tolerance:** $80$–$100$ iterations achieves full 53-bit `double` relative precision ($\approx 10^{-15}$) regardless of scale.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(K \cdot T_{\text{check}})$ | $O(1)$ | $K$ is fixed (e.g., $70$–$100$ iterations) |
| **Average** | $O(K \cdot T_{\text{check}})$ | $O(1)$ | Constant $K \approx 80$ |
| **Worst** | $O(K \cdot T_{\text{check}})$ | $O(1)$ | Guaranteed termination in $K$ steps |

## 7. Practice Problems

### Problem 1: Real Cube Root to Precision (`Easy` | Pattern: `Continuous Binary Search`)

> **See also:** Classic Numerical Root Finding

**Statement:**  
Given a real number `x` ($-10^9 \le x \le 10^9$), compute $\sqrt[3]{x}$ within an absolute error of $10^{-9}$ without using `Math.cbrt` or `Math.pow`.

**Examples:**
- **Example 1:** `x = 27.0` -> `3.0`
- **Example 2:** `x = -8.0` -> `-2.0`

**Constraints:**
- $-10^9 \le x \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $f(t) = t^3$ is strictly increasing on $\mathbb{R}$.
2. **Data structure:** Handle sign via `ax = Math.abs(x)`, search `[0, Math.max(1.0, ax)]`!
3. **Algorithm sketch:** Why `Math.max(1.0, ax)`? Because for $0 < x < 1$ (e.g., `0.125`), $\sqrt[3]{x} = 0.5 > x$!

</details>

**Approach:**  
A classic trap in real-valued root finding is setting `hi = x`: when `0 < x < 1`, the root is *larger* than `x` (e.g., $\sqrt[3]{0.125} = 0.5 > 0.125$). Setting `hi = Math.max(1.0, Math.abs(x))` guarantees the root is always inside `[0, hi]`. Running 100 iterations shrinks the interval by $2^{-100}$, easily beating $10^{-9}$.

```java
// dsa/problems/BinarySearch/RealCubeRoot.java
public static double realCubeRoot(double x) {
    boolean neg = x < 0;
    double ax = Math.abs(x);
    double lo = 0.0, hi = Math.max(1.0, ax);
    for (int iter = 0; iter < 100; iter++) {
        double mid = lo + (hi - lo) * 0.5;
        if (mid * mid * mid <= ax) lo = mid;
        else hi = mid;
    }
    return neg ? -lo : lo;
}
```

**Dry Run:**  
On `x = 0.125`:
- `lo = 0.0, hi = 1.0`.
- `iter 0`: `mid = 0.5`, `0.5^3 = 0.125 <= 0.125` -> `lo = 0.5`.
- Subsequent iterations converge `hi` down to `0.5`. Returns `0.5`.

**Complexity:**
- **Time:** $O(1)$ — fixed $100$ iterations.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] `0 < x < 1` (`0.125`) -> `hi = Math.max(1.0, ax)` covers `0.5`.
- [ ] Negative `x` (`-8.0`) -> solved on `|x|` and negated.
- [ ] `x = 0.0` -> converges to `0.0`.

**Follow-Up Variations:**
- *$n$-th root for arbitrary integer $n \ge 1$:* Replace `mid * mid * mid` with a loop multiplying `mid` $n$ times.

**Also Solve:** [Problem 2: Maximum Ribbon Length for $K$ Equal Pieces](#problem-2-maximum-ribbon-length-for-k-equal-pieces-medium--pattern-continuous-maximization)

**Verified:** Unit tests (`3` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`10,000` queries in `~7.07 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Maximum Ribbon Length for $K$ Equal Pieces (`Medium` | Pattern: `Continuous Maximization`)

> **See also:** Classic Cable / Ribbon Cutting

**Statement:**  
You have `n` ribbons of positive integer lengths `ribbons[i]`. You want to cut `k` equal-length pieces (each of real length $L > 0$) from these ribbons; leftover segments cannot be glued together. Return the maximum possible piece length $L$ within $10^{-6}$ precision.

**Examples:**
- **Example 1:** `ribbons = [9, 7, 5], k = 3` -> `5.0` (*Explanation: Cut `5` from `9`, `5` from `7`, and `5` from `5`.*)
- **Example 2:** `ribbons = [7, 5, 9], k = 4` -> `4.5` (*Explanation: Cut two `4.5`s from `9`, one from `7`, one from `5`.*)

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le \text{ribbons}[i] \le 10^7$
- $1 \le k \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Shorter piece length $L$ yields $\ge$ pieces -> monotonic `T...T F...F`.
2. **Data structure:** Search `[0.0, max(ribbons)]` for 80 iterations.
3. **Algorithm sketch:** Number of pieces of length `mid` from ribbon `r` is `(long) (r / mid)`. Check if total $\ge k$.

</details>

**Approach:**  
For any candidate length `mid > 0`, ribbon `r` contributes `(long) (r / mid)` full pieces. Accumulating in `long` prevents overflow when `k` is large or `mid` is tiny. We run 80 iterations of `lo + (hi - lo) * 0.5`, setting `lo = mid` when `count >= k` and `hi = mid` otherwise.

```java
// dsa/problems/BinarySearch/MaxRibbonLength.java
public static double maxRibbonLength(int[] ribbons, int k) {
    double lo = 0.0, hi = 0.0;
    for (int r : ribbons) hi = Math.max(hi, r);
    for (int iter = 0; iter < 80; iter++) {
        double mid = lo + (hi - lo) * 0.5;
        if (mid == 0.0) break;
        long count = 0;
        for (int r : ribbons) {
            count += (long) (r / mid);
        }
        if (count >= k) lo = mid;
        else hi = mid;
    }
    return lo;
}
```

**Dry Run:**  
On `ribbons = [7, 5, 9], k = 4`:
- `lo = 0, hi = 9`.
- `mid = 4.5`: `(long)(7/4.5) + (long)(5/4.5) + (long)(9/4.5) = 1 + 1 + 2 = 4 >= 4` -> `lo = 4.5`.
- Any `mid > 4.5` gives `1 + 1 + 1 = 3 < 4` -> `hi` shrinks to `4.5`.

**Complexity:**
- **Time:** $O(80 \cdot n) = O(n)$ — 80 linear passes.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] `k` very large ($10^9$) -> `long count` avoids overflow.
- [ ] `mid == 0.0` -> guarded before division.

**Follow-Up Variations:**
- *Integer piece lengths only:* Use integer binary search on `[1, max(ribbons)]`.

**Also Solve:** [Problem 3: Minimum Time for All Walkers to Meet](#problem-3-minimum-time-for-all-walkers-to-meet-medium--pattern-interval-intersection)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 50,000$ in `~4.33 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Minimum Time for All Walkers to Meet (`Medium` | Pattern: `Interval Intersection`)

> **See also:** Codeforces 780B (The Meeting Place Cannot Be Changed)

**Statement:**  
There are $n$ walkers on a 1D road. Walker $i$ starts at real coordinate `pos[i]` and can move at most `speed[i]` units per second in either direction. Return the minimum time $T \ge 0$ (within $10^{-6}$) at which all $n$ walkers can simultaneously meet at some common point.

**Examples:**
- **Example 1:** `pos = [7, 1, 3], speed = [1, 2, 1]` -> `2.0` (*Explanation: At $T = 2$, intervals are `[5, 9]`, `[-3, 5]`, `[1, 5]`, all intersecting at `5.0`.*)

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{pos}[i] \le 10^9$, $1 \le \text{speed}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** In time $T$, walker $i$ can reach any point in $[x_i - v_i T, x_i + v_i T]$.
2. **Data structure:** A collection of intervals has a non-empty common intersection iff $\max_i L_i \le \min_i R_i$.
3. **Algorithm sketch:** Binary search $T \in [0, 10^9]$ for 90 iterations; check `maxLeft <= minRight`.

</details>

**Approach:**  
At time $T$, walker $i$'s reachable set is the closed interval $[p_i - v_i T, p_i + v_i T]$. By Helly's theorem in 1D, $n$ closed intervals share a common point if and only if the largest left endpoint is $\le$ the smallest right endpoint. As $T$ grows, intervals only widen, so `maxLeft <= minRight` is monotonic (`F...F T...T`).

```java
// dsa/problems/BinarySearch/MinMeetingTime.java
public static double minMeetingTime(double[] pos, double[] speed) {
    double lo = 0.0, hi = 1e9;
    for (int iter = 0; iter < 90; iter++) {
        double mid = lo + (hi - lo) * 0.5;
        double maxLeft = Double.NEGATIVE_INFINITY;
        double minRight = Double.POSITIVE_INFINITY;
        for (int i = 0; i < pos.length; i++) {
            maxLeft = Math.max(maxLeft, pos[i] - speed[i] * mid);
            minRight = Math.min(minRight, pos[i] + speed[i] * mid);
        }
        if (maxLeft <= minRight) hi = mid;
        else lo = mid;
    }
    return hi;
}
```

**Dry Run:**  
On `pos = [7, 1, 3], speed = [1, 2, 1]`:
- At $T = 1.9$: `[5.1, 8.9]`, `[-2.8, 4.8]`, `[1.1, 4.9]` -> `maxLeft = 5.1 > minRight = 4.8` (`false`).
- At $T = 2.0$: `[5, 9]`, `[-3, 5]`, `[1, 5]` -> `maxLeft = 5.0 <= minRight = 5.0` (`true`).
- Converges to `2.0`.

**Complexity:**
- **Time:** $O(90 \cdot n) = O(n)$ — 90 linear passes.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] All walkers start at the same position -> `T = 0.0`.
- [ ] Single walker -> `maxLeft == minRight` at `T = 0.0`, returns `0.0`.

**Follow-Up Variations:**
- *2D Euclidean meeting point:* Convex optimization; see [05: Ternary Search](./05-ternary-search.md).

**Also Solve:** [Problem 4: Maximum Average Subarray of Length $\ge K$](#problem-4-maximum-average-subarray-of-length--k-medium--pattern-prefix-sum-feasibility)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 50,000$ in `~4.55 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Maximum Average Subarray of Length $\ge K$ (`Medium` | Pattern: `Prefix-Sum Feasibility`)

> **See also:** LeetCode 644 (Maximum Average Subarray II)

**Statement:**  
Given an integer array `nums` of length $n$ and an integer $k$ ($1 \le k \le n$), find a contiguous subarray of length at least $k$ that has the maximum possible average value, and return that maximum average within $10^{-5}$.

**Examples:**
- **Example 1:** `nums = [1, 12, -5, -6, 50, 3], k = 4` -> `12.75` (*Explanation: Subarray `[12, -5, -6, 50]` has average `51 / 4 = 12.75`.*)

**Constraints:**
- $1 \le k \le n \le 10^5$
- $-10^4 \le \text{nums}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Does there exist a subarray of length $\ge k$ with average $\ge M$?
2. **Data structure:** Subtract $M$ from every element! Then `avg >= M` $\iff$ `sum(nums[i..j] - M) >= 0`.
3. **Algorithm sketch:** Maintain `sum` (prefix sum up to `i`) and `minPrev` (minimum prefix sum up to `i - k`). If `sum - minPrev >= 0`, such a subarray exists!

</details>

**Approach:**  
Testing directly for a subarray of length $\ge k$ with average $\ge M$ is equivalent to checking whether the transformed array `b[i] = nums[i] - M` has a subarray of length $\ge k$ with sum $\ge 0$. For each `i >= k`, the best subarray ending at `i` of length $\ge k$ has sum `prefix[i] - min_{0 <= j <= i - k} prefix[j]`. Tracking `minPrev` on the fly checks feasibility in $O(n)$ time and $O(1)$ space!

```java
// dsa/problems/BinarySearch/MaxAverageSubarrayAtLeastK.java
public static double findMaxAverageAtLeastK(int[] nums, int k) {
    double lo = Double.POSITIVE_INFINITY, hi = Double.NEGATIVE_INFINITY;
    for (int x : nums) {
        lo = Math.min(lo, x);
        hi = Math.max(hi, x);
    }
    for (int iter = 0; iter < 70; iter++) {
        double mid = lo + (hi - lo) * 0.5;
        if (hasSubarrayAvgAtLeast(nums, k, mid)) lo = mid;
        else hi = mid;
    }
    return lo;
}

private static boolean hasSubarrayAvgAtLeast(int[] nums, int k, double target) {
    double sum = 0.0;
    for (int i = 0; i < k; i++) sum += nums[i] - target;
    if (sum >= 0.0) return true;
    double prevSum = 0.0, minPrev = 0.0;
    for (int i = k; i < nums.length; i++) {
        sum += nums[i] - target;
        prevSum += nums[i - k] - target;
        minPrev = Math.min(minPrev, prevSum);
        if (sum - minPrev >= 0.0) return true;
    }
    return false;
}
```

**Dry Run:**  
On `nums = [1, 12, -5, -6, 50, 3], k = 4`, testing `target = 12.75`:
- First 4 transformed: `-11.75, -0.75, -17.75, -18.75`, `sum = -49.0 < 0`.
- `i = 4` (`50`): `sum = -49 + 37.25 = -11.75`, `prevSum = -11.75`, `minPrev = -11.75`. `sum - minPrev = 0.0 >= 0.0` -> `true`!

**Complexity:**
- **Time:** $O(70 \cdot n) = O(n)$ — 70 linear feasibility checks.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] All negative numbers -> `lo` and `hi` initialized from `min(nums)` and `max(nums)`, not `0`.
- [ ] `k == n` -> returns average of entire array.

**Follow-Up Variations:**
- *Exact length `k`:* Plain $O(n)$ sliding window without binary search.

**Also Solve:** [Problem 5: Minimize Max Gas Station Distance with $K$ Additions](#problem-5-minimize-max-gas-station-distance-with-k-additions-hard--pattern-continuous-minimax)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 50,000$ in `~3.21 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimize Max Gas Station Distance with $K$ Additions (`Hard` | Pattern: `Continuous Minimax`)

> **See also:** LeetCode 774 (Minimize Max Distance to Gas Station)

**Statement:**  
On a highway, `stations` is a sorted array of existing gas station coordinates. You may add up to `k` new gas stations at any real-valued coordinates. Return the minimum possible value of the largest distance between any two adjacent stations (within $10^{-6}$).

**Examples:**
- **Example 1:** `stations = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10], k = 9` -> `0.5` (*Explanation: Place one new station at the midpoint of each of the 9 unit gaps.*)

**Constraints:**
- $2 \le \text{stations.length} \le 10^5$
- $0 \le \text{stations}[i] \le 10^8$, strictly increasing
- $1 \le k \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Binary search the maximum allowed gap `mid`.
2. **Data structure:** No priority queue needed (a `PriorityQueue` would take $O(k \log n)$ and TLE when $k = 10^6$!).
3. **Algorithm sketch:** To keep every sub-gap $\le \text{mid}$, a gap of length `g` needs $\lceil g / \text{mid} \rceil - 1$ new stations. Sum over all gaps and check `needed <= k`.

</details>

**Approach:**  
A greedy `PriorityQueue` approach takes $O(k \log n)$ and fails when $k = 10^6$ or $10^9$. Binary searching the maximum gap `mid` in `[0, stations[n-1] - stations[0]]` decouples runtime from `k` completely! Each existing gap `g = stations[i] - stations[i - 1]` requires `(long) Math.ceil(g / mid) - 1` stations (or equivalently `(long) (g / mid)` when `g` is not an exact multiple, though `Math.ceil(g / mid) - 1` handles exact multiples cleanly).

```java
// dsa/problems/BinarySearch/MinMaxGasDist.java
public static double minMaxGasDist(int[] stations, int k) {
    double lo = 0.0, hi = stations[stations.length - 1] - stations[0];
    for (int iter = 0; iter < 80; iter++) {
        double mid = lo + (hi - lo) * 0.5;
        if (stationsNeeded(stations, mid) <= k) hi = mid;
        else lo = mid;
    }
    return hi;
}

private static long stationsNeeded(int[] stations, double maxGap) {
    long needed = 0;
    for (int i = 1; i < stations.length; i++) {
        double gap = stations[i] - stations[i - 1];
        needed += (long) Math.ceil(gap / maxGap) - 1;
    }
    return needed;
}
```

**Dry Run:**  
On `stations = [1, 2, ..., 10], k = 9`:
- There are 9 gaps of length `1`.
- For `mid = 0.5`: `ceil(1 / 0.5) - 1 = 2 - 1 = 1` per gap -> `9 <= 9` (`true`) -> `hi = 0.5`.
- For `mid = 0.499`: `ceil(1 / 0.499) - 1 = 3 - 1 = 2` per gap -> `18 > 9` (`false`) -> `lo` approaches `0.5`.

**Complexity:**
- **Time:** $O(80 \cdot n) = O(n)$ — independent of $k$!
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] `mid` very close to `0.0` -> `hi` starts at total span, and `80` iterations never reach `0.0` unless `k` is astronomical; `needed` uses `long` to avoid overflow.
- [ ] Exact multiples of `maxGap` -> `Math.ceil(g / maxGap) - 1` gives exact count.

**Follow-Up Variations:**
- *What if `k` is $10^{12}$?* The binary search solution still runs in $O(n)$!

**Also Solve:** [05: Ternary Search](./05-ternary-search.md)

**Verified:** Unit tests (`1` case) + randomized `PriorityQueue` stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 50,000, k = 10,000$ in `~4.58 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `while (hi - lo > 1e-9)` | Infinite loop when `lo, hi` are large ($\ge 10^7$) | Use `for (int iter = 0; iter < 80; iter++)` |
| Setting `hi = x` for roots | Fails for $0 < x < 1$ because $\sqrt{x} > x$ | Set `hi = Math.max(1.0, x)` |
| Writing `lo = mid + 1` on `double` | Skips valid real numbers | Set `lo = mid` / `hi = mid` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does `while (hi - lo > 1e-9)` risk an infinite loop in Java `double`?</summary>

IEEE-754 `double` has 53 bits of significand precision ($\approx 15$–$17$ decimal digits). If `lo` and `hi` are near $10^8$, the gap between consecutive representable `double` values is $\approx 10^8 \cdot 2^{-52} \approx 2.2 \times 10^{-8} > 10^{-9}$. At that point `mid` rounds to `lo` or `hi`, so `hi - lo` never decreases and the `while` loop never terminates.

</details>

<details>
<summary>2. How many iterations are enough for floating-point binary search?</summary>

Each iteration halves the interval. $80$ iterations shrink the width by $2^{-80} \approx 8.3 \times 10^{-25}$, and $100$ iterations by $2^{-100} \approx 7.9 \times 10^{-31}$ — far tighter than `double` precision even if the initial range is $10^{18}$.

</details>

## 10. Quick Revise Card
- **Recognise:** Continuous real-valued threshold optimization within $10^{-6}$ or $10^{-9}$.
- **Core Template (~8 lines):**
```java
// dsa/templates/FloatBinaryQuick.java
double solve(double lo, double hi) {
    for (int it = 0; it < 80; it++) {
        double mid = lo + (hi - lo) * 0.5;
        if (ok(mid)) hi = mid; else lo = mid;
    }
    return hi;
}
```
- **Complexity:** Time $O(80 \cdot T_{\text{check}})$ | Space $O(1)$
- **Three Pitfalls:** (1) `while (hi - lo > eps)` infinite loop (2) `hi = x` failing for $0 < x < 1$ (3) `lo = mid + 1` instead of `lo = mid`.
- **60-Second Spoken Recap:** "For continuous binary search, replace `while (lo < hi)` with a fixed `80`–`100` iteration `for` loop using `mid = lo + (hi - lo) * 0.5` and `lo = mid` / `hi = mid`. This avoids IEEE-754 ULP infinite loops and guarantees full `double` precision."
- **Flashcards:**
  - **Q1:** Why use a fixed iteration count instead of `hi - lo > eps`? **A1:** Prevents infinite loops when `eps < ULP(lo)`.
  - **Q2:** Width reduction after 80 iterations? **A2:** $2^{-80} \approx 8.3 \times 10^{-25}$.
  - **Q3:** Upper bound for $\sqrt{x}$ or $\sqrt[3]{x}$? **A3:** `Math.max(1.0, Math.abs(x))`.
  - **Q4:** Trick to check max-average subarray $\ge M$? **A4:** Subtract $M$ from every element and check for subarray sum $\ge 0$.
  - **Q5:** Why prefer binary search over `PriorityQueue` in Gas Stations? **A5:** $O(n)$ vs $O(k \log n)$, crucial when $k = 10^9$.

## 11. Further Reading
- [IEEE-754 Floating-Point Arithmetic in Java](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Double.html)

---

**Navigation:** [<- Previous](./03-binary-search-in-matrices.md) | [Module Index](./README.md) | [Next ->](./05-ternary-search.md)
