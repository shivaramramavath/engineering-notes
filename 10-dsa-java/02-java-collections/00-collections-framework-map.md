# Collections Framework Map

> The big-picture hierarchy of `java.util` — separating `Collection` from `Map`, marker interfaces like `RandomAccess`, and Java 21+ `SequencedCollection` / `SequencedMap`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [Module 01: Java Toolbox](../01-java-toolbox/README.md) |
| **Estimated Time** | 25–35 min |
| **Java Version** | Java 17+ (`SequencedCollection` / `SequencedMap` tagged `(Java 21+)`) |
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

The Java Collections Framework splits into **two disjoint hierarchies**:
1. **`Iterable<E>` → `Collection<E>`**: Single-element containers (`List`, `Set`, `Queue`, `Deque`).
2. **`Map<K, V>`**: Key-value associations (does **not** extend `Collection`).

```mermaid
classDiagram
    Iterable <|-- Collection
    Collection <|-- SequencedCollection
    SequencedCollection <|-- List
    SequencedCollection <|-- Deque
    SequencedCollection <|-- SequencedSet
    Collection <|-- Set
    Collection <|-- Queue
    Queue <|-- Deque
    Set <|-- SequencedSet
    SequencedSet <|-- SortedSet
    SortedSet <|-- NavigableSet

    Map <|-- SequencedMap
    SequencedMap <|-- SortedMap
    SortedMap <|-- NavigableMap

    List <|.. ArrayList
    List <|.. LinkedList
    Deque <|.. ArrayDeque
    Deque <|.. LinkedList
    Set <|.. HashSet
    SequencedSet <|.. LinkedHashSet
    NavigableSet <|.. TreeSet
    Queue <|.. PriorityQueue

    Map <|.. HashMap
    SequencedMap <|.. LinkedHashMap
    NavigableMap <|.. TreeMap
```

> **Note:** `SequencedCollection`, `SequencedSet`, and `SequencedMap` were introduced in **Java 21 (JEP 431)** to unify first/last access and reverse views across ordered collections.

### Key Marker & Capability Interfaces
- **`RandomAccess`**: Implemented by `ArrayList` (not `LinkedList`). Signals $O(1)$ indexed `get(i)` so algorithms like `Collections.binarySearch` choose indexed loops over iterators.
- **`NavigableSet` / `NavigableMap`**: Implemented by `TreeSet` / `TreeMap` for `floor`, `ceiling`, `lower`, `higher`, and range views.
- **`SequencedCollection` / `SequencedMap` `(Java 21+)`**: Provides `getFirst()`, `getLast()`, `addFirst()`, `addLast()`, and `reversed()`.

---

## 2. Internal Structure & How It Works

Each concrete implementation trades memory layout for asymptotic guarantees:
- **Contiguous Arrays (`ArrayList`, `ArrayDeque`, `PriorityQueue`)**: Cache-friendly, zero per-element node overhead, amortized $O(1)$ tail/circular operations.
- **Hash Tables (`HashSet`, `HashMap`, `LinkedHashMap`)**: `Node<K,V>[]` bucket array with chaining and Red-Black treeification for colliding buckets.
- **Linked Nodes (`LinkedList`)**: Doubly linked `Node<E>` objects scattered on the heap; $24\text{–}40$ bytes overhead per element and poor CPU cache locality.
- **Red-Black Trees (`TreeSet`, `TreeMap`)**: Self-balancing binary search tree nodes with $O(\log n)$ guaranteed height.

---

## 3. Operation Complexity Table

| Interface / Concrete Class | Access / Lookup | Insert (End / Key) | Delete (Arbitrary) | Ordered? |
| :--- | :---: | :---: | :---: | :--- |
| `ArrayList` (`List`) | $O(1)$ by index | $O(1)$ amortized | $O(n)$ | Insertion index |
| `LinkedList` (`List`, `Deque`) | $O(n)$ by index | $O(1)$ at ends | $O(n)$ by value/index | Insertion index |
| `ArrayDeque` (`Deque`, `Queue`) | $O(1)$ ends only | $O(1)$ amortized | $O(1)$ ends only | FIFO / LIFO |
| `PriorityQueue` (`Queue`) | $O(1)$ `peek()` | $O(\log n)$ | $O(n)$ `remove(Object)` | Min-heap order |
| `HashSet` / `HashMap` | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | Unordered |
| `LinkedHashSet` / `LinkedHashMap` | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | Insertion or access |
| `TreeSet` / `TreeMap` | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | Sorted (`Comparable`/`Comparator`) |

---

## 4. When to Use (and When NOT to Use)

- **Program to interfaces** (`List<Integer> list = new ArrayList<>();`, `Deque<Integer> stack = new ArrayDeque<>();`) unless you specifically need concrete/navigable methods (`NavigableMap<Integer, Integer> map = new TreeMap<>();`).
- **Do NOT use `Collection` when you need key-value lookup:** `Map` is intentionally separate because `add(E)` and `contains(Object)` semantics do not fit `(K, V)` pairs.
- **Do NOT use `LinkedList` for random access or stacks:** Use `ArrayList` for indexed lists and `ArrayDeque` for stacks/queues.

---

## 5. Iteration & Modification Rules

- All `java.util` collections implement `Iterable<E>` (or expose `entrySet()` / `keySet()` / `values()` on `Map`).
- Structural modification (adding/removing) during an enhanced `for` loop throws `ConcurrentModificationException` via fail-fast `modCount` checks.
- Always use `Iterator.remove()` or `collection.removeIf(predicate)` when filtering in-place.

---

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| Calling `getFirst()` / `reversed()` on a Java 17 target | Compilation failure on JDK 17 | Tag as `(Java 21+)` or use `list.get(0)` / `deque.peekFirst()` |
| Using `Stack` or `Vector` | Synchronized lock overhead on every call | Replace with `ArrayDeque` (stack) and `ArrayList` (list) |
| Using `Collections.binarySearch` on `LinkedList` | $O(n)$ linear traversal per step ($O(n \log n)$ total? No — `Collections.binarySearch` falls back to iterator traversal, still $O(n)$) | Use `ArrayList` (`RandomAccess`) |
| Treating `Map` as a `Collection` | Cannot pass `Map` to methods accepting `Collection<?>` | Pass `map.keySet()`, `map.values()`, or `map.entrySet()` |

---

## 7. Usage Snippets

### 7.1 Interface-First Setup & `ArrayDeque` Stack

```java
// Snippet: Interface-first collections for DSA
List<Integer> list = new ArrayList<>();
Set<String> seen = new HashSet<>();
Map<String, Integer> freq = new HashMap<>();

Deque<Integer> stack = new ArrayDeque<>();
stack.push(1);
stack.push(2);
int top = stack.pop(); // 2 (never use java.util.Stack)
```

### 7.2 `SequencedCollection` `(Java 21+)` vs Java 17 Equivalent

```java
// Snippet: First, last, and reverse access (Java 21+ vs Java 17)
List<Integer> nums = new ArrayList<>(List.of(10, 20, 30));

// Java 21+ (SequencedCollection)
int first21 = nums.getFirst();          // 10
int last21 = nums.getLast();            // 30
int revFirst21 = nums.reversed().getFirst(); // 30 (view, no copy)

// Java 17 equivalent
int first17 = nums.get(0);              // 10
int last17 = nums.get(nums.size() - 1); // 30
```

### 7.3 Checking `RandomAccess`

```java
// Snippet: Choosing indexed loop vs iterator via RandomAccess
static int sum(List<Integer> list) {
    int total = 0;
    if (list instanceof RandomAccess) {
        for (int i = 0; i < list.size(); i++) {
            total += list.get(i);
        }
    } else {
        for (int x : list) {
            total += x;
        }
    }
    return total;
}
```

**Verified:** Compiled with `javac --release 25 -Xlint:all` and executed in `CollectionsPart1Test.test00FrameworkAndSequenced()` (all assertions passed).

---

## 8. DSA Problems That Need It

- **Two Sum / Duplicate Detection:** `HashMap` / `HashSet` for $O(1)$ average lookup (see [03 — HashMap Internals](./03-map-hashmap-internals.md)).
- **Valid Parentheses / Monotonic Stack:** `Deque<Character>` backed by `ArrayDeque` (see [07 — Queue and Deque](./07-queue-and-deque-arraydeque.md)).
- **Level-Order Tree Traversal (BFS):** `Queue<TreeNode>` backed by `ArrayDeque` (see [07 — Queue and Deque](./07-queue-and-deque-arraydeque.md)).
- **Merge K Sorted Lists / Top K Elements:** `PriorityQueue` (see [08 — PriorityQueue](./08-priorityqueue-internals-and-comparators.md)).
- **Calendar / Interval Overlap Queries:** `NavigableMap` backed by `TreeMap` (see [05 — TreeMap](./05-treemap-and-navigable-operations.md)).

---

## 9. Interview Questions & Answers

<details>
<summary>1. Why doesn't <code>Map</code> extend <code>Collection</code> in Java?</summary>

`Collection<E>` models a group of single elements (`add(E)`, `contains(Object)`, `iterator()`). A `Map<K, V>` models key-value pairs where keys are unique and values can duplicate. Instead of forcing a single-element contract, `Map` provides three `Collection` views: `keySet()`, `values()`, and `entrySet()`.

</details>

<details>
<summary>2. What is <code>RandomAccess</code> and why does it matter?</summary>

`RandomAccess` is a marker interface with no methods. Classes like `ArrayList` implement it to advertise $O(1)$ indexed access (`get(i)`), whereas `LinkedList` does not. Standard library algorithms such as `Collections.binarySearch` check `instanceof RandomAccess` to pick indexed access over sequential iterator stepping.

</details>

<details>
<summary>3. What did Java 21 add with <code>SequencedCollection</code>?</summary>

Java 21 (JEP 431) unified ordered collections (`List`, `Deque`, `LinkedHashSet`, `SortedSet`) under `SequencedCollection` (and `LinkedHashMap`/`SortedMap` under `SequencedMap`), adding `getFirst()`, `getLast()`, `addFirst()`, `addLast()`, and `reversed()` without copying elements.

</details>

---

## 10. Quick Revise Card

- **Backing Structure:** Two roots — `Collection` (elements) and `Map` (key-value pairs).
- **Key Operations:** Choose `ArrayList` (index), `ArrayDeque` (ends), `HashMap`/`HashSet` ($O(1)$ key), `TreeMap`/`TreeSet` ($O(\log n)$ sorted), `PriorityQueue` ($O(\log n)$ min-heap).
- **Three Pitfalls:** (1) Using `Stack`/`Vector`, (2) calling `SequencedCollection` APIs when targeting Java 17, (3) indexing into a `LinkedList`.
- **60-Second Spoken Recap:** "Java splits containers into `Collection` and `Map`. For DSA, I program to interfaces like `List`, `Deque`, `Set`, and `Map`, backing them with `ArrayList`, `ArrayDeque`, `HashSet`/`HashMap`, and `TreeMap` depending on whether I need $O(1)$ indexing, FIFO/LIFO ends, $O(1)$ hashing, or $O(\log n)$ sorted range queries."
- **Flashcards:**
  1. Q: Does `Map` extend `Collection`? A: No; it exposes `keySet()`, `values()`, and `entrySet()`.
  2. Q: Which `List` implements `RandomAccess`? A: `ArrayList` (not `LinkedList`).
  3. Q: What replaces `java.util.Stack`? A: `ArrayDeque`.
  4. Q: Which Java version added `SequencedCollection`? A: Java 21 (JEP 431).
  5. Q: Which collection gives $O(\log n)$ `floorKey` / `ceilingKey`? A: `TreeMap` (`NavigableMap`).

---

## 11. Further Reading

- [Oracle JDK 25 `Collection` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collection.html)
- [Oracle JDK 21 `SequencedCollection` Docs](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedCollection.html)
- [Java 08 — Collections (Language Track)](../../01-languages/java/08-collections/README.md)

---

**Navigation:** [<- Previous](../01-java-toolbox/README.md) | [Module Index](./README.md) | [Next ->](./01-list-arraylist-linkedlist-and-legacy.md)
