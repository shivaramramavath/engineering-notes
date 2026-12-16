# Module 01 — Java Toolbox for DSA

> Master the Java 17+ (verified on JDK 25.0.1 LTS) primitives, shared data structures, math utilities, memory/cache behavior, and language pitfalls before writing a single algorithm.

| Attribute | Value |
| :--- | :--- |
| **Module** | `01-java-toolbox` |
| **Level** | Beginner -> Intermediate |
| **Prerequisites** | Basic Java syntax (`class`, `record`, generics, loops) |
| **Estimated Time** | 4–5 hours across 8 notes |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS, `-Xlint:all`) |
| **Status** | Complete |

---

## Why This Module Matters

In competitive programming and technical interviews, correct asymptotic complexity is only half the battle. A clean $O(n \log n)$ algorithm still fails if:
- `(left + right) / 2` or `(a, b) -> a - b` overflows on `Integer.MIN_VALUE` / `Integer.MAX_VALUE`,
- String concatenation with `+` in a loop turns $O(n)$ into $O(n^2)$,
- `Integer` values outside `[-128, 127]` are compared with `==`,
- Deep recursion ($n = 10^5$) triggers `StackOverflowError`, or
- Using `int[]` as a `HashMap` key silently misses every lookup.

This module establishes the **single source of truth** (`dsa.Toolbox`) reused by every subsequent module in `10-dsa-java/` and arms you with Java's sharpest primitives and guardrails.

---

## Notes in This Module

| # | Note | Core Focus | Key Takeaway |
| :---: | :--- | :--- | :--- |
| `00` | [Shared Classes (`dsa.Toolbox`)](./00-shared-classes.md) | `ListNode`, `TreeNode`, `Node`, `Pair`, `Interval`, `DSU`, `Trie`, graph builders, comparators | Defined **once** here and reused everywhere without redefinition |
| `01` | [Numbers, Overflow & Math Utilities](./01-numbers-overflow-and-math-utilities.md) | `Math.addExact`, safe `mid`, `long` promotion, `MOD = 1_000_000_007L`, `Integer.compare` | Never subtract in a `Comparator`; promote to `long` before multiplying |
| `02` | [Strings, Chars & `StringBuilder`](./02-strings-chars-and-stringbuilder.md) | JEP 254 Compact Strings, `StringBuilder`, `char[]`, `c - 'a'`, `+` in loops | `+` in a loop is $O(n^2)$; pre-size `StringBuilder(n)` for $O(n)$ |
| `03` | [Arrays & the `Arrays` Class](./03-arrays-and-the-Arrays-class.md) | Dual-Pivot Quicksort vs TimSort, `binarySearch`, `copyOf`, `Arrays.asList` vs `List.of` | `Arrays.asList` is fixed-size; `List.of` is immutable and rejects `null` |
| `04` | [Primitive Arrays vs Boxed Collections](./04-primitive-arrays-vs-boxed-collections-performance.md) | `int[]` vs `ArrayList<Integer>` memory, cache locality, JDK 25 benchmark | `int[]` is ~4x–5x smaller and dramatically faster to sum and sort |
| `05` | [Recursion Depth & Iterative Conversion](./05-recursion-depth-and-converting-to-iterative.md) | JVM stack frame limits, converting recursive DFS to `ArrayDeque` | Convert to explicit `ArrayDeque` stack when depth can exceed ~$5{,}000$ |
| `06` | [`equals`, `hashCode` & Keys](./06-equals-hashcode-and-keys.md) | `Integer` cache `[-128, 127]`, `record` keys, `int[]` key trap, mutable keys | Use `record` or packed `long` keys; never mutate a `HashMap`/`HashSet` key |
| `07` | [Java Pitfalls in DSA](./07-java-pitfalls-in-dsa.md) | Master pitfall checklist (`Stack`, `ConcurrentModificationException`, `PriorityQueue.remove`) | Always use `ArrayDeque`, `Iterator.remove()`/`removeIf`, and lazy deletion |

---

## Verification Summary

All code snippets, shared classes, stress tests, and indicative benchmarks in this module were compiled with `javac --release 25 -Xlint:all` and executed on **JDK 25.0.1 LTS** in the scratch verification workspace (`E:\Learning\dsa-java-scratch\`).

---

**Navigation:** [<- Previous](../00-start-here/README.md) | [Module Index](./README.md) | [Next ->](./00-shared-classes.md)
