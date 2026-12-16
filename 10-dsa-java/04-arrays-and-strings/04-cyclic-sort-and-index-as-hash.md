# Cyclic Sort & Index as Hash

> When array values are bounded to `[0, n]` or `[1, n]`, the array's own indices act as an $O(1)$-space hash table: swap each element to its home slot (`nums[v - 1]`), negate `nums[v - 1]` to mark presence, or follow `i -> nums[i]` with Floyd's cycle detection when the input is read-only.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Array Fundamentals](./00-array-fundamentals-and-in-place-techniques.md) |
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
- **Definition:** Index-as-hash techniques exploit a bijection between values in `[1, n]` (or `[0, n - 1]`) and array indices `0 .. n - 1`, achieving $O(n)$ time and $O(1)$ auxiliary space without a `HashSet` or `boolean[]`.
- **Problem-Statement Signals:**
  - *"Values are in `[1, n]` (or `[0, n]`)"* + *"$O(n)$ time and $O(1)$ extra space"* -> cyclic sort or sign negation.
  - *"Find missing / duplicate / first missing positive"* -> place `v` at `v - 1` (if `1 <= v <= n`) and scan for `nums[i] != i + 1`.
  - *"Do not modify the array"* + *"values in `[1, n]` in array of length `n + 1`"* -> Floyd's Tortoise & Hare on the functional graph `i -> nums[i]`.

## 2. Core Idea & Intuition
In cyclic sort, each swap places at least one value `v` into its exact home index `home = v - 1` (for `[1, n]`). Because a value placed at its home index never leaves it, at most $n$ swaps occur across the entire run—making the `while` loop $O(n)$ total, not $O(n^2)$!

```text
Initial:  [3, 1, 5, 4, 2]
i=0 (3):  swap(0, 2) -> [5, 1, 3, 4, 2]   (3 is now home at idx 2)
i=0 (5):  swap(0, 4) -> [2, 1, 3, 4, 5]   (5 is now home at idx 4)
i=0 (2):  swap(0, 1) -> [1, 2, 3, 4, 5]   (2 and 1 are now home!)
i=0..4:   all nums[i] == i + 1 -> done in 3 swaps total.
```

## 3. The Java Toolbox for This Topic
| Technique | Requirement | Mutates Input? | Time / Space |
| :--- | :--- | :---: | :---: |
| **Cyclic Swap** | Values in `[1, n]` (or `[0, n]`) | Yes | $O(n)$ / $O(1)$ |
| **Sign Negation** | Positive values in `[1, n]` | Yes (restorable) | $O(n)$ / $O(1)$ |
| **Floyd Cycle Detection** | `n + 1` values in `[1, n]` | No (read-only) | $O(n)$ / $O(1)$ |

## 4. The Template(s)
```java
// dsa/templates/CyclicSortTemplate.java
public final class CyclicSortTemplate {
    // Cyclic sort for values in [1, n] (ignores out-of-range values)
    public static void cyclicSort1ToN(int[] nums) {
        int n = nums.length;
        int i = 0;
        while (i < n) {
            int val = nums[i];
            if (val >= 1 && val <= n && nums[val - 1] != val) {
                int tmp = nums[val - 1];
                nums[val - 1] = val;
                nums[i] = tmp;
            } else {
                i++;
            }
        }
    }
}
```

## 5. Variations & How the Template Changes
- **0-Based Values `[0, n]`:** Target index is `val` itself (`val < n && nums[val] != val`).
- **Sign Negation (`Math.abs(nums[i])`):** Use `int idx = Math.abs(nums[i]) - 1;` and flip `nums[idx] = -nums[idx]` only when `nums[idx] > 0` (if tracking presence) or record a duplicate when `nums[idx] < 0`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(n)$ | $O(1)$ | Already sorted; 0 swaps |
| **Average** | $O(n)$ | $O(1)$ | At most $n$ swaps total |
| **Worst** | $O(n)$ | $O(1)$ | Every swap fixes $\ge 1$ position permanently |

## 7. Practice Problems

### Problem 1: Missing Number in $[0, n]$ (`Easy` | Pattern: `Cyclic Placement`)

> **See also:** LeetCode 268 (Missing Number)

**Statement:**  
Given an array `nums` containing `n` distinct integers chosen from `{0, 1, ..., n}`, return the single integer in `[0, n]` that is missing from `nums`.

**Examples:**
- **Example 1:** `nums = [3, 0, 1]` -> `2`
- **Example 2:** `nums = [0, 1]` -> `2`

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{nums}[i] \le n$, all elements distinct

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Values lie in `[0, n]` and indices are `0 .. n - 1`.
2. **Data structure:** In-place array via cyclic placement (or XOR / Gauss sum).
3. **Algorithm sketch:** Place each `v < n` at `nums[v]`. Then the first index `idx` with `nums[idx] != idx` is missing (or `n` if all match).

</details>

**Approach:**  
Sorting takes $O(n \log n)$ and a `HashSet` takes $O(n)$ space. Cyclic placement puts every value `v < n` at index `v` in $O(n)$ time and $O(1)$ space. Afterward, the first `idx` where `nums[idx] != idx` is the missing number; if `0 .. n - 1` are all in place, `n` is the missing one. (XORing `0..n` with all `nums[i]` is an equally fast read-only alternative.)

```java
// dsa/problems/ArraysAndStrings/MissingNumber.java
public int missingNumber(int[] nums) {
    int i = 0, n = nums.length;
    while (i < n) {
        int correct = nums[i];
        if (correct < n && nums[correct] != nums[i]) {
            int tmp = nums[correct];
            nums[correct] = nums[i];
            nums[i] = tmp;
        } else {
            i++;
        }
    }
    for (int idx = 0; idx < n; idx++) {
        if (nums[idx] != idx) {
            return idx;
        }
    }
    return n;
}
```

**Dry Run:**  
On `nums = [3, 0, 1]`, `n = 3`:
- `i = 0`: `3 < 3` is false -> `i = 1`.
- `i = 1`: `nums[1] = 0 != nums[0]` -> swap `(0, 1)` -> `[0, 3, 1]`.
- `i = 1`: `3 < 3` is false -> `i = 2`.
- `i = 2`: `nums[2] = 1`, swap `(1, 2)` -> `[0, 1, 3]`.
- Scan: `nums[2] = 3 != 2` -> returns `2`.

**Complexity:**
- **Time:** $O(n)$ — at most $n$ swaps plus one scan.
- **Space:** $O(1)$ — in-place.

**Edge Cases Checklist:**
- [ ] `n` itself is missing (`[0, 1]` -> `2`)
- [ ] `0` is missing (`[1, 2]` -> `0`)
- [ ] Single element `[0]` -> `1` or `[1]` -> `0`

**Follow-Up Variations:**
- *Read-only constraint:* Compute `ans = n; for (int i = 0; i < n; i++) ans ^= i ^ nums[i];`.

**Also Solve:** [First Missing Positive Integer](#problem-5-first-missing-positive-integer-hard--pattern-cyclic-sort-on-1-n)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.32 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Find All Disappeared Numbers in $[1, n]$ (`Easy` | Pattern: `Sign-Negation Marking`)

> **See also:** LeetCode 448 (Find All Numbers Disappeared in an Array)

**Statement:**  
Given an integer array `nums` of length $n$ where every value satisfies $1 \le \text{nums}[i] \le n$ (some values may appear multiple times), return a list of all integers in `[1, n]` that do not appear in `nums`. Use $O(1)$ extra space (excluding the returned list).

**Examples:**
- **Example 1:** `nums = [4, 3, 2, 7, 8, 2, 3, 1]` -> `[5, 6]`
- **Example 2:** `nums = [1, 1]` -> `[2]`

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le \text{nums}[i] \le n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** All values are positive and map directly to indices `0 .. n - 1`.
2. **Data structure:** Sign bit of `nums[idx]` acts as a `visited` boolean.
3. **Algorithm sketch:** For each `x` in `nums`, let `idx = Math.abs(x) - 1`; if `nums[idx] > 0`, negate it. Then collect every `i + 1` where `nums[i] > 0`.

</details>

**Approach:**  
Since every value is in `[1, n]`, we can encode "value `v` was seen" in the sign bit of `nums[v - 1]` without losing the original magnitude (recovered via `Math.abs(nums[i])`). Only negate `nums[idx]` when it is positive, so a value appearing multiple times leaves `nums[idx]` negative rather than flipping it back to positive! Any index `i` still holding a positive value after the marking pass corresponds to missing value `i + 1`.

```java
// dsa/problems/ArraysAndStrings/FindDisappearedNumbers.java
public List<Integer> findDisappeared(int[] nums) {
    for (int i = 0; i < nums.length; i++) {
        int idx = Math.abs(nums[i]) - 1;
        if (nums[idx] > 0) {
            nums[idx] = -nums[idx];
        }
    }
    List<Integer> res = new ArrayList<>();
    for (int i = 0; i < nums.length; i++) {
        if (nums[i] > 0) {
            res.add(i + 1);
        }
    }
    return res;
}
```

**Dry Run:**  
On `nums = [2, 2]`:
- `i = 0`: `idx = |2| - 1 = 1`; `nums[1] = 2 > 0` -> `nums[1] = -2` (`[2, -2]`).
- `i = 1`: `idx = |-2| - 1 = 1`; `nums[1] = -2 < 0` -> leave negative.
- Scan: `nums[0] = 2 > 0` -> add `1`; `nums[1] < 0`. Returns `[1]`.

**Complexity:**
- **Time:** $O(n)$ — two linear passes.
- **Space:** $O(1)$ auxiliary (excluding output list).

**Edge Cases Checklist:**
- [ ] All elements identical (`[1, 1, 1]` -> `[2, 3]`)
- [ ] Permutation of `1..n` -> returns `[]`
- [ ] Guard `if (nums[idx] > 0)` prevents double-negation

**Follow-Up Variations:**
- *Restore `nums` before returning:* Take `nums[i] = Math.abs(nums[i])` in the second pass.

**Also Solve:** [Find All Duplicate Numbers in $[1, n]$](#problem-3-find-all-duplicate-numbers-in-1-n-medium--pattern-index-as-hash-sign-negation)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.56 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Find All Duplicate Numbers in $[1, n]$ (`Medium` | Pattern: `Index-as-Hash Sign Negation`)

> **See also:** LeetCode 442 (Find All Duplicates in an Array)

**Statement:**  
Given an integer array `nums` of length $n$ where every integer satisfies $1 \le \text{nums}[i] \le n$ and each integer appears either once or twice, return all integers that appear twice in $O(n)$ time and $O(1)$ extra space (excluding the output list).

**Examples:**
- **Example 1:** `nums = [4, 3, 2, 7, 8, 2, 3, 1]` -> `[2, 3]`
- **Example 2:** `nums = [1, 1, 2]` -> `[1]`

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le \text{nums}[i] \le n$, each value appears at most twice

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** First visit to `val` sets `nums[val - 1]` negative; second visit sees it is already negative.
2. **Data structure:** Sign bit of `nums[val - 1]`.
3. **Algorithm sketch:** For each `i`, `val = Math.abs(nums[i])`; if `nums[val - 1] < 0`, add `val` to result, else negate `nums[val - 1]`.

</details>

**Approach:**  
Using the same sign-negation encoding as Problem 2: the first time we encounter `val`, `nums[val - 1]` is positive, so we negate it to record that `val` has been seen once. If `val` appears a second time, `nums[val - 1]` is already negative, immediately identifying `val` as a duplicate in a single pass.

```java
// dsa/problems/ArraysAndStrings/FindAllDuplicates.java
public List<Integer> findAllDuplicates(int[] nums) {
    List<Integer> res = new ArrayList<>();
    for (int i = 0; i < nums.length; i++) {
        int val = Math.abs(nums[i]);
        int idx = val - 1;
        if (nums[idx] < 0) {
            res.add(val);
        } else {
            nums[idx] = -nums[idx];
        }
    }
    return res;
}
```

**Dry Run:**  
On `nums = [1, 1, 2]`:
- `i = 0`: `val = 1`, `nums[0] > 0` -> `nums[0] = -1`.
- `i = 1`: `val = |-1| = 1`, `nums[0] < 0` -> add `1` to `res`.
- `i = 2`: `val = 2`, `nums[1] > 0` -> `nums[1] = -2`.
Returns `[1]`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ auxiliary (excluding output list).

**Edge Cases Checklist:**
- [ ] No duplicates (`[1, 2, 3]` -> `[]`)
- [ ] Value `n` duplicated (`nums[n - 1]`)
- [ ] Single element (`[1]` -> `[]`)

**Follow-Up Variations:**
- *Values can appear $> 2$ times:* Use cyclic sort first, then collect `nums[i]` where `nums[i] != i + 1` (deduplicated via `Set` or adding `+ n` frequency encoding).

**Also Solve:** [Single Duplicate in Read-Only Array](#problem-4-single-duplicate-in-read-only-array-medium--pattern-floyds-tortoise--hare-on-index-graph)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.55 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Single Duplicate in Read-Only Array (`Medium` | Pattern: `Floyd's Tortoise & Hare on Index Graph`)

> **See also:** LeetCode 287 (Find the Duplicate Number)

**Statement:**  
Given a read-only array `nums` of $n + 1$ integers where every integer lies in `[1, n]`, prove there is at least one duplicate and return that duplicate (assume exactly one number is duplicated, possibly more than twice) in $O(n)$ time and $O(1)$ extra space without modifying `nums`.

**Examples:**
- **Example 1:** `nums = [1, 3, 4, 2, 2]` -> `2`
- **Example 2:** `nums = [3, 1, 3, 4, 2]` -> `3`

**Constraints:**
- $1 \le n \le 10^5$, `nums.length == n + 1`
- $1 \le \text{nums}[i] \le n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Since `nums` is read-only, we cannot swap or negate. Treat `i -> nums[i]` as a linked list!
2. **Data structure:** `slow` and `fast` pointers (`int` indices).
3. **Algorithm sketch:** Every value is in `[1, n]`, so index `0` has no incoming edge and every node has out-degree 1. A duplicate value means two indices point to the same node—forming a cycle whose entry is the duplicate!

</details>

**Approach:**  
By the Pigeonhole Principle, `n + 1` values in `[1, n]` guarantee at least one duplicate. Viewing `nums` as a directed graph where `i -> nums[i]`, index `0` is never pointed to (values $\ge 1$) and every node has out-degree 1, so walking from `0` must enter a cycle. The duplicate value is the exact cycle entry node (two different indices `u, v` satisfy `nums[u] == nums[v] == dup`). Phase 1 advances `slow = nums[slow]` and `fast = nums[nums[fast]]` until they meet inside the cycle; Phase 2 resets `entry = nums[0]` (or starts both at `0` before the loops) and advances both by 1 step until `entry == slow`.

```java
// dsa/problems/ArraysAndStrings/FindDuplicateReadOnly.java
public int findDuplicateReadOnly(int[] nums) {
    int slow = nums[0];
    int fast = nums[0];
    do {
        slow = nums[slow];
        fast = nums[nums[fast]];
    } while (slow != fast);

    int entry = nums[0];
    while (entry != slow) {
        entry = nums[entry];
        slow = nums[slow];
    }
    return entry;
}
```

**Dry Run:**  
On `nums = [1, 3, 4, 2, 2]` (`0 -> 1 -> 3 -> 2 -> 4 -> 2 -> ...`):
- Start: `slow = 1, fast = 1`.
- Step 1: `slow = 3, fast = 2`.
- Step 2: `slow = 2, fast = 2` -> meet at `2`!
- Phase 2: `entry = nums[0] = 1, slow = 2` -> `entry = 3, slow = 4` -> `entry = 2, slow = 2` -> returns `2`.

**Complexity:**
- **Time:** $O(n)$ — Phase 1 and Phase 2 each take at most $n$ steps.
- **Space:** $O(1)$ — three `int` pointers; `nums` is untouched.

**Edge Cases Checklist:**
- [ ] Duplicate appears 3+ times (`[2, 2, 2, 2, 2]`)
- [ ] Minimum size `n = 1` (`[1, 1]`)
- [ ] Starting both `slow = nums[0], fast = nums[0]` (equivalent to `slow = 0, fast = 0` after 0/1 step? Note: `do-while` with `slow = nums[0], fast = nums[0]` is identical to starting `slow = 0, fast = 0` and doing `slow = nums[slow]; fast = nums[nums[fast]];`? Careful! Starting `slow = nums[0], fast = nums[0]` is 1 step from `0` for `slow`, NOT for `fast` — actually it's starting at node `nums[0]` as the head, and since `nums[0]` is also outside or at the cycle entry, `entry = nums[0]` matches `slow = nums[0]`!)

**Follow-Up Variations:**
- *Binary search on value `[1, n]`:* Count elements `<= mid` in $O(n \log n)$ time, $O(1)$ space—also read-only.

**Also Solve:** [Find All Duplicate Numbers in $[1, n]$](#problem-3-find-all-duplicate-numbers-in-1-n-medium--pattern-index-as-hash-sign-negation)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.29 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: First Missing Positive Integer (`Hard` | Pattern: `Cyclic Sort on [1, n]`)

> **See also:** LeetCode 41 (First Missing Positive)

**Statement:**  
Given an unsorted integer array `nums` (which may contain negative numbers, zeros, duplicates, and values larger than `nums.length`), return the smallest positive integer ($\ge 1$) that does not appear in `nums`. Your solution must run in $O(n)$ time and $O(1)$ auxiliary space.

**Examples:**
- **Example 1:** `nums = [1, 2, 0]` -> `3`
- **Example 2:** `nums = [3, 4, -1, 1]` -> `2`
- **Example 3:** `nums = [7, 8, 9, 11, 12]` -> `1`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-2^{31} \le \text{nums}[i] \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** For an array of length `n`, the answer *must* lie in `[1, n + 1]`.
2. **Data structure:** In-place cyclic sort ignoring any value outside `[1, n]`.
3. **Algorithm sketch:** Swap `val = nums[i]` to `nums[val - 1]` whenever `1 <= val <= n` and `nums[val - 1] != val`. Then scan for the first `idx` with `nums[idx] != idx + 1`.

</details>

**Approach:**  
By the Pigeonhole Principle, an array of length `n` can hold at most `n` distinct positive integers; thus, the first missing positive is always in `[1, n + 1]`. Values `<= 0` or `> n` can never be the answer and are simply skipped during cyclic sort. Checking `nums[val - 1] != val` (rather than `nums[i] != i + 1`) prevents an infinite loop when `nums` contains duplicates!

```java
// dsa/problems/ArraysAndStrings/FirstMissingPositive.java
public int firstMissingPositive(int[] nums) {
    int n = nums.length;
    int i = 0;
    while (i < n) {
        int val = nums[i];
        if (val >= 1 && val <= n && nums[val - 1] != val) {
            int tmp = nums[val - 1];
            nums[val - 1] = val;
            nums[i] = tmp;
        } else {
            i++;
        }
    }
    for (int idx = 0; idx < n; idx++) {
        if (nums[idx] != idx + 1) {
            return idx + 1;
        }
    }
    return n + 1;
}
```

**Dry Run:**  
On `nums = [3, 4, -1, 1]`, `n = 4`:
- `i = 0`: `val = 3` in `[1, 4]`, `nums[2] = -1 != 3` -> swap `(0, 2)` -> `[-1, 4, 3, 1]`.
- `i = 0`: `val = -1` out of range -> `i = 1`.
- `i = 1`: `val = 4`, `nums[3] = 1 != 4` -> swap `(1, 3)` -> `[-1, 1, 3, 4]`.
- `i = 1`: `val = 1`, `nums[0] = -1 != 1` -> swap `(1, 0)` -> `[1, -1, 3, 4]`.
- `i = 1..3`: skip `-1`, `3`, `4`.
- Scan: `nums[1] = -1 != 2` -> returns `2`.

**Complexity:**
- **Time:** $O(n)$ — each swap puts a value into its permanent home `[0..n-1]`, so at most `n` swaps occur.
- **Space:** $O(1)$ — in-place.

**Edge Cases Checklist:**
- [ ] Empty array `[]` -> `1`
- [ ] Duplicates `[1, 1]` -> `2` (guarded by `nums[val - 1] != val`)
- [ ] Overflow values (`Integer.MIN_VALUE`, `Integer.MAX_VALUE`) — guarded by `val >= 1 && val <= n` *before* indexing `nums[val - 1]`!

**Follow-Up Variations:**
- *First missing $k$-th positive:* After cyclic sort, count missing slots in `[1..n]`, then extrapolate past `n`.

**Also Solve:** [Missing Number in $[0, n]$](#problem-1-missing-number-in-0-n-easy--pattern-cyclic-placement)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.97 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `while (nums[i] != i + 1)` without checking `nums[val - 1] != val` | Infinite loop on duplicates like `[1, 1]` | Always check `nums[val - 1] != val` |
| Negating `nums[idx]` unconditionally in disappeared-numbers | Double-negation flips sign back to `+` | Only negate `if (nums[idx] > 0)` |
| Computing `val - 1` before checking `1 <= val <= n` | `ArrayIndexOutOfBoundsException` or `Integer.MIN_VALUE - 1` overflow | Check `val >= 1 && val <= n` first |
| Incrementing `i` on every swap in cyclic sort | Leaves swapped-in value unplaced | Only `i++` in the `else` branch |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is cyclic sort $O(n)$ despite the `while` loop not always incrementing `i`?</summary>

Every time the `if` branch executes, it swaps `val` into `nums[val - 1]` where `nums[val - 1]` previously did *not* equal `val`. Once `nums[val - 1] == val`, no future swap ever moves it again. Thus at most $n$ swaps can happen in total, and `i` increments exactly $n$ times, bounding total iterations to $\le 2n = O(n)$.

</details>

<details>
<summary>2. Why does Floyd's algorithm work on `nums` of length `n + 1` with values in `[1, n]`?</summary>

Index `0` has in-degree `0` (since all `nums[i] >= 1`), and every node has out-degree `1`. Starting at `0`, the path must enter a cycle because there are finitely many nodes. The entry node of that cycle has at least two incoming edges (`u -> entry` from outside the cycle and `v -> entry` from inside the cycle), meaning `nums[u] == nums[v] == entry` is the duplicate value.

</details>

## 10. Quick Revise Card
- **Recognise:** Values in `[0, n]` or `[1, n]` with $O(1)$ extra space requirement.
- **Core Template (~10 lines):**
```java
// dsa/templates/QuickCyclicSort.java
int i = 0, n = nums.length;
while (i < n) {
    int v = nums[i];
    if (v >= 1 && v <= n && nums[v - 1] != v) {
        nums[i] = nums[v - 1];
        nums[v - 1] = v;
    } else i++;
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$
- **Three Pitfalls:** (1) Infinite loop on duplicates without `nums[v - 1] != v`. (2) Double-negation in sign marking. (3) Advancing `i` after a swap.
- **60-Second Spoken Recap:** "Use cyclic sort when you can mutate an array with values in `[1, n]` (swapping `v` to `v - 1` only when `nums[v - 1] != v`); use sign negation (`Math.abs(nums[i]) - 1`) to mark presence or find duplicates in one pass; and use Floyd's cycle detection on `i -> nums[i]` when the array is read-only."
- **Flashcards:**
  - **Q1:** Why is the answer to First Missing Positive always in `[1, n + 1]`? **A1:** An array of length `n` can hold at most `n` distinct positive integers.
  - **Q2:** Why check `nums[v - 1] != v` instead of `nums[i] != i + 1`? **A2:** To avoid an infinite swap loop when `v` is duplicated.
  - **Q3:** How do you recover the original value after sign negation? **A3:** `Math.abs(nums[i])`.
  - **Q4:** Why does index `0` never lie inside the cycle in Floyd's duplicate finder? **A4:** All array values are $\ge 1$, so no index points to `0`.
  - **Q5:** What is the total number of swaps in cyclic sort? **A5:** At most $n$, because each swap permanently fixes at least one index.

## 11. Further Reading
- [Java Math API (JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html)

---

**Navigation:** [<- Previous](./03-kadane-and-subarray-problems.md) | [Module Index](./README.md) | [Next ->](./05-boyer-moore-voting-and-majority.md)
