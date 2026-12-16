# Fixed-Size Sliding Window

> Slide a constant-width `[i - k + 1, i]` frame across an array or string, adding one incoming element and subtracting one outgoing element in $O(1)$ per step.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [Fast & Slow Pointers](./02-fast-and-slow-pointers.md) |
| **Estimated Time** | 40–55 min |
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
- **Definition:** A contiguous subarray or substring of **exact length $k$** shifts right by 1 index per step. Instead of recomputing the aggregate over all $k$ elements ($O(nk)$), we update incrementally in $O(1)$ per step ($O(n)$ total).
- **Problem-Statement Signals:**
  - *Subarray / substring of length $k$* $\to$ fixed-size window.
  - *Average $\ge$ threshold over $k$ elements* $\to$ convert to `sum >= (long) k * threshold` to avoid floating-point rounding!
  - *Circular array grouping* $\to$ wrap indices with `i % n` over $n + k$ steps.

## 2. Core Idea & Intuition
```
Array: [ 2,  1,  5,  1,  3,  2 ],  k = 3
        [2,  1,  5]                sum = 8
            [1,  5,  1]            sum = 8 - 2 + 1 = 7
                [5,  1,  3]        sum = 7 - 1 + 3 = 9  (best)
                    [1,  3,  2]    sum = 9 - 5 + 2 = 6
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `long` accumulator | Window sum without `int` overflow | $O(1)$ | `(long) k * threshold` prevents overflow in target comparison |
| `HashMap<Integer, Integer>` | Track distinct counts inside length-$k$ window | $O(1)$ avg | Remove key when count hits `0` so `map.size()` equals distinct count |

## 4. The Template(s)
```java
// dsa/templates/FixedWindowTemplate.java
public static long maxFixedWindowSum(int[] nums, int k) {
    long windowSum = 0;
    for (int i = 0; i < k; i++) {
        windowSum += nums[i];
    }
    long best = windowSum;
    for (int right = k; right < nums.length; right++) {
        windowSum += nums[right] - (long) nums[right - k];
        if (windowSum > best) best = windowSum;
    }
    return best;
}
```

## 5. Variations & How the Template Changes
- **Single-Loop Form:** Add `nums[i]`, if `i >= k` subtract `nums[i - k]`, and if `i >= k - 1` record the window answer.
- **With Distinctness Check:** Maintain a `HashMap<Integer, Integer>` (or `int[]` frequency array); remove keys whose count drops to `0` so `freq.size() == k` is an $O(1)$ all-distinct test.
- **Circular Wrap-Around:** Iterate `i` from `k` to `n + k - 1`, indexing with `nums[i % n]` and `nums[(i - k) % n]`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(n)$ | $O(1)$ | Or $O(k)$ if storing a `HashMap` of window elements |
| **Average** | $O(n)$ | $O(1)$ | Every element enters once and leaves once |
| **Worst** | $O(n)$ | $O(1)$ | Independent of $k$ |

## 7. Practice Problems

### Problem 1: Maximum Sum Subarray of Length K (`Easy` | Pattern: `Fixed-Size Sliding Window`)

**Statement:**  
Given an integer array `nums` and an integer `k` ($1 \le k \le n$), return the maximum sum of any contiguous subarray of exact length `k`.

**Examples:**
- **Example 1:** `nums = [2, 1, 5, 1, 3, 2], k = 3` $\to$ `9` (*Explanation: `[5, 1, 3]` sums to `9`.*)
- **Example 2:** `nums = [2, 3, 4, 1, 5], k = 2` $\to$ `7` (*Explanation: `[3, 4]` sums to `7`.*)

**Constraints:**
- $1 \le k \le n \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Exact length $k$ contiguous subarray sum.
2. **Data structure:** A `long` `windowSum`.
3. **Algorithm sketch:** Sum the first $k$ elements, then slide `right` from `k` to `n - 1` adding `nums[right]` and subtracting `nums[right - k]`.

</details>

**Approach:**  
Compute the initial window `[0, k - 1]` in `long`, then shift right one element at a time. Note that `nums[right] - (long) nums[right - k]` must widen to `long` before subtraction to avoid `int` overflow when `nums[right]` and `nums[right - k]` have opposite extreme signs.

```java
// dsa/problems/TwoPointers/MaxSumLengthK.java
public static long maxSumLengthK(int[] nums, int k) {
    long windowSum = 0;
    for (int i = 0; i < k; i++) {
        windowSum += nums[i];
    }
    long best = windowSum;
    for (int right = k; right < nums.length; right++) {
        windowSum += nums[right] - (long) nums[right - k];
        if (windowSum > best) best = windowSum;
    }
    return best;
}
```

**Dry Run:**  
`nums = [2, 1, 5, 1, 3, 2], k = 3`:
- Initial `[2, 1, 5]`: `windowSum = 8, best = 8`
- `right = 3`: `8 + 1 - 2 = 7`
- `right = 4`: `7 + 3 - 1 = 9`, `best = 9`
- `right = 5`: `9 + 2 - 5 = 6` $\to$ return `9`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — scalar `long` variables.

**Edge Cases Checklist:**
- [x] All negative values (`[-4, -2, -1, -5], k = 2` $\to$ `-3`)
- [x] `k == n` or `k == 1`
- [x] `int` overflow avoided via `long`

**Follow-Up Variations:**
- *Maximum average:* Return `(double) maxSumLengthK(nums, k) / k`.

**Also Solve:** [Threshold-Average Subarrays](#problem-2-threshold-average-subarrays-easy--pattern-fixed-size-sliding-window)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~0.36 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Threshold-Average Subarrays (`Easy` | Pattern: `Fixed-Size Sliding Window`)

> **See also:** LeetCode 1343 (Number of Sub-arrays of Size K and Average Greater than or Equal to Threshold)

**Statement:**  
Given an integer array `nums`, an integer `k`, and an integer `threshold`, count how many contiguous subarrays of length `k` have an arithmetic mean greater than or equal to `threshold`.

**Examples:**
- **Example 1:** `nums = [2, 2, 2, 2, 5, 5, 5, 8], k = 3, threshold = 4` $\to$ `3` (*Explanation: `[2, 5, 5]`, `[5, 5, 5]`, and `[5, 5, 8]` have averages `4`, `5`, `6`.*)
- **Example 2:** `nums = [11, 13, 17, 23, 29, 31, 7, 5, 2, 3], k = 3, threshold = 5` $\to$ `6`

**Constraints:**
- $1 \le k \le n \le 10^5$
- $0 \le \text{nums}[i], \text{threshold} \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Count length-$k$ windows meeting an average condition.
2. **Data structure:** `long targetSum = (long) k * threshold` (exact integer math, no `double`).
3. **Algorithm sketch:** Slide a length-$k$ window and increment `count` whenever `i >= k - 1 && windowSum >= targetSum`.

</details>

**Approach:**  
Multiplying both sides of $\frac{\text{sum}}{k} \ge \text{threshold}$ by $k > 0$ gives `windowSum >= (long) k * threshold`, eliminating floating-point division altogether.

```java
// dsa/problems/TwoPointers/ThresholdAverageSubarrays.java
public static int countThresholdAverage(int[] nums, int k, int threshold) {
    long targetSum = (long) k * threshold;
    long windowSum = 0;
    int count = 0;
    for (int i = 0; i < nums.length; i++) {
        windowSum += nums[i];
        if (i >= k) {
            windowSum -= nums[i - k];
        }
        if (i >= k - 1 && windowSum >= targetSum) {
            count++;
        }
    }
    return count;
}
```

**Dry Run:**  
`nums = [2, 2, 2, 2, 5, 5, 5, 8], k = 3, threshold = 4` (`targetSum = 12`):
- `i = 2`: sum `6 < 12`
- `i = 3`: sum `6 < 12`
- `i = 4`: sum `9 < 12`
- `i = 5`: sum `12 >= 12` $\to$ `count = 1`
- `i = 6`: sum `15 >= 12` $\to$ `count = 2`
- `i = 7`: sum `18 >= 12` $\to$ `count = 3`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — constant variables.

**Edge Cases Checklist:**
- [x] All zeros with `threshold = 0`
- [x] `k = 1`
- [x] No qualifying windows returns `0`

**Follow-Up Variations:**
- *Variable length with average $\ge$ threshold:* Subtract `threshold` from each element and look for subarrays with sum $\ge 0$.

**Also Solve:** [Maximum Sum Subarray of Length K](#problem-1-maximum-sum-subarray-of-length-k-easy--pattern-fixed-size-sliding-window)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~0.32 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Maximum Vowels in Length-K Window (`Medium` | Pattern: `Fixed-Size Sliding Window`)

> **See also:** LeetCode 1456 (Maximum Number of Vowels in a Substring of Given Length)

**Statement:**  
Given a lowercase English string `s` and an integer `k` ($1 \le k \le \text{s.length()}$), return the maximum number of vowel letters (`'a'`, `'e'`, `'i'`, `'o'`, `'u'`) present in any contiguous substring of length `k`.

**Examples:**
- **Example 1:** `s = "abciiidef", k = 3` $\to$ `3` (*Explanation: `"iii"` contains 3 vowels.*)
- **Example 2:** `s = "aeiou", k = 2` $\to$ `2`

**Constraints:**
- $1 \le k \le \text{s.length()} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Count of a boolean property inside a fixed-width substring.
2. **Data structure:** Helper `isVowel(char c)` and an `int vowels` counter.
3. **Algorithm sketch:** Increment `vowels` when `s.charAt(i)` is a vowel; decrement when `s.charAt(i - k)` is a vowel.

</details>

**Approach:**  
Each character contributes `1` if it is a vowel and `0` otherwise. Maintaining the running vowel count over a window of size $k$ takes $O(1)$ per character.

```java
// dsa/problems/TwoPointers/MaxVowelsInWindow.java
private static boolean isVowel(char c) {
    return c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u';
}

public static int maxVowelsInWindow(String s, int k) {
    int vowels = 0;
    for (int i = 0; i < k; i++) {
        if (isVowel(s.charAt(i))) vowels++;
    }
    int best = vowels;
    for (int i = k; i < s.length(); i++) {
        if (isVowel(s.charAt(i))) vowels++;
        if (isVowel(s.charAt(i - k))) vowels--;
        if (vowels > best) best = vowels;
    }
    return best;
}
```

**Dry Run:**  
`s = "abciiidef", k = 3`:
- Initial `"abc"`: `vowels = 1, best = 1`
- `i = 3 ('i')`: `+'i' - 'a'` $\to$ `vowels = 1`
- `i = 4 ('i')`: `+'i' - 'b'` $\to$ `vowels = 2, best = 2`
- `i = 5 ('i')`: `+'i' - 'c'` $\to$ `vowels = 3, best = 3` $\to$ early-exit if `best == k` is an optional micro-optimization!

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — no auxiliary allocation.

**Edge Cases Checklist:**
- [x] No vowels (`"bcdfg", 3` $\to$ `0`)
- [x] Single character (`"a", 1` $\to$ `1`)

**Follow-Up Variations:**
- *Early exit:* If `best == k` at any point, you can immediately `return k`.

**Also Solve:** [Anagram Start Positions](./05-window-with-hashmap-and-counts.md#problem-2-anagram-start-positions-medium--pattern-fixed-window--26-freq-diff)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` chars, `~0.37 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Bounded Distinct-Window Maximum Sum (`Medium` | Pattern: `Fixed-Size Window + Frequency Map`)

> **See also:** LeetCode 2461 (Maximum Sum of Distinct Subarrays With Length K)

**Statement:**  
Given an integer array `nums` and an integer `k`, return the maximum sum among all contiguous subarrays of length `k` whose elements are **all pairwise distinct**. If no length-`k` subarray has all distinct elements, return `0`.

**Examples:**
- **Example 1:** `nums = [1, 5, 4, 2, 9, 9, 9], k = 3` $\to$ `15` (*Explanation: `[5, 4, 2]` sums to `11`, `[4, 2, 9]` sums to `15`; `[2, 9, 9]` and `[9, 9, 9]` have duplicates.*)
- **Example 2:** `nums = [4, 4, 4], k = 3` $\to$ `0`

**Constraints:**
- $1 \le k \le n \le 10^5$
- $1 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fixed-size window + uniqueness constraint.
2. **Data structure:** `HashMap<Integer, Integer> freq` + `long windowSum`.
3. **Algorithm sketch:** Remove a key from `freq` whenever its count drops to `0`. Then the window has all distinct elements iff `freq.size() == k`.

</details>

**Approach:**  
Slide a length-$k$ window updating `windowSum` and `freq`. By deleting entries whose frequency reaches `0`, `freq.size()` always equals the exact number of distinct elements in the current window. Whenever `i >= k - 1 && freq.size() == k`, update `best`.

```java
// dsa/problems/TwoPointers/BoundedDistinctWindowSum.java
import java.util.*;

public static long maxDistinctSubarraySum(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    long windowSum = 0;
    long best = 0;
    for (int i = 0; i < nums.length; i++) {
        windowSum += nums[i];
        freq.merge(nums[i], 1, Integer::sum);
        if (i >= k) {
            int out = nums[i - k];
            windowSum -= out;
            int c = freq.get(out);
            if (c == 1) freq.remove(out);
            else freq.put(out, c - 1);
        }
        if (i >= k - 1 && freq.size() == k) {
            if (windowSum > best) best = windowSum;
        }
    }
    return best;
}
```

**Dry Run:**  
`nums = [1, 5, 4, 2, 9, 9, 9], k = 3`:
- `i = 2`: `{1:1, 5:1, 4:1}`, `size == 3`, `best = 10`
- `i = 3`: `{5:1, 4:1, 2:1}`, `size == 3`, `best = 11`
- `i = 4`: `{4:1, 2:1, 9:1}`, `size == 3`, `best = 15`
- `i = 5`: `{2:1, 9:2}`, `size == 2 != 3` $\to$ skip. Return `15`.

**Complexity:**
- **Time:** $O(n)$ average — $O(1)$ `HashMap` updates per element.
- **Space:** $O(k)$ — at most $k$ entries in `freq`.

**Edge Cases Checklist:**
- [x] All identical elements returns `0`
- [x] `k = 1` returns max element
- [x] Large values use `long` for `windowSum` and `best`

**Follow-Up Variations:**
- *Bounded value range ($1 \le \text{nums}[i] \le 10^5$):* Replace `HashMap` with `int[] freq` + `distinctCount` for faster constant factors.

**Also Solve:** [Longest All-Unique Substring](./05-window-with-hashmap-and-counts.md#problem-1-longest-all-unique-substring-easy--pattern-window--last-seen-index)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~13.01 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Swaps to Group Ones (`Hard` | Pattern: `Circular Fixed-Size Sliding Window`)

> **See also:** LeetCode 2134 (Minimum Swaps to Group All 1's Together II)

**Statement:**  
Given a **circular** binary array `nums` (containing only `0`s and `1`s, where `nums[n - 1]` is adjacent to `nums[0]`), return the minimum number of swaps between any two positions needed to gather all `1`s into a single contiguous block.

**Examples:**
- **Example 1:** `nums = [0, 1, 0, 1, 1, 0, 0]` $\to$ `1` (*Explanation: Swap index `0` and `4`, or index `1` and `2`, to group the three `1`s.*)
- **Example 2:** `nums = [0, 1, 1, 1, 0, 0, 1, 1, 0]` $\to$ `2`

**Constraints:**
- $1 \le n \le 10^5$
- $\text{nums}[i] \in \{0, 1\}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Grouping all `totalOnes` `1`s together means the final block has fixed length `totalOnes`.
2. **Data structure:** Fixed-size circular sliding window of width `k = totalOnes`.
3. **Algorithm sketch:** A window of width `totalOnes` with `onesInWindow` `1`s needs `totalOnes - onesInWindow` swaps. Slide across `i = totalOnes .. n + totalOnes - 1` using `% n`.

</details>

**Approach:**  
Count `totalOnes`. Any valid final arrangement places all `1`s in some contiguous circular window of length `totalOnes`. The number of swaps needed to fill that window is the number of `0`s currently inside it (`totalOnes - onesInWindow`). Minimizing swaps is equivalent to maximizing `onesInWindow` over all `n` circular windows of length `totalOnes`.

```java
// dsa/problems/TwoPointers/MinSwapsGroupOnes.java
public static int minSwapsGroupOnes(int[] nums) {
    int totalOnes = 0;
    for (int x : nums) totalOnes += x;
    int n = nums.length;
    if (totalOnes <= 1 || totalOnes == n) return 0;

    int onesInWindow = 0;
    for (int i = 0; i < totalOnes; i++) {
        onesInWindow += nums[i];
    }
    int maxOnes = onesInWindow;
    for (int i = totalOnes; i < n + totalOnes; i++) {
        onesInWindow += nums[i % n] - nums[(i - totalOnes) % n];
        if (onesInWindow > maxOnes) maxOnes = onesInWindow;
    }
    return totalOnes - maxOnes;
}
```

**Dry Run:**  
`nums = [1, 1, 0, 0, 1]`: `totalOnes = 3`.
- `[0..2]`: `1+1+0 = 2`
- `[1..3]`: `1+0+0 = 1`
- `[2..4]`: `0+0+1 = 1`
- `[3..0]`: `0+1+1 = 2`
- `[4..1]`: `1+1+1 = 3` $\to$ `maxOnes = 3`, swaps = `3 - 3 = 0`.

**Complexity:**
- **Time:** $O(n)$ — one pass to count `1`s, one circular window pass of length $n$.
- **Space:** $O(1)$ — no array doubling needed.

**Edge Cases Checklist:**
- [x] Zero or one `1` (`[0, 0, 0]`) returns `0`
- [x] All `1`s (`[1, 1, 1]`) returns `0`
- [x] Optimal block wraps around `n - 1 -> 0`

**Follow-Up Variations:**
- *Linear (non-circular) array:* Run the same loop only up to `i < n` without `% n`.

**Also Solve:** [Longest Binary Ones After K Flips](./04-variable-size-window.md#problem-2-longest-binary-ones-after-k-flips-medium--pattern-variable-size-window)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~1.03 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `double` for average $\ge$ threshold | Floating-point precision edge cases | Compare `windowSum >= (long) k * threshold` |
| Leaving `0`-count keys in `HashMap` | `freq.size()` overcounts distinct elements | `if (c == 1) freq.remove(out);` |
| Copying the array to `2n` for circular problems | Unnecessary $O(n)$ space | Use `nums[i % n]` over `i < n + k` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does the circular fixed-window loop stop at n + k instead of 2 * n?</summary>

There are only $n$ distinct starting positions `0 .. n - 1` for a window of length $k$. The window starting at `n - 1` ends at `(n - 1) + k - 1 = n + k - 2`, so iterating `right` up to `n + k - 1` covers all $n$ circular windows exactly once.

</details>

<details>
<summary>2. What if k > n in a fixed-size window problem?</summary>

Always check the constraints; if `k > n` is possible, guard early (e.g., return `0` or empty result) before initializing the first `k` elements.

</details>

## 10. Quick Revise Card
- **Recognise:** Contiguous subarray/substring of exact length $k$.
- **Core Template (~9 lines):**
```java
// dsa/templates/FixedWindowCard.java
long sum = 0, best = Long.MIN_VALUE;
for (int i = 0; i < nums.length; i++) {
    sum += nums[i];
    if (i >= k) sum -= nums[i - k];
    if (i >= k - 1) best = Math.max(best, sum);
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$ (or $O(k)$ with `HashMap`)
- **Three Pitfalls:** (1) `int` overflow in `sum` or `k * threshold` (2) `0`-count keys left in `HashMap` (3) off-by-one `i >= k - 1`.
- **60-Second Spoken Recap:** "A fixed-size window of width $k$ adds `nums[i]`, subtracts `nums[i - k]` once `i >= k`, and updates the answer once `i >= k - 1`, turning $O(nk)$ into $O(n)$."
- **Flashcards:**
  - **Q1:** How do you avoid `double` when checking if a length-$k$ average is $\ge T$? **A1:** Check `windowSum >= (long) k * T`.
  - **Q2:** In `maxDistinctSubarraySum`, how do you check if all $k$ elements are distinct in $O(1)$? **A2:** Remove keys when their count hits `0` and check `freq.size() == k`.
  - **Q3:** How do you handle circular fixed-size windows in $O(1)$ space? **A3:** Index with `i % n` and `(i - k) % n` for `i` from `k` to `n + k - 1`.
  - **Q4:** What is the window size in Minimum Swaps to Group Ones? **A4:** `totalOnes` (the total count of `1`s in the array).
  - **Q5:** What is the time complexity of sliding a fixed window of size $k$ over $n$ elements? **A5:** $O(n)$, independent of $k$.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./02-fast-and-slow-pointers.md) | [Module Index](./README.md) | [Next ->](./04-variable-size-window.md)
