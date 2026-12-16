# Immutable and Unmodifiable Collections

> Unmodifiable views (`Collections.unmodifiable*`), truly immutable factory collections (`List.of`, `Set.of`, `Map.of`, `copyOf`), `Arrays.asList`, and `Stream.toList()`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [Collections Framework Overview](./01-collections-framework-overview.md), [Iterators & Fail-Fast](./12-iterators-fail-fast-and-concurrentmodification.md) |
| **Estimated Time** | 25–35 min |
| **Java Version** | Java 17+ (`List.of`/`copyOf` Java 9/10+, `Stream.toList()` Java 16+) |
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

Java distinguishes between two very different guarantees:
- **Unmodifiable View** (`Collections.unmodifiableList(src)`): wraps a backing collection and throws `UnsupportedOperationException` on mutating methods, **but changes to `src` still show through**.
- **Structurally Immutable Collection** (`List.of(...)`, `Set.of(...)`, `Map.of(...)`, `List.copyOf(...)`): owns its own private storage with no external reference, rejects `null`s, and never changes size or element references (though mutable elements stored inside can still mutate).

```mermaid
classDiagram
    class List~E~ {
        <<interface>>
    }
    class UnmodifiableList~E~ {
        -List~E~ backingList
        +get(int) E
        +add(E) throws UnsupportedOperationException
    }
    class ImmutableCollections_ListN~E~ {
        -E[] elements
        +get(int) E
        +add(E) throws UnsupportedOperationException
    }
    class Arrays_ArrayList~E~ {
        -E[] a
        +get(int) E
        +set(int, E) E
        +add(E) throws UnsupportedOperationException
    }
    List~E~ <|.. UnmodifiableList~E~ : live view
    List~E~ <|.. ImmutableCollections_ListN~E~ : List.of / copyOf
    List~E~ <|.. Arrays_ArrayList~E~ : Arrays.asList (fixed-size)
```

## 2. Internal Structure & How It Works

1. **`ImmutableCollections` (`List.of`, `Set.of`, `Map.of`, `copyOf`):**
   - Uses compact specialized classes (`List12` for 1–2 elements stored in fields with zero array allocation; `ListN`, `SetN`, `MapN` using flat open-addressed arrays).
   - **Null-hostile:** Passing `null` as an element, key, or value throws `NullPointerException`.
   - **Duplicate-hostile (`Set.of`, `Map.of`):** Duplicate elements or keys throw `IllegalArgumentException`.
   - **Randomized iteration order (`Set.of`, `Map.of`):** Iteration order is intentionally salted per JVM run so code cannot accidentally depend on it.
   - **`copyOf` optimization:** If the input is already an `ImmutableCollections` instance, `List.copyOf(x)` / `Set.copyOf(x)` / `Map.copyOf(x)` returns `x` in $O(1)$ without copying.
2. **`Arrays.asList(arr)`:**
   - Returns a fixed-size `List` backed directly by `arr`. `set(i, v)` mutates `arr[i]`; `add()`/`remove()` throw `UnsupportedOperationException`; `null` is allowed.
3. **`Stream.toList()` (Java 16+):**
   - Returns an unmodifiable `List` that **allows `null` elements** (unlike `List.of()`).

### Side-by-Side Comparison

| Factory / Wrapper | `add` / `remove` | `set` | `null` Allowed? | Reflects Backing Edits? |
| :--- | :---: | :---: | :---: | :---: |
| `List.of(...)` / `List.copyOf(...)` | Throws `UOE` | Throws `UOE` | No (`NPE`) | No (independent copy) |
| `Collections.unmodifiableList(src)` | Throws `UOE` | Throws `UOE` | Depends on `src` | **Yes** (live view!) |
| `Arrays.asList(arr)` | Throws `UOE` | **Allowed** | Yes | **Yes** (backed by `arr`) |
| `Stream.toList()` (Java 16+) | Throws `UOE` | Throws `UOE` | **Yes** | No |

*(UOE = `UnsupportedOperationException`)*

## 3. Operation Complexity Table

| Operation | `List.of` / `List.copyOf` | `Set.of` / `Map.of` | `Collections.unmodifiable*` | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Creation (from $n$ items) | $O(n)$ | $O(n)$ | $O(1)$ | `copyOf` is $O(1)$ if already immutable |
| `get(index)` / `containsKey` | $O(1)$ | $O(1)$ | Same as backing | `SetN`/`MapN` use open-addressing probe |
| Iteration (`n` elements) | $O(n)$ | $O(n)$ | Same as backing | Compact memory layout, cache-friendly |

## 4. When to Use (and When NOT to Use)

- **Use `List.of` / `Set.of` / `Map.of` when:** defining constant lookup tables (direction vectors, operator precedence, vowel sets, small test inputs) or returning defensive snapshots.
- **Use `List.copyOf` when:** accepting a `Collection` in a constructor/method and needing an independent immutable snapshot.
- **Do NOT use `List.of` / `Arrays.asList` when:** you need a mutable list — wrap with `new ArrayList<>(List.of(...))` instead.
- **Do NOT use `List.of` when:** elements can be `null` (use `Stream.toList()` or `Collections.unmodifiableList(new ArrayList<>(...))`).

## 5. Iteration & Modification Rules

- All iterators over `List.of`, `Set.of`, `Map.of`, `Collections.unmodifiable*`, and `Stream.toList()` throw `UnsupportedOperationException` on `Iterator.remove()`.
- `Collections.unmodifiableList(src)` will still throw `ConcurrentModificationException` if `src` is mutated directly while iterating the unmodifiable view.

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| Passing `int[]` to `Arrays.asList(arr)` | Produces `List<int[]>` of size 1, not `List<Integer>` | Use `Arrays.stream(arr).boxed().toList()` or loop. |
| Assuming `Collections.unmodifiableList(m)` is a snapshot | Mutating `m` silently changes the "unmodifiable" list | Use `List.copyOf(m)` for an independent snapshot. |
| Calling `.add()` on `List.of(...)` or `stream.toList()` | `UnsupportedOperationException` at runtime | Wrap in `new ArrayList<>(...)` or use `Collectors.toCollection(ArrayList::new)`. |
| Passing `null` into `List.of` / `Map.of` / `List.copyOf` | `NullPointerException` | Use `Stream.toList()` or `Collections.unmodifiableList`. |
| Passing duplicate keys to `Map.of` or elements to `Set.of` | `IllegalArgumentException` | Deduplicate first or use `HashMap` / `HashSet`. |

## 7. Usage Snippets

### 7.1 Constant Lookup Tables & Mutable Copies
```java
// dsa/collections/ImmutableLookupDemo.java
Set<Character> vowels = Set.of('a', 'e', 'i', 'o', 'u');
Map<Character, Character> pairs = Map.of(')', '(', ']', '[', '}', '{');

// Need a mutable list initialized with constants:
List<Integer> mutable = new ArrayList<>(List.of(1, 2, 3));
mutable.add(4); // Works
```

### 7.2 Live View (`unmodifiableList`) vs Independent Snapshot (`copyOf`)
```java
// dsa/collections/ViewVsSnapshotDemo.java
List<Integer> source = new ArrayList<>(List.of(1, 2));
List<Integer> view = Collections.unmodifiableList(source);
List<Integer> snapshot = List.copyOf(source);

source.add(3);
// view is now [1, 2, 3]
// snapshot is still [1, 2]
```

### 7.3 `Arrays.asList` Array Backing & `Stream.toList()` Null Handling
```java
// dsa/collections/ArraysAsListDemo.java
String[] arr = {"p", "q"};
List<String> fixed = Arrays.asList(arr);
fixed.set(0, null); // Allowed; arr[0] is now null
// fixed.add("r");  // Throws UnsupportedOperationException

List<String> withNull = Stream.of("x", null, "y").toList(); // Unmodifiable, allows null
```

**Verified:** Unit tests in `CollectionsPart3SnippetsTest.testNote13Immutable()` compiled with `javac --release 25 -Xlint:all` and passed all assertions (`List.of` UOE/NPE, `Set.of` duplicate `IllegalArgumentException`, `unmodifiableList` vs `copyOf`, `Arrays.asList`, `Stream.toList()`).

## 8. DSA Problems That Need It

1. **Valid Parentheses** — Constant `Map.of(')', '(', ...)` for $O(1)$ bracket matching.
2. **Word Ladder / Knight Moves** — Constant `List<int[]>` or `int[][]` direction offsets.
3. **LRU / Snapshot / Immutable Trie Nodes** — Defensive `Map.copyOf` / `List.copyOf` when building persistent or snapshot state.
4. **Roman to Integer** — Constant `Map.of('I', 1, 'V', 5, ...)` symbol table.

## 9. Interview Questions & Answers

<details>
<summary>1. What is the difference between <code>Collections.unmodifiableList(list)</code> and <code>List.copyOf(list)</code>?</summary>

`Collections.unmodifiableList(list)` returns a read-only **view** backed by `list` in $O(1)$ time and space; mutations to `list` are visible through the view. `List.copyOf(list)` creates an independent **immutable snapshot** (rejecting `null` elements) so later mutations to `list` do not affect the copy.

</details>

<details>
<summary>2. Why does <code>Set.of(...)</code> randomize its iteration order?</summary>

`Set.of` and `Map.of` salt hash codes per JVM process so callers cannot rely on an accidental iteration order across runs, preventing brittle code and hash-collision assumptions.

</details>

<details>
<summary>3. How does <code>Stream.toList()</code> differ from <code>Collectors.toList()</code> and <code>List.of()</code>?</summary>

`Stream.toList()` (Java 16+) returns an unmodifiable list that **permits `null`**. `List.of()` returns an immutable list that **forbids `null`**. `Collectors.toList()` returns a `List` (typically `ArrayList`) whose mutability is not guaranteed by spec, though in practice it is mutable; prefer `Collectors.toCollection(ArrayList::new)` when you explicitly need mutability.

</details>

## 10. Quick Revise Card

- **Key Distinction:** `unmodifiable*` = live read-only view; `List.of`/`copyOf` = independent, null-hostile immutable collection.
- **`Arrays.asList`:** Fixed-size view over an array (`set()` allowed, `add()`/`remove()` throw `UOE`, `null` allowed).
- **Three Pitfalls:** (1) `Arrays.asList(int[])` creates `List<int[]>`, (2) `null` in `List.of` throws `NPE`, (3) mutating `src` behind `unmodifiableList(src)`.
- **60-Second Spoken Recap:** "Use `List.of`, `Set.of`, and `Map.of` for constant, null-free immutable data, and `copyOf` for defensive snapshots. Remember that `Collections.unmodifiable*` is only a live view over a mutable backing collection, while `Arrays.asList` is a fixed-size view that still allows `set()`."
- **Flashcards:**
  1. Q: What does `List.copyOf(x)` do if `x` was created with `List.of(...)`? A: Returns `x` directly in $O(1)$ without copying.
  2. Q: Does `Stream.toList()` allow `null`? A: Yes, unlike `List.of()`.
  3. Q: What exception does `Map.of("a", 1, "a", 2)` throw? A: `IllegalArgumentException`.
  4. Q: Can you call `set(0, val)` on `Arrays.asList(...)`? A: Yes, and it updates the backing array.
  5. Q: How do you create a mutable `List` from `List.of(1, 2, 3)`? A: `new ArrayList<>(List.of(1, 2, 3))`.

## 11. Further Reading

- [Oracle JDK 25 `List.of` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#of())
- [Oracle JDK 25 `Collections.unmodifiableList` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Collections.html#unmodifiableList(java.util.List))

---

**Navigation:** [<- Previous](./12-iterators-fail-fast-and-concurrentmodification.md) | [Module Index](./README.md) | [Next ->](./14-streams-for-dsa-when-not-to.md)
