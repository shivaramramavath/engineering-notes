# Two Pointers on Sorted Arrays & the K-Sum Family

> Sort first ($O(n \log n)$), then fix $k - 2$ outer anchors with duplicate-skipping and early pruning while running an $O(n)$ converging two-pointer scan for the innermost pair.

| Attribute | Value |
| :--- | :--- |
| **Level** | Easy to Hard |
| **Prerequisites** | [Opposite-Direction Two Pointers](./00-opposite-direction-two-pointers.md) |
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
- **Definition:** Reduce $k$-tuple search from $O(n^k)$ to $O(n^{k-1})$ by sorting the array and replacing the innermost two nested loops with a single converging `(left, right)` two-pointer scan.
- **Problem-Statement Signals:**
  - *Return all **unique** pairs/triplets/quadruplets summing to `target`* $\to$ sort + skip consecutive duplicates at every anchor and after every match.
  - *Closest triplet sum* $\to$ sort + track minimum `Math.abs((long) sum - target)`.
  - *Count valid triangles (`a + b > c`)* $\to$ fix largest side `c = a[k]`, then `a[left] + a[right] > a[k]` adds `right - left` pairs at once!
  - *Constraint cue* $\to$ $N \le 3{,}000$ hints $O(N^2)$ (3Sum); $N \le 200$ hints $O(N^3)$ (4Sum).

## 2. Core Idea & Intuition
In **3Sum** (`a[i] + a[left] + a[right] == 0`):
1. Clone & sort `a` ($O(n \log n)$).
2. Fix `i` from `0` to `n - 3`:
   - **Prune:** if `a[i] > 0`, no triplet starting at `i` can sum to `0` (`break`).
   - **Dedup anchor:** `if (i > 0 && a[i] == a[i - 1]) continue;`.
3. Converge `left = i + 1`, `right = n - 1`:
   - On match, record `[a[i], a[left], a[right]]`, then skip all equal `a[left]` and `a[right]` values!

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `nums.clone()` + `Arrays.sort(a)` | Non-destructive Dual-Pivot Quicksort | $O(n \log n)$ | Never mutate caller's array unexpectedly unless allowed |
| `long` summation | Prevent 32-bit overflow in 3Sum / 4Sum | $O(1)$ | `(long) a[i] + a[j] + a[left] + a[right]` |
| `List.of(a, b, c)` | Immutable tuple list | $O(1)$ | Rejects `null` elements (safe for primitive `int`s) |

## 4. The Template(s)
```java
// dsa/templates/ThreeSumTemplate.java
import java.util.*;

public static List<List<Integer>> threeSumZero(int[] nums) {
    int[] a = nums.clone();
    Arrays.sort(a);
    List<List<Integer>> res = new ArrayList<>();
    for (int i = 0; i < a.length - 2; i++) {
        if (a[i] > 0) break;
        if (i > 0 && a[i] == a[i - 1]) continue;
        int left = i + 1, right = a.length - 1;
        while (left < right) {
            long sum = (long) a[i] + a[left] + a[right];
            if (sum == 0) {
                res.add(List.of(a[i], a[left], a[right]));
                int lVal = a[left], rVal = a[right];
                while (left < right && a[left] == lVal) left++;
                while (left < right && a[right] == rVal) right--;
            } else if (sum < 0) {
                left++;
            } else {
                right--;
            }
        }
    }
    return res;
}
```

## 5. Variations & How the Template Changes
- **Reverse Two Pointers (Triangle Count):** Fix `k` from `n - 1` down to `2`, and run `left = 0, right = k - 1`. When `a[left] + a[right] > a[k]`, all `right - left` choices of `left` with `right` are valid!
- **4Sum Min/Max Pruning:** Before entering the inner loops, check if the smallest 4 elements already exceed `target` (`break`) or the current element plus the 3 largest elements is still `< target` (`continue`).

## 6. Complexity Analysis
| Pattern | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **2Sum (Sorted)** | $O(n \log n)$ | $O(n)$ / $O(1)$ | $O(n)$ if cloning, $O(1)$ if in-place sort allowed |
| **3Sum / 3Sum Closest / Triangles** | $O(n^2)$ | $O(n)$ / $O(\log n)$ | Dominated by $n$ two-pointer scans |
| **4Sum** | $O(n^3)$ | $O(n)$ / $O(\log n)$ | Double anchor + two-pointer scan |

## 7. Practice Problems

### Problem 1: Unique Pair Sum Count (`Easy` | Pattern: `Sort + Two Pointers + Dedup`)

**Statement:**  
Given an unsorted integer array `nums` and an integer `target`, return the number of **distinct value pairs** `(a, b)` with $a \le b$ that can be formed from two different indices in `nums` such that $a + b = \text{target}$.

**Examples:**
- **Example 1:** `nums = [1, 5, 1, 5, 3, 3], target = 6` $\to$ `2` (*Explanation: Distinct value pairs are `(1, 5)` and `(3, 3)`.*)
- **Example 2:** `nums = [2, 2, 2, 2], target = 4` $\to$ `1` (*Explanation: Only `(2, 2)`.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-2^{31} \le \text{nums}[i], \text{target} \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Unsorted array + unique value pairs summing to `target`.
2. **Data structure:** Sorted copy `a = nums.clone()`.
3. **Algorithm sketch:** On a match, increment `count` and advance `left` past all `lVal` and `right` past all `rVal`.

</details>

**Approach:**  
Cloning and sorting `nums` groups identical values together. Using converging two pointers with `long` addition, whenever `sum == target` we count the pair once and skip all duplicate copies of `a[left]` and `a[right]`.

```java
// dsa/problems/TwoPointers/UniquePairSumCount.java
import java.util.Arrays;

public static int countUniquePairSum(int[] nums, int target) {
    int[] a = nums.clone();
    Arrays.sort(a);
    int left = 0, right = a.length - 1, count = 0;
    while (left < right) {
        long sum = (long) a[left] + a[right];
        if (sum == target) {
            count++;
            int lVal = a[left], rVal = a[right];
            while (left < right && a[left] == lVal) left++;
            while (left < right && a[right] == rVal) right--;
        } else if (sum < target) {
            left++;
        } else {
            right--;
        }
    }
    return count;
}
```

**Dry Run:**  
`nums = [1, 5, 1, 5, 3, 3], target = 6` $\to$ sorted `[1, 1, 3, 3, 5, 5]`:
- `left=0(1), right=5(5)`: `sum=6`, `count=1`, skip `1`s (`left=2`) and `5`s (`right=3`)
- `left=2(3), right=3(3)`: `sum=6`, `count=2`, `left=4, right=2` $\to$ done. Return `2`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting dominates the $O(n)$ scan.
- **Space:** $O(n)$ for `nums.clone()` (or $O(\log n)$ if sorting in-place).

**Edge Cases Checklist:**
- [x] Single element or empty array returns `0`
- [x] Overflow near `Integer.MIN_VALUE` / `Integer.MAX_VALUE` handled via `long`

**Follow-Up Variations:**
- *Count index pairs (with multiplicity):* When `a[left] == a[right]`, add $\binom{right - left + 1}{2}$; otherwise add `cntL * cntR`.

**Also Solve:** [Zero-Sum Triplets](#problem-2-zero-sum-triplets-medium--pattern-sort--fixed-anchor--two-pointers)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~5.08 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Zero-Sum Triplets (`Medium` | Pattern: `Sort + Fixed Anchor + Two Pointers`)

> **See also:** LeetCode 15 (3Sum)

**Statement:**  
Given an integer array `nums`, return all **unique** triplets `[a, b, c]` from three distinct indices such that $a + b + c = 0$.

**Examples:**
- **Example 1:** `nums = [-1, 0, 1, 2, -1, -4]` $\to$ `[[-1, -1, 2], [-1, 0, 1]]`
- **Example 2:** `nums = [0, 1, 1]` $\to$ `[]`

**Constraints:**
- $0 \le n \le 3000$
- $-10^5 \le \text{nums}[i] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $n \le 3000$ + unique triplets summing to `0`.
2. **Data structure:** Sorted array `a = nums.clone()`.
3. **Algorithm sketch:** Fix `i`, prune if `a[i] > 0`, skip duplicate `a[i] == a[i - 1]`, and run two pointers on `[i + 1, n - 1]`.

</details>

**Approach:**  
Sorting enables both $O(n)$ inner pair search and $O(1)$ duplicate skipping without a `HashSet<List<Integer>>`. Once `a[i] > 0`, all remaining elements are positive so `sum > 0` always; we can `break` early.

```java
// dsa/problems/TwoPointers/ZeroSumTriplets.java
import java.util.*;

public static List<List<Integer>> threeSumZero(int[] nums) {
    int[] a = nums.clone();
    Arrays.sort(a);
    List<List<Integer>> res = new ArrayList<>();
    int n = a.length;
    for (int i = 0; i < n - 2; i++) {
        if (a[i] > 0) break;
        if (i > 0 && a[i] == a[i - 1]) continue;
        int left = i + 1, right = n - 1;
        while (left < right) {
            long sum = (long) a[i] + a[left] + a[right];
            if (sum == 0) {
                res.add(List.of(a[i], a[left], a[right]));
                int lVal = a[left], rVal = a[right];
                while (left < right && a[left] == lVal) left++;
                while (left < right && a[right] == rVal) right--;
            } else if (sum < 0) {
                left++;
            } else {
                right--;
            }
        }
    }
    return res;
}
```

**Dry Run:**  
`nums = [-1, 0, 1, 2, -1, -4]` $\to$ sorted `[-4, -1, -1, 0, 1, 2]`:
- `i=0 (-4)`: no pair in `[-1..2]` sums to `4`
- `i=1 (-1)`: finds `[-1, -1, 2]` and `[-1, 0, 1]`
- `i=2 (-1)`: `a[2] == a[1]` $\to$ skip!
- `i=3 (0)`: `0 + 1 + 2 = 3 > 0` $\to$ none.

**Complexity:**
- **Time:** $O(n^2)$ — $O(n \log n)$ sort + $n$ linear scans.
- **Space:** $O(n)$ for `nums.clone()` (excluding output).

**Edge Cases Checklist:**
- [x] Fewer than 3 elements returns `[]`
- [x] All zeros `[0, 0, 0, 0]` returns `[[0, 0, 0]]`
- [x] All positive returns `[]` immediately

**Follow-Up Variations:**
- *Arbitrary target `T`:* Remove `if (a[i] > 0) break;` (or replace with `if (a[i] > T && a[i] >= 0) break;`).

**Also Solve:** [Closest Triplet Sum](#problem-3-closest-triplet-sum-medium--pattern-sort--two-pointers)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`3,000` elements, `~69.58 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Closest Triplet Sum (`Medium` | Pattern: `Sort + Two Pointers`)

> **See also:** LeetCode 16 (3Sum Closest)

**Statement:**  
Given an integer array `nums` of length $n \ge 3$ and an integer `target`, find three integers at distinct indices whose sum is closest to `target`, and return that sum.

**Examples:**
- **Example 1:** `nums = [-1, 2, 1, -4], target = 1` $\to$ `2` (*Explanation: `-1 + 2 + 1 = 2` is distance `1` from `1`.*)
- **Example 2:** `nums = [0, 0, 0], target = 1` $\to$ `0`

**Constraints:**
- $3 \le n \le 3000$
- $-10^4 \le \text{nums}[i], \text{target} \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Same $O(n^2)$ structure as 3Sum, tracking minimum `|sum - target|`.
2. **Data structure:** Sorted `a = nums.clone()`, `int best = a[0] + a[1] + a[2]`.
3. **Algorithm sketch:** If `sum == target`, return `target` immediately; otherwise move `left++` if `sum < target` or `right--` if `sum > target`.

</details>

**Approach:**  
Initialize `best` with the first three sorted elements. For each unique anchor `a[i]`, converge `left` and `right`, updating `best` whenever `Math.abs((long) sum - target) < Math.abs((long) best - target)`.

```java
// dsa/problems/TwoPointers/ClosestTripletSum.java
import java.util.Arrays;

public static int closestTripletSum(int[] nums, int target) {
    int[] a = nums.clone();
    Arrays.sort(a);
    int best = a[0] + a[1] + a[2];
    for (int i = 0; i < a.length - 2; i++) {
        if (i > 0 && a[i] == a[i - 1]) continue;
        int left = i + 1, right = a.length - 1;
        while (left < right) {
            int sum = a[i] + a[left] + a[right];
            if (Math.abs((long) sum - target) < Math.abs((long) best - target)) {
                best = sum;
            }
            if (sum == target) return target;
            else if (sum < target) left++;
            else right--;
        }
    }
    return best;
}
```

**Dry Run:**  
`nums = [-1, 2, 1, -4], target = 1` $\to$ sorted `[-4, -1, 1, 2]`:
- `i=0 (-4)`: `best = -4 + -1 + 2 = -3` (dist `4`), `left` moves to `1`: `-4 + 1 + 2 = -1` (dist `2`, `best = -1`)
- `i=1 (-1)`: `-1 + 1 + 2 = 2` (dist `1`, `best = 2`). Return `2`.

**Complexity:**
- **Time:** $O(n^2)$ — $O(n \log n)$ sort + $n$ linear scans.
- **Space:** $O(n)$ for `nums.clone()`.

**Edge Cases Checklist:**
- [x] Exact match returns `target` immediately
- [x] Negative `target` (`[1, 1, 1, 0], -100` $\to$ `2`)

**Follow-Up Variations:**
- *3Sum Smaller (count triplets with sum $< \text{target}$):* When `sum < target`, add `right - left` to `count` and do `left++`.

**Also Solve:** [Valid Triangle Triplets](#problem-4-valid-triangle-triplets-medium--pattern-sort--reverse-two-pointers)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`3,000` elements, `~0.03 ms` with early exact match, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Valid Triangle Triplets (`Medium` | Pattern: `Sort + Reverse Two Pointers`)

> **See also:** LeetCode 611 (Valid Triangle Number)

**Statement:**  
Given an array `nums` of non-negative integers representing side lengths, return the number of triplets `(i, j, k)` with $i < j < k$ that can form a non-degenerate triangle.

**Examples:**
- **Example 1:** `nums = [2, 2, 3, 4]` $\to$ `3` (*Explanation: `(2, 3, 4)` twice and `(2, 2, 3)`.*)
- **Example 2:** `nums = [4, 2, 3, 4]` $\to$ `4`

**Constraints:**
- $0 \le n \le 1000$
- $0 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** For sorted $a \le b \le c$, the triangle inequality reduces to $a + b > c$.
2. **Data structure:** Sorted `a = nums.clone()`.
3. **Algorithm sketch:** Fix the **largest** side `a[k]` (`k = n - 1 .. 2`). Whenever `a[left] + a[right] > a[k]`, every `i` in `[left, right - 1]` also satisfies `a[i] + a[right] > a[k]`, adding `right - left` at once!

</details>

**Approach:**  
Fixing the *largest* side `a[k]` instead of the smallest side is key: if `a[left] + a[right] > a[k]`, then increasing `left` only makes the sum larger, so all `right - left` pairs `(i, right)` with `left <= i < right` are valid; we add `right - left` and decrement `right--`. Otherwise `left++`.

```java
// dsa/problems/TwoPointers/ValidTriangleTriplets.java
import java.util.Arrays;

public static long countValidTriangles(int[] nums) {
    int[] a = nums.clone();
    Arrays.sort(a);
    long count = 0;
    for (int k = a.length - 1; k >= 2; k--) {
        int left = 0, right = k - 1;
        while (left < right) {
            if ((long) a[left] + a[right] > a[k]) {
                count += right - left;
                right--;
            } else {
                left++;
            }
        }
    }
    return count;
}
```

**Dry Run:**  
`nums = [2, 2, 3, 4]`:
- `k=3 (4)`: `l=0(2), r=2(3)` $\to$ `2+3 > 4`: `count += 2`, `r=1`; `l=0(2), r=1(2)` $\to$ `2+2 <= 4`: `l=1`
- `k=2 (3)`: `l=0(2), r=1(2)` $\to$ `2+2 > 3`: `count += 1`. Total = `3`.

**Complexity:**
- **Time:** $O(n^2)$ — $O(n \log n)$ sort + $n$ linear scans.
- **Space:** $O(n)$ for `nums.clone()`.

**Edge Cases Checklist:**
- [x] Side length `0` (`[0, 0, 0]` $\to$ `0`)
- [x] Degenerate triangle (`[1, 2, 3]` $\to$ `0`, strict `>`)
- [x] `long` addition avoids `int` overflow

**Follow-Up Variations:**
- *Count acute/obtuse triangles:* Compare `a^2 + b^2` vs `c^2` using the same reverse two-pointer structure.

**Also Solve:** [Zero-Sum Triplets](#problem-2-zero-sum-triplets-medium--pattern-sort--fixed-anchor--two-pointers)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`1,000` elements, `~0.32 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Unique Quadruplets (4Sum) (`Hard` | Pattern: `Sort + Nested Anchor + Two Pointers (long)`)

> **See also:** LeetCode 18 (4Sum)

**Statement:**  
Given an integer array `nums` and an integer `target`, return all **unique** quadruplets `[a, b, c, d]` from four distinct indices such that $a + b + c + d = \text{target}$.

**Examples:**
- **Example 1:** `nums = [1, 0, -1, 0, -2, 2], target = 0` $\to$ `[[-2, -1, 1, 2], [-2, 0, 0, 2], [-1, 0, 0, 1]]`
- **Example 2:** `nums = [2, 2, 2, 2, 2], target = 8` $\to$ `[[2, 2, 2, 2]]`

**Constraints:**
- $0 \le n \le 200$
- $-10^9 \le \text{nums}[i], \text{target} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $n \le 200$ + unique 4-tuples $\to$ $O(n^3)$ double anchor + two pointers.
2. **Data structure:** Sorted `a = nums.clone()`, `long` for all 4-element sums!
3. **Algorithm sketch:** Skip duplicates on `i`, `j`, `left`, `right`; add min-sum (`break`) and max-sum (`continue`) pruning on both `i` and `j`.

</details>

**Approach:**  
Extend 3Sum with a second outer loop `j`. Because `nums[i]` can be up to $10^9$, summing four elements can reach $\pm 4 \times 10^9$, which overflows 32-bit `int`—every sum and pruning bound **must** use `long`.

```java
// dsa/problems/TwoPointers/UniqueQuadruplets.java
import java.util.*;

public static List<List<Integer>> fourSum(int[] nums, int target) {
    int[] a = nums.clone();
    Arrays.sort(a);
    List<List<Integer>> res = new ArrayList<>();
    int n = a.length;
    for (int i = 0; i < n - 3; i++) {
        if (i > 0 && a[i] == a[i - 1]) continue;
        if ((long) a[i] + a[i + 1] + a[i + 2] + a[i + 3] > target) break;
        if ((long) a[i] + a[n - 3] + a[n - 2] + a[n - 1] < target) continue;
        for (int j = i + 1; j < n - 2; j++) {
            if (j > i + 1 && a[j] == a[j - 1]) continue;
            if ((long) a[i] + a[j] + a[j + 1] + a[j + 2] > target) break;
            if ((long) a[i] + a[j] + a[n - 2] + a[n - 1] < target) continue;
            int left = j + 1, right = n - 1;
            while (left < right) {
                long sum = (long) a[i] + a[j] + a[left] + a[right];
                if (sum == target) {
                    res.add(List.of(a[i], a[j], a[left], a[right]));
                    int lVal = a[left], rVal = a[right];
                    while (left < right && a[left] == lVal) left++;
                    while (left < right && a[right] == rVal) right--;
                } else if (sum < target) {
                    left++;
                } else {
                    right--;
                }
            }
        }
    }
    return res;
}
```

**Dry Run:**  
`nums = [1000000000, 1000000000, 1000000000, 1000000000], target = -294967296`:
- `int` sum would wrap around to `-294967296` and falsely match!
- `(long)` sum is `4000000000L > -294967296`, pruning immediately and returning `[]`.

**Complexity:**
- **Time:** $O(n^3)$ — double anchor loop + linear two-pointer scan.
- **Space:** $O(n)$ for `nums.clone()` (excluding output).

**Edge Cases Checklist:**
- [x] Fewer than 4 elements returns `[]`
- [x] 32-bit `int` overflow (`4 * 10^9`) prevented by `long`
- [x] All identical elements (`[2, 2, 2, 2, 2], 8`) returns `[[2, 2, 2, 2]]`

**Follow-Up Variations:**
- *General $K$-Sum:* Recursively fix one anchor until $k = 2$, then run converging two pointers in $O(n^{k - 1})$.

**Also Solve:** [Zero-Sum Triplets](#problem-2-zero-sum-triplets-medium--pattern-sort--fixed-anchor--two-pointers)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`200` elements, `~67.32 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `int` for 3Sum / 4Sum | Silent wrap-around on `[10^9, 10^9, 10^9, 10^9]` | Cast `(long) a[i] + a[j] + a[left] + a[right]` |
| Forgetting `a[i] == a[i - 1]` or `left`/`right` dedup | Duplicate tuples in output | Skip consecutive equal values at every level |
| Fixing the smallest side in Triangle Count | Cannot batch-count `right - left` pairs | Fix the *largest* side `a[k]` and scan `[0, k - 1]` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why do we fix the largest side c = a[k] in Valid Triangle Triplets instead of the smallest side?</summary>

With `a <= b <= c`, if `a[left] + a[right] > a[k]`, then replacing `left` with any `i` in `[left, right - 1]` only increases `a[i]`, so all `right - left` pairs are immediately valid. If you fixed the smallest side `a[i]`, `a[left] + a[i] > a[right]` does not batch-count symmetrically in the same way.

</details>

<details>
<summary>2. How does K-Sum generalize to arbitrary k >= 2?</summary>

Sort the array once, then use a recursive helper `kSum(a, start, k, target)`: for `k == 2`, run converging two pointers in $O(n)$; for `k > 2`, loop `i` from `start` to `n - k` with duplicate-skipping and min/max pruning, recursing on `(i + 1, k - 1, target - a[i])`. Total time is $O(n^{k - 1})$.

</details>

## 10. Quick Revise Card
- **Recognise:** Unique pair/triplet/quadruplet sum, closest triplet, or triangle counting.
- **Core Template (~10 lines):**
```java
// dsa/templates/KSumCard.java
Arrays.sort(a);
for (int i = 0; i < n - 2; i++) {
    if (i > 0 && a[i] == a[i - 1]) continue;
    int l = i + 1, r = n - 1;
    while (l < r) {
        long s = (long) a[i] + a[l] + a[r];
        if (s == 0) { /* record & skip dups */ }
        else if (s < 0) l++; else r--;
    }
}
```
- **Complexity:** Time $O(n^{k - 1})$ | Space $O(n)$ (clone) or $O(\log n)$ (in-place sort)
- **Three Pitfalls:** (1) 32-bit `int` overflow in 4Sum (2) missing duplicate skips (3) fixing smallest instead of largest side in Triangle Count.
- **60-Second Spoken Recap:** "Sort the array to enable $O(1)$ duplicate skipping and replace the innermost $O(n^2)$ pair loop with an $O(n)$ converging two-pointer scan, reducing $k$-Sum from $O(n^k)$ to $O(n^{k-1})$."
- **Flashcards:**
  - **Q1:** What is the time complexity of 3Sum and 4Sum? **A1:** $O(n^2)$ for 3Sum, $O(n^3)$ for 4Sum.
  - **Q2:** Why must 4Sum use `long`? **A2:** Four elements up to $10^9$ sum to $4 \times 10^9 > \text{Integer.MAX\_VALUE}$.
  - **Q3:** In 3Sum, when can you `break` the outer loop early? **A3:** When `a[i] > 0` (for target `0`).
  - **Q4:** In Triangle Count, how many pairs are added when `a[left] + a[right] > a[k]`? **A4:** `right - left`.
  - **Q5:** Why clone `nums` before `Arrays.sort`? **A5:** To avoid mutating the caller's input array as a side effect.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./06-monotonic-deque-window-maximum.md) | [Module Index](./README.md) | [Next ->](../07-prefix-sums-and-sorting/README.md)
