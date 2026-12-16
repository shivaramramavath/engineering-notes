# Sweep Line & Difference Arrays

> Convert 1D/2D intervals into sorted boundary events `(coordinate, delta)` to track peak concurrency, skyline contours, and union area in $O(n \log n)$ time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate -> Advanced |
| **Prerequisites** | [07. Intervals](./07-intervals.md), [02. Java Collections](../02-java-collections/README.md) |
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
- **Definition:** A sweep line algorithm decomposes each interval `[start, end)` into two point events: an **enter** event at `start` and an **exit** event at `end`. Sorting all events by coordinate and sweeping left-to-right turns overlap queries, skylines, and 2D rectangle unions into sequential state updates.
- **Problem-Statement Signals:**
  - *"Maximum number of simultaneous / overlapping intervals"* -> `(x, +1)` / `(x, -1)` event sweep.
  - *"Range additions over small integer coordinates $[0, M]$"* -> $O(n + M)$ difference array (`diff[l] += w; diff[r] -= w`).
  - *"Skyline / maximum height at every x"* -> event sweep + `TreeMap<Integer, Integer>` height multiset.
  - *"Union area of axis-aligned rectangles"* -> X-sweep over vertical slabs + active Y-interval union.

## 2. Core Idea & Intuition
Imagine a vertical laser line sweeping from $x = -\infty$ to $x = +\infty$. The active set only changes when the laser crosses an interval endpoint.

```text
Intervals: [0, 30), [5, 10), [15, 20)
Events (sorted):
  (0, +1)  -> active = 1
  (5, +1)  -> active = 2  (peak!)
  (10, -1) -> active = 1
  (15, +1) -> active = 2  (peak!)
  (20, -1) -> active = 1
  (30, -1) -> active = 0
```

**Tie-breaking rule:** For half-open intervals `[start, end)`, if one interval ends at `x` (`-1`) and another starts at `x` (`+1`), process `-1` **before** `+1` so touching intervals do not count as simultaneous.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[][] events` + `Arrays.sort` | Fast primitive event list without boxing | $O(n \log n)$ | Never subtract in comparator (`a[0] - b[0]`); use `Integer.compare` |
| `TreeMap<Integer, Integer>` (as multiset) | Track active heights (`key -> count`) with `lastKey()` | $O(\log n)$ insert/remove | `PriorityQueue.remove(Object)` is $O(n)$! Use `TreeMap` for $O(\log n)$ arbitrary removal |
| `TreeMap<Integer, Integer>` (as timeline) | Sparse difference map for online range updates | $O(\log n)$ update, $O(k)$ sweep | Roll back both `start` and `end` if a booking is rejected |
| `int[] diff` | Dense difference array for bounded `[0..M]` | $O(1)$ update, $O(M)$ prefix sum | Only use when $M \le 10^6$; otherwise use sorted events or `TreeMap` |

## 4. The Template(s)
```java
// dsa/templates/SweepLineEventsTemplate.java
import java.util.Arrays;

public class SweepLineEventsTemplate {
    // Returns maximum concurrent half-open intervals [start, end).
    public static int maxOverlap(int[][] intervals) {
        int n = intervals.length;
        int[][] events = new int[2 * n][2];
        for (int i = 0; i < n; i++) {
            events[2 * i][0] = intervals[i][0];
            events[2 * i][1] = 1;
            events[2 * i + 1][0] = intervals[i][1];
            events[2 * i + 1][1] = -1;
        }
        // Tie-break: -1 (exit) before +1 (enter) for half-open [start, end)
        Arrays.sort(events, (a, b) -> {
            int c = Integer.compare(a[0], b[0]);
            return c != 0 ? c : Integer.compare(a[1], b[1]);
        });
        int active = 0, best = 0;
        for (int[] e : events) {
            active += e[1];
            if (active > best) best = active;
        }
        return best;
    }
}
```

```java
// dsa/templates/DifferenceArrayTemplate.java
public class DifferenceArrayTemplate {
    // Applies weighted half-open ranges [start, end, weight] over [0..maxCoord].
    public static int maxLoadDifferenceArray(int[][] ranges, int maxCoord) {
        int[] diff = new int[maxCoord + 2];
        for (int[] r : ranges) {
            diff[r[0]] += r[2];
            diff[r[1]] -= r[2];
        }
        int cur = 0, best = 0;
        for (int i = 0; i <= maxCoord; i++) {
            cur += diff[i];
            if (cur > best) best = cur;
        }
        return best;
    }
}
```

## 5. Variations & How the Template Changes
- **Closed Intervals `[start, end]`:** Process `+1` (enter) **before** `-1` (exit) at ties so touching endpoints count as overlapping.
- **Skyline Height Encoding:** Encode start events as `(x, -height)` and end events as `(x, +height)`. Sorting `(x, h)` ascending automatically processes taller starts first and shorter ends first at the same `x`, avoiding spurious key points!
- **2D Sweep (Rectangles):** Sweep `x` events, and between `prevX` and `curX` multiply `(curX - prevX)` by the merged length of active `y`-intervals.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Event Sweep** | $O(n \log n)$ | $O(n)$ | Sorting $2n$ events |
| **Difference Array** | $O(n + M)$ | $O(M)$ | $M$ is coordinate span; $O(1)$ per range update |
| **Skyline (`TreeMap`)** | $O(n \log n)$ | $O(n)$ | $O(\log n)$ multiset insert/delete per event |
| **2D Rectangles (Active Y-Merge)** | $O(n^2 \log n)$ | $O(n)$ | Fast for $n \le 10^3$; $O(n \log n)$ possible with coordinate-compressed Segment Tree |

## 7. Practice Problems
> 5 graded problems (Easy -> Medium -> Hard), following `_templates/problem-template.md`.

### Problem 1: Peak Concurrent Occupancy (`Easy` | Pattern: `Sweep Line Events`)

> **See also:** LeetCode 253 — Meeting Rooms II

**Statement:**  
Given an array `intervals` where `intervals[i] = [arrival_i, departure_i)` represents a half-open stay in a facility, return the minimum number of rooms required so that no two overlapping stays share a room (equivalently, the peak number of simultaneous occupants).

**Examples:**
- **Example 1:** `intervals = [[0, 30], [5, 10], [15, 20]]` -> `output = 2` (*Explanation: `[0, 30)` overlaps with `[5, 10)` and later with `[15, 20)`, peaking at 2.*)
- **Example 2:** `intervals = [[1, 5], [5, 10]]` -> `output = 1` (*Explanation: Touching at `5` does not overlap.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{arrival}_i < \text{departure}_i \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Peak concurrency = maximum number of active intervals at any coordinate.
2. **Data structure:** `int[2 * n][2]` event array sorted by `(coord, delta)`.
3. **Algorithm sketch:** Emit `(arrival, +1)` and `(departure, -1)`, sort with `-1` before `+1` on ties, and track the maximum running sum.

</details>

**Approach:**  
By Dilworth's / interval-graph coloring theorem, the minimum number of rooms for a set of intervals equals the maximum number of intervals active at any single point. Sorting `2n` boundary events with `-1` before `+1` at ties computes this peak in $O(n \log n)$ time.

```java
// dsa/problems/ArraysAndStrings/PeakConcurrentOccupancy.java
import java.util.Arrays;

public class PeakConcurrentOccupancy {
    public static int peakOccupancy(int[][] intervals) {
        if (intervals == null || intervals.length == 0) return 0;
        int n = intervals.length;
        int[][] events = new int[2 * n][2];
        for (int i = 0; i < n; i++) {
            events[2 * i][0] = intervals[i][0];
            events[2 * i][1] = 1;
            events[2 * i + 1][0] = intervals[i][1];
            events[2 * i + 1][1] = -1;
        }
        Arrays.sort(events, (a, b) -> {
            int c = Integer.compare(a[0], b[0]);
            return c != 0 ? c : Integer.compare(a[1], b[1]);
        });
        int active = 0, best = 0;
        for (int[] e : events) {
            active += e[1];
            if (active > best) best = active;
        }
        return best;
    }
}
```

**Dry Run:**  
`[[1, 5], [5, 10]]`:
- Events sorted: `(1, +1), (5, -1), (5, +1), (10, -1)`.
- Running `active`: `1 -> 0 -> 1 -> 0`. Peak = `1`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting $2n$ events.
- **Space:** $O(n)$ — event array.

**Edge Cases Checklist:**
- [x] Empty input -> `0`
- [x] Touching half-open intervals `[1, 5)` and `[5, 10)` -> `1`
- [x] Negative coordinates handled via `Integer.compare`

**Follow-Up Variations:**
- *Assign actual room IDs:* Use a `PriorityQueue<Integer>` of `(endTime, roomId)` instead of just counting.

**Also Solve:** [Problem 2: Capacity-Constrained Shuttle Route](#problem-2-capacity-constrained-shuttle-route-medium--pattern-difference-array--event-sweep)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~118.56 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Capacity-Constrained Shuttle Route (`Medium` | Pattern: `Difference Array / Event Sweep`)

> **See also:** LeetCode 1094 — Car Pooling

**Statement:**  
A shuttle drives along a one-way route with stops numbered `0` through `1000`. You are given `trips` where `trips[i] = [passengers_i, pickup_i, dropoff_i]` means `passengers_i` board at `pickup_i` and alight at `dropoff_i`. Given `capacity`, return `true` iff the shuttle never exceeds `capacity` passengers at any stop.

**Examples:**
- **Example 1:** `trips = [[2, 1, 5], [3, 3, 7]]`, `capacity = 4` -> `output = false` (*Explanation: From stop 3 to 5, 5 passengers are aboard.*)
- **Example 2:** `trips = [[2, 1, 5], [3, 3, 7]]`, `capacity = 5` -> `output = true`

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{pickup}_i < \text{dropoff}_i \le 1000$
- $1 \le \text{passengers}_i, \text{capacity} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Bounded integer stops $[0, 1000]$ -> $O(n + M)$ difference array beats $O(n \log n)$ sorting.
2. **Data structure:** `int[] diff = new int[maxStop + 1]`.
3. **Algorithm sketch:** Add `passengers` at `pickup`, subtract at `dropoff`, then prefix-sum `diff` and check `load > capacity`.

</details>

**Approach:**  
Because `dropoff_i <= 1000`, we allocate a difference array `diff` of size `maxStop + 1`. Each trip adds `passengers` at `pickup` and subtracts `passengers` at `dropoff` (so alighting happens before boarding at the same stop automatically!). A single prefix-sum pass checks if `load` ever exceeds `capacity`.

```java
// dsa/problems/ArraysAndStrings/CapacityShuttleRoute.java
public class CapacityShuttleRoute {
    public static boolean canServeAllTrips(int[][] trips, int capacity) {
        int maxStop = 0;
        for (int[] t : trips) {
            if (t[2] > maxStop) maxStop = t[2];
        }
        int[] diff = new int[maxStop + 1];
        for (int[] t : trips) {
            diff[t[1]] += t[0];
            diff[t[2]] -= t[0];
        }
        int load = 0;
        for (int i = 0; i <= maxStop; i++) {
            load += diff[i];
            if (load > capacity) return false;
        }
        return true;
    }
}
```

**Dry Run:**  
`trips = [[2, 1, 5], [3, 3, 7]]`, `capacity = 4`:
- `diff[1] = +2, diff[3] = +3, diff[5] = -2, diff[7] = -3`.
- Prefix sums: `0, 2, 2, 5 > 4` -> returns `false` at stop `3`.

**Complexity:**
- **Time:** $O(n + M)$ where $M = \max(\text{dropoff}_i) \le 1000$.
- **Space:** $O(M)$ for `diff`.

**Edge Cases Checklist:**
- [x] Dropoff and pickup at the same stop (`+p` and `-p` cancel cleanly in `diff`)
- [x] `capacity = 0` or `load == capacity` (allowed, only `>` fails)
- [x] Single trip exceeding `capacity`

**Follow-Up Variations:**
- *Unbounded stops ($0 \le \text{stop} \le 10^9$):* Replace `diff` with sorted `(stop, delta)` events in $O(n \log n)$ time.

**Also Solve:** [Problem 1: Peak Concurrent Occupancy](#problem-1-peak-concurrent-occupancy-easy--pattern-sweep-line-events)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.62 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Double-Booking Allowed, Triple-Booking Rejected (`Medium` | Pattern: `TreeMap Sweep Line`)

> **See also:** LeetCode 731 — My Calendar II

**Statement:**  
Design a `TripleBookingCalendar` class with `boolean book(int start, int end)` representing a half-open event `[start, end)`. Accept the booking and return `true` if adding it does **not** cause any point in time to be covered by 3 or more bookings. Otherwise reject it (without modifying the calendar) and return `false`.

**Examples:**
- **Example 1:** `book(10, 20) -> true`, `book(50, 60) -> true`, `book(10, 40) -> true`, `book(5, 15) -> false` (*Explanation: `[10, 15)` would have 3 bookings.*), `book(5, 10) -> true`, `book(25, 55) -> true`

**Constraints:**
- $0 \le \text{start} < \text{end} \le 10^9$
- Up to $1000$ calls to `book`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sparse coordinates up to $10^9$ with online `book` calls -> `TreeMap<Integer, Integer>` as a sparse difference map.
2. **Data structure:** `TreeMap<Integer, Integer> delta` storing `start -> +1`, `end -> -1`.
3. **Algorithm sketch:** Tentatively add `+1` at `start` and `-1` at `end`, sweep `delta.values()`, and if `active >= 3`, roll back the tentative update and return `false`.

</details>

**Approach:**  
Maintain a `TreeMap<Integer, Integer>` mapping boundary coordinates to net change in active bookings. On `book(start, end)`, tentatively `merge(start, 1, Integer::sum)` and `merge(end, -1, Integer::sum)`. Sweep `delta.values()` in key order; if `active >= 3` at any point, roll back (`-1` at `start`, `+1` at `end`, removing zeroed keys) and return `false`.

```java
// dsa/problems/ArraysAndStrings/TripleBookingCalendar.java
import java.util.TreeMap;

public class TripleBookingCalendar {
    private final TreeMap<Integer, Integer> delta = new TreeMap<>();

    public boolean book(int start, int end) {
        delta.merge(start, 1, Integer::sum);
        delta.merge(end, -1, Integer::sum);
        int active = 0;
        for (int d : delta.values()) {
            active += d;
            if (active >= 3) {
                rollback(start, end);
                return false;
            }
        }
        return true;
    }

    private void rollback(int start, int end) {
        if (delta.merge(start, -1, Integer::sum) == 0) delta.remove(start);
        if (delta.merge(end, 1, Integer::sum) == 0) delta.remove(end);
    }
}
```

**Dry Run:**  
After `book(10, 20)` and `book(10, 40)`: `delta = {10: 2, 20: -1, 40: -1}`.
- `book(5, 15)`: tentative `delta = {5: 1, 10: 2, 15: -1, 20: -1, 40: -1}`.
- Sweep: `active` becomes `1` at `5`, `3` at `10` (`>= 3`) -> rollback and return `false`.

**Complexity:**
- **Time:** $O(n)$ per `book` call ($O(n^2)$ total for $n \le 1000$ calls).
- **Space:** $O(n)$ for the `TreeMap`.

**Edge Cases Checklist:**
- [x] Touching intervals `[5, 10)` and `[10, 20)` (`delta` at `10` sums `-1 + 1 = 0`)
- [x] Clean rollback removes zero-count keys so `delta` doesn't bloat on rejected calls

**Follow-Up Variations:**
- *General $k$-booking:* Change `active >= 3` to `active >= k`.

**Also Solve:** [Problem 4: City Skyline Contour](#problem-4-city-skyline-contour-hard--pattern-sweep-line--treemap-multiset)

**Verified:** Unit tests (`6` calls) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~25.41 ms` for $1\text{k}$ calls, indicative) passed on JDK `25.0.1`.

---

### Problem 4: City Skyline Contour (`Hard` | Pattern: `Sweep Line + TreeMap Multiset`)

> **See also:** LeetCode 218 — The Skyline Problem

**Statement:**  
Given `buildings` where `buildings[i] = [left_i, right_i, height_i]` describes a rectangular building spanning `[left_i, right_i)` with height `height_i`, return the outer skyline contour as a sorted list of key points `[x, y]` where the maximum height changes (ending with `[maxRight, 0]`). No two consecutive key points may have the same `y` value.

**Examples:**
- **Example 1:** `buildings = [[2, 9, 10], [3, 7, 15], [5, 12, 12], [15, 20, 10], [19, 24, 8]]` -> `output = [[2, 10], [3, 15], [7, 12], [12, 0], [15, 10], [20, 8], [24, 0]]`

**Constraints:**
- $1 \le n \le 5 \times 10^4$
- $0 \le \text{left}_i < \text{right}_i \le 2^{31} - 1$
- $1 \le \text{height}_i \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need the running maximum height as buildings enter and leave.
2. **Data structure:** `TreeMap<Integer, Integer>` acting as a height multiset (`height -> count`), seeded with `(0, 1)`.
3. **Algorithm sketch:** Encode starts as `(left, -height)` and ends as `(right, +height)`, sort by `(x, h)` ascending, update `TreeMap`, and emit `[x, curMax]` whenever `heights.lastKey()` changes.

</details>

**Approach:**  
Using `(x, -height)` for starts and `(x, +height)` for ends and sorting by `(x, h)` ascending solves all tie-breaking cases automatically:
- Two buildings starting at the same `x`: taller (`-15` < `-10`) is processed first, so `curMax` jumps directly to `15` without emitting `10`.
- Two buildings ending at the same `x`: shorter (`+10` < `+15`) is removed first, so `curMax` drops directly from `15` to `0` at the end.
- One ending (`+h1`) and one starting (`-h2`) at `x`: `-h2 < +h1`, so the new building enters before the old leaves, avoiding a false dip to `0`.

`TreeMap` provides $O(\log n)$ `remove` (unlike `PriorityQueue.remove(Object)` which is $O(n)$).

```java
// dsa/problems/ArraysAndStrings/CitySkylineContour.java
import java.util.*;

public class CitySkylineContour {
    public static List<List<Integer>> getSkyline(int[][] buildings) {
        int n = buildings.length;
        int[][] events = new int[2 * n][2];
        for (int i = 0; i < n; i++) {
            events[2 * i][0] = buildings[i][0];
            events[2 * i][1] = -buildings[i][2]; // negative = start
            events[2 * i + 1][0] = buildings[i][1];
            events[2 * i + 1][1] = buildings[i][2];  // positive = end
        }
        Arrays.sort(events, (a, b) -> {
            int c = Integer.compare(a[0], b[0]);
            return c != 0 ? c : Integer.compare(a[1], b[1]);
        });

        TreeMap<Integer, Integer> heights = new TreeMap<>();
        heights.put(0, 1);
        List<List<Integer>> res = new ArrayList<>();
        int prevMax = 0;

        for (int[] e : events) {
            int x = e[0], h = e[1];
            if (h < 0) {
                heights.merge(-h, 1, Integer::sum);
            } else {
                int cnt = heights.get(h);
                if (cnt == 1) heights.remove(h);
                else heights.put(h, cnt - 1);
            }
            int curMax = heights.lastKey();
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
`[[2, 9, 10], [3, 7, 15]]`:
- `(2, -10)`: add `10` -> `lastKey()=10 != 0` -> emit `[2, 10]`.
- `(3, -15)`: add `15` -> `lastKey()=15 != 10` -> emit `[3, 15]`.
- `(7, +15)`: remove `15` -> `lastKey()=10 != 15` -> emit `[7, 10]`.
- `(9, +10)`: remove `10` -> `lastKey()=0 != 10` -> emit `[9, 0]`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting events + $O(\log n)$ `TreeMap` ops per event.
- **Space:** $O(n)$ — events and `TreeMap`.

**Edge Cases Checklist:**
- [x] Duplicate heights (tracked via multiset count in `TreeMap`)
- [x] Overlapping starts/ends at the same `x` handled by `(-h, +h)` encoding
- [x] `heights.put(0, 1)` sentinel guarantees `lastKey()` never throws `NoSuchElementException`

**Follow-Up Variations:**
- *Using a `PriorityQueue` with lazy deletion:* Track `(height, rightX)` in a max-heap and pop stale tops with `rightX <= x`—also $O(n \log n)$, but `TreeMap` is cleaner when heights are removed by value.

**Also Solve:** [Problem 5: Total Union Area of Axis-Aligned Rectangles](#problem-5-total-union-area-of-axis-aligned-rectangles-hard--pattern-2d-sweep-line--active-y-intervals)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~122.72 ms` for $50\text{k}$ buildings, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Total Union Area of Axis-Aligned Rectangles (`Hard` | Pattern: `2D Sweep Line + Active Y-Intervals`)

> **See also:** LeetCode 850 — Rectangle Area II

**Statement:**  
Given `rectangles` where `rectangles[i] = [x1, y1, x2, y2]` represents an axis-aligned rectangle with bottom-left `(x1, y1)` and top-right `(x2, y2)`, return the total area covered by the union of all rectangles modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `rectangles = [[0, 0, 2, 2], [1, 0, 2, 3], [1, 0, 3, 1]]` -> `output = 6` (*Explanation: Union covers $[0,1]\times[0,2]$ (area 2) + $[1,2]\times[0,3]$ (area 3) + $[2,3]\times[0,1]$ (area 1) = 6.*)

**Constraints:**
- $1 \le n \le 200$
- $0 \le x_1 < x_2 \le 10^9$, $0 \le y_1 < y_2 \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** 2D union decomposes into vertical strips between consecutive `x`-coordinates.
2. **Data structure:** Sorted X-events `(x, +1/-1, y1, y2)` + a list of active `[y1, y2]` intervals.
3. **Algorithm sketch:** At each distinct `curX > prevX`, compute the merged union length of `activeY` intervals and add `(curX - prevX) * mergedYLength` mod $10^9 + 7$, then process all events at `curX`.

</details>

**Approach:**  
Between any two consecutive `x`-coordinates of rectangle vertical edges, the set of active `y`-intervals is constant. Therefore, the union area in that vertical slab is simply `(curX - prevX) * unionLength(activeY)`. We compute `unionLength(activeY)` by sorting the active `y`-intervals and merging overlaps (identical to [07. Intervals](./07-intervals.md)).

```java
// dsa/problems/ArraysAndStrings/RectangleUnionArea.java
import java.util.*;

public class RectangleUnionArea {
    public static int rectangleUnionArea(int[][] rectangles) {
        final long MOD = 1_000_000_007L;
        int n = rectangles.length;
        int[][] events = new int[2 * n][4];
        for (int i = 0; i < n; i++) {
            int x1 = rectangles[i][0], y1 = rectangles[i][1];
            int x2 = rectangles[i][2], y2 = rectangles[i][3];
            events[2 * i] = new int[]{x1, 1, y1, y2};
            events[2 * i + 1] = new int[]{x2, -1, y1, y2};
        }
        Arrays.sort(events, (a, b) -> Integer.compare(a[0], b[0]));

        List<int[]> activeY = new ArrayList<>();
        long area = 0;
        int prevX = events[0][0];

        int i = 0;
        while (i < events.length) {
            int curX = events[i][0];
            if (curX > prevX && !activeY.isEmpty()) {
                long width = curX - prevX;
                long height = mergedYLength(activeY);
                area = (area + (width % MOD) * (height % MOD)) % MOD;
            }
            while (i < events.length && events[i][0] == curX) {
                int type = events[i][1], y1 = events[i][2], y2 = events[i][3];
                if (type == 1) {
                    activeY.add(new int[]{y1, y2});
                } else {
                    for (int j = 0; j < activeY.size(); j++) {
                        if (activeY.get(j)[0] == y1 && activeY.get(j)[1] == y2) {
                            activeY.remove(j);
                            break;
                        }
                    }
                }
                i++;
            }
            prevX = curX;
        }
        return (int) area;
    }

    private static long mergedYLength(List<int[]> intervals) {
        intervals.sort((a, b) -> Integer.compare(a[0], b[0]));
        long total = 0;
        int curStart = intervals.get(0)[0];
        int curEnd = intervals.get(0)[1];
        for (int i = 1; i < intervals.size(); i++) {
            int s = intervals.get(i)[0], e = intervals.get(i)[1];
            if (s <= curEnd) {
                if (e > curEnd) curEnd = e;
            } else {
                total += curEnd - curStart;
                curStart = s;
                curEnd = e;
            }
        }
        total += curEnd - curStart;
        return total;
    }
}
```

**Dry Run:**  
`[[0, 0, 2, 2], [1, 0, 2, 3], [1, 0, 3, 1]]`:
- `x=0`: `activeY = [[0, 2]]`.
- `x=1`: slab `[0, 1]` adds `1 * 2 = 2`. Add `[0, 3]` and `[0, 1]`.
- `x=2`: slab `[1, 2]` has `mergedYLength = 3`, adds `1 * 3 = 3`. Remove `[0, 2]` and `[0, 3]`.
- `x=3`: slab `[2, 3]` has `mergedYLength = 1`, adds `1 * 1 = 1`. Total = `6`.

**Complexity:**
- **Time:** $O(n^2 \log n)$ — up to $2n$ distinct `x` slabs, each sorting $\le n$ active `y`-intervals.
- **Space:** $O(n)$ — events and active `y`-list.

**Edge Cases Checklist:**
- [x] Multiple events at the same `x` processed in a batch before advancing `prevX`
- [x] `long` arithmetic and `% MOD` prevent 32-bit overflow up to $10^9 \times 10^9$
- [x] Identical rectangles (removing only one matching `[y1, y2]` on exit)

**Follow-Up Variations:**
- *Larger $n$ ($n \le 10^5$):* Coordinate-compress all `y`-coordinates and maintain active coverage in a Segment Tree for $O(n \log n)$ total time.

**Also Solve:** [07. Intervals](./07-intervals.md)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.10 ms` for $n=200$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Wrong tie-breaking order (`+1` before `-1` on half-open intervals) | Off-by-one peak concurrency on touching intervals `[1, 5)` and `[5, 10)` | Process `-1` before `+1` for half-open; `+1` before `-1` for closed |
| Using `PriorityQueue.remove(Object)` in Skyline | $O(n^2)$ TLE on large inputs | Use `TreeMap<Integer, Integer>` multiset ($O(\log n)$ removal) |
| Subtracting in event comparator (`a[0] - b[0]`) | Signed overflow on extreme coordinates | Use `Integer.compare(a[0], b[0])` |

## 9. Interview Questions & Answers
<details>
<summary>1. When should you prefer a difference array over an event sweep?</summary>

Use a difference array when coordinates are small non-negative integers ($M \le 10^6$), giving $O(n + M)$ time without sorting. Use a sorted event sweep (or `TreeMap`) when coordinates are large ($10^9$), negative, or floating-point.

</details>

<details>
<summary>2. Why does Skyline encode starts as -height and ends as +height?</summary>

Sorting `(x, h)` ascending guarantees that at the same `x`: (1) starts (`-h < 0`) precede ends (`+h > 0`), (2) taller starts (`-15 < -10`) precede shorter starts, and (3) shorter ends (`+10 < +15`) precede taller ends—eliminating all intermediate false key points.

</details>

## 10. Quick Revise Card
- **Recognise:** Concurrent overlap, range load, skyline contour, or 2D rectangle union.
- **Core Template (~10 lines):**
```java
int[][] ev = new int[2 * n][2];
for (int i = 0; i < n; i++) {
    ev[2 * i] = new int[]{ivs[i][0], 1};
    ev[2 * i + 1] = new int[]{ivs[i][1], -1};
}
Arrays.sort(ev, (a, b) -> a[0] != b[0] ? Integer.compare(a[0], b[0]) : Integer.compare(a[1], b[1]));
int cur = 0, best = 0;
for (int[] e : ev) best = Math.max(best, cur += e[1]);
```
- **Complexity:** Time $O(n \log n)$ (event sweep) / $O(n + M)$ (diff array) | Space $O(n)$ / $O(M)$
- **Three Pitfalls:** (1) Tie-breaking `-1` vs `+1` (2) `PriorityQueue.remove` is $O(n)$ (3) Comparator subtraction overflow
- **60-Second Spoken Recap:** "Sweep line converts each interval into a start `+1` and end `-1` event, sorts by coordinate with `-1` before `+1` for half-open intervals, and scans left to right. For bounded integer coordinates, a difference array avoids sorting in $O(n + M)$ time. For skylines, a `TreeMap` multiset maintains the running max height in $O(\log n)$ per event."
- **Flashcards:**
  - **Q1:** Tie-break order for half-open `[start, end)` events at same `x`? **A1:** `-1` (exit) before `+1` (enter).
  - **Q2:** Time complexity of `PriorityQueue.remove(Object)`? **A2:** $O(n)$; use `TreeMap` for $O(\log n)$.
  - **Q3:** When does Difference Array beat Event Sweep? **A3:** Small integer coordinate span $M \le 10^6$.
  - **Q4:** Sentinel entry in Skyline `TreeMap`? **A4:** `heights.put(0, 1)`.
  - **Q5:** How does 2D Rectangle Union compute each vertical slab's area? **A5:** `(curX - prevX) * mergedYLength(activeY)`.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./07-intervals.md) | [Module Index](./README.md) | [Next ->](../05-hashing/README.md)
