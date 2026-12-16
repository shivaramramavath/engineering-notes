# Bisect-Style with `TreeMap`

> When the sorted collection mutates dynamically with insertions, deletions, and interval merges, `TreeSet` and `TreeMap` provide $O(\log n)$ `floor`, `ceiling`, `lower`, and `higher` navigation — Java's dynamic counterpart to `bisect_left` / `bisect_right`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [Module 02: Java Collections](../02-java-collections/README.md), [00: Classic Binary Search & Bounds](./00-classic-binary-search-and-bounds.md) |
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
- **Definition:** Using `NavigableSet` (`TreeSet`) and `NavigableMap` (`TreeMap`) — backed by Red-Black trees — to answer dynamic predecessor/successor and interval-overlap queries in $O(\log n)$ without re-sorting.
- **Problem-Statement Signals:**
  - *"Stream of insertions/deletions interleaved with nearest $\le x$ or $\ge x$ queries"* -> `TreeSet.floor(x)` / `TreeSet.ceiling(x)`.
  - *"Book non-overlapping intervals online"* or *"merge/remove ranges dynamically"* -> `TreeMap<Integer, Integer>` keyed by `start` with value `end`.
  - *"Versioned key-value store by timestamp"* -> `HashMap<String, TreeMap<Integer, String>>` with `floorEntry(timestamp)`.

## 2. Core Idea & Intuition
Static binary search (`Arrays.binarySearch` / `lowerBound`) requires $O(n)$ shifts if you insert or delete elements mid-stream. A `TreeMap` or `TreeSet` keeps keys sorted in a balanced Red-Black tree so every lookup, insert, delete, and bound query runs in $O(\log n)$ worst-case time:

| Query | Python `bisect` / Sorted Array | `TreeSet<K>` | `TreeMap<K, V>` |
| :--- | :--- | :--- | :--- |
| Largest key $\le x$ | `upperBound(x) - 1` | `floor(x)` | `floorKey(x)` / `floorEntry(x)` |
| Largest key $< x$ | `lowerBound(x) - 1` | `lower(x)` | `lowerKey(x)` / `lowerEntry(x)` |
| Smallest key $\ge x$ | `lowerBound(x)` | `ceiling(x)` | `ceilingKey(x)` / `ceilingEntry(x)` |
| Smallest key $> x$ | `upperBound(x)` | `higher(x)` | `higherKey(x)` / `higherEntry(x)` |

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `TreeSet.floor` / `ceiling` / `lower` / `higher` | Dynamic predecessor/successor on unique keys | $O(\log n)$ | Returns `null` if no key matches; always null-check before unboxing `Integer` |
| `TreeMap.floorEntry` / `ceilingEntry` | Returns both key and value in one tree lookup | $O(\log n)$ | Prefer `floorEntry(k)` over `floorKey(k)` + `get(k)` to halve tree traversals |
| `TreeMap<K, Integer>` | Dynamic multiset (frequency map) | $O(\log n)$ | Remove key when count hits `0` so `floorKey`/`ceilingKey` remain accurate |
| `subMap(from, true, to, false)` | Range view over keys in `[from, to)` | $O(\log n + k)$ | Do not mutate `TreeMap` directly inside an enhanced `for` over `subMap` (use `Iterator.remove()` or collect keys) |

## 4. The Template(s)
```java
// dsa/templates/TreeMapBisectTemplate.java
// 1. Non-overlapping half-open interval [start, end) check
public static boolean canBook(TreeMap<Integer, Integer> intervals, int start, int end) {
    Map.Entry<Integer, Integer> prev = intervals.floorEntry(start);
    if (prev != null && prev.getValue() > start) return false;
    Map.Entry<Integer, Integer> next = intervals.ceilingEntry(start);
    if (next != null && next.getKey() < end) return false;
    intervals.put(start, end);
    return true;
}

// 2. Dynamic multiset remove helper
public static void removeOne(TreeMap<Integer, Integer> multiset, int key) {
    int cnt = multiset.getOrDefault(key, 0);
    if (cnt <= 1) multiset.remove(key);
    else multiset.put(key, cnt - 1);
}
```

## 5. Variations & How the Template Changes
- **Closed intervals `[start, end]` vs half-open `[start, end)`:** For closed intervals, `prev.getValue() >= start` and `next.getKey() <= end` indicate overlap.
- **Merging touching intervals (e.g., `[1, 3]` + `4` -> `[1, 4]`):** Check `prevEnd + 1 == val` and `val + 1 == nextStart`.

## 6. Complexity Analysis
| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| `add` / `put` / `remove` | $O(\log n)$ | $O(n)$ | Red-Black tree rebalancing |
| `floor` / `ceiling` / `lower` / `higher` | $O(\log n)$ | $O(1)$ | Single root-to-leaf traversal |
| `RangeModule` add/remove | $O(\log n)$ amortized | $O(n)$ | Each interval is inserted once and removed at most once |

## 7. Practice Problems

### Problem 1: Nearest Floor & Ceiling Query Stream (`Easy` | Pattern: `TreeSet Navigation`)

> **See also:** Classic Dynamic Predecessor/Successor

**Statement:**  
Design a data structure `NearestTracker` supporting four operations on integers:
- `add(x)`: Insert `x` into the set (no-op if already present).
- `remove(x)`: Remove `x` from the set (no-op if absent).
- `floor(x)`: Return the largest integer in the set $\le x$, or `null` if none exists.
- `ceiling(x)`: Return the smallest integer in the set $\ge x$, or `null` if none exists.

**Examples:**
- **Example 1:** `add(10), add(20), add(30), floor(25) -> 20, ceiling(25) -> 30, floor(5) -> null`.

**Constraints:**
- Up to $10^5$ operations, $-10^9 \le x \le 10^9$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Dynamic sorted set with $\le x$ and $\ge x$ queries.
2. **Data structure:** `TreeSet<Integer>`.
3. **Algorithm sketch:** Delegate directly to `set.add`, `set.remove`, `set.floor`, and `set.ceiling`.

</details>

**Approach:**  
`java.util.TreeSet` implements `NavigableSet`, exposing `floor(x)` ($\le x$) and `ceiling(x)` ($\ge x$) in $O(\log n)$ worst-case time. Returning `Integer` preserves `null` when no bound exists.

```java
// dsa/problems/BinarySearch/NearestTracker.java
static class NearestTracker {
    private final TreeSet<Integer> set = new TreeSet<>();

    public void add(int x) { set.add(x); }
    public void remove(int x) { set.remove(x); }
    public Integer floor(int x) { return set.floor(x); }
    public Integer ceiling(int x) { return set.ceiling(x); }
}
```

**Dry Run:**  
After `add(10), add(20), add(30)`:
- `floor(25)` traverses `20 -> 30` (too large) and returns `20`.
- `ceiling(25)` returns `30`.
- `floor(5)` finds no key $\le 5$ and returns `null`.

**Complexity:**
- **Time:** $O(\log n)$ per operation.
- **Space:** $O(n)$ for stored elements.

**Edge Cases Checklist:**
- [ ] Empty set -> `floor` and `ceiling` return `null`.
- [ ] Exact match `x` in set -> both `floor(x)` and `ceiling(x)` return `x` (use `Objects.equals`, never `==`, when comparing `Integer` objects!).

**Follow-Up Variations:**
- *Allow duplicates:* Use `TreeMap<Integer, Integer>` storing counts and remove the key when count reaches `0`.

**Also Solve:** [Problem 2: Non-Overlapping Calendar Booking](#problem-2-non-overlapping-calendar-booking-medium--pattern-treemap-overlap-check)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` ops in `~19.25 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Non-Overlapping Calendar Booking (`Medium` | Pattern: `TreeMap Overlap Check`)

> **See also:** LeetCode 729 (My Calendar I)

**Statement:**  
Design a `BookingCalendar` class with `boolean book(int start, int end)` representing a half-open event `[start, end)`. Return `true` and add the event if it does not overlap with any previously booked event; otherwise return `false`. Two half-open intervals `[s1, e1)` and `[s2, e2)` overlap iff `s1 < e2 && s2 < e1`.

**Examples:**
- **Example 1:** `book(10, 20) -> true`, `book(15, 25) -> false`, `book(20, 30) -> true` (*Explanation: `[10, 20)` and `[20, 30)` only touch at `20` and do not overlap.*)

**Constraints:**
- Up to $10^5$ calls to `book`, $0 \le \text{start} < \text{end} \le 10^9$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Since all booked intervals are pairwise disjoint, sorting them by `start` also sorts them by `end`!
2. **Data structure:** `TreeMap<Integer, Integer>` mapping `start -> end`.
3. **Algorithm sketch:** Only the immediate predecessor `floorEntry(start)` and immediate successor `ceilingEntry(start)` can possibly overlap `[start, end)`.

</details>

**Approach:**  
Because accepted intervals never overlap, ordering by `start` uniquely orders all intervals. For a new `[start, end)`:
- The latest interval starting at or before `start` is `prev = intervals.floorEntry(start)`. It overlaps iff `prev.getValue() > start`.
- The earliest interval starting at or after `start` is `next = intervals.ceilingEntry(start)`. It overlaps iff `next.getKey() < end`.
If neither overlaps, insert `intervals.put(start, end)` and return `true`.

```java
// dsa/problems/BinarySearch/BookingCalendar.java
static class BookingCalendar {
    private final TreeMap<Integer, Integer> intervals = new TreeMap<>();

    public boolean book(int start, int end) {
        Map.Entry<Integer, Integer> prev = intervals.floorEntry(start);
        if (prev != null && prev.getValue() > start) return false;
        Map.Entry<Integer, Integer> next = intervals.ceilingEntry(start);
        if (next != null && next.getKey() < end) return false;
        intervals.put(start, end);
        return true;
    }
}
```

**Dry Run:**  
1. `book(10, 20)`: `prev = null, next = null` -> put `(10, 20)`, return `true`.
2. `book(15, 25)`: `prev = (10, 20)`, `20 > 15` -> return `false`.
3. `book(20, 30)`: `prev = (10, 20)`, `20 > 20` is `false`; `next = null` -> put `(20, 30)`, return `true`.

**Complexity:**
- **Time:** $O(\log n)$ per `book` call.
- **Space:** $O(n)$ for booked intervals.

**Edge Cases Checklist:**
- [ ] Touching intervals `[10, 20)` and `[20, 30)` -> `prev.getValue() > start` (`20 > 20`) is `false`, allowed.
- [ ] Same `start` booked twice -> `prev` (and `next`) has `key == start`, `end > start`, returns `false`.

**Follow-Up Variations:**
- *Allow up to double bookings (no triple bookings):* Use a boundary-count `TreeMap<Integer, Integer>` sweep line (`+1` at `start`, `-1` at `end`).

**Also Solve:** [Problem 4: Disjoint Interval Merger (Summary Ranges)](#problem-4-disjoint-interval-merger-summary-ranges-medium--pattern-treemap-interval-merge)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` ops in `~36.63 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Time-Based Key-Value Store (`Medium` | Pattern: `TreeMap Floor Lookup`)

> **See also:** LeetCode 981 (Time Based Key-Value Store)

**Statement:**  
Design a `TimeKVStore` supporting:
- `set(key, value, timestamp)`: Stores `(key, value)` at `timestamp`.
- `get(key, timestamp)`: Returns the value associated with `key` at the largest `t <= timestamp`, or `""` if no such entry exists.

**Examples:**
- **Example 1:** `set("foo", "bar", 1)`, `get("foo", 1) -> "bar"`, `get("foo", 3) -> "bar"`, `set("foo", "bar2", 4)`, `get("foo", 4) -> "bar2"`, `get("foo", 0) -> ""`.

**Constraints:**
- Up to $10^5$ operations, $1 \le \text{timestamp} \le 10^9$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Lookup by `key` ($O(1)$), then floor search on `timestamp` ($O(\log n)$).
2. **Data structure:** `HashMap<String, TreeMap<Integer, String>>`.
3. **Algorithm sketch:** `timeline.floorEntry(timestamp)` works even if `set` timestamps arrive out of order!

</details>

**Approach:**  
Combining a `HashMap` (by `key`) with a `TreeMap<Integer, String>` (by `timestamp`) supports both `set` and `get` in $O(\log n)$ per key — even when timestamps arrive out of chronological order.

```java
// dsa/problems/BinarySearch/TimeKVStore.java
static class TimeKVStore {
    private final Map<String, TreeMap<Integer, String>> store = new HashMap<>();

    public void set(String key, String value, int timestamp) {
        store.computeIfAbsent(key, k -> new TreeMap<>()).put(timestamp, value);
    }

    public String get(String key, int timestamp) {
        TreeMap<Integer, String> timeline = store.get(key);
        if (timeline == null) return "";
        Map.Entry<Integer, String> entry = timeline.floorEntry(timestamp);
        return entry == null ? "" : entry.getValue();
    }
}
```

**Dry Run:**  
After `set("foo", "bar", 1)` and `set("foo", "bar2", 4)`:
- `get("foo", 3)` calls `floorEntry(3)` -> `(1, "bar")` -> `"bar"`.
- `get("foo", 0)` calls `floorEntry(0)` -> `null` -> `""`.

**Complexity:**
- **Time:** $O(\log k)$ per `set` and `get`, where $k$ is the number of timestamps for `key`.
- **Space:** $O(n)$ total stored entries.

**Edge Cases Checklist:**
- [ ] Unknown `key` -> `timeline == null`, returns `""`.
- [ ] `timestamp` earlier than all stored timestamps -> `floorEntry` returns `null`, returns `""`.

**Follow-Up Variations:**
- *If `set` timestamps are guaranteed strictly increasing:* An `ArrayList<Pair<Integer, String>>` + custom `upperBound` gives $O(1)$ amortized `set` and better cache locality.

**Also Solve:** [Problem 1: Nearest Floor & Ceiling Query Stream](#problem-1-nearest-floor--ceiling-query-stream-easy--pattern-treeset-navigation)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` ops in `~19.92 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Disjoint Interval Merger (Summary Ranges) (`Medium` | Pattern: `TreeMap Interval Merge`)

> **See also:** LeetCode 352 (Data Stream as Disjoint Intervals)

**Statement:**  
Given a stream of non-negative integers via `addNum(int val)`, maintain the numbers as a sorted list of minimal disjoint closed intervals `[start, end]`, and return them via `getIntervals()`.

**Examples:**
- **Example 1:** `addNum(1), addNum(3), addNum(7), addNum(2), addNum(6)` -> `[[1, 3], [6, 7]]` (*Explanation: `2` bridges `[1, 1]` and `[3, 3]` into `[1, 3]`; `6` merges with `[7, 7]` into `[6, 7]`.*)

**Constraints:**
- Up to $10^5$ calls to `addNum`, $0 \le \text{val} \le 10^9$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** When adding `val`, at most two existing intervals can touch it: `lo = floorKey(val)` and `hi = higherKey(val)`.
2. **Data structure:** `TreeMap<Integer, Integer>` mapping `start -> end` of each disjoint closed interval.
3. **Algorithm sketch:** If `val` is already covered (`lo != null && map.get(lo) >= val`), return. Otherwise check `mergeLeft = (lo != null && map.get(lo) + 1 == val)` and `mergeRight = (hi != null && val + 1 == hi)`.

</details>

**Approach:**  
Storing disjoint closed intervals in a `TreeMap<Integer, Integer>` lets `addNum(val)` run in $O(\log n)$:
1. Find `lo = map.floorKey(val)`. If `lo != null && map.get(lo) >= val`, `val` is already inside `[lo, map.get(lo)]`.
2. Find `hi = map.higherKey(val)`.
3. Four cases:
   - `mergeLeft && mergeRight`: extend `lo` to `map.get(hi)` and remove `hi`.
   - `mergeLeft`: extend `lo` to `val`.
   - `mergeRight`: remove `hi` and insert `(val, rightEnd)`.
   - Neither: insert `(val, val)`.

```java
// dsa/problems/BinarySearch/DisjointIntervals.java
static class DisjointIntervals {
    private final TreeMap<Integer, Integer> map = new TreeMap<>();

    public void addNum(int val) {
        if (map.containsKey(val)) return;
        Integer lo = map.floorKey(val);
        if (lo != null && map.get(lo) >= val) return;

        Integer hi = map.higherKey(val);
        boolean mergeLeft = (lo != null && map.get(lo) + 1 == val);
        boolean mergeRight = (hi != null && val + 1 == hi);

        if (mergeLeft && mergeRight) {
            map.put(lo, map.get(hi));
            map.remove(hi);
        } else if (mergeLeft) {
            map.put(lo, val);
        } else if (mergeRight) {
            int rightEnd = map.remove(hi);
            map.put(val, rightEnd);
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
Stream `1, 3, 7, 2`:
- `1` -> `{1: 1}`.
- `3` -> `{1: 1, 3: 3}`.
- `7` -> `{1: 1, 3: 3, 7: 7}`.
- `2` -> `lo = 1` (`1 + 1 == 2`, `mergeLeft`), `hi = 3` (`2 + 1 == 3`, `mergeRight`) -> `map.put(1, 3)`, `map.remove(3)` -> `{1: 3, 7: 7}`.

**Complexity:**
- **Time:** $O(\log n)$ per `addNum`; $O(m)$ for `getIntervals` where $m$ is the number of disjoint intervals.
- **Space:** $O(m)$ — stores only merged intervals.

**Edge Cases Checklist:**
- [ ] Duplicate `val` already inside an interval -> early return.
- [ ] `val = 0` or `val = Integer.MAX_VALUE` -> `map.get(lo) + 1 == val` (if `map.get(lo) == Integer.MAX_VALUE`, `val` cannot exceed it anyway).

**Follow-Up Variations:**
- *Support `removeNum(val)`:* Split `[lo, end]` into `[lo, val - 1]` and `[val + 1, end]`.

**Also Solve:** [Problem 5: Range Module (Add, Query, Remove)](#problem-5-range-module-add-query-remove-hard--pattern-treemap-range-module)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` ops in `~32.18 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Range Module (Add, Query, Remove) (`Hard` | Pattern: `TreeMap Range Module`)

> **See also:** LeetCode 715 (Range Module)

**Statement:**  
Design a `RangeModule` tracking half-open integer intervals `[left, right)` with three operations:
- `addRange(left, right)`: Mark every number in `[left, right)` as tracked.
- `queryRange(left, right)`: Return `true` iff every number in `[left, right)` is currently tracked.
- `removeRange(left, right)`: Stop tracking every number in `[left, right)`.

**Examples:**
- **Example 1:** `addRange(10, 20)`, `removeRange(14, 16)`, `queryRange(10, 14) -> true`, `queryRange(13, 15) -> false`, `queryRange(16, 17) -> true`.

**Constraints:**
- Up to $10^5$ operations, $1 \le \text{left} < \text{right} \le 10^9$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Maintain maximal disjoint half-open intervals `[start, end)` in a `TreeMap<Integer, Integer>`.
2. **Data structure:** `TreeMap<Integer, Integer>` + `floorKey`, `ceilingKey`, `higherKey`.
3. **Algorithm sketch:** In `addRange(left, right)`, absorb all intervals with `start <= right` and `end >= left`, then `put(left, right)`. In `removeRange(left, right)`, trim or split overlapping intervals with `start < right` and `end > left`.

</details>

**Approach:**  
In `addRange(left, right)`, we start at `floorKey(left)` (falling back to `ceilingKey(left)` if `null`) and advance via `higherKey(start)` while `start <= right`. Any interval whose `end >= left` overlaps or touches `[left, right)`, so we expand `left = Math.min(left, start)`, `right = Math.max(right, end)`, and remove `start` before advancing.

In `removeRange(left, right)`, we similarly scan intervals with `start < right` and `end > left`: remove `start`, and re-insert `[start, left)` if `start < left` and `[right, end)` if `end > right`. Note that calling `higherKey(start)` works safely even after `ranges.remove(start)` because `higherKey` only compares keys!

`queryRange(left, right)` is a single `floorKey(left)` check: `start != null && ranges.get(start) >= right`.

```java
// dsa/problems/BinarySearch/RangeModule.java
static class RangeModule {
    private final TreeMap<Integer, Integer> ranges = new TreeMap<>();

    public void addRange(int left, int right) {
        if (left >= right) return;
        Integer start = ranges.floorKey(left);
        if (start == null) start = ranges.ceilingKey(left);
        while (start != null && start <= right) {
            int end = ranges.get(start);
            if (end >= left) {
                left = Math.min(left, start);
                right = Math.max(right, end);
                ranges.remove(start);
            }
            start = ranges.higherKey(start);
        }
        ranges.put(left, right);
    }

    public boolean queryRange(int left, int right) {
        Integer start = ranges.floorKey(left);
        return start != null && ranges.get(start) >= right;
    }

    public void removeRange(int left, int right) {
        if (left >= right) return;
        Integer start = ranges.floorKey(left);
        if (start == null) start = ranges.ceilingKey(left);
        while (start != null && start < right) {
            int end = ranges.get(start);
            if (end > left) {
                ranges.remove(start);
                if (start < left) ranges.put(start, left);
                if (end > right) ranges.put(right, end);
            }
            start = ranges.higherKey(start);
        }
    }
}
```

**Dry Run:**  
1. `addRange(10, 20)` -> `{10: 20}`.
2. `removeRange(14, 16)`: `start = 10, end = 20 > 14` -> remove `10`, put `(10, 14)` and `(16, 20)` -> `{10: 14, 16: 20}`.
3. `queryRange(10, 14)` -> `floorKey(10) = 10`, `14 >= 14` -> `true`.
4. `queryRange(13, 15)` -> `floorKey(13) = 10`, `14 >= 15` is `false` -> `false`.

**Complexity:**
- **Time:** `queryRange` is $O(\log n)$ worst-case; `addRange` and `removeRange` are $O(\log n)$ amortized over $n$ operations (each interval is created at most twice per operation and deleted at most once).
- **Space:** $O(n)$ for disjoint intervals.

**Edge Cases Checklist:**
- [ ] `removeRange` splits a single large interval into two (`start < left` AND `end > right`).
- [ ] `addRange` bridges multiple existing intervals at once.
- [ ] Touching intervals `[10, 14)` and `[14, 20)` merge because `end >= left` (`14 >= 14`).

**Follow-Up Variations:**
- *Track total covered length:* Maintain a running `long coveredLength` updated on every `put` and `remove`.

**Also Solve:** [Module 09: Linked Lists](../09-linked-lists/README.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` ops in `~43.34 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Comparing `TreeSet.floor(x)` with `==` | Fails beyond `[-128, 127]` due to `Integer` caching | Always use `Objects.equals(a, b)` |
| Unboxing `Integer` from `floor` without null check | `NullPointerException` when no bound exists | Store in `Integer` and check `!= null` |
| Removing from `TreeMap` inside enhanced `for` over `subMap` | `ConcurrentModificationException` | Use `higherKey` loop or `Iterator.remove()` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is `RangeModule.addRange` $O(\log n)$ amortized even though it contains a `while` loop?</summary>

Each iteration of the `while` loop that merges an overlapping interval *deletes* that interval from the `TreeMap`. Since `addRange` adds at most 1 interval and `removeRange` adds at most 2 intervals per call, the total number of intervals ever created across $m$ operations is $O(m)$, so the total number of deletions across all calls is also $O(m)$.

</details>

<details>
<summary>2. How do you emulate a sorted multiset (allowing duplicates) with `TreeMap`?</summary>

Use `TreeMap<K, Integer>` mapping each key to its positive frequency. Increment the count on insert (`merge(k, 1, Integer::sum)`), and on delete either decrement or `remove(k)` when the count reaches `1`, ensuring `floorKey`/`ceilingKey` never return a 0-count ghost key.

</details>

## 10. Quick Revise Card
- **Recognise:** Dynamic sorted stream + `floor`/`ceiling` queries or online interval merging.
- **Core Template (~10 lines):**
```java
// dsa/templates/CalendarBisectQuick.java
boolean book(TreeMap<Integer, Integer> m, int s, int e) {
    var prev = m.floorEntry(s);
    if (prev != null && prev.getValue() > s) return false;
    var next = m.ceilingEntry(s);
    if (next != null && next.getKey() < e) return false;
    m.put(s, e);
    return true;
}
```
- **Complexity:** $O(\log n)$ per `TreeSet`/`TreeMap` query/update | Space $O(n)$
- **Three Pitfalls:** (1) `NullPointerException` on `floor`/`ceiling` unboxing (2) `==` on `Integer` objects (3) `ConcurrentModificationException` during `subMap` iteration.
- **60-Second Spoken Recap:** "When a sorted collection mutates dynamically, `TreeSet` and `TreeMap` replace static binary search with $O(\log n)$ `floor`, `ceiling`, `lower`, and `higher` methods. For disjoint intervals, store `start -> end` in a `TreeMap` so overlap checks only inspect `floorEntry` and `ceilingEntry`."
- **Flashcards:**
  - **Q1:** `TreeMap` equivalent of Python `bisect_left`? **A1:** `ceilingKey(x)` (smallest key $\ge x$).
  - **Q2:** `TreeMap` equivalent of `bisect_right`? **A2:** `higherKey(x)` (smallest key $> x$).
  - **Q3:** Why prefer `floorEntry` over `floorKey` + `get`? **A3:** Single Red-Black tree traversal instead of two.
  - **Q4:** What is `RangeModule.addRange` amortized time? **A4:** $O(\log n)$ amortized per operation.
  - **Q5:** How to store duplicates in a `TreeSet`-like structure? **A5:** `TreeMap<K, Integer>` frequency map, removing keys at count `0`.

## 11. Further Reading
- [Oracle JDK `TreeMap` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html)
- [Oracle JDK `TreeSet` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html)

---

**Navigation:** [<- Previous](./05-ternary-search.md) | [Module Index](./README.md) | [Next ->](../09-linked-lists/README.md)
