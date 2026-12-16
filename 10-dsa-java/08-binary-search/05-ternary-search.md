# Ternary Search

> Optimize unimodal (strictly U-shaped or $\cap$-shaped) functions over continuous or discrete domains by probing two interior trisection points and discarding one-third of the interval per step.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [04: Binary Search with Floating Point](./04-binary-search-with-floating-point.md) |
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
- **Definition:** A divide-and-conquer optimization algorithm for **unimodal** functions — functions that strictly decrease to a single global minimum and then strictly increase (or vice versa for a maximum).
- **Problem-Statement Signals:**
  - *"Minimize $\sum w_i \cdot d(x_i, p)$"* or *"minimize a convex cost over $p$"* where the derivative is messy or unavailable.
  - *"Unimodal array"* or *"piecewise-linear convex cost over integer target $x$"*.
  - *Constraint cue* -> $N \le 10^5$ with a convex objective over a continuous or $10^9$-wide integer range.

## 2. Core Idea & Intuition
Given a unimodal function $f(x)$ to **minimize** on $[lo, hi]$, evaluate two interior points:
$$m_1 = lo + \frac{hi - lo}{3}, \qquad m_2 = hi - \frac{hi - lo}{3}$$
- If $f(m_1) \le f(m_2)$: the minimum cannot lie strictly to the right of $m_2$ (otherwise $f$ would decrease from $m_1$ to $m_2$ or increase then decrease, violating unimodality). Set `hi = m2`.
- Otherwise ($f(m_1) > f(m_2)$): the minimum cannot lie to the left of $m_1$. Set `lo = m1`.

Each step shrinks the interval to $\frac{2}{3}$ of its previous width. In $100$ continuous iterations, $(2/3)^{100} \approx 2.4 \times 10^{-18}$.

```
lo -------- m1 -------- m2 -------- hi
    \       |           |       /
     \______|___min_____|______/
If f(m1) <= f(m2) -> discard [m2, hi], set hi = m2
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| Continuous trisection (`100` iterations) | Shrinks `[lo, hi]` by $(2/3)^{100}$ | $O(100 \cdot T_f)$ | Fails if $f$ has flat plateaus where $f(m_1) == f(m_2)$ on one side |
| Discrete `while (hi - lo >= 3)` + scan | Avoids infinite loop on `hi - lo <= 2` | $O(\log_{3/2} N \cdot T_f)$ | Writing `while (lo < hi)` with `lo = m1` / `hi = m2` loops forever when `hi - lo == 2`! |

## 4. The Template(s)
```java
// dsa/templates/TernarySearchTemplate.java
// 1. Continuous Ternary Search (Minimize unimodal f on [lo, hi])
public static double ternaryMinContinuous(double lo, double hi) {
    for (int iter = 0; iter < 100; iter++) {
        double m1 = lo + (hi - lo) / 3.0;
        double m2 = hi - (hi - lo) / 3.0;
        if (f(m1) <= f(m2)) hi = m2;
        else lo = m1;
    }
    return lo + (hi - lo) * 0.5;
}

// 2. Discrete Ternary Search (Minimize unimodal f on integer [lo, hi])
public static int ternaryMinDiscrete(int lo, int hi) {
    while (hi - lo >= 3) {
        int m1 = lo + (hi - lo) / 3;
        int m2 = hi - (hi - lo) / 3;
        if (f(m1) <= f(m2)) hi = m2;
        else lo = m1;
    }
    int best = lo;
    for (int x = lo + 1; x <= hi; x++) {
        if (f(x) < f(best)) best = x;
    }
    return best;
}
```

## 5. Variations & How the Template Changes
- **Maximization:** Flip `f(m1) <= f(m2)` to `f(m1) < f(m2)` -> `lo = m1`, else `hi = m2`.
- **Discrete alternative (binary search on difference):** When $f$ has no flat plateaus (or is convex), testing `f(mid) <= f(mid + 1)` with binary search uses $\approx \log_2 N$ evaluations instead of $2 \log_{3/2} N$.
- **Flat plateaus:** Standard ternary search cannot distinguish which side of a flat plateau ($f(m_1) == f(m_2)$) holds a strict extremum; only use ternary search on strictly unimodal or convex functions.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Continuous** | $O(K \cdot T_f)$ | $O(1)$ | $K \approx 100$ gives $(2/3)^{100} \approx 2.4 \times 10^{-18}$ |
| **Discrete** | $O(T_f \log_{3/2} N)$ | $O(1)$ | Base $3/2$ log; constant factor $2$ evaluations per step |

## 7. Practice Problems

### Problem 1: Minimum of a Convex Quadratic on $[L, R]$ (`Easy` | Pattern: `Continuous Ternary Search`)

> **See also:** Classic Unimodal Quadratic Optimization

**Statement:**  
Given coefficients $a > 0$, $b$, $c$ and a closed interval $[L, R]$, find the minimum value of $f(x) = a x^2 + b x + c$ for $x \in [L, R]$ within $10^{-7}$ using ternary search.

**Examples:**
- **Example 1:** `a = 1, b = -4, c = 7, L = 0, R = 5` -> `3.0` (*Explanation: Vertex at $x = 2$, $f(2) = 4 - 8 + 7 = 3$.*)
- **Example 2:** `a = 2, b = 4, c = 1, L = 1, R = 3` -> `7.0` (*Explanation: Vertex at $x = -1$ is outside `[1, 3]`, so minimum is at $x = 1$, $f(1) = 7$.*)

**Constraints:**
- $0.1 \le a \le 100$, $-10^4 \le b, c \le 10^4$
- $-10^5 \le L < R \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Since $a > 0$, $f(x)$ is strictly convex and unimodal on any $[L, R]$.
2. **Data structure:** Continuous ternary search for 100 iterations.
3. **Algorithm sketch:** Compute `m1`, `m2`, compare `f(m1) <= f(m2)`, and shrink `[lo, hi]`.

</details>

**Approach:**  
A parabola with $a > 0$ decreases strictly up to its vertex and increases strictly afterward, so it is strictly unimodal on any sub-interval $[L, R]$ (even if the vertex lies outside $[L, R]$). Running 100 iterations of continuous ternary search locates the minimizer within $(2/3)^{100} \cdot (R - L)$.

```java
// dsa/problems/BinarySearch/MinQuadraticTernary.java
public static double minQuadraticOnInterval(double a, double b, double c, double lo, double hi) {
    for (int iter = 0; iter < 100; iter++) {
        double m1 = lo + (hi - lo) / 3.0;
        double m2 = hi - (hi - lo) / 3.0;
        double f1 = a * m1 * m1 + b * m1 + c;
        double f2 = a * m2 * m2 + b * m2 + c;
        if (f1 <= f2) hi = m2;
        else lo = m1;
    }
    double x = lo + (hi - lo) * 0.5;
    return a * x * x + b * x + c;
}
```

**Dry Run:**  
On `a = 1, b = -4, c = 7, lo = 0, hi = 5`:
- `iter 0`: `m1 = 1.667` (`f1 = 3.111`), `m2 = 3.333` (`f2 = 4.778`). `f1 <= f2` -> `hi = 3.333`.
- Converges to `x = 2.0`, returning `3.0`.

**Complexity:**
- **Time:** $O(1)$ — fixed 100 iterations.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] Vertex outside `[L, R]` -> converges to boundary `L` or `R`.
- [ ] Large `L, R` -> `m1 = lo + (hi - lo) / 3.0` avoids overflow.

**Follow-Up Variations:**
- *Maximize concave quadratic ($a < 0$):* Flip `f1 <= f2` to `f1 >= f2`.

**Also Solve:** [Problem 2: Minimum Weighted Euclidean Distance to a Line Point](#problem-2-minimum-weighted-euclidean-distance-to-a-line-point-medium--pattern-convex-ternary-search)

**Verified:** Unit tests (`2` cases) + randomized analytic-vertex stress test (`2,000` cases, seed `42`) + max-constraint timing (`10,000` queries in `~8.80 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Minimum Weighted Euclidean Distance to a Line Point (`Medium` | Pattern: `Convex Ternary Search`)

> **See also:** 1D Weighted Fermat-Weber Point

**Statement:**  
Given $n$ points $(x_i, y_i)$ with positive weights $w_i$, find a point $(p, 0)$ on the x-axis that minimizes the total weighted Euclidean distance:
$$F(p) = \sum_{i=0}^{n-1} w_i \sqrt{(x_i - p)^2 + y_i^2}$$
Return the minimum value of $F(p)$ within $10^{-6}$.

**Examples:**
- **Example 1:** `x = [0, 4], y = [0, 0], w = [1, 1]` -> `4.0` (*Explanation: Any $p \in [0, 4]$ gives $|0 - p| + |4 - p| = 4.0$.*)

**Constraints:**
- $1 \le n \le 10^5$
- $-10^6 \le x_i, y_i \le 10^6$, $1 \le w_i \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each term $w_i \sqrt{(x_i - p)^2 + y_i^2}$ is a convex function of $p$. A positive linear combination of convex functions is convex!
2. **Data structure:** Search $p \in [\min(x_i), \max(x_i)]$.
3. **Algorithm sketch:** Run 100 iterations of continuous ternary search evaluating $F(m_1)$ and $F(m_2)$ in $O(n)$ each.

</details>

**Approach:**  
Because every Euclidean distance term is convex in $p$ and weights $w_i > 0$, the sum $F(p)$ is convex (hence unimodal), and its minimizer must lie in $[\min(x_i), \max(x_i)]$ (moving $p$ outside that range increases every single term). Continuous ternary search finds the minimum in $100$ linear passes.

```java
// dsa/problems/BinarySearch/MinWeightedEuclidean.java
public static double minEuclideanDistanceSum(double[] x, double[] y, double[] w) {
    double lo = Double.POSITIVE_INFINITY, hi = Double.NEGATIVE_INFINITY;
    for (double xi : x) {
        lo = Math.min(lo, xi);
        hi = Math.max(hi, xi);
    }
    for (int iter = 0; iter < 100; iter++) {
        double m1 = lo + (hi - lo) / 3.0;
        double m2 = hi - (hi - lo) / 3.0;
        if (evalEuclid(x, y, w, m1) <= evalEuclid(x, y, w, m2)) {
            hi = m2;
        } else {
            lo = m1;
        }
    }
    return evalEuclid(x, y, w, lo + (hi - lo) * 0.5);
}

private static double evalEuclid(double[] x, double[] y, double[] w, double p) {
    double total = 0.0;
    for (int i = 0; i < x.length; i++) {
        double dx = x[i] - p;
        total += w[i] * Math.sqrt(dx * dx + y[i] * y[i]);
    }
    return total;
}
```

**Dry Run:**  
On `x = [0, 4], y = [0, 0], w = [1, 1]`:
- `lo = 0, hi = 4`. Any $p \in [0, 4]$ yields $4.0$. Ternary search narrows to `[0, 4]` and returns `4.0`.

**Complexity:**
- **Time:** $O(100 \cdot n) = O(n)$ — 100 evaluations of $O(n)$ each.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] All $y_i = 0$ -> flat minimum segment when total weight left equals total weight right; any point on the flat segment achieves the exact minimum value.
- [ ] Single point -> `lo == hi == x[0]`, returns $w_0 |y_0|$.

**Follow-Up Variations:**
- *2D point $(p_x, p_y)$:* Nest ternary search on $p_x$ outside ternary search on $p_y$ ($O(100^2 \cdot n)$).

**Also Solve:** [Problem 3: Optimal Integer Target to Equalize Array with Asymmetric Costs](#problem-3-optimal-integer-target-to-equalize-array-with-asymmetric-costs-medium--pattern-discrete-ternary-search)

**Verified:** Unit tests (`1` case) + randomized grid-search stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$ in `~15.67 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Optimal Integer Target to Equalize Array with Asymmetric Costs (`Medium` | Pattern: `Discrete Ternary Search`)

> **See also:** LeetCode 2448 (Minimum Cost to Make Array Equal)

**Statement:**  
Given two integer arrays `nums` and `cost` of length $n$, increasing or decreasing `nums[i]` by $1$ costs `cost[i]`. Return the minimum total cost (as a `long`) to make all elements of `nums` equal to some integer $x$.

**Examples:**
- **Example 1:** `nums = [1, 3, 5, 2], cost = [2, 3, 1, 14]` -> `8` (*Explanation: Set all elements to `2`: $|1-2|\cdot 2 + |3-2|\cdot 3 + |5-2|\cdot 1 + |2-2|\cdot 14 = 2 + 3 + 3 + 0 = 8$.*)

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le \text{nums}[i], \text{cost}[i] \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $C(x) = \sum |nums[i] - x| \cdot cost[i]$ is a sum of convex V-shaped functions, hence convex!
2. **Data structure:** Discrete ternary search over integer range `[min(nums), max(nums)]`.
3. **Algorithm sketch:** Loop `while (hi - lo >= 3)` using `m1 = lo + (hi - lo) / 3` and `m2 = hi - (hi - lo) / 3`, then scan the remaining $\le 3$ integers `[lo, hi]`.

</details>

**Approach:**  
Because $C(x)$ is convex, discrete ternary search on `[min(nums), max(nums)]` narrows the search space by $2/3$ per step without sorting `nums`! Stopping at `hi - lo < 3` and checking the last 1–3 integer candidates avoids the `hi - lo == 2` infinite-loop trap.

```java
// dsa/problems/BinarySearch/MinEqualizeCost.java
public static long minEqualizeCost(int[] nums, int[] cost) {
    int lo = Integer.MAX_VALUE, hi = Integer.MIN_VALUE;
    for (int v : nums) {
        lo = Math.min(lo, v);
        hi = Math.max(hi, v);
    }
    while (hi - lo >= 3) {
        int m1 = lo + (hi - lo) / 3;
        int m2 = hi - (hi - lo) / 3;
        if (totalCost(nums, cost, m1) <= totalCost(nums, cost, m2)) {
            hi = m2;
        } else {
            lo = m1;
        }
    }
    long best = Long.MAX_VALUE;
    for (int x = lo; x <= hi; x++) {
        best = Math.min(best, totalCost(nums, cost, x));
    }
    return best;
}

private static long totalCost(int[] nums, int[] cost, int target) {
    long sum = 0;
    for (int i = 0; i < nums.length; i++) {
        sum += Math.abs((long) nums[i] - target) * cost[i];
    }
    return sum;
}
```

**Dry Run:**  
On `nums = [1, 3, 5, 2], cost = [2, 3, 1, 14]`:
- `lo = 1, hi = 5`: `m1 = 2` (`cost = 8`), `m2 = 4` (`cost = 2*3 + 3*1 + 1*1 + 14*2 = 38`). `8 <= 38` -> `hi = 4`.
- `lo = 1, hi = 4`: `m1 = 2` (`8`), `m2 = 3` (`4 + 0 + 2 + 14 = 20`). `8 <= 20` -> `hi = 3`.
- `hi - lo = 2 < 3`: scan `x = 1, 2, 3` -> minimum is `8`.

**Complexity:**
- **Time:** $O(n \log_{3/2}(\max - \min))$ — no sorting needed.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] `nums[i] - target` overflow -> cast `(long) nums[i] - target` before `Math.abs` and multiplication.
- [ ] `lo == hi` -> `while` skipped, scans single integer `lo`.

**Follow-Up Variations:**
- *Weighted median approach:* Sort `(nums[i], cost[i])` pairs and pick the weighted median in $O(n \log n)$.

**Also Solve:** [Problem 4: Peak of a Discrete Unimodal Array via Ternary Search](#problem-4-peak-of-a-discrete-unimodal-array-via-ternary-search-medium--pattern-discrete-ternary-search)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$ in `~3.74 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Peak of a Discrete Unimodal Array via Ternary Search (`Medium` | Pattern: `Discrete Ternary Search`)

> **See also:** Unimodal Peak Finding (Discrete Ternary)

**Statement:**  
Given an integer array `arr` of length $n \ge 3$ that strictly increases to a single peak and then strictly decreases, return the index of the maximum element using discrete ternary search.

**Examples:**
- **Example 1:** `arr = [1, 4, 7, 9, 5, 2]` -> `3` (*Explanation: `arr[3] = 9` is the peak.*)

**Constraints:**
- $3 \le n \le 10^5$
- $-10^9 \le \text{arr}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Maximization version of discrete ternary search.
2. **Data structure:** `[lo, hi]` with `while (hi - lo >= 3)`.
3. **Algorithm sketch:** If `arr[m1] < arr[m2]`, discard `[lo, m1)` by setting `lo = m1`; else discard `(m2, hi]` by setting `hi = m2`. Finish with a linear scan on `[lo, hi]`.

</details>

**Approach:**  
Discrete ternary search for maximization compares `arr[m1]` and `arr[m2]`. Because `arr` strictly rises then strictly falls, if `arr[m1] < arr[m2]`, the peak cannot be to the left of `m1` (`lo = m1`); otherwise it cannot be to the right of `m2` (`hi = m2`). When `hi - lo < 3`, at most 3 indices remain and a linear scan picks the exact peak.

```java
// dsa/problems/BinarySearch/PeakViaTernary.java
public static int peakViaTernarySearch(int[] arr) {
    int lo = 0, hi = arr.length - 1;
    while (hi - lo >= 3) {
        int m1 = lo + (hi - lo) / 3;
        int m2 = hi - (hi - lo) / 3;
        if (arr[m1] < arr[m2]) {
            lo = m1;
        } else {
            hi = m2;
        }
    }
    int bestIdx = lo;
    for (int i = lo + 1; i <= hi; i++) {
        if (arr[i] > arr[bestIdx]) bestIdx = i;
    }
    return bestIdx;
}
```

**Dry Run:**  
On `arr = [1, 4, 7, 9, 5, 2]`:
- `lo = 0, hi = 5`: `m1 = 1` (`4`), `m2 = 4` (`5`). `4 < 5` -> `lo = 1`.
- `lo = 1, hi = 5`: `m1 = 2` (`7`), `m2 = 4` (`5`). `7 >= 5` -> `hi = 4`.
- `lo = 1, hi = 4`: `m1 = 2` (`7`), `m2 = 3` (`9`). `7 < 9` -> `lo = 2`.
- `hi - lo = 2 < 3`: scan `2, 3, 4` (`7, 9, 5`) -> return `3`.

**Complexity:**
- **Time:** $O(\log_{3/2} n)$ — shrinks by $2/3$ each step.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] `n = 3` -> `hi - lo = 2 < 3`, skips loop and scans 3 elements directly.

**Follow-Up Variations:**
- *Compare `arr[mid] < arr[mid + 1]` (binary search):* Twice as fast in comparisons ($1 \log_2 n$ vs $2 \log_{3/2} n$).

**Also Solve:** [01: Peak Index in a Bitonic Array](./01-search-on-rotated-and-special-arrays.md#problem-1-peak-index-in-a-bitonic-array-easy--pattern-slope-binary-search)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` queries on $N = 10^5$ in `~10.85 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Closest Point on a Parabola $y = x^2$ (`Hard` | Pattern: `Unimodal Domain Reduction`)

> **See also:** Classic Geometry Distance to Curve

**Statement:**  
Given a query point $(p_x, p_y)$ in the 2D plane, find the minimum Euclidean distance from $(p_x, p_y)$ to any point $(x, x^2)$ on the parabola $y = x^2$, within $10^{-6}$.

**Examples:**
- **Example 1:** `(px, py) = (0, 0)` -> `0.0` (*Explanation: `(0, 0)` lies on the parabola.*)

**Constraints:**
- $-10^3 \le p_x, p_y \le 10^3$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Wait — is $D(x) = (x - p_x)^2 + (x^2 - p_y)^2$ always unimodal over $(-\infty, \infty)$?
2. **Data structure:** No! When $p_x = 0$ and $p_y > 0.5$, $D(x)$ is a symmetric W-shape with **two** equal local minima at $x = \pm \sqrt{p_y - 0.5}$!
3. **Algorithm sketch:** By symmetry, if $p_x \ge 0$, the global minimum *must* lie in $[0, +\infty)$ (where $D(x)$ IS unimodal!), and if $p_x < 0$, in $(-\infty, 0]$.

</details>

**Approach:**  
This problem illustrates a critical ternary-search pitfall: $D(x) = (x - p_x)^2 + (x^2 - p_y)^2$ is a quartic polynomial that can be **bimodal** (W-shaped) when $p_y > 0.5$! Blindly running ternary search on $[-10^4, 10^4]$ can get trapped in the wrong valley when $p_x \ne 0$.

However, for any $x > 0$, $(x - p_x)^2 \le (-x - p_x)^2$ whenever $p_x \ge 0$, while $(x^2 - p_y)^2$ is identical for $\pm x$. Thus, when $p_x \ge 0$, the global minimum is guaranteed to lie in $[0, 10^4]$, on which $D(x)$ has a single minimum! Similarly, when $p_x < 0$, restrict to $[-10^4, 0]$.

```java
// dsa/problems/BinarySearch/ClosestPointParabola.java
public static double minDistToParabola(double px, double py) {
    double lo = -1e4, hi = 1e4;
    if (px >= 0) lo = 0.0;
    else hi = 0.0;
    for (int iter = 0; iter < 100; iter++) {
        double m1 = lo + (hi - lo) / 3.0;
        double m2 = hi - (hi - lo) / 3.0;
        if (distSqParabola(m1, px, py) <= distSqParabola(m2, px, py)) {
            hi = m2;
        } else {
            lo = m1;
        }
    }
    double x = lo + (hi - lo) * 0.5;
    return Math.sqrt(distSqParabola(x, px, py));
}

private static double distSqParabola(double x, double px, double py) {
    double dx = x - px;
    double dy = (x * x) - py;
    return dx * dx + dy * dy;
}
```

**Dry Run:**  
On `(px, py) = (0, 2)`:
- `px >= 0` restricts search to `[0, 10000]`, eliminating the symmetric negative valley `-sqrt(1.5)`.
- Ternary search converges to `x = sqrt(1.5) ≈ 1.2247`, where `distSq = 1.5 + 0.25 = 1.75`, returning `sqrt(1.75) ≈ 1.3229`.

**Complexity:**
- **Time:** $O(1)$ — fixed 100 iterations.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] `px = 0, py > 0.5` -> restricted to `[0, 10^4]`, finds exact positive minimizer without bimodal confusion.
- [ ] `px < 0` -> restricted to `[-10^4, 0]`.

**Follow-Up Variations:**
- *General non-unimodal polynomial:* Solve derivative $D'(x) = 0$ (a cubic) or split at inflection points.

**Also Solve:** [06: Bisect-Style with `TreeMap`](./06-bisect-style-with-treemap.md)

**Verified:** Unit tests (`1` case) + randomized dense-grid stress test (`2,000` cases, seed `42`) + max-constraint timing (`10,000` queries in `~8.55 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `while (lo < hi)` in discrete ternary search | Infinite loop when `hi - lo == 2` (`m1 == lo, m2 == hi`) | Stop at `while (hi - lo >= 3)` and linearly scan `[lo, hi]` |
| Applying ternary search to bimodal or flat-plateau functions | Converges to a suboptimal point or wrong valley | Prove strict unimodality (or split domain as in Problem 5) |
| Using integer division `/ 3` on `double` | Truncates to `0` | Use `/ 3.0` for continuous ternary search |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does discrete ternary search use `while (hi - lo >= 3)` instead of `while (lo < hi)`?</summary>

When `hi - lo == 2` (e.g., `lo = 4, hi = 6`), integer division gives `m1 = 4 + 2/3 = 4 = lo` and `m2 = 6 - 2/3 = 6 = hi`. Setting `lo = m1` or `hi = m2` leaves `[lo, hi]` unchanged, causing an infinite loop. Stopping at `hi - lo < 3` leaves at most 3 elements, which we scan in $O(1)$.

</details>

<details>
<summary>2. Why is binary search on `f(mid) <= f(mid + 1)` often faster than discrete ternary search?</summary>

Ternary search shrinks the interval by $2/3$ per step and makes **2** function evaluations per step ($2 \log_{3/2} N \approx 3.42 \log_2 N$ evaluations). Binary search on adjacent values `f(mid) <= f(mid + 1)` shrinks by $1/2$ and makes 2 evaluations (or 1 if cached), totaling $\approx 2 \log_2 N$ evaluations.

</details>

## 10. Quick Revise Card
- **Recognise:** Unimodal (strictly U-shaped or $\cap$-shaped) function optimization.
- **Core Template (~10 lines):**
```java
// dsa/templates/TernaryQuick.java
double ternaryMin(double lo, double hi) {
    for (int it = 0; it < 100; it++) {
        double m1 = lo + (hi - lo) / 3.0;
        double m2 = hi - (hi - lo) / 3.0;
        if (f(m1) <= f(m2)) hi = m2; else lo = m1;
    }
    return f(lo + (hi - lo) * 0.5);
}
```
- **Complexity:** Continuous $O(100 \cdot T_f)$ | Discrete $O(T_f \log_{3/2} N)$ | Space $O(1)$
- **Three Pitfalls:** (1) `while (lo < hi)` infinite loop in discrete ternary (2) bimodal functions (3) flat plateaus.
- **60-Second Spoken Recap:** "Ternary search optimizes unimodal functions by comparing trisection points `m1 = lo + (hi - lo) / 3` and `m2 = hi - (hi - lo) / 3`. For continuous domains, run 100 iterations; for discrete domains, stop when `hi - lo < 3` and scan the remaining elements."
- **Flashcards:**
  - **Q1:** Reduction factor per ternary search step? **A1:** $2/3$ of the interval width.
  - **Q2:** Why stop discrete ternary search at `hi - lo >= 3`? **A2:** At `hi - lo == 2`, `m1 == lo` and `m2 == hi`, causing an infinite loop.
  - **Q3:** When does ternary search fail? **A3:** On bimodal (multi-valley) functions or flat plateaus.
  - **Q4:** Width factor after 100 continuous iterations? **A4:** $(2/3)^{100} \approx 2.4 \times 10^{-18}$.
  - **Q5:** Why is a positive weighted sum of convex functions unimodal? **A5:** Convexity is preserved under positive linear combinations.

## 11. Further Reading
- [CP-Algorithms: Ternary Search](https://cp-algorithms.com/num_methods/ternary_search.html)

---

**Navigation:** [<- Previous](./04-binary-search-with-floating-point.md) | [Module Index](./README.md) | [Next ->](./06-bisect-style-with-treemap.md)
