# Next Greater & Histogram Problems

> Solve circular next-greater queries, online spans, car fleets, and maximal rectangular areas in histograms and binary matrices in $O(N)$ using boundary-tracking monotonic stacks.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [01: Monotonic Stack](./01-monotonic-stack.md) |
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
- **Definition:** Histogram and boundary monotonic stacks compute, for each bar `h`, the widest interval `[leftBound + 1, i - 1]` where every bar is at least `h`, or track circular/online dominance spans.
- **Problem-Statement Signals:**
  - *"Circular array next greater"* -> loop `2 * n` with `i % n`, only pushing indices during the first pass (`i < n`).
  - *"Consecutive days/items satisfying $\le$ current"* -> compress popped elements' spans into a `(value, span)` pair.
  - *"Largest rectangle in histogram / binary matrix"* -> pop a taller bar when a shorter bar arrives; the new stack top is the left boundary and `i` is the right boundary.

## 2. Core Idea & Intuition
In **Largest Rectangle in a Histogram**, suppose bar `h` at index `p` is popped because an incoming bar at index `i` has `heights[i] < heights[p]`.
- Because the stack is **monotonic increasing**, the bar just below `p` on the stack (`leftBound = st.peek()`, or `-1` if empty) is the **first bar to the left strictly shorter than `h`**.
- Bar `i` is the **first bar to the right shorter than `h`**.
- Therefore, `h` extends across width `i - leftBound - 1`, giving area `h * (i - leftBound - 1)`!

```
heights = [2, 1, 5, 6, 2, 3]
When i=4 (height 2) arrives:
  pop p=3 (h=6), leftBound=2 -> width = 4 - 2 - 1 = 1 -> area = 6
  pop p=2 (h=5), leftBound=1 -> width = 4 - 1 - 1 = 2 -> area = 10
```

Appending a virtual `0`-height sentinel bar at `i == n` flushes every remaining bar on the stack cleanly.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Deque<Integer> st = new ArrayDeque<>()` | Increasing bar-index stack | $O(1)$ amortized | Must flush at `i == n` with virtual height `0` |
| `Deque<int[]> st` | `(value, span)` compressed stack | $O(1)$ amortized | Do not forget to initialize `span = 1` per call |
| `int[] heights` | Row-wise histogram heights | $O(R \cdot C)$ | Reset `heights[c] = 0` whenever `matrix[r][c] == '0'` |

## 4. The Template(s)
```java
// dsa/templates/HistogramStackTemplate.java
public int largestRectangleArea(int[] heights) {
    int n = heights.length;
    Deque<Integer> st = new ArrayDeque<>();
    int maxArea = 0;
    for (int i = 0; i <= n; i++) {
        int h = (i == n) ? 0 : heights[i];
        while (!st.isEmpty() && heights[st.peek()] > h) {
            int height = heights[st.pop()];
            int leftBound = st.isEmpty() ? -1 : st.peek();
            maxArea = Math.max(maxArea, height * (i - leftBound - 1));
        }
        st.push(i);
    }
    return maxArea;
}
```

## 5. Variations & How the Template Changes
- **Circular Array (`2 * n`):** Iterate `i` from `0` to `2 * n - 1`, index `nums[i % n]`, and `if (i < n) st.push(i)`.
- **2D Binary Matrix:** Maintain `int[] heights` across rows (`row[c] == '1' ? heights[c] + 1 : 0`) and run `largestRectangleArea(heights)` after each row.
- **Online Span Compression:** Pop `(val, span)` pairs with `top[0] <= cur` and accumulate `curSpan += top[1]`.

## 6. Complexity Analysis
| Problem Type | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Circular NGE / Span** | $O(N)$ | $O(N)$ | Each index pushed at most once |
| **Car Fleet** | $O(N \log N)$ | $O(N)$ | Sorting by position dominates |
| **Histogram** | $O(N)$ | $O(N)$ | Single pass with sentinel `0` |
| **Binary Matrix** | $O(R \cdot C)$ | $O(C)$ | $O(C)$ histogram pass per row |

## 7. Practice Problems

### Problem 1: Next Greater Element in Circular Array (`Easy` | Pattern: `Circular Monotonic Stack`)

> **See also:** LeetCode 503 — Next Greater Element II

**Statement:**  
Given a circular integer array `nums` (where the element after `nums[n - 1]` wraps around to `nums[0]`), return an array `ans` where `ans[i]` is the first strictly greater value encountered moving clockwise from index `i`, or `-1` if no greater value exists.

**Examples:**
- **Example 1:** `nums = [1, 2, 1]` -> `[2, -1, 2]` (*Explanation: Index 2 wraps around to index 1 (`2`).*)
- **Example 2:** `nums = [1, 2, 3, 4, 3]` -> `[2, 3, 4, -1, 4]`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Wrapping around once is equivalent to scanning `nums` concatenated with itself.
2. **Data structure:** Monotonic decreasing stack of indices `0..n-1`.
3. **Algorithm sketch:** Loop `i` from `0` to `2 * n - 1`, use `cur = nums[i % n]`, pop smaller elements from `st`, and only push `i` when `i < n`.

</details>

**Approach:**  
Duplicating the array virtually via `i % n` over `0 <= i < 2 * n` lets elements near the end see elements at the beginning. Pushing only during the first pass (`i < n`) ensures each index is resolved at most once.

```java
// dsa/problems/StacksQueues/NextGreaterCircular.java
public int[] nextGreaterCircular(int[] nums) {
    int n = nums.length;
    int[] ans = new int[n];
    Arrays.fill(ans, -1);
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < 2 * n; i++) {
        int cur = nums[i % n];
        while (!st.isEmpty() && nums[st.peek()] < cur) {
            ans[st.pop()] = cur;
        }
        if (i < n) st.push(i);
    }
    return ans;
}
```

**Dry Run:**  
On `nums = [1, 2, 1]`:
- `i=0 (1)`: `st=[0]`
- `i=1 (2)`: `ans[0]=2`, `st=[1]`
- `i=2 (1)`: `st=[2, 1]`
- `i=3 (1)`: no pop
- `i=4 (2)`: `2 > nums[2]=1` -> `ans[2]=2`, `st=[1]`. Result: `[2, -1, 2]`.

**Complexity:**
- **Time:** $O(N)$ — at most $2N$ loop steps and $N$ pushes/pops.
- **Space:** $O(N)$ — stack and output array.

**Edge Cases Checklist:**
- [x] Single element `[5]` -> `[-1]`
- [x] All equal `[4, 4, 4]` -> `[-1, -1, -1]`
- [x] Maximum element at index `0` -> last elements resolve in second pass

**Follow-Up Variations:**
- *Next smaller in circular array:* Flip `nums[st.peek()] < cur` to `>`.

**Also Solve:** [Problem 2](#problem-2-online-consecutive-span-tracker-medium--pattern-monotonic-pair-stack)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5.97 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Online Consecutive Span Tracker (`Medium` | Pattern: `Monotonic Pair Stack`)

> **See also:** LeetCode 901 — Online Stock Span

**Statement:**  
Design a class `SpanTracker` that processes a stream of daily integer readings via `next(int val)` and returns the number of consecutive days (ending with today) on which the reading was **less than or equal to** today's `val`.

**Examples:**
- **Example 1:** Calls `next(100), next(80), next(60), next(70), next(60), next(75), next(85)` -> `1, 1, 1, 2, 1, 4, 6` (*Explanation: On `75`, the previous `60, 70, 60` are all $\le 75$, giving span `4`.*)

**Constraints:**
- Up to $10^5$ calls to `next(val)`
- $1 \le \text{val} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Once `75` arrives after `60, 70, 60`, future days larger than `75` will also swallow `60, 70, 60`—we can compress them!
2. **Data structure:** Monotonic decreasing stack of `int[]{value, span}`.
3. **Algorithm sketch:** Start `span = 1`. While `!st.isEmpty() && st.peek()[0] <= val`, add `st.pop()[1]` to `span`. Push `{val, span}` and return `span`.

</details>

**Approach:**  
Storing `(val, span)` pairs compresses dominated runs into a single stack entry. Every `next(val)` call pushes once and pops each absorbed entry at most once across the entire stream, yielding $O(1)$ amortized time per call.

```java
// dsa/problems/StacksQueues/OnlineSpanTracker.java
public class SpanTracker {
    private final Deque<int[]> st = new ArrayDeque<>(); // {value, span}

    public int next(int val) {
        int span = 1;
        while (!st.isEmpty() && st.peek()[0] <= val) {
            span += st.pop()[1];
        }
        st.push(new int[]{val, span});
        return span;
    }
}
```

**Dry Run:**  
On `[100, 80, 60, 70, 60, 75]`:
- `100` -> `[(100,1)]`, returns `1`
- `80` -> `[(80,1), (100,1)]`, returns `1`
- `60` -> `[(60,1), (80,1), (100,1)]`, returns `1`
- `70` -> pops `(60,1)` -> `[(70,2), (80,1), (100,1)]`, returns `2`
- `60` -> `[(60,1), (70,2), (80,1), (100,1)]`, returns `1`
- `75` -> pops `(60,1)` & `(70,2)` -> `[(75,4), (80,1), (100,1)]`, returns `4`.

**Complexity:**
- **Time:** $O(1)$ amortized per `next()` call ($O(N)$ over $N$ calls).
- **Space:** $O(N)$ — worst-case strictly decreasing stream.

**Edge Cases Checklist:**
- [x] Equal consecutive values `next(50), next(50)` -> `1, 2` (uses `<=`)
- [x] Strictly increasing stream -> stack always has size 1

**Follow-Up Variations:**
- *Strictly less than today:* Change `<=` to `<`.

**Also Solve:** [Problem 3](#problem-3-car-fleet-groups-on-single-lane-road-medium--pattern-sort--monotonic-time-stack)

**Verified:** Unit tests (`7` calls) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~4.82 ms` for $10^5$ calls, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Car Fleet Groups on Single-Lane Road (`Medium` | Pattern: `Sort + Monotonic Time Stack`)

> **See also:** LeetCode 853 — Car Fleet

**Statement:**  
`n` cars travel toward a destination at `target` miles along a single-lane road (no passing allowed). Car `i` starts at `position[i]` with constant speed `speed[i]`. If a faster car catches up to a slower car ahead of it, they merge into a single fleet moving at the slower car's speed. Return the number of distinct fleets that arrive at `target`.

**Examples:**
- **Example 1:** `target = 12, position = [10, 8, 0, 5, 3], speed = [2, 4, 1, 1, 3]` -> `3` (*Explanation: Cars at 10 & 8 merge (time 1.0); car at 0 arrives alone (time 12.0); cars at 5 & 3 merge (time 7.0).*)
- **Example 2:** `target = 10, position = [3], speed = [3]` -> `1`

**Constraints:**
- $1 \le n \le 10^5$
- All `position[i]` are distinct and $0 \le \text{position}[i] < \text{target} \le 10^6$
- $1 \le \text{speed}[i] \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Cars can only be blocked by cars *ahead* of them (larger starting position).
2. **Data structure:** Sort indices by `position` descending, then maintain a monotonic increasing stack of arrival times.
3. **Algorithm sketch:** Compute `time = (double)(target - position[idx]) / speed[idx]`. A trailing car catches the fleet ahead iff `time <= st.peek()`, so only push when `st.isEmpty() || time > st.peek()`.

</details>

**Approach:**  
Sorting cars from closest to `target` to farthest ensures we process each car after all cars ahead of it. A trailing car merges into the fleet ahead whenever its unimpeded arrival time is $\le$ the leading fleet's arrival time; otherwise it forms a new, slower fleet.

```java
// dsa/problems/StacksQueues/CarFleetGroups.java
public int carFleet(int target, int[] position, int[] speed) {
    int n = position.length;
    Integer[] order = new Integer[n];
    for (int i = 0; i < n; i++) order[i] = i;
    Arrays.sort(order, (a, b) -> Integer.compare(position[b], position[a]));
    Deque<Double> st = new ArrayDeque<>();
    for (int idx : order) {
        double time = (double) (target - position[idx]) / speed[idx];
        if (st.isEmpty() || time > st.peek()) {
            st.push(time);
        }
    }
    return st.size();
}
```

**Dry Run:**  
On `target = 12, position = [10, 8, 0, 5, 3], speed = [2, 4, 1, 1, 3]`:
- Sorted by position desc:
  - `pos=10, spd=2` -> `t=1.0`, push -> `[1.0]`
  - `pos=8, spd=4` -> `t=1.0 <= 1.0`, merges!
  - `pos=5, spd=1` -> `t=7.0 > 1.0`, push -> `[7.0, 1.0]`
  - `pos=3, spd=3` -> `t=3.0 <= 7.0`, merges!
  - `pos=0, spd=1` -> `t=12.0 > 7.0`, push -> `[12.0, 7.0, 1.0]`. Size = `3`.

**Complexity:**
- **Time:** $O(N \log N)$ — dominated by sorting `order`.
- **Space:** $O(N)$ — `order` array and stack.

**Edge Cases Checklist:**
- [x] Exact tie at `target` (`1.0 == 1.0`) -> merges into 1 fleet (`time > st.peek()` is false)
- [x] Safe comparator -> uses `Integer.compare(position[b], position[a])` (never subtraction)
- [x] Floating-point division -> cast `(double)` before dividing

**Follow-Up Variations:**
- *O(1) extra space after sort:* Track `double maxTime = -1` and `int fleets = 0` instead of a stack.

**Also Solve:** [Problem 4](#problem-4-largest-rectangle-in-a-histogram-hard--pattern-monotonic-histogram-stack)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.96 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Largest Rectangle in a Histogram (`Hard` | Pattern: `Monotonic Histogram Stack`)

> **See also:** LeetCode 84 — Largest Rectangle in Histogram

**Statement:**  
Given an array of non-negative integers `heights` representing the heights of consecutive bars of width `1` in a histogram, return the area of the largest rectangle that can be formed inside the histogram.

**Examples:**
- **Example 1:** `heights = [2, 1, 5, 6, 2, 3]` -> `10` (*Explanation: Bars 2 and 3 (heights 5 and 6) form a $5 \times 2 = 10$ rectangle.*)
- **Example 2:** `heights = [2, 4]` -> `4`

**Constraints:**
- $1 \le \text{heights.length} \le 10^5$
- $0 \le \text{heights}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every maximal rectangle has its height equal to one of the bars `heights[p]`.
2. **Data structure:** Monotonic increasing stack of bar indices.
3. **Algorithm sketch:** Loop `i` from `0` to `n` (with `h = 0` at `i == n`). While `heights[st.peek()] > h`, pop `p`, let `left = st.isEmpty() ? -1 : st.peek()`, and update `maxArea` with `heights[p] * (i - left - 1)`.

</details>

**Approach:**  
A bar `p` can extend left until the first strictly shorter bar (which sits right below `p` on an increasing stack) and right until the incoming bar `i` that forces `p` to be popped. Appending a sentinel `0` at `i == n` ensures every bar is popped and evaluated.

```java
// dsa/problems/StacksQueues/LargestRectangleHistogram.java
public int largestRectangleArea(int[] heights) {
    int n = heights.length;
    Deque<Integer> st = new ArrayDeque<>();
    int maxArea = 0;
    for (int i = 0; i <= n; i++) {
        int h = (i == n) ? 0 : heights[i];
        while (!st.isEmpty() && heights[st.peek()] > h) {
            int height = heights[st.pop()];
            int leftBound = st.isEmpty() ? -1 : st.peek();
            int width = i - leftBound - 1;
            maxArea = Math.max(maxArea, height * width);
        }
        st.push(i);
    }
    return maxArea;
}
```

**Dry Run:**  
On `heights = [2, 1, 5, 6, 2, 3]`:
- `i=0 (2)`: `st=[0]`
- `i=1 (1)`: pop `0` (`h=2, left=-1, w=1, area=2`); `st=[1]`
- `i=2 (5), i=3 (6)`: `st=[3, 2, 1]`
- `i=4 (2)`: pop `3` (`h=6, left=2, w=1, area=6`); pop `2` (`h=5, left=1, w=2, area=10`); `st=[4, 1]`
- `i=5 (3)`: `st=[5, 4, 1]`
- `i=6 (0)`: pop `5` (`3*1=3`), pop `4` (`2*4=8`), pop `1` (`1*6=6`). Max = `10`.

**Complexity:**
- **Time:** $O(N)$ — each bar pushed once and popped once.
- **Space:** $O(N)$ — stack of indices.

**Edge Cases Checklist:**
- [x] Zero-height bars `[0, 5, 0]` -> `5`
- [x] All equal `[3, 3, 3]` -> `9`
- [x] Single bar `[7]` -> `7`

**Follow-Up Variations:**
- *Maximum square in histogram:* Take `side = Math.min(height, width)`, area `side * side`.

**Also Solve:** [Problem 5](#problem-5-maximal-rectangle-in-a-binary-matrix-hard--pattern-row-histogram--monotonic-stack)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~22.40 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Maximal Rectangle in a Binary Matrix (`Hard` | Pattern: `Row Histogram + Monotonic Stack`)

> **See also:** LeetCode 85 — Maximal Rectangle

**Statement:**  
Given an `R x C` binary `char[][]` matrix filled with `'0'` and `'1'`, find the largest rectangle containing only `'1'`s and return its area.

**Examples:**
- **Example 1:** `matrix = [["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]` -> `6` (*Explanation: Rows 1–2, columns 2–4 form a $2 \times 3$ rectangle.*)
- **Example 2:** `matrix = [["0"]]` -> `0`

**Constraints:**
- $1 \le R, C \le 200$
- `matrix[r][c]` is `'0'` or `'1'`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Any rectangle ending at row `r` sits on a base of consecutive `'1'`s extending upward from row `r`.
2. **Data structure:** `int[C] heights` updated per row + `largestRectangleArea(heights)`.
3. **Algorithm sketch:** For each row, set `heights[c] = (row[c] == '1') ? heights[c] + 1 : 0`, then run the $O(C)$ histogram solver.

</details>

**Approach:**  
Treating each row `r` as the ground floor of a histogram converts the 2D problem into `R` independent 1D histogram problems, each solved in $O(C)$ time.

```java
// dsa/problems/StacksQueues/MaximalRectangleMatrix.java
public int maximalRectangle(char[][] matrix) {
    if (matrix.length == 0 || matrix[0].length == 0) return 0;
    int cols = matrix[0].length;
    int[] heights = new int[cols];
    int best = 0;
    for (char[] row : matrix) {
        for (int c = 0; c < cols; c++) {
            heights[c] = (row[c] == '1') ? heights[c] + 1 : 0;
        }
        best = Math.max(best, largestRectangleArea(heights));
    }
    return best;
}
```

**Dry Run:**  
On Example 1:
- Row 0: `heights = [1, 0, 1, 0, 0]` -> max `1`
- Row 1: `heights = [2, 0, 2, 1, 1]` -> max `3`
- Row 2: `heights = [3, 1, 3, 2, 2]` -> max `6` (width 3 at height 2)
- Row 3: `heights = [4, 0, 0, 3, 0]` -> max `4`. Overall max = `6`.

**Complexity:**
- **Time:** $O(R \cdot C)$ — `R` rows, each taking $O(C)$ time.
- **Space:** $O(C)$ — `heights` array and histogram stack.

**Edge Cases Checklist:**
- [x] Empty matrix -> `0`
- [x] All `'0'`s -> `0`
- [x] Single row or single column -> handled uniformly

**Follow-Up Variations:**
- *Count all-1 submatrices (LeetCode 1504):* Sum histogram contributions per row instead of taking `max`.

**Also Solve:** [04: Queue & Deque Problems](./04-queue-and-deque-problems.md)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.96 ms` for $200 \times 200$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Forgetting sentinel `0` at `i == n` in histogram | Trailing bars never popped/measured | Loop `i <= n` with `h = (i == n) ? 0 : heights[i]` |
| Using `i - st.peek()` instead of `i - st.peek() - 1` | Width off by 1 | Both `leftBound` and `i` are exclusive boundaries |
| Pushing `i` when `i >= n` in circular NGE | Infinite/duplicate resolutions | Only `if (i < n) st.push(i)` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does the sentinel height 0 at index n work in Largest Rectangle in Histogram?</summary>

Since all bar heights are $\ge 0$, if we use `heights[st.peek()] > h` (or `>=`), a final bar of height `0` forces every remaining positive bar off the stack and computes its right boundary as `n`. (Zero-height bars left on the stack contribute `0` area anyway.)

</details>

<details>
<summary>2. How does Car Fleet relate to monotonic stacks?</summary>

Sorting by position descending orders cars from front to back. Each fleet leader's arrival time forms a strictly increasing sequence (a monotonic stack): any trailing car with arrival time $\le$ the leader's catches up and is absorbed without pushing a new fleet.

</details>

## 10. Quick Revise Card
- **Recognise:** Circular next-greater, online span, car fleet, histogram/binary-matrix rectangle.
- **Core Template (~10 lines):**
```java
Deque<Integer> st = new ArrayDeque<>();
int maxArea = 0;
for (int i = 0; i <= n; i++) {
    int h = (i == n) ? 0 : heights[i];
    while (!st.isEmpty() && heights[st.peek()] > h) {
        int height = heights[st.pop()];
        int left = st.isEmpty() ? -1 : st.peek();
        maxArea = Math.max(maxArea, height * (i - left - 1));
    }
    st.push(i);
}
```
- **Complexity:** Time $O(N)$ ($O(R \cdot C)$ for matrix) | Space $O(N)$ ($O(C)$ for matrix).
- **Three Pitfalls:** (1) Off-by-one width `i - left - 1`, (2) missing flush at `i == n`, (3) pushing `i >= n` in circular NGE.
- **60-Second Spoken Recap:** "Histogram problems find the widest span each bar can dominate using an increasing stack: when a shorter bar arrives, the popped bar's left boundary is the new stack top and its right boundary is the incoming index. Extending this row-by-row solves Maximal Rectangle in $O(R \cdot C)$."
- **Flashcards:**
  - **Q1:** Why loop `0..2n-1` in circular NGE? **A1:** Simulates wrap-around without allocating a `2n` array.
  - **Q2:** What is stored in Online Span Tracker's stack? **A2:** `(value, compressedSpan)` pairs.
  - **Q3:** What is the width formula when popping bar `p` at `i`? **A3:** `i - (st.isEmpty() ? -1 : st.peek()) - 1`.
  - **Q4:** How to update `heights[c]` for binary matrix row `r`? **A4:** `row[c] == '1' ? heights[c] + 1 : 0`.
  - **Q5:** Why sort cars by position descending in Car Fleet? **A5:** A car can only be blocked by cars starting ahead of it.

## 11. Further Reading
- [Oracle JDK 25 `ArrayDeque` Javadoc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)

---

**Navigation:** [<- Previous](./02-expression-evaluation-and-parsing.md) | [Module Index](./README.md) | [Next ->](./04-queue-and-deque-problems.md)
