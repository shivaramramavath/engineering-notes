# LFU Cache

> Track exact access frequencies alongside recency order so every `get`, `put`, and least-frequently-used eviction runs in $O(1)$ average time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [00: LRU Cache](./00-lru-cache.md), [Module 05: Hashing](../05-hashing/README.md), [Module 09: Linked Lists](../09-linked-lists/README.md) |
| **Estimated Time** | 60–75 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **LLD Companion** | [LRU and LFU Cache Implementation (Concurrency & Locking)](../../09-system-design/12-low-level-design/05-lru-and-lfu-cache-implementation.md) |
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
- **Definition:** A **Least Frequently Used (LFU) Cache** is a bounded key-value store that evicts the item with the smallest access count when full, breaking frequency ties by evicting the least recently used item among those sharing the minimum frequency.
- **Problem-Statement Signals:**
  - *"Evict the item with the lowest access frequency; break ties using recency"* -> canonical LFU with per-frequency LRU buckets.
  - *"Support `get`, `put`, `inc`, or `dec` in $O(1)$ average time"* -> rules out `PriorityQueue` ($O(\log N)$) or `TreeMap` ($O(\log F)$) on the hot path.
  - *"Track both minimum and maximum frequency keys in $O(1)$"* -> doubly linked list of frequency buckets (`AllOne` pattern).
  - *Constraint cue:* $N \le 10^5$ operations with capacity $C \le 10^4$ demands $O(1)$ per operation.

## 2. Core Idea & Intuition
In an LRU cache, a single doubly linked list suffices because every touch moves a node to the front. In an LFU cache, a touch only increments a node's frequency by $+1$, so nodes stay grouped by frequency.

We maintain **two hash maps and one integer**:
1. `keyMap`: `key -> Node(key, val, freq, prev, next)` for $O(1)$ lookup.
2. `freqMap`: `freq -> DoublyLinkedList` (ordered MRU at `head`, LRU at `tail`) for $O(1)$ intra-frequency recency and eviction.
3. `minFreq`: tracks the smallest active frequency so eviction never scans `freqMap`.

```
keyMap:  1 -> Node(1, f=2)   2 -> Node(2, f=1)   3 -> Node(3, f=2)

freqMap:
  freq = 1 (minFreq): [head] <-> [Node 2] <-> [tail]   (evict tail.prev)
  freq = 2:           [head] <-> [Node 3] <-> [Node 1] <-> [tail]
```

Why is `minFreq` easy to maintain when frequencies only increase by $+1$ (or reset to $1$ on new insert)?
- Inserting a brand-new key always sets `minFreq = 1`.
- Touching an existing key moves it from `f` to `f + 1`. If `f == minFreq` and bucket `f` becomes empty, `minFreq` must become `f + 1` because the touched node just landed there!

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `HashMap<Integer, Node>` | Key-to-node $O(1)$ lookup | $O(1)$ avg | Remember to remove `evicted.key` when evicting |
| `HashMap<Integer, DoublyLinkedList>` | Frequency-to-LRU-bucket map | $O(1)$ avg | Delete empty buckets to avoid memory leaks and stale `minFreq` |
| `TreeMap<Integer, Set<String>>` | Ordered frequency buckets (easy variant) | $O(\log F)$ | Not strict $O(1)$; fine when $O(\log N)$ is allowed |
| `LinkedHashSet<String>` | $O(1)$ insertion, removal, and `.iterator().next()` | $O(1)$ avg | `HashSet.iterator().next()` can degrade to $O(\text{tableCap})$ if sparse; `LinkedHashSet` is $O(1)$ |
| `PriorityQueue<Node>` | Heap-based frequency tracking | $O(\log N)$ | `remove(Object)` is $O(N)$—do **not** use for $O(1)$ LFU |

## 4. The Template(s)
```java
// dsa/templates/LFUCacheTemplate.java
import java.util.HashMap;
import java.util.Map;

public class LFUCacheTemplate {
    private static final class Node {
        final int key;
        int val;
        int freq = 1;
        Node prev, next;
        Node(int key, int val) { this.key = key; this.val = val; }
    }

    private static final class DoublyLinkedList {
        final Node head = new Node(-1, -1);
        final Node tail = new Node(-1, -1);
        int size;

        DoublyLinkedList() {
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
            node.prev = null;
            node.next = null;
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
    private final Map<Integer, Node> keyMap = new HashMap<>();
    private final Map<Integer, DoublyLinkedList> freqMap = new HashMap<>();
    private int minFreq;

    public LFUCacheTemplate(int capacity) {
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
        Node existing = keyMap.get(key);
        if (existing != null) {
            existing.val = value;
            touch(existing);
            return;
        }
        if (keyMap.size() == capacity) {
            DoublyLinkedList minList = freqMap.get(minFreq);
            Node evicted = minList.removeLast();
            keyMap.remove(evicted.key);
            if (minList.size == 0) {
                freqMap.remove(minFreq);
            }
        }
        Node fresh = new Node(key, value);
        keyMap.put(key, fresh);
        freqMap.computeIfAbsent(1, k -> new DoublyLinkedList()).addFirst(fresh);
        minFreq = 1;
    }

    private void touch(Node node) {
        int f = node.freq;
        DoublyLinkedList oldList = freqMap.get(f);
        oldList.remove(node);
        if (oldList.size == 0) {
            freqMap.remove(f);
            if (minFreq == f) {
                minFreq = f + 1;
            }
        }
        node.freq = f + 1;
        freqMap.computeIfAbsent(node.freq, k -> new DoublyLinkedList()).addFirst(node);
    }
}
```

## 5. Variations & How the Template Changes
- **Decrementing Frequencies (`AllOne`):** When frequencies can both increase and decrease by $1$, `minFreq` can drop or jump unpredictably if we only track an integer. Replace `freqMap` with a **doubly linked list of `Bucket` nodes** sorted by `freq`: `head.next` is always `minBucket`, and `tail.prev` is always `maxBucket`.
- **Bounded / Capped Frequencies:** If frequencies are capped at `maxFreqCap`, replace `HashMap<Integer, DoublyLinkedList>` with a flat array `Bucket[maxFreqCap + 1]` to eliminate integer boxing and hash lookups.
- **Two-Tier Admission (Window-LRU + Main-LFU):** Classic LFU suffers from *cache pollution* (old high-frequency items never leave, while new items get evicted at `freq = 1`). Putting a small LRU window in front of an LFU main segment filters one-hit wonders and admits candidates only when `candidate.freq > mainMinFreq`. Because admitted candidates can have `freq > mainMinFreq + 1`, `main` uses a `TreeMap` (or bucket DLL) rather than assuming `minFreq` increments by $1$.

## 6. Complexity Analysis
| Operation / Case | Time (Standard LFU) | Space | Notes |
| :--- | :---: | :---: | :--- |
| **`get(key)`** | $O(1)$ avg | $O(C)$ | Hash lookup + DLL unlink/link |
| **`put(key, val)`** | $O(1)$ avg | $O(C)$ | At most one eviction from `freqMap.get(minFreq)` |
| **Worst-case single `HashMap` op** | $O(C)$ | $O(C)$ | Hash collision / resize; $O(1)$ amortized |

## 7. Practice Problems

### Problem 1: Frequency-Tracked Key Min/Max Store (`Easy` | Pattern: `Frequency Map + Sorted Buckets`)

> **See also:** Warm-up variant of LeetCode 432 (All O`one Data Structure)

**Statement:**  
Design a store `FreqMinMaxStore` that tracks string keys and their positive integer counts:
- `increment(String key)`: Increases `key`'s count by $1$ (inserting it with count $1$ if absent).
- `decrement(String key)`: Decreases `key`'s count by $1$ if present; removes `key` entirely if its count reaches $0$.
- `getMaxKey()`: Returns any key with the highest count, or `""` if the store is empty.
- `getMinKey()`: Returns any key with the lowest count, or `""` if the store is empty.

**Examples:**
- **Example 1:** `increment("a")`, `increment("a")`, `increment("b")` -> `getMaxKey() = "a"`, `getMinKey() = "b"`.
- **Example 2:** `decrement("b")` (after Example 1) -> `"b"` is removed; `getMinKey() = "a"`.

**Constraints:**
- At most $10^5$ operations; keys are non-empty lowercase strings.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We need both key-to-frequency lookup and ordered frequency extremes (`min` and `max`).
2. **Data structure:** `HashMap<String, Integer>` for counts + `TreeMap<Integer, Set<String>>` for sorted frequency buckets.
3. **Algorithm sketch:** On `increment`/`decrement`, remove `key` from its old frequency set (deleting the bucket if empty), update `counts`, and add `key` to the new frequency set.

</details>

**Approach:**  
A `HashMap<String, Integer>` gives $O(1)$ access to a key's current frequency, while a `TreeMap<Integer, Set<String>>` keeps active frequencies sorted so `firstEntry()` and `lastEntry()` return the minimum and maximum frequency buckets in $O(\log F)$ time, where $F$ is the number of distinct frequencies.

```java
// dsa/problems/Design/FreqMinMaxStore.java
import java.util.*;

public class FreqMinMaxStore {
    private final Map<String, Integer> counts = new HashMap<>();
    private final TreeMap<Integer, Set<String>> buckets = new TreeMap<>();

    public void increment(String key) {
        int oldFreq = counts.getOrDefault(key, 0);
        int newFreq = oldFreq + 1;
        counts.put(key, newFreq);
        if (oldFreq > 0) {
            Set<String> oldSet = buckets.get(oldFreq);
            oldSet.remove(key);
            if (oldSet.isEmpty()) {
                buckets.remove(oldFreq);
            }
        }
        buckets.computeIfAbsent(newFreq, k -> new HashSet<>()).add(key);
    }

    public void decrement(String key) {
        Integer oldFreqObj = counts.get(key);
        if (oldFreqObj == null) return;
        int oldFreq = oldFreqObj;
        Set<String> oldSet = buckets.get(oldFreq);
        oldSet.remove(key);
        if (oldSet.isEmpty()) {
            buckets.remove(oldFreq);
        }
        if (oldFreq == 1) {
            counts.remove(key);
        } else {
            int newFreq = oldFreq - 1;
            counts.put(key, newFreq);
            buckets.computeIfAbsent(newFreq, k -> new HashSet<>()).add(key);
        }
    }

    public String getMaxKey() {
        if (buckets.isEmpty()) return "";
        return buckets.lastEntry().getValue().iterator().next();
    }

    public String getMinKey() {
        if (buckets.isEmpty()) return "";
        return buckets.firstEntry().getValue().iterator().next();
    }
}
```

**Dry Run:**  
1. `increment("a")`: `counts={"a":1}`, `buckets={1:{"a"}}`.
2. `increment("a")`: removes `"a"` from bucket `1` (bucket `1` deleted), `counts={"a":2}`, `buckets={2:{"a"}}`.
3. `increment("b")`: `counts={"a":2,"b":1}`, `buckets={1:{"b"}, 2:{"a"}}`.
4. `getMaxKey()` reads `lastEntry()` (`2` -> `"a"`). `getMinKey()` reads `firstEntry()` (`1` -> `"b"`).

**Complexity:**
- **Time:** $O(\log F)$ per `increment`, `decrement`, `getMaxKey`, and `getMinKey`, where $F \le \sqrt{2N}$ is the number of distinct active frequencies.
- **Space:** $O(U)$ where $U$ is the number of distinct active keys.

**Edge Cases Checklist:**
- [ ] `getMinKey()` / `getMaxKey()` on an empty store returns `""`
- [ ] `decrement(key)` on a missing key is a safe no-op
- [ ] `decrement(key)` from frequency `1` deletes both the key and an empty bucket `1`

**Follow-Up Variations:**
- *Strict $O(1)$ worst-case time:* Replace `TreeMap` with a doubly linked list of frequency buckets (see Problem 3).

**Also Solve:** [Problem 3: All-One $O(1)$ Inc/Dec String Tracker](#problem-3-all-one-o1-incdec-string-tracker-medium--pattern-o1-doubly-linked-frequency-buckets)

**Verified:** Unit tests (8 assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~36 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 2: $O(1)$ LFU Cache (`Medium` | Pattern: `HashMap + Doubly-Linked Frequency Buckets`)

> **See also:** LeetCode 460 (LFU Cache)

**Statement:**  
Implement an `LFUCache(int capacity)` supporting:
- `int get(int key)`: Return the value associated with `key` if present (and increment its access frequency), or `-1` otherwise.
- `void put(int key, int value)`: Insert or update `(key, value)` and increment its access frequency (or initialize it to `1` if new). If inserting a new key exceeds `capacity`, evict the least frequently used key; if multiple keys share the minimum frequency, evict the least recently used among them.

Both operations must run in $O(1)$ average time.

**Examples:**
- **Example 1:** `cap = 2`; `put(1,1)`, `put(2,2)`, `get(1) -> 1`, `put(3,3)` (evicts `2`), `get(2) -> -1`, `get(3) -> 3`, `put(4,4)` (both `1` and `3` have freq `2`; `1` is LRU -> evicts `1`).
- **Example 2:** `cap = 0`; `put(1,1)`, `get(1) -> -1`.

**Constraints:**
- $0 \le \text{capacity} \le 10^4$, $0 \le \text{key}, \text{value} \le 10^5$, at most $2 \cdot 10^5$ calls.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need $O(1)$ key lookup, $O(1)$ frequency promotion, and $O(1)$ tie-broken eviction.
2. **Data structure:** `HashMap<Integer, Node>` + `HashMap<Integer, DoublyLinkedList>` + `int minFreq`.
3. **Algorithm sketch:** Each `DoublyLinkedList` keeps MRU at `head.next` and LRU at `tail.prev`. Evict `freqMap.get(minFreq).removeLast()`.

</details>

**Approach:**  
Each `Node` stores `key`, `val`, and `freq`, and lives inside the `DoublyLinkedList` corresponding to `freq`. On `get` or `put` hit, `touch(node)` unlinks `node` from `freqMap.get(f)`, deletes bucket `f` if empty (advancing `minFreq` to `f + 1` if `minFreq == f`), increments `node.freq`, and prepends `node` to bucket `f + 1`. On a miss when `keyMap.size() == capacity`, we remove `tail.prev` from `freqMap.get(minFreq)` and insert the new node at frequency `1`, resetting `minFreq = 1`.

```java
// dsa/problems/Design/LFUCache.java
// Uses the exact LFUCacheTemplate structure from Section 4
public class LFUCache extends LFUCacheTemplate {
    public LFUCache(int capacity) {
        super(capacity);
    }
}
```
*(See [Section 4](#4-the-templates) for the complete `LFUCacheTemplate` implementation.)*

**Dry Run:**  
`cap = 2`:
1. `put(1,1)` -> `keyMap={1:(1,f1)}`, `freqMap={1:[1]}`, `minFreq=1`.
2. `put(2,2)` -> `freqMap={1:[2,1]}`, `minFreq=1`.
3. `get(1)` -> `1` moves to `freqMap={1:[2], 2:[1]}`, `minFreq=1`, returns `1`.
4. `put(3,3)` -> full! Evicts `tail.prev` of `minFreq=1` (`2`). Inserts `3` at `freq=1`, `minFreq=1`. `freqMap={1:[3], 2:[1]}`.

**Complexity:**
- **Time:** $O(1)$ average for `get` and `put`.
- **Space:** $O(\text{capacity})$ for `keyMap` and `freqMap`.

**Edge Cases Checklist:**
- [ ] `capacity == 0`: `put` returns immediately without inserting; `get` returns `-1`
- [ ] Updating an existing key via `put` counts as an access (increments frequency)
- [ ] Updating `minFreq` only when the emptied bucket was `minFreq`

**Follow-Up Variations:**
- *Thread-safe LFU:* Partition into striped shards or protect `keyMap` + `freqMap` under a `ReentrantReadWriteLock` (note: even `get` mutates recency/frequency, so `get` requires a write lock or buffered frequency updates).

**Also Solve:** [00: LRU Cache](./00-lru-cache.md)

**Verified:** Unit tests (8 assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~19 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 3: All-One $O(1)$ Inc/Dec String Tracker (`Medium` | Pattern: `$O(1)$ Doubly-Linked Frequency Buckets`)

> **See also:** LeetCode 432 (All O`one Data Structure)

**Statement:**  
Design a data structure `AllOne` that maintains string keys with positive counts in **strict $O(1)$ average time** per operation:
- `inc(String key)`: Increment `key`'s count by $1$ (or insert with count $1$).
- `dec(String key)`: Decrement `key`'s count by $1$; if it reaches $0$, remove `key`.
- `getMaxKey()`: Return any key with the maximum count, or `""` if empty.
- `getMinKey()`: Return any key with the minimum count, or `""` if empty.

**Examples:**
- **Example 1:** `inc("hello")`, `inc("hello")`, `getMaxKey() -> "hello"`, `getMinKey() -> "hello"`, `inc("leet")`, `getMaxKey() -> "hello"`, `getMinKey() -> "leet"`.
- **Example 2:** `dec("leet")` -> `getMinKey() -> "hello"`.

**Constraints:**
- Up to $5 \cdot 10^4$ calls; keys are lowercase English strings of length $\le 10$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Both `inc` and `dec` change frequency by $\pm 1$, and we need $O(1)$ access to both `min` and `max` buckets.
2. **Data structure:** A doubly linked list of `Bucket(freq, LinkedHashSet<String>)` ordered by increasing `freq`, plus `HashMap<String, Bucket>`.
3. **Algorithm sketch:** On `inc`, move `key` to `cur.next` (creating a `cur.freq + 1` bucket if `cur.next.freq != cur.freq + 1`). On `dec`, move `key` to `cur.prev` (creating `cur.freq - 1` if needed). Remove `cur` if its key set becomes empty.

</details>

**Approach:**  
Instead of a `TreeMap` ($O(\log F)$), we link frequency `Bucket` nodes directly in ascending `freq` order between dummy `head` ($0$) and `tail` ($\infty$). Because `inc` and `dec` only step by $\pm 1$, the target bucket is always either `cur.next` / `cur.prev` or immediately adjacent where a new bucket is spliced in $O(1)$ time. Using `LinkedHashSet<String>` inside each bucket guarantees $O(1)$ `.iterator().next()` for `getMinKey()` (`head.next`) and `getMaxKey()` (`tail.prev`).

```java
// dsa/problems/Design/AllOne.java
import java.util.*;

public class AllOne {
    private static final class Bucket {
        final int freq;
        final Set<String> keys = new LinkedHashSet<>();
        Bucket prev, next;

        Bucket(int freq) {
            this.freq = freq;
        }
    }

    private final Bucket head = new Bucket(0);
    private final Bucket tail = new Bucket(Integer.MAX_VALUE);
    private final Map<String, Bucket> keyToBucket = new HashMap<>();

    public AllOne() {
        head.next = tail;
        tail.prev = head;
    }

    public void inc(String key) {
        Bucket cur = keyToBucket.get(key);
        if (cur == null) {
            Bucket first = head.next;
            if (first == tail || first.freq != 1) {
                first = insertAfter(head, new Bucket(1));
            }
            first.keys.add(key);
            keyToBucket.put(key, first);
        } else {
            int nextFreq = cur.freq + 1;
            Bucket nxt = cur.next;
            if (nxt == tail || nxt.freq != nextFreq) {
                nxt = insertAfter(cur, new Bucket(nextFreq));
            }
            nxt.keys.add(key);
            keyToBucket.put(key, nxt);
            cur.keys.remove(key);
            if (cur.keys.isEmpty()) {
                removeBucket(cur);
            }
        }
    }

    public void dec(String key) {
        Bucket cur = keyToBucket.get(key);
        if (cur == null) return;
        if (cur.freq == 1) {
            keyToBucket.remove(key);
        } else {
            int prevFreq = cur.freq - 1;
            Bucket prv = cur.prev;
            if (prv == head || prv.freq != prevFreq) {
                prv = insertAfter(cur.prev, new Bucket(prevFreq));
            }
            prv.keys.add(key);
            keyToBucket.put(key, prv);
        }
        cur.keys.remove(key);
        if (cur.keys.isEmpty()) {
            removeBucket(cur);
        }
    }

    public String getMaxKey() {
        if (tail.prev == head) return "";
        return tail.prev.keys.iterator().next();
    }

    public String getMinKey() {
        if (head.next == tail) return "";
        return head.next.keys.iterator().next();
    }

    private Bucket insertAfter(Bucket prev, Bucket node) {
        node.next = prev.next;
        node.prev = prev;
        prev.next.prev = node;
        prev.next = node;
        return node;
    }

    private void removeBucket(Bucket node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
        node.prev = null;
        node.next = null;
    }
}
```

**Dry Run:**  
1. `inc("hello")` -> splices `Bucket(1, {"hello"})` after `head`.
2. `inc("hello")` -> splices `Bucket(2, {"hello"})` after `Bucket(1)`, removes empty `Bucket(1)`.
3. `inc("leet")` -> splices `Bucket(1, {"leet"})` after `head`. List: `head <-> B(1,{"leet"}) <-> B(2,{"hello"}) <-> tail`.
4. `getMaxKey()` -> `tail.prev` -> `"hello"`; `getMinKey()` -> `head.next` -> `"leet"`.

**Complexity:**
- **Time:** $O(1)$ average for all four operations.
- **Space:** $O(U)$ where $U$ is the number of distinct active keys.

**Edge Cases Checklist:**
- [ ] Empty structure (`head.next == tail`) returns `""` for both `getMaxKey` and `getMinKey`
- [ ] Removing `cur` only after reading `cur.next` / `cur.prev`
- [ ] `dec` on a key with frequency `1` removes it from `keyToBucket` without creating a `Bucket(0)`

**Follow-Up Variations:**
- *Arbitrary delta `add(key, delta)`:* Cannot assume adjacency; fall back to `TreeMap` ($O(\log F)$) or skip list.

**Also Solve:** [Problem 1: Frequency-Tracked Key Min/Max Store](#problem-1-frequency-tracked-key-minmax-store-easy--pattern-frequency-map--sorted-buckets)

**Verified:** Unit tests (7 assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~20 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Frequency-Capped Array-Bucket LFU Cache (`Hard` | Pattern: `Bounded-Frequency Array Buckets`)

> **See also:** Hardware/kernel cache variation of LFU with saturating counters

**Statement:**  
Design `CappedLFUCache(int capacity, int maxFreqCap)` where each cached key's access counter starts at `1` and increments by `1` on every `get` or `put` hit, **saturating** at `maxFreqCap` (i.e., `newFreq = Math.min(maxFreqCap, oldFreq + 1)`). When capacity is exceeded, evict the key with the lowest frequency, breaking ties by least recently used.

Optimize out the `HashMap<Integer, DoublyLinkedList>` boxing overhead by indexing buckets directly in an array.

**Examples:**
- **Example 1:** `cap = 2, maxFreqCap = 3`; `put(1, 10)`, `get(1)` x3 (freq saturates at `3`), `put(2, 20)`, `get(2)` x2 (freq saturates at `3`, `2` is now MRU at freq `3`), `put(3, 30)` -> evicts `1` (LRU among freq `3`), `get(1) -> -1`, `get(2) -> 20`.

**Constraints:**
- $0 \le \text{capacity} \le 10^4$, $1 \le \text{maxFreqCap} \le 2000$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Frequencies are bounded in `[1, maxFreqCap]`.
2. **Data structure:** `Bucket[] buckets = new Bucket[maxFreqCap + 1]` + `HashMap<Integer, Node>`.
3. **Algorithm sketch:** Beware of `oldFreq == maxFreqCap`: when `newFreq == oldFreq`, the node stays in the same bucket (moving to MRU), so `minFreq` does not advance past `maxFreqCap`.

</details>

**Approach:**  
Replacing `freqMap` with a pre-allocated `Bucket[]` array eliminates `Integer` boxing and hash lookups on every `touch`. On `touch(node)`, `newFreq = Math.min(maxFreqCap, oldFreq + 1)`. Only when `oldFreq == minFreq && buckets[oldFreq].size == 0 && newFreq > oldFreq` does `minFreq` advance to `newFreq`.

```java
// dsa/problems/Design/CappedLFUCache.java
import java.util.HashMap;
import java.util.Map;

public class CappedLFUCache {
    private static final class Node {
        final int key;
        int val;
        int freq = 1;
        Node prev, next;
        Node(int key, int val) { this.key = key; this.val = val; }
    }

    private static final class Bucket {
        final Node head = new Node(-1, -1);
        final Node tail = new Node(-1, -1);
        int size;

        Bucket() { head.next = tail; tail.prev = head; }

        void addFirst(Node n) {
            n.next = head.next;
            n.prev = head;
            head.next.prev = n;
            head.next = n;
            size++;
        }

        void remove(Node n) {
            n.prev.next = n.next;
            n.next.prev = n.prev;
            n.prev = null;
            n.next = null;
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
    private final int maxFreqCap;
    private final Map<Integer, Node> keyMap = new HashMap<>();
    private final Bucket[] buckets;
    private int minFreq;

    public CappedLFUCache(int capacity, int maxFreqCap) {
        this.capacity = capacity;
        this.maxFreqCap = Math.max(1, maxFreqCap);
        this.buckets = new Bucket[this.maxFreqCap + 1];
        for (int i = 1; i <= this.maxFreqCap; i++) {
            buckets[i] = new Bucket();
        }
    }

    public int get(int key) {
        Node node = keyMap.get(key);
        if (node == null) return -1;
        touch(node);
        return node.val;
    }

    public void put(int key, int value) {
        if (capacity == 0) return;
        Node existing = keyMap.get(key);
        if (existing != null) {
            existing.val = value;
            touch(existing);
            return;
        }
        if (keyMap.size() == capacity) {
            Node evicted = buckets[minFreq].removeLast();
            keyMap.remove(evicted.key);
        }
        Node fresh = new Node(key, value);
        keyMap.put(key, fresh);
        buckets[1].addFirst(fresh);
        minFreq = 1;
    }

    private void touch(Node node) {
        int oldFreq = node.freq;
        int newFreq = Math.min(maxFreqCap, oldFreq + 1);
        buckets[oldFreq].remove(node);
        if (oldFreq == minFreq && buckets[oldFreq].size == 0 && newFreq > oldFreq) {
            minFreq = newFreq;
        }
        node.freq = newFreq;
        buckets[newFreq].addFirst(node);
    }
}
```

**Dry Run:**  
`cap=2, maxFreqCap=3`:
1. `put(1,10)` -> `buckets[1]:[1]`, `minFreq=1`.
2. `get(1)` x3 -> `1` moves `1 -> 2 -> 3`, `minFreq` becomes `3`; third `get(1)` sees `oldFreq=3, newFreq=3`, keeps `1` in `buckets[3]` at MRU, `minFreq=3`.
3. `put(2,20)` -> `buckets[1]:[2]`, `minFreq=1`.
4. `get(2)` x2 -> `2` moves `1 -> 2 -> 3`, `minFreq=3`. `buckets[3]: [2, 1]`.
5. `put(3,30)` -> evicts `tail.prev` of `buckets[3]` (`1`), inserts `3` into `buckets[1]`, `minFreq=1`.

**Complexity:**
- **Time:** $O(1)$ average per `get` and `put` (faster constant factor than `freqMap`).
- **Space:** $O(\text{capacity} + \text{maxFreqCap})$.

**Edge Cases Checklist:**
- [ ] `maxFreqCap == 1`: degenerates cleanly into an LRU cache!
- [ ] Touching a key already at `maxFreqCap` still moves it to MRU of `buckets[maxFreqCap]`

**Follow-Up Variations:**
- *Periodic halving (LFU Aging):* Every $K$ accesses, shift all frequencies right by $1$ (`f >>> 1`) so stale hot keys can eventually be evicted.

**Also Solve:** [Problem 5: Two-Tier Window-LRU + Main-LFU Cache](#problem-5-two-tier-window-lru--main-lfu-cache-hard--pattern-window-lru--main-lfu-admission)

**Verified:** Unit tests (2 assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~10 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Two-Tier Window-LRU + Main-LFU Cache (`Hard` | Pattern: `Window-LRU + Main-LFU Admission`)

> **See also:** Simplified deterministic model of W-TinyLFU (Caffeine cache admission)

**Statement:**  
Design `TwoTierCache(int windowCap, int mainCap)` combining a small **Window LRU** segment (`windowCap >= 1`) and a **Main LFU** segment (`mainCap >= 1`):
- New keys enter the MRU end of `window` with `freq = 1`.
- Hits (`get` or `put` on an existing key) in `window` increment `freq` and move the node to MRU of `window`. Hits in `main` increment `freq` and update its LFU bucket.
- When `window` exceeds `windowCap`, pop the LRU `candidate` from `window`:
  - If `main` has fewer than `mainCap` items, admit `candidate` into `main` at `candidate.freq`.
  - Otherwise, compare `candidate.freq` against `main`'s minimum frequency `mainMinFreq`: if `candidate.freq > mainMinFreq`, evict the LRU item of `mainMinFreq` from `main` and admit `candidate`; otherwise, reject `candidate`.

**Examples:**
- **Example 1:** `windowCap = 2, mainCap = 2`: `put(1,10)`, `put(2,20)`, `get(1)` (`1` has `freq=2`), `put(3,30)` (evicts `2` with `freq=1` -> admitted to `main`), `put(4,40)` (evicts `1` with `freq=2` -> admitted to `main`). Now `main` has `{2(f=1), 1(f=2)}`. `put(5,50)` evicts `3(f=1)` from `window`; since `1 <= mainMinFreq(1)`, `3` is rejected -> `get(3) = -1`, `get(2) = 20`.

**Constraints:**
- $1 \le \text{windowCap}, \text{mainCap} \le 10^4$, up to $10^5$ operations.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Candidates entering `main` can have `freq > 1`, so `main`'s minimum frequency can jump by more than $+1$ on eviction + admission.
2. **Data structure:** Single `HashMap<Integer, Node>` + `DLL window` + `TreeMap<Integer, DLL> mainFreqMap`.
3. **Algorithm sketch:** `mainFreqMap.firstKey()` always gives the exact `mainMinFreq` in $O(\log F)$ without stale-pointer bugs.

</details>

**Approach:**  
Why can't `main` use a simple `int mainMinFreq` like standard LFU? Because an admitted `candidate` might have `freq = 5` while `main` has items at `freq = 3` and `freq = 4`; evicting the last item at `3` would leave `mainMinFreq` at `4`, not `3 + 1` or `5`. Using `TreeMap<Integer, DLL> mainFreqMap` guarantees `firstKey()` is always exact in $O(\log F)$ time (where $F$ is the number of distinct frequencies in `main`).

```java
// dsa/problems/Design/TwoTierCache.java
import java.util.HashMap;
import java.util.Map;
import java.util.TreeMap;

public class TwoTierCache {
    private static final class Node {
        final int key;
        int val;
        int freq;
        boolean inMain;
        Node prev, next;

        Node(int key, int val, int freq) {
            this.key = key;
            this.val = val;
            this.freq = freq;
        }
    }

    private static final class DLL {
        final Node head = new Node(-1, -1, 0);
        final Node tail = new Node(-1, -1, 0);
        int size;

        DLL() { head.next = tail; tail.prev = head; }

        void addFirst(Node n) {
            n.next = head.next;
            n.prev = head;
            head.next.prev = n;
            head.next = n;
            size++;
        }

        void remove(Node n) {
            n.prev.next = n.next;
            n.next.prev = n.prev;
            n.prev = null;
            n.next = null;
            size--;
        }

        Node removeLast() {
            if (size == 0) return null;
            Node last = tail.prev;
            remove(last);
            return last;
        }
    }

    private final int windowCap;
    private final int mainCap;
    private final DLL window = new DLL();
    private final Map<Integer, Node> map = new HashMap<>();
    private final TreeMap<Integer, DLL> mainFreqMap = new TreeMap<>();
    private int mainSize;

    public TwoTierCache(int windowCap, int mainCap) {
        this.windowCap = windowCap;
        this.mainCap = mainCap;
    }

    public int get(int key) {
        Node node = map.get(key);
        if (node == null) return -1;
        if (!node.inMain) {
            node.freq++;
            window.remove(node);
            window.addFirst(node);
        } else {
            touchMain(node);
        }
        return node.val;
    }

    public void put(int key, int value) {
        Node existing = map.get(key);
        if (existing != null) {
            existing.val = value;
            if (!existing.inMain) {
                existing.freq++;
                window.remove(existing);
                window.addFirst(existing);
            } else {
                touchMain(existing);
            }
            return;
        }

        Node fresh = new Node(key, value, 1);
        fresh.inMain = false;
        map.put(key, fresh);
        window.addFirst(fresh);

        if (window.size > windowCap) {
            Node candidate = window.removeLast();
            if (mainSize < mainCap) {
                admitToMain(candidate);
            } else {
                int mainMinFreq = mainFreqMap.firstKey();
                if (candidate.freq > mainMinFreq) {
                    DLL minBucket = mainFreqMap.get(mainMinFreq);
                    Node evicted = minBucket.removeLast();
                    map.remove(evicted.key);
                    mainSize--;
                    if (minBucket.size == 0) {
                        mainFreqMap.remove(mainMinFreq);
                    }
                    admitToMain(candidate);
                } else {
                    map.remove(candidate.key);
                }
            }
        }
    }

    private void admitToMain(Node node) {
        node.inMain = true;
        mainFreqMap.computeIfAbsent(node.freq, k -> new DLL()).addFirst(node);
        mainSize++;
    }

    private void touchMain(Node node) {
        int f = node.freq;
        DLL oldBucket = mainFreqMap.get(f);
        oldBucket.remove(node);
        if (oldBucket.size == 0) {
            mainFreqMap.remove(f);
        }
        node.freq = f + 1;
        mainFreqMap.computeIfAbsent(node.freq, k -> new DLL()).addFirst(node);
    }
}
```

**Dry Run:**  
`windowCap = 2, mainCap = 2`:
- `put(1,10)`, `put(2,20)`, `get(1)` -> `window = [1(f=2), 2(f=1)]`.
- `put(3,30)` -> `window` pops `2(f=1)`, `mainSize < 2` -> `2` admitted to `main`.
- `put(4,40)` -> `window` pops `1(f=2)`, `mainSize < 2` -> `1` admitted to `main`. `mainFreqMap = {1:[2], 2:[1]}`.
- `put(5,50)` -> `window` pops `3(f=1)`. `mainMinFreq = 1`; `1 > 1` is false -> `3` is dropped from `map`.

**Complexity:**
- **Time:** $O(1)$ for `window` operations, $O(\log F)$ for `main` operations where $F$ is distinct frequencies in `main`.
- **Space:** $O(\text{windowCap} + \text{mainCap})$.

**Edge Cases Checklist:**
- [ ] Rejected `candidate` must be removed from `map` so `get(candidate.key)` returns `-1`
- [ ] `put` on an existing key in `window` or `main` updates value, increments `freq`, and never triggers eviction

**Follow-Up Variations:**
- *Count-Min Sketch frequency filter (production W-TinyLFU):* Instead of keeping `freq` only on cached nodes, use a compact 4-bit Count-Min Sketch so even previously evicted keys retain approximate frequency history.

**Also Solve:** [00: LRU Cache (Problem 4: Segmented LRU)](./00-lru-cache.md#problem-4-probation-protected-segmented-lru-cache-medium--pattern-two-level-segmented-lru-slru)

**Verified:** Unit tests (2 assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~10 ms` for 100k ops, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Forgetting `capacity == 0` guard in `put` | `NullPointerException` on `freqMap.get(minFreq)` | Return early in `put` if `capacity == 0` |
| Not removing `evicted.key` from `keyMap` | Stale hits after eviction; cache exceeds capacity | Always `keyMap.remove(evicted.key)` on eviction |
| Advancing `minFreq` unconditionally on `touch` | `NullPointerException` when `minFreq` points to an empty/missing bucket | Only set `minFreq = f + 1` when `f == minFreq` **and** bucket `f` became empty |
| Using `PriorityQueue<Node>` with `remove(node)` | $O(N)$ per `get`/`put` -> TLE on $10^5$ ops | Use `HashMap` + doubly-linked frequency buckets |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does standard LFU not need to search for the new minFreq after an eviction?</summary>

Because an eviction only happens when inserting a **brand-new** key, whose initial frequency is always `1`. Therefore, immediately after evicting from `minFreq`, `minFreq` is unconditionally reset to `1`.

</details>

<details>
<summary>2. What is cache pollution in LFU, and how do production caches solve it?</summary>

If a key receives a burst of accesses early on and then goes cold, its high frequency prevents it from being evicted while newly arriving keys at `freq = 1` are immediately evicted. Production caches like Caffeine use **W-TinyLFU** (a small LRU admission window + frequency aging/halving) or **SLRU** to let cold heavy hitters decay.

</details>

<details>
<summary>3. Why use LinkedHashSet instead of HashSet inside AllOne's Bucket?</summary>

In Java, iterating a `HashSet` whose table capacity grew large and then shrunk scans empty hash table slots, taking $O(\text{tableCapacity})$ even to fetch `.iterator().next()`. `LinkedHashSet` threads a doubly linked list through active entries, so `.iterator().next()` is strictly $O(1)$.

</details>

## 10. Quick Revise Card
- **Recognise:** "Evict least frequent, tie-break by LRU, $O(1)$ per op."
- **Core Template (~10 lines):**
```java
// On touch(node):
oldList.remove(node);
if (oldList.size == 0) {
    freqMap.remove(f);
    if (minFreq == f) minFreq = f + 1;
}
node.freq = f + 1;
freqMap.computeIfAbsent(node.freq, k -> new DoublyLinkedList()).addFirst(node);
```
- **Complexity:** Time $O(1)$ avg | Space $O(C)$
- **Three Pitfalls:** (1) `capacity == 0` check (2) `minFreq = 1` on new insert (3) `keyMap.remove(evicted.key)` on eviction.
- **60-Second Spoken Recap:** "Standard LFU pairs a `keyMap` to nodes with a `freqMap` mapping each frequency to an LRU doubly linked list, plus a `minFreq` integer. Accessing a key promotes it from bucket `f` to `f + 1` and advances `minFreq` if bucket `f` was `minFreq` and emptied. Inserting a new key evicts `tail.prev` of `minFreq` when full and resets `minFreq` to `1`."
- **Flashcards:**
  - **Q1:** What breaks ties in LFU? **A1:** LRU order within the `minFreq` bucket (`tail.prev`).
  - **Q2:** When does `minFreq` increase? **A2:** Only when touching a node in `minFreq` empties that bucket (`minFreq = f + 1`).
  - **Q3:** When does `minFreq` decrease? **A3:** On inserting a new key (`minFreq = 1`), or in `AllOne` when `dec` moves a key down.
  - **Q4:** Why does `AllOne` link `Bucket` nodes instead of using `HashMap<Integer, Bucket>`? **A4:** So `head.next` and `tail.prev` give $O(1)$ min and max buckets even when `dec` reduces frequencies.
  - **Q5:** What happens if `TreeMap` is used for `freqMap`? **A5:** Operations become $O(\log F)$ instead of $O(1)$.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)
- [00: LRU Cache](./00-lru-cache.md)

---

**Navigation:** [<- Previous](./00-lru-cache.md) | [Module Index](./README.md) | [Next ->](./02-min-stack-and-max-stack.md)
