# LRU Cache

> Combine an $O(1)$ `HashMap` lookup index with an $O(1)$ doubly linked list recency order so every `get`, `put`, and eviction runs in constant time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Module 05: Hashing](../05-hashing/README.md), [Module 09: Linked Lists](../09-linked-lists/README.md) |
| **Estimated Time** | 45–60 min |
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
- **Definition:** A **Least Recently Used (LRU) Cache** is a bounded key-value store that tracks access recency and evicts the item that has gone untouched for the longest time when capacity is exceeded.
- **Problem-Statement Signals:**
  - *"Fixed capacity `C`; evict the least recently used key when full"* -> classic LRU eviction policy.
  - *"Both `get(key)` and `put(key, val)` must run in $O(1)$ average time"* -> rules out scanning a list ($O(N)$) or using a `TreeMap` ($O(\log N)$).
  - *"`get` counts as a recent use"* -> read hits must promote the node to the most-recent position.
  - *Constraint cue:* $N \le 10^5$ operations on capacity $C \le 10^4$ requires $O(1)$ per operation.

## 2. Core Idea & Intuition
No single standard structure gives both $O(1)$ key lookup and $O(1)$ arbitrary-position move-to-front:
- A `HashMap` gives $O(1)$ lookup, but no ordering.
- A doubly linked list gives $O(1)$ insertion, removal, and move-to-front *if you already hold the node reference*, but $O(N)$ search.

Pairing them solves both: the `HashMap<K, Node>` stores direct pointers into the doubly linked list. Using two **dummy sentinel nodes** (`head` for MRU side, `tail` for LRU side) eliminates every `null` check when unlinking or inserting.

```
HashMap:  key 1 -> [Node 1]    key 2 -> [Node 2]    key 3 -> [Node 3]
                      |                    |                    |
                      v                    v                    v
DLL:   [head] <-> [Node 3 (MRU)] <-> [Node 1] <-> [Node 2 (LRU)] <-> [tail]
                                                     ^
                                             evict tail.prev
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `HashMap<Integer, Node>` | Key-to-node $O(1)$ index | $O(1)$ avg | Must remove evicted `victim.key` from map |
| Custom `Node` (`prev`, `next`) | Doubly linked list recency order | $O(1)$ | Always use `head`/`tail` sentinels to avoid `null` edge cases |
| `LinkedHashMap(cap, 0.75f, true)` | Built-in access-order map | $O(1)$ avg | Not thread-safe; override `removeEldestEntry` for auto-eviction |
| `java.util.LinkedList<T>` | Standard doubly linked list | $O(N)$ `remove(Object)` | **Do not use** for LRU—no $O(1)$ node-handle unlink |

> For thread-safe striped locking and `ReadWriteLock` eviction patterns, see [LLD: LRU and LFU Cache Implementation](../../09-system-design/12-low-level-design/05-lru-and-lfu-cache-implementation.md).

## 4. The Template(s)
```java
// dsa/templates/LruCacheTemplate.java
public class LruCacheTemplate {
    private static final class Node {
        int key, val;
        Node prev, next;
        Node(int key, int val) { this.key = key; this.val = val; }
    }

    private final int capacity;
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0, 0);
    private final Node tail = new Node(0, 0);

    public LruCacheTemplate(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        Node node = map.get(key);
        if (node == null) return -1;
        unlink(node);
        insertFront(node);
        return node.val;
    }

    public void put(int key, int value) {
        Node node = map.get(key);
        if (node != null) {
            node.val = value;
            unlink(node);
            insertFront(node);
            return;
        }
        if (map.size() == capacity) {
            Node victim = tail.prev;
            unlink(victim);
            map.remove(victim.key);
        }
        Node fresh = new Node(key, value);
        map.put(key, fresh);
        insertFront(fresh);
    }

    private void unlink(Node n) {
        n.prev.next = n.next;
        n.next.prev = n.prev;
    }

    private void insertFront(Node n) {
        n.next = head.next;
        n.prev = head;
        head.next.prev = n;
        head.next = n;
    }
}
```

## 5. Variations & How the Template Changes
- **TTL Expiration:** Store `long expireAt` on each `Node`. Check `node.expireAt <= now` on `get` (lazy expiry) and purge expired entries before capacity eviction on `put`.
- **Segmented LRU (SLRU):** Split into two LRU queues (`probation` + `protected`). New keys enter `probation`; a hit promotes to `protected`, demoting `protected`'s LRU back to `probation` when full.
- **Weight-Bounded LRU:** Replace `map.size() == capacity` with a `while (totalWeight > maxWeight)` eviction loop, guarding against single items heavier than `maxWeight`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(1)$ | $O(C)$ | Direct map hit + constant pointer relinking |
| **Average** | $O(1)$ | $O(C)$ | Uniform hash distribution |
| **Worst** | $O(N)$ | $O(C)$ | Hash collisions in `HashMap` (mitigated by JDK 8+ treeification to $O(\log C)$) |

## 7. Practice Problems

### Problem 1: Access-Ordered Cache via `LinkedHashMap` (`Easy` | Pattern: `LinkedHashMap Access-Order`)

> **See also:** LeetCode 146 — LRU Cache (standard library implementation)

**Statement:**  
Design a fixed-capacity integer key-value cache supporting `get(key)` (returns value or `-1` if absent) and `put(key, value)` (inserts or updates, evicting the least recently used entry when capacity is exceeded). Use Java's `LinkedHashMap` in access-order mode.

**Examples:**
- **Example 1:** `cap = 2; put(1, 1); put(2, 2); get(1) -> 1; put(3, 3); get(2) -> -1` (*Explanation: `get(1)` makes key `1` most recent, so `put(3, 3)` evicts key `2`.*)
- **Example 2:** `cap = 1; put(1, 10); put(2, 20); get(1) -> -1; get(2) -> 20` (*Explanation: capacity 1 evicts key `1` immediately.*)

**Constraints:**
- $1 \le \text{capacity} \le 10^4$
- $0 \le \text{key}, \text{value} \le 10^5$
- Up to $10^5$ calls to `get` and `put`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Java's `LinkedHashMap` already maintains an internal doubly linked list over its entries.
2. **Data structure:** `new LinkedHashMap<>(16, 0.75f, true)` sets `accessOrder = true`.
3. **Algorithm sketch:** Override `removeEldestEntry(Map.Entry<Integer, Integer> eldest)` to return `size() > capacity`.

</details>

**Approach:**  
`LinkedHashMap` with `accessOrder = true` automatically moves an entry to the tail of its internal doubly linked list on both `get` and `put`. Overriding `removeEldestEntry` lets `put` evict the head (eldest) entry in $O(1)$ whenever `size() > capacity`.

```java
// dsa/design/Design00LruCacheTest.java — LinkedHashLruCache
static class LinkedHashLruCache {
    private final LinkedHashMap<Integer, Integer> map;

    LinkedHashLruCache(int capacity) {
        this.map = new LinkedHashMap<>(16, 0.75f, true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
                return size() > capacity;
            }
        };
    }

    public int get(int key) {
        return map.getOrDefault(key, -1);
    }

    public void put(int key, int value) {
        map.put(key, value);
    }
}
```

**Dry Run:**  
`cap = 2`: `put(1, 1)` -> `[1=1]`. `put(2, 2)` -> `[1=1, 2=2]`. `get(1)` moves `1` to tail -> `[2=2, 1=1]`, returns `1`. `put(3, 3)` -> size becomes `3 > 2`, `removeEldestEntry` removes `2=2` -> `[1=1, 3=3]`.

**Complexity:**
- **Time:** $O(1)$ average per `get` and `put`.
- **Space:** $O(\text{capacity})$ for the map entries.

**Edge Cases Checklist:**
- [ ] Capacity of `1`
- [ ] Updating an existing key's value when cache is full (must not evict!)
- [ ] Calling `get` on a missing key (`-1`, no state change)

**Follow-Up Variations:**
- *Avoid `LinkedHashMap` in interviews:* Build the `HashMap` + doubly linked list directly (Problem 2).

**Also Solve:** [Module 05: Hashing](../05-hashing/README.md)

**Verified:** Unit tests (`6` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 2: Custom Doubly-Linked-List LRU Cache (`Easy` | Pattern: `HashMap + Doubly Linked List`)

> **See also:** LeetCode 146 — LRU Cache

**Statement:**  
Implement an $O(1)$ LRU cache without using `LinkedHashMap`. Support `get(key)` and `put(key, value)` for integer keys and values, returning `-1` on a miss.

**Examples:**
- **Example 1:** `cap = 2; put(1, 1); put(2, 2); get(1) -> 1; put(3, 3); get(2) -> -1; put(4, 4); get(1) -> -1; get(3) -> 3` (*Explanation: Evictions target `2`, then `1`.*)
- **Example 2:** `cap = 2; put(2, 1); put(2, 2); get(2) -> 2` (*Explanation: Updating an existing key refreshes its recency without growing size.*)

**Constraints:**
- $1 \le \text{capacity} \le 10^4$
- Up to $10^5$ operations

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need $O(1)$ lookup AND $O(1)$ unlink/promote.
2. **Data structure:** `HashMap<Integer, Node>` + doubly linked list with sentinel `head` and `tail`.
3. **Algorithm sketch:** On `get`, unlink and insert after `head`. On `put`, update-and-promote if present; otherwise evict `tail.prev` if full, then insert after `head`.

</details>

**Approach:**  
Dummy `head` and `tail` sentinels guarantee that every real node always has non-null `prev` and `next` neighbors. That reduces `unlink` and `insertFront` to 4 pointer assignments each with zero conditional branches.

```java
// dsa/design/Design00LruCacheTest.java — CustomLruCache
static class CustomLruCache {
    private static final class Node {
        int key, val;
        Node prev, next;
        Node(int key, int val) { this.key = key; this.val = val; }
    }

    private final int capacity;
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0, 0);
    private final Node tail = new Node(0, 0);

    CustomLruCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        Node node = map.get(key);
        if (node == null) return -1;
        moveToFront(node);
        return node.val;
    }

    public void put(int key, int value) {
        Node node = map.get(key);
        if (node != null) {
            node.val = value;
            moveToFront(node);
            return;
        }
        if (map.size() == capacity) {
            Node lru = tail.prev;
            unlink(lru);
            map.remove(lru.key);
        }
        Node fresh = new Node(key, value);
        map.put(key, fresh);
        insertFront(fresh);
    }

    private void moveToFront(Node node) {
        unlink(node);
        insertFront(node);
    }

    private void unlink(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void insertFront(Node node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }
}
```

**Dry Run:**  
`cap = 2`: `put(1,1)` -> `head <-> (1,1) <-> tail`. `put(2,2)` -> `head <-> (2,2) <-> (1,1) <-> tail`. `get(1)` -> unlinks `(1,1)` and inserts front -> `head <-> (1,1) <-> (2,2) <-> tail`. `put(3,3)` -> `tail.prev` is `(2,2)`; unlinks it, removes `2` from `map`, inserts `(3,3)` at front.

**Complexity:**
- **Time:** $O(1)$ average per `get` and `put`.
- **Space:** $O(\text{capacity})$.

**Edge Cases Checklist:**
- [ ] Missing key on `get`
- [ ] Overwriting an existing key when at full capacity
- [ ] Forgetting `map.remove(lru.key)` on eviction

**Follow-Up Variations:**
- *Add `delete(key)`:* Unlink `map.remove(key)` in $O(1)$.

**Also Solve:** [01 LFU Cache](./01-lfu-cache.md)

**Verified:** Unit tests (`6` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~30 ms` for `100,000` ops, indicative) passed on JDK `25.0.1`.

---

### Problem 3: TTL-Aware LRU Cache (`Medium` | Pattern: `LRU + TTL Expiration`)

**Statement:**  
Design an LRU cache where every `put(key, val, ttl, now)` sets an expiration timestamp `now + ttl`. A `get(key, now)` returns `-1` if the key is absent or expired (`expireAt <= now`). When the cache is full on `put`, purge any expired entries before evicting the least recently used live entry.

**Examples:**
- **Example 1:** `cap = 2; put(1, 10, 5, 0); put(2, 20, 10, 1); get(1, 4) -> 10; get(1, 5) -> -1` (*Explanation: At `now = 5`, key `1` (`expireAt = 5`) has expired.*)
- **Example 2:** `cap = 2; put(1, 10, 3, 0); put(2, 20, 10, 0); put(3, 30, 5, 4); get(2, 4) -> 20` (*Explanation: At `now = 4`, key `1` is expired and purged first, so key `2` survives.*)

**Constraints:**
- $1 \le \text{capacity} \le 10^4$
- $0 \le \text{ttl}, \text{now} \le 10^{12}$ (monotonic `now`)

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Combine lazy expiration on `get` with capacity-triggered expiration on `put`.
2. **Data structure:** Doubly linked list `Node` stores `long expireAt` alongside `key, val`.
3. **Algorithm sketch:** On `get(key, now)`, if `node.expireAt <= now`, unlink and remove it and return `-1`. On `put` when full, scan and unlink expired entries first; if still full, evict `tail.prev`.

</details>

**Approach:**  
Lazy expiry on `get` keeps reads $O(1)$. On `put` when full, purging expired entries prevents live keys from being evicted unnecessarily while an expired corpse occupies a slot. If `ttl <= 0`, treat the `put` as an immediate invalidation/removal.

```java
// dsa/design/Design00LruCacheTest.java — TtlLruCache
static class TtlLruCache {
    private static final class Node {
        int key, val;
        long expireAt;
        Node prev, next;
        Node(int key, int val, long expireAt) {
            this.key = key;
            this.val = val;
            this.expireAt = expireAt;
        }
    }

    private final int capacity;
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0, 0, 0);
    private final Node tail = new Node(0, 0, 0);

    TtlLruCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key, long now) {
        Node node = map.get(key);
        if (node == null) return -1;
        if (node.expireAt <= now) {
            unlink(node);
            map.remove(key);
            return -1;
        }
        moveToFront(node);
        return node.val;
    }

    public void put(int key, int val, long ttl, long now) {
        if (ttl <= 0) {
            Node existing = map.remove(key);
            if (existing != null) unlink(existing);
            return;
        }
        Node node = map.get(key);
        if (node != null) {
            node.val = val;
            node.expireAt = now + ttl;
            moveToFront(node);
            return;
        }
        if (map.size() == capacity) {
            purgeExpired(now);
        }
        if (map.size() == capacity) {
            Node lru = tail.prev;
            unlink(lru);
            map.remove(lru.key);
        }
        Node fresh = new Node(key, val, now + ttl);
        map.put(key, fresh);
        insertFront(fresh);
    }

    private void purgeExpired(long now) {
        Iterator<Map.Entry<Integer, Node>> it = map.entrySet().iterator();
        while (it.hasNext()) {
            Node n = it.next().getValue();
            if (n.expireAt <= now) {
                unlink(n);
                it.remove();
            }
        }
    }

    private void moveToFront(Node node) { unlink(node); insertFront(node); }
    private void unlink(Node node) { node.prev.next = node.next; node.next.prev = node.prev; }
    private void insertFront(Node node) {
        node.next = head.next; node.prev = head;
        head.next.prev = node; head.next = node;
    }
}
```

**Dry Run:**  
`cap = 2`: `put(1, 10, 5, 0)` -> `expireAt = 5`. `put(2, 20, 10, 1)` -> `expireAt = 11`. `get(1, 4)` -> `5 > 4`, returns `10` and promotes `1`. `get(1, 5)` -> `5 <= 5`, unlinks `1`, removes from `map`, returns `-1`.

**Complexity:**
- **Time:** $O(1)$ for `get`; $O(1)$ amortized for `put` ($O(C)$ worst-case when purging expired keys at full capacity, or $O(\log C)$ with an auxiliary min-heap on `expireAt`).
- **Space:** $O(\text{capacity})$.

**Edge Cases Checklist:**
- [ ] `ttl <= 0` should remove any existing entry for `key`
- [ ] Boundary `expireAt == now` is treated as expired (`<=`)
- [ ] Using `Iterator.remove()` during `purgeExpired` (never modify inside enhanced `for`)

**Follow-Up Variations:**
- *Strict $O(\log C)$ worst-case expiry purge:* Add a `PriorityQueue<Node>` ordered by `expireAt` and pop while `pq.peek().expireAt <= now`.

**Also Solve:** [06 Hit Counter & Rate Limiter](./06-hit-counter-and-rate-limiter-design.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 4: Probation-Protected Segmented LRU Cache (`Medium` | Pattern: `Two-Level Segmented LRU (SLRU)`)

**Statement:**  
Design a **Segmented LRU (SLRU)** cache with two segments: a `probation` LRU queue of capacity $C_p$ and a `protected` LRU queue of capacity $C_r$. New keys are inserted into `probation`. A cache hit (`get` or `put` update) on a key in `probation` promotes it to `protected`; if `protected` is full, its least recently used entry is demoted back into `probation` (evicting `probation`'s LRU if `probation` is full).

**Examples:**
- **Example 1:** `Cp = 2, Cr = 2; put(1, 10); put(2, 20); get(1) -> 10; put(3, 30); put(4, 40); get(2) -> -1; get(1) -> 10` (*Explanation: `get(1)` promotes `1` to `protected`, so `3` and `4` only evict `2` from `probation`.*)
- **Example 2:** `Cp = 1, Cr = 1; put(1, 10); get(1) -> 10; put(2, 20); get(2) -> 20; get(1) -> 10` (*Explanation: `get(2)` promotes `2` to `protected` and demotes `1` back to `probation`.*)

**Constraints:**
- $1 \le C_p, C_r \le 10^4$
- Up to $10^5$ operations

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** One-hit wonders should not evict hot multi-hit items.
2. **Data structure:** Two access-ordered `LinkedHashMap<Integer, Integer>` instances: `probation` and `protectedMap`.
3. **Algorithm sketch:** `get` checks `protectedMap` first; if in `probation`, remove it and insert into `protectedMap`, demoting `protectedMap`'s eldest entry to `probation` if needed.

</details>

**Approach:**  
SLRU protects frequently accessed items from sequential-scan pollution. By keeping `probation` and `protectedMap` as two independent `LinkedHashMap(16, 0.75f, true)` instances, every hit, promotion, and demotion executes in $O(1)$ average time. Note that `map.keySet().iterator().next()` fetches the eldest entry in Java 17+ (`getFirst()` requires Java 21+ on `SequencedCollection`).

```java
// dsa/design/Design00LruCacheTest.java — SegmentedLruCache
static class SegmentedLruCache {
    private final int probCap;
    private final int protCap;
    private final LinkedHashMap<Integer, Integer> probation = new LinkedHashMap<>(16, 0.75f, true);
    private final LinkedHashMap<Integer, Integer> protectedMap = new LinkedHashMap<>(16, 0.75f, true);

    SegmentedLruCache(int probationCap, int protectedCap) {
        this.probCap = probationCap;
        this.protCap = protectedCap;
    }

    public int get(int key) {
        Integer protVal = protectedMap.get(key);
        if (protVal != null) return protVal;

        Integer probVal = probation.remove(key);
        if (probVal == null) return -1;

        if (protCap == 0) {
            probation.put(key, probVal);
            return probVal;
        }
        if (protectedMap.size() == protCap) {
            Integer eldestKey = protectedMap.keySet().iterator().next();
            Integer eldestVal = protectedMap.remove(eldestKey);
            insertProbation(eldestKey, eldestVal);
        }
        protectedMap.put(key, probVal);
        return probVal;
    }

    public void put(int key, int val) {
        if (protectedMap.containsKey(key)) {
            protectedMap.put(key, val);
            return;
        }
        if (probation.containsKey(key)) {
            probation.put(key, val);
            get(key);
            return;
        }
        insertProbation(key, val);
    }

    private void insertProbation(int key, int val) {
        if (probCap == 0) return;
        if (probation.size() == probCap) {
            Integer eldestKey = probation.keySet().iterator().next();
            probation.remove(eldestKey);
        }
        probation.put(key, val);
    }
}
```

**Dry Run:**  
`Cp = 2, Cr = 2`: `put(1,10)`, `put(2,20)` -> `probation=[1,2]`, `protected=[]`. `get(1)` -> moves `1` to `protected=[1]`, `probation=[2]`. `put(3,30)` -> `probation=[2,3]`. `put(4,40)` -> evicts `2` from `probation`, leaving `probation=[3,4]`, `protected=[1]`.

**Complexity:**
- **Time:** $O(1)$ average per `get` and `put`.
- **Space:** $O(C_p + C_r)$.

**Edge Cases Checklist:**
- [ ] `protCap == 0` or `probCap == 0`
- [ ] Demoting from `protected` to `probation` when `probation` is already full
- [ ] Updating an existing key in `probation` via `put` should promote it

**Follow-Up Variations:**
- *Multi-generation LRU / LRU-K:* Generalize to $K$ queues or track the timestamp of the $K$-th most recent access.

**Also Solve:** [01 LFU Cache — Window-LRU + Main-LFU](./01-lfu-cache.md#problem-5-two-tier-window-lru--main-lfu-cache-hard--pattern-window-lru--main-lfu-admission)

**Verified:** Unit tests (`3` cases) + randomized simulation (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 5: Weight-Bounded LRU Cache (`Hard` | Pattern: `Byte-Weighted LRU Cache`)

**Statement:**  
Design an LRU cache bounded by a total byte weight `maxWeight` instead of item count. `put(key, val, weight)` returns `false` (no-op) if `weight <= 0` or `weight > maxWeight`. Otherwise, it inserts or updates `key` (updating its weight and promoting it to MRU) and evicts as many LRU entries as necessary until `totalWeight <= maxWeight`.

**Examples:**
- **Example 1:** `maxWeight = 10; put(1, 100, 4) -> true; put(2, 200, 5) -> true; put(3, 300, 6) -> true; get(1) -> -1; get(2) -> -1; get(3) -> 300` (*Explanation: `4 + 5 + 6 = 15 > 10`. Evicting `1` leaves `11 > 10`, so `2` is also evicted, leaving `6 <= 10`.*)
- **Example 2:** `maxWeight = 10; put(4, 400, 11) -> false` (*Explanation: Single entry exceeds `maxWeight`, so it is rejected without evicting existing entries.*)

**Constraints:**
- $1 \le \text{maxWeight} \le 10^{12}$
- Up to $10^5$ operations

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** One heavy insertion can evict *multiple* light entries.
2. **Data structure:** `HashMap<Integer, Node>` + doubly linked list where each `Node` stores `long weight`, plus a running `long totalWeight`.
3. **Algorithm sketch:** Insert/update the node first (promoting it to front), then `while (totalWeight > maxWeight)` unlink `tail.prev`, remove from `map`, and subtract `victim.weight`.

</details>

**Approach:**  
Replacing the `if (size == cap)` check with `while (totalWeight > maxWeight)` handles multi-item eviction cleanly. Promoting the newly inserted/updated node to `head.next` before running the eviction loop guarantees it is never evicted by its own insertion (as long as `weight <= maxWeight`).

```java
// dsa/design/Design00LruCacheTest.java — WeightedLruCache
static class WeightedLruCache {
    private static final class Node {
        int key, val;
        long weight;
        Node prev, next;
        Node(int key, int val, long weight) {
            this.key = key;
            this.val = val;
            this.weight = weight;
        }
    }

    private final long maxWeight;
    private long totalWeight = 0;
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0, 0, 0);
    private final Node tail = new Node(0, 0, 0);

    WeightedLruCache(long maxWeight) {
        this.maxWeight = maxWeight;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        Node node = map.get(key);
        if (node == null) return -1;
        moveToFront(node);
        return node.val;
    }

    public boolean put(int key, int val, long weight) {
        if (weight <= 0 || weight > maxWeight) return false;
        Node existing = map.get(key);
        if (existing != null) {
            totalWeight -= existing.weight;
            existing.val = val;
            existing.weight = weight;
            totalWeight += weight;
            moveToFront(existing);
            evictUntilFit(existing);
            return true;
        }
        Node fresh = new Node(key, val, weight);
        map.put(key, fresh);
        insertFront(fresh);
        totalWeight += weight;
        evictUntilFit(fresh);
        return true;
    }

    private void evictUntilFit(Node protectedNode) {
        while (totalWeight > maxWeight && tail.prev != head) {
            Node victim = tail.prev;
            if (victim == protectedNode) break;
            unlink(victim);
            map.remove(victim.key);
            totalWeight -= victim.weight;
        }
    }

    private void moveToFront(Node node) { unlink(node); insertFront(node); }
    private void unlink(Node node) { node.prev.next = node.next; node.next.prev = node.prev; }
    private void insertFront(Node node) {
        node.next = head.next; node.prev = head;
        head.next.prev = node; head.next = node;
    }
}
```

**Dry Run:**  
`maxWeight = 10`: `put(1,100,4)` -> `totalWeight = 4`. `put(2,200,5)` -> `totalWeight = 9`. `put(3,300,6)` -> `totalWeight = 15 > 10`; evicts `1` (`totalWeight = 11 > 10`), then evicts `2` (`totalWeight = 6 <= 10`).

**Complexity:**
- **Time:** $O(1)$ for `get`; $O(1)$ amortized for `put` (each item is inserted once and evicted at most once).
- **Space:** $O(N)$ where $N$ is the number of cached entries.

**Edge Cases Checklist:**
- [ ] `weight <= 0` or `weight > maxWeight` rejected before modifying cache
- [ ] Updating an existing key with a *larger* weight triggers eviction of other LRU keys
- [ ] Using `long` for `totalWeight` and `maxWeight` to prevent 32-bit overflow

**Follow-Up Variations:**
- *Rejecting updates that fail vs deleting old key:* Clarify whether an invalid `put` on an existing key leaves the old entry intact (as above) or invalidates it.

**Also Solve:** [01 LFU Cache](./01-lfu-cache.md)

**Verified:** Unit tests (`7` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Updating an existing key on `put` and still evicting `tail.prev` | Cache shrinks below `capacity` | Always check `map.get(key) != null` *before* the `if (map.size() == capacity)` eviction check |
| Using `java.util.LinkedList` and calling `list.remove(node)` | $O(N)$ per `get` / `put` (TLE) | Implement your own `Node` with `prev` and `next` pointers |
| Removing from DLL without removing `victim.key` from `HashMap` | Stale map entries cause memory leaks and wrong `size()` | Store `key` inside `Node` so `map.remove(victim.key)` is $O(1)$ |
| Omitting dummy `head`/`tail` sentinels | `NullPointerException` on single-element or empty edge cases | Always initialize `head.next = tail; tail.prev = head` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does `Node` need to store `key` in addition to `val`?</summary>

When the cache is full, we find the eviction victim at `tail.prev` in the doubly linked list. To delete that victim from the `HashMap` in $O(1)$, we need `victim.key`.

</details>

<details>
<summary>2. How does `LinkedHashMap` work internally, and when would you avoid it?</summary>

`LinkedHashMap` extends `HashMap` and threads a doubly linked list (`before`/`after` pointers) through every `Entry`. Passing `accessOrder = true` moves entries to the tail on `get`/`put`. In interviews, interviewers often ask for a custom `Node` + `HashMap` to test pointer manipulation; in production concurrency, `LinkedHashMap` is not thread-safe and requires external locking or striping.

</details>

<details>
<summary>3. Why is LRU vulnerable to sequential scans, and how do SLRU or LFU fix it?</summary>

A one-time scan of $C$ items flushes the entire LRU cache, evicting hot working-set items. SLRU isolates new insertions in a `probation` segment until a second hit promotes them; LFU weights eviction by access frequency.

</details>

## 10. Quick Revise Card
- **Recognise:** Fixed-capacity cache + $O(1)$ `get`/`put` + evict least recently touched.
- **Core Template (~10 lines):**
```java
// dsa/templates/LruCacheMini.java
Node n = map.get(key);
if (n != null) { n.val = val; unlink(n); insertFront(n); return; }
if (map.size() == cap) { Node v = tail.prev; unlink(v); map.remove(v.key); }
Node fresh = new Node(key, val); map.put(key, fresh); insertFront(fresh);
```
- **Complexity:** Time $O(1)$ avg | Space $O(C)$
- **Three Pitfalls:** (1) Forgetting `map.remove(victim.key)` (2) Evicting on key *update* (3) Using `java.util.LinkedList` ($O(N)$ remove)
- **60-Second Spoken Recap:** "Pair a `HashMap<Integer, Node>` for $O(1)$ lookup with a sentinel-bounded doubly linked list for $O(1)$ recency ordering. Every hit unlinks the node and inserts it after `head`; every eviction unlinks `tail.prev` and removes `victim.key` from the map."
- **Flashcards:**
  - **Q1:** Why two dummy sentinels (`head`, `tail`)? **A1:** Eliminates `null` checks when unlinking or inserting at boundaries.
  - **Q2:** Which `LinkedHashMap` constructor parameter enables LRU? **A2:** `accessOrder = true` (3rd argument).
  - **Q3:** How do you handle `ttl` in LRU without scanning on every `get`? **A3:** Lazy check `node.expireAt <= now` on `get`, plus purge expired nodes on full `put`.
  - **Q4:** What problem does Segmented LRU solve? **A4:** Scan pollution—new items enter `probation` and must earn a second hit to reach `protected`.
  - **Q5:** What changes for weight-bounded LRU? **A5:** Replace `if (size == cap)` with `while (totalWeight > maxWeight)`.

## 11. Further Reading
- [Official Oracle JDK Docs — `LinkedHashMap`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashMap.html)
- [LLD: LRU and LFU Cache Implementation](../../09-system-design/12-low-level-design/05-lru-and-lfu-cache-implementation.md)

---

**Navigation:** [<- Previous](../19-advanced-data-structures/README.md) | [Module Index](./README.md) | [Next ->](./01-lfu-cache.md)
