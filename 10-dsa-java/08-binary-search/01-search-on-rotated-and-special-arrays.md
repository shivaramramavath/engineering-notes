# Search on Rotated & Special Arrays

> Even when an array is not globally sorted, local monotonicity (half-sorted rotated segments, bitonic slopes, or pair-parity alignment) lets binary search discard half the array at every step.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Classic Binary Search & Bounds](./00-classic-binary-search-and-bounds.md) |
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
- **Definition:** Binary search on arrays that are piecewise sorted, unimodal/bitonic, or parity-structured rather than globally ascending.
- **Problem-Statement Signals:**
  - *"Sorted array rotated at an unknown pivot"* -> at least one of `[lo, mid]` or `[mid, hi]` is strictly sorted.
  - *"Strictly increases then strictly decreases" (mountain/bitonic)* -> compare `arr[mid]` with `arr[mid + 1]` to follow the upward slope.
  - *"Every element appears twice except one"* -> before the single element, pairs start at even indices `(0,1), (2,3)`; after it, pairs start at odd indices.

## 2. Core Idea & Intuition
In a rotated sorted array with distinct elements, splitting at `mid` always produces:
1. One **sorted half** (either `nums[lo] <= nums[mid]` or `nums[mid] <= nums[hi]`).
2. One **possibly rotated half**.

We can test in $O(1)$ whether `target` lies inside the sorted half. If yes, search there; otherwise, discard the sorted half and search the other side.

```
nums = [4, 5, 6, 7, 0, 1, 2], target = 0
        lo       mid       hi
Left [4..7] is sorted (4 <= 7), but 0 is NOT in [4, 7) -> discard left, lo = mid + 1
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| Primitive `int[]` + two bounds | Direct index access for slope/pivot checks | $O(\log n)$ | Do not use `Arrays.binarySearch` on rotated/bitonic arrays |
| `lo + (hi - lo) / 2` | Overflow-safe midpoint | $O(1)$ | Never write `(lo + hi) / 2` |

## 4. The Template(s)
```java
// dsa/templates/RotatedSearchTemplate.java
public static int searchRotated(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        if (nums[lo] <= nums[mid]) { // Left half is sorted
            if (nums[lo] <= target && target < nums[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else { // Right half is sorted
            if (nums[mid] < target && target <= nums[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}
```

## 5. Variations & How the Template Changes
- **Rotated with duplicates:** When `nums[lo] == nums[mid] && nums[mid] == nums[hi]`, we cannot tell which half is sorted, so shrink both ends (`lo++; hi--;`). Worst case degrades to $O(n)$.
- **Finding the minimum in rotated array:** Compare `nums[mid]` with `nums[hi]` (not `nums[lo]`, because a non-rotated array has `nums[lo] < nums[hi]`).
- **Bitonic / Mountain peak:** Compare `arr[mid] < arr[mid + 1]` inside `while (lo < hi)`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(1)$ | $O(1)$ | Target hits at first `mid` |
| **Average** | $O(\log n)$ | $O(1)$ | Search space halves each step |
| **Worst** | $O(\log n)$ unique / $O(n)$ duplicates | $O(1)$ | Duplicates like `[1,1,1,0,1]` force linear shrinking |

## 7. Practice Problems

### Problem 1: Peak Index in a Bitonic Array (`Easy` | Pattern: `Slope Binary Search`)

> **See also:** LeetCode 852 (Peak Index in a Mountain Array)

**Statement:**  
An array `arr` of length $\ge 3$ is bitonic: there exists an index $p$ ($0 < p < n - 1$) such that `arr[0] < arr[1] < ... < arr[p]` and `arr[p] > arr[p + 1] > ... > arr[n - 1]`. Return the peak index $p$.

**Examples:**
- **Example 1:** `arr = [0, 2, 5, 3, 1]` -> `2` (*Explanation: `5` at index `2` is strictly larger than both neighbors.*)
- **Example 2:** `arr = [1, 10, 2]` -> `1` (*Explanation: `10` is the peak.*)

**Constraints:**
- $3 \le \text{arr.length} \le 10^5$
- $-10^9 \le \text{arr}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Adjacent elements are never equal, so `arr[mid]` vs `arr[mid + 1]` tells you whether `mid` is on the rising or falling slope.
2. **Data structure:** `[lo, hi]` with `while (lo < hi)`.
3. **Algorithm sketch:** If `arr[mid] < arr[mid + 1]`, the peak is strictly to the right (`lo = mid + 1`); otherwise `mid` could be the peak (`hi = mid`).

</details>

**Approach:**  
Because `lo < hi`, `mid = lo + (hi - lo) / 2` is strictly less than `hi`, so `mid + 1` is always in bounds. If `arr[mid] < arr[mid + 1]`, we are on the ascending slope and `mid` cannot be the peak, so `lo = mid + 1`. Otherwise, we are on the descending slope (or at the peak itself), so `hi = mid`. When `lo == hi`, `lo` is the peak.

```java
// dsa/problems/BinarySearch/PeakInBitonicArray.java
public static int peakIndexInBitonicArray(int[] arr) {
    int lo = 0, hi = arr.length - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (arr[mid] < arr[mid + 1]) {
            lo = mid + 1;
        } else {
            hi = mid;
        }
    }
    return lo;
}
```

**Dry Run:**  
On `arr = [0, 2, 5, 3, 1]`:
1. `lo = 0, hi = 4`: `mid = 2`, `arr[2] = 5 > arr[3] = 3` -> `hi = 2`.
2. `lo = 0, hi = 2`: `mid = 1`, `arr[1] = 2 < arr[2] = 5` -> `lo = 2`.
3. `lo == hi == 2`, return `2`.

**Complexity:**
- **Time:** $O(\log n)$ — halves the candidate range each step.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] Minimum length $n = 3$ -> `mid = 1`, `mid + 1 = 2` is valid.
- [ ] Peak at index `1` or `n - 2` -> reached cleanly without out-of-bounds.

**Follow-Up Variations:**
- *Search for a target in a bitonic array:* Find peak $p$, then binary search `[0, p]` ascending and `[p + 1, n - 1]` descending.

**Also Solve:** [05: Ternary Search](./05-ternary-search.md)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` queries on $N = 10^5$ in `~3.33 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Minimum in Rotated Sorted Array (Unique) (`Medium` | Pattern: `Rotated Pivot`)

> **See also:** LeetCode 153 (Find Minimum in Rotated Sorted Array)

**Statement:**  
A strictly increasing array of distinct integers was rotated between $1$ and $n$ times. Given the resulting array `nums`, return its minimum element in $O(\log n)$ time.

**Examples:**
- **Example 1:** `nums = [3, 4, 5, 1, 2]` -> `1` (*Explanation: Original `[1, 2, 3, 4, 5]` rotated 3 times.*)
- **Example 2:** `nums = [11, 13, 15, 17]` -> `11` (*Explanation: Rotated 4 times, i.e., already sorted.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$, all elements distinct.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Compare `nums[mid]` with `nums[hi]`, not `nums[lo]`.
2. **Data structure:** `[lo, hi]` with `while (lo < hi)`.
3. **Algorithm sketch:** If `nums[mid] > nums[hi]`, the pivot (minimum) must be strictly to the right of `mid` (`lo = mid + 1`); otherwise `hi = mid`.

</details>

**Approach:**  
Comparing `nums[mid]` against `nums[hi]` cleanly separates both rotated and unrotated arrays:
- If `nums[mid] > nums[hi]`, the wrap-around drop lies in `(mid, hi]`, so `lo = mid + 1`.
- If `nums[mid] <= nums[hi]`, `[mid, hi]` is sorted in ascending order, so the minimum cannot be to the right of `mid`; set `hi = mid`.
When `lo == hi`, `nums[lo]` is the minimum.

```java
// dsa/problems/BinarySearch/MinInRotatedArray.java
public static int findMinRotated(int[] nums) {
    int lo = 0, hi = nums.length - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] > nums[hi]) {
            lo = mid + 1;
        } else {
            hi = mid;
        }
    }
    return nums[lo];
}
```

**Dry Run:**  
On `nums = [3, 4, 5, 1, 2]`:
1. `lo = 0, hi = 4`: `mid = 2`, `nums[2] = 5 > nums[4] = 2` -> `lo = 3`.
2. `lo = 3, hi = 4`: `mid = 3`, `nums[3] = 1 <= nums[4] = 2` -> `hi = 3`.
3. `lo == hi == 3`, return `nums[3] = 1`.

**Complexity:**
- **Time:** $O(\log n)$ — halves the range each step.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] Single element `[42]` -> loop skipped, returns `42`.
- [ ] Already sorted `[11, 13, 15, 17]` -> `hi` shrinks to `0`, returns `11`.

**Follow-Up Variations:**
- *Count how many times the array was right-rotated:* Return the index `lo` of the minimum element.

**Also Solve:** [Problem 3: Search in Rotated Sorted Array (Unique)](#problem-3-search-in-rotated-sorted-array-unique-medium--pattern-half-sorted-invariant)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` queries on $N = 10^5$ in `~3.69 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Search in Rotated Sorted Array (Unique) (`Medium` | Pattern: `Half-Sorted Invariant`)

> **See also:** LeetCode 33 (Search in Rotated Sorted Array)

**Statement:**  
Given a rotated sorted array `nums` of distinct integers and an integer `target`, return the index of `target` if it is in `nums`, or `-1` if it is not.

**Examples:**
- **Example 1:** `nums = [4, 5, 6, 7, 0, 1, 2], target = 0` -> `4`
- **Example 2:** `nums = [4, 5, 6, 7, 0, 1, 2], target = 3` -> `-1`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i], \text{target} \le 10^9$, all elements distinct.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Split at `mid`: at least one side `[lo, mid]` or `[mid, hi]` is normally sorted.
2. **Data structure:** Standard `[lo, hi]` with `while (lo <= hi)`.
3. **Algorithm sketch:** Identify the sorted side via `nums[lo] <= nums[mid]`, check if `target` is inside its value range, and keep or discard that side.

</details>

**Approach:**  
At each step, if `nums[mid] == target`, return `mid`. Otherwise, check `nums[lo] <= nums[mid]` (note `<=` handles the 2-element case where `lo == mid`). If true, `[lo, mid]` is sorted; `target` is in `[lo, mid)` iff `nums[lo] <= target && target < nums[mid]`. If false, `[mid, hi]` is sorted; `target` is in `(mid, hi]` iff `nums[mid] < target && target <= nums[hi]`.

```java
// dsa/problems/BinarySearch/SearchRotatedUnique.java
public static int searchRotated(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        if (nums[lo] <= nums[mid]) {
            if (nums[lo] <= target && target < nums[mid]) {
                hi = mid - 1;
            } else {
                lo = mid + 1;
            }
        } else {
            if (nums[mid] < target && target <= nums[hi]) {
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
    }
    return -1;
}
```

**Dry Run:**  
On `nums = [4, 5, 6, 7, 0, 1, 2]`, `target = 0`:
1. `lo = 0, hi = 6, mid = 3` (`nums[3] = 7`): `4 <= 7` (left sorted), `0` not in `[4, 7)` -> `lo = 4`.
2. `lo = 4, hi = 6, mid = 5` (`nums[5] = 1`): `0 <= 1` (left sorted), `0` in `[0, 1)` -> `hi = 4`.
3. `lo = 4, hi = 4, mid = 4` (`nums[4] = 0 == target`) -> return `4`.

**Complexity:**
- **Time:** $O(\log n)$ — halves the search space each iteration.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] Single element `[1]` -> `lo == hi == mid == 0`, checks `nums[0] == target`.
- [ ] Two elements `[3, 1]`, `target = 1` -> `lo == mid == 0`, `3 <= 3` is true, `1` not in `[3, 3)` -> `lo = 1`.
- [ ] Target absent -> returns `-1`.

**Follow-Up Variations:**
- *Duplicates allowed:* See [Problem 5](#problem-5-search-in-rotated-sorted-array-with-duplicates-hard--pattern-rotated-with-duplicates).

**Also Solve:** [Problem 2: Minimum in Rotated Sorted Array (Unique)](#problem-2-minimum-in-rotated-sorted-array-unique-medium--pattern-rotated-pivot)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` queries on $N = 10^5$ in `~7.11 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Single Non-Duplicate in Sorted Pairs (`Medium` | Pattern: `Parity Binary Search`)

> **See also:** LeetCode 540 (Single Element in a Sorted Array)

**Statement:**  
Given a sorted integer array `nums` where every element appears exactly twice except for one element that appears exactly once, return that single element in $O(\log n)$ time and $O(1)$ space.

**Examples:**
- **Example 1:** `nums = [1, 1, 2, 3, 3, 4, 4, 8, 8]` -> `2`
- **Example 2:** `nums = [3, 3, 7, 7, 10, 11, 11]` -> `10`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$ (`nums.length` is always odd)
- $0 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $O(\log n)$ is required, so linear XOR ($O(n)$) is too slow.
2. **Data structure:** Index parity! Before the single element, every pair starts at an even index (`0, 2, 4, ...`).
3. **Algorithm sketch:** Force `mid` to be even (`if ((mid & 1) == 1) mid--;`). If `nums[mid] == nums[mid + 1]`, the single element is to the right (`lo = mid + 2`); else `hi = mid`.

</details>

**Approach:**  
Because every element except one is paired and the array is sorted, the array has odd length and the single element always sits at an even index. By snapping `mid` down to an even index (`if ((mid & 1) == 1) mid--;`), we inspect the pair `(mid, mid + 1)`:
- If `nums[mid] == nums[mid + 1]`, all pairs up to `mid + 1` are intact, so the single element lies at or after `mid + 2` (`lo = mid + 2`).
- Otherwise, the pairing is already broken at or before `mid`, so `hi = mid`.

```java
// dsa/problems/BinarySearch/SingleNonDuplicate.java
public static int singleNonDuplicate(int[] nums) {
    int lo = 0, hi = nums.length - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if ((mid & 1) == 1) {
            mid--;
        }
        if (nums[mid] == nums[mid + 1]) {
            lo = mid + 2;
        } else {
            hi = mid;
        }
    }
    return nums[lo];
}
```

**Dry Run:**  
On `nums = [1, 1, 2, 3, 3, 4, 4, 8, 8]`:
1. `lo = 0, hi = 8`: `mid = 4` (even). `nums[4] = 3 != nums[5] = 4` -> `hi = 4`.
2. `lo = 0, hi = 4`: `mid = 2` (even). `nums[2] = 2 != nums[3] = 3` -> `hi = 2`.
3. `lo = 0, hi = 2`: `mid = 1` -> `mid-- = 0`. `nums[0] = 1 == nums[1] = 1` -> `lo = 2`.
4. `lo == hi == 2`, return `nums[2] = 2`.

**Complexity:**
- **Time:** $O(\log n)$ — halves the search space each iteration.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] Single element `[99]` -> loop skipped, returns `99`.
- [ ] Single element at index `0` or `n - 1` -> handled without out-of-bounds because `lo < hi` ensures `mid < hi` (after `mid--`, `mid + 1 <= hi`).

**Follow-Up Variations:**
- *Unsorted array:* Binary search no longer applies; use XOR in $O(n)$.

**Also Solve:** [Problem 1: Peak Index in a Bitonic Array](#problem-1-peak-index-in-a-bitonic-array-easy--pattern-slope-binary-search)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` queries on $N = 10^5 + 1$ in `~3.56 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Search in Rotated Sorted Array with Duplicates (`Hard` | Pattern: `Rotated with Duplicates`)

> **See also:** LeetCode 81 (Search in Rotated Sorted Array II)

**Statement:**  
Given a non-decreasing array `nums` (which may contain duplicates) that has been rotated at an unknown pivot, and an integer `target`, return `true` if `target` is in `nums`, or `false` otherwise.

**Examples:**
- **Example 1:** `nums = [2, 5, 6, 0, 0, 1, 2], target = 0` -> `true`
- **Example 2:** `nums = [1, 0, 1, 1, 1], target = 0` -> `true` (*Explanation: Both endpoints equal `mid`, requiring ambiguity shrinking.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i], \text{target} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** In `[1, 0, 1, 1, 1]`, `nums[lo] == nums[mid] == nums[hi] == 1`, so `nums[lo] <= nums[mid]` does NOT guarantee `[lo, mid]` is sorted!
2. **Data structure:** Same `[lo, hi]` binary search with a guard for equal endpoints.
3. **Algorithm sketch:** If `nums[lo] == nums[mid] && nums[mid] == nums[hi]`, we already checked `nums[mid] != target`, so safely do `lo++; hi--;`.

</details>

**Approach:**  
When duplicates exist, `nums[lo] == nums[mid] == nums[hi]` makes it impossible to tell which half contains the pivot (e.g., `[1, 0, 1, 1, 1]` vs `[1, 1, 1, 0, 1]`). Since we already verified `nums[mid] != target`, neither `nums[lo]` nor `nums[hi]` can equal `target`, so we shrink both bounds by 1 (`lo++; hi--;`) and continue. Otherwise, at least one half is guaranteed sorted and we apply the standard rotated-search logic.

```java
// dsa/problems/BinarySearch/SearchRotatedDuplicates.java
public static boolean searchRotatedWithDuplicates(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return true;
        if (nums[lo] == nums[mid] && nums[mid] == nums[hi]) {
            lo++;
            hi--;
        } else if (nums[lo] <= nums[mid]) {
            if (nums[lo] <= target && target < nums[mid]) {
                hi = mid - 1;
            } else {
                lo = mid + 1;
            }
        } else {
            if (nums[mid] < target && target <= nums[hi]) {
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
    }
    return false;
}
```

**Dry Run:**  
On `nums = [1, 0, 1, 1, 1]`, `target = 0`:
1. `lo = 0, hi = 4, mid = 2`: `nums[2] = 1 != 0`. `nums[0] == nums[2] == nums[4] == 1` -> `lo = 1, hi = 3`.
2. `lo = 1, hi = 3, mid = 2`: `nums[2] = 1 != 0`. `nums[1] = 0 <= nums[2] = 1` (left sorted), `0` in `[0, 1)` -> `hi = 1`.
3. `lo = 1, hi = 1, mid = 1`: `nums[1] == 0` -> return `true`.

**Complexity:**
- **Time:** $O(\log n)$ average, $O(n)$ worst case (when almost all elements are identical).
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] All elements identical and `!= target` -> shrinks linearly and returns `false`.
- [ ] `target` at `lo` or `hi` when `nums[lo] == nums[mid] == nums[hi]` -> impossible because `nums[mid] != target` was already checked.

**Follow-Up Variations:**
- *Find minimum in rotated sorted array with duplicates:* When `nums[mid] == nums[hi]`, shrink only `hi--` (cannot do `lo++` because `nums[lo]` might be the unique minimum).

**Also Solve:** [02: Binary Search on the Answer](./02-binary-search-on-the-answer.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` queries on $N = 10^5$ in `~7.01 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `nums[lo] < nums[mid]` instead of `<=` | Fails when `lo == mid` (2-element subarrays) | Always write `nums[lo] <= nums[mid]` |
| Comparing `nums[mid]` with `nums[lo]` in `findMinRotated` | Fails on non-rotated sorted arrays | Compare `nums[mid]` with `nums[hi]` |
| Skipping `lo++; hi--;` when duplicates exist | Wrongly assumes left half is sorted on `[1,0,1,1,1]` | Shrink `lo++; hi--;` when `nums[lo] == nums[mid] == nums[hi]` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why can't we always achieve $O(\log n)$ worst-case time when duplicates are allowed in a rotated array?</summary>

Suppose an array of size $n$ contains $n - 1$ copies of `1` and a single `0` at an arbitrary index. Any algorithm that inspects fewer than $\Omega(n)$ elements cannot distinguish an all-`1` array from one hiding `0` at an uninspected index, proving an $\Omega(n)$ worst-case lower bound.

</details>

<details>
<summary>2. In `singleNonDuplicate`, why is `mid & 1` safe to decrement without going below `lo`?</summary>

Because `lo` always advances by `2` (`lo = mid + 2` from an even `mid`), `lo` is always even. If `mid` is odd, `mid >= lo + 1`, so `mid - 1 >= lo` is guaranteed to remain within `[lo, hi)`.

</details>

## 10. Quick Revise Card
- **Recognise:** Rotated sorted, bitonic/mountain, or paired sorted arrays.
- **Core Template (~10 lines):**
```java
// dsa/templates/RotatedMinQuick.java
int findMin(int[] a) {
    int lo = 0, hi = a.length - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] > a[hi]) lo = mid + 1;
        else hi = mid;
    }
    return a[lo];
}
```
- **Complexity:** Time $O(\log n)$ ($O(n)$ worst-case with duplicates) | Space $O(1)$
- **Three Pitfalls:** (1) `<` instead of `<=` on `nums[lo] <= nums[mid]` (2) comparing `nums[mid]` to `nums[lo]` in `findMin` (3) forgetting `nums[lo] == nums[mid] == nums[hi]` guard.
- **60-Second Spoken Recap:** "In rotated unique arrays, one half is always sorted (`nums[lo] <= nums[mid]` or `nums[mid] <= nums[hi]`). Test whether `target` falls in the sorted half; if not, discard it. For duplicates, shrink `lo++` and `hi--` when both endpoints equal `nums[mid]`. For bitonic peaks, compare `arr[mid] < arr[mid + 1]`."
- **Flashcards:**
  - **Q1:** Why compare `nums[mid]` to `nums[hi]` in `findMinRotated`? **A1:** Handles both rotated and unrotated arrays uniformly.
  - **Q2:** What breaks `O(log n)` in rotated search? **A2:** Duplicates where `nums[lo] == nums[mid] == nums[hi]`.
  - **Q3:** How does `singleNonDuplicate` use `mid` parity? **A3:** Snaps `mid` to even; if `a[mid] == a[mid+1]`, single element is right (`lo = mid + 2`).
  - **Q4:** In bitonic peak search, why is `mid + 1` never out of bounds? **A4:** `while (lo < hi)` guarantees `mid < hi <= n - 1`.
  - **Q5:** How to search a target in a bitonic array? **A5:** Find peak $p$, then binary search `[0, p]` ascending and `[p + 1, n - 1]` descending.

## 11. Further Reading
- [Oracle JDK `Arrays` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)

---

**Navigation:** [<- Previous](./00-classic-binary-search-and-bounds.md) | [Module Index](./README.md) | [Next ->](./02-binary-search-on-the-answer.md)
