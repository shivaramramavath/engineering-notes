# `BitSet`

> Dynamically sized vector of bits backed by `long[]`, delivering $O(N/64)$ word-parallel bitwise operations (`and`, `or`, `xor`, `cardinality`) and compact memory usage.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [01-arraylist-and-dynamic-arrays](./01-list-arraylist-linkedlist-and-legacy.md) |
| **Estimated Time** | 25–35 min |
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

`java.util.BitSet` is a standalone utility class (it does **not** implement `Collection` or `Set`) that represents a mutable, auto-growing array of boolean flags packed 64 bits per `long`.

```mermaid
classDiagram
    class Object
    class Cloneable {
        <<interface>>
    }
    class Serializable {
        <<interface>>
    }
    class BitSet {
        -long[] words
        -int wordsInUse
        +set(int)
        +clear(int)
        +get(int)
        +and(BitSet)
        +or(BitSet)
        +cardinality()
    }

    Object <|-- BitSet
    Cloneable <|.. BitSet
    Serializable <|.. BitSet
```

---

## 2. Internal Structure & How It Works

- **Backing array:** `long[] words`, where each `long` stores 64 bits.
  - Word index for bit `i`: `i >> 6` (`i / 64`).
  - Bit mask within that word: `1L << i` (Java shifts `long` by `i & 63`).
- **`wordsInUse`:** Tracks the number of active `long` words up to the highest set bit (`0` when empty). Operations like `and`, `or`, `cardinality()`, and `equals()` only scan up to `wordsInUse`, ignoring trailing zero words.
- **Memory advantage:**
  - `boolean[1_000_000]` uses ~1 MB (1 byte per boolean in HotSpot).
  - `HashSet<Integer>` for 1,000,000 ints uses ~36–48 MB.
  - `BitSet(1_000_000)` uses **~125 KB** (1 bit per flag) and processes **64 bits per CPU instruction** during `and`/`or`/`xor`/`cardinality` (`Long.bitCount`).

---

## 3. Operation Complexity Table

Let $N$ be the highest bit index (or `wordsInUse * 64`).

| Operation | Time Complexity | Notes |
| :--- | :---: | :--- |
| `get(i)` / `clear(i)` / `flip(i)` | $O(1)$ | Single word read/bitwise op |
| `set(i)` | $O(1)$ amortized | Grows `words[]` if `i >= size()` |
| `and` / `or` / `xor` / `andNot` | $O(N / 64)$ | Word-by-word `long` bitwise loop |
| `cardinality()` | $O(N / 64)$ | Sums `Long.bitCount(words[w])` |
| `nextSetBit(from)` / `nextClearBit(from)` | $O(N / 64)$ worst | Uses `Long.numberOfTrailingZeros` |
| `length()` / `isEmpty()` | $O(1)$ | Computed from `wordsInUse` and top word |

---

## 4. When to Use (and When NOT to Use)

- **Use `BitSet` when:**
  - Tracking dense integer membership in `[0, N]` (e.g., Sieve of Eratosthenes, visited flags, graph reachability bitsets, subset intersection/union).
  - You need fast set intersection/union/popcount (`and`, `or`, `cardinality`) on sets of hundreds or thousands of elements.
- **Do NOT use `BitSet` when:**
  - Indices are **sparse** or huge (e.g., `{1, 10^9}`) $\rightarrow$ `BitSet` allocates `words` up to $10^9 / 64$ longs (~125 MB)! Use `HashSet<Integer>` instead.
  - Indices can be **negative** $\rightarrow$ `BitSet` throws `IndexOutOfBoundsException` for `index < 0`.
  - You need a `Set<Integer>` key in a `HashMap` while mutating it $\rightarrow$ `BitSet` is mutable (`hashCode` changes on `set`/`clear`).

---

## 5. Iteration & Modification Rules

`BitSet` does not implement `Iterable`. The idiomatic, zero-boxing way to iterate over every set bit is `nextSetBit(int fromIndex)`:

```java
for (int i = bs.nextSetBit(0); i >= 0; i = bs.nextSetBit(i + 1)) {
    // process set bit i
    if (i == Integer.MAX_VALUE) break; // prevent i + 1 overflow
}
```

- `BitSet` is **not** thread-safe; synchronize externally if mutated concurrently.

---

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| **Confusing `size()`, `length()`, and `cardinality()`** | `size()` returns `64` even when only bit `1` and `10` are set! | `cardinality()` = count of `true` bits (`2`); `length()` = `highestSetBit + 1` (`11`); `size()` = allocated bits (`64`). |
| **Using `BitSet` for sparse large integers** | `bs.set(1_000_000_000)` allocates ~125 MB (`OutOfMemoryError` on tight heaps). | Use `HashSet<Integer>` for sparse or unbounded values. |
| **Mutating `BitSet` in-place during `and`/`or`** | `a.and(b)` mutates `a`! | Clone first if `a` is still needed: `BitSet c = (BitSet) a.clone(); c.and(b);`. |
| **Negative bit index** | `IndexOutOfBoundsException`. | Offset negative values (e.g., `val + OFFSET`) or use `HashSet`. |

---

## 7. Usage Snippets

### Snippet 1: Sieve of Eratosthenes with `BitSet`

```java
// collections/BitSetSieve.java
import java.util.*;

public class BitSetSieve {
    public static int countPrimes(int n) {
        if (n < 2) return 0;
        BitSet isPrime = new BitSet(n + 1);
        isPrime.set(2, n + 1); // [2, n] inclusive-exclusive
        for (int p = 2; p * p <= n; p++) {
            if (isPrime.get(p)) {
                for (int m = p * p; m <= n; m += p) {
                    isPrime.clear(m);
                }
            }
        }
        return isPrime.cardinality();
    }
}
```

### Snippet 2: `size()` vs `length()` vs `cardinality()` & `nextSetBit`

```java
// collections/BitSetMetricsAndIter.java
import java.util.*;

public class BitSetMetricsAndIter {
    public static void main(String[] args) {
        BitSet bs = new BitSet();
        bs.set(1);
        bs.set(10);

        System.out.println(bs.cardinality()); // 2  (number of true bits)
        System.out.println(bs.length());      // 11 (highest set index + 1)
        System.out.println(bs.size());        // 64 (allocated capacity in bits)

        for (int i = bs.nextSetBit(0); i >= 0; i = bs.nextSetBit(i + 1)) {
            System.out.print(i + " "); // 1 10
            if (i == Integer.MAX_VALUE) break;
        }
    }
}
```

### Snippet 3: Set Intersection Count in $O(N / 64)$

```java
// collections/BitSetIntersection.java
import java.util.*;

public class BitSetIntersection {
    public static int commonCount(BitSet a, BitSet b) {
        BitSet copy = (BitSet) a.clone();
        copy.and(b);
        return copy.cardinality();
    }
}
```

---

## 8. DSA Problems That Need It

1. **Count Primes (Sieve of Eratosthenes):** 8x smaller memory than `boolean[]`, ideal for large $N$ ([18-bit-manipulation-and-math](../18-bit-manipulation-and-math/README.md); *See also: LeetCode 204 — Count Primes*).
2. **Maximum Product of Word Lengths / Common Elements:** Represent character sets or feature sets as `BitSet`s and intersect with `and` / `intersects` ([18-bit-manipulation-and-math](../18-bit-manipulation-and-math/README.md); *See also: LeetCode 318 — Maximum Product of Word Lengths*).
3. **Graph Transitive Closure / Common Neighbors:** `adj[u].and(adj[v])` + `cardinality()` counts common neighbors (triangles) in $O(V / 64)$ per edge ([14-graphs](../14-graphs/README.md)).
4. **N-Queens / Sudoku Bitmask Pruning:** Track column/diagonal availability with bit operations ([15-recursion-and-backtracking](../15-recursion-and-backtracking/README.md); *See also: LeetCode 51 — N-Queens*).
5. **Design Bitset:** Implement `fix`, `unfix`, `flip`, `all`, `one`, `count` in $O(1)$ / $O(N/64)$ ([20-design-problems](../20-design-problems/README.md); *See also: LeetCode 2166 — Design Bitset*).

---

## 9. Interview Questions & Answers

<details>
<summary>1. What is the difference between BitSet.size(), BitSet.length(), and BitSet.cardinality()?</summary>

- `cardinality()` returns the count of bits currently set to `true`.
- `length()` returns the "logical size": `highestSetBitIndex + 1` (or `0` if empty).
- `size()` returns the number of bits of space currently allocated in the backing `long[]` (always a multiple of 64).

</details>

<details>
<summary>2. Why is BitSet faster than boolean[] for set intersection or counting?</summary>

A `boolean[]` stores 1 byte per element and requires looping element-by-element. `BitSet` packs 64 bits into each `long`, so `and`, `or`, `xor`, and `cardinality()` (via `Long.bitCount`) process 64 elements per CPU instruction—roughly a 64x speedup on bulk operations and 8x less memory.

</details>

<details>
<summary>3. When is BitSet a bad choice compared to HashSet&lt;Integer&gt;?</summary>

When the integer domain is sparse and large (e.g., storing 10 IDs up to $10^9$). `BitSet` allocates memory proportional to the **maximum index**, not the number of elements stored.

</details>

---

## 10. Quick Revise Card

- **Backing Structure:** `long[] words` (64 bits per `long`), tracked by `wordsInUse`.
- **Key Operations:** `get`/`set`/`clear`/`flip` $O(1)$; `and`/`or`/`xor`/`cardinality`/`nextSetBit` $O(N / 64)$.
- **Three Pitfalls:** (1) `size()` vs `length()` vs `cardinality()`; (2) sparse large indices waste memory; (3) `a.and(b)` mutates `a` in place.
- **60-Second Spoken Recap:** "`BitSet` packs boolean flags into a `long[]`, using 1 bit per flag instead of 1 byte in `boolean[]` or ~40 bytes in `HashSet<Integer>`. Bulk operations like `and`, `or`, `xor`, and `cardinality` run in $O(N/64)$ word-parallel time. Always distinguish `cardinality()` (true count), `length()` (highest bit + 1), and `size()` (allocated bits)."
- **Flashcards:**
  - **Q:** What primitive array backs `BitSet`? **A:** `long[] words`.
  - **Q:** What does `bs.set(10); bs.cardinality();` return? **A:** `1`.
  - **Q:** What does `bs.set(10); bs.length();` return? **A:** `11`.
  - **Q:** How do you iterate over all set bits in a `BitSet`? **A:** `for (int i = bs.nextSetBit(0); i >= 0; i = bs.nextSetBit(i + 1))`.
  - **Q:** Does `BitSet` implement `Set<Integer>`? **A:** No.

---

## 11. Further Reading

- [Oracle JDK 25 `BitSet` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/BitSet.html)

---

**Navigation:** [<- Previous](./08-priorityqueue-internals-and-comparators.md) | [Module Index](./README.md) | [Next ->](./10-collections-and-arrays-utilities.md)
