# Coordinate Compression

> Mapping sparse values up to $\pm 10^9$ onto dense ranks `0..M-1` (or `1..M`) so difference arrays, 2D grids, and Fenwick trees work in $O(N \log N)$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate -> Hard |
| **Prerequisites** | [Difference Arrays](./01-difference-arrays.md), [Sorting Algorithms](./02-sorting-algorithms.md) |
| **Estimated Time** | 60–75 min |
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
- **Definition:** Replacing each value `x` in a sparse domain (e.g. `[-10^9, 10^9]`) with its dense sorted rank `0..M-1` (or `1..M` for Fenwick Trees), preserving all `<`, `==`, and `>` relationships.
- **Problem-Statement Signals:**
  - *"Coordinates up to $10^9$, but only $N \le 10^5$ points/intervals/rectangles"* -> compress endpoints into `[0..2N]`.
  - *"Use a Fenwick Tree / Segment Tree on negative or huge values"* -> compress values to `1..M` first.
  - *"Compute union area of $N \le 200$ rectangles with $10^9$ coordinates"* -> 2D coordinate compression on `x` and `y` axes separately.

## 2. Core Idea & Intuition
When only relative order matters (or when intervals only change state at their endpoints), the billion empty coordinates between `10` and `1_000_000_000` carry no information.

```
Raw:         [ 40,  10,  20,  30,  20 ]
Sort+Dedup:  [ 10,  20,  30,  40 ]   (m = 4 unique values)
1-based:     [  4,   1,   2,   3,   2 ]
```
In 2D, compressing `xs[]` and `ys[]` partitions the plane into `(mx - 1) x (my - 1)` elementary cells, where cell `(i, j)` has real width `xs[i + 1] - xs[i]` and height `ys[j + 1] - ys[j]`.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Arrays.sort` + in-place dedup + `Arrays.binarySearch` | Fast, zero-boxing compression | $O(N \log N)$ | Must pass `0, m` bounds to `Arrays.binarySearch(a, 0, m, key)` |
| `TreeSet` + `HashMap` | Alternative compression | $O(N \log N)$ | Heavy boxing overhead (`Integer` / `Long` objects) |
| Fenwick Tree (`int[]` / `long[]`) | 1-indexed prefix frequency queries | $O(\log M)$ | Always use **1-based** ranks (`rank + 1`) for BIT |

## 4. The Template(s)
```java
// dsa/templates/CoordinateCompression.java
public static int[] compress(int[] arr) {
    int n = arr.length;
    int[] sorted = arr.clone();
    Arrays.sort(sorted);
    int m = 0;
    for (int x : sorted) {
        if (m == 0 || x != sorted[m - 1]) sorted[m++] = x;
    }
    int[] ranks = new int[n];
    for (int i = 0; i < n; i++) {
        ranks[i] = Arrays.binarySearch(sorted, 0, m, arr[i]); // 0-based (add +1 for BIT)
    }
    return ranks;
}
```

## 5. Variations & How the Template Changes
- **Interval Endpoints:** Collect both `l` and `r + 1` (for closed `[l, r]`) into `long[] coords` so `r + 1` never overflows `Integer.MAX_VALUE`.
- **Query Offsets (`d[j] + diff`):** Compress *both* the inserted values `d[i]` and the queried thresholds `d[j] + diff` into the same coordinate table.
- **2D Compression:** Compress `x` coordinates and `y` coordinates independently, then multiply each covered cell by `(long) (xs[i + 1] - xs[i]) * (ys[j + 1] - ys[j])`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Compression Build** | $O(N \log N)$ | $O(N)$ | Dominated by `Arrays.sort` |
| **Rank Lookup** | $O(\log M)$ | $O(1)$ | `Arrays.binarySearch(sorted, 0, m, x)` |

## 7. Practice Problems

### Problem 1: Array Rank Transform (`Easy` | Pattern: `Sort + Deduplicate + Binary Search`)

> **See also:** LeetCode 1331 (Rank Transform of an Array)

**Statement:**  
Given an integer array `arr`, replace each element with its 1-based rank in sorted order (equal elements receive the same rank, and ranks are consecutive `1, 2, ...`).

**Examples:**
- **Example 1:** `arr = [40, 10, 20, 30]` -> `[4, 1, 2, 3]`
- **Example 2:** `arr = [100, 100, 100]` -> `[1, 1, 1]`

**Constraints:**
- $0 \le \text{arr.length} \le 10^5$, $-10^9 \le \text{arr}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Map arbitrary `int`s to `1..m` preserving order.
2. **Data structure:** Cloned sorted array deduplicated in-place + `Arrays.binarySearch`.
3. **Algorithm sketch:** Sort clone, compact unique elements into `0..m-1`, look up each `arr[i]` and add `1`.

</details>

**Approach:**  
Clone and sort `arr`, compact unique values into `sorted[0..m-1]`, then binary search each original element in `sorted[0..m-1]` and add `1`. Zero `HashMap` or `Integer` boxing is needed.

```java
// dsa/problems/prefixsort/ArrayRankTransform.java
public static int[] arrayRankTransform(int[] arr) {
    int n = arr.length;
    if (n == 0) return new int[0];
    int[] sorted = arr.clone();
    Arrays.sort(sorted);
    int m = 1;
    for (int i = 1; i < n; i++) {
        if (sorted[i] != sorted[i - 1]) sorted[m++] = sorted[i];
    }
    int[] res = new int[n];
    for (int i = 0; i < n; i++) {
        res[i] = Arrays.binarySearch(sorted, 0, m, arr[i]) + 1;
    }
    return res;
}
```

**Dry Run:**  
`arr = [40, 10, 20, 30]` -> `sorted = [10, 20, 30, 40], m = 4`.
Binary searches give `3, 0, 1, 2`; `+ 1` yields `[4, 1, 2, 3]`.

**Complexity:**
- **Time:** $O(N \log N)$.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [ ] Empty array
- [ ] All elements equal -> `[1, 1, ...]`

**Follow-Up Variations:**
- *Need reverse mapping:* `sorted[rank - 1]` gives the original value in $O(1)$.

**Also Solve:** [Problem 2](#problem-2-peak-overlapping-intervals-on-large-coordinates-medium--pattern-1d-coordinate-compression--difference-array)

**Verified:** Unit tests (`2` cases) + randomized order-preservation stress test (`2,000` cases, seed `42`) + max-constraint timing (`~25.34 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Peak Overlapping Intervals on Large Coordinates (`Medium` | Pattern: `1D Coordinate Compression + Difference Array`)

**Statement:**  
Given `n` closed intervals `[l, r]` with coordinates up to $10^9$, return the maximum number of intervals that cover any single integer point.

**Examples:**
- **Example 1:** `intervals = [[1,5], [2,6], [4,8], [7,9]]` -> `3` (*Explanation: Points `4` and `5` are covered by 3 intervals.*)

**Constraints:**
- $0 \le \text{intervals.length} \le 10^5$, $0 \le l \le r \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Difference array needs dense indices, but coordinates reach $10^9$.
2. **Data structure:** `long[] coords` storing `l` and `(long) r + 1` + `int[] diff`.
3. **Algorithm sketch:** Compress all `2n` endpoints, apply `+1` at `rank(l)` and `-1` at `rank(r + 1)`, then sweep for max prefix sum.

</details>

**Approach:**  
Collect all `l` and `(long) r + 1` into `coords` (using `long` so `Integer.MAX_VALUE + 1` never overflows), sort and deduplicate into `m` points, and run a standard 1D difference array over `[0..m]`.

```java
// dsa/problems/prefixsort/MaxOverlapPointCount.java
public static int maxOverlapPointCount(int[][] intervals) {
    if (intervals.length == 0) return 0;
    long[] coords = new long[intervals.length * 2];
    int p = 0;
    for (int[] iv : intervals) {
        coords[p++] = iv[0];
        coords[p++] = (long) iv[1] + 1L;
    }
    Arrays.sort(coords);
    int m = 1;
    for (int i = 1; i < coords.length; i++) {
        if (coords[i] != coords[i - 1]) coords[m++] = coords[i];
    }
    int[] diff = new int[m + 1];
    for (int[] iv : intervals) {
        int lIdx = Arrays.binarySearch(coords, 0, m, iv[0]);
        int rIdx = Arrays.binarySearch(coords, 0, m, (long) iv[1] + 1L);
        diff[lIdx]++;
        diff[rIdx]--;
    }
    int cur = 0, best = 0;
    for (int i = 0; i < m; i++) {
        cur += diff[i];
        if (cur > best) best = cur;
    }
    return best;
}
```

**Dry Run:**  
`[[1,5], [2,6], [4,8], [7,9]]`: `coords = [1, 2, 4, 6, 7, 9, 10]`.
`diff` rises to `3` at index `2` (`coord = 4`), drops to `2` at `coord = 6`. Max = `3`.

**Complexity:**
- **Time:** $O(N \log N)$.
- **Space:** $O(N)$ for `coords` and `diff`.

**Edge Cases Checklist:**
- [ ] Empty input -> `0`
- [ ] Single-point intervals `[x, x]` (`x` and `x + 1` are distinct, handled cleanly)

**Follow-Up Variations:**
- *Earliest point achieving peak:* Record `coords[i]` when `cur > best`.

**Also Solve:** [Difference Arrays — Problem 2](./01-difference-arrays.md#problem-2-shuttle-bus-capacity-medium--pattern-difference-array-capacity-check)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~50.80 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Count Smaller Elements to the Right via BIT (`Medium` | Pattern: `Coordinate Compression + Fenwick Tree`)

> **See also:** LeetCode 315 (Count of Smaller Numbers After Self)

**Statement:**  
Given an integer array `nums` (with arbitrary 32-bit values), return `counts` where `counts[i]` is the number of indices `j > i` with `nums[j] < nums[i]`, using Coordinate Compression and a Fenwick Tree.

**Examples:**
- **Example 1:** `nums = [5, 2, 6, 1]` -> `[2, 1, 1, 0]`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$, $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sweeping right-to-left, we need "how many seen elements have rank `< rank(nums[i])`".
2. **Data structure:** 1-indexed Fenwick Tree (`Fenwick`) of size `m`.
3. **Algorithm sketch:** Compress `nums` to `1..m`. Sweep `i = n - 1` down to `0`: query `bit.query(rank - 1)`, then `bit.add(rank, 1)`.

</details>

**Approach:**  
Compressing `nums` maps all values into `1..m` ($m \le n$). Sweeping right-to-left, the Fenwick Tree holds frequencies of all elements to the right of `i`, so `bit.query(rank - 1)` counts all strictly smaller elements to the right in $O(\log M)$.

```java
// dsa/problems/prefixsort/CountSmallerBIT.java
public static int[] countSmallerBIT(int[] nums) {
    int n = nums.length;
    if (n == 0) return new int[0];
    int[] sorted = nums.clone();
    Arrays.sort(sorted);
    int m = 1;
    for (int i = 1; i < n; i++) {
        if (sorted[i] != sorted[i - 1]) sorted[m++] = sorted[i];
    }
    Fenwick bit = new Fenwick(m);
    int[] res = new int[n];
    for (int i = n - 1; i >= 0; i--) {
        int rank = Arrays.binarySearch(sorted, 0, m, nums[i]) + 1;
        res[i] = (int) bit.query(rank - 1);
        bit.add(rank, 1);
    }
    return res;
}
```

**Dry Run:**  
`nums = [5, 2, 6, 1]`, ranks: `1->1, 2->2, 5->3, 6->4`.
- `i=3 (1, r=1)`: `query(0)=0`, `add(1, 1)`
- `i=2 (6, r=4)`: `query(3)=1`, `add(4, 1)`
- `i=1 (2, r=2)`: `query(1)=1`, `add(2, 1)`
- `i=0 (5, r=3)`: `query(2)=2`, `add(3, 1)` -> `[2, 1, 1, 0]`.

**Complexity:**
- **Time:** $O(N \log N)$.
- **Space:** $O(N)$ for `sorted`, `bit`, and `res`.

**Edge Cases Checklist:**
- [ ] Duplicate values (`query(rank - 1)` excludes equal ranks)
- [ ] Negative values up to `-10^9`

**Follow-Up Variations:**
- *Merge Sort alternative:* See [Merge Sort Applications — Problem 3](./04-merge-sort-applications-counting-inversions.md#problem-3-count-smaller-elements-to-the-right-hard--pattern-merge-sort--index-tracking).

**Also Solve:** [Problem 5](#problem-5-pairs-with-bounded-difference-hard--pattern-coordinate-compression--fenwick-tree)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~19.91 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Area of Union of Rectangles (`Hard` | Pattern: `2D Coordinate Compression + 2D Difference Array`)

> **See also:** LeetCode 850 (Rectangle Area II)

**Statement:**  
Given `n` axis-aligned rectangles `rects[i] = [x1, y1, x2, y2]` (with `x1 < x2`, `y1 < y2`), compute the total area covered by at least one rectangle as a `long`.

**Examples:**
- **Example 1:** `rects = [[0,0,2,2], [1,0,2,3], [1,0,3,1]]` -> `6`

**Constraints:**
- $0 \le n \le 200$, $0 \le x_1 < x_2 \le 10^9$, $0 \le y_1 < y_2 \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $N \le 200$ means at most $2N \le 400$ distinct `x` and `y` coordinates!
2. **Data structure:** Compressed `xs[0..mx-1]`, `ys[0..my-1]` + `int[][] diff` of size `mx x my`.
3. **Algorithm sketch:** Apply 2D difference updates on compressed indices, sweep 2D prefix sums, and sum `(long)(xs[i+1] - xs[i]) * (ys[j+1] - ys[j])` wherever `diff[i][j] > 0`.

</details>

**Approach:**  
Collect all `x1, x2` into `xs` and `y1, y2` into `ys`, sort and deduplicate each. Map each rectangle to `[x1_idx .. x2_idx - 1] x [y1_idx .. y2_idx - 1]` using a 2D difference array. After computing the 2D prefix sum, any cell `(i, j)` with `diff[i][j] > 0` contributes `(long)(xs[i + 1] - xs[i]) * (ys[j + 1] - ys[j])` to the total area.

```java
// dsa/problems/prefixsort/RectangleUnionArea.java
public static long rectangleUnionArea(int[][] rects) {
    int n = rects.length;
    if (n == 0) return 0;
    int[] xs = new int[2 * n];
    int[] ys = new int[2 * n];
    for (int i = 0; i < n; i++) {
        xs[2 * i] = rects[i][0];
        xs[2 * i + 1] = rects[i][2];
        ys[2 * i] = rects[i][1];
        ys[2 * i + 1] = rects[i][3];
    }
    int mx = uniqueInPlace(xs);
    int my = uniqueInPlace(ys);
    int[][] diff = new int[mx][my];
    for (int[] r : rects) {
        int x1 = Arrays.binarySearch(xs, 0, mx, r[0]);
        int x2 = Arrays.binarySearch(xs, 0, mx, r[2]);
        int y1 = Arrays.binarySearch(ys, 0, my, r[1]);
        int y2 = Arrays.binarySearch(ys, 0, my, r[3]);
        diff[x1][y1]++;
        diff[x1][y2]--;
        diff[x2][y1]--;
        diff[x2][y2]++;
    }
    long area = 0;
    for (int i = 0; i < mx - 1; i++) {
        for (int j = 0; j < my - 1; j++) {
            if (i > 0) diff[i][j] += diff[i - 1][j];
            if (j > 0) diff[i][j] += diff[i][j - 1];
            if (i > 0 && j > 0) diff[i][j] -= diff[i - 1][j - 1];
            if (diff[i][j] > 0) {
                area += (long) (xs[i + 1] - xs[i]) * (ys[j + 1] - ys[j]);
            }
        }
    }
    return area;
}
```

**Dry Run:**  
For `[[0,0,2,2], [1,0,2,3], [1,0,3,1]]`:
- `xs = [0, 1, 2, 3]`, `ys = [0, 1, 2, 3]`.
- Covered cells sum to `2 + 1 + 1 + 1 + 1 = 6`.

**Complexity:**
- **Time:** $O(N^2)$ — `mx, my <= 2N`.
- **Space:** $O(N^2)$ for `diff`.

**Edge Cases Checklist:**
- [ ] Empty `rects` -> `0`
- [ ] Identical overlapping rectangles (counted once via `diff[i][j] > 0`)
- [ ] Area $> 2^{31} - 1$ (requires `long` cast before multiplication)

**Follow-Up Variations:**
- *$N \le 10^5$:* Sweep-line along `x` with a Segment Tree over compressed `y` intervals in $O(N \log N)$.

**Also Solve:** [Difference Arrays — Problem 4](./01-difference-arrays.md#problem-4-2d-grid-stamp-updates-medium--pattern-2d-difference-array)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.62 ms` for $N=200$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Pairs with Bounded Difference (`Hard` | Pattern: `Coordinate Compression + Fenwick Tree`)

> **See also:** LeetCode 2426 (Number of Pairs Satisfying Inequality)

**Statement:**  
Given two integer arrays `nums1` and `nums2` of length `n` and an integer `diff`, return the number of pairs `(i, j)` with `0 <= i < j < n` such that `nums1[i] - nums1[j] <= nums2[i] - nums2[j] + diff`.

**Examples:**
- **Example 1:** `nums1 = [3, 2, 5], nums2 = [2, 2, 1], diff = 1` -> `3` (*Explanation: All 3 pairs `(0,1), (0,2), (1,2)` satisfy the condition.*)
- **Example 2:** `nums1 = [3, -1], nums2 = [-2, 2], diff = -1` -> `0`

**Constraints:**
- $2 \le n \le 10^5$, $-10^4 \le \text{nums1}[i], \text{nums2}[i], \text{diff} \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Separate `i` terms from `j` terms algebraically!
2. **Data structure:** `d[k] = nums1[k] - nums2[k]` + Coordinate Compression + Fenwick Tree.
3. **Algorithm sketch:** `nums1[i] - nums1[j] <= nums2[i] - nums2[j] + diff` rearranges to `d[i] <= d[j] + diff`. Compress all `d[k]` and `d[k] + diff`, then sweep `j` left-to-right.

</details>

**Approach:**  
Algebraic separation is the key: define `d[k] = (long) nums1[k] - nums2[k]`. The inequality becomes `d[i] <= d[j] + diff` for `i < j`. Compress all `2n` values `{d[k], d[k] + diff}` into `[1..m]`, then sweep `j = 0..n-1`: query `bit.query(rank(d[j] + diff))` to count all valid `i < j`, then insert `bit.add(rank(d[j]), 1)`.

```java
// dsa/problems/prefixsort/BoundedDiffPairs.java
public static long countBoundedDiffPairs(int[] nums1, int[] nums2, int diff) {
    int n = nums1.length;
    long[] vals = new long[2 * n];
    long[] d = new long[n];
    for (int i = 0; i < n; i++) {
        d[i] = (long) nums1[i] - nums2[i];
        vals[2 * i] = d[i];
        vals[2 * i + 1] = d[i] + diff;
    }
    Arrays.sort(vals);
    int m = 0;
    for (long v : vals) {
        if (m == 0 || v != vals[m - 1]) vals[m++] = v;
    }
    Fenwick bit = new Fenwick(m);
    long ans = 0;
    for (int j = 0; j < n; j++) {
        int qRank = Arrays.binarySearch(vals, 0, m, d[j] + diff) + 1;
        ans += bit.query(qRank);
        int curRank = Arrays.binarySearch(vals, 0, m, d[j]) + 1;
        bit.add(curRank, 1);
    }
    return ans;
}
```

**Dry Run:**  
`nums1 = [3, 2, 5], nums2 = [2, 2, 1], diff = 1`: `d = [1, 0, 4]`.
- `j=0 (d=1)`: query `<= 2` -> `0`, add `1`.
- `j=1 (d=0)`: query `<= 1` -> `1` (`d[0]=1`), add `0`.
- `j=2 (d=4)`: query `<= 5` -> `2` (`d[0]=1, d[1]=0`), add `4`. Total = `3`.

**Complexity:**
- **Time:** $O(N \log N)$.
- **Space:** $O(N)$ for `vals`, `d`, and `bit`.

**Edge Cases Checklist:**
- [ ] Negative `diff`
- [ ] All pairs valid ($N(N-1)/2$ exceeds `int`, so return `long`)

**Follow-Up Variations:**
- *Merge Sort alternative:* Count `d[i] <= d[j] + diff` during Merge Sort of `d[]`, just like `Reverse Pairs`.

**Also Solve:** [Merge Sort Applications — Problem 4](./04-merge-sort-applications-counting-inversions.md#problem-4-count-reverse-pairs-hard--pattern-merge-sort--two-pointers)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~39.53 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Calling `Arrays.binarySearch(sorted, x)` without `(0, m)` | Searches trailing un-deduplicated elements | Always pass `Arrays.binarySearch(sorted, 0, m, x)` |
| Using 0-based index in Fenwick Tree | Infinite loop on `i -= i & -i` when `i == 0` | Add `+ 1` so BIT ranks are `1..m` |
| Missing `d[j] + diff` from compression table | `binarySearch` returns negative insertion point | Include both inserted values and query targets before sorting |

## 9. Interview Questions & Answers
<details>
<summary>1. When should you use Arrays.sort + binarySearch vs TreeSet + HashMap for compression?</summary>

`Arrays.sort` + in-place dedup + `Arrays.binarySearch` operates purely on primitives (`int[]` / `long[]`), avoiding `Integer`/`Long` boxing and `HashMap` node allocations—typically 3–5x faster in Java.

</details>

<details>
<summary>2. Why must both d[i] and d[i] + diff be included in the compression array?</summary>

If `d[j] + diff` is not in `vals`, `Arrays.binarySearch` returns `-(insertionPoint) - 1`. Including all query targets guarantees an exact hit and makes rank lookup a one-liner.

</details>

## 10. Quick Revise Card
- **Recognise:** Sparse $10^9$ or negative coordinates with $N \le 10^5$ needing array-backed structures (diff array, 2D grid, BIT).
- **Core Template (~10 lines):**
```java
long[] vals = raw.clone();
Arrays.sort(vals);
int m = 0;
for (long v : vals) if (m == 0 || v != vals[m - 1]) vals[m++] = v;
int rank1Based = Arrays.binarySearch(vals, 0, m, target) + 1;
```
- **Complexity:** Time $O(N \log N)$ | Space $O(N)$
- **Three Pitfalls:** (1) `binarySearch` without `(0, m)` (2) 0-based BIT index (3) forgetting query offsets in `vals`.
- **60-Second Spoken Recap:** "Coordinate compression maps sparse values up to $10^9$ into dense ranks `0..M-1` via sort, deduplication, and `Arrays.binarySearch`. That lets us run 1D/2D difference arrays and 1-indexed Fenwick Trees in $O(N \log N)$ time and $O(N)$ space."
- **Flashcards:**
  - **Q1:** Why pass `(0, m)` to `Arrays.binarySearch`? **A1:** Trailing slots `[m..n-1]` hold stale duplicates.
  - **Q2:** Why add `+1` to ranks for a Fenwick Tree? **A2:** BIT requires 1-based indices (`i += i & -i` loops at `0`).
  - **Q3:** How to compress closed intervals `[l, r]`? **A3:** Compress `l` and `(long) r + 1L`.
  - **Q4:** Area of cell `(i, j)` in 2D compression? **A4:** `(long)(xs[i+1] - xs[i]) * (ys[j+1] - ys[j])`.
  - **Q5:** How to rewrite `a[i] - a[j] <= b[i] - b[j] + diff`? **A5:** `(a[i] - b[i]) <= (a[j] - b[j]) + diff`.

## 11. Further Reading
- [Oracle JDK `Arrays.binarySearch` Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html#binarySearch(int%5B%5D,int,int,int))

---

**Navigation:** [<- Previous](./05-quickselect-and-kth-element.md) | [Module Index](./README.md) | [Next ->](../08-binary-search/README.md)
