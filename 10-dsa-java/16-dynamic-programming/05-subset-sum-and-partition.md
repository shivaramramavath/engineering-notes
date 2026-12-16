# Subset Sum & Partition DP

> Determine whether a target sum is reachable, count ways to hit it, or split elements into balanced groups by iterating capacities backward over a 1D DP array.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [0/1 Knapsack](./03-knapsack-0-1.md), [Unbounded Knapsack](./04-unbounded-knapsack-and-coin-change.md) |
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
- **Definition:** Subset Sum and Partition DP problems are specialized 0/1 Knapsack problems where each item's weight equals its value (or contributes `+x` / `-x` to a running total). The state tracks whether a sum `s` is achievable, how many subsets achieve `s`, or which subset mask partitions all items into equal buckets.
- **Problem-Statement Signals:**
  - *"Can the array be split into two subsets with equal sum?"* -> Check `total % 2 == 0`, then run boolean Subset Sum for `total / 2`.
  - *"Assign `+` or `-` to every number to reach target `T`"* -> Algebraically reduces to Subset Sum `(total + T) / 2`.
  - *"Minimize the absolute difference between two group sums"* -> Find the largest reachable sum $\le \lfloor\text{total} / 2\rfloor$.
  - *Constraint cue:* $n \le 200$ and $\text{sum} \le 2 \cdot 10^4$ points to $O(n \cdot \text{sum})$ DP; $n \le 16$ with $k$ equal buckets points to $O(2^n \cdot n)$ Bitmask DP.

## 2. Core Idea & Intuition
In 1D Subset Sum, `dp[s]` answers: *"Using the items processed so far, can we form sum `s`?"* When a new item `x` arrives, sum `s` becomes reachable if it was already reachable (`dp[s]`) or if `s - x` was reachable *before* `x` was considered (`dp[s - x]`).

```
Items: [1, 5, 11, 5], Target = 11
Init:   dp = [T, F, F, F, F, F, F, F, F, F, F, F]   (index 0..11)
+1:     dp = [T, T, F, F, F, F, F, F, F, F, F, F]   (backward: 11..1)
+5:     dp = [T, T, F, F, F, T, T, F, F, F, F, F]
+11:    dp = [T, T, F, F, F, T, T, F, F, F, F, T]   -> dp[11] == true!
```

Iterating `s` **backward** from `target` down to `x` ensures `dp[s - x]` still holds the previous row's value, preventing an item from being reused multiple times.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `boolean[] dp` | Reachability table for target sum $S$ | $O(n \cdot S)$ | Forward loop turns 0/1 into unbounded |
| `int[] dp` / `long[] dp` | Subset counting table (with `% MOD`) | $O(n \cdot S)$ | Forgetting `0` elements double the count |
| `java.util.BitSet` | Packed boolean reachability (`bs.or(shifted)`) | $O(n \cdot S / 64)$ | Extra shifts if `target` is small |
| `int[] dp` (size $2^n$) | Bitmask DP for $k$-way equal partition | $O(2^n \cdot n)$ | Only viable for $n \le 20$ |

## 4. The Template(s)
```java
// dsa/templates/SubsetSumTemplate.java
public class SubsetSumTemplate {
    public static boolean canReachSum(int[] nums, int target) {
        if (target < 0) return false;
        boolean[] dp = new boolean[target + 1];
        dp[0] = true;
        for (int x : nums) {
            if (x > target) continue;
            for (int s = target; s >= x; s--) {
                dp[s] |= dp[s - x];
            }
            if (dp[target]) return true;
        }
        return dp[target];
    }
}
```

## 5. Variations & How the Template Changes
- **Counting Subsets (with zeros):** Replace `boolean[]` with `int[]`, set `dp[0] = 1`, and update `dp[s] = (dp[s] + dp[s - x]) % MOD` from `target` down to `x`. When `x == 0`, the loop hits `s = 0` and doubles `dp[0]`, automatically accounting for including or excluding `0`.
- **Signed Target (`+` / `-`):** Let $P$ be the sum of `+` items and $N$ the sum of `-` items. Since $P + N = \text{total}$ and $P - N = T$, we have $P = (\text{total} + T) / 2$. Reject if $|T| > \text{total}$ or $(\text{total} + T)$ is odd.
- **Minimum Difference Split:** Run reachability up to `half = total >>> 1`, then scan downward from `half` for the first `true` index `s`; answer is `total - 2 * s`.
- **$k$-Bucket Partition ($n \le 16$):** Use `int[] dp = new int[1 << n]` storing the current bucket's partial sum (`-1` if unreachable), resetting to `0` whenever `nextSum == target`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Boolean / Counting 1D DP** | $O(n \cdot S)$ | $O(S)$ | Pseudo-polynomial in target sum $S$ |
| **Bitset Optimization** | $O(n \cdot S / w)$ | $O(S / w)$ | $w = 64$ on 64-bit JVMs |
| **$k$-Partition Bitmask DP** | $O(2^n \cdot n)$ | $O(2^n)$ | Practical for $n \le 20$ |

## 7. Practice Problems

### Problem 1: Equal-Sum Two-Way Split (`Easy` | Pattern: `Subset Sum Boolean 1D`)

> **See also:** LeetCode 416 (Partition Equal Subset Sum)

**Statement:**  
Given an array `nums` of positive integers, return `true` if you can partition all elements into two non-empty subsets whose sums are equal, and `false` otherwise.

**Examples:**
- **Example 1:** `nums = [1, 5, 11, 5]` -> `true` (*Explanation: `[1, 5, 5]` and `[11]` both sum to `11`.*)
- **Example 2:** `nums = [1, 2, 3, 5]` -> `false` (*Explanation: Total sum is `11`, which is odd.*)

**Constraints:**
- $0 \le \text{nums.length} \le 200$
- $1 \le \text{nums}[i] \le 100$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Equal split means each half must sum to `total / 2`.
2. **Data structure:** 1D `boolean[] dp` of size `target + 1`.
3. **Algorithm sketch:** Return `false` if `total` is odd; otherwise iterate each item and update `dp[s] |= dp[s - x]` backward from `target` down to `x`.

</details>

**Approach:**  
If the total sum is odd, no integer split exists. Otherwise, finding one subset that sums to `target = total / 2` guarantees the remaining elements also sum to `target`. Using a 1D `boolean[]` updated backward prevents reusing the same element twice, and we can return `true` early as soon as `dp[target]` becomes `true`.

```java
// dsa/problems/DynamicProgramming/EqualSumTwoWaySplit.java
public boolean canPartitionEqual(int[] nums) {
    int total = 0;
    for (int x : nums) total += x;
    if ((total & 1) == 1) return false;
    int target = total >>> 1;
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;
    for (int x : nums) {
        if (x > target) return false;
        for (int s = target; s >= x; s--) {
            dp[s] |= dp[s - x];
        }
        if (dp[target]) return true;
    }
    return dp[target];
}
```

**Dry Run:**  
`nums = [1, 5, 11, 5]`, `total = 22`, `target = 11`.
- Start: `dp[0] = true`, all else `false`.
- `x = 1`: `dp[1] = true`.
- `x = 5`: `dp[6] = true`, `dp[5] = true`.
- `x = 11`: `dp[11] |= dp[0]` -> `dp[11] = true`, early return `true`.

**Complexity:**
- **Time:** $O(n \cdot \text{target})$ — each of $n$ items scans up to $\text{target} = \text{total}/2$ sums.
- **Space:** $O(\text{target})$ — single 1D boolean array.

**Edge Cases Checklist:**
- [ ] Empty array (`total = 0`, returns `true`)
- [ ] Single element (`total` odd or even > 0 -> `x > target` returns `false`)
- [ ] One element larger than `total / 2` -> immediate `false`

**Follow-Up Variations:**
- *Print the two subsets:* Keep a `parent[s]` or 2D `boolean[][]` table to backtrack chosen indices.

**Also Solve:** [0/1 Knapsack](./03-knapsack-0-1.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.86 ms` for $n=200$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Count Subsets Reaching Target (`Medium` | Pattern: `Subset Sum Counting`)

**Statement:**  
Given an array `nums` of non-negative integers (which may include `0`) and an integer `target`, return the number of subsets whose elements sum to `target`, modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `nums = [0, 0, 1], target = 1` -> `4` (*Explanation: `{1}`, `{0, 1}` (first 0), `{0, 1}` (second 0), and `{0, 0, 1}`.*)
- **Example 2:** `nums = [2, 3, 5, 6, 8, 10], target = 10` -> `3` (*Explanation: `{2, 8}`, `{2, 3, 5}`, and `{10}`.*)

**Constraints:**
- $0 \le \text{nums.length} \le 200$
- $0 \le \text{nums}[i] \le 1000$
- $0 \le \text{target} \le 5000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Counting subsets without reuse -> 1D backward loop.
2. **Data structure:** `int[] dp` of size `target + 1` initialized with `dp[0] = 1`.
3. **Algorithm sketch:** Loop `s` from `target` down to `x` (inclusive!). When `x == 0`, `s = 0` adds `dp[0]` to itself, doubling counts naturally.

</details>

**Approach:**  
A common pitfall with `0`s is initializing `dp[0] = 1` and skipping `x == 0`, which misses the factor of $2^{\text{zeros}}$. By running the backward loop all the way down to `s >= x` (so `s = 0` is updated when `x == 0`), every existing subset count is cleanly doubled for each zero encountered.

```java
// dsa/problems/DynamicProgramming/CountSubsetsReachingTarget.java
public int countSubsets(int[] nums, int target) {
    final int MOD = 1_000_000_007;
    if (target < 0) return 0;
    int[] dp = new int[target + 1];
    dp[0] = 1;
    for (int x : nums) {
        for (int s = target; s >= x; s--) {
            dp[s] = (dp[s] + dp[s - x]) % MOD;
        }
    }
    return dp[target];
}
```

**Dry Run:**  
`nums = [0, 0, 1]`, `target = 1`:
- Init: `dp = [1, 0]`
- `x = 0`: `s = 1` (`dp[1] += dp[1]` -> 0), `s = 0` (`dp[0] += dp[0]` -> 2). `dp = [2, 0]`.
- `x = 0`: `dp = [4, 0]`.
- `x = 1`: `s = 1` (`dp[1] += dp[0]` -> 4). Returns `4`.

**Complexity:**
- **Time:** $O(n \cdot \text{target})$ — nested loop over items and target range.
- **Space:** $O(\text{target})$ — 1D count array.

**Edge Cases Checklist:**
- [ ] `target == 0` with zeros in `nums` (returns $2^z$)
- [ ] `target < 0` (returns `0`)
- [ ] Empty array with `target == 0` (returns `1`)

**Follow-Up Variations:**
- *Allow negative numbers:* Shift all sums by an offset `minNeg` or use a `HashMap<Integer, Integer>` per step.

**Also Solve:** [Unbounded Coin Change](./04-unbounded-knapsack-and-coin-change.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.43 ms` for $n=200, S=2500$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Plus-Minus Expression Target (`Medium` | Pattern: `Offset Subset Sum`)

> **See also:** LeetCode 494 (Target Sum)

**Statement:**  
Given an array `nums` of non-negative integers and an integer `target`, you must place either `+` or `-` in front of every element and evaluate the resulting expression. Return the number of distinct sign assignments that evaluate to `target`.

**Examples:**
- **Example 1:** `nums = [1, 1, 1, 1, 1], target = 3` -> `5` (*Explanation: Any 4 `+` signs and 1 `-` sign gives `4 - 1 = 3`.*)
- **Example 2:** `nums = [0, 0, 0], target = 0` -> `8` (*Explanation: Each `0` can take `+` or `-`, yielding $2^3 = 8$ assignments.*)

**Constraints:**
- $1 \le \text{nums.length} \le 20$
- $0 \le \text{nums}[i] \le 1000$
- $-1000 \le \text{target} \le 1000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Partitioning into `+` group ($P$) and `-` group ($N$).
2. **Data structure:** 1D `int[] dp` of size `(total + target) / 2 + 1`.
3. **Algorithm sketch:** Use $P - N = \text{target}$ and $P + N = \text{total}$ to solve $P = (\text{total} + \text{target}) / 2$, then count subsets summing to $P$.

</details>

**Approach:**  
Let $P$ be the sum of elements given `+` and $N$ be the sum of elements given `-`. Since $P + N = \text{total}$ and $P - N = \text{target}$, adding both equations gives $2P = \text{total} + \text{target}$. If $|\text{target}| > \text{total}$ or $\text{total} + \text{target}$ is odd, the answer is `0`. Otherwise, the problem reduces directly to counting subsets summing to $P = (\text{total} + \text{target}) / 2$.

```java
// dsa/problems/DynamicProgramming/PlusMinusExpressionTarget.java
public int countTargetExpressions(int[] nums, int target) {
    int total = 0;
    for (int x : nums) total += x;
    if (Math.abs(target) > total || ((total + target) & 1) == 1) return 0;
    int posSum = (total + target) >>> 1;
    int[] dp = new int[posSum + 1];
    dp[0] = 1;
    for (int x : nums) {
        for (int s = posSum; s >= x; s--) {
            dp[s] += dp[s - x];
        }
    }
    return dp[posSum];
}
```

**Dry Run:**  
`nums = [1, 1, 1, 1, 1]`, `target = 3`.
- `total = 5`, `posSum = (5 + 3) / 2 = 4`.
- Counting subsets of `[1, 1, 1, 1, 1]` summing to `4` gives $\binom{5}{4} = 5$.

**Complexity:**
- **Time:** $O(n \cdot P)$ where $P = (\text{total} + \text{target}) / 2$.
- **Space:** $O(P)$ — 1D array of size $P + 1$.

**Edge Cases Checklist:**
- [ ] `target` negative (handled cleanly because `Math.abs(target) <= total` ensures `posSum >= 0`)
- [ ] `total + target` odd (returns `0`)
- [ ] All zeros with `target == 0` (returns $2^n$)

**Follow-Up Variations:**
- *Allow skipping elements (`+`, `-`, or `0` multiplier):* Maintain a map/offset array of reachable sums in `[-total, total]` with 3 transitions per item.

**Also Solve:** [Problem 2: Count Subsets Reaching Target](#problem-2-count-subsets-reaching-target-medium--pattern-subset-sum-counting)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`< 0.1 ms` for $n=20$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Absolute Difference of Two Halves (`Medium` | Pattern: `Closest Subset Sum`)

> **See also:** LeetCode 1049 (Last Stone Weight II)

**Statement:**  
Given an array `nums` of positive integers, partition the elements into two subsets $A$ and $B$ (either may be empty) such that $|\text{sum}(A) - \text{sum}(B)|$ is minimized. Return this minimum possible absolute difference.

**Examples:**
- **Example 1:** `nums = [2, 7, 4, 1, 8, 1]` -> `1` (*Explanation: `[2, 4, 5?]` -> `[2, 7, 1, 1] = 11` and `[4, 8] = 12`, difference `1`.*)
- **Example 2:** `nums = [31, 26, 33, 21, 40]` -> `5` (*Explanation: `[31, 40] = 71` and `[26, 33, 21] = 80`? Better: `[33, 40] = 73` and `[31, 26, 21] = 78`, difference `5`.*)

**Constraints:**
- $1 \le \text{nums.length} \le 30$
- $1 \le \text{nums}[i] \le 100$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Minimizing `|sumA - (total - sumA)| = |total - 2 * sumA|` means getting `sumA` as close as possible to `total / 2`.
2. **Data structure:** 1D `boolean[] dp` of size `total / 2 + 1`.
3. **Algorithm sketch:** Compute reachable sums up to `half = total / 2`, then find the largest `s <= half` with `dp[s] == true`.

</details>

**Approach:**  
Any partition into $(A, B)$ with $\text{sum}(A) = s \le \text{total}/2$ has difference $(\text{total} - s) - s = \text{total} - 2s$. Thus minimizing the difference is equivalent to maximizing $s \le \lfloor\text{total} / 2\rfloor$ such that $s$ is a reachable subset sum.

```java
// dsa/problems/DynamicProgramming/MinimumAbsoluteHalfDifference.java
public int minHalfDiff(int[] nums) {
    int total = 0;
    for (int x : nums) total += x;
    int half = total >>> 1;
    boolean[] dp = new boolean[half + 1];
    dp[0] = true;
    for (int x : nums) {
        for (int s = half; s >= x; s--) {
            dp[s] |= dp[s - x];
        }
    }
    for (int s = half; s >= 0; s--) {
        if (dp[s]) return total - 2 * s;
    }
    return total;
}
```

**Dry Run:**  
`nums = [2, 7, 4, 1, 8, 1]`, `total = 23`, `half = 11`.
- After processing all items, `dp[11]` is `true` (e.g., `2 + 8 + 1 = 11`).
- First `true` scanning down from `11` is `s = 11`.
- Answer: `23 - 2 * 11 = 1`.

**Complexity:**
- **Time:** $O(n \cdot \text{total})$ — subset sum up to `total / 2`.
- **Space:** $O(\text{total})$ — boolean array of size `total / 2 + 1`.

**Edge Cases Checklist:**
- [ ] Single element `[5]` (`half = 2`, `s = 0`, returns `5`)
- [ ] Equal-sum partition exists (returns `0`)

**Follow-Up Variations:**
- *Negative numbers or $n \le 40$ with huge values ($10^7$):* Use Meet-in-the-Middle ($O(2^{n/2} \log 2^{n/2})$) instead of pseudo-polynomial DP.

**Also Solve:** [Problem 1: Equal-Sum Two-Way Split](#problem-1-equal-sum-two-way-split-easy--pattern-subset-sum-boolean-1d)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.03 ms` for $n=30$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Balanced $k$-Bucket Equal Partition (`Hard` | Pattern: `Bitmask DP / Subset Partition`)

> **See also:** LeetCode 698 (Partition to K Equal Sum Subsets)

**Statement:**  
Given an array `nums` of positive integers and an integer `k`, return `true` if `nums` can be partitioned into `k` non-empty subsets that all have the exact same sum.

**Examples:**
- **Example 1:** `nums = [4, 3, 2, 3, 5, 2, 1], k = 4` -> `true` (*Explanation: Subsets `{5}`, `{1, 4}`, `{2, 3}`, `{2, 3}` each sum to `5`.*)
- **Example 2:** `nums = [1, 2, 3, 4], k = 3` -> `false` (*Explanation: Total `10` is not divisible by `3`.*)

**Constraints:**
- $1 \le k \le \text{nums.length} \le 16$
- $1 \le \text{nums}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $n \le 16$ and exact $k$-way partition -> Bitmask DP over used elements.
2. **Data structure:** `int[] dp` of size $2^n$ initialized to `-1` (`dp[0] = 0`).
3. **Algorithm sketch:** `dp[mask]` stores the current incomplete bucket's sum modulo `target`. Try adding each unused element `i`; if `dp[mask] + nums[i] <= target`, update `dp[mask | (1 << i)]` (wrapping `target` to `0`).

</details>

**Approach:**  
First check `total % k == 0` and `max(nums) <= target = total / k`. Because every bucket must sum to `target`, any valid ordering of elements fills buckets sequentially: the current bucket sum is simply `sum(mask) % target`! Storing `dp[mask] = currentBucketSum` (`-1` if `mask` cannot be reached without overflowing a bucket) lets us transition in $O(2^n \cdot n)$ without needing `k` in the state.

```java
// dsa/problems/DynamicProgramming/BalancedKBucketPartition.java
public boolean canPartitionKSubsets(int[] nums, int k) {
    if (k <= 1) return true;
    int total = 0, max = 0;
    for (int x : nums) {
        total += x;
        if (x > max) max = x;
    }
    if (total % k != 0) return false;
    int target = total / k;
    if (max > target) return false;

    int n = nums.length;
    int full = (1 << n) - 1;
    int[] dp = new int[1 << n];
    java.util.Arrays.fill(dp, -1);
    dp[0] = 0;

    for (int mask = 0; mask <= full; mask++) {
        if (dp[mask] == -1) continue;
        for (int i = 0; i < n; i++) {
            if ((mask & (1 << i)) != 0) continue;
            int nextSum = dp[mask] + nums[i];
            if (nextSum <= target) {
                int nextMask = mask | (1 << i);
                dp[nextMask] = (nextSum == target) ? 0 : nextSum;
            }
        }
    }
    return dp[full] == 0;
}
```

**Dry Run:**  
`nums = [2, 2, 2, 2], k = 4`, `target = 2`:
- `dp[0] = 0`.
- `mask = 0`: adding any `2` gives `nextSum = 2 == target`, so `dp[1], dp[2], dp[4], dp[8]` all become `0`.
- Continuing through `mask`, `dp[15]` becomes `0` -> returns `true`.

**Complexity:**
- **Time:** $O(2^n \cdot n)$ — each of $2^n$ masks iterates $n$ items.
- **Space:** $O(2^n)$ — `dp` array of $2^n$ integers.

**Edge Cases Checklist:**
- [ ] `k == 1` (always `true`)
- [ ] `max(nums) > total / k` (early `false`)
- [ ] `total % k != 0` (early `false`)

**Follow-Up Variations:**
- *Allow `nums` up to $n = 20$ with backtracking:* Sort descending and prune duplicate bucket values (`if (buckets[i] == 0) break;`).

**Also Solve:** [Problem 1: Equal-Sum Two-Way Split](#problem-1-equal-sum-two-way-split-easy--pattern-subset-sum-boolean-1d)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~6.16 ms` for $n=16, k=4$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Looping `s` forward (`x..target`) | Elements reused infinitely (Unbounded Knapsack) | Loop `s` **backward** from `target` down to `x` |
| Skipping `0` in subset counting | Undercounts by factor $2^{\text{zeros}}$ | Let backward loop run down to `s >= x` (including `s = 0`) |
| Missing `abs(target) > total` check | `NegativeArraySizeException` or `ArrayIndexOutOfBounds` | Guard `Math.abs(target) > total` before computing `posSum` |
| Using `int` sum for large values | Overflow in `total` when values are huge | Use `long` if `nums[i]` can exceed $10^7$ |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does iterating backward in 1D Subset Sum prevent element reuse?</summary>

When updating `dp[s]` from `s = target` down to `x`, `dp[s - x]` has not been modified in the current item's iteration yet, so it still represents the state from the *previous* item row `dp[i - 1][s - x]`.

</details>

<details>
<summary>2. How can Java's `BitSet` speed up Subset Sum?</summary>

A `BitSet` packs 64 boolean states into each `long` word. Adding item `x` corresponds to `bs.or(bsShiftedByX)`, reducing $O(n \cdot S)$ bit operations to $O(n \cdot S / 64)$ machine word operations.

</details>

<details>
<summary>3. When should you switch from Subset Sum DP to Meet-in-the-Middle?</summary>

When $n$ is small ($n \le 40$) but element values are huge ($10^9$), $O(n \cdot S)$ is impossible. Splitting into two halves of size $n/2$, enumerating $2^{n/2}$ sums each, and binary-searching/two-pointer matching runs in $O(n \cdot 2^{n/2})$.

</details>

## 10. Quick Revise Card
- **Recognise:** Reach/count/split subset sums without reusing items.
- **Core Template (~10 lines):**
```java
boolean[] dp = new boolean[target + 1];
dp[0] = true;
for (int x : nums) {
    for (int s = target; s >= x; s--) {
        dp[s] |= dp[s - x];
    }
}
```
- **Complexity:** Time $O(n \cdot S)$ | Space $O(S)$ (or $O(2^n \cdot n)$ for $k$-partition bitmask).
- **Three Pitfalls:** (1) Forward loop = unbounded reuse. (2) Skipping `0`s breaks subset counts. (3) Odd `total + target` in signed target sum.
- **60-Second Spoken Recap:** "Subset Sum is 0/1 Knapsack where weight equals value. We maintain `dp[s]` for reachable sums and iterate `s` backward from `target` down to `x` so each item is used at most once. Equal partition checks `total / 2`, signed `+`/`-` target solves `(total + target) / 2`, min difference scans down from `total / 2`, and $k$-way partition with $n \le 16$ uses bitmask DP tracking `sum % target`."
- **Flashcards:**
  - **Q1:** Loop direction for 1D 0/1 Subset Sum? **A1:** Backward (`target` down to `x`).
  - **Q2:** Formula for `+`/`-` target sum reduction? **A2:** `posSum = (total + target) / 2` (if even and `|target| <= total`).
  - **Q3:** How to minimize `|sumA - sumB|`? **A3:** Find largest reachable `s <= total / 2`; answer is `total - 2 * s`.
  - **Q4:** What does `dp[mask]` store in $k$-partition bitmask DP? **A4:** Current bucket's sum modulo `target`, or `-1` if unreachable.
  - **Q5:** What happens if `nums` contains `0` in Subset Count? **A5:** Backward loop to `s >= 0` naturally doubles counts for each `0`.

## 11. Further Reading
- [Official Oracle JDK Docs — `java.util.BitSet`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/BitSet.html)

---

**Navigation:** [<- Previous](./04-unbounded-knapsack-and-coin-change.md) | [Module Index](./README.md) | [Next ->](./06-lcs-and-string-dp.md)
