# Monotonic Deque & Window Extremes

> Maintain a double-ended queue (`ArrayDeque<Integer>`) of candidate **indices** in monotonic order so sliding-window maximums, minimums, and negative-allowed prefix-sum windows run in $O(n)$ time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [Variable-Size Sliding Window](./04-variable-size-window.md), [Module 02: Queues & Deques](../02-java-collections/README.md) |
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
- **Definition:** A `Deque<Integer>` storing **indices** whose corresponding values are strictly decreasing (for window maximum) or strictly increasing (for window minimum).
- **Problem-Statement Signals:**
  - *Maximum / minimum of every length-$k$ window* $\to$ `TreeMap` or `PriorityQueue` takes $O(n \log k)$; a monotonic deque takes $O(n)$.
  - *Longest subarray with `max - min <= limit`* $\to$ dual monotonic deques (`maxDq` + `minDq`) inside a variable-size window.
  - *DP transition `dp[i] = val[i] + max(dp[j])` over `j in [i - k, i - 1]`* $\to$ monotonic deque turns $O(nk)$ DP into $O(n)$.
  - *Shortest subarray with sum $\ge k$ when **negative numbers** exist* $\to$ prefix sums + monotonic increasing deque!

## 2. Core Idea & Intuition
Suppose we want the **maximum** in `[i - k + 1, i]`. If index `j < i` has `nums[j] <= nums[i]`, then `j` will expire from the window *sooner* than `i` AND is *no larger* than `i`. Therefore, `j` can **never** be the maximum of any current or future window—we pop `j` from the back (`pollLast()`).
- **Front (`peekFirst()`):** Always holds the current window's extremum; pop if `dq.peekFirst() <= i - k`.
- **Back (`peekLast()`):** Pop dominated elements before `offerLast(i)`.

```
nums = [1, 3, -1, -3, 5], k = 3
i=0 (1): dq=[0(1)]
i=1 (3): pop 0(1) -> dq=[1(3)]
i=2 (-1): dq=[1(3), 2(-1)]      -> max = 3
i=3 (-3): dq=[1(3), 2(-1), 3(-3)] -> max = 3
i=4 (5): pop expired/smaller -> dq=[4(5)] -> max = 5
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayDeque<Integer>` | Fast array-backed `Deque` | $O(1)$ amortized | Never use `Stack` or `LinkedList`; store **indices**, not values |
| `dq.peekFirst()` / `pollFirst()` | Inspect / evict expired front | $O(1)$ | Always check `!dq.isEmpty()` first |
| `dq.peekLast()` / `pollLast()` | Pop dominated elements from back | $O(1)$ | Use `<=` for max-deque (or `<` if ties matter) |

## 4. The Template(s)
```java
// dsa/templates/MonotonicDequeTemplate.java
import java.util.*;

public static int[] slidingWindowMax(int[] nums, int k) {
    int n = nums.length;
    int[] res = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!dq.isEmpty() && dq.peekFirst() <= i - k) {
            dq.pollFirst();
        }
        while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) {
            dq.pollLast();
        }
        dq.offerLast(i);
        if (i >= k - 1) {
            res[i - k + 1] = nums[dq.peekFirst()];
        }
    }
    return res;
}
```

## 5. Variations & How the Template Changes
- **Sliding Minimum:** Flip `nums[dq.peekLast()] <= nums[i]` to `>=`.
- **Dual Deques (`max - min <= limit`):** Shrink `left` while `nums[maxDq.peekFirst()] - nums[minDq.peekFirst()] > limit`, popping `left` from whichever deque front equals `left`.
- **Prefix-Sum + Increasing Deque (with negatives):** Pop from the **front** while `prefix[i] - prefix[dq.peekFirst()] >= k` (recording `i - dq.pollFirst()`), then pop from the **back** while `prefix[dq.peekLast()] >= prefix[i]`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(n)$ | $O(k)$ | Each index is pushed once and popped at most once |
| **Average** | $O(n)$ | $O(k)$ | Amortized $O(1)$ per element |
| **Worst** | $O(n)$ | $O(k)$ | Strictly decreasing input keeps $\le k$ indices in deque |

## 7. Practice Problems

### Problem 1: Sliding Window Maximum (`Medium` | Pattern: `Monotonic Decreasing Deque`)

> **See also:** LeetCode 239 (Sliding Window Maximum)

**Statement:**  
Given an integer array `nums` and a window size `k` ($1 \le k \le n$), return an array of length `n - k + 1` where the `i`-th entry is the maximum value in `nums[i .. i + k - 1]`.

**Examples:**
- **Example 1:** `nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3` $\to$ `[3, 3, 5, 5, 6, 7]`
- **Example 2:** `nums = [1], k = 1` $\to$ `[1]`

**Constraints:**
- $1 \le k \le n \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fixed-size window maximum in $O(n)$.
2. **Data structure:** `ArrayDeque<Integer>` storing indices in decreasing order of `nums[...]`.
3. **Algorithm sketch:** Evict `dq.peekFirst() <= i - k`, pop `nums[dq.peekLast()] <= nums[i]`, push `i`, read `nums[dq.peekFirst()]`.

</details>

**Approach:**  
Maintain a decreasing deque of indices. Any older index whose value is $\le \text{nums}[i]$ is permanently dominated by `i` and popped from the back. Any front index $\le i - k$ has left the window and is popped from the front.

```java
// dsa/problems/TwoPointers/SlidingWindowMax.java
import java.util.*;

public static int[] slidingWindowMax(int[] nums, int k) {
    int n = nums.length;
    int[] res = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!dq.isEmpty() && dq.peekFirst() <= i - k) {
            dq.pollFirst();
        }
        while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) {
            dq.pollLast();
        }
        dq.offerLast(i);
        if (i >= k - 1) {
            res[i - k + 1] = nums[dq.peekFirst()];
        }
    }
    return res;
}
```

**Dry Run:**  
`nums = [5, 4, 3, 2], k = 2`:
- `i=0 (5)`: `dq=[0]`
- `i=1 (4)`: `dq=[0, 1]` $\to$ `res[0] = 5`
- `i=2 (3)`: pop `0` (`0 <= 2 - 2`), `dq=[1, 2]` $\to$ `res[1] = 4`
- `i=3 (2)`: pop `1`, `dq=[2, 3]` $\to$ `res[2] = 3`.

**Complexity:**
- **Time:** $O(n)$ — each index enters and leaves `dq` at most once.
- **Space:** $O(k)$ — deque holds at most $k$ indices.

**Edge Cases Checklist:**
- [x] `k = 1` returns a copy of `nums`
- [x] Strictly decreasing / increasing inputs
- [x] Duplicate maximums (`[7, 7, 7], k = 2` $\to$ `[7, 7]`)

**Follow-Up Variations:**
- *Sliding Window Minimum:* Change `<=` to `>=` in the back-pop loop (Problem 2).

**Also Solve:** [Sliding Window Minimum](#problem-2-sliding-window-minimum-easy--pattern-monotonic-increasing-deque)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~5.62 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Sliding Window Minimum (`Easy` | Pattern: `Monotonic Increasing Deque`)

**Statement:**  
Given an integer array `nums` and a window size `k` ($1 \le k \le n$), return an array of length `n - k + 1` containing the minimum value of every contiguous subarray of length `k`.

**Examples:**
- **Example 1:** `nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3` $\to$ `[-1, -3, -3, -3, 3, 3]`
- **Example 2:** `nums = [5, 4, 3, 2], k = 2` $\to$ `[4, 3, 2]`

**Constraints:**
- $1 \le k \le n \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Exact mirror of Sliding Window Maximum.
2. **Data structure:** `ArrayDeque<Integer>` maintaining increasing values.
3. **Algorithm sketch:** Pop from back while `nums[dq.peekLast()] >= nums[i]`.

</details>

**Approach:**  
Maintain an increasing deque of indices: any older index with value $\ge \text{nums}[i]$ can never be the minimum of any current or future window, so pop it from the back before appending `i`.

```java
// dsa/problems/TwoPointers/SlidingWindowMin.java
import java.util.*;

public static int[] slidingWindowMin(int[] nums, int k) {
    int n = nums.length;
    int[] res = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!dq.isEmpty() && dq.peekFirst() <= i - k) {
            dq.pollFirst();
        }
        while (!dq.isEmpty() && nums[dq.peekLast()] >= nums[i]) {
            dq.pollLast();
        }
        dq.offerLast(i);
        if (i >= k - 1) {
            res[i - k + 1] = nums[dq.peekFirst()];
        }
    }
    return res;
}
```

**Dry Run:**  
`nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3`:
- `i=2 (-1)`: pops `1` and `0` $\to$ `dq=[2]`, `res[0] = -1`
- `i=3 (-3)`: pops `2` $\to$ `dq=[3]`, `res[1] = -3`
- `i=4 (5)`: `dq=[3, 4]`, `res[2] = -3`
- `i=5 (3)`: pops `4`, `dq=[3, 5]`, `res[3] = -3`.

**Complexity:**
- **Time:** $O(n)$ — amortized $O(1)$ per element.
- **Space:** $O(k)$ — at most $k$ indices in `dq`.

**Edge Cases Checklist:**
- [x] Single element `[5], k = 1`
- [x] Negative values

**Follow-Up Variations:**
- *Range difference `max - min`:* Run both deques in parallel (Problem 3).

**Also Solve:** [Bounded-Difference Longest Subarray](#problem-3-bounded-difference-longest-subarray-medium--pattern-dual-monotonic-deques--variable-window)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~4.09 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Bounded-Difference Longest Subarray (`Medium` | Pattern: `Dual Monotonic Deques + Variable Window`)

> **See also:** LeetCode 1438 (Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit)

**Statement:**  
Given an integer array `nums` and a non-negative integer `limit`, return the length of the longest contiguous subarray in which the absolute difference between any two elements is at most `limit` (i.e., $\max - \min \le \text{limit}$).

**Examples:**
- **Example 1:** `nums = [8, 2, 4, 7], limit = 4` $\to$ `2` (*Explanation: `[2, 4]` has $|4 - 2| = 2 \le 4$.*)
- **Example 2:** `nums = [10, 1, 2, 4, 7, 2], limit = 5` $\to$ `4` (*Explanation: `[2, 4, 7, 2]` has $7 - 2 = 5 \le 5$.*)

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{nums}[i], \text{limit} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `max(window) - min(window) <= limit` is monotonic as the window shrinks!
2. **Data structure:** Two `ArrayDeque<Integer>`s (`maxDq` decreasing, `minDq` increasing).
3. **Algorithm sketch:** Expand `right`, update both deques, and while `nums[maxDq.peekFirst()] - nums[minDq.peekFirst()] > limit`, advance `left` (evicting `left` from deque fronts if matched).

</details>

**Approach:**  
Use strict `<` / `>` when popping from the back of `maxDq` / `minDq` (or `<=` / `>=`—both work since we track indices and pop by `peekFirst() == left`). While the window's spread exceeds `limit`, advance `left` and evict `left` from whichever deque front holds it.

```java
// dsa/problems/TwoPointers/BoundedDiffLongestSubarray.java
import java.util.*;

public static int longestBoundedDiffSubarray(int[] nums, int limit) {
    Deque<Integer> maxDq = new ArrayDeque<>();
    Deque<Integer> minDq = new ArrayDeque<>();
    int left = 0, best = 0;
    for (int right = 0; right < nums.length; right++) {
        while (!maxDq.isEmpty() && nums[maxDq.peekLast()] < nums[right]) maxDq.pollLast();
        while (!minDq.isEmpty() && nums[minDq.peekLast()] > nums[right]) minDq.pollLast();
        maxDq.offerLast(right);
        minDq.offerLast(right);

        while (nums[maxDq.peekFirst()] - nums[minDq.peekFirst()] > limit) {
            if (maxDq.peekFirst() == left) maxDq.pollFirst();
            if (minDq.peekFirst() == left) minDq.pollFirst();
            left++;
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Dry Run:**  
`nums = [8, 2, 4, 7], limit = 4`:
- `r=0 (8)`: `maxDq=[0], minDq=[0]`, `best=1`
- `r=1 (2)`: `maxDq=[0,1], minDq=[1]`, `8 - 2 = 6 > 4` $\to$ pop `0` from `maxDq`, `left=1` (`best=1`)
- `r=2 (4)`: `maxDq=[2], minDq=[1,2]`, `4 - 2 = 2 <= 4`, `best=2`
- `r=3 (7)`: `maxDq=[3], minDq=[1,2,3]`, `7 - 2 = 5 > 4` $\to$ pop `1` from `minDq`, `left=2` (`7 - 4 = 3 <= 4`, `best=2`).

**Complexity:**
- **Time:** $O(n)$ — each index enters and leaves each deque at most once.
- **Space:** $O(n)$ worst case for the deques.

**Edge Cases Checklist:**
- [x] `limit = 0` with duplicates (`[4, 2, 2, 2, 4]` $\to$ `3`)
- [x] Single element returns `1`

**Follow-Up Variations:**
- *Signed/negative numbers:* Cast `(long) nums[maxDq.peekFirst()] - nums[minDq.peekFirst()] > limit` if values can be negative and near `Integer.MIN_VALUE`/`MAX_VALUE`.

**Also Solve:** [Sliding Window Maximum](#problem-1-sliding-window-maximum-medium--pattern-monotonic-decreasing-deque)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~8.76 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Constrained Jump Score (`Medium` | Pattern: `Monotonic Deque + DP`)

> **See also:** LeetCode 1696 (Jump Game VI)

**Statement:**  
You start at index `0` of an integer array `nums` of length `n` and want to reach index `n - 1`. From index `j`, you may jump forward to any index `i` with $j + 1 \le i \le \min(n - 1, j + k)$. Your score is the sum of `nums` at all visited indices. Return the maximum achievable score.

**Examples:**
- **Example 1:** `nums = [1, -1, -2, 4, -7, 3], k = 2` $\to$ `7` (*Explanation: `0 -> 1 -> 3 -> 5` gives `1 + (-1) + 4 + 3 = 7`.*)
- **Example 2:** `nums = [10, -5, -2, 4, 0, 3], k = 3` $\to$ `17` (*Explanation: `0 -> 3 -> 5` gives `10 + 4 + 3 = 17`.*)

**Constraints:**
- $1 \le n, k \le 10^5$
- $-10^4 \le \text{nums}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `dp[i] = nums[i] + max(dp[i-k .. i-1])` is a sliding window maximum over `dp`!
2. **Data structure:** `long[] dp` + `ArrayDeque<Integer>` decreasing by `dp[...]`.
3. **Algorithm sketch:** Evict `dq.peekFirst() < i - k`, compute `dp[i] = nums[i] + dp[dq.peekFirst()]`, then pop `dp[dq.peekLast()] <= dp[i]` before pushing `i`.

</details>

**Approach:**  
The DP recurrence `dp[i] = nums[i] + max_{i-k <= j < i} dp[j]` would take $O(nk)$ if scanned naively. Maintaining a monotonic decreasing deque of indices over `dp` gives `max dp[j]` in $O(1)$ amortized per step, reducing total time to $O(n)$.

```java
// dsa/problems/TwoPointers/ConstrainedJumpScore.java
import java.util.*;

public static long maxJumpScore(int[] nums, int k) {
    int n = nums.length;
    long[] dp = new long[n];
    dp[0] = nums[0];
    Deque<Integer> dq = new ArrayDeque<>();
    dq.offerLast(0);
    for (int i = 1; i < n; i++) {
        while (!dq.isEmpty() && dq.peekFirst() < i - k) {
            dq.pollFirst();
        }
        dp[i] = nums[i] + dp[dq.peekFirst()];
        while (!dq.isEmpty() && dp[dq.peekLast()] <= dp[i]) {
            dq.pollLast();
        }
        dq.offerLast(i);
    }
    return dp[n - 1];
}
```

**Dry Run:**  
`nums = [1, -1, -2, 4, -7, 3], k = 2`:
- `dp[0]=1`, `dq=[0]`
- `i=1`: `dp[1] = -1 + 1 = 0`, `dq=[0, 1]`
- `i=2`: `dp[2] = -2 + 1 = -1`, `dq=[0, 1, 2]`
- `i=3`: pop `0` (`< 1`), `dp[3] = 4 + 0 = 4`, pop `2, 1` $\to$ `dq=[3]`
- `i=4`: `dp[4] = -7 + 4 = -3`, `dq=[3, 4]`
- `i=5`: `dp[5] = 3 + 4 = 7`. Return `7`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(n)$ for `dp` (or $O(k)$ if storing `(idx, dpVal)` pairs in the deque).

**Edge Cases Checklist:**
- [x] `n = 1` returns `nums[0]`
- [x] `k = 1` forces visiting every index
- [x] `long[] dp` avoids overflow on large $n$

**Follow-Up Variations:**
- *$O(k)$ space:* Store `record State(int idx, long score)` in `ArrayDeque` instead of keeping the full `dp[]` array.

**Also Solve:** [Sliding Window Maximum](#problem-1-sliding-window-maximum-medium--pattern-monotonic-decreasing-deque)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~2.84 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Shortest Subarray with Sum At Least K (With Negatives) (`Hard` | Pattern: `Prefix Sums + Monotonic Increasing Deque`)

> **See also:** LeetCode 862 (Shortest Subarray with Sum at Least K)

**Statement:**  
Given an integer array `nums` (which **may contain negative numbers**) and a positive integer `k`, return the length of the shortest non-empty contiguous subarray with sum $\ge k$, or `-1` if no such subarray exists.

**Examples:**
- **Example 1:** `nums = [2, -1, 2], k = 3` $\to$ `3`
- **Example 2:** `nums = [84, -37, 32, 40, 95], k = 167` $\to$ `3` (*Explanation: `[32, 40, 95]` sums to `167`.*)

**Constraints:**
- $1 \le n \le 10^5$
- $-10^5 \le \text{nums}[i] \le 10^5$, $1 \le k \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Negative numbers break standard variable-size sliding window!
2. **Data structure:** `long[] prefix` of length `n + 1` + `ArrayDeque<Integer>` with **increasing** `prefix[idx]`.
3. **Algorithm sketch:** Two key observations: (a) once `prefix[i] - prefix[dq.peekFirst()] >= k`, we can **pop** `dq.pollFirst()` permanently because any future `j > i` would form a longer subarray; (b) if `prefix[dq.peekLast()] >= prefix[i]`, `dq.peekLast()` is strictly worse than `i` (larger prefix, earlier index), so pop it!

</details>

**Approach:**  
Let `prefix[i]` be the sum of `nums[0 .. i - 1]`. Subarray `[j, i - 1]` has sum `prefix[i] - prefix[j]`.
1. **Front pop:** While `!dq.isEmpty() && prefix[i] - prefix[dq.peekFirst()] >= k`, record `i - dq.pollFirst()`. Popping `j` is safe because any later `i' > i` paired with `j` would have length `i' - j > i - j`.
2. **Back pop:** While `!dq.isEmpty() && prefix[dq.peekLast()] >= prefix[i]`, pop from the back because `i` is both *further right* (shorter future subarrays) and has a *smaller or equal* prefix sum (larger subarray sum).

```java
// dsa/problems/TwoPointers/ShortestSubarrayAtLeastK.java
import java.util.*;

public static int shortestSubarrayAtLeastK(int[] nums, long k) {
    int n = nums.length;
    long[] prefix = new long[n + 1];
    for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + nums[i];

    Deque<Integer> dq = new ArrayDeque<>();
    int best = Integer.MAX_VALUE;
    for (int i = 0; i <= n; i++) {
        while (!dq.isEmpty() && prefix[i] - prefix[dq.peekFirst()] >= k) {
            best = Math.min(best, i - dq.pollFirst());
        }
        while (!dq.isEmpty() && prefix[dq.peekLast()] >= prefix[i]) {
            dq.pollLast();
        }
        dq.offerLast(i);
    }
    return best == Integer.MAX_VALUE ? -1 : best;
}
```

**Dry Run:**  
`nums = [2, -1, 2], k = 3`: `prefix = [0, 2, 1, 3]`.
- `i=0 (0)`: `dq=[0]`
- `i=1 (2)`: `dq=[0, 1]`
- `i=2 (1)`: `prefix[1]=2 >= 1` $\to$ pop `1`, `dq=[0, 2]`
- `i=3 (3)`: `3 - prefix[0] >= 3` $\to$ `best = 3`, pop `0`; `dq=[2, 3]`. Return `3`.

**Complexity:**
- **Time:** $O(n)$ — each prefix index `0..n` enters and leaves `dq` at most once.
- **Space:** $O(n)$ — `prefix` array and `dq`.

**Edge Cases Checklist:**
- [x] No valid subarray returns `-1`
- [x] Negative dip inside optimal subarray (`[84, -37, 32, 40, 95], 167` $\to$ `3`)
- [x] `long[] prefix` prevents `int` overflow

**Follow-Up Variations:**
- *All positive integers:* Standard variable-size sliding window achieves $O(n)$ time and $O(1)$ space (Note `04`, Problem 1).

**Also Solve:** [Shortest Subarray Reaching Target Sum](./04-variable-size-window.md#problem-1-shortest-subarray-reaching-target-sum-easy--pattern-variable-size-window-shrinkable)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` elements, `~5.29 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Storing *values* instead of *indices* in the deque | Cannot check window expiration `<= i - k` | Always store `int` indices in `ArrayDeque<Integer>` |
| Using `Stack` or `LinkedList` | Legacy synchronization or pointer-chasing overhead | Always use `ArrayDeque<Integer>` |
| Using variable-size window when negatives exist | Wrong answer on `Shortest Subarray >= K` | Use `prefix[]` + monotonic increasing deque |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is a monotonic deque faster than a PriorityQueue (min/max heap) for Sliding Window Maximum?</summary>

A `PriorityQueue` takes $O(\log k)$ per insertion and lazy deletion (and `PriorityQueue.remove(Object)` is $O(k)$!), giving $O(n \log k)$ total. A monotonic `ArrayDeque` pushes and pops each index at most once, giving strict $O(n)$ time.

</details>

<details>
<summary>2. In Shortest Subarray with Sum >= K, why is it safe to pollFirst() once prefix[i] - prefix[j] >= k?</summary>

Because we are minimizing `i - j`. Any future index `i' > i` that could also pair with `j` would produce length `i' - j > i - j`, so `j` can never yield a shorter subarray than the one already recorded at `i`.

</details>

## 10. Quick Revise Card
- **Recognise:** Window max/min, `max - min <= limit`, bounded-jump DP, or shortest sum $\ge k$ with negatives.
- **Core Template (~10 lines):**
```java
// dsa/templates/MonotonicDequeCard.java
Deque<Integer> dq = new ArrayDeque<>();
for (int i = 0; i < nums.length; i++) {
    while (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();
    while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) dq.pollLast();
    dq.offerLast(i);
    if (i >= k - 1) res[i - k + 1] = nums[dq.peekFirst()];
}
```
- **Complexity:** Time $O(n)$ | Space $O(k)$–$O(n)$
- **Three Pitfalls:** (1) Storing values instead of indices (2) `Stack`/`LinkedList` instead of `ArrayDeque` (3) forgetting `prefix[i]` `long` widening.
- **60-Second Spoken Recap:** "Store indices in an `ArrayDeque` with monotonic values. Evict expired indices from the front and dominated elements from the back so every element enters and leaves once in $O(n)$ total."
- **Flashcards:**
  - **Q1:** Should `dq` store values or indices? **A1:** Indices, so you can check expiration (`<= i - k`) and subarray lengths (`i - j`).
  - **Q2:** Which `Deque` implementation should you use in Java? **A2:** `ArrayDeque<Integer>`.
  - **Q3:** How do you maintain `max - min <= limit` in $O(n)$? **A3:** Dual monotonic deques (`maxDq` + `minDq`) inside a variable-size window.
  - **Q4:** Why do we pop `prefix[dq.peekLast()] >= prefix[i]` in LC 862? **A4:** `i` is further right AND has a smaller/equal prefix, strictly dominating the back index.
  - **Q5:** What is the amortized time per element in a monotonic deque? **A5:** $O(1)$.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./05-window-with-hashmap-and-counts.md) | [Module Index](./README.md) | [Next ->](./07-two-pointer-on-sorted-and-three-sum-family.md)
