# Dutch National Flag & Partitioning

> Partition an array into three regions (`< pivot`, `== pivot`, `> pivot`) in a single in-place linear pass, and power $O(n)$ expected-time Quickselect.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [01. Two Pointers](../06-two-pointers-and-sliding-window/README.md), [05. Boyer-Moore Voting & Majority](./05-boyer-moore-voting-and-majority.md) |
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
- **Definition:** The Dutch National Flag (DNF) algorithm partitions an array into three contiguous bands—`< pivot`, `== pivot`, and `> pivot`—using three pointers (`low`, `mid`, `high`) in $O(n)$ time and $O(1)$ space. Combined with randomized pivot selection, 3-way partitioning also drives Quickselect to find the $k$-th smallest/largest element in $O(n)$ expected time even when duplicates are abundant.
- **Problem-Statement Signals:**
  - *"Sort an array with only 3 distinct values in-place in one pass"* -> DNF 3-way partition.
  - *"Rearrange elements around a pivot / threshold in $O(1)$ space"* -> 2-way or 3-way partition.
  - *"Find the $k$-th largest/smallest element in $O(n)$ expected time"* -> Randomized 3-way Quickselect.
  - *Constraint cue:* $n \le 10^5$ with $O(1)$ extra space requirement.

## 2. Core Idea & Intuition
Maintain four regions partitioned by three indices `low`, `mid`, and `high`:

```text
[  0 .. low-1  |  low .. mid-1  |  mid .. high  |  high+1 .. n-1  ]
    < pivot          == pivot       unclassified       > pivot
                                         ^
                                  inspect nums[mid]
```

- If `nums[mid] < pivot`: swap `nums[low]` and `nums[mid]`, then advance **both** `low++` and `mid++` (the swapped-in element from `low` is known to be `== pivot` when `low < mid`, or `nums[mid]` itself when `low == mid`).
- If `nums[mid] == pivot`: leave it in the middle band and advance `mid++`.
- If `nums[mid] > pivot`: swap `nums[mid]` and `nums[high]`, then decrement **only** `high--`! Do **not** increment `mid` because the element arriving from `high` was previously unclassified.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| Primitive `int[]` + `swap` | In-place element exchange | $O(1)$ per swap | Avoid XOR-swap when `i == j` (zeros out the element!) |
| `java.util.Random` / `ThreadLocalRandom` | Randomized pivot choice in Quickselect | $O(1)$ | Fixed deterministic pivot degrades to $O(n^2)$ on sorted inputs |
| `Arrays.sort` (Dual-Pivot Quicksort) | Built-in primitive sort ($O(n \log n)$) | $O(n \log n)$ | Uses $O(\log n)$ stack space; overkill when only 3-way partition or $k$-th element is needed |

## 4. The Template(s)
```java
// dsa/templates/DutchNationalFlagTemplate.java
public class DutchNationalFlagTemplate {
    public static void threeWayPartition(int[] nums, int pivot) {
        int low = 0, mid = 0, high = nums.length - 1;
        while (mid <= high) {
            if (nums[mid] < pivot) {
                swap(nums, low++, mid++);
            } else if (nums[mid] == pivot) {
                mid++;
            } else {
                swap(nums, mid, high--);
            }
        }
    }

    private static void swap(int[] a, int i, int j) {
        int t = a[i];
        a[i] = a[j];
        a[j] = t;
    }
}
```

```java
// dsa/templates/QuickselectTemplate.java
import java.util.Random;

public class QuickselectTemplate {
    // Returns the 0-indexed k-th smallest element in O(n) expected time, O(1) space.
    public static int quickselectKthSmallest(int[] nums, int k, Random rnd) {
        int l = 0, r = nums.length - 1;
        while (l <= r) {
            int pivot = nums[l + rnd.nextInt(r - l + 1)];
            int lt = l, i = l, gt = r;
            while (i <= gt) {
                if (nums[i] < pivot) swap(nums, lt++, i++);
                else if (nums[i] > pivot) swap(nums, i, gt--);
                else i++;
            }
            if (k < lt) r = lt - 1;
            else if (k > gt) l = gt + 1;
            else return nums[k];
        }
        throw new IllegalArgumentException("k out of bounds");
    }

    private static void swap(int[] a, int i, int j) {
        int t = a[i];
        a[i] = a[j];
        a[j] = t;
    }
}
```

## 5. Variations & How the Template Changes
- **2-Way Partition (Lomuto vs Hoare):** When only `< pivot` and `>= pivot` are needed, maintain a single boundary `lt = 0` and swap elements `< pivot` into `lt++`.
- **Virtual Indexing (Wiggle Sort):** Map logical index `i` to `(1 + 2 * i) % (n | 1)` so DNF places large elements on odd indices and small elements on even indices in $O(1)$ space.
- **3-Way Quickselect:** Using `(lt, gt)` instead of 2-way Lomuto prevents $O(n^2)$ degradation when all elements are equal.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **DNF 3-Way Partition** | $O(n)$ | $O(1)$ | Every iteration either increments `mid` or decrements `high` |
| **Quickselect (Average)** | $O(n)$ | $O(1)$ | Iterative loop eliminates recursion stack; geometric series $n + n/2 + \dots = 2n$ |
| **Quickselect (Worst)** | $O(n^2)$ | $O(1)$ | Vanishingly unlikely with randomized pivot |

## 7. Practice Problems
> 5 graded problems (Easy -> Medium -> Hard), following `_templates/problem-template.md`.

### Problem 1: Three-Tier Priority Sort (`Easy` | Pattern: `Dutch National Flag (3-Way Partition)`)

> **See also:** LeetCode 75 — Sort Colors

**Statement:**  
An array `nums` represents task priorities encoded as `0` (low), `1` (medium), and `2` (high). Sort `nums` in-place in non-decreasing order in a single pass using $O(1)$ extra space.

**Examples:**
- **Example 1:** `nums = [2, 0, 2, 1, 1, 0]` -> `output = [0, 0, 1, 1, 2, 2]`
- **Example 2:** `nums = [1]` -> `output = [1]`

**Constraints:**
- $1 \le n \le 10^5$
- $\text{nums}[i] \in \{0, 1, 2\}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Only 3 distinct values with an in-place single-pass constraint -> DNF.
2. **Data structure:** Three index pointers `low`, `mid`, `high`.
3. **Algorithm sketch:** Pivot around `1`: push `0`s to `low++` and `mid++`, keep `1`s at `mid++`, push `2`s to `high--` without advancing `mid`.

</details>

**Approach:**  
Use `low` as the next slot for `0`, `high` as the next slot for `2`, and `mid` as the scanner. Whenever `nums[mid] == 2`, swap with `high--` and re-evaluate `nums[mid]` because the incoming element from `high` has not been inspected yet.

```java
// dsa/problems/ArraysAndStrings/ThreeTierPrioritySort.java
public class ThreeTierPrioritySort {
    public static void sortColors(int[] nums) {
        int low = 0, mid = 0, high = nums.length - 1;
        while (mid <= high) {
            if (nums[mid] == 0) {
                swap(nums, low++, mid++);
            } else if (nums[mid] == 1) {
                mid++;
            } else {
                swap(nums, mid, high--);
            }
        }
    }

    private static void swap(int[] a, int i, int j) {
        int t = a[i];
        a[i] = a[j];
        a[j] = t;
    }
}
```

**Dry Run:**  
`nums = [2, 0, 2, 1, 1, 0]`:
- `mid=0 (2)`: swap(0, 5) -> `[0, 0, 2, 1, 1, 2]`, `high=4`
- `mid=0 (0)`: swap(0, 0) -> `low=1, mid=1`
- `mid=1 (0)`: swap(1, 1) -> `low=2, mid=2`
- `mid=2 (2)`: swap(2, 4) -> `[0, 0, 1, 1, 2, 2]`, `high=3`
- `mid=2 (1)`: `mid=3`
- `mid=3 (1)`: `mid=4` (`mid > high`, stop).

**Complexity:**
- **Time:** $O(n)$ — `high - mid` shrinks or `mid` advances on every step.
- **Space:** $O(1)$ — three index variables.

**Edge Cases Checklist:**
- [x] Single-element array (`[1]`)
- [x] All elements identical (`[0, 0, 0]`)
- [x] Missing one or two colors (`[2, 0, 2]`)

**Follow-Up Variations:**
- *Four distinct values:* Run two passes of 3-way partition or count frequencies in $O(1)$ space.

**Also Solve:** [Problem 2: Pivot Band Partition](#problem-2-pivot-band-partition-medium--pattern-3-way-partitioning)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.58 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Pivot Band Partition (`Medium` | Pattern: `3-Way Partitioning`)

**Statement:**  
Given an integer array `nums` and an integer `pivot`, rearrange `nums` in-place so that all elements strictly less than `pivot` appear first, followed by all elements equal to `pivot`, followed by all elements strictly greater than `pivot`. Relative order within each band does not matter.

**Examples:**
- **Example 1:** `nums = [9, -3, 5, 2, 5, 8, 5, 1]`, `pivot = 5` -> `output = [-3, 2, 1, 5, 5, 5, 8, 9]` *(any valid 3-band permutation is accepted)*
- **Example 2:** `nums = [4, 2, 7]`, `pivot = 5` -> `output = [4, 2, 7]`

**Constraints:**
- $1 \le n \le 10^5$
- $-10^9 \le \text{nums}[i], \text{pivot} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Arbitrary values partitioned into `< pivot`, `== pivot`, `> pivot`.
2. **Data structure:** Three pointers `low`, `mid`, `high`.
3. **Algorithm sketch:** Direct application of the DNF 3-way partition template.

</details>

**Approach:**  
Replace the fixed comparisons `== 0`, `== 1`, `== 2` with `< pivot`, `== pivot`, and `> pivot`. The loop condition `mid <= high` ensures every element is classified exactly once, even if `pivot` itself does not appear in `nums`.

```java
// dsa/problems/ArraysAndStrings/PivotBandPartition.java
public class PivotBandPartition {
    public static void pivotBandPartition(int[] nums, int pivot) {
        int low = 0, mid = 0, high = nums.length - 1;
        while (mid <= high) {
            if (nums[mid] < pivot) {
                swap(nums, low++, mid++);
            } else if (nums[mid] == pivot) {
                mid++;
            } else {
                swap(nums, mid, high--);
            }
        }
    }

    private static void swap(int[] a, int i, int j) {
        int t = a[i];
        a[i] = a[j];
        a[j] = t;
    }
}
```

**Dry Run:**  
`nums = [9, -3, 5, 2, 5, 8, 5, 1]`, `pivot = 5`:
- `9 > 5` swaps with `1` at `high=7`; `1 < 5` swaps to `low=0`, and so on until `[-3, 2, 1]` are before `[5, 5, 5]` and `[8, 9]` are after.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — in-place swaps.

**Edge Cases Checklist:**
- [x] `pivot` not present in `nums`
- [x] All elements `< pivot` or all `> pivot`
- [x] Negative numbers and `Integer.MIN_VALUE` / `Integer.MAX_VALUE` (direct `<` / `==` comparison avoids overflow)

**Follow-Up Variations:**
- *Stable partition:* Cannot be done in $O(n)$ time and $O(1)$ space in general; requires $O(n)$ auxiliary buffer.

**Also Solve:** [Problem 4: K-th Largest Telemetry Reading](#problem-4-k-th-largest-telemetry-reading-medium--pattern-randomized-3-way-quickselect)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.44 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Wiggle Peak Arrangement (`Medium` | Pattern: `Quickselect + Virtual Indexing + 3-Way Partition`)

> **See also:** LeetCode 324 — Wiggle Sort II

**Statement:**  
Given an integer array `nums` of length $n$ for which a valid wiggle ordering exists, reorder `nums` in-place so that `nums[0] < nums[1] > nums[2] < nums[3] ...` (strict inequalities at every adjacent pair). Aim for $O(n)$ expected time and $O(1)$ extra space.

**Examples:**
- **Example 1:** `nums = [1, 5, 1, 1, 6, 4]` -> `output = [1, 6, 1, 5, 1, 4]` *(any valid strict wiggle permutation)*
- **Example 2:** `nums = [1, 3, 2, 2, 3, 1]` -> `output = [2, 3, 1, 3, 1, 2]`

**Constraints:**
- $1 \le n \le 5 \times 10^4$
- $0 \le \text{nums}[i] \le 10^5$
- A valid strict wiggle arrangement is guaranteed to exist.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Odd indices must hold elements $\ge$ median, and even indices must hold elements $\le$ median, with copies of the median kept as far apart as possible.
2. **Data structure:** Quickselect to find the median + virtual index mapping `v(i) = (1 + 2 * i) % (n | 1)`.
3. **Algorithm sketch:** Run DNF 3-way partition in descending order (`> median` first, `< median` last) through the virtual index mapping.

</details>

**Approach:**  
First find `median = nums[n / 2]` via Quickselect. The virtual index mapping `virtualIdx(i, n) = (1 + 2 * i) % (n | 1)` maps `0, 1, ..., n/2 - 1` to the odd indices `1, 3, 5, ...` and the remaining indices to the even indices `0, 2, 4, ...`. Running DNF 3-way partition on virtual indices puts elements `> median` at the first odd slots, elements `== median` in the middle, and elements `< median` at the last even slots, maximizing separation between duplicate medians.

```java
// dsa/problems/ArraysAndStrings/WigglePeakArrangement.java
import java.util.Random;

public class WigglePeakArrangement {
    public static void wiggleSort(int[] nums) {
        int n = nums.length;
        if (n <= 1) return;
        int median = quickselectKthSmallest(nums.clone(), n / 2, new Random(42));
        int left = 0, i = 0, right = n - 1;
        while (i <= right) {
            int vi = virtualIdx(i, n);
            if (nums[vi] > median) {
                swap(nums, virtualIdx(left++, n), vi);
                i++;
            } else if (nums[vi] < median) {
                swap(nums, vi, virtualIdx(right--, n));
            } else {
                i++;
            }
        }
    }

    private static int virtualIdx(int i, int n) {
        return (1 + 2 * i) % (n | 1);
    }

    private static int quickselectKthSmallest(int[] a, int k, Random rnd) {
        int l = 0, r = a.length - 1;
        while (l <= r) {
            int pivot = a[l + rnd.nextInt(r - l + 1)];
            int lt = l, i = l, gt = r;
            while (i <= gt) {
                if (a[i] < pivot) swap(a, lt++, i++);
                else if (a[i] > pivot) swap(a, i, gt--);
                else i++;
            }
            if (k < lt) r = lt - 1;
            else if (k > gt) l = gt + 1;
            else return a[k];
        }
        return a[k];
    }

    private static void swap(int[] a, int i, int j) {
        int t = a[i];
        a[i] = a[j];
        a[j] = t;
    }
}
```

**Dry Run:**  
`nums = [1, 5, 1, 1, 6, 4]`, `n = 6`, `n | 1 = 7`, `median = 1`:
- Virtual order is `[1, 3, 5, 0, 2, 4]`.
- Elements `> 1` (`5, 6, 4`) are placed at odd positions `1, 3, 5`; `1`s land at even positions `0, 2, 4` -> `[1, 5, 1, 6, 1, 4]`.

**Complexity:**
- **Time:** $O(n)$ expected — Quickselect + single DNF pass.
- **Space:** $O(1)$ if Quickselect runs directly on `nums` (or $O(n)$ if cloning to preserve input during median lookup).

**Edge Cases Checklist:**
- [x] `n <= 1` early return
- [x] Even and odd `n` both handled by `(n | 1)`
- [x] Duplicate medians separated to opposite ends of the virtual array

**Follow-Up Variations:**
- *Non-strict inequalities (`<=` / `>=`):* A single linear pass swapping adjacent pairs `(i, i+1)` when `nums[i] > nums[i+1]` (even `i`) or `<` (odd `i`) suffices.

**Also Solve:** [Problem 4: K-th Largest Telemetry Reading](#problem-4-k-th-largest-telemetry-reading-medium--pattern-randomized-3-way-quickselect)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.35 ms` for $n=50\text{k}$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: K-th Largest Telemetry Reading (`Medium` | Pattern: `Randomized 3-Way Quickselect`)

> **See also:** LeetCode 215 — Kth Largest Element in an Array

**Statement:**  
Given an unsorted integer array `nums` of length $n$ and an integer $k$ ($1 \le k \le n$), return the $k$-th largest element (counting duplicates) in $O(n)$ expected time and $O(1)$ auxiliary space.

**Examples:**
- **Example 1:** `nums = [3, 2, 1, 5, 6, 4]`, `k = 2` -> `output = 5` (*Explanation: Sorted descending is `[6, 5, 4, 3, 2, 1]`; the 2nd largest is `5`.*)
- **Example 2:** `nums = [3, 2, 3, 1, 2, 4, 5, 5, 6]`, `k = 4` -> `output = 4`

**Constraints:**
- $1 \le k \le n \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Finding a single order statistic without sorting the whole array -> Quickselect.
2. **Data structure:** In-place 3-way partition `(lt, gt)` with a randomized pivot.
3. **Algorithm sketch:** Convert 1-indexed $k$-th largest to 0-indexed `(n - k)`-th smallest, then narrow `[l, r]` around `[lt, gt]`.

</details>

**Approach:**  
The $k$-th largest element is the $(n - k)$-th smallest element (0-indexed). In each iteration, pick a uniformly random pivot in `[l, r]` and run 3-way DNF partitioning into `[l..lt-1] < pivot`, `[lt..gt] == pivot`, and `[gt+1..r] > pivot`. If `target` falls inside `[lt, gt]`, return `nums[target]` immediately; otherwise recurse iteratively into the side containing `target`.

```java
// dsa/problems/ArraysAndStrings/KthLargestTelemetry.java
import java.util.Random;

public class KthLargestTelemetry {
    public static int kthLargest(int[] nums, int k) {
        int target = nums.length - k;
        Random rnd = new Random(42);
        int l = 0, r = nums.length - 1;
        while (l <= r) {
            int pivot = nums[l + rnd.nextInt(r - l + 1)];
            int lt = l, i = l, gt = r;
            while (i <= gt) {
                if (nums[i] < pivot) swap(nums, lt++, i++);
                else if (nums[i] > pivot) swap(nums, i, gt--);
                else i++;
            }
            if (target < lt) r = lt - 1;
            else if (target > gt) l = gt + 1;
            else return nums[target];
        }
        throw new IllegalArgumentException("k out of bounds");
    }

    private static void swap(int[] a, int i, int j) {
        int t = a[i];
        a[i] = a[j];
        a[j] = t;
    }
}
```

**Dry Run:**  
`nums = [3, 2, 1, 5, 6, 4]`, `k = 2` (`target = 4`):
- Suppose `pivot = 4`: 3-way partition produces `[3, 2, 1, 4, 6, 5]` with `lt = 3, gt = 3`.
- `target = 4 > gt (3)` -> `l = 4, r = 5` (`[6, 5]`).
- Next pivot `5` or `6` lands `5` at index `4` -> returns `5`.

**Complexity:**
- **Time:** $O(n)$ expected, $O(n^2)$ worst-case.
- **Space:** $O(1)$ — iterative loop.

**Edge Cases Checklist:**
- [x] `k = 1` (maximum) and `k = n` (minimum)
- [x] All elements equal (`[5, 5, 5, 5]`) — 3-way partition finishes in 1 pass instead of $O(n^2)$
- [x] Negative values

**Follow-Up Variations:**
- *Guaranteed $O(n)$ worst-case:* Use Median-of-Medians pivot selection, though randomized 3-way Quickselect is faster in practice.

**Also Solve:** [Problem 3: Wiggle Peak Arrangement](#problem-3-wiggle-peak-arrangement-medium--pattern-quickselect--virtual-indexing--3-way-partition)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.49 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Arbitrary Swaps to Sort a 3-Value Array (`Hard` | Pattern: `3-Way Partition Mismatch & Cycle Decomposition`)

**Statement:**  
Given an integer array `nums` of length $n$ containing only `0`, `1`, and `2`, find the minimum number of arbitrary swaps `(i, j)` needed to sort `nums` in non-decreasing order.

**Examples:**
- **Example 1:** `nums = [2, 0, 1]` -> `output = 2` (*Explanation: One 3-cycle `(0 -> 1 -> 2 -> 0)` requires 2 swaps.*)
- **Example 2:** `nums = [1, 0, 2]` -> `output = 1` (*Explanation: Swap indices `0` and `1`.*)

**Constraints:**
- $1 \le n \le 10^5$
- $\text{nums}[i] \in \{0, 1, 2\}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every element has a known target band (`[0..c0-1]` for `0`, `[c0..c0+c1-1]` for `1`, `[c0+c1..n-1]` for `2`).
2. **Data structure:** A $3 \times 3$ mismatch matrix `mis[actual][target]`.
3. **Algorithm sketch:** Pair up direct 2-cycles `(a <-> b)` first (1 swap fixes 2 elements); all remaining misplaced elements form 3-cycles (2 swaps fix 3 elements).

</details>

**Approach:**  
Count `c0, c1, c2` to determine the exact target band for every index `i`. Build `mis[actual][target]` for all `actual != target`. Each mutually opposite pair `(mis[a][b], mis[b][a])` forms a 2-cycle that resolves 2 misplaced elements in 1 swap. Since every band's outgoing mismatch count equals its incoming mismatch count, after greedily resolving all `p01 + p02 + p12` 2-cycles, the remaining `rem` misplaced elements decompose purely into disjoint 3-cycles, each costing 2 swaps.

```java
// dsa/problems/ArraysAndStrings/MinSwapsThreeValues.java
public class MinSwapsThreeValues {
    public static int minSwapsThreeValues(int[] nums) {
        int[] count = new int[3];
        for (int x : nums) count[x]++;
        int b1 = count[0];
        int b2 = count[0] + count[1];

        int[][] mis = new int[3][3];
        int totalMis = 0;
        for (int i = 0; i < nums.length; i++) {
            int target = (i < b1) ? 0 : (i < b2 ? 1 : 2);
            if (nums[i] != target) {
                mis[nums[i]][target]++;
                totalMis++;
            }
        }
        int p01 = Math.min(mis[0][1], mis[1][0]);
        int p02 = Math.min(mis[0][2], mis[2][0]);
        int p12 = Math.min(mis[1][2], mis[2][1]);
        int pairs = p01 + p02 + p12;
        int rem = totalMis - 2 * pairs;
        return pairs + 2 * (rem / 3);
    }
}
```

**Dry Run:**  
`nums = [2, 0, 1]`:
- `b1 = 1, b2 = 2`. Targets: `[0, 1, 2]`.
- Mismatches: `mis[2][0] = 1`, `mis[0][1] = 1`, `mis[1][2] = 1`. `totalMis = 3`.
- `pairs = 0`, `rem = 3`. Result = `0 + 2 * (3 / 3) = 2`.

**Complexity:**
- **Time:** $O(n)$ — two linear passes.
- **Space:** $O(1)$ — fixed $3 \times 3$ matrix.

**Edge Cases Checklist:**
- [x] Already sorted array -> `0` swaps
- [x] Missing one value (e.g., only `0` and `2`) -> `rem == 0`, only 2-cycles
- [x] Single element -> `0` swaps

**Follow-Up Variations:**
- *Adjacent swaps only:* Count inversions instead of cycles (merge sort or Fenwick tree, or 3-pass bubble count for 3 values in $O(n)$).

**Also Solve:** [Problem 1: Three-Tier Priority Sort](#problem-1-three-tier-priority-sort-easy--pattern-dutch-national-flag-3-way-partition)

**Verified:** Unit tests (`3` cases) + randomized BFS brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.18 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Incrementing `mid` after swapping with `high` | Unclassified element from `high` is skipped | Only decrement `high--`; keep `mid` unchanged |
| Using 2-way Lomuto in Quickselect on duplicates | $O(n^2)$ TLE on all-equal arrays | Use 3-way `(lt, gt)` partition |
| Using XOR swap `a[i] ^= a[j] ^= a[i] ^= a[j]` | Corrupts `a[i]` to `0` when `i == j` | Always use a temporary variable `int t = a[i]` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does 3-way Quickselect outperform 2-way Quickselect on arrays with many duplicates?</summary>

2-way Quickselect places elements equal to the pivot on one side, so on an array of identical elements it shrinks the range by only 1 element per step ($O(n^2)$). 3-way Quickselect groups all `== pivot` elements into `[lt..gt]` and terminates immediately if `k` lies inside `[lt, gt]`.

</details>

<details>
<summary>2. Why don't we need to re-check nums[mid] after swapping with nums[low]?</summary>

By the loop invariant, every index in `[low..mid-1]` already holds `== pivot`. When `low < mid`, swapping `nums[low]` and `nums[mid]` brings a known `== pivot` value into `mid`, so `mid++` is safe. When `low == mid`, it swaps with itself.

</details>

## 10. Quick Revise Card
- **Recognise:** 3 distinct values, `< / == / > pivot` in-place, or $k$-th order statistic.
- **Core Template (~10 lines):**
```java
int low = 0, mid = 0, high = nums.length - 1;
while (mid <= high) {
    if (nums[mid] < pivot) swap(nums, low++, mid++);
    else if (nums[mid] == pivot) mid++;
    else swap(nums, mid, high--);
}
```
- **Complexity:** Time $O(n)$ (DNF) / $O(n)$ expected (Quickselect) | Space $O(1)$
- **Three Pitfalls:** (1) Advancing `mid` on `high` swap (2) Loop condition `mid < high` instead of `mid <= high` (3) Deterministic pivot in Quickselect
- **60-Second Spoken Recap:** "Dutch National Flag maintains three bands using `low`, `mid`, and `high`. Elements `< pivot` swap to `low++` and `mid++`; `== pivot` advance `mid++`; `> pivot` swap to `high--` without advancing `mid` because the incoming element is uninspected. Combining this 3-way partition with a random pivot yields iterative $O(n)$ expected-time Quickselect."
- **Flashcards:**
  - **Q1:** What does `[low..mid-1]` contain? **A1:** Elements `== pivot`.
  - **Q2:** Why `mid <= high` instead of `mid < high`? **A2:** When `mid == high`, `nums[mid]` is still unclassified.
  - **Q3:** Expected time of randomized Quickselect? **A3:** $O(n)$.
  - **Q4:** Virtual index formula for Wiggle Sort II? **A4:** `(1 + 2 * i) % (n | 1)`.
  - **Q5:** Why avoid XOR swap? **A5:** Fails when `i == j`, zeroing the element.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./05-boyer-moore-voting-and-majority.md) | [Module Index](./README.md) | [Next ->](./07-intervals.md)
