# 04. Hashing with Sets & Deduplication

> Use `HashSet` for $O(1)$ membership, sliding-window duplicate detection, sequence-root discovery, and recognize when in-place cyclic placement beats `HashSet` to achieve $O(1)$ space.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [00: Frequency Maps & Counting](./00-frequency-maps-and-counting.md) |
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
- **Definition:** `HashSet<T>` stores unique elements with $O(1)$ average `add`, `remove`, and `contains` operations.
- **Problem-Statement Signals:**
  - *"Contains duplicate / intersection of two arrays"* -> `HashSet` membership.
  - *"Longest consecutive sequence in $O(n)$"* -> iterate `set` and only expand from **sequence roots** (`!set.contains(x - 1)`).
  - *"First missing positive in $O(n)$ time and $O(1)$ space"* -> treat the input array itself as a hash table (`nums[i]` belongs at `nums[i] - 1`).

## 2. Core Idea & Intuition
In **Longest Consecutive Sequence**, why is the `while (set.contains(cur + 1))` loop $O(n)$ total instead of $O(n^2)$?
Because we guard it with `if (!set.contains(x - 1))`: only the smallest element of each maximal consecutive run starts a `while` loop, so every element is visited at most twice!

```
nums = [100, 4, 200, 1, 3, 2]
set  = {1, 2, 3, 4, 100, 200}
  4:   3 in set -> skip
  2:   1 in set -> skip
  1:   0 NOT in set -> root! expand 1 -> 2 -> 3 -> 4 (len = 4)
  100: 99 NOT in set -> root! len = 1
  200: 199 NOT in set -> root! len = 1
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `HashSet<T>` | $O(1)$ membership & deduplication | $O(1)$ avg | `set.add(x)` returns `false` if `x` already exists (1 lookup instead of `contains` + `add`) |
| `int` bitmask | Ultra-fast set for $\le 32$ items (e.g. Sudoku `1..9`) | $O(1)$ | Check `(mask & (1 << bit)) != 0` |
| Cyclic placement | In-place $O(1)$-space hashing for `[1..n]` | $O(n)$ | Loop `while (nums[i] >= 1 && nums[i] <= n && nums[nums[i] - 1] != nums[i])` |

## 4. The Template(s)
```java
// dsa/templates/SequenceRootTemplate.java
public static int longestConsecutive(int[] nums) {
    Set<Integer> set = new HashSet<>(nums.length * 2);
    for (int x : nums) set.add(x);
    int best = 0;
    for (int x : set) {
        if (!set.contains(x - 1)) {
            int cur = x, len = 1;
            while (set.contains(cur + 1)) {
                cur++;
                len++;
            }
            best = Math.max(best, len);
        }
    }
    return best;
}
```

## 5. Variations & How the Template Changes
- **Sliding `HashSet` (Size $\le k$):** Add `nums[i]`; if `window.size() > k`, remove `nums[i - k]`.
- **Set Intersection:** Always build the `HashSet` from the **smaller** array to minimize memory.
- **In-Place Cyclic Hashing:** Swap `nums[i]` into `nums[nums[i] - 1]` when `1 <= nums[i] <= n` and they differ.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Sliding Set / Intersection** | $O(n)$ avg | $O(\min(n, k))$ or $O(\min(n, m))$ | Build set on smaller input |
| **Sequence Root Scan** | $O(n)$ avg | $O(n)$ | Iterate `set` (not `nums`) to skip duplicates |
| **Cyclic Placement** | $O(n)$ worst-case | $O(1)$ | Each swap places at least one value at its final index |

## 7. Practice Problems

### Problem 1: Contains Duplicate Within Distance $k$ (`Easy` | Pattern: `Sliding HashSet`)

> **See also:** LeetCode 219 (Contains Duplicate II)

**Statement:**  
Given an integer array `nums` and an integer `k`, return `true` if there exist two distinct indices `i` and `j` such that `nums[i] == nums[j]` and `|i - j| <= k`.

**Examples:**
- **Example 1:** `nums = [1, 2, 3, 1], k = 3` -> `true` (`|0 - 3| = 3 <= 3`)
- **Example 2:** `nums = [1, 2, 3, 1, 2, 3], k = 2` -> `false`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $0 \le k \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** You only care about duplicates within the last `k` elements.
2. **Data structure:** `HashSet<Integer>` representing the sliding window of size $\le k$.
3. **Algorithm sketch:** If `!window.add(nums[i])`, return `true`. If `window.size() > k`, evict `nums[i - k]`.

</details>

**Approach:**  
A sliding `HashSet` keeps at most `k` recent elements in memory, giving $O(n)$ time and $O(\min(n, k))$ space.

```java
// dsa/problems/hashing/ContainsNearbyDuplicate.java
public static boolean containsNearbyDuplicate(int[] nums, int k) {
    if (k <= 0) return false;
    Set<Integer> window = new HashSet<>();
    for (int i = 0; i < nums.length; i++) {
        if (!window.add(nums[i])) return true;
        if (window.size() > k) {
            window.remove(nums[i - k]);
        }
    }
    return false;
}
```

**Dry Run:**  
On `[1, 2, 3, 1, 2, 3], k = 2`:
- `i=0..2`: `window={1, 2, 3}` -> size `3 > 2` -> remove `nums[0]=1` -> `{2, 3}`.
- `i=3 (1)`: `add(1)` ok -> `{2, 3, 1}` -> remove `nums[1]=2` -> `{3, 1}`.
- `i=4 (2)`: `add(2)` ok -> remove `3`. `i=5 (3)`: `add(3)` ok -> returns `false`.

**Complexity:**
- **Time:** $O(n)$ average.
- **Space:** $O(\min(n, k))$.

**Edge Cases Checklist:**
- [ ] `k <= 0` -> `false` (distinct indices require `|i - j| >= 1`)
- [ ] `k >= nums.length` -> checks whole array for any duplicate

**Follow-Up Variations:**
- *Check `|nums[i] - nums[j]| <= t` within distance `k`:* Replace `HashSet` with `TreeSet<Long>` and query `ceiling((long) x - t)`.

**Also Solve:** [Problem 2: Unique Intersection of Two Arrays](#problem-2-unique-intersection-of-two-arrays-easy--pattern-set-intersection)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.3 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Unique Intersection of Two Arrays (`Easy` | Pattern: `Set Intersection`)

> **See also:** LeetCode 349 (Intersection of Two Arrays)

**Statement:**  
Given two integer arrays `a` and `b`, return an array of their unique common elements sorted in ascending order.

**Examples:**
- **Example 1:** `a = [1, 2, 2, 1], b = [2, 2]` -> `[2]`
- **Example 2:** `a = [4, 9, 5], b = [9, 4, 9, 8, 4]` -> `[4, 9]`

**Constraints:**
- $0 \le a.\text{length}, b.\text{length} \le 10^5$
- $-10^9 \le a[i], b[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Membership + deduplication.
2. **Data structure:** `HashSet<Integer>` built from the smaller array.
3. **Algorithm sketch:** Insert elements of the smaller array into `setA`, scan the larger array for matches into `common`, then convert and sort.

</details>

**Approach:**  
Building `setA` from the smaller array keeps hash table memory $O(\min(|a|, |b|))$. Collecting matches into `common` deduplicates automatically.

```java
// dsa/problems/hashing/IntersectionSorted.java
public static int[] intersectionSorted(int[] a, int[] b) {
    if (a.length > b.length) return intersectionSorted(b, a);
    Set<Integer> setA = new HashSet<>(a.length * 2);
    for (int x : a) setA.add(x);
    Set<Integer> common = new HashSet<>();
    for (int x : b) {
        if (setA.contains(x)) common.add(x);
    }
    int[] res = new int[common.size()];
    int idx = 0;
    for (int x : common) res[idx++] = x;
    Arrays.sort(res);
    return res;
}
```

**Dry Run:**  
On `a = [4, 9, 5], b = [9, 4, 9, 8, 4]`: `setA = {4, 5, 9}`, scanning `b` yields `common = {4, 9}` -> sorted `[4, 9]`.

**Complexity:**
- **Time:** $O(|a| + |b| + k \log k)$ where $k$ is the intersection size.
- **Space:** $O(\min(|a|, |b|))$.

**Edge Cases Checklist:**
- [ ] One or both arrays empty -> `[]`
- [ ] Disjoint arrays -> `[]`

**Follow-Up Variations:**
- *Already sorted arrays:* Two pointers solve it in $O(|a| + |b|)$ time and $O(1)$ extra space.

**Also Solve:** [Problem 3: Longest Consecutive Sequence](#problem-3-longest-consecutive-sequence-medium--pattern-sequence-root-detection)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~48.3 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Longest Consecutive Sequence (`Medium` | Pattern: `Sequence Root Detection`)

> **See also:** LeetCode 128 (Longest Consecutive Sequence)

**Statement:**  
Given an unsorted integer array `nums`, return the length of the longest sequence of consecutive integers (elements need not be adjacent in `nums`) in $O(n)$ expected time.

**Examples:**
- **Example 1:** `nums = [100, 4, 200, 1, 3, 2]` -> `4` (*Explanation: `[1, 2, 3, 4]` has length 4.*)
- **Example 2:** `nums = []` -> `0`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sorting takes $O(n \log n)$; we need $O(n)$ expected time.
2. **Data structure:** `HashSet<Integer>`.
3. **Algorithm sketch:** Only start counting upward from `x` if `!set.contains(x - 1)` (i.e., `x` is the start of a run).

</details>

**Approach:**  
Iterating over `set` (rather than `nums`) skips duplicate values automatically. Guarding with `!set.contains(x - 1)` ensures each element in a consecutive run is traversed at most once by the inner `while` loop.

```java
// dsa/problems/hashing/LongestConsecutiveSequence.java
public static int longestConsecutive(int[] nums) {
    Set<Integer> set = new HashSet<>(nums.length * 2);
    for (int x : nums) set.add(x);
    int best = 0;
    for (int x : set) {
        if (!set.contains(x - 1)) {
            int cur = x;
            int len = 1;
            while (set.contains(cur + 1)) {
                cur++;
                len++;
            }
            best = Math.max(best, len);
        }
    }
    return best;
}
```

**Dry Run:**  
On `[100, 4, 200, 1, 3, 2]`: only `1`, `100`, and `200` lack a left neighbor. `1` expands to `4` (length `4`); `100` and `200` give length `1`. Returns `4`.

**Complexity:**
- **Time:** $O(n)$ average.
- **Space:** $O(n)$.

**Edge Cases Checklist:**
- [ ] Empty array -> `0`
- [ ] Duplicates `[1, 2, 2, 3]` -> `3` (duplicates ignored by `HashSet`)
- [ ] Negative numbers `[-2, -1, 0, 1]` -> `4`

**Follow-Up Variations:**
- *Union-Find (DSU):* Map `val -> index` and union `x` with `x - 1` and `x + 1` in one pass.

**Also Solve:** [Problem 5: First Missing Positive Integer](#problem-5-first-missing-positive-integer-hard--pattern-in-place-cyclic-hashing)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~18.4 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Valid Partial Sudoku Board (`Medium` | Pattern: `2D Grid Constraint Sets / Bitmasks`)

> **See also:** LeetCode 36 (Valid Sudoku)

**Statement:**  
Given a `9 x 9` grid `board` containing digits `'1'`–`'9'` and `'.'` (empty cells), return `true` if every filled row, column, and `3 x 3` sub-box contains no duplicate digits. (You do not need to check solvability.)

**Examples:**
- **Example 1:** A standard partially filled valid Sudoku board -> `true`
- **Example 2:** Changing `board[0][0]` to `'8'` when `'8'` already exists in column `0` -> `false`

**Constraints:**
- `board.length == 9`, `board[r].length == 9`
- `board[r][c]` is `'1'`–`'9'` or `'.'`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each digit `'1'`–`'9'` can appear at most once in 27 constraint groups (9 rows, 9 cols, 9 boxes).
2. **Data structure:** Three `int[9]` bitmask arrays (9 bits per group).
3. **Algorithm sketch:** Sub-box index is `(r / 3) * 3 + (c / 3)`; digit bit is `1 << (ch - '1')`.

</details>

**Approach:**  
Using three `int[9]` bitmasks replaces 27 `HashSet<Character>` objects with 27 primitive integers, checking row, column, and box uniqueness in a single pass with zero allocations.

```java
// dsa/problems/hashing/ValidSudoku.java
public static boolean isValidSudoku(char[][] board) {
    int[] rows = new int[9];
    int[] cols = new int[9];
    int[] boxes = new int[9];
    for (int r = 0; r < 9; r++) {
        for (int c = 0; c < 9; c++) {
            char ch = board[r][c];
            if (ch == '.') continue;
            int bit = 1 << (ch - '1');
            int b = (r / 3) * 3 + (c / 3);
            if ((rows[r] & bit) != 0 || (cols[c] & bit) != 0 || (boxes[b] & bit) != 0) {
                return false;
            }
            rows[r] |= bit;
            cols[c] |= bit;
            boxes[b] |= bit;
        }
    }
    return true;
}
```

**Dry Run:**  
At `(r=3, c=0)` with `'8'`: `bit = 1 << 7`, `b = (3/3)*3 + 0 = 3`. Sets bit 7 in `rows[3]`, `cols[0]`, `boxes[3]`. If `'8'` appears at `(0, 0)`, `(cols[0] & bit) != 0` triggers immediately and returns `false`.

**Complexity:**
- **Time:** $O(1)$ (fixed $9 \times 9 = 81$ cells).
- **Space:** $O(1)$ (27 `int`s).

**Edge Cases Checklist:**
- [ ] Completely empty board (all `'.'`) -> `true`
- [ ] Duplicate in `3x3` box that is not in same row or column -> caught by `boxes[b]`

**Follow-Up Variations:**
- *$N \times N$ Sudoku ($N \le 25$):* Still fits in `int[N]` bitmasks (`N <= 31`); for $N > 31$, use `BitSet[N]`.

**Also Solve:** [Problem 1: Contains Duplicate Within Distance $k$](#problem-1-contains-duplicate-within-distance-k-easy--pattern-sliding-hashset)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.01 ms` for $9 \times 9$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: First Missing Positive Integer (`Hard` | Pattern: `In-Place Cyclic Hashing`)

> **See also:** LeetCode 41 (First Missing Positive)

**Statement:**  
Given an unsorted integer array `nums` of length $n$, return the smallest positive integer ($> 0$) that does not appear in `nums`. Your solution must run in $O(n)$ time and $O(1)$ auxiliary space.

**Examples:**
- **Example 1:** `nums = [1, 2, 0]` -> `3`
- **Example 2:** `nums = [3, 4, -1, 1]` -> `2`
- **Example 3:** `nums = [7, 8, 9, 11, 12]` -> `1`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-2^{31} \le \text{nums}[i] \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** By the pigeonhole principle, the answer must lie in $[1, n + 1]$.
2. **Data structure:** The array `nums` itself acts as a hash table where value `v` ($1 \le v \le n$) belongs at index `v - 1`.
3. **Algorithm sketch:** Swap each `nums[i]` into `nums[nums[i] - 1]` while it's in `[1, n]` and not already in place; then scan for the first `nums[i] != i + 1`.

</details>

**Approach:**  
A `HashSet` solves this in $O(n)$ space, but $O(1)$ auxiliary space requires reusing `nums` as a direct-addressed table. Every swap puts at least one number into its final slot `v - 1`, so the `while` loop executes at most $n$ swaps across the entire pass.

```java
// dsa/problems/hashing/FirstMissingPositive.java
public static int firstMissingPositive(int[] nums) {
    int n = nums.length;
    for (int i = 0; i < n; i++) {
        while (nums[i] >= 1 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
            int targetIdx = nums[i] - 1;
            int tmp = nums[i];
            nums[i] = nums[targetIdx];
            nums[targetIdx] = tmp;
        }
    }
    for (int i = 0; i < n; i++) {
        if (nums[i] != i + 1) return i + 1;
    }
    return n + 1;
}
```

**Dry Run:**  
On `[3, 4, -1, 1]` ($n = 4$):
- `i=0`: `3` swaps with `-1` -> `[-1, 4, 3, 1]`
- `i=1`: `4` swaps with `1` -> `[-1, 1, 3, 4]`, then `1` swaps with `-1` -> `[1, -1, 3, 4]`
- Scan: `nums[1] == -1 != 2` -> returns `2`.

**Complexity:**
- **Time:** $O(n)$ — each swap fixes one index permanently ($\le n$ total swaps).
- **Space:** $O(1)$ auxiliary space.

**Edge Cases Checklist:**
- [ ] Duplicates `[1, 1]` -> `nums[nums[i] - 1] != nums[i]` prevents infinite swap loop!
- [ ] All `1..n` present `[1, 2, 3]` -> returns `n + 1` (`4`)
- [ ] Empty array `[]` -> returns `1`

**Follow-Up Variations:**
- *Find all duplicates / missing numbers in `[1..n]`:* Same cyclic placement, then collect all `i` where `nums[i] != i + 1`.

**Also Solve:** [Problem 3: Longest Consecutive Sequence](#problem-3-longest-consecutive-sequence-medium--pattern-sequence-root-detection)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.1 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Iterating `nums` instead of `set` in Longest Consecutive Sequence | Duplicates re-trigger `while` loops ($O(n^2)$ on `[1,1,...,1,2,3]`) | Iterate `for (int x : set)` |
| Writing `while (nums[i] != i + 1)` in First Missing Positive | Infinite loop on duplicate values like `[1, 1]` | Check `nums[nums[i] - 1] != nums[i]` |
| Building `HashSet` from the larger array in Intersection | Higher memory usage | Swap references so `set` is built from the smaller array |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is Longest Consecutive Sequence $O(n)$ even though it has a nested `while` loop?</summary>

The `while` loop only executes when `!set.contains(x - 1)`, meaning `x` is the start of a maximal consecutive run. Since runs are disjoint and we iterate over `set` (unique elements), each element is visited at most once by the outer loop and once by an inner `while` loop.

</details>

<details>
<summary>2. How does cyclic placement achieve $O(1)$ space without losing data?</summary>

Values outside `[1, n]` can never be the first missing positive, so they can be overwritten or displaced freely while values inside `[1, n]` are swapped into their canonical indices `v - 1`.

</details>

## 10. Quick Revise Card
- **Recognise:** "duplicate within $k$", "intersection", "longest consecutive", "first missing positive".
- **Core Template:**
```java
for (int x : set) {
    if (!set.contains(x - 1)) {
        int cur = x;
        while (set.contains(cur + 1)) cur++;
        best = Math.max(best, cur - x + 1);
    }
}
```
- **Complexity:** Time $O(n)$ avg | Space $O(n)$ (or $O(1)$ with cyclic placement).
- **Three Pitfalls:** (1) Iterating `nums` instead of `set`, (2) infinite swap loop on duplicates in cyclic placement, (3) `k <= 0` in nearby duplicate.
- **60-Second Spoken Recap:** "`HashSet` gives $O(1)$ membership for deduplication and intersections. For consecutive sequences, start expanding only from sequence roots (`!set.contains(x - 1)`). When `[1..n]` fits in-place, cyclic placement achieves $O(1)$ space."
- **Flashcards:**
  - **Q1:** Condition for a sequence root? **A1:** `!set.contains(x - 1)`.
  - **Q2:** Sudoku box index formula? **A2:** `(r / 3) * 3 + (c / 3)`.
  - **Q3:** Answer range for First Missing Positive? **A3:** `[1, n + 1]`.
  - **Q4:** Guard against infinite loop in cyclic placement? **A4:** `nums[nums[i] - 1] != nums[i]`.
  - **Q5:** Which array should you hash in Set Intersection? **A5:** The smaller one.

## 11. Further Reading
- [Official Oracle JDK 25 HashSet Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html)

---

**Navigation:** [<- Previous](./03-subarray-sum-with-hashmap.md) | [Module Index](./README.md) | [Next ->](./05-rolling-hash-and-rabin-karp.md)
