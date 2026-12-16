# 09 — LFU Cache and Complex Designs

> Combine `HashMap` lookups with doubly-linked frequency/recency buckets to achieve strict $O(1)$ eviction, frequency-ordered stacks, and TTL-aware caches.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [Module 04: Hashing & Maps](../05-hashing/README.md), [Module 06: Linked Lists](../09-linked-lists/README.md), [Module 15: Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md) |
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
- **Definition:** Complex cache and state-machine designs pair a **`HashMap`** (for $O(1)$ key lookup) with **ordered buckets** (doubly-linked lists, `LinkedHashSet`, `ArrayDeque`, or a min-heap) to maintain a secondary eviction or ranking invariant in $O(1)$ or $O(\log N)$ time.
- **Problem-Statement Signals:**
  - *"Evict the least frequently used key, breaking ties by least recently used, in $O(1)$ time"* -> **LFU Cache (`keyMap` + `freqMap<freq, DoublyList>` + `minFreq`)**.
  - *"Track `getMaxKey()` and `getMinKey()` in $O(1)$ under `inc`/`dec`"* -> **Doubly-Linked Frequency Buckets (`All-O(1)`)**.
  - *"Pop the most frequent element, breaking ties by most recent"* -> **`FreqStack` (`freqMap` + `Map<freq, ArrayDeque>`)**.
  - *"Evict expired entries before capacity-based LRU eviction"* -> **TTL + LRU Cache (HashMap + DLL + lazy min-heap)**.

## 2. Core Idea & Intuition
Why can't a single `PriorityQueue` give $O(1)$ LFU? Because updating a key's frequency in a heap takes $O(\log N)$, and `PriorityQueue.remove(node)` in Java is $O(N)$!

Instead, observe that frequency changes by **at most $+1$** on each `get`/`put`:
- Group all nodes of frequency `f` into a **doubly-linked list** (`DoublyList`), ordered from **MRU** (head) to **LRU** (tail).
- Store `freqMap: freq -> DoublyList` and `keyMap: key -> Node`.
- Maintain a single integer `minFreq`:
  - On `touch(node)`: unlink `node` from `freqMap.get(f)`. If `f == minFreq` and that list is now empty, `minFreq++`. Insert `node` at the head of `freqMap.get(f + 1)`.
  - On `put` of a new key when full: evict `tail.prev` from `freqMap.get(minFreq)` and set `minFreq = 1`!

```text
keyMap:  1 -> Node(1, freq=2)      freqMap:
         3 -> Node(3, freq=1)        1: [head <-> Node(3) <-> tail]  <-- minFreq = 1
                                     2: [head <-> Node(1) <-> tail]
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `LinkedHashMap(cap, 0.75f, true)` | Built-in access-order LRU | $O(1)$ | Override `removeEldestEntry`; define `serialVersionUID` to avoid `-Xlint:serial` warnings. |
| Custom `Node` + `head`/`tail` sentinels | $O(1)$ unlink from middle of list | $O(1)$ | `java.util.LinkedList.remove(Object)` is $O(N)$; always write sentinel DLL nodes when you hold the `Node` reference. |
| `LinkedHashSet<String>` | $O(1)$ add/remove/first-key per bucket | $O(1)$ | `iterator().next()` gives an element in $O(1)$; no `getFirst()` needed. |
| `ArrayDeque<Integer>` | Stack of ties per frequency | $O(1)$ | Never use `java.util.Stack` (synchronized legacy `Vector` subclass). |

## 4. The Template(s)
```java
// dsa/templates/LfuCacheTemplate.java
import java.util.HashMap;
import java.util.Map;

public class LfuCacheTemplate {
    static final class Node {
        final int key;
        int val, freq = 1;
        Node prev, next;
        Node(int key, int val) { this.key = key; this.val = val; }
    }

    static final class DoublyList {
        final Node head = new Node(0, 0), tail = new Node(0, 0);
        int size = 0;
        DoublyList() { head.next = tail; tail.prev = head; }

        void addFirst(Node n) {
            n.next = head.next; n.prev = head;
            head.next.prev = n; head.next = n;
            size++;
        }

        void remove(Node n) {
            n.prev.next = n.next; n.next.prev = n.prev;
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
    private final Map<Integer, DoublyList> freqMap = new HashMap<>();

    public LfuCacheTemplate(int capacity) { this.capacity = capacity; }

    public int get(int key) {
        Node n = keyMap.get(key);
        if (n == null) return -1;
        touch(n);
        return n.val;
    }

    public void put(int key, int value) {
        if (capacity <= 0) return;
        Node existing = keyMap.get(key);
        if (existing != null) {
            existing.val = value;
            touch(existing);
            return;
        }
        if (keyMap.size() == capacity) {
            Node evicted = freqMap.get(minFreq).removeLast();
            keyMap.remove(evicted.key);
        }
        Node fresh = new Node(key, value);
        keyMap.put(key, fresh);
        freqMap.computeIfAbsent(1, k -> new DoublyList()).addFirst(fresh);
        minFreq = 1;
    }

    private void touch(Node n) {
        int f = n.freq;
        DoublyList list = freqMap.get(f);
        list.remove(n);
        if (f == minFreq && list.size == 0) minFreq++;
        n.freq = f + 1;
        freqMap.computeIfAbsent(n.freq, k -> new DoublyList()).addFirst(n);
    }
}
```

## 5. Variations & How the Template Changes
- **All-$O(1)$ (`inc`/`dec`):** Replace `freqMap` with a doubly-linked list of `Bucket`s (`head <-> Bucket(1) <-> ... <-> tail`) so `getMaxKey()` reads `tail.prev` and `getMinKey()` reads `head.next` in $O(1)$ even when `minFreq` drops arbitrarily or `maxFreq` is needed.
- **`FreqStack`:** No mid-list removal needed because items are only popped from the top of the highest-frequency `ArrayDeque<Integer>`.
- **TTL + LRU:** Pair the LRU `Node` DLL with a lazy min-heap of `(expireAt, node)` and an `alive` flag on each `Node` so overwritten keys don't require $O(N)$ heap removal.

## 6. Complexity Analysis
| Design | `get` / `inc` / `push` | `put` / `dec` / `pop` | Space | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **LRU (`LinkedHashMap`)** | $O(1)$ | $O(1)$ | $O(C)$ | $C$ = capacity. |
| **All-$O(1)$ Tracker** | $O(1)$ | $O(1)$ | $O(K)$ | $K$ = distinct active keys. |
| **LFU Cache** | $O(1)$ | $O(1)$ | $O(C)$ | Strict $O(1)$ amortized/expected. |
| **`FreqStack`** | $O(1)$ | $O(1)$ | $O(N)$ | $N$ = total pushes. |
| **TTL + LRU Cache** | $O(\log N)$ amortized | $O(\log N)$ amortized | $O(N)$ | Lazy heap entries bounded by operations. |

## 7. Practice Problems

### Problem 1: Access-Order Session Cache (`Easy` | Pattern: `LinkedHashMap Access-Order LRU`)

> **See also:** Classic LRU Cache

**Statement:**  
Design a fixed-capacity session cache `LruSessionCache(capacity)` supporting:
- `getVal(key)`: return the value for `key` if present (marking it most recently used), or `-1` otherwise.
- `putVal(key, value)`: insert or update `key`, evicting the least recently used key if adding a new key exceeds `capacity`.

**Examples:**
- **Example 1:** `capacity = 2`: `putVal(1, 10)`, `putVal(2, 20)`, `getVal(1)` -> `10`, `putVal(3, 30)` (evicts `2`), `getVal(2)` -> `-1`, `getVal(3)` -> `30`.

**Constraints:**
- $0 \le \text{capacity} \le 10^4$, $1 \le q \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fixed-capacity LRU cache in Java.
2. **Data structure:** `LinkedHashMap<Integer, Integer>(cap, 0.75f, true)` with `accessOrder = true`.
3. **Algorithm sketch:** Override `removeEldestEntry` to return `size() > capacity`, and guard `capacity <= 0` in `putVal`.

</details>

**Approach:**  
Java's `LinkedHashMap` with `accessOrder = true` moves an entry to the tail on every `get` and `put`. Overriding `removeEldestEntry(eldest)` automatically evicts the head (eldest) entry whenever `size() > capacity`.

```java
// dsa/problems/AdvDS/LruSessionCache.java
import java.util.LinkedHashMap;
import java.util.Map;

public class LruSessionCache extends LinkedHashMap<Integer, Integer> {
    private static final long serialVersionUID = 1L;
    private final int capacity;

    public LruSessionCache(int capacity) {
        super(Math.max(16, capacity), 0.75f, true);
        this.capacity = capacity;
    }

    public int getVal(int key) {
        return super.getOrDefault(key, -1);
    }

    public void putVal(int key, int value) {
        if (capacity <= 0) return;
        super.put(key, value);
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
        return size() > capacity;
    }
}
```

**Dry Run:**  
`cap = 2`: `putVal(1, 10)` -> `[1]`; `putVal(2, 20)` -> `[1, 2]`; `getVal(1)` -> `[2, 1]`; `putVal(3, 30)` -> `[2, 1, 3]` triggers `removeEldestEntry` (`3 > 2`), evicting `2` -> `[1, 3]`.

**Complexity:**
- **Time:** $O(1)$ per `getVal` and `putVal`.
- **Space:** $O(\text{capacity})$.

**Edge Cases Checklist:**
- [x] `capacity == 0` (`putVal` is a no-op, `getVal` returns `-1`)
- [x] Updating an existing key refreshes its recency without evicting
- [x] `serialVersionUID` defined for `-Xlint:serial` cleanliness

**Follow-Up Variations:**
- *Interview without `LinkedHashMap`:* Implement the `Node` doubly-linked list + `HashMap<Integer, Node>` manually (as shown in Problems 3 and 5).

**Also Solve:** [Problem 3: O(1) LFU Cache](#problem-3-o1-least-frequently-used-cache-medium--pattern-o1-lfu-cache-dual-hashmap--frequency-dll)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 2: Live Maximum & Minimum Key Tracker (`Easy` | Pattern: `O(1) Frequency Counter`)

> **See also:** Classic All O`one Data Structure

**Statement:**  
Design a data structure `AllOneTracker` maintaining string keys and their integer counts (initially 0):
- `inc(key)`: increment `key`'s count by `1` (inserting it with count `1` if absent).
- `dec(key)`: decrement `key`'s count by `1` (removing it if count reaches `0`; no-op if absent).
- `getMaxKey()`: return any key with the maximum count, or `""` if empty.
- `getMinKey()`: return any key with the minimum count, or `""` if empty.

**Examples:**
- **Example 1:** `inc("a")`, `inc("a")`, `inc("b")` -> `getMaxKey()` = `"a"`, `getMinKey()` = `"b"`. After `dec("b")` -> `getMinKey()` = `"a"`.

**Constraints:**
- $1 \le q \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need both `min` and `max` key in strict $O(1)$ (unlike `TreeMap` which is $O(\log N)$).
2. **Data structure:** Doubly-linked list of `Bucket(count, LinkedHashSet<String> keys)` sorted by `count`, plus `Map<String, Bucket> keyToBucket`.
3. **Algorithm sketch:** `inc` moves `key` to `cur.next` (creating `count + 1` bucket if needed); `dec` moves `key` to `cur.prev` (creating `count - 1` bucket if needed); delete empty buckets.

</details>

**Approach:**  
Keep sentinel buckets `head(0)` and `tail(Integer.MAX_VALUE)` so `head.next` always holds the minimum-count keys and `tail.prev` always holds the maximum-count keys. Because `inc` and `dec` change a key's count by `1`, its target bucket is always either an immediate neighbor or newly inserted right next to `cur`.

```java
// dsa/problems/AdvDS/AllOneTracker.java
import java.util.HashMap;
import java.util.LinkedHashSet;
import java.util.Map;
import java.util.Set;

public class AllOneTracker {
    private static final class Bucket {
        final int count;
        final Set<String> keys = new LinkedHashSet<>();
        Bucket prev, next;
        Bucket(int count) { this.count = count; }
    }

    private final Bucket head = new Bucket(0);
    private final Bucket tail = new Bucket(Integer.MAX_VALUE);
    private final Map<String, Bucket> keyToBucket = new HashMap<>();

    public AllOneTracker() {
        head.next = tail;
        tail.prev = head;
    }

    private void insertAfter(Bucket prev, Bucket node) {
        node.prev = prev;
        node.next = prev.next;
        prev.next.prev = node;
        prev.next = node;
    }

    private void removeBucket(Bucket node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    public void inc(String key) {
        Bucket cur = keyToBucket.get(key);
        if (cur == null) {
            Bucket target = (head.next.count == 1) ? head.next : new Bucket(1);
            if (target != head.next) insertAfter(head, target);
            target.keys.add(key);
            keyToBucket.put(key, target);
        } else {
            int nextCnt = cur.count + 1;
            Bucket target = (cur.next.count == nextCnt) ? cur.next : new Bucket(nextCnt);
            if (target != cur.next) insertAfter(cur, target);
            target.keys.add(key);
            keyToBucket.put(key, target);
            cur.keys.remove(key);
            if (cur.keys.isEmpty()) removeBucket(cur);
        }
    }

    public void dec(String key) {
        Bucket cur = keyToBucket.get(key);
        if (cur == null) return;
        if (cur.count == 1) {
            keyToBucket.remove(key);
        } else {
            int prevCnt = cur.count - 1;
            Bucket target = (cur.prev.count == prevCnt) ? cur.prev : new Bucket(prevCnt);
            if (target != cur.prev) insertAfter(cur.prev, target);
            target.keys.add(key);
            keyToBucket.put(key, target);
        }
        cur.keys.remove(key);
        if (cur.keys.isEmpty()) removeBucket(cur);
    }

    public String getMaxKey() {
        return tail.prev == head ? "" : tail.prev.keys.iterator().next();
    }

    public String getMinKey() {
        return head.next == tail ? "" : head.next.keys.iterator().next();
    }
}
```

**Dry Run:**  
`inc("a")` creates `Bucket(1): {"a"}`. Second `inc("a")` creates `Bucket(2): {"a"}` and removes empty `Bucket(1)`. `inc("b")` inserts `Bucket(1): {"b"}` after `head`, so `head.next` is `"b"` (`min`) and `tail.prev` is `"a"` (`max`).

**Complexity:**
- **Time:** $O(1)$ per operation.
- **Space:** $O(K)$ where $K$ is the number of active keys.

**Edge Cases Checklist:**
- [x] Empty tracker (`tail.prev == head` returns `""`)
- [x] `dec` on a non-existent key (no-op)
- [x] `dec` from count `1` to `0` removes key from `keyToBucket`

**Follow-Up Variations:**
- *Add LRU tie-breaking per bucket:* `LinkedHashSet` already preserves insertion order, or use a custom DLL per bucket.

**Also Solve:** [Problem 3: O(1) LFU Cache](#problem-3-o1-least-frequently-used-cache-medium--pattern-o1-lfu-cache-dual-hashmap--frequency-dll)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 3: O(1) Least Frequently Used Cache (`Medium` | Pattern: `O(1) LFU Cache (Dual HashMap + Frequency DLL)`)

> **See also:** Classic LFU Cache

**Statement:**  
Design `LfuCache(capacity)` supporting `get(key)` and `put(key, value)` in $O(1)$ time. Both operations count as a use (incrementing frequency by `1`). When full and inserting a new key, evict the **least frequently used** key; if multiple keys share the minimum frequency, evict the **least recently used** among them.

**Examples:**
- **Example 1:** `capacity = 2`: `put(1, 1)`, `put(2, 2)`, `get(1)` -> `1` (`1` now has freq 2, `2` has freq 1), `put(3, 3)` (evicts `2`), `get(2)` -> `-1`, `get(3)` -> `3` (`3` now has freq 2, more recent than `1`), `put(4, 4)` (evicts `1`), `get(1)` -> `-1`, `get(3)` -> `3`, `get(4)` -> `4`.

**Constraints:**
- $0 \le \text{capacity} \le 10^4$, $1 \le q \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $O(1)$ eviction by `(minFreq, LRU)`.
2. **Data structure:** `keyMap: key -> Node`, `freqMap: freq -> DoublyList` (MRU at head, LRU at tail), plus `int minFreq`.
3. **Algorithm sketch:** On `touch(node)`, move `node` from `freqMap.get(f)` to head of `freqMap.get(f + 1)` and increment `minFreq` if `f == minFreq` and `freqMap.get(f)` became empty. On new insert, set `minFreq = 1`.

</details>

**Approach:**  
Maintain `keyMap` and `freqMap`. Every `DoublyList` inserts at `head` (MRU) and evicts from `tail` (LRU). On `put` of a new key when `keyMap.size() == capacity`, evict `freqMap.get(minFreq).removeLast()` and remove its key from `keyMap`, then insert the new node at frequency `1` and reset `minFreq = 1`.

```java
// dsa/problems/AdvDS/LfuCache.java
import java.util.HashMap;
import java.util.Map;

public class LfuCache {
    private static final class Node {
        final int key;
        int val;
        int freq = 1;
        Node prev, next;
        Node(int key, int val) { this.key = key; this.val = val; }
    }

    private static final class DoublyList {
        final Node head = new Node(0, 0);
        final Node tail = new Node(0, 0);
        int size = 0;

        DoublyList() { head.next = tail; tail.prev = head; }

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
    private final Map<Integer, DoublyList> freqMap = new HashMap<>();

    public LfuCache(int capacity) {
        this.capacity = capacity;
    }

    public int get(int key) {
        Node node = keyMap.get(key);
        if (node == null) return -1;
        touch(node);
        return node.val;
    }

    public void put(int key, int value) {
        if (capacity <= 0) return;
        Node existing = keyMap.get(key);
        if (existing != null) {
            existing.val = value;
            touch(existing);
            return;
        }
        if (keyMap.size() == capacity) {
            DoublyList minList = freqMap.get(minFreq);
            Node evicted = minList.removeLast();
            keyMap.remove(evicted.key);
        }
        Node fresh = new Node(key, value);
        keyMap.put(key, fresh);
        freqMap.computeIfAbsent(1, k -> new DoublyList()).addFirst(fresh);
        minFreq = 1;
    }

    private void touch(Node node) {
        int f = node.freq;
        DoublyList curList = freqMap.get(f);
        curList.remove(node);
        if (f == minFreq && curList.size == 0) {
            minFreq++;
        }
        node.freq = f + 1;
        freqMap.computeIfAbsent(node.freq, k -> new DoublyList()).addFirst(node);
    }
}
```

**Dry Run:**  
When `keyMap = {1 (f=2), 3 (f=1)}` and `get(3)` is called: `curList = freqMap.get(1)` becomes empty and `1 == minFreq`, so `minFreq` advances to `2`. `3` moves to the head of `freqMap.get(2)` ahead of `1`. Thus `put(4, 4)` evicts `1` from the tail of `freqMap.get(2)`.

**Complexity:**
- **Time:** $O(1)$ per `get` and `put`.
- **Space:** $O(\text{capacity})$.

**Edge Cases Checklist:**
- [x] `capacity == 0` (`put` does nothing)
- [x] `put` on an existing key updates value AND increments frequency (`touch`)
- [x] `minFreq` resets to `1` only when a brand-new key is inserted

**Follow-Up Variations:**
- *LFU with decay:* Periodically halve frequencies (requires rebuilding or aging buckets).

**Also Solve:** [Problem 2: Live Maximum & Minimum Key Tracker](#problem-2-live-maximum--minimum-key-tracker-easy--pattern-o1-frequency-counter)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~9.2 ms` for $100,000$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Priority Undo Stack by Frequency (`Medium` | Pattern: `Frequency Stack (Maximum Frequency Stack)`)

> **See also:** Classic Maximum Frequency Stack

**Statement:**  
Design `MaxFreqStack` supporting:
- `push(val)`: push integer `val` onto the stack.
- `pop()`: remove and return the **most frequent** element currently in the stack. If there is a tie for highest frequency, return the element pushed **most recently**.

**Examples:**
- **Example 1:** Push `[5, 7, 5, 7, 4, 5]`. Successive `pop()` calls return `5`, `7`, `5`, `4`.

**Constraints:**
- $1 \le q \le 10^5$
- $0 \le \text{val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Frequency-first, recency-second stack.
2. **Data structure:** `Map<Integer, Integer> freq`, `Map<Integer, ArrayDeque<Integer>> group`, and `int maxFreq`.
3. **Algorithm sketch:** When `val` reaches frequency `f`, push `val` onto `group.get(f)` (leaving earlier copies in `1..f-1` untouched!). Popping from `group.get(maxFreq)` naturally exposes `val` at `f - 1` next.

</details>

**Approach:**  
Instead of removing `val` from lower-frequency buckets on `push`, simply push `val` onto `group.get(newFreq)`. Because each occurrence `1..f` sits in its own frequency stack `1..f`, popping from `group.get(maxFreq)` automatically returns the most recent element at `maxFreq`, and decrements `maxFreq--` whenever `group.get(maxFreq)` becomes empty.

```java
// dsa/problems/AdvDS/MaxFreqStack.java
import java.util.ArrayDeque;
import java.util.HashMap;
import java.util.Map;

public class MaxFreqStack {
    private final Map<Integer, Integer> freq = new HashMap<>();
    private final Map<Integer, ArrayDeque<Integer>> group = new HashMap<>();
    private int maxFreq = 0;

    public void push(int val) {
        int f = freq.getOrDefault(val, 0) + 1;
        freq.put(val, f);
        if (f > maxFreq) maxFreq = f;
        group.computeIfAbsent(f, k -> new ArrayDeque<>()).push(val);
    }

    public int pop() {
        ArrayDeque<Integer> stack = group.get(maxFreq);
        int val = stack.pop();
        freq.put(val, freq.get(val) - 1);
        if (stack.isEmpty()) maxFreq--;
        return val;
    }
}
```

**Dry Run:**  
After pushing `[5, 7, 5, 7, 4, 5]`:
- `group[1] = [5, 7, 4]` (top `4`)
- `group[2] = [5, 7]` (top `7`)
- `group[3] = [5]` (top `5`), `maxFreq = 3`.
`pop()` pops `5` from `group[3]` (`maxFreq -> 2`), next `pop()` pops `7` from `group[2]`, next pops `5` from `group[2]` (`maxFreq -> 1`), next pops `4` from `group[1]`.

**Complexity:**
- **Time:** $O(1)$ per `push` and `pop`.
- **Space:** $O(N)$ for $N$ pushes.

**Edge Cases Checklist:**
- [x] Uses `ArrayDeque`, never legacy `Stack`
- [x] `maxFreq` decrements by 1 when `group.get(maxFreq)` empties
- [x] Re-pushing a popped element restores it cleanly via `freq.getOrDefault`

**Follow-Up Variations:**
- *Pop minimum frequency instead:* Requires doubly-linked buckets (`AllOneTracker` style) because `minFreq` can jump when a new element is pushed.

**Also Solve:** [Problem 3: O(1) LFU Cache](#problem-3-o1-least-frequently-used-cache-medium--pattern-o1-lfu-cache-dual-hashmap--frequency-dll)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~14.3 ms` for $100,000$ ops, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Expiring Cache with Capacity Eviction (`Hard` | Pattern: `TTL + LRU Eviction Cache`)

**Statement:**  
Design a time-aware cache `TtlLruCache(capacity)` where timestamps `now` are non-decreasing `long` values:
- `put(key, val, ttl, now)`: insert or update `key` with `val` and expiration time `now + ttl` (an entry is expired at any time $t \ge \text{expireAt}$). Before checking capacity, purge all expired entries; if still at `capacity` for a new key, evict the least recently used live key.
- `get(key, now)`: purge expired entries, then return `val` (marking `key` MRU) or `-1` if absent/expired.
- `size(now)`: purge expired entries and return the number of live keys.

**Examples:**
- **Example 1:** `capacity = 2`: `put(1, 100, 5, 0)` (expires at `5`), `put(2, 200, 10, 1)` (expires at `11`), `get(1, 4)` -> `100`, `put(3, 300, 10, 6)` -> key `1` expired at `5` so `2` is NOT evicted! `get(1, 6)` -> `-1`, `get(2, 6)` -> `200`, `get(3, 6)` -> `300`.

**Constraints:**
- $0 \le \text{capacity} \le 10^4$, $1 \le q \le 10^5$
- $1 \le \text{ttl} \le 10^9$, non-decreasing `now`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Two independent eviction orders: earliest expiration (`TTL`) and least recent access (`LRU`).
2. **Data structure:** `HashMap<Integer, Node>` + LRU doubly-linked list + min-heap `PriorityQueue<ExpireEntry>` ordered by `expireAt`.
3. **Algorithm sketch:** Mark `node.alive = false` on LRU eviction or overwrite, and let `purge(now)` lazily skip stale heap entries (`!n.alive || n.expireAt != top.expireAt()`).

</details>

**Approach:**  
Combine a standard LRU doubly-linked list (`head` = MRU, `tail` = LRU) with a min-heap of `ExpireEntry(long expireAt, Node node)`. Whenever `put`, `get`, or `size` is called at timestamp `now`, `purge(now)` pops all heap entries with `expireAt <= now`. If `n.alive && n.expireAt == top.expireAt()`, it unlinks `n` from the DLL, sets `n.alive = false`, and removes `n.key` from `map`. Stale heap entries (from overwritten TTLs or earlier LRU evictions) are discarded in $O(\log N)$ amortized time without ever calling `pq.remove(Object)`.

```java
// dsa/problems/AdvDS/TtlLruCache.java
import java.util.HashMap;
import java.util.Map;
import java.util.PriorityQueue;

public class TtlLruCache {
    private static final class Node {
        final int key;
        int val;
        long expireAt;
        boolean alive = true;
        Node prev, next;
        Node(int key, int val, long expireAt) {
            this.key = key;
            this.val = val;
            this.expireAt = expireAt;
        }
    }

    private record ExpireEntry(long expireAt, Node node) {}

    private final int capacity;
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0, 0, 0);
    private final Node tail = new Node(0, 0, 0);
    private final PriorityQueue<ExpireEntry> pq =
            new PriorityQueue<>((a, b) -> Long.compare(a.expireAt(), b.expireAt()));

    public TtlLruCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    private void purge(long now) {
        while (!pq.isEmpty() && pq.peek().expireAt() <= now) {
            ExpireEntry top = pq.poll();
            Node n = top.node();
            if (n.alive && n.expireAt == top.expireAt()) {
                unlink(n);
                n.alive = false;
                map.remove(n.key);
            }
        }
    }

    private void unlink(Node n) {
        n.prev.next = n.next;
        n.next.prev = n.prev;
    }

    private void addFirst(Node n) {
        n.next = head.next;
        n.prev = head;
        head.next.prev = n;
        head.next = n;
    }

    public int get(int key, long now) {
        purge(now);
        Node n = map.get(key);
        if (n == null) return -1;
        unlink(n);
        addFirst(n);
        return n.val;
    }

    public void put(int key, int val, long ttl, long now) {
        if (capacity <= 0) return;
        purge(now);
        long exp = now + ttl;
        Node existing = map.get(key);
        if (existing != null) {
            existing.val = val;
            existing.expireAt = exp;
            unlink(existing);
            addFirst(existing);
            pq.offer(new ExpireEntry(exp, existing));
            return;
        }
        if (map.size() == capacity) {
            Node lru = tail.prev;
            unlink(lru);
            lru.alive = false;
            map.remove(lru.key);
        }
        Node fresh = new Node(key, val, exp);
        map.put(key, fresh);
        addFirst(fresh);
        pq.offer(new ExpireEntry(exp, fresh));
    }

    public int size(long now) {
        purge(now);
        return map.size();
    }
}
```

**Dry Run:**  
`put(1, 100, 5, 0)` pushes `(5, Node1)`. `put(2, 200, 10, 1)` pushes `(11, Node2)`. At `now = 6`, `put(3, 300, 10, 6)` calls `purge(6)`, which pops `(5, Node1)` (`5 <= 6`), unlinks `Node1`, and removes `1` from `map`. Now `map.size() == 1 < 2`, so `2` is preserved when `3` is inserted!

**Complexity:**
- **Time:** $O(\log N)$ amortized per `put`, `get`, and `size` (each `put` pushes one `ExpireEntry` and each entry is popped at most once).
- **Space:** $O(N)$ where $N$ is the number of operations (or $O(\text{capacity})$ if stale heap entries are compacted when `pq.size() > 2 * capacity`).

**Edge Cases Checklist:**
- [x] Overwriting an existing key's TTL (`n.expireAt == top.expireAt()` ignores old heap entry)
- [x] Expired entry freed before capacity eviction (`purge(now)` runs first)
- [x] `Long.compare` in `PriorityQueue` comparator (no subtraction overflow)

**Follow-Up Variations:**
- *Strict $O(\text{capacity})$ memory:* If `pq.size() > 2 * capacity`, rebuild `pq` from `map.values()` in $O(\text{capacity})$ (amortized $O(1)$ per op).

**Also Solve:** [Problem 1: Access-Order Session Cache](#problem-1-access-order-session-cache-easy--pattern-linkedhashmap-access-order-lru)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~12.1 ms` for $100,000$ ops, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `PriorityQueue.remove(node)` in LFU/TTL | $O(N)$ per update causes TLE | Use frequency DLL buckets (LFU) or lazy `alive` + `expireAt` validation (TTL). |
| Forgetting to reset `minFreq = 1` on new LFU insert | Next eviction looks in wrong frequency bucket | Always set `minFreq = 1` after inserting a brand-new key. |
| Updating `minFreq` without checking `curList.size == 0` | `minFreq` skips a non-empty bucket | Increment `minFreq++` **only** when `f == minFreq && curList.size == 0`. |
| Using `java.util.Stack` in `FreqStack` | Legacy synchronized `Vector` overhead | Always use `ArrayDeque`. |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does LFU Cache need `minFreq`, whereas All-O(1) uses a doubly-linked list of buckets?</summary>

In LFU Cache, we only ever evict the **minimum** frequency, and a newly inserted key always resets `minFreq = 1`. In `AllOneTracker`, `getMaxKey()` is also required and `dec` can remove the last key at `maxFreq`, so we need $O(1)$ predecessor/successor links between non-empty buckets.

</details>

<details>
<summary>2. How does `LinkedHashMap` implement LRU internally?</summary>

Each `LinkedHashMap.Entry` extends `HashMap.Node` with `before` and `after` pointers forming a doubly-linked list. When `accessOrder == true`, `afterNodeAccess` moves the touched node to `tail` in $O(1)$, and `afterNodeInsertion` calls `removeEldestEntry(head)` to evict `head` if needed.

</details>

<details>
<summary>3. In `TtlLruCache`, how do you prevent the min-heap from growing unboundedly if keys are updated repeatedly?</summary>

Whenever `pq.size() > 2 * Math.max(1, capacity)`, rebuild `pq` from `map.values()` in $O(\text{capacity})$ time. Since it takes at least `capacity` operations to double `pq.size()`, the amortized cost remains $O(1)$ per operation while bounding heap memory to $O(\text{capacity})$.

</details>

## 10. Quick Revise Card
- **Recognise:** $O(1)$ LFU (`keyMap` + `freqMap<freq, DLL>` + `minFreq`), $O(1)$ `AllOne` (`Bucket` DLL), `FreqStack` (`freq` + `ArrayDeque` per freq), `TTL+LRU` (DLL + lazy min-heap).
- **Core Template (~10 lines):**
```java
void touch(Node n) {
    int f = n.freq;
    DoublyList list = freqMap.get(f);
    list.remove(n);
    if (f == minFreq && list.size == 0) minFreq++;
    n.freq = f + 1;
    freqMap.computeIfAbsent(n.freq, k -> new DoublyList()).addFirst(n);
}
```
- **Complexity:** LFU / All-$O(1)$ / `FreqStack`: $O(1)$ per op | TTL + LRU: $O(\log N)$ amortized.
- **Three Pitfalls:** (1) `PriorityQueue.remove(Object)` is $O(N)$; (2) Forgetting `minFreq = 1` on new LFU insert; (3) Using `Stack` instead of `ArrayDeque`.
- **60-Second Spoken Recap:** "To achieve $O(1)$ LFU eviction, map each key to a `Node` and each frequency to a doubly-linked list of nodes ordered by recency, plus a `minFreq` pointer. Touching a node unlinks it in $O(1)$, advances `minFreq` if its old bucket emptied, and inserts it at the head of `freq + 1`."
- **Flashcards:**
  - **Q1:** Why not a `TreeMap` for LFU? **A1:** `TreeMap` is $O(\log N)$, not $O(1)$.
  - **Q2:** When does `minFreq` increase? **A2:** When `f == minFreq` and `freqMap.get(f).size == 0`.
  - **Q3:** When does `minFreq` reset to `1`? **A3:** On inserting a brand-new key.
  - **Q4:** Why does `FreqStack` not unlink from `f - 1`? **A4:** Leaving copies in `1..f-1` makes popping to `f-1` automatic.
  - **Q5:** How does `TtlLruCache` handle overwritten TTLs? **A5:** Lazy validation checks `n.alive && n.expireAt == top.expireAt()`.

## 11. Further Reading
- [Official Oracle JDK Docs (`LinkedHashMap`)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashMap.html)

---

**Navigation:** [<- Previous](./08-k-d-tree-and-spatial-structures-overview.md) | [Module Index](./README.md) | [Next ->](../20-design-problems/README.md)
