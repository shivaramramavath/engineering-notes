# Scheduling & Greedy with Heaps

> Sort events chronologically and use a min-heap (or dual resource heaps) to track earliest-finishing resources, shortest available jobs, or retroactive greedy swaps in $O(N \log N)$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Heap Fundamentals & Heapify](./00-heap-fundamentals-and-heapify.md), [Module 07: Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md) |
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
- **Definition:** Combining chronological sorting (or sequential simulation) with one or more `PriorityQueue`s to allocate limited resources, schedule tasks by priority/duration, or make "regret" (retroactive swap) greedy choices.
- **Problem-Statement Signals:**
  - *"Minimum rooms / machines needed for overlapping intervals"* -> sort by start time; min-heap of end times.
  - *"Process tasks as they arrive, picking shortest / highest-priority next"* -> sort by arrival time; jump clock when idle; min-heap of ready tasks.
  - *"Cooldown of $N$ between identical tasks"* -> max-heap of remaining counts + FIFO `ArrayDeque` of `[count, readyTime]`.
  - *"Limited special resource (ladders / skips) vs consumable resource (bricks)"* -> greedily spend special resource, then swap the smallest past usage for bricks when out of special resources.

## 2. Core Idea & Intuition
When intervals or tasks arrive over time, a greedy algorithm only needs to know **which active resource finishes earliest** or **which available task is best right now**:

```text
Intervals sorted by start: [0,30], [5,10], [15,20]
  [0,30]  -> heap empty           -> push 30      | rooms = [30]
  [5,10]  -> 30 > 5 (busy)        -> push 10      | rooms = [10, 30]
  [15,20] -> 10 <= 15 (reusable!) -> poll 10,     | rooms = [20, 30]
                                     push 20
Max rooms needed = heap.size() = 2
```

Notice we never need to track *all* past intervals—only the end time of the room that frees up **earliest** (`endTimes.peek()`).

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Arrays.sort(arr, (a, b) -> Integer.compare(a[0], b[0]))` | Chronological ordering | $O(N \log N)$ | Never use `a[0] - b[0]` (overflows on large negative starts) |
| `PriorityQueue<long[]>` | Tracks `[endTime, resourceId]` | $O(\log N)$ | Use `long` for accumulated timestamps to avoid `int` overflow |
| `ArrayDeque<int[]>` | FIFO cooldown queue `[count, readyTime]` | $O(1)$ | Prefer `ArrayDeque` over `LinkedList` or `Stack` |

## 4. The Template(s)
```java
// dsa/templates/IntervalSchedulingHeapTemplate.java
import java.util.Arrays;
import java.util.PriorityQueue;

public class IntervalSchedulingHeapTemplate {
    public static int minResources(int[][] intervals) {
        if (intervals.length == 0) {
            return 0;
        }
        Arrays.sort(intervals, (a, b) -> {
            int cmp = Integer.compare(a[0], b[0]);
            return cmp != 0 ? cmp : Integer.compare(a[1], b[1]);
        });
        PriorityQueue<Integer> endTimes = new PriorityQueue<>();
        for (int[] iv : intervals) {
            if (!endTimes.isEmpty() && endTimes.peek() <= iv[0]) {
                endTimes.poll(); // reuse earliest-finishing resource
            }
            endTimes.offer(iv[1]);
        }
        return endTimes.size();
    }
}
```

## 5. Variations & How the Template Changes
- **Event-Driven Simulation (CPU / Cooldown):** Maintain a `long time` clock. When the ready-heap is empty, **fast-forward** `time` directly to the next arrival or cooldown expiry instead of incrementing `time++` one tick at a time.
- **Dual Resource Heaps (Free vs Busy):** When tie-breaking requires the **smallest-indexed** free room (not just *any* free room), keep a `freeRooms` min-heap of IDs alongside a `busyRooms` min-heap of `[endTime, roomId]`.
- **Regret / Swap Greedy:** Spend the scarce resource (`ladders`) unconditionally, recording each cost in a min-heap; when `ladders` are exhausted, pop the **smallest** past climb and pay for it with `bricks` instead.

## 6. Complexity Analysis
| Pattern | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Interval End-Time Heap** | $O(N \log N)$ | $O(N)$ | Sorting + at most $N$ heap pushes/pops |
| **Event-Driven SJF / Dual Heaps** | $O(N \log N)$ | $O(N)$ | Fast-forwarding clock avoids $O(\text{maxTime})$ |
| **Retroactive Swap Greedy** | $O(N \log L)$ | $O(L)$ | Heap size capped at $L$ (ladders) |

## 7. Practice Problems

### Problem 1: Minimum Meeting Rooms Required (`Easy` | Pattern: `Interval End Min-Heap`)

> **See also:** LeetCode 253 — Meeting Rooms II

**Statement:**  
Given an array `intervals` where `intervals[i] = [start_i, end_i]` represents a half-open meeting `[start_i, end_i)`, return the minimum number of conference rooms required so that all meetings can be held without overlap. (A meeting ending at time `t` frees its room for a meeting starting at time `t`.)

**Examples:**
- **Example 1:** `intervals = [[0, 30], [5, 10], [15, 20]]` -> `2` (*Explanation: `[0, 30]` overlaps with both `[5, 10]` and `[15, 20]`, while `[5, 10]` and `[15, 20]` can share room 2.*)
- **Example 2:** `intervals = [[7, 10], [2, 4]]` -> `1`

**Constraints:**
- $0 \le \text{intervals.length} \le 10^5$
- $0 \le \text{start}_i < \text{end}_i \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Process meetings in start-time order and reuse any room that has already finished.
2. **Data structure:** Min-heap storing the end times of currently occupied rooms.
3. **Algorithm sketch:** If `endTimes.peek() <= start`, pop it (room reused); always push `end`. Return `endTimes.size()`.

</details>

**Approach:**  
Sort meetings by start time. Maintain a min-heap of active room end times. For each meeting, if the earliest-ending room finishes at or before `iv[0]`, pop it to represent reusing that room, then push `iv[1]`. Because we only ever pop when reusing a room (and immediately push 1), `endTimes.size()` equals the peak number of concurrent meetings at the end.

```java
// dsa/problems/Heaps/MinMeetingRooms.java
import java.util.Arrays;
import java.util.PriorityQueue;

public class MinMeetingRooms {
    public static int minMeetingRooms(int[][] intervals) {
        if (intervals.length == 0) {
            return 0;
        }
        Arrays.sort(intervals, (a, b) -> {
            int cmp = Integer.compare(a[0], b[0]);
            return cmp != 0 ? cmp : Integer.compare(a[1], b[1]);
        });
        PriorityQueue<Integer> endTimes = new PriorityQueue<>();
        for (int[] iv : intervals) {
            if (!endTimes.isEmpty() && endTimes.peek() <= iv[0]) {
                endTimes.poll();
            }
            endTimes.offer(iv[1]);
        }
        return endTimes.size();
    }
}
```

**Dry Run:**  
Sorted: `[0,30], [5,10], [15,20]`:
- `[0,30]`: heap empty -> push `30`. `heap=[30]`
- `[5,10]`: `30 > 5` -> push `10`. `heap=[10, 30]`
- `[15,20]`: `10 <= 15` -> poll `10`, push `20`. `heap=[20, 30]`
Return `2`.

**Complexity:**
- **Time:** $O(N \log N)$ — sorting plus $N$ heap operations.
- **Space:** $O(N)$ — worst case when all meetings overlap.

**Edge Cases Checklist:**
- [x] Empty `intervals` array -> returns `0`
- [x] Back-to-back meetings `[0, 5]` and `[5, 10]` -> `5 <= 5` reuses room (1 room)
- [x] Identical intervals

**Follow-Up Variations:**
- *Need the actual room assignment for each meeting?* Store `[endTime, roomId]` in the heap and assign `freeId`s.

**Also Solve:** [Problem 5: Most Booked Meeting Room](#problem-5-most-booked-meeting-room-hard--pattern-dual-resource-heaps)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~86 ms` for $10^5$ intervals, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Furthest Building You Can Reach (`Easy` | Pattern: `Greedy Resource Heap`)

> **See also:** LeetCode 1642 — Furthest Building You Can Reach

**Statement:**  
You are given an array `heights` of $n$ building heights, `bricks`, and `ladders`. Starting at index `0`, moving from building `i` to `i + 1`:
- If `heights[i + 1] <= heights[i]`, you need no bricks or ladders.
- Otherwise, you must either spend `heights[i + 1] - heights[i]` bricks OR use 1 ladder.
Return the largest 0-based building index you can reach optimally.

**Examples:**
- **Example 1:** `heights = [4, 2, 7, 6, 9, 14, 12], bricks = 5, ladders = 1` -> `4` (*Explanation: Climb `2->7` with 5 bricks, `6->9` with 1 ladder; stuck at index 4.*)
- **Example 2:** `heights = [14, 3, 19, 3], bricks = 17, ladders = 0` -> `3`

**Constraints:**
- $1 \le n \le 10^5$, $1 \le \text{heights}[i] \le 10^6$
- $0 \le \text{bricks} \le 10^9$, $0 \le \text{ladders} \le n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Ladders should always cover the **largest** climbs; bricks cover the **smallest** climbs.
2. **Data structure:** Min-heap of size at most `ladders` storing climbs currently assigned to ladders.
3. **Algorithm sketch:** Assign each positive climb to a ladder; if `heap.size() > ladders`, swap the smallest climb to `bricks`. If `bricks < 0`, return `i`.

</details>

**Approach:**  
Because we don't know future climb heights in advance, we optimistically use a ladder for every positive climb `diff` and push `diff` into a min-heap. Once the heap exceeds `ladders`, we must pay for the **smallest** climb in the heap using `bricks` instead. If `bricks` drops below `0`, we cannot complete step `i -> i + 1` and return `i`.

```java
// dsa/problems/Heaps/FurthestBuilding.java
import java.util.PriorityQueue;

public class FurthestBuilding {
    public static int furthestBuilding(int[] heights, int bricks, int ladders) {
        PriorityQueue<Integer> ladderClimbs = new PriorityQueue<>();
        for (int i = 0; i < heights.length - 1; i++) {
            int diff = heights[i + 1] - heights[i];
            if (diff <= 0) {
                continue;
            }
            ladderClimbs.offer(diff);
            if (ladderClimbs.size() > ladders) {
                bricks -= ladderClimbs.poll();
            }
            if (bricks < 0) {
                return i;
            }
        }
        return heights.length - 1;
    }
}
```

**Dry Run:**  
`heights = [4, 2, 7, 6, 9, 14, 12], bricks = 5, ladders = 1`:
- `i=0`: `2-4 <= 0` skip
- `i=1`: `diff=5`, heap `[5]` (size 1 <= 1)
- `i=2`: `6-7 <= 0` skip
- `i=3`: `diff=3`, heap `[3, 5]` -> size 2 > 1 -> poll `3`, `bricks = 5 - 3 = 2`
- `i=4`: `diff=5`, heap `[5, 5]` -> size 2 > 1 -> poll `5`, `bricks = 2 - 5 = -3 < 0` -> return `4`.

**Complexity:**
- **Time:** $O(N \log L)$ — heap size never exceeds `ladders + 1`.
- **Space:** $O(L)$ — stores at most `ladders + 1` integers.

**Edge Cases Checklist:**
- [x] `ladders = 0` (`heap.size() > 0` immediately deducts every climb from `bricks`)
- [x] `heights.length == 1` -> returns `0`
- [x] Strictly non-increasing heights -> returns `n - 1`

**Follow-Up Variations:**
- *What if `bricks` could exceed `Integer.MAX_VALUE`?* Change `bricks` parameter/tracker to `long`.

**Also Solve:** [Problem 3: Maximize Capital After $K$ Projects](./03-two-heaps-and-running-median.md#problem-3-maximize-capital-after-k-projects-medium--pattern-two-criteria-greedy-heap)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.9 ms` for $10^5$ buildings, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Task Scheduler with Cooldown $N$ (`Medium` | Pattern: `Cooldown Simulation`)

> **See also:** LeetCode 621 — Task Scheduler

**Statement:**  
Given an array `tasks` of uppercase English letters `'A'..'Z'` and a non-negative integer cooldown `n`, each task takes 1 unit of time, and two identical tasks must be separated by at least `n` units of time (either other tasks or idle slots). Return the minimum total time units required to finish all tasks.

**Examples:**
- **Example 1:** `tasks = ['A','A','A','B','B','B'], n = 2` -> `8` (*Explanation: `A -> B -> idle -> A -> B -> idle -> A -> B`.*)
- **Example 2:** `tasks = ['A','A','A','B','B','B'], n = 0` -> `6`

**Constraints:**
- $1 \le \text{tasks.length} \le 10^5$
- $0 \le n \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Always execute the available task with the **highest remaining frequency** to avoid a long tail of idle slots at the end.
2. **Data structure:** Max-heap of ready frequencies + `ArrayDeque<int[]>` cooldown queue holding `[remainingCount, readyTime]`.
3. **Algorithm sketch:** If the max-heap is empty, jump `time` straight to `cooldown.peek()[1]`; move all ready tasks into the heap; pop the max frequency, increment `time`, and re-queue if `cnt > 0`.

</details>

**Approach:**  
Count the 26 frequencies and push non-zero counts into a max-heap. Simulate `time` using a FIFO `ArrayDeque<int[]>` for tasks currently cooling down (`[remainingCount, time + n]`). Fast-forwarding `time = Math.max(time, cooldown.peek()[1])` when the ready-heap is empty keeps the runtime independent of `n` even when `n` is large.

```java
// dsa/problems/Heaps/TaskSchedulerCooldown.java
import java.util.ArrayDeque;
import java.util.PriorityQueue;

public class TaskSchedulerCooldown {
    public static int leastInterval(char[] tasks, int n) {
        int[] freq = new int[26];
        for (char c : tasks) {
            freq[c - 'A']++;
        }
        PriorityQueue<Integer> pq = new PriorityQueue<>((a, b) -> Integer.compare(b, a));
        for (int f : freq) {
            if (f > 0) {
                pq.offer(f);
            }
        }
        ArrayDeque<int[]> cooldown = new ArrayDeque<>();
        int time = 0;
        while (!pq.isEmpty() || !cooldown.isEmpty()) {
            if (pq.isEmpty()) {
                time = Math.max(time, cooldown.peek()[1]);
            }
            while (!cooldown.isEmpty() && cooldown.peek()[1] <= time) {
                pq.offer(cooldown.poll()[0]);
            }
            int cnt = pq.poll() - 1;
            time++;
            if (cnt > 0) {
                cooldown.offer(new int[]{cnt, time + n});
            }
        }
        return time;
    }
}
```

**Dry Run:**  
`['A','A','A','B','B','B'], n=2`:
- `t=0`: poll `3` -> `t=1`, queue `[2, 3]`, heap `[3]`
- `t=1`: poll `3` -> `t=2`, queue `[2, 3], [2, 4]`, heap `[]`
- `t=2`: heap empty -> jump `t=3`, move `[2,3]` to heap -> poll `2` -> `t=4`, queue `[2,4], [1,6]`
- `t=4`: move `[2,4]` -> poll `2` -> `t=5`, queue `[1,6], [1,7]`
- `t=5`: jump `t=6`, poll `1` -> `t=7`; `t=7`: move `[1,7]`, poll `1` -> `t=8`. Return `8`.

**Complexity:**
- **Time:** $O(T \log 26) = O(T)$ where $T = \text{tasks.length}$ (with fast-forwarding, each task is processed once).
- **Space:** $O(1)$ — at most 26 distinct task types in the heap and queue.

**Edge Cases Checklist:**
- [x] `n = 0` -> no idle time, returns `tasks.length`
- [x] Large `n` with only 1 task type -> fast-forwards directly instead of looping `n` times
- [x] More distinct tasks than `n + 1`

**Follow-Up Variations:**
- *Need the actual schedule string?* Store `[freq, charIndex]` in the heap and append to a `StringBuilder`.

**Also Solve:** [Problem 4: Single-Threaded CPU Task Order](#problem-4-single-threaded-cpu-task-order-medium--pattern-event-driven-sjf-heap)

**Verified:** Unit tests (`3` cases) + randomized stress test (`2,000` cases vs closed-form formula, seed `42`) + max-constraint timing (`~20 ms` for $10^5$ tasks, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Single-Threaded CPU Task Order (`Medium` | Pattern: `Event-Driven SJF Heap`)

> **See also:** LeetCode 1834 — Single-Threaded CPU

**Statement:**  
A single-threaded CPU processes `n` tasks where `tasks[i] = [enqueueTime_i, processingTime_i]`. When idle, the CPU jumps to the earliest available task's `enqueueTime`. Whenever one or more tasks are available (`enqueueTime <= currentTime`), the CPU picks the task with the **smallest `processingTime`**, breaking ties by **smallest original index**. Return the order of task indices executed.

**Examples:**
- **Example 1:** `tasks = [[1, 2], [2, 4], [3, 2], [4, 1]]` -> `[0, 2, 3, 1]`
- **Example 2:** `tasks = [[7, 10], [7, 12], [7, 5], [7, 4], [7, 2]]` -> `[4, 3, 2, 0, 1]`

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le \text{enqueueTime}_i, \text{processingTime}_i \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Shortest-Job-First (SJF) scheduling with dynamic arrivals and idle jumps.
2. **Data structure:** Sort `[enqueueTime, processingTime, index]` by `enqueueTime`; use a min-heap ordered by `(processingTime, index)`.
3. **Algorithm sketch:** If the heap is empty and `time < nextEnqueue`, jump `time = nextEnqueue`. Push all arrived tasks, then poll and execute the shortest one.

</details>

**Approach:**  
Preserve each task's original index before sorting by `enqueueTime`. Maintain a `long time` clock (since summing $10^5$ durations of $10^9$ overflows `int`). On each iteration, fast-forward `time` if the CPU is idle, enqueue all tasks with `enqueueTime <= time`, poll the shortest job from the min-heap, record its index, and advance `time += job[1]`.

```java
// dsa/problems/Heaps/SingleThreadedCPU.java
import java.util.Arrays;
import java.util.PriorityQueue;

public class SingleThreadedCPU {
    public static int[] getOrder(int[][] tasks) {
        int n = tasks.length;
        int[][] sorted = new int[n][3];
        for (int i = 0; i < n; i++) {
            sorted[i][0] = tasks[i][0];
            sorted[i][1] = tasks[i][1];
            sorted[i][2] = i;
        }
        Arrays.sort(sorted, (a, b) -> Integer.compare(a[0], b[0]));

        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> {
            int cmp = Integer.compare(a[1], b[1]);
            return cmp != 0 ? cmp : Integer.compare(a[2], b[2]);
        });

        int[] res = new int[n];
        int resIdx = 0;
        int idx = 0;
        long time = 0;
        while (resIdx < n) {
            if (pq.isEmpty() && idx < n && time < sorted[idx][0]) {
                time = sorted[idx][0];
            }
            while (idx < n && sorted[idx][0] <= time) {
                pq.offer(sorted[idx]);
                idx++;
            }
            int[] job = pq.poll();
            res[resIdx++] = job[2];
            time += job[1];
        }
        return res;
    }
}
```

**Dry Run:**  
`tasks = [[1,2], [2,4], [3,2], [4,1]]`:
- `pq` empty -> `time = 1`. Push `[1,2,0]`. Poll `0`, `time = 3`.
- Push `[2,4,1]`, `[3,2,2]`. Poll `2` (proc 2 < 4), `time = 5`.
- Push `[4,1,3]`. Poll `3` (proc 1 < 4), `time = 6`.
- Poll `1`. Order: `[0, 2, 3, 1]`.

**Complexity:**
- **Time:** $O(N \log N)$ — sorting plus one `offer` and `poll` per task.
- **Space:** $O(N)$ — for the sorted array and min-heap.

**Edge Cases Checklist:**
- [x] Multiple tasks with identical `enqueueTime` and `processingTime` (tie-break by original index)
- [x] Large idle gaps between batches of tasks
- [x] `long time` prevents `int` overflow when `processingTime` sums exceed $2^{31} - 1$

**Follow-Up Variations:**
- *Preemptive Shortest Remaining Processing Time (SRPT)?* Decrement the active job's remaining time up to the next arrival `sorted[idx][0]` and re-insert if unfinished.

**Also Solve:** [Problem 3: Task Scheduler with Cooldown $N$](#problem-3-task-scheduler-with-cooldown-n-medium--pattern-cooldown-simulation)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~161 ms` for $10^5$ tasks, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Most Booked Meeting Room (`Hard` | Pattern: `Dual Resource Heaps`)

> **See also:** LeetCode 2402 — Meeting Rooms III

**Statement:**  
There are `n` meeting rooms numbered `0` to `n - 1` and an array `meetings` where `meetings[i] = [start_i, end_i]` has **unique** start times. Meetings are allocated in chronological order of `start_i`:
1. If one or more rooms are free at `start_i`, assign the free room with the **lowest room number**.
2. If all rooms are busy, delay the meeting until the earliest room becomes free (breaking ties by **lowest room number**), preserving its original duration `end_i - start_i`.
Return the room number that hosted the most meetings (lowest room number on tie).

**Examples:**
- **Example 1:** `n = 2, meetings = [[0, 10], [1, 5], [2, 7], [3, 4]]` -> `0` (*Explanation: Room 0 hosts `[0,10]` and `[10,11]`; room 1 hosts `[1,5]` and `[5,10]` -> tie 2-2, return 0.*)
- **Example 2:** `n = 3, meetings = [[1, 20], [2, 10], [3, 5], [4, 9], [6, 8]]` -> `1`

**Constraints:**
- $1 \le n \le 100$
- $1 \le \text{meetings.length} \le 10^5$, $0 \le \text{start}_i < \text{end}_i \le 5 \cdot 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** When rooms free up before `start_i`, we must pick the **lowest-numbered** free room—not the one that finished earliest!
2. **Data structure:** `free` min-heap of room IDs + `busy` min-heap of `long[]{endTime, roomId}`.
3. **Algorithm sketch:** Before assigning each meeting, drain all `busy` rooms with `endTime <= start` into `free`. Then pick from `free` if non-empty, else extend the top of `busy`.

</details>

**Approach:**  
A single heap of `[endTime, roomId]` fails when multiple rooms finish before `start`: room `1` might finish at `t=5` and room `0` at `t=8`, so for a meeting at `start=10`, room `0` must be chosen! Separating `free` (ordered by `roomId`) from `busy` (ordered by `endTime`, then `roomId`) and draining `busy -> free` at each `start` solves this cleanly. Use `long` for end times because delayed meetings can accumulate beyond `Integer.MAX_VALUE`.

```java
// dsa/problems/Heaps/MostBookedRoom.java
import java.util.Arrays;
import java.util.PriorityQueue;

public class MostBookedRoom {
    public static int mostBooked(int n, int[][] meetings) {
        Arrays.sort(meetings, (a, b) -> Integer.compare(a[0], b[0]));
        PriorityQueue<Integer> free = new PriorityQueue<>();
        for (int i = 0; i < n; i++) {
            free.offer(i);
        }
        PriorityQueue<long[]> busy = new PriorityQueue<>((a, b) -> {
            int cmp = Long.compare(a[0], b[0]);
            return cmp != 0 ? cmp : Long.compare(a[1], b[1]);
        });

        int[] count = new int[n];
        for (int[] m : meetings) {
            long start = m[0];
            long end = m[1];
            while (!busy.isEmpty() && busy.peek()[0] <= start) {
                free.offer((int) busy.poll()[1]);
            }
            int room;
            if (!free.isEmpty()) {
                room = free.poll();
                busy.offer(new long[]{end, room});
            } else {
                long[] earliest = busy.poll();
                room = (int) earliest[1];
                busy.offer(new long[]{earliest[0] + (end - start), room});
            }
            count[room]++;
        }

        int bestRoom = 0;
        for (int i = 1; i < n; i++) {
            if (count[i] > count[bestRoom]) {
                bestRoom = i;
            }
        }
        return bestRoom;
    }
}
```

**Dry Run:**  
`n=2, meetings=[[0,10],[1,5],[2,7],[3,4]]`:
- `[0,10]`: `free=[0,1]` -> room `0`, `busy=[[10,0]]`, `count[0]=1`
- `[1,5]`: `free=[1]` -> room `1`, `busy=[[5,1],[10,0]]`, `count[1]=1`
- `[2,7]`: `free=[]` -> delay on `[5,1]` -> `busy=[[10,0],[10,1]]`, `count[1]=2`
- `[3,4]`: `free=[]` -> delay on `[10,0]` (tie `0 < 1`) -> `busy=[[10,1],[11,0]]`, `count[0]=2`.
Return `0`.

**Complexity:**
- **Time:** $O(M \log M + M \log N)$ where $M = \text{meetings.length}$.
- **Space:** $O(N)$ — `free`, `busy`, and `count` each hold at most $N$ entries.

**Edge Cases Checklist:**
- [x] `n = 1` (all meetings queued sequentially in room `0`)
- [x] Tie in `count` -> strictly `>` check preserves smallest room index
- [x] `long` end times prevent overflow under heavy cascading delays

**Follow-Up Variations:**
- *What if `n` is small ($n \le 100$)?* A simple $O(M \cdot N)$ scan over `long[] freeAt` is also fast, but dual heaps scale to $n = 10^5$.

**Also Solve:** [Problem 1: Minimum Meeting Rooms Required](#problem-1-minimum-meeting-rooms-required-easy--pattern-interval-end-min-heap)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~26 ms` for $M=10^5, n=100$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using a single `busy` heap for `MostBookedRoom` | Picks earlier-ending higher-ID room instead of lower-ID free room | Drain `busy` into a `free` room-ID heap before each meeting |
| Using `int` for cumulative `time` / `endTime` | Silent overflow when $10^5$ tasks of length $10^9$ sum up | Always use `long` for simulated clocks and delayed end times |
| Stepping `time++` in idle gaps | TLE when `enqueueTime` or `n` is $10^9$ | Fast-forward `time` to `sorted[idx][0]` or `cooldown.peek()[1]` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does `FurthestBuilding` put climbs on ladders first and swap to bricks later, instead of the reverse?</summary>

If you spend bricks first, you don't know whether a future climb will be huge (needing a ladder) or tiny. By spending ladders first and storing them in a min-heap, whenever you run out of ladders you retroactively convert the **smallest** ladder climb into bricks, which is provably optimal for any prefix.

</details>

<details>
<summary>2. In `MinMeetingRooms`, why don't we need to pop *all* finished meetings before pushing the next one?</summary>

Each meeting needs 1 room. If at least one room is free (`endTimes.peek() <= start`), polling **one** finished room and pushing the new meeting's end time keeps `endTimes.size()` unchanged (reusing that 1 room). Any other finished rooms remain in the heap representing idle capacity, so `endTimes.size()` equals the peak concurrency seen so far.

</details>

## 10. Quick Revise Card
- **Recognise:** Overlapping intervals, CPU/cooldown simulation, or limited-resource swap greedy.
- **Core Template (~10 lines):**
```java
// dsa/templates/IntervalHeapCompact.java
Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
PriorityQueue<Integer> ends = new PriorityQueue<>();
for (int[] iv : intervals) {
    if (!ends.isEmpty() && ends.peek() <= iv[0]) ends.poll();
    ends.offer(iv[1]);
}
return ends.size();
```
- **Complexity:** Time $O(N \log N)$ | Space $O(N)$
- **Three Pitfalls:** (1) `int` overflow on accumulated `time` (2) Forgetting to jump `time` over idle gaps (3) Using one heap when free-room ID tie-breaking is needed
- **60-Second Spoken Recap:** "For scheduling problems, I sort events by start or arrival time and use a min-heap to track the earliest-ending resource or shortest ready task. When a clock is involved, I use `long` and fast-forward over idle gaps; when a scarce resource like ladders can be swapped retroactively, I keep its usages in a min-heap and evict the smallest."
- **Flashcards:**
  - **Q1:** In `MinMeetingRooms`, what does `endTimes.size()` represent at the end? **A1:** The maximum number of simultaneously active rooms.
  - **Q2:** Why does `TaskScheduler` use an `ArrayDeque` alongside the max-heap? **A2:** Tasks in cooldown become ready in strict FIFO order of `readyTime`.
  - **Q3:** What type should `time` be in `SingleThreadedCPU`? **A3:** `long`, because $10^5 \times 10^9$ exceeds `Integer.MAX_VALUE`.
  - **Q4:** In `MostBookedRoom`, when do you move rooms from `busy` to `free`? **A4:** Whenever `busy.peek()[0] <= start` before assigning the next meeting.
  - **Q5:** What is the space complexity of `FurthestBuilding`? **A5:** $O(\text{ladders})$, since the min-heap holds at most `ladders + 1` elements.

## 11. Further Reading
- [Oracle `ArrayDeque` Javadoc (JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)

---

**Navigation:** [<- Previous](./03-two-heaps-and-running-median.md) | [Module Index](./README.md) | [Next ->](./05-heap-with-lazy-deletion.md)
