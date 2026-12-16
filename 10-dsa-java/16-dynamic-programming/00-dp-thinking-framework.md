# 00: DP Thinking Framework

> Every dynamic programming solution is a five-step recipe: define the state, write the transition, set the base cases, choose a topological evaluation order, and compress space where dependencies allow.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [Module 03: Complexity & Analysis](../03-complexity-and-analysis/README.md), [Module 15: Recursion & Backtracking](../15-recursion-and-backtracking/README.md) |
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
- **Definition:** Dynamic Programming (DP) solves optimization or counting problems by breaking them into **overlapping subproblems** whose answers are stored once and reused, rather than recomputed, provided the problem exhibits **optimal substructure** (an optimal answer to a state can be built from optimal answers to smaller states).
- **Problem-Statement Signals:**
  - *Counting or extrema phrases:* "maximum sum", "minimum cost", "count the number of ways", "is it possible to reach..."
  - *Sequential or structural choices:* At step $i$, you make a local decision (take/skip, step $+1/+2$, split at $k$) and future choices depend only on a compact summary of the past (your **state**).
  - *Constraint cues:* $N \le 10^5$ with small state count points to $O(N)$ 1D DP; $N \le 2000$ points to $O(N^2)$ 2D DP; $N \le 20$ with subsets points to Bitmask DP.

## 2. Core Idea & Intuition
Think of DP as computing values on a **Directed Acyclic Graph (DAG)** of states. Each node is a state (e.g., `dp[i]`), and each directed edge `u -> v` means state `v` depends on state `u`.

```
  [State Definition] ---> [Transition Formula] ---> [Base Cases]
          |                                              |
          v                                              v
  [Space Optimization] <--- [Topological Order] <--------+
```

The **5-Step DP Framework**:
1. **State:** Decide what minimal information uniquely describes a subproblem (e.g., `dp[i]` = best answer using prefix `0..i`). If your transition needs extra context (like whether you rested yesterday), add that dimension to the state!
2. **Transition:** Express `dp[state]` in terms of strictly smaller/earlier states.
3. **Base Cases:** Initialize the smallest states (e.g., `dp[0]`, empty prefix, or `NEG_INF` for unreachable states).
4. **Order of Evaluation:** Iterate so that every dependency is already computed before it is read (topological order of the state DAG).
5. **Space Optimisation:** If `dp[i]` only reads `dp[i - 1]` and `dp[i - 2]`, replace the array with two `long`/`int` variables; if `dp[r][c]` only reads row `r - 1`, collapse to a 1D array.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[]` / `long[]` | 1D tabulation table | $O(1)$ access | Use `long[]` for sums/counts that can exceed $2 \times 10^9$ |
| `int[][]` / `long[][]` | 2D DP table | $O(1)$ access | Watch memory: $10^4 \times 10^4$ `int` = 400 MB |
| `Arrays.fill(dp, val)` | Initialize `INF` / `-1` sentinel | $O(N)$ | Avoid `Integer.MAX_VALUE + x` overflow; use `INF = 1_000_000_000` |
| `Math.max` / `Math.min` | Combine candidate transitions | $O(1)$ | For 3+ candidates, nest `Math.max(a, Math.max(b, c))` |

## 4. The Template(s)
```java
// dsa/templates/DpFrameworkTemplate.java
public long solve1DBottomUp(int[] nums) {
    int n = nums.length;
    if (n == 0) return 0;

    // 1. State: dp[i] = optimal value for prefix 0..i
    long[] dp = new long[n];

    // 3. Base case
    dp[0] = nums[0];

    // 4. Order: left to right (i depends only on < i)
    for (int i = 1; i < n; i++) {
        // 2. Transition
        long optionA = dp[i - 1];
        long optionB = nums[i] + (i >= 2 ? dp[i - 2] : 0);
        dp[i] = Math.max(optionA, optionB);
    }
    return dp[n - 1];
}

// 5. Space-optimised version: O(1) space
public long solve1DRolling(int[] nums) {
    long prev2 = 0, prev1 = 0;
    for (int x : nums) {
        long cur = Math.max(prev1, prev2 + x);
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
```

## 5. Variations & How the Template Changes
- **Multi-State Rolling DP:** When one variable isn't enough (e.g., `bestEven` vs `bestOdd`, or `rest` vs `low` vs `high`), maintain one variable per sub-state and compute `next*` before overwriting.
- **2D to 1D Compression:** For `dp[r][c]` depending on `dp[r + 1][c]` and `dp[r + 1][c + 1]`, loop `c` from `0` to `r` to overwrite in place without clobbering needed values; if depending on `c - 1`, loop `c` backward.
- **Path Reconstruction:** Store either the full 2D table (skip space optimization) or a `parent[]` array to trace which choice produced the optimal value.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Tabulation (Full Table)** | $O(\text{States} \times \text{Transitions})$ | $O(\text{States})$ | Enables easy path reconstruction |
| **Space-Optimised** | $O(\text{States} \times \text{Transitions})$ | $O(\text{Frontier})$ | Typically $O(1)$ for 1D, $O(C)$ for 2D |

---

## 7. Practice Problems

### Problem 1: Maximum Alternating-Parity Subsequence Sum (`Easy` | Pattern: `2-State Rolling DP`)

**Statement:**  
Given an array `nums` of $n$ positive integers, find the maximum possible sum of a non-empty subsequence such that no two consecutive chosen elements have the same parity (i.e., even and odd values must alternate).

**Examples:**
- **Example 1:** `nums = [4, 2, 5, 3, 6]` -> `15` (*Explanation: Choose `[4, 5, 6]` (even, odd, even) for sum $4 + 5 + 6 = 15$.*)
- **Example 2:** `nums = [2, 4, 6]` -> `6` (*Explanation: All elements are even, so pick the single largest element `6`.*)

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** To append `x` to a subsequence, we only care about the parity of the *last* element in that subsequence.
2. **Data structure:** Two `long` variables: `bestEven` and `bestOdd`.
3. **Algorithm sketch:** If `x` is even, update `bestEven = Math.max(bestEven, bestOdd + x)`; if odd, update `bestOdd = Math.max(bestOdd, bestEven + x)`.

</details>

**Approach:**  
Define two states after processing prefix `0..i`: `bestEven` (maximum sum of a valid subsequence ending in an even number, or `0` if empty) and `bestOdd` (ending in an odd number, or `0` if empty). Since all `nums[i] > 0`, extending an empty subsequence (`0 + x`) is automatically handled. One pass takes $O(n)$ time and $O(1)$ space.

```java
// dsa/problems/dp/MaxAltParitySum.java
public long maxAltParitySum(int[] nums) {
    long bestEven = 0;
    long bestOdd = 0;
    for (int x : nums) {
        if ((x & 1) == 0) {
            bestEven = Math.max(bestEven, bestOdd + x);
        } else {
            bestOdd = Math.max(bestOdd, bestEven + x);
        }
    }
    return Math.max(bestEven, bestOdd);
}
```

**Dry Run:**  
`nums = [4, 2, 5, 3, 6]`:
- Start: `bestEven = 0, bestOdd = 0`
- `x = 4` (even): `bestEven = max(0, 0 + 4) = 4`
- `x = 2` (even): `bestEven = max(4, 0 + 2) = 4`
- `x = 5` (odd): `bestOdd = max(0, 4 + 5) = 9`
- `x = 3` (odd): `bestOdd = max(9, 4 + 3) = 9`
- `x = 6` (even): `bestEven = max(4, 9 + 6) = 15`
Answer: `max(15, 9) = 15`.

**Complexity:**
- **Time:** $O(n)$ — single linear scan.
- **Space:** $O(1)$ — two `long` variables.

**Edge Cases Checklist:**
- [ ] Single element array (`[7]` -> `7`)
- [ ] All even or all odd elements
- [ ] Large values ($10^9$ summed $10^5$ times requires `long`)

**Follow-Up Variations:**
- *Allow negative integers:* Initialize `bestEven = Long.MIN_VALUE / 4`, `bestOdd = Long.MIN_VALUE / 4`, and update `bestEven = max(bestEven, max(0L, bestOdd) + x)`.

**Also Solve:** [Note 02: Non-Adjacent Loot Collection](./02-climbing-and-house-robber-style.md#problem-2-non-adjacent-loot-collection-easy--pattern-linear-non-adjacent-maximization)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.93 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Toll Booth Jump (`Easy` | Pattern: `Prefix-State 1D DP`)

**Statement:**  
There are $n$ highway stations numbered `0` to `n - 1`, where station `i` charges a toll of `toll[i]`. You start at station `0` (paying `toll[0]`) and must reach station `n - 1` (paying `toll[n - 1]`). From station `i`, you may drive to `i + 1` or jump directly to `i + 3` (provided it is within bounds). Return the minimum total toll to reach station `n - 1`.

**Examples:**
- **Example 1:** `toll = [10, 15, 20, 5]` -> `15` (*Explanation: Jump from station `0` directly to `3`, paying $10 + 5 = 15$.*)
- **Example 2:** `toll = [5]` -> `5` (*Explanation: Already at station `0 == n - 1`, total toll is `5`.*)

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{toll}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Reaching station `i` is only possible from `i - 1` or `i - 3`.
2. **Data structure:** Three rolling `long` variables (`d0, d1, d2`) representing the last three DP values.
3. **Algorithm sketch:** Compute `dp[0]`, `dp[1]`, `dp[2]` directly as base cases, then for `i >= 3`, `dp[i] = toll[i] + Math.min(dp[i - 1], dp[i - 3])`.

</details>

**Approach:**  
Define `dp[i]` as the minimum toll to reach station `i`. Since we can arrive from `i - 1` or `i - 3`, the recurrence for $i \ge 3$ is `dp[i] = toll[i] + min(dp[i - 1], dp[i - 3])`. For $i \in \{0, 1, 2\}$, we cannot jump from `i - 3`, so `dp[0] = toll[0]`, `dp[1] = dp[0] + toll[1]`, `dp[2] = dp[1] + toll[2]`. Keeping only the last three values reduces space to $O(1)$.

```java
// dsa/problems/dp/MinTollJump.java
public long minTollJump(int[] toll) {
    int n = toll.length;
    if (n == 1) return toll[0];
    if (n == 2) return (long) toll[0] + toll[1];

    long d0 = toll[0];
    long d1 = d0 + toll[1];
    long d2 = d1 + toll[2];
    for (int i = 3; i < n; i++) {
        long cur = toll[i] + Math.min(d2, d0);
        d0 = d1;
        d1 = d2;
        d2 = cur;
    }
    return d2;
}
```

**Dry Run:**  
`toll = [10, 15, 20, 5]`:
- Base: `d0 = 10`, `d1 = 25`, `d2 = 45`
- `i = 3`: `cur = 5 + min(45, 10) = 15`; shift `d0=25, d1=45, d2=15`.
Return `15`.

**Complexity:**
- **Time:** $O(n)$ — single loop from `3` to `n - 1`.
- **Space:** $O(1)$ — three `long` variables.

**Edge Cases Checklist:**
- [ ] $n = 1$ or $n = 2$ (handled before loop)
- [ ] Zero tolls
- [ ] Large tolls summing beyond `Integer.MAX_VALUE`

**Follow-Up Variations:**
- *Allowed jumps $\{1, 2, \dots, k\}$:* Use a `dp[n]` array with a sliding monotonic deque (`ArrayDeque`) to achieve $O(n)$ instead of $O(nk)$.

**Also Solve:** [Note 02: Min-Cost Staircase Ascent](./02-climbing-and-house-robber-style.md#problem-1-min-cost-staircase-ascent-easy--pattern-min-cost-climbing-dp)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.40 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Minimum Path Sum in a Triangular Grid (`Medium` | Pattern: `2D-to-1D Rolling Array`)

> **See also:** LeetCode 120 (Triangle)

**Statement:**  
Given a triangular array `tri` of $n$ rows where row `r` ($0 \le r < n$) has `r + 1` integers, find the minimum sum of a path from the top `(0, 0)` to any cell in the bottom row `n - 1`. At each step from `(r, c)`, you may move to `(r + 1, c)` or `(r + 1, c + 1)`.

**Examples:**
- **Example 1:** `tri = [[2], [3, 4], [6, 5, 7], [4, 1, 8, 3]]` -> `11` (*Explanation: $2 + 3 + 5 + 1 = 11$.*)
- **Example 2:** `tri = [[-10]]` -> `-10` (*Explanation: Single cell.*)

**Constraints:**
- $1 \le n \le 500$
- $-10^4 \le \text{tri}[r][c] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Working bottom-up from row `n - 1` to `0` eliminates boundary checks on the left/right edges of the triangle.
2. **Data structure:** A 1D `int[] dp` initialized to the bottom row `tri[n - 1]`.
3. **Algorithm sketch:** For `r = n - 2` down to `0`, and `c = 0` to `r`, update `dp[c] = tri[r][c] + Math.min(dp[c], dp[c + 1])`.

</details>

**Approach:**  
Define `dp[r][c]` as the minimum path sum from `(r, c)` down to the bottom row. The base case is `dp[n - 1][c] = tri[n - 1][c]`, and the transition is `dp[r][c] = tri[r][c] + min(dp[r + 1][c], dp[r + 1][c + 1])`. Because row `r` only depends on row `r + 1`, and `dp[c]` only reads `dp[c]` and `dp[c + 1]` from the previous row, iterating `c` left-to-right updates `dp` safely in place.

```java
// dsa/problems/dp/MinTrianglePath.java
import java.util.Arrays;

public int minTrianglePath(int[][] tri) {
    int n = tri.length;
    int[] dp = Arrays.copyOf(tri[n - 1], n);
    for (int r = n - 2; r >= 0; r--) {
        for (int c = 0; c <= r; c++) {
            dp[c] = tri[r][c] + Math.min(dp[c], dp[c + 1]);
        }
    }
    return dp[0];
}
```

**Dry Run:**  
`tri = [[2], [3, 4], [6, 5, 7], [4, 1, 8, 3]]`:
- Init `dp = [4, 1, 8, 3]`
- `r = 2`: `dp[0] = 6 + min(4,1) = 7`, `dp[1] = 5 + min(1,8) = 6`, `dp[2] = 7 + min(8,3) = 10` -> `[7, 6, 10, 3]`
- `r = 1`: `dp[0] = 3 + min(7,6) = 9`, `dp[1] = 4 + min(6,10) = 10` -> `[9, 10, ...]`
- `r = 0`: `dp[0] = 2 + min(9,10) = 11`
Return `11`.

**Complexity:**
- **Time:** $O(n^2)$ — visits all $\frac{n(n+1)}{2}$ cells once.
- **Space:** $O(n)$ — single 1D array of length $n$.

**Edge Cases Checklist:**
- [ ] Single-row triangle (`n = 1`)
- [ ] Negative cell values (do not initialize with `0`)

**Follow-Up Variations:**
- *Top-down without modifying input:* `dp` row has `r + 1` elements; iterate `c` from `r` down to `0` so `dp[c - 1]` is not overwritten before `dp[c]` reads it.

**Also Solve:** [Note 09: Grid and Path DP](./09-grid-and-path-dp.md)

**Verified:** Unit tests (1 case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.10 ms` for $N=500$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Cost to Reduce $N$ to $1$ (`Medium` | Pattern: `DAG-Ordered 1D DP`)

**Statement:**  
Given a positive integer $n$, you want to reduce it to $1$ using a sequence of operations:
- Subtract $1$ from the current value $x$ (cost `1`).
- If $x$ is divisible by $2$, divide $x$ by $2$ (cost `2`).
- If $x$ is divisible by $3$, divide $x$ by $3$ (cost `3`).

Return the minimum total cost to reduce $n$ to $1$.

**Examples:**
- **Example 1:** `n = 10` -> `6` (*Explanation: $10 \xrightarrow{/2} 5 \xrightarrow{-1} 4 \xrightarrow{/2} 2 \xrightarrow{-1} 1$ costs $2 + 1 + 2 + 1 = 6$. Note that $10 \xrightarrow{-1} 9 \xrightarrow{/3} 3 \xrightarrow{/3} 1$ costs $1 + 3 + 3 = 7$.*)
- **Example 2:** `n = 1` -> `0` (*Explanation: Already at `1`.*)

**Constraints:**
- $1 \le n \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Greedy division is suboptimal (e.g., `10 -> 9 -> 3 -> 1` vs `10 -> 5 -> 4 -> 2 -> 1`, or `10` with weighted costs). Every operation strictly decreases `x`, forming a DAG on `1..n`.
2. **Data structure:** `int[] dp = new int[n + 1]`.
3. **Algorithm sketch:** Compute `dp[i]` for `i = 2..n` using `dp[i - 1] + 1`, `dp[i / 2] + 2` (if even), and `dp[i / 3] + 3` (if divisible by `3`).

</details>

**Approach:**  
Let `dp[i]` be the minimum cost to reduce `i` to `1`. Base case: `dp[1] = 0`. Since every transition from `i` goes to `i - 1`, `i / 2`, or `i / 3` (all strictly less than `i`), iterating `i` from `2` to `n` guarantees all dependencies are already computed.

```java
// dsa/problems/dp/MinCostToOne.java
public int minCostToOne(int n) {
    int[] dp = new int[n + 1];
    dp[1] = 0;
    for (int i = 2; i <= n; i++) {
        int best = dp[i - 1] + 1;
        if ((i & 1) == 0) {
            best = Math.min(best, dp[i / 2] + 2);
        }
        if (i % 3 == 0) {
            best = Math.min(best, dp[i / 3] + 3);
        }
        dp[i] = best;
    }
    return dp[n];
}
```

**Dry Run:**  
`n = 6`:
- `dp[1] = 0`
- `dp[2] = min(dp[1]+1, dp[1]+2) = 1`
- `dp[3] = min(dp[2]+1, dp[1]+3) = 2`
- `dp[4] = min(dp[3]+1, dp[2]+2) = 3`
- `dp[5] = dp[4]+1 = 4`
- `dp[6] = min(dp[5]+1, dp[3]+2, dp[2]+3) = min(5, 4, 4) = 4`

**Complexity:**
- **Time:** $O(n)$ — constant work per integer from `2` to `n`.
- **Space:** $O(n)$ — `dp` array of size `n + 1`.

**Edge Cases Checklist:**
- [ ] `n = 1` returns `0`
- [ ] Numbers divisible by both `2` and `3` (e.g., `6`) check all three branches

**Follow-Up Variations:**
- *Very large $n \le 10^{18}$:* Use memoized recursion that only visits states reachable via `/2`, `/3`, and `-1` (specifically `n - (n % 2)` and `n - (n % 3)`), reducing visited states to $O(\log^2 n)$.

**Also Solve:** [Note 01: Tribonacci Sequence Modulo $10^9 + 7$](./01-1d-dp-and-fibonacci-style.md#problem-1-tribonacci-sequence-modulo-109--7-easy--pattern-fibonacci-recurrence)

**Verified:** Unit tests (2 cases) + randomized memoized-reference stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.83 ms` for $N=10^6$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Optimal Server Uptime Scheduling (`Hard` | Pattern: `Multi-State Rolling DP`)

**Statement:**  
You manage a compute cluster over $n$ days. On day $i$ ($0 \le i < n$), you must choose one of three modes:
1. **Rest:** Earn `0` revenue.
2. **Low Power:** Earn `low[i]` revenue (always allowed).
3. **High Power:** Earn `high[i]` revenue, **only allowed if you chose Rest on day $i - 1$** (on day `0`, High Power is allowed).

Return the maximum total revenue over the $n$ days.

**Examples:**
- **Example 1:** `low = [1, 2, 3]`, `high = [10, 5, 8]` -> `18` (*Explanation: Day 0 High (`10`), Day 1 Rest (`0`), Day 2 High (`8`) -> $10 + 0 + 8 = 18$.*)
- **Example 2:** `low = [5, 5, 5]`, `high = [6, 6, 6]` -> `15` (*Explanation: Running Low Power all three days yields $15$, beating High-Rest-High ($12$).* )

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{low}[i], \text{high}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Whether High Power is legal on day `i` depends on yesterday's mode.
2. **Data structure:** Three `long` state variables: `rest`, `runLow`, `runHigh`.
3. **Algorithm sketch:** On day `i`, `nextRest` and `nextLow` can follow any of the 3 previous states, while `nextHigh` can only follow `rest`.

</details>

**Approach:**  
Maintain three rolling states at the end of day `i`:
- `rest`: max revenue ending with Rest on day `i`.
- `runLow`: max revenue ending with Low Power on day `i`.
- `runHigh`: max revenue ending with High Power on day `i`.

For day `0`: `rest = 0`, `runLow = low[0]`, `runHigh = high[0]`. For each subsequent day `i`:
- `nextRest = max(rest, runLow, runHigh)`
- `nextLow = low[i] + max(rest, runLow, runHigh)`
- `nextHigh = high[i] + rest`

```java
// dsa/problems/dp/MaxServerRevenue.java
public long maxServerRevenue(int[] low, int[] high) {
    int n = low.length;
    long rest = 0;
    long runLow = low[0];
    long runHigh = high[0];

    for (int i = 1; i < n; i++) {
        long prevBest = Math.max(rest, Math.max(runLow, runHigh));
        long nextRest = prevBest;
        long nextLow = low[i] + prevBest;
        long nextHigh = high[i] + rest;
        rest = nextRest;
        runLow = nextLow;
        runHigh = nextHigh;
    }
    return Math.max(rest, Math.max(runLow, runHigh));
}
```

**Dry Run:**  
`low = [1, 2, 3], high = [10, 5, 8]`:
- Day 0: `rest = 0, runLow = 1, runHigh = 10`
- Day 1: `prevBest = 10` -> `rest = 10, runLow = 12, runHigh = 5 + 0 = 5`
- Day 2: `prevBest = 12` -> `rest = 12, runLow = 15, runHigh = 8 + 10 = 18`
Return `max(12, 15, 18) = 18`.

**Complexity:**
- **Time:** $O(n)$ — single loop over days.
- **Space:** $O(1)$ — three `long` variables.

**Edge Cases Checklist:**
- [ ] $n = 1$ (High Power allowed on day `0`)
- [ ] All zeros
- [ ] Revenue exceeding `Integer.MAX_VALUE`

**Follow-Up Variations:**
- *Require $k$ consecutive rest days before High Power:* Track `restStreak` from `0` to `k`, or use `dp[i]` with `dp[i - k - 1]` lookback.

**Also Solve:** [Note 12: Stock and State Machine DP](./12-stock-and-state-machine-dp.md)

**Verified:** Unit tests (1 case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.90 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Under-specified state | Transition needs information not in `dp[...]` | Add the missing dimension (e.g., last parity or yesterday's mode) |
| Overwriting needed state in 1D compression | Wrong answers when `dp[c]` reads `dp[c - 1]` | Iterate in reverse (`c` down to `0`) or use `next*` temporaries |
| `Integer.MAX_VALUE` overflow | `INF + cost` wraps to negative | Use `INF = Integer.MAX_VALUE / 4` or `long` |
| Wrong base case for impossible states | `0` mixes with valid costs | Use `-INF` (for max) or `+INF` (for min) for unreachable states |

## 9. Interview Questions & Answers
<details>
<summary>1. How do you know a problem needs DP instead of Greedy?</summary>

Greedy works when a locally optimal choice never needs to be reconsidered (greedy-choice property). If a locally cheaper or bigger choice can block a much better future choice (like taking `9` instead of `10 -> 5` in Problem 4, or skipping a day for High Power in Problem 5), you need DP to evaluate all relevant states.

</details>

<details>
<summary>2. What is the difference between top-down memoization and bottom-up tabulation in Java?</summary>

Top-down uses recursion + a memo array/map and only computes reachable states, but risks `StackOverflowError` when recursion depth exceeds ~$10^4$ in Java. Bottom-up iterates in topological order with a loop, avoids stack frames, and makes $O(1)$ / 1D space optimization straightforward.

</details>

## 10. Quick Revise Card
- **Recognise:** Optimal substructure + overlapping subproblems ("min/max/count ways").
- **Core Template (~10 lines):**
```java
// 5-Step Bottom-Up 1D DP
long prev2 = 0, prev1 = 0;
for (int x : nums) {
    long cur = Math.max(prev1, prev2 + x);
    prev2 = prev1;
    prev1 = cur;
}
```
- **Complexity:** Time $O(\text{States} \times \text{Transitions})$ | Space $O(\text{Frontier})$
- **Three Pitfalls:** (1) Missing state dimension (2) Overwriting rolling values before reading them (3) `int` overflow on sums/sentinels.
- **60-Second Spoken Recap:** "Define the minimal state, write the recurrence, set base cases, iterate in topological order of dependencies, and compress dimensions that only look back one step."
- **Flashcards:**
  - **Q1:** What makes a DP evaluation order valid? **A1:** Topological order of the state dependency DAG.
  - **Q2:** When can you drop a DP dimension? **A2:** When row `i` only depends on row `i - 1` (or `i - k`).
  - **Q3:** Why avoid `Integer.MAX_VALUE` as `INF`? **A3:** Adding a positive cost overflows to `Integer.MIN_VALUE`.
  - **Q4:** What if `dp[i]` needs yesterday's action? **A4:** Split `dp[i]` into one state per action.
  - **Q5:** When does DP beat greedy? **A5:** When local choices affect future feasibility or global optimality.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](../15-recursion-and-backtracking/README.md) | [Module Index](./README.md) | [Next ->](./01-1d-dp-and-fibonacci-style.md)
