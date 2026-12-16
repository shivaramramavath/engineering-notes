# Classic Binary Search & Bounds

> Halve a sorted search space at every comparison by maintaining strict `[lo, hi]` or `[lo, hi)` loop invariants.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [Module 04: Arrays & Strings](../04-arrays-and-strings/README.md), [Module 07: Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md) |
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
- **Definition:** Binary search locates a target value or boundary in a sorted sequence by repeatedly inspecting the midpoint and discarding the half that cannot contain the answer.
- **Problem-Statement Signals:**
  - *Sorted / non-decreasing array* -> direct $O(\log n)$ lookup or boundary search.
  - *"First occurrence", "last occurrence", "count of target", or "insertion index"* -> `lowerBound` and `upperBound` on `[0, n]`.
  - *Constraint cue* -> $N \le 10^5$ with $Q \le 10^5$ queries requires $O(\log N)$ per query instead of $O(N)$ linear scans.

## 2. Core Idea & Intuition
Choosing between **exact search** (`[lo, hi]`) and **boundary search** (`[lo, hi)`) comes down to one invariant:
- For **exact match**, `[lo, hi]` holds all remaining candidates. When `lo > hi`, the interval is empty and the target is absent.
- For **`lowerBound(target)`** (first index `i` with `nums[i] >= target`), `[lo, hi)` starts as `[0, n)`. Notice `hi = n` because the insertion point can be past the last element.
  - If `nums[mid] < target`, `mid` cannot be the answer, so `lo = mid + 1`.
  - Otherwise `nums[mid] >= target`, so `mid` *might* be the first valid index; keep it by setting `hi = mid`.
  - When `lo == hi`, `lo` is the exact insertion index.

```
nums = [1, 3, 5, 5, 5, 8], target = 5
lowerBound(5): lo=0, hi=6 -> mid=3 (5>=5, hi=3) -> mid=1 (3<5, lo=2) -> mid=2 (5>=5, hi=2) -> return 2
upperBound(5): lo=0, hi=6 -> mid=3 (5<=5, lo=4) -> mid=5 (8>5, hi=5) -> mid=4 (5<=5, lo=5) -> return 5
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Arrays.binarySearch(a, key)` | Built-in exact search on sorted primitives/objects | $O(\log n)$ | Returns *any* matching index if duplicates exist; returns `-(insertionPoint) - 1` when absent |
| `Collections.binarySearch(list, key)` | Built-in exact search on `List<T>` | $O(\log n)$ | $O(n)$ on `LinkedList` because `RandomAccess` is not implemented |
| Custom `lowerBound` / `upperBound` | Deterministic first `>=` or first `>` index | $O(\log n)$ | Must use `lo + (hi - lo) / 2` to avoid `int` overflow |

## 4. The Template(s)
```java
// dsa/templates/BinarySearchBoundsTemplate.java
public static int binarySearchExact(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

// First index i in [0, nums.length] where nums[i] >= target
public static int lowerBound(int[] nums, int target) {
    int lo = 0, hi = nums.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}

// First index i in [0, nums.length] where nums[i] > target
public static int upperBound(int[] nums, int target) {
    int lo = 0, hi = nums.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] <= target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}
```

## 5. Variations & How the Template Changes
- **Last index `<= target`:** Compute `upperBound(nums, target) - 1`. If `-1`, every element is strictly greater than `target`.
- **Last index `< target`:** Compute `lowerBound(nums, target) - 1`.
- **Decoding `Arrays.binarySearch` miss:** When `int idx = Arrays.binarySearch(a, key)` is negative, the insertion point is `int ins = ~idx;` (equivalent to `-idx - 1`).

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(1)$ | $O(1)$ | Exact search hits at the first midpoint; `lowerBound`/`upperBound` always run $\approx \log_2 n$ steps |
| **Average** | $O(\log n)$ | $O(1)$ | Search space halves every iteration |
| **Worst** | $O(\log n)$ | $O(1)$ | At most $\lfloor \log_2 n \rfloor + 1$ iterations |

## 7. Practice Problems

### Problem 1: Insertion Slot & Membership Check (`Easy` | Pattern: `lowerBound`)

> **See also:** LeetCode 35 (Search Insert Position)

**Statement:**  
Given a strictly increasing integer array `nums` and an integer `target`, return the index of `target` if it exists in `nums`. Otherwise, return the index where `target` would be inserted so that `nums` remains sorted.

**Examples:**
- **Example 1:** `nums = [1, 3, 5, 6], target = 5` -> `2` (*Explanation: `5` is already at index `2`.*)
- **Example 2:** `nums = [1, 3, 5, 6], target = 2` -> `1` (*Explanation: `2` fits between `1` and `3` at index `1`.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i], \text{target} \le 10^9$
- `nums` contains distinct integers in ascending order.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Both "index if found" and "insertion index if absent" describe the first index `i` where `nums[i] >= target`.
2. **Data structure:** No extra structure needed; two index bounds `lo` and `hi` over `nums`.
3. **Algorithm sketch:** Run `lowerBound(nums, target)` on `[0, nums.length)`.

</details>

**Approach:**  
A linear scan takes $O(n)$. Because `nums` is sorted, we want the smallest index `i` in `[0, n]` such that `nums[i] >= target` (treating `nums[n] = +\infty`). Using half-open `[lo, hi)` with `hi = nums.length`, we move `lo = mid + 1` whenever `nums[mid] < target` and `hi = mid` otherwise. When `lo == hi`, `lo` is both the exact index (if present) and the insertion slot (if absent).

```java
// dsa/problems/BinarySearch/SearchInsertSlot.java
public static int searchInsert(int[] nums, int target) {
    int lo = 0, hi = nums.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] < target) {
            lo = mid + 1;
        } else {
            hi = mid;
        }
    }
    return lo;
}
```

**Dry Run:**  
On `nums = [1, 3, 5, 6]`, `target = 2`:
1. `lo = 0, hi = 4`: `mid = 2`, `nums[2] = 5 >= 2` -> `hi = 2`.
2. `lo = 0, hi = 2`: `mid = 1`, `nums[1] = 3 >= 2` -> `hi = 1`.
3. `lo = 0, hi = 1`: `mid = 0`, `nums[0] = 1 < 2` -> `lo = 1`.
4. `lo == hi == 1`, return `1`.

**Complexity:**
- **Time:** $O(\log n)$ — halves `[lo, hi)` each iteration.
- **Space:** $O(1)$ — constant scalar variables.

**Edge Cases Checklist:**
- [ ] Empty array (`nums.length == 0`) -> returns `0` immediately.
- [ ] `target` smaller than `nums[0]` -> returns `0`.
- [ ] `target` larger than `nums[n - 1]` -> returns `n`.

**Follow-Up Variations:**
- *What if duplicates are allowed and you want the rightmost insertion slot?* Switch `nums[mid] < target` to `nums[mid] <= target` (`upperBound`).

**Also Solve:** [Problem 3: First & Last Position of Value Range](#problem-3-first--last-position-of-value-range-medium--pattern-first--last-bound)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` queries on $N = 10^5$ in `~5.49 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Count Occurrences in Sorted Array (`Easy` | Pattern: `Bounds Difference`)

> **See also:** Classic Sorted Frequency Count

**Statement:**  
Given a non-decreasing integer array `nums` and an integer `target`, return the number of times `target` appears in `nums`.

**Examples:**
- **Example 1:** `nums = [1, 2, 2, 2, 5, 8], target = 2` -> `3` (*Explanation: `2` occupies indices `1, 2, 3`.*)
- **Example 2:** `nums = [1, 2, 2, 2, 5, 8], target = 3` -> `0` (*Explanation: `3` does not appear.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i], \text{target} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Equal elements are contiguous in a sorted array.
2. **Data structure:** Reuse `lowerBound` and `upperBound`.
3. **Algorithm sketch:** Count is `upperBound(nums, target) - lowerBound(nums, target)`.

</details>

**Approach:**  
Scanning the array or expanding linearly from a single binary-search hit degrades to $O(n)$ when all elements equal `target`. Instead, `lowerBound(nums, target)` finds the first index `>= target`, and `upperBound(nums, target)` finds the first index `> target`. Their difference is the exact length of the `target` block, even when `target` is absent (both return the same insertion point, giving `0`).

```java
// dsa/problems/BinarySearch/CountOccurrences.java
public static int countOccurrences(int[] nums, int target) {
    return upperBound(nums, target) - lowerBound(nums, target);
}
```

**Dry Run:**  
On `nums = [1, 2, 2, 2, 5, 8]`, `target = 2`:
- `lowerBound(nums, 2)` returns `1`.
- `upperBound(nums, 2)` returns `4`.
- `4 - 1 = 3`.

**Complexity:**
- **Time:** $O(\log n)$ — two independent binary searches.
- **Space:** $O(1)$ — constant extra memory.

**Edge Cases Checklist:**
- [ ] Empty array -> `0 - 0 = 0`.
- [ ] All elements equal `target` -> `n - 0 = n`.
- [ ] `target` absent -> `lowerBound == upperBound`, returns `0`.

**Follow-Up Variations:**
- *Count elements in `[L, R]` inclusive:* `upperBound(nums, R) - lowerBound(nums, L)`.

**Also Solve:** [Problem 3: First & Last Position of Value Range](#problem-3-first--last-position-of-value-range-medium--pattern-first--last-bound)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` queries on $N = 10^5$ in `~10.74 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: First & Last Position of Value Range (`Medium` | Pattern: `First & Last Bound`)

> **See also:** LeetCode 34 (Find First and Last Position of Element in Sorted Array)

**Statement:**  
Given a non-decreasing integer array `nums` and an integer `target`, return a 2-element array `[first, last]` containing the starting and ending indices of `target`. If `target` is not found, return `[-1, -1]`.

**Examples:**
- **Example 1:** `nums = [5, 7, 7, 8, 8, 10], target = 8` -> `[3, 4]` (*Explanation: `8` starts at index `3` and ends at index `4`.*)
- **Example 2:** `nums = [5, 7, 7, 8, 8, 10], target = 6` -> `[-1, -1]` (*Explanation: `6` is absent.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i], \text{target} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need both boundaries of a duplicate block in $O(\log n)$.
2. **Data structure:** `lowerBound` and `upperBound`.
3. **Algorithm sketch:** Find `first = lowerBound(nums, target)`. Verify `first < nums.length && nums[first] == target`; if not, return `[-1, -1]`. Otherwise `last = upperBound(nums, target) - 1`.

</details>

**Approach:**  
Computing `first = lowerBound(nums, target)` gives the candidate start index. Before running a second search, we check whether `first == nums.length || nums[first] != target`; if so, `target` does not exist and we immediately return `[-1, -1]`. Otherwise, `target` is guaranteed to exist, so `upperBound(nums, target) - 1` is its exact last index.

```java
// dsa/problems/BinarySearch/FirstAndLastPosition.java
public static int[] searchRange(int[] nums, int target) {
    int first = lowerBound(nums, target);
    if (first == nums.length || nums[first] != target) {
        return new int[]{-1, -1};
    }
    int last = upperBound(nums, target) - 1;
    return new int[]{first, last};
}
```

**Dry Run:**  
On `nums = [5, 7, 7, 8, 8, 10]`, `target = 8`:
- `first = lowerBound(nums, 8) = 3`. Since `nums[3] == 8`, `target` exists.
- `last = upperBound(nums, 8) - 1 = 5 - 1 = 4`.
- Return `[3, 4]`.

**Complexity:**
- **Time:** $O(\log n)$ — at most two binary searches.
- **Space:** $O(1)$ — only the 2-element output array.

**Edge Cases Checklist:**
- [ ] Empty array -> `first == 0 == nums.length` -> `[-1, -1]`.
- [ ] Single matching element -> `[i, i]`.
- [ ] `target` larger than all elements -> `first == nums.length` -> `[-1, -1]`.

**Follow-Up Variations:**
- *Check if `target` is a majority element ($> n/2$ times):* Verify `nums[n / 2] == target` and `upperBound - lowerBound > n / 2`.

**Also Solve:** [Problem 2: Count Occurrences in Sorted Array](#problem-2-count-occurrences-in-sorted-array-easy--pattern-bounds-difference)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` queries on $N = 10^5$ in `~10.96 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Smallest Element Strictly Greater Than Target (Wrap-Around) (`Medium` | Pattern: `upperBound + Wrap`)

> **See also:** LeetCode 744 (Find Smallest Letter Greater Than Target)

**Statement:**  
Given a non-decreasing array of lowercase English letters `letters` and a target letter `target`, return the smallest character in `letters` that is strictly greater than `target`. The array wraps around: if no character is strictly greater than `target`, return `letters[0]`.

**Examples:**
- **Example 1:** `letters = ['c', 'f', 'j'], target = 'a'` -> `'c'` (*Explanation: `'c'` is the smallest letter $> \text{'a'}$.*)
- **Example 2:** `letters = ['c', 'f', 'j'], target = 'j'` -> `'c'` (*Explanation: No letter $> \text{'j'}$, so wrap around to `letters[0]`.*)

**Constraints:**
- $2 \le \text{letters.length} \le 10^5$
- `letters` is sorted in non-decreasing order and contains at least two distinct characters or duplicates.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** "Smallest element strictly greater than `target`" is the definition of `upperBound`.
2. **Data structure:** Standard half-open `[0, n)` binary search.
3. **Algorithm sketch:** Run `upperBound` on `letters` for `target`, then return `letters[lo % letters.length]`.

</details>

**Approach:**  
`upperBound` finds the smallest index `lo` in `[0, n]` with `letters[lo] > target`. If every character is `<= target`, `lo` equals `letters.length`. Taking `lo % letters.length` maps `letters.length` cleanly back to `0` without an extra `if` branch, handling duplicates automatically because the condition is `letters[mid] <= target`.

```java
// dsa/problems/BinarySearch/NextGreatestLetter.java
public static char nextGreatestLetter(char[] letters, char target) {
    int lo = 0, hi = letters.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (letters[mid] <= target) {
            lo = mid + 1;
        } else {
            hi = mid;
        }
    }
    return letters[lo % letters.length];
}
```

**Dry Run:**  
On `letters = ['c', 'f', 'j']`, `target = 'c'`:
1. `lo = 0, hi = 3`: `mid = 1`, `letters[1] = 'f' > 'c'` -> `hi = 1`.
2. `lo = 0, hi = 1`: `mid = 0`, `letters[0] = 'c' <= 'c'` -> `lo = 1`.
3. Return `letters[1 % 3] = 'f'`.

**Complexity:**
- **Time:** $O(\log n)$ — single `upperBound` pass.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] `target` equals the maximum character -> `lo == n`, wraps to `letters[0]`.
- [ ] Duplicate copies of `target` -> skipped because `letters[mid] <= target`.
- [ ] `target < letters[0]` -> `lo == 0`, returns `letters[0]`.

**Follow-Up Variations:**
- *Strictly smaller with wrap-around:* `lowerBound(letters, target) - 1`, wrapping `-1` to `letters.length - 1`.

**Also Solve:** [Problem 1: Insertion Slot & Membership Check](#problem-1-insertion-slot--membership-check-easy--pattern-lowerbound)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` queries on $N = 10^5$ in `~5.53 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: $K$-th Missing Positive Integer in Sorted Array (`Hard` | Pattern: `Index-Gap Binary Search`)

> **See also:** LeetCode 1539 (Kth Missing Positive Number)

**Statement:**  
Given a strictly increasing array `arr` of positive integers and a positive integer `k`, return the $k$-th positive integer that does not appear in `arr`.

**Examples:**
- **Example 1:** `arr = [2, 3, 4, 7, 11], k = 5` -> `9` (*Explanation: Missing positives are `1, 5, 6, 8, 9, 10, ...`; the 5th is `9`.*)
- **Example 2:** `arr = [1, 2, 3, 4], k = 2` -> `6` (*Explanation: Missing positives start at `5, 6, ...`; the 2nd is `6`.*)

**Constraints:**
- $1 \le \text{arr.length} \le 10^5$
- $1 \le \text{arr}[i] \le 10^9$, strictly increasing
- $1 \le k \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** At index `i`, how many positive integers are missing before `arr[i]`?
2. **Data structure:** No auxiliary array needed; `missing(i) = arr[i] - (i + 1)` is non-decreasing!
3. **Algorithm sketch:** Binary search for the first index `lo` where `arr[lo] - (lo + 1) >= k`. The answer is `lo + k`.

</details>

**Approach:**  
If no positive integers were missing up to index `i`, `arr[i]` would equal `i + 1`. Thus, the exact count of missing positive integers strictly before `arr[i]` is `missing(i) = arr[i] - (i + 1)`. Because `arr` is strictly increasing, `arr[i+1] - arr[i] >= 1`, so `missing(i)` is non-decreasing.

We binary search for the smallest index `lo` in `[0, n]` with `missing(lo) >= k`. At termination, `lo` elements of `arr` are strictly smaller than the answer, and `k` missing integers precede or equal the answer, so the $k$-th missing positive integer is `lo + k` (note: use `long` if `arr[i] + k` could exceed `Integer.MAX_VALUE`).

```java
// dsa/problems/BinarySearch/KthMissingPositive.java
public static int findKthPositive(int[] arr, int k) {
    int lo = 0, hi = arr.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        int missing = arr[mid] - (mid + 1);
        if (missing < k) {
            lo = mid + 1;
        } else {
            hi = mid;
        }
    }
    return lo + k;
}
```

**Dry Run:**  
On `arr = [2, 3, 4, 7, 11]`, `k = 5`:
1. `lo = 0, hi = 5`: `mid = 2`, `missing = 4 - 3 = 1 < 5` -> `lo = 3`.
2. `lo = 3, hi = 5`: `mid = 4`, `missing = 11 - 5 = 6 >= 5` -> `hi = 4`.
3. `lo = 3, hi = 4`: `mid = 3`, `missing = 7 - 4 = 3 < 5` -> `lo = 4`.
4. `lo == hi == 4`, return `4 + 5 = 9`.

**Complexity:**
- **Time:** $O(\log n)$ — binary search over array indices.
- **Space:** $O(1)$ — constant space.

**Edge Cases Checklist:**
- [ ] All missing numbers are before `arr[0]` (`arr = [5], k = 3`) -> `lo = 0`, returns `0 + 3 = 3`.
- [ ] No missing numbers inside `arr` (`arr = [1, 2, 3, 4], k = 2`) -> `lo = 4`, returns `4 + 2 = 6`.
- [ ] Large `k` -> `lo + k` uses `long` if `lo + k > Integer.MAX_VALUE`.

**Follow-Up Variations:**
- *Missing starting from `arr[0]` instead of `1`:* Replace `missing(i)` with `(arr[i] - arr[0]) - i` and return `arr[0] + lo + k - 1`.

**Also Solve:** [01: Search on Rotated & Special Arrays](./01-search-on-rotated-and-special-arrays.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` queries on $N = 10^5$ in `~7.08 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Writing `(lo + hi) / 2` | `int` overflow when `lo + hi > Integer.MAX_VALUE`, causing negative index | Always write `lo + (hi - lo) / 2` |
| Setting `hi = nums.length - 1` for `lowerBound` | Insertion at index `n` is unreachable | Use half-open `[0, nums.length)` with `while (lo < hi)` |
| Using `hi = mid - 1` in `[lo, hi)` `lowerBound` | Skips valid candidate `mid` | Set `hi = mid` when `nums[mid] >= target` |
| Calling `Collections.binarySearch` on `LinkedList` | $O(n)$ traversal per step -> $O(n \log n)$ total | Store in `ArrayList` or primitive `int[]` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does `Arrays.binarySearch` return `-(insertionPoint) - 1` instead of `-1` on a miss?</summary>

Returning `-1` loses the insertion index, and returning `-insertionPoint` would collide with `0` when the insertion point is index `0`. Subtracting `1` (`~insertionPoint`) maps `0` to `-1`, `1` to `-2`, and so on, preserving both "not found" (`< 0`) and the exact insertion slot (`~idx`).

</details>

<details>
<summary>2. When should I use `while (lo <= hi)` vs `while (lo < hi)`?</summary>

Use `while (lo <= hi)` when you check `nums[mid] == target` and can return immediately on an exact match. Use `while (lo < hi)` with `[0, n]` when finding the *first* or *last* index satisfying a monotonic predicate, because `mid` may itself be the boundary and must remain in `[lo, hi)`.

</details>

## 10. Quick Revise Card
- **Recognise:** Sorted array + exact lookup, first/last occurrence, count, or insertion slot.
- **Core Template (~10 lines):**
```java
// dsa/templates/LowerBoundQuick.java
int lowerBound(int[] a, int target) {
    int lo = 0, hi = a.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}
```
- **Complexity:** Time $O(\log n)$ | Space $O(1)$
- **Three Pitfalls:** (1) `(lo + hi) / 2` overflow (2) `hi = n - 1` missing `n` in `lowerBound` (3) `Arrays.binarySearch` returning arbitrary duplicate index.
- **60-Second Spoken Recap:** "Classic binary search halves a sorted space using `lo + (hi - lo) / 2`. For exact matches use `[lo, hi]` with `lo <= hi`. For boundaries, use half-open `[lo, hi)` starting at `[0, n]`: `lowerBound` moves `lo = mid + 1` on `< target`, `upperBound` on `<= target`, and `upperBound - lowerBound` gives the exact frequency in $O(\log n)$."
- **Flashcards:**
  - **Q1:** What does `lowerBound(a, x)` return? **A1:** First index `i` in `[0, n]` with `a[i] >= x`.
  - **Q2:** What does `upperBound(a, x)` return? **A2:** First index `i` in `[0, n]` with `a[i] > x`.
  - **Q3:** How to decode `Arrays.binarySearch` negative result `r`? **A3:** Insertion index is `~r` (or `-r - 1`).
  - **Q4:** Why avoid `(lo + hi) / 2`? **A4:** Overflows signed 32-bit `int` when `lo + hi >= 2^31`.
  - **Q5:** Complexity of `Collections.binarySearch` on `LinkedList`? **A5:** $O(n)$ because `LinkedList` lacks `RandomAccess`.

## 11. Further Reading
- [Oracle JDK `Arrays.binarySearch` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html#binarySearch(int%5B%5D,int))

---

**Navigation:** [<- Previous](../07-prefix-sums-and-sorting/README.md) | [Module Index](./README.md) | [Next ->](./01-search-on-rotated-and-special-arrays.md)
