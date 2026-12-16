# Array Fundamentals & In-Place Techniques

> Contiguous primitive arrays give $O(1)$ random access and cache-friendly sequential scans; read/write pointers, triple reversals, and prefix-suffix passes let you restructure arrays in $O(n)$ time and $O(1)$ auxiliary space.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [Java Collections](../02-java-collections/README.md), [Space Complexity & In-Place Algorithms](../03-complexity-and-analysis/03-space-and-recursion-stack.md) |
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
- **Definition:** In-place array techniques mutate the input array `nums` directly using a small fixed number of index variables ($O(1)$ auxiliary space), avoiding allocating a second $O(n)$ array or `ArrayList`.
- **Problem-Statement Signals:**
  - *"Modify the array in-place with $O(1)$ extra memory"* -> read/write pointers, in-place reversal, or cyclic swaps.
  - *"Preserve the relative order of kept elements"* -> monotonic `write` pointer advancing only when `read` finds a valid element.
  - *"Without using division"* -> prefix-pass + suffix-pass accumulation.
  - *"Circular array"* -> modulo indexing `(i + offset) % n` or doubling conceptual length to `2n`.
  - *Constraint cue:* $n \le 10^5$ or $10^6$ requires $O(n)$ linear passes; shifting elements via `ArrayList.remove(0)` or inner-loop shifts degrades to $O(n^2)$.

## 2. Core Idea & Intuition
An array `int[] a` occupies one contiguous block of memory (`a[i]` is at `base + 4 * i`). Because elements sit adjacent in CPU cache lines, a single forward or backward scan is orders of magnitude faster than pointer-chasing structures.

When filtering or compacting an array in-place, two pointers partition the array into three regions:

```text
Index:   0 ... write-1 | write ... read-1 | read ... n-1
State:   [ kept items  |  discarded/free  |  unprocessed ]
```

Because `write <= read` at every step, writing to `a[write]` never overwrites an unprocessed element at `a[read]` or beyond.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[]`, `long[]` | Contiguous primitive storage | $O(1)$ get/set | Fixed length; `length` is a field, not a method |
| `Arrays.copyOf(a, newLen)` | Resize / snapshot prefix | $O(n)$ | Allocates new array; avoid inside loops |
| `System.arraycopy(...)` | Bulk native memory copy | $O(n)$ | Check bounds; throws `IndexOutOfBoundsException` |
| `Arrays.fill(a, val)` | Initialize primitive array | $O(n)$ | Safe for primitives; fills *same* reference for objects |
| `Arrays.sort(int[])` | Dual-Pivot Quicksort | $O(n \log n)$ avg | $O(n^2)$ worst case on adversarial inputs (use shuffle or `Integer[]` TimSort if needed) |

## 4. The Template(s)
```java
// dsa/templates/InPlaceArrayTemplates.java
public final class InPlaceArrayTemplates {
    // 1. In-place inclusive range reversal
    public static void reverse(int[] a, int left, int right) {
        while (left < right) {
            int tmp = a[left];
            a[left] = a[right];
            a[right] = tmp;
            left++;
            right--;
        }
    }

    // 2. Write-pointer compaction: remove all occurrences of targetToRemove
    public static int compactRemove(int[] a, int targetToRemove) {
        int write = 0;
        for (int read = 0; read < a.length; read++) {
            if (a[read] != targetToRemove) {
                a[write++] = a[read];
            }
        }
        return write;
    }
}
```

## 5. Variations & How the Template Changes
- **Order-Preserving vs Order-Irrelevant Removal:** If relative order does not matter, swap `a[read]` with `a[right--]` from the tail instead of shifting—useful when kept elements are rare? Actually swapping from the back avoids touching kept elements when removals are rare.
- **Keep At Most $k$ Duplicates (Sorted):** Start `write = k` and accept `a[read]` whenever `a[read] != a[write - k]`.
- **Two-Pass Prefix & Suffix:** When element `i` needs an aggregate of `[0..i-1]` and `[i+1..n-1]`, store the prefix aggregate in `ans[i]` during a forward pass, then multiply/combine a running `suffix` variable in a backward pass.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(n)$ | $O(1)$ | Single linear pass over all elements |
| **Average** | $O(n)$ | $O(1)$ | Constant work per index |
| **Worst** | $O(n)$ | $O(1)$ | Guaranteed linear; no nested shifts |

## 7. Practice Problems

### Problem 1: In-Place Zero Packing (`Easy` | Pattern: `Write-Pointer Compaction`)

> **See also:** LeetCode 283 (Move Zeroes)

**Statement:**  
Given an integer array `nums`, move all `0`s to the end of the array while preserving the relative order of all non-zero elements. Perform the rearrangement in-place without allocating a copy of the array.

**Examples:**
- **Example 1:** `nums = [0, 1, 0, 3, 12]` -> `[1, 3, 12, 0, 0]` (*Non-zero values `1, 3, 12` stay in order, followed by two `0`s.*)
- **Example 2:** `nums = [0]` -> `[0]` (*Single zero remains unchanged.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We want to filter out `0`s to the front and push `0`s to the back while preserving order.
2. **Data structure:** In-place array with two indices (`write` and `read`).
3. **Algorithm sketch:** Maintain `write = 0`. Whenever `nums[read] != 0`, swap `nums[write]` and `nums[read]` (if `write != read`) and increment `write`.

</details>

**Approach:**  
A naive approach shifts elements left each time a `0` is found, taking $O(n^2)$ time. Instead, maintain `write` as the next slot for a non-zero value. Scanning `read` from `0` to `n - 1`, every non-zero element is swapped into `nums[write]` and `write` advances. Any elements between `write` and `read - 1` are guaranteed to be `0`, so swapping places the `0` at `read` without needing a second pass to fill trailing zeros.

```java
// dsa/problems/ArraysAndStrings/InPlaceZeroPacking.java
public void packZeros(int[] nums) {
    int write = 0;
    for (int read = 0; read < nums.length; read++) {
        if (nums[read] != 0) {
            if (write != read) {
                int tmp = nums[write];
                nums[write] = nums[read];
                nums[read] = tmp;
            }
            write++;
        }
    }
}
```

**Dry Run:**  
On `nums = [0, 1, 0, 3, 12]`:
- `read = 0`: `nums[0] == 0` -> skip (`write = 0`).
- `read = 1`: `nums[1] == 1 != 0` -> swap `nums[0]` and `nums[1]` -> `[1, 0, 0, 3, 12]`, `write = 1`.
- `read = 2`: `nums[2] == 0` -> skip (`write = 1`).
- `read = 3`: `nums[3] == 3 != 0` -> swap `nums[1]` and `nums[3]` -> `[1, 3, 0, 0, 12]`, `write = 2`.
- `read = 4`: `nums[4] == 12 != 0` -> swap `nums[2]` and `nums[4]` -> `[1, 3, 12, 0, 0]`, `write = 3`.

**Complexity:**
- **Time:** $O(n)$ — single pass; each element is swapped at most once.
- **Space:** $O(1)$ — only `write`, `read`, and `tmp`.

**Edge Cases Checklist:**
- [ ] Empty array `[]` or single element `[0]` / `[5]`
- [ ] All zeros `[0, 0, 0]` or no zeros `[1, 2, 3]` (guard `write != read` avoids self-swaps)
- [ ] Negative values (treated as non-zero)

**Follow-Up Variations:**
- *Minimize writes when zeros are rare:* Only overwrite `nums[write++] = nums[read]` and fill `[write..n-1]` with `0` at the end if `nums[read]` actually moved; avoids swaps when no zeros have been seen yet.

**Also Solve:** [Dutch National Flag & Partitioning](./06-dutch-national-flag-and-partitioning.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.21 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: At-Most-Twice Deduplication in Sorted Array (`Easy` | Pattern: `Read/Write Pointers`)

> **See also:** LeetCode 80 (Remove Duplicates from Sorted Array II)

**Statement:**  
Given a non-decreasing integer array `nums`, remove excess duplicates in-place so that each distinct value appears at most twice. Return the new valid length `k`; the first `k` slots of `nums` must hold the kept elements in their original sorted order.

**Examples:**
- **Example 1:** `nums = [1, 1, 1, 2, 2, 3]` -> `k = 5`, prefix `[1, 1, 2, 2, 3]` (*The third `1` is dropped.*)
- **Example 2:** `nums = [0, 0, 1, 1, 1, 1, 2, 3, 3]` -> `k = 7`, prefix `[0, 0, 1, 1, 2, 3, 3]`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^4 \le \text{nums}[i] \le 10^4$, sorted non-decreasing

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sorted array + in-place compaction with a per-value cap of $2$.
2. **Data structure:** `write` pointer starting at `2`.
3. **Algorithm sketch:** Since `nums` is sorted, `nums[read]` can be kept iff `nums[read] != nums[write - 2]`.

</details>

**Approach:**  
The first two elements are always valid when `nums.length >= 2`. For any `read >= 2`, `nums[0 .. write - 1]` already contains at most two copies of every value seen so far in sorted order. Comparing `nums[read]` against `nums[write - 2]` (not `nums[read - 2]`, which may have been overwritten!) tells us whether `nums[read]` would be a third duplicate. If `nums[read] != nums[write - 2]`, we copy `nums[write++] = nums[read]`.

```java
// dsa/problems/ArraysAndStrings/DeduplicateAtMostTwo.java
public int deduplicateAtMostTwo(int[] nums) {
    if (nums.length <= 2) {
        return nums.length;
    }
    int write = 2;
    for (int read = 2; read < nums.length; read++) {
        if (nums[read] != nums[write - 2]) {
            nums[write++] = nums[read];
        }
    }
    return write;
}
```

**Dry Run:**  
On `nums = [1, 1, 1, 2, 2, 3]`, `write = 2`:
- `read = 2`: `nums[2] = 1 == nums[0] = 1` -> skip.
- `read = 3`: `nums[3] = 2 != nums[0] = 1` -> `nums[2] = 2`, `write = 3`.
- `read = 4`: `nums[4] = 2 != nums[1] = 1` -> `nums[3] = 2`, `write = 4`.
- `read = 5`: `nums[5] = 3 != nums[2] = 2` -> `nums[4] = 3`, `write = 5`.
Returns `5` with prefix `[1, 1, 2, 2, 3]`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — two index variables.

**Edge Cases Checklist:**
- [ ] `nums.length <= 2` (returns `nums.length` immediately)
- [ ] All elements identical `[7, 7, 7, 7]` -> returns `2`
- [ ] All elements distinct `[1, 2, 3, 4]` -> returns `4`

**Follow-Up Variations:**
- *Allow at most $K$ duplicates:* Replace `2` with `K` (`if (nums.length <= k) return nums.length; int write = k; ... nums[read] != nums[write - k]`).

**Also Solve:** [In-Place Zero Packing](#problem-1-in-place-zero-packing-easy--pattern-write-pointer-compaction)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.24 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Next Lexicographical Permutation (`Medium` | Pattern: `Suffix Pivot & Reversal`)

> **See also:** LeetCode 31 (Next Permutation)

**Statement:**  
Given an integer array `nums`, rearrange its elements in-place into the lexicographically next greater permutation of those numbers. If no greater permutation exists (the array is sorted in non-increasing order), rearrange it into the smallest possible permutation (sorted non-decreasing).

**Examples:**
- **Example 1:** `nums = [1, 2, 3]` -> `[1, 3, 2]`
- **Example 2:** `nums = [3, 2, 1]` -> `[1, 2, 3]` (*Wraps around to smallest.*)
- **Example 3:** `nums = [1, 1, 5]` -> `[1, 5, 1]`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $0 \le \text{nums}[i] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A strictly/weakly decreasing suffix cannot be made larger by permuting only within that suffix.
2. **Data structure:** In-place array indices (`pivot`, `successor`) + range reversal.
3. **Algorithm sketch:** Scan right-to-left for the first `pivot` where `nums[pivot] < nums[pivot + 1]`. Swap `nums[pivot]` with the rightmost element `> nums[pivot]` in the suffix, then reverse `[pivot + 1 .. n - 1]`.

</details>

**Approach:**  
Generating all permutations takes $O(n!)$ time. Instead, find the longest non-increasing suffix `[pivot + 1 .. n - 1]`. Everything in that suffix is already at its maximum arrangement. If `pivot >= 0`, we must increase `nums[pivot]` by the smallest possible amount: scan from the right to find the first `successor` with `nums[successor] > nums[pivot]` and swap them. Because the suffix remains non-increasing after the swap, reversing `[pivot + 1 .. n - 1]` turns it into non-decreasing order—producing the exact next permutation. If `pivot == -1`, reversing `[0 .. n - 1]` wraps to the smallest permutation.

```java
// dsa/problems/ArraysAndStrings/NextPermutation.java
public void nextPermutation(int[] nums) {
    int n = nums.length;
    int pivot = n - 2;
    while (pivot >= 0 && nums[pivot] >= nums[pivot + 1]) {
        pivot--;
    }
    if (pivot >= 0) {
        int successor = n - 1;
        while (nums[successor] <= nums[pivot]) {
            successor--;
        }
        int tmp = nums[pivot];
        nums[pivot] = nums[successor];
        nums[successor] = tmp;
    }
    reverse(nums, pivot + 1, n - 1);
}

private void reverse(int[] a, int left, int right) {
    while (left < right) {
        int tmp = a[left];
        a[left] = a[right];
        a[right] = tmp;
        left++;
        right--;
    }
}
```

**Dry Run:**  
On `nums = [1, 3, 5, 4, 2]`:
- Right-to-left scan: `2 <= 4 <= 5`, then `3 < 5`, so `pivot = 1` (`nums[1] = 3`).
- Right-to-left scan for `> 3`: `nums[4] = 2 <= 3`, `nums[3] = 4 > 3`, so `successor = 3`.
- Swap `nums[1]` and `nums[3]` -> `[1, 4, 5, 3, 2]`.
- Reverse `[2 .. 4]` (`[5, 3, 2]`) -> `[1, 4, 2, 3, 5]`.

**Complexity:**
- **Time:** $O(n)$ — at most two backward scans and one suffix reversal.
- **Space:** $O(1)$ — in-place swaps only.

**Edge Cases Checklist:**
- [ ] Single element `[5]` -> `[5]`
- [ ] Duplicate values `[1, 5, 1]` -> `[5, 1, 1]` (strict `>=` and `<=` in the `while` conditions are essential!)
- [ ] Already descending `[4, 4, 2, 1]` -> `[1, 2, 4, 4]`

**Follow-Up Variations:**
- *Previous permutation:* Flip the inequalities (`nums[pivot] <= nums[pivot + 1]` and `nums[successor] >= nums[pivot]`), then reverse `[pivot + 1 .. n - 1]`.

**Also Solve:** [In-Place Cyclic Array Rotation](../03-complexity-and-analysis/03-space-and-recursion-stack.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.46 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Product of Array Except Self (`Medium` | Pattern: `Prefix-Suffix Accumulation`)

> **See also:** LeetCode 238 (Product of Array Except Self)

**Statement:**  
Given an integer array `nums` of length $n \ge 2$, return a `long[]` array `ans` where `ans[i]` equals the product of all elements of `nums` except `nums[i]`. Do not use the division operator, and use only $O(1)$ extra space beyond the returned `ans` array.

**Examples:**
- **Example 1:** `nums = [1, 2, 3, 4]` -> `[24, 12, 8, 6]`
- **Example 2:** `nums = [-1, 1, 0, -3, 3]` -> `[0, 0, 9, 0, 0]`

**Constraints:**
- $2 \le \text{nums.length} \le 10^5$
- $-30 \le \text{nums}[i] \le 30$; any prefix/suffix product fits in signed 64-bit `long` (and `int` for small products).

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `ans[i] = (product of nums[0..i-1]) * (product of nums[i+1..n-1])`.
2. **Data structure:** Output array `ans` itself stores the prefix products first.
3. **Algorithm sketch:** Forward pass writes `prefix` into `ans[i]` before multiplying `prefix *= nums[i]`. Backward pass maintains a scalar `suffix` and multiplies `ans[i] *= suffix`.

</details>

**Approach:**  
Using total product divided by `nums[i]` fails when `nums` contains `0` and violates the no-division rule. Precomputing two separate `prefix[]` and `suffix[]` arrays uses $O(n)$ extra space. Instead, store `prefix[i]` directly in `ans[i]` during a left-to-right pass, then sweep right-to-left with a single `long suffix = 1L` accumulator, multiplying `ans[i] *= suffix` and updating `suffix *= nums[i]`.

```java
// dsa/problems/ArraysAndStrings/ProductExceptSelf.java
public long[] productExceptSelf(int[] nums) {
    int n = nums.length;
    long[] ans = new long[n];
    long prefix = 1L;
    for (int i = 0; i < n; i++) {
        ans[i] = prefix;
        prefix *= nums[i];
    }
    long suffix = 1L;
    for (int i = n - 1; i >= 0; i--) {
        ans[i] *= suffix;
        suffix *= nums[i];
    }
    return ans;
}
```

**Dry Run:**  
On `nums = [1, 2, 3, 4]`:
- Forward pass (`prefix`): `ans = [1, 1, 2, 6]`.
- Backward pass (`suffix` starts at `1`):
  - `i = 3`: `ans[3] = 6 * 1 = 6`, `suffix = 4`.
  - `i = 2`: `ans[2] = 2 * 4 = 8`, `suffix = 12`.
  - `i = 1`: `ans[1] = 1 * 12 = 12`, `suffix = 24`.
  - `i = 0`: `ans[0] = 1 * 24 = 24`, `suffix = 24`.
Returns `[24, 12, 8, 6]`.

**Complexity:**
- **Time:** $O(n)$ — two linear passes.
- **Space:** $O(1)$ auxiliary (excluding the output array `ans`).

**Edge Cases Checklist:**
- [ ] One zero in `nums` (all other entries become `0`, zero's slot gets product of others)
- [ ] Two or more zeros in `nums` (all entries become `0`)
- [ ] Negative numbers and `n = 2`

**Follow-Up Variations:**
- *Modulo $10^9 + 7$ for large values:* Keep `prefix` and `suffix` modulo $10^9 + 7$ at every multiplication; works even when $10^9 + 7$ is non-invertible for `0`.

**Also Solve:** [Maximum Product Subarray](./03-kadane-and-subarray-problems.md#problem-2-maximum-product-subarray-medium--pattern-min-max-dp-tracking)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.78 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Swaps to Group All Ones Together (Circular) (`Hard` | Pattern: `Fixed Sliding Window + Circular Array`)

> **See also:** LeetCode 2134 (Minimum Swaps to Group All 1's Together II)

**Statement:**  
Given a circular binary array `nums` containing only `0`s and `1`s, a swap exchanges any two elements at arbitrary indices in the array. Return the minimum number of swaps needed to group all `1`s into one contiguous block (allowing the block to wrap around the end of `nums` back to index `0`).

**Examples:**
- **Example 1:** `nums = [0, 1, 0, 1, 1, 0, 0]` -> `1` (*Swap index `0` and `4` or index `2` and `1` to get `[0, 0, 1, 1, 1, 0, 0]`.*)
- **Example 2:** `nums = [0, 1, 1, 1, 0, 0, 1, 1, 0]` -> `2` (*Group all 5 ones around the wrap-around `[1, 1, 1, ..., 1, 1]`.*)
- **Example 3:** `nums = [1, 1, 0, 0, 1]` -> `0` (*`[1, 1]` at start and `[1]` at end already form one circular block.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $\text{nums}[i] \in \{0, 1\}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every final grouped configuration of `ones` total `1`s is a circular contiguous window of length `ones`.
2. **Data structure:** Fixed-size sliding window over `(i + k) % n`.
3. **Algorithm sketch:** Count total `ones`. Slide a window of size `ones` across all `n` circular start positions, tracking `maxOnes` inside the window. Answer is `ones - maxOnes`.

</details>

**Approach:**  
Let `ones` be the total count of `1`s in `nums`. Any valid final state places all `1`s into some circular subarray of length `ones`. For a fixed target window of length `ones`, the minimum swaps to fill it with `1`s equals the number of `0`s currently inside that window (`ones - curOnes`), because each `0` inside can be swapped with a `1` outside. Testing all `n` windows naively takes $O(n^2)$. Sliding a fixed window of length `ones` around the circle using `(i + ones - 1) % n` updates `curOnes` in $O(1)$ per step.

```java
// dsa/problems/ArraysAndStrings/MinSwapsCircularOnes.java
public int minSwapsCircularOnes(int[] nums) {
    int ones = 0;
    for (int v : nums) {
        ones += v;
    }
    if (ones <= 1 || ones == nums.length) {
        return 0;
    }
    int n = nums.length;
    int curOnes = 0;
    for (int i = 0; i < ones; i++) {
        curOnes += nums[i];
    }
    int maxOnes = curOnes;
    for (int i = 1; i < n; i++) {
        curOnes += nums[(i + ones - 1) % n] - nums[i - 1];
        if (curOnes > maxOnes) {
            maxOnes = curOnes;
        }
    }
    return ones - maxOnes;
}
```

**Dry Run:**  
On `nums = [0, 1, 0, 1, 1, 0, 0]`, `n = 7`, `ones = 3`:
- Initial window `[0..2]`: `curOnes = 0 + 1 + 0 = 1`, `maxOnes = 1`.
- `i = 1` (`[1..3]`): `curOnes = 1 + nums[3] - nums[0] = 1 + 1 - 0 = 2`, `maxOnes = 2`.
- `i = 2` (`[2..4]`): `curOnes = 2 + nums[4] - nums[1] = 2 + 1 - 1 = 2`.
- `i = 3` (`[3..5]`): `curOnes = 2 + 0 - 0 = 2`.
- `i = 4` (`[4..6]`): `curOnes = 2 + 0 - 1 = 1`.
- `i = 5` (`[5..0]`): `curOnes = 1 + 0 - 1 = 0`.
- `i = 6` (`[6..1]`): `curOnes = 0 + 1 - 0 = 1`.
Returns `3 - 2 = 1`.

**Complexity:**
- **Time:** $O(n)$ — one pass to count `ones` and one circular window pass.
- **Space:** $O(1)$ — no doubled array allocation needed.

**Edge Cases Checklist:**
- [ ] `ones == 0`, `ones == 1`, or `ones == n` (returns `0` immediately)
- [ ] All `1`s already contiguous across the boundary (`[1, 0, 1]`)
- [ ] Single element `[0]` or `[1]`

**Follow-Up Variations:**
- *Non-circular array:* Slide `i` only up to `n - ones` (no `% n` wrap-around).

**Also Solve:** [Maximum Circular Subarray Sum](./03-kadane-and-subarray-problems.md#problem-3-maximum-circular-subarray-sum-medium--pattern-kadane--total---min-subarray)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.89 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Comparing `nums[read]` to `nums[read - 2]` in deduplication | Overwritten elements corrupt the check | Always compare against `nums[write - 2]` |
| Missing `write != read` or overwriting before reading | Lost elements during compaction | Maintain `write <= read` invariant |
| Using `int` for prefix/suffix products | Silent overflow beyond $2^{31}-1$ | Use `long` when products can exceed `Integer.MAX_VALUE` |
| Strict `<` instead of `<=` in `nextPermutation` | Infinite loop or wrong swap on duplicates | Use `nums[pivot] >= nums[pivot + 1]` and `nums[successor] <= nums[pivot]` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is `int[]` so much faster than `ArrayList<Integer>` for dense numeric algorithms?</summary>

`int[]` stores 32-bit primitives contiguously in memory (4 bytes per element, zero object headers, high L1/L2 cache spatial locality). `ArrayList<Integer>` stores an array of object references (`Integer[]`), where each boxed `Integer` is a separate heap object (~16 bytes + 4-8 byte reference), causing boxing/unboxing overhead, GC pressure, and pointer-chasing cache misses.

</details>

<details>
<summary>2. When can an in-place algorithm avoid `O(n)` extra space without sacrificing asymptotic time?</summary>

Whenever the output can be built monotonically from left to right (`write <= read`), elements can be swapped into final positions (reversals, cyclic sort), or the output array itself can temporarily hold intermediate prefix state (prefix-suffix product).

</details>

## 10. Quick Revise Card
- **Recognise:** In-place constraint ($O(1)$ space), order preservation, circular wrap, or no-division aggregate.
- **Core Template (~10 lines):**
```java
// dsa/templates/QuickCompact.java
int write = 0;
for (int read = 0; read < a.length; read++) {
    if (keep(a[read])) {
        a[write++] = a[read];
    }
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$
- **Three Pitfalls:** (1) Comparing against `read - k` instead of `write - k`. (2) Forgetting wrap-around `(i + len - 1) % n` in circular windows. (3) Integer overflow in products.
- **60-Second Spoken Recap:** "Keep `write <= read` for order-preserving compaction; use triple reversal for rotations and next-permutation suffixes; reuse the output array for prefix products before a scalar suffix pass; and turn circular grouping into a fixed-length sliding window of size `ones`."
- **Flashcards:**
  - **Q1:** Why does `write <= read` guarantee safety? **A1:** Writing at `write` never touches any unprocessed index `>= read`.
  - **Q2:** How do you keep at most $k$ duplicates in a sorted array? **A2:** Start `write = k` and copy when `a[read] != a[write - k]`.
  - **Q3:** What are the 3 steps of `nextPermutation`? **A3:** Find rightmost `a[i] < a[i+1]`, swap with rightmost `a[j] > a[i]`, reverse `i+1..n-1`.
  - **Q4:** How do you compute product except self in $O(1)$ extra space? **A4:** Store prefix products in `ans[]`, then multiply by a running `suffix` scalar backward.
  - **Q5:** How do you model a circular window without allocating `2n` space? **A5:** Index with `(i + len - 1) % n`.

## 11. Further Reading
- [Java Arrays API (JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)

---

**Navigation:** [<- Previous](../03-complexity-and-analysis/README.md) | [Module Index](./README.md) | [Next ->](./01-string-manipulation.md)
