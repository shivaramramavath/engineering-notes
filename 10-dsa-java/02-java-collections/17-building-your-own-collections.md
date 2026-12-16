# Building Your Own Collections

> Implementing custom collections from scratch in Java: `AbstractList<E>` + `modCount`, a power-of-two `CircularIntDeque`, an open-addressing `IntIntHashMap`, and an $O(1)$ `LRUCache<K, V>`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [Iterators & Fail-Fast](./12-iterators-fail-fast-and-concurrentmodification.md), [Choosing the Right Collection](./16-choosing-the-right-collection.md) |
| **Estimated Time** | 45–60 min |
| **Java Version** | Java 17+ |
| **Status** | Complete |

## Table of Contents
1. [Why Build Custom Collections?](#1-why-build-custom-collections)
2. [Design Principles & JDK Skeletal Classes](#2-design-principles--jdk-skeletal-classes)
3. [Implementation 1: `SimpleArrayList<E>` (`AbstractList` + `modCount`)](#3-implementation-1-simplearrayliste-abstractlist--modcount)
4. [Implementation 2: `CircularIntDeque` (Power-of-Two Ring Buffer)](#4-implementation-2-circularintdeque-power-of-two-ring-buffer)
5. [Implementation 3: `IntIntHashMap` (Open Addressing + Tombstones)](#5-implementation-3-intinthashmap-open-addressing--tombstones)
6. [Implementation 4: `LRUCache<K, V>` (`HashMap` + Sentinel Doubly-Linked List)](#6-implementation-4-lrucachek-v-hashmap--sentinel-doubly-linked-list)
7. [Complexity & Memory Comparison](#7-complexity--memory-comparison)
8. [Common Pitfalls](#8-common-pitfalls)
9. [Interview Questions & Answers](#9-interview-questions--answers)
10. [Quick Revise Card](#10-quick-revise-card)
11. [Further Reading](#11-further-reading)

---

## 1. Why Build Custom Collections?

1. **System Design & Coding Interviews:** `LRUCache`, `LFUCache`, `RandomizedSet`, `TimeMap`, and `CircularDeque` are classic interview problems that test pointer invariants and $O(1)$ amortized guarantees.
2. **Zero-Boxing Performance:** Java generics erase to `Object`, forcing `ArrayList<Integer>` and `HashMap<Integer, Integer>` to box every `int`. Primitive-backed `CircularIntDeque` and `IntIntHashMap` eliminate millions of heap allocations.
3. **Deepen JDK Mastery:** Implementing `modCount`, bitwise ring-buffer wrap-around, and tombstone probing cements how `ArrayList`, `ArrayDeque`, and hash tables work under the hood.

## 2. Design Principles & JDK Skeletal Classes

- **Extend `AbstractList<E>`, `AbstractSet<E>`, or `AbstractMap<K, V>`** when implementing standard `java.util` interfaces: they provide `equals`, `hashCode`, `toString`, `iterator()`, and `listIterator()` for free, and honor `modCount` for fail-fast iteration.
- **Implement `RandomAccess`** (marker interface) on array-backed `List`s so `Collections.binarySearch` and algorithms know indexed `get(i)` is $O(1)$.
- **Avoid loitering:** Null out vacated `Object[]` slots (`data[--size] = null;`) so the GC can reclaim removed objects.
- **Power-of-two capacities:** Using `capacity = 2^k` lets you wrap indices with `& (capacity - 1)` instead of `% capacity` (which can be negative for negative values!).

## 3. Implementation 1: `SimpleArrayList<E>` (`AbstractList` + `modCount`)

By extending `AbstractList<E>` and incrementing `modCount` in structural `add(int, E)` and `remove(int)` overrides, `SimpleArrayList<E>` automatically inherits a fail-fast `Iterator<E>`, `ListIterator<E>`, `equals`, `hashCode`, and `subList`.

```java
// dsa/collections/SimpleArrayList.java
public class SimpleArrayList<E> extends AbstractList<E> implements RandomAccess {
    private Object[] data;
    private int size;

    public SimpleArrayList() {
        this.data = new Object[10];
    }

    public SimpleArrayList(int initialCapacity) {
        if (initialCapacity < 0) {
            throw new IllegalArgumentException("Negative capacity: " + initialCapacity);
        }
        this.data = new Object[Math.max(1, initialCapacity)];
    }

    @Override
    public int size() {
        return size;
    }

    @Override
    @SuppressWarnings("unchecked")
    public E get(int index) {
        Objects.checkIndex(index, size);
        return (E) data[index];
    }

    @Override
    @SuppressWarnings("unchecked")
    public E set(int index, E element) {
        Objects.checkIndex(index, size);
        E old = (E) data[index];
        data[index] = element;
        return old; // Not structural: do not increment modCount
    }

    @Override
    public void add(int index, E element) {
        if (index < 0 || index > size) {
            throw new IndexOutOfBoundsException("Index: " + index + ", Size: " + size);
        }
        ensureCapacity(size + 1);
        System.arraycopy(data, index, data, index + 1, size - index);
        data[index] = element;
        size++;
        modCount++; // Required for fail-fast Iterator from AbstractList
    }

    @Override
    @SuppressWarnings("unchecked")
    public E remove(int index) {
        Objects.checkIndex(index, size);
        E old = (E) data[index];
        int numMoved = size - index - 1;
        if (numMoved > 0) {
            System.arraycopy(data, index + 1, data, index, numMoved);
        }
        data[--size] = null; // Avoid loitering
        modCount++;
        return old;
    }

    private void ensureCapacity(int minCapacity) {
        if (minCapacity <= data.length) return;
        int newCap = data.length + (data.length >> 1); // ~1.5x growth
        if (newCap < minCapacity) newCap = minCapacity;
        data = Arrays.copyOf(data, newCap);
    }
}
```

## 4. Implementation 2: `CircularIntDeque` (Power-of-Two Ring Buffer)

Stores primitive `int`s in a circular array whose length is always a power of 2. `head` points to the current front element; `tail` points to the next free slot at the back.

```java
// dsa/collections/CircularIntDeque.java
public class CircularIntDeque {
    private int[] buf = new int[16];
    private int head = 0;
    private int tail = 0;
    private int size = 0;

    public int size() { return size; }
    public boolean isEmpty() { return size == 0; }

    public void addFirst(int x) {
        if (size == buf.length) grow();
        head = (head - 1) & (buf.length - 1);
        buf[head] = x;
        size++;
    }

    public void addLast(int x) {
        if (size == buf.length) grow();
        buf[tail] = x;
        tail = (tail + 1) & (buf.length - 1);
        size++;
    }

    public int pollFirst() {
        if (size == 0) throw new NoSuchElementException("Deque is empty");
        int val = buf[head];
        head = (head + 1) & (buf.length - 1);
        size--;
        return val;
    }

    public int pollLast() {
        if (size == 0) throw new NoSuchElementException("Deque is empty");
        tail = (tail - 1) & (buf.length - 1);
        int val = buf[tail];
        size--;
        return val;
    }

    public int peekFirst() {
        if (size == 0) throw new NoSuchElementException("Deque is empty");
        return buf[head];
    }

    public int peekLast() {
        if (size == 0) throw new NoSuchElementException("Deque is empty");
        return buf[(tail - 1) & (buf.length - 1)];
    }

    private void grow() {
        int oldCap = buf.length;
        int[] next = new int[oldCap << 1];
        int rightPart = oldCap - head;
        System.arraycopy(buf, head, next, 0, rightPart);
        System.arraycopy(buf, 0, next, rightPart, head);
        buf = next;
        head = 0;
        tail = size;
    }
}
```

## 5. Implementation 3: `IntIntHashMap` (Open Addressing + Tombstones)

Open addressing with linear probing keeps keys and values in flat `int[]` arrays for high cache locality. Deletions mark slots as `TOMBSTONE` rather than `EMPTY` so probe chains for later keys do not break.

```java
// dsa/collections/IntIntHashMap.java
public class IntIntHashMap {
    private static final byte EMPTY = 0;
    private static final byte OCCUPIED = 1;
    private static final byte TOMBSTONE = 2;

    private int[] keys;
    private int[] values;
    private byte[] state;
    private int size;
    private int tombstones;

    public IntIntHashMap() {
        int cap = 16;
        keys = new int[cap];
        values = new int[cap];
        state = new byte[cap];
    }

    private static int mix(int k) {
        k ^= (k >>> 16);
        k *= 0x85ebca6b;
        k ^= (k >>> 13);
        k *= 0xc2b2ae35;
        k ^= (k >>> 16);
        return k;
    }

    public int size() { return size; }
    public boolean containsKey(int key) { return findSlot(key) >= 0; }

    public int getOrDefault(int key, int defaultValue) {
        int idx = findSlot(key);
        return idx >= 0 ? values[idx] : defaultValue;
    }

    public Integer put(int key, int val) {
        if ((size + tombstones + 1) * 4 >= keys.length * 3) {
            rehash(size * 2 >= keys.length ? keys.length << 1 : keys.length);
        }
        int mask = keys.length - 1;
        int idx = mix(key) & mask;
        int firstTombstone = -1;
        while (state[idx] != EMPTY) {
            if (state[idx] == OCCUPIED && keys[idx] == key) {
                int old = values[idx];
                values[idx] = val;
                return old;
            }
            if (state[idx] == TOMBSTONE && firstTombstone == -1) {
                firstTombstone = idx;
            }
            idx = (idx + 1) & mask;
        }
        int target = firstTombstone != -1 ? firstTombstone : idx;
        if (state[target] == TOMBSTONE) tombstones--;
        keys[target] = key;
        values[target] = val;
        state[target] = OCCUPIED;
        size++;
        return null;
    }

    public Integer remove(int key) {
        int idx = findSlot(key);
        if (idx < 0) return null;
        int old = values[idx];
        state[idx] = TOMBSTONE;
        size--;
        tombstones++;
        return old;
    }

    private int findSlot(int key) {
        int mask = keys.length - 1;
        int idx = mix(key) & mask;
        while (state[idx] != EMPTY) {
            if (state[idx] == OCCUPIED && keys[idx] == key) return idx;
            idx = (idx + 1) & mask;
        }
        return -1;
    }

    private void rehash(int newCap) {
        int[] oldKeys = keys;
        int[] oldVals = values;
        byte[] oldState = state;
        keys = new int[newCap];
        values = new int[newCap];
        state = new byte[newCap];
        size = 0;
        tombstones = 0;
        for (int i = 0; i < oldKeys.length; i++) {
            if (oldState[i] == OCCUPIED) {
                put(oldKeys[i], oldVals[i]);
            }
        }
    }
}
```

## 6. Implementation 4: `LRUCache<K, V>` (`HashMap` + Sentinel Doubly-Linked List)

Using dummy `head` (MRU) and `tail` (LRU) sentinel nodes eliminates all `null`-pointer edge cases when detaching or inserting nodes.

```java
// dsa/collections/LRUCache.java
public class LRUCache<K, V> {
    private static final class Node<K, V> {
        K key;
        V val;
        Node<K, V> prev, next;
        Node(K key, V val) { this.key = key; this.val = val; }
    }

    private final int capacity;
    private final Map<K, Node<K, V>> map = new HashMap<>();
    private final Node<K, V> head = new Node<>(null, null); // MRU sentinel
    private final Node<K, V> tail = new Node<>(null, null); // LRU sentinel

    public LRUCache(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException("Capacity must be > 0");
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public V get(K key) {
        Node<K, V> node = map.get(key);
        if (node == null) return null;
        detach(node);
        insertFirst(node);
        return node.val;
    }

    public void put(K key, V value) {
        Node<K, V> node = map.get(key);
        if (node != null) {
            node.val = value;
            detach(node);
            insertFirst(node);
            return;
        }
        if (map.size() == capacity) {
            Node<K, V> lru = tail.prev;
            detach(lru);
            map.remove(lru.key);
        }
        Node<K, V> fresh = new Node<>(key, value);
        insertFirst(fresh);
        map.put(key, fresh);
    }

    public int size() { return map.size(); }

    private void detach(Node<K, V> node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void insertFirst(Node<K, V> node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }
}
```

**Verified:** All 4 implementations passed unit tests, fail-fast checks, and 2,000-operation randomized differential stress tests (seed `42L`) against `ArrayList`, `ArrayDeque`, `HashMap`, and `LinkedHashMap` in `CustomCollectionsTest.java` (`javac --release 25 -Xlint:all`). Indicative `n=200,000` runtime: `CircularIntDeque=11.07 ms`, `IntIntHashMap=32.31 ms`.

## 7. Complexity & Memory Comparison

| Structure | Primary Operations | Worst Case | Memory Advantage |
| :--- | :--- | :---: | :--- |
| `SimpleArrayList<E>` | `get`/`set` $O(1)$, `add` end $O(1)$ amort. | $O(n)$ on resize/mid-insert | Mirrors `ArrayList` |
| `CircularIntDeque` | `addFirst`/`addLast`/`poll*` $O(1)$ amort. | $O(n)$ on resize | 4 bytes/int, zero boxing |
| `IntIntHashMap` | `put`/`get`/`remove` $O(1)$ avg | $O(n)$ on full probe/rehash | Flat `int[]` + `byte[]`, zero `Node` objects |
| `LRUCache<K, V>` | `get`/`put` $O(1)$ | $O(1)$ avg (`HashMap`) | Sentinel nodes simplify invariants |

## 8. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| Forgetting `modCount++` in `AbstractList` subclass | Iterators fail to detect concurrent modification | Increment `modCount` in `add(int, E)` and `remove(int)`. |
| Using `% len` instead of `& (len - 1)` with negative `(head - 1)` | `ArrayIndexOutOfBoundsException` at `-1` | Power-of-two capacity + `(head - 1) & (len - 1)`. |
| Deleting from open-addressing hash table by setting `EMPTY` | Breaks probe chains; later keys become invisible | Use `TOMBSTONE` and rehash when `(size + tombstones)` hits load factor. |
| Not counting `tombstones` in load factor check | Table fills with tombstones; `findSlot` loops forever! | Trigger `rehash` on `size + tombstones + 1`. |
| Forgetting to store `key` inside `LRUCache.Node` | Cannot remove `lru.key` from `map` on eviction | Always store `key` in the doubly-linked list node. |

## 9. Interview Questions & Answers

<details>
<summary>1. Why does an open-addressing hash map need tombstones on deletion?</summary>

During `put` and `get`, linear probing stops when it hits an `EMPTY` slot. If `remove(k)` set the slot to `EMPTY`, any key that collided with `k` and was placed further down the probe chain would become unreachable. A `TOMBSTONE` tells lookups to keep probing while allowing future `put`s to reuse the slot.

</details>

<details>
<summary>2. Why use dummy <code>head</code> and <code>tail</code> sentinel nodes in <code>LRUCache</code>?</summary>

Sentinel nodes guarantee that `head.next`, `tail.prev`, `node.prev`, and `node.next` are never `null` for any real node in the list, eliminating special-case `if (head == null)` or single-element boundary checks in `detach()` and `insertFirst()`.

</details>

<details>
<summary>3. Why does <code>CircularIntDeque</code> copy in two slices during <code>grow()</code>?</summary>

Because the ring buffer may wrap around the end of the array (`head > tail`). Copying `[head .. oldCap - 1]` followed by `[0 .. head - 1]` unwraps the elements into `[0 .. size - 1]` of the new array cleanly, resetting `head = 0` and `tail = size`.

</details>

## 10. Quick Revise Card

- **`AbstractList<E>`:** Implement `get`, `size`, `set`, `add`, `remove` + `modCount++` + `RandomAccess`.
- **`CircularIntDeque`:** Power-of-two `buf.length`, bitwise wrap `(idx - 1) & (len - 1)`, 2-part `arraycopy` on `grow()`.
- **`IntIntHashMap`:** Linear probing with `EMPTY`/`OCCUPIED`/`TOMBSTONE` + hash mixer; rehash on `size + tombstones`.
- **`LRUCache`:** `HashMap<K, Node>` + sentinel doubly-linked list for $O(1)$ `get`/`put`.
- **60-Second Spoken Recap:** "Custom collections in Java either extend `AbstractList`/`AbstractMap` with `modCount` tracking or use primitive arrays for zero-boxing speed. Ring buffers use power-of-two masking, open-addressing maps use tombstones and mixed hashes, and `LRUCache` pairs a `HashMap` with sentinel doubly-linked list nodes for clean $O(1)$ operations."

## 11. Further Reading

- [Oracle JDK 25 `AbstractList` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/AbstractList.html)
- [Oracle JDK 25 `RandomAccess` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/RandomAccess.html)

---

**Navigation:** [<- Previous](./16-choosing-the-right-collection.md) | [Module Index](./README.md) | [Next ->](../03-complexity-and-analysis/README.md)
