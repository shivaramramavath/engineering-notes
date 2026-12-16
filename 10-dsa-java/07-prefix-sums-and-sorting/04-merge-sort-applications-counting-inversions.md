# Merge Sort Applications: Counting Inversions

> Using Merge Sort's divide-and-conquer merge step to count out-of-order pairs, right-smaller counts, reverse pairs, and bounded range sums in $O(N \log N)$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate -> Hard |
| **Prerequisites** | [1D and 2D Prefix Sums](./00-prefix-sums-1d-and-2d.md), [Sorting Algorithms](./02-sorting-algorithms.md) |
| **Estimated Time** | 75–90 min |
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
- **Definition:** Counting pairs `(i, j)` with `i < j` that satisfy an inequality `f(a[i], a[j])` by splitting the array in half, counting recursively inside each half, and counting cross-half pairs while both halves are sorted.
- **Problem-Statement Signals:**
  - *"Count pairs `(i, j)` with `i < j` and `a[i] > a[j]` (or `a[i] > 2 * a[j]`)"* -> Merge Sort inversion / reverse-pair counting.
  - *"For each index `i`, count elements to its right smaller than `nums[i]`"* -> Merge Sort on an `idx[]` permutation array.
  - *"Count subarrays with sum in `[lower, upper]`"* (with negative numbers!) -> Build `long[] prefix`, then Merge Sort on `prefix`.
  - *Constraint cue:* $N \le 10^5$ rules out $O(N^2)$ nested loops.

## 2. Core Idea & Intuition
During `merge(l, mid, r)`, every element in `[l..mid]` has original index `<` every element in `[mid + 1..r]`. Because both halves are *already sorted*, we can count all cross-pairs in $O(r - l + 1)$ using two pointers—without losing the relative `i < j` order across halves!

```
Left (sorted):   [ 2, 4 ]      Right (sorted): [ 1, 3, 5 ]
                   i                             j
Since 2 > 1, ALL remaining elements in Left (2 and 4 -> mid - i + 1 = 2)
form inversions with 1!
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| Pre-allocated `tmp[]` | Avoids `new int[]` inside recursive calls | $O(N)$ total space | Allocating inside `merge()` causes GC pressure |
| `int[] idx` | Tracks original indices without boxing `Pair` | $O(N)$ space | Must compare `nums[tmp[i]]` instead of `tmp[i]` |
| `long` counter & arithmetic | Prevents overflow on $N(N-1)/2$ pairs and `2L * nums[j]` | $O(1)$ | `int` overflows at $N \ge 65536$ |

## 4. The Template(s)
```java
// dsa/templates/MergeSortInversions.java
public static long countInversions(int[] nums) {
    if (nums.length <= 1) return 0;
    int[] arr = nums.clone();
    int[] tmp = new int[arr.length];
    return mergeCount(arr, tmp, 0, arr.length - 1);
}

private static long mergeCount(int[] a, int[] tmp, int l, int r) {
    if (l >= r) return 0;
    int mid = l + (r - l) / 2;
    long inv = mergeCount(a, tmp, l, mid) + mergeCount(a, tmp, mid + 1, r);
    System.arraycopy(a, l, tmp, l, r - l + 1);
    int i = l, j = mid + 1, k = l;
    while (i <= mid && j <= r) {
        if (tmp[i] <= tmp[j]) {
            a[k++] = tmp[i++];
        } else {
            inv += (mid - i + 1);
            a[k++] = tmp[j++];
        }
    }
    while (i <= mid) a[k++] = tmp[i++];
    return inv;
}
```

## 5. Variations & How the Template Changes
- **General Condition (`a[i] > 2L * a[j]` or `lower <= pref[j] - pref[i] <= upper`):** Separate the **counting two-pointer pass** (before merging) from the **standard merge pass**, because the counting condition may differ from `a[i] <= a[j]`.
- **Per-Index Counts:** Sort an `int[] idx` array `[0, 1, ..., n - 1]` by `nums[idx[x]]` and accumulate `rightTaken` into `counts[tmp[i]]` whenever a left element is placed.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best / Average / Worst** | $O(N \log N)$ | $O(N)$ | Strictly $T(N) = 2T(N/2) + \Theta(N)$ |

## 7. Practice Problems

### Problem 1: Global Inversion Count (`Medium` | Pattern: `Merge Sort + Inversions`)

> **See also:** Classic Count Inversions

**Statement:**  
Given an integer array `nums`, return the total number of pairs `(i, j)` such that `0 <= i < j < nums.length` and `nums[i] > nums[j]`.

**Examples:**
- **Example 1:** `nums = [2, 4, 1, 3, 5]` -> `3` (*Explanation: `(2,1), (4,1), (4,3)`.*)
- **Example 2:** `nums = [1, 2, 3]` -> `0`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$, $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Counting `i < j` with `nums[i] > nums[j]`.
2. **Data structure:** Merge Sort with a single pre-allocated `tmp[]`.
3. **Algorithm sketch:** Whenever `tmp[j] < tmp[i]`, add `mid - i + 1` to `inv`.

</details>

**Approach:**  
Clone `nums` to avoid mutating the caller's array. During merge, if `tmp[i] <= tmp[j]`, no inversion occurs (notice `<=` ensures equal elements are *not* counted). If `tmp[j] < tmp[i]`, then `tmp[j]` is smaller than `tmp[i..mid]`, adding `mid - i + 1` inversions.

```java
// dsa/problems/prefixsort/CountInversions.java
public static long countInversions(int[] nums) {
    if (nums.length <= 1) return 0;
    int[] arr = nums.clone();
    int[] tmp = new int[arr.length];
    return mergeCount(arr, tmp, 0, arr.length - 1);
}
// (uses mergeCount from Section 4)
```

**Dry Run:**  
`[2, 4, 1, 3, 5]`:
- Left `[2, 4]` -> `0`, Right `[1, 3, 5]` -> `0`.
- Merge `[2, 4]` and `[1, 3, 5]`: `1 < 2` adds `2` (`2, 4`); `2 <= 3`; `3 < 4` adds `1` (`4`); `4 <= 5`. Total = `3`.

**Complexity:**
- **Time:** $O(N \log N)$.
- **Space:** $O(N)$ for `arr` and `tmp`.

**Edge Cases Checklist:**
- [ ] Empty or single-element array -> `0`
- [ ] Reverse-sorted $N = 10^5$ -> $N(N-1)/2 \approx 5 \cdot 10^9$ (requires `long`)
- [ ] Equal elements (`<=` must not count)

**Follow-Up Variations:**
- *Fenwick Tree approach:* See [Coordinate Compression — Problem 3](./06-coordinate-compression.md#problem-3-count-smaller-elements-to-the-right-via-bit-medium--pattern-coordinate-compression--fenwick-tree).

**Also Solve:** [Problem 3](#problem-3-count-smaller-elements-to-the-right-hard--pattern-merge-sort--index-tracking)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~32.64 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Global vs Adjacent Inversions (`Medium` | Pattern: `Inversion Structure`)

> **See also:** LeetCode 775 (Global and Local Inversions)

**Statement:**  
Given a permutation `nums` of `[0, 1, ..., n - 1]`, return `true` if the number of global inversions (`i < j, nums[i] > nums[j]`) equals the number of adjacent inversions (`nums[i] > nums[i + 1]`).

**Examples:**
- **Example 1:** `nums = [1, 0, 2]` -> `true` (*Explanation: 1 global `(1,0)`, 1 adjacent `(1,0)`.*)
- **Example 2:** `nums = [1, 2, 0]` -> `false` (*Explanation: 2 global `(1,0), (2,0)`, 1 adjacent `(2,0)`.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, `nums` is a permutation of `0..n-1`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every adjacent inversion is already a global inversion.
2. **Data structure:** Single `int maxPrefix` variable.
3. **Algorithm sketch:** Global == adjacent iff there is NO non-adjacent inversion (`i + 2 <= j` with `nums[i] > nums[j]`).

</details>

**Approach:**  
Since every local inversion `(i, i + 1)` is also global, the two counts are equal iff there is zero non-local inversion (`j >= i + 2` with `nums[i] > nums[j]`). Tracking `maxPrefix = max(nums[0..i])` lets us check `maxPrefix > nums[i + 2]` in $O(N)$ time and $O(1)$ space!

```java
// dsa/problems/prefixsort/IdealPermutation.java
public static boolean isIdealPermutation(int[] nums) {
    int maxPrefix = -1;
    for (int i = 0; i + 2 < nums.length; i++) {
        maxPrefix = Math.max(maxPrefix, nums[i]);
        if (maxPrefix > nums[i + 2]) return false;
    }
    return true;
}
```

**Dry Run:**  
`[1, 2, 0]`: `i = 0`, `maxPrefix = 1`, `nums[2] = 0` -> `1 > 0` -> `false`.

**Complexity:**
- **Time:** $O(N)$ — single linear scan.
- **Space:** $O(1)$.

**Edge Cases Checklist:**
- [ ] `n <= 2` (always `true`)
- [ ] Strictly sorted (`true`)

**Follow-Up Variations:**
- *Arbitrary arrays (not permutations):* The exact same `maxPrefix > nums[i + 2]` check still holds!

**Also Solve:** [Problem 1](#problem-1-global-inversion-count-medium--pattern-merge-sort--inversions)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.30 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Count Smaller Elements to the Right (`Hard` | Pattern: `Merge Sort + Index Tracking`)

> **See also:** LeetCode 315 (Count of Smaller Numbers After Self)

**Statement:**  
Given an integer array `nums`, return an array `counts` where `counts[i]` is the number of indices `j > i` such that `nums[j] < nums[i]`.

**Examples:**
- **Example 1:** `nums = [5, 2, 6, 1]` -> `[2, 1, 1, 0]`
- **Example 2:** `nums = [-1, -1]` -> `[0, 0]`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$, $-10^4 \le \text{nums}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need per-index inversion counts, not just the total sum.
2. **Data structure:** `int[] idx` permutation sorted by `nums[idx[x]]`.
3. **Algorithm sketch:** Track `rightTaken` (how many right-half elements were already placed before the current left-half element) and add `rightTaken` to `counts[tmp[i]]` when placing `tmp[i]`.

</details>

**Approach:**  
Instead of moving `nums` values, merge sort their original indices `idx[0..n-1]`. During merge, maintain `rightTaken`, the count of right-half elements smaller than `nums[tmp[i]]` placed so far. Whenever a left-half element `tmp[i]` is placed into `idx[k]`, all `rightTaken` elements placed before it are strictly to its right and strictly smaller, so `counts[tmp[i]] += rightTaken`.

```java
// dsa/problems/prefixsort/CountSmallerRight.java
public static int[] countSmallerRight(int[] nums) {
    int n = nums.length;
    int[] counts = new int[n];
    int[] idx = new int[n];
    int[] tmp = new int[n];
    for (int i = 0; i < n; i++) idx[i] = i;
    mergeCountSmaller(nums, idx, tmp, counts, 0, n - 1);
    return counts;
}

private static void mergeCountSmaller(int[] nums, int[] idx, int[] tmp, int[] counts, int l, int r) {
    if (l >= r) return;
    int mid = l + (r - l) / 2;
    mergeCountSmaller(nums, idx, tmp, counts, l, mid);
    mergeCountSmaller(nums, idx, tmp, counts, mid + 1, r);
    System.arraycopy(idx, l, tmp, l, r - l + 1);
    int i = l, j = mid + 1, k = l, rightTaken = 0;
    while (i <= mid && j <= r) {
        if (nums[tmp[j]] < nums[tmp[i]]) {
            rightTaken++;
            idx[k++] = tmp[j++];
        } else {
            counts[tmp[i]] += rightTaken;
            idx[k++] = tmp[i++];
        }
    }
    while (i <= mid) {
        counts[tmp[i]] += rightTaken;
        idx[k++] = tmp[i++];
    }
}
```

**Dry Run:**  
`nums = [5, 2, 6, 1]`:
- Left `[5(0), 2(1)]` -> sorted `[2(1), 5(0)]`, `counts[0] = 1`.
- Right `[6(2), 1(3)]` -> sorted `[1(3), 6(2)]`, `counts[2] = 1`.
- Final merge: `1(3)` taken (`rightTaken=1`); `2(1)` placed (`counts[1]+=1`); `5(0)` placed (`counts[0]+=1 -> 2`); `6(2)` taken. Result `[2, 1, 1, 0]`.

**Complexity:**
- **Time:** $O(N \log N)$.
- **Space:** $O(N)$ for `idx`, `tmp`, and `counts`.

**Edge Cases Checklist:**
- [ ] Duplicate values (`nums[tmp[j]] < nums[tmp[i]]` strictly, so equals go from left first)
- [ ] Empty array

**Follow-Up Variations:**
- *BIT solution:* See [Coordinate Compression — Problem 3](./06-coordinate-compression.md#problem-3-count-smaller-elements-to-the-right-via-bit-medium--pattern-coordinate-compression--fenwick-tree).

**Also Solve:** [Problem 4](#problem-4-count-reverse-pairs-hard--pattern-merge-sort--two-pointers)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~27.69 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Count Reverse Pairs (`Hard` | Pattern: `Merge Sort + Two Pointers`)

> **See also:** LeetCode 493 (Reverse Pairs)

**Statement:**  
Given an integer array `nums`, return the number of pairs `(i, j)` such that `0 <= i < j < nums.length` and `nums[i] > 2 * nums[j]`.

**Examples:**
- **Example 1:** `nums = [1, 3, 2, 3, 1]` -> `2` (*Explanation: `(3, 1)` at `(1,4)` and `(3,4)`.*)
- **Example 2:** `nums = [2, 4, 3, 5, 1]` -> `3`

**Constraints:**
- $1 \le \text{nums.length} \le 5 \cdot 10^4$, $-2^{31} \le \text{nums}[i] \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `a[i] > 2 * a[j]` differs from the merge condition `a[i] <= a[j]`.
2. **Data structure:** Merge Sort with a separate two-pointer counting loop before merging.
3. **Algorithm sketch:** Because both halves are sorted, as `i` advances in `[l..mid]`, the threshold `j` in `[mid+1..r]` only moves right!

</details>

**Approach:**  
Before merging `[l..mid]` and `[mid+1..r]`, both halves are sorted. For each `i` in `[l..mid]`, advance `j` while `j <= r && (long) a[i] > 2L * a[j]`; then `j - (mid + 1)` elements in the right half form reverse pairs with `a[i]`. Afterward, perform a standard merge. Using `2L * a[j]` prevents `int` overflow when `a[j]` is near `Integer.MAX_VALUE` or `Integer.MIN_VALUE`.

```java
// dsa/problems/prefixsort/ReversePairs.java
public static long reversePairs(int[] nums) {
    if (nums.length <= 1) return 0;
    int[] arr = nums.clone();
    int[] tmp = new int[arr.length];
    return mergeReversePairs(arr, tmp, 0, arr.length - 1);
}

private static long mergeReversePairs(int[] a, int[] tmp, int l, int r) {
    if (l >= r) return 0;
    int mid = l + (r - l) / 2;
    long count = mergeReversePairs(a, tmp, l, mid) + mergeReversePairs(a, tmp, mid + 1, r);
    int j = mid + 1;
    for (int i = l; i <= mid; i++) {
        while (j <= r && (long) a[i] > 2L * a[j]) j++;
        count += (j - (mid + 1));
    }
    System.arraycopy(a, l, tmp, l, r - l + 1);
    int i = l, p = mid + 1, k = l;
    while (i <= mid && p <= r) {
        a[k++] = (tmp[i] <= tmp[p]) ? tmp[i++] : tmp[p++];
    }
    while (i <= mid) a[k++] = tmp[i++];
    return count;
}
```

**Dry Run:**  
`[1, 3, 2, 3, 1]`:
- At root merge: Left `[1, 2, 3]`, Right `[1, 3]`.
- `i=0 (1)`: `1 > 2*1` false -> `0`. `i=1 (2)`: `2 > 2*1` false -> `0`. `i=2 (3)`: `3 > 2*1` true (`j` advances by 1), `3 > 2*3` false -> `1`. Plus `1` from right half `[3, 1]` -> total `2`.

**Complexity:**
- **Time:** $O(N \log N)$ — two-pointer scan is $O(r - l + 1)$ per level.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [ ] `[Integer.MAX_VALUE, Integer.MIN_VALUE]` -> `1` (must use `long`!)
- [ ] Negative numbers (`-2 > 2 * -3` is true)

**Follow-Up Variations:**
- *Arbitrary multiplier `k`:* Replace `2L` with `(long) k`.

**Also Solve:** [Problem 5](#problem-5-count-range-sums-in-lower-upper-hard--pattern-prefix-sums--merge-sort)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~18.27 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Count Range Sums in `[lower, upper]` (`Hard` | Pattern: `Prefix Sums + Merge Sort`)

> **See also:** LeetCode 327 (Count of Range Sum)

**Statement:**  
Given an integer array `nums` and two bounds `lower <= upper`, return the number of contiguous subarrays `[i..j]` whose sum lies in `[lower, upper]` inclusive.

**Examples:**
- **Example 1:** `nums = [-2, 5, -1], lower = -2, upper = 2` -> `3` (*Explanation: `[-2]`, `[-1]`, and `[-2, 5, -1]`.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $-2^{31} \le \text{nums}[i] \le 2^{31} - 1$, $-10^5 \le \text{lower} \le \text{upper} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Subarray sum = `pref[j] - pref[i]` with `i < j`.
2. **Data structure:** `long[] pref` of size `n + 1` + Merge Sort.
3. **Algorithm sketch:** During merge of `pref[l..mid]` and `pref[mid+1..r]`, for each `pref[i]` in left, find the window `[lo, hi)` in right where `lower <= pref[x] - pref[i] <= upper`.

</details>

**Approach:**  
Build `long[] pref` of length `n + 1`. A subarray `[i..j]` has sum in `[lower, upper]` iff `lower <= pref[j + 1] - pref[i] <= upper`. During Merge Sort on `pref`, both `lo` (first index with `pref[lo] - pref[i] >= lower`) and `hi` (first index with `pref[hi] - pref[i] > upper`) advance monotonically as `i` increases, counting all valid cross-half subarrays in $O(r - l + 1)$ per level.

```java
// dsa/problems/prefixsort/CountRangeSum.java
public static long countRangeSum(int[] nums, long lower, long upper) {
    int n = nums.length;
    long[] pref = new long[n + 1];
    for (int i = 0; i < n; i++) pref[i + 1] = pref[i] + nums[i];
    long[] tmp = new long[n + 1];
    return mergeRangeSum(pref, tmp, 0, n, lower, upper);
}

private static long mergeRangeSum(long[] pref, long[] tmp, int l, int r, long lower, long upper) {
    if (l >= r) return 0;
    int mid = l + (r - l) / 2;
    long count = mergeRangeSum(pref, tmp, l, mid, lower, upper)
               + mergeRangeSum(pref, tmp, mid + 1, r, lower, upper);
    int lo = mid + 1, hi = mid + 1;
    for (int i = l; i <= mid; i++) {
        while (lo <= r && pref[lo] - pref[i] < lower) lo++;
        while (hi <= r && pref[hi] - pref[i] <= upper) hi++;
        count += (hi - lo);
    }
    System.arraycopy(pref, l, tmp, l, r - l + 1);
    int i = l, j = mid + 1, k = l;
    while (i <= mid && j <= r) {
        pref[k++] = (tmp[i] <= tmp[j]) ? tmp[i++] : tmp[j++];
    }
    while (i <= mid) pref[k++] = tmp[i++];
    return count;
}
```

**Dry Run:**  
`nums = [-2, 5, -1]`: `pref = [0, -2, 3, 2]`, `lower = -2, upper = 2`.
- Left `[0, -2]` gives `[-2]` (`-2 - 0 = -2`). Right `[3, 2]` gives `[-1]` (`2 - 3 = -1`).
- Cross merge of `[-2, 0]` and `[2, 3]`: for `-2`, window `[2, 3]` has `2 - (-2) = 4 > 2` (0); for `0`, `2 - 0 = 2` (1: `[-2,5,-1]`). Total `3`.

**Complexity:**
- **Time:** $O(N \log N)$.
- **Space:** $O(N)$ for `pref` and `tmp`.

**Edge Cases Checklist:**
- [ ] Single element inside or outside `[lower, upper]`
- [ ] `pref` overflow (prevented by `long[]`)

**Follow-Up Variations:**
- *Coordinate Compression + BIT:* Compress `pref[i]`, `pref[i] - lower`, `pref[i] - upper` and sweep with a Fenwick Tree.

**Also Solve:** [Coordinate Compression — Problem 5](./06-coordinate-compression.md#problem-5-pairs-with-bounded-difference-hard--pattern-coordinate-compression--fenwick-tree)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~19.50 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `int` for inversion count | Overflow on $N = 10^5$ ($5 \cdot 10^9$ pairs) | Always return `long` |
| Writing `2 * nums[j]` instead of `2L * nums[j]` | Overflow on `Integer.MAX_VALUE` / `Integer.MIN_VALUE` | Cast at least one operand to `long` |
| Counting inside `merge()` when condition $\ne$ sort order | Misses valid pairs | Run a separate two-pointer counting loop *before* merging |

## 9. Interview Questions & Answers
<details>
<summary>1. Why can we sort pref[] in Count Range Sum without breaking subarray order?</summary>

We only sort a subarray *after* all cross-pairs between its left and right halves have already been counted. At any merge step `(l, mid, r)`, every element in `[l..mid]` originally preceded every element in `[mid+1..r]`, regardless of how each half was internally reordered.

</details>

<details>
<summary>2. Merge Sort vs Fenwick Tree for inversion counting?</summary>

Merge Sort needs no coordinate compression and handles arbitrary 32/64-bit values directly in $O(N \log N)$. A Fenwick Tree requires coordinate compression first (if values are large or negative), though it generalizes more easily to dynamic point updates.

</details>

## 10. Quick Revise Card
- **Recognise:** Counting `(i, j)` with `i < j` and an inequality between `a[i]` and `a[j]` (or `pref[j] - pref[i]`).
- **Core Template (~10 lines):**
```java
int lo = mid + 1, hi = mid + 1;
for (int i = l; i <= mid; i++) {
    while (lo <= r && pref[lo] - pref[i] < lower) lo++;
    while (hi <= r && pref[hi] - pref[i] <= upper) hi++;
    count += (hi - lo);
}
// followed by standard merge(pref, tmp, l, mid, r)
```
- **Complexity:** Time $O(N \log N)$ | Space $O(N)$
- **Three Pitfalls:** (1) `int` overflow on pair count (2) `2 * a[j]` overflow (3) allocating `tmp[]` inside recursion.
- **60-Second Spoken Recap:** "Merge Sort preserves the `i < j` relationship between the left and right halves while sorting each half. That lets us count inversions (`mid - i + 1`), reverse pairs (`2L * a[j]`), or range sums (`[lo, hi)`) in linear time per recursion level, giving $O(N \log N)$ total."
- **Flashcards:**
  - **Q1:** Max inversions in an array of size $10^5$? **A1:** $\approx 5 \cdot 10^9$ (needs `long`).
  - **Q2:** Why separate counting from merging in `Reverse Pairs`? **A2:** `a[i] > 2L * a[j]` differs from `a[i] <= a[j]`.
  - **Q3:** How to track original indices in `Count Smaller Right`? **A3:** Merge sort an `int[] idx` array.
  - **Q4:** Condition for `Global == Adjacent Inversions`? **A4:** No `i + 2 <= j` with `a[i] > a[j]`.
  - **Q5:** Where should `tmp[]` be allocated? **A5:** Once before recursion, never inside `merge`.

## 11. Further Reading
- [Oracle JDK `System.arraycopy` Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/System.html#arraycopy(java.lang.Object,int,java.lang.Object,int,int))

---

**Navigation:** [<- Previous](./03-custom-comparators-and-sorting-problems.md) | [Module Index](./README.md) | [Next ->](./05-quickselect-and-kth-element.md)
