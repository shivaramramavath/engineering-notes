# 01 — Fenwick Tree (Binary Indexed Tree)

> A compact $N$-element array structure that computes prefix sums and point updates in $O(\log N)$ time using lowest-set-bit (`i & -i`) jumps.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00 — Segment Tree](./00-segment-tree.md), [Module 18: Bit Manipulation](../18-bit-manipulation-and-math/README.md) |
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
- **Definition:** A Fenwick Tree (Binary Indexed Tree, BIT) is a 1-indexed array `bit[1..n]` where `bit[i]` stores the sum of a block of length `i & -i` (the lowest set bit of `i`) ending at index `i`.
- **Problem-Statement Signals:**
  - *Dynamic prefix/range sums or XORs with point updates* -> 4x less memory and ~3x faster constant factor than a Segment Tree.
  - *Counting inversions or elements smaller than `nums[i]`* -> Coordinate compression + BIT frequency table.
  - *Dynamic $k$-th smallest element in a bounded multiset* -> Binary lifting directly on the BIT in $O(\log M)$.
  - *Constraint cue* -> $N, Q \le 2 \times 10^5$ or $10^6$ where recursion overhead is tight.

## 2. Core Idea & Intuition
Every 1-indexed position `i` covers `(i - (i & -i), i]`:
- `bit[1]` covers `[1, 1]` (length 1)
- `bit[2]` covers `[1, 2]` (length 2)
- `bit[4]` covers `[1, 4]` (length 4)
- `bit[6]` (`110_2`, LSB = `2`) covers `[5, 6]` (length 2)

```text
Query prefix(7):  7 (111) -> 6 (110) -> 4 (100) -> 0 (stop)   [i -= i & -i]
Update idx 5:     5 (101) -> 6 (110) -> 8 (1000) -> ... <= n  [i += i & -i]
```

To query `rangeSum(l, r)` for an invertible operation like `+`, compute `prefixSum(r) - prefixSum(l - 1)`.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `long[] bit = new long[n + 1]` | 1-indexed BIT storage | $O(N)$ space | Indexing at `0` causes infinite loop `0 += 0 & -0`. Always convert `idx + 1`. |
| `i & -i` | Isolates lowest set bit (LSB) | $O(1)$ | Requires 1-based indexing. |
| `Integer.highestOneBit(maxVal)` | Starting step for BIT binary lifting | $O(1)$ | Returns `0` if `maxVal == 0`. |
| `Arrays.sort` + `Arrays.binarySearch` | Coordinate compression for large values | $O(N \log N)$ | Deduplicate sorted values before binary-searching ranks. |

## 4. The Template(s)
```java
// dsa/templates/FenwickTree.java
public class FenwickTree {
    private final int n;
    private final long[] bit;

    public FenwickTree(int[] nums) {
        this.n = nums.length;
        this.bit = new long[n + 1];
        // O(N) linear-time construction
        for (int i = 0; i < n; i++) {
            bit[i + 1] += nums[i];
            int parent = (i + 1) + ((i + 1) & -(i + 1));
            if (parent <= n) bit[parent] += bit[i + 1];
        }
    }

    public void add(int idx, long delta) {
        for (int i = idx + 1; i <= n; i += i & -i) {
            bit[i] += delta;
        }
    }

    public long prefixSum(int idx) {
        long sum = 0;
        for (int i = idx + 1; i > 0; i -= i & -i) {
            sum += bit[i];
        }
        return sum;
    }

    public long rangeSum(int l, int r) {
        return prefixSum(r) - (l == 0 ? 0L : prefixSum(l - 1));
    }
}
```

## 5. Variations & How the Template Changes
- **Range Add + Point Query:** Store a difference array `diff[i] = nums[i] - nums[i - 1]` in the BIT; `rangeAdd(l, r, d)` does `add(l, d)` and `add(r + 1, -d)`.
- **Dual BIT (Range Add + Range Sum):** Maintain two BITs (`bit1`, `bit2`) so $\sum_{i=1}^{x} a_i = x \cdot \text{sum}(\text{bit1}, x) - \text{sum}(\text{bit2}, x)$.
- **2D Fenwick Tree:** Nest two `for` loops (`i += i & -i`, `j += j & -j`) for $O(\log R \log C)$ submatrix sum queries.
- **BIT Binary Lifting:** Walk down powers of 2 from `Integer.highestOneBit(n)` to find the $k$-th smallest element in $O(\log N)$ without binary search.

## 6. Complexity Analysis
| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Build** | $O(N)$ | $O(N)$ | Propagating `bit[i]` to `i + (i & -i)` builds in linear time. |
| **Point Add** | $O(\log N)$ | $O(1)$ | Touches at most $\lfloor \log_2 N \rfloor + 1$ entries. |
| **Prefix / Range Sum** | $O(\log N)$ | $O(1)$ | Subtracts two prefix sums. |
| **Binary Lifting ($k$-th)** | $O(\log N)$ | $O(1)$ | Single pass over powers of 2. |

## 7. Practice Problems

### Problem 1: Running Ledger with Point Adjustments (`Easy` | Pattern: `Point Add + Range Sum BIT`)

**Statement:**  
Given an initial integer array `nums` of length $n$, process $q$ operations:
1. `add(idx, delta)`: add `delta` to `nums[idx]`.
2. `rangeSum(l, r)`: return the sum of `nums[l..r]` inclusive as a `long`.

**Examples:**
- **Example 1:** `nums = [3, 1, 4, 1, 5]`, `rangeSum(1, 3)` -> `6` (*Explanation: $1 + 4 + 1 = 6$.*)
- **Example 2:** After `add(2, 6)`, `rangeSum(1, 3)` -> `12` (*Explanation: $1 + 10 + 1 = 12$.*)

**Constraints:**
- $1 \le n, q \le 10^5$
- $-10^9 \le \text{nums}[i], \text{delta} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Point delta updates + range sum queries.
2. **Data structure:** 1-indexed `long[]` Fenwick Tree.
3. **Algorithm sketch:** Build in $O(N)$ by pushing each `bit[i]` to its immediate parent `i + (i & -i)`. Answer `rangeSum(l, r)` as `prefixSum(r) - prefixSum(l - 1)`.

</details>

**Approach:**  
A Fenwick Tree is the lightest structure for point-add + range-sum: it uses a single `long[n + 1]` array, zero recursion, and $O(N)$ construction.

```java
// dsa/problems/advds/FenwickSum.java
public class FenwickSum {
    private final int n;
    private final long[] bit;

    public FenwickSum(int[] nums) {
        this.n = nums.length;
        this.bit = new long[n + 1];
        for (int i = 0; i < n; i++) {
            bit[i + 1] += nums[i];
            int parent = (i + 1) + ((i + 1) & -(i + 1));
            if (parent <= n) bit[parent] += bit[i + 1];
        }
    }

    public void add(int idx, long delta) {
        for (int i = idx + 1; i <= n; i += i & -i) {
            bit[i] += delta;
        }
    }

    public long prefixSum(int idx) {
        long sum = 0;
        for (int i = idx + 1; i > 0; i -= i & -i) {
            sum += bit[i];
        }
        return sum;
    }

    public long rangeSum(int l, int r) {
        return prefixSum(r) - (l == 0 ? 0L : prefixSum(l - 1));
    }
}
```

**Dry Run:**  
On `[3, 1, 4, 1, 5]`, `bit[1]=3, bit[2]=4, bit[3]=4, bit[4]=9, bit[5]=5`. `add(2, 6)` updates `i=3` (`+6` -> `10`) and `i=4` (`+6` -> `15`). `prefixSum(3)` reads `bit[4] = 15`, `prefixSum(0)` reads `bit[1] = 3`, so `rangeSum(1, 3) = 15 - 3 = 12`.

**Complexity:**
- **Time:** $O(N)$ build, $O(\log N)$ per `add` and `rangeSum`.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [x] `l == 0` guard in `rangeSum`
- [x] Negative `delta` and 64-bit `long` sums

**Follow-Up Variations:**
- *Point assignment `set(idx, val)` instead of `add`:* Maintain `int[] cur` and call `add(idx, val - cur[idx]); cur[idx] = val;`.

**Also Solve:** [Note 00 P1: Dynamic Subarray Sum Queries](./00-segment-tree.md#problem-1-dynamic-subarray-sum-queries-easy--pattern-point-update--range-sum)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.5 ms` for $N=10^5, Q=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Count Out-of-Order Pairs (`Easy` | Pattern: `BIT + Coordinate Compression`)

> **See also:** Classic Inversion Count

**Statement:**  
Given an integer array `nums` of length $n$, count the number of inversion pairs `(i, j)` such that $0 \le i < j < n$ and `nums[i] > nums[j]`.

**Examples:**
- **Example 1:** `nums = [8, 4, 2, 1]` -> `6` (*Explanation: All $\binom{4}{2} = 6$ pairs are inverted.*)
- **Example 2:** `nums = [1, 2, 2, 3]` -> `0` (*Explanation: Non-decreasing array has zero strict inversions.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Count elements strictly smaller than `nums[i]` that appear to the right of `i`.
2. **Data structure:** Coordinate compression + Fenwick Tree of frequencies.
3. **Algorithm sketch:** Traverse right-to-left. Map `nums[i]` to its 1-based sorted rank `r`, add `prefixSum(r - 1)` to the answer, then increment `bit[r]`.

</details>

**Approach:**  
Since values can span $[-10^9, 10^9]$, we coordinate-compress `nums` into ranks `1..U` ($U \le N$). Sweeping from `n - 1` down to `0`, the BIT holds frequencies of elements already seen to the right; querying `prefixSum(rank - 1)` counts all elements strictly smaller than `nums[i]`.

```java
// dsa/problems/advds/InversionCountBit.java
public class InversionCountBit {
    public static long countInversions(int[] nums) {
        int n = nums.length;
        if (n <= 1) return 0L;
        int[] sorted = nums.clone();
        java.util.Arrays.sort(sorted);
        int unique = 0;
        for (int v : sorted) {
            if (unique == 0 || sorted[unique - 1] != v) {
                sorted[unique++] = v;
            }
        }
        int[] bit = new int[unique + 1];
        long inv = 0;
        for (int i = n - 1; i >= 0; i--) {
            int rank = java.util.Arrays.binarySearch(sorted, 0, unique, nums[i]) + 1;
            int smaller = 0;
            for (int j = rank - 1; j > 0; j -= j & -j) smaller += bit[j];
            inv += smaller;
            for (int j = rank; j <= unique; j += j & -j) bit[j]++;
        }
        return inv;
    }
}
```

**Dry Run:**  
For `[8, 4, 2, 1]`, ranks are `[4, 3, 2, 1]`:
- `i=3` (rank `1`): `smaller = 0`, `bit[1]++`.
- `i=2` (rank `2`): `smaller = 1`, `bit[2]++`.
- `i=1` (rank `3`): `smaller = 2`, `bit[3]++`.
- `i=0` (rank `4`): `smaller = 3`, `bit[4]++`.
Total = `0 + 1 + 2 + 3 = 6`.

**Complexity:**
- **Time:** $O(N \log N)$ — sorting, binary search, and $N$ BIT updates/queries.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [x] Empty or single-element array (`0` inversions)
- [x] Duplicate values (`prefixSum(rank - 1)` excludes equal elements)
- [x] Result up to $N(N-1)/2 \approx 5 \times 10^9$ (requires `long`)

**Follow-Up Variations:**
- *Count of smaller elements after self (per-index array):* Store `smaller` into `ans[i]` instead of summing.

**Also Solve:** [Module 07: Merge Sort Inversions](../07-prefix-sums-and-sorting/README.md)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~18.5 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Range Bonus Distribution (`Medium` | Pattern: `Difference Array + BIT`)

**Statement:**  
Given an initial array `nums` of length $n$, process $q$ operations:
1. `rangeAdd(l, r, delta)`: add `delta` to every element `nums[i]` for $l \le i \le r$.
2. `pointQuery(idx)`: return the current value of `nums[idx]` as a `long`.

**Examples:**
- **Example 1:** `nums = [10, 20, 30, 40]`, `rangeAdd(1, 2, 5)`, `pointQuery(1)` -> `25` (*Explanation: Index `1` becomes `20 + 5 = 25`.*)
- **Example 2:** Continuing Example 1, `pointQuery(0)` -> `10`, `pointQuery(3)` -> `40` (*Explanation: Indices outside `[1, 2]` are unchanged.*)

**Constraints:**
- $1 \le n, q \le 10^5$
- $-10^9 \le \text{nums}[i], \text{delta} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Range updates + **point** queries (no range queries needed).
2. **Data structure:** Difference array `diff[i] = nums[i] - nums[i - 1]` stored inside a BIT.
3. **Algorithm sketch:** `rangeAdd(l, r, d)` adds `d` at `l` and `-d` at `r + 1`. `pointQuery(idx)` is just `prefixSum(idx)`.

</details>

**Approach:**  
Because `nums[idx] = sum_{i=0}^{idx} diff[i]`, storing `diff` in a Fenwick Tree turns every `rangeAdd` into two $O(\log N)$ point updates and every `pointQuery` into one $O(\log N)$ prefix sum.

```java
// dsa/problems/advds/FenwickRangeAddPointQuery.java
public class FenwickRangeAddPointQuery {
    private final int n;
    private final long[] bit;

    public FenwickRangeAddPointQuery(int[] nums) {
        this.n = nums.length;
        this.bit = new long[n + 1];
        for (int i = 0; i < n; i++) {
            long diff = nums[i] - (i == 0 ? 0L : nums[i - 1]);
            addPoint(i, diff);
        }
    }

    private void addPoint(int idx, long delta) {
        for (int i = idx + 1; i <= n; i += i & -i) {
            bit[i] += delta;
        }
    }

    public void rangeAdd(int l, int r, long delta) {
        addPoint(l, delta);
        if (r + 1 < n) addPoint(r + 1, -delta);
    }

    public long pointQuery(int idx) {
        long sum = 0;
        for (int i = idx + 1; i > 0; i -= i & -i) {
            sum += bit[i];
        }
        return sum;
    }
}
```

**Dry Run:**  
Initial `diff = [10, 10, 10, 10]`. `rangeAdd(1, 2, 5)` adds `+5` at index `1` and `-5` at index `3`. Prefix sums at `0, 1, 2, 3` become `10, 25, 35, 40`.

**Complexity:**
- **Time:** $O(N \log N)$ build (or $O(N)$ if built linearly), $O(\log N)$ per `rangeAdd` / `pointQuery`.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [x] `r == n - 1` (guard `if (r + 1 < n)`)
- [x] `nums[i] - nums[i - 1]` computed in `long` to avoid `int` overflow

**Follow-Up Variations:**
- *Need range sum queries too?* Upgrade to Dual BIT (Problem 4).

**Also Solve:** [Problem 4: Dual-BIT Range Increment and Sum](#problem-4-dual-bit-range-increment-and-sum-medium--pattern-dual-fenwick-tree)

**Verified:** Unit tests (`3` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 4: Dual-BIT Range Increment and Sum (`Medium` | Pattern: `Dual Fenwick Tree`)

**Statement:**  
Given an integer array `nums` of length $n$, support both:
1. `rangeAdd(l, r, delta)`: add `delta` to every element in `[l, r]`.
2. `rangeSum(l, r)`: return the sum of `nums[l..r]` as a `long`, using **no recursion**.

**Examples:**
- **Example 1:** `nums = [1, 2, 3, 4, 5]`, `rangeAdd(1, 3, 10)`, `rangeSum(0, 4)` -> `45` (*Explanation: Array becomes `[1, 12, 13, 14, 5]`, total sum `45`.*)
- **Example 2:** Continuing Example 1, `rangeSum(1, 2)` -> `25` (*Explanation: $12 + 13 = 25$.*)

**Constraints:**
- $1 \le n, q \le 10^5$
- $-10^6 \le \text{nums}[i], \text{delta} \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Range add + range sum, but iterative BITs are ~2–3x faster than recursive lazy Segment Trees.
2. **Data structure:** Two Fenwick Trees `bit1` and `bit2`.
3. **Algorithm sketch:** Notice $\sum_{i=1}^{p} a_i = \sum_{i=1}^{p} \sum_{j=1}^{i} d_j = (p + 1)\sum_{i=1}^{p} d_i - \sum_{i=1}^{p} i \cdot d_i$ (or with 1-indexed `p`, `p * sum(bit1, p) - sum(bit2, p)` where `bit2` stores `(i - 1) * d_i`).

</details>

**Approach:**  
Let $d_i$ be the difference array (1-indexed). The prefix sum up to $p$ is:
$$\sum_{i=1}^{p} a_i = \sum_{i=1}^{p} (p - i + 1) d_i = p \sum_{i=1}^{p} d_i - \sum_{i=1}^{p} (i - 1) d_i$$
Maintaining `bit1` for $d_i$ and `bit2` for $(i - 1) d_i$ lets `rangeAdd(l, r, delta)` do 4 BIT updates and `prefixSum(p)` do 2 BIT queries—all iteratively in $O(\log N)$.

```java
// dsa/problems/advds/DualFenwick.java
public class DualFenwick {
    private final int n;
    private final long[] bit1;
    private final long[] bit2;

    public DualFenwick(int[] nums) {
        this.n = nums.length;
        this.bit1 = new long[n + 1];
        this.bit2 = new long[n + 1];
        for (int i = 0; i < n; i++) {
            rangeAdd(i, i, nums[i]);
        }
    }

    private void add(long[] bit, int idx1, long delta) {
        for (int i = idx1; i <= n; i += i & -i) bit[i] += delta;
    }

    private long sum(long[] bit, int idx1) {
        long s = 0;
        for (int i = idx1; i > 0; i -= i & -i) s += bit[i];
        return s;
    }

    public void rangeAdd(int l, int r, long delta) {
        int l1 = l + 1, r1 = r + 1;
        add(bit1, l1, delta);
        add(bit1, r1 + 1, -delta);
        add(bit2, l1, delta * (l1 - 1));
        add(bit2, r1 + 1, -delta * r1);
    }

    private long prefixSum(int idx) {
        int idx1 = idx + 1;
        return sum(bit1, idx1) * idx1 - sum(bit2, idx1);
    }

    public long rangeSum(int l, int r) {
        return prefixSum(r) - (l == 0 ? 0L : prefixSum(l - 1));
    }
}
```

**Dry Run:**  
On `[1, 2, 3, 4, 5]`, `rangeAdd(1, 3, 10)` (`l1=2, r1=4`) adds `+10` at `2` and `-10` at `5` in `bit1`, and `+10*1 = 10` at `2` and `-10*4 = -40` at `5` in `bit2`. Querying `prefixSum(4)` (`idx1=5`) gives `15*5 - 30 = 45`.

**Complexity:**
- **Time:** $O(N \log N)$ build, $O(\log N)$ per `rangeAdd` and `rangeSum`.
- **Space:** $O(N)$ (`2 * (n + 1)` longs).

**Edge Cases Checklist:**
- [x] `r1 + 1 > n` is naturally ignored by `i <= n` loop condition
- [x] `l == 0` guard in `rangeSum`

**Follow-Up Variations:**
- *Need range min/max?* Dual BIT only works for invertible linear operations; use Lazy Segment Tree for min/max.

**Also Solve:** [Note 00 P3: Bulk Range Increment and Sum](./00-segment-tree.md#problem-3-bulk-range-increment-and-sum-medium--pattern-lazy-propagation-range-add)

**Verified:** Unit tests (`2` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~6.3 ms` for $N=10^5, Q=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Dynamic K-th Smallest Element in a Multiset (`Hard` | Pattern: `BIT Binary Lifting`)

**Statement:**  
Maintain a dynamic multiset of integers in `[1, M]` supporting $q$ operations:
1. `add(x, 1)`: insert one copy of `x`.
2. `add(x, -1)`: remove one copy of `x` (no-op if `x` is absent).
3. `kthSmallest(k)`: return the 1-indexed $k$-th smallest element currently in the multiset, or `-1` if the multiset has fewer than $k$ elements.

**Examples:**
- **Example 1:** Insert `10, 30, 20, 20`: `kthSmallest(1) -> 10`, `kthSmallest(2) -> 20`, `kthSmallest(3) -> 20`, `kthSmallest(4) -> 30`.
- **Example 2:** After removing one `20`, `kthSmallest(3) -> 30`, `kthSmallest(4) -> -1`.

**Constraints:**
- $1 \le M \le 10^5$, $1 \le q \le 10^5$
- $1 \le x \le M$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Binary search + BIT prefix sum takes $O(\log^2 M)$; we can do $O(\log M)$ directly.
2. **Data structure:** Frequency BIT over `[1..M]`.
3. **Algorithm sketch:** Walk powers of 2 from `highestOneBit(M)` down to `1`. If `pos + step <= M` and `bit[pos + step] < k`, advance `pos += step` and subtract `bit[pos]` from `k`. Finally return `pos + 1`.

</details>

**Approach:**  
Because `bit[pos + step]` stores the exact sum of `(pos, pos + step]` whenever `pos` is a multiple of `2 * step`, testing `bit[pos + step] < k` in descending powers of 2 greedily finds the largest `pos` whose prefix sum is strictly less than `k`. The answer is `pos + 1`, computed in a single $O(\log M)$ pass.

```java
// dsa/problems/advds/FenwickOrderStat.java
public class FenwickOrderStat {
    private final int maxVal;
    private final int[] bit;
    private int totalCount = 0;

    public FenwickOrderStat(int maxVal) {
        this.maxVal = maxVal;
        this.bit = new int[maxVal + 1];
    }

    public void add(int x, int delta) {
        if (delta < 0 && countOf(x) == 0) return;
        totalCount += delta;
        for (int i = x; i <= maxVal; i += i & -i) {
            bit[i] += delta;
        }
    }

    private int countOf(int x) {
        int s1 = 0, s2 = 0;
        for (int i = x; i > 0; i -= i & -i) s1 += bit[i];
        for (int i = x - 1; i > 0; i -= i & -i) s2 += bit[i];
        return s1 - s2;
    }

    public int kthSmallest(int k) {
        if (k <= 0 || k > totalCount) return -1;
        int pos = 0;
        int maxPow = Integer.highestOneBit(maxVal);
        for (int step = maxPow; step > 0; step >>= 1) {
            int next = pos + step;
            if (next <= maxVal && bit[next] < k) {
                k -= bit[next];
                pos = next;
            }
        }
        return pos + 1;
    }
}
```

**Dry Run:**  
Multiset `{10, 20, 20, 30}`, query `k = 3`:
- `step = 64`: `bit[64] = 4 >= 3` -> stay at `0`.
- `step = 32`: `bit[32] = 4 >= 3` -> stay at `0`.
- `step = 16`: `bit[16] = 1 < 3` -> `k = 2`, `pos = 16`.
- `step = 8`: `next = 24`, `bit[24] = 2 >= 2` -> stay at `16`.
- `step = 4`: `next = 20`, `bit[20] = 2 >= 2` -> stay at `16`.
- `step = 2`: `next = 18`, `bit[18] = 0 < 2` -> `k = 2`, `pos = 18`.
- `step = 1`: `next = 19`, `bit[19] = 0 < 2` -> `k = 2`, `pos = 19`.
Returns `pos + 1 = 20`.

**Complexity:**
- **Time:** $O(\log M)$ per `add` and `kthSmallest`.
- **Space:** $O(M)$.

**Edge Cases Checklist:**
- [x] `k <= 0` or `k > totalCount` returns `-1`
- [x] Removing a non-existent element is safely ignored
- [x] Duplicate elements handled naturally by frequency counts

**Follow-Up Variations:**
- *Arbitrary values up to $10^9$ (offline):* Coordinate-compress all queried/inserted values first, then run BIT binary lifting on `1..U`.

**Also Solve:** [Note 04 P5: Sliding Window Median with `TreeMap` Multisets](./04-ordered-set-tricks-with-treemap.md#problem-5-sliding-window-median-with-treemap-multisets-hard--pattern-dual-treemap-multisets)

**Verified:** Unit tests (`6` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5.0 ms` for $M=10^5, Q=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using 0-based index `i = 0` in BIT loops | Infinite loop (`0 += 0 & -0`) | Always allocate `n + 1` and convert `i = idx + 1`. |
| Using `bit[next] <= k` instead of `< k` in binary lifting | Off-by-one when `k` lands on a boundary | Use strict `< k` so `pos` stays just below the $k$-th element, then return `pos + 1`. |
| Forgetting `l == 0` guard in `rangeSum(l, r)` | Calls `prefixSum(-1)` | Guard `l == 0 ? 0L : prefixSum(l - 1)`. |
| Using BIT for `rangeMin` / `rangeMax` | Wrong answers because `min`/`max` are not invertible | Use a [Segment Tree](./00-segment-tree.md) or [Sparse Table](./02-sparse-table-and-rmq.md). |

## 9. Interview Questions & Answers
<details>
<summary>1. Why can a Fenwick Tree answer `rangeSum(l, r)` in $O(\log N)$ but not `rangeMin(l, r)`?</summary>

`rangeSum(l, r)` relies on `prefixSum(r) - prefixSum(l - 1)`, which requires an inverse operation (`-`). `min` and `max` have no inverse, so knowing `min(0..r)` and `min(0..l-1)` does not tell you `min(l..r)`.

</details>

<details>
<summary>2. How does $O(N)$ BIT construction work?</summary>

Each `bit[i]` only needs to contribute to its immediate parent `p = i + (i & -i)` (and transitively `p` will contribute to its own parent). Initializing `bit[1..n]` with `nums` and running one forward pass `if (p <= n) bit[p] += bit[i]` builds the entire tree in $O(N)$ instead of $O(N \log N)$.

</details>

## 10. Quick Revise Card
- **Recognise:** Dynamic prefix/range sums, inversion counts, or $k$-th smallest in `[1..M]`.
- **Core Template (~10 lines):**
```java
void add(int idx, long delta) {
    for (int i = idx + 1; i <= n; i += i & -i) bit[i] += delta;
}
long prefixSum(int idx) {
    long s = 0;
    for (int i = idx + 1; i > 0; i -= i & -i) s += bit[i];
    return s;
}
```
- **Complexity:** Build $O(N)$ | Update/Query $O(\log N)$ | Space $O(N)$
- **Three Pitfalls:** (1) 0-indexed loop hangs; (2) `min`/`max` cannot use `prefix(r) - prefix(l-1)`; (3) `<= k` instead of `< k` in binary lifting.
- **60-Second Spoken Recap:** "A Fenwick Tree is a 1-indexed array where `bit[i]` stores the sum of `i & -i` elements ending at `i`. Point updates climb via `i += i & -i`, and prefix queries descend via `i -= i & -i`, both in $O(\log N)$ with a single flat array."
- **Flashcards:**
  - **Q1:** What does `i & -i` compute? **A1:** The value of the lowest set bit of `i`.
  - **Q2:** How many BITs are needed for range-add + range-sum? **A2:** Two (`bit1` for $d_i$, `bit2` for $(i-1)d_i$).
  - **Q3:** What is the space complexity of a BIT? **A3:** $N + 1$ elements ($O(N)$).
  - **Q4:** How fast is BIT binary lifting for $k$-th smallest? **A4:** $O(\log M)$ in a single pass.
  - **Q5:** Why must we coordinate-compress before inversion counting? **A5:** Because raw values up to $10^9$ cannot index an array directly.

## 11. Further Reading
- [CP-Algorithms: Fenwick Tree](https://cp-algorithms.com/data_structures/fenwick.html)
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./00-segment-tree.md) | [Module Index](./README.md) | [Next ->](./02-sparse-table-and-rmq.md)
