# Longest Increasing Subsequence & Patience Sorting

> Track the smallest possible tail element for every subsequence length `tails[len - 1]` so binary search finds the LIS in $O(n \log n)$ instead of $O(n^2)$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Binary Search](../06-binary-search/README.md), [1D DP & Fibonacci Style](./01-1d-dp-and-fibonacci-style.md) |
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
- **Definition:** The Longest Increasing Subsequence (LIS) asks for the longest subsequence where elements strictly (or non-strictly) increase. The classic $O(n^2)$ DP compares every pair $(j, i)$, while **Patience Sorting** maintains a sorted `tails` array and binary-searches each new element in $O(n \log n)$.
- **Problem-Statement Signals:**
  - *"Longest strictly increasing / non-decreasing subsequence"* -> Patience Sorting (`tails[]` + `lowerBound` / `upperBound`).
  - *"Mountain / bitonic array removals"* -> Prefix LIS from left + suffix LIS from right.
  - *"Nested 2D boxes / envelopes `(w, h)`"* -> Sort `w` ascending, **`h` descending**, then 1D LIS on `h`.
  - *"Count how many longest increasing subsequences exist"* -> $O(n^2)$ `len[]` + `cnt[]` DP (or Segment Tree / BIT).
  - *Constraint cue:* $n \le 10^5$ forbids $O(n^2)$ and requires $O(n \log n)$ Patience Sorting or a Fenwick Tree.

## 2. Core Idea & Intuition
Maintain `tails[k]` = the **smallest possible ending value** of any strictly increasing subsequence of length `k + 1` seen so far. Because `tails` is always strictly sorted, for each new `x`, we binary-search the first index `lo` where `tails[lo] >= x` (`lowerBound`):
- If `lo == size`, `x` extends the longest subsequence (`size++`).
- Otherwise, `x` replaces `tails[lo]` to make future extensions easier.

```
nums = [10, 9, 2, 5, 3, 7, 101, 18]
x=10:  tails = [10]
x=9:   tails = [9]
x=2:   tails = [2]
x=5:   tails = [2, 5]
x=3:   tails = [2, 3]          (3 replaces 5)
x=7:   tails = [2, 3, 7]
x=101: tails = [2, 3, 7, 101]
x=18:  tails = [2, 3, 7, 18]   -> length = 4
```

*Important:* `tails` itself is **not** guaranteed to be a valid subsequence (e.g., if `1` appeared at the end, `tails` would become `[1, 3, 7, 18]`), though its length `size` is always exact!

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[] tails` + `lowerBound` | Strictly increasing LIS ($O(n \log n)$) | $O(n \log n)$ | Using `(lo + hi) / 2` instead of `lo + (hi - lo) / 2` |
| `Arrays.sort` + `Integer.compare` | 2D sorting for nested boxes | $O(n \log n)$ | `(a, b) -> a[0] - b[0]` overflows on extreme ints |
| Fenwick Tree (BIT) | Weighted / max-sum LIS | $O(n \log n)$ | Requires coordinate compression if values are large/negative |
| `len[]` + `cnt[]` | Counting all LIS | $O(n^2)$ | Forgetting `maxLen` scan at the end |

## 4. The Template(s)
```java
// dsa/templates/LISTemplate.java
public class LISTemplate {
    public static int lisLength(int[] nums) {
        int[] tails = new int[nums.length];
        int size = 0;
        for (int x : nums) {
            int lo = 0, hi = size;
            while (lo < hi) {
                int mid = lo + (hi - lo) / 2;
                if (tails[mid] < x) {
                    lo = mid + 1;
                } else {
                    hi = mid;
                }
            }
            tails[lo] = x;
            if (lo == size) size++;
        }
        return size;
    }
}
```

## 5. Variations & How the Template Changes
- **Non-Decreasing Subsequence (`<=`):** Change `tails[mid] < x` to `tails[mid] <= x` (`upperBound`), allowing equal elements to extend the sequence.
- **Reconstructing the Actual LIS:** Store `tailIndices[k]` (the array index of `tails[k]`) and `parent[i] = tailIndices[lo - 1]`, then walk `parent` backward from `tailIndices[size - 1]`.
- **2D Nested Envelopes:** Sort by `width` ascending and **`height` descending** so two envelopes of equal width can never be nested in the 1D LIS pass on `height`.
- **Weighted / Max-Sum LIS:** Coordinate-compress `nums`, then maintain a Fenwick Tree (BIT) supporting prefix-max queries over ranks `< rank(x)`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Patience Sorting LIS** | $O(n \log n)$ | $O(n)$ | Optimal comparison-based bound |
| **Count LIS (DP)** | $O(n^2)$ | $O(n)$ | Tracks both `len[i]` and `cnt[i]` |
| **Max-Sum LIS (BIT)** | $O(n \log n)$ | $O(n)$ | Coordinate compression + Fenwick max |

## 7. Practice Problems

### Problem 1: Longest Strictly Increasing Subsequence (`Medium` | Pattern: `Patience Sorting + Binary Search`)

> **See also:** LeetCode 300 (Longest Increasing Subsequence)

**Statement:**  
Given an integer array `nums`, return the length of the longest strictly increasing subsequence.

**Examples:**
- **Example 1:** `nums = [10, 9, 2, 5, 3, 7, 101, 18]` -> `4` (*Explanation: `[2, 3, 7, 101]` has length `4`.*)
- **Example 2:** `nums = [7, 7, 7, 7]` -> `1` (*Explanation: Strictly increasing requires `<`, so max length is `1`.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $n \le 10^5$ requires $O(n \log n)$, not $O(n^2)$.
2. **Data structure:** Sorted `int[] tails` of active length `size`.
3. **Algorithm sketch:** Binary search `tails[0..size)` for the first index with `tails[mid] >= x` (`lowerBound`), overwrite `tails[lo] = x`, and increment `size` if `lo == size`.

</details>

**Approach:**  
`tails[k]` stores the minimum possible tail of any strictly increasing subsequence of length `k + 1`. Since `tails[0..size)` is strictly increasing, binary search finds the insertion position in $O(\log n)$ per element.

```java
// dsa/problems/DynamicProgramming/LongestIncreasingSubsequence.java
public int lisLength(int[] nums) {
    int[] tails = new int[nums.length];
    int size = 0;
    for (int x : nums) {
        int lo = 0, hi = size;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (tails[mid] < x) {
                lo = mid + 1;
            } else {
                hi = mid;
            }
        }
        tails[lo] = x;
        if (lo == size) size++;
    }
    return size;
}
```

**Dry Run:**  
`nums = [10, 9, 2, 5, 3, 7, 101, 18]`:
- `10 -> [10]`, `9 -> [9]`, `2 -> [2]`, `5 -> [2, 5]`, `3 -> [2, 3]`, `7 -> [2, 3, 7]`, `101 -> [2, 3, 7, 101]`, `18 -> [2, 3, 7, 18]`.
- `size = 4`.

**Complexity:**
- **Time:** $O(n \log n)$ — $n$ binary searches over at most $n$ elements.
- **Space:** $O(n)$ — `tails` array.

**Edge Cases Checklist:**
- [ ] Empty array (`0`)
- [ ] All equal elements (`1`)
- [ ] Strictly decreasing array (`1`)

**Follow-Up Variations:**
- *Non-decreasing (`<=`):* Replace `if (tails[mid] < x)` with `if (tails[mid] <= x)`.

**Also Solve:** [Problem 4: Nested Boxes / Envelopes Chain](#problem-4-nested-boxes--envelopes-chain-hard--pattern-2d-sort--1d-lis)

**Verified:** Unit tests (`2` cases) + randomized $O(n^2)$ stress test (`2,000` cases, seed `42`) + max-constraint timing (`~8.44 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Count Longest Increasing Subsequences (`Medium` | Pattern: `LIS Length + Count DP`)

> **See also:** LeetCode 673 (Number of Longest Increasing Subsequence)

**Statement:**  
Given an integer array `nums`, return the total number of strictly increasing subsequences (distinguished by their indices) that achieve the maximum possible LIS length.

**Examples:**
- **Example 1:** `nums = [1, 3, 5, 4, 7]` -> `2` (*Explanation: Both `[1, 3, 5, 7]` and `[1, 3, 4, 7]` have length `4`.*)
- **Example 2:** `nums = [2, 2, 2, 2, 2]` -> `5` (*Explanation: Each single element is an LIS of length `1`.*)

**Constraints:**
- $0 \le \text{nums.length} \le 2000$
- $-10^6 \le \text{nums}[i] \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need both the longest length ending at `i` AND how many ways to reach that length.
2. **Data structure:** Two arrays `len[n]` and `cnt[n]`, both initialized to `1`.
3. **Algorithm sketch:** For `j < i` with `nums[j] < nums[i]`: if `len[j] + 1 > len[i]`, reset `len[i]` and `cnt[i] = cnt[j]`; if `len[j] + 1 == len[i]`, add `cnt[j]` to `cnt[i]`.

</details>

**Approach:**  
`len[i]` stores the length of the longest strictly increasing subsequence ending at index `i`, and `cnt[i]` stores how many such subsequences end at `i`. After filling both arrays, sum `cnt[i]` over all indices `i` where `len[i] == maxLen`.

```java
// dsa/problems/DynamicProgramming/CountLongestIncreasingSubsequences.java
public int countLongestIncreasingSubseq(int[] nums) {
    int n = nums.length;
    if (n == 0) return 0;
    int[] len = new int[n];
    int[] cnt = new int[n];
    java.util.Arrays.fill(len, 1);
    java.util.Arrays.fill(cnt, 1);
    int maxLen = 1;
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                if (len[j] + 1 > len[i]) {
                    len[i] = len[j] + 1;
                    cnt[i] = cnt[j];
                } else if (len[j] + 1 == len[i]) {
                    cnt[i] += cnt[j];
                }
            }
        }
        maxLen = Math.max(maxLen, len[i]);
    }
    int total = 0;
    for (int i = 0; i < n; i++) {
        if (len[i] == maxLen) total += cnt[i];
    }
    return total;
}
```

**Dry Run:**  
`nums = [1, 3, 5, 4, 7]`:
- `i=0 (1)`: `len=1, cnt=1`
- `i=1 (3)`: `len=2, cnt=1`
- `i=2 (5)`: `len=3, cnt=1`
- `i=3 (4)`: `len=3, cnt=1` (from `3`)
- `i=4 (7)`: from `5` (`len=4, cnt=1`), from `4` (`len=4, cnt=1+1=2`).
- `maxLen = 4`, `total = 2`.

**Complexity:**
- **Time:** $O(n^2)$ — nested loop over pairs $(j, i)$.
- **Space:** $O(n)$ — `len` and `cnt` arrays.

**Edge Cases Checklist:**
- [ ] All equal elements (`n`)
- [ ] Empty array (`0`)

**Follow-Up Variations:**
- *$O(n \log n)$ with Segment Tree / BIT:* Store `(maxLen, count)` pairs per coordinate-compressed value.

**Also Solve:** [Problem 1: Longest Strictly Increasing Subsequence](#problem-1-longest-strictly-increasing-subsequence-medium--pattern-patience-sorting--binary-search)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~9.11 ms` for $n=2000$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Minimum Removals for Mountain Array (`Medium` | Pattern: `Bitonic LIS + LDS`)

> **See also:** LeetCode 1671 (Minimum Number of Removals to Make Mountain Array)

**Statement:**  
Given an integer array `nums`, return the minimum number of elements to remove so that the remaining array forms a **mountain array** (length $\ge 3$, strictly increasing up to some peak index `p` with `0 < p < len - 1`, then strictly decreasing after `p`).

**Examples:**
- **Example 1:** `nums = [2, 1, 1, 5, 6, 2, 3, 1]` -> `3` (*Explanation: Keep `[1, 5, 6, 3, 1]` of length `5`; remove `8 - 5 = 3` elements.*)
- **Example 2:** `nums = [1, 3, 1]` -> `0` (*Explanation: Already a valid mountain.*)

**Constraints:**
- $3 \le \text{nums.length} \le 10^5$
- $1 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every peak `i` splits the mountain into an LIS ending at `i` and a decreasing subsequence starting at `i` (which is an LIS from the right).
2. **Data structure:** `left[i]` (LIS ending at `i`) and `right[i]` (LIS from right ending at `i`), computed via Patience Sorting.
3. **Algorithm sketch:** A valid peak requires `left[i] > 1 && right[i] > 1`; maximize `left[i] + right[i] - 1` and return `n - maxMountain`.

</details>

**Approach:**  
Run Patience Sorting left-to-right to record `left[i]` = LIS length ending at `i`, then right-to-left to record `right[i]` = LDS length starting at `i`. Any index `i` with `left[i] > 1` and `right[i] > 1` can serve as a mountain peak of length `left[i] + right[i] - 1`.

```java
// dsa/problems/DynamicProgramming/MinimumRemovalsMountain.java
public int minRemovalsMountain(int[] nums) {
    int n = nums.length;
    int[] left = new int[n];
    int[] tails = new int[n];
    int size = 0;
    for (int i = 0; i < n; i++) {
        int pos = lowerBound(tails, size, nums[i]);
        tails[pos] = nums[i];
        if (pos == size) size++;
        left[i] = pos + 1;
    }

    int[] right = new int[n];
    size = 0;
    for (int i = n - 1; i >= 0; i--) {
        int pos = lowerBound(tails, size, nums[i]);
        tails[pos] = nums[i];
        if (pos == size) size++;
        right[i] = pos + 1;
    }

    int maxMountain = 0;
    for (int i = 1; i < n - 1; i++) {
        if (left[i] > 1 && right[i] > 1) {
            maxMountain = Math.max(maxMountain, left[i] + right[i] - 1);
        }
    }
    return n - maxMountain;
}

private int lowerBound(int[] arr, int size, int target) {
    int lo = 0, hi = size;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (arr[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}
```

**Dry Run:**  
`nums = [2, 1, 1, 5, 6, 2, 3, 1]`:
- `left` at `i=4 (6)` is `3` (`[1, 5, 6]`).
- `right` at `i=4 (6)` is `3` (`[6, 3, 1]`).
- `left[4] + right[4] - 1 = 5`, so `8 - 5 = 3`.

**Complexity:**
- **Time:** $O(n \log n)$ — two Patience Sorting passes.
- **Space:** $O(n)$ — `left`, `right`, and `tails` arrays.

**Edge Cases Checklist:**
- [ ] Strictly increasing array (`left[i] > 1` but `right[i] == 1`, cannot be a mountain peak!)
- [ ] Plateau elements (handled because `lowerBound` enforces strict inequality)

**Follow-Up Variations:**
- *Allow non-strictly increasing/decreasing slopes:* Use `upperBound` instead of `lowerBound`.

**Also Solve:** [Problem 1: Longest Strictly Increasing Subsequence](#problem-1-longest-strictly-increasing-subsequence-medium--pattern-patience-sorting--binary-search)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~11.12 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Nested Boxes / Envelopes Chain (`Hard` | Pattern: `2D Sort + 1D LIS`)

> **See also:** LeetCode 354 (Russian Doll Envelopes)

**Statement:**  
You are given `boxes` where `boxes[i] = [width, height]`. Box `A` fits inside box `B` if `A.width < B.width` **and** `A.height < B.height` (no rotation allowed). Return the maximum number of boxes you can nest inside one another.

**Examples:**
- **Example 1:** `boxes = [[5, 4], [6, 4], [6, 7], [2, 3]]` -> `3` (*Explanation: `[2, 3] -> [5, 4] -> [6, 7]`.*)
- **Example 2:** `boxes = [[1, 1], [1, 1], [1, 1]]` -> `1` (*Explanation: Equal dimensions cannot nest.*)

**Constraints:**
- $1 \le \text{boxes.length} \le 10^5$
- $1 \le \text{width}, \text{height} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sort by one dimension, then run 1D LIS on the second.
2. **Data structure:** `Arrays.sort` with `Integer.compare` + `tails[]` array.
3. **Algorithm sketch:** Sort `width` ascending, and on ties sort **`height` descending**. Then find the LIS of `height`.

</details>

**Approach:**  
If we sorted `width` ascending and `height` ascending, two boxes `[6, 4]` and `[6, 7]` with equal width would both appear in an increasing height subsequence! Sorting **`height` descending** when `width` ties guarantees at most one box per width can be chosen in the 1D LIS of `height`. Always use `Integer.compare` in the comparator to prevent integer overflow.

```java
// dsa/problems/DynamicProgramming/NestedBoxesChain.java
public int maxNestedBoxes(int[][] boxes) {
    java.util.Arrays.sort(boxes, (a, b) -> {
        int cmp = Integer.compare(a[0], b[0]);
        return cmp != 0 ? cmp : Integer.compare(b[1], a[1]);
    });
    int[] tails = new int[boxes.length];
    int size = 0;
    for (int[] box : boxes) {
        int h = box[1];
        int lo = 0, hi = size;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (tails[mid] < h) lo = mid + 1;
            else hi = mid;
        }
        tails[lo] = h;
        if (lo == size) size++;
    }
    return size;
}
```

**Dry Run:**  
`boxes = [[5,4], [6,4], [6,7], [2,3]]`:
- Sorted (`w` asc, `h` desc): `[2,3], [5,4], [6,7], [6,4]`.
- Heights: `[3, 4, 7, 4]`.
- LIS on `[3, 4, 7, 4]`: `3 -> [3]`, `4 -> [3,4]`, `7 -> [3,4,7]`, `4 -> [3,4,7]` (replaces `4`). Length = `3`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting plus Patience Sorting.
- **Space:** $O(n)$ — `tails` array (plus sort stack).

**Edge Cases Checklist:**
- [ ] All boxes have identical width (`1`)
- [ ] Negative or extreme coordinates (`Integer.compare` avoids overflow)

**Follow-Up Variations:**
- *Allow 90-degree rotation:* Normalize each box `(min(w,h), max(w,h))` or include both orientations with box-ID tracking.

**Also Solve:** [Problem 1: Longest Strictly Increasing Subsequence](#problem-1-longest-strictly-increasing-subsequence-medium--pattern-patience-sorting--binary-search)

**Verified:** Unit tests (`2` cases) + randomized $O(n^2)$ stress test (`2,000` cases, seed `42`) + max-constraint timing (`~112.76 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Maximum Sum Increasing Subsequence (`Hard` | Pattern: `Coordinate Compression + BIT LIS`)

**Statement:**  
Given an integer array `nums` (which may contain negative values), return the maximum sum of any strictly increasing subsequence (or `0` if the empty subsequence is optimal).

**Examples:**
- **Example 1:** `nums = [1, 101, 2, 3, 100, 4, 5]` -> `106` (*Explanation: `[1, 2, 3, 100]` sums to `106`.*)
- **Example 2:** `nums = [-5, -1, -3]` -> `0` (*Explanation: Empty subsequence has sum `0`.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Patience Sorting doesn't work for *sum* because a larger element with a smaller tail might have a much larger sum.
2. **Data structure:** Coordinate-compressed array + Fenwick Tree (Binary Indexed Tree) storing prefix maximums.
3. **Algorithm sketch:** Map each `nums[i]` to its 1-based sorted rank `r`. Query `bestPrev = queryMax(bit, r - 1)`, compute `cur = max(bestPrev + x, x)`, and update `bit[r]` with `cur`.

</details>

**Approach:**  
Because `tails[]` only optimizes length, maximizing *sum* requires querying the best previous sum among all elements strictly smaller than `nums[i]` (`val < nums[i]`). Coordinate-compressing `nums` into `1..m` lets a Fenwick Tree answer prefix-maximum queries `queryMax(rank - 1)` and point-max updates `updateMax(rank, cur)` in $O(\log n)$ each.

```java
// dsa/problems/DynamicProgramming/MaxSumIncreasingSubsequence.java
public long maxSumIncreasingSubseq(int[] nums) {
    int n = nums.length;
    if (n == 0) return 0;
    int[] sorted = nums.clone();
    java.util.Arrays.sort(sorted);
    int m = 0;
    for (int x : sorted) {
        if (m == 0 || sorted[m - 1] != x) sorted[m++] = x;
    }

    long[] bit = new long[m + 1];
    long ans = 0;
    for (int x : nums) {
        int rank = java.util.Arrays.binarySearch(sorted, 0, m, x) + 1;
        long bestPrev = queryMax(bit, rank - 1);
        long cur = Math.max(bestPrev + x, x);
        updateMax(bit, m, rank, cur);
        ans = Math.max(ans, cur);
    }
    return ans;
}

private long queryMax(long[] bit, int idx) {
    long res = 0;
    while (idx > 0) {
        if (bit[idx] > res) res = bit[idx];
        idx -= idx & -idx;
    }
    return res;
}

private void updateMax(long[] bit, int n, int idx, long val) {
    while (idx <= n) {
        if (val > bit[idx]) bit[idx] = val;
        idx += idx & -idx;
    }
}
```

**Dry Run:**  
`nums = [1, 101, 2, 3, 100, 4, 5]`:
- `1 (rank 1)`: `cur = 1`, `ans = 1`.
- `101 (rank 7)`: `bestPrev = 1`, `cur = 102`, `ans = 102`.
- `2 (rank 2)`: `bestPrev = 1`, `cur = 3`.
- `3 (rank 3)`: `bestPrev = 3`, `cur = 6`.
- `100 (rank 6)`: `bestPrev = 6`, `cur = 106`, `ans = 106`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting + $n$ Fenwick queries/updates.
- **Space:** $O(n)$ — `sorted` and `bit` arrays.

**Edge Cases Checklist:**
- [ ] All negative numbers (returns `0`)
- [ ] Duplicate values (`rank - 1` ensures strict `<`)
- [ ] Sum exceeding `Integer.MAX_VALUE` (uses `long`)

**Follow-Up Variations:**
- *Non-empty requirement:* Initialize `bit` with `Long.MIN_VALUE` and `ans = Long.MIN_VALUE`.

**Also Solve:** [Problem 2: Count Longest Increasing Subsequences](#problem-2-count-longest-increasing-subsequences-medium--pattern-lis-length--count-dp)

**Verified:** Unit tests (`2` cases) + randomized $O(n^2)$ stress test (`2,000` cases, seed `42`) + max-constraint timing (`~46.59 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `(lo + hi) / 2` | Integer overflow for huge bounds | Always use `lo + (hi - lo) / 2` |
| Sorting `height` ascending in 2D boxes | Equal-width boxes falsely nested | Sort `width` asc, **`height` desc** |
| Using `(a, b) -> a[0] - b[0]` in comparator | Overflow on `Integer.MIN_VALUE` | Use `Integer.compare(a[0], b[0])` |
| Treating `tails[]` as the actual LIS | Wrong elements when a small item replaces a tail | Reconstruct using `parent[]` indices |

## 9. Interview Questions & Answers
<details>
<summary>1. Why isn't `tails[]` itself always a valid LIS?</summary>

When a smaller number appears late in the array (e.g., `[5, 6, 1]`), `1` overwrites `tails[0]` (`5 -> 1`), producing `[1, 6]`, which is not in original index order. However, `tails.length` is still the true LIS length because `6` was placed when `[5, 6]` existed.

</details>

<details>
<summary>2. How do you switch between strictly increasing and non-decreasing LIS?</summary>

For strictly increasing (`<`), binary search for the first element `>= x` (`tails[mid] < x`). For non-decreasing (`<=`), binary search for the first element `> x` (`tails[mid] <= x`).

</details>

<details>
<summary>3. Why can't Patience Sorting solve Maximum Sum Increasing Subsequence?</summary>

Patience Sorting only tracks the minimum tail for each *length*. A subsequence with a larger tail (e.g., `[100]`) might have a higher sum than `[1, 2, 3]`, so discarding it would lose the optimal sum. A Fenwick Tree or Segment Tree over value ranks is needed for $O(n \log n)$.

</details>

## 10. Quick Revise Card
- **Recognise:** Longest increasing/bitonic/nested subsequence, $n \le 10^5$.
- **Core Template (~10 lines):**
```java
int[] tails = new int[nums.length];
int size = 0;
for (int x : nums) {
    int lo = 0, hi = size;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (tails[mid] < x) lo = mid + 1; else hi = mid;
    }
    tails[lo] = x;
    if (lo == size) size++;
}
```
- **Complexity:** Time $O(n \log n)$ | Space $O(n)$.
- **Three Pitfalls:** (1) `tails[]` is not the actual LIS. (2) 2D boxes must sort `height` descending on `width` ties. (3) Weighted LIS needs BIT/Segment Tree, not Patience Sorting.
- **60-Second Spoken Recap:** "Patience Sorting maintains `tails[k]` as the smallest tail of any increasing subsequence of length `k + 1`. Each element binary-searches its `lowerBound` in `tails` in $O(\log n)$, giving $O(n \log n)$ total. For 2D nested boxes, sort width ascending and height descending, then run LIS on height. For max-sum LIS, use coordinate compression plus a Fenwick Tree."
- **Flashcards:**
  - **Q1:** What does `tails[k]` represent? **A1:** Minimum ending value of any LIS of length `k + 1`.
  - **Q2:** `lowerBound` vs `upperBound` in LIS? **A2:** `lowerBound` (`<`) for strictly increasing; `upperBound` (`<=`) for non-decreasing.
  - **Q3:** Tie-breaker sort order for 2D Nested Boxes? **A3:** Height **descending** when widths are equal.
  - **Q4:** Valid peak condition in Mountain Array? **A4:** `left[i] > 1 && right[i] > 1`.
  - **Q5:** Data structure for $O(n \log n)$ Max-Sum LIS? **A5:** Coordinate compression + Fenwick Tree (prefix max).

## 11. Further Reading
- [Official Oracle JDK Docs — `Arrays.binarySearch`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)

---

**Navigation:** [<- Previous](./07-edit-distance-and-alignment.md) | [Module Index](./README.md) | [Next ->](./09-grid-and-path-dp.md)
