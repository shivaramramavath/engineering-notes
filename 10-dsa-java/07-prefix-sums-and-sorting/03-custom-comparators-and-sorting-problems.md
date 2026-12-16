# Custom Comparators & Sorting Problems

> Writing overflow-safe, transitive `Comparator`s in Java to unlock greedy interval, string, and scheduling algorithms.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Sorting Algorithms](./02-sorting-algorithms.md), [Module 02: Comparators & Sorting](../02-java-collections/11-comparators-and-sorting.md) |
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
- **Definition:** Defining a custom total order via `Comparator<T>` (or `Comparable<T>`) so that a single linear pass after sorting solves an optimization or grouping problem.
- **Problem-Statement Signals:**
  - *"Merge overlapping intervals / minimum meeting rooms / schedule jobs"* -> sort by start or end time.
  - *"Sort by frequency, then tie-break by value or lexicographical order"* -> multi-key `Comparator`.
  - *"Arrange numbers/strings to form the largest/smallest concatenation"* -> exchange-argument comparator `(b + a).compareTo(a + b)`.
  - *Constraint cue:* $N \le 10^5$ points directly to $O(N \log N)$ sort + $O(N)$ greedy scan.

## 2. Core Idea & Intuition
Many greedy problems only look hard because elements arrive out of order. Once sorted by the right key, each element's optimal decision depends only on the current state (e.g., the last merged interval's `end`, or a min-heap of the top `k` speeds).

**Golden Rule for Java Comparators:**
Never write `(a, b) -> a - b`! If `a = Integer.MIN_VALUE` and `b = 1`, `a - b` overflows to `+2147483647 > 0`, breaking transitivity and causing `TimSort` to throw `IllegalArgumentException: Comparison method violates its general contract`. Always use `Integer.compare(a, b)` or `Long.compare(a, b)`.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Integer.compare(a, b)` | Overflow-safe 32-bit comparison | $O(1)$ | Never replace with `a - b` |
| `Comparator.comparingInt(...).thenComparingInt(...)` | Multi-key fluent comparator | $O(1)$ per cmp | Slight lambda/boxing overhead on primitive-heavy loops |
| `Toolbox.Interval` | Shared `(start, end)` record (`Comparable`) | $O(N \log N)$ sort | Immutable record; create new `Interval` when extending `end` |
| `Arrays.sort(T[], Comparator)` | TimSort on objects / `int[][]` | $O(N \log N)$ | Requires reference types (`Integer[]` or `int[][]`, not `int[]`) |

## 4. The Template(s)
```java
// dsa/templates/CustomComparatorTemplate.java
Arrays.sort(pairs, (a, b) -> {
    int cmp = Integer.compare(a[0], b[0]); // primary key ascending
    if (cmp != 0) return cmp;
    return Integer.compare(b[1], a[1]);    // tie-breaker descending
});
```

## 5. Variations & How the Template Changes
- **Exchange Argument:** For items $a, b$ where order affects a combined score (e.g., concatenation or deadline penalty), compare putting $a$ before $b$ vs $b$ before $a$.
- **Sort + Min-Heap:** Sort descending by one constraint (e.g., efficiency), and maintain a min-heap of size `k` on the second metric (e.g., speed).

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Sort + Linear Scan** | $O(N \log N)$ | $O(N)$ | TimSort uses up to $O(N)$ temporary merge space |
| **Sort + Heap** | $O(N \log N)$ | $O(N + k)$ | Heap operations are $O(\log k)$ per element |

## 7. Practice Problems

### Problem 1: Sort by Frequency Then Value (`Easy` | Pattern: `Multi-Key Comparator`)

> **See also:** LeetCode 1636 (Sort Array by Increasing Frequency)

**Statement:**  
Given an integer array `nums`, sort the elements in increasing order of their frequency. If two values have the same frequency, sort them in decreasing order of their value.

**Examples:**
- **Example 1:** `nums = [1, 1, 2, 2, 2, 3]` -> `[3, 1, 1, 2, 2, 2]`
- **Example 2:** `nums = [2, 3, 1, 3, 2]` -> `[1, 3, 3, 2, 2]`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $-10^4 \le \text{nums}[i] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Two sorting keys: frequency ascending, value descending.
2. **Data structure:** `HashMap<Integer, Integer>` + boxed `Integer[]` (since `Arrays.sort(int[], Comparator)` does not exist).
3. **Algorithm sketch:** Count frequencies, sort `Integer[]` with `Integer.compare`, unbox back to `int[]`.

</details>

**Approach:**  
Count each value's frequency in a `HashMap`. Box into `Integer[]` so we can pass a custom `Comparator` that compares `freq.get(a)` vs `freq.get(b)` ascending, breaking ties with `Integer.compare(b, a)` descending.

```java
// dsa/problems/prefixsort/FrequencySort.java
public static int[] frequencySort(int[] nums) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int x : nums) freq.merge(x, 1, Integer::sum);
    Integer[] boxed = new Integer[nums.length];
    for (int i = 0; i < nums.length; i++) boxed[i] = nums[i];
    Arrays.sort(boxed, (a, b) -> {
        int cmp = Integer.compare(freq.get(a), freq.get(b));
        return cmp != 0 ? cmp : Integer.compare(b, a);
    });
    int[] res = new int[nums.length];
    for (int i = 0; i < nums.length; i++) res[i] = boxed[i];
    return res;
}
```

**Dry Run:**  
`nums = [2, 3, 1, 3, 2]`: `freq = {1:1, 2:2, 3:2}`.
- `1` (freq 1) comes first.
- `3` and `2` both have freq 2 -> `3 > 2`, so `3, 3` precede `2, 2`. Result: `[1, 3, 3, 2, 2]`.

**Complexity:**
- **Time:** $O(N \log N)$ — sorting `N` elements.
- **Space:** $O(N)$ — for `freq` and `boxed`.

**Edge Cases Checklist:**
- [ ] All elements unique (sorts strictly descending)
- [ ] All elements equal

**Follow-Up Variations:**
- *Small value range:* Use bucket sort by frequency in $O(N)$ time.

**Also Solve:** [Problem 2](#problem-2-merge-overlapping-intervals-medium--pattern-interval-sorting)

**Verified:** Unit tests (`2` cases) + randomized invariant stress test (`2,000` cases, seed `42`) + max-constraint timing (`~65.53 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Merge Overlapping Intervals (`Medium` | Pattern: `Interval Sorting`)

> **See also:** LeetCode 56 (Merge Intervals)

**Statement:**  
Given a list of closed intervals `Toolbox.Interval(start, end)`, merge all overlapping intervals and return a sorted list of mutually disjoint intervals covering the exact same points.

**Examples:**
- **Example 1:** `[[1,3], [2,6], [8,10], [15,18]]` -> `[[1,6], [8,10], [15,18]]`

**Constraints:**
- $0 \le \text{intervals.size()} \le 10^5$, $-10^9 \le \text{start} \le \text{end} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Overlapping intervals become contiguous once sorted by `start`.
2. **Data structure:** `List<Toolbox.Interval>` (already implements `Comparable<Interval>`).
3. **Algorithm sketch:** Sort, then extend `cur.end()` whenever `next.start() <= cur.end()`.

</details>

**Approach:**  
`Toolbox.Interval` already orders by `start` ascending, then `end` ascending. After sorting a mutable copy, maintain `cur`. If `next.start() <= cur.end()`, merge them into `new Toolbox.Interval(cur.start(), Math.max(cur.end(), next.end()))`; otherwise emit `cur` and advance.

```java
// dsa/problems/prefixsort/MergeIntervals.java
public static List<Toolbox.Interval> mergeIntervals(List<Toolbox.Interval> intervals) {
    if (intervals.isEmpty()) return List.of();
    List<Toolbox.Interval> sorted = new ArrayList<>(intervals);
    Collections.sort(sorted);
    List<Toolbox.Interval> merged = new ArrayList<>();
    Toolbox.Interval cur = sorted.get(0);
    for (int i = 1; i < sorted.size(); i++) {
        Toolbox.Interval next = sorted.get(i);
        if (next.start() <= cur.end()) {
            cur = new Toolbox.Interval(cur.start(), Math.max(cur.end(), next.end()));
        } else {
            merged.add(cur);
            cur = next;
        }
    }
    merged.add(cur);
    return merged;
}
```

**Dry Run:**  
`[[1,3], [2,6], [8,10]]`:
- `cur = [1,3]`. Next `[2,6]` has `2 <= 3` -> `cur = [1,6]`.
- Next `[8,10]` has `8 > 6` -> add `[1,6]`, `cur = [8,10]`. End -> add `[8,10]`.

**Complexity:**
- **Time:** $O(N \log N)$ — dominated by `Collections.sort`.
- **Space:** $O(N)$ for `sorted` and `merged`.

**Edge Cases Checklist:**
- [ ] Empty list
- [ ] Touching endpoints (`[1,4]` and `[4,5]` -> `[1,5]`)
- [ ] One interval completely inside another (`[1,10]` and `[2,3]`)

**Follow-Up Variations:**
- *Minimum intervals to remove to make non-overlapping:* Sort by `end` ascending instead.

**Also Solve:** [Coordinate Compression — Problem 2](./06-coordinate-compression.md#problem-2-peak-overlapping-intervals-on-large-coordinates-medium--pattern-1d-coordinate-compression--difference-array)

**Verified:** Unit tests (`2` cases) + randomized point-coverage stress test (`2,000` cases, seed `42`) + max-constraint timing (`~44.84 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Largest Concatenated Number (`Medium` | Pattern: `Exchange-Argument Comparator`)

> **See also:** LeetCode 179 (Largest Number)

**Statement:**  
Given an array of non-negative integers `nums`, arrange them such that concatenating their decimal representations produces the largest possible integer, returned as a `String`.

**Examples:**
- **Example 1:** `nums = [3, 30, 34, 5, 9]` -> `"9534330"`
- **Example 2:** `nums = [0, 0]` -> `"0"`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $0 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Comparing `a` and `b` directly fails (`"30" > "3"`, yet `"330" > "303"`).
2. **Data structure:** `String[]` + `StringBuilder`.
3. **Algorithm sketch:** Sort `a` before `b` iff `(b + a).compareTo(a + b) < 0` (i.e., `a + b` is lexicographically larger than `b + a`).

</details>

**Approach:**  
For two strings $a$ and $b$, `a + b` and `b + a` have the exact same length, so lexicographical string comparison matches numerical comparison! This relation is transitive, giving a valid total order. After sorting, if `strs[0]` is `"0"`, all elements are `"0"` so return `"0"`.

```java
// dsa/problems/prefixsort/LargestNumber.java
public static String largestNumber(int[] nums) {
    String[] strs = new String[nums.length];
    for (int i = 0; i < nums.length; i++) strs[i] = String.valueOf(nums[i]);
    Arrays.sort(strs, (a, b) -> (b + a).compareTo(a + b));
    if (strs.length == 0 || strs[0].equals("0")) return "0";
    StringBuilder sb = new StringBuilder();
    for (String s : strs) sb.append(s);
    return sb.toString();
}
```

**Dry Run:**  
`["3", "30"]`: `b + a = "303"`, `a + b = "330"`. `"303".compareTo("330") < 0`, so `"3"` sorts before `"30"`, yielding `"330"`.

**Complexity:**
- **Time:** $O(N \log N \cdot D)$ where $D \le 10$ is max digit length.
- **Space:** $O(N \cdot D)$ for `strs` and `StringBuilder`.

**Edge Cases Checklist:**
- [ ] All zeros (`[0, 0, 0]` -> `"0"`, not `"000"`)
- [ ] Prefix numbers (`3` vs `30` vs `34`)

**Follow-Up Variations:**
- *Smallest concatenated number:* Compare `(a + b).compareTo(b + a)`.

**Also Solve:** [Problem 4](#problem-4-queue-reconstruction-by-height-medium--pattern-multi-key-greedy-sort)

**Verified:** Unit tests (`2` cases) + randomized permutation brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~469.66 ms` for $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Queue Reconstruction by Height (`Medium` | Pattern: `Multi-Key Greedy Sort`)

> **See also:** LeetCode 406 (Queue Reconstruction by Height)

**Statement:**  
You are given `people`, where `people[i] = [h, k]` means person `i` has height `h` and exactly `k` people in front of them have height $\ge h$. Reconstruct and return the original queue.

**Examples:**
- **Example 1:** `people = [[7,0],[4,4],[7,1],[5,0],[6,1],[5,2]]` -> `[[5,0],[7,0],[5,2],[6,1],[4,4],[7,1]]`

**Constraints:**
- $1 \le \text{people.length} \le 2000$, $0 \le h \le 10^6$, $0 \le k < \text{people.length}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Shorter people are invisible to taller people's `k` counts.
2. **Data structure:** `ArrayList<int[]>` with index insertion.
3. **Algorithm sketch:** Sort by `h` descending, then `k` ascending, and insert each person at index `k`.

</details>

**Approach:**  
When we process people from tallest to shortest, everyone already placed in the list has height $\ge$ the current person's height. Thus inserting `[h, k]` at index `k` puts exactly `k` taller-or-equal people in front of them, and subsequent shorter insertions will not affect their `k` count.

```java
// dsa/problems/prefixsort/ReconstructQueue.java
public static int[][] reconstructQueue(int[][] people) {
    int[][] copy = new int[people.length][];
    for (int i = 0; i < people.length; i++) copy[i] = people[i].clone();
    Arrays.sort(copy, (a, b) -> {
        int cmp = Integer.compare(b[0], a[0]);
        return cmp != 0 ? cmp : Integer.compare(a[1], b[1]);
    });
    List<int[]> list = new ArrayList<>(copy.length);
    for (int[] p : copy) {
        list.add(p[1], p);
    }
    return list.toArray(new int[0][]);
}
```

**Dry Run:**  
Sorted: `[7,0], [7,1], [6,1], [5,0], [5,2], [4,4]`:
- Insert `[7,0]` at 0 -> `[[7,0]]`
- Insert `[7,1]` at 1 -> `[[7,0], [7,1]]`
- Insert `[6,1]` at 1 -> `[[7,0], [6,1], [7,1]]`
- Insert `[5,0]` at 0 -> `[[5,0], [7,0], [6,1], [7,1]]`
- Insert `[5,2]` at 2 -> `[[5,0], [7,0], [5,2], [6,1], [7,1]]`
- Insert `[4,4]` at 4 -> `[[5,0], [7,0], [5,2], [6,1], [4,4], [7,1]]`.

**Complexity:**
- **Time:** $O(N^2)$ — $N$ `ArrayList.add(index, elem)` shifts cost $O(N)$ each.
- **Space:** $O(N)$ for `copy` and `list`.

**Edge Cases Checklist:**
- [ ] Equal heights with different `k` (`k` ascending ensures `[7,0]` is placed before `[7,1]`)
- [ ] Single person

**Follow-Up Variations:**
- *$N \le 10^5$:* Sort by `h` ascending, `k` descending, and use a Fenwick Tree + binary search to find the `k`-th empty slot in $O(N \log N)$.

**Also Solve:** [Problem 5](#problem-5-maximum-performance-of-a-team-hard--pattern-sort--min-heap)

**Verified:** Unit tests (`1` case) + randomized queue-validity stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.86 ms` for $N=2000$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Maximum Performance of a Team (`Hard` | Pattern: `Sort + Min-Heap`)

> **See also:** LeetCode 1383 (Maximum Performance of a Team)

**Statement:**  
You have `n` engineers with `speed[i]` and `efficiency[i]`. Choose at most `k` engineers to maximize `(sum of their speeds) * (minimum of their efficiencies)`. Return the maximum performance as a `long`.

**Examples:**
- **Example 1:** `n = 6, speed = [2,10,3,1,5,8], efficiency = [5,4,3,9,7,2], k = 2` -> `60` (*Explanation: Engineers `1` (speed `10`, eff `4`) and `4` (speed `5`, eff `7`) give `(10 + 5) * 4 = 60`.*)

**Constraints:**
- $1 \le k \le n \le 10^5$, $1 \le \text{speed}[i] \le 10^5$, $1 \le \text{efficiency}[i] \le 10^8$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Two variables (`sum(speed)` and `min(efficiency)`) — fix one by sorting!
2. **Data structure:** Sort `(efficiency, speed)` by `efficiency` descending + `PriorityQueue<Integer>` (min-heap of speeds, max size `k`).
3. **Algorithm sketch:** When iterating descending by efficiency, the current engineer's efficiency is guaranteed to be the team's minimum. Keep the `k` largest speeds seen so far.

</details>

**Approach:**  
Sorting engineers by `efficiency` descending means as we consider engineer `i`, any subset formed from engineers `0..i` that includes `i` has minimum efficiency `efficiency[i]`. To maximize `(sum of speeds) * efficiency[i]`, we greedily keep the top `k` speeds among `0..i` using a min-heap of size $\le k$.

```java
// dsa/problems/prefixsort/MaxTeamPerformance.java
public static long maxTeamPerformance(int n, int[] speed, int[] efficiency, int k) {
    int[][] eng = new int[n][2];
    for (int i = 0; i < n; i++) {
        eng[i][0] = efficiency[i];
        eng[i][1] = speed[i];
    }
    Arrays.sort(eng, (a, b) -> Integer.compare(b[0], a[0]));
    PriorityQueue<Integer> minHeap = new PriorityQueue<>(k + 1);
    long speedSum = 0;
    long best = 0;
    for (int[] e : eng) {
        minHeap.offer(e[1]);
        speedSum += e[1];
        if (minHeap.size() > k) {
            speedSum -= minHeap.poll();
        }
        best = Math.max(best, speedSum * e[0]);
    }
    return best;
}
```

**Dry Run:**  
Sorted by efficiency desc: `(9,1), (7,5), (5,2), (4,10), (3,3), (2,8)`, `k = 2`:
- `(9,1)`: heap `[1]`, sum `1`, `best = 9`
- `(7,5)`: heap `[1,5]`, sum `6`, `best = 42`
- `(5,2)`: heap `[2,5]`, sum `7`, `best = 42`
- `(4,10)`: heap `[5,10]`, sum `15`, `best = max(42, 15 * 4) = 60`.

**Complexity:**
- **Time:** $O(N \log N)$ — sorting + $N$ heap operations of size $\le k$.
- **Space:** $O(N)$ for `eng` and $O(k)$ for `minHeap`.

**Edge Cases Checklist:**
- [ ] `k = 1` (single best `speed[i] * efficiency[i]`)
- [ ] Choosing fewer than `k` engineers is optimal (checked at every step before `size == k`)
- [ ] `speedSum * e[0]` exceeds `Integer.MAX_VALUE` (use `long`)

**Follow-Up Variations:**
- *Modulo $10^9 + 7$ required:* Take `% 1_000_000_007L` only on `best` at the end, never inside `Math.max`!

**Also Solve:** [Problem 2](#problem-2-merge-overlapping-intervals-medium--pattern-interval-sorting)

**Verified:** Unit tests (`1` case) + randomized subset brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~135.43 ms` for $N=10^5, k=1000$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `(a, b) -> a - b` in `Comparator` | `IllegalArgumentException` or wrong order on `Integer.MIN_VALUE` | Always use `Integer.compare(a, b)` |
| Taking `% MOD` before `Math.max` | Smaller remainder beats larger true value | Track exact `long best` and mod only on return |
| Mutating shared `Interval` objects | Aliasing bugs | Use `Toolbox.Interval` immutable record |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does TimSort throw IllegalArgumentException if a Comparator is not transitive?</summary>

TimSort relies on strict weak ordering (irreflexivity, asymmetry, transitivity). Subtraction `(a, b) -> a - b` can wrap around on overflow, creating cycles like `a < b < c < a`, which violates TimSort's run-merging invariants.

</details>

<details>
<summary>2. How do you prove the Largest Number comparator is valid?</summary>

Show transitivity: if $a \circ b \ge b \circ a$ and $b \circ c \ge c \circ b$, treating concatenation as $a \cdot 10^{|b|} + b$ proves $a / (10^{|a|} - 1) \ge b / (10^{|b|} - 1) \ge c / (10^{|c|} - 1)$, which is a standard real-number ordering (with `"0"` handled as equal).

</details>

## 10. Quick Revise Card
- **Recognise:** Greedy problems where sorting by start/end/ratio/exchange-rule unlocks a 1-pass scan.
- **Core Template (~6 lines):**
```java
Arrays.sort(items, (a, b) -> {
    int cmp = Integer.compare(a[0], b[0]);
    return cmp != 0 ? cmp : Integer.compare(b[1], a[1]);
});
```
- **Complexity:** Time $O(N \log N)$ | Space $O(N)$
- **Three Pitfalls:** (1) `(a - b)` overflow (2) `% MOD` before `Math.max` (3) `Arrays.sort(int[])` has no `Comparator` overload.
- **60-Second Spoken Recap:** "Custom comparators let us impose the exact total order a greedy algorithm needs. Always use `Integer.compare` instead of subtraction, break ties explicitly, and for two-variable optimizations, sort descending by one variable while maintaining a `PriorityQueue` on the other."
- **Flashcards:**
  - **Q1:** Why avoid `a - b` in comparators? **A1:** Integer overflow breaks transitivity.
  - **Q2:** Comparator for `Largest Number`? **A2:** `(a, b) -> (b + a).compareTo(a + b)`.
  - **Q3:** How to sort `int[]` with a custom `Comparator`? **A3:** Box to `Integer[]` or sort `int[][]` indices.
  - **Q4:** Shared interval class in this repo? **A4:** `Toolbox.Interval(start, end)`.
  - **Q5:** When to pair sort + min-heap? **A5:** Maximizing `sum(A) * min(B)` over at most `k` items.

## 11. Further Reading
- [Oracle JDK `Comparator` Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html)

---

**Navigation:** [<- Previous](./02-sorting-algorithms.md) | [Module Index](./README.md) | [Next ->](./04-merge-sort-applications-counting-inversions.md)
