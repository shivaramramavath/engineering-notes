# Iterators, Fail-Fast, and `ConcurrentModificationException`

> How Java iterators track structural changes via `modCount`, why enhanced `for` throws `ConcurrentModificationException`, and how to mutate safely during traversal.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Collections Framework Overview](./00-collections-framework-map.md), [ArrayList](./01-list-arraylist-linkedlist-and-legacy.md) |
| **Estimated Time** | 30–40 min |
| **Java Version** | Java 17+ (notes `SequencedCollection` reversed iteration in Java 21+) |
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

Every `Collection<E>` implements `Iterable<E>`, which provides `iterator()`. Lists also provide `listIterator()` for bidirectional traversal and in-place element replacement/insertion.

```mermaid
classDiagram
    class Iterable~E~ {
        <<interface>>
        +iterator() Iterator~E~
    }
    class Iterator~E~ {
        <<interface>>
        +hasNext() boolean
        +next() E
        +remove() void
    }
    class ListIterator~E~ {
        <<interface>>
        +hasPrevious() boolean
        +previous() E
        +set(E) void
        +add(E) void
    }
    Iterable~E~ --> Iterator~E~ : creates
    Iterator~E~ <|-- ListIterator~E~
```

**Three iterator families in the JDK:**
1. **Fail-fast iterators** (`ArrayList`, `HashMap`, `TreeMap`, `ArrayDeque`, `HashSet`): detect structural modifications via `modCount` and throw `ConcurrentModificationException` (CME) on a best-effort basis.
2. **Weakly consistent iterators** (`ConcurrentHashMap`, `ConcurrentLinkedQueue`, `ConcurrentSkipListMap`): never throw CME; reflect some or all updates made after creation.
3. **Snapshot iterators** (`CopyOnWriteArrayList`, `CopyOnWriteArraySet`): iterate over an immutable snapshot of the backing array at iterator creation time; never throw CME and do not support `Iterator.remove()`.

## 2. Internal Structure & How It Works

### How `modCount` & `expectedModCount` Work

Non-concurrent collections in `java.util` maintain an `int modCount` field (defined on `AbstractList` / `AbstractMap` / `HashMap` / etc.) that increments on every **structural modification** (adding/removing elements, `clear()`, resizing/rehashing — **not** `list.set(i, val)` or `map.replace(k, v)`).

When `collection.iterator()` is called:
1. The iterator stores `int expectedModCount = modCount`.
2. On every `next()`, `remove()`, or `ListIterator.add()`/`set()`, the iterator calls `checkForComodification()`:
   ```java
   // Conceptual check inside ArrayList.Itr
   if (modCount != expectedModCount) {
       throw new ConcurrentModificationException();
   }
   ```
3. Calling `iterator.remove()` removes the last returned element **and** updates `expectedModCount = modCount`, keeping the iterator synchronized.
4. Calling `collection.remove(...)` directly increments `modCount` without updating `expectedModCount`, triggering CME on the next iterator call.

> **Important:** Fail-fast behavior is **not** a synchronization guarantee. Under true multithreaded race conditions without synchronization, `modCount` reads may be stale; fail-fast exists primarily to catch single-threaded iteration bugs early.

## 3. Operation Complexity Table

| Operation | `ArrayList.iterator()` | `LinkedList.listIterator()` | `HashMap.keySet().iterator()` | Notes |
| :--- | :---: | :---: | :---: | :--- |
| `hasNext()` | $O(1)$ | $O(1)$ | $O(1)$ | Checks cursor / next non-empty slot |
| `next()` | $O(1)$ | $O(1)$ | $O(1)$ amortized | `HashMap` scans empty buckets; full iteration is $O(\text{capacity} + \text{size})$ |
| `Iterator.remove()` | $O(n)$ | $O(1)$ | $O(1)$ amortized | `ArrayList` shifts trailing elements left |
| `List.removeIf(pred)` | $O(n)$ | $O(n)$ | N/A | `ArrayList` uses a single-pass bitset compaction ($O(n)$ total vs $O(n^2)$ repeated `Iterator.remove()`) |

## 4. When to Use (and When NOT to Use)

- **Use `List.removeIf(predicate)` when:** filtering elements out of an `ArrayList` — it compacts in a single $O(n)$ pass instead of shifting on every removal ($O(n^2)$).
- **Use `Iterator.remove()` when:** removing elements conditionally during traversal of a `HashMap`, `HashSet`, `TreeMap`, or `LinkedList` where you also need the element or index logic.
- **Use `ListIterator` when:** you need bidirectional traversal (`hasPrevious()`/`previous()`), in-place `set()`, or `add()` during list iteration.
- **Do NOT use enhanced `for` (`for (var x : col)`) when:** adding or removing elements from `col` inside the loop.

## 5. Iteration & Modification Rules

1. **Enhanced `for` is syntactic sugar for `Iterator`:**
   `for (E x : list)` compiles to `Iterator<E> it = list.iterator(); while (it.hasNext()) { E x = it.next(); ... }`. Calling `list.remove(x)` inside it will throw `ConcurrentModificationException` (except in the notorious single-case bug when removing the second-to-last element of an `ArrayList`, where `hasNext()` returns `false` before `next()` runs `checkForComodification()` — never rely on this!).
2. **`List.set(i, val)` is NOT structural:** Updating an existing slot does not change `modCount`, though mutating the list size does.
3. **Map iteration:** To remove entries conditionally from a `Map`, either iterate `map.entrySet().iterator()` and call `it.remove()`, use `map.entrySet().removeIf(...)`, or collect keys into a temporary `List` and remove them after the loop.
4. **Reverse iteration in Java 21+:** `list.reversed()` (`SequencedCollection`, Java 21+) returns a reversed view whose iterator also participates in fail-fast `modCount` checks. In Java 17, use `list.listIterator(list.size())` with `hasPrevious()`/`previous()`.

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| Calling `list.remove(x)` inside `for (E x : list)` | `ConcurrentModificationException` (or silently skips last element!) | Use `list.removeIf(...)` or `Iterator.remove()`. |
| Using `Iterator.remove()` in a loop on a large `ArrayList` | $O(n^2)$ time because each removal shifts trailing elements | Use `list.removeIf(predicate)` ($O(n)$ single pass). |
| Calling `it.remove()` twice without `it.next()`, or before `it.next()` | `IllegalStateException` | Always call `it.next()` once before each `it.remove()`. |
| Modifying a `HashMap` key's `hashCode()`/`equals()` fields while in the map | Entry becomes unreachable; `remove()` / `get()` fail silently | Use immutable keys (`String`, `Integer`, `record`). |
| Calling `it.remove()` on `List.of(...)` or `CopyOnWriteArrayList` iterator | `UnsupportedOperationException` | Copy to a mutable `ArrayList` or use `CopyOnWriteArrayList.remove(...)` directly. |

## 7. Usage Snippets

### 7.1 Safe Conditional Removal (`Iterator.remove()` vs `removeIf()`)
```java
// dsa/collections/IteratorsDemo.java — Safe removal patterns
List<Integer> nums = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));

// Pattern A: Single-pass O(n) compaction on ArrayList
nums.removeIf(x -> x % 2 == 0); // [1, 3, 5]

// Pattern B: Map entry removal via entrySet().iterator()
Map<String, Integer> freq = new HashMap<>(Map.of("a", 1, "b", 5, "c", 2));
Iterator<Map.Entry<String, Integer>> it = freq.entrySet().iterator();
while (it.hasNext()) {
    if (it.next().getValue() < 3) {
        it.remove(); // Updates expectedModCount safely
    }
}
```

### 7.2 Bidirectional Traversal & In-Place Update with `ListIterator`
```java
// dsa/collections/ListIteratorDemo.java — Forward update + reverse scan
List<String> words = new ArrayList<>(List.of("a", "b", "c"));
ListIterator<String> lit = words.listIterator();
while (lit.hasNext()) {
    String s = lit.next();
    if ("b".equals(s)) {
        lit.set("B");   // Replace "b"
        lit.add("B2");  // Insert right after "B"
    }
}
// words is now ["a", "B", "B2", "c"]

List<String> reversed = new ArrayList<>();
while (lit.hasPrevious()) {
    reversed.add(lit.previous());
}
// Java 21+ alternative for read-only reverse iteration:
// for (String w : words.reversed()) { ... }
```

### 7.3 `CopyOnWriteArrayList` Snapshot vs `ConcurrentHashMap` Weakly Consistent
```java
// dsa/collections/ConcurrentIterationDemo.java
CopyOnWriteArrayList<String> cow = new CopyOnWriteArrayList<>(List.of("x", "y"));
Iterator<String> cowIt = cow.iterator();
cow.add("z"); // Creates new backing array; cowIt still sees ["x", "y"]

ConcurrentHashMap<String, Integer> chm = new ConcurrentHashMap<>();
chm.put("a", 1);
chm.put("b", 2);
for (String k : chm.keySet()) {
    if ("a".equals(k)) chm.remove("a"); // Weakly consistent: no CME
}
```

**Verified:** Unit tests in `CollectionsPart3SnippetsTest.testNote12Iterators()` compiled with `javac --release 25 -Xlint:all` and passed all assertions (CME trigger, `Iterator.remove()`, `removeIf()`, `ListIterator`, `CopyOnWriteArrayList`, `ConcurrentHashMap`).

## 8. DSA Problems That Need It

1. **Design Peeking Iterator** — Wrap an `Iterator<E>` with a 1-element lookahead cache (`peek()`). *(See also: LeetCode 284)*
2. **Flatten Nested List Iterator** — Use `ArrayDeque<Iterator<NestedInteger>>` or `ListIterator` stack to lazily yield integers without flattening upfront. *(See also: LeetCode 341)*
3. **LRU / LFU Cache Eviction** — Maintaining iterator validity when evicting stale entries from auxiliary buckets.
4. **Graph Adjacency Pruning** — Removing dead edges from `List<Set<Integer>>` during topological peeling using `Iterator.remove()`.
5. **Sweep-Line Active Interval Pruning** — Pruning expired intervals from an active `TreeSet` or `LinkedList` using `Iterator.remove()`.

## 9. Interview Questions & Answers

<details>
<summary>1. Why does enhanced <code>for</code> throw <code>ConcurrentModificationException</code> even in a single-threaded program?</summary>

Enhanced `for` uses `Collection.iterator()` under the hood. The iterator snapshots `expectedModCount = modCount` when created. If you call `collection.remove(...)` directly inside the loop, `modCount` increments while `expectedModCount` does not, so the next `hasNext()`/`next()` detects the mismatch and throws `ConcurrentModificationException`.

</details>

<details>
<summary>2. Why is <code>ArrayList.removeIf()</code> faster than calling <code>Iterator.remove()</code> in a loop?</summary>

Calling `Iterator.remove()` on an `ArrayList` shifts all subsequent elements left by 1 on every removal, costing $O(n^2)$ if $O(n)$ elements are removed. `ArrayList.removeIf()` performs two linear passes using a `BitSet` (marking survivors, then compacting them in one pass), running in $O(n)$ total time.

</details>

<details>
<summary>3. What is the difference between fail-fast and fail-safe (weakly consistent / snapshot) iterators?</summary>

Fail-fast iterators (`ArrayList`, `HashMap`) check `modCount != expectedModCount` and throw `ConcurrentModificationException` on structural changes. Concurrent collections never throw CME: `CopyOnWriteArrayList` iterates over an immutable array snapshot, while `ConcurrentHashMap` uses weakly consistent iterators that tolerate concurrent modifications without locking the whole table.

</details>

## 10. Quick Revise Card

- **Backing Mechanism:** `modCount` (collection) vs `expectedModCount` (iterator).
- **Safe Mutation:** `list.removeIf(pred)` ($O(n)$ on `ArrayList`), `it.remove()`, `ListIterator.set()`/`add()`.
- **Three Pitfalls:** (1) `list.remove()` inside `for-each`, (2) $O(n^2)$ `Iterator.remove()` on `ArrayList`, (3) calling `it.remove()` before `it.next()`.
- **60-Second Spoken Recap:** "Java's standard collections use fail-fast iterators backed by a `modCount` counter. Direct structural modifications during `for-each` desynchronize `expectedModCount` and throw `ConcurrentModificationException`. Use `removeIf()` for $O(n)$ filtering on `ArrayList`, `Iterator.remove()` on maps/sets/linked lists, or `ListIterator` for bidirectional updates."
- **Flashcards:**
  1. Q: Does `list.set(i, v)` increment `modCount`? A: No, it is not a structural modification.
  2. Q: What does `CopyOnWriteArrayList.iterator().remove()` throw? A: `UnsupportedOperationException`.
  3. Q: How do you reverse-iterate a `List` in Java 17 vs Java 21+? A: `list.listIterator(list.size())` with `previous()` (Java 17) vs `list.reversed()` (Java 21+).
  4. Q: Why does `HashMap` iteration take $O(\text{capacity} + \text{size})$? A: It scans empty buckets in the backing table.
  5. Q: Is fail-fast guaranteed across threads? A: No, it is best-effort for bug detection, not thread synchronization.

## 11. Further Reading

- [Oracle JDK 25 `Iterator` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Iterator.html)
- [Oracle JDK 25 `ConcurrentModificationException` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ConcurrentModificationException.html)

---

**Navigation:** [<- Previous](./11-comparators-and-sorting.md) | [Module Index](./README.md) | [Next ->](./13-immutable-and-unmodifiable-collections.md)
