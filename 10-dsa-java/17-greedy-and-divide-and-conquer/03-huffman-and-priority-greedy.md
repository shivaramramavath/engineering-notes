# Huffman & Priority-Queue Greedy

> Combine sorting with min-heaps and max-heaps to merge optimal trees, schedule cooldown tasks, swap out costly items, and unlock capital-gated rewards.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md), [Greedy Proofs & Exchange Argument](./00-greedy-proofs-and-exchange-argument.md) |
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
- **Definition:** Priority-queue greedy algorithms maintain a dynamically changing candidate set where each step either merges the two smallest weights (Huffman / Optimal Merge), executes the highest-frequency ready item, swaps out the worst committed item when a deadline is violated, or picks the highest-profit unlocked item.
- **Problem-Statement Signals:**
  - *Merge cost proportional to combined size* -> Min-heap of weights (always merge two smallest).
  - *Cooldown / frequency scheduling* -> Max-heap of remaining counts + `ArrayDeque` cooldown queue.
  - *Maximize count within deadlines* -> Sort by deadline, push durations to max-heap, pop largest duration on overflow.
  - *Two-criteria unlock + maximize* -> Sort by unlock threshold, sweep into max-heap of rewards.

## 2. Core Idea & Intuition
In **Huffman / Optimal Merge**, an item merged $d$ times contributes $d \cdot w_i$ to the total cost. Putting the two smallest weights at the deepest leaves minimizes $\sum d_i \cdot w_i$:

```
Ropes [2, 3, 4, 6]:
  Step 1: merge (2, 3) -> 5   (cost +5)   Heap: [4, 5, 6]
  Step 2: merge (4, 5) -> 9   (cost +9)   Heap: [6, 9]
  Step 3: merge (6, 9) -> 15  (cost +15)  Heap: [15]
  Total = 5 + 9 + 15 = 29
```

In **Course Schedule III (Regret Greedy)**, sorting by `lastDay` lets us greedily take every course; if `totalTime > lastDay`, evicting the single longest course taken so far (even if it's the current one!) keeps the same count with strictly smaller `totalTime`.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `PriorityQueue<Long>` | Min-heap for rope/Huffman merging | $O(\log N)$ | Use `Long` when summed weights can exceed `Integer.MAX_VALUE` |
| `PriorityQueue<Integer>(Collections.reverseOrder())` | Max-heap for frequencies, durations, profits | $O(\log N)$ | Never use `pq.remove(obj)` ($O(N)$); only `poll()` the root |
| `ArrayDeque<int[]>` | Cooldown queue for Task Scheduler | $O(1)$ | Prefer `ArrayDeque` over `LinkedList` for queue operations |

## 4. The Template(s)
```java
// dsa/templates/HuffmanMergeTemplate.java
import java.util.PriorityQueue;

public final class HuffmanMergeTemplate {
    public static long minMergeCost(int[] weights) {
        if (weights.length <= 1) return 0L;
        PriorityQueue<Long> minHeap = new PriorityQueue<>();
        for (int w : weights) minHeap.offer((long) w);
        long total = 0L;
        while (minHeap.size() > 1) {
            long merged = minHeap.poll() + minHeap.poll();
            total += merged;
            minHeap.offer(merged);
        }
        return total;
    }
}
```

## 5. Variations & How the Template Changes
- **Single-Symbol Huffman (`n == 1`):** Rope merging returns `0` for 1 rope, but Huffman encoding a single symbol still needs `1` bit per occurrence (`return freq[0]`).
- **Regret Greedy (`Course Schedule III`):** Sort by deadline ascending; push to max-heap; if `time > deadline`, `time -= maxHeap.poll()`.
- **Two-Stage Unlock (`IPO / Capital`):** Sort by `capital` ascending; advance pointer `idx` while `capital <= curCap` pushing `profit` to max-heap; poll `k` times.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N)$ | $O(N)$ | Task Scheduler formula is $O(N)$ time, $O(1)$ space |
| **Average** | $O(N \log N)$ | $O(N)$ | Heap operations across $N$ items |
| **Worst** | $O(N \log N)$ | $O(N)$ | Sorting + heap size at most $N$ |

## 7. Practice Problems

### Problem 1: Minimum Cost to Connect Ropes (`Easy` | Pattern: `Optimal Merge / Min-Heap`)

**Statement:**  
You are given $n$ ropes with positive integer lengths `ropes[i]`. Connecting any two ropes of lengths `a` and `b` produces one rope of length `a + b` and incurs cost `a + b`. Return the minimum total cost to connect all ropes into a single rope.

**Examples:**
- **Example 1:** `ropes = [4, 3, 2, 6]` -> `output = 29` (*Explanation: `2+3=5`, `4+5=9`, `6+9=15`; total `5+9+15=29`.*)
- **Example 2:** `ropes = [1, 2, 3]` -> `output = 9`

**Constraints:**
- $0 \le n \le 10^5$
- $1 \le \text{ropes}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Ropes merged early are added to the total cost multiple times, so merge the shortest ropes first.
2. **Data structure:** Min-heap `PriorityQueue<Long>`.
3. **Algorithm sketch:** Insert all lengths. While `pq.size() > 1`, poll two smallest `a, b`, add `a + b` to `cost`, and offer `a + b` back.

</details>

**Approach:**  
Each merge reduces the rope count by `1`, taking $n - 1$ merges. By the Huffman optimality proof, always merging the two shortest available ropes minimizes the weighted sum $\sum \text{depth}_i \cdot \text{ropes}[i]$.

```java
// dsa/problems/greedy/MinConnectRopes.java
public static long minConnectRopes(int[] ropes) {
    if (ropes.length <= 1) return 0L;
    PriorityQueue<Long> pq = new PriorityQueue<>();
    for (int r : ropes) pq.offer((long) r);
    long cost = 0L;
    while (pq.size() > 1) {
        long merged = pq.poll() + pq.poll();
        cost += merged;
        pq.offer(merged);
    }
    return cost;
}
```

**Dry Run:**  
`ropes = [4, 3, 2, 6]` -> heap `{2, 3, 4, 6}`:  
- Poll `2, 3` -> `cost = 5`, heap `{4, 5, 6}`  
- Poll `4, 5` -> `cost = 14`, heap `{6, 9}`  
- Poll `6, 9` -> `cost = 29`, heap `{15}`. Return `29`.

**Complexity:**
- **Time:** $O(n \log n)$ — $n$ insertions and $n - 1$ heap merge steps.
- **Space:** $O(n)$ — heap storage.

**Edge Cases Checklist:**
- [ ] `n <= 1` returns `0`
- [ ] Use `long` to avoid overflow when $n = 10^5$ and lengths are $10^4$

**Follow-Up Variations:**
- *K-way merge (merge `k` ropes at once):* Pad with `0`-length dummy ropes until `(n - 1) % (k - 1) == 0`, then merge `k` smallest at each step.

**Also Solve:** [Huffman Total Encoded Bits](#problem-2-huffman-total-encoded-bits-medium--pattern-huffman-tree--weighted-path)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~44 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Huffman Total Encoded Bits (`Medium` | Pattern: `Huffman Tree / Weighted Path`)

**Statement:**  
An alphabet of $n$ distinct symbols has occurrence frequencies `freq[i]`. Construct an optimal prefix-free binary code so that the total encoded bit length $\sum_{i=0}^{n-1} \text{freq}[i] \cdot \text{len}(\text{code}_i)$ is minimized, and return this minimum total bit length. (Note: if $n = 1$, that single symbol still requires a `1`-bit code.)

**Examples:**
- **Example 1:** `freq = [5, 9, 12, 13, 16, 45]` -> `output = 224` (*Explanation: Optimal Huffman tree gives depths `4, 4, 3, 3, 3, 1`, summing to `224`.*)
- **Example 2:** `freq = [5]` -> `output = 5`

**Constraints:**
- $0 \le n \le 10^5$
- $1 \le \text{freq}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The total weighted external path length $\sum f_i d_i$ equals the sum of all internal node weights in the Huffman tree!
2. **Data structure:** Min-heap `PriorityQueue<Long>`.
3. **Algorithm sketch:** Handle `n == 0 -> 0` and `n == 1 -> freq[0]` explicitly; for `n >= 2`, run the exact Optimal Merge sum.

</details>

**Approach:**  
In any full binary tree with leaf weights `freq[i]`, every internal node's weight equals the sum of leaf weights in its subtree, so summing all internal node weights counts each leaf `freq[i]` exactly `depth[i]` times. Thus we don't even need to build tree node objects unless actual bitstrings are requested.

```java
// dsa/problems/greedy/HuffmanTotalBits.java
public static long huffmanTotalBits(int[] freq) {
    if (freq.length == 0) return 0L;
    if (freq.length == 1) return freq[0];
    return minConnectRopes(freq);
}
```

**Dry Run:**  
`freq = [5, 9, 12, 13, 16, 45]`:  
Merges: `5+9=14`, `12+13=25`, `14+16=30`, `25+30=55`, `45+55=100`.  
Sum of internal nodes: `14 + 25 + 30 + 55 + 100 = 224`.

**Complexity:**
- **Time:** $O(n \log n)$ — min-heap merges.
- **Space:** $O(n)$ — heap storage.

**Edge Cases Checklist:**
- [ ] `n == 0` returns `0`
- [ ] `n == 1` returns `freq[0]` (1 bit per character, not 0!)

**Follow-Up Variations:**
- *If `freq` is already sorted:* Use two `ArrayDeque`s (original leaves + merged internal nodes) to achieve $O(n)$ time without a heap.

**Also Solve:** [Minimum Cost to Connect Ropes](#problem-1-minimum-cost-to-connect-ropes-easy--pattern-optimal-merge--min-heap)

**Verified:** Unit tests (`2` cases) + verified via `minConnectRopes` stress test (`2,000` cases, seed `42`) + max-constraint timing (`~40 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Task Scheduler with Cooldown (`Medium` | Pattern: `Max-Heap + Cooldown Queue`)

> **See also:** LeetCode 621 (Task Scheduler)

**Statement:**  
You are given a character array `tasks` (`'A'`–`'Z'`) where each task takes `1` time unit, and a non-negative cooldown `n` meaning two identical tasks must be separated by at least `n` time units. Return the minimum total time units required to finish all tasks.

**Examples:**
- **Example 1:** `tasks = ['A','A','A','B','B','B']`, `n = 2` -> `output = 8` (*Explanation: `A -> B -> idle -> A -> B -> idle -> A -> B`.*)
- **Example 2:** `tasks = ['A','A','A','B','B','B']`, `n = 0` -> `output = 6`

**Constraints:**
- $1 \le \text{tasks.length} \le 10^5$
- $0 \le n \le 100$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Always schedule the available task with the highest remaining frequency to avoid idling at the end.
2. **Data structure:** Max-heap of ready frequencies + `ArrayDeque<int[]>` holding `(remainingFreq, readyTime)`.
3. **Algorithm sketch:** At each tick `time++`, poll the top ready task (if any), decrement it, and if `> 0` enqueue `{rem, time + n}`. Then re-insert into the max-heap if the front of the queue has `readyTime == time`.

</details>

**Approach:**  
Scheduling the most frequent ready task first prevents a bottleneck at the tail. Note that since the alphabet size is fixed at 26, heap operations take $O(\log 26) = O(1)$ per unit, or we can even jump `time` over idle gaps when the heap is empty.

```java
// dsa/problems/greedy/TaskSchedulerCooldown.java
public static int leastInterval(char[] tasks, int n) {
    int[] freq = new int[26];
    for (char c : tasks) freq[c - 'A']++;
    PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
    for (int f : freq) {
        if (f > 0) maxHeap.offer(f);
    }
    int time = 0;
    ArrayDeque<int[]> cooldown = new ArrayDeque<>();
    while (!maxHeap.isEmpty() || !cooldown.isEmpty()) {
        time++;
        if (!maxHeap.isEmpty()) {
            int rem = maxHeap.poll() - 1;
            if (rem > 0) {
                cooldown.offer(new int[]{rem, time + n});
            }
        }
        if (!cooldown.isEmpty() && cooldown.peek()[1] == time) {
            maxHeap.offer(cooldown.poll()[0]);
        }
    }
    return time;
}
```

**Dry Run:**  
`tasks = ['A','A','A','B','B','B']`, `n = 2`. Heap `{3, 3}`:  
- `t=1`: run `A` -> `{2, 3}` in queue, heap `{3}`.  
- `t=2`: run `B` -> `{2, 4}` in queue, heap `{}`.  
- `t=3`: idle; `A` (`ready=3`) returns to heap `{2}`.  
- `t=4`: run `A` -> `{1, 6}` in queue; `B` (`ready=4`) returns to heap `{2}`.  
- `t=5`: run `B` -> `{1, 7}` in queue.  
- `t=6`: idle; `A` returns. `t=7`: run `A`; `B` returns. `t=8`: run `B`. Done -> `8`.

**Complexity:**
- **Time:** $O(\text{totalTime})$ — bounded by $O(N \cdot (n + 1))$ with $O(1)$ heap ops (alphabet 26). (An $O(N)$ closed-form `max(N, (maxF - 1) * (n + 1) + maxCount)` also exists.)
- **Space:** $O(1)$ — at most 26 entries in the heap and queue.

**Edge Cases Checklist:**
- [ ] `n == 0` (no cooldown) -> returns `tasks.length`
- [ ] Many distinct tasks filling all idle slots -> returns `tasks.length`

**Follow-Up Variations:**
- *Return the actual schedule string:* Store `(char, freq)` pairs in the heap and append to a `StringBuilder` (using `'_'` for idle).

**Also Solve:** [Reorganize String with No Adjacent Duplicates](./04-greedy-on-strings-and-arrays.md#problem-5-reorganize-string-with-no-adjacent-duplicates-hard--pattern-frequency-counting--interleaving)

**Verified:** Unit tests (`2` cases) + randomized closed-form cross-check stress test (`2,000` cases, seed `42`) + max-constraint timing (`~9 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Maximum Courses Taken Before Deadlines (`Medium` | Pattern: `Sort + Max-Heap Regret`)

> **See also:** LeetCode 630 (Course Schedule III)

**Statement:**  
You are given $n$ courses where `courses[i] = [duration, lastDay]`. Starting at day `0`, you can take at most one course at a time, and course `i` must finish on or before `lastDay`. Return the maximum number of courses you can complete.

**Examples:**
- **Example 1:** `courses = [[100, 200], [200, 1300], [1000, 1250], [2000, 3200]]` -> `output = 3` (*Explanation: Take `[100, 200]`, `[1000, 1250]`, `[200, 1300]`.*)
- **Example 2:** `courses = [[3, 2], [4, 3]]` -> `output = 0`

**Constraints:**
- $1 \le n \le 10^4$
- $1 \le \text{duration}, \text{lastDay} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Process courses in order of earliest `lastDay` so tighter deadlines are respected first.
2. **Data structure:** Max-heap of durations of selected courses.
3. **Algorithm sketch:** Add `duration` to `totalTime` and push `duration` into `maxHeap`. If `totalTime > lastDay`, subtract `maxHeap.poll()` from `totalTime`.

</details>

**Approach:**  
Sorting by `lastDay` ascending ensures any subset of courses we keep can be executed in that order. When adding course `c` pushes `totalTime` past `c.lastDay`, dropping the single longest course in `maxHeap` (which may be `c` itself) reduces `totalTime` the most while preserving the course count.

```java
// dsa/problems/greedy/ScheduleCourse.java
public static int scheduleCourse(int[][] courses) {
    int[][] copy = new int[courses.length][];
    for (int i = 0; i < courses.length; i++) copy[i] = courses[i].clone();
    Arrays.sort(copy, (a, b) -> Integer.compare(a[1], b[1]));

    PriorityQueue<Integer> maxDur = new PriorityQueue<>(Collections.reverseOrder());
    int totalTime = 0;
    for (int[] c : copy) {
        int dur = c[0];
        int lastDay = c[1];
        totalTime += dur;
        maxDur.offer(dur);
        if (totalTime > lastDay) {
            totalTime -= maxDur.poll();
        }
    }
    return maxDur.size();
}
```

**Dry Run:**  
Sorted by `lastDay`: `[100, 200], [1000, 1250], [200, 1300], [2000, 3200]`:  
- `[100, 200]`: `time=100`, heap `{100}`  
- `[1000, 1250]`: `time=1100`, heap `{1000, 100}`  
- `[200, 1300]`: `time=1300`, heap `{1000, 200, 100}`  
- `[2000, 3200]`: `time=3300 > 3200` -> poll `2000`, `time=1300`, heap size `3`. Return `3`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting and at most $n$ heap pushes/pops.
- **Space:** $O(n)$ — copied array and max-heap.

**Edge Cases Checklist:**
- [ ] Courses with `duration > lastDay` are immediately popped since `totalTime > lastDay` and `dur` is the max
- [ ] All courses impossible returns `0`

**Follow-Up Variations:**
- *Maximize total credits instead of course count:* Needs DP (knapsack over time), since swapping a high-credit long course for a low-credit short course isn't always optimal.

**Also Solve:** [Maximum Profit Job Sequencing with Deadlines](./00-greedy-proofs-and-exchange-argument.md#problem-5-maximum-profit-job-sequencing-with-deadlines-hard--pattern-exchange-argument-deadline--penalty)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~7 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Maximize Capital with K Projects (`Hard` | Pattern: `Sort + Max-Heap Unlock`)

> **See also:** LeetCode 502 (IPO)

**Statement:**  
You start with initial capital `w` and can complete at most `k` distinct projects. Project `i` requires at least `capital[i]` available capital to start and yields `profits[i]` net profit (added to your current capital). Return the maximum final capital after completing at most `k` projects.

**Examples:**
- **Example 1:** `k = 2, w = 0, profits = [1, 2, 3], capital = [0, 1, 1]` -> `output = 4` (*Explanation: Do project `0` (`w=1`), then project `2` (`w=4`).*)
- **Example 2:** `k = 3, w = 0, profits = [1, 2, 3], capital = [0, 1, 2]` -> `output = 6`

**Constraints:**
- $0 \le k \le 10^5$, $0 \le w \le 10^9$
- $1 \le n \le 10^5$
- $0 \le \text{profits}[i], \text{capital}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Since profits are non-negative, your capital only grows; any project unlocked now stays unlocked forever.
2. **Data structure:** Sort `(capital, profit)` pairs by `capital` ascending + max-heap of `profit` for unlocked projects.
3. **Algorithm sketch:** Repeat up to `k` times: advance pointer `idx` while `projects[idx][0] <= cap` pushing `profits` into `maxProfit`; if heap is empty, `break`; else `cap += maxProfit.poll()`.

</details>

**Approach:**  
Always picking the highest-profit project among those currently affordable (`capital[i] <= cap`) maximizes `cap` at every step, which in turn unlocks the widest possible set of future projects. Sorting by `capital` once ensures each project is pushed into the max-heap at most once.

```java
// dsa/problems/greedy/MaximizeCapital.java
public static long findMaximizedCapital(int k, int w, int[] profits, int[] capital) {
    int n = profits.length;
    int[][] projects = new int[n][2];
    for (int i = 0; i < n; i++) {
        projects[i][0] = capital[i];
        projects[i][1] = profits[i];
    }
    Arrays.sort(projects, (a, b) -> Integer.compare(a[0], b[0]));

    PriorityQueue<Integer> maxProfit = new PriorityQueue<>(Collections.reverseOrder());
    long cap = w;
    int idx = 0;
    for (int step = 0; step < k; step++) {
        while (idx < n && projects[idx][0] <= cap) {
            maxProfit.offer(projects[idx][1]);
            idx++;
        }
        if (maxProfit.isEmpty()) break;
        cap += maxProfit.poll();
    }
    return cap;
}
```

**Dry Run:**  
`k = 2, cap = 0`, sorted projects `[(0, 1), (1, 2), (1, 3)]`:  
- `step = 0`: unlock `(0, 1)` -> heap `{1}`. Poll `1`, `cap = 1`.  
- `step = 1`: unlock `(1, 2), (1, 3)` -> heap `{3, 2}`. Poll `3`, `cap = 4`. Return `4`.

**Complexity:**
- **Time:** $O(n \log n + k \log n)$ — sorting `n` projects plus at most `n` heap pushes and `min(k, n)` pops.
- **Space:** $O(n)$ — `projects` array and max-heap.

**Edge Cases Checklist:**
- [ ] `k == 0` returns `w`
- [ ] No project affordable initially returns `w`
- [ ] `long cap` prevents overflow when summing large profits

**Follow-Up Variations:**
- *If `k > n`:* The `if (maxProfit.isEmpty()) break;` guard exits in at most `n` steps.

**Also Solve:** [Minimum Refueling Stops](./02-jump-game-and-gas-station-style.md#problem-5-minimum-refueling-stops-hard--pattern-greedy-refueling-with-max-heap)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~74 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Returning `0` for single-symbol Huffman | `freq = [5]` returns `0` instead of `5` | Special-case `n == 1` to return `freq[0]` |
| Using `PriorityQueue.remove(Object)` to evict items | $O(N^2)$ TLE on large inputs | Only `poll()` the heap root or use lazy deletion |
| Using `int` for rope sum or capital | Overflow on $10^5$ items | Use `long` for accumulated costs and capital |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Course Schedule III pop the longest duration when `totalTime > lastDay`?</summary>

By sorting by `lastDay` ascending, all previously accepted courses have `lastDay <= current.lastDay`. Swapping out the longest duration `maxDur` (even if it's the current course) preserves the exact count of completed courses while minimizing `totalTime`, leaving maximum slack for later courses.

</details>

<details>
<summary>2. Can Huffman coding be done in $O(N)$ if frequencies are already sorted?</summary>

Yes: maintain two `ArrayDeque`s—one holding the sorted leaf frequencies and one holding newly created internal node sums (which are automatically produced in non-decreasing order). At each step, pick the smaller front of the two queues twice.

</details>

## 10. Quick Revise Card
- **Recognise:** Dynamic min/max selection, optimal merging, cooldown scheduling, or regret-based deadline scheduling.
- **Core Template (~10 lines):**
```java
PriorityQueue<Long> pq = new PriorityQueue<>();
for (int w : weights) pq.offer((long) w);
long cost = 0;
while (pq.size() > 1) {
    long m = pq.poll() + pq.poll();
    cost += m;
    pq.offer(m);
}
```
- **Complexity:** Time $O(N \log N)$ | Space $O(N)$
- **Three Pitfalls:** (1) `n == 1` Huffman edge case (2) `int` overflow on sums (3) $O(N)$ `pq.remove(obj)`.
- **60-Second Spoken Recap:** "Priority-queue greedy handles problems where the best choice changes dynamically. Huffman/rope merging always pops the two smallest weights from a min-heap. Task Scheduler pairs a max-heap with an `ArrayDeque` cooldown queue. Course Schedule III sorts by deadline and pops the longest duration from a max-heap on overflow. IPO sorts by capital threshold and sweeps unlocked profits into a max-heap."
- **Flashcards:**
  - **Q1:** What is `huffmanTotalBits([5])`? **A1:** `5` (a single symbol needs 1 bit per occurrence).
  - **Q2:** Why does `Course Schedule III` sort by `lastDay`? **A2:** So any subset kept can be scheduled in that order without violating earlier deadlines.
  - **Q3:** In `IPO`, why do unlocked projects never become locked again? **A3:** Profits are non-negative, so capital is monotonically non-decreasing.
  - **Q4:** What replaces `LinkedList` for a cooldown queue in Java? **A4:** `ArrayDeque`.
  - **Q5:** What is the time complexity of `PriorityQueue.offer()` and `poll()`? **A5:** $O(\log N)$.

## 11. Further Reading
- [Module 11: Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md)

---

**Navigation:** [<- Previous](./02-jump-game-and-gas-station-style.md) | [Module Index](./README.md) | [Next ->](./04-greedy-on-strings-and-arrays.md)
