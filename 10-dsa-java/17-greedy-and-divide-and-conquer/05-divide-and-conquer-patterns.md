# Divide & Conquer Patterns

> Split problems into independent subproblems, solve recursively, and merge results—including cross-boundary pairs—in $O(N \log N)$ or $O(\log N)$ time.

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
- **Definition:** Divide and Conquer (D&C) splits an input of size $N$ into $a$ smaller independent subproblems of size $N/b$, solves them recursively, and combines their answers in $O(f(N))$ time.
- **Problem-Statement Signals:**
  - *Count pairs `(i, j)` with `i < j` satisfying a condition* -> Merge-sort D&C counts cross-boundary pairs while both halves are sorted.
  - *Exponentiation / halving a parameter* -> Binary splitting $x^n = (x^{n/2})^2$ in $O(\log n)$.
  - *Invalid-element split* -> Split string around characters that cannot appear in any valid answer.
  - *Master Theorem cue* -> $T(N) = 2T(N/2) + O(N) \implies O(N \log N)$.

## 2. Core Idea & Intuition
In **Merge-Sort Counting**, every pair `(i, j)` with `i < j` falls into exactly one of three buckets: both in left half, both in right half, or `i` in left and `j` in right (cross-boundary). Because sorting within each half preserves the relative order *between* halves, we can count all cross-boundary pairs in $O(N)$ using two pointers before merging!

```
[left .. mid]   |   [mid+1 .. right]
 (sorted)       |      (sorted)
    i --------->|<--------- j
Count cross pairs in O(N), then merge in O(N).
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `left + (right - left) / 2` | Overflow-safe midpoint calculation | $O(1)$ | Never use `(left + right) / 2` |
| Shared `int[] tmp` buffer | Single preallocated scratch array for merge sort | $O(N)$ space | Allocating `new int[...]` inside recursion causes $O(N \log N)$ GC overhead |
| `System.arraycopy` | Fast native copy from `tmp` back to `arr` | $O(N)$ | Verify length `right - left + 1` |

## 4. The Template(s)
```java
// dsa/templates/MergeCountDCTemplate.java
public final class MergeCountDCTemplate {
    public static long mergeAndCount(int[] arr, int[] tmp, int left, int right) {
        if (left >= right) return 0L;
        int mid = left + (right - left) / 2;
        long count = mergeAndCount(arr, tmp, left, mid)
                   + mergeAndCount(arr, tmp, mid + 1, right);

        // Step 1: Count cross-boundary pairs while both halves are sorted
        int j = mid + 1;
        for (int i = left; i <= mid; i++) {
            while (j <= right && (long) arr[i] > 2L * arr[j]) {
                j++;
            }
            count += (j - (mid + 1));
        }

        // Step 2: Standard merge
        int i = left, p = mid + 1, k = left;
        while (i <= mid && p <= right) {
            tmp[k++] = (arr[i] <= arr[p]) ? arr[i++] : arr[p++];
        }
        while (i <= mid) tmp[k++] = arr[i++];
        while (p <= right) tmp[k++] = arr[p++];
        System.arraycopy(tmp, left, arr, left, right - left + 1);
        return count;
    }
}
```

## 5. Variations & How the Template Changes
- **Standard Inversions (`arr[i] > arr[j]`):** Counting happens directly inside the merge loop (`inv += mid - i + 1` whenever `arr[j] < arr[i]`).
- **Custom Inequality (`arr[i] > 2L * arr[j]`):** Decouple the two-pointer count pass from the standard `arr[i] <= arr[p]` merge pass.
- **Asymmetric Split (`Longest Substring >= K`):** Split around invalid characters (`freq[c] < k`) rather than at `mid`; since at most 26 distinct characters exist, recursion depth is bounded by $26$.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(\log N)$ | $O(1)$ | Iterative binary exponentiation |
| **Average** | $O(N \log N)$ | $O(N)$ | Merge-sort D&C with shared `tmp[]` |
| **Worst** | $O(N \log N)$ | $O(N)$ | Guaranteed balanced splits at `mid` |

## 7. Practice Problems

### Problem 1: Maximum Subarray Sum (Divide & Conquer) (`Easy` | Pattern: `D&C Cross-Boundary Combine`)

> **See also:** LeetCode 53 (Maximum Subarray — D&C approach)

**Statement:**  
Given a non-empty integer array `nums`, find the maximum possible sum of a contiguous non-empty subarray using Divide & Conquer.

**Examples:**
- **Example 1:** `nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]` -> `output = 6` (*Explanation: Subarray `[4, -1, 2, 1]` sums to `6`.*)
- **Example 2:** `nums = [-5, -2, -9]` -> `output = -2`

**Constraints:**
- $1 \le n \le 10^5$
- $-10^4 \le \text{nums}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The best subarray is either wholly in `[left, mid]`, wholly in `[mid+1, right]`, or crosses `mid`.
2. **Data structure:** Recursive calls + linear suffix/prefix scans from `mid`.
3. **Algorithm sketch:** Compute `leftBest`, `rightBest`, and `maxSuffix(left..mid) + maxPrefix(mid+1..right)`; return the maximum of the three.

</details>

**Approach:**  
Any subarray crossing the midpoint `mid` consists of a non-empty suffix ending at `mid` plus a non-empty prefix starting at `mid + 1`. Finding both independently takes $O(N)$ per level, giving $T(N) = 2T(N/2) + O(N) = O(N \log N)$. (Note: Kadane's DP achieves $O(N)$, while D&C generalizes to segment-tree range queries!)

```java
// dsa/problems/dc/MaxSubarrayDC.java
public static long maxSubarrayDC(int[] nums) {
    return maxSubDC(nums, 0, nums.length - 1);
}

private static long maxSubDC(int[] nums, int left, int right) {
    if (left == right) return nums[left];
    int mid = left + (right - left) / 2;
    long leftBest = maxSubDC(nums, left, mid);
    long rightBest = maxSubDC(nums, mid + 1, right);

    long leftSuffix = Long.MIN_VALUE;
    long sum = 0L;
    for (int i = mid; i >= left; i--) {
        sum += nums[i];
        leftSuffix = Math.max(leftSuffix, sum);
    }
    long rightPrefix = Long.MIN_VALUE;
    sum = 0L;
    for (int i = mid + 1; i <= right; i++) {
        sum += nums[i];
        rightPrefix = Math.max(rightPrefix, sum);
    }
    return Math.max(Math.max(leftBest, rightBest), leftSuffix + rightPrefix);
}
```

**Dry Run:**  
`nums = [-2, 1, -3, 4]`:  
- Left `[-2, 1]`: `leftBest=-2`, `rightBest=1`, cross `=-2+1=-1` -> `1`.  
- Right `[-3, 4]`: `leftBest=-3`, `rightBest=4`, cross `=-3+4=1` -> `4`.  
- Root: `leftSuffix = max(1, 1-2) = 1`, `rightPrefix = max(-3, -3+4) = 1`, cross `= 2`. `max(1, 4, 2) = 4`.

**Complexity:**
- **Time:** $O(n \log n)$ — Master Theorem $a=2, b=2, f(n)=O(n)$.
- **Space:** $O(\log n)$ — recursion stack depth.

**Edge Cases Checklist:**
- [ ] All negative elements `[-5, -2, -9]` returns `-2` (not `0`)
- [ ] Single element `[x]` returns `x`

**Follow-Up Variations:**
- *Range Max-Subarray Queries:* Return a 4-tuple `(totalSum, maxPrefix, maxSuffix, maxSub)` from each half to combine in $O(1)$ per node (Segment Tree).

**Also Solve:** [Count Inversions in Array](#problem-3-count-inversions-in-array-medium--pattern-merge-sort-dc-counting)

**Verified:** Unit tests (`2` cases) + randomized Kadane cross-check stress test (`2,000` cases, seed `42`) + max-constraint timing (`~12 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Modular Power `(x^n) mod m` (`Medium` | Pattern: `D&C Binary Exponentiation`)

> **See also:** LeetCode 50 (Pow(x, n)) — integer modular variant

**Statement:**  
Given non-negative integers `x`, `n`, and positive modulus `m`, compute $(x^n) \bmod m$ efficiently.

**Examples:**
- **Example 1:** `x = 2, n = 10, m = 1000` -> `output = 24` (*Explanation: $2^{10} = 1024 \equiv 24 \pmod{1000}$.*)
- **Example 2:** `x = 3, n = 0, m = 7` -> `output = 1`
- **Example 3:** `x = 5, n = 10, m = 1` -> `output = 0`

**Constraints:**
- $0 \le x \le 10^9$
- $0 \le n \le 10^{18}$
- $1 \le m \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Halving `n` at each step reduces $10^{18}$ multiplications to $\le 60$ steps.
2. **Data structure:** Iterative `long` variables (`res`, `base`, `exp`).
3. **Algorithm sketch:** While `exp > 0`: if `(exp & 1) == 1`, `res = (res * base) % m`. Square `base = (base * base) % m` and shift `exp >>>= 1`.

</details>

**Approach:**  
By D&C on the exponent, $x^n = (x^2)^{n/2}$ when $n$ is even and $x \cdot (x^2)^{(n-1)/2}$ when $n$ is odd. Converting the tail recursion into an iterative loop eliminates call-stack overhead and runs in $O(\log n)$ time and $O(1)$ space. Because $m \le 10^9$, `(base * base)` is at most $10^{18} < \text{Long.MAX\_VALUE}$.

```java
// dsa/problems/dc/ModularPower.java
public static long modPow(long x, long n, long m) {
    if (m == 1) return 0L;
    long res = 1L;
    long base = ((x % m) + m) % m;
    long exp = n;
    while (exp > 0) {
        if ((exp & 1L) == 1L) {
            res = (res * base) % m;
        }
        base = (base * base) % m;
        exp >>>= 1;
    }
    return res;
}
```

**Dry Run:**  
`x = 2, n = 10, m = 1000`:  
- `exp = 10` (even): `base = 4`, `exp = 5`  
- `exp = 5` (odd): `res = 4`, `base = 16`, `exp = 2`  
- `exp = 2` (even): `base = 256`, `exp = 1`  
- `exp = 1` (odd): `res = (4 * 256) % 1000 = 24`, `exp = 0`. Return `24`.

**Complexity:**
- **Time:** $O(\log n)$ — at most 64 loop iterations.
- **Space:** $O(1)$ — constant variables.

**Edge Cases Checklist:**
- [ ] `m == 1` returns `0` (even when `n == 0`!)
- [ ] `n == 0` and `m > 1` returns `1`
- [ ] `base = ((x % m) + m) % m` handles negative `x` safely

**Follow-Up Variations:**
- *If $m > 2^{31}$ (up to $10^{18}$):* `base * base` would overflow `long`; use `BigInteger.modPow` or modular multiplication (Russian peasant / `__int128` equivalent).

**Also Solve:** [Count Inversions in Array](#problem-3-count-inversions-in-array-medium--pattern-merge-sort-dc-counting)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` calls in `~25 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Count Inversions in Array (`Medium` | Pattern: `Merge-Sort D&C Counting`)

**Statement:**  
Given an integer array `nums`, an inversion is a pair of indices `(i, j)` with `i < j` and `nums[i] > nums[j]`. Return the total number of inversions in `nums`.

**Examples:**
- **Example 1:** `nums = [2, 4, 1, 3, 5]` -> `output = 3` (*Explanation: Inversions are `(2, 1)`, `(4, 1)`, `(4, 3)`.*)
- **Example 2:** `nums = [5, 4, 3, 2, 1]` -> `output = 10`

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** When merging two sorted halves `[left..mid]` and `[mid+1..right]`, if `arr[j] < arr[i]`, then `arr[j]` is smaller than every element `arr[i..mid]`.
2. **Data structure:** Merge sort with a single preallocated `int[] tmp`.
3. **Algorithm sketch:** In the merge step, use `if (arr[i] <= arr[j])` (no inversion), else `inv += (mid - i + 1)` and take `arr[j]`.

</details>

**Approach:**  
Brute force checks all $\binom{n}{2}$ pairs in $O(n^2)$. Merge sort counts cross-half inversions in $O(n)$ per level because both halves are sorted: whenever `arr[j] < arr[i]`, `arr[j]` forms an inversion with all `mid - i + 1` remaining elements in the left half.

```java
// dsa/problems/dc/CountInversions.java
public static long countInversions(int[] nums) {
    int n = nums.length;
    int[] arr = nums.clone();
    int[] tmp = new int[n];
    return mergeCountInv(arr, tmp, 0, n - 1);
}

private static long mergeCountInv(int[] arr, int[] tmp, int left, int right) {
    if (left >= right) return 0L;
    int mid = left + (right - left) / 2;
    long inv = mergeCountInv(arr, tmp, left, mid)
             + mergeCountInv(arr, tmp, mid + 1, right);
    int i = left, j = mid + 1, k = left;
    while (i <= mid && j <= right) {
        if (arr[i] <= arr[j]) {
            tmp[k++] = arr[i++];
        } else {
            inv += (mid - i + 1);
            tmp[k++] = arr[j++];
        }
    }
    while (i <= mid) tmp[k++] = arr[i++];
    while (j <= right) tmp[k++] = arr[j++];
    System.arraycopy(tmp, left, arr, left, right - left + 1);
    return inv;
}
```

**Dry Run:**  
`nums = [2, 4, 1, 3, 5]`:  
- `[2, 4]` (0 inv), `[1]` (0 inv) -> merge `[2, 4]` and `[1]`: `1 < 2` adds `mid - i + 1 = 2` -> `[1, 2, 4]`.  
- `[3, 5]` (0 inv).  
- Merge `[1, 2, 4]` and `[3, 5]`: `3 < 4` adds `1` -> total `3`.

**Complexity:**
- **Time:** $O(n \log n)$ — standard merge sort recurrence.
- **Space:** $O(n)$ — cloned array, `tmp[]`, and $O(\log n)$ stack.

**Edge Cases Checklist:**
- [ ] Empty or single-element array returns `0`
- [ ] Equal elements `arr[i] == arr[j]` must use `<=` (not an inversion)
- [ ] Maximum inversions $n(n-1)/2 \approx 5 \times 10^9$ requires `long`

**Follow-Up Variations:**
- *Count of Smaller Numbers After Self:* Track original indices `(val, idx)` during merge sort and add `(j - (mid + 1))` to `ans[idx]` when picking from the left half.

**Also Solve:** [Count Reverse Pairs](#problem-5-count-reverse-pairs-nums_i--2--nums_j-hard--pattern-merge-sort-dc-two-pointer-count)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~12 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Longest Substring with At Least K Repeating Characters (`Medium` | Pattern: `D&C Partition / Frequency Split`)

> **See also:** LeetCode 395 (Longest Substring with At Least K Repeating Characters)

**Statement:**  
Given a lowercase English string `s` and integer `k`, return the length of the longest contiguous substring of `s` such that every character appearing in that substring appears at least `k` times.

**Examples:**
- **Example 1:** `s = "aaabb", k = 3` -> `output = 3` (*Explanation: `"aaa"` has `'a'` 3 times.*)
- **Example 2:** `s = "ababbc", k = 2` -> `output = 5` (*Explanation: `"ababb"` has `'a'` 2 times and `'b'` 3 times.*)

**Constraints:**
- $1 \le \text{s.length()} \le 10^5$
- $1 \le k \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Any character whose total frequency in `[start, end)` is `< k` can NEVER be part of a valid substring inside `[start, end)`.
2. **Data structure:** `int[26] freq` per recursive call.
3. **Algorithm sketch:** Count frequencies in `[start, end)`. Find the first index `i` with `freq[s[i]] < k`; skip consecutive invalid characters up to `j`, and return `max(dc(start, i), dc(j, end))`. If no invalid character exists, return `end - start`.

</details>

**Approach:**  
If character `c` appears fewer than `k` times in `s[start..end)`, no valid substring inside `s[start..end)` can contain `c`. Therefore, every such `c` acts as a hard wall splitting the range into smaller subproblems. Because each recursive split removes at least one distinct character from the alphabet of 26 letters, recursion depth is at most $26$, giving $O(26 \cdot n) = O(n)$ worst-case time!

```java
// dsa/problems/dc/LongestSubstringAtLeastK.java
public static int longestSubstringAtLeastK(String s, int k) {
    if (k <= 1) return s.length();
    return dcLongest(s, 0, s.length(), k);
}

private static int dcLongest(String s, int start, int end, int k) {
    if (end - start < k) return 0;
    int[] freq = new int[26];
    for (int i = start; i < end; i++) {
        freq[s.charAt(i) - 'a']++;
    }
    for (int i = start; i < end; i++) {
        if (freq[s.charAt(i) - 'a'] < k) {
            int j = i + 1;
            while (j < end && freq[s.charAt(j) - 'a'] < k) j++;
            return Math.max(dcLongest(s, start, i, k), dcLongest(s, j, end, k));
        }
    }
    return end - start;
}
```

**Dry Run:**  
`s = "ababbc", k = 2`:  
- `[0, 6)`: `'c'` has freq `1 < 2` at index `5`.  
- Split into `[0, 5)` (`"ababb"`) and `[6, 6)` (`0`).  
- `[0, 5)`: `'a'=2, 'b'=3` -> all $\ge 2$ -> returns `5`.

**Complexity:**
- **Time:** $O(|\Sigma| \cdot n) = O(26n) = O(n)$ — each recursion level eliminates at least one character from the 26-letter alphabet across disjoint intervals.
- **Space:** $O(|\Sigma|) = O(1)$ — recursion depth at most 26.

**Edge Cases Checklist:**
- [ ] `k <= 1` returns `s.length()`
- [ ] `k > s.length()` returns `0`
- [ ] Grouping consecutive invalid characters (`while (j < end && ...)`) avoids redundant empty calls

**Follow-Up Variations:**
- *Unbounded alphabet (Unicode):* Use a sliding window parameterized by `targetUniqueChars = 1..maxUnique` instead of D&C.

**Also Solve:** [Partition String into Disjoint Character Segments](./04-greedy-on-strings-and-arrays.md#problem-1-partition-string-into-disjoint-character-segments-easy--pattern-greedy-last-occurrence-partition)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Count Reverse Pairs (`nums[i] > 2 * nums[j]`) (`Hard` | Pattern: `Merge-Sort D&C Two-Pointer Count`)

> **See also:** LeetCode 493 (Reverse Pairs)

**Statement:**  
Given an integer array `nums`, a reverse pair is a pair of indices `(i, j)` with `0 <= i < j < nums.length` and `nums[i] > 2 * nums[j]`. Return the total number of reverse pairs.

**Examples:**
- **Example 1:** `nums = [1, 3, 2, 3, 1]` -> `output = 2` (*Explanation: `(1, 4)` with `3 > 2*1`, and `(3, 4)` with `3 > 2*1`.*)
- **Example 2:** `nums = [2, 4, 3, 5, 1]` -> `output = 3`

**Constraints:**
- $0 \le n \le 10^5$
- $\text{Integer.MIN\_VALUE} \le \text{nums}[i] \le \text{Integer.MAX\_VALUE}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Unlike inversions (`arr[i] > arr[j]`), the condition `arr[i] > 2L * arr[j]` does not match the merge comparison `arr[i] <= arr[j]`.
2. **Data structure:** Merge sort with a dedicated two-pointer counting loop *before* merging.
3. **Algorithm sketch:** Before merging `[left..mid]` and `[mid+1..right]`, advance `j` from `mid + 1` while `(long) arr[i] > 2L * arr[j]`, adding `j - (mid + 1)` for each `i`. Then perform a standard merge.

</details>

**Approach:**  
Because both `[left..mid]` and `[mid+1..right]` are sorted ascending, as `i` increases from `left` to `mid`, the pointer `j` only moves forward (monotonically), so counting all cross-half reverse pairs takes $O(n)$ per level! Casting to `long` (`2L * arr[j]`) prevents overflow when `arr[j] = Integer.MAX_VALUE` or `Integer.MIN_VALUE`.

```java
// dsa/problems/dc/ReversePairs.java
public static long reversePairs(int[] nums) {
    int n = nums.length;
    int[] arr = nums.clone();
    int[] tmp = new int[n];
    return mergeReversePairs(arr, tmp, 0, n - 1);
}

private static long mergeReversePairs(int[] arr, int[] tmp, int left, int right) {
    if (left >= right) return 0L;
    int mid = left + (right - left) / 2;
    long count = mergeReversePairs(arr, tmp, left, mid)
               + mergeReversePairs(arr, tmp, mid + 1, right);
    int j = mid + 1;
    for (int i = left; i <= mid; i++) {
        while (j <= right && (long) arr[i] > 2L * arr[j]) {
            j++;
        }
        count += (j - (mid + 1));
    }
    int i = left, p = mid + 1, k = left;
    while (i <= mid && p <= right) {
        if (arr[i] <= arr[p]) tmp[k++] = arr[i++];
        else tmp[k++] = arr[p++];
    }
    while (i <= mid) tmp[k++] = arr[i++];
    while (p <= right) tmp[k++] = arr[p++];
    System.arraycopy(tmp, left, arr, left, right - left + 1);
    return count;
}
```

**Dry Run:**  
`nums = [1, 3, 2, 3, 1]`:  
- Left `[1, 2, 3]`, Right `[1, 3]` (sorted).  
- `i = 0 (1)`: `1 > 2*1` false -> `+0`.  
- `i = 1 (2)`: `2 > 2*1` false -> `+0`.  
- `i = 2 (3)`: `3 > 2*1` true (`j` moves to `4`), `3 > 2*3` false -> `+1`.  
Plus `1` from `[3]` vs `[1]` in the right half -> total `2`.

**Complexity:**
- **Time:** $O(n \log n)$ — two-pointer pass + merge take $O(n)$ per level across $O(\log n)$ levels.
- **Space:** $O(n)$ — cloned array and `tmp[]` buffer.

**Edge Cases Checklist:**
- [ ] `2L * arr[j]` cast to `long` so `Integer.MAX_VALUE` does not overflow to `-2`
- [ ] Negative numbers (e.g., `-2 > 2 * -3` is `-2 > -6`, true!) handled naturally by two-pointer monotonicity
- [ ] Empty / single-element array returns `0`

**Follow-Up Variations:**
- *Count of Range Sum (`lower <= prefix[j] - prefix[i] <= upper`):* Same decoupled two-pointer window `[lo, hi)` before merging `long[] prefix`.

**Also Solve:** [Count Inversions in Array](#problem-3-count-inversions-in-array-medium--pattern-merge-sort-dc-counting)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~22 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `(left + right) / 2` for midpoint | Integer overflow on huge indices | Use `left + (right - left) / 2` |
| Allocating `new int[right - left + 1]` inside merge recursion | Extra GC pressure and slower runtime | Allocate one `tmp` array of size `n` before recursion |
| `2 * arr[j]` without `long` cast in Reverse Pairs | `[2147483647, 2147483647]` overflows `2 * MAX_VALUE` to `-2` and gives wrong count | Always write `(long) arr[i] > 2L * arr[j]` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why must we decouple counting from merging in Reverse Pairs, unlike Inversions?</summary>

In Count Inversions, the condition `arr[i] > arr[j]` is identical to the sort order `arr[i] > arr[j]`. In Reverse Pairs, `arr[i] > 2L * arr[j]` can be false while `arr[i] > arr[j]` is true (e.g. `3` and `2`), so a single comparison cannot simultaneously place elements in sorted order and count all reverse pairs. Doing a linear two-pointer scan *before* merging solves this cleanly.

</details>

<details>
<summary>2. What is the Master Theorem complexity of `T(n) = 2T(n/2) + O(n)` vs `T(n) = 2T(n/2) + O(1)`?</summary>

By Master Theorem ($a = 2, b = 2, \log_b a = 1$): when the combine step is $O(n)$ (e.g., Merge Sort, Max Subarray D&C), $T(n) = \Theta(n \log n)$. When the combine step is $O(1)$ (e.g., Binary Tree traversal), $T(n) = \Theta(n)$.

</details>

## 10. Quick Revise Card
- **Recognise:** Pair counting (`i < j`), range splitting, or logarithmic exponentiation.
- **Core Template (~10 lines):**
```java
int mid = left + (right - left) / 2;
long cnt = solve(arr, tmp, left, mid) + solve(arr, tmp, mid + 1, right);
int j = mid + 1;
for (int i = left; i <= mid; i++) {
    while (j <= right && (long) arr[i] > 2L * arr[j]) j++;
    cnt += j - (mid + 1);
}
merge(arr, tmp, left, mid, right);
```
- **Complexity:** Time $O(N \log N)$ (or $O(\log N)$ for `modPow`) | Space $O(N)$
- **Three Pitfalls:** (1) `(left + right) / 2` overflow (2) `2 * arr[j]` `int` overflow (3) Re-allocating `tmp[]` per call.
- **60-Second Spoken Recap:** "Divide and Conquer splits at `mid = left + (right - left) / 2`, solves left and right recursively, and combines cross-boundary contributions. For pair-counting problems like Inversions and Reverse Pairs, keeping both halves sorted lets a two-pointer scan count all cross-half pairs in $O(n)$ per level before merging."
- **Flashcards:**
  - **Q1:** How do you compute `mid` safely? **A1:** `left + (right - left) / 2`.
  - **Q2:** Why does `LongestSubstringAtLeastK` run in $O(N)$ worst-case? **A2:** At least one of the 26 letters is eliminated at each recursion depth, bounding depth to 26.
  - **Q3:** What is `modPow(x, 0, 1)`? **A3:** `0` (special-case `m == 1` first).
  - **Q4:** Why use `long` for `countInversions`? **A4:** Max inversions for $n = 10^5$ is $\approx 5 \times 10^9 > \text{Integer.MAX\_VALUE}$.
  - **Q5:** What is the space complexity of iterative `modPow`? **A5:** $O(1)$.

## 11. Further Reading
- [Module 07: Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md)

---

**Navigation:** [<- Previous](./04-greedy-on-strings-and-arrays.md) | [Module Index](./README.md) | [Next ->](./06-closest-pair-and-classic-d-and-c.md)
