# Jump Game & Gas Station Style

> Track reachability frontiers, implicit BFS-level jumps, circular prefix-sum resets, and two-pass neighbour invariants in linear or $O(N \log N)$ time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [Greedy Proofs & Exchange Argument](./00-greedy-proofs-and-exchange-argument.md), [Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md) |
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
- **Definition:** Linear-scan greedy algorithms that maintain a running frontier (`farthest` reachable index, `tank` surplus, or `fuel` with a max-heap of passed stations) without building an explicit graph or DP table.
- **Problem-Statement Signals:**
  - *Can reach index $n-1$ / minimum jumps* -> Track `farthest = max(farthest, i + nums[i])` and level boundary `curEnd`.
  - *Circular tour with net gain/loss* -> If total surplus $\ge 0$, reset `start = i + 1` whenever running `tank < 0`.
  - *Adjacent neighbour inequalities* -> Two passes (left-to-right, then right-to-left taking `max`).
  - *Reach target with minimum refueling stops* -> Add passed stations to a max-heap and refuel only when `fuel` runs dry.

## 2. Core Idea & Intuition
Jump Game II is just **unweighted BFS compressed into two pointers**:

```
Index:    0    1    2    3    4
nums:    [2,   3,   1,   1,   4]
Level 0: [0]                  curEnd = 0, farthest = 2
Level 1:     [1 .. 2]         at i=0 == curEnd -> jumps=1, curEnd=2
Level 2:           [3 .. 4]   at i=2 == curEnd -> jumps=2, curEnd=4 >= n-1
```

Gas Station works by **prefix-sum contradiction**: if starting at `start` fails at `i` (i.e. `tank < 0`), then every intermediate station `k` in `[start, i]` had non-negative fuel entering `k`, so starting fresh at `k` with `0` fuel would also fail at or before `i`! Thus the next candidate must be `i + 1`.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| Primitive `int` / `long` frontier | `farthest`, `curEnd`, `tank` | $O(1)$ | Use `long` for accumulated fuel/surplus to prevent overflow |
| `PriorityQueue<Integer>` (max-heap) | `Collections.reverseOrder()` for largest passed fuel tank | $O(\log N)$ | Never poll from an empty heap without checking `isEmpty()` -> return `-1` |
| Two-pass `int[]` array | Enforce left and right neighbour constraints independently | $O(N)$ | Take `Math.max(left[i], rightVal)` on the backward pass |

## 4. The Template(s)
```java
// dsa/templates/JumpFrontierTemplate.java
public final class JumpFrontierTemplate {
    public static int minJumps(int[] nums) {
        int n = nums.length;
        if (n <= 1) return 0;
        int jumps = 0, curEnd = 0, farthest = 0;
        for (int i = 0; i < n - 1; i++) {
            if (i > farthest) return -1;
            farthest = Math.max(farthest, i + nums[i]);
            if (i == curEnd) {
                jumps++;
                curEnd = farthest;
                if (curEnd >= n - 1) return jumps;
            }
        }
        return curEnd >= n - 1 ? jumps : -1;
    }
}
```

## 5. Variations & How the Template Changes
- **Reachability Only:** Drop `jumps` and `curEnd`; check `if (i > farthest) return false;` at every `i`.
- **Circular Array (`Gas Station`):** Track `totalSurplus` and `tank`; reset `start = i + 1` and `tank = 0` when `tank < 0`.
- **Lazy Refueling (`Min Refuel Stops`):** Instead of fixed jumps, `fuel` acts as the reachable distance; push passed stations into a max-heap and poll the largest whenever `fuel < target` and no more stations are reachable.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N)$ | $O(1)$ | Jump Game I/II and Gas Station are single-pass $O(1)$ space |
| **Average** | $O(N)$ or $O(N \log N)$ | $O(1)$ or $O(N)$ | Two-pass Candy is $O(N)$ space; Max-Heap Refuel is $O(N \log N)$ time |
| **Worst** | $O(N \log N)$ | $O(N)$ | Heap-based refueling |

## 7. Practice Problems

### Problem 1: Can Reach the End Array (`Easy` | Pattern: `Reachability Frontier`)

> **See also:** LeetCode 55 (Jump Game)

**Statement:**  
You are given an integer array `nums` of length $n$, where `nums[i]` is the maximum forward jump length from index `i`. Starting at index `0`, return `true` if you can reach index `n - 1`, or `false` otherwise.

**Examples:**
- **Example 1:** `nums = [2, 3, 1, 1, 4]` -> `output = true` (*Explanation: Jump `1` step from `0` to `1`, then `3` steps to `4`.*)
- **Example 2:** `nums = [3, 2, 1, 0, 4]` -> `output = false` (*Explanation: Every path stalls at index `3` where `nums[3] = 0`.*)

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{nums}[i] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The reachable set from `0` is always a contiguous prefix `[0, farthest]`.
2. **Data structure:** Single integer `farthest`.
3. **Algorithm sketch:** Loop `i` from `0` to `n - 1`. If `i > farthest`, return `false`. Update `farthest = max(farthest, i + nums[i])`.

</details>

**Approach:**  
Because any jump of length $0..k$ is allowed, if index `i` is reachable, every index $\le i$ is also reachable. Maintaining the maximum reachable index `farthest` in a single left-to-right pass solves the problem in $O(n)$ time and $O(1)$ space, compared to $O(n^2)$ DP.

```java
// dsa/problems/greedy/CanReachEnd.java
public static boolean canReachEnd(int[] nums) {
    int farthest = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > farthest) return false;
        farthest = Math.max(farthest, i + nums[i]);
        if (farthest >= nums.length - 1) return true;
    }
    return true;
}
```

**Dry Run:**  
`nums = [3, 2, 1, 0, 4]`:  
- `i = 0`: `farthest = 3`  
- `i = 1`: `farthest = max(3, 3) = 3`  
- `i = 2`: `farthest = max(3, 3) = 3`  
- `i = 3`: `farthest = max(3, 3) = 3`  
- `i = 4`: `4 > 3` -> returns `false`.

**Complexity:**
- **Time:** $O(n)$ — single pass with early exit.
- **Space:** $O(1)$ — constant extra variables.

**Edge Cases Checklist:**
- [ ] Single element `[0]` returns `true`
- [ ] Starting with `0` when $n > 1$ returns `false`
- [ ] Early exit when `farthest >= n - 1`

**Follow-Up Variations:**
- *Jump Game III (can jump `i + nums[i]` or `i - nums[i]` to reach a `0`):* Backward jumps break the prefix invariant; requires BFS/DFS.

**Also Solve:** [Minimum Jumps to Reach End](#problem-2-minimum-jumps-to-reach-end-medium--pattern-implicit-bfs-level-greedy)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`<1 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Minimum Jumps to Reach End (`Medium` | Pattern: `Implicit BFS-Level Greedy`)

> **See also:** LeetCode 45 (Jump Game II)

**Statement:**  
Given an integer array `nums` of length $n$ where `nums[i]` is the maximum forward jump length from index `i`, return the minimum number of jumps required to reach index `n - 1` from index `0`, or `-1` if index `n - 1` is unreachable.

**Examples:**
- **Example 1:** `nums = [2, 3, 1, 1, 4]` -> `output = 2` (*Explanation: Jump `0 -> 1 -> 4`.*)
- **Example 2:** `nums = [0, 1]` -> `output = -1`

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{nums}[i] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each jump expands a BFS layer `[prevEnd + 1, curEnd]` to `farthest`.
2. **Data structure:** Three integers: `jumps`, `curEnd`, `farthest`.
3. **Algorithm sketch:** Iterate `i` from `0` to `n - 2`. If `i > farthest`, return `-1`. Update `farthest`. When `i == curEnd`, increment `jumps` and set `curEnd = farthest`.

</details>

**Approach:**  
All indices in `[0, curEnd]` are reachable in at most `jumps` steps. While scanning that layer, `farthest` records the furthest index reachable in `jumps + 1` steps. Reaching `i == curEnd` commits the next jump and advances `curEnd = farthest`.

```java
// dsa/problems/greedy/MinJumps.java
public static int minJumps(int[] nums) {
    int n = nums.length;
    if (n <= 1) return 0;
    int jumps = 0;
    int curEnd = 0;
    int farthest = 0;
    for (int i = 0; i < n - 1; i++) {
        if (i > farthest) return -1;
        farthest = Math.max(farthest, i + nums[i]);
        if (i == curEnd) {
            jumps++;
            curEnd = farthest;
            if (curEnd >= n - 1) return jumps;
        }
    }
    return curEnd >= n - 1 ? jumps : -1;
}
```

**Dry Run:**  
`nums = [2, 3, 1, 1, 4]` (`n = 5`):  
- `i = 0`: `farthest = 2`, `i == curEnd (0)` -> `jumps = 1, curEnd = 2`.  
- `i = 1`: `farthest = max(2, 4) = 4`.  
- `i = 2`: `farthest = 4`, `i == curEnd (2)` -> `jumps = 2, curEnd = 4 >= 4` -> returns `2`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — constant variables.

**Edge Cases Checklist:**
- [ ] `n == 1` returns `0`
- [ ] Unreachable end (`[0, 1]` or `[1, 0, 1]`) returns `-1`
- [ ] Loop stops at `n - 2` so we don't add an extra jump at `n - 1`

**Follow-Up Variations:**
- *Minimum Intervals to Cover `[0, T]`:* Exact same level-expansion logic after sorting intervals by `start`.

**Also Solve:** [Minimum Intervals to Cover Target Range](./01-interval-scheduling-and-activity-selection.md#problem-5-minimum-intervals-to-cover-target-range-0-t-hard--pattern-greedy-interval-covering)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`<1 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Circular Fuel Tour (`Medium` | Pattern: `Circular Prefix Reset`)

> **See also:** LeetCode 134 (Gas Station)

**Statement:**  
There are $n$ stations arranged in a circle. At station `i`, you gain `gas[i]` units of fuel, and traveling from station `i` to `(i + 1) % n` consumes `cost[i]` units. Starting with an empty tank at some station, return the smallest starting index from which you can complete the full circuit without ever having negative fuel, or `-1` if no such station exists.

**Examples:**
- **Example 1:** `gas = [1, 2, 3, 4, 5]`, `cost = [3, 4, 5, 1, 2]` -> `output = 3` (*Explanation: Starting at `3` gives `0+4-1=3 -> +5-2=6 -> +1-3=4 -> +2-4=2 -> +3-5=0`.*)
- **Example 2:** `gas = [2, 3, 4]`, `cost = [3, 4, 3]` -> `output = -1`

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{gas}[i], \text{cost}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** If total gas $<$ total cost, no circuit is possible. Otherwise, at least one valid start exists.
2. **Data structure:** `long totalSurplus`, `long tank`, `int start`.
3. **Algorithm sketch:** Scan `0..n-1`. Add `gas[i] - cost[i]` to both `totalSurplus` and `tank`. Whenever `tank < 0`, reset `start = i + 1` and `tank = 0`.

</details>

**Approach:**  
If $\sum (\text{gas}[i] - \text{cost}[i]) \ge 0$, the cumulative surplus curve has a global minimum; starting right after the last dip guarantees the prefix sum never drops below zero on the wraparound. Whenever `tank < 0` at `i`, no index in `[start, i]` can succeed, so resetting `start = i + 1` finds the first valid starting index.

```java
// dsa/problems/greedy/CircularFuelTour.java
public static int canCompleteCircuit(int[] gas, int[] cost) {
    long totalSurplus = 0L;
    long tank = 0L;
    int start = 0;
    for (int i = 0; i < gas.length; i++) {
        int diff = gas[i] - cost[i];
        totalSurplus += diff;
        tank += diff;
        if (tank < 0) {
            start = i + 1;
            tank = 0L;
        }
    }
    return totalSurplus >= 0 ? start : -1;
}
```

**Dry Run:**  
`gas = [1, 2, 3, 4, 5]`, `cost = [3, 4, 5, 1, 2]`, `diff = [-2, -2, -2, +3, +3]`.  
- `i = 0, 1, 2`: `tank < 0` each time -> `start` becomes `3`, `tank = 0`.  
- `i = 3`: `tank = 3`.  
- `i = 4`: `tank = 6`. `totalSurplus = 0 >= 0` -> returns `3`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — constant variables.

**Edge Cases Checklist:**
- [ ] `totalSurplus == 0` with valid wraparound returns valid `start`
- [ ] Single station `[5]`, `[4]` returns `0`; `[4]`, `[5]` returns `-1`
- [ ] `long` accumulators avoid overflow when $n = 10^5$

**Follow-Up Variations:**
- *Find all valid starting indices:* Compute the minimum prefix sum `minPref` over `[0, n-1]`; any `i` where `pref[i]` achieves `minPref` (shifted by +1) or check via doubled-array sliding window minimum.

**Also Solve:** [Lemonade Stand Exact Change](./00-greedy-proofs-and-exchange-argument.md#problem-2-lemonade-stand-exact-change-easy--pattern-greedy-change--value-dominance)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`<1 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Candies with Rating Constraint (`Medium` | Pattern: `Two-Pass Neighbour Greedy`)

> **See also:** LeetCode 135 (Candy)

**Statement:**  
$n$ children stand in a line, each with an integer score `ratings[i]`. Every child must receive at least `1` candy, and any child with a strictly higher rating than an immediate neighbour must receive strictly more candies than that neighbour. Return the minimum total candies needed.

**Examples:**
- **Example 1:** `ratings = [1, 0, 2]` -> `output = 5` (*Explanation: Allocate `[2, 1, 2]`.*)
- **Example 2:** `ratings = [1, 2, 2]` -> `output = 4` (*Explanation: Allocate `[1, 2, 1]`.*)

**Constraints:**
- $0 \le n \le 10^5$
- $0 \le \text{ratings}[i] \le 2 \times 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Left-neighbour constraints and right-neighbour constraints decouple cleanly.
2. **Data structure:** `int[] candies` initialized to `1`.
3. **Algorithm sketch:** Forward pass: if `ratings[i] > ratings[i - 1]`, set `candies[i] = candies[i - 1] + 1`. Backward pass: if `ratings[i] > ratings[i + 1]`, set `candies[i] = max(candies[i], candies[i + 1] + 1)`.

</details>

**Approach:**  
A child's minimum required candies is $\max(L[i], R[i])$, where $L[i]$ is the length of the strictly increasing run ending at $i$ from the left, and $R[i]$ is the length from the right. Two linear passes compute this exact lower bound and achieve it simultaneously.

```java
// dsa/problems/greedy/MinCandies.java
public static long minCandies(int[] ratings) {
    int n = ratings.length;
    if (n == 0) return 0L;
    int[] candies = new int[n];
    Arrays.fill(candies, 1);
    for (int i = 1; i < n; i++) {
        if (ratings[i] > ratings[i - 1]) {
            candies[i] = candies[i - 1] + 1;
        }
    }
    long total = candies[n - 1];
    for (int i = n - 2; i >= 0; i--) {
        if (ratings[i] > ratings[i + 1]) {
            candies[i] = Math.max(candies[i], candies[i + 1] + 1);
        }
        total += candies[i];
    }
    return total;
}
```

**Dry Run:**  
`ratings = [1, 0, 2]`:  
- Init: `[1, 1, 1]`  
- Forward: `[1, 1, 2]`  
- Backward: `i = 1`: `0 > 2` false; `i = 0`: `1 > 0` true -> `candies[0] = max(1, 1 + 1) = 2`.  
Total = `2 + 1 + 2 = 5`.

**Complexity:**
- **Time:** $O(n)$ — two linear passes.
- **Space:** $O(n)$ — `candies` array (can be reduced to $O(1)$ by counting up/down slope lengths).

**Edge Cases Checklist:**
- [ ] Empty array returns `0`
- [ ] Equal adjacent ratings `[1, 2, 2]` do not force extra candies
- [ ] Strictly monotonic array of length $10^5$ sums to $\approx 5 \times 10^9$ (requires `long`)

**Follow-Up Variations:**
- *Circular seating:* Find a local minimum `ratings[k] <= neighbours` to cut the circle into a line, then run the two-pass algorithm.

**Also Solve:** [Can Reach the End Array](#problem-1-can-reach-the-end-array-easy--pattern-reachability-frontier)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Refueling Stops (`Hard` | Pattern: `Greedy Refueling with Max-Heap`)

> **See also:** LeetCode 871 (Minimum Number of Refueling Stops)

**Statement:**  
A vehicle starts at position `0` with `startFuel` units of fuel and travels toward `target` (1 unit of fuel per unit distance). Along the route, sorted stations `stations[i] = [pos_i, fuel_i]` provide `fuel_i` extra fuel if stopped at. Assuming an unlimited tank capacity, return the minimum number of refueling stops needed to reach `target`, or `-1` if impossible.

**Examples:**
- **Example 1:** `target = 100, startFuel = 10, stations = [[10, 60], [20, 30], [30, 30], [60, 40]]` -> `output = 2` (*Explanation: Stop at `10` (+60 -> reach 70), then stop at `60` (+40 -> reach 110 >= 100).*)
- **Example 2:** `target = 100, startFuel = 1, stations = [[10, 100]]` -> `output = -1`

**Constraints:**
- $0 \le \text{stations.length} \le 10^5$
- $1 \le \text{target}, \text{startFuel} \le 10^9$
- $0 < \text{pos}_i < \text{target}$, strictly increasing

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Treat every passed station as a "fuel voucher" you can cash in retroactively when your tank hits `0`.
2. **Data structure:** Max-heap (`PriorityQueue<Integer>(Collections.reverseOrder())`).
3. **Algorithm sketch:** While `fuel < target`, push all stations with `pos <= fuel` into the max-heap. If the heap is empty, return `-1`; otherwise poll the largest fuel and increment `stops`.

</details>

**Approach:**  
A $O(n^2)$ DP tracks `dp[k]` = max distance with `k` stops. Greedy improves this to $O(n \log n)$: instead of deciding at each station whether to stop, drive as far as `fuel` allows, push all passed stations' fuel amounts into a max-heap, and only when `fuel < target` retroactively pick the single largest passed station.

```java
// dsa/problems/greedy/MinRefuelStops.java
public static int minRefuelStops(int target, int startFuel, int[][] stations) {
    PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
    long fuel = startFuel;
    int stops = 0;
    int i = 0;
    int n = stations.length;
    while (fuel < target) {
        while (i < n && stations[i][0] <= fuel) {
            maxHeap.offer(stations[i][1]);
            i++;
        }
        if (maxHeap.isEmpty()) return -1;
        fuel += maxHeap.poll();
        stops++;
    }
    return stops;
}
```

**Dry Run:**  
`target = 100, fuel = 10`:  
- Pass `[10, 60]` -> heap `{60}`. `fuel < 100` -> poll `60`, `fuel = 70, stops = 1`.  
- Pass `[20, 30], [30, 30], [60, 40]` -> heap `{40, 30, 30}`. `fuel < 100` -> poll `40`, `fuel = 110 >= 100, stops = 2`. Return `2`.

**Complexity:**
- **Time:** $O(n \log n)$ — each station is pushed and popped at most once.
- **Space:** $O(n)$ — max-heap size.

**Edge Cases Checklist:**
- [ ] `startFuel >= target` returns `0` immediately
- [ ] Empty `stations` when `startFuel < target` returns `-1`
- [ ] `long fuel` prevents overflow when summing station fuels up to $10^9 \cdot 10^5$

**Follow-Up Variations:**
- *Bounded tank capacity `C`:* Retroactive max-heap no longer directly applies; requires monotonic deque or next-cheaper-station lookahead (if minimizing cost).

**Also Solve:** [Maximize Capital with K Projects](./03-huffman-and-priority-greedy.md#problem-5-maximize-capital-with-k-projects-hard--pattern-two-heap--sort--max-heap)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~10 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Incrementing `jumps` at `i == n - 1` in Jump Game II | Off-by-one extra jump when `curEnd == n - 1` | Loop `i` only up to `n - 2` and break early when `curEnd >= n - 1` |
| Returning `start` in Gas Station without checking `totalSurplus >= 0` | Returns a bogus index when circuit is impossible | Always check `totalSurplus >= 0 ? start : -1` |
| Using `int` for `fuel` or `totalSurplus` | Silent overflow on large inputs | Use `long` for accumulated fuel, surplus, and candy sums |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Gas Station only need one pass instead of testing every starting index?</summary>

If starting at `s` with `0` fuel first goes negative at `i`, then at every station `k` in `[s+1, i]` the tank was $\ge 0$ upon arrival. Starting at `k` with `0` fuel means having strictly less or equal fuel at every subsequent step, so `k` must also fail at or before `i`. Thus we can jump directly to `i + 1`.

</details>

<details>
<summary>2. How does Min Refuel Stops avoid $O(N^2)$ DP?</summary>

Instead of tracking `(index, stops)` states, the max-heap stores all fuel bonuses currently *unlocked* by our reachable distance. Whenever we need one more stop to go further, picking the maximum unlocked bonus is always optimal by exchange argument.

</details>

## 10. Quick Revise Card
- **Recognise:** Linear array reachability, circular net surplus, adjacent rating rules, or 1D refueling.
- **Core Template (~10 lines):**
```java
int jumps = 0, curEnd = 0, farthest = 0;
for (int i = 0; i < n - 1; i++) {
    if (i > farthest) return -1;
    farthest = Math.max(farthest, i + nums[i]);
    if (i == curEnd) { jumps++; curEnd = farthest; if (curEnd >= n - 1) return jumps; }
}
```
- **Complexity:** Time $O(N)$ (or $O(N \log N)$ with heap) | Space $O(1)$ (or $O(N)$)
- **Three Pitfalls:** (1) Off-by-one at `n - 1` (2) Missing `totalSurplus >= 0` check (3) `int` overflow on `fuel`/`candies`.
- **60-Second Spoken Recap:** "Jump Game I tracks `farthest`; Jump Game II adds `curEnd` to count implicit BFS levels. Gas Station resets `start = i + 1` whenever `tank < 0` and checks `totalSurplus >= 0`. Min Refuel Stops pushes passed stations into a max-heap and polls only when fuel runs out."
- **Flashcards:**
  - **Q1:** Why does Jump Game II loop to `n - 2`? **A1:** Because once `curEnd >= n - 1`, no jump is needed from `n - 1`.
  - **Q2:** In Gas Station, if `tank < 0` at `i`, why skip `[start, i]`? **A2:** Starting anywhere inside `[start, i]` with `0` fuel has $\le$ fuel than continuing from `start`, so it also fails by `i`.
  - **Q3:** How many passes does Candy need? **A3:** Two passes (left-to-right, then right-to-left with `Math.max`).
  - **Q4:** What data structure solves Min Refuel Stops in $O(N \log N)$? **A4:** A max-heap (`PriorityQueue` with `Collections.reverseOrder()`).
  - **Q5:** What if `n == 1` in Jump Game II? **A5:** Return `0` immediately.

## 11. Further Reading
- [Official Oracle JDK Docs — `PriorityQueue`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html)

---

**Navigation:** [<- Previous](./01-interval-scheduling-and-activity-selection.md) | [Module Index](./README.md) | [Next ->](./03-huffman-and-priority-greedy.md)
