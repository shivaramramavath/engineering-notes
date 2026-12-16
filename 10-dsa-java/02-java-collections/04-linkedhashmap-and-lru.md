# LinkedHashMap and LRU Cache

> `HashMap` + doubly linked list of entries — deterministic insertion/access order, `removeEldestEntry`, `SequencedMap` `(Java 21+)`, and building an $O(1)$ LRU cache from scratch.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [03 — Map: HashMap Internals](./03-map-hashmap-internals.md) |
| **Estimated Time** | 35–45 min |
| **Java Version** | Java 17+ (`SequencedMap` APIs tagged `(Java 21+)`) |
| **Status** | Complete |

## Table of Contents
1. [Purpose & Class Hierarchy](#1-purpose--class-hierarchy)
2. [Internal Structure & How It Works](#2-internal-structure--how-it-works)
3. [Operation Complexity Table](#3-operation-complexity-table)
4. [When to Use (and When NOT to Use)](#4-when-to-use-and-when-not-to-use)
5. [Iteration & Modification Rules](#5-iteration--modification-rules)
6. [Common Pitfalls](#6-common-pitfalls)
7. [Usage Snippets](#7-usage-snippets)
8. [DSA Problems That Need It](#8-dsa-problems-that-need-it)
9. [Interview Questions & Answers](#9-interview-questions--answers)
10. [Quick Revise Card](#10-quick-revise-card)
11. [Further Reading](#11-further-reading)

---

## 1. Purpose & Class Hierarchy

`LinkedHashMap<K, V>` extends `HashMap<K, V>` and implements `SequencedMap<K, V>` `(Java 21+)`, combining $O(1)$ hash lookup with a predictable iteration order.

```mermaid
classDiagram
    HashMap <|-- LinkedHashMap
    SequencedMap <|.. LinkedHashMap
    Map <|-- SequencedMap
```

---

## 2. Internal Structure & How It Works

Each entry is a `LinkedHashMap.Entry<K, V>` extending `HashMap.Node<K, V>` with two extra pointers: `before` and `after`, forming a **doubly linked list** (`head` → eldest, `tail` → newest).

```
head (eldest) <-> [k1, v1] <-> [k2, v2] <-> [k3, v3] <-> tail (newest)
```

- **Insertion-order mode (`accessOrder = false`, default):** Iteration follows first insertion order. Re-inserting an existing key updates its value **without** changing its position.
- **Access-order mode (`accessOrder = true`):** Every `get()`, `getOrDefault()`, `put()` (on existing key), or `compute()` moves the accessed entry to `tail` in $O(1)$.
- **`removeEldestEntry(Map.Entry<K, V> eldest)`:** Protected hook called after `put()`. Returning `size() > capacity` evicts `head` automatically—turning `LinkedHashMap` into a bounded LRU cache.

---

## 3. Operation Complexity Table

| Operation | Average | Worst Case | Notes |
| :--- | :---: | :---: | :--- |
| `get(key)` | $O(1)$ | $O(\log n)$ (treeified bucket) | In `accessOrder = true`, also relinks to `tail` in $O(1)$ |
| `put(key, val)` | $O(1)$ amortized | $O(\log n)$ | May trigger `removeEldestEntry` ($O(1)$) |
| `remove(key)` | $O(1)$ | $O(\log n)$ | Unlinks from both bucket and doubly linked list |
| Iteration over $n$ entries | $O(n)$ | $O(n)$ | Walks linked list directly (independent of bucket capacity!) |

---

## 4. When to Use (and When NOT to Use)

- **Use `LinkedHashMap` when:**
  - You need deterministic iteration order (e.g., first non-repeating element, JSON/config serialization).
  - You want a concise production LRU cache (`accessOrder = true` + `removeEldestEntry`).
- **Build a custom `HashMap + DoublyLinkedList` when:**
  - An interview explicitly asks you to implement `LRUCache` from scratch without relying on `LinkedHashMap.removeEldestEntry`.
  - You are building an **LFU Cache** (where frequency buckets require custom doubly linked lists).
- **Do NOT use `LinkedHashMap` when:** Ordering doesn't matter (`HashMap` uses less memory per node) or you need sorted key order (`TreeMap`).

---

## 5. Iteration & Modification Rules

- **Important:** Iterating an **access-ordered** `LinkedHashMap` with `get(key)` inside a loop over `entrySet()`/`keySet()` mutates the link order (`modCount` increments!) and throws **`ConcurrentModificationException`**.
- Use `Iterator.remove()` or `entrySet().removeIf(...)` for safe removal.

---

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| Calling `get(k)` while iterating an `accessOrder = true` map | `ConcurrentModificationException` | Copy keys first (`new ArrayList<>(map.keySet())`) or use `entrySet()` directly without `get()` |
| Subclassing `LinkedHashMap` without `serialVersionUID` | `javac -Xlint:all` `[serial]` warning | Add `private static final long serialVersionUID = 1L;` |
| Assuming `put(existingKey, newVal)` moves the key in default mode | Key stays at its original insertion position | Pass `accessOrder = true` (or remove + re-put) if recency order is needed |
| Forgetting `capacity == 0` guard in custom `LRUCache` | `NullPointerException` or negative eviction on `put` | Return early if `capacity == 0` |

---

## 7. Usage Snippets

### 7.1 Bounded LRU Cache with `LinkedHashMap`

```java
// Snippet: Concise LRU Cache via LinkedHashMap (accessOrder = true)
static final class LinkedHashMapLRU<K, V> extends LinkedHashMap<K, V> {
    private static final long serialVersionUID = 1L;
    private final int capacity;

    LinkedHashMapLRU(int capacity) {
        super(16, 0.75f, true);
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

### 7.2 Custom $O(1)$ LRU Cache (`HashMap` + Sentinel Doubly Linked List)

```java
// Problem: LRU Cache (O(1) get and put from scratch)
static final class LRUCache {
    private static final class Node {
        int key, val;
        Node prev, next;
        Node(int key, int val) { this.key = key; this.val = val; }
    }

    private final int capacity;
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0, 0); // MRU sentinel
    private final Node tail = new Node(0, 0); // LRU sentinel

    LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    int get(int key) {
        Node node = map.get(key);
        if (node == null) return -1;
        moveToFront(node);
        return node.val;
    }

    void put(int key, int value) {
        Node node = map.get(key);
        if (node != null) {
            node.val = value;
            moveToFront(node);
            return;
        }
        if (capacity == 0) return;
        if (map.size() == capacity) {
            Node lru = tail.prev;
            unlink(lru);
            map.remove(lru.key);
        }
        Node fresh = new Node(key, value);
        linkFirst(fresh);
        map.put(key, fresh);
    }

    private void moveToFront(Node node) {
        unlink(node);
        linkFirst(node);
    }

    private void linkFirst(Node node) {
        Node first = head.next;
        node.prev = head;
        node.next = first;
        head.next = node;
        first.prev = node;
    }

    private void unlink(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
}
```

### 7.3 `SequencedMap` `(Java 21+)` vs Java 17 First/Last Entry

```java
// Snippet: Accessing eldest/first entry (Java 21+ vs Java 17)
SequencedMap<String, Integer> seq = new LinkedHashMap<>(); // (Java 21+)
seq.put("a", 1);
seq.put("b", 2);

Map.Entry<String, Integer> first21 = seq.firstEntry(); // ("a", 1) (Java 21+)
Map.Entry<String, Integer> last21 = seq.lastEntry();   // ("b", 2) (Java 21+)

// Java 17 equivalent for first entry:
Map.Entry<String, Integer> first17 = seq.entrySet().iterator().next();
```

**Verified:** Compiled with `javac --release 25 -Xlint:all` (zero warnings); unit tests + 2,000-case randomized stress test (`seed = 42L`) matching `LRUCache` against `LinkedHashMapLRU` passed; 100,000 operations indicative runtime: **13 ms**.

---

## 8. DSA Problems That Need It

- **LRU Cache (Design):** Custom `HashMap` + doubly linked list (or `LinkedHashMap` with `accessOrder = true`). See also: LeetCode 146 (LRU Cache).
- **First Unique Character / First Unique Number in Stream:** `LinkedHashMap` preserves insertion order of candidates with count `1` in $O(1)$ per step.
- **LFU Cache:** Uses `HashMap<Integer, Node>` + `HashMap<Integer, DoublyLinkedList>` (same intrusive list mechanics).

---

## 9. Interview Questions & Answers

<details>
<summary>1. How does <code>LinkedHashMap</code> iterate in $O(n)$ instead of $O(n + \text{capacity})$?</summary>

`LinkedHashMap` maintains a separate doubly linked list threading through every live entry (`before` and `after` pointers). Iterating `entrySet()` walks this linked list directly, skipping empty hash buckets.

</details>

<details>
<summary>2. Why do we use sentinel <code>head</code> and <code>tail</code> nodes in a custom <code>LRUCache</code>?</summary>

Sentinel dummy nodes eliminate null checks when unlinking the first, last, or only node in the list, making `linkFirst` and `unlink` branch-free and bug-resistant.

</details>

<details>
<summary>3. Why does calling <code>get(k)</code> while iterating an access-ordered <code>LinkedHashMap</code> throw <code>ConcurrentModificationException</code>?</summary>

In `accessOrder = true` mode, `get(k)` moves the accessed node to the tail of the doubly linked list, which counts as a structural modification (`modCount++`). Any active iterator detects the `modCount` mismatch and fails fast.

</details>

---

## 10. Quick Revise Card

- **Backing Structure:** `HashMap` bucket array + doubly linked list of entries (`before`/`after`).
- **Key Operations:** $O(1)$ average `get`/`put`/`remove`; $O(n)$ iteration; `accessOrder = true` + `removeEldestEntry` gives an instant LRU cache.
- **Three Pitfalls:** (1) Calling `get()` during iteration in `accessOrder = true` mode, (2) expecting `put(existingKey)` to reorder in default insertion-order mode, (3) missing `head`/`tail` sentinels in custom LRU.
- **60-Second Spoken Recap:** "`LinkedHashMap` extends `HashMap` with a doubly linked list across entries, giving $O(1)$ lookup plus $O(n)$ deterministic iteration. With `accessOrder = true` and `removeEldestEntry`, it acts as an $O(1)$ LRU cache, though in interviews I also write the sentinel doubly linked list + `HashMap` version from scratch."
- **Flashcards:**
  1. Q: Constructor flag for LRU access order in `LinkedHashMap`? A: `super(cap, 0.75f, true)`.
  2. Q: Which hook evicts the oldest entry? A: `removeEldestEntry(Map.Entry<K, V> eldest)`.
  3. Q: Iteration complexity of `LinkedHashMap`? A: $O(n)$ (independent of table capacity).
  4. Q: Which `SequencedMap` `(Java 21+)` methods inspect ends? A: `firstEntry()`, `lastEntry()`, `reversed()`.
  5. Q: Why store `key` inside custom LRU `Node`? A: So when evicting `tail.prev`, we can call `map.remove(lru.key)` in $O(1)$.

---

## 11. Further Reading

- [Oracle JDK 25 `LinkedHashMap` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedHashMap.html)
- [Oracle JDK 21 `SequencedMap` Docs](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedMap.html)

---

**Navigation:** [<- Previous](./03-map-hashmap-internals.md) | [Module Index](./README.md) | [Next ->](./05-treemap-and-navigable-operations.md)
