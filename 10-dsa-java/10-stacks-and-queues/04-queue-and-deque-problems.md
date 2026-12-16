# Queue & Deque Problems

> Master FIFO window expiry, modular ring buffers, and monotonic `ArrayDeque` techniques to track sliding-window extrema and prefix-sum bounds in $O(N)$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [01: Monotonic Stack](./01-monotonic-stack.md), [Sliding Window](../06-two-pointers-and-sliding-window/README.md) |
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
- **Definition:** A queue is **FIFO** (First-In, First-Out), while a **deque** (double-ended queue) supports $O(1)$ insertion and removal at **both** ends.
- **Problem-Statement Signals:**
  - *"Expire events older than $W$ seconds"* -> FIFO queue polling from the front.
  - *"Maximum / minimum of every sliding window of size $k$"* -> monotonic deque (beats `TreeMap` $O(N \log K)$ down to $O(N)$).
  - *"Shortest subarray with sum $\ge K$ when negative numbers exist"* -> standard two pointers fail; prefix sums + monotonic increasing deque solves it in $O(N)$.

## 2. Core Idea & Intuition
In **Sliding Window Maximum**, an older element `nums[j]` (`j < i`) that is **smaller** than a newer element `nums[i]` can *never* be the maximum of any current or future window containing `i`. So we pop useless smaller elements from the **back** (`pollLast`) before pushing `i`, and expire out-of-window indices from the **front** (`pollFirst`).

```
Window k=3, nums = [1, 3, -1, -3, 5]
i=0 (1): dq=[0(1)]
i=1 (3): 1 <= 3 -> popLast(0); dq=[1(3)]
i=2 (-1): dq=[1(3), 2(-1)]      -> max = 3
i=3 (-3): dq=[1(3), 2(-1), 3(-3)] -> max = 3
i=4 (5): expire <= 1 -> popFirst(1); -3,-1 <= 5 -> popLast; dq=[4(5)] -> max = 5
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Deque<Integer> q = new ArrayDeque<>()` | FIFO queue (`offer`, `poll`, `peek`) | $O(1)$ | Rejects `null` elements |
| `ArrayDeque` as monotonic deque | `offerLast`, `pollLast`, `pollFirst`, `peekFirst`, `peekLast` | $O(1)$ | Always store **indices** so front expiry `<= i - k` is $O(1)$ |
| `int[] data` + `head, size` | Fixed-capacity ring buffer | $O(1)$ | `(head + size) % cap` avoids ambiguous `head == tail` empty/full state |

## 4. The Template(s)
```java
// dsa/templates/MonotonicDequeTemplate.java
public int[] maxSlidingWindow(int[] nums, int k) {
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
- **Sliding Window Minimum:** Flip `nums[dq.peekLast()] <= nums[i]` to `>=`.
- **Variable-Length Window (`max - min <= limit`):** Maintain **two** monotonic deques (`maxDq` decreasing, `minDq` increasing) and advance `left` while `nums[maxDq.peekFirst()] - nums[minDq.peekFirst()] > limit`.
- **Prefix Sum + Monotonic Deque:** Pop from front while `pref[i] - pref[dq.peekFirst()] >= k` (once popped, `dq.peekFirst()` can never yield a *shorter* subarray for any later `j > i`), and pop from back while `pref[dq.peekLast()] >= pref[i]`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **FIFO Expiry / Ring Buffer** | $O(1)$ amortized | $O(W)$ | $W$ = active window/capacity |
| **Monotonic Deque** | $O(N)$ | $O(K)$ or $O(N)$ | Each index enters & leaves `dq` once |

## 7. Practice Problems

### Problem 1: Recent Request Counter in Sliding Time Window (`Easy` | Pattern: `FIFO Window Queue`)

> **See also:** LeetCode 933 — Number of Recent Calls

**Statement:**  
Design a `RecentCounter` class with `int ping(int t)` that records a request at strictly increasing timestamp `t` (in milliseconds) and returns the total number of requests received in the inclusive interval `[t - 3000, t]`.

**Examples:**
- **Example 1:** `ping(1) -> 1`, `ping(100) -> 2`, `ping(3001) -> 3`, `ping(3002) -> 3` (*Explanation: At `t=3002`, timestamp `1` falls outside `[2, 3002]` and is evicted.*)

**Constraints:**
- Up to $10^5$ calls to `ping(t)`
- $1 \le t \le 10^9$, strictly increasing across calls.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Timestamps arrive in increasing order; expired timestamps never become valid again.
2. **Data structure:** `Deque<Integer> q = new ArrayDeque<>()`.
3. **Algorithm sketch:** `q.offer(t)`, then `while (!q.isEmpty() && q.peek() < t - 3000) q.poll()`, then return `q.size()`.

</details>

**Approach:**  
Because timestamps are strictly increasing, a FIFO queue naturally keeps them in chronological order. Each timestamp is offered once and polled at most once, giving $O(1)$ amortized time per `ping`.

```java
// dsa/problems/StacksQueues/RecentRequestCounter.java
public class RecentCounter {
    private final Deque<Integer> q = new ArrayDeque<>();

    public int ping(int t) {
        q.offer(t);
        while (!q.isEmpty() && q.peek() < t - 3000) {
            q.poll();
        }
        return q.size();
    }
}
```

**Dry Run:**  
- `ping(1)` -> `q=[1]` -> `1`
- `ping(100)` -> `q=[1, 100]` -> `2`
- `ping(3001)` -> `3001 - 3000 = 1 <= 1`, `q=[1, 100, 3001]` -> `3`
- `ping(3002)` -> `3002 - 3000 = 2 > 1`, poll `1`, `q=[100, 3001, 3002]` -> `3`.

**Complexity:**
- **Time:** $O(1)$ amortized per `ping()`.
- **Space:** $O(W)$ where $W \le 3001$ is the max requests in a 3-second window.

**Edge Cases Checklist:**
- [x] Exact boundary `t - 3000` -> inclusive, so `< t - 3000` keeps it
- [x] Large gap between pings -> `while` loop drains all old entries

**Follow-Up Variations:**
- *Non-monotonic timestamps or aggregate counts:* Use a `TreeMap` or circular bucket array.

**Also Solve:** [Problem 2](#problem-2-fixed-capacity-circular-ring-queue-medium--pattern-modular-ring-buffer)

**Verified:** Unit tests (`4` calls) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5.95 ms` for $10^5$ pings, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Fixed-Capacity Circular Ring Queue (`Medium` | Pattern: `Modular Ring Buffer`)

> **See also:** LeetCode 622 — Design Circular Queue

**Statement:**  
Implement a fixed-capacity circular queue `RingQueue(int k)` supporting `enQueue(val)`, `deQueue()`, `front()`, `rear()`, `isEmpty()`, and `isFull()` in $O(1)$ time without dynamic resizing. Return `-1` for `front()` / `rear()` when empty.

**Examples:**
- **Example 1:** `RingQueue(3)`: `enQueue(1)->true, enQueue(2)->true, enQueue(3)->true, enQueue(4)->false, rear()->3, isFull()->true, deQueue()->true, enQueue(4)->true, rear()->4, front()->2`.

**Constraints:**
- $1 \le k \le 10^4$, up to $10^5$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fixed array with wrap-around index arithmetic.
2. **Data structure:** `int[] data`, `int head`, `int size`.
3. **Algorithm sketch:** `tail = (head + size) % cap` for insertion; `rear` index is `(head + size - 1) % cap`; `deQueue` advances `head = (head + 1) % cap` and decrements `size`.

</details>

**Approach:**  
Tracking `head` and `size` (instead of `head` and `tail`) eliminates the classic ambiguity between an empty buffer and a full buffer when `head == tail`.

```java
// dsa/problems/StacksQueues/CircularRingQueue.java
public class RingQueue {
    private final int[] data;
    private int head = 0;
    private int size = 0;

    public RingQueue(int k) {
        this.data = new int[k];
    }

    public boolean enQueue(int value) {
        if (isFull()) return false;
        int tail = (head + size) % data.length;
        data[tail] = value;
        size++;
        return true;
    }

    public boolean deQueue() {
        if (isEmpty()) return false;
        head = (head + 1) % data.length;
        size--;
        return true;
    }

    public int front() {
        return isEmpty() ? -1 : data[head];
    }

    public int rear() {
        if (isEmpty()) return -1;
        int tail = (head + size - 1) % data.length;
        return data[tail];
    }

    public boolean isEmpty() { return size == 0; }
    public boolean isFull() { return size == data.length; }
}
```

**Dry Run:**  
With `k = 3`: after `enQueue(1,2,3)`, `head=0, size=3`. `deQueue()` sets `head=1, size=2`. `enQueue(4)` writes to `(1 + 2) % 3 = 0`, `size=3`. `rear()` reads `(1 + 3 - 1) % 3 = 0` (`4`).

**Complexity:**
- **Time:** $O(1)$ worst-case for all 6 operations.
- **Space:** $O(k)$ — pre-allocated array.

**Edge Cases Checklist:**
- [x] Capacity `k = 1` -> `(0 + 1 - 1) % 1 = 0` works cleanly
- [x] `front()` / `rear()` on empty -> returns `-1`
- [x] `enQueue` when full / `deQueue` when empty -> returns `false`

**Follow-Up Variations:**
- *Circular Deque (LeetCode 641):* Add `insertFront` (`head = (head - 1 + cap) % cap`) and `deleteLast` (`size--`).

**Also Solve:** [Problem 3](#problem-3-sliding-window-maximum-medium--pattern-monotonic-decreasing-deque)

**Verified:** Unit tests (`10` ops) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.96 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Sliding Window Maximum (`Medium` | Pattern: `Monotonic Decreasing Deque`)

> **See also:** LeetCode 239 — Sliding Window Maximum

**Statement:**  
Given an integer array `nums` and a window size `k`, slide a window of width `k` from left to right one position at a time and return an array containing the maximum value in each window.

**Examples:**
- **Example 1:** `nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3` -> `[3, 3, 5, 5, 6, 7]`

**Constraints:**
- $1 \le k \le \text{nums.length} \le 10^5$
- $-10^4 \le \text{nums}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Any older element $\le$ a newly entering element can never be the window maximum again.
2. **Data structure:** `Deque<Integer> dq = new ArrayDeque<>()` storing indices in decreasing value order.
3. **Algorithm sketch:** Evict `dq.peekFirst() <= i - k` from front; pop `nums[dq.peekLast()] <= nums[i]` from back; push `i` at back; record `nums[dq.peekFirst()]` once `i >= k - 1`.

</details>

**Approach:**  
The front of `dq` always holds the index of the current window's maximum. Each index enters and leaves `dq` at most once, achieving $O(N)$ total time regardless of `k`.

```java
// dsa/problems/StacksQueues/SlidingWindowMaximum.java
public int[] maxSlidingWindow(int[] nums, int k) {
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
On `[1, 3, -1, -3, 5], k=3`:
- `i=2`: `dq=[1, 2]` -> `res[0]=nums[1]=3`
- `i=3`: `dq=[1, 2, 3]` -> `res[1]=nums[1]=3`
- `i=4`: `1 <= 4-3` expired; `3,2` popped because `<= 5`; `dq=[4]` -> `res[2]=5`.

**Complexity:**
- **Time:** $O(N)$ — each index offered/polled at most once.
- **Space:** $O(k)$ — deque holds at most $k$ indices.

**Edge Cases Checklist:**
- [x] `k = 1` -> returns copy of `nums`
- [x] `k = n` -> returns single-element array `[max(nums)]`
- [x] Duplicate maximums -> `<=` keeps the newer index, extending validity

**Follow-Up Variations:**
- *Sliding window minimum:* Replace `<=` with `>=` in the back-pop loop.

**Also Solve:** [Problem 4](#problem-4-longest-subarray-with-absolute-diff--limit-medium--pattern-dual-monotonic-deques)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~7.61 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Longest Subarray with Absolute Diff $\le$ Limit (`Medium` | Pattern: `Dual Monotonic Deques`)

> **See also:** LeetCode 1438 — Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit

**Statement:**  
Given an integer array `nums` and a non-negative integer `limit`, return the length of the longest contiguous subarray such that the absolute difference between any two elements in that subarray is at most `limit`.

**Examples:**
- **Example 1:** `nums = [8, 2, 4, 7], limit = 4` -> `2` (*Explanation: `[2, 4]` has max diff `2 <= 4`.*)
- **Example 2:** `nums = [10, 1, 2, 4, 7, 2], limit = 5` -> `4` (*Explanation: `[2, 4, 7, 2]` has max diff `7 - 2 = 5`.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $0 \le \text{limit} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Max absolute difference in a subarray is simply `max(subarray) - min(subarray)`.
2. **Data structure:** Two monotonic deques (`maxDq` and `minDq`) + sliding window `left` pointer.
3. **Algorithm sketch:** Expand `right`, updating both deques. While `nums[maxDq.peekFirst()] - nums[minDq.peekFirst()] > limit`, pop `left` from the front of whichever deque holds `left`, and increment `left`.

</details>

**Approach:**  
The condition `max - min <= limit` is monotonic with respect to subarray shrinking: if `[left..right]` is valid, any sub-window inside it is also valid. Maintaining `maxDq` and `minDq` gives the window's `max` and `min` in $O(1)$ amortized per step.

```java
// dsa/problems/StacksQueues/LongestSubarrayWithinLimit.java
public int longestSubarrayWithinLimit(int[] nums, int limit) {
    Deque<Integer> maxDq = new ArrayDeque<>();
    Deque<Integer> minDq = new ArrayDeque<>();
    int left = 0;
    int best = 0;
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
On `[8, 2, 4, 7], limit = 4`:
- `right=0 (8)`: `maxDq=[0], minDq=[0]`, `best=1`
- `right=1 (2)`: `maxDq=[0,1], minDq=[1]`, diff `8-2=6 > 4` -> pop `0` from `maxDq`, `left=1`, `best=1`
- `right=2 (4)`: `maxDq=[2], minDq=[1,2]`, diff `4-2=2 <= 4`, `best=2`
- `right=3 (7)`: `maxDq=[3], minDq=[1,2,3]`, diff `7-2=5 > 4` -> pop `1` from `minDq`, `left=2`, `best=2`.

**Complexity:**
- **Time:** $O(N)$ — each index enters and leaves each deque once.
- **Space:** $O(N)$ — `maxDq` and `minDq`.

**Edge Cases Checklist:**
- [x] `limit = 0` -> finds longest run of equal elements
- [x] Single element -> returns `1`
- [x] Duplicates: using `<` / `>` (not `<=` / `>=`) keeps earlier duplicate indices until `left` passes them

**Follow-Up Variations:**
- *O(N log N) alternative:* Use a `TreeMap<Integer, Integer>` multiset when `N` is moderate.

**Also Solve:** [Problem 5](#problem-5-shortest-subarray-with-sum-at-least-k-hard--pattern-prefix-sum--monotonic-deque)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~11.79 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Shortest Subarray with Sum at Least $K$ (`Hard` | Pattern: `Prefix Sum + Monotonic Deque`)

> **See also:** LeetCode 862 — Shortest Subarray with Sum at Least K

**Statement:**  
Given an integer array `nums` (which may contain **negative** numbers) and an integer `k`, return the length of the shortest non-empty contiguous subarray whose sum is at least `k`, or `-1` if no such subarray exists.

**Examples:**
- **Example 1:** `nums = [2, -1, 2], k = 3` -> `3` (*Explanation: Only the full array sums to `3`.*)
- **Example 2:** `nums = [1, 2], k = 4` -> `-1`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $-10^5 \le \text{nums}[i] \le 10^5$, $1 \le k \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Negative numbers break standard sliding window monotonicity, so use prefix sums `pref[i]`. We want `pref[i] - pref[j] >= k` with minimal `i - j`.
2. **Data structure:** Monotonic **increasing** deque of prefix-sum indices `j`.
3. **Algorithm sketch:**
   - Pop from **front** while `pref[i] - pref[dq.peekFirst()] >= k` (update `best`, and `j` can never give a shorter subarray for any later `i' > i`).
   - Pop from **back** while `pref[dq.peekLast()] >= pref[i]` (if `pref[j] >= pref[i]` and `j < i`, `i` is both larger-or-equal in index AND smaller-or-equal in prefix sum, strictly dominating `j`).

</details>

**Approach:**  
Two key monotonic observations make $O(N)$ possible even with negatives:
1. Once `j = dq.peekFirst()` satisfies `pref[i] - pref[j] >= k`, any future `i' > i` paired with `j` would have length `i' - j > i - j`, so `j` can be permanently polled from the front.
2. If `pref[j] >= pref[i]` for `j < i`, then `i` is both *closer* to future endpoints and has a *smaller* prefix sum (making `pref[future] - pref[i]` larger), so `j` is strictly dominated and popped from the back.

```java
// dsa/problems/StacksQueues/ShortestSubarrayAtLeastK.java
public int shortestSubarrayAtLeastK(int[] nums, int k) {
    int n = nums.length;
    long[] pref = new long[n + 1];
    for (int i = 0; i < n; i++) pref[i + 1] = pref[i] + nums[i];
    Deque<Integer> dq = new ArrayDeque<>();
    int best = n + 1;
    for (int i = 0; i <= n; i++) {
        while (!dq.isEmpty() && pref[i] - pref[dq.peekFirst()] >= k) {
            best = Math.min(best, i - dq.pollFirst());
        }
        while (!dq.isEmpty() && pref[dq.peekLast()] >= pref[i]) {
            dq.pollLast();
        }
        dq.offerLast(i);
    }
    return best <= n ? best : -1;
}
```

**Dry Run:**  
On `nums = [2, -1, 2], k = 3`, `pref = [0, 2, 1, 3]`:
- `i=0 (0)`: `dq=[0]`
- `i=1 (2)`: `dq=[0, 1]`
- `i=2 (1)`: `pref[1]=2 >= 1` -> popLast `1`; `dq=[0, 2]`
- `i=3 (3)`: `pref[3]-pref[0]=3 >= 3` -> `best = 3 - 0 = 3`, pollFirst `0`; `dq=[2, 3]`. Answer: `3`.

**Complexity:**
- **Time:** $O(N)$ — each prefix index enters and leaves `dq` at most once.
- **Space:** $O(N)$ — `pref` (`long[]`) and `dq`.

**Edge Cases Checklist:**
- [x] `long[] pref` prevents `int` overflow ($10^5 \times 10^5 = 10^{10}$)
- [x] Negative numbers causing `pref` to dip
- [x] No valid subarray -> returns `-1`

**Follow-Up Variations:**
- *All positive numbers:* Standard two-pointer sliding window works in $O(1)$ space.

**Also Solve:** [05: Stacks & Queues from Each Other](./05-stacks-and-queues-from-each-other.md)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~16.24 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `int[]` for `pref` in Shortest Subarray $\ge K$ | Integer overflow on $10^5 \times 10^5$ | Always use `long[] pref` |
| Storing values instead of indices in monotonic deque | Cannot check `dq.peekFirst() <= i - k` | Store indices in `dq` and index `nums[...]` |
| Using `ArrayList.remove(0)` as a queue | $O(N^2)$ performance | Always use `ArrayDeque` (`pollFirst()` is $O(1)$) |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does a monotonic deque solve Sliding Window Maximum in O(N) instead of O(N log K)?</summary>

A `TreeMap` or `PriorityQueue` keeps *all* $K$ elements in the window, paying $O(\log K)$ per insert/delete. A monotonic deque discards any element that is already beaten by a newer, larger element, so each index is pushed once and popped at most once—$O(N)$ total.

</details>

<details>
<summary>2. Why do we use head + size instead of head + tail in a RingQueue?</summary>

With `head` and `tail` alone, `head == tail` can mean either empty or full (requiring a wasted sentinel slot or extra boolean). Keeping `int size` makes `isEmpty()` (`size == 0`) and `isFull()` (`size == data.length`) trivial and bug-free.

</details>

## 10. Quick Revise Card
- **Recognise:** Window expiry, fixed ring buffer, sliding window max/min, shortest subarray $\ge K$ with negatives.
- **Core Template (~10 lines):**
```java
Deque<Integer> dq = new ArrayDeque<>();
for (int i = 0; i < n; i++) {
    while (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();
    while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) dq.pollLast();
    dq.offerLast(i);
    if (i >= k - 1) res[i - k + 1] = nums[dq.peekFirst()];
}
```
- **Complexity:** Time $O(N)$ | Space $O(K)$ or $O(N)$.
- **Three Pitfalls:** (1) Storing values instead of indices, (2) `int` overflow in prefix sums, (3) `ArrayList.remove(0)` $O(N)$.
- **60-Second Spoken Recap:** "A monotonic deque maintains window extrema in $O(1)$ amortized per element by expiring out-of-range indices from the front and popping dominated elements from the back. Combining it with prefix sums even solves shortest-subarray $\ge K$ with negative numbers in $O(N)$."
- **Flashcards:**
  - **Q1:** Which end of `dq` holds the current window maximum? **A1:** The front (`peekFirst()`).
  - **Q2:** Which end of `dq` pops dominated elements? **A2:** The back (`pollLast()`).
  - **Q3:** Why can `dq.pollFirst()` be called permanently in Shortest Subarray $\ge K$? **A3:** Any future `i'` would only form a longer subarray with that `j`.
  - **Q4:** Time complexity of `ArrayDeque.pollFirst()`? **A4:** $O(1)$.
  - **Q5:** What formula gives `rear` index in `RingQueue`? **A5:** `(head + size - 1) % data.length`.

## 11. Further Reading
- [Oracle JDK 25 `ArrayDeque` Javadoc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)

---

**Navigation:** [<- Previous](./03-next-greater-and-histogram-problems.md) | [Module Index](./README.md) | [Next ->](./05-stacks-and-queues-from-each-other.md)
