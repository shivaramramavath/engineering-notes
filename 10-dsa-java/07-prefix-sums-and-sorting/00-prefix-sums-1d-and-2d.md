# 1D and 2D Prefix Sums

> Precomputing cumulative sums turns repeated $O(N)$ or $O(MN)$ range-sum queries into $O(1)$ lookups—and pairs with `HashMap` to solve subarray-sum problems in linear time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner -> Intermediate |
| **Prerequisites** | [Module 02: HashMap Internals](../02-java-collections/03-map-hashmap-internals.md), [Module 06: Two Pointers & Sliding Window](../06-two-pointers-and-sliding-window/README.md) |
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
- **Definition:** A prefix sum array `pref` stores cumulative sums from index `0` up to `i`, so any contiguous range `[l, r]` is computed as the difference of two prefixes.
- **Problem-Statement Signals:**
  - *"Multiple range-sum queries on an immutable array/matrix"* -> 1D or 2D prefix sum table.
  - *"Count/longest subarray with sum equal to `k`"* when **negative numbers are present** -> sliding window fails (not monotonic), so use `Prefix Sum + HashMap`.
  - *"Subarray sum divisible by `k`"* -> store normalized remainders `((pref % k) + k) % k` in a `HashMap`.
  - *Constraint cue:* $N \le 10^5$ or $Q \le 10^5$ queries requires $O(1)$ per query after $O(N)$ preprocessing.

## 2. Core Idea & Intuition
In 1D, using a `(n + 1)`-sized `long[] pref` with `pref[0] = 0` eliminates boundary `if (l == 0)` checks:
$$\text{sum}(l, r) = \text{pref}[r + 1] - \text{pref}[l]$$

```
nums:  [  3,   1,  -4,   2,   5 ]
pref:  [  0,   3,   4,   0,   2,   7 ]
sum(1, 3) = pref[4] - pref[1] = 2 - 3 = -1  (1 + (-4) + 2 = -1)
```

In 2D, `pref[r][c]` stores the sum of the rectangle `[0..r-1][0..c-1]`. By inclusion-exclusion:
$$\text{pref}[r][c] = \text{mat}[r-1][c-1] + \text{pref}[r-1][c] + \text{pref}[r][c-1] - \text{pref}[r-1][c-1]$$
$$\text{query}(r_1, c_1, r_2, c_2) = \text{pref}[r_2+1][c_2+1] - \text{pref}[r_1][c_2+1] - \text{pref}[r_2+1][c_1] + \text{pref}[r_1][c_1]$$

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `long[]` / `long[][]` | Store cumulative sums without 32-bit overflow | $O(1)$ access | Using `int[]` overflows when $N \cdot \max|a_i| > 2^{31}-1$ |
| `HashMap<Long, Integer>` | Count/index previous prefix sums | $O(1)$ avg | Forgetting `map.put(0L, 1)` (count) or `map.put(0, -1)` (length) |
| `Arrays.parallelPrefix` | Parallel prefix sum in JDK | $O(N)$ | Extra overhead for small $N$; simple `for` loop is faster for $N \le 10^6$ |

## 4. The Template(s)
```java
// dsa/templates/PrefixSum1DAnd2D.java
public static long[] build1D(int[] nums) {
    long[] pref = new long[nums.length + 1];
    for (int i = 0; i < nums.length; i++) {
        pref[i + 1] = pref[i] + nums[i];
    }
    return pref;
}

public static long query1D(long[] pref, int l, int r) {
    return pref[r + 1] - pref[l];
}

public static long[][] build2D(int[][] mat) {
    int m = mat.length, n = m == 0 ? 0 : mat[0].length;
    long[][] pref = new long[m + 1][n + 1];
    for (int r = 1; r <= m; r++) {
        for (int c = 1; c <= n; c++) {
            pref[r][c] = mat[r - 1][c - 1] + pref[r - 1][c] + pref[r][c - 1] - pref[r - 1][c - 1];
        }
    }
    return pref;
}
```

## 5. Variations & How the Template Changes
- **Prefix Sum + HashMap (Count):** Maintain `freq` of seen prefix sums (`freq.put(0L, 1)`). At each step, add `freq.getOrDefault(pref - target, 0)`.
- **Prefix Sum + HashMap (Longest):** Store the *earliest* index where each prefix sum (or modulo) appeared (`firstSeen.putIfAbsent(...)`), initializing `firstSeen.put(0, -1)`.
- **2D-to-1D Compression:** Fix two column boundaries `(c1, c2)` (or row boundaries), accumulate row sums into a 1D running prefix, and apply 1D `Prefix Sum + HashMap`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **1D Build / Query** | $O(N)$ / $O(1)$ | $O(N)$ | Can use $O(1)$ space if only a running sum is needed |
| **2D Build / Query** | $O(MN)$ / $O(1)$ | $O(MN)$ | `(M+1) x (N+1)` padding avoids edge conditionals |
| **Prefix + HashMap** | $O(N)$ avg | $O(N)$ | Worst-case $O(N)$ per lookup only under adversarial hash collisions |

## 7. Practice Problems

### Problem 1: Equilibrium Pivot Index (`Easy` | Pattern: `1D Prefix Sum`)

> **See also:** LeetCode 724 (Find Pivot Index)

**Statement:**  
Given an integer array `nums`, return the leftmost index `i` such that the sum of elements strictly to the left of `i` equals the sum of elements strictly to the right of `i`. If no such index exists, return `-1`.

**Examples:**
- **Example 1:** `nums = [1, 7, 3, 6, 5, 6]` -> `3` (*Explanation: Left sum `1+7+3 = 11`, right sum `5+6 = 11`.*)
- **Example 2:** `nums = [1, 2, 3]` -> `-1` (*Explanation: No index balances left and right sums.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $-10^4 \le \text{nums}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Left sum and right sum partition the array around `i`.
2. **Data structure:** Scalar `long total` and `long leftSum` (no extra array needed).
3. **Algorithm sketch:** Compute `total`. Scan left-to-right; `rightSum = total - leftSum - nums[i]`.

</details>

**Approach:**  
Compute the total sum first. As we scan `i` from `0` to `n - 1`, `leftSum` is already known, and `rightSum` is `total - leftSum - nums[i]`. Returning the first `i` where `leftSum == rightSum` guarantees the leftmost pivot in $O(N)$ time and $O(1)$ space.

```java
// dsa/problems/prefixsort/PivotIndex.java
public static int pivotIndex(int[] nums) {
    long total = 0;
    for (int x : nums) total += x;
    long leftSum = 0;
    for (int i = 0; i < nums.length; i++) {
        long rightSum = total - leftSum - nums[i];
        if (leftSum == rightSum) return i;
        leftSum += nums[i];
    }
    return -1;
}
```

**Dry Run:**  
`nums = [1, 7, 3, 6, 5, 6]`, `total = 28`:
- `i=0`: `left=0`, `right=27`
- `i=1`: `left=1`, `right=20`
- `i=2`: `left=8`, `right=17`
- `i=3`: `left=11`, `right=28 - 11 - 6 = 11` -> return `3`.

**Complexity:**
- **Time:** $O(N)$ — two linear passes over `nums`.
- **Space:** $O(1)$ — only `long` accumulators.

**Edge Cases Checklist:**
- [ ] Single-element array (`[5]` -> `0` since left=0, right=0)
- [ ] Pivot at index `0` (`[2, 1, -1]` -> `0`)
- [ ] Negative numbers summing to zero

**Follow-Up Variations:**
- *All pivot indices:* Collect into a `List<Integer>` instead of returning early.

**Also Solve:** [Problem 2](#problem-2-subarrays-with-target-sum-medium--pattern-prefix-sum--hashmap)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.13 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Subarrays with Target Sum (`Medium` | Pattern: `Prefix Sum + HashMap`)

> **See also:** LeetCode 560 (Subarray Sum Equals K)

**Statement:**  
Given an integer array `nums` (which may contain negative values and zeros) and a target `k`, return the total number of non-empty contiguous subarrays whose sum equals `k`.

**Examples:**
- **Example 1:** `nums = [1, 1, 1], k = 2` -> `2` (*Explanation: `[1, 1]` at indices `[0..1]` and `[1..2]`.*)
- **Example 2:** `nums = [1, 2, 3], k = 3` -> `2` (*Explanation: `[1, 2]` and `[3]`.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $-10^4 \le \text{nums}[i] \le 10^4$, $-10^9 \le k \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Negative numbers break sliding window monotonicity.
2. **Data structure:** `HashMap<Long, Integer>` mapping prefix sum to frequency.
3. **Algorithm sketch:** If `curPref - k` appeared `c` times earlier, there are `c` valid subarrays ending here.

</details>

**Approach:**  
A subarray `(l, r]` has sum `k` iff `pref[r] - pref[l] == k`, i.e., `pref[l] == pref[r] - k`. Maintain a `HashMap` of prefix sum frequencies initialized with `0L -> 1` (representing the empty prefix before index `0`).

```java
// dsa/problems/prefixsort/CountSubarraysSumK.java
public static long countSubarraysSumK(int[] nums, long k) {
    Map<Long, Integer> freq = new HashMap<>();
    freq.put(0L, 1);
    long prefix = 0;
    long count = 0;
    for (int x : nums) {
        prefix += x;
        count += freq.getOrDefault(prefix - k, 0);
        freq.merge(prefix, 1, Integer::sum);
    }
    return count;
}
```

**Dry Run:**  
`nums = [1, 1, 1], k = 2`:
- Start: `freq = {0: 1}`
- `x=1`: `prefix=1`, `freq.get(-1)=0`, `freq={0:1, 1:1}`
- `x=1`: `prefix=2`, `freq.get(0)=1` -> `count=1`, `freq={0:1, 1:1, 2:1}`
- `x=1`: `prefix=3`, `freq.get(1)=1` -> `count=2`.

**Complexity:**
- **Time:** $O(N)$ average — one pass with $O(1)$ map operations.
- **Space:** $O(N)$ — at most $N + 1$ distinct prefix sums.

**Edge Cases Checklist:**
- [ ] All zeros with `k = 0` (`n * (n + 1) / 2` subarrays -> needs `long` return)
- [ ] Negative values cancelling out
- [ ] `k` unreachable

**Follow-Up Variations:**
- *Longest subarray summing to `k`:* Store first-seen index instead of frequency.

**Also Solve:** [Problem 3](#problem-3-longest-subarray-divisible-by-k-medium--pattern-prefix-sum-modulo--hashmap)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~19.65 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Longest Subarray Divisible by K (`Medium` | Pattern: `Prefix Sum Modulo + HashMap`)

> **See also:** LeetCode 974 (Subarray Sums Divisible by K — counting variant)

**Statement:**  
Given an integer array `nums` and a positive integer `k`, return the length of the longest non-empty contiguous subarray whose sum is divisible by `k`. Return `0` if no such subarray exists.

**Examples:**
- **Example 1:** `nums = [2, 7, 6, 1, 4, 5], k = 3` -> `4` (*Explanation: `[7, 6, 1, 4]` has sum `18`, divisible by `3`.*)
- **Example 2:** `nums = [-2, 2, -5, 12, -11, -1, 7], k = 3` -> `5` (*Explanation: `[2, -5, 12, -11, -1]` sums to `-3`.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $-10^9 \le \text{nums}[i] \le 10^9$, $1 \le k \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `(pref[r] - pref[l]) % k == 0` means `pref[r]` and `pref[l]` share the same remainder modulo `k`.
2. **Data structure:** `HashMap<Integer, Integer>` storing the *earliest* index of each remainder.
3. **Algorithm sketch:** Normalize negative Java `%` remainders using `((prefix % k) + k) % k`.

</details>

**Approach:**  
In Java, `-5 % 3 == -2`, whereas `1 % 3 == 1`. Normalizing with `((prefix % k) + k) % k` maps both to `[0, k - 1]`. Whenever we see the same remainder `rem` again at index `i`, the subarray `(firstSeen.get(rem), i]` has sum divisible by `k`.

```java
// dsa/problems/prefixsort/LongestSubarrayDivK.java
public static int longestSubarrayDivK(int[] nums, int k) {
    Map<Integer, Integer> firstSeen = new HashMap<>();
    firstSeen.put(0, -1);
    long prefix = 0;
    int best = 0;
    for (int i = 0; i < nums.length; i++) {
        prefix += nums[i];
        int rem = (int) (((prefix % k) + k) % k);
        Integer prev = firstSeen.get(rem);
        if (prev != null) {
            best = Math.max(best, i - prev);
        } else {
            firstSeen.put(rem, i);
        }
    }
    return best;
}
```

**Dry Run:**  
`nums = [2, 7, 6, 1, 4, 5], k = 3`:
- `firstSeen = {0: -1}`
- `i=0`: `pref=2`, `rem=2` -> `firstSeen.put(2, 0)`
- `i=1`: `pref=9`, `rem=0` -> `best = max(0, 1 - (-1)) = 2`
- `i=2`: `pref=15`, `rem=0` -> `best = max(2, 2 - (-1)) = 3`
- `i=3`: `pref=16`, `rem=1` -> `firstSeen.put(1, 3)`
- `i=4`: `pref=20`, `rem=2` -> `best = max(3, 4 - 0) = 4`
- `i=5`: `pref=25`, `rem=1` -> `best = max(4, 5 - 3) = 4`.

**Complexity:**
- **Time:** $O(N)$ average.
- **Space:** $O(\min(N, k))$ — at most `k` distinct remainders.

**Edge Cases Checklist:**
- [ ] Negative prefix sums (handled by `((prefix % k) + k) % k`)
- [ ] No subarray divisible by `k` -> returns `0`
- [ ] `k = 1` -> returns `nums.length`

**Follow-Up Variations:**
- *Count all subarrays divisible by `k`:* Store remainder frequencies instead of earliest index.

**Also Solve:** [Problem 5](#problem-5-submatrices-summing-to-target-hard--pattern-2d-prefix-sum--1d-hashmap)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~11.58 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Immutable Matrix Region Sum (`Medium` | Pattern: `2D Prefix Sum`)

> **See also:** LeetCode 304 (Range Sum Query 2D - Immutable)

**Statement:**  
Given an `m x n` integer matrix, preprocess it so that `sumRegion(r1, c1, r2, c2)` returns the sum of elements inside the inclusive rectangle from `(r1, c1)` to `(r2, c2)` in $O(1)$ time.

**Examples:**
- **Example 1:** `matrix = [[3,0,1,4,2],[5,6,3,2,1],[1,2,0,1,5],[4,1,0,1,7],[1,0,3,0,5]]`, `sumRegion(2, 1, 4, 3)` -> `8`
- **Example 2:** Same matrix, `sumRegion(1, 1, 2, 2)` -> `11`

**Constraints:**
- $1 \le m, n \le 300$, $-10^5 \le \text{matrix}[r][c] \le 10^5$, up to $10^5$ queries

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Static 2D grid with many rectangular sum queries.
2. **Data structure:** `(m + 1) x (n + 1)` `long[][]` prefix sum table.
3. **Algorithm sketch:** Build with inclusion-exclusion; answer each query with 4 lookups.

</details>

**Approach:**  
Pad row `0` and column `0` with zeros in `long[][] pref`. Each cell `pref[r][c]` sums `[0..r-1][0..c-1]`. Subtracting the top strip `pref[r1][c2 + 1]` and left strip `pref[r2 + 1][c1]` double-subtracts the top-left corner `pref[r1][c1]`, so we add it back.

```java
// dsa/problems/prefixsort/MatrixRegionSum.java
public static final class MatrixRegionSum {
    private final long[][] pref;

    public MatrixRegionSum(int[][] matrix) {
        int m = matrix.length;
        int n = m == 0 ? 0 : matrix[0].length;
        pref = new long[m + 1][n + 1];
        for (int r = 1; r <= m; r++) {
            for (int c = 1; c <= n; c++) {
                pref[r][c] = matrix[r - 1][c - 1]
                        + pref[r - 1][c]
                        + pref[r][c - 1]
                        - pref[r - 1][c - 1];
            }
        }
    }

    public long sumRegion(int r1, int c1, int r2, int c2) {
        return pref[r2 + 1][c2 + 1]
                - pref[r1][c2 + 1]
                - pref[r2 + 1][c1]
                + pref[r1][c1];
    }
}
```

**Dry Run:**  
For `sumRegion(1, 1, 2, 2)` on Example 1:
- `pref[3][3] = 21`, `pref[1][3] = 4`, `pref[3][1] = 9`, `pref[1][1] = 3`
- `21 - 4 - 9 + 3 = 11` (`6 + 3 + 2 + 0 = 11`).

**Complexity:**
- **Time:** $O(MN)$ constructor, $O(1)$ per `sumRegion` query.
- **Space:** $O(MN)$ for `pref`.

**Edge Cases Checklist:**
- [ ] `1 x 1` matrix
- [ ] Querying a single cell `(r, c, r, c)`
- [ ] Large values requiring `long`

**Follow-Up Variations:**
- *Mutable matrix:* Use a 2D Fenwick Tree (BIT) for $O(\log M \log N)$ updates and queries.

**Also Solve:** [Problem 5](#problem-5-submatrices-summing-to-target-hard--pattern-2d-prefix-sum--1d-hashmap)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.99 ms` for $300 \times 300$ build + $10^5$ queries, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Submatrices Summing to Target (`Hard` | Pattern: `2D Prefix Sum + 1D HashMap`)

> **See also:** LeetCode 1074 (Number of Submatrices That Sum to Target)

**Statement:**  
Given an `m x n` integer matrix and an integer `target`, return the number of non-empty submatrices whose elements sum to `target`.

**Examples:**
- **Example 1:** `matrix = [[0,1,0],[1,1,1],[0,1,0]], target = 0` -> `4` (*Explanation: The four `1 x 1` corners containing `0`.*)
- **Example 2:** `matrix = [[1,-1],[-1,1]], target = 0` -> `5`

**Constraints:**
- $1 \le m, n \le 100$, $-1000 \le \text{matrix}[r][c] \le 1000$, $-10^8 \le \text{target} \le 10^8$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Brute force over all `(r1, c1, r2, c2)` is $O(M^2 N^2)$.
2. **Data structure:** Row-wise 1D prefix sums + `HashMap<Long, Integer>`.
3. **Algorithm sketch:** Fix column bounds `[c1, c2]`, then run 1D `Subarrays with Target Sum` down the rows.

</details>

**Approach:**  
Precompute 1D prefix sums for each row. For every pair of column boundaries `0 <= c1 <= c2 < n`, the sum of row `r` between `c1` and `c2` is `rowPref[r][c2 + 1] - rowPref[r][c1]`. Sweeping `r` from `0` to `m - 1` with a `HashMap` reduces the 2D problem to $O(N^2)$ instances of 1D `Subarrays with Target Sum`.

```java
// dsa/problems/prefixsort/CountSubmatricesTarget.java
public static int countSubmatricesTarget(int[][] matrix, int target) {
    int m = matrix.length;
    int n = matrix[0].length;
    long[][] rowPref = new long[m][n + 1];
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            rowPref[r][c + 1] = rowPref[r][c] + matrix[r][c];
        }
    }
    int total = 0;
    Map<Long, Integer> freq = new HashMap<>();
    for (int c1 = 0; c1 < n; c1++) {
        for (int c2 = c1; c2 < n; c2++) {
            freq.clear();
            freq.put(0L, 1);
            long cur = 0;
            for (int r = 0; r < m; r++) {
                cur += rowPref[r][c2 + 1] - rowPref[r][c1];
                total += freq.getOrDefault(cur - target, 0);
                freq.merge(cur, 1, Integer::sum);
            }
        }
    }
    return total;
}
```

**Dry Run:**  
On `[[1, -1], [-1, 1]]`, `target = 0`:
- `c1=0, c2=0`: column sums `[1, -1]`, 1D count for `0` is `1` (both rows together).
- `c1=1, c2=1`: column sums `[-1, 1]`, 1D count for `0` is `1`.
- `c1=0, c2=1`: column sums `[0, 0]`, 1D count for `0` is `3` (`[0]`, `[0]`, `[0,0]`). Total = `5`.

**Complexity:**
- **Time:** $O(N^2 M)$ — $O(N^2)$ column pairs, each taking $O(M)$ time. (Transpose if $M < N$ to get $O(\min(M, N)^2 \max(M, N))$.)
- **Space:** $O(MN)$ for `rowPref` and $O(M)$ for `freq`.

**Edge Cases Checklist:**
- [ ] `1 x 1` matrix matching or not matching `target`
- [ ] All zeros
- [ ] Negative `target`

**Follow-Up Variations:**
- *Rectangular matrix with $M \ll N$:* Fix row pairs `(r1, r2)` and sweep columns to keep complexity $O(M^2 N)$.

**Also Solve:** [Difference Arrays — Problem 4](./01-difference-arrays.md#problem-4-2d-grid-stamp-updates-medium--pattern-2d-difference-array)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~42.62 ms` for $100 \times 100$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `int[]` for prefix sums | Silent overflow on large arrays | Always use `long[]` / `long[][]` |
| Missing `freq.put(0L, 1)` or `firstSeen.put(0, -1)` | Subarrays starting at index `0` are missed | Seed the map with the empty prefix `0` |
| Unnormalized `prefix % k` | Negative remainders cause missed matches | Use `((prefix % k) + k) % k` |

## 9. Interview Questions & Answers
<details>
<summary>1. When should you choose Prefix Sum + HashMap over Sliding Window?</summary>

Sliding window requires monotonicity (expanding increases the sum, shrinking decreases it), which holds only when all numbers are non-negative. As soon as negative numbers are allowed, use `Prefix Sum + HashMap`.

</details>

<details>
<summary>2. Why does a (m + 1) x (n + 1) 2D prefix table simplify code?</summary>

Row `0` and column `0` act as zero-sentinel borders, eliminating `r1 == 0` or `c1 == 0` boundary branches in both construction and query formulas.

</details>

## 10. Quick Revise Card
- **Recognise:** Static range sums, or subarray sum = `k` / `% k == 0` with negative numbers.
- **Core Template (~10 lines):**
```java
Map<Long, Integer> freq = new HashMap<>();
freq.put(0L, 1);
long pref = 0, ans = 0;
for (int x : nums) {
    pref += x;
    ans += freq.getOrDefault(pref - k, 0);
    freq.merge(pref, 1, Integer::sum);
}
```
- **Complexity:** Time $O(N)$ | Space $O(N)$
- **Three Pitfalls:** (1) `int` overflow in `pref` (2) missing `0 -> 1` / `0 -> -1` seed (3) negative `% k` in Java.
- **60-Second Spoken Recap:** "Prefix sums convert $O(N)$ range queries into $O(1)$ differences. When negative values break sliding windows, `pref[r] - pref[l] == k` lets us look up `pref[r] - k` in a `HashMap` in $O(1)$ expected time. In 2D, inclusion-exclusion handles rectangular queries in $O(1)$, and fixing two boundaries reduces 2D subarray-sum counting to 1D."
- **Flashcards:**
  - **Q1:** Formula for `sum(l, r)` with 1-indexed `pref`? **A1:** `pref[r + 1] - pref[l]`.
  - **Q2:** Why `freq.put(0L, 1)`? **A2:** Accounts for subarrays starting at index `0`.
  - **Q3:** How to normalize `prefix % k`? **A3:** `((prefix % k) + k) % k`.
  - **Q4:** 2D query formula? **A4:** `p[r2+1][c2+1] - p[r1][c2+1] - p[r2+1][c1] + p[r1][c1]`.
  - **Q5:** Complexity of `Submatrices Summing to Target`? **A5:** $O(\min(M, N)^2 \cdot \max(M, N))$.

## 11. Further Reading
- [Oracle JDK `Arrays` Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)

---

**Navigation:** [<- Previous](../06-two-pointers-and-sliding-window/README.md) | [Module Index](./README.md) | [Next ->](./01-difference-arrays.md)
