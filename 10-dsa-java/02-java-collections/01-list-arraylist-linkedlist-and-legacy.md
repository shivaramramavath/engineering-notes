# List: ArrayList, LinkedList, and Legacy

> Resizable contiguous array (`ArrayList`) vs doubly linked list (`LinkedList`) — why `ArrayList` dominates DSA and why `Vector`/`Stack` are retired.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [00 — Collections Framework Map](./00-collections-framework-map.md) |
| **Estimated Time** | 30–40 min |
| **Java Version** | Java 17+ (`getFirst()` / `reversed()` tagged `(Java 21+)`) |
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

`List<E>` models an ordered sequence allowing duplicate elements and positional access (`get(int)`, `set(int, E)`).

```mermaid
classDiagram
    SequencedCollection <|-- List
    List <|.. ArrayList
    List <|.. LinkedList
    Deque <|.. LinkedList
    RandomAccess <|.. ArrayList
```

- **`ArrayList<E>`**: Implements `List`, `RandomAccess`, `Cloneable`, `Serializable`, and `SequencedCollection` `(Java 21+)`.
- **`LinkedList<E>`**: Implements both `List` and `Deque` (doubly linked list), but **not** `RandomAccess`.
- **Legacy (`Vector`, `Stack`)**: Java 1.0 synchronized classes; **never** use in DSA or new code.

---

## 2. Internal Structure & How It Works

### `ArrayList` Backing Array & Growth
- Backed by `Object[] elementData`.
- Constructing `new ArrayList<>()` starts with an empty shared array and lazily allocates capacity **`10`** on the first `add`.
- When full, `grow()` allocates `oldCapacity + (oldCapacity >> 1)` (**~1.5x** growth) and copies elements via `Arrays.copyOf`.
- Because $1.5\times$ geometric growth doubles capacity every ~2 resizes, $n$ appends copy $O(n)$ elements total, yielding **$O(1)$ amortized** `add(E)`.

### `LinkedList` Node Layout
- Maintains `first` and `last` pointers to `Node<E> { E item; Node<E> next; Node<E> prev; }`.
- `get(int index)` walks from `first` or `last` depending on whether `index < (size >> 1)` — still **$O(n)$** worst case, plus pointer-chasing cache misses.

---

## 3. Operation Complexity Table

| Operation | `ArrayList` | `LinkedList` | Notes |
| :--- | :---: | :---: | :--- |
| `get(i)` / `set(i, e)` | $O(1)$ | $O(n)$ | `ArrayList` is `RandomAccess` |
| `add(e)` (append) | $O(1)$ amortized | $O(1)$ | `ArrayList` worst-case resize is $O(n)$ |
| `add(0, e)` / `remove(0)` | $O(n)$ | $O(1)$ | `ArrayList` shifts `size - 1` elements |
| `add(i, e)` / `remove(i)` | $O(n)$ | $O(n)$ | `LinkedList` must traverse to `i` first |
| `remove(Object)` / `contains(Object)` | $O(n)$ | $O(n)$ | Linear scan using `.equals()` |
| `size()` / `isEmpty()` | $O(1)$ | $O(1)$ | Stored field |

---

## 4. When to Use (and When NOT to Use)

- **Use `ArrayList` when:**
  - You need $O(1)$ random access (`get(i)`), dynamic resizing, or compact memory.
  - You build adjacency lists (`List<List<Integer>>`), collect results, or sort with `Collections.sort`.
- **Pre-size `new ArrayList<>(n)` when:** You know the final size `n` upfront to avoid intermediate resize copies.
- **Do NOT use `ArrayList` when:**
  - You repeatedly `add(0, e)` or `remove(0)` (use `ArrayDeque` instead).
  - You need $O(1)$ membership checks (use `HashSet`).
- **Do NOT use `LinkedList` in DSA:** Even for queues/deques, `ArrayDeque` is faster and uses far less memory; for LRU cache $O(1)$ node removal, build an intrusive doubly linked list + `HashMap` (since `LinkedList` does not expose its internal `Node` references).

---

## 5. Iteration & Modification Rules

- Both `ArrayList` and `LinkedList` track structural modifications with `modCount`.
- Removing elements inside an enhanced `for (int x : list)` loop throws `ConcurrentModificationException`.
- Removing by index in a forward `for (int i = 0; i < list.size(); i++)` loop skips the element that shifts into index `i`.
- **Safe fixes:** Use `Iterator.remove()`, `list.removeIf(predicate)`, or iterate backward when removing by index from an `ArrayList`.

---

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| `list.remove(x)` on `List<Integer>` where `x` is `int` | Calls `remove(int index)` instead of `remove(Object)`, causing `IndexOutOfBoundsException` or wrong deletion | Call `list.remove(Integer.valueOf(x))` |
| Mutating backing list while holding `subList(l, r)` | `ConcurrentModificationException` on subsequent `subList` access | Copy `new ArrayList<>(list.subList(l, r))` if structural edits follow |
| `Arrays.asList(arr)` structural mutation | `UnsupportedOperationException` on `add`/`remove` (fixed-size view) | Wrap with `new ArrayList<>(Arrays.asList(arr))` |
| `ArrayList.remove(0)` inside a BFS loop | $O(n^2)$ total time (TLE on $n = 10^5$) | Use `ArrayDeque.pollFirst()` ($O(1)$) |

---

## 7. Usage Snippets

### 7.1 Safe In-Place Removal (`Iterator.remove()` and `removeIf()`)

```java
// Snippet: Safe removal in ArrayList without skipping or CME
List<Integer> nums = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5, 6));

Iterator<Integer> it = nums.iterator();
while (it.hasNext()) {
    if (it.next() % 2 == 0) {
        it.remove();
    }
}
// Or concise Java 8+ predicate:
nums.removeIf(x -> x > 3); // [1, 3]
```

### 7.2 `remove(int)` vs `remove(Object)` on `List<Integer>`

```java
// Snippet: Disambiguating index vs value removal
List<Integer> items = new ArrayList<>(List.of(10, 20, 30));
items.remove(Integer.valueOf(20)); // removes value 20 -> [10, 30]
// items.remove(20); // would call remove(int index) -> IndexOutOfBoundsException!
```

### 7.3 Converting Between `int[]` and `List<Integer>`

```java
// Snippet: Converting int[] <-> List<Integer>
int[] raw = {3, 1, 4};
List<Integer> immutable = Arrays.stream(raw).boxed().toList();       // Java 16+ unmodifiable
List<Integer> mutable = new ArrayList<>(immutable);                  // mutable copy
int[] back = mutable.stream().mapToInt(Integer::intValue).toArray(); // back to int[]
```

### 7.4 Pre-Sizing & `(Java 21+)` First/Last Access

```java
// Snippet: Pre-sizing ArrayList and Java 21+ vs Java 17 end access
int n = 1000;
List<Integer> list = new ArrayList<>(n); // avoids ~10 intermediate resizes
list.add(10);
list.add(20);

int last21 = list.getLast();             // (Java 21+)
int last17 = list.get(list.size() - 1);  // Java 17 equivalent
```

**Verified:** Compiled with `javac --release 25 -Xlint:all` and executed in `CollectionsPart1Test.test01ListSnippets()` (all assertions passed).

---

## 8. DSA Problems That Need It

- **Dynamic Arrays & Prefix Sums:** Pre-sized `ArrayList` for variable-length outputs (e.g., Pascal's Triangle, Spiral Matrix).
- **Graph Adjacency Lists:** `List<List<Integer>> adj = new ArrayList<>(n)` for $O(1)$ neighbor iteration.
- **Interval Merging:** `List<int[]> merged = new ArrayList<>()` using `merged.get(merged.size() - 1)` (or `merged.getLast()` `(Java 21+)`).
- **Backtracking Result Collection:** `res.add(new ArrayList<>(path))` (snapshot copy so future `path.remove(...)` calls do not mutate saved results).

---

## 9. Interview Questions & Answers

<details>
<summary>1. How does <code>ArrayList</code> grow when capacity is exceeded, and why is <code>add</code> amortized $O(1)$?</summary>

OpenJDK `ArrayList` starts with default capacity `10` on first insertion and grows via `oldCapacity + (oldCapacity >> 1)` (~1.5x). Across $n$ appends, the total number of copied elements is a geometric series $\sum c_k < 3n$, so total work is $O(n)$ and amortized cost per `add` is $O(1)$.

</details>

<details>
<summary>2. Why is <code>LinkedList</code> almost never used in Java DSA despite $O(1)$ head/tail operations?</summary>

Each `LinkedList` element allocates a separate `Node` object with `prev` and `next` pointers, causing high memory overhead and poor CPU cache locality. `ArrayDeque` gives $O(1)$ amortized head/tail operations in a contiguous circular array, and `LinkedList` does not expose `Node` handles for $O(1)$ mid-list deletion anyway.

</details>

<details>
<summary>3. Why is <code>Stack</code> discouraged in Java?</summary>

`java.util.Stack` extends `Vector`, which synchronizes every method (`push`, `pop`, `peek`, `get`) and exposes random-access `Vector` methods that break LIFO encapsulation. `ArrayDeque` is unsynchronized, faster, and implements `Deque`.

</details>

---

## 10. Quick Revise Card

- **Backing Structure:** `ArrayList` = `Object[]` (~1.5x growth, default 10); `LinkedList` = doubly linked `Node<E>`.
- **Key Operations:** `ArrayList.get(i)` $O(1)$, `add(e)` $O(1)$ amortized, `remove(0)` $O(n)$; `LinkedList.get(i)` $O(n)$.
- **Three Pitfalls:** (1) `list.remove(int)` vs `list.remove(Integer.valueOf(x))`, (2) `ArrayList.remove(0)` in a loop, (3) forgetting `new ArrayList<>(path)` when saving backtracking snapshots.
- **60-Second Spoken Recap:** "`ArrayList` is a contiguous resizable array with `RandomAccess`, $O(1)$ indexed lookup, and $O(1)$ amortized append via 1.5x growth. `LinkedList` is a doubly linked list with $O(n)$ indexing and poor cache locality. In DSA, I use `ArrayList` for lists and `ArrayDeque` for queues/stacks, never `Vector` or `Stack`."
- **Flashcards:**
  1. Q: Default initial capacity of `ArrayList`? A: `10` (lazily allocated on first `add`).
  2. Q: `ArrayList` growth factor in OpenJDK? A: `oldCapacity + (oldCapacity >> 1)` (~1.5x).
  3. Q: Time complexity of `LinkedList.get(i)`? A: $O(n)$.
  4. Q: How to remove value `5` from `List<Integer>`? A: `list.remove(Integer.valueOf(5))`.
  5. Q: Is `Arrays.asList(...)` resizable? A: No; `add`/`remove` throw `UnsupportedOperationException`.

---

## 11. Further Reading

- [Oracle JDK 25 `ArrayList` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayList.html)
- [Oracle JDK 25 `LinkedList` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedList.html)

---

**Navigation:** [<- Previous](./00-collections-framework-map.md) | [Module Index](./README.md) | [Next ->](./02-set-hashset-linkedhashset-treeset.md)
