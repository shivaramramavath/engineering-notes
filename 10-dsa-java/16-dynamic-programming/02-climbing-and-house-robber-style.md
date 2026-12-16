# 02: Climbing and House Robber Style

> Non-adjacent selection and step-cost DP boil down to one decision at index `i`: skip `i` (keep `dp[i - 1]`) or take `i` and jump back past the forbidden conflict zone (`nums[i] + dp[i - k - 1]`).

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [01: 1D DP and Fibonacci-Style](./01-1d-dp-and-fibonacci-style.md) |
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
- **Definition:** This family covers 1D decision DPs where you either (a) pay a cost to advance by `1` or `2` steps (Climbing Stairs style), or (b) choose elements for maximum reward while respecting an adjacency or cooldown constraint (House Robber style).
- **Problem-Statement Signals:**
  - *Adjacency conflict:* "No two adjacent elements", "cannot pick `x - 1` and `x + 1`", "cooldown of $k$ days".
  - *Step-cost traversal:* "Start at 0 or 1, step +1 or +2, minimize total cost".
  - *Circular wrap-around:* "First and last elements are also neighbors".

## 2. Core Idea & Intuition
At each index `i`, you face a binary choice:

```
             [ Index i ]
              /       \
       Skip i           Take i
         |                |
     dp[i - 1]     nums[i] + dp[i - 2]
```

Taking `nums[i]` forbids `i - 1`, so the best prefix you can combine it with is `dp[i - 2]`. Since `dp[i]` only reads `dp[i - 1]` and `dp[i - 2]`, two `long` variables (`prev2`, `prev1`) suffice.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `long prev2, prev1` | Rolling `dp[i-2]` and `dp[i-1]` | $O(1)$ space | Use `long` to prevent sum overflow |
| `long[] sum` (bucketed) | Aggregate `x * freq[x]` for value-domain DP | $O(V)$ space | Check `maxVal` constraint before allocating |
| `long[] dp` | Needed when cooldown $k > 1$ is variable | $O(N)$ space | Guard `i - k - 1 >= 0` |

## 4. The Template(s)
```java
// dsa/templates/HouseRobberTemplate.java
public long robRange(int[] nums, int left, int right) {
    long prev2 = 0;
    long prev1 = 0;
    for (int i = left; i <= right; i++) {
        long cur = Math.max(prev1, prev2 + nums[i]);
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
```

## 5. Variations & How the Template Changes
- **Circular Array:** Elements `0` and `n - 1` cannot both be chosen. Run the linear template twice—on `[0, n - 2]` and `[1, n - 1]`—and take the maximum (with a special check for `n == 1`).
- **Value-Domain Bucketing:** When picking value `x` bans `x - 1` and `x + 1`, sum all occurrences of each value into `bucket[x]` and run House Robber over `0..maxVal`.
- **General Cooldown $k$:** Replace `prev2` with `dp[i - k - 1]` using a `long[n]` array.

## 6. Complexity Analysis
| Variant | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Linear / Circular** | $O(N)$ | $O(1)$ | Two passes for circular |
| **Value-Bucketed** | $O(N + V)$ | $O(V)$ | $V = \max(\text{nums})$ |
| **Variable Cooldown $k$** | $O(N)$ | $O(N)$ | Can compress to $O(k)$ with ring buffer |

---

## 7. Practice Problems

### Problem 1: Min-Cost Staircase Ascent (`Easy` | Pattern: `Min-Cost Climbing DP`)

> **See also:** LeetCode 746 (Min Cost Climbing Stairs)

**Statement:**  
You are given an integer array `cost` of length $n$, where `cost[i]` is the fee to step on stair `i`. Once you pay `cost[i]`, you may climb `1` or `2` steps. You can start at either stair `0` or stair `1` for free. Return the minimum total cost to reach the top (just past index `n - 1`).

**Examples:**
- **Example 1:** `cost = [10, 15, 20]` -> `15` (*Explanation: Start at index `1`, pay `15`, and climb 2 steps to the top.*)
- **Example 2:** `cost = [1, 100, 1, 1, 1, 100, 1, 1, 100, 1]` -> `6` (*Explanation: Step on indices `0, 2, 4, 6, 7, 9`.*)

**Constraints:**
- $2 \le n \le 10^5$
- $0 \le \text{cost}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** To reach position `i` (`0 <= i <= n`), you must come from `i - 1` (paying `cost[i - 1]`) or `i - 2` (paying `cost[i - 2]`).
2. **Data structure:** Two rolling `int` variables `prev2 = 0`, `prev1 = 0`.
3. **Algorithm sketch:** Loop `i = 2..n` and set `cur = Math.min(prev1 + cost[i - 1], prev2 + cost[i - 2])`.

</details>

**Approach:**  
Let `dp[i]` be the minimum cost to reach stair `i` (before paying `cost[i]`). Since you can start at `0` or `1` without cost, `dp[0] = 0` and `dp[1] = 0`. For `i = 2..n`, `dp[i] = min(dp[i - 1] + cost[i - 1], dp[i - 2] + cost[i - 2])`. The answer is `dp[n]`.

```java
// dsa/problems/dp/MinCostStaircase.java
public int minCostStaircase(int[] cost) {
    int prev2 = 0;
    int prev1 = 0;
    for (int i = 2; i <= cost.length; i++) {
        int cur = Math.min(prev1 + cost[i - 1], prev2 + cost[i - 2]);
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
```

**Dry Run:**  
`cost = [10, 15, 20]`:
- Init: `prev2 = 0, prev1 = 0`
- `i = 2`: `cur = min(0 + 15, 0 + 10) = 10` -> `prev2 = 0, prev1 = 10`
- `i = 3`: `cur = min(10 + 20, 0 + 15) = 15` -> `prev2 = 10, prev1 = 15`
Return `15`.

**Complexity:**
- **Time:** $O(n)$ — single loop.
- **Space:** $O(1)$ — two `int` variables.

**Edge Cases Checklist:**
- [ ] `n = 2` (`min(cost[0], cost[1])`)
- [ ] All zeros

**Follow-Up Variations:**
- *Allow steps up to $k$:* Use a `dp[n + 1]` array with a monotonic deque for $O(n)$ time.

**Also Solve:** [Note 00: Toll Booth Jump](./00-dp-thinking-framework.md#problem-2-toll-booth-jump-easy--pattern-prefix-state-1d-dp)

**Verified:** Unit tests (1 case) + randomized recursive brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.98 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Non-Adjacent Loot Collection (`Easy` | Pattern: `Linear Non-Adjacent Maximization`)

> **See also:** LeetCode 198 (House Robber)

**Statement:**  
Given an array `loot` of $n$ non-negative integers representing the value at each vault along a street, return the maximum total value you can collect without opening two adjacent vaults.

**Examples:**
- **Example 1:** `loot = [2, 7, 9, 3, 1]` -> `12` (*Explanation: Pick `2 + 9 + 1 = 12`.*)
- **Example 2:** `loot = [1, 2, 3, 1]` -> `4` (*Explanation: Pick `1 + 3 = 4`.*)

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{loot}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** At vault `i`, either skip it (best is `dp[i - 1]`) or take it (best is `loot[i] + dp[i - 2]`).
2. **Data structure:** Two `long` variables `prev2 = 0`, `prev1 = 0`.
3. **Algorithm sketch:** Update `cur = Math.max(prev1, prev2 + val)` for each element.

</details>

**Approach:**  
Maintain `prev1` (best up to previous index) and `prev2` (best up to two indices back). Each step computes `Math.max(prev1, prev2 + val)` in $O(1)$ time and space.

```java
// dsa/problems/dp/MaxNonAdjacentLoot.java
public long maxNonAdjacentLoot(int[] loot) {
    long prev2 = 0;
    long prev1 = 0;
    for (int val : loot) {
        long cur = Math.max(prev1, prev2 + val);
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
```

**Dry Run:**  
`loot = [2, 7, 9, 3, 1]`:
- `2`: `cur = max(0, 0+2) = 2` (`prev2=0, prev1=2`)
- `7`: `cur = max(2, 0+7) = 7` (`prev2=2, prev1=7`)
- `9`: `cur = max(7, 2+9) = 11` (`prev2=7, prev1=11`)
- `3`: `cur = max(11, 7+3) = 11` (`prev2=11, prev1=11`)
- `1`: `cur = max(11, 11+1) = 12`
Return `12`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — two `long` variables.

**Edge Cases Checklist:**
- [ ] $n = 1$
- [ ] All zeros
- [ ] Large values requiring `long`

**Follow-Up Variations:**
- *Negative values allowed:* Same recurrence works if empty selection (`0`) is allowed, since `prev2 = 0, prev1 = 0` floors the answer at `0`.

**Also Solve:** [Problem 3: Circular Ring Watchtower Selection](#problem-3-circular-ring-watchtower-selection-medium--pattern-circular-non-adjacent-dp)

**Verified:** Unit tests (1 case) + randomized recursive brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.44 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Circular Ring Watchtower Selection (`Medium` | Pattern: `Circular Non-Adjacent DP`)

> **See also:** LeetCode 213 (House Robber II)

**Statement:**  
Watchtowers are arranged in a **circle**, so `nums[0]` and `nums[n - 1]` are adjacent. Given non-negative integers `nums[0..n-1]`, return the maximum sum of selected watchtowers such that no two adjacent watchtowers are chosen.

**Examples:**
- **Example 1:** `nums = [2, 3, 2]` -> `3` (*Explanation: Cannot pick both index `0` and `2`, so the best is index `1` (`3`).*)
- **Example 2:** `nums = [5]` -> `5` (*Explanation: Single watchtower can be picked.*)

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** In any valid circular selection (for `n >= 2`), you cannot pick *both* `0` and `n - 1`.
2. **Data structure:** Reuse the linear `robRange(nums, l, r)` helper twice.
3. **Algorithm sketch:** Return `Math.max(robRange(nums, 0, n - 2), robRange(nums, 1, n - 1))`, with `n == 1` handled separately.

</details>

**Approach:**  
Since index `0` and `n - 1` cannot both be chosen when $n \ge 2$, any valid subset lies entirely inside `[0, n - 2]` (excluding `n - 1`) or entirely inside `[1, n - 1]` (excluding `0`). Both subproblems are linear and solved by `robRange`.

```java
// dsa/problems/dp/CircularWatchtower.java
public long maxCircularSelection(int[] nums) {
    int n = nums.length;
    if (n == 0) return 0;
    if (n == 1) return nums[0];
    return Math.max(robRange(nums, 0, n - 2), robRange(nums, 1, n - 1));
}

private long robRange(int[] nums, int l, int r) {
    long prev2 = 0, prev1 = 0;
    for (int i = l; i <= r; i++) {
        long cur = Math.max(prev1, prev2 + nums[i]);
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
```

**Dry Run:**  
`nums = [2, 3, 2]`:
- `robRange(0, 1)` on `[2, 3]` -> `3`
- `robRange(1, 2)` on `[3, 2]` -> `3`
Return `max(3, 3) = 3`.

**Complexity:**
- **Time:** $O(n)$ — two linear passes.
- **Space:** $O(1)$ — constant extra space.

**Edge Cases Checklist:**
- [ ] `n = 1` (if not handled, `[0, -1]` and `[1, 0]` would both return `0`)
- [ ] `n = 2` (`max(nums[0], nums[1])`)

**Follow-Up Variations:**
- *Circular array with at most $k$ chosen:* Requires 2D DP on `[0, n-2]` and `[1, n-1]` tracking count `j = 0..k`.

**Also Solve:** [Problem 4: Delete and Earn Points](#problem-4-delete-and-earn-points-medium--pattern-value-bucketed-house-robber)

**Verified:** Unit tests (2 cases) + randomized bitmask brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.12 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Delete and Earn Points (`Medium` | Pattern: `Value-Bucketed House Robber`)

> **See also:** LeetCode 740 (Delete and Earn)

**Statement:**  
Given an array `nums` of $n$ positive integers, you may repeatedly pick any element `x` from `nums` to earn `x` points, which also deletes every occurrence of `x - 1` and `x + 1` from `nums`. Return the maximum points you can earn.

**Examples:**
- **Example 1:** `nums = [2, 2, 3, 3, 3, 4]` -> `9` (*Explanation: Pick `3` three times (`3 * 3 = 9`), deleting all `2`s and `4`s.*)
- **Example 2:** `nums = [3, 4, 2]` -> `6` (*Explanation: Pick `4` (`+4`, deletes `3`) then `2` (`+2`).*)

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le \text{nums}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** If you pick `x` once, you should take *all* copies of `x` because `x - 1` and `x + 1` are already deleted.
2. **Data structure:** A value-sum array `long[] sum = new long[maxVal + 1]` where `sum[x]` is the total points from all copies of `x`.
3. **Algorithm sketch:** Run linear House Robber on `sum[0..maxVal]`.

</details>

**Approach:**  
Group identical values together: taking one copy of `x` pays the deletion penalty for `x - 1` and `x + 1`, so taking all remaining copies of `x` is free. Build `sum[x] += x` for all `x` in `nums`, then run rolling House Robber over `0..maxVal`.

```java
// dsa/problems/dp/DeleteAndEarn.java
public long deleteAndEarn(int[] nums) {
    int maxVal = 0;
    for (int x : nums) {
        maxVal = Math.max(maxVal, x);
    }
    long[] sum = new long[maxVal + 1];
    for (int x : nums) {
        sum[x] += x;
    }

    long prev2 = 0, prev1 = 0;
    for (int v = 0; v <= maxVal; v++) {
        long cur = Math.max(prev1, prev2 + sum[v]);
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
```

**Dry Run:**  
`nums = [2, 2, 3, 3, 3, 4]`:
- `sum = [0, 0, 4, 9, 4]`
- `v = 2`: `cur = max(0, 0 + 4) = 4`
- `v = 3`: `cur = max(4, 0 + 9) = 9`
- `v = 4`: `cur = max(9, 4 + 4) = 9`
Return `9`.

**Complexity:**
- **Time:** $O(n + V)$ where $V = \max(\text{nums})$.
- **Space:** $O(V)$ for the `sum` bucket array.

**Edge Cases Checklist:**
- [ ] `nums[i]` up to $10^4$ repeated $10^5$ times (`sum[v]` needs `long`)
- [ ] Sparse values if `V` were large (would sort unique keys instead)

**Follow-Up Variations:**
- *If $\text{nums}[i] \le 10^9$:* Sort unique values and run DP over sorted keys, checking `key[i] == key[i - 1] + 1`.

**Also Solve:** [Problem 5: Weighted Task Selection with Cooldown $K$](#problem-5-weighted-task-selection-with-cooldown-k-hard--pattern-k-skip-selection-dp)

**Verified:** Unit tests (1 case) + randomized bitmask brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.13 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Weighted Task Selection with Cooldown $K$ (`Hard` | Pattern: `$K$-Skip Selection DP`)

**Statement:**  
Given an array `tasks` of $n$ non-negative integers and an integer $k \ge 0$, you may select a subset of tasks to maximize total value. However, if you select `tasks[i]`, you are barred from selecting any of the next $k$ tasks (`i + 1` through `i + k`). Return the maximum possible total value.

**Examples:**
- **Example 1:** `tasks = [5, 1, 2, 10, 6]`, `k = 2` -> `15` (*Explanation: Pick index `0` (`5`), skip `1` and `2`, pick index `3` (`10`) -> $5 + 10 = 15$.*)
- **Example 2:** `tasks = [4, 5, 6]`, `k = 0` -> `15` (*Explanation: With $k = 0$, no cooldown is needed so pick all tasks.*)

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le k \le n$
- $0 \le \text{tasks}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** This generalizes House Robber ($k = 1$) to an arbitrary cooldown $k$.
2. **Data structure:** `long[] dp = new long[n]`.
3. **Algorithm sketch:** `dp[i] = Math.max(dp[i - 1], tasks[i] + (i - k - 1 >= 0 ? dp[i - k - 1] : 0))`.

</details>

**Approach:**  
Let `dp[i]` be the maximum value achievable using prefix `0..i`. At index `i`:
- Skip `tasks[i]`: `dp[i - 1]` (or `0` when `i == 0`).
- Take `tasks[i]`: `tasks[i]` plus the best answer ending at or before `i - k - 1` (`dp[i - k - 1]` if `i - k - 1 >= 0`, else `0`).

Notice when `k == 0`, `i - k - 1 = i - 1`, so `dp[i] = dp[i - 1] + tasks[i]`, taking all non-negative tasks.

```java
// dsa/problems/dp/MaxTasksCooldownK.java
public long maxTasksWithCooldown(int[] tasks, int k) {
    int n = tasks.length;
    long[] dp = new long[n];
    for (int i = 0; i < n; i++) {
        long skip = (i > 0) ? dp[i - 1] : 0;
        long take = tasks[i] + (i - k - 1 >= 0 ? dp[i - k - 1] : 0);
        dp[i] = Math.max(skip, take);
    }
    return n == 0 ? 0 : dp[n - 1];
}
```

**Dry Run:**  
`tasks = [5, 1, 2, 10, 6], k = 2`:
- `i = 0`: `max(0, 5 + 0) = 5`
- `i = 1`: `max(5, 1 + 0) = 5`
- `i = 2`: `max(5, 2 + 0) = 5`
- `i = 3`: `max(5, 10 + dp[0]) = 15`
- `i = 4`: `max(15, 6 + dp[1]) = max(15, 11) = 15`
Return `15`.

**Complexity:**
- **Time:** $O(n)$ — $O(1)$ per index.
- **Space:** $O(n)$ — `dp` array (can be reduced to $O(k + 1)$ using a circular buffer).

**Edge Cases Checklist:**
- [ ] `k = 0` (sums all tasks)
- [ ] `k >= n - 1` (at most one task can be picked -> `max(tasks)`)

**Follow-Up Variations:**
- *Different cooldown `cd[i]` per task:* Push future transitions forward: `dp[i + 1] = max(dp[i + 1], dp[i])` and `dp[min(n, i + cd[i] + 1)] = max(..., dp[i] + tasks[i])`.

**Also Solve:** [Note 00: Optimal Server Uptime Scheduling](./00-dp-thinking-framework.md#problem-5-optimal-server-uptime-scheduling-hard--pattern-multi-state-rolling-dp)

**Verified:** Unit tests (1 case) + randomized recursive brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.83 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Ignoring `n == 1` in Circular House Robber | Returns `0` for single-element input | Return `nums[0]` immediately when `n == 1` |
| Using `int` for sums | Overflow when $n = 10^5$ and `nums[i] = 10^9` | Use `long` for `prev1, prev2, cur` |
| Off-by-one in `k`-cooldown lookback | Using `dp[i - k]` instead of `dp[i - k - 1]` | Verify with `k = 1`: `i - 1 - 1 = i - 2` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does the two-pass split `[0, n-2]` and `[1, n-1]` solve Circular House Robber?</summary>

Any valid subset cannot contain both index `0` and index `n - 1`. Therefore, every valid subset either omits `n - 1` (so it is a valid linear subset of `[0, n - 2]`) or omits `0` (so it is a valid linear subset of `[1, n - 1]`). Taking the maximum covers all valid circular subsets.

</details>

<details>
<summary>2. What if `nums` in Delete and Earn has values up to 10^9?</summary>

Allocating `new long[1_000_000_001]` would throw `OutOfMemoryError`. Instead, use a `TreeMap<Integer, Long>` or sort `nums`, compress equal values into `(value, totalSum)` pairs, and apply House Robber where `prev2` is used only when `val[i] == val[i - 1] + 1` (otherwise `prev1 + totalSum`).

</details>

## 10. Quick Revise Card
- **Recognise:** Linear/circular non-adjacent selection, value-bucket conflicts, or `k`-cooldown.
- **Core Template (~10 lines):**
```java
long prev2 = 0, prev1 = 0;
for (int x : nums) {
    long cur = Math.max(prev1, prev2 + x);
    prev2 = prev1;
    prev1 = cur;
}
```
- **Complexity:** Time $O(N)$ | Space $O(1)$
- **Three Pitfalls:** (1) `n == 1` in circular array (2) `i - k - 1` off-by-one (3) `int` overflow on large sums.
- **60-Second Spoken Recap:** "At each index, choose between skipping (`dp[i-1]`) or taking (`val[i] + dp[i-k-1]`). Split circular arrays into `[0, n-2]` and `[1, n-1]`, and bucket repeated values when adjacency is by value."
- **Flashcards:**
  - **Q1:** How do you handle circular adjacency? **A1:** Max of linear DP on `[0, n-2]` and `[1, n-1]` (handle `n == 1`).
  - **Q2:** How does Delete & Earn map to House Robber? **A2:** Aggregate `sum[x] += x`, then rob adjacent value buckets.
  - **Q3:** What is the lookback index for cooldown `k`? **A3:** `i - k - 1`.
  - **Q4:** In Min-Cost Climbing Stairs, what are `dp[0]` and `dp[1]`? **A4:** `0` and `0` (free to start at step 0 or 1).
  - **Q5:** What if `k = 0` in $k$-cooldown? **A5:** `i - 0 - 1 = i - 1`, so all non-negative items are taken.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./01-1d-dp-and-fibonacci-style.md) | [Module Index](./README.md) | [Next ->](./03-knapsack-0-1.md)
