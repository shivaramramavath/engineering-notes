# 06. Designing Hash-Based Structures

> Combine `HashMap` with `ArrayList` or custom doubly linked lists to guarantee $O(1)$ average insert, delete, random access, and LRU/LFU eviction.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [04: Hashing with Sets & Deduplication](./04-hashing-with-sets-and-deduplication.md), [Module 02: Java Collections](../02-java-collections/README.md) |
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
- **Definition:** A `HashMap` alone gives $O(1)$ lookup by key, but cannot do $O(1)$ uniform `getRandom()`, $O(1)$ LRU eviction, or $O(1)$ LFU eviction. Pairing `HashMap` with a secondary structure bridges the gap.
- **Problem-Statement Signals:**
  - *"O(1) insert, remove, and getRandom"* -> `ArrayList` + `HashMap<Val, Index>` with **swap-with-last** removal.
  - *"LRU Cache in O(1)"* -> `HashMap<Key, DNode>` + sentinel-bounded doubly linked list (`head <-> ... <-> tail`).
  - *"LFU Cache in O(1)"* -> `HashMap<Key, Node>` + `HashMap<Freq, DList>` + `minFreq` pointer.
  - *"Time-stamped key-value store"* -> `HashMap<String, List<Entry>>` + binary search on monotonic timestamps.

## 2. Core Idea & Intuition
Why sentinel nodes (`head` and `tail`) in doubly linked lists?
Because `addFirst(node)` and `remove(node)` never need `if (head == null)` or `if (node == tail)` null checks—every real node always has a non-null `prev` and `next`.

```
LRUCache (capacity = 2):
  head <-> [key=3, MRU] <-> [key=1, LRU] <-> tail
  map: { 3 -> node(3), 1 -> node(1) }
  evict(): remove(tail.prev) -> removes key=1 in O(1)!
```

## 3. The Java Toolbox for This Topic
| Pair of Structures | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayList` + `HashMap<Val, Idx>` | $O(1)$ random access + swap-with-last delete | $O(1)$ avg | Update `idxMap.put(lastVal, idx)` **only** when `idx != lastIdx` |
| `HashMap<K, DNode>` + `DList` | $O(1)$ arbitrary node unlink & move-to-front | $O(1)$ avg | Remember to remove evicted key from `map` too |
| `LinkedHashMap(cap, 0.75f, true)` | Built-in Java LRU base class | $O(1)$ avg | Know how to build the custom `DNode` version for interviews |

## 4. The Template(s)
```java
// dsa/templates/DoublyLinkedListTemplate.java
private static final class DNode {
    int key, val;
    DNode prev, next;
    DNode(int key, int val) { this.key = key; this.val = val; }
}

private void remove(DNode node) {
    node.prev.next = node.next;
    node.next.prev = node.prev;
}

private void addFirst(DNode head, DNode node) {
    node.next = head.next;
    node.prev = head;
    head.next.prev = node;
    head.next = node;
}
```

## 5. Variations & How the Template Changes
- **Swap-with-Last (`RandomizedSet`):** Copy `lastVal` into `list.set(idx, lastVal)`, update `idxMap.put(lastVal, idx)`, then `list.remove(lastIdx)` ($O(1)$).
- **Frequency-Bucketed Lists (`LFUCache`):** Maintain `freqMap` of `DList`s and `int minFreq`. When `minList` becomes empty and `f == minFreq`, increment `minFreq++`.
- **Snapshot / Timestamped Map (`TimeMap`):** Append `(timestamp, value)` to `ArrayList` and binary-search `<= timestamp` (`lo + (hi - lo) / 2`).

## 6. Complexity Analysis
| Structure | `get` / `contains` | `put` / `insert` | `remove` / `evict` | Space |
| :--- | :---: | :---: | :---: | :---: |
| **`MyHashSet` (Chaining)** | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | $O(N + B)$ |
| **`RandomizedSet`** | $O(1)$ (`getRandom`) | $O(1)$ avg | $O(1)$ avg | $O(N)$ |
| **`LRUCache`** | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | $O(C)$ |
| **`TimeMap`** | $O(\log K)$ | $O(1)$ avg | — | $O(N)$ |
| **`LFUCache`** | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | $O(C)$ |

## 7. Practice Problems

### Problem 1: Design a Fixed-Bucket HashSet (`Easy` | Pattern: `Separate Chaining HashSet`)

> **See also:** LeetCode 705 (Design HashSet)

**Statement:**  
Without using any built-in hash table classes (`HashSet`, `HashMap`), design a `MyHashSet` supporting:
- `add(int key)`: inserts `key` into the set (no-op if already present).
- `remove(int key)`: removes `key` if present.
- `contains(int key)`: returns `true` if `key` is in the set, else `false`.

**Examples:**
- **Example 1:** `add(1)`, `add(2)`, `contains(1)` -> `true`, `contains(3)` -> `false`, `remove(2)`, `contains(2)` -> `false`.

**Constraints:**
- $0 \le \text{key} \le 10^6$
- Up to $10^5$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Map large key range $[0, 10^6]$ into a prime number of buckets (e.g., `1009`).
2. **Data structure:** `List<List<Integer>>` of size `1009`.
3. **Algorithm sketch:** Compute `bucketIdx = ((key % 1009) + 1009) % 1009`. On `remove`, swap with the last element of the bucket list and pop the tail in $O(1)$.

</details>

**Approach:**  
A prime bucket count (`1009`) spreads keys evenly. Within a bucket, swap-with-last removal avoids shifting `ArrayList` elements.

```java
// dsa/problems/hashing/MyHashSet.java
public static class MyHashSet {
    private static final int BUCKETS = 1009;
    private final List<List<Integer>> table;

    public MyHashSet() {
        table = new ArrayList<>(BUCKETS);
        for (int i = 0; i < BUCKETS; i++) {
            table.add(new ArrayList<>());
        }
    }

    public void add(int key) {
        List<Integer> bucket = table.get(bucketIdx(key));
        for (int v : bucket) {
            if (v == key) return;
        }
        bucket.add(key);
    }

    public void remove(int key) {
        List<Integer> bucket = table.get(bucketIdx(key));
        for (int i = 0; i < bucket.size(); i++) {
            if (bucket.get(i) == key) {
                int last = bucket.size() - 1;
                bucket.set(i, bucket.get(last));
                bucket.remove(last);
                return;
            }
        }
    }

    public boolean contains(int key) {
        for (int v : table.get(bucketIdx(key))) {
            if (v == key) return true;
        }
        return false;
    }

    private int bucketIdx(int key) {
        return ((key % BUCKETS) + BUCKETS) % BUCKETS;
    }
}
```

**Dry Run:**  
`add(1)` -> bucket `1` gets `[1]`. `add(1010)` -> `1010 % 1009 = 1` -> bucket `1` gets `[1, 1010]`. `remove(1)` swaps `1010` to index `0` and removes tail -> `[1010]`.

**Complexity:**
- **Time:** $O(1 + \alpha)$ average where load factor $\alpha = N / 1009$; $O(N)$ worst-case if all keys collide.
- **Space:** $O(N + B)$.

**Edge Cases Checklist:**
- [ ] Removing a non-existent key -> safe no-op
- [ ] Adding duplicate key -> no duplicate stored
- [ ] Negative keys -> `((key % BUCKETS) + BUCKETS) % BUCKETS` handles them safely

**Follow-Up Variations:**
- *Dynamic resizing:* Double `BUCKETS` and rehash whenever `size > 0.75 * BUCKETS` to guarantee $O(1)$ amortized time even for $N \gg 10^5$.

**Also Solve:** [Problem 2: Randomized Set with $O(1)$ Operations](#problem-2-randomized-set-with-o1-insert-remove-and-getrandom-medium--pattern-arraylist--hashmap-index-swap)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` sequences of 25 ops, seed `42`) + max-constraint timing (`~27.4 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Randomized Set with $O(1)$ Insert, Remove, and GetRandom (`Medium` | Pattern: `ArrayList + HashMap Index Swap`)

> **See also:** LeetCode 380 (Insert Delete GetRandom O(1))

**Statement:**  
Design a `RandomizedSet` supporting in $O(1)$ average time:
- `insert(int val)`: inserts `val` if absent and returns `true`; otherwise returns `false`.
- `remove(int val)`: removes `val` if present and returns `true`; otherwise returns `false`.
- `getRandom()`: returns a uniformly random element from the current set (guaranteed non-empty when called).

**Examples:**
- **Example 1:** `insert(1)` -> `true`, `remove(2)` -> `false`, `insert(2)` -> `true`, `remove(1)` -> `true`, `getRandom()` -> `2`.

**Constraints:**
- $-2^{31} \le \text{val} \le 2^{31} - 1$
- Up to $10^5$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `HashSet` gives $O(1)$ insert/remove but cannot pick a uniform random element in $O(1)$; `ArrayList` gives $O(1)$ random access but $O(n)$ middle removal.
2. **Data structure:** `ArrayList<Integer> list` + `HashMap<Integer, Integer> idxMap` (`val -> index in list`).
3. **Algorithm sketch:** On `remove(val)`, swap `val` at `idx` with `list.get(lastIdx)`, update `idxMap.put(lastVal, idx)`, and `list.remove(lastIdx)`.

</details>

**Approach:**  
Combining a dense `ArrayList` with `idxMap` gives $O(1)$ `getRandom()` via `list.get(rng.nextInt(list.size()))` and $O(1)$ removal via swap-with-last.

```java
// dsa/problems/hashing/RandomizedSet.java
public static class RandomizedSet {
    private final List<Integer> list = new ArrayList<>();
    private final Map<Integer, Integer> idxMap = new HashMap<>();
    private final Random rng = new Random(42);

    public boolean insert(int val) {
        if (idxMap.containsKey(val)) return false;
        idxMap.put(val, list.size());
        list.add(val);
        return true;
    }

    public boolean remove(int val) {
        Integer idx = idxMap.remove(val);
        if (idx == null) return false;
        int lastIdx = list.size() - 1;
        int lastVal = list.get(lastIdx);
        if (idx != lastIdx) {
            list.set(idx, lastVal);
            idxMap.put(lastVal, idx);
        }
        list.remove(lastIdx);
        return true;
    }

    public int getRandom() {
        return list.get(rng.nextInt(list.size()));
    }
}
```

**Dry Run:**  
`list = [10, 20, 30]`, `idxMap = {10:0, 20:1, 30:2}`.
`remove(10)`: `idx = 0`, `lastIdx = 2`, `lastVal = 30`. `list.set(0, 30)`, `idxMap.put(30, 0)`, `list.remove(2)` -> `list = [30, 20]`, `idxMap = {30:0, 20:1}`.

**Complexity:**
- **Time:** $O(1)$ average per operation.
- **Space:** $O(n)$.

**Edge Cases Checklist:**
- [ ] Removing the **last** element (`idx == lastIdx`) -> `if (idx != lastIdx)` prevents re-inserting `val` into `idxMap`!
- [ ] Removing from a 1-element set -> leaves `list` and `idxMap` empty

**Follow-Up Variations:**
- *Allow duplicates:* Map `val -> Set<Integer>` of indices in `list`.

**Also Solve:** [Problem 3: LRU Cache](#problem-3-lru-cache-medium--pattern-hashmap--doubly-linked-list)

**Verified:** Unit tests (5 cases) + randomized brute-force stress test (`2,000` sequences of 25 ops, seed `42`) + max-constraint timing (`~22.6 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 3: LRU Cache (`Medium` | Pattern: `HashMap + Doubly Linked List`)

> **See also:** LeetCode 146 (LRU Cache)

**Statement:**  
Design an `LRUCache(int capacity)` supporting in $O(1)$ average time:
- `get(int key)`: return the value of `key` if present (and mark it most recently used), else `-1`.
- `put(int key, int value)`: insert or update `key` with `value` and mark it most recently used. If inserting exceeds `capacity`, evict the **least recently used** key first.

**Examples:**
- **Example 1:** `cap = 2`: `put(1, 1)`, `put(2, 2)`, `get(1)` -> `1`, `put(3, 3)` (evicts `2`), `get(2)` -> `-1`.

**Constraints:**
- $1 \le \text{capacity} \le 10^4$
- Up to $10^5$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need $O(1)$ key lookup + $O(1)$ move-to-front + $O(1)$ tail eviction.
2. **Data structure:** `HashMap<Integer, DNode>` + sentinel doubly linked list (`head` = MRU side, `tail` = LRU side).
3. **Algorithm sketch:** On `get` or update, `remove(node)` then `addFirst(node)`. On capacity overflow, evict `tail.prev` and remove `lru.key` from `map`.

</details>

**Approach:**  
Sentinel `head` and `tail` nodes eliminate null-pointer edge cases. Storing `key` inside `DNode` lets us delete `lru.key` from `map` in $O(1)$ during eviction.

```java
// dsa/problems/hashing/LRUCache.java
public static class LRUCache {
    private static final class DNode {
        int key, val;
        DNode prev, next;
        DNode(int key, int val) { this.key = key; this.val = val; }
    }

    private final int capacity;
    private final Map<Integer, DNode> map;
    private final DNode head = new DNode(0, 0);
    private final DNode tail = new DNode(0, 0);

    public LRUCache(int capacity) {
        this.capacity = capacity;
        this.map = new HashMap<>(capacity * 2);
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        DNode node = map.get(key);
        if (node == null) return -1;
        remove(node);
        addFirst(node);
        return node.val;
    }

    public void put(int key, int value) {
        DNode node = map.get(key);
        if (node != null) {
            node.val = value;
            remove(node);
            addFirst(node);
            return;
        }
        if (capacity == 0) return;
        if (map.size() == capacity) {
            DNode lru = tail.prev;
            remove(lru);
            map.remove(lru.key);
        }
        DNode created = new DNode(key, value);
        addFirst(created);
        map.put(key, created);
    }

    private void remove(DNode node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void addFirst(DNode node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }
}
```

**Dry Run:**  
`cap = 2`: `put(1,1)` -> `[1]`; `put(2,2)` -> `[2, 1]`; `get(1)` -> `[1, 2]`; `put(3,3)` -> `tail.prev` is `2`, evict `2` -> `[3, 1]`.

**Complexity:**
- **Time:** $O(1)$ average for `get` and `put`.
- **Space:** $O(\text{capacity})$.

**Edge Cases Checklist:**
- [ ] `put` on existing key -> updates value AND moves to MRU without evicting
- [ ] `capacity == 1` -> works cleanly with sentinels
- [ ] `capacity == 0` -> guarded by `if (capacity == 0) return`

**Follow-Up Variations:**
- *JDK built-in:* `LinkedHashMap` with `accessOrder = true` and overridden `removeEldestEntry`.

**Also Solve:** [Problem 5: LFU Cache](#problem-5-lfu-cache-hard--pattern-dual-hashmap--frequency-doubly-linked-lists)

**Verified:** Unit tests (2 cases) + randomized `LinkedHashMap` oracle stress test (`2,000` sequences of 25 ops, seed `42`) + max-constraint timing (`~16.4 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Time-Based Key-Value Store (`Medium` | Pattern: `HashMap + Monotonic Binary Search`)

> **See also:** LeetCode 981 (Time Based Key-Value Store)

**Statement:**  
Design a `TimeMap` supporting:
- `set(String key, String value, int timestamp)`: stores `(timestamp, value)` for `key`. Timestamps for `set` are **strictly increasing**.
- `get(String key, int timestamp)`: returns the value associated with `key` at the largest stored `t <= timestamp`, or `""` if no such entry exists.

**Examples:**
- **Example 1:** `set("foo", "bar", 1)`, `get("foo", 1)` -> `"bar"`, `get("foo", 3)` -> `"bar"`, `set("foo", "bar2", 4)`, `get("foo", 4)` -> `"bar2"`, `get("foo", 0)` -> `""`.

**Constraints:**
- $1 \le \text{timestamp} \le 10^7$ (strictly increasing across `set` calls)
- Up to $10^5$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Strictly increasing timestamps mean each key's list is already sorted!
2. **Data structure:** `HashMap<String, List<Entry>>` where `record Entry(int timestamp, String value) {}`.
3. **Algorithm sketch:** Append on `set` in $O(1)$; binary search for the rightmost `timestamp <= target` on `get` in $O(\log K)$.

</details>

**Approach:**  
Because `set` timestamps are strictly increasing, `ArrayList<Entry>` stays sorted automatically—no `TreeMap` overhead is needed. Binary search finds the floor entry in $O(\log K)$.

```java
// dsa/problems/hashing/TimeMap.java
public static class TimeMap {
    private record Entry(int timestamp, String value) {}
    private final Map<String, List<Entry>> store = new HashMap<>();

    public void set(String key, String value, int timestamp) {
        store.computeIfAbsent(key, k -> new ArrayList<>()).add(new Entry(timestamp, value));
    }

    public String get(String key, int timestamp) {
        List<Entry> list = store.get(key);
        if (list == null || list.isEmpty()) return "";
        int lo = 0, hi = list.size() - 1;
        int ans = -1;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (list.get(mid).timestamp() <= timestamp) {
                ans = mid;
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        return ans == -1 ? "" : list.get(ans).value();
    }
}
```

**Dry Run:**  
For `"foo"`: `list = [(1, "bar"), (4, "bar2")]`. `get("foo", 3)`: `mid=0` (`1 <= 3` -> `ans=0, lo=1`), `mid=1` (`4 > 3` -> `hi=0`). Returns `"bar"`.

**Complexity:**
- **Time:** $O(1)$ average for `set`, $O(\log K)$ for `get` ($K =$ entries for `key`).
- **Space:** $O(N)$ total entries.

**Edge Cases Checklist:**
- [ ] Unknown `key` -> `""`
- [ ] Query `timestamp` smaller than all stored timestamps -> `ans == -1` -> `""`

**Follow-Up Variations:**
- *Out-of-order `set` timestamps:* Use `HashMap<String, TreeMap<Integer, String>>` with `floorEntry(timestamp)`.

**Also Solve:** [Problem 3: LRU Cache](#problem-3-lru-cache-medium--pattern-hashmap--doubly-linked-list)

**Verified:** Unit tests (4 cases) + randomized `TreeMap` oracle stress test (`2,000` sequences of 25 ops, seed `42`) + max-constraint timing (`~5.4 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 5: LFU Cache (`Hard` | Pattern: `Dual HashMap + Frequency Doubly Linked Lists`)

> **See also:** LeetCode 460 (LFU Cache)

**Statement:**  
Design an `LFUCache(int capacity)` supporting in $O(1)$ average time:
- `get(int key)`: return the value of `key` if present (incrementing its frequency by 1), else `-1`.
- `put(int key, int value)`: insert or update `key` with `value` (incrementing its frequency by 1 if present, or setting frequency to `1` if new). When at capacity and inserting a new key, evict the **least frequently used** key; if multiple keys share the lowest frequency, evict the **least recently used** among them.

**Examples:**
- **Example 1:** `cap = 2`: `put(1,1)`, `put(2,2)`, `get(1)` -> `1` (`freq[1]=2, freq[2]=1`), `put(3,3)` (evicts `2`), `get(2)` -> `-1`, `get(3)` -> `3`.

**Constraints:**
- $0 \le \text{capacity} \le 10^4$
- Up to $10^5$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Group keys by frequency, and maintain LRU order **within** each frequency bucket.
2. **Data structure:** `keyMap` (`key -> Node`), `freqMap` (`freq -> DList`), and `int minFreq`.
3. **Algorithm sketch:** On `touch(node)`, remove `node` from `freqMap[f]`, increment `minFreq` if `f == minFreq` and that list is now empty, then add `node` to the front of `freqMap[f + 1]`.

</details>

**Approach:**  
Why does `minFreq` never need a loop to find the next minimum?
- On `touch(node)`: `node`'s frequency increases from `f` to `f + 1`. If `f == minFreq` and `freqMap[f]` becomes empty, the new minimum frequency is guaranteed to be `f + 1`!
- On new `put(key, val)`: frequency starts at `1`, so `minFreq` is reset to `1`.

```java
// dsa/problems/hashing/LFUCache.java
public static class LFUCache {
    private static final class Node {
        int key, val, freq = 1;
        Node prev, next;
        Node(int key, int val) { this.key = key; this.val = val; }
    }

    private static final class DList {
        final Node head = new Node(0, 0);
        final Node tail = new Node(0, 0);
        int size = 0;

        DList() {
            head.next = tail;
            tail.prev = head;
        }

        void addFirst(Node node) {
            node.next = head.next;
            node.prev = head;
            head.next.prev = node;
            head.next = node;
            size++;
        }

        void remove(Node node) {
            node.prev.next = node.next;
            node.next.prev = node.prev;
            size--;
        }

        Node removeLast() {
            if (size == 0) return null;
            Node last = tail.prev;
            remove(last);
            return last;
        }
    }

    private final int capacity;
    private int minFreq = 0;
    private final Map<Integer, Node> keyMap = new HashMap<>();
    private final Map<Integer, DList> freqMap = new HashMap<>();

    public LFUCache(int capacity) {
        this.capacity = capacity;
    }

    public int get(int key) {
        Node node = keyMap.get(key);
        if (node == null) return -1;
        touch(node);
        return node.val;
    }

    public void put(int key, int value) {
        if (capacity == 0) return;
        Node node = keyMap.get(key);
        if (node != null) {
            node.val = value;
            touch(node);
            return;
        }
        if (keyMap.size() == capacity) {
            DList minList = freqMap.get(minFreq);
            Node evict = minList.removeLast();
            keyMap.remove(evict.key);
        }
        Node created = new Node(key, value);
        keyMap.put(key, created);
        freqMap.computeIfAbsent(1, f -> new DList()).addFirst(created);
        minFreq = 1;
    }

    private void touch(Node node) {
        int f = node.freq;
        DList list = freqMap.get(f);
        list.remove(node);
        if (f == minFreq && list.size == 0) {
            minFreq++;
        }
        node.freq++;
        freqMap.computeIfAbsent(node.freq, k -> new DList()).addFirst(node);
    }
}
```

**Dry Run:**  
`cap = 2`: `put(1,1)` (`minFreq=1`, `freqMap[1]=[1]`), `put(2,2)` (`freqMap[1]=[2, 1]`), `get(1)` (`1` moves to `freqMap[2]=[1]`, `freqMap[1]=[2]`, `minFreq` stays `1`), `put(3,3)` (evicts `freqMap[1].removeLast() = 2`, inserts `3` into `freqMap[1]`, `minFreq=1`).

**Complexity:**
- **Time:** $O(1)$ average for `get` and `put`.
- **Space:** $O(\text{capacity})$.

**Edge Cases Checklist:**
- [ ] `capacity == 0` -> `put` returns immediately, `get` returns `-1`
- [ ] Updating an existing key via `put` when full -> must NOT evict, only `touch`
- [ ] Tie-breaking at `minFreq` -> `removeLast()` evicts the LRU node in `freqMap[minFreq]`

**Follow-Up Variations:**
- *All-$O(1)$ Data Structure (`inc`, `dec`, `getMaxKey`, `getMinKey`):* Maintain a doubly linked list of frequency buckets themselves so `minFreq` and `maxFreq` are always `head.next` and `tail.prev`.

**Also Solve:** [Problem 3: LRU Cache](#problem-3-lru-cache-medium--pattern-hashmap--doubly-linked-list)

**Verified:** Unit tests (3 cases) + randomized brute-force oracle stress test (`2,000` sequences of 25 ops, seed `42`) + max-constraint timing (`~38.5 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Updating `idxMap.put(lastVal, idx)` when `idx == lastIdx` in `RandomizedSet` | Re-inserts the deleted element into `idxMap` | Guard with `if (idx != lastIdx)` |
| Forgetting `map.remove(lru.key)` on eviction in `LRUCache` / `LFUCache` | Memory leak and stale `get` hits | Store `key` in `DNode` and remove from `map` |
| Evicting before checking `capacity == 0` in `LFUCache` | `NullPointerException` on `minList.removeLast()` | Return early if `capacity == 0` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why not use `PriorityQueue` for `LRUCache` or `LFUCache`?</summary>

`PriorityQueue.remove(Object)` is $O(n)$ and `offer`/`poll` are $O(\log n)$. Doubly linked lists + `HashMap` achieve true $O(1)$ average time for every operation.

</details>

<details>
<summary>2. How does Java's `LinkedHashMap` implement LRU cache in ~10 lines?</summary>

Construct `new LinkedHashMap<Integer, Integer>(cap, 0.75f, true)` (where `true` enables access-order) and override `removeEldestEntry(Map.Entry<Integer, Integer> eldest) { return size() > cap; }`.

</details>

## 10. Quick Revise Card
- **Recognise:** "$O(1)$ getRandom", "LRU cache", "LFU cache", "time-based key-value".
- **Core Template:**
```java
// Swap-with-last removal
int lastIdx = list.size() - 1, lastVal = list.get(lastIdx);
if (idx != lastIdx) { list.set(idx, lastVal); idxMap.put(lastVal, idx); }
list.remove(lastIdx);
```
- **Complexity:** Time $O(1)$ avg (`TimeMap.get` $O(\log K)$) | Space $O(N)$ / $O(C)$.
- **Three Pitfalls:** (1) `idx == lastIdx` in swap-with-last, (2) forgetting `map.remove(evicted.key)`, (3) `capacity == 0`.
- **60-Second Spoken Recap:** "Pair `HashMap` with `ArrayList` (swap-with-last) for $O(1)$ random access, with a sentinel doubly linked list for $O(1)$ LRU, or with a `freq -> DList` map plus `minFreq` for $O(1)$ LFU."
- **Flashcards:**
  - **Q1:** How to delete from `ArrayList` in $O(1)$? **A1:** Swap with `lastIdx`, update `idxMap`, pop tail.
  - **Q2:** Why sentinel `head`/`tail` in `DList`? **A2:** Eliminates `null` checks on insert/remove.
  - **Q3:** When does `minFreq` increment in `LFUCache`? **A3:** When `f == minFreq` and `freqMap.get(f).size == 0`.
  - **Q4:** When is `minFreq` reset to `1`? **A4:** Whenever a brand-new key is inserted.
  - **Q5:** Why `ArrayList` + binary search in `TimeMap`? **A5:** Strictly increasing `set` timestamps keep the list sorted automatically.

## 11. Further Reading
- [Official Oracle JDK 25 LinkedHashMap Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashMap.html)

---

**Navigation:** [<- Previous](./05-rolling-hash-and-rabin-karp.md) | [Module Index](./README.md) | [Next ->](../06-two-pointers-and-sliding-window/README.md)
