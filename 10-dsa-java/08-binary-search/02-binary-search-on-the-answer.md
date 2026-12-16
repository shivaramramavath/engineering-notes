# Binary Search on the Answer

> When the answer itself lies in a monotonic range `[lo, hi]` where feasibility `ok(x)` flips from `false` to `true` (or `true` to `false`), binary search finds the optimal threshold in $O(T_{\text{check}} \log R)$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [00: Classic Binary Search & Bounds](./00-classic-binary-search-and-bounds.md) |
| **Estimated Time** | 50–65 min |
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
- **Definition:** Instead of searching an input array, we binary search the *output value space* `[lo, hi]` and test each candidate `mid` with an $O(n)$ (or $O(n \log n)$) greedy feasibility function `ok(mid)`.
- **Problem-Statement Signals:**
  - *"Minimize the maximum..."* (Minimax) -> `ok(x)` is `false ... false true ... true`; find first `true`.
  - *"Maximize the minimum..."* (Maximin) -> `ok(x)` is `true ... true false ... false`; find last `true`.
  - *Constraint cue* -> $N \le 10^5$ with values up to $10^9$ points to $O(N \log(\max V))$.

## 2. Core Idea & Intuition
Suppose we want the minimum ship capacity `C` to ship all packages in `D` days. Testing `C` directly with a greedy linear scan (`canShip(C)`) takes $O(n)$ time. Moreover, if capacity `C` succeeds, any capacity `C' > C` also succeeds! This monotonicity (`F, F, ..., F, T, T, ..., T`) lets us binary search `C` in `[max(weights), sum(weights)]`.

```
Capacity C:   10    12    14    15    16    18
canShip(C):   F     F     F     T     T     T
                                ^
                       first true = 15
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `long` bounds (`lo`, `hi`, `mid`) | Prevents overflow when summing $10^5$ elements up to $10^9$ | $O(1)$ | Using `int` for `hi` or `sum` overflows silently |
| Ceiling division `(p + k - 1L) / k` | Exact integer $\lceil p / k \rceil$ without floating-point rounding | $O(1)$ | `(p + k - 1) / k` in `int` overflows if `p + k > 2^31 - 1` |

## 4. The Template(s)
```java
// dsa/templates/BinarySearchAnswerTemplate.java
// Pattern A: Minimize x such that ok(x) is true (F...F T...T)
public static long minFeasible(long lo, long hi) {
    while (lo < hi) {
        long mid = lo + (hi - lo) / 2;
        if (ok(mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

// Pattern B: Maximize x such that ok(x) is true (T...T F...F)
public static long maxFeasible(long lo, long hi) {
    long ans = lo;
    while (lo <= hi) {
        long mid = lo + (hi - lo) / 2;
        if (ok(mid)) {
            ans = mid;
            lo = mid + 1;
        } else {
            hi = mid - 1;
        }
    }
    return ans;
}
```

## 5. Variations & How the Template Changes
- **Unsorted positions in Maximin placement:** Sort the positions array first ($O(n \log n)$) so the greedy placement check runs in $O(n)$.
- **Continuous real-valued answers:** Use fixed-iteration floating-point binary search (see [04: Binary Search with Floating Point](./04-binary-search-with-floating-point.md)).

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(T_{\text{check}} \log R)$ | $O(1)$ | Range $R = \text{hi} - \text{lo} + 1$; boundary search always runs $\approx \log_2 R$ checks |
| **Average** | $O(T_{\text{check}} \log R)$ | $O(1)$ | Usually $T_{\text{check}} = O(n)$ |
| **Worst** | $O(T_{\text{check}} \log R)$ | $O(1)$ | Tight `lo`/`hi` bounds reduce $\log_2 R$ |

## 7. Practice Problems

### Problem 1: Integer Square Root (Floor) (`Easy` | Pattern: `Answer-Space Search`)

> **See also:** LeetCode 69 (Sqrt(x))

**Statement:**  
Given a non-negative 32-bit integer `x`, compute and return $\lfloor \sqrt{x} \rfloor$ without using built-in exponent or square-root functions.

**Examples:**
- **Example 1:** `x = 8` -> `2` (*Explanation: $\sqrt{8} \approx 2.828$, floor is `2`.*)
- **Example 2:** `x = 0` -> `0`

**Constraints:**
- $0 \le x \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `k * k <= x` is monotonic (`T...T F...F`) over `k >= 0`.
2. **Data structure:** Search `[1, x / 2]` for `x >= 2`, casting `mid * mid` to `long`.
3. **Algorithm sketch:** If `(long) mid * mid <= x`, move `lo = mid + 1`; else `hi = mid - 1`. At termination, `hi` is the largest integer with `hi^2 <= x`.

</details>

**Approach:**  
For $x < 2$, $\lfloor \sqrt{x} \rfloor = x$. For $x \ge 2$, the answer lies in $[1, x / 2]$. Casting `(long) mid * mid` prevents `int` overflow when `mid > 46340`. Using `[lo, hi]` with `while (lo <= hi)`, when the loop exits `hi < lo`, and `hi` holds the largest integer whose square is $\le x$.

```java
// dsa/problems/BinarySearch/IntegerSqrt.java
public static int mySqrt(int x) {
    if (x < 2) return x;
    int lo = 1, hi = x / 2;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        long sq = (long) mid * mid;
        if (sq == x) return mid;
        if (sq < x) lo = mid + 1;
        else hi = mid - 1;
    }
    return hi;
}
```

**Dry Run:**  
On `x = 8`:
1. `lo = 1, hi = 4`: `mid = 2`, `sq = 4 < 8` -> `lo = 3`.
2. `lo = 3, hi = 4`: `mid = 3`, `sq = 9 > 8` -> `hi = 2`.
3. `lo = 3 > hi = 2`, return `hi = 2`.

**Complexity:**
- **Time:** $O(\log x)$ — at most $31$ iterations.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] `x = 0` or `x = 1` -> handled by `if (x < 2) return x;`.
- [ ] `x = Integer.MAX_VALUE` (`2,147,483,647`) -> `(long) mid * mid` avoids overflow; returns `46340`.

**Follow-Up Variations:**
- *Real-valued square root to $10^{-9}$:* See [04: Binary Search with Floating Point](./04-binary-search-with-floating-point.md).

**Also Solve:** [Problem 2: Minimum Eating Rate for Harvest Piles](#problem-2-minimum-eating-rate-for-harvest-piles-medium--pattern-monotonic-rate)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` queries in `~9.04 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Minimum Eating Rate for Harvest Piles (`Medium` | Pattern: `Monotonic Rate`)

> **See also:** LeetCode 875 (Koko Eating Bananas)

**Statement:**  
There are $n$ piles of grain, where `piles[i]` is the size of the $i$-th pile. You have `h` hours total ($h \ge n$). Each hour, you choose one pile and eat up to `k` units from it (if a pile has fewer than `k` units, you finish it and wait until the next hour). Return the minimum integer rate `k` $\ge 1$ that allows finishing all piles within `h` hours.

**Examples:**
- **Example 1:** `piles = [3, 6, 7, 11], h = 8` -> `4` (*Explanation: Hours needed at rate `4`: `1 + 2 + 2 + 3 = 8 <= 8`.*)
- **Example 2:** `piles = [30, 11, 23, 4, 20], h = 5` -> `30`

**Constraints:**
- $1 \le n \le 10^5$
- $n \le h \le 10^9$
- $1 \le \text{piles}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Faster rate `k` never increases total hours needed -> monotonic predicate `hours(k) <= h`.
2. **Data structure:** Search `k` in `[1, max(piles)]`.
3. **Algorithm sketch:** Total hours for rate `k` is $\sum \lceil \text{piles}[i] / k \rceil = \sum (\text{piles}[i] + k - 1\text{L}) / k$ accumulated in a `long`.

</details>

**Approach:**  
Rate `1` is the slowest possible positive rate, and `max(piles)` finishes each pile in 1 hour (taking $n \le h$ hours total). For any candidate `mid`, total hours is computed with `long` ceiling division `(p + mid - 1L) / mid` to prevent overflow. If `hours <= h`, `mid` is feasible so we set `hi = mid`; otherwise `lo = mid + 1`.

```java
// dsa/problems/BinarySearch/MinEatingRate.java
public static int minEatingRate(int[] piles, int h) {
    int lo = 1, hi = 1;
    for (int p : piles) {
        hi = Math.max(hi, p);
    }
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        long hours = 0;
        for (int p : piles) {
            hours += (p + mid - 1L) / mid;
        }
        if (hours <= h) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }
    return lo;
}
```

**Dry Run:**  
On `piles = [3, 6, 7, 11]`, `h = 8`:
- Search `[1, 11]`: `mid = 6` gives `1+1+2+2 = 6 <= 8` -> `hi = 6`.
- `mid = 3` gives `1+2+3+4 = 10 > 8` -> `lo = 4`.
- `mid = 5` gives `1+2+2+3 = 8 <= 8` -> `hi = 5`.
- `mid = 4` gives `1+2+2+3 = 8 <= 8` -> `hi = 4`.
- `lo == hi == 4`, return `4`.

**Complexity:**
- **Time:** $O(n \log M)$ where $M = \max(\text{piles})$.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] `h == n` -> returns `max(piles)`.
- [ ] Large `piles[i]` up to $10^9$ -> `hours` uses `long` and `mid - 1L` avoids `int` overflow.

**Follow-Up Variations:**
- *Smallest divisor given threshold:* Identical structure, except `hi = max(nums)`.

**Also Solve:** [Problem 3: Minimum Ship Capacity Over $D$ Days](#problem-3-minimum-ship-capacity-over-d-days-medium--pattern-minimax-partition)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$ in `~3.35 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Minimum Ship Capacity Over $D$ Days (`Medium` | Pattern: `Minimax Partition`)

> **See also:** LeetCode 1011 (Capacity To Ship Packages Within D Days)

**Statement:**  
A conveyor belt holds `weights.length` packages in fixed order. Each day you load packages in order without exceeding the ship's weight capacity `C`. Return the minimum capacity `C` needed to ship all packages within `days` days.

**Examples:**
- **Example 1:** `weights = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10], days = 5` -> `15`
- **Example 2:** `weights = [3, 2, 2, 4, 1, 4], days = 3` -> `6`

**Constraints:**
- $1 \le \text{days} \le \text{weights.length} \le 10^5$
- $1 \le \text{weights}[i] \le 500$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Tightest possible bounds for `C` are `[max(weights), sum(weights)]`.
2. **Data structure:** Greedy simulation `canShip(weights, days, cap)`.
3. **Algorithm sketch:** Greedily pack as many consecutive packages as fit in the current day; start a new day whenever `cur + w > cap`.

</details>

**Approach:**  
A ship cannot carry a package heavier than its capacity, so `lo = max(weights)`. Carrying everything in 1 day requires `hi = sum(weights)`. For a candidate `mid`, greedily packing each day as full as possible minimizes the number of days used; if `usedDays <= days`, `mid` is feasible (`hi = mid`), else `lo = mid + 1`.

```java
// dsa/problems/BinarySearch/ShipWithinDays.java
public static int shipWithinDays(int[] weights, int days) {
    long lo = 0, hi = 0;
    for (int w : weights) {
        lo = Math.max(lo, w);
        hi += w;
    }
    while (lo < hi) {
        long mid = lo + (hi - lo) / 2;
        if (canShip(weights, days, mid)) hi = mid;
        else lo = mid + 1;
    }
    return (int) lo;
}

private static boolean canShip(int[] weights, int days, long cap) {
    int usedDays = 1;
    long cur = 0;
    for (int w : weights) {
        if (cur + w > cap) {
            usedDays++;
            cur = 0;
        }
        cur += w;
    }
    return usedDays <= days;
}
```

**Dry Run:**  
On `weights = [3, 2, 2, 4, 1, 4]`, `days = 3`:
- `lo = 4, hi = 16`.
- `canShip(..., 6)`: Day 1 `[3, 2]`, Day 2 `[2, 4]`, Day 3 `[1, 4]` -> `3 <= 3` (`true`).
- `canShip(..., 5)`: Day 1 `[3, 2]`, Day 2 `[2]`, Day 3 `[4, 1]`, Day 4 `[4]` -> `4 > 3` (`false`).
- Converges to `6`.

**Complexity:**
- **Time:** $O(n \log(\sum w_i))$ — $\log_2(\text{sum})$ greedy passes.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] `days == 1` -> returns `sum(weights)`.
- [ ] `days == weights.length` -> returns `max(weights)`.

**Follow-Up Variations:**
- *Non-integer weights or arbitrary large sums:* Keep return type as `long`.

**Also Solve:** [Problem 5: Split Array into $M$ Contiguous Subarrays Minimizing Max Sum](#problem-5-split-array-into-m-contiguous-subarrays-minimizing-max-sum-hard--pattern-minimax-partition)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$ in `~1.17 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Maximize Minimum Distance Between $K$ Stations (`Medium` | Pattern: `Maximin Placement`)

> **See also:** SPOJ AGGRCOW / LeetCode 1552 (Magnetic Force Between Two Balls)

**Statement:**  
Given an array `pos` of $n$ distinct integer coordinates on a line and an integer $k$ ($2 \le k \le n$), choose $k$ coordinates from `pos` to place $k$ stations such that the minimum distance between any two chosen stations is as large as possible. Return that maximum possible minimum distance.

**Examples:**
- **Example 1:** `pos = [1, 2, 8, 4, 9], k = 3` -> `3` (*Explanation: Choose `1, 4, 8` (or `1, 4, 9`); minimum gap is `4 - 1 = 3`.*)
- **Example 2:** `pos = [5, 4, 3, 2, 1, 1000000000], k = 2` -> `999999999`

**Constraints:**
- $2 \le k \le n \le 10^5$
- $0 \le \text{pos}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** "Maximize the minimum distance" -> Maximin (`T...T F...F`).
2. **Data structure:** Sort `pos` first, then greedy placement check.
3. **Algorithm sketch:** Always place the first station at `pos[0]`, then greedily place the next station at the earliest `pos[i]` with `pos[i] - last >= minDist`.

</details>

**Approach:**  
Sorting `pos` takes $O(n \log n)$. For a candidate minimum spacing `minDist`, placing the first station as far left as possible (`pos[0]`) and each subsequent station at the first coordinate $\ge \text{last} + \text{minDist}$ is always optimal (an exchange argument shows shifting any station left only leaves more room for remaining stations). If we can place $k$ stations, we record `ans = mid` and try larger gaps (`lo = mid + 1`); otherwise `hi = mid - 1`.

```java
// dsa/problems/BinarySearch/MaxMinDistance.java
public static int maxMinDistance(int[] pos, int k) {
    Arrays.sort(pos);
    int lo = 1, hi = pos[pos.length - 1] - pos[0];
    int ans = 0;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (canPlace(pos, k, mid)) {
            ans = mid;
            lo = mid + 1;
        } else {
            hi = mid - 1;
        }
    }
    return ans;
}

private static boolean canPlace(int[] pos, int k, int minDist) {
    int placed = 1;
    int last = pos[0];
    for (int i = 1; i < pos.length; i++) {
        if (pos[i] - last >= minDist) {
            placed++;
            last = pos[i];
            if (placed == k) return true;
        }
    }
    return false;
}
```

**Dry Run:**  
On `pos = [1, 2, 4, 8, 9]` (sorted), `k = 3`:
- `lo = 1, hi = 8`, `mid = 4`: place at `1`, next `>= 5` is `8`, next `>= 12` none (`placed = 2 < 3`) -> `hi = 3`.
- `mid = 2`: place at `1, 4, 8` (`placed = 3`) -> `ans = 2, lo = 3`.
- `mid = 3`: place at `1, 4, 8` (`placed = 3`) -> `ans = 3, lo = 4 > hi = 3`.
- Return `3`.

**Complexity:**
- **Time:** $O(n \log n + n \log(\text{range}))$ — sort + binary search.
- **Space:** $O(1)$ auxiliary (in-place dual-pivot quicksort on primitive `int[]` uses $O(\log n)$ stack).

**Edge Cases Checklist:**
- [ ] `k == 2` -> returns `pos[n - 1] - pos[0]`.
- [ ] Unsorted input -> `Arrays.sort(pos)` handles it.

**Follow-Up Variations:**
- *Minimize the maximum distance when adding $k$ new stations:* See [04: Binary Search with Floating Point (Problem 5)](./04-binary-search-with-floating-point.md#problem-5-minimize-max-gas-station-distance-with-k-additions-hard--pattern-continuous-minimax).

**Also Solve:** [Problem 3: Minimum Ship Capacity Over $D$ Days](#problem-3-minimum-ship-capacity-over-d-days-medium--pattern-minimax-partition)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$ in `~2.02 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Split Array into $M$ Contiguous Subarrays Minimizing Max Sum (`Hard` | Pattern: `Minimax Partition`)

> **See also:** LeetCode 410 (Split Array Largest Sum)

**Statement:**  
Given an array `nums` of $n$ non-negative integers and an integer `m` ($1 \le m \le n$), split `nums` into `m` non-empty contiguous subarrays such that the largest sum among these `m` subarrays is minimized. Return that minimized largest sum.

**Examples:**
- **Example 1:** `nums = [7, 2, 5, 10, 8], m = 2` -> `18` (*Explanation: Split into `[7, 2, 5]` (sum `14`) and `[10, 8]` (sum `18`).*)
- **Example 2:** `nums = [1, 2, 3, 4, 5], m = 2` -> `9` (*Explanation: `[1, 2, 3, 4]`? No, `[1, 2, 3]` (6) and `[4, 5]` (9).*)

**Constraints:**
- $1 \le m \le n \le 10^5$
- $0 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** This is structurally identical to shipping packages in $D$ days, except sums can exceed `Integer.MAX_VALUE`.
2. **Data structure:** `long` bounds `[max(nums), sum(nums)]`.
3. **Algorithm sketch:** Greedily pack elements into the current subarray while `cur + x <= maxSum`; verify `parts <= m`.

</details>

**Approach:**  
Notice that if `nums` can be split into $\le m$ non-empty subarrays each with sum $\le S$, it can also be split into *exactly* $m$ subarrays (since $m \le n$, any subarray with $\ge 2$ elements can be split without increasing the max sum). Thus `canSplit(nums, m, maxSum)` simply checks whether the minimum number of subarrays needed with cap `maxSum` is $\le m$. Using `long` for `lo`, `hi`, `mid`, and `cur` prevents overflow when values reach $10^9$.

```java
// dsa/problems/BinarySearch/SplitArrayMinMax.java
public static long splitArrayMinMax(int[] nums, int m) {
    long lo = 0, hi = 0;
    for (int x : nums) {
        lo = Math.max(lo, x);
        hi += x;
    }
    while (lo < hi) {
        long mid = lo + (hi - lo) / 2;
        if (canSplit(nums, m, mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

private static boolean canSplit(int[] nums, int m, long maxSum) {
    int parts = 1;
    long cur = 0;
    for (int x : nums) {
        if (cur + x > maxSum) {
            parts++;
            cur = 0;
        }
        cur += x;
    }
    return parts <= m;
}
```

**Dry Run:**  
On `nums = [7, 2, 5, 10, 8]`, `m = 2`:
- `lo = 10, hi = 32`.
- `mid = 21`: `[7, 2, 5] | [10, 8]` -> `2 <= 2` -> `hi = 21`.
- Eventually tests `17`: `[7, 2, 5] | [10] | [8]` -> `3 > 2` (`false`), and `18`: `[7, 2, 5] | [10, 8]` -> `2 <= 2` (`true`).
- Converges to `18`.

**Complexity:**
- **Time:** $O(n \log(\sum \text{nums}[i]))$ — up to $\approx 47$ linear passes when $\sum \le 10^{14}$.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] All zeros `[0, 0, 0]` -> `lo = 0, hi = 0`, returns `0`.
- [ ] Large elements ($10^9$) -> `long` prevents overflow.

**Follow-Up Variations:**
- *Negative numbers allowed:* Monotonicity of greedy packing breaks! Must use DP ($O(n^2 m)$) instead.

**Also Solve:** [03: Binary Search in Matrices](./03-binary-search-in-matrices.md)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$ in `~1.33 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Setting `lo = 0` when `lo` must be `max(weights)` | `canShip` enters an infinite/wrong state when `w > cap` | Always initialize `lo = max(weights)` |
| Using `int` for `hi = sum(nums)` | Negative `hi` on large inputs | Use `long` for `lo`, `hi`, `mid`, and running sums |
| Using floating-point `Math.ceil((double) p / k)` | Precision loss for large `long` values | Use `(p + k - 1L) / k` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does `Split Array Largest Sum` require non-negative numbers for binary search to work?</summary>

With negative numbers, adding another element to a subarray can *decrease* its sum, so a greedy left-to-right cut is no longer optimal — a later negative element might have pulled an over-limit prefix back under `maxSum`. Without a valid greedy feasibility test, binary search on the answer cannot be used.

</details>

<details>
<summary>2. How do you distinguish Minimax (`F...F T...T`) from Maximin (`T...T F...F`) in code?</summary>

For Minimax (minimize the maximum), `ok(mid)` is `true` for large values, so when `ok(mid)` is `true` we keep `mid` on the left (`hi = mid`). For Maximin (maximize the minimum), `ok(mid)` is `true` for small values, so when `ok(mid)` is `true` we record `ans = mid` and search right (`lo = mid + 1`).

</details>

## 10. Quick Revise Card
- **Recognise:** "Minimize the maximum" or "Maximize the minimum" + monotonic `ok(x)`.
- **Core Template (~10 lines):**
```java
// dsa/templates/MinimaxQuick.java
long solve(long lo, long hi) {
    while (lo < hi) {
        long mid = lo + (hi - lo) / 2;
        if (ok(mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
```
- **Complexity:** Time $O(T_{\text{check}} \log R)$ | Space $O(1)$
- **Three Pitfalls:** (1) `int` overflow in `hi` or `cur` (2) wrong `lo` lower bound `< max(elem)` (3) applying greedy `ok(mid)` when negative elements exist.
- **60-Second Spoken Recap:** "Binary search on the answer flips an optimization problem into a sequence of yes/no feasibility checks `ok(mid)`. Set tight bounds `[lo, hi]` using `long`, prove `ok(x)` is monotonic, and either find the first `true` (`hi = mid`) for Minimax or the last `true` (`ans = mid; lo = mid + 1`) for Maximin."
- **Flashcards:**
  - **Q1:** Tight bounds for Ship Capacity / Split Array? **A1:** `[max(a), sum(a)]`.
  - **Q2:** Integer ceiling division for positive `p, k`? **A2:** `(p + k - 1L) / k`.
  - **Q3:** Why sort `pos` in Maximin station placement? **A3:** Enables $O(n)$ greedy left-to-right placement check.
  - **Q4:** Time complexity of binary search on answer? **A4:** $O(T_{\text{check}} \log(\text{hi} - \text{lo}))$.
  - **Q5:** What breaks greedy `canSplit`? **A5:** Negative numbers.

## 11. Further Reading
- [Oracle JDK `Math` & `Arrays` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)

---

**Navigation:** [<- Previous](./01-search-on-rotated-and-special-arrays.md) | [Module Index](./README.md) | [Next ->](./03-binary-search-in-matrices.md)
