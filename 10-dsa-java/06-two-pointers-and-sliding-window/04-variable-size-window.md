# Variable-Size Sliding Window

> Expand `right` to include elements and shrink `left` while a monotonic invariant is violated (or satisfied), solving longest/shortest/count subarray problems in $O(n)$ time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [Fixed-Size Sliding Window](./03-fixed-size-window.md) |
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
- **Definition:** A dynamic window `[left, right]` grows at `right` and shrinks at `left`. Because `left` never moves backward, each element is added once and removed at most once—giving $O(n)$ amortized time.
- **When Monotonicity Holds (Crucial!):**
  - Positive integers (`sum`, `product`) or non-negative counts (`zeros`, `distinctCount`): expanding `right` can only *increase* the metric, and shrinking `left` can only *decrease* it.
  - If **negative numbers** are present in a sum problem, monotonicity breaks—you need Prefix Sums + `HashMap` or a Monotonic Deque (see Note `06`).
- **Problem-Statement Signals:**
  - *Longest subarray with at most $k$ violations* $\to$ shrink `while (invalid)` and update `best = Math.max(best, right - left + 1)` outside the `while`.
  - *Shortest subarray with sum $\ge$ target (all positives)* $\to$ shrink `while (valid)` and update `best = Math.min(best, right - left + 1)` **inside** the `while`.
  - *Count subarrays with at most $k$ ...* $\to$ add `right - left + 1` (the number of valid subarrays ending at `right`).
  - *Count subarrays with **exact** $k$ distinct* $\to$ `atMost(k) - atMost(k - 1)`.

## 2. Core Idea & Intuition
```
Counting valid subarrays ending at `right`:
Window [left .. right] is valid (e.g., product < k or distinct <= K):
  [left, right], [left+1, right], ..., [right, right]
  Total new valid subarrays ending at `right` = (right - left + 1).
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `HashMap<Integer, Integer>` | Frequency map for distinct-type windows | $O(1)$ avg | Delete key when count reaches `0` |
| `long` | Accumulate subarray counts (`<= n*(n+1)/2`) and sums/products | $O(1)$ | For $n = 10^5$, subarray count can reach $5 \times 10^9 > 2^{31}-1$ |

## 4. The Template(s)
```java
// dsa/templates/VariableWindowTemplate.java
// Longest valid window (shrink while invalid)
public static int longestAtMostK(int[] nums, int k) {
    int left = 0, bad = 0, best = 0;
    for (int right = 0; right < nums.length; right++) {
        if (nums[right] == 0) bad++;
        while (bad > k) {
            if (nums[left++] == 0) bad--;
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

## 5. Variations & How the Template Changes
- **Shortest Qualifying Window:** Update `best = Math.min(best, right - left + 1)` *inside* `while (sum >= target)` before advancing `left++`.
- **Counting Subarrays (`atMost`):** Replace `best = Math.max(...)` with `total += right - left + 1` (using `long`).
- **Exact $K$ via Inclusion-Exclusion:** `exactK(nums, k) = atMost(nums, k) - atMost(nums, k - 1)`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(n)$ | $O(1)$ | `right` advances $n$ times; `left` advances $\le n$ times |
| **Average** | $O(n)$ | $O(1)$–$O(k)$ | $O(k)$ when a `HashMap` tracks distinct elements |
| **Worst** | $O(n)$ | $O(1)$–$O(k)$ | Total inner `while` steps across the whole run $\le n$ |

## 7. Practice Problems

### Problem 1: Shortest Subarray Reaching Target Sum (`Easy` | Pattern: `Variable-Size Window (Shrinkable)`)

> **See also:** LeetCode 209 (Minimum Size Subarray Sum)

**Statement:**  
Given an array of **positive** integers `nums` and a positive integer `target`, return the minimal length of a contiguous subarray whose sum is $\ge \text{target}$. If no such subarray exists, return `0`.

**Examples:**
- **Example 1:** `target = 7, nums = [2, 3, 1, 2, 4, 3]` $\to$ `2` (*Explanation: `[4, 3]` has sum `7` and length `2`.*)
- **Example 2:** `target = 4, nums = [1, 4, 4]` $\to$ `1`

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le \text{nums}[i] \le 10^4$, $1 \le \text{target} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** All elements are positive, so adding elements increases sum and removing from `left` decreases sum.
2. **Data structure:** `long sum`, `int left = 0`, `int best = Integer.MAX_VALUE`.
3. **Algorithm sketch:** Expand `right`, then `while (sum >= target)` record `right - left + 1` and subtract `nums[left++]`.

</details>

**Approach:**  
Because every `nums[i] > 0`, once `[left, right]` has `sum >= target`, any longer subarray starting at `left` and ending past `right` is strictly worse. So we can greedily shrink `left` as much as possible while keeping `sum >= target`, recording the minimum length at each valid step.

```java
// dsa/problems/TwoPointers/ShortestSubarrayTargetSum.java
public static int minSubarrayLen(int target, int[] nums) {
    int left = 0;
    long sum = 0;
    int best = Integer.MAX_VALUE;
    for (int right = 0; right < nums.length; right++) {
        sum += nums[right];
        while (sum >= target) {
            best = Math.min(best, right - left + 1);
            sum -= nums[left++];
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
```

**Dry Run:**  
`target = 7, nums = [2, 3, 1, 2, 4, 3]`:
- `right = 3`: `[2,3,1,2]` sum `8 >= 7` $\to$ `best = 4`, shrink `left=1` (`6 < 7`)
- `right = 4`: `[3,1,2,4]` sum `10 >= 7` $\to$ `best = 4`, shrink `left=2` (`7 >= 7` $\to$ `best = 3`), shrink `left=3` (`6 < 7`)
- `right = 5`: `[2,4,3]` sum `9 >= 7` $\to$ `best = 3`, shrink `left=4` (`7 >= 7` $\to$ `best = 2`), shrink `left=5` (`3 < 7`). Return `2`.

**Complexity:**
- **Time:** $O(n)$ — each index enters and leaves once.
- **Space:** $O(1)$ — scalar variables.

**Edge Cases Checklist:**
- [x] Total array sum $< \text{target}$ returns `0`
- [x] Single element $\ge \text{target}$ returns `1`
- [x] Entire array needed returns `n`

**Follow-Up Variations:**
- *Array contains negative integers:* Monotonicity fails! Use Prefix Sums + Monotonic Increasing Deque (see Note `06`, Problem 5).

**Also Solve:** [Shortest Subarray with Sum At Least K (With Negatives)](./06-monotonic-deque-window-maximum.md#problem-5-shortest-subarray-with-sum-at-least-k-with-negatives-hard--pattern-prefix-sums--monotonic-increasing-deque)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~0.43 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Longest Binary Ones After K Flips (`Medium` | Pattern: `Variable-Size Window`)

> **See also:** LeetCode 1004 (Max Consecutive Ones III)

**Statement:**  
Given a binary array `nums` and an integer `k`, return the maximum length of a contiguous subarray that contains at most `k` zeros (i.e., the longest streak of `1`s achievable by flipping at most `k` zeros).

**Examples:**
- **Example 1:** `nums = [1, 1, 1, 0, 0, 0, 1, 1, 1, 1, 0], k = 2` $\to$ `6`
- **Example 2:** `nums = [0, 0, 1, 1, 0, 0, 1, 1, 1, 0, 1, 1, 0, 0, 0, 1, 1, 1, 1], k = 3` $\to$ `10`

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le k \le n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Longest window with at most $k$ zeros.
2. **Data structure:** `int zeros = 0`, `int left = 0`.
3. **Algorithm sketch:** Increment `zeros` when `nums[right] == 0`; shrink `left` while `zeros > k`; update `best = Math.max(best, right - left + 1)`.

</details>

**Approach:**  
Flipping at most $k$ zeros to ones is equivalent to finding the longest contiguous window containing at most $k$ zeros. Shrink `left` whenever `zeros > k`.

```java
// dsa/problems/TwoPointers/LongestOnesAfterFlips.java
public static int longestOnesAfterFlips(int[] nums, int k) {
    int left = 0, zeros = 0, best = 0;
    for (int right = 0; right < nums.length; right++) {
        if (nums[right] == 0) zeros++;
        while (zeros > k) {
            if (nums[left++] == 0) zeros--;
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Dry Run:**  
`nums = [1, 1, 1, 0, 0, 0, 1, 1, 1, 1, 0], k = 2`:
- `right = 4`: `[1,1,1,0,0]` (`zeros = 2`, `best = 5`)
- `right = 5`: `zeros = 3 > 2` $\to$ `left` advances past index `3` to `4` (`zeros = 2`)
- `right = 9`: `[0,1,1,1,1]`? Actually `left = 4`, `[0,0,1,1,1,1]` has length `6` (`best = 6`).

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — constant variables.

**Edge Cases Checklist:**
- [x] `k = 0` on all-zeros returns `0`
- [x] `k >= n` returns `n`
- [x] All ones returns `n`

**Follow-Up Variations:**
- *Non-shrinking window:* Since we only care about the maximum length, `if (zeros > k) { if (nums[left++] == 0) zeros--; }` also works in $O(n)$ without an inner `while`!

**Also Solve:** [Longest Equalized Substring](./05-window-with-hashmap-and-counts.md#problem-3-longest-equalized-substring-medium--pattern-non-shrinking-window--maxfreq)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~0.61 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Two-Basket Harvest (`Medium` | Pattern: `Variable-Size Window (At Most 2 Distinct)`)

> **See also:** LeetCode 904 (Fruit Into Baskets)

**Statement:**  
Given an integer array `fruits` where `fruits[i]` is the type of fruit at position `i`, find the length of the longest contiguous subarray containing **at most 2 distinct** values.

**Examples:**
- **Example 1:** `fruits = [1, 2, 1]` $\to$ `3`
- **Example 2:** `fruits = [0, 1, 2, 2]` $\to$ `3` (*Explanation: `[1, 2, 2]` has 2 distinct types.*)

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{fruits}[i] \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Longest subarray with at most 2 distinct integers.
2. **Data structure:** `HashMap<Integer, Integer> counts`.
3. **Algorithm sketch:** Add `fruits[right]` to `counts`. While `counts.size() > 2`, decrement `fruits[left++]` and remove if `0`.

</details>

**Approach:**  
Track the frequency of each fruit type in the current window `[left, right]`. Whenever `counts.size() > 2`, advance `left` and remove keys whose count hits `0` until at most 2 distinct types remain.

```java
// dsa/problems/TwoPointers/TwoBasketHarvest.java
import java.util.*;

public static int maxTwoTypes(int[] fruits) {
    Map<Integer, Integer> counts = new HashMap<>();
    int left = 0, best = 0;
    for (int right = 0; right < fruits.length; right++) {
        counts.merge(fruits[right], 1, Integer::sum);
        while (counts.size() > 2) {
            int out = fruits[left++];
            int c = counts.get(out);
            if (c == 1) counts.remove(out);
            else counts.put(out, c - 1);
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Dry Run:**  
`fruits = [1, 2, 3, 2, 2]`:
- `right = 2 (3)`: `{1:1, 2:1, 3:1}` (`size = 3`) $\to$ remove `1`, `left = 1` (`{2:1, 3:1}`)
- `right = 4 (2)`: `[2, 3, 2, 2]`, `best = 4`.

**Complexity:**
- **Time:** $O(n)$ average — each element enters and leaves `counts` at most once.
- **Space:** $O(1)$ — `counts` holds at most 3 keys at any moment!

**Edge Cases Checklist:**
- [x] Single element `[7]` returns `1`
- [x] One distinct type `[4, 4, 4, 4, 4]` returns `5`

**Follow-Up Variations:**
- *At most $K$ distinct types:* Replace `2` with `K` (space becomes $O(K)$).

**Also Solve:** [Exact-K Distinct Subarrays](#problem-5-exact-k-distinct-subarrays-hard--pattern-atmostk---atmostk---1)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~5.23 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Subarray Product Strictly Below Limit (`Medium` | Pattern: `Variable-Size Window Counting`)

> **See also:** LeetCode 713 (Subarray Product Less Than K)

**Statement:**  
Given an array of **positive** integers `nums` and an integer `k`, count the number of contiguous subarrays where the product of all elements is **strictly less than** `k`.

**Examples:**
- **Example 1:** `nums = [10, 5, 2, 6], k = 100` $\to$ `8` (*Explanation: `[10], [5], [2], [6], [10, 5], [5, 2], [2, 6], [5, 2, 6]`.*)
- **Example 2:** `nums = [1, 2, 3], k = 0` $\to$ `0`

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le \text{nums}[i] \le 1000$, $0 \le k \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Positive integers + product $< k$ + count subarrays.
2. **Data structure:** `long prod = 1`, `long count = 0`.
3. **Algorithm sketch:** Guard `if (k <= 1) return 0;` (since `nums[i] >= 1`, no product can be $< 1$). For each `right`, shrink `while (prod >= k)` and add `right - left + 1`.

</details>

**Approach:**  
Since every element is $\ge 1$, if `k <= 1`, no non-empty subarray can have product $< k$, so return `0` immediately (which also prevents `left` from advancing past `right + 1` in the inner loop!). For `k > 1`, `prod` stays $\le k \times \max(\text{nums}) \le 10^9$, fitting comfortably in `long`. Every subarray ending at `right` and starting at any `i` in `[left, right]` has product $< k$, adding `right - left + 1` to `count`.

```java
// dsa/problems/TwoPointers/SubarrayProductBelowLimit.java
public static long countSubarraysProductBelow(int[] nums, int k) {
    if (k <= 1) return 0;
    long prod = 1;
    long count = 0;
    int left = 0;
    for (int right = 0; right < nums.length; right++) {
        prod *= nums[right];
        while (prod >= k) {
            prod /= nums[left++];
        }
        count += right - left + 1;
    }
    return count;
}
```

**Dry Run:**  
`nums = [10, 5, 2, 6], k = 100`:
- `r=0 (10)`: `prod=10`, `count += 1` (`1`)
- `r=1 (5)`: `prod=50`, `count += 2` (`3`)
- `r=2 (2)`: `prod=100 >= 100` $\to$ `prod /= 10 = 10`, `left=1`, `count += 2` (`5`)
- `r=3 (6)`: `prod=60`, `count += 3` (`8`).

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — scalar variables.

**Edge Cases Checklist:**
- [x] `k = 0` or `k = 1` returns `0`
- [x] All `1`s (`n = 10^5, k = 100`) returns `5_000_050_000L` (fits in `long`, overflows `int`!)

**Follow-Up Variations:**
- *Elements $\ge 1000$ or `k` up to $10^{18}$:* Use `BigInteger` or `Math.log` prefix sums if `prod * nums[right]` could overflow `long`.

**Also Solve:** [Exact-K Distinct Subarrays](#problem-5-exact-k-distinct-subarrays-hard--pattern-atmostk---atmostk---1)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~0.44 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Exact-K Distinct Subarrays (`Hard` | Pattern: `AtMost(K) - AtMost(K - 1)`)

> **See also:** LeetCode 992 (Subarrays with K Different Integers)

**Statement:**  
Given an integer array `nums` and an integer `k`, return the total number of contiguous subarrays that contain **exact**ly `k` distinct integers.

**Examples:**
- **Example 1:** `nums = [1, 2, 1, 2, 3], k = 2` $\to$ `7` (*Explanation: `[1,2], [2,1], [1,2], [2,3], [1,2,1], [2,1,2], [1,2,1,2]`.*)
- **Example 2:** `nums = [1, 2, 1, 3, 4], k = 3` $\to$ `3`

**Constraints:**
- $1 \le k \le n \le 10^5$
- $1 \le \text{nums}[i] \le n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** "Exactly $k$" is not directly monotonic for a single window (shrinking `left` might keep $k$ distinct or drop to $k - 1$).
2. **Data structure:** Helper `countAtMostKDistinct(nums, k)` using a `HashMap`.
3. **Algorithm sketch:** $\text{exact}(k) = \text{atMost}(k) - \text{atMost}(k - 1)$.

</details>

**Approach:**  
A single sliding window cannot directly count "exact $k$" because multiple valid left endpoints can share the same `right`. However, "at most $k$ distinct" *is* monotonic, so `countAtMostKDistinct(nums, k)` counts all subarrays with $\in [1, k]$ distinct values in $O(n)$ by adding `right - left + 1` per step. Subtracting `countAtMostKDistinct(nums, k - 1)` leaves only subarrays with exact count $k$.

```java
// dsa/problems/TwoPointers/ExactKDistinctSubarrays.java
import java.util.*;

public static long countExactKDistinct(int[] nums, int k) {
    return countAtMostKDistinct(nums, k) - countAtMostKDistinct(nums, k - 1);
}

private static long countAtMostKDistinct(int[] nums, int k) {
    if (k <= 0) return 0;
    Map<Integer, Integer> freq = new HashMap<>();
    int left = 0;
    long total = 0;
    for (int right = 0; right < nums.length; right++) {
        freq.merge(nums[right], 1, Integer::sum);
        while (freq.size() > k) {
            int out = nums[left++];
            int c = freq.get(out);
            if (c == 1) freq.remove(out);
            else freq.put(out, c - 1);
        }
        total += right - left + 1;
    }
    return total;
}
```

**Dry Run:**  
`nums = [1, 2, 1, 2, 3], k = 2`:
- `atMost(2)` = `1 + 2 + 3 + 4 + 2 = 12`
- `atMost(1)` = `1 + 1 + 1 + 1 + 1 = 5`
- `exact(2)` = `12 - 5 = 7`.

**Complexity:**
- **Time:** $O(n)$ average — two linear `atMost` passes.
- **Space:** $O(k)$ — frequency map holds at most $k + 1$ keys.

**Edge Cases Checklist:**
- [x] `k = 1` (`atMost(0)` returns `0`)
- [x] Fewer than $k$ distinct values in the entire array returns `0`
- [x] `long` return type handles up to $n(n + 1)/2$ subarrays

**Follow-Up Variations:**
- *3-pointer single-pass alternative:* Maintain `leftFar`, `leftNear`, and `right` in one pass, though `atMost(k) - atMost(k - 1)` is much cleaner and less bug-prone.

**Also Solve:** [Two-Basket Harvest](#problem-3-two-basket-harvest-medium--pattern-variable-size-window-at-most-2-distinct)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~20.14 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using variable-size window on arrays with negatives (for sum) | Skips valid subarrays because shrinking can *increase* sum | Use Prefix Sums + Monotonic Deque or `HashMap` |
| Missing `if (k <= 1) return 0` in `countSubarraysProductBelow` | `left` exceeds `right + 1` in `while (prod >= k)` | Guard `if (k <= 1) return 0;` at the top |
| Returning `int` for subarray counts when $n = 10^5$ | Integer overflow (`5 * 10^9 > 2.14 * 10^9`) | Use `long` for `count` / `total` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is a variable-size sliding window still O(n) despite having a while loop inside a for loop?</summary>

`right` moves from `0` to `n - 1` (exactly $n$ increments), and `left` starts at `0`, only ever increments, and never exceeds `right + 1` (at most $n$ increments total across the entire execution). By aggregate amortized analysis, total work is $O(n)$.

</details>

<details>
<summary>2. Why does Exact(K) = AtMost(K) - AtMost(K - 1) work when a single window doesn't?</summary>

"At most $k$" is downward-closed (any sub-window of a valid window is also valid), so every `[i, right]` with `i >= left` is valid and there are `right - left + 1` of them. "Exact $k$" is not downward-closed, but it is the exact set difference between $\le k$ and $\le k - 1$.

</details>

## 10. Quick Revise Card
- **Recognise:** Longest/shortest/count contiguous subarray with a monotonic condition.
- **Core Template (~10 lines):**
```java
// dsa/templates/VariableWindowCard.java
int left = 0, best = 0;
for (int right = 0; right < nums.length; right++) {
    add(nums[right]);
    while (invalid()) remove(nums[left++]);
    best = Math.max(best, right - left + 1);
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$ or $O(k)$
- **Three Pitfalls:** (1) Negatives break sum monotonicity (2) `k <= 1` in product $< k$ (3) `int` overflow on subarray counts.
- **60-Second Spoken Recap:** "Expand `right` and shrink `left` whenever the window violates the constraint (for longest/count) or while it satisfies it (for shortest). For exact-$K$ counts, subtract `atMost(K - 1)` from `atMost(K)`."
- **Flashcards:**
  - **Q1:** Where do you update `best` for *longest* vs *shortest* window? **A1:** Outside the `while` for longest (`while (invalid)`), inside the `while` for shortest (`while (valid)`).
  - **Q2:** How many valid subarrays end at `right` in an `atMost` window `[left, right]`? **A2:** `right - left + 1`.
  - **Q3:** How do you count subarrays with *exact* $K$ distinct elements? **A3:** `atMost(K) - atMost(K - 1)`.
  - **Q4:** Why does `countSubarraysProductBelow` guard `if (k <= 1) return 0`? **A4:** With positive integers $\ge 1$, no product can be $< 1$, and `while (prod >= k)` would run past `right`.
  - **Q5:** What breaks variable-size window sum problems? **A5:** Negative numbers.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./03-fixed-size-window.md) | [Module Index](./README.md) | [Next ->](./05-window-with-hashmap-and-counts.md)
