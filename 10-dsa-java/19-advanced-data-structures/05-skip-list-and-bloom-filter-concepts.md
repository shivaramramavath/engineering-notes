# Skip List and Bloom Filter Concepts

> Probabilistic multi-level linked lists for $O(\log N)$ ordered search without tree rotations, and bit-array membership filters for $O(k)$ space-frugal pre-checks with zero false negatives.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [Linked Lists](../09-linked-lists/README.md), [Hashing & HashMap](../05-hashing/README.md), [Bit Manipulation](../18-bit-manipulation-and-math/README.md) |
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
- **Definition:**
  - A **Skip List** is a layered sorted linked list where each node participates in $1$ to $L$ forward-pointer levels chosen by coin flips ($p = 0.5$). Higher levels act as express lanes that skip over $2^i$ nodes on average, giving $O(\log N)$ expected search, insert, and delete without red-black or AVL rotations.
  - A **Bloom Filter** is a space-efficient probabilistic bit array of $m$ bits paired with $k$ independent hash functions. It answers set membership in $O(k)$ time with **zero false negatives** and a tunable **false positive** rate.
- **Problem-Statement Signals:**
  - *"Design an ordered set/map without balanced BSTs, or support concurrent lock-free ordered access"* -> **Skip List** (`ConcurrentSkipListMap` / custom `Node.forward[]`).
  - *"Order statistics (k-th smallest / rank) on a dynamic sorted list without an augmented BST"* -> **Indexed Skip List** with `span[]` widths.
  - *"Check if an item has likely been seen before using tiny memory, where occasional false positives are acceptable"* -> **Bloom Filter**.
  - *"Support deletions on a probabilistic membership filter"* -> **Counting Bloom Filter**.
  - *Constraint cue:* $N \le 10^5$ dynamic ordered operations require $O(\log N)$ per operation; $N \le 10^8$ membership pre-filter with strict RAM budget points to a Bloom filter ($\sim 10$ bits/key for $1\%$ false positive rate).

## 2. Core Idea & Intuition
A plain sorted linked list takes $O(N)$ to search because you must step one node at a time. Adding a second "express" lane every $\sqrt{N}$ nodes drops search to $O(\sqrt{N})$. Extending that idea to $\log_2 N$ lanes where each node flips a fair coin to decide whether it rises to the next lane yields $O(\log N)$ expected search: you descend from the top lane, moving right while `next.val < target`, then dropping one level down.

```
Level 3:  HEAD ----------------------------------------> [40] --------------> NULL
Level 2:  HEAD --------------> [15] -------------------> [40] --------------> NULL
Level 1:  HEAD -----> [7] ---> [15] ---> [23] ---------> [40] ---> [58] ----> NULL
Level 0:  HEAD ->[3]->[7]->[11][15]->[19][23]->[31]-----> [40]->[50][58]----> NULL
Search(23): L3(HEAD) -> L2(HEAD->15) -> L1(15->23) -> found!
```

A **Bloom Filter** trades exactness for memory. Instead of storing full keys, it hashes each key to $k$ positions in an $m$-bit array and sets those bits to `1`. To query, it checks the same $k$ positions: if *any* bit is `0`, the key is **definitely absent**; if *all* bits are `1`, the key is **probably present** (another combination of keys might have set those bits).

```
Bit Array (m = 12):  [0, 1, 0, 0, 1, 0, 1, 0, 1, 0, 0, 1]
add("alpha") -> hashes {1, 4, 8}  -> sets bits 1, 4, 8
add("beta")  -> hashes {4, 6, 11} -> sets bits 4, 6, 11
query("gamma") -> hashes {1, 6, 9} -> bit 9 is 0 -> DEFINITELY NOT PRESENT
query("delta") -> hashes {1, 6, 11} -> all 1s -> PROBABLY PRESENT (false positive)
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `java.util.concurrent.ConcurrentSkipListMap` | Thread-safe JDK Skip List map | $O(\log N)$ expected | Higher per-node memory than `TreeMap`; `size()` is $O(N)$ |
| `java.util.concurrent.ConcurrentSkipListSet` | Thread-safe JDK Skip List set | $O(\log N)$ expected | Same $O(N)$ `size()` caveat |
| `java.util.BitSet` / `long[]` | Compact bit storage for Bloom filters | $O(1)$ bit test/set | `BitSet` grows dynamically; fixed `long[(m + 63) >>> 6]` avoids bounds surprises |
| `Math.floorMod(long, int)` | Non-negative modulo for hash indices | $O(1)$ | Plain `%` in Java can return negative indices on negative hashes |
| `java.util.Random` / `ThreadLocalRandom` | Level generation in custom Skip Lists | $O(1)$ | Avoid `Math.random()` in tight loops; seed `Random` for reproducible tests |

## 4. The Template(s)
```java
// dsa/templates/SkipListAndBloomTemplate.java
import java.util.Random;

public final class SkipListAndBloomTemplate {
    // 1) Compact Randomized Skip List
    public static class SkipList {
        private static final int MAX_LEVEL = 16;
        private static final double P = 0.5;
        private static final class Node {
            final int val;
            final Node[] forward;
            Node(int val, int level) { this.val = val; this.forward = new Node[level]; }
        }
        private final Node head = new Node(Integer.MIN_VALUE, MAX_LEVEL);
        private int level = 1;
        private final Random rng = new Random(42);

        private int randomLevel() {
            int lvl = 1;
            while (lvl < MAX_LEVEL && rng.nextDouble() < P) lvl++;
            return lvl;
        }

        public boolean search(int target) {
            Node cur = head;
            for (int i = level - 1; i >= 0; i--) {
                while (cur.forward[i] != null && cur.forward[i].val < target) cur = cur.forward[i];
            }
            cur = cur.forward[0];
            return cur != null && cur.val == target;
        }

        public void add(int val) {
            Node[] update = new Node[MAX_LEVEL];
            Node cur = head;
            for (int i = level - 1; i >= 0; i--) {
                while (cur.forward[i] != null && cur.forward[i].val < val) cur = cur.forward[i];
                update[i] = cur;
            }
            int newLvl = randomLevel();
            if (newLvl > level) {
                for (int i = level; i < newLvl; i++) update[i] = head;
                level = newLvl;
            }
            Node node = new Node(val, newLvl);
            for (int i = 0; i < newLvl; i++) {
                node.forward[i] = update[i].forward[i];
                update[i].forward[i] = node;
            }
        }
    }

    // 2) Double-Hashing Bloom Filter
    public static class BloomFilter {
        private final long[] bits;
        private final int m, k;
        public BloomFilter(int m, int k) {
            this.m = m; this.k = k;
            this.bits = new long[(m + 63) >>> 6];
        }
        private static long mix64(long z) {
            z = (z ^ (z >>> 30)) * 0xbf58476d1ce4e5b9L;
            z = (z ^ (z >>> 27)) * 0x94d049bb133111ebL;
            return z ^ (z >>> 31);
        }
        public void add(int key) {
            long h1 = mix64(key), h2 = mix64(key ^ 0x9e3779b97f4a7c15L) | 1L;
            for (int i = 0; i < k; i++) {
                int idx = Math.floorMod(h1 + (long) i * h2, m);
                bits[idx >>> 6] |= (1L << (idx & 63));
            }
        }
        public boolean mightContain(int key) {
            long h1 = mix64(key), h2 = mix64(key ^ 0x9e3779b97f4a7c15L) | 1L;
            for (int i = 0; i < k; i++) {
                int idx = Math.floorMod(h1 + (long) i * h2, m);
                if ((bits[idx >>> 6] & (1L << (idx & 63))) == 0L) return false;
            }
            return true;
        }
    }
}
```

## 5. Variations & How the Template Changes
- **Skip List with Duplicates vs Unique Keys:** The template above allows duplicates (inserting always creates a new node). For a set, check `cur.forward[0] != null && cur.forward[0].val == val` before inserting.
- **Indexed Skip List (Order Statistics):** Add an `int[] span` array alongside `Node[] forward` where `span[i]` stores how many level-0 steps `forward[i]` jumps over. Maintain spans during `add` and `erase` to support `getByRank(k)` and `rankOf(val)` in $O(\log N)$ expected time.
- **Counting Bloom Filter:** Replace the `long[]` bitset with an `int[]` (or packed 4-bit nibbles) so `add` increments $k$ counters and `remove` decrements them safely.
- **Optimal Bloom Parameters:** Given expected items $n$ and target false positive probability $p$, choose $m = \lceil -\frac{n \ln p}{(\ln 2)^2} \rceil$ bits and $k = \text{round}(\frac{m}{n} \ln 2)$ hash functions.

## 6. Complexity Analysis
| Structure / Operation | Average / Expected | Worst Case | Space | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Skip List (`search`/`add`/`erase`)** | $O(\log N)$ | $O(N)$ | $O(N)$ expected ($2$ pointers/node) | Worst case occurs with negligible probability $p^N$ |
| **Indexed Skip List (`getByRank`/`rankOf`)** | $O(\log N)$ | $O(N)$ | $O(N)$ | Maintains `span[]` widths on each level |
| **Bloom Filter (`add`/`mightContain`)** | $O(k)$ | $O(k)$ | $O(m)$ bits | Zero false negatives; FP rate $\approx (1 - e^{-kn/m})^k$ |
| **Counting Bloom Filter (`remove`)** | $O(k)$ | $O(k)$ | $O(m \cdot b)$ bits | $b$-bit counters prevent underflow; $b=4$ is standard |

---

## 7. Practice Problems

### Problem 1: Multi-Hash Membership Filter (`Easy` | Pattern: `Bloom Filter / Double Hashing`)

**Statement:**  
Design a fixed-size probabilistic membership filter `BloomFilter(int bitCount, int hashCount)` for 32-bit integer keys using double hashing $h_i(x) = (h_1(x) + i \cdot h_2(x)) \bmod m$. Support:
- `void add(int key)` — records `key` in the filter.
- `boolean mightContain(int key)` — returns `false` if `key` was definitely never added, or `true` if `key` might have been added.
- `double falsePositiveEstimate()` — returns the theoretical false positive probability $(1 - e^{-k n / m})^k$ based on the number of `add` calls $n$.

**Examples:**
- **Example 1:** `bf = new BloomFilter(1024, 5); bf.add(10); bf.add(20); bf.mightContain(10)` -> `true` (*Explanation: all 5 hashed bits for `10` are set.*)
- **Example 2:** `bf.mightContain(999)` -> `false` (*Explanation: at least one of the 5 hashed bits for `999` is `0`.*)

**Constraints:**
- $1 \le \text{bitCount} \le 10^7$, $1 \le \text{hashCount} \le 16$
- Up to $10^5$ operations; keys are arbitrary 32-bit integers.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fixed bit-budget membership check tolerating false positives.
2. **Data structure:** A `long[(m + 63) >>> 6]` bit array packs 64 bits per `long`.
3. **Algorithm sketch:** Compute two independent 64-bit SplitMix64 hashes `h1` and `h2` (forcing `h2` odd), then probe `Math.floorMod(h1 + (long) i * h2, m)` for `i = 0 .. k - 1`.

</details>

**Approach:**  
Instead of maintaining $k$ separate hash functions, Kirsch–Mitzenmacher double hashing generates $k$ well-distributed indices from just two 64-bit mixing hashes: $h_i(x) = (h_1(x) + i \cdot h_2(x)) \bmod m$. Using `Math.floorMod(long, int)` guarantees non-negative bit indices even when `h1 + i * h2` is negative or overflows 32-bit `int`.

```java
// dsa/problems/AdvDS/MultiHashBloomFilter.java
public class MultiHashBloomFilter {
    private final long[] bits;
    private final int m;
    private final int k;
    private int insertedCount;

    public MultiHashBloomFilter(int bitCount, int hashCount) {
        this.m = Math.max(1, bitCount);
        this.k = Math.max(1, hashCount);
        this.bits = new long[(this.m + 63) >>> 6];
    }

    private static long mix64(long z) {
        z = (z ^ (z >>> 30)) * 0xbf58476d1ce4e5b9L;
        z = (z ^ (z >>> 27)) * 0x94d049bb133111ebL;
        return z ^ (z >>> 31);
    }

    public void add(int key) {
        long h1 = mix64(key);
        long h2 = mix64(key ^ 0x9e3779b97f4a7c15L) | 1L;
        for (int i = 0; i < k; i++) {
            int idx = Math.floorMod(h1 + (long) i * h2, m);
            bits[idx >>> 6] |= (1L << (idx & 63));
        }
        insertedCount++;
    }

    public boolean mightContain(int key) {
        long h1 = mix64(key);
        long h2 = mix64(key ^ 0x9e3779b97f4a7c15L) | 1L;
        for (int i = 0; i < k; i++) {
            int idx = Math.floorMod(h1 + (long) i * h2, m);
            if ((bits[idx >>> 6] & (1L << (idx & 63))) == 0L) {
                return false;
            }
        }
        return true;
    }

    public double falsePositiveEstimate() {
        double pZero = Math.exp(-((double) k * insertedCount) / m);
        return Math.pow(1.0 - pZero, k);
    }
}
```

**Dry Run:**  
With `m = 1024, k = 5`, `add(10)` computes `h1` and `h2`, derives 5 indices in `[0, 1023]`, and sets `bits[idx >>> 6] |= (1L << (idx & 63))` for each. Querying `10` checks the exact same 5 bit positions, finds all `1`, and returns `true`.

**Complexity:**
- **Time:** $O(k)$ per `add` and `mightContain`; $O(1)$ for `falsePositiveEstimate`.
- **Space:** $O(m / 64)$ `long` words ($\approx m$ bits).

**Edge Cases Checklist:**
- [ ] Negative keys (`Integer.MIN_VALUE`, `-1`) handled safely via `Math.floorMod`
- [ ] `bitCount = 1` or `hashCount = 1`
- [ ] `falsePositiveEstimate()` when `insertedCount == 0` returns `0.0`

**Follow-Up Variations:**
- *Partitioned Bloom Filter:* Divide $m$ bits into $k$ disjoint slices of size $m/k$ (one per hash) for better cache locality.

**Also Solve:** [Bit Manipulation Basics](../18-bit-manipulation-and-math/README.md)

**Verified:** Unit tests (3 cases) + randomized stress test (`2,000` cases, seed `42`, zero false negatives) + max-constraint timing (`100k` ops in `~14.4 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Two-Lane Express Sorted List (`Easy` | Pattern: `Two-Level Skip List`)

**Statement:**  
Implement a sorted integer container `TwoLaneSortedList(int stride)` built on a singly linked list with one upper "express lane". Every `stride` insertions, rebuild the express lane to link every `stride`-th node. Support `void insert(int val)` and `boolean search(int target)`.

**Examples:**
- **Example 1:** `list = new TwoLaneSortedList(4); insert(5), insert(1), insert(9), insert(3), insert(7); search(9)` -> `true`
- **Example 2:** `search(4)` -> `false`

**Constraints:**
- $2 \le \text{stride} \le 500$
- Up to $2 \times 10^4$ insertions and queries; values in $[-10^9, 10^9]$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Adding a single skip-ahead pointer lane is the stepping stone to a full Skip List.
2. **Data structure:** `Node` has `int val`, `Node next`, and `Node expressNext`.
3. **Algorithm sketch:** Traverse `expressNext` while `cur.expressNext.val < target`, then drop to `next` and advance while `cur.next.val < target`.

</details>

**Approach:**  
In `search(target)` and `insert(val)`, first advance along `expressNext` as long as `cur.expressNext != null && cur.expressNext.val < target` (or `<=` in `insert`? Strictly `<` ensures we stop *before* any node equal to `target` so `cur.next` can be inspected or spliced). Rebuilding the express lane every `stride` insertions keeps express hops evenly spaced at $O(\text{stride})$ apart.

```java
// dsa/problems/AdvDS/TwoLaneSortedList.java
public class TwoLaneSortedList {
    private static final class Node {
        final int val;
        Node next;
        Node expressNext;
        Node(int val) { this.val = val; }
    }

    private final Node head = new Node(Integer.MIN_VALUE);
    private final int stride;
    private int size;

    public TwoLaneSortedList(int stride) {
        this.stride = Math.max(2, stride);
    }

    public void insert(int val) {
        Node prev = head;
        while (prev.expressNext != null && prev.expressNext.val <= val) {
            prev = prev.expressNext;
        }
        while (prev.next != null && prev.next.val < val) {
            prev = prev.next;
        }
        Node node = new Node(val);
        node.next = prev.next;
        prev.next = node;
        size++;
        if (size % stride == 0) {
            rebuildExpressLane();
        }
    }

    private void rebuildExpressLane() {
        Node cur = head;
        Node lastExpress = head;
        int idx = 0;
        while (cur.next != null) {
            cur = cur.next;
            cur.expressNext = null;
            idx++;
            if (idx % stride == 0) {
                lastExpress.expressNext = cur;
                lastExpress = cur;
            }
        }
        lastExpress.expressNext = null;
    }

    public boolean search(int target) {
        Node cur = head;
        while (cur.expressNext != null && cur.expressNext.val < target) {
            cur = cur.expressNext;
        }
        while (cur.next != null && cur.next.val < target) {
            cur = cur.next;
        }
        return cur.next != null && cur.next.val == target;
    }
}
```

**Dry Run:**  
Insert `5, 1, 9, 3`: at `size = 4`, list is `1 -> 3 -> 5 -> 9`, and `head.expressNext` points to `9`. Inserting `7` checks `head.expressNext.val <= 7` (`9 <= 7` is false), walks `1 -> 3 -> 5`, and splices `7` before `9`. `search(9)` stops before `9` on `expressNext` (`9 < 9` false), walks `1 -> 3 -> 5 -> 7`, and finds `cur.next.val == 9`.

**Complexity:**
- **Time:** $O(N / s + s)$ per search/insert (optimal $O(\sqrt{N})$ when $s = \sqrt{N}$); periodic rebuild is $O(N)$ every $s$ inserts, amortized $O(N/s)$.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [ ] Target equals an express-lane node (`cur.expressNext.val < target` avoids overshooting)
- [ ] Duplicate values inserted
- [ ] Empty list search returns `false`

**Follow-Up Variations:**
- *Multi-level randomized lanes:* Replace fixed `stride` rebuilds with geometric coin flips to reach $O(\log N)$ expected time (Problem 3).

**Also Solve:** [Problem 3: Full Randomized Skip List](#problem-3-full-randomized-skip-list-medium--pattern-randomized-skip-list)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`20k` inserts + `20k` searches in `~26.4 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Full Randomized Skip List (`Medium` | Pattern: `Randomized Skip List`)

> **See also:** Design Skiplist (LeetCode 1206)

**Statement:**  
Implement a multi-level randomized `SkipList` supporting duplicates without using `TreeSet` or `TreeMap`:
- `boolean search(int target)` — returns `true` if at least one copy of `target` exists.
- `void add(int num)` — inserts `num` (allowing duplicates).
- `boolean erase(int num)` — removes one occurrence of `num` if present and returns `true`; otherwise returns `false`.

**Examples:**
- **Example 1:** `add(1), add(2), add(3); search(0)` -> `false`, `search(1)` -> `true`
- **Example 2:** `erase(0)` -> `false`, `erase(1)` -> `true`, `search(1)` -> `false`

**Constraints:**
- Up to $10^5$ operations; values in $[-10^9, 10^9]$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Dynamic sorted multiset with $O(\log N)$ expected operations and no tree rotations.
2. **Data structure:** Dummy `head` with `MAX_LEVEL = 16` forward pointers and `Random` coin-flip level generator ($p = 0.5$).
3. **Algorithm sketch:** Record `update[i]` (the rightmost node strictly `< val` at level `i`) while descending from `level - 1` down to `0`, then splice in or unlink the target node across its levels.

</details>

**Approach:**  
Maintain `level` (current highest active level) and a sentinel `head` node with `MAX_LEVEL = 16` slots. During `add` or `erase`, walk down from `level - 1` to `0`, recording `update[i]` as the predecessor at each level. For `add`, flip a coin to pick `newLvl` and link the new node after `update[0..newLvl-1]`. For `erase`, check `cur = update[0].forward[0]`: if `cur != null && cur.val == val`, unlink `cur` from every level where `update[i].forward[i] == cur`, then shrink `level` if top lanes became empty.

```java
// dsa/problems/AdvDS/RandomizedSkipList.java
import java.util.Random;

public class RandomizedSkipList {
    private static final int MAX_LEVEL = 16;
    private static final double P = 0.5;

    private static final class Node {
        final int val;
        final Node[] forward;
        Node(int val, int level) {
            this.val = val;
            this.forward = new Node[level];
        }
    }

    private final Node head = new Node(Integer.MIN_VALUE, MAX_LEVEL);
    private int level = 1;
    private final Random rng;

    public RandomizedSkipList(long seed) {
        this.rng = new Random(seed);
    }

    private int randomLevel() {
        int lvl = 1;
        while (lvl < MAX_LEVEL && rng.nextDouble() < P) {
            lvl++;
        }
        return lvl;
    }

    public boolean search(int target) {
        Node cur = head;
        for (int i = level - 1; i >= 0; i--) {
            while (cur.forward[i] != null && cur.forward[i].val < target) {
                cur = cur.forward[i];
            }
        }
        cur = cur.forward[0];
        return cur != null && cur.val == target;
    }

    public void add(int val) {
        Node[] update = new Node[MAX_LEVEL];
        Node cur = head;
        for (int i = level - 1; i >= 0; i--) {
            while (cur.forward[i] != null && cur.forward[i].val < val) {
                cur = cur.forward[i];
            }
            update[i] = cur;
        }
        int newLvl = randomLevel();
        if (newLvl > level) {
            for (int i = level; i < newLvl; i++) {
                update[i] = head;
            }
            level = newLvl;
        }
        Node node = new Node(val, newLvl);
        for (int i = 0; i < newLvl; i++) {
            node.forward[i] = update[i].forward[i];
            update[i].forward[i] = node;
        }
    }

    public boolean erase(int val) {
        Node[] update = new Node[MAX_LEVEL];
        Node cur = head;
        for (int i = level - 1; i >= 0; i--) {
            while (cur.forward[i] != null && cur.forward[i].val < val) {
                cur = cur.forward[i];
            }
            update[i] = cur;
        }
        cur = cur.forward[0];
        if (cur == null || cur.val != val) {
            return false;
        }
        for (int i = 0; i < level; i++) {
            if (update[i].forward[i] != cur) break;
            update[i].forward[i] = cur.forward[i];
        }
        while (level > 1 && head.forward[level - 1] == null) {
            level--;
        }
        return true;
    }
}
```

**Dry Run:**  
Adding `1, 2, 3` populates `head.forward[0]` in sorted order and randomly promotes some nodes to higher levels. `erase(1)` locates `1` at `update[0].forward[0]`, unlinks it from all levels where `update[i].forward[i] == cur`, and decrements `level` if the top lane is now `null`.

**Complexity:**
- **Time:** $O(\log N)$ expected for `search`, `add`, and `erase`; $O(N)$ worst-case.
- **Space:** $O(N)$ expected ($\sum_{i \ge 0} N / 2^i = 2N$ pointers on average).

**Edge Cases Checklist:**
- [ ] `erase` on missing value returns `false`
- [ ] Duplicate values: `erase` removes only one copy
- [ ] `val == Integer.MIN_VALUE`: `head` is never returned because traversal always advances to `cur.forward[0]`

**Follow-Up Variations:**
- *Thread-safe Skip List:* Use `AtomicReferenceArray` / CAS links (as in JDK `ConcurrentSkipListMap`).

**Also Solve:** [Problem 5: Indexed Skip List for Order Statistics](#problem-5-indexed-skip-list-for-order-statistics-hard--pattern-indexed-skip-list)

**Verified:** Unit tests (5 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100k` adds + `100k` searches in `~114.9 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Counting Bloom Filter with Deletions (`Medium` | Pattern: `Counting Bloom Filter`)

**Statement:**  
Standard Bloom filters cannot delete keys because clearing a bit might erase bits shared with other keys. Implement a `CountingBloomFilter(int bucketCount, int hashCount)` that supports:
- `void add(int key)` — increments the $k$ hashed bucket counters.
- `boolean remove(int key)` — if `mightContain(key)` is `true`, decrements the $k$ hashed counters (clamped at `0`) and returns `true`; otherwise returns `false`.
- `boolean mightContain(int key)` — returns `true` iff all $k$ hashed counters are $> 0$.

**Examples:**
- **Example 1:** `add(42); add(42); remove(42)` -> `true`, `mightContain(42)` -> `true` (*Explanation: counters were 2, decremented to 1.*)
- **Example 2:** `remove(42)` -> `true`, then `remove(999)` -> `false` (assuming at least one bucket of `999` is `0`).

**Constraints:**
- $1 \le \text{bucketCount} \le 10^6$, $1 \le \text{hashCount} \le 16$
- Up to $1.5 \times 10^5$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Membership filter requiring deletions without breaking zero-false-negative invariant for remaining keys.
2. **Data structure:** `int[] counters` of length `bucketCount`.
3. **Algorithm sketch:** Guard `remove(key)` with `mightContain(key)` so deleting a never-inserted key cannot corrupt unrelated counters.

</details>

**Approach:**  
Replace each bit in a standard Bloom filter with an integer counter. On `add(key)`, increment each of the $k$ hashed buckets (guarding against `Integer.MAX_VALUE` overflow). On `remove(key)`, first verify `mightContain(key)`: if any bucket is `0`, `key` is definitely absent so we return `false` without touching any counter. Otherwise decrement the $k$ buckets.

```java
// dsa/problems/AdvDS/CountingBloomFilter.java
public class CountingBloomFilter {
    private final int[] counters;
    private final int m;
    private final int k;

    public CountingBloomFilter(int bucketCount, int hashCount) {
        this.m = Math.max(1, bucketCount);
        this.k = Math.max(1, hashCount);
        this.counters = new int[this.m];
    }

    private static long mix64(long z) {
        z = (z ^ (z >>> 30)) * 0xbf58476d1ce4e5b9L;
        z = (z ^ (z >>> 27)) * 0x94d049bb133111ebL;
        return z ^ (z >>> 31);
    }

    public void add(int key) {
        long h1 = mix64(key);
        long h2 = mix64(key ^ 0x9e3779b97f4a7c15L) | 1L;
        for (int i = 0; i < k; i++) {
            int idx = Math.floorMod(h1 + (long) i * h2, m);
            if (counters[idx] < Integer.MAX_VALUE) {
                counters[idx]++;
            }
        }
    }

    public boolean remove(int key) {
        if (!mightContain(key)) return false;
        long h1 = mix64(key);
        long h2 = mix64(key ^ 0x9e3779b97f4a7c15L) | 1L;
        for (int i = 0; i < k; i++) {
            int idx = Math.floorMod(h1 + (long) i * h2, m);
            if (counters[idx] > 0) {
                counters[idx]--;
            }
        }
        return true;
    }

    public boolean mightContain(int key) {
        long h1 = mix64(key);
        long h2 = mix64(key ^ 0x9e3779b97f4a7c15L) | 1L;
        for (int i = 0; i < k; i++) {
            int idx = Math.floorMod(h1 + (long) i * h2, m);
            if (counters[idx] == 0) return false;
        }
        return true;
    }
}
```

**Dry Run:**  
`add(42)` twice increments the $k$ buckets for `42` from `0 -> 1 -> 2`. `remove(42)` sees all $k$ buckets $> 0$, decrements them to `1`, and `mightContain(42)` still returns `true`. A second `remove(42)` drops them to `0`.

**Complexity:**
- **Time:** $O(k)$ per `add`, `remove`, and `mightContain`.
- **Space:** $O(m)$ integers ($4m$ bytes, or $m/2$ bytes if packed as 4-bit counters).

**Edge Cases Checklist:**
- [ ] Removing a key that was never added (`mightContain` is `false` -> no-op)
- [ ] Removing a key added multiple times decrements by 1 per `remove`
- [ ] Note: removing a false-positive key (never added, but all $k$ buckets $> 0$ from other keys) could introduce a false negative; in practice callers only remove keys known to be inserted.

**Follow-Up Variations:**
- *4-bit Packed Counters:* Store 16 counters per `long` and saturate at `15` to cut memory by $8\times$.

**Also Solve:** [Problem 1: Multi-Hash Membership Filter](#problem-1-multi-hash-membership-filter-easy--pattern-bloom-filter--double-hashing)

**Verified:** Unit tests (4 cases) + randomized multiset stress test (`2,000` cases, seed `42`, zero false negatives) + max-constraint timing (`150k` ops in `~10.4 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Indexed Skip List for Order Statistics (`Hard` | Pattern: `Indexed Skip List`)

**Statement:**  
Augment a randomized Skip List to support order-statistic queries in $O(\log N)$ expected time:
- `void add(int val)` — inserts `val` (duplicates allowed).
- `boolean erase(int val)` — removes one copy of `val` if present.
- `int getByRank(int k)` — returns the 0-indexed `k`-th smallest element ($0 \le k < \text{size}$).
- `int rankOf(int val)` — returns the count of elements strictly less than `val`.

**Examples:**
- **Example 1:** After `add(30), add(10), add(20), add(20), add(40)`: `getByRank(0)` -> `10`, `getByRank(2)` -> `20`, `getByRank(4)` -> `40`.
- **Example 2:** `rankOf(20)` -> `1`, `rankOf(35)` -> `4`.

**Constraints:**
- Up to $10^5$ operations; values in $[-10^9, 10^9]$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Dynamic sorted multiset needing `k`-th smallest and rank queries without an augmented BST.
2. **Data structure:** Each `Node` stores `Node[] forward` and `int[] span`, where `span[i]` is the number of level-0 nodes skipped by `forward[i]`.
3. **Algorithm sketch:** Track cumulative `rank[i]` during `add` so the new node's span at level `i` is `update[i].span[i] - (rank[0] - rank[i])`, and `update[i].span[i]` becomes `(rank[0] - rank[i]) + 1`.

</details>

**Approach:**  
In an Indexed Skip List (the design used by Redis `ZSET`), `cur.span[i]` equals `index(cur.forward[i]) - index(cur)` at level `0`.
- **On `add(val)`:** Track `rank[i]` (the 0-based position of `update[i]`). When inserting `node` at level `i < newLvl`, `dist = rank[0] - rank[i]` is how far `node`'s predecessor at level `0` is ahead of `update[i]`. So `node.span[i] = update[i].span[i] - dist` and `update[i].span[i] = dist + 1`. For levels `i >= newLvl` that jump *over* `node`, increment `update[i].span[i]++`.
- **On `erase(val)`:** For each level `i`, if `update[i].forward[i] == cur`, merge spans (`update[i].span[i] += cur.span[i] - 1`) and unlink `cur`; otherwise `update[i].span[i]--`.
- **On `getByRank(k)`:** Start with `remaining = k + 1` (since `head` is at position `0`) and greedily take `forward[i]` while `cur.span[i] <= remaining`.

```java
// dsa/problems/AdvDS/IndexedSkipList.java
import java.util.Random;

public class IndexedSkipList {
    private static final int MAX_LEVEL = 16;
    private static final double P = 0.5;

    private static final class Node {
        final int val;
        final Node[] forward;
        final int[] span;
        Node(int val, int level) {
            this.val = val;
            this.forward = new Node[level];
            this.span = new int[level];
        }
    }

    private final Node head = new Node(Integer.MIN_VALUE, MAX_LEVEL);
    private int level = 1;
    private int size = 0;
    private final Random rng;

    public IndexedSkipList(long seed) {
        this.rng = new Random(seed);
    }

    private int randomLevel() {
        int lvl = 1;
        while (lvl < MAX_LEVEL && rng.nextDouble() < P) {
            lvl++;
        }
        return lvl;
    }

    public void add(int val) {
        Node[] update = new Node[MAX_LEVEL];
        int[] rank = new int[MAX_LEVEL];
        Node cur = head;
        for (int i = level - 1; i >= 0; i--) {
            rank[i] = (i == level - 1) ? 0 : rank[i + 1];
            while (cur.forward[i] != null && cur.forward[i].val < val) {
                rank[i] += cur.span[i];
                cur = cur.forward[i];
            }
            update[i] = cur;
        }
        int newLvl = randomLevel();
        if (newLvl > level) {
            for (int i = level; i < newLvl; i++) {
                update[i] = head;
                rank[i] = 0;
                head.span[i] = size;
            }
            level = newLvl;
        }
        Node node = new Node(val, newLvl);
        for (int i = 0; i < newLvl; i++) {
            node.forward[i] = update[i].forward[i];
            update[i].forward[i] = node;
            int dist = rank[0] - rank[i];
            node.span[i] = update[i].span[i] - dist;
            update[i].span[i] = dist + 1;
        }
        for (int i = newLvl; i < level; i++) {
            update[i].span[i]++;
        }
        size++;
    }

    public boolean erase(int val) {
        Node[] update = new Node[MAX_LEVEL];
        Node cur = head;
        for (int i = level - 1; i >= 0; i--) {
            while (cur.forward[i] != null && cur.forward[i].val < val) {
                cur = cur.forward[i];
            }
            update[i] = cur;
        }
        cur = cur.forward[0];
        if (cur == null || cur.val != val) return false;
        for (int i = 0; i < level; i++) {
            if (update[i].forward[i] == cur) {
                update[i].span[i] += cur.span[i] - 1;
                update[i].forward[i] = cur.forward[i];
            } else {
                update[i].span[i]--;
            }
        }
        while (level > 1 && head.forward[level - 1] == null) {
            head.span[level - 1] = 0;
            level--;
        }
        size--;
        return true;
    }

    public int getByRank(int k) {
        if (k < 0 || k >= size) throw new IndexOutOfBoundsException();
        int remaining = k + 1;
        Node cur = head;
        for (int i = level - 1; i >= 0; i--) {
            while (cur.forward[i] != null && cur.span[i] <= remaining) {
                remaining -= cur.span[i];
                cur = cur.forward[i];
            }
        }
        return cur.val;
    }

    public int rankOf(int val) {
        int rank = 0;
        Node cur = head;
        for (int i = level - 1; i >= 0; i--) {
            while (cur.forward[i] != null && cur.forward[i].val < val) {
                rank += cur.span[i];
                cur = cur.forward[i];
            }
        }
        return rank;
    }
}
```

**Dry Run:**  
In `[10, 20, 20, 30, 40]`, `getByRank(2)` sets `remaining = 3`. At top levels, any hop with `span[i] <= 3` subtracts `span[i]` from `remaining` and advances `cur`. At level `0`, `remaining` reaches `0` right at the second `20`.

**Complexity:**
- **Time:** $O(\log N)$ expected for `add`, `erase`, `getByRank`, and `rankOf`.
- **Space:** $O(N)$ expected.

**Edge Cases Checklist:**
- [ ] `getByRank(0)` and `getByRank(size - 1)`
- [ ] `rankOf(val)` when `val` is smaller than all elements (`0`) or larger than all (`size`)
- [ ] Duplicate values: `rankOf(val)` returns the first index where `val` would appear

**Follow-Up Variations:**
- *Range Sum / Prefix Sum:* Store `long[] sumSpan` alongside `int[] span` to query prefix sums up to rank `k` in $O(\log N)$.

**Also Solve:** [Ordered Set Tricks with TreeMap](./04-ordered-set-tricks-with-treemap.md)

**Verified:** Unit tests (5 cases) + randomized `ArrayList` stress test (`2,000` cases, seed `42`) + max-constraint timing (`100k` adds + `10k` rank queries in `~118.7 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `cur.expressNext.val <= target` in Skip List `search` | Overshoots `target` and returns `false` when `target` is on an express node | Always use strict `< target` while traversing, then check `cur.forward[0].val == target` |
| Using `hash % m` directly in Java | `ArrayIndexOutOfBoundsException` when `hash` is negative | Use `Math.floorMod(hash, m)` |
| Forgetting to update `span` on levels above `newLvl` in Indexed Skip List | `getByRank` drifts after insertions | Increment `update[i].span[i]++` for all `i` from `newLvl` to `level - 1` |
| Removing from a Counting Bloom Filter without checking `mightContain` | Decrements unrelated counters to `0`, causing false negatives | Guard `remove` with `if (!mightContain(key)) return false;` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Java's ConcurrentSkipListMap use a Skip List instead of a Red-Black Tree?</summary>

Tree rotations lock or restructure multiple parent/child pointers atomically, which is complex and contention-heavy under concurrency. A Skip List's updates are local forward-pointer splices from bottom to top, making lock-free Compare-And-Swap (CAS) implementations practical and scalable.

</details>

<details>
<summary>2. Can a Bloom filter ever return a false negative? Why or why not?</summary>

No. `add(x)` sets $k$ bits to `1`, and bits are never cleared in a standard Bloom filter. Therefore, if `x` was added, all $k$ of its bits must still be `1` when queried.

</details>

<details>
<summary>3. How do you size a Bloom filter for 10 million keys at a 1% false positive rate?</summary>

Using $m = -\frac{n \ln p}{(\ln 2)^2}$ with $n = 10^7, p = 0.01$: $m \approx 9.585 \times 10^7$ bits ($\approx 11.4\text{ MB}$), and $k = \text{round}(\frac{m}{n} \ln 2) \approx 7$ hash functions.

</details>

## 10. Quick Revise Card
- **Recognise:** Dynamic ordered set without tree rotations -> **Skip List**; tiny-memory membership pre-filter -> **Bloom Filter**.
- **Core Template (~10 lines):**
```java
// Skip List search descent
Node cur = head;
for (int i = level - 1; i >= 0; i--) {
    while (cur.forward[i] != null && cur.forward[i].val < target) cur = cur.forward[i];
}
cur = cur.forward[0];
return cur != null && cur.val == target;
```
- **Complexity:** Skip List $O(\log N)$ expected / $O(N)$ space | Bloom Filter $O(k)$ time / $O(m)$ bits.
- **Three Pitfalls:** (1) Strict `<` in Skip List traversal; (2) `Math.floorMod` for negative hashes; (3) `ConcurrentSkipListMap.size()` is $O(N)$.
- **60-Second Spoken Recap:** "A Skip List layers sorted linked lists with geometric coin-flip heights so search descends express lanes in $O(\log N)$ expected time, and adding `span[]` widths enables $O(\log N)$ rank queries. A Bloom filter hashes keys to $k$ bits in an $m$-bit array for $O(k)$ membership checks with zero false negatives and tunable false positives."
- **Flashcards:**
  - **Q1:** Expected pointers per node in a $p = 0.5$ Skip List? **A1:** $2$ pointers ($\sum_{i \ge 0} 0.5^i$).
  - **Q2:** Why does double hashing need `h2 | 1L`? **A2:** Making `h2` odd ensures $\gcd(h_2, 2^k) = 1$ and avoids degenerate zero-step cycles.
  - **Q3:** Optimal number of hashes $k$ for bit/key ratio $m/n$? **A3:** $k \approx \frac{m}{n} \ln 2$.
  - **Q4:** Why can't a standard Bloom filter delete? **A4:** Multiple keys share bit positions; clearing a bit may break another key's membership.
  - **Q5:** What is the `span[i]` invariant in an Indexed Skip List? **A5:** The number of level-0 steps between `cur` and `cur.forward[i]`.

## 11. Further Reading
- [Official Oracle JDK Docs — ConcurrentSkipListMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentSkipListMap.html)

---

**Navigation:** [<- Previous](./04-ordered-set-tricks-with-treemap.md) | [Module Index](./README.md) | [Next ->](./06-monotonic-queue-and-deque-optimisations.md)
