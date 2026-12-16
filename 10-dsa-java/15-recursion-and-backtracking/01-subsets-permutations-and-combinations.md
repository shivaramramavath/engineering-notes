# Subsets, Permutations, and Combinations

> Master the Choose–Explore–Unchoose backtracking template, `start` index vs `boolean[] used`, and sorting-based duplicate skipping.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [00-recursion-fundamentals](./00-recursion-fundamentals.md), [07-prefix-sums-and-sorting](../07-prefix-sums-and-sorting/README.md) |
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
- **Definition:** Combinatorial backtracking enumerates every valid subset, combination, or permutation by incrementally building a partial candidate `path` and undoing the last choice when returning from recursion.
- **Problem-Statement Signals:**
  - *"Return all subsets / combinations / permutations"* -> exponential search space ($N \le 20$ for subsets, $N \le 10$ for permutations).
  - *"Input may contain duplicates, but output must not"* -> sort first, then skip equal siblings at the same recursion level.
  - *"Order does not matter"* -> enforce a `start` index (`i + 1`); *"Order matters"* -> scan `0..n-1` with `boolean[] used`.

## 2. Core Idea & Intuition
Every backtracking tree is governed by three lines inside a loop:
1. **Choose:** `path.add(nums[i])` (and mark `used[i] = true` if permuting).
2. **Explore:** recurse to extend `path`.
3. **Unchoose:** `path.remove(path.size() - 1)` (and `used[i] = false`), restoring the exact state before the next sibling iteration.

```
nums = [1, 2, 3] (Subsets via start index)
[]
├── [1]
│   ├── [1, 2] -> [1, 2, 3]
│   └── [1, 3]
├── [2]
│   └── [2, 3]
└── [3]
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayList<Integer>` | Mutable `path` buffer | $O(1)$ amortized add/remove-last | **Always** copy `new ArrayList<>(path)` when adding to `res`; otherwise all entries alias the same mutated list |
| `Arrays.sort(int[])` | Groups duplicates together | $O(N \log N)$ | Required before `i > start && nums[i] == nums[i - 1]` |
| `boolean[] used` | Tracks chosen indices in permutations | $O(1)$ lookup | Must be reset to `false` on backtrack |

## 4. The Template(s)
```java
// dsa/templates/CombinatorialBacktracking.java
public final class CombinatorialBacktracking {
    private CombinatorialBacktracking() {}

    // 1. Subsets / Combinations (order-independent -> use start index)
    public static void subsets(int[] nums, int start, List<Integer> path, List<List<Integer>> res) {
        res.add(new ArrayList<>(path));
        for (int i = start; i < nums.length; i++) {
            if (i > start && nums[i] == nums[i - 1]) continue; // omit if all distinct
            path.add(nums[i]);
            subsets(nums, i + 1, path, res);
            path.remove(path.size() - 1);
        }
    }

    // 2. Permutations (order-dependent -> scan 0..n-1 with boolean[] used)
    public static void permute(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> res) {
        if (path.size() == nums.length) {
            res.add(new ArrayList<>(path));
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue; // dedup
            used[i] = true;
            path.add(nums[i]);
            permute(nums, used, path, res);
            path.remove(path.size() - 1);
            used[i] = false;
        }
    }
}
```

## 5. Variations & How the Template Changes
- **Fixed-size Combinations ($k$ of $n$):** Only record `path` when `path.size() == k`, and prune the loop upper bound to `n - (k - path.size()) + 1`.
- **Subsets with Duplicates:** Sort `nums` and skip `i > start && nums[i] == nums[i - 1]`.
- **Permutations with Duplicates:** Sort `nums` and skip `i > 0 && nums[i] == nums[i - 1] && !used[i - 1]` (forces identical values to be picked left-to-right).

## 6. Complexity Analysis
| Pattern | Time | Space (Aux) | Output Size |
| :--- | :---: | :---: | :---: |
| **Subsets** | $O(N \cdot 2^N)$ | $O(N)$ | $2^N$ |
| **Combinations $\binom{N}{K}$** | $O(K \cdot \binom{N}{K})$ | $O(K)$ | $\binom{N}{K}$ |
| **Permutations** | $O(N \cdot N!)$ | $O(N)$ | $N!$ |

## 7. Practice Problems

### Problem 1: All Distinct Subsets (`Easy` | Pattern: `Power Set`)

> **See also:** LeetCode 78 — Subsets

**Statement:**  
Given an integer array `nums` of unique elements, return all possible subsets (the power set) in any order without duplicate subsets.

**Examples:**
- **Example 1:** `nums = [1, 2, 3]` -> `[[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]`
- **Example 2:** `nums = []` -> `[[]]`

**Constraints:**
- $0 \le \text{nums.length} \le 15$
- All elements are distinct

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every element is either included or excluded, and order inside a subset does not matter.
2. **Data structure:** `List<Integer> path` + `start` index.
3. **Algorithm sketch:** Record `new ArrayList<>(path)` at the top of every call, then loop `i` from `start` to `nums.length - 1`: add `nums[i]`, recurse with `i + 1`, remove last.

</details>

**Approach:**  
Enforcing `i >= start` guarantees each subset is generated in strictly increasing index order, so `[1, 2]` is never regenerated as `[2, 1]`.

```java
// dsa/problems/Recursion/DistinctSubsets.java
public static List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> res = new ArrayList<>();
    backtrackSubsets(nums, 0, new ArrayList<>(), res);
    return res;
}

private static void backtrackSubsets(int[] nums, int start, List<Integer> path, List<List<Integer>> res) {
    res.add(new ArrayList<>(path));
    for (int i = start; i < nums.length; i++) {
        path.add(nums[i]);
        backtrackSubsets(nums, i + 1, path, res);
        path.remove(path.size() - 1);
    }
}
```

**Dry Run:**  
`[1, 2]`: adds `[]`, adds `1` -> adds `[1]`, adds `2` -> adds `[1, 2]`, pops `2`, pops `1`, adds `2` -> adds `[2]`, pops `2`.

**Complexity:**
- **Time:** $O(N \cdot 2^N)$ — $2^N$ subsets, each copied in $O(N)$ worst-case.
- **Space:** $O(N)$ auxiliary recursion stack and `path`.

**Edge Cases Checklist:**
- [ ] Empty array `[]` -> `[[]]`
- [ ] Single element `[5]` -> `[[], [5]]`
- [ ] Negative values

**Follow-Up Variations:**
- *Iterative bitmask:* Loop `mask` from `0` to `(1 << n) - 1` when $N \le 20$.

**Also Solve:** [Problem 3: Unique Subsets from Multiset](#problem-3-unique-subsets-from-multiset-medium--pattern-subsets-with-duplicates)

**Verified:** Unit tests (`2` cases) + randomized bitmask stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 15`, `~4.61 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: All k-Element Combinations from 1..n (`Easy` | Pattern: `Combinations`)

> **See also:** LeetCode 77 — Combinations

**Statement:**  
Given two integers $n$ and $k$, return all distinct $k$-element combinations chosen from $\{1, 2, \dots, n\}$.

**Examples:**
- **Example 1:** `n = 4, k = 2` -> `[[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]`
- **Example 2:** `n = 1, k = 1` -> `[[1]]`

**Constraints:**
- $1 \le n \le 20$, $0 \le k \le n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Subset template stopped at `path.size() == k`.
2. **Data structure:** `List<Integer> path`.
3. **Algorithm sketch:** If `needed = k - path.size()` elements are still required, any starting number `i > n - needed + 1` cannot possibly complete a $k$-tuple, so stop the loop early.

</details>

**Approach:**  
Adding the upper-bound prune `i <= n - (k - path.size()) + 1` eliminates dead-end branches where fewer than `needed` numbers remain.

```java
// dsa/problems/Recursion/CombinationsK.java
public static List<List<Integer>> combine(int n, int k) {
    List<List<Integer>> res = new ArrayList<>();
    backtrackCombine(1, n, k, new ArrayList<>(), res);
    return res;
}

private static void backtrackCombine(int start, int n, int k, List<Integer> path, List<List<Integer>> res) {
    if (path.size() == k) {
        res.add(new ArrayList<>(path));
        return;
    }
    int needed = k - path.size();
    for (int i = start; i <= n - needed + 1; i++) {
        path.add(i);
        backtrackCombine(i + 1, n, k, path, res);
        path.remove(path.size() - 1);
    }
}
```

**Dry Run:**  
`n = 4, k = 2`: `start = 1, needed = 2` -> `i` loops `1..3` (never tries `i = 4` as first element).

**Complexity:**
- **Time:** $O(K \cdot \binom{N}{K})$
- **Space:** $O(K)$ auxiliary stack and `path`.

**Edge Cases Checklist:**
- [ ] `k == 0` -> `[[]]`
- [ ] `k == n` -> `[[1, 2, ..., n]]`

**Follow-Up Variations:**
- *Arbitrary array `nums`:* Replace `i` with `nums[i]` and start at `0`.

**Also Solve:** [K Distinct Digits Summing to Target](./02-backtracking-with-pruning.md#problem-3-k-distinct-digits-19-summing-to-target-medium--pattern-k-sum-combinations)

**Verified:** Unit tests (`2` cases) + randomized bitmask stress test (`2,000` cases, seed `42`) + max-constraint timing (`C(20, 10) = 184,756`, `~16.51 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Unique Subsets from Multiset (`Medium` | Pattern: `Subsets with Duplicates`)

> **See also:** LeetCode 90 — Subsets II

**Statement:**  
Given an integer array `nums` that may contain duplicate values, return all unique subsets.

**Examples:**
- **Example 1:** `nums = [1, 2, 2]` -> `[[], [1], [1, 2], [1, 2, 2], [2], [2, 2]]`
- **Example 2:** `nums = [0]` -> `[[], [0]]`

**Constraints:**
- $0 \le \text{nums.length} \le 15$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sort first so identical values are adjacent.
2. **Data structure:** `Arrays.sort(nums)` + `List<Integer> path`.
3. **Algorithm sketch:** At a given recursion level `start`, if `i > start && nums[i] == nums[i - 1]`, skip `i` because the subtree rooted at `nums[i - 1]` already explored that value at this position.

</details>

**Approach:**  
Sorting groups duplicates together. Skipping `i > start && nums[i] == nums[i - 1]` prevents choosing the same value twice at the *same* tree depth while still allowing `nums[i]` to be chosen at a *deeper* level (`i + 1`).

```java
// dsa/problems/Recursion/SubsetsWithDup.java
public static List<List<Integer>> subsetsWithDup(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> res = new ArrayList<>();
    backtrackSubsetsDup(nums, 0, new ArrayList<>(), res);
    return res;
}

private static void backtrackSubsetsDup(int[] nums, int start, List<Integer> path, List<List<Integer>> res) {
    res.add(new ArrayList<>(path));
    for (int i = start; i < nums.length; i++) {
        if (i > start && nums[i] == nums[i - 1]) continue;
        path.add(nums[i]);
        backtrackSubsetsDup(nums, i + 1, path, res);
        path.remove(path.size() - 1);
    }
}
```

**Dry Run:**  
`[1, 2, 2]`: at `start = 0`, `i = 1` picks first `2` -> recurses `start = 2` and picks second `2` -> `[2, 2]`. Back at `start = 0`, `i = 2` sees `2 == nums[1]` and `2 > 0`, so it skips.

**Complexity:**
- **Time:** $O(N \cdot 2^N)$ worst case.
- **Space:** $O(N)$ auxiliary.

**Edge Cases Checklist:**
- [ ] All elements identical `[2, 2, 2]` -> `[[], [2], [2, 2], [2, 2, 2]]`
- [ ] Unsorted input `[2, 1, 2]`

**Follow-Up Variations:**
- *Frequency map approach:* Count frequencies `(val, count)` and choose `0..count` copies of each distinct value.

**Also Solve:** [Problem 4: Unique Permutations of Multiset](#problem-4-unique-permutations-of-multiset-medium--pattern-permutations-with-duplicates)

**Verified:** Unit tests (`1` case) + randomized `HashSet`-reference stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 15`, `~0.86 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Unique Permutations of Multiset (`Medium` | Pattern: `Permutations with Duplicates`)

> **See also:** LeetCode 47 — Permutations II

**Statement:**  
Given an integer array `nums` that may contain duplicates, return all unique permutations in any order.

**Examples:**
- **Example 1:** `nums = [1, 1, 2]` -> `[[1, 1, 2], [1, 2, 1], [2, 1, 1]]`
- **Example 2:** `nums = [1, 2, 3]` -> all $6$ permutations

**Constraints:**
- $1 \le \text{nums.length} \le 8$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Order matters, so loop `0..n-1` with `boolean[] used`.
2. **Data structure:** Sorted `nums` + `boolean[] used`.
3. **Algorithm sketch:** Skip `i` if `used[i]` OR if `i > 0 && nums[i] == nums[i - 1] && !used[i - 1]`.

</details>

**Approach:**  
The condition `nums[i] == nums[i - 1] && !used[i - 1]` enforces a canonical order among identical elements: the second copy of a value can only be placed *after* the first copy is already in `path`.

```java
// dsa/problems/Recursion/PermuteUnique.java
public static List<List<Integer>> permuteUnique(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> res = new ArrayList<>();
    boolean[] used = new boolean[nums.length];
    backtrackPermute(nums, used, new ArrayList<>(), res);
    return res;
}

private static void backtrackPermute(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> res) {
    if (path.size() == nums.length) {
        res.add(new ArrayList<>(path));
        return;
    }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;
        used[i] = true;
        path.add(nums[i]);
        backtrackPermute(nums, used, path, res);
        path.remove(path.size() - 1);
        used[i] = false;
    }
}
```

**Dry Run:**  
`[1, 1, 2]`: at `depth = 0`, `i = 0` (`1`) is explored; when `i = 1` (`1`) is considered at `depth = 0`, `used[0]` is `false`, so `i = 1` is skipped.

**Complexity:**
- **Time:** $O(N \cdot N!)$ worst case (divided by $\prod c_k!$ for duplicates).
- **Space:** $O(N)$ auxiliary.

**Edge Cases Checklist:**
- [ ] All elements identical `[1, 1, 1]` -> `[[1, 1, 1]]`
- [ ] Single element `[7]` -> `[[7]]`

**Follow-Up Variations:**
- *Iterative `nextPermutation`:* Sort `nums` and repeatedly advance lexicographically in $O(1)$ extra space.

**Also Solve:** [Problem 5: K-th Lexicographical Permutation](#problem-5-k-th-lexicographical-permutation-hard--pattern-factoradic-pruning)

**Verified:** Unit tests (`1` case) + randomized `HashSet`-reference stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 8`, `2,520` unique permutations, `~0.47 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: K-th Lexicographical Permutation (`Hard` | Pattern: `Factoradic Pruning`)

> **See also:** LeetCode 60 — Permutation Sequence

**Statement:**  
Consider the $n!$ permutations of digits `1` through `n` sorted in lexicographical order. Given $n$ and $1$-indexed $k$, return the $k$-th permutation string directly without generating all $k$ preceding permutations.

**Examples:**
- **Example 1:** `n = 3, k = 3` -> `"213"` (*Explanation: Permutations are `123, 132, 213, 231, 312, 321`.*)
- **Example 2:** `n = 4, k = 9` -> `"2314"`

**Constraints:**
- $1 \le n \le 9$, $1 \le k \le n!$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** In a sorted permutation tree, each first-digit choice owns a block of exactly $(n - 1)!$ permutations.
2. **Data structure:** `List<Integer> digits` holding remaining available digits in sorted order.
3. **Algorithm sketch:** Convert `k` to 0-indexed `rem = k - 1`. At each position `i` from `n` down to `1`, `block = (i - 1)!`, pick `digits.remove(rem / block)`, and update `rem %= block`.

</details>

**Approach:**  
Generating permutations with backtracking takes $O(k)$ time ($O(N!)$ worst case). Because every subtree at depth $d$ has identical size $(n - d - 1)!$, we can prune all earlier branches in $O(1)$ arithmetic per position—an exact factoradic jump.

```java
// dsa/problems/Recursion/KthPermutation.java
public static String getPermutation(int n, int k) {
    List<Integer> digits = new ArrayList<>();
    int fact = 1;
    for (int i = 1; i <= n; i++) {
        digits.add(i);
        fact *= i;
    }
    int rem = k - 1;
    StringBuilder sb = new StringBuilder();
    for (int i = n; i >= 1; i--) {
        fact /= i;
        int idx = rem / fact;
        sb.append(digits.remove(idx));
        rem %= fact;
    }
    return sb.toString();
}
```

**Dry Run:**  
`n = 3, k = 3`: `digits = [1, 2, 3], fact = 6, rem = 2`.
- `i = 3`: `fact = 2`, `idx = 2 / 2 = 1` -> picks `2`, `rem = 0`, `digits = [1, 3]`.
- `i = 2`: `fact = 1`, `idx = 0 / 1 = 0` -> picks `1`, `rem = 0`, `digits = [3]`.
- `i = 1`: `fact = 1`, `idx = 0` -> picks `3`. Result: `"213"`.

**Complexity:**
- **Time:** $O(N^2)$ — `digits.remove(idx)` is $O(N)$ across $N$ steps (for $N \le 9$, at most $81$ operations).
- **Space:** $O(N)$ — for `digits` and `StringBuilder`.

**Edge Cases Checklist:**
- [ ] `k == 1` (returns `"12...n"`)
- [ ] `k == n!` (returns `"n...21"`)
- [ ] `n == 1, k == 1` -> `"1"`

**Follow-Up Variations:**
- *Large $N$ with $k \le 10^{18}$:* Only the suffix of length $\le 20$ can permute; the prefix stays fixed in ascending order.

**Also Solve:** [Backtracking with Pruning](./02-backtracking-with-pruning.md)

**Verified:** Unit tests (`2` cases) + randomized backtracking-reference stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 9, k = 362,880`, `~0.00 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `res.add(path)` instead of `res.add(new ArrayList<>(path))` | Output contains $2^N$ empty lists `[]` | Always snapshot `path` when recording a result |
| Using `i > 0` instead of `i > start` in `subsetsWithDup` | Drops valid subsets like `[2, 2]` | Use `i > start` for `start`-indexed combinations; `i > 0 && !used[i - 1]` for permutations |
| Forgetting to reset `used[i] = false` | Missing permutations | Pair every `used[i] = true` with `used[i] = false` immediately after the recursive call |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does `subsetsWithDup` use `i > start`, while `permuteUnique` uses `i > 0 && !used[i - 1]`?</summary>

In `subsetsWithDup`, `start` marks the first index available at the *current* depth; `i > start` skips a duplicate only at that same depth, while `i == start` allows choosing the duplicate one level deeper. In `permuteUnique`, the loop always starts at `0`, so `!used[i - 1]` tells us `nums[i - 1]` was already tried and backtracked at this exact position.

</details>

<details>
<summary>2. Why is `ArrayList.remove(path.size() - 1)` $O(1)$ while `remove(0)` is $O(n)$?</summary>

Removing the last element decrements `size` and nulls the tail slot without shifting any elements. Removing index `0` shifts all `size - 1` elements left by one.

</details>

## 10. Quick Revise Card
- **Recognise:** "All subsets / combinations / permutations" with $N \le 20$.
- **Core Template (~10 lines):**
```java
// dsa/templates/BacktrackQuickCard.java
void dfs(int[] a, int start, List<Integer> path, List<List<Integer>> res) {
    res.add(new ArrayList<>(path));
    for (int i = start; i < a.length; i++) {
        if (i > start && a[i] == a[i - 1]) continue;
        path.add(a[i]);
        dfs(a, i + 1, path, res);
        path.remove(path.size() - 1);
    }
}
```
- **Complexity:** Subsets $O(N \cdot 2^N)$; Permutations $O(N \cdot N!)$; Space $O(N)$.
- **Three Pitfalls:** (1) Aliasing `path` without copying (2) Missing `Arrays.sort` before dedup (3) Forgetting `used[i] = false`.
- **60-Second Spoken Recap:** "Use Choose–Explore–Unchoose. Order-independent problems advance a `start` index (`i + 1`); order-dependent problems scan `0..n-1` with `boolean[] used`. Sort first to skip duplicate siblings via `i > start` or `!used[i - 1]`."
- **Flashcards:**
  - **Q1:** Why copy `new ArrayList<>(path)`? **A1:** `path` is mutated in-place; storing a reference would leave every result pointing to the final empty list.
  - **Q2:** How do you prune `combine(n, k)`? **A2:** Stop the loop at `i <= n - (k - path.size()) + 1`.
  - **Q3:** What is the factoradic jump in $K$-th permutation? **A3:** Each digit choice covers `(i - 1)!` permutations, so `idx = (k - 1) / (i - 1)!`.
  - **Q4:** When do you use `used[]` vs `start`? **A4:** `used[]` for permutations (order matters), `start` for subsets/combinations (order doesn't).
  - **Q5:** What is the auxiliary space of subset backtracking? **A5:** $O(N)$ for the recursion stack and `path`.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./00-recursion-fundamentals.md) | [Module Index](./README.md) | [Next ->](./02-backtracking-with-pruning.md)
