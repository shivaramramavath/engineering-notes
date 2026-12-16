# Quickselect & Kth Element

> Finding the $k$-th order statistic, top-$k$ elements, or median in $O(N)$ expected time without sorting the entire array.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate -> Hard |
| **Prerequisites** | [Sorting Algorithms](./02-sorting-algorithms.md) |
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
- **Definition:** Quickselect partitions an array around a random pivot and recurses into **only one side**—the side containing the target index `k`—giving $T(N) = T(N/2) + \Theta(N) = \Theta(N)$ expected time.
- **Problem-Statement Signals:**
  - *"Find the $k$-th largest/smallest element"* -> 3-way Randomized Quickselect.
  - *"Return any order of the $k$ closest/most-frequent elements"* -> Quickselect partitions the top $k$ in $O(N)$ expected time (faster than $O(N \log k)$ heap when $k$ is large).
  - *"Find the median in $O(N)$ time"* -> Quickselect for `(n - 1) / 2`.
  - *Constraint cue:* $N \le 10^5$ where an $O(N)$ expected solution is requested over $O(N \log N)$ sort.

## 2. Core Idea & Intuition
Unlike Quicksort, which recurses on both `[l..lt-1]` and `[gt+1..r]`, Quickselect discards the half that cannot contain `target`.

**Why 3-Way Partitioning Matters:**
If `nums` has $10^5$ identical elements (e.g., all `1`s), standard 2-way Lomuto partitioning shrinks the range by only `1` element per step, degrading to $\Theta(N^2)$! With 3-way Dutch National Flag partitioning (`< pivot`, `== pivot`, `> pivot`), if `target` falls in `[lt..gt]`, Quickselect terminates **immediately** in $O(N)$.

```
[  < pivot  |  == pivot  |  > pivot  ]
l          lt           gt           r
   if target < lt -> r = lt - 1
   if target > gt -> l = gt + 1
   else           -> return pivot!
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Random` / `ThreadLocalRandom` | Random pivot selection | $O(1)$ | Fixed pivot (e.g. `a[r]`) is $O(N^2)$ on sorted inputs |
| Iterative `while (l <= r)` loop | Avoids recursion stack overhead | $O(1)$ stack space | Off-by-one between `k`-th largest (`n - k`) and `k`-th smallest (`k - 1`) |
| `PriorityQueue<T>` (alternative) | Streaming top-$k$ when $N$ is unknown | $O(N \log k)$ | Slower than Quickselect when $k \approx N/2$ |

## 4. The Template(s)
```java
// dsa/templates/Quickselect3Way.java
public static int quickselectKthSmallest(int[] arr, int targetIdx) {
    Random rng = new Random(42);
    int l = 0, r = arr.length - 1;
    while (l <= r) {
        int pivot = arr[l + rng.nextInt(r - l + 1)];
        int lt = l, gt = r, i = l;
        while (i <= gt) {
            if (arr[i] < pivot) {
                int tmp = arr[lt]; arr[lt] = arr[i]; arr[i] = tmp;
                lt++; i++;
            } else if (arr[i] > pivot) {
                int tmp = arr[i]; arr[i] = arr[gt]; arr[gt] = tmp;
                gt--;
            } else {
                i++;
            }
        }
        if (targetIdx < lt) r = lt - 1;
        else if (targetIdx > gt) l = gt + 1;
        else return arr[targetIdx];
    }
    throw new IllegalArgumentException("targetIdx out of bounds");
}
```

## 5. Variations & How the Template Changes
- **Kth Largest:** Set `targetIdx = arr.length - k`.
- **Custom Metric (e.g., squared distance or frequency):** Compare `metric(arr[i])` against `pivotMetric` instead of raw `arr[i]`.
- **Virtual Indexing (Wiggle Sort II):** Map logical index `i` to `(1 + 2 * i) % (n | 1)` during a 3-way partition around the median.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N)$ | $O(1)$ | Pivot lands on `targetIdx` (or all elements equal) |
| **Average** | $O(N)$ | $O(1)$ | Expected $2N$ comparisons with random pivot |
| **Worst** | $O(N^2)$ | $O(1)$ | Negligible probability ($< 2^{-\Omega(N)}$) with random pivot |

## 7. Practice Problems

### Problem 1: Kth Largest Element (`Medium` | Pattern: `Randomized 3-Way Quickselect`)

> **See also:** LeetCode 215 (Kth Largest Element in an Array)

**Statement:**  
Given an integer array `nums` and an integer `k`, return the `k`-th largest element in sorted order (counting duplicates, not distinct values).

**Examples:**
- **Example 1:** `nums = [3, 2, 1, 5, 6, 4], k = 2` -> `5`
- **Example 2:** `nums = [3, 2, 3, 1, 2, 4, 5, 5, 6], k = 4` -> `4`

**Constraints:**
- $1 \le k \le \text{nums.length} \le 10^5$, $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `k`-th largest = `(n - k)`-th smallest (0-indexed).
2. **Data structure:** Iterative 3-way Quickselect on a cloned array.
3. **Algorithm sketch:** Partition around a random pivot; if `target` lies in `[lt..gt]`, return `arr[target]`.

</details>

**Approach:**  
Clone `nums` and run iterative 3-way Quickselect for `target = arr.length - k`. Using 3-way partitioning ensures arrays with massive duplicate counts finish in $O(N)$ instead of $O(N^2)$.

```java
// dsa/problems/prefixsort/FindKthLargest.java
public static int findKthLargest(int[] nums, int k) {
    int[] arr = nums.clone();
    int target = arr.length - k;
    Random rng = new Random(42);
    int l = 0, r = arr.length - 1;
    while (l <= r) {
        int pivot = arr[l + rng.nextInt(r - l + 1)];
        int lt = l, gt = r, i = l;
        while (i <= gt) {
            if (arr[i] < pivot) {
                int tmp = arr[lt]; arr[lt] = arr[i]; arr[i] = tmp;
                lt++; i++;
            } else if (arr[i] > pivot) {
                int tmp = arr[i]; arr[i] = arr[gt]; arr[gt] = tmp;
                gt--;
            } else {
                i++;
            }
        }
        if (target < lt) r = lt - 1;
        else if (target > gt) l = gt + 1;
        else return arr[target];
    }
    throw new IllegalArgumentException("Invalid k");
}
```

**Dry Run:**  
`nums = [3, 2, 1, 5, 6, 4], k = 2`, `target = 4`.
Suppose pivot `5`: partition yields `[3, 2, 1, 4 | 5 | 6]` with `lt = 4, gt = 4`. Since `target == 4` is in `[4..4]`, return `5`.

**Complexity:**
- **Time:** $O(N)$ expected, $O(N^2)$ worst-case.
- **Space:** $O(N)$ for `arr.clone()` (or $O(1)$ if in-place mutation is allowed).

**Edge Cases Checklist:**
- [ ] `k = 1` (maximum) and `k = n` (minimum)
- [ ] All elements identical

**Follow-Up Variations:**
- *Streaming data:* Maintain a min-heap of size `k` in $O(\log k)$ per insertion.

**Also Solve:** [Problem 2](#problem-2-k-closest-points-to-origin-medium--pattern-quickselect-on-distance)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.15 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: K Closest Points to Origin (`Medium` | Pattern: `Quickselect on Distance`)

> **See also:** LeetCode 973 (K Closest Points to Origin)

**Statement:**  
Given `points[i] = [x, y]` and an integer `k`, return the `k` points closest to `(0, 0)` by Euclidean distance (in any order).

**Examples:**
- **Example 1:** `points = [[3,3],[5,-1],[-2,4]], k = 2` -> `[[3,3],[-2,4]]` (or `[[-2,4],[3,3]]`)

**Constraints:**
- $1 \le k \le \text{points.length} \le 10^5$, $-10^4 \le x, y \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Comparing $\sqrt{x^2 + y^2}$ is equivalent to comparing $x^2 + y^2$ (no `Math.sqrt` needed).
2. **Data structure:** Quickselect partitioning `int[][]` by `long` squared distance.
3. **Algorithm sketch:** Partition until index `k - 1` falls in `[lt..gt]`, then return `Arrays.copyOf(arr, k)`.

</details>

**Approach:**  
Use `(long) p[0] * p[0] + (long) p[1] * p[1]` to avoid floating-point inaccuracy and `int` overflow. Quickselect partitions the `k` smallest-distance points into `arr[0..k - 1]` in $O(N)$ expected time.

```java
// dsa/problems/prefixsort/KClosestPoints.java
public static int[][] kClosest(int[][] points, int k) {
    int n = points.length;
    int[][] arr = new int[n][];
    for (int i = 0; i < n; i++) arr[i] = points[i].clone();
    Random rng = new Random(42);
    int l = 0, r = n - 1;
    while (l <= r) {
        long pivot = distSq(arr[l + rng.nextInt(r - l + 1)]);
        int lt = l, gt = r, i = l;
        while (i <= gt) {
            long d = distSq(arr[i]);
            if (d < pivot) {
                int[] tmp = arr[lt]; arr[lt] = arr[i]; arr[i] = tmp;
                lt++; i++;
            } else if (d > pivot) {
                int[] tmp = arr[i]; arr[i] = arr[gt]; arr[gt] = tmp;
                gt--;
            } else {
                i++;
            }
        }
        if (k - 1 < lt) r = lt - 1;
        else if (k - 1 > gt) l = gt + 1;
        else break;
    }
    return Arrays.copyOf(arr, k);
}

private static long distSq(int[] p) {
    return (long) p[0] * p[0] + (long) p[1] * p[1];
}
```

**Dry Run:**  
`[[3,3], [5,-1], [-2,4]]`, `k = 2`. Distances squared: `18, 26, 20`. Quickselect places `[3,3]` and `[-2,4]` in the first 2 slots.

**Complexity:**
- **Time:** $O(N)$ expected.
- **Space:** $O(N)$ for `arr` (or $O(1)$ if mutating `points`).

**Edge Cases Checklist:**
- [ ] Ties in distance (`k = 1` with two equidistant points)
- [ ] Large coordinates ($|x|, |y| \le 10^5$ requires `long` for $x^2 + y^2$)

**Follow-Up Variations:**
- *Points arriving in a stream:* Use a max-heap of size `k`.

**Also Solve:** [Problem 3](#problem-3-top-k-frequent-elements-medium--pattern-quickselect--frequency-map)

**Verified:** Unit tests (`1` case) + randomized distance-threshold stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.20 ms` for $N=10^5, k=1000$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Top K Frequent Elements (`Medium` | Pattern: `Quickselect + Frequency Map`)

> **See also:** LeetCode 347 (Top K Frequent Elements)

**Statement:**  
Given an integer array `nums` and an integer `k`, return any `k` elements with the highest frequencies in $O(N)$ expected time.

**Examples:**
- **Example 1:** `nums = [1, 1, 1, 2, 2, 3], k = 2` -> `[1, 2]`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $1 \le k \le \text{number of unique elements}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need top `k` by frequency without $O(N \log N)$ sort.
2. **Data structure:** `HashMap<Integer, Integer>` + `int[] unique` keys.
3. **Algorithm sketch:** Quickselect on `unique` comparing `freq.get(key)` to put the top `k` keys in `unique[m - k .. m - 1]`.

</details>

**Approach:**  
Count frequencies in $O(N)$ average time, extract the `m` unique keys into `int[] unique`, and run 3-way Quickselect targeting index `m - k` by `freq.get(unique[i])`. Return `Arrays.copyOfRange(unique, m - k, m)`.

```java
// dsa/problems/prefixsort/TopKFrequent.java
public static int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int x : nums) freq.merge(x, 1, Integer::sum);
    int m = freq.size();
    int[] unique = new int[m];
    int idx = 0;
    for (int key : freq.keySet()) unique[idx++] = key;

    int target = m - k;
    Random rng = new Random(42);
    int l = 0, r = m - 1;
    while (l <= r) {
        int pivot = freq.get(unique[l + rng.nextInt(r - l + 1)]);
        int lt = l, gt = r, i = l;
        while (i <= gt) {
            int f = freq.get(unique[i]);
            if (f < pivot) {
                int tmp = unique[lt]; unique[lt] = unique[i]; unique[i] = tmp;
                lt++; i++;
            } else if (f > pivot) {
                int tmp = unique[i]; unique[i] = unique[gt]; unique[gt] = tmp;
                gt--;
            } else {
                i++;
            }
        }
        if (target < lt) r = lt - 1;
        else if (target > gt) l = gt + 1;
        else break;
    }
    return Arrays.copyOfRange(unique, target, m);
}
```

**Dry Run:**  
`nums = [1, 1, 1, 2, 2, 3], k = 2`: `unique = [1(3), 2(2), 3(1)]`, `m = 3, target = 1`. Quickselect places `3` at index `0` and `[2, 1]` in indices `[1..2]`.

**Complexity:**
- **Time:** $O(N)$ expected ($O(N)$ frequency map + $O(M)$ Quickselect where $M \le N$).
- **Space:** $O(N)$ for `freq` and `unique`.

**Edge Cases Checklist:**
- [ ] `k == m` (returns all unique elements)
- [ ] Ties at the `k`-th frequency boundary

**Follow-Up Variations:**
- *Deterministic $O(N)$:* Use bucket sort where `buckets[f]` holds elements with frequency `f` ($1 \le f \le N$).

**Also Solve:** [Problem 4](#problem-4-minimum-moves-to-equal-array-elements-via-median-medium--pattern-quickselect--median)

**Verified:** Unit tests (`1` case) + randomized frequency-threshold stress test (`2,000` cases, seed `42`) + max-constraint timing (`~10.45 ms` for $N=10^5, k=100$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Moves to Equal Array Elements via Median (`Medium` | Pattern: `Quickselect + Median`)

> **See also:** LeetCode 462 (Minimum Moves to Equal Array Elements II)

**Statement:**  
Given an integer array `nums`, in one move you can increment or decrement any single element by `1`. Return the minimum total moves required to make all elements equal.

**Examples:**
- **Example 1:** `nums = [1, 2, 3]` -> `2` (*Explanation: Move `1 -> 2` and `3 -> 2`.*)
- **Example 2:** `nums = [1, 10, 2, 9]` -> `16` (*Explanation: Target `2` (or any value in `[2, 9]`): `1+8+0+7 = 16`.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Minimize $\sum |x_i - t|$.
2. **Data structure:** Quickselect for the median.
3. **Algorithm sketch:** Moving `t` past the median increases distance to more than half the elements while decreasing distance to fewer than half, so `t = median` is optimal!

</details>

**Approach:**  
The L1-distance $\sum_{i=0}^{n-1} |x_i - t|$ is minimized at the median. Using `findKthLargest(nums, (nums.length + 1) / 2)` finds the median in $O(N)$ expected time, followed by a single pass summing `Math.abs((long) x - median)`.

```java
// dsa/problems/prefixsort/MinMovesToEqual.java
public static long minMovesToEqual(int[] nums) {
    int median = findKthLargest(nums, (nums.length + 1) / 2);
    long moves = 0;
    for (int x : nums) moves += Math.abs((long) x - median);
    return moves;
}
```

**Dry Run:**  
`[1, 10, 2, 9]`: `n = 4`, `(4 + 1) / 2 = 2`-nd largest = `9`.
Moves: `|1 - 9| + |10 - 9| + |2 - 9| + |9 - 9| = 8 + 1 + 7 + 0 = 16`.

**Complexity:**
- **Time:** $O(N)$ expected.
- **Space:** $O(N)$ for `findKthLargest` clone (or $O(1)$ in-place).

**Edge Cases Checklist:**
- [ ] Single element -> `0`
- [ ] `Integer.MAX_VALUE` and `Integer.MIN_VALUE` -> `(long) x - median` prevents overflow

**Follow-Up Variations:**
- *Minimize squared distance $\sum (x_i - t)^2$:* Optimal `t` is the **mean**, not the median.

**Also Solve:** [Problem 5](#problem-5-wiggle-sort-ii-hard--pattern-quickselect--virtual-3-way-partition)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.05 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Wiggle Sort II (`Hard` | Pattern: `Quickselect + Virtual 3-Way Partition`)

> **See also:** LeetCode 324 (Wiggle Sort II)

**Statement:**  
Given an integer array `nums` (guaranteed to have a valid wiggle ordering), reorder it in-place such that `nums[0] < nums[1] > nums[2] < nums[3] ...` in $O(N)$ expected time and $O(1)$ extra space (aside from the median lookup).

**Examples:**
- **Example 1:** `nums = [1, 5, 1, 1, 6, 4]` -> `[1, 6, 1, 5, 1, 4]` (one valid answer)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $0 \le \text{nums}[i] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Odd indices must hold elements $\ge$ median; even indices must hold elements $\le$ median, with medians kept apart!
2. **Data structure:** Virtual index mapping `vi(i) = (1 + 2 * i) % (n | 1)`.
3. **Algorithm sketch:** Run 3-way Dutch National Flag partition using virtual indices: place `> median` at the front (odd indices `1, 3, 5, ...`), `== median` in the middle, and `< median` at the end (even indices `0, 2, 4, ...` reversed).

</details>

**Approach:**  
Find `median` via Quickselect. For `n = 6`, `n | 1 = 7`, so `virtualIdx(i) = (1 + 2 * i) % 7` visits indices in order `[1, 3, 5, 0, 2, 4]`. Running 3-way partition in descending order (`> median` first, `< median` last) puts the largest elements at odd indices `1, 3, 5`, medians in the middle (`5, 0` or `0, 2`), and smallest elements at even indices `0, 2, 4`, maximally separating equal medians so no two adjacent elements are equal.

```java
// dsa/problems/prefixsort/WiggleSortII.java
public static void wiggleSort(int[] nums) {
    int n = nums.length;
    if (n <= 1) return;
    int median = findKthLargest(nums, (n + 1) / 2);
    int left = 0, i = 0, right = n - 1;
    while (i <= right) {
        int vi = virtualIdx(i, n);
        if (nums[vi] > median) {
            int vl = virtualIdx(left, n);
            int tmp = nums[vl]; nums[vl] = nums[vi]; nums[vi] = tmp;
            left++; i++;
        } else if (nums[vi] < median) {
            int vr = virtualIdx(right, n);
            int tmp = nums[vi]; nums[vi] = nums[vr]; nums[vr] = tmp;
            right--;
        } else {
            i++;
        }
    }
}

private static int virtualIdx(int i, int n) {
    return (1 + 2 * i) % (n | 1);
}
```

**Dry Run:**  
`nums = [1, 5, 1, 1, 6, 4]`, `n = 6`, `median = 4`.
Virtual order `[1, 3, 5, 0, 2, 4]` receives `[6, 5 | 4 | 1, 1, 1]` -> physical array `[1, 6, 1, 5, 1, 4]` (`1 < 6 > 1 < 5 > 1 < 4`).

**Complexity:**
- **Time:** $O(N)$ expected.
- **Space:** $O(1)$ for the virtual 3-way partition (or $O(N)$ if `findKthLargest` clones `nums`; run `findKthLargest` in-place for strict $O(1)$ total space).

**Edge Cases Checklist:**
- [ ] `n = 1`
- [ ] Odd `n` (e.g. `n = 5`, `n | 1 = 5`, `(1 + 2 * i) % 5` visits `[1, 3, 0, 2, 4]`)

**Follow-Up Variations:**
- *Simpler $O(N \log N)$ sort + interleave:* Sort, then fill odd indices from the right half (descending) and even indices from the left half (descending).

**Also Solve:** [Sorting Algorithms — Problem 1](./02-sorting-algorithms.md#problem-1-three-way-color-partition-easy--pattern-dutch-national-flag)

**Verified:** Unit tests (`1` case) + randomized wiggle-check stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.75 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using 2-way Lomuto partition | TLE ($O(N^2)$) on all-equal arrays | Use 3-way partition (`lt`, `i`, `gt`) |
| Mixing up `k`-th largest and `k`-th smallest | Off-by-one answer | `k`-th largest is `target = n - k` (0-indexed) |
| Advancing `i` when swapping with `gt` | Skips uninspected element from `gt` | Only `gt--` (do not `i++`) when `arr[i] > pivot` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is Quickselect O(N) expected time instead of O(N log N)?</summary>

Each partition takes $O(N)$ work and, on average, halves the remaining subarray. The geometric series $N + N/2 + N/4 + \dots = 2N = O(N)$, whereas Quicksort recurses on *both* halves ($2T(N/2) + N = O(N \log N)$).

</details>

<details>
<summary>2. How can you guarantee O(N) worst-case time for Quickselect?</summary>

Use the Median-of-Medians (BFPRT) pivot selection (grouping into chunks of 5), which guarantees at least $30\%$ elimination per step. In practice, randomized 3-way Quickselect is much faster due to lower constant factors.

</details>

## 10. Quick Revise Card
- **Recognise:** $k$-th largest/smallest, median, or unordered top-$k$ in $O(N)$ expected time.
- **Core Template (~12 lines):**
```java
while (l <= r) {
    int pivot = arr[l + rng.nextInt(r - l + 1)];
    int lt = l, gt = r, i = l;
    while (i <= gt) {
        if (arr[i] < pivot) swap(arr, lt++, i++);
        else if (arr[i] > pivot) swap(arr, i, gt--);
        else i++;
    }
    if (target < lt) r = lt - 1;
    else if (target > gt) l = gt + 1;
    else return arr[target];
}
```
- **Complexity:** Time $O(N)$ expected, $O(N^2)$ worst | Space $O(1)$
- **Three Pitfalls:** (1) 2-way partition on duplicates (2) `i++` after swapping with `gt` (3) fixed pivot.
- **60-Second Spoken Recap:** "Randomized 3-way Quickselect finds any $k$-th order statistic in $O(N)$ expected time by partitioning around a random pivot and recursing into only the side containing `target`. Three-way partitioning prevents $O(N^2)$ blowup on duplicate-heavy inputs."
- **Flashcards:**
  - **Q1:** `target` index for `k`-th largest (1-based)? **A1:** `n - k`.
  - **Q2:** Why 3-way partition in Quickselect? **A2:** Handles duplicate-heavy inputs in $O(N)$.
  - **Q3:** Expected time of Quickselect? **A3:** $O(N)$ ($\sum N/2^i = 2N$).
  - **Q4:** Virtual index formula for Wiggle Sort II? **A4:** `(1 + 2 * i) % (n | 1)`.
  - **Q5:** When is a heap better than Quickselect? **A5:** Streaming inputs where $N$ is unbounded.

## 11. Further Reading
- [Oracle JDK `Random` Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Random.html)

---

**Navigation:** [<- Previous](./04-merge-sort-applications-counting-inversions.md) | [Module Index](./README.md) | [Next ->](./06-coordinate-compression.md)
