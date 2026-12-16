# Greedy Proofs & Exchange Argument

> Make locally optimal choices and prove they never block a global optimum using exchange arguments and stays-ahead invariants.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [Complexity & Analysis](../03-complexity-and-analysis/README.md), [Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md) |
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
- **Definition:** A greedy algorithm builds a solution step by step, always committing to the choice that looks best under a local criterion without reconsidering past decisions. Unlike Dynamic Programming, greedy never branches over multiple subproblem choices.
- **Problem-Statement Signals:**
  - *Maximize count / minimize cost / optimal ordering* -> Check whether sorting by a single key or ratio makes one choice strictly dominate another.
  - *Sequential decisions with no future regret* -> If picking the locally best item never invalidates a feasible optimal completion, greedy applies.
  - *Constraint cue* -> $N \le 10^5$ or $10^6$ where $O(N^2)$ DP times out, pushing toward $O(N \log N)$ sort + linear scan.

## 2. Core Idea & Intuition
A greedy heuristic is only a guess until you prove it correct. Two proof templates cover almost every interview greedy problem:

```
Exchange Argument:
  Suppose optimal solution O differs from greedy G.
  Find the first inversion (b before a) in O where G puts a before b.
  Swap a and b in O  -->  O' remains feasible and cost(O') <= cost(O).
  Repeat until O transforms into G without worsening the objective!

Stays-Ahead Proof:
  Show by induction on step k that after k choices,
  greedy's partial state is at least as favorable as ANY optimal solution's state at step k.
```

When does greedy **fail**? When two items interact non-linearly (e.g., 0/1 Knapsack weights where a high-ratio item blocks two medium items that fill the capacity completely, or coin denominations `{1, 3, 4}` for target `6`).

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Arrays.sort(T[], Comparator)` | Sort indices or objects by greedy key | $O(N \log N)$ | Never use `(a, b) -> a - b`; use `Integer.compare` or `Long.compare` |
| `Arrays.sort(int[])` | Primitive dual-pivot quicksort | $O(N \log N)$ avg | Cannot take a custom `Comparator`; sort index array `Integer[]` or `int[][]` instead |
| `Long.compare(x, y)` | Overflow-safe cross-multiplication comparison | $O(1)$ | Always cast products `(long) a * b` before comparing ratios |
| `PriorityQueue<T>` | Dynamic greedy selection when keys change or arrive online | $O(\log N)$ | `remove(Object)` is $O(N)$; use lazy deletion or DSU for slots |

## 4. The Template(s)
```java
// dsa/templates/GreedyExchangeSortTemplate.java
// Sort items by an exchange-argument comparator, then scan once.
import java.util.Arrays;

public final class GreedyExchangeSortTemplate {
    public static long solveByRatio(int[] duration, int[] weight) {
        int n = duration.length;
        Integer[] order = new Integer[n];
        for (int i = 0; i < n; i++) order[i] = i;

        // Exchange condition: place i before j if weight[i]/duration[i] > weight[j]/duration[j]
        Arrays.sort(order, (i, j) -> Long.compare(
                (long) weight[j] * duration[i],
                (long) weight[i] * duration[j]
        ));

        long elapsed = 0L;
        long total = 0L;
        for (int idx : order) {
            elapsed += duration[idx];
            total += elapsed * weight[idx];
        }
        return total;
    }
}
```

## 5. Variations & How the Template Changes
- **Two-Array Matching:** Sort both arrays ascending and advance two pointers (`assignCookies`).
- **Difference Key:** When splitting $2N$ items between two options $A$ and $B$, sort by `costA - costB` ascending (`minTwoCityCost`).
- **Slot Allocation with Deadlines:** Sort by profit descending and assign each job to the latest free slot $\le \text{deadline}$ using DSU path compression (`maxJobProfit`).

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N)$ | $O(1)$ | Linear scan when no sorting is needed (e.g., exact change) |
| **Average** | $O(N \log N)$ | $O(N)$ | Dominated by sorting `Integer[]` or `int[][]` |
| **Worst** | $O(N \log N)$ | $O(N)$ | TimSort for objects is guaranteed $O(N \log N)$ worst-case |

## 7. Practice Problems

### Problem 1: Assign Cookies to Children (`Easy` | Pattern: `Greedy Choice / Sorting`)

> **See also:** LeetCode 455 (Assign Cookies)

**Statement:**  
You have $n$ children, where child $i$ has a minimum greed threshold `greed[i]`, and $m$ cookies, where cookie $j$ has size `sizes[j]`. Each child can receive at most one cookie, and child $i$ is satisfied only if `sizes[j] >= greed[i]`. Return the maximum number of children you can satisfy.

**Examples:**
- **Example 1:** `greed = [1, 2, 3]`, `sizes = [1, 1]` -> `output = 1` (*Explanation: Only one child with greed `1` can be satisfied by a cookie of size `1`.*)
- **Example 2:** `greed = [1, 2]`, `sizes = [1, 2, 3]` -> `output = 2` (*Explanation: Cookie `1` satisfies child `1`, and cookie `2` satisfies child `2`.*)

**Constraints:**
- $0 \le n, m \le 3 \times 10^4$
- $1 \le \text{greed}[i], \text{sizes}[j] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Satisfying the least greedy child first preserves larger cookies for greedier children.
2. **Data structure:** Two sorted arrays + two pointers.
3. **Algorithm sketch:** Sort `greed` and `sizes` ascending. Scan `sizes`; whenever `sizes[j] >= greed[i]`, satisfy child `i` and advance both pointers; otherwise discard cookie `j`.

</details>

**Approach:**  
By an exchange argument, if an optimal matching pairs the least greedy satisfied child with a larger cookie while a smaller sufficient cookie goes unused or to someone else, swapping the cookies keeps both children satisfied. Sorting both arrays and matching greedily from smallest to largest takes $O(n \log n + m \log m)$ time, beating $O(n \cdot m)$ or exponential bipartite matching.

```java
// dsa/problems/greedy/AssignCookies.java
public static int assignCookies(int[] g, int[] s) {
    int[] greed = g.clone();
    int[] sizes = s.clone();
    Arrays.sort(greed);
    Arrays.sort(sizes);
    int i = 0;
    int j = 0;
    while (i < greed.length && j < sizes.length) {
        if (sizes[j] >= greed[i]) {
            i++;
        }
        j++;
    }
    return i;
}
```

**Dry Run:**  
`greed = [1, 2, 3]`, `sizes = [1, 1]`.  
- `i = 0, j = 0`: `sizes[0] (1) >= greed[0] (1)` -> `i = 1, j = 1`.  
- `i = 1, j = 1`: `sizes[1] (1) < greed[1] (2)` -> `j = 2`.  
Loop ends; return `i = 1`.

**Complexity:**
- **Time:** $O(n \log n + m \log m)$ — sorting both arrays plus a single two-pointer pass.
- **Space:** $O(n + m)$ — cloning inputs to avoid mutating caller arrays (or $O(\log n + \log m)$ if in-place mutation is allowed).

**Edge Cases Checklist:**
- [ ] Empty `greed` or empty `sizes` returns `0`
- [ ] All cookies smaller than `min(greed)` returns `0`
- [ ] Duplicate greed values and duplicate cookie sizes

**Follow-Up Variations:**
- *Each child requires two cookies whose sum meets `greed[i]`:* No longer solvable by simple 2-pointer; requires matching or DP depending on bounds.

**Also Solve:** [Minimum Intervals to Remove](./01-interval-scheduling-and-activity-selection.md#problem-2-minimum-intervals-to-remove-for-non-overlap-medium--pattern-earliest-end-time-removal-count)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~14 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Lemonade Stand Exact Change (`Easy` | Pattern: `Greedy Change / Value Dominance`)

> **See also:** LeetCode 860 (Lemonade Change)

**Statement:**  
A vendor sells drinks for `5` units each. Customers stand in a queue and pay one by one with a `5`, `10`, or `20` bill. Starting with no change in the register, determine whether you can return exact change to every customer in the given order.

**Examples:**
- **Example 1:** `bills = [5, 5, 5, 10, 20]` -> `output = true` (*Explanation: After three `5`s, a `10` takes one `5` back, leaving two `5`s and one `10`. The `20` takes one `10` + one `5`.*)
- **Example 2:** `bills = [5, 5, 10, 10, 20]` -> `output = false` (*Explanation: Before the `20`, you have zero `5`s and two `10`s, so you cannot make `15` change.*)

**Constraints:**
- $0 \le \text{bills.length} \le 10^5$
- $\text{bills}[i] \in \{5, 10, 20\}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `5`-unit bills are strictly more versatile than `10`-unit bills.
2. **Data structure:** Two integer counters `fives` and `tens` (`20` bills are never used for change).
3. **Algorithm sketch:** When returning `15` for a `20` bill, prefer `10 + 5` over `5 + 5 + 5` whenever `tens > 0`.

</details>

**Approach:**  
A `10` bill can only be used as part of `15` change, whereas two `5` bills can make `10` or contribute to `15`. By dominance, preserving `5` bills is never worse than keeping `10` bills. Using `10 + 5` before `5 + 5 + 5` when handling a `20` guarantees we keep the maximum possible number of `5`s for future customers.

```java
// dsa/problems/greedy/LemonadeChange.java
public static boolean lemonadeChange(int[] bills) {
    int fives = 0;
    int tens = 0;
    for (int bill : bills) {
        if (bill == 5) {
            fives++;
        } else if (bill == 10) {
            if (fives == 0) return false;
            fives--;
            tens++;
        } else {
            if (tens > 0 && fives > 0) {
                tens--;
                fives--;
            } else if (fives >= 3) {
                fives -= 3;
            } else {
                return false;
            }
        }
    }
    return true;
}
```

**Dry Run:**  
`bills = [5, 5, 5, 10, 20]`:  
- `5, 5, 5` -> `fives = 3, tens = 0`  
- `10` -> `fives = 2, tens = 1`  
- `20` -> `tens > 0 && fives > 0` -> `fives = 1, tens = 0` -> returns `true`.

**Complexity:**
- **Time:** $O(n)$ — single pass over `bills`.
- **Space:** $O(1)$ — two integer counters.

**Edge Cases Checklist:**
- [ ] Empty array returns `true`
- [ ] First bill is `10` or `20` returns `false`
- [ ] Multiple `20`s when `tens == 0` and `fives >= 3`

**Follow-Up Variations:**
- *Arbitrary denominations where greedy fails (e.g., `{1, 3, 4}`):* Must use DP or state search instead of greedy value dominance.

**Also Solve:** [Circular Fuel Tour](./02-jump-game-and-gas-station-style.md#problem-3-circular-fuel-tour-medium--pattern-circular-prefix-reset)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`<1 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Minimum Weighted Completion Time (`Medium` | Pattern: `Exchange Argument (Ratio / Product)`)

**Statement:**  
You are given $n$ jobs. Job $i$ takes `duration[i]` time units to execute without interruption on a single machine and has priority weight `weight[i]`. If the jobs are executed in some order, let $C_i$ be the completion time of job $i$ (the sum of durations of all jobs up to and including $i$). Return the minimum possible weighted completion sum $\sum_{i=0}^{n-1} \text{weight}[i] \cdot C_i$.

**Examples:**
- **Example 1:** `duration = [3, 1]`, `weight = [1, 2]` -> `output = 6` (*Explanation: Doing job `1` first gives $1 \cdot 2 + (1 + 3) \cdot 1 = 6$, better than $3 \cdot 1 + 4 \cdot 2 = 11$.*)
- **Example 2:** `duration = [2, 4, 1]`, `weight = [1, 2, 3]` -> `output = 20` (*Explanation: Ratios $w/d$ are $0.5, 0.5, 3.0$; scheduling job `2` first yields $1\cdot 3 + 3\cdot 1 + 7\cdot 2 = 20$.*)

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le \text{duration}[i], \text{weight}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Swapping two adjacent jobs $A$ and $B$ only changes the contribution of $A$ and $B$.
2. **Data structure:** Index array `Integer[]` sorted with a custom comparator.
3. **Algorithm sketch:** Compare `weight[B] * duration[A]` vs `weight[A] * duration[B]` using `Long.compare` to avoid floating-point inaccuracy and integer overflow.

</details>

**Approach:**  
Consider two adjacent jobs $A$ (before) and $B$ (after) starting at time $T$. Their combined cost is $w_A(T + d_A) + w_B(T + d_A + d_B)$. Swapping them changes the cost by $w_A d_B - w_B d_A$. Thus $A$ should precede $B$ whenever $w_A d_B \ge w_B d_A$, i.e., $w_A / d_A \ge w_B / d_B$ (Smith's Rule). Cross-multiplying with `long` avoids floating-point precision loss.

```java
// dsa/problems/greedy/MinWeightedCompletionTime.java
public static long minWeightedCompletionTime(int[] duration, int[] weight) {
    int n = duration.length;
    Integer[] idx = new Integer[n];
    for (int i = 0; i < n; i++) idx[i] = i;

    Arrays.sort(idx, (a, b) -> Long.compare(
            (long) weight[b] * duration[a],
            (long) weight[a] * duration[b]
    ));

    long time = 0L;
    long total = 0L;
    for (int i : idx) {
        time += duration[i];
        total += time * weight[i];
    }
    return total;
}
```

**Dry Run:**  
`duration = [2, 4, 1]`, `weight = [1, 2, 3]`:  
Sorted order of indices: `[2, 0, 1]` (or `[2, 1, 0]` since `0` and `1` tie).  
- `i = 2`: `time = 1`, `total = 1 * 3 = 3`  
- `i = 0`: `time = 3`, `total = 3 + 3 * 1 = 6`  
- `i = 1`: `time = 7`, `total = 6 + 7 * 2 = 20`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting the index array.
- **Space:** $O(n)$ — `Integer[]` index array and TimSort scratch space.

**Edge Cases Checklist:**
- [ ] Single job ($n = 1$)
- [ ] Equal ratios $w_i / d_i$ (any tie-break gives identical sum)
- [ ] Large $n = 10^5$ requires `long` for both `time` and `total`

**Follow-Up Variations:**
- *Jobs with release times:* Becomes NP-hard in general; requires branch-and-bound or DP for small $n$.

**Also Solve:** [Largest Number Formed by Concatenation](./04-greedy-on-strings-and-arrays.md#problem-4-largest-number-formed-by-concatenation-medium--pattern-custom-string-exchange-sort)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~46 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Two-City Dispatch Cost Minimization (`Medium` | Pattern: `Exchange Argument (2-Choice Difference)`)

> **See also:** LeetCode 1029 (Two City Scheduling)

**Statement:**  
A company must send $2n$ engineers to a conference: exactly $n$ to City A and $n$ to City B. Sending engineer $i$ to City A costs `costs[i][0]` and to City B costs `costs[i][1]`. Return the minimum total travel cost.

**Examples:**
- **Example 1:** `costs = [[10, 20], [30, 200], [400, 50], [30, 20]]` -> `output = 110` (*Explanation: Send `0` and `1` to A ($10 + 30$), and `2` and `3` to B ($50 + 20$), totaling `110`.*)
- **Example 2:** `costs = [[259, 770], [448, 54], [926, 667], [184, 139], [840, 118], [577, 469]]` -> `output = 1859`

**Constraints:**
- $2 \le \text{costs.length} \le 10^5$, $\text{costs.length}$ is even
- $1 \le \text{costs}[i][0], \text{costs}[i][1] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sending everyone to City B first gives a baseline cost; switching engineer $i$ from B to A changes the cost by `costs[i][0] - costs[i][1]`.
2. **Data structure:** Sorted copy of `costs`.
3. **Algorithm sketch:** Sort by `a[0] - a[1]` ascending using `Integer.compare`. Send the first $n$ to A and the remaining $n$ to B.

</details>

**Approach:**  
Imagine sending all $2n$ engineers to City B for a base cost of $\sum \text{costs}[i][1]$. To meet the quota, we must pick $n$ engineers to move to City A; moving engineer $i$ adds `costs[i][0] - costs[i][1]` to the total. Clearly, picking the $n$ engineers with the smallest (most negative) delta minimizes the total cost.

```java
// dsa/problems/greedy/TwoCityDispatch.java
public static int minTwoCityCost(int[][] costs) {
    int totalN = costs.length;
    int n = totalN / 2;
    int[][] copy = new int[totalN][];
    for (int i = 0; i < totalN; i++) copy[i] = costs[i].clone();

    Arrays.sort(copy, (a, b) -> Integer.compare(a[0] - a[1], b[0] - b[1]));
    int sum = 0;
    for (int i = 0; i < n; i++) sum += copy[i][0];
    for (int i = n; i < totalN; i++) sum += copy[i][1];
    return sum;
}
```

**Dry Run:**  
`costs = [[10, 20], [30, 200], [400, 50], [30, 20]]`.  
Deltas (`A - B`): `-10, -170, +350, +10`.  
Sorted order: `[30, 200] (-170), [10, 20] (-10), [30, 20] (+10), [400, 50] (+350)`.  
First 2 to A: `30 + 10 = 40`; last 2 to B: `20 + 50 = 70`. Total = `110`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting $2n$ pairs.
- **Space:** $O(n)$ — defensive copy of references and TimSort buffer.

**Edge Cases Checklist:**
- [ ] $2n = 2$ (1 to A, 1 to B)
- [ ] Identical deltas across all engineers
- [ ] Overflow-safe `Integer.compare` in comparator

**Follow-Up Variations:**
- *Three cities with quotas $n_A + n_B + n_C = 3n$:* Cannot be solved by a single 1D sort; requires min-cost max-flow or 2D DP / priority-queue exchange.

**Also Solve:** [Maximum Profit Job Sequencing with Deadlines](#problem-5-maximum-profit-job-sequencing-with-deadlines-hard--pattern-exchange-argument-deadline--penalty)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~117 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Maximum Profit Job Sequencing with Deadlines (`Hard` | Pattern: `Exchange Argument (Deadline + Penalty)`)

**Statement:**  
You are given $n$ jobs. Each job $i$ takes `1` unit of time, must finish on or before integer deadline `deadlines[i]` ($\ge 1$), and yields positive reward `profits[i]`. Only one job can run in each unit time slot $[0, 1], [1, 2], \dots$. Return the maximum total profit achievable.

**Examples:**
- **Example 1:** `deadlines = [4, 1, 1, 1]`, `profits = [20, 10, 40, 30]` -> `output = 60` (*Explanation: Schedule job `2` (profit `40`) in slot `1` and job `0` (profit `20`) in slot `4`, total `60`.*)
- **Example 2:** `deadlines = [2, 1, 2, 1, 3]`, `profits = [100, 19, 27, 25, 15]` -> `output = 142` (*Explanation: Run jobs `0` (`100`), `2` (`27`), and `4` (`15`).*)

**Constraints:**
- $0 \le n \le 10^5$
- $1 \le \text{deadlines}[i], \text{profits}[i] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Always schedule higher-profit jobs as late as possible before their deadline so earlier slots stay free for tighter-deadline jobs.
2. **Data structure:** Sort indices by profit descending + Disjoint Set Union (path compression) over slots `0..maxD`.
3. **Algorithm sketch:** For each job in descending profit order, `slot = find(min(deadline, maxD))`. If `slot > 0`, claim `slot`, add `profit`, and union `slot` with `find(slot - 1)`.

</details>

**Approach:**  
By the matroid / exchange property of unit-time job scheduling, sorting by profit descending and placing each job in the latest available slot $\le \min(\text{deadline}, n)$ is optimal. A naive backward scan for a free slot takes $O(n^2)$ worst case; path-compressed slot pointers (`parent[slot] = findSlot(parent, slot - 1)`) reduce slot lookup to nearly $O(1)$ amortized.

```java
// dsa/problems/greedy/MaxProfitJobSequencing.java
public static long maxJobProfit(int[] deadlines, int[] profits) {
    int n = deadlines.length;
    if (n == 0) return 0L;
    int maxD = 0;
    Integer[] idx = new Integer[n];
    for (int i = 0; i < n; i++) {
        idx[i] = i;
        maxD = Math.max(maxD, Math.min(deadlines[i], n));
    }
    Arrays.sort(idx, (a, b) -> Integer.compare(profits[b], profits[a]));

    int[] parent = new int[maxD + 1];
    for (int i = 0; i <= maxD; i++) parent[i] = i;

    long totalProfit = 0L;
    for (int i : idx) {
        int slot = findSlot(parent, Math.min(deadlines[i], maxD));
        if (slot > 0) {
            totalProfit += profits[i];
            parent[slot] = findSlot(parent, slot - 1);
        }
    }
    return totalProfit;
}

private static int findSlot(int[] parent, int x) {
    int root = x;
    while (parent[root] != root) root = parent[root];
    while (parent[x] != root) {
        int next = parent[x];
        parent[x] = root;
        x = next;
    }
    return root;
}
```

**Dry Run:**  
`deadlines = [4, 1, 1, 1]`, `profits = [20, 10, 40, 30]`.  
`maxD = 4`. Profit-sorted indices: `[2 (40, d=1), 3 (30, d=1), 0 (20, d=4), 1 (10, d=1)]`.  
- Job `2`: `findSlot(1) = 1 > 0` -> `total = 40`, `parent[1] = 0`.  
- Job `3`: `findSlot(1) = 0` -> skip.  
- Job `0`: `findSlot(4) = 4 > 0` -> `total = 60`, `parent[4] = 3`.  
- Job `1`: `findSlot(1) = 0` -> skip. Return `60`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting dominates; DSU slot queries are $O(n \cdot \alpha(n))$.
- **Space:** $O(n)$ — index array and `parent` array of size $\le n + 1$.

**Edge Cases Checklist:**
- [ ] Empty input returns `0`
- [ ] Deadlines larger than $n$ capped to $n$ (`Math.min(deadlines[i], n)`)
- [ ] Total profit exceeds `Integer.MAX_VALUE` (use `long`)

**Follow-Up Variations:**
- *Alternative $O(n \log n)$ solution without DSU:* Sort by deadline ascending and maintain a min-heap of selected profits; when `heap.size() > deadline`, pop the smallest profit.

**Also Solve:** [Maximum Courses Taken Before Deadlines](./03-huffman-and-priority-greedy.md#problem-4-maximum-courses-taken-before-deadlines-medium--pattern-sort--min-heap-bounded-window)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~81 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using subtraction `(a, b) -> a - b` in comparators | Integer overflow flips sort order on large negative/positive values | Always use `Integer.compare(a, b)` or `Long.compare(a, b)` |
| Floating-point division for ratios (`w / d`) | Rounding errors break tie-breaking and exchange order | Cross-multiply as `long`: `(long) wB * dA` vs `(long) wA * dB` |
| Assuming greedy works without an exchange proof | Fails on coupled constraints (e.g., 0/1 Knapsack, arbitrary coin change) | Test small counterexamples or prove swap invariance first |

## 9. Interview Questions & Answers
<details>
<summary>1. How do you distinguish a Greedy problem from a Dynamic Programming problem?</summary>

If you can prove that a single local choice (e.g., earliest end time, largest ratio, smallest difference) can always be swapped into any optimal solution without hurting feasibility or the objective, greedy works in $O(N \log N)$ or $O(N)$. If the best choice depends on the remaining capacity or future subproblem state (where two items together beat one locally best item), you need DP.

</details>

<details>
<summary>2. Why use `Integer[]` or `int[][]` instead of `int[]` when sorting with a custom comparator in Java?</summary>

Java's `Arrays.sort(int[])` only supports natural ascending order on primitives and cannot accept a `Comparator`. Sorting `Integer[]` indices or `int[][]` pairs uses TimSort ($O(N \log N)$ worst-case) and avoids mutating multiple parallel arrays out of sync.

</details>

## 10. Quick Revise Card
- **Recognise:** Optimal ordering, matching, or quota splitting with $N \le 10^5$ and a clear swap/dominance property.
- **Core Template (~10 lines):**
```java
Integer[] idx = new Integer[n];
for (int i = 0; i < n; i++) idx[i] = i;
Arrays.sort(idx, (a, b) -> Long.compare((long) w[b] * d[a], (long) w[a] * d[b]));
long time = 0, ans = 0;
for (int i : idx) { time += d[i]; ans += time * w[i]; }
```
- **Complexity:** Time $O(N \log N)$ | Space $O(N)$
- **Three Pitfalls:** (1) Comparator subtraction overflow (2) Float precision on ratios (3) Skipping counterexample checks.
- **60-Second Spoken Recap:** "Greedy commits to a locally optimal choice without backtracking. To trust it, I either prove an exchange argument—swapping an out-of-order pair in an optimal solution never worsens it—or a stays-ahead invariant. In Java, I sort an index array or pair array with `Integer.compare` or `Long.compare` cross-multiplication, then run a single linear pass."
- **Flashcards:**
  - **Q1:** What are the two standard greedy proof techniques? **A1:** Exchange argument and stays-ahead induction.
  - **Q2:** How do you compare `wA / dA` vs `wB / dB` safely in Java? **A2:** `Long.compare((long) wB * dA, (long) wA * dB)`.
  - **Q3:** Why does `LemonadeChange` prefer `10 + 5` over `5 + 5 + 5`? **A3:** `5`s are strictly more versatile; preserving `5`s dominates keeping `10`s.
  - **Q4:** How do you optimize Job Sequencing slot lookup from $O(N^2)$ to $O(N \log N)$? **A4:** Path-compressed DSU over slots `0..min(maxD, n)`.
  - **Q5:** What is the complexity of `Arrays.sort(T[], Comparator)`? **A5:** $O(N \log N)$ worst-case time, $O(N)$ worst-case space (TimSort).

## 11. Further Reading
- [Official Oracle JDK Docs — `Arrays.sort`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)
- [Shared Toolbox (`01-java-toolbox/00-shared-classes.md`)](../01-java-toolbox/00-shared-classes.md)

---

**Navigation:** [<- Previous](../16-dynamic-programming/README.md) | [Module Index](./README.md) | [Next ->](./01-interval-scheduling-and-activity-selection.md)
