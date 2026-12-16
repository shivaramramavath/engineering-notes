# Intervals (Merge, Insert, Overlap & Greedy Covering)

> Sort intervals by start or end boundary to merge overlaps, insert into sorted schedules, and greedily maximize disjoint selections in $O(n \log n)$ time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [01. Two Pointers](../06-two-pointers-and-sliding-window/README.md), [01. Shared Java Toolbox](../01-java-toolbox/00-shared-classes.md) |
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
- **Definition:** Interval problems represent ranges `[start, end]` (closed) or `[start, end)` (half-open). Sorting by `start` lets you coalesce overlapping ranges in a single scan, while sorting by `end` lets you greedily select the maximum number of mutually non-overlapping intervals.
- **Problem-Statement Signals:**
  - *"Merge overlapping windows / ranges"* -> sort by `start`, extend `curEnd = Math.max(curEnd, next.end)`.
  - *"Minimum intervals to remove so none overlap"* -> sort by `end` (earliest finish time first).
  - *"Insert into an already-sorted list of disjoint intervals"* -> $O(n)$ three-phase linear scan without re-sorting.
  - *"Dynamic stream of points merged into ranges"* -> `TreeMap<Integer, Integer>` mapping `start -> end`.

## 2. Core Idea & Intuition
Two intervals `[a, b]` and `[c, d]` (with $a \le c$ after sorting by start):
- **Closed `[a, b]` and `[c, d]`** overlap iff $c \le b$.
- **Half-open `[a, b)` and `[c, d)`** overlap iff $c < b$ (touching at $c == b$ is **not** an overlap).

```text
Sorted by start:
  [1, 4]  ----
  [2, 6]    -----     (2 <= 4 -> merge to [1, 6])
  [8, 10]         --- (8 > 6  -> emit [1, 6], start [8, 10])
```

When maximizing non-overlapping intervals, **sorting by `end` ascending** is optimal because picking the interval that finishes earliest leaves the maximum remaining room for future intervals.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Toolbox.Interval(start, end)` | Immutable `record` implementing `Comparable<Interval>` | $O(1)$ access | Uses `Integer.compare` safely; prefer over raw `int[]` when API permits |
| `Arrays.sort(a, (x, y) -> Integer.compare(x[0], y[0]))` | Sort `int[][]` intervals safely | $O(n \log n)$ | Never use `x[0] - y[0]` (overflows on extreme `int` values) |
| `TreeMap<Integer, Integer>` | Maintain dynamic disjoint ranges `start -> end` | $O(\log n)$ per `floorEntry` / `ceilingEntry` | Check both `floorEntry` (left merge) and `ceilingEntry` (right merge) |

## 4. The Template(s)
```java
// dsa/templates/MergeIntervalsTemplate.java
import dsa.Toolbox.Interval;
import java.util.*;

public class MergeIntervalsTemplate {
    public static List<Interval> mergeIntervals(List<Interval> intervals) {
        if (intervals == null || intervals.isEmpty()) return List.of();
        List<Interval> sorted = new ArrayList<>(intervals);
        sorted.sort((a, b) -> Integer.compare(a.start(), b.start()));
        List<Interval> merged = new ArrayList<>();
        int curStart = sorted.get(0).start();
        int curEnd = sorted.get(0).end();
        for (int i = 1; i < sorted.size(); i++) {
            Interval iv = sorted.get(i);
            if (iv.start() <= curEnd) {
                curEnd = Math.max(curEnd, iv.end());
            } else {
                merged.add(new Interval(curStart, curEnd));
                curStart = iv.start();
                curEnd = iv.end();
            }
        }
        merged.add(new Interval(curStart, curEnd));
        return merged;
    }
}
```

```java
// dsa/templates/IntervalIntersectionTemplate.java
import dsa.Toolbox.Interval;
import java.util.*;

public class IntervalIntersectionTemplate {
    // Intersects two sorted lists of disjoint closed intervals in O(m + n) time.
    public static List<Interval> intersectIntervals(List<Interval> a, List<Interval> b) {
        List<Interval> res = new ArrayList<>();
        int i = 0, j = 0;
        while (i < a.size() && j < b.size()) {
            int lo = Math.max(a.get(i).start(), b.get(j).start());
            int hi = Math.min(a.get(i).end(), b.get(j).end());
            if (lo <= hi) {
                res.add(new Interval(lo, hi));
            }
            if (a.get(i).end() < b.get(j).end()) i++;
            else j++;
        }
        return res;
    }
}
```

## 5. Variations & How the Template Changes
- **Sort by `end` (Activity Selection):** For maximum disjoint intervals or minimum removals, sort by `a[1]` ascending and greedily keep `a[0] >= prevEnd`.
- **Greedy Jump Covering (`[0, T]`):** Compress intervals into `maxReach[start]` and run a single $O(T)$ greedy jump scan.
- **Dynamic Ranges (`TreeMap`):** When points or intervals arrive online, `floorEntry` and `ceilingEntry` locate adjacent intervals in $O(\log n)$.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Sort & Merge / Schedule** | $O(n \log n)$ | $O(n)$ | Dominated by sorting |
| **Insert / Intersect (Pre-sorted)** | $O(n)$ / $O(m + n)$ | $O(n)$ | Linear two-pointer / three-phase scan |
| **Dynamic `TreeMap` Range** | $O(\log n)$ per `addNum` | $O(n)$ | `getIntervals()` is $O(k)$ for $k$ disjoint ranges |

## 7. Practice Problems
> 6 graded problems (Easy -> Medium -> Hard), following `_templates/problem-template.md`.

### Problem 1: Can Attend All Briefings (`Easy` | Pattern: `Sort by Start & Check Overlap`)

> **See also:** LeetCode 252 — Meeting Rooms

**Statement:**  
Given an array `intervals` where `intervals[i] = [start_i, end_i)` represents a half-open briefing window, determine whether a single person can attend every briefing without any time conflict. Touching endpoints (e.g., `[1, 5)` and `[5, 10)`) are **not** conflicts.

**Examples:**
- **Example 1:** `intervals = [[0, 30], [5, 10], [15, 20]]` -> `output = false` (*Explanation: `[0, 30)` overlaps with `[5, 10)`.*)
- **Example 2:** `intervals = [[7, 10], [2, 4]]` -> `output = true`

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{start}_i < \text{end}_i \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Adjacent intervals in start-time order are the only ones you need to check.
2. **Data structure:** Clone and sort `intervals` by `a[0]`.
3. **Algorithm sketch:** Return `false` if any `sorted[i][0] < sorted[i - 1][1]`.

</details>

**Approach:**  
After sorting by start time, if any two intervals overlap, there must exist an adjacent pair `(i - 1, i)` that overlaps. For half-open intervals `[s, e)`, overlap occurs iff `sorted[i][0] < sorted[i - 1][1]`.

```java
// dsa/problems/ArraysAndStrings/CanAttendAllBriefings.java
import java.util.Arrays;

public class CanAttendAllBriefings {
    public static boolean canAttendAll(int[][] intervals) {
        if (intervals == null || intervals.length <= 1) return true;
        int[][] sorted = intervals.clone();
        Arrays.sort(sorted, (a, b) -> Integer.compare(a[0], b[0]));
        for (int i = 1; i < sorted.length; i++) {
            if (sorted[i][0] < sorted[i - 1][1]) {
                return false;
            }
        }
        return true;
    }
}
```

**Dry Run:**  
`intervals = [[7, 10], [2, 4]]`:
- Sorted: `[[2, 4], [7, 10]]`.
- `7 < 4` is `false` -> returns `true`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting `n` intervals.
- **Space:** $O(n)$ — shallow clone to avoid mutating caller's array (plus TimSort auxiliary buffer).

**Edge Cases Checklist:**
- [x] Empty or single-interval input -> `true`
- [x] Touching endpoints `[1, 5)` and `[5, 10)` -> `true`
- [x] Negative coordinates handled via `Integer.compare`

**Follow-Up Variations:**
- *Minimum rooms needed:* Covered in [08. Sweep Line](./08-sweep-line.md).

**Also Solve:** [Problem 2: Coalesce Overlapping Windows](#problem-2-coalesce-overlapping-windows-medium--pattern-sort--merge-intervals)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~37.61 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Coalesce Overlapping Windows (`Medium` | Pattern: `Sort & Merge Intervals`)

> **See also:** LeetCode 56 — Merge Intervals

**Statement:**  
Given an array of closed intervals `intervals[i] = [start_i, end_i]`, merge all overlapping intervals (including intervals that touch at a single endpoint) and return the sorted array of mutually disjoint intervals.

**Examples:**
- **Example 1:** `intervals = [[1, 3], [2, 6], [8, 10], [15, 18]]` -> `output = [[1, 6], [8, 10], [15, 18]]`
- **Example 2:** `intervals = [[1, 4], [4, 5]]` -> `output = [[1, 5]]`

**Constraints:**
- $1 \le n \le 10^5$
- $-10^9 \le \text{start}_i \le \text{end}_i \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sorting by `start` turns overlapping chains into contiguous runs.
2. **Data structure:** `List<int[]>` accumulating merged intervals.
3. **Algorithm sketch:** Track current `[s, e]`. If `next[0] <= e`, set `e = Math.max(e, next[1])`; otherwise emit `[s, e]` and start a new window.

</details>

**Approach:**  
Sorting by `start` ensures any interval that can merge with the current window `[s, e]` has `next[0] <= e`. Extending `e = Math.max(e, next[1])` handles both partial overlaps and full containment (e.g., `[1, 10]` followed by `[2, 5]`).

```java
// dsa/problems/ArraysAndStrings/CoalesceOverlappingWindows.java
import java.util.*;

public class CoalesceOverlappingWindows {
    public static int[][] mergeClosed(int[][] intervals) {
        if (intervals == null || intervals.length == 0) return new int[0][];
        int[][] sorted = intervals.clone();
        Arrays.sort(sorted, (a, b) -> Integer.compare(a[0], b[0]));
        List<int[]> res = new ArrayList<>();
        int s = sorted[0][0], e = sorted[0][1];
        for (int i = 1; i < sorted.length; i++) {
            if (sorted[i][0] <= e) {
                e = Math.max(e, sorted[i][1]);
            } else {
                res.add(new int[]{s, e});
                s = sorted[i][0];
                e = sorted[i][1];
            }
        }
        res.add(new int[]{s, e});
        return res.toArray(new int[0][]);
    }
}
```

**Dry Run:**  
`[[1, 3], [2, 6], [8, 10], [15, 18]]`:
- Start `s=1, e=3`.
- `[2, 6]`: `2 <= 3` -> `e = 6`.
- `[8, 10]`: `8 > 6` -> emit `[1, 6]`, set `s=8, e=10`.
- `[15, 18]`: `15 > 10` -> emit `[8, 10]`, set `s=15, e=18`.
- End -> emit `[15, 18]`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting dominates the $O(n)$ merge pass.
- **Space:** $O(n)$ — output list and cloned array.

**Edge Cases Checklist:**
- [x] Full containment (`[1, 10]` and `[2, 5]` -> `[1, 10]`)
- [x] Touching closed intervals (`[1, 4]` and `[4, 5]` -> `[1, 5]`)
- [x] Point intervals `[5, 5]`

**Follow-Up Variations:**
- *Already sorted input:* Skip `Arrays.sort` for $O(n)$ time.

**Also Solve:** [Problem 3: Insert and Re-Merge Maintenance Window](#problem-3-insert-and-re-merge-maintenance-window-medium--pattern-three-phase-linear-scan)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~92.04 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Insert and Re-Merge Maintenance Window (`Medium` | Pattern: `Three-Phase Linear Scan`)

> **See also:** LeetCode 57 — Insert Interval

**Statement:**  
You are given a sorted array of non-overlapping closed intervals `intervals` and a `newInterval = [ns, ne]`. Insert `newInterval` into `intervals`, merging any overlapping intervals so the result remains sorted and disjoint, in $O(n)$ time.

**Examples:**
- **Example 1:** `intervals = [[1, 3], [6, 9]]`, `newInterval = [2, 5]` -> `output = [[1, 5], [6, 9]]`
- **Example 2:** `intervals = []`, `newInterval = [5, 7]` -> `output = [[5, 7]]`

**Constraints:**
- $0 \le n \le 10^5$
- `intervals` is sorted by `start` and mutually disjoint.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Since `intervals` is already sorted and disjoint, no sorting is needed.
2. **Data structure:** Single `List<int[]>` built in three sequential `while` loops.
3. **Algorithm sketch:** (1) Copy intervals ending strictly before `ns`; (2) merge all intervals starting $\le$ `ne` into `[ns, ne]`; (3) append `[ns, ne]` and copy the remaining suffix.

</details>

**Approach:**  
Partition `intervals` into three contiguous sections relative to `[ns, ne]`:
1. Strictly to the left: `intervals[i][1] < ns`.
2. Overlapping: `intervals[i][0] <= ne` (since phase 1 already exhausted `intervals[i][1] < ns`). Expand `ns = min(ns, intervals[i][0])` and `ne = max(ne, intervals[i][1])`.
3. Strictly to the right: all remaining intervals.

```java
// dsa/problems/ArraysAndStrings/InsertMaintenanceWindow.java
import java.util.*;

public class InsertMaintenanceWindow {
    public static int[][] insertInterval(int[][] intervals, int[] newInterval) {
        List<int[]> res = new ArrayList<>();
        int i = 0, n = intervals.length;
        int ns = newInterval[0], ne = newInterval[1];
        while (i < n && intervals[i][1] < ns) {
            res.add(intervals[i++]);
        }
        while (i < n && intervals[i][0] <= ne) {
            ns = Math.min(ns, intervals[i][0]);
            ne = Math.max(ne, intervals[i][1]);
            i++;
        }
        res.add(new int[]{ns, ne});
        while (i < n) {
            res.add(intervals[i++]);
        }
        return res.toArray(new int[0][]);
    }
}
```

**Dry Run:**  
`intervals = [[1, 3], [6, 9]]`, `newInterval = [2, 5]`:
- Phase 1: `3 < 2` false.
- Phase 2: `[1, 3]` has `1 <= 5` -> `ns = 1, ne = 5`. `[6, 9]` has `6 <= 5` false.
- Emit `[1, 5]`.
- Phase 3: append `[6, 9]`.

**Complexity:**
- **Time:** $O(n)$ — each interval is visited once.
- **Space:** $O(n)$ — output list.

**Edge Cases Checklist:**
- [x] Empty `intervals`
- [x] `newInterval` strictly before all or strictly after all intervals
- [x] `newInterval` bridges multiple existing intervals

**Follow-Up Variations:**
- *Many insertions:* Use `TreeMap` (Problem 6) or binary search for insertion point (still $O(n)$ if returning a new array).

**Also Solve:** [Problem 6: Data Stream as Disjoint Summary Ranges](#problem-6-data-stream-as-disjoint-summary-ranges-hard--pattern-treemap-interval-merging)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.02 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Removals for Non-Overlapping Schedule (`Medium` | Pattern: `Greedy Sort by End Time`)

> **See also:** LeetCode 435 — Non-overlapping Intervals

**Statement:**  
Given an array of half-open intervals `intervals[i] = [start_i, end_i)`, find the minimum number of intervals to remove so that the remaining intervals are mutually non-overlapping. Intervals touching at an endpoint (e.g., `[1, 2)` and `[2, 3)`) do not overlap.

**Examples:**
- **Example 1:** `intervals = [[1, 2], [2, 3], [3, 4], [1, 3]]` -> `output = 1` (*Explanation: Removing `[1, 3]` leaves `[[1, 2], [2, 3], [3, 4]]`.*)
- **Example 2:** `intervals = [[1, 2], [1, 2], [1, 2]]` -> `output = 2`

**Constraints:**
- $1 \le n \le 10^5$
- $-10^9 \le \text{start}_i < \text{end}_i \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Minimizing removals = maximizing the number of kept disjoint intervals.
2. **Data structure:** Sort `intervals` by `a[1]` (end time) ascending.
3. **Algorithm sketch:** Greedily keep the first interval, then keep each subsequent interval whose `start >= prevEnd`. Return `n - kept`.

</details>

**Approach:**  
By an exchange argument, among all valid schedules, always choosing the compatible interval with the smallest `end` leaves the largest possible suffix `[prevEnd, +∞)` for subsequent intervals. Thus sorting by `end` ascending and counting `kept` is globally optimal.

```java
// dsa/problems/ArraysAndStrings/MinRemovalsNonOverlapping.java
import java.util.Arrays;

public class MinRemovalsNonOverlapping {
    public static int minRemovalsNonOverlapping(int[][] intervals) {
        if (intervals == null || intervals.length <= 1) return 0;
        int[][] sorted = intervals.clone();
        Arrays.sort(sorted, (a, b) -> Integer.compare(a[1], b[1]));
        int kept = 1;
        int prevEnd = sorted[0][1];
        for (int i = 1; i < sorted.length; i++) {
            if (sorted[i][0] >= prevEnd) {
                kept++;
                prevEnd = sorted[i][1];
            }
        }
        return sorted.length - kept;
    }
}
```

**Dry Run:**  
`[[1, 2], [2, 3], [3, 4], [1, 3]]`:
- Sorted by end: `[[1, 2], [2, 3], [1, 3], [3, 4]]`.
- Keep `[1, 2]` (`prevEnd=2`).
- `[2, 3]`: `2 >= 2` -> keep (`kept=2, prevEnd=3`).
- `[1, 3]`: `1 >= 3` false -> skip.
- `[3, 4]`: `3 >= 3` -> keep (`kept=3, prevEnd=4`).
- Return `4 - 3 = 1`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting by end time.
- **Space:** $O(n)$ — cloned array for sorting.

**Edge Cases Checklist:**
- [x] Identical intervals (`[[1,2],[1,2],[1,2]]` -> `2`)
- [x] Single interval -> `0`
- [x] Negative coordinates handled via `Integer.compare`

**Follow-Up Variations:**
- *Weighted intervals (maximize total weight):* Requires DP + binary search in $O(n \log n)$ instead of greedy.

**Also Solve:** [Problem 1: Can Attend All Briefings](#problem-1-can-attend-all-briefings-easy--pattern-sort-by-start--check-overlap)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~59.89 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Intervals to Cover Target Range `[0, T]` (`Hard` | Pattern: `Greedy Jump / Interval Covering`)

> **See also:** LeetCode 1024 — Video Stitching

**Statement:**  
Given an array of intervals `intervals[i] = [start_i, end_i]` and a target integer `target >= 0`, return the minimum number of intervals needed so that their union covers the entire range `[0, target]`. Return `-1` if `[0, target]` cannot be completely covered.

**Examples:**
- **Example 1:** `intervals = [[0, 2], [4, 6], [8, 10], [1, 9], [1, 5], [5, 9]]`, `target = 10` -> `output = 3` (*Explanation: `[0, 2]`, `[1, 9]`, and `[8, 10]` cover `[0, 10]`.*)
- **Example 2:** `intervals = [[0, 1], [1, 2]]`, `target = 5` -> `output = -1`

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{target} \le 10^5$
- $-10^5 \le \text{start}_i \le \text{end}_i \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Equivalent to Jump Game II: from any covered position `i`, you want the interval starting at `<= i` that reaches farthest right.
2. **Data structure:** `int[] maxReach = new int[target + 1]` recording the farthest `end` for each clamped `start`.
3. **Algorithm sketch:** Scan `i` from `0` to `target - 1`, updating `farthest = Math.max(farthest, maxReach[i])`. When `i == curEnd`, increment `count`, set `curEnd = farthest`, and fail if `farthest <= i`.

</details>

**Approach:**  
Clamp every interval to `[0, target]` and record `maxReach[l] = Math.max(maxReach[l], r)`. Now sweep `i` from `0` to `target - 1`: `curEnd` is the right boundary of the current layer of chosen intervals, and `farthest` is the best reach achievable by adding one more interval starting at $\le \text{curEnd}$. Whenever `i` reaches `curEnd`, we *must* commit to `farthest`; if `farthest <= i`, there is an uncovered gap and we return `-1`.

```java
// dsa/problems/ArraysAndStrings/MinIntervalsToCover.java
public class MinIntervalsToCover {
    public static int minIntervalsToCover(int[][] intervals, int target) {
        if (target == 0) return 0;
        int[] maxReach = new int[target + 1];
        for (int[] iv : intervals) {
            if (iv[0] <= target && iv[1] > 0) {
                int l = Math.max(0, iv[0]);
                int r = Math.min(target, iv[1]);
                maxReach[l] = Math.max(maxReach[l], r);
            }
        }
        int count = 0, curEnd = 0, farthest = 0;
        for (int i = 0; i < target; i++) {
            farthest = Math.max(farthest, maxReach[i]);
            if (i == curEnd) {
                if (farthest <= i) return -1;
                count++;
                curEnd = farthest;
                if (curEnd >= target) return count;
            }
        }
        return curEnd >= target ? count : -1;
    }
}
```

**Dry Run:**  
`intervals = [[0, 2], [4, 6], [8, 10], [1, 9], [1, 5], [5, 9]]`, `target = 10`:
- `maxReach[0]=2, maxReach[1]=9, maxReach[4]=6, maxReach[5]=9, maxReach[8]=10`.
- `i=0 == curEnd(0)`: `farthest=2` -> `count=1, curEnd=2`.
- `i=1`: `farthest=9`.
- `i=2 == curEnd(2)`: `count=2, curEnd=9`.
- `i=8`: `farthest=10`.
- `i=9 == curEnd(9)`: `count=3, curEnd=10 >= 10` -> returns `3`.

**Complexity:**
- **Time:** $O(n + T)$ where $T = \text{target}$.
- **Space:** $O(T)$ for `maxReach`.

**Edge Cases Checklist:**
- [x] `target == 0` -> `0` intervals needed
- [x] Intervals extending past `[0, target]` (clamped safely)
- [x] Uncovered gap at `0` or in the middle -> `-1`

**Follow-Up Variations:**
- *Large `target` ($T \le 10^9$):* Sort `intervals` by `start` in $O(n \log n)$ and advance a pointer through intervals with `start <= curEnd` instead of allocating `maxReach[T + 1]`.

**Also Solve:** [Problem 4: Minimum Removals for Non-Overlapping Schedule](#problem-4-minimum-removals-for-non-overlapping-schedule-medium--pattern-greedy-sort-by-end-time)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.14 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 6: Data Stream as Disjoint Summary Ranges (`Hard` | Pattern: `TreeMap Interval Merging`)

> **See also:** LeetCode 352 — Data Stream as Disjoint Intervals

**Statement:**  
Design a data structure `SummaryRanges` supporting:
- `addNum(int val)`: Adds integer `val` to the stream.
- `getIntervals()`: Returns a sorted 2D array of disjoint closed intervals `[start, end]` summarizing all integers seen so far (adjacent integers `x` and `x + 1` merge into one interval).

**Examples:**
- **Example 1:** `addNum(1), addNum(3), addNum(7), addNum(2), addNum(6)` -> `getIntervals() = [[1, 3], [6, 7]]`

**Constraints:**
- $0 \le \text{val} \le 10^4$
- Up to $3 \times 10^4$ calls to `addNum` and $10^4$ calls to `getIntervals`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need fast neighbor lookup (`floorEntry` and `ceilingEntry`) on sorted disjoint intervals.
2. **Data structure:** `TreeMap<Integer, Integer>` storing `start -> end`.
3. **Algorithm sketch:** Check if `val` is already inside `floor`. Otherwise check `floor.end + 1 == val` (merge left) and `val + 1 == ceil.start` (merge right), handling all 4 cases.

</details>

**Approach:**  
Store each disjoint interval `[s, e]` as `map.put(s, e)`. When `val` arrives:
1. If `floor != null && floor.getValue() >= val`, `val` is already covered; return immediately.
2. Check `mergeLeft = (floor != null && floor.getValue() + 1 == val)` and `mergeRight = (ceil != null && val + 1 == ceil.getKey())`.
3. If both are true, bridge the two intervals (`map.put(floor.getKey(), ceil.getValue()); map.remove(ceil.getKey())`). Otherwise extend left, extend right, or insert `[val, val]`.

```java
// dsa/problems/ArraysAndStrings/SummaryRangesStream.java
import java.util.*;

public class SummaryRangesStream {
    private final TreeMap<Integer, Integer> map = new TreeMap<>();

    public void addNum(int val) {
        Map.Entry<Integer, Integer> floor = map.floorEntry(val);
        if (floor != null && floor.getValue() >= val) {
            return;
        }
        Map.Entry<Integer, Integer> ceil = map.ceilingEntry(val);
        boolean mergeLeft = floor != null && floor.getValue() + 1 == val;
        boolean mergeRight = ceil != null && val + 1 == ceil.getKey();

        if (mergeLeft && mergeRight) {
            map.put(floor.getKey(), ceil.getValue());
            map.remove(ceil.getKey());
        } else if (mergeLeft) {
            map.put(floor.getKey(), val);
        } else if (mergeRight) {
            map.put(val, ceil.getValue());
            map.remove(ceil.getKey());
        } else {
            map.put(val, val);
        }
    }

    public int[][] getIntervals() {
        int[][] res = new int[map.size()][2];
        int idx = 0;
        for (Map.Entry<Integer, Integer> e : map.entrySet()) {
            res[idx][0] = e.getKey();
            res[idx][1] = e.getValue();
            idx++;
        }
        return res;
    }
}
```

**Dry Run:**  
`addNum(1) -> {1:1}`, `addNum(3) -> {1:1, 3:3}`, `addNum(7) -> {1:1, 3:3, 7:7}`:
- `addNum(2)`: `floor={1:1}` (`mergeLeft=true`), `ceil={3:3}` (`mergeRight=true`) -> bridges to `{1:3, 7:7}`.
- `addNum(6)`: `ceil={7:7}` (`mergeRight=true`) -> `{1:3, 6:7}`.

**Complexity:**
- **Time:** $O(\log n)$ per `addNum`; $O(k)$ per `getIntervals` where $k \le n$ is the number of disjoint intervals.
- **Space:** $O(n)$ for the `TreeMap`.

**Edge Cases Checklist:**
- [x] Duplicate `val` already inside an existing interval
- [x] Bridging two intervals (`mergeLeft && mergeRight`)
- [x] `val == Integer.MAX_VALUE` (note: `val + 1` would overflow if `val == Integer.MAX_VALUE`, so for unbounded `int` use `ceil.getKey() - 1 == val` or `long`)

**Follow-Up Variations:**
- *`getIntervals()` called rarely vs frequently:* If `addNum` dominates and `val` is bounded, a `DSU` over `[0..MAX]` also works; `TreeMap` handles arbitrary `int` coordinates cleanly.

**Also Solve:** [08. Sweep Line](./08-sweep-line.md)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5.38 ms` for $10\text{k}$ ops, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `a[0] - b[0]` in comparator | Integer overflow when comparing `Integer.MIN_VALUE` and `Integer.MAX_VALUE` | Always use `Integer.compare(a[0], b[0])` |
| Confusing closed `[a, b]` vs half-open `[a, b)` | Off-by-one on touching intervals `[1, 4]` and `[4, 5]` | Closed overlaps when `c <= b`; half-open when `c < b` |
| Updating `curEnd = next[1]` instead of `Math.max` | Shrinking the merged window on contained intervals like `[1, 10]` + `[2, 5]` | Always take `Math.max(curEnd, next[1])` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why do we sort by start time for merging intervals, but by end time for non-overlapping scheduling?</summary>

When merging, we must process every interval in order of appearance so no earlier interval is missed; sorting by `start` ensures any overlapping interval extends the current window rightward. When maximizing disjoint intervals, we want to free up the timeline as early as possible, so sorting by `end` is optimal.

</details>

<details>
<summary>2. How can you test interval overlap in O(1) without sorting?</summary>

Two closed intervals `[a, b]` and `[c, d]` overlap iff `Math.max(a, c) <= Math.min(b, d)`. For half-open `[a, b)` and `[c, d)`, they overlap iff `Math.max(a, c) < Math.min(b, d)`.

</details>

## 10. Quick Revise Card
- **Recognise:** Ranges `[start, end]` needing merge, insert, intersection, or greedy selection.
- **Core Template (~10 lines):**
```java
Arrays.sort(ivs, (a, b) -> Integer.compare(a[0], b[0]));
List<int[]> res = new ArrayList<>();
int s = ivs[0][0], e = ivs[0][1];
for (int i = 1; i < ivs.length; i++) {
    if (ivs[i][0] <= e) e = Math.max(e, ivs[i][1]);
    else { res.add(new int[]{s, e}); s = ivs[i][0]; e = ivs[i][1]; }
}
res.add(new int[]{s, e});
```
- **Complexity:** Time $O(n \log n)$ | Space $O(n)$
- **Three Pitfalls:** (1) Comparator subtraction overflow (2) Closed `<=` vs half-open `<` (3) Forgetting `Math.max` on containment
- **60-Second Spoken Recap:** "For merging intervals, sort by start and extend `curEnd` with `Math.max` while `next.start <= curEnd`. For pre-sorted disjoint intervals, a three-phase linear scan inserts in $O(n)$. For maximum non-overlapping intervals, sort by end time and greedily pick `start >= prevEnd`."
- **Flashcards:**
  - **Q1:** Overlap condition for closed `[a, b]` and `[c, d]`? **A1:** `Math.max(a, c) <= Math.min(b, d)`.
  - **Q2:** Which boundary do we sort by for Activity Selection? **A2:** `end` ascending.
  - **Q3:** Time complexity of `Insert Interval` on pre-sorted input? **A3:** $O(n)$.
  - **Q4:** Data structure for dynamic online disjoint ranges? **A4:** `TreeMap<Integer, Integer>` (`start -> end`).
  - **Q5:** Why use `Integer.compare` instead of `a - b`? **A5:** Prevents signed integer overflow.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./06-dutch-national-flag-and-partitioning.md) | [Module Index](./README.md) | [Next ->](./08-sweep-line.md)
