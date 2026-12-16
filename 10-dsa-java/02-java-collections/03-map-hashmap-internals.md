# Map: HashMap Internals

> How `HashMap` achieves $O(1)$ average lookup — hash spreading, power-of-two masking, `0.75f` load factor, Java 8+ Red-Black treeification (`8`/`6`/`64`), and modern Map APIs.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00 — Collections Framework Map](./00-collections-framework-map.md) |
| **Estimated Time** | 35–45 min |
| **Java Version** | Java 17+ |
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

`HashMap<K, V>` is the workhorse key-value associative table in Java, supporting one `null` key and multiple `null` values.

```mermaid
classDiagram
    Map <|-- HashMap
    Map <|-- SequencedMap
    SequencedMap <|.. LinkedHashMap
    HashMap <|-- LinkedHashMap
```

---

## 2. Internal Structure & How It Works

### 2.1 Bucket Array & Hash Spreading
- Backed by `Node<K, V>[] table`, whose length $n$ is always a **power of two** (default initial capacity **`16`**, lazily allocated on first `put`).
- Hash perturbation spreads upper bits into lower bits so power-of-two masking doesn't ignore high bits:
  $$\text{hash}(k) = h \oplus (h \ggg 16), \quad \text{where } h = k.\text{hashCode}()$$
- Bucket index is computed with bitwise AND instead of `%`:
  $$\text{index} = (n - 1) \ \& \ \text{hash}(k)$$

### 2.2 Resizing (`0.75f` Load Factor)
- `threshold = capacity * loadFactor` (default `16 * 0.75f = 12`).
- When `size > threshold`, `resize()` doubles `table` capacity ($n \to 2n$).
- Because $n$ doubles, each node either stays at `index` or moves to `index + oldCap` depending on a single bit `(e.hash & oldCap) == 0`—no recomputing `hashCode()`.

### 2.3 Java 8+ Treeification (`8` / `6` / `64`)
- Collisions in a bucket start as a singly linked list of `Node<K, V>`.
- Constants in `HashMap`:
  - `TREEIFY_THRESHOLD = 8`
  - `UNTREEIFY_THRESHOLD = 6`
  - `MIN_TREEIFY_CAPACITY = 64`
- When a bucket's chain reaches **$\ge 8$** nodes **and** `table.length >= 64`, that bucket converts to a **Red-Black tree** (`TreeNode<K, V>`), improving worst-case lookup in a single bucket from $O(n)$ to **$O(\log n)$** (when keys are `Comparable`). If `table.length < 64`, `HashMap` resizes instead of treeifying.

---

## 3. Operation Complexity Table

| Operation | Average | Worst Case (Java 8+) | Notes |
| :--- | :---: | :---: | :--- |
| `get(key)` | $O(1)$ | $O(\log n)$ (treeified) / $O(n)$ (non-`Comparable` colliding keys) | $O(1)$ assuming good `hashCode()` |
| `put(key, val)` | $O(1)$ amortized | $O(\log n)$ / $O(n)$ | Resize is $O(n)$ |
| `remove(key)` | $O(1)$ | $O(\log n)$ / $O(n)$ | Unlinks node or updates RB tree |
| `containsKey(key)` | $O(1)$ | $O(\log n)$ / $O(n)$ | Same as `get` |
| `containsValue(val)` | $O(n)$ | $O(n)$ | Scans every bucket |

---

## 4. When to Use (and When NOT to Use)

- **Use `HashMap` when:** You need $O(1)$ average key-value lookup (Two Sum, frequency maps, prefix-sum counts, memoization, sparse graphs).
- **Pre-size for $n$ entries:** Use `HashMap.newHashMap(n)` (Java 19+) or `new HashMap<>((int) Math.ceil(n / 0.75) + 1)` to prevent resizes.
- **Do NOT use `HashMap` when:**
  - Keys are dense integers `[0, n)` → use `int[]` (faster, zero boxing).
  - Keys are ASCII characters → use `int[128]` or `int[26]`.
  - Keys are `enum` constants → use `EnumMap` (array-backed).
  - You need sorted keys or range queries → use `TreeMap`.

---

## 5. Iteration & Modification Rules

- Iterate with `map.entrySet()` when you need both key and value (avoids a second `map.get(key)` lookup).
- Never call `map.put` or `map.remove` inside an enhanced `for` loop over `keySet()`/`entrySet()`.
- Use `Iterator.remove()` on `entrySet().iterator()` or `map.entrySet().removeIf(...)`.

---

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| Using `putIfAbsent(k, new ArrayList<>())` to append | Allocates a throwaway `ArrayList` on every hit and returns `null` on first insert | Use `computeIfAbsent(k, key -> new ArrayList<>()).add(v)` |
| Using mutable objects (`int[]`, `List`, mutable POJO) as keys | Mutating key after `put` changes `hashCode()`, making entry unreachable | Use immutable keys (`String`, `Integer`, `record`) |
| `map.get(k) == 128` or comparing `Integer` values with `==` | `==` fails for `Integer` outside `[-128, 127]` | Use `.equals(...)` or unbox via `getOrDefault(k, 0)` |
| Assuming `HashMap` preserves insertion order | Iteration order appears scrambled | Use `LinkedHashMap` |

---

## 7. Usage Snippets

### 7.1 Frequency Counting (`getOrDefault` and `merge`)

```java
// Snippet: Clean frequency counting with merge()
Map<String, Integer> freq = new HashMap<>();
for (String w : List.of("go", "java", "go")) {
    freq.merge(w, 1, Integer::sum);
}
// Or: freq.put(w, freq.getOrDefault(w, 0) + 1);
```

### 7.2 Adjacency List / Grouping with `computeIfAbsent`

```java
// Snippet: Building a graph adjacency list cleanly
Map<Integer, List<Integer>> adj = new HashMap<>();
adj.computeIfAbsent(0, k -> new ArrayList<>()).add(1);
adj.computeIfAbsent(0, k -> new ArrayList<>()).add(2);
```

### 7.3 Safe Removal During Iteration

```java
// Snippet: Removing entries safely with removeIf
freq.entrySet().removeIf(e -> e.getValue() < 2);
```

### 7.4 Immutable Composite Keys via `record`

```java
// Snippet: Using a record as a composite HashMap key
record Cell(int r, int c) {}
Map<Cell, Integer> dist = new HashMap<>();
dist.put(new Cell(0, 0), 0);
```

**Verified:** Compiled with `javac --release 25 -Xlint:all` and executed in `CollectionsPart1Test.test03HashMapSnippets()` (all assertions passed).

---

## 8. DSA Problems That Need It

- **Two Sum / Subarray Sum Equals K:** `Map<Integer, Integer>` mapping value or prefix sum to index/count.
- **Group Anagrams:** `Map<String, List<String>>` using `computeIfAbsent`.
- **Clone Graph / Copy List with Random Pointer:** `Map<Node, Node>` mapping original node to cloned node (using `dsa.Toolbox.Node`).
- **Memoized DP (Top-Down):** `Map<State, Integer>` when state space is sparse.

---

## 9. Interview Questions & Answers

<details>
<summary>1. Why does <code>HashMap</code> XOR <code>h ^ (h >>> 16)</code> instead of using <code>hashCode()</code> directly?</summary>

Because `table.length` is a power of two, `(n - 1) & hash` only looks at the lowest $\log_2(n)$ bits. If keys have `hashCode()` values that differ only in upper bits (e.g., `Float` or aligned pointers), they would all collide in the same bucket. XORing `h >>> 16` mixes high bits into low bits cheaply.

</details>

<details>
<summary>2. Explain Java 8+ treeification in <code>HashMap</code>.</summary>

When a bucket's linked list reaches `TREEIFY_THRESHOLD = 8` **and** `table.length >= MIN_TREEIFY_CAPACITY (64)`, the bucket converts to a Red-Black tree, reducing worst-case bucket lookup from $O(n)$ to $O(\log n)$. When resizing or removing shrinks a treeified bucket to `UNTREEIFY_THRESHOLD = 6` or fewer, it converts back to a linked list.

</details>

<details>
<summary>3. Why is <code>computeIfAbsent</code> better than <code>putIfAbsent</code> for <code>Map&lt;K, List&lt;V&gt;&gt;</code>?</summary>

`putIfAbsent(k, new ArrayList<>())` eagerly allocates a new `ArrayList` even when `k` is already present, and returns `null` on the first insert (so chaining `.add(v)` throws `NullPointerException`). `computeIfAbsent` only invokes the lambda when `k` is absent and always returns the current non-null value.

</details>

---

## 10. Quick Revise Card

- **Backing Structure:** Power-of-two `Node<K,V>[]` table (default 16, load factor `0.75f`), linked lists + Red-Black trees (`8`/`6`/`64`).
- **Key Operations:** `get`/`put`/`remove` $O(1)$ average, $O(\log n)$ worst-case when treeified.
- **Three Pitfalls:** (1) Mutable keys break `hashCode()`/`equals()`, (2) `putIfAbsent` instead of `computeIfAbsent`, (3) `Integer` `==` beyond `[-128, 127]`.
- **60-Second Spoken Recap:** "`HashMap` stores entries in a power-of-two bucket array using `(n - 1) & (h ^ (h >>> 16))` and resizes at `0.75f` load factor. Since Java 8, buckets with 8+ entries in a table of size 64+ treeify into Red-Black trees for $O(\log n)$ worst-case lookup. In DSA, I use `merge` for counting, `computeIfAbsent` for grouping, and `int[]` instead when keys are small dense integers."
- **Flashcards:**
  1. Q: Default capacity and load factor of `HashMap`? A: `16` and `0.75f`.
  2. Q: `TREEIFY_THRESHOLD`, `UNTREEIFY_THRESHOLD`, `MIN_TREEIFY_CAPACITY`? A: `8`, `6`, `64`.
  3. Q: Why is `table.length` always a power of two? A: So `(n - 1) & hash` computes bucket index via bitmasking instead of `%`.
  4. Q: Complexity of `containsValue`? A: $O(n)$.
  5. Q: Does `HashMap` allow `null` keys? A: Yes, one `null` key (always hashes to bucket `0`).

---

## 11. Further Reading

- [Oracle JDK 25 `HashMap` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html)

---

**Navigation:** [<- Previous](./02-set-hashset-linkedhashset-treeset.md) | [Module Index](./README.md) | [Next ->](./04-linkedhashmap-and-lru.md)
