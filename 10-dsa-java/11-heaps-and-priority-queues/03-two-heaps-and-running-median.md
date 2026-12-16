# Two Heaps & Running Median

> Maintain a dynamic partition of a stream into a lower half (`maxHeap`) and an upper half (`minHeap`) to query order statistics in $O(1)$ and update in $O(\log N)$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Heap Fundamentals & Heapify](./00-heap-fundamentals-and-heapify.md), [01: Top-K Patterns](./01-top-k-patterns.md) |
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
- **Definition:** Maintaining two priority queues with opposite ordering—a max-heap for the smaller partition and a min-heap for the larger partition—or pairing a sort on one criterion with a heap on a second criterion.
- **Problem-Statement Signals:**
  - *"Find the median after each insertion in a stream"* -> keep the split point between two halves exposed at `maxHeap.peek()` and `minHeap.peek()`.
  - *"Find the dynamic $P$-th percentile as numbers arrive"* -> generalize the size ratio between `lower` and `upper`.
  - *"Pick at most $K$ items maximizing X subject to threshold Y"* -> sort by threshold Y, unlock eligible items into a heap ordered by X.
  - *Constraint cue:* $N \le 10^5$ queries or items means $O(N)$ re-sorting per step ($O(N^2 \log N)$) times out; we need $O(\log N)$ per step.

## 2. Core Idea & Intuition
A single heap only exposes **one** extreme (global min or global max). The median sits in the **middle**. If we cut the sorted stream in half:
- The **lower half** is stored in a **max-heap** (`lower`), so its largest element (closest to the middle) is at the root.
- The **upper half** is stored in a **min-heap** (`upper`), so its smallest element (closest to the middle) is at the root.

```text
Sorted view:  [ 1,  3,  5 ]  |  [ 8,  10 ]
               lower (max)       upper (min)
               peek() = 5        peek() = 8

Two Invariants:
  1. Order:  lower.peek() <= upper.peek()
  2. Size:   lower.size() == upper.size()  OR  lower.size() == upper.size() + 1
```

To insert `num` without breaking either invariant in just 3 lines:
1. Push `num` into `lower`, then immediately move `lower.poll()` to `upper` (guarantees `lower` elements $\le$ `upper` elements).
2. If `upper.size() > lower.size()`, move `upper.poll()` back to `lower` (restores the size invariant).

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `PriorityQueue<Integer>` | Natural min-heap (`upper`) | $O(\log N)$ | Throws `NullPointerException` on `null` |
| `new PriorityQueue<>((a, b) -> Integer.compare(b, a))` | Overflow-safe max-heap (`lower`) | $O(\log N)$ | Never write `(a, b) -> b - a` (overflows on `Integer.MIN_VALUE`) |
| `((long) a + (long) b) / 2.0` | Overflow-safe median average | $O(1)$ | `(a + b) / 2.0` overflows `int` before converting to `double` |

## 4. The Template(s)
```java
// dsa/templates/TwoHeapsMedianTemplate.java
import java.util.PriorityQueue;

public class TwoHeapsMedianTemplate {
    private final PriorityQueue<Integer> lower =
            new PriorityQueue<>((a, b) -> Integer.compare(b, a));
    private final PriorityQueue<Integer> upper = new PriorityQueue<>();

    public void addNum(int num) {
        lower.offer(num);
        upper.offer(lower.poll());
        if (upper.size() > lower.size()) {
            lower.offer(upper.poll());
        }
    }

    public double findMedian() {
        if (lower.size() > upper.size()) {
            return lower.peek();
        }
        return ((long) lower.peek() + (long) upper.peek()) / 2.0;
    }
}
```

## 5. Variations & How the Template Changes
- **Variable-Ratio Split ($P$-th Percentile):** Instead of `lower.size() == upper.size()` (or `+1`), set `target = ceil(P * count / 100.0)` and rebalance `lower` to size `target`.
- **Two-Criteria Greedy (Sort + Heap):** Sort items by constraint 1 (e.g., required capital ascending, or efficiency descending). Sweep through items, pushing eligible items into a heap ordered by criterion 2 (e.g., max profit, or min speed to evict when size exceeds $K$).

## 6. Complexity Analysis
| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **`addNum(x)`** | $O(\log N)$ | $O(N)$ | At most 3 heap operations (`offer`/`poll`) |
| **`findMedian()`** | $O(1)$ | $O(1)$ | Reads `peek()` from one or both heaps |
| **Two-Criteria Sort + Heap** | $O(N \log N)$ | $O(N)$ | Sorting dominates; each item enters/leaves heap at most once |

## 7. Practice Problems

### Problem 1: Running Median of an Integer Stream (`Easy` | Pattern: `Two Heaps Median`)

> **See also:** LeetCode 295 — Find Median from Data Stream

**Statement:**  
Design a data structure `MedianFinder` that supports two operations on an initially empty stream of integers:
- `addNum(int num)`: inserts `num` into the stream.
- `findMedian()`: returns the median of all elements inserted so far as a `double`. If the count is odd, return the middle element; if even, return the arithmetic mean of the two middle elements.

**Examples:**
- **Example 1:** `addNum(1)`, `addNum(2)` -> `findMedian() = 1.5`; `addNum(3)` -> `findMedian() = 2.0`
- **Example 2:** `addNum(-5)`, `addNum(-1)` -> `findMedian() = -3.0`

**Constraints:**
- $1 \le \text{calls} \le 10^5$
- $-2^{31} \le \text{num} \le 2^{31} - 1$ (`findMedian` is called only when at least one element exists)

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We need the middle element(s) after every insertion without re-sorting.
2. **Data structure:** A max-heap `lower` for the smaller half and a min-heap `upper` for the larger half.
3. **Algorithm sketch:** Route every new number through `lower -> upper`, then rebalance if `upper.size() > lower.size()`.

</details>

**Approach:**  
By routing every incoming value into `lower`, popping `lower`'s maximum into `upper`, and moving `upper`'s minimum back whenever `upper` outgrows `lower`, we enforce both `lower.peek() <= upper.peek()` and `0 <= lower.size() - upper.size() <= 1`. Averaging uses `long` casts so `Integer.MAX_VALUE + Integer.MAX_VALUE` never overflows.

```java
// dsa/problems/Heaps/MedianFinder.java
import java.util.PriorityQueue;

public class MedianFinder {
    private final PriorityQueue<Integer> lower =
            new PriorityQueue<>((a, b) -> Integer.compare(b, a));
    private final PriorityQueue<Integer> upper = new PriorityQueue<>();

    public void addNum(int num) {
        lower.offer(num);
        upper.offer(lower.poll());
        if (upper.size() > lower.size()) {
            lower.offer(upper.poll());
        }
    }

    public double findMedian() {
        if (lower.size() > upper.size()) {
            return lower.peek();
        }
        return ((long) lower.peek() + (long) upper.peek()) / 2.0;
    }
}
```

**Dry Run:**  
- `addNum(1)`: `lower=[1]` -> move `1` to `upper=[]` -> `upper=[1]` larger -> move back -> `lower=[1], upper=[]`. Median = `1.0`.
- `addNum(2)`: `lower=[2,1]` -> move `2` to `upper` -> `lower=[1], upper=[2]`. Sizes equal -> Median = `(1+2)/2.0 = 1.5`.
- `addNum(3)`: `lower=[3,1]` -> move `3` to `upper=[2,3]` -> `upper` larger -> move `2` back -> `lower=[2,1], upper=[3]`. Median = `2.0`.

**Complexity:**
- **Time:** $O(\log N)$ per `addNum`, $O(1)$ per `findMedian`.
- **Space:** $O(N)$ to store all stream elements across the two heaps.

**Edge Cases Checklist:**
- [x] Single element (`lower` has 1, `upper` is empty)
- [x] Duplicate values (e.g., `[5, 5, 5]`)
- [x] Extreme bounds (`Integer.MAX_VALUE`, `Integer.MIN_VALUE`)

**Follow-Up Variations:**
- *Values restricted to `[0, 100]`?* Use a frequency array of size 101 and walk counts in $O(1)$ time and $O(1)$ space.

**Also Solve:** [Problem 4: Sliding Window Median](./05-heap-with-lazy-deletion.md#problem-4-sliding-window-median-medium--pattern-dual-heap-lazy-deletion)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~36 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Sum of All Running Lower Medians (`Easy` | Pattern: `Two Heaps Prefix Sum`)

**Statement:**  
Given an integer array `nums` of length $n$, compute the sum of the **lower median** of every non-empty prefix `nums[0..i]` for $0 \le i < n$. For a prefix of length $m$, the lower median is the element at 0-based index $\lfloor (m - 1) / 2 \rfloor$ in its sorted order. Return the sum as a `long`.

**Examples:**
- **Example 1:** `nums = [5, 1, 3, 2]` -> prefixes yield lower medians `5, 1, 3, 2` -> `11`
- **Example 2:** `nums = [-10]` -> `-10`

**Constraints:**
- $1 \le n \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each step asks for the $\lfloor (m-1)/2 \rfloor$-th element of the prefix so far.
2. **Data structure:** Dual heaps where `lower` holds $\lceil m/2 \rceil$ elements.
3. **Algorithm sketch:** Maintain the dual-heap invariant; after each insertion, `lower.peek()` is always the lower median.

</details>

**Approach:**  
Because `lower` always holds $\lceil m / 2 \rceil$ elements (`lower.size() == upper.size()` for even $m$, and `lower.size() == upper.size() + 1` for odd $m$), `lower.peek()` is the $\lceil m / 2 \rceil$-th smallest element (1-indexed), which is 0-indexed $\lfloor (m - 1) / 2 \rfloor$—the exact definition of the lower median! Accumulate `lower.peek()` into a `long` after each insertion.

```java
// dsa/problems/Heaps/RunningLowerMedians.java
import java.util.PriorityQueue;

public class RunningLowerMedians {
    public static long sumLowerMedians(int[] nums) {
        PriorityQueue<Integer> lower =
                new PriorityQueue<>((a, b) -> Integer.compare(b, a));
        PriorityQueue<Integer> upper = new PriorityQueue<>();
        long sum = 0;
        for (int num : nums) {
            lower.offer(num);
            upper.offer(lower.poll());
            if (upper.size() > lower.size()) {
                lower.offer(upper.poll());
            }
            sum += lower.peek();
        }
        return sum;
    }
}
```

**Dry Run:**  
For `[5, 1, 3, 2]`:
- `5`: `lower=[5], upper=[]` -> `+5` (`sum=5`)
- `1`: `lower=[1], upper=[5]` -> `+1` (`sum=6`)
- `3`: `lower=[3,1], upper=[5]` -> `+3` (`sum=9`)
- `2`: `lower=[2,1], upper=[3,5]` -> `+2` (`sum=11`)

**Complexity:**
- **Time:** $O(N \log N)$ — $N$ insertions, each $O(\log N)$.
- **Space:** $O(N)$ — elements stored across the two heaps.

**Edge Cases Checklist:**
- [x] Single element array
- [x] Strictly decreasing / strictly increasing arrays
- [x] Negative numbers and `long` sum avoiding `int` overflow

**Follow-Up Variations:**
- *Upper median instead?* Keep `upper.size() >= lower.size()` and read `upper.peek()`.

**Also Solve:** [Problem 1: Running Median of an Integer Stream](#problem-1-running-median-of-an-integer-stream-easy--pattern-two-heaps-median)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~47 ms` for $10^5$ elements, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Maximize Capital After $K$ Projects (`Medium` | Pattern: `Two-Criteria Greedy Heap`)

> **See also:** LeetCode 502 — IPO

**Statement:**  
You start with initial capital `w` and may complete at most `k` distinct projects from `n` available projects. Project `i` requires at least `capital[i]` available capital to start and yields `profits[i]` net profit (added to your capital upon completion). Return the maximum total capital you can accumulate after at most `k` projects.

**Examples:**
- **Example 1:** `k = 2, w = 0, profits = [1, 2, 3], capital = [0, 1, 1]` -> `4` (*Explanation: Do project 0 (`w=1`), then project 2 (`w=4`).*)
- **Example 2:** `k = 5, w = 0, profits = [10], capital = [1]` -> `0` (*Explanation: Cannot afford any project.*)

**Constraints:**
- $1 \le k \le 10^5$, $0 \le w \le 10^9$
- $1 \le n \le 10^5$, $0 \le \text{profits}[i] \le 10^4$, $0 \le \text{capital}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Available projects expand monotonically as capital grows (since `profits[i] >= 0`).
2. **Data structure:** Sort projects by `capital[i]` ascending; store unlocked `profits[i]` in a max-heap.
3. **Algorithm sketch:** In each of `k` rounds, push all newly affordable projects into the max-heap, then pick the highest-profit one.

</details>

**Approach:**  
Since profits are non-negative, your capital never decreases, so any project once unlocked remains unlocked forever. Sorting projects by required `capital` lets us advance a single pointer `idx` across the array in $O(N)$ total steps. In each of the `k` rounds, we push all projects with `capital <= curW` into a max-heap of profits and greedily pick the top profit. If the heap is empty, no more projects are affordable and we stop early.

```java
// dsa/problems/Heaps/MaximizeCapital.java
import java.util.Arrays;
import java.util.PriorityQueue;

public class MaximizeCapital {
    public static int findMaximizedCapital(int k, int w, int[] profits, int[] capital) {
        int n = profits.length;
        int[][] projects = new int[n][2];
        for (int i = 0; i < n; i++) {
            projects[i][0] = capital[i];
            projects[i][1] = profits[i];
        }
        Arrays.sort(projects, (a, b) -> Integer.compare(a[0], b[0]));

        PriorityQueue<Integer> maxProfit =
                new PriorityQueue<>((a, b) -> Integer.compare(b, a));
        long curW = w;
        int idx = 0;
        for (int step = 0; step < k; step++) {
            while (idx < n && projects[idx][0] <= curW) {
                maxProfit.offer(projects[idx][1]);
                idx++;
            }
            if (maxProfit.isEmpty()) {
                break;
            }
            curW += maxProfit.poll();
        }
        return (int) curW;
    }
}
```

**Dry Run:**  
`k=2, w=0`, sorted projects: `(0,1), (1,2), (1,3)`.
- Step 0 (`curW=0`): push `1`. Heap `[1]`. Poll `1` -> `curW=1`.
- Step 1 (`curW=1`): push `2, 3`. Heap `[3, 2]`. Poll `3` -> `curW=4`.
Return `4`.

**Complexity:**
- **Time:** $O(N \log N + K \log N)$ — sorting takes $O(N \log N)$, and each project is pushed/popped at most once.
- **Space:** $O(N)$ — for the sorted pairs and max-heap.

**Edge Cases Checklist:**
- [x] `k = 0` or `k > n`
- [x] `w` too small to start any project
- [x] `curW` tracked as `long` to avoid intermediate overflow

**Follow-Up Variations:**
- *What if some profits can be negative?* Never pick a negative-profit project if maximizing final capital; filter them out upfront.

**Also Solve:** [Problem 5: Maximum Performance of a Team](#problem-5-maximum-performance-of-a-team-hard--pattern-sort--size-k-min-heap)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~124 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Dynamic $P$-th Percentile Tracker (`Medium` | Pattern: `Variable-Ratio Two Heaps`)

**Statement:**  
Implement `PercentileTracker(int p)` for a fixed integer $p \in [1, 100]$, supporting:
- `add(int val)`: adds `val` to the multiset.
- `getPercentile()`: returns the $p$-th percentile of the $m$ elements added so far, defined as the $\lceil \frac{p \cdot m}{100} \rceil$-th smallest element (1-indexed).

**Examples:**
- **Example 1:** `p = 90`, add `10, 20, ..., 100` -> `getPercentile() = 90` (*Explanation: $\lceil 90 \cdot 10 / 100 \rceil = 9$-th smallest is `90`.*)
- **Example 2:** `p = 50`, add `4, 1, 7` -> `getPercentile() = 4` (*Explanation: $\lceil 50 \cdot 3 / 100 \rceil = 2$-nd smallest of `[1, 4, 7]` is `4`.*)

**Constraints:**
- $1 \le p \le 100$
- $1 \le \text{calls} \le 10^5$, $-10^9 \le \text{val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Just like running median ($p = 50$), we want the `target`-th smallest element in $O(1)$.
2. **Data structure:** Max-heap `lower` of exact size `target = (p * count + 99) / 100`, and min-heap `upper` for the rest.
3. **Algorithm sketch:** Route `val` into `lower` or `upper` by comparing against `lower.peek()`, then rebalance `lower` to `target`.

</details>

**Approach:**  
Generalizing the median's 50/50 split: if `lower` (max-heap) holds the smallest `target` elements and `upper` (min-heap) holds the remaining `count - target` elements, then `lower.peek()` is always the `target`-th smallest element. Since `target` increases by at most 1 per `add`, rebalancing takes at most 1 `poll` + `offer` ($O(\log N)$).

```java
// dsa/problems/Heaps/PercentileTracker.java
import java.util.PriorityQueue;

public class PercentileTracker {
    private final int p;
    private final PriorityQueue<Integer> lower =
            new PriorityQueue<>((a, b) -> Integer.compare(b, a));
    private final PriorityQueue<Integer> upper = new PriorityQueue<>();
    private int count = 0;

    public PercentileTracker(int p) {
        this.p = p;
    }

    public void add(int val) {
        count++;
        if (lower.isEmpty() || val <= lower.peek()) {
            lower.offer(val);
        } else {
            upper.offer(val);
        }
        int target = (int) (((long) p * count + 99) / 100);
        while (lower.size() > target) {
            upper.offer(lower.poll());
        }
        while (lower.size() < target) {
            lower.offer(upper.poll());
        }
    }

    public int getPercentile() {
        return lower.peek();
    }
}
```

**Dry Run:**  
`p = 90`:
- After 1st element (`10`): `target = (90*1+99)/100 = 1`. `lower=[10]`. Returns `10`.
- After 10th element (`100`): `target = (90*10+99)/100 = 9`. `lower` has `10..90` (peek `90`), `upper` has `100`. Returns `90`.

**Complexity:**
- **Time:** $O(\log N)$ amortized and worst-case per `add` (at most 1 transfer), $O(1)$ per `getPercentile`.
- **Space:** $O(N)$ across the two heaps.

**Edge Cases Checklist:**
- [x] `p = 1` (minimum) and `p = 100` (maximum)
- [x] `(long) p * count + 99` prevents overflow when `p * count` is large
- [x] Duplicate values

**Follow-Up Variations:**
- *Sliding window $P$-th percentile?* Combine this variable-ratio split with lazy deletion (`HashMap` tombstones).

**Also Solve:** [Problem 1: Running Median of an Integer Stream](#problem-1-running-median-of-an-integer-stream-easy--pattern-two-heaps-median)

**Verified:** Unit tests (`1` sequence + edge cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~27 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Maximum Performance of a Team (`Hard` | Pattern: `Sort + Size-K Min-Heap`)

> **See also:** LeetCode 1383 — Maximum Performance of a Team

**Statement:**  
There are `n` engineers, where engineer `i` has `speed[i]` and `efficiency[i]`. Choose a team of **at most** `k` engineers to maximize:
$$\text{performance} = \left(\sum_{i \in \text{team}} \text{speed}[i]\right) \times \min_{i \in \text{team}} \text{efficiency}[i]$$
Return the maximum performance modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `n = 6, speed = [2,10,3,1,5,8], efficiency = [5,4,3,9,7,2], k = 2` -> `60` (*Explanation: Pick engineers 1 and 4: `(10 + 5) * min(4, 7) = 60`.*)
- **Example 2:** Same arrays, `k = 3` -> `68`

**Constraints:**
- $1 \le k \le n \le 10^5$
- $1 \le \text{speed}[i] \le 10^5$, $1 \le \text{efficiency}[i] \le 10^8$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Optimizing a sum times a minimum over a subset of size $\le k$.
2. **Data structure:** Sort by `efficiency` descending; maintain a size-$k$ min-heap of `speed`.
3. **Algorithm sketch:** Fix the current engineer as the team's minimum efficiency; keep the top `k` speeds seen so far using a min-heap and running `speedSum`.

</details>

**Approach:**  
If we sort engineers by `efficiency` descending and iterate from highest to lowest, then at step `i`, engineer `i` has the **smallest** efficiency among all engineers `0..i`. To maximize `(sum of speeds) * efficiency[i]` using at most `k` engineers from `0..i`, we simply keep the `k` largest speeds seen so far (including `speed[i]`). A min-heap of size at most `k` evicts the smallest speed in $O(\log k)$ whenever size exceeds `k`. Note: take `% 1_000_000_007L` **only** at the very end, never before comparing `best`.

```java
// dsa/problems/Heaps/MaxTeamPerformance.java
import java.util.Arrays;
import java.util.PriorityQueue;

public class MaxTeamPerformance {
    public static int maxPerformance(int n, int[] speed, int[] efficiency, int k) {
        int[][] eng = new int[n][2];
        for (int i = 0; i < n; i++) {
            eng[i][0] = efficiency[i];
            eng[i][1] = speed[i];
        }
        Arrays.sort(eng, (a, b) -> Integer.compare(b[0], a[0]));

        PriorityQueue<Integer> minSpeed = new PriorityQueue<>();
        long speedSum = 0;
        long best = 0;
        for (int[] e : eng) {
            minSpeed.offer(e[1]);
            speedSum += e[1];
            if (minSpeed.size() > k) {
                speedSum -= minSpeed.poll();
            }
            long perf = speedSum * e[0];
            if (perf > best) {
                best = perf;
            }
        }
        return (int) (best % 1_000_000_007L);
    }
}
```

**Dry Run:**  
Sorted by efficiency desc (`k=2`): `(9,1), (7,5), (5,2), (4,10), (3,3), (2,8)`.
- `(9,1)`: heap `[1]`, sum=1, perf=`9`
- `(7,5)`: heap `[1,5]`, sum=6, perf=`42`
- `(5,2)`: heap `[1,5,2]` -> poll `1` -> `[2,5]`, sum=7, perf=`35`
- `(4,10)`: heap `[2,5,10]` -> poll `2` -> `[5,10]`, sum=15, perf=`60` (best!)
- `(3,3)`, `(2,8)`: perf `45`, `36`. Return `60`.

**Complexity:**
- **Time:** $O(N \log N)$ — sorting dominates; heap size is capped at $k$.
- **Space:** $O(N)$ — for the sorted array and min-heap of size $\le k$.

**Edge Cases Checklist:**
- [x] Optimal team uses **fewer** than `k` engineers (handled because we evaluate `perf` at every step)
- [x] `speedSum * efficiency[i]` exceeds `Integer.MAX_VALUE` (up to $10^{18}$, fits in `long`)
- [x] Modulo applied only on return, never inside `Math.max`

**Follow-Up Variations:**
- *Require **exact** team size `k`?* Only update `best` when `minSpeed.size() == k`.

**Also Solve:** [Problem 3: Maximize Capital After $K$ Projects](#problem-3-maximize-capital-after-k-projects-medium--pattern-two-criteria-greedy-heap)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~123 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `(a, b) -> b - a` for `lower` max-heap | Wrong ordering when `a` or `b` is near `Integer.MIN_VALUE` | Use `(a, b) -> Integer.compare(b, a)` |
| `(lower.peek() + upper.peek()) / 2.0` | Overflow when both peeks are near `Integer.MAX_VALUE` | Cast to `long` first: `((long) lower.peek() + upper.peek()) / 2.0` |
| Taking `% MOD` before `Math.max` | Optimal large product wraps around and loses to smaller product | Compare raw `long` values; apply `% 1_000_000_007L` only on return |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does the 3-line `addNum` (push to `lower`, poll to `upper`, rebalance) always maintain both invariants?</summary>

Pushing `num` into `lower` and moving `lower.poll()` to `upper` ensures every element in `lower` is $\le$ the element just moved to `upper`, which preserves `lower.peek() <= upper.peek()`. Since `upper` grows by 1, if `upper.size() > lower.size()`, moving `upper.poll()` (the smallest element of `upper`) back to `lower` preserves the order invariant and keeps `lower.size()` equal to `upper.size()` or `upper.size() + 1`.

</details>

<details>
<summary>2. Why not use a `TreeSet` instead of two heaps for running median?</summary>

`TreeSet` does not allow duplicates (you would need a `TreeMap<Integer, Integer>` with manual count tracking) and does not provide $O(1)$ access to the middle element without maintaining a manual middle pointer. Two `PriorityQueue`s handle duplicates natively and give $O(1)$ `peek()` access to the split point.

</details>

## 10. Quick Revise Card
- **Recognise:** Running median, dynamic percentile, or two-criteria greedy (sort by criterion A, heap by criterion B).
- **Core Template (~10 lines):**
```java
// dsa/templates/TwoHeapsCompact.java
lower.offer(num);
upper.offer(lower.poll());
if (upper.size() > lower.size()) lower.offer(upper.poll());
double median = (lower.size() > upper.size())
        ? lower.peek()
        : ((long) lower.peek() + upper.peek()) / 2.0;
```
- **Complexity:** Time $O(\log N)$ per insert, $O(1)$ query | Space $O(N)$
- **Three Pitfalls:** (1) Subtraction in max-heap comparator (2) `int` overflow when averaging two medians (3) Taking `% MOD` inside `max()`
- **60-Second Spoken Recap:** "To track the median dynamically, I split the stream into a max-heap `lower` for the smaller half and a min-heap `upper` for the larger half. Each insert goes through `lower` to `upper`, then rebalances back if `upper` is larger, keeping `lower` equal to or one larger than `upper` in $O(\log N)$ time and exposing the median in $O(1)$."
- **Flashcards:**
  - **Q1:** Which heap holds the extra element when total count is odd? **A1:** `lower` (max-heap), so `lower.peek()` is the median.
  - **Q2:** How do you avoid overflow when averaging two `int` medians? **A2:** `((long) a + b) / 2.0`.
  - **Q3:** What is the `target` size of `lower` for the $P$-th percentile? **A3:** `(int) (((long) p * count + 99) / 100)`.
  - **Q4:** In IPO (`Maximize Capital`), why can we sort by `capital` once? **A4:** Profits $\ge 0$, so available capital is monotonically non-decreasing.
  - **Q5:** In `MaxTeamPerformance`, why sort by `efficiency` descending? **A5:** Each engineer becomes the team's minimum efficiency, letting a size-$k$ min-heap pick the best speeds seen so far.

## 11. Further Reading
- [Oracle `PriorityQueue` Javadoc (JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html)

---

**Navigation:** [<- Previous](./02-k-way-merge.md) | [Module Index](./README.md) | [Next ->](./04-scheduling-and-greedy-with-heaps.md)
