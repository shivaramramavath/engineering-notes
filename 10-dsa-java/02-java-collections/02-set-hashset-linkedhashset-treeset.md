# Set: HashSet, LinkedHashSet, TreeSet

> Choosing between $O(1)$ unordered hashing (`HashSet`), insertion-ordered hashing (`LinkedHashSet`), and $O(\log n)$ sorted navigation (`TreeSet`).

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [00 — Collections Framework Map](./00-collections-framework-map.md) |
| **Estimated Time** | 25–35 min |
| **Java Version** | Java 17+ (`SequencedSet` tagged `(Java 21+)`) |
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

`Set<E>` models a mathematical set with **no duplicate elements** (`add(e)` returns `false` if already present).

```mermaid
classDiagram
    Collection <|-- Set
    Set <|-- SequencedSet
    SequencedSet <|-- SortedSet
    SortedSet <|-- NavigableSet

    Set <|.. HashSet
    SequencedSet <|.. LinkedHashSet
    NavigableSet <|.. TreeSet
```

- **`HashSet<E>`**: Unordered, $O(1)$ average `add`/`contains`/`remove`, allows one `null`.
- **`LinkedHashSet<E>`**: Preserves **insertion order**, implements `SequencedSet` `(Java 21+)`.
- **`TreeSet<E>`**: Sorted via natural order (`Comparable`) or custom `Comparator`, implements `NavigableSet` and `SequencedSet` `(Java 21+)`, **disallows `null`** (unless custom comparator handles `null`).

---

## 2. Internal Structure & How It Works

Each `Set` implementation is a thin wrapper over its corresponding `Map` using a shared dummy value `PRESENT = new Object()`:
- **`HashSet<E>`** wraps `HashMap<E, Object>`.
- **`LinkedHashSet<E>`** wraps `LinkedHashMap<E, Object>` (adds doubly linked `before`/`after` pointers on each entry).
- **`TreeSet<E>`** wraps `TreeMap<E, Object>` (Red-Black tree).

Because `Set` delegates directly to `Map`, all hashing, treeification, load factor (`0.75f`), and `Comparable`/`Comparator` rules are identical to `HashMap` / `TreeMap`.

---

## 3. Operation Complexity Table

| Operation | `HashSet` | `LinkedHashSet` | `TreeSet` |
| :--- | :---: | :---: | :---: |
| `add(e)` | $O(1)$ avg / $O(\log n)$ treeified | $O(1)$ avg | $O(\log n)$ |
| `contains(e)` | $O(1)$ avg / $O(\log n)$ treeified | $O(1)$ avg | $O(\log n)$ |
| `remove(e)` | $O(1)$ avg / $O(\log n)$ treeified | $O(1)$ avg | $O(\log n)$ |
| `floor` / `ceiling` / `lower` / `higher` | N/A | N/A | $O(\log n)$ |
| `first()` / `last()` / `pollFirst()` | N/A | `getFirst()` `(Java 21+)` $O(1)$ | $O(\log n)$ |
| Iteration over $n$ elements | $O(n + \text{capacity})$ | $O(n)$ | $O(n)$ |

---

## 4. When to Use (and When NOT to Use)

- **Use `HashSet` when:** You only need fast deduplication, cycle/visited tracking, or $O(1)$ membership (`contains`).
- **Use `LinkedHashSet` when:** You need $O(1)$ deduplication **and** deterministic insertion-order iteration.
- **Use `TreeSet` when:** You need sorted order, `floor`/`ceiling`/`lower`/`higher`, `subSet` range queries, or dynamic `min`/`max` (`first()`/`last()`).
- **Do NOT use `HashSet<Integer>` for dense small integers `[0, n)`:** A `boolean[]` or `BitSet` is faster and avoids boxing `int` → `Integer`.
- **Do NOT use `TreeSet` when you only need duplicates allowed:** `TreeSet` drops duplicates; for a sorted multiset, use `TreeMap<T, Integer>` storing counts.

---

## 5. Iteration & Modification Rules

- Fail-fast `modCount` throws `ConcurrentModificationException` if you mutate the set inside an enhanced `for` loop.
- Use `Iterator.remove()` or `set.removeIf(predicate)`.
- **Key Immutability Rule:** Never mutate a field of an element that participates in `hashCode()`/`equals()` (for `HashSet`) or `compareTo()`/`compare()` (for `TreeSet`) while it is inside the set—otherwise `contains()` and `remove()` will fail to locate it.

---

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| Custom class in `HashSet` overrides `equals` without `hashCode` (or neither) | Duplicate logical objects accepted; `contains` returns `false` | Use Java `record` or override both `equals` and `hashCode` consistently |
| `TreeSet` comparator returns `a.x - b.x` | Integer overflow flips sort order on large/negative values | Use `Integer.compare(a.x, b.x)` or `Comparator.comparingInt(...)` |
| `TreeSet` comparator returns `0` for distinct objects (e.g., comparing only by `score`) | `TreeSet` treats them as equal and drops the second object! | Break ties using a unique field (e.g., `.thenComparingInt(o -> o.id)`) |
| `TreeSet.add(null)` with natural ordering | `NullPointerException` | Guard against `null` before inserting |

---

## 7. Usage Snippets

### 7.1 `HashSet` Deduplication & Membership

```java
// Snippet: O(1) visited / duplicate detection
Set<String> seen = new HashSet<>();
boolean first = seen.add("alpha"); // true
boolean dup = seen.add("alpha");   // false
```

### 7.2 `LinkedHashSet` Insertion Order (`(Java 21+)` vs Java 17)

```java
// Snippet: Preserving insertion order with LinkedHashSet
SequencedSet<Integer> ordered = new LinkedHashSet<>(List.of(3, 1, 2)); // (Java 21+)
int first21 = ordered.getFirst(); // 3 (Java 21+)
int last21 = ordered.getLast();   // 2 (Java 21+)

// Java 17 equivalent: declare Set<Integer> ordered = new LinkedHashSet<>(...);
int first17 = ordered.iterator().next(); // 3
```

### 7.3 `TreeSet` Navigable Queries

```java
// Snippet: NavigableSet boundary queries in O(log n)
NavigableSet<Integer> tree = new TreeSet<>(List.of(10, 20, 30, 40));
Integer le = tree.floor(25);   // 20 (<= 25)
Integer ge = tree.ceiling(25); // 30 (>= 25)
Integer lt = tree.lower(20);   // 10 (< 20)
Integer gt = tree.higher(20);  // 30 (> 20)
NavigableSet<Integer> range = tree.subSet(15, true, 35, true); // [20, 30]
```

### 7.4 Custom `record` in `HashSet` vs `TreeSet`

```java
// Snippet: Record with automatic equals/hashCode and safe tie-broken Comparator
record Point(int x, int y) {}

Set<Point> hashSet = new HashSet<>(); // equals & hashCode generated by record
NavigableSet<Point> treeSet = new TreeSet<>(
    Comparator.comparingInt(Point::x).thenComparingInt(Point::y)
);
```

**Verified:** Compiled with `javac --release 25 -Xlint:all` and executed in `CollectionsPart1Test.test02SetSnippets()` (all assertions passed).

---

## 8. DSA Problems That Need It

- **Contains Duplicate / Longest Consecutive Sequence:** `HashSet<Integer>` for $O(1)$ `contains(x - 1)` / `contains(x + 1)`.
- **Word Ladder / Shortest Path BFS:** `Set<String> visited = new HashSet<>()` to avoid revisiting states.
- **K-th Largest / Sliding Window Closest Value:** `TreeSet` for $O(\log n)$ `floor`/`ceiling` queries (when elements are distinct or paired with indices).
- **Ordered Deduplication:** `LinkedHashSet` to preserve first-seen order while removing duplicates.

---

## 9. Interview Questions & Answers

<details>
<summary>1. How does <code>HashSet</code> prevent duplicates internally?</summary>

`HashSet` is backed by a `HashMap<E, Object>`. Calling `set.add(e)` calls `map.put(e, PRESENT) == null`. `HashMap` compares `hashCode()` (spread via `(h = key.hashCode()) ^ (h >>> 16)`) and then `equals()` on bucket collisions.

</details>

<details>
<summary>2. Why did my <code>TreeSet</code> drop two different objects that have different fields?</summary>

`TreeSet` uses `compareTo` (or `Comparator.compare`) rather than `equals` to determine uniqueness. If your comparator returns `0` (e.g., comparing only by `priority` without a tie-breaker), `TreeSet` considers the elements equal and refuses to insert the second one.

</details>

<details>
<summary>3. Why is iterating a <code>HashSet</code> $O(n + \text{capacity})$ instead of $O(n)$?</summary>

`HashSet` iterates across every bucket in its backing `HashMap` table—empty or occupied—so a sparsely populated set with a large capacity (e.g., after many removals) still scans `table.length` buckets. `LinkedHashSet` avoids this by walking its doubly linked list in $O(n)$.

</details>

---

## 10. Quick Revise Card

- **Backing Structure:** `HashSet` → `HashMap`; `LinkedHashSet` → `LinkedHashMap`; `TreeSet` → `TreeMap` (Red-Black tree).
- **Key Operations:** `HashSet` $O(1)$ avg `add`/`contains`; `TreeSet` $O(\log n)$ + `floor`/`ceiling`/`lower`/`higher`.
- **Three Pitfalls:** (1) Comparator returning `0` on tie drops elements in `TreeSet`, (2) mutating key fields after insertion, (3) subtraction overflow in `Comparator`.
- **60-Second Spoken Recap:** "`HashSet` gives $O(1)$ average membership via `HashMap`, `LinkedHashSet` adds a doubly linked list for insertion order, and `TreeSet` uses a Red-Black tree for $O(\log n)$ sorted order and `floor`/`ceiling` range queries. Never mutate elements after inserting them, and always break ties in `TreeSet` comparators."
- **Flashcards:**
  1. Q: Does `TreeSet` allow `null` with natural ordering? A: No, throws `NullPointerException`.
  2. Q: How does `TreeSet` check equality? A: `compareTo` / `Comparator.compare == 0`, not `equals`.
  3. Q: Complexity of `HashSet` iteration? A: $O(n + \text{capacity})$.
  4. Q: Difference between `floor(x)` and `lower(x)`? A: `floor` is $\le x$; `lower` is strictly $< x$.
  5. Q: Best way to represent a sorted multiset? A: `TreeMap<E, Integer>` (not `TreeSet`).

---

## 11. Further Reading

- [Oracle JDK 25 `HashSet` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashSet.html)
- [Oracle JDK 25 `TreeSet` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeSet.html)

---

**Navigation:** [<- Previous](./01-list-arraylist-linkedlist-and-legacy.md) | [Module Index](./README.md) | [Next ->](./03-map-hashmap-internals.md)
