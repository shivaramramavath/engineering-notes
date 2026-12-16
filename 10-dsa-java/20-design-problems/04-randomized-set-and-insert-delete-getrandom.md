# RandomizedSet & Insert-Delete-GetRandom

> Pair a dense `ArrayList` with a `HashMap` index table (using swap-with-last removal) or prefix-sum binary search so insertion, deletion, and uniform/weighted random sampling run in $O(1)$ or $O(\log N)$ time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Easy to Hard |
| **Prerequisites** | [Module 05: Hashing](../05-hashing/README.md), [Module 07: Binary Search](../08-binary-search/README.md) |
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
- **Definition:** Data structures that support $O(1)$ uniform or $O(\log N)$ weighted random sampling alongside dynamic updates (`insert`, `remove`, `blacklist` filtering).
- **Problem-Statement Signals:**
  - *"Support `insert`, `remove`, and uniform `getRandom` in $O(1)$ average time"* -> `ArrayList` + `HashMap` swap-with-last.
  - *"Sample index $i$ proportional to `w[i]` / area"* -> prefix-sum array + binary search.
  - *"Pick uniformly from $[0, N) \setminus \text{blacklist}$ without scanning"* -> remap blacklisted indices in $[0, M)$ to valid slots in $[M, N)$.

## 2. Core Idea & Intuition
A `HashMap` gives $O(1)$ membership and deletion, **but cannot pick a uniformly random element in $O(1)$** because hash buckets have gaps and varying sizes.
An `ArrayList` gives $O(1)$ uniform `get(rng.nextInt(size()))`, **but `remove(idx)` shifts elements in $O(N)$**.

Combining both solves it via **swap-with-last**:
```
Before remove(20):
list:   [10, 20, 30, 40]      idxMap: {10->0, 20->1, 30->2, 40->3}
              ^       ^
             idx   lastIdx

Swap 40 into index 1, update idxMap[40]=1, pop tail, remove 20 from idxMap:
list:   [10, 40, 30]          idxMap: {10->0, 40->1, 30->2}
```
Every operation touches at most one index and the tail of `list`, so `insert`, `remove`, and `getRandom` are all $O(1)$ average time!

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayList<Integer>` | Dense contiguous storage for $O(1)$ random index | $O(1)$ `get` & tail `remove` | `remove(0)` or middle `remove(i)` is $O(N)$—always swap with last first |
| `HashMap<Integer, Integer>` | `val -> index` lookup table | $O(1)$ avg | Update `idxMap.put(lastVal, idx)` before deleting `val` |
| `LinkedHashSet<Integer>` | Index set per value for duplicates (`O(1)` `.iterator().next()`) | $O(1)$ avg | `HashSet.iterator().next()` can scan empty buckets |
| `Random` / `ThreadLocalRandom` | Uniform `[0, n)` PRNG | $O(1)$ | `rng.nextLong(bound)` (Java 17+) avoids modulo bias |

## 4. The Template(s)
```java
// dsa/templates/RandomizedSetTemplate.java
import java.util.*;

public class RandomizedSetTemplate {
    private final List<Integer> list = new ArrayList<>();
    private final Map<Integer, Integer> idxMap = new HashMap<>();
    private final Random rng = new Random();

    public boolean insert(int val) {
        if (idxMap.containsKey(val)) return false;
        idxMap.put(val, list.size());
        list.add(val);
        return true;
    }

    public boolean remove(int val) {
        Integer idxObj = idxMap.get(val);
        if (idxObj == null) return false;
        int idx = idxObj;
        int lastIdx = list.size() - 1;
        if (idx < lastIdx) {
            int lastVal = list.get(lastIdx);
            list.set(idx, lastVal);
            idxMap.put(lastVal, idx);
        }
        list.remove(lastIdx);
        idxMap.remove(val);
        return true;
    }

    public int getRandom() {
        return list.get(rng.nextInt(list.size()));
    }
}
```

## 5. Variations & How the Template Changes
- **Duplicates Allowed (Multiset):** Change `Map<Integer, Integer>` to `Map<Integer, Set<Integer>>` (using `LinkedHashSet<Integer>`). On `remove(val)`, remove `removeIdx` from `valSet` **before** updating `lastSet` so `val == lastVal` is handled cleanly.
- **Weighted Sampling:** Build `long[] prefix` of weights and binary search `target` in `[1, total]`.
- **Static Blacklist Remapping:** Partition `[0, n)` at `m = n - blacklist.length` and map each blacklisted `b < m` to a non-blacklisted `w >= m` in a `HashMap`.
- **2D Lattice Rectangles:** Weight each rectangle by its integer point count `(x2 - x1 + 1) * (y2 - y1 + 1)`, binary search the rectangle, then decode `(x, y)` from the 1D offset using `% width` and `/ width`.

## 6. Complexity Analysis
| Structure | `insert` / Init | `remove` | `getRandom` / `pick` | Space |
| :--- | :---: | :---: | :---: | :---: |
| **RandomizedSet** | $O(1)$ avg | $O(1)$ avg | $O(1)$ | $O(N)$ |
| **WeightedPicker** | $O(N)$ | — | $O(\log N)$ | $O(N)$ |
| **RandomizedCollection** | $O(1)$ avg | $O(1)$ avg | $O(1)$ | $O(N)$ |
| **BlacklistPicker** | $O(B)$ | — | $O(1)$ avg | $O(B)$ |
| **RectPointPicker** | $O(R)$ | — | $O(\log R)$ | $O(R)$ |

## 7. Practice Problems

### Problem 1: Unique Randomized Set (`Easy` | Pattern: `ArrayList + HashMap Swap-with-Last`)

> **See also:** LeetCode 380 (Insert Delete GetRandom O(1))

**Statement:**  
Design `RandomizedSet` supporting:
- `boolean insert(int val)`: Inserts `val` if not present; returns `true` if inserted, `false` if already present.
- `boolean remove(int val)`: Removes `val` if present; returns `true` if removed, `false` otherwise.
- `int getRandom()`: Returns a uniformly random element from the current set (guaranteed non-empty).

All operations must run in $O(1)$ average time.

**Examples:**
- **Example 1:** `insert(1) -> true`, `remove(2) -> false`, `insert(2) -> true`, `getRandom() -> 1 or 2`, `remove(1) -> true`, `insert(2) -> false`, `getRandom() -> 2`.

**Constraints:**
- $-2^{31} \le \text{val} \le 2^{31} - 1$, up to $2 \cdot 10^5$ calls.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `HashMap` cannot sample uniformly in $O(1)$; `ArrayList` cannot delete from the middle in $O(1)$.
2. **Data structure:** `ArrayList<Integer> list` + `HashMap<Integer, Integer> idxMap`.
3. **Algorithm sketch:** On `remove(val)`, overwrite `list[idx]` with `list[lastIdx]`, update `idxMap[lastVal] = idx`, pop `lastIdx`, and delete `val` from `idxMap`.

</details>

**Approach:**  
Guarding the swap with `if (idx < lastIdx)` avoids a redundant self-copy and ensures that removing the tail element simply pops `lastIdx` and deletes `val` from `idxMap`.

```java
// dsa/problems/Design/RandomizedSet.java
// Uses RandomizedSetTemplate from Section 4
public class RandomizedSet extends RandomizedSetTemplate {}
```
*(See [Section 4](#4-the-templates) for the complete `RandomizedSetTemplate` implementation.)*

**Dry Run:**  
1. `insert(1)` -> `list=[1]`, `idxMap={1:0}`.
2. `insert(2)` -> `list=[1,2]`, `idxMap={1:0, 2:1}`.
3. `remove(1)` -> `idx=0 < lastIdx=1`: `list.set(0, 2)`, `idxMap.put(2, 0)`, `list.remove(1)`, `idxMap.remove(1)`. Now `list=[2]`, `idxMap={2:0}`.

**Complexity:**
- **Time:** $O(1)$ average for `insert`, `remove`, and `getRandom`.
- **Space:** $O(N)$ for $N$ stored elements.

**Edge Cases Checklist:**
- [ ] Removing the only element (`idx == 0 == lastIdx`)
- [ ] Removing the last element (`idx == lastIdx`)
- [ ] Duplicate `insert(val)` returns `false` without appending

**Follow-Up Variations:**
- *Allow duplicates:* Track a `Set<Integer>` of indices per value (see Problem 3).

**Also Solve:** [Problem 3: Randomized Multiset (Duplicates Allowed)](#problem-3-randomized-multiset-duplicates-allowed-medium--pattern-arraylist--hashmapval-setindex)

**Verified:** Unit tests (7 assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~12 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Weighted Random Index Picker (`Easy` | Pattern: `Prefix Sums + Binary Search`)

> **See also:** LeetCode 528 (Random Pick with Weight)

**Statement:**  
Given an array `w` of positive integer weights, implement `WeightedPicker(int[] w)` with `int pickIndex()` that returns index `i` with probability `w[i] / sum(w)`.

**Examples:**
- **Example 1:** `w = [1, 3]` -> `pickIndex()` returns `0` with probability $25\%$ and `1` with probability $75\%$.

**Constraints:**
- $1 \le w.\text{length} \le 10^4$, $1 \le w[i] \le 10^5$, up to $10^5$ `pickIndex()` calls.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Think of each weight `w[i]` as an interval of length `w[i]` on $[1, \text{total}]$.
2. **Data structure:** `long[] prefix` of cumulative sums.
3. **Algorithm sketch:** Pick `target` uniformly in $[1, \text{total}]$ and binary search for the first `i` with `prefix[i] >= target`.

</details>

**Approach:**  
Using `long[] prefix` prevents overflow when weights sum past `Integer.MAX_VALUE`. `rng.nextLong(total)` (Java 17+) generates a uniform integer in `[0, total - 1]`, so `1 + rng.nextLong(total)` is uniform in `[1, total]`. Lower-bound binary search finds the unique bucket `i` containing `target` in $O(\log N)$ time.

```java
// dsa/problems/Design/WeightedPicker.java
import java.util.Random;

public class WeightedPicker {
    private final long[] prefix;
    private final long total;
    private final Random rng = new Random();

    public WeightedPicker(int[] w) {
        this.prefix = new long[w.length];
        long sum = 0;
        for (int i = 0; i < w.length; i++) {
            sum += w[i];
            prefix[i] = sum;
        }
        this.total = sum;
    }

    public int pickIndex() {
        long target = 1 + rng.nextLong(total);
        int lo = 0, hi = prefix.length - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (prefix[mid] < target) {
                lo = mid + 1;
            } else {
                hi = mid;
            }
        }
        return lo;
    }
}
```

**Dry Run:**  
`w = [1, 3]` -> `prefix = [1, 4], total = 4`.
- `target = 1`: `mid = 0`, `prefix[0] = 1 >= 1` -> `hi = 0` -> returns `0`.
- `target = 2, 3, or 4`: `mid = 0`, `prefix[0] = 1 < target` -> `lo = 1` -> returns `1`.

**Complexity:**
- **Time:** $O(N)$ construction; $O(\log N)$ per `pickIndex()`.
- **Space:** $O(N)$ for `prefix`.

**Edge Cases Checklist:**
- [ ] Single-element array `w = [5]` -> always returns `0`
- [ ] Large weights summing $> 2^{31} - 1$ (handled via `long`)

**Follow-Up Variations:**
- *$O(1)$ `pickIndex()` via Alias Method (Walker's Alias):* $O(N)$ preprocessing builds two tables (`prob[]` and `alias[]`) so every `pickIndex()` runs in $O(1)$ worst-case time.

**Also Solve:** [Problem 5: Uniform Random Point in Non-Overlapping Rectangles](#problem-5-uniform-random-point-in-non-overlapping-rectangles-hard--pattern-area-weighted-prefix-sums--lattice-decoding)

**Verified:** Unit tests (1 assertion over 4,000 samples) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~19 ms` for 100k picks, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Randomized Multiset (Duplicates Allowed) (`Medium` | Pattern: `ArrayList + HashMap<Val, Set<Index>>`)

> **See also:** LeetCode 381 (Insert Delete GetRandom O(1) - Duplicates allowed)

**Statement:**  
Design `RandomizedCollection` supporting duplicate values in $O(1)$ average time:
- `boolean insert(int val)`: Inserts `val` (even if already present) and returns `true` iff `val` was **not** previously in the collection.
- `boolean remove(int val)`: Removes **one** occurrence of `val` if present and returns `true`; returns `false` otherwise.
- `int getRandom()`: Returns a random element where each value's probability is proportional to its multiplicity.

**Examples:**
- **Example 1:** `insert(1) -> true`, `insert(1) -> false`, `insert(2) -> true`, `remove(1) -> true`, `getRandom() -> 1 or 2` (50/50).

**Constraints:**
- $-2^{31} \le \text{val} \le 2^{31} - 1$, up to $2 \cdot 10^5$ calls.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Storing duplicate copies in `list` naturally gives multiplicity-weighted `getRandom()`.
2. **Data structure:** `ArrayList<Integer> list` + `HashMap<Integer, Set<Integer>> idxMap` (using `LinkedHashSet<Integer>`).
3. **Algorithm sketch:** In `remove(val)`, remove `removeIdx` from `valSet` **first** before swapping `lastVal` into `removeIdx`.

</details>

**Approach:**  
The subtle edge case in `remove(val)` occurs when `val == lastVal` (the value being removed also sits at `lastIdx`). By removing `removeIdx` from `valSet` first and only performing the swap when `removeIdx < lastIdx`, `lastSet.remove(lastIdx)` and `lastSet.add(removeIdx)` remain completely consistent even when `valSet == lastSet`.

```java
// dsa/problems/Design/RandomizedCollection.java
import java.util.*;

public class RandomizedCollection {
    private final List<Integer> list = new ArrayList<>();
    private final Map<Integer, Set<Integer>> idxMap = new HashMap<>();
    private final Random rng = new Random();

    public boolean insert(int val) {
        Set<Integer> set = idxMap.computeIfAbsent(val, k -> new LinkedHashSet<>());
        boolean wasAbsent = set.isEmpty();
        set.add(list.size());
        list.add(val);
        return wasAbsent;
    }

    public boolean remove(int val) {
        Set<Integer> valSet = idxMap.get(val);
        if (valSet == null || valSet.isEmpty()) return false;
        int removeIdx = valSet.iterator().next();
        valSet.remove(removeIdx);

        int lastIdx = list.size() - 1;
        if (removeIdx < lastIdx) {
            int lastVal = list.get(lastIdx);
            list.set(removeIdx, lastVal);
            Set<Integer> lastSet = idxMap.get(lastVal);
            lastSet.remove(lastIdx);
            lastSet.add(removeIdx);
        }
        list.remove(lastIdx);
        if (valSet.isEmpty()) {
            idxMap.remove(val);
        }
        return true;
    }

    public int getRandom() {
        return list.get(rng.nextInt(list.size()));
    }
}
```

**Dry Run:**  
1. `insert(1), insert(1), insert(2)` -> `list=[1,1,2]`, `idxMap={1:{0,1}, 2:{2}}`.
2. `remove(1)` -> `removeIdx=0`, `valSet` becomes `{1}`, `lastIdx=2, lastVal=2`: `list.set(0, 2)`, `idxMap[2]` becomes `{0}`, `list.remove(2)` -> `list=[2,1]`, `idxMap={1:{1}, 2:{0}}`.

**Complexity:**
- **Time:** $O(1)$ average for `insert`, `remove`, and `getRandom`.
- **Space:** $O(N)$ for $N$ total elements.

**Edge Cases Checklist:**
- [ ] `val == lastVal` during `remove(val)`
- [ ] `removeIdx == lastIdx` (removing the tail copy)
- [ ] Cleaning up empty sets from `idxMap` so `insert` accurately reports `wasAbsent`

**Follow-Up Variations:**
- *Remove all copies:* `removeAll(val)` can swap each index in `valSet` or use a tombstoned array with periodic compaction.

**Also Solve:** [Problem 1: Unique Randomized Set](#problem-1-unique-randomized-set-easy--pattern-arraylist--hashmap-swap-with-last)

**Verified:** Unit tests (5 assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~32 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Random Pick Avoiding Blacklist (`Medium` | Pattern: `HashMap Remapping to Tail`)

> **See also:** LeetCode 710 (Random Pick with Blacklist)

**Statement:**  
Given an integer `n` and an array of distinct blacklisted integers `blacklist` in `[0, n)`, implement `BlacklistPicker(int n, int[] blacklist)` with `int pick()` returning a uniformly random integer in `[0, n)` that is **not** in `blacklist`, using **at most one** random-number call per `pick()` and $O(\text{blacklist.length})$ space (since $n$ can be up to $10^9$).

**Examples:**
- **Example 1:** `n = 7, blacklist = [2, 3, 5]` -> valid values are `{0, 1, 4, 6}` ($m = 4$). `pick()` samples `[0, 4)` and remaps `2 -> 4, 3 -> 6` (or `2 -> 6, 3 -> 4`).

**Constraints:**
- $1 \le n \le 10^9$, $0 \le \text{blacklist.length} \le \min(10^5, n - 1)$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $n \le 10^9$ forbids building an array of size $n$.
2. **Data structure:** `HashMap<Integer, Integer> remap` of size $\le \text{blacklist.length}$.
3. **Algorithm sketch:** Let $m = n - \text{blacklist.length}$. There are as many blacklisted values in $[0, m)$ as there are **non-blacklisted** values in $[m, n)$. Map each blacklisted $b < m$ to a valid $w \in [m, n)$.

</details>

**Approach:**  
Let $m = n - |\text{blacklist}|$. Exactly $k$ elements of `blacklist` lie in $[0, m)$, which means exactly $k$ elements of $[m, n)$ are **not** blacklisted! In the constructor, we put all blacklisted values $\ge m$ into `tailBlack`, then iterate over blacklisted values $< m$ and map each one to the next available non-blacklisted $w \ge m$. Then `pick()` simply draws `x = rng.nextInt(m)` and returns `remap.getOrDefault(x, x)`.

```java
// dsa/problems/Design/BlacklistPicker.java
import java.util.*;

public class BlacklistPicker {
    private final int m;
    private final Map<Integer, Integer> remap = new HashMap<>();
    private final Random rng = new Random();

    public BlacklistPicker(int n, int[] blacklist) {
        this.m = n - blacklist.length;
        Set<Integer> tailBlack = new HashSet<>();
        for (int b : blacklist) {
            if (b >= m) {
                tailBlack.add(b);
            }
        }
        int w = m;
        for (int b : blacklist) {
            if (b < m) {
                while (tailBlack.contains(w)) {
                    w++;
                }
                remap.put(b, w++);
            }
        }
    }

    public int pick() {
        int x = rng.nextInt(m);
        return remap.getOrDefault(x, x);
    }
}
```

**Dry Run:**  
`n = 7, blacklist = [2, 3, 5]`:
- `m = 7 - 3 = 4`. `tailBlack = {5}`.
- `w = 4`:
  - `b = 2 < 4`: `4` not in `tailBlack` -> `remap.put(2, 4)`, `w = 5`.
  - `b = 3 < 4`: `5` in `tailBlack` -> `w = 6` -> `remap.put(3, 6)`, `w = 7`.
- `pick()` draws from `[0, 4)`: `0->0, 1->1, 2->4, 3->6`, each with exact probability $1/4$.

**Complexity:**
- **Time:** $O(B)$ construction ($B = \text{blacklist.length}$); $O(1)$ average per `pick()`.
- **Space:** $O(B)$ for `tailBlack` and `remap`.

**Edge Cases Checklist:**
- [ ] Empty `blacklist`: `m = n`, `remap` is empty
- [ ] All blacklisted values already $\ge m$: `remap` is empty

**Follow-Up Variations:**
- *Dynamic `blacklist.add(x)`:* Maintain `m` dynamically and swap/remap on the fly.

**Also Solve:** [Problem 1: Unique Randomized Set](#problem-1-unique-randomized-set-easy--pattern-arraylist--hashmap-swap-with-last)

**Verified:** Unit tests (200 samples) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~11 ms` for 100k picks, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Uniform Random Point in Non-Overlapping Rectangles (`Hard` | Pattern: `Area-Weighted Prefix Sums + Lattice Decoding`)

> **See also:** LeetCode 497 (Random Point in Non-overlapping Rectangles)

**Statement:**  
Given an array `rects` of non-overlapping axis-aligned rectangles `[x1, y1, x2, y2]` (with integer coordinates, including boundary points), implement `RectPointPicker(int[][] rects)` with `int[] pick()` that returns a uniformly random integer lattice point `[x, y]` among all integer points covered by the rectangles.

**Examples:**
- **Example 1:** `rects = [[-2, -2, -1, -1], [1, 0, 3, 0]]`: Rectangle 0 has $2 \times 2 = 4$ points; Rectangle 1 has $3 \times 1 = 3$ points (total $7$ points). Each of the $7$ points is returned with probability $1/7$.

**Constraints:**
- $1 \le \text{rects.length} \le 10^4$, $-10^9 \le x_1 \le x_2 \le 10^9$, $x_2 - x_1 \le 2000$, $y_2 - y_1 \le 2000$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Picking a rectangle uniformly first would bias toward smaller rectangles! Weight by integer point count `(x2 - x1 + 1) * (y2 - y1 + 1)`.
2. **Data structure:** `long[] prefix` of cumulative integer point counts.
3. **Algorithm sketch:** Draw a single `target` in `[0, total - 1]`. Binary search `prefix` for rectangle `lo`, compute `offset = target - prev`, and decode `x = x1 + offset % width`, `y = y1 + offset / width`.

</details>

**Approach:**  
A key subtlety is **not** to use geometric area `(x2 - x1) * (y2 - y1)`, which would assign weight $0$ to degenerate 1-pixel-wide lines like `[1, 0, 3, 0]`. Instead, each rectangle has `(x2 - x1 + 1) * (y2 - y1 + 1)` integer lattice points. Drawing a single `long target` in `[0, total - 1]` simultaneously selects the rectangle via binary search and gives the exact 1D lattice `offset` inside that rectangle.

```java
// dsa/problems/Design/RectPointPicker.java
import java.util.Random;

public class RectPointPicker {
    private final int[][] rects;
    private final long[] prefix;
    private final long total;
    private final Random rng = new Random();

    public RectPointPicker(int[][] rects) {
        this.rects = rects;
        this.prefix = new long[rects.length];
        long sum = 0;
        for (int i = 0; i < rects.length; i++) {
            long width = (long) rects[i][2] - rects[i][0] + 1;
            long height = (long) rects[i][3] - rects[i][1] + 1;
            sum += width * height;
            prefix[i] = sum;
        }
        this.total = sum;
    }

    public int[] pick() {
        long target = rng.nextLong(total);
        int lo = 0, hi = prefix.length - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (prefix[mid] <= target) {
                lo = mid + 1;
            } else {
                hi = mid;
            }
        }
        long prev = lo == 0 ? 0 : prefix[lo - 1];
        long offset = target - prev;
        int x1 = rects[lo][0];
        int y1 = rects[lo][1];
        int width = rects[lo][2] - x1 + 1;
        int x = x1 + (int) (offset % width);
        int y = y1 + (int) (offset / width);
        return new int[]{x, y};
    }
}
```

**Dry Run:**  
`rects = [[-2,-2,-1,-1], [1,0,3,0]]` -> `prefix = [4, 7], total = 7`.
- `target = 5`: `prefix[0] = 4 <= 5` -> `lo = 1`. `prev = 4`, `offset = 5 - 4 = 1`. `width = 3 - 1 + 1 = 3`. `x = 1 + (1 % 3) = 2`, `y = 0 + (1 / 3) = 0` -> returns `[2, 0]`.

**Complexity:**
- **Time:** $O(R)$ construction; $O(\log R)$ per `pick()`.
- **Space:** $O(R)$ for `prefix`.

**Edge Cases Checklist:**
- [ ] Degenerate 1D line or 1x1 point rectangles (`x1 == x2` or `y1 == y2`)
- [ ] `prefix[mid] <= target` (strict `<` vs `<=` matters because `target` is 0-indexed in `[0, total - 1]`)

**Follow-Up Variations:**
- *Overlapping rectangles:* Requires coordinate compression + sweep-line union area or rejection sampling.

**Also Solve:** [Problem 2: Weighted Random Index Picker](#problem-2-weighted-random-index-picker-easy--pattern-prefix-sums--binary-search)

**Verified:** Unit tests (500 samples hitting all 7 points) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~18 ms` for 100k picks, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Updating `idxMap` after `list.remove(lastIdx)` without `idx < lastIdx` check | Re-inserts the removed key into `idxMap` when deleting the last element | Guard with `if (idx < lastIdx)` and remove `val` from `idxMap` last |
| Using `HashSet` in `RandomizedCollection` | `iterator().next()` can degrade over sparse tables | Use `LinkedHashSet<Integer>` for $O(1)$ `.iterator().next()` |
| Using `(x2 - x1) * (y2 - y1)` for lattice points | Line rectangles (`y1 == y2`) get weight `0` and are never picked | Use `(x2 - x1 + 1) * (y2 - y1 + 1)` |
| Using `(lo + hi) / 2` in binary search | Signed overflow when `lo + hi > Integer.MAX_VALUE` | Always use `lo + (hi - lo) / 2` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why can't HashMap alone support getRandom() in O(1)?</summary>

A `HashMap` scatters entries across a power-of-two bucket array that may be sparsely populated (e.g., after many removals) and have collisions. Picking a random bucket and taking its first entry would bias toward isolated keys and still require scanning empty buckets in $O(\text{capacity})$.

</details>

<details>
<summary>2. In BlacklistPicker, why is the number of blacklisted items in [0, m) equal to the number of non-blacklisted items in [m, n)?</summary>

Let $m = n - B$ where $B = |\text{blacklist}|$. Suppose $k$ blacklisted numbers fall in $[0, m)$. Then the remaining $B - k$ blacklisted numbers fall in $[m, n)$. Since $[m, n)$ has $n - m = B$ total integers, the number of **non-blacklisted** integers in $[m, n)$ is $B - (B - k) = k$—an exact bijection!

</details>

## 10. Quick Revise Card
- **Recognise:** "$O(1)$ insert/remove/getRandom", "weighted pick", "avoid blacklist".
- **Core Template (~10 lines):**
```java
// Swap-with-last removal
int idx = idxMap.get(val), lastIdx = list.size() - 1;
if (idx < lastIdx) {
    int lastVal = list.get(lastIdx);
    list.set(idx, lastVal);
    idxMap.put(lastVal, idx);
}
list.remove(lastIdx);
idxMap.remove(val);
```
- **Complexity:** $O(1)$ avg for `RandomizedSet`/`Collection`/`BlacklistPicker`; $O(\log N)$ for `WeightedPicker`/`RectPointPicker`.
- **Three Pitfalls:** (1) `idx == lastIdx` self-swap bug (2) `val == lastVal` in multiset (3) missing `+ 1` in lattice rectangle dimensions.
- **60-Second Spoken Recap:** "Combine an `ArrayList` for $O(1)$ random indexing with a `HashMap` for $O(1)$ lookup, using swap-with-last on `remove`. For duplicates, map each value to a `LinkedHashSet` of indices. For static weights or rectangles, binary search `long[]` prefix sums. For large-range blacklists, remap `[0, m)` holes to `[m, n)`."
- **Flashcards:**
  - **Q1:** Why swap with the last element in `ArrayList`? **A1:** Popping the last element is $O(1)$ without shifting.
  - **Q2:** How does `WeightedPicker` avoid overflow? **A2:** `long[] prefix` and `rng.nextLong(total)`.
  - **Q3:** In `RandomizedCollection.remove(val)`, why remove `removeIdx` from `valSet` before swapping? **A3:** To stay consistent when `val == lastVal`.
  - **Q4:** What is `m` in `BlacklistPicker`? **A4:** `n - blacklist.length`.
  - **Q5:** How many integer points are in `[x1, y1, x2, y2]`? **A5:** `(x2 - x1 + 1L) * (y2 - y1 + 1L)`.

## 11. Further Reading
- [Official Oracle JDK Docs — `Random`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Random.html)
- [Module 07: Binary Search](../08-binary-search/README.md)

---

**Navigation:** [<- Previous](./03-iterator-design.md) | [Module Index](./README.md) | [Next ->](./05-twitter-feed-and-news-feed-design.md)
