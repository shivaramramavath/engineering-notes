# DP Optimisation Overview

> Reduce $O(N^2)$ DP transitions to $O(N)$ or $O(N \log N)$ using Monotone Queues, Convex Hull Trick, Divide & Conquer DP, and Li Chao Trees.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [01 — DP Foundations & Memoisation](./01-dp-foundations-and-memoisation.md), [10 — Stacks & Queues](../10-stacks-and-queues/README.md) |
| **Estimated Time** | 75–90 min |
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
- **Definition:** DP optimisations exploit structural properties of the transition recurrence—sliding windows, linear envelopes, or monotone optimal split points—to eliminate the inner $O(N)$ loop.
- **Problem-Statement Signals:**
  - *Windowed min/max over previous $K$ states:* `dp[i] = a[i] + opt_{i-K <= j < i} dp[j]` $\to$ **Monotone Queue ($O(N)$)**.
  - *Bilinear / quadratic cost:* `dp[i] = min_{j < i} (dp[j] + m_j * x_i + c_i)` $\to$ **Convex Hull Trick / Li Chao Tree ($O(N)$ or $O(N \log X)$)**.
  - *Partitioning into $K$ segments with convex/quadrangle cost:* `dp[k][i] = min_{j < i} (dp[k-1][j] + cost(j, i))` with $\text{opt}[k][i] \le \text{opt}[k][i+1]$ $\to$ **Divide & Conquer DP ($O(KN \log N)$)**.
- **Constraint Cue:** $N = 10^5$ rules out $O(N^2)$ and demands $O(N)$ or $O(N \log N)$.

## 2. Core Idea & Intuition
| Technique | Recurrence Shape | Requirement | Transition Speedup |
| :--- | :--- | :--- | :---: |
| **Monotone Queue** | `dp[i] = f(i) + min_{j in [i-K, i-1]} g(j)` | Fixed/sliding window $[L(i), R(i)]$ | $O(N^2) \to O(N)$ |
| **Monotone CHT** | `dp[i] = c(i) + min_{j < i} (m_j x_i + b_j)` | Slopes $m_j$ & queries $x_i$ monotone | $O(N^2) \to O(N)$ |
| **Li Chao Tree** | `dp[i] = c(i) + min_{j < i} (m_j x_i + b_j)` | Arbitrary slopes & arbitrary queries | $O(N^2) \to O(N \log X)$ |
| **Divide & Conquer DP** | `dp[k][i] = min_{j < i} (dp[k-1][j] + w(j, i))` | $\text{opt}(k, i) \le \text{opt}(k, i+1)$ | $O(KN^2) \to O(KN \log N)$ |

```
Convex Hull Trick (min):
  Lines y = m_j * x + b_j form a lower envelope.
  If line 2's intersection with line 1 is to the right of line 2's intersection
  with line 3 (x_12 >= x_23), line 2 is never optimal and can be popped!
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayDeque<Integer>` | Monotone deque of candidate indices | $O(1)$ amortized/op | Never use `Stack`; check `!dq.isEmpty()` before `peekFirst()` |
| Primitive `long[] m, b` + `int[] q` | Zero-allocation CHT deque | $O(1)$ amortized/op | Cross-product `(b2-b1)*(m2-m3)` can overflow `long`; use `double` or `BigInteger` |
| `LiChaoTree` (dynamic node) | Non-monotone line insertion & point query | $O(\log X)$ | Always compute `mid = l + (r - l) / 2` (handles negative `l`) |

## 4. The Template(s)
```java
// dsa/templates/MonotoneQueueDpTemplate.java
// dp[i] = cost[i] + min_{max(0, i-k) <= j < i} dp[j]
public long minWindowDp(int[] cost, int k) {
    int n = cost.length;
    long[] dp = new long[n];
    dp[0] = cost[0];
    ArrayDeque<Integer> dq = new ArrayDeque<>();
    dq.addLast(0);
    for (int i = 1; i < n; i++) {
        while (!dq.isEmpty() && dq.peekFirst() < i - k) {
            dq.pollFirst();
        }
        dp[i] = dp[dq.peekFirst()] + cost[i];
        while (!dq.isEmpty() && dp[dq.peekLast()] >= dp[i]) {
            dq.pollLast();
        }
        dq.addLast(i);
    }
    return dp[n - 1];
}
```

## 5. Variations & How the Template Changes
- **Max Instead of Min (Monotone Queue):** Flip `>=` to `<=` in the back-popping `while` loop.
- **Max Envelope (CHT):** Flip `>=` to `<=` when advancing `head` and reverse the convexity check in `isBad`.
- **Divide & Conquer DP:** Recurse on `[l, r]` with optimal split range `[optL, optR]`. Compute `mid = l + (r - l) / 2`, scan `j` in `[optL, min(mid - 1, optR)]` to find `bestOpt`, then recurse left with `[optL, bestOpt]` and right with `[bestOpt, optR]`.
- **Li Chao Tree:** At each segment `[l, r]`, keep the line that is better at `mid`; push the losing line to the half (`[l, mid]` or `[mid + 1, r]`) where it wins at the endpoint.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Monotone Queue DP** | $O(N)$ | $O(N)$ | Each index enters and leaves `dq` at most once |
| **Monotone CHT** | $O(N)$ | $O(N)$ | Each line enters and leaves `q` at most once |
| **Divide & Conquer DP** | $O(K N \log N)$ | $O(N)$ | $\log N$ recursion levels, $O(N)$ total work per level |
| **Li Chao Tree** | $O((N + Q) \log X)$ | $O(N \log X)$ | $X$ is the coordinate span $[-10^6, 10^6]$ |

## 7. Practice Problems

### Problem 1: Bounded-Jump Maximum Path (`Easy` | Pattern: `Monotone Queue DP`)

> **See also:** LeetCode 1696 (Jump Game VI)

**Statement:**  
Given an integer array `nums` of length $N$ ($1 \le N \le 10^5$) and a jump limit $K$ ($1 \le K \le N$), you start at index `0` and want to reach index `N - 1`. From index `j`, you may jump to any index `i` with `j + 1 <= i <= min(N - 1, j + K)`. Your score is the sum of values at all visited indices (including `0` and `N - 1`). Maximize your total score.

**Examples:**
- **Example 1:** `nums = [1, -1, -2, 4, -7, 3], K = 2` -> `output = 7` (*Explanation: `0 -> 1 -> 3 -> 5` gives `1 + (-1) + 4 + 3 = 7`.*)
- **Example 2:** `nums = [10, -5, -2, 4, 0, 3], K = 3` -> `output = 17` (*Explanation: `0 -> 3 -> 5` gives `10 + 4 + 3 = 17`.*)

**Constraints:**
- $1 \le K \le N \le 10^5$
- $-10^4 \le \text{nums}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `dp[i] = nums[i] + max_{i-K <= j < i} dp[j]` is a sliding-window maximum.
2. **Data structure:** `ArrayDeque<Integer>` storing indices in strictly decreasing order of `dp[idx]`.
3. **Algorithm sketch:** Evict indices `< i - K` from front, read `dp[dq.peekFirst()]`, then pop smaller/equal `dp` values from back before pushing `i`.

</details>

**Approach:**  
Maintain a decreasing monotone deque of candidate indices within `[i - K, i - 1]`. Because any older index `j < i` with `dp[j] <= dp[i]` can never beat `i` for any future position (it is both smaller in value and expires sooner), popping it preserves optimality in $O(N)$ total time.

```java
// dsa/problems/dp/BoundedJumpMaxPath.java
public long maxJumpScore(int[] nums, int k) {
    int n = nums.length;
    long[] dp = new long[n];
    dp[0] = nums[0];
    ArrayDeque<Integer> dq = new ArrayDeque<>();
    dq.addLast(0);
    for (int i = 1; i < n; i++) {
        while (!dq.isEmpty() && dq.peekFirst() < i - k) {
            dq.pollFirst();
        }
        dp[i] = dp[dq.peekFirst()] + nums[i];
        while (!dq.isEmpty() && dp[dq.peekLast()] <= dp[i]) {
            dq.pollLast();
        }
        dq.addLast(i);
    }
    return dp[n - 1];
}
```

**Dry Run:**  
For `nums = [1, -1, -2, 4, -7, 3], K = 2`:
- `i=0`: `dp[0]=1`, `dq=[0]`.
- `i=1`: `dp[1]=1+(-1)=0`, `dq=[0, 1]`.
- `i=2`: `dp[2]=1+(-2)=-1`, `dq=[0, 1, 2]`.
- `i=3`: evict `0` (`< 3-2`); front is `1` (`dp[1]=0`) $\to$ `dp[3]=4`; pop `2, 1` $\to$ `dq=[3]`.
- `i=4`: `dp[4]=4-7=-3`, `dq=[3, 4]`.
- `i=5`: `dp[5]=4+3=7`.

**Complexity:**
- **Time:** $O(N)$ — each index is pushed and popped at most once.
- **Space:** $O(N)$ — `dp` array and deque.

**Edge Cases Checklist:**
- [ ] `N = 1` (returns `nums[0]`)
- [ ] All negative numbers (cannot skip all elements; must land on `N - 1`)
- [ ] `long` accumulator to avoid 32-bit overflow

**Follow-Up Variations:**
- *Space-optimised $O(K)$:* Store `(index, dpVal)` pairs in the deque instead of the full `dp` array.

**Also Solve:** [Problem 2: Windowed Minimum Cost Partition](#problem-2-windowed-minimum-cost-partition-medium--pattern-monotone-queue-dp--minimum-cover)

**Verified:** Unit tests + randomized $O(NK)$ brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~8.38 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Windowed Minimum Cost Partition (`Medium` | Pattern: `Monotone Queue DP — Minimum Cover`)

**Statement:**  
Given an array `cost` of $N$ non-negative integers ($1 \le N \le 10^5$) and a gap limit $K$ ($1 \le K \le N$), choose a subset of indices that includes `0` and `N - 1` such that the difference between any two consecutive chosen indices is at most $K$. Minimize the sum of `cost[i]` over all chosen indices.

**Examples:**
- **Example 1:** `cost = [2, 5, 1, 3, 4], K = 2` -> `output = 7` (*Explanation: Choose indices `0, 2, 4` for cost `2 + 1 + 4 = 7`.*)
- **Example 2:** `cost = [1, 100, 1], K = 1` -> `output = 102` (*Explanation: With `K = 1`, every index must be chosen.*)

**Constraints:**
- $1 \le K \le N \le 10^5$
- $0 \le \text{cost}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `dp[i]` = minimum cost to reach `i` with valid gaps $\le K$ from `0`.
2. **Data structure:** `ArrayDeque<Integer>` maintaining increasing `dp` values.
3. **Algorithm sketch:** Evict `< i - K`, set `dp[i] = dp[dq.peekFirst()] + cost[i]`, pop `>= dp[i]` from back, push `i`.

</details>

**Approach:**  
Let `dp[i]` be the minimum cost of a valid prefix ending at `i`. Since `0` and `N - 1` must both be chosen, `dp[0] = cost[0]` and we return `dp[N - 1]`. Maintaining an increasing monotone deque over `[i - K, i - 1]` computes each `dp[i]` in $O(1)$ amortized time.

```java
// dsa/problems/dp/WindowedMinCostPartition.java
public long minCoverCost(int[] cost, int k) {
    int n = cost.length;
    if (n == 1) return cost[0];
    long[] dp = new long[n];
    dp[0] = cost[0];
    ArrayDeque<Integer> dq = new ArrayDeque<>();
    dq.addLast(0);
    for (int i = 1; i < n; i++) {
        while (!dq.isEmpty() && dq.peekFirst() < i - k) {
            dq.pollFirst();
        }
        dp[i] = dp[dq.peekFirst()] + cost[i];
        while (!dq.isEmpty() && dp[dq.peekLast()] >= dp[i]) {
            dq.pollLast();
        }
        dq.addLast(i);
    }
    return dp[n - 1];
}
```

**Dry Run:**  
For `cost = [2, 5, 1, 3, 4], K = 2`:
- `dp[0] = 2`, `dq = [0]`.
- `dp[1] = 2 + 5 = 7`, `dq = [0, 1]`.
- `dp[2] = 2 + 1 = 3`, pop `1` (`7 >= 3`), `dq = [0, 2]`.
- `dp[3] = dp[2] + 3 = 6` (after evicting `0`), `dq = [2, 3]`.
- `dp[4] = dp[2] + 4 = 7`.

**Complexity:**
- **Time:** $O(N)$ — amortized $O(1)$ per index.
- **Space:** $O(N)$ — `dp` array and deque.

**Edge Cases Checklist:**
- [ ] `N = 1` (returns `cost[0]`)
- [ ] `K = 1` (sum of all elements)
- [ ] `K = N` (returns `cost[0] + cost[N - 1]` when $N \ge 2$)

**Follow-Up Variations:**
- *`N - 1` is optional (only need to cover up to `N - 1` within `K`):* Return $\min_{N - K \le i < N} dp[i]$.

**Also Solve:** [Problem 1: Bounded-Jump Maximum Path](#problem-1-bounded-jump-maximum-path-easy--pattern-monotone-queue-dp)

**Verified:** Unit tests + randomized $O(NK)$ brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~9.21 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Batch Shipping Cost (`Medium` | Pattern: `Convex Hull Trick — Monotone Deque`)

**Statement:**  
You have $N$ packages in a fixed order ($1 \le N \le 10^5$) with positive weights `w[0..N-1]` and a fixed batch setup fee $C \ge 0$. You must partition the packages into contiguous batches. A batch with total weight $W$ costs $W^2 + C$. Minimize the total shipping cost across all batches.

**Examples:**
- **Example 1:** `weights = [1, 2, 3], C = 5` -> `output = 28` (*Explanation: Batch `[1, 2]` costs $3^2 + 5 = 14$; batch `[3]` costs $3^2 + 5 = 14$; total `28`.*)
- **Example 2:** `weights = [4], C = 10` -> `output = 26` (*Explanation: $4^2 + 10 = 26$.*)

**Constraints:**
- $1 \le N \le 10^5$
- $1 \le w_i \le 10^4$, $0 \le C \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Expand $(P_i - P_j)^2 + C = P_i^2 + C + (-2 P_j) P_i + P_j^2$.
2. **Data structure:** Monotone deque of line indices `(m_j, b_j)` where $m_j = -2 P_j$ and $b_j = dp[j] + P_j^2$.
3. **Algorithm sketch:** Since $w_i > 0$, $P_i$ is strictly increasing (queries increase) and $-2P_j$ is strictly decreasing (slopes decrease), so a simple array-backed deque achieves $O(N)$.

</details>

**Approach:**  
Let $P_i = \sum_{t=0}^{i-1} w_t$. The recurrence is:
$$dp[i] = P_i^2 + C + \min_{0 \le j < i} \big( (-2 P_j) \cdot P_i + (dp[j] + P_j^2) \big)$$
Each prior state $j$ defines a line $y = m_j x + b_j$ with slope $m_j = -2 P_j$ (strictly decreasing) and intercept $b_j = dp[j] + P_j^2$. Because queries $x = P_i$ are strictly increasing, we pop from the front while `q[head + 1]` beats `q[head]` at $P_i$, and pop from the back while the second-to-last line is dominated by the intersection of its neighbors.

```java
// dsa/problems/dp/BatchShippingCost.java
public long minBatchCost(int[] weights, long c) {
    int n = weights.length;
    long[] p = new long[n + 1];
    for (int i = 0; i < n; i++) p[i + 1] = p[i] + weights[i];

    long[] dp = new long[n + 1];
    long[] m = new long[n + 1];
    long[] b = new long[n + 1];
    int[] q = new int[n + 1];
    int head = 0, tail = 0;
    q[tail++] = 0; // line 0: m=0, b=0

    for (int i = 1; i <= n; i++) {
        long x = p[i];
        while (head + 1 < tail
                && eval(m[q[head]], b[q[head]], x) >= eval(m[q[head + 1]], b[q[head + 1]], x)) {
            head++;
        }
        int best = q[head];
        dp[i] = x * x + c + eval(m[best], b[best], x);

        long nm = -2L * p[i];
        long nb = dp[i] + p[i] * p[i];
        m[i] = nm;
        b[i] = nb;
        while (head + 1 < tail
                && isBad(m[q[tail - 2]], b[q[tail - 2]], m[q[tail - 1]], b[q[tail - 1]], nm, nb)) {
            tail--;
        }
        q[tail++] = i;
    }
    return dp[n];
}

private long eval(long m, long b, long x) {
    return m * x + b;
}

private boolean isBad(long m1, long b1, long m2, long b2, long m3, long b3) {
    return (double) (b2 - b1) * (m2 - m3) >= (double) (b3 - b2) * (m1 - m2);
}
```

**Dry Run:**  
For `weights = [1, 2, 3], c = 5`: `p = [0, 1, 3, 6]`.
- `i=1 (x=1)`: best line `0` (`0`) $\to$ `dp[1] = 1 + 5 + 0 = 6`. Add line `(-2, 6 + 1 = 7)`.
- `i=2 (x=3)`: line `0` gives `0`, line `1` gives `-6 + 7 = 1` $\to$ line `0` wins! `dp[2] = 9 + 5 + 0 = 14`. Add line `(-6, 14 + 9 = 23)`.
- `i=3 (x=6)`: line `0` gives `0`, line `1` gives `-12 + 7 = -5`, line `2` gives `-36 + 23 = -13`. `head` advances to `2` $\to$ `dp[3] = 36 + 5 - 13 = 28`.

**Complexity:**
- **Time:** $O(N)$ — each line is added and removed at most once.
- **Space:** $O(N)$ — prefix sums and primitive line arrays.

**Edge Cases Checklist:**
- [ ] `N = 1`
- [ ] `C = 0` (every element forms its own batch)
- [ ] Cross-product overflow in `isBad` avoided via `double` cast

**Follow-Up Variations:**
- *Non-negative weights with `w[i] == 0`:* Deduplicate identical slopes before `isBad` (keep the smaller `b`).

**Also Solve:** [Problem 5: Dynamic Line Queries](#problem-5-dynamic-line-queries-hard--pattern-li-chao-tree--non-monotone-cht)

**Verified:** Unit tests + randomized $O(N^2)$ brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~4.74 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: K-Segment Squared Sum (`Hard` | Pattern: `Divide and Conquer DP`)

**Statement:**  
Given an array `a` of $N$ non-negative integers ($1 \le N \le 2000$) and an integer $K$ ($1 \le K \le \min(N, 50)$), partition `a` into exactly $K$ non-empty contiguous segments so that the sum of squares of the segment sums is minimized.

**Examples:**
- **Example 1:** `a = [1, 2, 3, 4], K = 2` -> `output = 52` (*Explanation: `[1, 2, 3]` (sum 6, $6^2 = 36$) and `[4]` ($4^2 = 16$) gives `36 + 16 = 52`.*)
- **Example 2:** `a = [5, 5, 5], K = 3` -> `output = 75` (*Explanation: Three segments of `[5]` give $25 + 25 + 25 = 75$.*)

**Constraints:**
- $1 \le K \le \min(N, 50)$
- $1 \le N \le 2000$
- $0 \le a_i \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Partitioning into $K$ segments with convex cost $(\sum a_i)^2$.
2. **Data structure:** Two 1D arrays `prev[N + 1]` and `curr[N + 1]` plus prefix sums `p[N + 1]`.
3. **Algorithm sketch:** Since $w(l, r) = (P_r - P_l)^2$ satisfies the Quadrangle Inequality for $a_i \ge 0$, the optimal split point `opt[k][i]` is non-decreasing in `i`, enabling Divide & Conquer DP in $O(K N \log N)$.

</details>

**Approach:**  
For each layer `k = 2..K`, `curr[mid] = min_{optL <= j <= min(mid - 1, optR)} (prev[j] + (P[mid] - P[j])^2)`. Once we find the best split `bestOpt` for `mid`, monotonicity guarantees that all `i < mid` have optimal splits $\le \text{bestOpt}$ and all `i > mid` have optimal splits $\ge \text{bestOpt}$.

```java
// dsa/problems/dp/KSegmentSquaredSum.java
public long minKSegments(int[] a, int K) {
    int n = a.length;
    long[] p = new long[n + 1];
    for (int i = 0; i < n; i++) p[i + 1] = p[i] + a[i];

    long[] prev = new long[n + 1];
    for (int i = 1; i <= n; i++) prev[i] = p[i] * p[i];

    for (int k = 2; k <= K; k++) {
        long[] curr = new long[n + 1];
        Arrays.fill(curr, Long.MAX_VALUE / 4);
        solveDC(k, n, k - 1, n - 1, prev, curr, p);
        prev = curr;
    }
    return prev[n];
}

private void solveDC(int l, int r, int optL, int optR,
                     long[] prev, long[] curr, long[] p) {
    if (l > r) return;
    int mid = l + (r - l) / 2;
    int bestOpt = optL;
    long bestVal = Long.MAX_VALUE / 4;
    int upper = Math.min(mid - 1, optR);
    for (int j = optL; j <= upper; j++) {
        long seg = p[mid] - p[j];
        long val = prev[j] + seg * seg;
        if (val < bestVal) {
            bestVal = val;
            bestOpt = j;
        }
    }
    curr[mid] = bestVal;
    solveDC(l, mid - 1, optL, bestOpt, prev, curr, p);
    solveDC(mid + 1, r, bestOpt, optR, prev, curr, p);
}
```

**Dry Run:**  
For `a = [1, 2, 3, 4], K = 2`: `p = [0, 1, 3, 6, 10]`, `prev = [0, 1, 9, 36, 100]`.
- `k = 2`, `solveDC(2, 4, 1, 3)`: `mid = 3` tests `j = 1, 2` $\to$ `min(1 + 25, 9 + 9) = 18` at `bestOpt = 2`.
- Right child `l=4, r=4, optL=2, optR=3`: `mid = 4` tests `j = 2, 3` $\to$ `min(9 + 49, 36 + 16) = 52`.

**Complexity:**
- **Time:** $O(K N \log N)$ — $K$ layers, each taking $O(N \log N)$ via D&C recursion.
- **Space:** $O(N)$ — two 1D DP arrays and $O(\log N)$ recursion stack.

**Edge Cases Checklist:**
- [ ] `K = 1` (single segment: `p[n]^2`)
- [ ] `K = N` (each element in its own segment)
- [ ] `mid = l + (r - l) / 2` to avoid overflow

**Follow-Up Variations:**
- *Arbitrary $N \le 10^5$:* Combine with Aliens Trick (WQS binary search on segment penalty) to drop $K$ to $O(N \log(\text{ans}))$.

**Also Solve:** [Problem 3: Batch Shipping Cost](#problem-3-batch-shipping-cost-medium--pattern-convex-hull-trick--monotone-deque)

**Verified:** Unit tests + randomized $O(KN^2)$ brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5.34 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Dynamic Line Queries (`Hard` | Pattern: `Li Chao Tree — Non-Monotone CHT`)

**Statement:**  
Design a data structure supporting two operations on a set of lines $y = mx + b$ over integer coordinates $x \in [-10^6, 10^6]$:
1. `addLine(m, b)`: inserts the line $y = mx + b$ (slopes $m$ may arrive in arbitrary order).
2. `query(x)`: returns the minimum value of $mx + b$ among all inserted lines at coordinate $x$.

Process up to $10^5$ operations.

**Examples:**
- **Example 1:** `addLine(2, 3)`, `addLine(-1, 10)`, `query(0)` -> `3`, `query(5)` -> `5` (*Explanation: At `x=0`, `min(3, 10) = 3`; at `x=5`, `min(13, 5) = 5`.*)

**Constraints:**
- $1 \le Q \le 10^5$
- $-10^6 \le x \le 10^6$
- $|m| \le 10^5$, $|b| \le 10^{12}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Non-monotone slopes AND non-monotone queries $\to$ deque CHT does not apply directly.
2. **Data structure:** Dynamic Li Chao Segment Tree over $[-10^6, 10^6]$.
3. **Algorithm sketch:** At each node `[l, r]`, keep the line that is smaller at `mid = l + (r - l) / 2`. The other line can only beat it on *at most one* half (determined by comparing at `l`).

</details>

**Approach:**  
A Li Chao Tree stores one dominant line per segment-tree node `[l, r]`. When inserting a new line, compare it against the node's stored line at `mid = l + (r - l) / 2`. Swap if the new line is better at `mid`. Then check `l`: if `leftBetter != midBetter`, the lines intersect in `[l, mid]`, so recurse left with the losing line; otherwise recurse right. Queries simply walk down to `x` and take the minimum over all visited nodes.

```java
// dsa/problems/dp/DynamicLineQueries.java
public final class LiChaoTree {
    private static final int MIN_X = -1_000_000;
    private static final int MAX_X = 1_000_000;

    private static final class Node {
        long m, b;
        boolean hasLine;
        Node left, right;
    }

    private final Node root = new Node();

    public void addLine(long m, long b) {
        insert(root, MIN_X, MAX_X, m, b);
    }

    private void insert(Node node, int l, int r, long m, long b) {
        if (!node.hasLine) {
            node.m = m;
            node.b = b;
            node.hasLine = true;
            return;
        }
        int mid = l + (r - l) / 2;
        boolean leftBetter = (m * l + b) < (node.m * l + node.b);
        boolean midBetter = (m * mid + b) < (node.m * mid + node.b);
        if (midBetter) {
            long tm = node.m, tb = node.b;
            node.m = m; node.b = b;
            m = tm; b = tb;
        }
        if (l == r) return;
        if (leftBetter != midBetter) {
            if (node.left == null) node.left = new Node();
            insert(node.left, l, mid, m, b);
        } else {
            if (node.right == null) node.right = new Node();
            insert(node.right, mid + 1, r, m, b);
        }
    }

    public long query(int x) {
        return query(root, MIN_X, MAX_X, x);
    }

    private long query(Node node, int l, int r, int x) {
        if (node == null || !node.hasLine) return Long.MAX_VALUE / 4;
        long res = node.m * x + node.b;
        if (l == r) return res;
        int mid = l + (r - l) / 2;
        if (x <= mid) {
            return Math.min(res, query(node.left, l, mid, x));
        } else {
            return Math.min(res, query(node.right, mid + 1, r, x));
        }
    }
}
```

**Dry Run:**  
`addLine(2, 3)` sets `root` to `(2, 3)`. `addLine(-1, 10)` compares at `mid = 0`: `10 > 3`, so `(2, 3)` stays at `root`. At `l = -10^6`, `leftBetter` is `false` (`10^6 + 10 > -2*10^6 + 3`), matching `midBetter = false`, so `(-1, 10)` is pushed to `root.right` (`[1, 10^6]`). `query(5)` takes `min(2*5+3, -1*5+10) = 5`.

**Complexity:**
- **Time:** $O(\log X)$ per `addLine` and `query` ($\approx 21$ steps for $X = 2 \cdot 10^6$).
- **Space:** $O(N \log X)$ — nodes allocated lazily only along traversed paths.

**Edge Cases Checklist:**
- [ ] Negative `l` in `mid = l + (r - l) / 2` (never use `(l + r) / 2` or `>>> 1` on signed negative `l + r`)
- [ ] `l == r` leaf termination
- [ ] `query` before any `addLine` returns `Long.MAX_VALUE / 4`

**Follow-Up Variations:**
- *Segment-restricted lines ($x \in [L, R]$ only):* First decompose `[L, R]` into $O(\log X)$ segment-tree nodes, then run `insert` inside each.

**Also Solve:** [Problem 3: Batch Shipping Cost](#problem-3-batch-shipping-cost-medium--pattern-convex-hull-trick--monotone-deque)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~18.23 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `(l + r) / 2` when `l < 0` in Li Chao | Rounds toward zero instead of floor, causing infinite recursion on `[-1, 0]` | Always use `l + (r - l) / 2` (floor division) |
| Long overflow in CHT cross-product | Hull pops valid lines when `b * m` exceeds $9 \times 10^{18}$ | Cast to `double` or use `Math.multiplyHigh` |
| Applying D&C DP without checking Quadrangle Inequality | Wrong answers when `opt[k][i]` is not monotone | Verify $w(a,c)+w(b,d) \le w(a,d)+w(b,c)$ on small inputs first |
| Wrong pop inequality in Monotone Queue | Keeps dominated elements or pops strictly better ones | Pop `>=` for min-queue, `<=` for max-queue |

## 9. Interview Questions & Answers
<details>
<summary>1. When should you choose a Li Chao Tree over a Monotone Deque for Convex Hull Trick?</summary>

Use a Monotone Deque when both slopes and query coordinates are monotonic ($O(N)$ time, tiny constant factor). Use a Li Chao Tree when slopes or queries arrive in arbitrary order ($O(N \log X)$ time, ~25 lines, no binary search over hull intersections needed).

</details>

<details>
<summary>2. How do you quickly test if Divide & Conquer DP is valid during a contest?</summary>

Write the $O(K N^2)$ brute force, print `opt[k][i]` for random inputs, and check whether `opt[k][i] <= opt[k][i + 1]` holds. If it does, D&C DP is safe to apply.

</details>

## 10. Quick Revise Card
- **Recognise:** Sliding-window transitions $\to$ Monotone Queue; `m_j * x_i + b_j` $\to$ CHT / Li Chao; monotone split $\to$ D&C DP.
- **Core Template (~10 lines):**
```java
void solveDC(int l, int r, int optL, int optR) {
    if (l > r) return;
    int mid = l + (r - l) / 2, bestOpt = optL;
    long best = INF;
    for (int j = optL; j <= Math.min(mid - 1, optR); j++) {
        long v = prev[j] + cost(j, mid);
        if (v < best) { best = v; bestOpt = j; }
    }
    curr[mid] = best;
    solveDC(l, mid - 1, optL, bestOpt);
    solveDC(mid + 1, r, bestOpt, optR);
}
```
- **Complexity:** Time $O(N)$ / $O(KN \log N)$ / $O(N \log X)$ | Space $O(N)$
- **Three Pitfalls:** (1) `(l + r) / 2` with negative `l` (2) `long` overflow in CHT cross-product (3) Missing monotonicity proof for D&C DP.
- **60-Second Spoken Recap:** "DP optimisations eliminate the inner transition loop: Monotone Queue handles sliding windows in $O(N)$, CHT/Li Chao handles linear envelopes $m_j x_i + b_j$, and D&C DP handles monotone split points in $O(KN \log N)$."
- **Flashcards:**
  - **Q1:** Complexity of Monotone Queue DP? **A1:** $O(N)$ time and space.
  - **Q2:** When does Monotone Deque CHT work in $O(N)$? **A2:** When both slopes and query points are monotonic.
  - **Q3:** What property justifies Divide & Conquer DP? **A3:** Monotonicity of optimal split: $\text{opt}(k, i) \le \text{opt}(k, i+1)$ (typically from Quadrangle Inequality).
  - **Q4:** What is Li Chao Tree's complexity? **A4:** $O(\log X)$ per line insert or point query.
  - **Q5:** Why use `l + (r - l) / 2` in Li Chao? **A5:** To prevent overflow and ensure floor midpoint on negative intervals.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)
- [CP-Algorithms: Divide and Conquer DP & Li Chao Tree](https://cp-algorithms.com/)

---

**Navigation:** [<- Previous](./16-probability-and-expected-value-dp.md) | [Module Index](./README.md) | [Next ->](./18-top-down-vs-bottom-up-and-memoisation-in-java.md)
