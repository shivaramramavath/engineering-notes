# 01. HashMap Deep-Dive Questions

> Deep-dive Q&A on Java's `HashMap` internals: bit-spreading, power-of-two indexing, load factor `0.75f`, resizing, Red-Black treeification (`8`/`6`/`64`), `equals`/`hashCode` contracts, mutable keys, and `ConcurrentHashMap`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [00. Collections Interview Questions](./00-collections-interview-questions-with-answers.md), [Module 02: Java Collections](../02-java-collections/README.md) |
| **Java Version** | Java 17+ (internals verified against JDK 25.0.1 LTS) |
| **Status** | Complete |

## Contents
1. [Hashing & Bucket Indexing (Q1–Q6)](#1-hashing--bucket-indexing-q1q6)
2. [Capacity, Load Factor & Resizing (Q7–Q13)](#2-capacity-load-factor--resizing-q7q13)
3. [Treeification & Collision Handling (Q14–Q19)](#3-treeification--collision-handling-q14q19)
4. [`equals()`, `hashCode()`, and Mutable Keys (Q20–Q24)](#4-equals-hashcode-and-mutable-keys-q20q24)
5. [`LinkedHashMap` & `ConcurrentHashMap` Internals (Q25–Q28)](#5-linkedhashmap--concurrenthashmap-internals-q25q28)

---

## 1. Hashing & Bucket Indexing (Q1–Q6)

<details>
<summary>1. How does <code>HashMap.hash(Object key)</code> compute the spread hash, and why does it XOR the upper 16 bits?</summary>

In OpenJDK, `HashMap` computes:
```java
// HashMap.hash(Object key) conceptual logic
static int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```
- When the table length `n` is small (e.g., `16` or `64`), the bucket index `(n - 1) & hash` only inspects the lowest $\log_2 n$ bits.
- Without bit-spreading, keys whose `hashCode()` differs only in the upper 16 bits (such as `Float` values or custom bit-packed keys) would collide in the same bucket.
- XORing `h` with `h >>> 16` mixes the upper 16 bits into the lower 16 bits in two fast CPU instructions, while `null` keys always hash to `0`.

</details>

<details>
<summary>2. Why does <code>HashMap</code> use <code>(n - 1) &amp; hash</code> instead of <code>hash % n</code>?</summary>

Because `n` is always a power of two ($2^k$), `n - 1` has a binary representation of `0...0111...1` (exactly $k$ trailing `1` bits). Therefore:
- `(n - 1) & hash` extracts the lowest $k$ bits, which is mathematically identical to `hash % n` for non-negative `hash` and **never produces a negative index** even when `hash` is negative (unlike `%` in Java, which preserves the dividend's sign).
- Bitwise `&` executes in a single CPU cycle, avoiding integer division (`idiv`).

</details>

<details>
<summary>3. How does <code>HashMap</code> handle a <code>null</code> key?</summary>

`HashMap` permits **one `null` key**. `hash(null)` returns `0`, so the `null` key is always placed in bucket `0` (index `0`). Lookup methods (`get`, `containsKey`) check `key == null` via reference equality rather than calling `key.hashCode()` or `key.equals(...)`.

</details>

<details>
<summary>4. What is the difference between <code>put</code>'s collision check when comparing keys?</summary>

When scanning a bucket for an existing key, `HashMap` checks:
```java
if (p.hash == hash && ((k = p.key) == key || (key != null && key.equals(k))))
```
Notice the **short-circuit order**:
1. Compare cached `int` hashes (`p.hash == hash`) first — fast primitive comparison.
2. Compare references (`p.key == key`) — avoids calling `equals()` on identical references (including `null`).
3. Only if hashes match and references differ does it invoke `key.equals(k)`.

</details>

<details>
<summary>5. Why does each <code>Node&lt;K, V&gt;</code> store the computed <code>int hash</code> field?</summary>

Storing `final int hash` inside every `Node` avoids recomputing `key.hashCode()` during:
- Bucket traversal (`p.hash == hash` short-circuits non-matching keys without calling `equals`).
- Table resizing (re-hashing only needs `e.hash & oldCap`, never calling `key.hashCode()` again).
- Tree node comparisons inside `TreeNode`.

</details>

<details>
<summary>6. What happens if two distinct keys have the exact same <code>hashCode()</code>?</summary>

They experience a **hash collision** and map to the same bucket index `(n - 1) & hash`. `HashMap` resolves collisions via **separate chaining**:
- Initially, nodes are appended to a singly-linked list in that bucket.
- If the bucket grows to $\ge 8$ nodes and the table length is $\ge 64$, the bucket converts to a Red-Black tree (`TreeNode`).
- `equals()` distinguishes the keys inside the bucket, so both entries coexist without overwriting each other.

</details>

---

## 2. Capacity, Load Factor & Resizing (Q7–Q13)

<details>
<summary>7. What are the default initial capacity, default load factor, and initial resize threshold of <code>HashMap</code>?</summary>

- **Default initial capacity:** `16` (allocated lazily on the first `put`, not in the no-arg constructor).
- **Default load factor:** `0.75f`.
- **Initial threshold:** `16 * 0.75f = 12`. When the 13th entry is inserted (`++size > threshold`), the table resizes to `32`.

</details>

<details>
<summary>8. Why is `0.75f` chosen as the default load factor instead of `0.5f` or `1.0f`?</summary>

`0.75f` balances **time (collision probability)** and **space (unused array slots)**:
- At `0.5f`, collisions are rare, but half the bucket array sits empty, wasting memory and triggering earlier resizes.
- At `1.0f`, memory is tighter, but bucket chains grow longer, increasing probe time and treeification frequency.
- Under a well-distributed hash function (Poisson distribution with $\lambda = 0.5$ to $0.75$), `0.75f` keeps average bucket length below 1 while using 75% of the table before resizing.

</details>

<details>
<summary>9. If you pass <code>new HashMap&lt;&gt;(100)</code>, what is the actual internal table capacity?</summary>

`HashMap` rounds the requested capacity up to the **next power of two** via `tableSizeFor(cap)`. For `100`, the table capacity is **`128`** ($2^7$), and the resize threshold becomes `128 * 0.75 = 96`.
If you know you will insert $N$ entries without triggering a resize, size the map using:
- Java 19+: `HashMap.newHashMap(N)` (computes `(int) Math.ceil(N / 0.75)` safely).
- Java 17: `new HashMap<>((int) (N / 0.75f) + 1)`.

</details>

<details>
<summary>10. How does <code>HashMap</code> resize from <code>oldCap</code> to <code>2 * oldCap</code> without recomputing modulo?</summary>

Because `oldCap` is a power of two ($2^k$), doubling to $2^{k+1}$ adds **one bit** (the bit at position $k$, which equals `oldCap`) to the index mask `(newCap - 1)`.
For each node `e` in bucket `j`:
- If `(e.hash & oldCap) == 0`, the new bit is `0`, so the node stays at index **`j`** (`lo` list).
- If `(e.hash & oldCap) != 0`, the new bit is `1`, so the node moves to index **`j + oldCap`** (`hi` list).
This splits each bucket into two lists in a single linear pass while preserving relative node order.

</details>

<details>
<summary>11. How did Java 8 fix the infinite-loop bug during concurrent <code>HashMap</code> resizing?</summary>

In Java 7, resizing inserted nodes at the **head** of the new bucket (reversing the linked list). Two threads resizing concurrently could create a **cycle** in a bucket's linked list, causing `get()` to spin forever at 100% CPU.
Java 8+ preserves **tail-insertion order** (`loHead`/`loTail` and `hiHead`/`hiTail`) during resize, eliminating the reversal cycle. However, `HashMap` is still **not thread-safe** (concurrent writes can lose entries or corrupt tree structure); always use `ConcurrentHashMap` for concurrent access.

</details>

<details>
<summary>12. Does <code>HashMap</code> ever shrink its internal bucket array when entries are removed?</summary>

**No.** Calling `remove()` or `clear()` decrements `size` (or nulls out buckets), but `table.length` never shrinks automatically. If a `HashMap` grew to 1 million buckets and you removed 999,990 entries, iterating over `entrySet()` still scans all 1 million buckets ($O(\text{capacity} + \text{size})$), unless you recreate the map.

</details>

<details>
<summary>13. What is the time complexity of iterating over a <code>HashMap</code> vs a <code>LinkedHashMap</code>?</summary>

- `HashMap`: **$O(\text{capacity} + \text{size})$**, because the iterator must scan every slot in `Node<K, V>[] table` to find non-null buckets.
- `LinkedHashMap`: **$O(\text{size})$**, because it follows the doubly-linked list threading directly through the live entries, skipping empty buckets.

</details>

---

## 3. Treeification & Collision Handling (Q14–Q19)

<details>
<summary>14. What are the exact conditions for a <code>HashMap</code> bucket to convert into a Red-Black tree?</summary>

Two conditions must **both** hold (`TREEIFY_THRESHOLD = 8`, `MIN_TREEIFY_CAPACITY = 64`):
1. The number of nodes in the bucket reaches **at least `8`** (specifically, when inserting the 9th node into a bucket whose list length is `>= 8` after traversal, `binCount >= TREEIFY_THRESHOLD - 1`).
2. The hash table length is **at least `64`**.
If the bucket has $\ge 8$ nodes but `table.length < 64`, `HashMap` **resizes** the table instead of treeifying, because doubling the table often disperses the colliding keys.

</details>

<details>
<summary>15. When does a treeified bucket convert back (untreeify) into a linked list?</summary>

During `resize()`, when a `TreeNode` bucket is split into `lo` and `hi` sub-trees, if either sub-tree has **$\le 6$ nodes** (`UNTREEIFY_THRESHOLD = 6`), it is converted back to a plain singly-linked `Node` list. The gap between `8` (treeify) and `6` (untreeify) provides hysteresis to prevent thrashing if a bucket hovers around 7–8 elements.

</details>

<details>
<summary>16. Why does <code>HashMap</code> use a Red-Black tree for large buckets, and what happens if keys are not <code>Comparable</code>?</summary>

Treeification improves worst-case bucket lookup from $O(n)$ to **$O(\log n)$**, protecting against hash-flooding (DoS) attacks where an attacker crafts thousands of keys with identical hashes.
To order nodes in the Red-Black tree, `HashMap` checks:
1. `e.hash` comparison first (`<` or `>`).
2. If hashes are equal, `comparableClassFor(key)` + `compareTo` if the key implements `Comparable<K>` consistently.
3. If keys are not `Comparable` (or `compareTo` returns `0` for non-equal keys), `HashMap` falls back to `tieBreakOrder` using class name and `System.identityHashCode(key)`.

</details>

<details>
<summary>17. Why does Java's <code>HashMap</code> use separate chaining instead of open addressing (linear probing)?</summary>

1. **High load factor tolerance:** Separate chaining degrades gracefully past `0.75f`, whereas linear probing suffers severe primary clustering above `0.7f`.
2. **Clean deletion:** Removing an entry in open addressing requires tombstones or backward-shift repair; separate chaining simply unlinks the node.
3. **Worst-case guarantee:** Separate chaining can treeify individual heavy buckets to $O(\log n)$ without penalizing the rest of the table.

</details>

<details>
<summary>18. What is the probability of a single bucket reaching 8 nodes under a good hash function?</summary>

As documented in OpenJDK's `HashMap` source comments, under random hash codes the bucket length follows a Poisson distribution with parameter $\lambda \approx 0.5$ (for load factor `0.75f`). The probability of a single bucket reaching length 8 is roughly $6 \times 10^{-8}$ (less than one in ten million). Thus, treeification is an emergency safeguard, not a normal-case event.

</details>

<details>
<summary>19. Does `TreeNode` also maintain linked-list pointers?</summary>

**Yes.** `TreeNode<K, V>` extends `LinkedHashMap.Entry<K, V>`, which extends `HashMap.Node<K, V>`. It keeps `next` (and `prev`) pointers alongside `left`, `right`, `parent`, and `red`. Keeping the linked structure makes `resize()` splitting and untreeifying fast and simple without needing full tree traversals.

</details>

---

## 4. `equals()`, `hashCode()`, and Mutable Keys (Q20–Q24)

<details>
<summary>20. What happens if you override <code>equals()</code> without overriding <code>hashCode()</code>?</summary>

Two logically equal objects (`a.equals(b) == true`) will inherit `Object.hashCode()` (distinct identity-based integers) and likely land in **different buckets**.
- `map.put(a, 1); map.get(b)` returns `null`!
- `set.add(a); set.add(b)` stores **both** duplicates in a `HashSet`!

</details>

<details>
<summary>21. What happens if <code>hashCode()</code> always returns a constant (e.g., <code>return 42;</code>)?</summary>

It is *legally* valid (does not violate the `equals`/`hashCode` contract), so correctness is preserved. However, **all keys land in the same bucket**:
- Lookup degrades to $O(n)$ (or $O(\log n)$ if keys are `Comparable` and table length $\ge 64$, otherwise $O(n)$ via `tieBreakOrder` + `TreeNode` or linked list).
- You lose $O(1)$ hash table performance.

</details>

<details>
<summary>22. Why should <code>HashMap</code> keys be immutable (like <code>String</code>, <code>Integer</code>, or Java <code>record</code>s with immutable fields)?</summary>

If you mutate a key's field that contributes to `hashCode()` or `equals()` *after* inserting it into a `HashMap`:
- The entry remains in its original bucket (indexed by the old hash).
- `map.get(key)` hashes the new state, looks in a different bucket, and returns `null`.
- `map.remove(key)` also fails, leaving an unreachable "ghost" entry that leaks memory until the map is cleared or resized (and even after resize, `Node.hash` still holds the *old* hash, so `get` still misses!).

</details>

<details>
<summary>23. What if a key's <code>equals()</code> is inconsistent with <code>compareTo()</code> when a bucket treeifies?</summary>

Inside a `TreeNode` bucket, `HashMap` navigates the BST using `dir = compareTo(k, pk)` when `k` and `pk` have the same `hash` and implement `Comparable`. If `k.compareTo(pk) == 0` when `!k.equals(pk)`, or if `compareTo` orders keys inconsistently, tree search can miss an existing key in the tree. Always ensure `compareTo` is consistent with `equals` (or at minimum is a total order consistent with equality).

</details>

<details>
<summary>24. How should you write <code>equals()</code> and <code>hashCode()</code> for a custom key class in Java 17+?</summary>

Prefer a Java `record` when all fields are value-based and immutable—the compiler generates canonical `equals`, `hashCode`, and `toString` automatically:
```java
// Immutable composite key using Java 17 record
record GridKey(int row, int col) {}
```
For classes, use `Objects.equals` and `Objects.hash` (or manual prime multiplication `31 * h + field` to avoid varargs `Object[]` allocation in hot paths).

</details>

---

## 5. `LinkedHashMap` & `ConcurrentHashMap` Internals (Q25–Q28)

<details>
<summary>25. How does <code>LinkedHashMap</code> preserve insertion order or access order?</summary>

`LinkedHashMap` subclasses `HashMap` and replaces `Node<K, V>` with `LinkedHashMap.Entry<K, V>`, adding `before` and `after` pointers to maintain a global doubly-linked list (`head` to `tail`).
- **Insertion order (`accessOrder = false`, default):** New entries append to `tail`; updating an existing key does not move it.
- **Access order (`accessOrder = true`):** Every `get`, `getOrDefault`, `put` (on existing key), `compute`, or `merge` moves the accessed node to `tail` via `afterNodeAccess`.

</details>

<details>
<summary>26. How does <code>LinkedHashMap.removeEldestEntry</code> enable an $O(1)$ LRU cache?</summary>

`HashMap.putVal` calls the hook `afterNodeInsertion(evict)` at the end of an insertion. `LinkedHashMap` overrides this hook to check `removeEldestEntry(head)`. If it returns `true` (e.g., `size() > capacity`), it removes `head` (the least-recently-used entry when `accessOrder = true`) in $O(1)$ time.

</details>

<details>
<summary>27. How does <code>ConcurrentHashMap</code> (Java 8+) handle resizing concurrently across multiple threads?</summary>

Unlike `HashMap`, `ConcurrentHashMap` supports **cooperative multi-threaded resizing**:
- When a thread triggers a resize, it creates `nextTable` (`2 * oldCap`) and installs a special `ForwardingNode` (with `hash = MOVED = -1`) into each bucket as it finishes migrating that bucket.
- Other threads that encounter a `ForwardingNode` during `put` or `compute` **help migrate** remaining buckets in small strides (`transfer`) instead of blocking idly.
- Concurrent `get()` calls encountering a `ForwardingNode` simply follow it to `nextTable` without blocking.

</details>

<details>
<summary>28. How does <code>ConcurrentHashMap.size()</code> work without locking the whole table?</summary>

Maintaining a single atomic `size` counter would cause severe cache-line contention under high write concurrency. Instead, `ConcurrentHashMap` uses a striped counter design (similar to `LongAdder`): a `baseCount` plus an array of `CounterCell[]` (`@Contended` to avoid false sharing). `size()` sums `baseCount` and all `CounterCell`s without acquiring a global lock, giving an accurate-at-rest (eventually consistent under concurrent writes) count.

</details>

---

**Navigation:** [<- Previous](./00-collections-interview-questions-with-answers.md) | [Module Index](./README.md) | [Next ->](./02-complexity-and-analysis-questions.md)
