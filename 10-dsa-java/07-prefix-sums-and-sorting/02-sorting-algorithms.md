# Sorting Algorithms

> Comparing all 9 classic sorting algorithms—bubble, selection, insertion, merge, quick, heap, counting, radix, and bucket—by stability, memory, and when each wins in Java.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner -> Intermediate |
| **Prerequisites** | [Module 02: Collections & Arrays Utilities](../02-java-collections/10-collections-and-arrays-utilities.md) |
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
- **Definition:** Ordering elements by a total order relation. A sort is **stable** if equal keys preserve their original relative order.
- **Problem-Statement Signals:**
  - *"Tiny or nearly sorted array ($N \le 32$ or each element $\le k$ away)"* -> Insertion Sort or Min-Heap ($O(N \log k)$).
  - *"Guaranteed $O(N \log N)$ + stability required"* -> Merge Sort (`TimSort` in Java).
  - *"In-place $O(1)$ extra space + $O(N \log N)$ worst-case"* -> Heap Sort.
  - *"Small integer range $[L, R]$ or fixed-width keys ($10^5$ 32-bit ints)"* -> Counting Sort or LSD Radix Sort ($O(N)$).
  - *"Uniformly distributed values or gap/pigeonhole bounds in $O(N)$"* -> Bucket Sort.

## 2. Core Idea & Intuition
Sorting algorithms fall into two families:
1. **Comparison-based** ($\Omega(N \log N)$ lower bound): Bubble, Selection, Insertion, Merge, Quick, Heap.
2. **Non-comparison / distribution-based** ($O(N)$ when key structure is bounded): Counting, Radix, Bucket.

```
Comparison Sorts:
  O(N^2) simple:    Bubble (early-exit), Selection (min swaps), Insertion (adaptive)
  O(N log N) fast:  Merge (stable, O(N) aux), Quick (in-place avg, 3-way for dups), Heap (O(1) aux, worst O(N log N))

Linear-Time Sorts:
  Counting:  O(N + K)   frequency prefix sums (stable)
  Radix:     O(d*(N+B)) digit-by-digit stable Counting Sort (LSD)
  Bucket:    O(N) avg   hash/range buckets + insertion sort per bucket
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Arrays.sort(int[])` | Dual-Pivot Quicksort | $O(N \log N)$ avg | Not stable; worst-case $O(N^2)$ only on adversarial inputs (mitigated in JDK) |
| `Arrays.sort(T[])` / `List.sort` | TimSort (Merge + Insertion) | $O(N \log N)$ worst | Stable; $O(N)$ best on nearly sorted data; requires object/boxed array |
| `PriorityQueue<T>` | Binary Min-Heap | $O(N \log k)$ for $k$-sorted | Boxing overhead for primitives |

## 4. The Template(s)
```java
// dsa/templates/ClassicSorts.java
public static void bubbleSort(int[] a) {
    for (int i = 0; i < a.length - 1; i++) {
        boolean swapped = false;
        for (int j = 0; j < a.length - 1 - i; j++) {
            if (a[j] > a[j + 1]) {
                int tmp = a[j]; a[j] = a[j + 1]; a[j + 1] = tmp;
                swapped = true;
            }
        }
        if (!swapped) break;
    }
}

public static void selectionSort(int[] a) {
    for (int i = 0; i < a.length - 1; i++) {
        int minIdx = i;
        for (int j = i + 1; j < a.length; j++) {
            if (a[j] < a[minIdx]) minIdx = j;
        }
        int tmp = a[i]; a[i] = a[minIdx]; a[minIdx] = tmp;
    }
}

public static void insertionSort(int[] a) {
    for (int i = 1; i < a.length; i++) {
        int key = a[i], j = i - 1;
        while (j >= 0 && a[j] > key) {
            a[j + 1] = a[j];
            j--;
        }
        a[j + 1] = key;
    }
}

public static void mergeSort(int[] a) {
    if (a.length <= 1) return;
    mergeSortRec(a, new int[a.length], 0, a.length - 1);
}

private static void mergeSortRec(int[] a, int[] tmp, int l, int r) {
    if (l >= r) return;
    int mid = l + (r - l) / 2;
    mergeSortRec(a, tmp, l, mid);
    mergeSortRec(a, tmp, mid + 1, r);
    if (a[mid] <= a[mid + 1]) return;
    System.arraycopy(a, l, tmp, l, r - l + 1);
    int i = l, j = mid + 1, k = l;
    while (i <= mid && j <= r) {
        a[k++] = (tmp[i] <= tmp[j]) ? tmp[i++] : tmp[j++];
    }
    while (i <= mid) a[k++] = tmp[i++];
}

public static void quickSort3Way(int[] a, int l, int r, java.util.Random rng) {
    if (l >= r) return;
    int pivot = a[l + rng.nextInt(r - l + 1)];
    int lt = l, gt = r, i = l;
    while (i <= gt) {
        if (a[i] < pivot) {
            int tmp = a[lt]; a[lt] = a[i]; a[i] = tmp;
            lt++; i++;
        } else if (a[i] > pivot) {
            int tmp = a[i]; a[i] = a[gt]; a[gt] = tmp;
            gt--;
        } else {
            i++;
        }
    }
    quickSort3Way(a, l, lt - 1, rng);
    quickSort3Way(a, gt + 1, r, rng);
}

public static void heapSort(int[] a) {
    int n = a.length;
    for (int i = n / 2 - 1; i >= 0; i--) siftDown(a, i, n);
    for (int end = n - 1; end > 0; end--) {
        int tmp = a[0]; a[0] = a[end]; a[end] = tmp;
        siftDown(a, 0, end);
    }
}

private static void siftDown(int[] a, int i, int n) {
    while (true) {
        int largest = i, left = 2 * i + 1, right = 2 * i + 2;
        if (left < n && a[left] > a[largest]) largest = left;
        if (right < n && a[right] > a[largest]) largest = right;
        if (largest == i) break;
        int tmp = a[i]; a[i] = a[largest]; a[largest] = tmp;
        i = largest;
    }
}
```

## 5. Variations & How the Template Changes
- **Counting Sort:** Frequency array `count[x - minVal]` + prefix sums + right-to-left placement for stability.
- **Radix Sort (LSD):** Run 4 passes of 256-bucket Counting Sort (`(x >>> shift) & 0xFF`), flipping the sign bit (`^ 0x80`) on the `shift == 24` pass so negative 32-bit integers sort before non-negative ones.
- **Bucket Sort:** Partition `[min, max]` into $B$ buckets, distribute elements, sort each bucket (or track only `min`/`max` per bucket for gap problems).

## 6. Complexity Analysis
| Algorithm | Best | Average | Worst | Space | Stable? | Best Use Case |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Bubble** | $O(N)$ | $O(N^2)$ | $O(N^2)$ | $O(1)$ | Yes | Teaching / tiny already-sorted check |
| **Selection** | $O(N^2)$ | $O(N^2)$ | $O(N^2)$ | $O(1)$ | No | Minimizing number of writes/swaps ($O(N)$ swaps) |
| **Insertion** | $O(N)$ | $O(N^2)$ | $O(N^2)$ | $O(1)$ | Yes | Tiny arrays ($N \le 32$) or nearly sorted data |
| **Merge** | $O(N \log N)$ | $O(N \log N)$ | $O(N \log N)$ | $O(N)$ | Yes | Guaranteed worst-case, stability, linked lists, inversions |
| **Quick (3-way)** | $O(N)$ | $O(N \log N)$ | $O(N^2)$ | $O(\log N)$ | No | General-purpose in-memory primitive sorting |
| **Heap** | $O(N \log N)$ | $O(N \log N)$ | $O(N \log N)$ | $O(1)$ | No | Strict $O(1)$ aux space + $O(N \log N)$ worst-case |
| **Counting** | $O(N + K)$ | $O(N + K)$ | $O(N + K)$ | $O(N + K)$ | Yes | Small integer range $K = O(N)$ |
| **Radix (LSD)** | $O(d(N + B))$ | $O(d(N + B))$ | $O(d(N + B))$ | $O(N + B)$ | Yes | Fixed-width integers / fixed-length strings |
| **Bucket** | $O(N + K)$ | $O(N + K)$ | $O(N^2)$ | $O(N + K)$ | Yes | Uniformly distributed floats or pigeonhole gaps |

## 7. Practice Problems

### Problem 1: Three-Way Color Partition (`Easy` | Pattern: `Dutch National Flag`)

> **See also:** LeetCode 75 (Sort Colors)

**Statement:**  
Given an array `nums` containing only `0`, `1`, and `2`, sort it in-place in a single pass using $O(1)$ extra space.

**Examples:**
- **Example 1:** `nums = [2, 0, 2, 1, 1, 0]` -> `[0, 0, 1, 1, 2, 2]`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $\text{nums}[i] \in \{0, 1, 2\}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Three distinct values -> 3-way partition.
2. **Data structure:** Three pointers `low`, `mid`, `high`.
3. **Algorithm sketch:** Swap `0`s to `low++`, leave `1`s at `mid++`, swap `2`s to `high--` (without advancing `mid`).

</details>

**Approach:**  
Maintain invariants: `[0..low-1]` are `0`, `[low..mid-1]` are `1`, `[mid..high]` are unknown, and `[high+1..n-1]` are `2`. When swapping `nums[mid]` with `nums[high]`, do *not* increment `mid` because the incoming element from `high` is uninspected.

```java
// dsa/problems/prefixsort/SortColors.java
public static void sortColors(int[] nums) {
    int low = 0, mid = 0, high = nums.length - 1;
    while (mid <= high) {
        if (nums[mid] == 0) {
            int tmp = nums[low]; nums[low] = nums[mid]; nums[mid] = tmp;
            low++; mid++;
        } else if (nums[mid] == 1) {
            mid++;
        } else {
            int tmp = nums[mid]; nums[mid] = nums[high]; nums[high] = tmp;
            high--;
        }
    }
}
```

**Dry Run:**  
`[2, 0, 2, 1, 1, 0]`:
- `mid=0 (2)`: swap with `high=5` -> `[0, 0, 2, 1, 1, 2]`, `high=4`
- `mid=0 (0)`: swap with `low=0` -> `low=1, mid=1`
- `mid=1 (0)`: swap with `low=1` -> `low=2, mid=2`
- `mid=2 (2)`: swap with `high=4` -> `[0, 0, 1, 1, 2, 2]`, `high=3`
- `mid=2 (1)`, `mid=3 (1)` -> `mid=4 > high`, done.

**Complexity:**
- **Time:** $O(N)$ — each element is examined at most once.
- **Space:** $O(1)$.

**Edge Cases Checklist:**
- [ ] All equal elements (`[1, 1, 1]`)
- [ ] Already sorted or reverse sorted

**Follow-Up Variations:**
- *Four colors:* Two passes or 4-way partition.

**Also Solve:** [Quickselect & Kth Element — Problem 5](./05-quickselect-and-kth-element.md#problem-5-wiggle-sort-ii-hard--pattern-quickselect--virtual-3-way-partition)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.12 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Sort Nearly Sorted Array (`Easy` | Pattern: `Min-Heap / Insertion Sort`)

**Statement:**  
Given an integer array `nums` where every element is at most `k` positions away from its final sorted index, sort `nums` in-place.

**Examples:**
- **Example 1:** `nums = [6, 5, 3, 2, 8, 10, 9], k = 3` -> `[2, 3, 5, 6, 8, 9, 10]`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $0 \le k < \text{nums.length}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The smallest element overall must lie within `nums[0..k]`.
2. **Data structure:** Min-heap (`PriorityQueue<Integer>`) of capacity `k + 1`.
3. **Algorithm sketch:** Push elements into the heap; whenever `size > k`, poll the minimum into the next output slot.

</details>

**Approach:**  
Insertion sort solves this in $O(Nk)$, which is optimal when $k$ is tiny (e.g., $k \le 16$). For larger $k$, a min-heap of size `k + 1` always holds the next smallest element at its root, achieving $O(N \log k)$ time.

```java
// dsa/problems/prefixsort/SortKSorted.java
public static void sortKSorted(int[] nums, int k) {
    if (nums.length <= 1 || k == 0) return;
    PriorityQueue<Integer> pq = new PriorityQueue<>(k + 1);
    int idx = 0;
    for (int x : nums) {
        pq.offer(x);
        if (pq.size() > k) {
            nums[idx++] = pq.poll();
        }
    }
    while (!pq.isEmpty()) nums[idx++] = pq.poll();
}
```

**Dry Run:**  
`[6, 5, 3, 2, 8, 10, 9], k = 3`:
- Push `6, 5, 3, 2` -> `pq.size() == 4 > 3` -> poll `2` to `nums[0]`.
- Push `8` -> poll `3` to `nums[1]`; continue until heap drains `[5, 6, 8, 9, 10]`.

**Complexity:**
- **Time:** $O(N \log k)$ — each of $N$ elements enters/leaves a heap of size $\le k + 1$.
- **Space:** $O(k)$ for the heap.

**Edge Cases Checklist:**
- [ ] `k = 0` (already sorted)
- [ ] `k = n - 1` (standard heap sort)

**Follow-Up Variations:**
- *Very small `k` ($k \le 10$):* Plain `insertionSort` avoids boxing and runs in $O(Nk)$.

**Also Solve:** [Problem 3](#problem-3-stable-counting-sort-with-value-offset-medium--pattern-counting-sort)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~8.85 ms` for $N=10^5, k=20$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Stable Counting Sort with Value Offset (`Medium` | Pattern: `Counting Sort`)

**Statement:**  
Given an integer array `nums` with all values in `[minVal, maxVal]` (possibly negative), return a new sorted array using stable Counting Sort in $O(N + K)$ time where $K = \text{maxVal} - \text{minVal} + 1$.

**Examples:**
- **Example 1:** `nums = [2, -5, 7, 0, 2, -1], minVal = -10, maxVal = 10` -> `[-5, -1, 0, 2, 2, 7]`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$, $-5 \cdot 10^4 \le \text{minVal} \le \text{nums}[i] \le \text{maxVal} \le 5 \cdot 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Bounded integer range $K \le 10^5$.
2. **Data structure:** `int[] count = new int[maxVal - minVal + 1]`.
3. **Algorithm sketch:** Shift values by `-minVal`, take prefix sums of counts, and place elements right-to-left to preserve stability.

</details>

**Approach:**  
Shifting by `-minVal` maps `[minVal, maxVal]` to `[0, K - 1]`. Prefix sums turn `count[idx]` into the 1-based ending position of key `idx`. Iterating `nums` from right to left and decrementing `count[idx]` places equal elements in their original relative order.

```java
// dsa/problems/prefixsort/CountingSortOffset.java
public static int[] countingSortOffset(int[] nums, int minVal, int maxVal) {
    int range = maxVal - minVal + 1;
    int[] count = new int[range];
    for (int x : nums) count[x - minVal]++;
    for (int i = 1; i < range; i++) count[i] += count[i - 1];
    int[] out = new int[nums.length];
    for (int i = nums.length - 1; i >= 0; i--) {
        int idx = nums[i] - minVal;
        out[--count[idx]] = nums[i];
    }
    return out;
}
```

**Dry Run:**  
`nums = [2, -5, 7, 0, 2, -1]`:
- `count` marks `-5, -1, 0, 2(x2), 7`.
- Prefix sum gives end positions `1, 2, 3, 5, 6`.
- Right-to-left places `-1` at `1`, `2` at `4`, `0` at `2`, `7` at `5`, `2` at `3`, `-5` at `0`.

**Complexity:**
- **Time:** $O(N + K)$.
- **Space:** $O(N + K)$.

**Edge Cases Checklist:**
- [ ] Empty array
- [ ] Negative `minVal` and `maxVal`

**Follow-Up Variations:**
- *Sorting objects by integer key:* Same right-to-left placement guarantees stability for satellite data.

**Also Solve:** [Problem 4](#problem-4-lsd-radix-sort-for-32-bit-signed-integers-medium--pattern-radix-sort)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.29 ms` for $N=10^5, K=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: LSD Radix Sort for 32-Bit Signed Integers (`Medium` | Pattern: `Radix Sort`)

**Statement:**  
Sort an arbitrary `int[]` (including negative numbers, `Integer.MIN_VALUE`, and `Integer.MAX_VALUE`) in-place using 4-pass base-256 Least-Significant-Digit (LSD) Radix Sort.

**Examples:**
- **Example 1:** `nums = [Integer.MIN_VALUE, -1, 0, 42, Integer.MAX_VALUE, -1000]` -> `[Integer.MIN_VALUE, -1000, -1, 0, 42, Integer.MAX_VALUE]`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$, $-2^{31} \le \text{nums}[i] \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** 32-bit `int` = 4 bytes (`shift = 0, 8, 16, 24`).
2. **Data structure:** 256-bucket `int[] count` + `int[] aux` of size `n`.
3. **Algorithm sketch:** In two's complement, negative numbers have MSB `1` (`0x80..0xFF`), so XORing the MSB byte with `0x80` maps `Integer.MIN_VALUE` to `0` and `Integer.MAX_VALUE` to `255`.

</details>

**Approach:**  
Each pass extracts an 8-bit digit via `(x >>> shift) & 0xFF` and performs stable Counting Sort. On the final pass (`shift == 24`), flipping the sign bit (`key ^= 0x80`) orders two's-complement negative numbers before non-negative numbers.

```java
// dsa/problems/prefixsort/RadixSortSigned.java
public static void radixSortSigned(int[] nums) {
    int n = nums.length;
    if (n <= 1) return;
    int[] aux = new int[n];
    for (int shift = 0; shift < 32; shift += 8) {
        int[] count = new int[256];
        for (int x : nums) {
            int key = (x >>> shift) & 0xFF;
            if (shift == 24) key ^= 0x80;
            count[key]++;
        }
        for (int i = 1; i < 256; i++) count[i] += count[i - 1];
        for (int i = n - 1; i >= 0; i--) {
            int key = (nums[i] >>> shift) & 0xFF;
            if (shift == 24) key ^= 0x80;
            aux[--count[key]] = nums[i];
        }
        System.arraycopy(aux, 0, nums, 0, n);
    }
}
```

**Dry Run:**  
For `-1` (`0xFFFFFFFF`) and `0` (`0x00000000`):
- Passes `0, 8, 16`: `0` has key `0`, `-1` has key `255`.
- Pass `24`: `-1` gets `255 ^ 128 = 127`; `0` gets `0 ^ 128 = 128` -> `-1` sorts before `0`.

**Complexity:**
- **Time:** $O(4 \cdot (N + 256)) = O(N)$.
- **Space:** $O(N)$ for `aux`.

**Edge Cases Checklist:**
- [ ] `Integer.MIN_VALUE` and `Integer.MAX_VALUE`
- [ ] Empty or single-element array

**Follow-Up Variations:**
- *64-bit `long[]`:* 8 passes (`shift = 0..56`, flip `0x80` at `shift == 56`).

**Also Solve:** [Problem 5](#problem-5-maximum-adjacent-gap-in-linear-time-hard--pattern-bucket-sort--pigeonhole)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.26 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Maximum Adjacent Gap in Linear Time (`Hard` | Pattern: `Bucket Sort / Pigeonhole`)

> **See also:** LeetCode 164 (Maximum Gap)

**Statement:**  
Given an integer array `nums` of non-negative integers, return the maximum difference between two successive elements in its sorted form. Return `0` if `nums.length < 2`. Your algorithm must run in $O(N)$ time and space.

**Examples:**
- **Example 1:** `nums = [3, 6, 9, 1]` -> `3` (*Explanation: Sorted `[1, 3, 6, 9]`, gaps are `2, 3, 3`.*)
- **Example 2:** `nums = [10]` -> `0`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $0 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Comparison sorting takes $O(N \log N)$, so we need Pigeonhole Principle + buckets.
2. **Data structure:** Arrays `bMin[]`, `bMax[]`, `used[]` for buckets of width `max(1, (max - min) / (n - 1))`.
3. **Algorithm sketch:** The max gap is at least `ceil((max - min) / (n - 1))`, so no two elements inside the same bucket can form the max gap! Only check `bMin[cur] - prevMax` across non-empty buckets.

</details>

**Approach:**  
With `n` elements spanning `[minVal, maxVal]`, the average gap is `(maxVal - minVal) / (n - 1)`. Setting `bucketSize = Math.max(1, (maxVal - minVal) / (n - 1))` guarantees that any two elements in the same bucket differ by `< bucketSize <= maxGap`. Thus we only need the minimum and maximum of each non-empty bucket and take the maximum `bMin[b] - prevMax` across adjacent non-empty buckets.

```java
// dsa/problems/prefixsort/MaximumGap.java
public static int maximumGap(int[] nums) {
    int n = nums.length;
    if (n < 2) return 0;
    int minVal = nums[0], maxVal = nums[0];
    for (int x : nums) {
        if (x < minVal) minVal = x;
        if (x > maxVal) maxVal = x;
    }
    if (minVal == maxVal) return 0;

    int bucketSize = Math.max(1, (maxVal - minVal) / (n - 1));
    int bucketCount = (maxVal - minVal) / bucketSize + 1;
    int[] bMin = new int[bucketCount];
    int[] bMax = new int[bucketCount];
    boolean[] used = new boolean[bucketCount];
    Arrays.fill(bMin, Integer.MAX_VALUE);
    Arrays.fill(bMax, Integer.MIN_VALUE);

    for (int x : nums) {
        int b = (x - minVal) / bucketSize;
        used[b] = true;
        if (x < bMin[b]) bMin[b] = x;
        if (x > bMax[b]) bMax[b] = x;
    }

    int maxGap = 0;
    int prevMax = minVal;
    for (int b = 0; b < bucketCount; b++) {
        if (!used[b]) continue;
        maxGap = Math.max(maxGap, bMin[b] - prevMax);
        prevMax = bMax[b];
    }
    return maxGap;
}
```

**Dry Run:**  
`nums = [3, 6, 9, 1]`: `min=1, max=9, n=4`.
- `bucketSize = max(1, (9 - 1) / 3) = 2`, `bucketCount = 8/2 + 1 = 5`.
- Buckets: `0:[1,1]`, `1:[3,3]`, `2:[6,6]`, `3:empty`, `4:[9,9]`.
- Gaps: `3-1=2`, `6-3=3`, `9-6=3` -> `3`.

**Complexity:**
- **Time:** $O(N)$ — `bucketCount <= N`, linear passes only.
- **Space:** $O(N)$ for bucket arrays.

**Edge Cases Checklist:**
- [ ] `n < 2` -> `0`
- [ ] All elements equal (`minVal == maxVal`) -> `0`
- [ ] `maxVal - minVal < n - 1` -> `bucketSize` clamped to `1`

**Follow-Up Variations:**
- *Negative values allowed:* Works if `maxVal - minVal` uses `long` to avoid overflow.

**Also Solve:** [Problem 4](#problem-4-lsd-radix-sort-for-32-bit-signed-integers-medium--pattern-radix-sort)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.17 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using 2-way Quicksort on many duplicates | $O(N^2)$ TLE | Use 3-way Dutch National Flag partition |
| Forgetting `^ 0x80` on MSB in Radix Sort | Negative numbers sort *after* positive ones | Flip sign bit on `shift == 24` |
| Assuming `Arrays.sort(int[])` is stable | Relative order lost | `Arrays.sort(int[])` is Dual-Pivot Quicksort (unstable); use `T[]` (`TimSort`) or pair with index |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Java use Dual-Pivot Quicksort for primitives and TimSort for objects?</summary>

Primitives have no identity beyond their value, so stability is irrelevant; Dual-Pivot Quicksort sorts in-place with superior cache locality. Object references may carry uncompared fields where stability matters, and `TimSort` is stable and $O(N)$ on partially sorted runs.

</details>

<details>
<summary>2. When would you pick Selection Sort or Insertion Sort over Merge Sort?</summary>

Insertion Sort wins on tiny arrays ($N \le 32$, used as the base case inside TimSort) and nearly sorted arrays ($O(N)$). Selection Sort is used when writes/swaps are far more expensive than comparisons (it performs at most $N - 1$ swaps).

</details>

## 10. Quick Revise Card
- **Recognise:** Match algorithm to stability, $O(1)$ space, $k$-sortedness, or bounded integer keys.
- **Core Template (~10 lines — 3-way Quicksort):**
```java
int pivot = a[l + rng.nextInt(r - l + 1)];
int lt = l, gt = r, i = l;
while (i <= gt) {
    if (a[i] < pivot) swap(a, lt++, i++);
    else if (a[i] > pivot) swap(a, i, gt--);
    else i++;
}
```
- **Complexity:** Comparison $\Omega(N \log N)$ | Radix/Counting $O(N)$
- **Three Pitfalls:** (1) Unstable `Arrays.sort(int[])` (2) 2-way Quicksort on duplicates (3) MSB sign bit in Radix Sort.
- **60-Second Spoken Recap:** "Comparison sorts hit an $\Omega(N \log N)$ bound: Merge Sort gives stability and worst-case $O(N \log N)$, Heap Sort gives $O(1)$ space, and 3-way Quicksort gives the best cache performance. When keys are bounded or fixed-width, Counting, Radix, and Bucket sort break the $O(N \log N)$ barrier in $O(N)$."
- **Flashcards:**
  - **Q1:** Which $O(N \log N)$ sorts are stable? **A1:** Merge Sort (and TimSort).
  - **Q2:** Which $O(N \log N)$ sort uses $O(1)$ space? **A2:** Heap Sort.
  - **Q3:** Why is Insertion Sort used inside TimSort? **A3:** Low overhead on tiny runs and $O(N)$ on nearly sorted data.
  - **Q4:** How to handle negatives in LSD Radix Sort? **A4:** XOR the MSB byte with `0x80`.
  - **Q5:** Which $O(N^2)$ sort minimizes swaps? **A5:** Selection Sort ($O(N)$ swaps).

## 11. Further Reading
- [Oracle JDK `Arrays` Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)

---

**Navigation:** [<- Previous](./01-difference-arrays.md) | [Module Index](./README.md) | [Next ->](./03-custom-comparators-and-sorting-problems.md)
