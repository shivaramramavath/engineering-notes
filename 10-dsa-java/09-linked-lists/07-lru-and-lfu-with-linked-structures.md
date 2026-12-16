# 07 — LRU & LFU with Linked Structures

> Combine `HashMap` $O(1)$ key lookup with sentinel doubly linked lists (or ordered frequency buckets) to achieve $O(1)$ worst-case `get`, `put`, `evict`, `inc`, and `dec`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [05: Doubly & Circular Lists](./05-doubly-and-circular-lists.md), [Module 08: Hashing & Maps](../05-hashing/README.md) |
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
- **Definition:** Cache and frequency-tracking structures pair a `HashMap<Key, Node>` for $O(1)$ random access with a **doubly linked list (DLL)** (or a DLL of frequency/count buckets) for $O(1)$ promotion, demotion, and eviction.
- **Problem-Statement Signals:**
  - *"$O(1)$ `get` and `put` with least-recently-used (or most-recently-used) eviction"* -> `HashMap` + Sentinel DLL.
  - *"Evict the least frequently used key, breaking ties by LRU"* -> `keyMap` + `freqMap<freq, DLL>` + `minFreq` pointer.
  - *"$O(1)$ `inc`, `dec`, `getMaxKey`, `getMinKey`"* -> Ordered count-bucket DLL where adjacent buckets differ in count or are linked in sorted order.
  - *"First unique element in a stream"* -> `HashMap<Integer, DNode>` (with `null` tombstone on duplicate) + FIFO DLL.

## 2. Core Idea & Intuition
A `HashMap` alone gives $O(1)$ lookup by key, but cannot tell you which key is oldest or has minimum frequency without an $O(N)$ scan. A **doubly linked list** alone maintains exact recency/frequency order and supports $O(1)$ removal **if** you already hold a reference to the node—but finding that node by key takes $O(N)$.

Putting both together solves both halves:
- `HashMap<Key, DNode>` jumps to the node in $O(1)$.
- The **Sentinel DLL** (`head <-> ... <-> tail`) unlinks and re-inserts that node at the front (MRU) or evicts from the tail (LRU) in $O(1)$ with zero `null` checks.

```text
HashMap: { 1 -> DNode(1), 3 -> DNode(3) }
                |               |
                v               v
DLL:  [head] <-> [3 (MRU)] <-> [1 (LRU)] <-> [tail]
```

For **LFU**, each frequency `f` gets its own `DLL` (`freqMap.get(f)`), ordered from MRU at `head.next` to LRU at `tail.prev`. Tracking `minFreq` avoids scanning `freqMap` on eviction.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `HashMap<K, DNode>` | Maps key directly to its DLL node | $O(1)$ avg | Remember to `map.remove(evicted.key)` on eviction |
| Custom Sentinel `DNode` | Stores `key`, `val`, `freq`, `prev`, `next` | $O(1)$ unlink/insert | Node **must** store `key` so eviction can delete from `map` |
| `LinkedHashMap<K, V>` | JDK built-in hash table + DLL (`accessOrder = true`) | $O(1)$ avg | Override `removeEldestEntry` for LRU; slower than custom `DNode` under heavy churn, and cannot do LFU `minFreq` |
| `LinkedHashSet<String>` | $O(1)$ add/remove/first-element bucket for `AllOne` | $O(1)$ avg | Use `bucket.keys.iterator().next()` to peek any key in $O(1)$ |

## 4. The Template(s)
```java
// dsa/templates/LRUCacheTemplate.java
// HashMap + Sentinel DLL for O(1) get, put, and eviction
public class LRUCache {
    private static final class DNode {
        int key, val;
        DNode prev, next;
        DNode(int key, int val) { this.key = key; this.val = val; }
    }

    private final int capacity;
    private final Map<Integer, DNode> map = new HashMap<>();
    private final DNode head = new DNode(0, 0);
    private final DNode tail = new DNode(0, 0);

    public LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        DNode node = map.get(key);
        if (node == null) return -1;
        unlink(node);
        insertFront(node);
        return node.val;
    }

    public void put(int key, int value) {
        DNode node = map.get(key);
        if (node != null) {
            node.val = value;
            unlink(node);
            insertFront(node);
            return;
        }
        if (map.size() == capacity) {
            DNode lru = tail.prev;
            unlink(lru);
            map.remove(lru.key);
        }
        DNode fresh = new DNode(key, value);
        map.put(key, fresh);
        insertFront(fresh);
    }

    private void insertFront(DNode node) {
        DNode first = head.next;
        head.next = node; node.prev = head;
        node.next = first; first.prev = node;
    }

    private void unlink(DNode node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
}
```

## 5. Variations & How the Template Changes
- **JDK `LinkedHashMap` LRU:** Pass `(16, 0.75f, true)` (`accessOrder = true`) and override `removeEldestEntry(eldest) { return size() > capacity; }`. Great for production Java; in interviews, write the custom DLL to demonstrate pointer mastery.
- **MRU Eviction:** Identical to LRU, except on eviction unlink `head.next` (the most recently used node) instead of `tail.prev`.
- **LFU Eviction:** Replace the single DLL with `Map<Integer, DLL> freqMap` and maintain `minFreq`. Only increment `minFreq` when the old bucket at `minFreq` becomes empty; reset `minFreq = 1` on every new key insertion.
- **Arbitrary `inc(key)` / `dec(key)` (`AllOne`):** Maintain a sorted DLL of count buckets (`head <-> count=1 <-> count=2 <-> ... <-> tail`). Moving a key between `count` and `count ± 1` only checks the immediate neighbor bucket.

## 6. Complexity Analysis
| Structure | `get` / `query` | `put` / `inc` / `dec` | Space |
| :--- | :---: | :---: | :---: |
| **FirstUnique Stream** | $O(1)$ | $O(1)$ | $O(U + D)$ ($U$ unique, $D$ seen) |
| **LRU / MRU Cache** | $O(1)$ | $O(1)$ | $O(\text{capacity})$ |
| **LFU Cache** | $O(1)$ | $O(1)$ | $O(\text{capacity})$ |
| **AllOne Structure** | $O(1)$ | $O(1)$ | $O(\text{distinct keys})$ |

## 7. Practice Problems

### Problem 1: First Unique Number in a Data Stream (`Easy` | Pattern: `HashMap + Sentinel DLL`)

> **See also:** LeetCode 1429 — First Unique Number

**Statement:**  
Design a `FirstUnique` class initialized with an integer array `nums` that supports:
- `showFirstUnique()`: returns the earliest inserted integer that currently appears **exactly once** in the stream, or `-1` if no such integer exists.
- `add(int value)`: appends `value` to the stream.

**Examples:**
- **Example 1:** `FirstUnique([2, 3, 5])` -> `showFirstUnique() == 2`; `add(5)` -> `showFirstUnique() == 2`; `add(2)` -> `showFirstUnique() == 3`; `add(3)` -> `showFirstUnique() == -1` (*Explanation: Once `2` and `3` appear twice, they are removed from the unique candidate list.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $1 \le \text{calls} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need $O(1)$ FIFO ordering of unique candidates plus $O(1)$ deletion when a value becomes duplicated.
2. **Data structure:** `HashMap<Integer, DNode>` + sentinel DLL (`head` = oldest unique, `tail` = newest unique).
3. **Algorithm sketch:** First occurrence appends to `tail.prev` and stores `DNode` in `map`; second occurrence unlinks the `DNode` and overwrites `map.put(value, null)` as a permanent duplicate marker.

</details>

**Approach:**  
Maintain only *currently unique* values in the sentinel DLL in insertion order (`head.next` is the answer). Use three states in `map`:
1. Key absent: never seen -> append new `DNode` before `tail`, store in `map`.
2. Key mapped to non-null `DNode`: seen once -> unlink `DNode` in $O(1)$ and set `map.put(value, null)`.
3. Key mapped to `null`: already duplicated -> do nothing.

```java
// dsa/linkedlists/Note07Test.java — FirstUnique
public static final class FirstUnique {
    private final Map<Integer, DNode> map = new HashMap<>(); // null value = duplicated
    private final DNode head = new DNode(0, 0);
    private final DNode tail = new DNode(0, 0);

    public FirstUnique(int[] nums) {
        head.next = tail;
        tail.prev = head;
        for (int v : nums) add(v);
    }

    public int showFirstUnique() {
        return head.next == tail ? -1 : head.next.val;
    }

    public void add(int value) {
        if (!map.containsKey(value)) {
            DNode node = new DNode(value, value);
            map.put(value, node);
            DNode prev = tail.prev;
            prev.next = node; node.prev = prev;
            node.next = tail; tail.prev = node;
        } else {
            DNode existing = map.get(value);
            if (existing != null) {
                existing.prev.next = existing.next;
                existing.next.prev = existing.prev;
                map.put(value, null);
            }
        }
    }
}
```

**Dry Run:**  
Init `[2, 3, 5]`: DLL `2 <-> 3 <-> 5`. `add(5)`: `map.get(5)` is non-null -> unlink `5`, `map.put(5, null)`, DLL `2 <-> 3`. `showFirstUnique()` returns `head.next.val = 2`.

**Complexity:**
- **Time:** $O(1)$ per `add` and `showFirstUnique`; $O(N)$ for constructor.
- **Space:** $O(N)$ — at most one map entry per distinct value.

**Edge Cases Checklist:**
- [x] Empty initial array
- [x] Value added 3+ times (ignored after 2nd time because `map.get(value) == null`)
- [x] All elements duplicated (`showFirstUnique()` returns `-1`)

**Follow-Up Variations:**
- *Sliding window first unique:* Combine with a queue of `(value, timestamp)` and decrement counts on expiry.

**Also Solve:** [Problem 2: LRU Cache (`LinkedHashMap` vs Custom DLL)](#problem-2-lru-cache-linkedhashmap-vs-custom-dll-medium--pattern-hashmap--sentinel-dll)

**Verified:** Unit tests (`4` assertions) + randomized `LinkedHashMap` stress test (`2,000` cases, seed `42`) + max-constraint timing (`~12 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 2: LRU Cache (`LinkedHashMap` vs Custom DLL) (`Medium` | Pattern: `HashMap + Sentinel DLL`)

> **See also:** LeetCode 146 — LRU Cache

**Statement:**  
Design a data structure `LRUCache(int capacity)` that supports:
- `int get(int key)`: returns the value if `key` exists, otherwise `-1`. Marks `key` as most recently used.
- `void put(int key, int value)`: inserts or updates `key`. If inserting causes size to exceed `capacity`, evict the **least recently used** key before inserting.

Both operations must run in $O(1)$ average time.

**Examples:**
- **Example 1:** `cap = 2`; `put(1, 1)`, `put(2, 2)`, `get(1)` -> `1`; `put(3, 3)` (evicts `2`); `get(2)` -> `-1` (*Explanation: `get(1)` refreshes `1` to MRU, making `2` the LRU entry evicted when `3` arrives.*)

**Constraints:**
- $1 \le \text{capacity} \le 10^4$
- $1 \le \text{operations} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need $O(1)$ lookup + $O(1)$ recency promotion + $O(1)$ tail eviction.
2. **Data structure:** `HashMap<Integer, DNode>` + sentinel DLL (`head` = MRU side, `tail` = LRU side).
3. **Algorithm sketch:** Every `get` or `put` hit unlinks the node and inserts it at `head.next`; capacity overflow unlinks `tail.prev` and removes `lru.key` from `map`.

</details>

**Approach:**  
Use a `HashMap<Integer, DNode>` and a sentinel DLL. `head.next` always holds the most recently used node and `tail.prev` always holds the least recently used node. Storing `key` inside `DNode` is essential so that when `tail.prev` is evicted, we can call `map.remove(lru.key)` in $O(1)$.

```java
// dsa/linkedlists/Note07Test.java — LRUCache
public static class LRUCache {
    private final int capacity;
    private final Map<Integer, DNode> map = new HashMap<>();
    private final DNode head = new DNode(0, 0);
    private final DNode tail = new DNode(0, 0);

    public LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        DNode node = map.get(key);
        if (node == null) return -1;
        unlink(node);
        insertFront(node);
        return node.val;
    }

    public void put(int key, int value) {
        DNode node = map.get(key);
        if (node != null) {
            node.val = value;
            unlink(node);
            insertFront(node);
            return;
        }
        if (map.size() == capacity) {
            DNode lru = tail.prev;
            unlink(lru);
            map.remove(lru.key);
        }
        DNode fresh = new DNode(key, value);
        map.put(key, fresh);
        insertFront(fresh);
    }

    private void insertFront(DNode node) {
        DNode first = head.next;
        head.next = node; node.prev = head;
        node.next = first; first.prev = node;
    }

    private void unlink(DNode node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
}
```

**Dry Run:**  
`cap = 2`: `put(1,1)` -> `[1]`. `put(2,2)` -> `[2, 1]`. `get(1)` -> `[1, 2]`. `put(3,3)` -> `size == 2`, evict `tail.prev` (`2`), insert `3` at front -> `[3, 1]`.

**Complexity:**
- **Time:** $O(1)$ average per `get` and `put` (worst-case $O(1)$ pointer ops + hash table lookup).
- **Space:** $O(\text{capacity})$.

**Edge Cases Checklist:**
- [x] `capacity = 1` (evicts immediately on second distinct key)
- [x] `put` on an existing key updates value and promotes to MRU *without* evicting
- [x] `get` on missing key returns `-1` without modifying order

**Follow-Up Variations:**
- *Concise JDK alternative:* `new LinkedHashMap<Integer, Integer>(16, 0.75f, true)` overriding `removeEldestEntry`.

**Also Solve:** [Problem 4: LFU Cache ($O(1)$ Operations)](#problem-4-lfu-cache-o1-operations-hard--pattern-frequency-bucket-dll--minfreq)

**Verified:** Unit tests (`2` assertions) + randomized `LinkedHashMap` stress test (`2,000` cases, seed `42`) + max-constraint timing (`~17 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 3: MRU (Most Recently Used) Cache (`Medium` | Pattern: `HashMap + Sentinel DLL`)

> **See also:** Classic cache-replacement policy contrast to LRU

**Statement:**  
Design an `MRUCache(int capacity)` supporting `get(int key)` and `put(int key, int value)` in $O(1)$ time, where on capacity overflow the **most recently used** entry is evicted instead of the least recently used entry.

**Examples:**
- **Example 1:** `cap = 2`; `put(1, 1)`, `put(2, 2)`, `put(3, 3)` -> evicts `2` (most recently used); `get(2) == -1`, `get(1) == 1` (*Explanation: `2` was at `head.next` right before `3` was inserted, so `2` is evicted.*)

**Constraints:**
- $1 \le \text{capacity} \le 10^4$
- $1 \le \text{operations} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Identical recency tracking to LRU, different eviction end.
2. **Data structure:** Same `HashMap<Integer, DNode>` + sentinel DLL (`head` = MRU, `tail` = LRU).
3. **Algorithm sketch:** On overflow, unlink `head.next` instead of `tail.prev`, then insert the new node at `head.next`.

</details>

**Approach:**  
Keep `head.next` as the most recently used node. Every `get` or `put` hit moves the accessed node to `head.next`. When a *new* key is inserted into a full cache, evict `head.next` (the MRU entry) before inserting the fresh node at `head.next`.

```java
// dsa/linkedlists/Note07Test.java — MRUCache
public static class MRUCache {
    private final int capacity;
    private final Map<Integer, DNode> map = new HashMap<>();
    private final DNode head = new DNode(0, 0);
    private final DNode tail = new DNode(0, 0);

    public MRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        DNode node = map.get(key);
        if (node == null) return -1;
        unlink(node);
        insertFront(node);
        return node.val;
    }

    public void put(int key, int value) {
        DNode node = map.get(key);
        if (node != null) {
            node.val = value;
            unlink(node);
            insertFront(node);
            return;
        }
        if (map.size() == capacity) {
            DNode mru = head.next;
            unlink(mru);
            map.remove(mru.key);
        }
        DNode fresh = new DNode(key, value);
        map.put(key, fresh);
        insertFront(fresh);
    }

    private void insertFront(DNode node) {
        DNode first = head.next;
        head.next = node; node.prev = head;
        node.next = first; first.prev = node;
    }

    private void unlink(DNode node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
}
```

**Dry Run:**  
`cap = 2`: `put(1,1)` -> `[1]`. `put(2,2)` -> `[2, 1]`. `put(3,3)` -> `head.next` is `2`, unlink `2` and remove from `map`, insert `3` at front -> `[3, 1]`.

**Complexity:**
- **Time:** $O(1)$ average per `get` and `put`.
- **Space:** $O(\text{capacity})$.

**Edge Cases Checklist:**
- [x] `capacity = 1`
- [x] Updating an existing key promotes it to MRU without triggering eviction

**Follow-Up Variations:**
- *Cyclic scan workloads:* MRU outperforms LRU when repeatedly scanning a dataset slightly larger than cache capacity.

**Also Solve:** [Problem 2: LRU Cache (`LinkedHashMap` vs Custom DLL)](#problem-2-lru-cache-linkedhashmap-vs-custom-dll-medium--pattern-hashmap--sentinel-dll)

**Verified:** Unit tests (`2` assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~14 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 4: LFU Cache ($O(1)$ Operations) (`Hard` | Pattern: `Frequency-Bucket DLL + MinFreq`)

> **See also:** LeetCode 460 — LFU Cache

**Statement:**  
Design an `LFUCache(int capacity)` supporting `get(int key)` and `put(int key, int value)` in $O(1)$ average time. When the cache is full and a new key is inserted, evict the key with the **lowest access frequency**; if multiple keys share that minimum frequency, evict the **least recently used** among them.

**Examples:**
- **Example 1:** `cap = 2`; `put(1, 1)` (freq 1), `put(2, 2)` (freq 1), `get(1)` -> `1` (`1` now freq 2); `put(3, 3)` (evicts `2` with freq 1); `get(2) == -1`, `get(3) == 3` (*Explanation: `1` has frequency 2, `2` has frequency 1, so `2` is evicted.*)

**Constraints:**
- $0 \le \text{capacity} \le 10^4$
- $1 \le \text{operations} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need $O(1)$ eviction by `(minFreq, LRU)` and $O(1)$ frequency increment.
2. **Data structure:** `keyMap<Integer, DNode>`, `freqMap<Integer, DLL>`, and `int minFreq`.
3. **Algorithm sketch:** `touch(node)` removes `node` from `freqMap.get(f)`, increments `minFreq` if `f == minFreq` and that bucket is now empty, increments `node.freq`, and adds `node` to the front of `freqMap.get(f + 1)`.

</details>

**Approach:**  
Each frequency `f` owns a sentinel `DLL` ordered from MRU (`head.next`) to LRU (`tail.prev`). On `touch(node)`:
1. Remove `node` from `freqMap.get(node.freq)`.
2. If `node.freq == minFreq` and `oldList.size == 0`, increment `minFreq++`.
3. Increment `node.freq++` and insert `node` at the front of `freqMap.get(node.freq)`.

On inserting a brand-new key when full, evict `freqMap.get(minFreq).removeLast()`, then set `minFreq = 1` and insert the new node at frequency `1`.

```java
// dsa/linkedlists/Note07Test.java — LFUCache
public static class LFUCache {
    private static final class DLL {
        final DNode head = new DNode(0, 0), tail = new DNode(0, 0);
        int size;
        DLL() { head.next = tail; tail.prev = head; }
        void addFirst(DNode n) {
            DNode first = head.next;
            head.next = n; n.prev = head;
            n.next = first; first.prev = n;
            size++;
        }
        void remove(DNode n) {
            n.prev.next = n.next;
            n.next.prev = n.prev;
            size--;
        }
        DNode removeLast() {
            if (size == 0) return null;
            DNode last = tail.prev;
            remove(last);
            return last;
        }
    }

    private final int capacity;
    private int minFreq;
    private final Map<Integer, DNode> keyMap = new HashMap<>();
    private final Map<Integer, DLL> freqMap = new HashMap<>();

    public LFUCache(int capacity) {
        this.capacity = capacity;
    }

    public int get(int key) {
        DNode node = keyMap.get(key);
        if (node == null) return -1;
        touch(node);
        return node.val;
    }

    public void put(int key, int value) {
        if (capacity == 0) return;
        DNode node = keyMap.get(key);
        if (node != null) {
            node.val = value;
            touch(node);
            return;
        }
        if (keyMap.size() == capacity) {
            DLL minList = freqMap.get(minFreq);
            DNode evicted = minList.removeLast();
            keyMap.remove(evicted.key);
        }
        DNode fresh = new DNode(key, value);
        keyMap.put(key, fresh);
        minFreq = 1;
        freqMap.computeIfAbsent(1, k -> new DLL()).addFirst(fresh);
    }

    private void touch(DNode node) {
        int f = node.freq;
        DLL oldList = freqMap.get(f);
        oldList.remove(node);
        if (f == minFreq && oldList.size == 0) {
            minFreq++;
        }
        node.freq++;
        freqMap.computeIfAbsent(node.freq, k -> new DLL()).addFirst(node);
    }
}
```

**Dry Run:**  
`cap = 2`: `put(1,1)` -> `freqMap[1] = [1]`, `minFreq = 1`. `put(2,2)` -> `freqMap[1] = [2, 1]`. `get(1)` -> `1` moves to `freqMap[2] = [1]`, `freqMap[1] = [2]`, `minFreq` stays `1`. `put(3,3)` -> evicts `freqMap[1].removeLast()` = `2`, adds `3` to `freqMap[1]`.

**Complexity:**
- **Time:** $O(1)$ average for `get` and `put`.
- **Space:** $O(\text{capacity})$.

**Edge Cases Checklist:**
- [x] `capacity = 0` (must guard `put` immediately to avoid `NullPointerException` on `minList`)
- [x] `minFreq` only increments when `f == minFreq && oldList.size == 0`
- [x] Tie-breaking by LRU within the same frequency bucket

**Follow-Up Variations:**
- *Delete empty buckets:* Removing `oldList` from `freqMap` when `size == 0` bounds `freqMap` size to at most `capacity` entries even after millions of operations.

**Also Solve:** [Problem 5: All $O(1)$ Inc/Dec/Max/Min Key Structure](#problem-5-all-o1-incdecmaxmin-key-structure-hard--pattern-ordered-count-bucket-dll)

**Verified:** Unit tests (`3` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~15 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 5: All $O(1)$ Inc/Dec/Max/Min Key Structure (`Hard` | Pattern: `Ordered Count-Bucket DLL`)

> **See also:** LeetCode 432 — All O`one Data Structure

**Statement:**  
Design a data structure `AllOne` supporting in $O(1)$ average time:
- `inc(String key)`: increments `key`'s count by 1 (inserts with count 1 if absent).
- `dec(String key)`: decrements `key`'s count by 1 (removes `key` if count reaches 0; no-op if absent).
- `getMaxKey()`: returns any key with the maximum count, or `""` if empty.
- `getMinKey()`: returns any key with the minimum count, or `""` if empty.

**Examples:**
- **Example 1:** `inc("a")`, `inc("b")`, `inc("b")` -> `getMaxKey() == "b"`, `getMinKey() == "a"`; `dec("b")`, `dec("b")` -> `getMaxKey() == "a"`, `getMinKey() == "a"` (*Explanation: `"b"` drops to count 0 and is removed, leaving `"a"` as both min and max.*)

**Constraints:**
- $1 \le \text{operations} \le 10^5$
- Keys are non-empty strings

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Counts only change by `+1` or `-1` per operation, and we need $O(1)$ min and max.
2. **Data structure:** A sentinel DLL of `Bucket(count, LinkedHashSet<String> keys)` sorted in ascending order of `count`, plus `HashMap<String, Bucket> keyBucket`.
3. **Algorithm sketch:** On `inc`, the target bucket is either `cur.next` (if `cur.next.count == cur.count + 1`) or a newly inserted bucket right after `cur`. On `dec`, check `cur.prev`. Unlink any bucket whose `keys` becomes empty.

</details>

**Approach:**  
Because counts change by $\pm 1$, the bucket for `count + 1` (if it exists) *must* be `cur.next`, and the bucket for `count - 1` (if it exists) *must* be `cur.prev`! Maintaining a sorted DLL of `Bucket`s (`head` = smallest count at `head.next`, `tail` = largest count at `tail.prev`) lets `getMinKey()` and `getMaxKey()` read `head.next.keys.iterator().next()` and `tail.prev.keys.iterator().next()` in $O(1)$ time.

```java
// dsa/linkedlists/Note07Test.java — AllOne
public static class AllOne {
    private static final class Bucket {
        int count;
        final Set<String> keys = new LinkedHashSet<>();
        Bucket prev, next;
        Bucket(int count) { this.count = count; }
    }

    private final Bucket head = new Bucket(0);
    private final Bucket tail = new Bucket(0);
    private final Map<String, Bucket> keyBucket = new HashMap<>();

    public AllOne() {
        head.next = tail;
        tail.prev = head;
    }

    public void inc(String key) {
        Bucket cur = keyBucket.get(key);
        if (cur == null) {
            Bucket first = (head.next != tail && head.next.count == 1)
                    ? head.next : insertAfter(head, new Bucket(1));
            first.keys.add(key);
            keyBucket.put(key, first);
        } else {
            int nextCount = cur.count + 1;
            Bucket nextB = (cur.next != tail && cur.next.count == nextCount)
                    ? cur.next : insertAfter(cur, new Bucket(nextCount));
            nextB.keys.add(key);
            keyBucket.put(key, nextB);
            cur.keys.remove(key);
            if (cur.keys.isEmpty()) unlink(cur);
        }
    }

    public void dec(String key) {
        Bucket cur = keyBucket.get(key);
        if (cur == null) return;
        if (cur.count == 1) {
            keyBucket.remove(key);
        } else {
            int prevCount = cur.count - 1;
            Bucket prevB = (cur.prev != head && cur.prev.count == prevCount)
                    ? cur.prev : insertAfter(cur.prev, new Bucket(prevCount));
            prevB.keys.add(key);
            keyBucket.put(key, prevB);
        }
        cur.keys.remove(key);
        if (cur.keys.isEmpty()) unlink(cur);
    }

    public String getMaxKey() {
        return tail.prev == head ? "" : tail.prev.keys.iterator().next();
    }

    public String getMinKey() {
        return head.next == tail ? "" : head.next.keys.iterator().next();
    }

    private Bucket insertAfter(Bucket prev, Bucket b) {
        Bucket next = prev.next;
        prev.next = b; b.prev = prev;
        b.next = next; next.prev = b;
        return b;
    }

    private void unlink(Bucket b) {
        b.prev.next = b.next;
        b.next.prev = b.prev;
    }
}
```

**Dry Run:**  
`inc("a")` -> `head <-> [1: {"a"}] <-> tail`. `inc("b")` -> `head <-> [1: {"a","b"}] <-> tail`. `inc("b")` -> `cur.next` is `tail`, insert `[2: {"b"}]` after `[1]`, remove `"b"` from `[1]`. Now `head.next` is `[1: {"a"}]` (`min="a"`), `tail.prev` is `[2: {"b"}]` (`max="b"`).

**Complexity:**
- **Time:** $O(1)$ average for `inc`, `dec`, `getMaxKey`, and `getMinKey`.
- **Space:** $O(\text{distinct keys})$.

**Edge Cases Checklist:**
- [x] Empty structure (`getMaxKey()` and `getMinKey()` return `""`)
- [x] `dec` on a key with count 1 removes it from `keyBucket`
- [x] Unlinking empty buckets so `head.next` and `tail.prev` always hold non-empty key sets

**Follow-Up Variations:**
- *Arbitrary `+delta` updates:* When updates are not $\pm 1$, replace the bucket DLL with a `TreeMap<Integer, Set<String>>` ($O(\log U)$ per update, $O(1)$ min/max via `firstEntry()`/`lastEntry()`).

**Also Solve:** [Module 10, Note 06: Design Stack & Queue Variants](../10-stacks-and-queues/06-design-stack-and-queue-variants.md)

**Verified:** Unit tests (`4` assertions) + randomized `HashMap` stress test (`2,000` cases, seed `42`) + max-constraint timing (`~43 ms` for $10^5$ ops, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Omitting `key` inside `DNode` | Cannot call `map.remove(lru.key)` on eviction | Always store `key` and `val` in `DNode` |
| Forgetting to increment `minFreq` in LFU when `oldList.size == 0` | `minFreq` points to an empty bucket -> `NullPointerException` on eviction | Check `if (f == minFreq && oldList.size == 0) minFreq++;` |
| Calling `remove` on `capacity == 0` in LFU | `NullPointerException` on `freqMap.get(minFreq)` | Guard `if (capacity == 0) return;` at start of `put` |
| Leaving empty buckets in `AllOne` | `getMinKey()` / `getMaxKey()` sees empty `keys` set | Always `if (cur.keys.isEmpty()) unlink(cur);` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why doesn't Java's <code>LinkedHashMap</code> solve LFU Cache directly?</summary>

`LinkedHashMap` maintains a single doubly linked list ordered by insertion or access recency (`accessOrder = true`). LFU requires grouping by access **frequency** first and recency second; a single DLL cannot jump across frequency tiers in $O(1)$ without a `freqMap` of separate DLLs.

</details>

<details>
<summary>2. Why does <code>AllOne</code> work in $O(1)$ while a general priority queue takes $O(\log N)$?</summary>

`AllOne` restricts updates to `+1` and `-1`, so a key's new bucket is always an immediate neighbor (`cur.next` or `cur.prev`) in the sorted bucket DLL. A heap or `TreeMap` supports arbitrary increments, which breaks the $O(1)$ neighbor-bucket invariant.

</details>

## 10. Quick Revise Card
- **Recognise:** $O(1)$ lookup + $O(1)$ eviction/min/max/unique ordering.
- **Core Template (~10 lines):**
```java
// get: DNode n = map.get(k); if (n == null) return -1; unlink(n); insertFront(n); return n.val;
// put: if hit -> update, unlink, insertFront;
//      if full -> evict tail.prev (LRU) or head.next (MRU), map.remove(ev.key); insertFront(fresh);
```
- **Complexity:** $O(1)$ average time per operation | $O(\text{capacity})$ space.
- **Three Pitfalls:** (1) Missing `DNode.key` (2) Stale `minFreq` in LFU (3) Empty buckets in `AllOne`.
- **60-Second Spoken Recap:** "LRU pairs a `HashMap` with a sentinel DLL for $O(1)$ promotion and tail eviction. LFU adds a `freqMap` of per-frequency DLLs and a `minFreq` pointer. `AllOne` keeps a sorted DLL of count buckets so `inc` and `dec` only step one bucket left or right."
- **Flashcards:**
  - **Q1:** Why must `DNode` store `key` as well as `val`? **A1:** To delete `evicted.key` from the `HashMap` in $O(1)$.
  - **Q2:** When does `minFreq` reset to `1` in `LFUCache`? **A2:** Every time a brand-new key is inserted.
  - **Q3:** What is the only difference between `LRUCache` and `MRUCache`? **A3:** Evict `tail.prev` (LRU) vs `head.next` (MRU).
  - **Q4:** How does `FirstUnique` mark a value as permanently duplicated? **A4:** Unlinks its `DNode` and sets `map.put(value, null)`.
  - **Q5:** How does `AllOne.getMaxKey()` run in $O(1)$? **A5:** Reads `tail.prev.keys.iterator().next()`.

## 11. Further Reading
- [Module 10: Stacks & Queues](../10-stacks-and-queues/README.md)
- [Official Oracle JDK Docs — LinkedHashMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashMap.html)

---

**Navigation:** [<- Previous](./06-copy-list-with-random-pointer-and-clones.md) | [Module Index](./README.md) | [Next ->](../10-stacks-and-queues/README.md)
