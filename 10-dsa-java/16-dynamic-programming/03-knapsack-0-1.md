# 03: 0/1 Knapsack

> Each item can be chosen **at most once**: iterate capacity `w` **backward** (`W` down to `wt[i]`) in 1D DP so item `i` is never reused in the same row.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: DP Thinking Framework](./00-dp-thinking-framework.md) |
| **Estimated Time** | 60 min |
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
- **Definition:** In 0/1 Knapsack, you have $n$ distinct items, each with weight `wt[i]` and value `val[i]`, and a capacity limit `W`. Each item is either **taken once (1)** or **skipped (0)**.
- **Problem-Statement Signals:**
  - *Single-use resource allocation:* "Each item/task/string can be selected at most once", "budget $W$".
  - *Two-dimensional costs:* "At most $Z$ zeros and $O$ ones", "weight $\le W$ and volume $\le V$".
  - *Huge capacity, small values:* $W \le 10^9$ but $\sum \text{val}[i] \le 10^5$ -> invert the state to `dp[value] = minWeight`.

## 2. Core Idea & Intuition
In 2D form, `dp[i][w]` is the best value using the first `i` items within capacity `w`:

```
  dp[i][w] = max( dp[i - 1][w],                  // skip item i
                  dp[i - 1][w - wt[i]] + val[i]  // take item i (if w >= wt[i]) )
```

When compressing to a 1D array `dp[w]`, `dp[w]` must read `dp[w - wt[i]]` from **before** item `i` was processed:

```
  1D Reverse Loop:  w = W, W-1, ..., wt[i]
  dp[w - wt[i]] has NOT been updated for item i yet -> guarantees at-most-once!
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[] dp = new int[W + 1]` | 1D space-compressed knapsack | $O(N \cdot W)$ | Must loop `w` **backward** (`W` down to `wt`) |
| `int[][] dp = new int[n + 1][W + 1]` | Full 2D table for reconstruction | $O(N \cdot W)$ | Required if you must output chosen item indices |
| `Arrays.fill(dp, NEG_INF)` | Exact-capacity initialization | $O(W)$ | Set `dp[0] = 0`; guard `dp[w - wt] != NEG_INF` |
| `long[] dp` | Value-indexed DP (`minWeight`) | $O(N \cdot V)$ | Use `INF = Long.MAX_VALUE / 4` to avoid overflow |

## 4. The Template(s)
```java
// dsa/templates/Knapsack01Template.java
public int knapsack01(int[] weights, int[] values, int capacity) {
    int[] dp = new int[capacity + 1];
    for (int i = 0; i < weights.length; i++) {
        int wt = weights[i];
        int val = values[i];
        for (int w = capacity; w >= wt; w--) {
            dp[w] = Math.max(dp[w], dp[w - wt] + val);
        }
    }
    return dp[capacity];
}
```

## 5. Variations & How the Template Changes
- **Exact Capacity (`== W`):** Initialize `dp[1..W] = NEG_INF`, `dp[0] = 0`. Only transition from reachable states (`dp[w - wt] != NEG_INF`).
- **2D Budget (`(zeros, ones)`):** Use `int[zeros + 1][ones + 1]` and loop **both** dimensions backward.
- **Item Reconstruction:** Keep the 2D `dp[n + 1][W + 1]` table and walk backward from `(n, W)` checking whether `dp[i][w] == dp[i - 1][w - wt] + val`.
- **Huge `W`, Small `V`:** Flip the state: `dp[v]` = minimum weight to achieve exact value `v`, initialized to `INF` with `dp[0] = 0`.

## 6. Complexity Analysis
| Variant | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **1D Compressed** | $O(N \cdot W)$ | $O(W)$ | Pseudo-polynomial in $W$ |
| **2D Reconstruction** | $O(N \cdot W)$ | $O(N \cdot W)$ | Backtracks in $O(N)$ |
| **Value-Indexed** | $O(N \cdot \sum V)$ | $O(\sum V)$ | Beats $O(N \cdot W)$ when $W \gg \sum V$ |

---

## 7. Practice Problems

### Problem 1: Cargo Hold Value Maximization (`Easy` | Pattern: `Classic 0/1 Knapsack`)

**Statement:**  
You have $n$ cargo crates, where crate `i` has weight `weights[i]` and value `values[i]`, and a ship hold with maximum weight capacity `capacity`. Each crate can be loaded at most once. Return the maximum total value you can load without exceeding `capacity`.

**Examples:**
- **Example 1:** `weights = [1, 3, 4, 5]`, `values = [1, 4, 5, 7]`, `capacity = 7` -> `9` (*Explanation: Load crates `1` and `2` (weights `3 + 4 = 7`, values `4 + 5 = 9`).*)
- **Example 2:** `weights = [10]`, `values = [100]`, `capacity = 5` -> `0` (*Explanation: Crate exceeds capacity.*)

**Constraints:**
- $1 \le n \le 200$
- $1 \le \text{weights}[i] \le 2000$, $0 \le \text{values}[i] \le 10^4$
- $0 \le \text{capacity} \le 2000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each crate is taken `0` or `1` times under a weight limit.
2. **Data structure:** `int[] dp = new int[capacity + 1]`.
3. **Algorithm sketch:** For each crate `(wt, val)`, loop `w` from `capacity` down to `wt` and update `dp[w] = Math.max(dp[w], dp[w - wt] + val)`.

</details>

**Approach:**  
`dp[w]` stores the maximum value achievable with total weight at most `w`. Iterating `w` from `capacity` down to `wt` ensures each crate is considered at most once.

```java
// dsa/problems/dp/CargoKnapsack01.java
public int knapsack01(int[] weights, int[] values, int capacity) {
    int[] dp = new int[capacity + 1];
    for (int i = 0; i < weights.length; i++) {
        int wt = weights[i], val = values[i];
        for (int w = capacity; w >= wt; w--) {
            dp[w] = Math.max(dp[w], dp[w - wt] + val);
        }
    }
    return dp[capacity];
}
```

**Dry Run:**  
`weights = [1, 3, 4, 5], values = [1, 4, 5, 7], capacity = 7`:
- After item 0 `(1, 1)`: `dp = [0, 1, 1, 1, 1, 1, 1, 1]`
- After item 1 `(3, 4)`: `dp = [0, 1, 1, 4, 5, 5, 5, 5]`
- After item 2 `(4, 5)`: `dp = [0, 1, 1, 4, 5, 6, 6, 9]`
- After item 3 `(5, 7)`: `dp = [0, 1, 1, 4, 5, 7, 8, 9]`
Return `dp[7] = 9`.

**Complexity:**
- **Time:** $O(n \cdot \text{capacity})$.
- **Space:** $O(\text{capacity})$.

**Edge Cases Checklist:**
- [ ] `capacity = 0` (`0`)
- [ ] All items heavier than `capacity` (`0`)

**Follow-Up Variations:**
- *Bounded quantity `count[i]` per item:* Use binary splitting (`1, 2, 4, ...`) to reduce to $O(W \sum \log \text{count}[i])$.

**Also Solve:** [Problem 2: Exact-Weight Treasure Chest](#problem-2-exact-weight-treasure-chest-easy--pattern-exact-capacity-01-knapsack)

**Verified:** Unit tests (1 case) + randomized recursive brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.56 ms` for $N=200, W=2000$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Exact-Weight Treasure Chest (`Easy` | Pattern: `Exact-Capacity 0/1 Knapsack`)

**Statement:**  
Given `weights` and `values` of $n$ items and a target `capacity`, find the maximum total value of a subset of items whose weights sum to **exactly** `capacity`. If no subset sums to `capacity`, return `-1`.

**Examples:**
- **Example 1:** `weights = [2, 3, 5]`, `values = [10, 20, 30]`, `capacity = 5` -> `30` (*Explanation: Either `{2, 3}` (`10 + 20 = 30`) or `{5}` (`30`) sums to `5`.*)
- **Example 2:** `weights = [2, 4]`, `values = [10, 20]`, `capacity = 3` -> `-1` (*Explanation: No subset has weight `3`.*)

**Constraints:**
- $1 \le n \le 200$
- $1 \le \text{weights}[i] \le 2000$, $0 \le \text{values}[i] \le 10^4$
- $0 \le \text{capacity} \le 2000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Unlike at-most-`W` knapsack, `dp[w]` must reject weights that cannot be formed exactly.
2. **Data structure:** `int[] dp` filled with `NEG_INF = -1_000_000_000`, except `dp[0] = 0`.
3. **Algorithm sketch:** Loop `w` backward from `capacity` to `wt`; only update `dp[w]` when `dp[w - wt] != NEG_INF`.

</details>

**Approach:**  
Initialize `dp[0] = 0` and all `dp[1..capacity] = NEG_INF`. That way, only states reachable from `0` via valid item combinations have non-negative values. At the end, return `-1` if `dp[capacity] < 0`, else `dp[capacity]`.

```java
// dsa/problems/dp/ExactKnapsack01.java
import java.util.Arrays;

public int exactKnapsack01(int[] weights, int[] values, int capacity) {
    final int NEG_INF = -1_000_000_000;
    int[] dp = new int[capacity + 1];
    Arrays.fill(dp, NEG_INF);
    dp[0] = 0;

    for (int i = 0; i < weights.length; i++) {
        int wt = weights[i], val = values[i];
        for (int w = capacity; w >= wt; w--) {
            if (dp[w - wt] != NEG_INF) {
                dp[w] = Math.max(dp[w], dp[w - wt] + val);
            }
        }
    }
    return dp[capacity] < 0 ? -1 : dp[capacity];
}
```

**Dry Run:**  
`weights = [2, 4], values = [10, 20], capacity = 3`:
- Init: `dp = [0, -INF, -INF, -INF]`
- Item `(2, 10)`: `w=3` (`dp[1]==-INF`), `w=2` (`dp[2] = 10`)
- Item `(4, 20)`: `4 > 3`, loop skipped
`dp[3] < 0`, return `-1`.

**Complexity:**
- **Time:** $O(n \cdot \text{capacity})$.
- **Space:** $O(\text{capacity})$.

**Edge Cases Checklist:**
- [ ] `capacity = 0` (`0`)
- [ ] Unreachable `capacity` returns `-1` (never `0`!)

**Follow-Up Variations:**
- *Exact weight with minimum value:* Initialize `dp[1..W] = INF` and use `Math.min`.

**Also Solve:** [Note 05: Subset Sum and Partition](./05-subset-sum-and-partition.md)

**Verified:** Unit tests (2 cases) + randomized recursive brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.29 ms` for $N=200, W=2000$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Dual-Budget Bitstring Selection (`Medium` | Pattern: `2D Cost 0/1 Knapsack`)

> **See also:** LeetCode 474 (Ones and Zeroes)

**Statement:**  
Given an array `strs` of binary strings and two integer budgets `zeros` and `ones`, return the maximum number of strings you can select from `strs` such that the total count of `'0'`s across all chosen strings is at most `zeros` and the total count of `'1'`s is at most `ones`.

**Examples:**
- **Example 1:** `strs = ["10", "0001", "111001", "1", "0"]`, `zeros = 5`, `ones = 3` -> `4` (*Explanation: Choose `"10"`, `"0001"`, `"1"`, `"0"` (total 5 zeros, 3 ones).*)
- **Example 2:** `strs = ["10", "0", "1"]`, `zeros = 1`, `ones = 1` -> `2` (*Explanation: Choose `"0"` and `"1"`.*)

**Constraints:**
- $1 \le \text{strs.length} \le 400$
- $1 \le \text{strs}[i].\text{length} \le 100$
- $0 \le \text{zeros}, \text{ones} \le 100$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each string is an item with value `1` and two weights: `(c0, c1)`.
2. **Data structure:** `int[][] dp = new int[zeros + 1][ones + 1]`.
3. **Algorithm sketch:** For each string, count `(c0, c1)` and loop `z` from `zeros` down to `c0` and `o` from `ones` down to `c1`.

</details>

**Approach:**  
This is 0/1 Knapsack with two resource dimensions (`zeros` and `ones`) and unit item values (`+1`). Looping both `z` and `o` backward ensures each string is used at most once.

```java
// dsa/problems/dp/DualBudgetBitstrings.java
public int maxStringsWithinBudget(String[] strs, int zeros, int ones) {
    int[][] dp = new int[zeros + 1][ones + 1];
    for (String s : strs) {
        int c0 = 0, c1 = 0;
        for (int k = 0; k < s.length(); k++) {
            if (s.charAt(k) == '0') c0++;
            else c1++;
        }
        for (int z = zeros; z >= c0; z--) {
            for (int o = ones; o >= c1; o--) {
                dp[z][o] = Math.max(dp[z][o], dp[z - c0][o - c1] + 1);
            }
        }
    }
    return dp[zeros][ones];
}
```

**Dry Run:**  
`strs = ["10", "0", "1"], zeros = 1, ones = 1`:
- `"10"` `(c0=1, c1=1)`: `dp[1][1] = 1`
- `"0"` `(c0=1, c1=0)`: `dp[1][1] = max(1, dp[0][1]+1) = 1`, `dp[1][0] = 1`
- `"1"` `(c0=0, c1=1)`: `dp[1][1] = max(1, dp[1][0]+1) = 2`
Return `2`.

**Complexity:**
- **Time:** $O(L + m \cdot \text{zeros} \cdot \text{ones})$ where $L$ is total string length and $m = \text{strs.length}$.
- **Space:** $O(\text{zeros} \cdot \text{ones})$.

**Edge Cases Checklist:**
- [ ] `zeros = 0` or `ones = 0`
- [ ] String with more `'0'`s than `zeros` (inner loop naturally skips)

**Follow-Up Variations:**
- *Each string has a custom value `val[i]`:* Replace `+ 1` with `+ val[i]`.

**Also Solve:** [Problem 1: Cargo Hold Value Maximization](#problem-1-cargo-hold-value-maximization-easy--pattern-classic-01-knapsack)

**Verified:** Unit tests (1 case) + randomized recursive brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5.39 ms` for $M=400, Z=100, O=100$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: 0/1 Knapsack with Item Index Reconstruction (`Medium` | Pattern: `0/1 Knapsack + Reconstruction`)

**Statement:**  
Given `weights`, `values`, and `capacity`, return a sorted list of 0-based indices of items that achieve the maximum possible value without exceeding `capacity`.

**Examples:**
- **Example 1:** `weights = [1, 3, 4, 5]`, `values = [1, 4, 5, 7]`, `capacity = 7` -> `[1, 2]` (*Explanation: Items `1` (`wt=3, val=4`) and `2` (`wt=4, val=5`) give total weight `7 <= 7` and maximum value `9`.*)
- **Example 2:** `weights = [5]`, `values = [10]`, `capacity = 4` -> `[]` (*Explanation: No item fits.*)

**Constraints:**
- $1 \le n \le 200$
- $1 \le \text{weights}[i] \le 2000$, $0 \le \text{values}[i] \le 10^4$
- $0 \le \text{capacity} \le 2000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** 1D space compression overwrites previous rows, making backtracking impossible.
2. **Data structure:** Full 2D `int[][] dp = new int[n + 1][capacity + 1]`.
3. **Algorithm sketch:** Fill `dp` forward, then walk `i` from `n` down to `1`: if `w >= weights[i - 1]` and `dp[i][w] == dp[i - 1][w - weights[i - 1]] + values[i - 1]`, record `i - 1` and subtract `weights[i - 1]` from `w`.

</details>

**Approach:**  
Build the full 2D table `dp[i][w]` = max value using the first `i` items with capacity `w`. Then reconstruct by starting at `w = capacity` and stepping backward from `i = n` down to `1`. Whenever taking item `i - 1` matches `dp[i][w]`, append `i - 1` and reduce `w`. Reverse the collected indices at the end.

```java
// dsa/problems/dp/ReconstructKnapsack01.java
import java.util.*;

public List<Integer> reconstructKnapsack(int[] weights, int[] values, int capacity) {
    int n = weights.length;
    int[][] dp = new int[n + 1][capacity + 1];
    for (int i = 1; i <= n; i++) {
        int wt = weights[i - 1], val = values[i - 1];
        for (int w = 0; w <= capacity; w++) {
            dp[i][w] = dp[i - 1][w];
            if (w >= wt) {
                dp[i][w] = Math.max(dp[i][w], dp[i - 1][w - wt] + val);
            }
        }
    }

    List<Integer> chosen = new ArrayList<>();
    int w = capacity;
    for (int i = n; i >= 1; i--) {
        if (w >= weights[i - 1] && dp[i][w] == dp[i - 1][w - weights[i - 1]] + values[i - 1]) {
            chosen.add(i - 1);
            w -= weights[i - 1];
        }
    }
    Collections.reverse(chosen);
    return chosen;
}
```

**Dry Run:**  
`weights = [1, 3, 4, 5], values = [1, 4, 5, 7], capacity = 7` (`dp[4][7] = 9`):
- `i = 4` (`wt=5, val=7`): `dp[3][2] + 7 = 1 + 7 = 8 != 9` -> skip
- `i = 3` (`wt=4, val=5`): `dp[2][3] + 5 = 4 + 5 = 9 == 9` -> pick `2`, `w = 3`
- `i = 2` (`wt=3, val=4`): `dp[1][0] + 4 = 0 + 4 = 4 == 4` -> pick `1`, `w = 0`
- `i = 1` (`wt=1, val=1`): `w < 1` -> skip
Reverse `[2, 1]` -> `[1, 2]`.

**Complexity:**
- **Time:** $O(n \cdot \text{capacity})$ to fill the table + $O(n)$ to reconstruct.
- **Space:** $O(n \cdot \text{capacity})$.

**Edge Cases Checklist:**
- [ ] Empty result when no item fits
- [ ] Zero-value items (still valid, tie-broken cleanly)

**Follow-Up Variations:**
- *Lexicographically smallest index set:* Fill `dp` from `i = n - 1` down to `0` (suffix DP) and reconstruct forward `i = 0..n-1` preferring `take` on ties.

**Also Solve:** [Problem 1: Cargo Hold Value Maximization](#problem-1-cargo-hold-value-maximization-easy--pattern-classic-01-knapsack)

**Verified:** Unit tests (1 case) + randomized optimal-value & weight-bound verification (`2,000` cases, seed `42`) + max-constraint timing (`~1.89 ms` for $N=200, W=2000$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Large-Capacity, Small-Value Knapsack (`Hard` | Pattern: `Value-Indexed 0/1 Knapsack`)

**Statement:**  
Given $n$ items with large weights (`weights[i]` up to $10^9$), small integer values (`values[i]` up to $10^3$), and a huge knapsack `capacity` up to $10^9$, return the maximum total value achievable without exceeding `capacity`.

**Examples:**
- **Example 1:** `weights = [3, 4, 5]`, `values = [30, 50, 60]`, `capacity = 8` -> `90` (*Explanation: Items `0` and `2` have weight `8` and value `90`.*)
- **Example 2:** `weights = [1000000000, 1000000000]`, `values = [10, 20]`, `capacity = 1000000000` -> `20` (*Explanation: Only item `1` fits.*)

**Constraints:**
- $1 \le n \le 100$
- $1 \le \text{weights}[i] \le 10^9$
- $1 \le \text{values}[i] \le 10^3$
- $0 \le \text{capacity} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `capacity = 10^9` makes `new int[capacity + 1]` impossible (OOM + TLE), but $\sum \text{values}[i] \le 100 \times 1000 = 10^5$.
2. **Data structure:** `long[] dp = new long[maxValSum + 1]` where `dp[v]` = minimum weight needed to reach exact value `v`.
3. **Algorithm sketch:** Initialize `dp` to `INF`, `dp[0] = 0`, loop `v` backward from `maxValSum` to `val`, and finally return the largest `v` with `dp[v] <= capacity`.

</details>

**Approach:**  
Swap the roles of weight and value in the DP state: define `dp[v]` as the **minimum total weight** required to achieve exact value `v`. Since $n \le 100$ and $\text{values}[i] \le 10^3$, `maxValSum <= 10^5`, so the table easily fits in memory and runs in $O(n \cdot \sum \text{values})$.

```java
// dsa/problems/dp/LargeCapKnapsack01.java
import java.util.Arrays;

public int largeCapKnapsack(int[] weights, int[] values, long capacity) {
    int maxValSum = 0;
    for (int v : values) {
        maxValSum += v;
    }
    final long INF = Long.MAX_VALUE / 4;
    long[] dp = new long[maxValSum + 1];
    Arrays.fill(dp, INF);
    dp[0] = 0;

    for (int i = 0; i < weights.length; i++) {
        int wt = weights[i], val = values[i];
        for (int v = maxValSum; v >= val; v--) {
            if (dp[v - val] != INF) {
                dp[v] = Math.min(dp[v], dp[v - val] + wt);
            }
        }
    }

    for (int v = maxValSum; v >= 0; v--) {
        if (dp[v] <= capacity) {
            return v;
        }
    }
    return 0;
}
```

**Dry Run:**  
`weights = [3, 4, 5], values = [30, 50, 60], capacity = 8`:
- `dp[0] = 0`
- Item `(3, 30)`: `dp[30] = 3`
- Item `(4, 50)`: `dp[80] = 7, dp[50] = 4`
- Item `(5, 60)`: `dp[140] = 12, dp[110] = 9, dp[90] = 8, dp[60] = 5`
Largest `v` with `dp[v] <= 8` is `90`.

**Complexity:**
- **Time:** $O(n \cdot \sum \text{values})$.
- **Space:** $O(\sum \text{values})$.

**Edge Cases Checklist:**
- [ ] `capacity = 0` returns `0`
- [ ] Weight sums up to $10^{11}$ (requires `long[] dp`)

**Follow-Up Variations:**
- *Both `W` and `V` up to $10^9$ with $n \le 40$:* Use Meet-in-the-Middle ($O(2^{n/2})$) instead of DP.

**Also Solve:** [Problem 1: Cargo Hold Value Maximization](#problem-1-cargo-hold-value-maximization-easy--pattern-classic-01-knapsack)

**Verified:** Unit tests (1 case) + randomized equivalence stress test against `knapsack01` (`2,000` cases, seed `42`) + max-constraint timing (`~3.89 ms` for $N=100, \sum V \approx 50{,}000$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Looping `w` forward in 1D 0/1 Knapsack | Item gets picked multiple times (becomes Unbounded Knapsack!) | Always loop `w` **backward** (`capacity` down to `wt`) |
| Initializing exact-capacity DP with `0` | Impossible capacities look valid | Fill with `NEG_INF` and set `dp[0] = 0` |
| Using `int` in value-indexed knapsack | Weight sums $> 2 \times 10^9$ overflow | Use `long[] dp` and `Long.MAX_VALUE / 4` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does the reverse inner loop prevent reusing an item in 0/1 Knapsack?</summary>

When updating `dp[w]`, we read `dp[w - wt]`. Because `w - wt < w` (for `wt > 0`) and we iterate `w` from `W` down to `wt`, `dp[w - wt]` has not been visited yet in the current item's iteration—so it still holds the value from item `i - 1`.

</details>

<details>
<summary>2. What if an item has weight 0?</summary>

With `w >= 0` in reverse order, `dp[0]` reads `dp[0] + val` cleanly once! Just be careful if `wt == 0` in exact-capacity or reconstruction loops—the same `w >= wt` check still processes `w = 0` once.

</details>

## 10. Quick Revise Card
- **Recognise:** Choose items at most once under a capacity/budget constraint.
- **Core Template (~10 lines):**
```java
int[] dp = new int[W + 1];
for (int i = 0; i < n; i++) {
    for (int w = W; w >= wt[i]; w--) {
        dp[w] = Math.max(dp[w], dp[w - wt[i]] + val[i]);
    }
}
```
- **Complexity:** Time $O(N \cdot W)$ | Space $O(W)$
- **Three Pitfalls:** (1) Forward `w` loop (2) `0` instead of `NEG_INF` for exact capacity (3) `W` too large when values are small.
- **60-Second Spoken Recap:** "0/1 Knapsack decides take or skip per item. Compress to 1D by looping capacity backward from `W` to `wt[i]`. Use `NEG_INF` for exact capacity, 2D table for reconstruction, and flip state to `dp[value] = minWeight` when `W` is huge."
- **Flashcards:**
  - **Q1:** Which direction does the inner loop run in 1D 0/1 Knapsack? **A1:** Backward (`W` down to `wt[i]`).
  - **Q2:** How do you enforce exact capacity `W`? **A2:** Fill `dp` with `NEG_INF`, set `dp[0] = 0`.
  - **Q3:** When do you keep the 2D table? **A3:** When you must reconstruct the chosen items.
  - **Q4:** What if $W = 10^9$ and $n \le 100, v_i \le 10^3$? **A4:** Value-indexed DP: `dp[v] = minWeight`.
  - **Q5:** How do you handle 2 budgets `(Z, O)`? **A5:** 2D `dp[Z+1][O+1]`, both loops backward.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./02-climbing-and-house-robber-style.md) | [Module Index](./README.md) | [Next ->](./04-unbounded-knapsack-and-coin-change.md)
