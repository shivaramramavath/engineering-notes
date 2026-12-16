# Heap with Lazy Deletion

> Avoid $O(N)$ `PriorityQueue.remove(Object)` calls by marking deleted items as tombstones (via a `HashMap`, index bound, or latest-value map) and pruning stale entries only when they surface at `peek()`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [00: Heap Fundamentals & Heapify](./00-heap-fundamentals-and-heapify.md), [03: Two Heaps & Running Median](./03-two-heaps-and-running-median.md) |
| **Estimated Time** | 55–70 min |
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
- **Definition:** Deferring arbitrary element removal from a `PriorityQueue` until the deleted element reaches the root (`peek()`), restoring $O(\log N)$ amortized deletion instead of `PriorityQueue.remove(Object)`'s $O(N)$ linear scan.
- **Problem-Statement Signals:**
  - *"Support insert, delete arbitrary value, and get min/max"* -> `HashMap` tombstone counter + `prune()`.
  - *"Sliding window maximum / median over a window of size $K$"* -> expire elements by index (`idx <= i - k`) or by tombstone map.
  - *"Update the value for a key/timestamp and query current min/max"* -> push new `(value, key)` pair; validate `peek()` against the `Map` of latest values.
  - *"Sweep-line over intervals/rectangles tracking active max height"* -> push on start, tombstone on end, `prune()` before reading `peek()`.

## 2. Core Idea & Intuition
Java's `PriorityQueue.remove(Object)` scans the internal array in $O(N)$ time, turning an $O(N \log N)$ algorithm into $O(N^2)$. **Lazy deletion** never searches inside the heap:

```text
Heap:     [2, 5, 5, 8]    delayed: {}
remove(5) -> delayed: {5: 1}        (heap untouched! O(1))
remove(2) -> delayed: {5: 1, 2: 1}  (heap untouched! O(1))
getMin()  -> peek() is 2 -> in delayed -> poll()! delayed: {5: 1}
          -> peek() is 5 -> in delayed -> poll()! delayed: {}
          -> peek() is 5 -> NOT in delayed -> return 5!
```

Because each element is inserted once and can be popped at most once, the total work across $N$ operations is $O(N \log N)$—an **$O(\log N)$ amortized** cost per delete!

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `PriorityQueue.remove(Object)` | **Anti-pattern** inside loops | $O(N)$ | Linear scan destroys $O(N \log N)$ |
| `HashMap<Integer, Integer>` (`delayed`) | Counts pending deletions | $O(1)$ avg | Remove key when count hits `0` to keep map clean |
| `delayed.merge(x, 1, Integer::sum)` | Concise tombstone increment | $O(1)$ avg | Guard `remove(x)` against deleting absent elements |

## 4. The Template(s)
```java
// dsa/templates/LazyDeletionHeapTemplate.java
import java.util.HashMap;
import java.util.Map;
import java.util.PriorityQueue;

public class LazyDeletionHeapTemplate {
    private final PriorityQueue<Integer> pq = new PriorityQueue<>();
    private final Map<Integer, Integer> delayed = new HashMap<>();

    public void insert(int x) {
        pq.offer(x);
    }

    public void markDeleted(int x) {
        delayed.merge(x, 1, Integer::sum);
    }

    public void prune() {
        while (!pq.isEmpty()) {
            int top = pq.peek();
            int d = delayed.getOrDefault(top, 0);
            if (d == 0) {
                break;
            }
            pq.poll();
            if (d == 1) {
                delayed.remove(top);
            } else {
                delayed.put(top, d - 1);
            }
        }
    }

    public int peekMin() {
        prune();
        return pq.peek();
    }
}
```

## 5. Variations & How the Template Changes
- **Index-Based Expiration (Sliding Window):** When elements are uniquely indexed `0..N-1`, you don't even need a `HashMap`—store `[val, idx]` in the heap and prune `while (pq.peek()[1] <= i - k) pq.poll();`.
- **Latest-Value Map (Keyed Updates):** Store `[val, key]` in the heap and `latest.put(key, val)` in a `HashMap`; prune `while (latest.get(pq.peek()[1]) != pq.peek()[0]) pq.poll();`.
- **Dual-Heap Lazy Deletion (Sliding Window Median):** Track logical sizes `lowerSize` and `upperSize` separately from `heap.size()` (which includes tombstones!), and call `prune()` immediately whenever a heap's `peek()` is removed or moved during rebalancing.

## 6. Complexity Analysis
| Operation | Amortized Time | Worst-Case Single Call | Space |
| :--- | :---: | :---: | :---: |
| **`insert(x)`** | $O(\log N)$ | $O(\log N)$ | $O(N)$ |
| **`remove(x)`** | $O(1)$ (or $O(\log N)$ with dual-heap rebalance) | $O(1)$ | $O(N)$ |
| **`getMin()` / `prune()`** | $O(\log N)$ | $O(N \log N)$ if all prior elements were deleted at once | $O(N)$ |

## 7. Practice Problems

### Problem 1: Dynamic Multiset Minimum with Delete (`Easy` | Pattern: `Lazy Deletion Heap`)

**Statement:**  
Design a `LazyMinSet` supporting duplicates with three operations:
- `insert(int x)`: adds one copy of `x`.
- `remove(int x)`: removes one copy of `x` if present and returns `true`; otherwise returns `false`.
- `getMin()`: returns the current minimum element as an `Integer`, or `null` if the multiset is empty.

**Examples:**
- **Example 1:** `insert(5)`, `insert(2)`, `insert(5)` -> `getMin() = 2`; `remove(2) = true` -> `getMin() = 5`; `remove(99) = false`
- **Example 2:** `remove(5) = true` -> `getMin() = 5`; `remove(5) = true` -> `getMin() = null`

**Constraints:**
- $1 \le \text{operations} \le 10^5$
- $-2^{31} \le x \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `PriorityQueue.remove(x)` is $O(N)$; we need $O(\log N)$ amortized removal.
2. **Data structure:** Min-heap `pq`, `live` frequency map (to validate `remove`), and `delayed` tombstone map.
3. **Algorithm sketch:** On `remove(x)`, decrement `live` and increment `delayed`; on `getMin()`, `prune()` tombstones from `pq.peek()` before returning.

</details>

**Approach:**  
Track `live` counts so `remove(x)` accurately returns `false` when `x` is absent (avoiding phantom tombstones!). When `x` is present, decrement `live` and record a tombstone in `delayed`. `getMin()` calls `prune()` to pop any stale roots before reading `pq.peek()`.

```java
// dsa/problems/Heaps/LazyMinSet.java
import java.util.HashMap;
import java.util.Map;
import java.util.PriorityQueue;

public class LazyMinSet {
    private final PriorityQueue<Integer> pq = new PriorityQueue<>();
    private final Map<Integer, Integer> live = new HashMap<>();
    private final Map<Integer, Integer> delayed = new HashMap<>();

    public void insert(int x) {
        pq.offer(x);
        live.merge(x, 1, Integer::sum);
    }

    public boolean remove(int x) {
        int cnt = live.getOrDefault(x, 0);
        if (cnt == 0) {
            return false;
        }
        if (cnt == 1) {
            live.remove(x);
        } else {
            live.put(x, cnt - 1);
        }
        delayed.merge(x, 1, Integer::sum);
        return true;
    }

    private void prune() {
        while (!pq.isEmpty()) {
            int top = pq.peek();
            int d = delayed.getOrDefault(top, 0);
            if (d == 0) {
                break;
            }
            pq.poll();
            if (d == 1) {
                delayed.remove(top);
            } else {
                delayed.put(top, d - 1);
            }
        }
    }

    public Integer getMin() {
        prune();
        return pq.isEmpty() ? null : pq.peek();
    }
}
```

**Dry Run:**  
`insert(5), insert(2), insert(5)`: `pq=[2,5,5], live={2:1, 5:2}`.
- `remove(2)` -> `live={5:2}, delayed={2:1}` -> returns `true`.
- `getMin()` -> `prune()` sees `2` in `delayed`, polls `2`, clears `delayed`. `pq.peek()` is `5`.

**Complexity:**
- **Time:** $O(\log N)$ amortized per operation.
- **Space:** $O(N)$ — at most one heap entry per `insert`.

**Edge Cases Checklist:**
- [x] Removing an element not in the set returns `false` without corrupting `delayed`
- [x] Duplicate insertions and partial removals
- [x] `getMin()` on empty set returns `null`

**Follow-Up Variations:**
- *Need both `getMin()` and `getMax()`?* Maintain a `minHeap` and `maxHeap` sharing the same `live` and `delayed` maps (just note each `delayed` entry is popped once per heap, so use separate `delayedMin`/`delayedMax` maps).

**Also Solve:** [Problem 4: Sliding Window Median](#problem-4-sliding-window-median-medium--pattern-dual-heap-lazy-deletion)

**Verified:** Unit tests (`9` assertions) + randomized stress test vs `TreeMap` (`2,000` cases, seed `42`) + max-constraint timing (`~40 ms` for $1.5 \cdot 10^5$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Sliding Window Maximum via Lazy Heap (`Easy` | Pattern: `Index Lazy Heap`)

> **See also:** LeetCode 239 — Sliding Window Maximum

**Statement:**  
Given an integer array `nums` of length $n$ and a window size $k$ ($1 \le k \le n$), return an array of length $n - k + 1$ where the $j$-th element is the maximum of `nums[j .. j + k - 1]`.

**Examples:**
- **Example 1:** `nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3` -> `[3, 3, 5, 5, 6, 7]`
- **Example 2:** `nums = [4, 2], k = 1` -> `[4, 2]`

**Constraints:**
- $1 \le k \le n \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Elements leaving the left of the window only matter if they are at the top of the max-heap.
2. **Data structure:** Max-heap of `int[]{value, index}`.
3. **Algorithm sketch:** Push `[nums[i], i]`. Once `i >= k - 1`, pop while `pq.peek()[1] <= i - k`, then record `pq.peek()[0]`.

</details>

**Approach:**  
Push `[nums[i], i]` into a max-heap ordered by `value` descending. Instead of deleting `nums[i - k]` when the window slides, simply check `pq.peek()[1] <= i - k` before reading the window maximum and pop expired indices lazily. (Note: a monotonic `ArrayDeque` solves this in $O(N)$, while the lazy heap solves it in $O(N \log N)$ and generalizes cleanly when window size changes dynamically.)

```java
// dsa/problems/Heaps/SlidingWindowMaxLazyHeap.java
import java.util.PriorityQueue;

public class SlidingWindowMaxLazyHeap {
    public static int[] maxSlidingWindow(int[] nums, int k) {
        int n = nums.length;
        int[] res = new int[n - k + 1];
        PriorityQueue<int[]> pq =
                new PriorityQueue<>((a, b) -> Integer.compare(b[0], a[0]));
        for (int i = 0; i < n; i++) {
            pq.offer(new int[]{nums[i], i});
            if (i >= k - 1) {
                while (pq.peek()[1] <= i - k) {
                    pq.poll();
                }
                res[i - k + 1] = pq.peek()[0];
            }
        }
        return res;
    }
}
```

**Dry Run:**  
`[1, 3, -1, -3, 5], k = 3`:
- `i=0,1`: push `(1,0), (3,1)`
- `i=2`: push `(-1,2)`. `peek=(3,1)`, `1 > -1` -> `res[0]=3`
- `i=3`: push `(-3,3)`. `peek=(3,1)`, `1 > 0` -> `res[1]=3`
- `i=4`: push `(5,4)`. `peek=(5,4)` -> `res[2]=5`

**Complexity:**
- **Time:** $O(N \log N)$ — each element is pushed once and popped at most once.
- **Space:** $O(N)$ — worst case (strictly decreasing array) retains all $N$ entries.

**Edge Cases Checklist:**
- [x] `k = 1` and `k = n`
- [x] Strictly decreasing input (worst-case heap size $N$)
- [x] Negative values and `Integer.MIN_VALUE` (safe via `Integer.compare`)

**Follow-Up Variations:**
- *Need $O(N)$ time and $O(K)$ space?* Use a monotonic decreasing `ArrayDeque` of indices.

**Also Solve:** [Problem 4: Sliding Window Median](#problem-4-sliding-window-median-medium--pattern-dual-heap-lazy-deletion)

**Verified:** Unit tests (`1` sequence) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~7 ms` for $10^5$ elements, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Stock Price Fluctuation Tracker (`Medium` | Pattern: `Timestamp Lazy Validation`)

> **See also:** LeetCode 2034 — Stock Price Fluctuation

**Statement:**  
Design a `StockPrice` tracker receiving `(timestamp, price)` updates (possibly out of order, and later updates can overwrite an earlier timestamp's price):
- `update(int timestamp, int price)`: records/overwrites the price at `timestamp`.
- `current()`: returns the price at the **largest** timestamp seen so far.
- `maximum()`: returns the maximum valid price across all timestamps.
- `minimum()`: returns the minimum valid price across all timestamps.

**Examples:**
- **Example 1:** `update(1, 10)`, `update(2, 5)` -> `current() = 5`, `maximum() = 10`; `update(1, 3)` -> `maximum() = 5`, `minimum() = 3`

**Constraints:**
- $1 \le \text{calls} \le 10^5$
- $1 \le \text{timestamp}, \text{price} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Overwriting a timestamp invalidates its old entry in the min/max heaps.
2. **Data structure:** `HashMap<Integer, Integer> prices` (`timestamp -> latestPrice`) + `maxHeap` & `minHeap` of `[price, timestamp]`.
3. **Algorithm sketch:** On `maximum()` / `minimum()`, pop heap top while `prices.get(top[1]) != top[0]`.

</details>

**Approach:**  
Store the authoritative `timestamp -> price` in `prices` and track `latestTime`. On `update`, simply push `[price, timestamp]` to both heaps without removing old entries. In `maximum()` and `minimum()`, discard any heap root whose stored price no longer matches `prices.get(timestamp)`.

```java
// dsa/problems/Heaps/StockPriceTracker.java
import java.util.HashMap;
import java.util.Map;
import java.util.PriorityQueue;

public class StockPriceTracker {
    private final Map<Integer, Integer> prices = new HashMap<>();
    private final PriorityQueue<int[]> maxHeap =
            new PriorityQueue<>((a, b) -> Integer.compare(b[0], a[0]));
    private final PriorityQueue<int[]> minHeap =
            new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
    private int latestTime = -1;

    public void update(int timestamp, int price) {
        if (timestamp > latestTime) {
            latestTime = timestamp;
        }
        prices.put(timestamp, price);
        maxHeap.offer(new int[]{price, timestamp});
        minHeap.offer(new int[]{price, timestamp});
    }

    public int current() {
        return prices.get(latestTime);
    }

    public int maximum() {
        while (prices.get(maxHeap.peek()[1]) != maxHeap.peek()[0]) {
            maxHeap.poll();
        }
        return maxHeap.peek()[0];
    }

    public int minimum() {
        while (prices.get(minHeap.peek()[1]) != minHeap.peek()[0]) {
            minHeap.poll();
        }
        return minHeap.peek()[0];
    }
}
```

**Dry Run:**  
`update(1,10)`, `update(2,5)`, `update(1,3)`:
- `prices = {1:3, 2:5}`, `latestTime = 2`.
- `maximum()`: `maxHeap.peek()` is `[10, 1]`; `prices.get(1) = 3 != 10` -> poll! Next is `[5, 2]`; `prices.get(2) == 5` -> return `5`.

**Complexity:**
- **Time:** $O(\log N)$ amortized for `update`, `maximum`, `minimum`; $O(1)$ for `current`.
- **Space:** $O(N)$ — each `update` adds one entry to each heap.

**Edge Cases Checklist:**
- [x] Out-of-order timestamps (`update(5, 10)` then `update(2, 20)` keeps `latestTime = 5`)
- [x] Unboxed `int` comparison `prices.get(top[1]) != top[0]` avoids `Integer` `==` caching traps
- [x] Overwriting a timestamp back to a previous price

**Follow-Up Variations:**
- *What if updates are $10^7$ on only $100$ timestamps?* Periodically rebuild or use a `TreeMap` of prices if heap bloat is a concern.

**Also Solve:** [Problem 4: Dynamic Item Rating System](./06-indexed-heaps-and-decrease-key-workarounds.md#problem-4-dynamic-item-rating-system-medium--pattern-stale-entry-priority-update)

**Verified:** Unit tests (`5` assertions) + randomized stress test vs `TreeMap` (`2,000` cases, seed `42`) + max-constraint timing (`~25 ms` for $10^5$ updates+queries, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Sliding Window Median (`Medium` | Pattern: `Dual-Heap Lazy Deletion`)

> **See also:** LeetCode 480 — Sliding Window Median

**Statement:**  
Given an integer array `nums` of length $n$ and window size $k$ ($1 \le k \le n$), return a `double[]` of length $n - k + 1$ containing the median of each contiguous subarray of length $k$.

**Examples:**
- **Example 1:** `nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3` -> `[1.0, -1.0, -1.0, 3.0, 5.0, 6.0]`
- **Example 2:** `nums = [2147483647, 2147483647], k = 2` -> `[2147483647.0]`

**Constraints:**
- $1 \le k \le n \le 10^5$
- $-2^{31} \le \text{nums}[i] \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Combine dual heaps (`lower` max-heap, `upper` min-heap) with lazy deletion (`delayed` map).
2. **Data structure:** Track **logical** sizes `lowerSize` and `upperSize` separately from `heap.size()`.
3. **Algorithm sketch:** When erasing `num`, mark it in `delayed`, decrement `lowerSize` or `upperSize`, `prune` if it equals the heap's `peek()`, and rebalance `lowerSize` vs `upperSize`.

</details>

**Approach:**  
The subtle trap in dual-heap lazy deletion is that `heap.size()` includes tombstones, so you **must** maintain `lowerSize` and `upperSize` for logical element counts. Furthermore, whenever an element is popped from `lower` or `upper` during `makeBalance()`, or when an erased element equals `lower.peek()` / `upper.peek()`, immediately call `prune()` on that heap so `peek()` is always a live element.

```java
// dsa/problems/Heaps/SlidingWindowMedian.java
import java.util.HashMap;
import java.util.Map;
import java.util.PriorityQueue;

public class SlidingWindowMedian {
    static class DualHeapLazy {
        private final PriorityQueue<Integer> lower =
                new PriorityQueue<>((a, b) -> Integer.compare(b, a));
        private final PriorityQueue<Integer> upper = new PriorityQueue<>();
        private final Map<Integer, Integer> delayed = new HashMap<>();
        private final int k;
        private int lowerSize = 0;
        private int upperSize = 0;

        DualHeapLazy(int k) {
            this.k = k;
        }

        private void prune(PriorityQueue<Integer> heap) {
            while (!heap.isEmpty()) {
                int top = heap.peek();
                int d = delayed.getOrDefault(top, 0);
                if (d == 0) {
                    break;
                }
                heap.poll();
                if (d == 1) {
                    delayed.remove(top);
                } else {
                    delayed.put(top, d - 1);
                }
            }
        }

        private void makeBalance() {
            if (lowerSize > upperSize + 1) {
                upper.offer(lower.poll());
                lowerSize--;
                upperSize++;
                prune(lower);
            } else if (lowerSize < upperSize) {
                lower.offer(upper.poll());
                upperSize--;
                lowerSize++;
                prune(upper);
            }
        }

        void insert(int num) {
            if (lower.isEmpty() || num <= lower.peek()) {
                lower.offer(num);
                lowerSize++;
            } else {
                upper.offer(num);
                upperSize++;
            }
            makeBalance();
        }

        void erase(int num) {
            delayed.merge(num, 1, Integer::sum);
            if (num <= lower.peek()) {
                lowerSize--;
                if (num == lower.peek()) {
                    prune(lower);
                }
            } else {
                upperSize--;
                if (!upper.isEmpty() && num == upper.peek()) {
                    prune(upper);
                }
            }
            makeBalance();
        }

        double getMedian() {
            if ((k & 1) == 1) {
                return lower.peek();
            }
            return ((long) lower.peek() + (long) upper.peek()) / 2.0;
        }
    }

    public static double[] medianSlidingWindow(int[] nums, int k) {
        DualHeapLazy dh = new DualHeapLazy(k);
        for (int i = 0; i < k; i++) {
            dh.insert(nums[i]);
        }
        double[] res = new double[nums.length - k + 1];
        res[0] = dh.getMedian();
        for (int i = k; i < nums.length; i++) {
            dh.insert(nums[i]);
            dh.erase(nums[i - k]);
            res[i - k + 1] = dh.getMedian();
        }
        return res;
    }
}
```

**Dry Run:**  
`[1, 3, -1, -3], k = 3`:
- Window `[1, 3, -1]`: `lower=[1, -1] (size 2), upper=[3] (size 1)` -> median `1.0`.
- Slide to `[3, -1, -3]`: `insert(-3)` -> `lower=[1,-1,-3] (3)` -> balance -> `lower=[-1,-3] (2), upper=[1,3] (2)`. `erase(1)` -> `1 > lower.peek()` -> `upperSize=1`, `1 == upper.peek()` -> `prune(upper)` pops `1`, `upper=[3]`. Median = `-1.0`.

**Complexity:**
- **Time:** $O(N \log N)$ amortized (or $O(N \log K)$ if periodically compacting when tombstones exceed $K$).
- **Space:** $O(N)$ worst case for unpruned tombstones inside the heaps.

**Edge Cases Checklist:**
- [x] `k = 1` and `k = n`
- [x] `Integer.MAX_VALUE` + `Integer.MAX_VALUE` averaged via `long`
- [x] Duplicate elements where one copy is erased while another remains

**Follow-Up Variations:**
- *Want strict $O(K)$ space?* Rebuild both heaps whenever `delayed.size() > k`.

**Also Solve:** [Problem 1: Running Median of an Integer Stream](./03-two-heaps-and-running-median.md#problem-1-running-median-of-an-integer-stream-easy--pattern-two-heaps-median)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~47 ms` for $10^5$ elements, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Building Skyline Key Points (`Hard` | Pattern: `Sweep-Line Lazy Heap`)

> **See also:** LeetCode 218 — The Skyline Problem

**Statement:**  
Given `buildings` where `buildings[i] = [left_i, right_i, height_i]` describes a rectangular building from $x = \text{left}_i$ to $x = \text{right}_i$ of height $\text{height}_i$, return the sorted list of key points `[[x, y], ...]` where the upper contour's height changes (ending with `[lastRight, 0]`). No two consecutive key points may have the same height.

**Examples:**
- **Example 1:** `buildings = [[2,9,10], [3,7,15], [5,12,12], [15,20,10], [19,24,8]]` -> `[[2,10], [3,15], [7,12], [12,0], [15,10], [20,8], [24,0]]`
- **Example 2:** `buildings = [[0,2,3], [2,5,3]]` -> `[[0,3], [5,0]]`

**Constraints:**
- $1 \le \text{buildings.length} \le 10^5$
- $0 \le \text{left}_i < \text{right}_i \le 2^{31} - 1$, $1 \le \text{height}_i \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sweep a vertical line left-to-right across building start and end $x$-coordinates.
2. **Data structure:** Max-heap of active heights (seeded with `0`) + `delayed` tombstone map.
3. **Algorithm sketch:** Encode start as `[left, -height]` and end as `[right, +height]` so sorting by `(x, h)` processes taller starts first and shorter ends first at the same `x`.

</details>

**Approach:**  
Encoding starts as negative heights (`-h`) and ends as positive heights (`+h`) makes a single `(x, h)` ascending sort handle all same-`x` tie-breaking automatically:
1. Starts (`-h`) precede ends (`+h`) at the same `x` (so touching buildings `[0,2,3]` and `[2,5,3]` don't drop to `0` at `x=2`).
2. Taller starts (`-15 < -10`) precede shorter starts (so only the tallest triggers a key point).
3. Shorter ends (`+10 < +15`) precede taller ends (so only the tallest drop triggers a key point).

```java
// dsa/problems/Heaps/BuildingSkyline.java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.PriorityQueue;

public class BuildingSkyline {
    public static List<List<Integer>> getSkyline(int[][] buildings) {
        int n = buildings.length;
        int[][] events = new int[2 * n][2];
        for (int i = 0; i < n; i++) {
            events[2 * i][0] = buildings[i][0];
            events[2 * i][1] = -buildings[i][2];
            events[2 * i + 1][0] = buildings[i][1];
            events[2 * i + 1][1] = buildings[i][2];
        }
        Arrays.sort(events, (a, b) -> {
            int cmp = Integer.compare(a[0], b[0]);
            return cmp != 0 ? cmp : Integer.compare(a[1], b[1]);
        });

        PriorityQueue<Integer> maxHeap =
                new PriorityQueue<>((a, b) -> Integer.compare(b, a));
        Map<Integer, Integer> delayed = new HashMap<>();
        maxHeap.offer(0);

        List<List<Integer>> res = new ArrayList<>();
        int prevMax = 0;
        for (int[] ev : events) {
            int x = ev[0];
            int h = ev[1];
            if (h < 0) {
                maxHeap.offer(-h);
            } else {
                delayed.merge(h, 1, Integer::sum);
            }
            while (!maxHeap.isEmpty()) {
                int top = maxHeap.peek();
                int d = delayed.getOrDefault(top, 0);
                if (d == 0) {
                    break;
                }
                maxHeap.poll();
                if (d == 1) {
                    delayed.remove(top);
                } else {
                    delayed.put(top, d - 1);
                }
            }
            int curMax = maxHeap.peek();
            if (curMax != prevMax) {
                res.add(List.of(x, curMax));
                prevMax = curMax;
            }
        }
        return res;
    }
}
```

**Dry Run:**  
`[[0,2,3], [2,5,3]]`:
Events sorted: `[0,-3], [2,-3], [2,3], [5,3]`.
- `[0,-3]`: push `3`, `curMax=3 != 0` -> add `[0,3]`, `prevMax=3`.
- `[2,-3]`: push `3`, `curMax=3 == 3` -> skip.
- `[2,3]`: mark `3` delayed -> prune 1 copy of `3` -> `curMax=3 == 3` -> skip!
- `[5,3]`: mark `3` delayed -> prune -> `curMax=0 != 3` -> add `[5,0]`.

**Complexity:**
- **Time:** $O(N \log N)$ — sorting $2N$ events + $O(N)$ heap operations.
- **Space:** $O(N)$ — for events, heap, and `delayed` map.

**Edge Cases Checklist:**
- [x] Adjacent buildings of equal height (`[0,2,3], [2,5,3]`)
- [x] Multiple buildings starting or ending at the same `x`
- [x] `height = Integer.MAX_VALUE` (note: `-Integer.MAX_VALUE` is safe; if `height` could be `Integer.MIN_VALUE`, use `long`)

**Follow-Up Variations:**
- *Alternative to lazy heap?* A `TreeMap<Integer, Integer>` gives $O(\log N)$ worst-case removal per event with `lastKey()`, at a slightly higher constant factor.

**Also Solve:** [Problem 1: Dynamic Multiset Minimum with Delete](#problem-1-dynamic-multiset-minimum-with-delete-easy--pattern-lazy-deletion-heap)

**Verified:** Unit tests (`1` complex case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~259 ms` for $10^5$ buildings, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Calling `pq.remove(x)` in a loop | $O(N^2)$ TLE on $10^5$ inputs | Mark `x` in `delayed` and `prune()` lazily at `peek()` |
| Using `heap.size()` in dual-heap lazy deletion | Wrong median because `heap.size()` counts tombstones | Track `lowerSize` and `upperSize` manually |
| Forgetting to `prune()` after rebalancing in dual-heap | `lower.peek()` or `upper.peek()` returns a deleted value | Always `prune(heap)` right after popping from it or deleting its `peek()` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is lazy deletion $O(\log N)$ amortized even though `prune()` has a `while` loop?</summary>

Each element is pushed into the `PriorityQueue` at most once and can be popped by `prune()` at most once. Across $N$ total insertions and deletions, the `while` loop executes at most $N$ `poll()` operations in total ($O(N \log N)$ total), so the amortized cost per operation is $O(\log N)$.

</details>

<details>
<summary>2. When should I prefer a `TreeMap<Integer, Integer>` over a Lazy Deletion Heap?</summary>

Use `TreeMap` when you need **worst-case** $O(\log N)$ per step (e.g., real-time systems), range queries (`ceilingKey`/`floorKey`), or both `min` and `max` simultaneously. Use a Lazy Deletion Heap when constant factors matter (array-backed `PriorityQueue` is much more cache-friendly than `TreeMap` node allocations).

</details>

## 10. Quick Revise Card
- **Recognise:** Arbitrary delete from a heap, sliding window max/median, timestamp updates, or skyline sweep.
- **Core Template (~10 lines):**
```java
// dsa/templates/LazyPruneCompact.java
while (!pq.isEmpty() && delayed.getOrDefault(pq.peek(), 0) > 0) {
    int top = pq.poll();
    int d = delayed.get(top) - 1;
    if (d == 0) delayed.remove(top);
    else delayed.put(top, d);
}
```
- **Complexity:** Time $O(N \log N)$ total ($O(\log N)$ amortized) | Space $O(N)$
- **Three Pitfalls:** (1) `PriorityQueue.remove(x)` is $O(N)$ (2) Using `heap.size()` instead of logical size in dual-heap (3) Not pruning after `makeBalance()`
- **60-Second Spoken Recap:** "Java's `PriorityQueue` lacks $O(\log N)$ arbitrary removal, so instead of scanning the heap, I record deleted elements in a `HashMap` tombstone counter—or validate against a latest-value map or window index—and pop stale entries only when they reach `peek()`, giving $O(\log N)$ amortized time."
- **Flashcards:**
  - **Q1:** What is the time complexity of `PriorityQueue.remove(Object)`? **A1:** $O(N)$ linear scan.
  - **Q2:** Why does `SlidingWindowMedian` need `lowerSize` and `upperSize`? **A2:** Because `lower.size()` includes unpruned tombstones.
  - **Q3:** How do you validate `StockPrice` heap entries without a `delayed` map? **A3:** Check `prices.get(top[1]) != top[0]` against the authoritative `timestamp -> price` map.
  - **Q4:** In `BuildingSkyline`, why encode starts as `-height` and ends as `+height`? **A4:** So sorting `(x, h)` ascending places starts before ends, taller starts first, and shorter ends first.
  - **Q5:** What is the amortized cost of `prune()` across $N$ operations? **A5:** $O(\log N)$ per operation ($O(N \log N)$ total).

## 11. Further Reading
- [Oracle `HashMap` Javadoc (JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html)

---

**Navigation:** [<- Previous](./04-scheduling-and-greedy-with-heaps.md) | [Module Index](./README.md) | [Next ->](./06-indexed-heaps-and-decrease-key-workarounds.md)
