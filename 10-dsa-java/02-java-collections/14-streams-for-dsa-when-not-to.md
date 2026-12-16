# Streams for DSA (and When NOT to Use Them)

> Practical Stream API patterns (`IntStream`, `groupingBy`, `toMap`) for clean non-hot-path code, and why hot DSA loops prefer primitive arrays and `for` loops.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Collections Framework Overview](./01-collections-framework-overview.md), [Comparators & Sorting](./11-comparators-and-sorting.md) |
| **Estimated Time** | 25–35 min |
| **Java Version** | Java 17+ (`Stream.toList()` Java 16+) |
| **Status** | Complete |

## Table of Contents
1. [Purpose & Stream Pipeline Model](#1-purpose--stream-pipeline-model)
2. [How Streams Execute (and Where Overhead Comes From)](#2-how-streams-execute-and-where-overhead-comes-from)
3. [Performance Comparison Table](#3-performance-comparison-table)
4. [When to Use Streams (and When NOT to Use Them)](#4-when-to-use-streams-and-when-not-to-use-them)
5. [Common Pitfalls](#5-common-pitfalls)
6. [Usage Snippets](#6-usage-snippets)
7. [DSA Problems Where Streams Help vs Hurt](#7-dsa-problems-where-streams-help-vs-hurt)
8. [Interview Questions & Answers](#8-interview-questions--answers)
9. [Quick Revise Card](#9-quick-revise-card)
10. [Further Reading](#10-further-reading)

---

## 1. Purpose & Stream Pipeline Model

A `Stream<T>` is a **lazy, single-use** pipeline of:
1. **Source:** `collection.stream()`, `Arrays.stream(arr)`, `IntStream.range(0, n)`
2. **Intermediate operations (lazy):** `filter`, `map`, `sorted`, `distinct`, `limit`
3. **Terminal operation (eager trigger):** `toList()`, `collect(...)`, `sum()`, `max()`, `anyMatch(...)`, `forEach(...)`

Primitive specializations (`IntStream`, `LongStream`, `DoubleStream`) avoid boxing `int` $\leftrightarrow$ `Integer` on every element.

## 2. How Streams Execute (and Where Overhead Comes From)

Streams fuse intermediate operations per element (pull-based pipeline), so they do **not** allocate intermediate lists for `filter`/`map`. However, compared to a raw `for` loop on `int[]` or `ArrayList`, streams add:
- **Pipeline & `Spliterator` object allocation** (~tens to hundreds of bytes per stream call — negligible once per query, painful inside an $O(n^2)$ inner loop).
- **Boxing overhead** if you accidentally call `.boxed()` or stream `List<Integer>` instead of `IntStream`.
- **Stateful intermediate ops** (`sorted()`, `distinct()`) must buffer all elements before emitting downstream.
- **No checked exceptions / no early `return` / no `break` with index tracking** (except short-circuiting `anyMatch`/`findFirst`).

### Indicative Benchmark ($n = 1{,}000{,}000$ `int` elements)

| Approach | Indicative Time | Notes |
| :--- | :---: | :--- |
| Enhanced `for (int x : nums)` | `4.24 ms` | Zero allocation, direct array/register loop |
| `Arrays.stream(nums).asLongStream().sum()` | `6.32 ms` | Primitive stream, minimal overhead |
| `Arrays.stream(nums).boxed().mapToLong(Integer::longValue).sum()` | `12.55 ms` | Boxing `1M` `Integer` objects (~3x slower + GC pressure) |

## 3. Performance Comparison Table

| Task | Stream Idiom | Imperative Equivalent | Verdict for DSA |
| :--- | :--- | :--- | :--- |
| Sum / min / max of `int[]` | `Arrays.stream(a).sum()` | `for (int x : a)` | Loop for inner loops; `IntStream` fine once |
| Frequency map | `Collectors.groupingBy(..., counting())` | `map.merge(k, 1, Integer::sum)` | `map.merge` is faster & cleaner for `int` counts |
| Convert `int[]` to `List<Integer>` | `Arrays.stream(a).boxed().toList()` | `List<Integer>` loop | `IntStream` concise for test setup |
| Nested DP / Graph BFS / Two Pointers | Awkward / impossible | `for` / `while` | **Always use imperative loops** |

## 4. When to Use Streams (and When NOT to Use Them)

- **Use Streams when:**
  - Writing expressive one-shot transformations (e.g., `String[]` $\to$ `Map<String, Long>` grouping, sorting + mapping results for output, test data generation).
  - Using `IntStream` / `LongStream` for concise array reductions (`Arrays.stream(arr).max().orElseThrow()`).
- **Do NOT use Streams when:**
  - Inside **hot inner loops** ($O(n^2)$ or $10^6+$ iterations per test case) where allocation and lambda indirection hurt constant factors.
  - You need **indices, two pointers, early `break`/`return`, or mutating local variables** (lambdas require *effectively final* variables).
  - Working with **2D DP tables, BFS/DFS, sliding windows, or monotonic stacks/deques**.
  - **Parallel streams (`parallelStream()`):** Avoid in competitive programming and DSA interviews! `ForkJoinPool.commonPool()` thread contention, boxing, and non-deterministic ordering usually make `parallelStream()` *slower* on typical $n \le 10^5$ inputs and unsafe with shared mutable state.

## 5. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| Reusing a `Stream` after a terminal operation | `IllegalStateException: stream has already been operated upon` | Create a fresh stream from the source. |
| `Collectors.toMap(k, v)` on duplicate keys | `IllegalStateException: Duplicate key` | Provide a 3rd arg merge function: `(a, b) -> a` or `Integer::sum`. |
| Mutating an external `List` inside `forEach` | Non-thread-safe if parallel; anti-pattern | Use `.toList()` or `.collect(...)`. |
| Using `parallelStream()` with `ArrayList.add` | Race condition, `ArrayIndexOutOfBoundsException`, lost elements | Never mutate non-concurrent collections in parallel streams. |
| Streaming `List<Integer>` inside a tight loop | Heavy unboxing/boxing & GC | Extract to `int[]` or use an indexed `for` loop. |

## 6. Usage Snippets

### 6.1 Grouping & Frequency Counting (Stream vs `Map.merge`)
```java
// dsa/collections/StreamVsMergeDemo.java
String[] words = {"apple", "banana", "apple", "cherry", "banana", "apple"};

// Stream approach (returns Map<String, Long>)
Map<String, Long> freqStream = Arrays.stream(words)
        .collect(Collectors.groupingBy(w -> w, Collectors.counting()));

// Imperative DSA preferred approach (fewer allocations, exact Long/Integer control)
Map<String, Long> freqLoop = new HashMap<>();
for (String w : words) {
    freqLoop.merge(w, 1L, Long::sum);
}
```

### 6.2 `Collectors.toMap` with Merge Function & Order Preservation
```java
// dsa/collections/CollectorsToMapDemo.java
String[] words = {"apple", "banana", "apple", "cherry", "banana", "apple"};
Map<String, Integer> firstIndex = IntStream.range(0, words.length)
        .boxed()
        .collect(Collectors.toMap(
                i -> words[i],       // keyMapper
                i -> i,              // valueMapper
                Integer::min,        // mergeFunction for duplicate keys
                LinkedHashMap::new   // preserve insertion order
        ));
```

### 6.3 Mutable vs Unmodifiable List from a Stream
```java
// dsa/collections/StreamCollectListDemo.java
int[] arr = {3, 1, 4, 1, 5};

// Unmodifiable List (Java 16+), allows null
List<Integer> unmodifiable = Arrays.stream(arr).boxed().toList();

// Explicitly mutable ArrayList
List<Integer> mutable = Arrays.stream(arr).boxed()
        .collect(Collectors.toCollection(ArrayList::new));
```

**Verified:** Unit tests and indicative benchmark in `CollectionsPart3SnippetsTest.testNote14Streams()` compiled with `javac --release 25 -Xlint:all` and passed (`n=1,000,000` indicative: `loop=4.24 ms`, `intStream=6.32 ms`, `boxedStream=12.55 ms`).

## 7. DSA Problems Where Streams Help vs Hurt

- **Helps:** Top-$K$ Frequent Words (grouping + sorting), Group Anagrams (grouping by canonical key), Sort Characters By Frequency.
- **Hurts:** Sliding Window Maximum, 0/1 Knapsack DP, Dijkstra's Shortest Path, Binary Search, Two-Pointer Partitioning.

## 8. Interview Questions & Answers

<details>
<summary>1. Why are boxed streams slower than primitive loops in Java?</summary>

`Stream<Integer>` boxes every `int` into an `Integer` heap object (or forces `Integer.intValue()` unboxing) and routes calls through `Spliterator` and functional interfaces. `IntStream` avoids boxing, while a plain `for` loop over `int[]` eliminates pipeline allocation altogether and enables JIT loop vectorization.

</details>

<details>
<summary>2. Why should you avoid <code>parallelStream()</code> in DSA / competitive programming?</summary>

`parallelStream()` splits work across `ForkJoinPool.commonPool()`, which adds splitting/merging overhead that exceeds gains for $n \le 10^5$, breaks deterministic execution, and causes data races if any shared state is mutated.

</details>

<details>
<summary>3. What happens if <code>Collectors.toMap</code> encounters duplicate keys without a merge function?</summary>

It throws `IllegalStateException: Duplicate key ...`. Always pass a merge function such as `(oldVal, newVal) -> oldVal` or `Integer::sum` when keys may repeat.

</details>

## 9. Quick Revise Card

- **Rule of Thumb:** Streams for high-level data shaping & test setup; `for` loops & `Map.merge` for hot DSA algorithms.
- **Avoid:** `boxed()` in hot loops, `parallelStream()` in DSA, `toMap` without a merge function.
- **Indicative (`n=1M`):** `for` loop `4.24 ms` vs `IntStream` `6.32 ms` vs boxed `Stream` `12.55 ms`.
- **60-Second Spoken Recap:** "Java Streams are lazy, single-use pipelines great for readable grouping and one-off transformations, especially with `IntStream`. In hot DSA loops, however, plain `for` loops and `HashMap.merge` avoid boxing, `Spliterator` allocation, and effectively-final lambda restrictions."

## 10. Further Reading

- [Oracle JDK 25 `java.util.stream` Package Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html)

---

**Navigation:** [<- Previous](./13-immutable-and-unmodifiable-collections.md) | [Module Index](./README.md) | [Next ->](./15-concurrent-collections-overview.md)
