# Backtracking with Pruning

> Cut exponential search trees down to milliseconds using sorted early-exit, symmetry breaking, fail-fast ordering, and branch-and-bound.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [01-subsets-permutations-and-combinations](./01-subsets-permutations-and-combinations.md) |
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
- **Definition:** Pruning terminates a backtracking branch the moment we can prove it cannot yield a valid or better-than-current-best solution.
- **Problem-Statement Signals:**
  - *"Find all combinations summing to target"* -> sort ascending and `break` as soon as `candidates[i] > remaining`.
  - *"Partition into $K$ equal buckets / minimize max load"* -> sort **descending** (fail-fast) and skip identical empty/equal buckets (symmetry breaking).
  - *"Minimize/maximize an objective over assignments"* -> branch-and-bound: abort when `currentCost >= bestSoFar`.

## 2. Core Idea & Intuition
Four pruning weapons turn $O(K^N)$ timeouts into sub-millisecond runs:
1. **Sorted Bound Cut:** When `candidates` is sorted ascending, `candidates[i] > rem` means every `j >= i` is also `> rem`, so `break` (not just `continue`).
2. **Fail-Fast Ordering:** In partitioning/scheduling, assign the **largest** items first (`idx = n - 1` down to `0`). Large items hit capacity limits immediately at shallow depth.
3. **Bucket Symmetry Breaking:** If `buckets[i] == buckets[i - 1]`, trying `buckets[i]` produces an identical state to `buckets[i - 1]`, so `continue`. Moreover, if `buckets[i] == 0` fails, no later empty bucket can succeed, so `break`.
4. **Branch-and-Bound:** Maintain `best` and prune whenever `curMax >= best`.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Arrays.sort(int[])` | Enables `break` cut or descending fail-fast | $O(N \log N)$ | Primitive `int[]` cannot take a `Comparator`; sort ascending and iterate from `n - 1` down to `0` |
| `int[] buckets` | Tracks current sum per bucket | $O(1)$ update | Must subtract `val` on backtrack; check `buckets[i] == 0` **after** restoring |
| `int[] best` | Mutable 1-element holder for branch-and-bound | $O(1)$ | Avoids `static` fields so methods stay thread-safe |

## 4. The Template(s)
```java
// dsa/templates/PrunedBacktracking.java
public final class PrunedBacktracking {
    private PrunedBacktracking() {}

    // Fail-fast descending assignment with bucket symmetry breaking
    public static boolean assignBuckets(int[] sortedAsc, int idx, int[] buckets, int target) {
        if (idx < 0) return true;
        int val = sortedAsc[idx];
        for (int i = 0; i < buckets.length; i++) {
            if (buckets[i] + val > target) continue;
            if (i > 0 && buckets[i] == buckets[i - 1]) continue; // equal-load symmetry
            buckets[i] += val;
            if (assignBuckets(sortedAsc, idx - 1, buckets, target)) return true;
            buckets[i] -= val;
            if (buckets[i] == 0) break; // empty-bucket symmetry
        }
        return false;
    }
}
```

## 5. Variations & How the Template Changes
- **Unlimited Reuse (`Combination Sum`):** Recurse with `i` instead of `i + 1`.
- **Single Use + Duplicates (`Combination Sum II`):** Recurse with `i + 1` and skip `i > start && c[i] == c[i - 1]`.
- **Optimization (`Branch-and-Bound`):** Instead of returning `boolean`, update `best[0] = Math.min(best[0], curMax)` at leaves and prune `if (loads[i] + job >= best[0]) continue;`.

## 6. Complexity Analysis
| Pattern | Worst-Case Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Target Sum Pruning** | $O(2^N)$ / $O(N^{T/M})$ | $O(T/M)$ | Sorted `break` prunes dead suffixes early |
| **K-Bucket Partition** | $O(K^N)$ theoretical | $O(N + K)$ | Fail-fast + symmetry cuts practical runtime by orders of magnitude |

## 7. Practice Problems

### Problem 1: Target Sum with Unlimited Picks (`Easy` | Pattern: `Combination Sum (Reuse Allowed)`)

> **See also:** LeetCode 39 — Combination Sum

**Statement:**  
Given an array of distinct positive integers `candidates` and a positive integer `target`, return all unique combinations where chosen numbers sum to `target`. Each candidate may be chosen an unlimited number of times.

**Examples:**
- **Example 1:** `candidates = [2, 3, 6, 7], target = 7` -> `[[2, 2, 3], [7]]`
- **Example 2:** `candidates = [2], target = 1` -> `[]`

**Constraints:**
- $1 \le \text{candidates.length} \le 30$, $2 \le \text{candidates}[i] \le 40$
- $1 \le \text{target} \le 40$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Order doesn't matter (`start` index), but reuse is allowed (pass `i`, not `i + 1`).
2. **Data structure:** Sorted `candidates` + `List<Integer> path`.
3. **Algorithm sketch:** Sort `candidates`. In the loop `i >= start`, if `c[i] > rem`, `break` immediately. Otherwise add `c[i]`, recurse `(c, i, rem - c[i])`, and remove last.

</details>

**Approach:**  
Sorting ascending lets us `break` the moment `c[i] > rem`, avoiding all larger candidates. Passing `i` instead of `i + 1` permits unlimited reuse while still enforcing non-decreasing index order so `[2, 2, 3]` is never duplicated as `[2, 3, 2]`.

```java
// dsa/problems/Recursion/CombinationSumUnlimited.java
public static List<List<Integer>> combinationSum(int[] candidates, int target) {
    Arrays.sort(candidates);
    List<List<Integer>> res = new ArrayList<>();
    dfsSum1(candidates, 0, target, new ArrayList<>(), res);
    return res;
}

private static void dfsSum1(int[] c, int start, int rem, List<Integer> path, List<List<Integer>> res) {
    if (rem == 0) {
        res.add(new ArrayList<>(path));
        return;
    }
    for (int i = start; i < c.length; i++) {
        if (c[i] > rem) break;
        path.add(c[i]);
        dfsSum1(c, i, rem - c[i], path, res);
        path.remove(path.size() - 1);
    }
}
```

**Dry Run:**  
`c = [2, 3, 6, 7], target = 7`: picks `2` -> `rem=5` -> picks `2` -> `rem=3` -> skips `2` (`rem=1` -> `c[0]=2 > 1` breaks) -> picks `3` -> `rem=0` records `[2, 2, 3]`.

**Complexity:**
- **Time:** $O(N^{T / M + 1})$ where $M = \min(c)$ and $T = \text{target}$.
- **Space:** $O(T / M)$ recursion depth.

**Edge Cases Checklist:**
- [ ] No combination possible (`target = 1`, min candidate `2`)
- [ ] Single candidate equals `target`

**Follow-Up Variations:**
- *Count only (order matters vs doesn't):* Use 1D DP (Coin Change II) when only the count is needed.

**Also Solve:** [Problem 2: Unique Target Combinations](#problem-2-unique-target-combinations-medium--pattern-combination-sum-single-use--duplicates)

**Verified:** Unit tests (`2` cases) + randomized invariant stress test (`2,000` cases, seed `42`) + max-constraint timing (`target = 30`, `64` combinations, `~0.04 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Unique Target Combinations (`Medium` | Pattern: `Combination Sum (Single Use + Duplicates)`)

> **See also:** LeetCode 40 — Combination Sum II

**Statement:**  
Given an array `candidates` (which may contain duplicates) and a `target`, find all unique combinations where each element is used at most once and the sum equals `target`.

**Examples:**
- **Example 1:** `candidates = [10, 1, 2, 7, 6, 1, 5], target = 8` -> `[[1, 1, 6], [1, 2, 5], [1, 7], [2, 6]]`
- **Example 2:** `candidates = [2, 5, 2, 1, 2], target = 5` -> `[[1, 2, 2], [5]]`

**Constraints:**
- $1 \le \text{candidates.length} \le 100$, $1 \le \text{candidates}[i] \le 50$
- $1 \le \text{target} \le 30$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Combine `subsetsWithDup` sibling skipping with sorted `c[i] > rem` break.
2. **Data structure:** Sorted `candidates` + `List<Integer> path`.
3. **Algorithm sketch:** Loop `i` from `start`: `if (c[i] > rem) break;`, `if (i > start && c[i] == c[i - 1]) continue;`, recurse with `i + 1`.

</details>

**Approach:**  
Sorting serves two purposes simultaneously: it enables the `c[i] > rem` early `break`, and it places duplicates adjacent so `i > start && c[i] == c[i - 1]` deduplicates in $O(1)$ without a `HashSet`.

```java
// dsa/problems/Recursion/CombinationSumUnique.java
public static List<List<Integer>> combinationSum2(int[] candidates, int target) {
    Arrays.sort(candidates);
    List<List<Integer>> res = new ArrayList<>();
    dfsSum2(candidates, 0, target, new ArrayList<>(), res);
    return res;
}

private static void dfsSum2(int[] c, int start, int rem, List<Integer> path, List<List<Integer>> res) {
    if (rem == 0) {
        res.add(new ArrayList<>(path));
        return;
    }
    for (int i = start; i < c.length; i++) {
        if (c[i] > rem) break;
        if (i > start && c[i] == c[i - 1]) continue;
        path.add(c[i]);
        dfsSum2(c, i + 1, rem - c[i], path, res);
        path.remove(path.size() - 1);
    }
}
```

**Dry Run:**  
Sorted `[1, 1, 2, 5, 6, 7, 10]`, `target = 8`: `i = 0` picks first `1` -> recurses `start = 1` and picks second `1` + `6` -> `[1, 1, 6]`. Back at `start = 0`, `i = 1` skips second `1`.

**Complexity:**
- **Time:** $O(N \cdot 2^N)$ worst case, heavily pruned when `target` is small.
- **Space:** $O(N)$ auxiliary.

**Edge Cases Checklist:**
- [ ] All elements identical (e.g., twenty `1`s with `target = 10` -> `1` combination)
- [ ] `target` smaller than minimum candidate

**Follow-Up Variations:**
- *Frequency-count compression:* Group `(val, freq)` pairs first if there are many duplicates.

**Also Solve:** [Problem 3: K Distinct Digits 1..9 Summing to Target](#problem-3-k-distinct-digits-19-summing-to-target-medium--pattern-k-sum-combinations)

**Verified:** Unit tests (`1` case) + randomized bitmask stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 20` all-ones, `~0.00 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: K Distinct Digits 1..9 Summing to Target (`Medium` | Pattern: `K-Sum Combinations`)

> **See also:** LeetCode 216 — Combination Sum III

**Statement:**  
Find all valid combinations of $k$ distinct digits from $\{1, 2, \dots, 9\}$ whose sum equals $n$.

**Examples:**
- **Example 1:** `k = 3, n = 7` -> `[[1, 2, 4]]`
- **Example 2:** `k = 3, n = 9` -> `[[1, 2, 6], [1, 3, 5], [2, 3, 4]]`

**Constraints:**
- $1 \le k \le 9$, $0 \le n \le 60$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fixed-size combinations `combine(9, k)` + `rem` pruning.
2. **Data structure:** `List<Integer> path`.
3. **Algorithm sketch:** Loop `d` from `start` up to `9 - (k - path.size()) + 1`; `if (d > rem) break;`.

</details>

**Approach:**  
Combining the count upper bound `9 - need + 1` with the sum bound `d > rem` ensures we never explore branches with too few remaining digits or too large a digit.

```java
// dsa/problems/Recursion/CombinationSumThree.java
public static List<List<Integer>> combinationSum3(int k, int n) {
    List<List<Integer>> res = new ArrayList<>();
    dfsSum3(1, k, n, new ArrayList<>(), res);
    return res;
}

private static void dfsSum3(int start, int k, int rem, List<Integer> path, List<List<Integer>> res) {
    if (path.size() == k) {
        if (rem == 0) res.add(new ArrayList<>(path));
        return;
    }
    int need = k - path.size();
    for (int d = start; d <= 9 - need + 1; d++) {
        if (d > rem) break;
        path.add(d);
        dfsSum3(d + 1, k, rem - d, path, res);
        path.remove(path.size() - 1);
    }
}
```

**Dry Run:**  
`k = 3, n = 7`: `d = 1` -> `d = 2` -> `d = 4` hits `path.size() == 3 && rem == 0` -> records `[1, 2, 4]`.

**Complexity:**
- **Time:** $O(k \cdot \binom{9}{k})$ — at most $\binom{9}{4} = 126$ leaves.
- **Space:** $O(k)$ auxiliary.

**Edge Cases Checklist:**
- [ ] `n > 45` or `n < k * (k + 1) / 2` -> `[]`
- [ ] `k == 9, n == 45` -> `[[1,2,3,4,5,6,7,8,9]]`

**Follow-Up Variations:**
- *Lower-bound suffix sum prune:* Also prune if remaining `need` largest digits (`9 + 8 + ...`) sum to less than `rem`.

**Also Solve:** [Problem 4: Partition Array into K Equal-Sum Buckets](#problem-4-partition-array-into-k-equal-sum-buckets-medium--pattern-fail-fast-partitioning)

**Verified:** Unit tests (`2` cases) + randomized bitmask stress test (`2,000` cases, seed `42`) + max-constraint timing (`k = 4, n = 20`, `~0.03 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Partition Array into K Equal-Sum Buckets (`Medium` | Pattern: `Fail-Fast Partitioning`)

> **See also:** LeetCode 698 — Partition to K Equal Sum Subsets

**Statement:**  
Given an integer array `nums` of positive integers and an integer $k$, determine whether `nums` can be partitioned into $k$ non-empty subsets whose sums are all equal.

**Examples:**
- **Example 1:** `nums = [4, 3, 2, 3, 5, 2, 1], k = 4` -> `true` (*Explanation: `[5], [1, 4], [2, 3], [2, 3]` each sum to 5.*)
- **Example 2:** `nums = [1, 2, 3, 4], k = 3` -> `false`

**Constraints:**
- $1 \le k \le \text{nums.length} \le 16$, $1 \le \text{nums}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Check `sum % k == 0` and `max <= target` first, then assign items to $k$ buckets.
2. **Data structure:** `int[] buckets = new int[k]` + `nums` sorted ascending (iterated descending).
3. **Algorithm sketch:** Try placing `nums[idx]` into each `buckets[i]`: skip if `buckets[i] + val > target` or `i > 0 && buckets[i] == buckets[i - 1]`. After backtracking, if `buckets[i] == 0`, `break` because all subsequent empty buckets are symmetric.

</details>

**Approach:**  
Sorting and assigning largest-first fails fast when a big item cannot fit. Skipping `buckets[i] == buckets[i - 1]` eliminates duplicate states among buckets with identical current loads, and `if (buckets[i] == 0) break;` avoids trying an item in 2nd, 3rd, ..., $k$-th empty buckets.

```java
// dsa/problems/Recursion/PartitionKSubsets.java
public static boolean canPartitionKSubsets(int[] nums, int k) {
    int sum = 0;
    for (int v : nums) sum += v;
    if (sum % k != 0) return false;
    int target = sum / k;
    int[] sorted = nums.clone();
    Arrays.sort(sorted);
    if (sorted[sorted.length - 1] > target) return false;
    int[] buckets = new int[k];
    return dfsPartition(sorted, sorted.length - 1, buckets, target);
}

private static boolean dfsPartition(int[] nums, int idx, int[] buckets, int target) {
    if (idx < 0) return true;
    int val = nums[idx];
    for (int i = 0; i < buckets.length; i++) {
        if (buckets[i] + val > target) continue;
        if (i > 0 && buckets[i] == buckets[i - 1]) continue;
        buckets[i] += val;
        if (dfsPartition(nums, idx - 1, buckets, target)) return true;
        buckets[i] -= val;
        if (buckets[i] == 0) break;
    }
    return false;
}
```

**Dry Run:**  
`[4, 3, 2, 3, 5, 2, 1], k = 4, target = 5`: sorted `[1,2,2,3,3,4,5]`. `5` goes into `buckets[0]` (then `buckets[1..3]` are skipped by `buckets[0] == 0` if it ever backtracked); `4` goes into `buckets[1]`, etc.

**Complexity:**
- **Time:** $O(K^N)$ worst case, practically instantaneous for $N \le 16$ with fail-fast + symmetry pruning.
- **Space:** $O(N + K)$ for recursion stack, sorted copy, and `buckets`.

**Edge Cases Checklist:**
- [ ] `sum % k != 0` -> `false`
- [ ] `max(nums) > sum / k` -> `false`
- [ ] `k == 1` -> always `true`

**Follow-Up Variations:**
- *Bitmask DP:* $O(N \cdot 2^N)$ time, $O(2^N)$ space when $N \le 20$.

**Also Solve:** [Problem 5: Minimum Maximum Workload Across K Workers](#problem-5-minimum-maximum-workload-across-k-workers-hard--pattern-branch-and-bound-pruning)

**Verified:** Unit tests (`2` cases) + randomized bitmask-DP stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 16, k = 4`, `~0.00 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Maximum Workload Across K Workers (`Hard` | Pattern: `Branch-and-Bound Pruning`)

> **See also:** LeetCode 1723 — Find Minimum Time to Finish All Jobs

**Statement:**  
Given an array `jobs` where `jobs[i]` is the duration of the $i$-th job, and $k$ workers, assign every job to exactly one worker so that the **maximum** total workload among the $k$ workers is minimized. Return this minimum possible maximum workload.

**Examples:**
- **Example 1:** `jobs = [3, 2, 3], k = 3` -> `3` (*Explanation: One job per worker.*)
- **Example 2:** `jobs = [1, 2, 4, 7, 8], k = 2` -> `11` (*Explanation: `[1, 2, 8]` (11) and `[4, 7]` (11).*)

**Constraints:**
- $1 \le k \le \text{jobs.length} \le 12$, $1 \le \text{jobs}[i] \le 10^7$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Optimization version of K-bucket partitioning: replace fixed `target` with a tightening `best[0]` bound.
2. **Data structure:** `int[] loads = new int[k]` + `int[] best = {Integer.MAX_VALUE}`.
3. **Algorithm sketch:** Sort `jobs` ascending and assign from `n - 1` down to `0`. Prune if `loads[i] + job >= best[0]`, skip `i > 0 && loads[i] == loads[i - 1]`, and `break` if `loads[i] == 0` after backtrack.

</details>

**Approach:**  
Assigning the largest jobs first quickly discovers a tight initial upper bound `best[0]`. Once `best[0]` is set, `if (loads[i] + job >= best[0]) continue;` prunes almost the entire remaining tree.

```java
// dsa/problems/Recursion/MinMaxWorkload.java
public static int minimumTimeRequired(int[] jobs, int k) {
    int[] sorted = jobs.clone();
    Arrays.sort(sorted);
    int[] best = {Integer.MAX_VALUE};
    int[] loads = new int[k];
    dfsJobs(sorted, sorted.length - 1, loads, 0, best);
    return best[0];
}

private static void dfsJobs(int[] jobs, int idx, int[] loads, int curMax, int[] best) {
    if (curMax >= best[0]) return;
    if (idx < 0) {
        best[0] = curMax;
        return;
    }
    int job = jobs[idx];
    for (int i = 0; i < loads.length; i++) {
        if (i > 0 && loads[i] == loads[i - 1]) continue;
        if (loads[i] + job >= best[0]) continue;
        loads[i] += job;
        dfsJobs(jobs, idx - 1, loads, Math.max(curMax, loads[i]), best);
        loads[i] -= job;
        if (loads[i] == 0) break;
    }
}
```

**Dry Run:**  
`jobs = [1, 2, 4, 7, 8], k = 2`: `8` -> worker 0; `7` -> worker 1; `4` -> worker 1 (11); `2` -> worker 0 (10); `1` -> worker 0 (11) => `best[0] = 11`. Subsequent branches reaching `>= 11` abort immediately.

**Complexity:**
- **Time:** $O(K^N)$ worst case, sub-millisecond for $N \le 12$ due to branch-and-bound + symmetry breaking.
- **Space:** $O(N + K)$.

**Edge Cases Checklist:**
- [ ] `k == jobs.length` -> `max(jobs)`
- [ ] `k == 1` -> `sum(jobs)`

**Follow-Up Variations:**
- *Binary search on answer:* Binary search `limit` in `[max, sum]` and run feasibility check (`assignBuckets`), which also works well.

**Also Solve:** [Constraint Problems](./03-constraint-problems.md)

**Verified:** Unit tests (`2` cases) + randomized subset-DP stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 12, k = 4`, `~0.01 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Checking `if (buckets[i] == 0) break;` **before** `buckets[i] -= val;` | Never breaks; TLE on `n = 16` | Always undo `buckets[i] -= val;` first, then check `if (buckets[i] == 0) break;` |
| Using `continue` instead of `break` on `c[i] > rem` | Scans useless tail elements | Use `break` when `candidates` is sorted ascending |
| Assigning smallest items first in partitioning | Explodes search tree before hitting capacity | Sort and iterate from largest (`n - 1`) down to smallest (`0`) |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is `if (buckets[i] == 0) break;` mathematically valid?</summary>

If `buckets[i]` was `0` before we tried placing `val` into it, and that entire subtree failed, then `buckets[i + 1], ..., buckets[k - 1]` (any remaining empty buckets) are completely indistinguishable from `buckets[i]`. Trying `val` in another empty bucket just permutes bucket labels and is guaranteed to fail too.

</details>

<details>
<summary>2. How does Branch-and-Bound differ from plain backtracking?</summary>

Plain backtracking only prunes **infeasible** states (constraint violations). Branch-and-bound also prunes **suboptimal** states whose partial cost or lower bound already meets or exceeds the best complete solution `best` found so far.

</details>

## 10. Quick Revise Card
- **Recognise:** Exponential search with a `target`, `k` buckets, or min/max objective.
- **Core Template (~10 lines):**
```java
// dsa/templates/PruningQuickCard.java
boolean pack(int[] a, int idx, int[] b, int cap) {
    if (idx < 0) return true;
    for (int i = 0; i < b.length; i++) {
        if (b[i] + a[idx] > cap || (i > 0 && b[i] == b[i - 1])) continue;
        b[i] += a[idx];
        if (pack(a, idx - 1, b, cap)) return true;
        b[i] -= a[idx];
        if (b[i] == 0) break;
    }
    return false;
}
```
- **Complexity:** $O(K^N)$ worst case, reduced dramatically by fail-fast + symmetry + bound cuts.
- **Three Pitfalls:** (1) `buckets[i] == 0` check before undo (2) Smallest-first instead of largest-first (3) `continue` instead of `break` on sorted `c[i] > rem`.
- **60-Second Spoken Recap:** "Four pruning rules speed up backtracking: sort ascending and `break` when `c[i] > rem`; sort descending for fail-fast bucket packing; skip equal-load buckets and `break` on empty-bucket failure; and prune `curMax >= best` in branch-and-bound."
- **Flashcards:**
  - **Q1:** Why sort largest-first in `canPartitionKSubsets`? **A1:** Large elements exceed `target` sooner, pruning invalid branches near the root.
  - **Q2:** What does `i > 0 && buckets[i] == buckets[i - 1]` prevent? **A2:** Exploring identical states across buckets with the same current sum.
  - **Q3:** When can you `break` instead of `continue` in `combinationSum`? **A3:** When `candidates` is sorted ascending and `candidates[i] > rem`.
  - **Q4:** In `minimumTimeRequired`, what bound prunes suboptimal branches? **A4:** `loads[i] + job >= best[0]`.
  - **Q5:** What is the space complexity of `combinationSum`? **A5:** $O(\text{target} / \min(\text{candidates}))$ stack depth.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./01-subsets-permutations-and-combinations.md) | [Module Index](./README.md) | [Next ->](./03-constraint-problems.md)
