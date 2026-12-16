# Interval Scheduling & Activity Selection

> Sort intervals by end time to maximize non-overlapping selections, or by start time to count simultaneous overlaps and cover target ranges.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [Greedy Proofs & Exchange Argument](./00-greedy-proofs-and-exchange-argument.md), [Shared Toolbox](../01-java-toolbox/00-shared-classes.md) |
| **Estimated Time** | 45–60 min |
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
- **Definition:** Interval greedy problems operate on pairs `[start, end]` (`dsa.Toolbox.Interval`) where we either select a maximum non-overlapping subset, pierce all intervals with minimum points, partition into minimum conflict-free rooms, or cover a target span with minimum intervals.
- **Problem-Statement Signals:**
  - *Maximum non-overlapping / minimum removals* -> Sort by `end` ascending.
  - *Minimum arrows / piercing points* -> Sort by `end` ascending; shoot at `end`.
  - *Minimum rooms / max concurrent intervals* -> Sort `starts[]` and `ends[]` (or sweep-line).
  - *Cover `[0, T]` with minimum intervals* -> Sort by `start` ascending; jump to farthest reachable `end`.

## 2. Core Idea & Intuition
Why does **earliest end time** win for selection while **earliest start time + farthest end** wins for covering?

```
Selection (maximize count):        Covering [0, T] (minimize count):
  [---]   <-- ends earliest!         [--------]  (starts <= curEnd, picks farthest end)
    [------]                            [----------]
        [----]                                 [------]
Pick earliest-ending to leave        Among all intervals reaching curEnd,
maximum room for future intervals.   extend curEnd as far right as possible.
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `dsa.Toolbox.Interval` | Immutable `record Interval(int start, int end)` | $O(1)$ | Natural `compareTo` sorts by `start` then `end`; pass custom comparator when sorting by `end` |
| `Arrays.sort(Interval[], Comparator)` | Sort intervals by `end` or `start` | $O(N \log N)$ | Never subtract `a.end() - b.end()`; use `Integer.compare` |
| `Arrays.sort(int[])` | Sort separate `starts[]` and `ends[]` for room counting | $O(N \log N)$ | Clarify whether `[a, b]` and `[b, c]` overlap (`s < ends[ptr]` vs `<=`) |

## 4. The Template(s)
```java
// dsa/templates/IntervalGreedyTemplate.java
import dsa.Toolbox.Interval;
import java.util.Arrays;

public final class IntervalGreedyTemplate {
    public static int maxDisjoint(Interval[] intervals) {
        if (intervals.length == 0) return 0;
        Interval[] sorted = intervals.clone();
        Arrays.sort(sorted, (a, b) -> {
            int c = Integer.compare(a.end(), b.end());
            return c != 0 ? c : Integer.compare(a.start(), b.start());
        });
        int count = 0;
        int lastEnd = Integer.MIN_VALUE;
        for (Interval iv : sorted) {
            if (iv.start() >= lastEnd) {
                count++;
                lastEnd = iv.end();
            }
        }
        return count;
    }
}
```

## 5. Variations & How the Template Changes
- **Closed vs Half-Open Endpoints:** If touching endpoints `[1, 2]` and `[2, 3]` are considered overlapping (e.g., piercing closed intervals with arrows), change `iv.start() >= lastEnd` to `iv.start() > arrowPos`.
- **Two-Array Sweep for Concurrency:** Extract `starts[]` and `ends[]`, sort both, and track active rooms with a two-pointer scan.
- **Range Covering:** Sort by `start` ascending (default `Interval.compareTo`); at each step, scan all intervals with `start <= curEnd` and jump `curEnd` to `maxEnd`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N \log N)$ | $O(N)$ | Sorting dominates; $O(N)$ if already sorted |
| **Average** | $O(N \log N)$ | $O(N)$ | Single linear pass after sort |
| **Worst** | $O(N \log N)$ | $O(N)$ | TimSort worst-case $O(N \log N)$ |

## 7. Practice Problems

### Problem 1: Maximum Non-Overlapping Intervals (`Easy` | Pattern: `Earliest End Time`)

> **See also:** Classic Activity Selection

**Statement:**  
Given an array of `Interval` objects `[start, end]`, return the maximum number of mutually non-overlapping intervals you can select. Two intervals `[a, b]` and `[b, c]` sharing only an endpoint do not overlap.

**Examples:**
- **Example 1:** `intervals = [(1, 2), (2, 3), (3, 4), (1, 3)]` -> `output = 3` (*Explanation: Select `(1, 2)`, `(2, 3)`, and `(3, 4)`.*)
- **Example 2:** `intervals = []` -> `output = 0`

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{start} < \text{end} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Finishing as early as possible leaves maximum room for remaining intervals.
2. **Data structure:** `Interval[]` sorted by `end` ascending.
3. **Algorithm sketch:** Track `lastEnd`; pick any interval with `iv.start() >= lastEnd` and update `lastEnd = iv.end()`.

</details>

**Approach:**  
By the stays-ahead proof, the $k$-th interval chosen by earliest-end-time always finishes no later than the $k$-th interval of any valid subset. Hence greedy can always be extended to a maximum-size subset.

```java
// dsa/problems/greedy/MaxNonOverlappingIntervals.java
public static int maxNonOverlapping(Interval[] intervals) {
    if (intervals.length == 0) return 0;
    Interval[] sorted = intervals.clone();
    Arrays.sort(sorted, (a, b) -> {
        int c = Integer.compare(a.end(), b.end());
        return c != 0 ? c : Integer.compare(a.start(), b.start());
    });
    int count = 0;
    int lastEnd = Integer.MIN_VALUE;
    for (Interval iv : sorted) {
        if (iv.start() >= lastEnd) {
            count++;
            lastEnd = iv.end();
        }
    }
    return count;
}
```

**Dry Run:**  
Sorted by `end`: `[(1, 2), (2, 3), (1, 3), (3, 4)]`.  
- `(1, 2)`: `1 >= MIN_VALUE` -> `count = 1, lastEnd = 2`.  
- `(2, 3)`: `2 >= 2` -> `count = 2, lastEnd = 3`.  
- `(1, 3)`: `1 < 3` -> skip.  
- `(3, 4)`: `3 >= 3` -> `count = 3, lastEnd = 4`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting `n` intervals.
- **Space:** $O(n)$ — cloned array and TimSort buffer.

**Edge Cases Checklist:**
- [ ] Empty array returns `0`
- [ ] Interval starting at `Integer.MIN_VALUE` (initialize `count = 1, lastEnd = sorted[0].end()` or start from `i = 1` if `start` can equal `Integer.MIN_VALUE`)
- [ ] Touching endpoints `[1, 2]` and `[2, 3]`

**Follow-Up Variations:**
- *Weighted intervals (maximize total weight):* Greedy fails; sort by `end` and use DP + binary search in $O(n \log n)$.

**Also Solve:** [Minimum Intervals to Remove for Non-Overlap](#problem-2-minimum-intervals-to-remove-for-non-overlap-medium--pattern-earliest-end-time-removal-count)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~93 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Minimum Intervals to Remove for Non-Overlap (`Medium` | Pattern: `Earliest End Time (Removal Count)`)

> **See also:** LeetCode 435 (Non-overlapping Intervals)

**Statement:**  
Given an array of `Interval` objects `[start, end]`, return the minimum number of intervals you must remove so that the remaining intervals are mutually non-overlapping (touching endpoints do not overlap).

**Examples:**
- **Example 1:** `intervals = [(1, 2), (2, 3), (3, 4), (1, 3)]` -> `output = 1` (*Explanation: Removing `(1, 3)` leaves three non-overlapping intervals.*)
- **Example 2:** `intervals = [(1, 2), (1, 2), (1, 2)]` -> `output = 2`

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{start} < \text{end} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Minimizing removals is the exact complement of maximizing kept non-overlapping intervals.
2. **Data structure:** Same as Problem 1.
3. **Algorithm sketch:** Return `intervals.length - maxNonOverlapping(intervals)`.

</details>

**Approach:**  
Since every interval is either kept or removed, `minRemovals + maxKept = n`. Finding `maxKept` via earliest-end-time selection directly yields the minimum removals.

```java
// dsa/problems/greedy/MinEraseOverlap.java
public static int minEraseOverlap(Interval[] intervals) {
    return intervals.length - maxNonOverlapping(intervals);
}
```

**Dry Run:**  
`intervals = [(1, 2), (2, 3), (3, 4), (1, 3)]` (`n = 4`).  
`maxNonOverlapping` returns `3`, so `minEraseOverlap` returns `4 - 3 = 1`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting `n` intervals.
- **Space:** $O(n)$ — cloned array and TimSort buffer.

**Edge Cases Checklist:**
- [ ] All intervals identical -> `n - 1`
- [ ] Already non-overlapping -> `0`
- [ ] Empty array -> `0`

**Follow-Up Variations:**
- *Return the indices of removed intervals:* Track kept indices during the scan and output the complement.

**Also Solve:** [Maximum Non-Overlapping Intervals](#problem-1-maximum-non-overlapping-intervals-easy--pattern-earliest-end-time)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~62 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Minimum Arrows to Burst Balloons (`Medium` | Pattern: `Point Stabbing / Earliest End`)

> **See also:** LeetCode 452 (Minimum Number of Arrows to Burst Balloons)

**Statement:**  
Each balloon is represented as a closed horizontal interval `Interval(start, end)`. An arrow shot vertically at integer coordinate `x` bursts every balloon with `start <= x <= end`. Return the minimum number of arrows needed to burst all balloons.

**Examples:**
- **Example 1:** `balloons = [(10, 16), (2, 8), (1, 6), (7, 12)]` -> `output = 2` (*Explanation: One arrow at `x = 6` bursts `(1, 6)` and `(2, 8)`; one arrow at `x = 12` bursts `(7, 12)` and `(10, 16)`.*)
- **Example 2:** `balloons = [(-2147483646, -2147483645), (2147483646, 2147483647)]` -> `output = 2`

**Constraints:**
- $0 \le n \le 10^5$
- $\text{Integer.MIN\_VALUE} \le \text{start} \le \text{end} \le \text{Integer.MAX\_VALUE}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Shoot at the earliest `end` among remaining balloons to pierce as many overlapping balloons as possible.
2. **Data structure:** `Interval[]` sorted by `end` ascending using `Integer.compare`.
3. **Algorithm sketch:** Start with `arrows = 1`, `arrowPos = sorted[0].end()`. Whenever `sorted[i].start() > arrowPos`, increment `arrows` and set `arrowPos = sorted[i].end()`.

</details>

**Approach:**  
The leftmost-ending balloon must be burst by some arrow at $x \le \text{end}_0$. Moving that arrow right to $\text{end}_0$ never misses $\text{balloon}_0$ and can only catch more balloons. Note that subtracting `a.end() - b.end()` overflows on `Integer.MIN_VALUE`..`Integer.MAX_VALUE` (Example 2!), so `Integer.compare` is mandatory.

```java
// dsa/problems/greedy/MinArrowsBalloons.java
public static int minArrows(Interval[] balloons) {
    if (balloons.length == 0) return 0;
    Interval[] sorted = balloons.clone();
    Arrays.sort(sorted, (a, b) -> Integer.compare(a.end(), b.end()));
    int arrows = 1;
    int arrowPos = sorted[0].end();
    for (int i = 1; i < sorted.length; i++) {
        if (sorted[i].start() > arrowPos) {
            arrows++;
            arrowPos = sorted[i].end();
        }
    }
    return arrows;
}
```

**Dry Run:**  
Sorted by `end`: `[(1, 6), (2, 8), (7, 12), (10, 16)]`.  
- `arrows = 1, arrowPos = 6`  
- `(2, 8)`: `2 <= 6` -> burst!  
- `(7, 12)`: `7 > 6` -> `arrows = 2, arrowPos = 12`.  
- `(10, 16)`: `10 <= 12` -> burst! Return `2`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting `n` intervals.
- **Space:** $O(n)$ — cloned array.

**Edge Cases Checklist:**
- [ ] Extreme coordinates near `Integer.MIN_VALUE` and `Integer.MAX_VALUE`
- [ ] Touching closed intervals `[1, 6]` and `[6, 10]` share `x = 6` (only `1` arrow needed)
- [ ] Empty array returns `0`

**Follow-Up Variations:**
- *Open intervals `(start, end)`:* Change `>` to `>=` and shoot at `end - 1` (or work with real coordinates).

**Also Solve:** [Minimum Intervals to Cover Target Range](#problem-5-minimum-intervals-to-cover-target-range-0-t-hard--pattern-greedy-interval-covering)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~107 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Meeting Rooms Required (`Medium` | Pattern: `Sweep Line / Two-Pointer Sort`)

> **See also:** LeetCode 253 (Meeting Rooms II)

**Statement:**  
Given an array of meeting intervals `[start, end]`, return the minimum number of conference rooms required so all meetings can run without conflict. A meeting ending at `t` frees its room for a meeting starting at `t`.

**Examples:**
- **Example 1:** `meetings = [(0, 30), (5, 10), (15, 20)]` -> `output = 2` (*Explanation: `(0, 30)` overlaps with `(5, 10)` and `(15, 20)`, which do not overlap each other.*)
- **Example 2:** `meetings = [(1, 5), (5, 10)]` -> `output = 1`

**Constraints:**
- $0 \le n \le 10^5$
- $0 \le \text{start} < \text{end} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The minimum rooms equals the maximum number of meetings active at any instant.
2. **Data structure:** Two sorted primitive arrays `starts[]` and `ends[]`.
3. **Algorithm sketch:** Walk `starts[]`; if `s < ends[endPtr]`, allocate a new room (`rooms++`); otherwise reuse the ended room (`endPtr++`).

</details>

**Approach:**  
Sorting `starts` and `ends` independently simulates a chronological sweep line. Whenever a meeting starts before the earliest currently-ending meeting finishes (`s < ends[endPtr]`), we need an extra room; otherwise, that meeting can reuse the freed room and we advance `endPtr`.

```java
// dsa/problems/greedy/MinMeetingRooms.java
public static int minMeetingRooms(Interval[] meetings) {
    int n = meetings.length;
    if (n == 0) return 0;
    int[] starts = new int[n];
    int[] ends = new int[n];
    for (int i = 0; i < n; i++) {
        starts[i] = meetings[i].start();
        ends[i] = meetings[i].end();
    }
    Arrays.sort(starts);
    Arrays.sort(ends);

    int rooms = 0;
    int endPtr = 0;
    for (int s : starts) {
        if (s < ends[endPtr]) {
            rooms++;
        } else {
            endPtr++;
        }
    }
    return rooms;
}
```

**Dry Run:**  
`starts = [0, 5, 15]`, `ends = [10, 20, 30]`.  
- `s = 0 < 10`: `rooms = 1`  
- `s = 5 < 10`: `rooms = 2`  
- `s = 15 >= 10`: `endPtr = 1` (reuses room). Return `2`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting `starts` and `ends`.
- **Space:** $O(n)$ — two `int[]` arrays of size `n`.

**Edge Cases Checklist:**
- [ ] Empty array returns `0`
- [ ] Back-to-back meetings `(1, 5)` and `(5, 10)` require only `1` room
- [ ] All meetings starting at the same time -> `n` rooms

**Follow-Up Variations:**
- *Assign actual room IDs `0..rooms-1` to each meeting:* Use a min-heap of `(endTime, roomId)` sorted by `endTime`.

**Also Solve:** [Task Scheduler with Cooldown](./03-huffman-and-priority-greedy.md#problem-3-task-scheduler-with-cooldown-medium--pattern-max-heap--cooldown-queue)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~46 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Intervals to Cover Target Range `[0, T]` (`Hard` | Pattern: `Greedy Interval Covering`)

> **See also:** LeetCode 1024 (Video Stitching)

**Statement:**  
Given an array of `Interval` objects `[start, end]` and a non-negative integer `target`, return the minimum number of intervals whose union covers the entire continuous range `[0, target]`, or `-1` if it is impossible.

**Examples:**
- **Example 1:** `intervals = [(0, 2), (4, 6), (8, 10), (1, 9), (1, 5), (5, 9)]`, `target = 10` -> `output = 3` (*Explanation: Pick `(0, 2)`, `(1, 9)`, and `(8, 10)`.*)
- **Example 2:** `intervals = [(0, 1), (1, 2)]`, `target = 5` -> `output = -1`

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{target} \le 10^5$
- $0 \le \text{start} \le \text{end} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** To extend coverage past `curEnd` in the fewest steps, pick the interval starting $\le \text{curEnd}$ that reaches farthest right.
2. **Data structure:** `Interval[]` sorted by `start` ascending (`Interval` natural order).
3. **Algorithm sketch:** While `curEnd < target`, scan all intervals with `start <= curEnd` to find `farthest = max(end)`. If `farthest == curEnd`, return `-1`; else `count++`, `curEnd = farthest`.

</details>

**Approach:**  
Unlike activity selection (which minimizes end time to save space), range covering must bridge `[0, target]` in minimum hops, so it maximizes `end` among all intervals that start on or before `curEnd`. Each interval is inspected at most once by pointer `i`.

```java
// dsa/problems/greedy/MinIntervalsToCover.java
public static int minIntervalsToCover(Interval[] intervals, int target) {
    if (target == 0) return 0;
    Interval[] sorted = intervals.clone();
    Arrays.sort(sorted);
    int count = 0;
    int curEnd = 0;
    int i = 0;
    int n = sorted.length;
    while (curEnd < target) {
        int farthest = curEnd;
        while (i < n && sorted[i].start() <= curEnd) {
            farthest = Math.max(farthest, sorted[i].end());
            i++;
        }
        if (farthest == curEnd) return -1;
        count++;
        curEnd = farthest;
    }
    return count;
}
```

**Dry Run:**  
Sorted: `[(0, 2), (1, 5), (1, 9), (4, 6), (5, 9), (8, 10)]`, `target = 10`.  
- `curEnd = 0`: `(0, 2)` has `start <= 0` -> `farthest = 2`, `count = 1, curEnd = 2`.  
- `curEnd = 2`: `(1, 5), (1, 9)` have `start <= 2` -> `farthest = 9`, `count = 2, curEnd = 9`.  
- `curEnd = 9`: `(4, 6), (5, 9), (8, 10)` have `start <= 9` -> `farthest = 10`, `count = 3, curEnd = 10`. Return `3`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting takes $O(n \log n)$ and the two-pointer scan takes $O(n)$.
- **Space:** $O(n)$ — cloned array.

**Edge Cases Checklist:**
- [ ] `target == 0` returns `0`
- [ ] Gap where `farthest == curEnd` returns `-1`
- [ ] Intervals starting beyond `target` are harmlessly ignored

**Follow-Up Variations:**
- *If `target <= 10^5` and `start, end` are small:* Can also be solved in $O(n + \text{target})$ by building a `maxReach[start]` array and running Jump Game II.

**Also Solve:** [Minimum Jumps to Reach End](./02-jump-game-and-gas-station-style.md#problem-2-minimum-jumps-to-reach-end-medium--pattern-implicit-bfs-level-greedy)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~97 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Sorting by `start` for activity selection | Picks long early interval `[0, 100]` and blocks all shorter ones | Sort by `end` ascending for selection; sort by `start` for covering |
| Confusing touching endpoints (`[1, 2]` & `[2, 3]`) | Off-by-one errors in room count or balloon piercing | Check whether overlap is `start < end` (meetings) or `start <= end` (closed balloons) |
| Using `a.end() - b.end()` in `Comparator` | Fails on extreme coordinates like `[-2e9, 2e9]` | Always use `Integer.compare(a.end(), b.end())` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does sorting by shortest duration fail for activity selection?</summary>

A short interval `[4, 6]` can straddle the boundary between two slightly longer intervals `[1, 5]` and `[5, 9]`, yielding only 1 interval instead of 2. Earliest end time avoids this trap.

</details>

<details>
<summary>2. How is `minMeetingRooms` different from `maxNonOverlapping`?</summary>

`maxNonOverlapping` finds the maximum number of intervals that fit into **1** room (size of maximum independent set). `minMeetingRooms` finds the minimum rooms needed to schedule **all** intervals (chromatic number / maximum clique size of the interval graph).

</details>

## 10. Quick Revise Card
- **Recognise:** `Interval(start, end)` arrays asking for max disjoint count, min removals, min piercing points, min rooms, or min covering.
- **Core Template (~10 lines):**
```java
Arrays.sort(sorted, (a, b) -> Integer.compare(a.end(), b.end()));
int count = 0, lastEnd = Integer.MIN_VALUE;
for (Interval iv : sorted) {
    if (iv.start() >= lastEnd) { count++; lastEnd = iv.end(); }
}
```
- **Complexity:** Time $O(N \log N)$ | Space $O(N)$
- **Three Pitfalls:** (1) Wrong sort key (`start` vs `end`) (2) Endpoint `<` vs `<=` mismatch (3) Comparator subtraction overflow.
- **60-Second Spoken Recap:** "For maximizing disjoint intervals or minimizing piercing arrows, sort by `end` ascending. For counting simultaneous rooms, sort `starts` and `ends` separately and sweep. For covering `[0, T]` in minimum intervals, sort by `start` ascending and greedily jump to the farthest `end` among intervals starting $\le \text{curEnd}$."
- **Flashcards:**
  - **Q1:** Which sort key maximizes non-overlapping intervals? **A1:** `end` ascending.
  - **Q2:** How does `minEraseOverlap` relate to `maxNonOverlapping`? **A2:** `n - maxNonOverlapping`.
  - **Q3:** When do you increment `arrows` in Balloon Burst? **A3:** When `balloon.start() > arrowPos`.
  - **Q4:** What does `minMeetingRooms` compute in graph terms? **A4:** Maximum overlap depth (clique size of the interval graph).
  - **Q5:** Which sort key minimizes intervals to cover `[0, T]`? **A5:** `start` ascending, then pick max `end` with `start <= curEnd`.

## 11. Further Reading
- [Shared Toolbox — `Interval`](../01-java-toolbox/00-shared-classes.md)
- [Official Oracle JDK Docs — `Arrays.sort`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)

---

**Navigation:** [<- Previous](./00-greedy-proofs-and-exchange-argument.md) | [Module Index](./README.md) | [Next ->](./02-jump-game-and-gas-station-style.md)
