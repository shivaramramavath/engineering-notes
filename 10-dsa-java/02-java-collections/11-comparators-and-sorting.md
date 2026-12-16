# Comparators and Sorting (`Comparable`, `Comparator`, `Arrays.sort`, `TimSort`)

> How Java sorts primitives (Dual-Pivot Quicksort) vs objects (TimSort), and how to write overflow-free, contract-compliant `Comparable` and `Comparator` implementations.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [10-collections-and-arrays-utilities](./10-collections-and-arrays-utilities.md) |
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

Java separates **natural ordering** (`Comparable<T>`, implemented by the class itself) from **external / custom ordering** (`Comparator<T>`, a functional interface passed to `Arrays.sort`, `List.sort`, `TreeSet`, or `PriorityQueue`).

```mermaid
classDiagram
    class Comparable~T~ {
        <<interface>>
        +compareTo(T o) int
    }
    class Comparator~T~ {
        <<functional interface>>
        +compare(T o1, T o2) int
        +reversed() Comparator~T~
        +thenComparing(Comparator) Comparator~T~
    }
```

---

## 2. Internal Structure & How It Works

Java's `Arrays.sort()` and `Collections.sort()` / `List.sort()` use **two completely different algorithms** depending on whether you sort **primitives** or **objects**:

1. **Primitives (`int[]`, `long[]`, `double[]`, etc.) $\rightarrow$ Dual-Pivot Quicksort**
   - Picks two pivots ($P_1 \le P_2$) and partitions into three regions ($< P_1$, $[P_1, P_2]$, $> P_2$).
   - **Not stable** (irrelevant for primitives since equal primitives are indistinguishable).
   - **Average:** $O(n \log n)$ with very small constant factors (in-place, $O(\log n)$ stack).
   - **Worst case:** $O(n^2)$ on rare adversarial inputs (though modern JDK Dual-Pivot Quicksort uses randomized/adaptive pivot selection and falls back on deep recursion).

2. **Objects (`T[]`, `List<T>`) $\rightarrow$ TimSort**
   - Adaptive, **stable** iterative merge sort + binary insertion sort.
   - Scans the array for naturally ascending or strictly descending **runs**, extends short runs to `minRun` (32–64) via binary insertion sort, and merges runs using a stack invariant + galloping mode.
   - **Worst case:** $O(n \log n)$ guaranteed.
   - **Best case:** $O(n)$ on already-sorted or nearly-sorted data.
   - **Extra space:** $O(n)$ temporary merge buffer (at most $n/2$).

### Strict Weak Ordering Contract
Every `compare(a, b)` / `compareTo` must satisfy:
- **Antisymmetry:** `sgn(compare(a, b)) == -sgn(compare(b, a))`
- **Transitivity:** if `a < b` and `b < c`, then `a < c`
- **Consistency with `0`:** if `compare(a, b) == 0`, then `sgn(compare(a, c)) == sgn(compare(b, c))`

If your comparator violates this (e.g., due to integer overflow or non-transitive logic), TimSort throws `IllegalArgumentException: Comparison method violates its general contract!`.

---

## 3. Operation Complexity Table

| Sort Call | Algorithm | Average | Worst Case | Stable? | Extra Space |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `Arrays.sort(int[])` | Dual-Pivot Quicksort | $O(n \log n)$ | $O(n^2)$ (rare) | N/A | $O(\log n)$ |
| `Arrays.sort(T[])` | TimSort | $O(n \log n)$ | $O(n \log n)$ | **Yes** | $O(n)$ |
| `List.sort(c)` / `Collections.sort(list)` | TimSort | $O(n \log n)$ | $O(n \log n)$ | **Yes** | $O(n)$ |
| `Arrays.parallelSort(int[])` | Parallel Dual-Pivot / Merge | $O(n \log n / p)$ | $O(n \log n)$ | No (prim) / Yes (obj) | $O(n)$ |

---

## 4. When to Use (and When NOT to Use)

- **Use `Comparable<T>` when:** The type has one obvious natural order (e.g., `String`, `Integer`, `Task` by priority).
- **Use `Comparator<T>` when:** You need multiple orderings, are sorting `int[][]` / `record`s ad-hoc, or want to compose keys with `Comparator.comparingInt(...).thenComparingInt(...)`.
- **Do NOT use `Arrays.sort(int[])` when:** You need guaranteed $O(n \log n)$ worst-case against adversarial test data in contests (either shuffle `int[]` first or sort `Integer[]` / `List<Integer>` with TimSort).

---

## 5. Iteration & Modification Rules

- `List.sort(comparator)` (Java 8+) sorts the list in place without copying into an extra array first (slightly cleaner than `Collections.sort(list, comparator)` which delegates to `list.sort`).
- Never mutate elements' sort keys while they reside in a sorted `TreeSet` or `TreeMap` (covered in [05-treemap-and-navigable-operations](./05-treemap-and-navigable-operations.md)).

---

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| **Subtraction in Comparator `(a, b) -> a - b`** | Overflows on `Integer.MIN_VALUE - 1`, breaking sort order and TimSort's contract. | Use `Integer.compare(a, b)` or `Comparator.comparingInt(...)`. |
| **Trying `Arrays.sort(intArr, Comparator.reverseOrder())`** | Compile error! Primitive arrays do not accept a `Comparator`. | Sort ascending `Arrays.sort(arr)` and reverse with two pointers, or box to `Integer[]`. |
| **Inconsistent `compareTo` vs `equals` in `TreeSet`** | `BigDecimal("1.0")` and `BigDecimal("1.00")` have `compareTo == 0` but `equals == false`. | Remember `TreeSet`/`TreeMap` use `compareTo`/`compare` for equality, not `equals()`. |
| **Null elements without `nullsFirst` / `nullsLast`** | `NullPointerException` during sort. | Wrap with `Comparator.nullsLast(Comparator.naturalOrder())`. |

---

## 7. Usage Snippets

### Snippet 1: Overflow-Safe Multi-Key Interval Sorting

```java
// collections/IntervalSorting.java
import java.util.*;

public class IntervalSorting {
    public static void sortIntervals(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> {
            int cmp = Integer.compare(a[0], b[0]);
            return cmp != 0 ? cmp : Integer.compare(a[1], b[1]);
        });
    }
}
```

### Snippet 2: `Comparable` Record + `Comparator` Chaining

```java
// collections/TaskSorting.java
import java.util.*;

public class TaskSorting {
    record Task(String name, int priority, int order) implements Comparable<Task> {
        @Override
        public int compareTo(Task other) {
            int cmp = Integer.compare(this.priority, other.priority);
            return cmp != 0 ? cmp : Integer.compare(this.order, other.order);
        }
    }

    public static void main(String[] args) {
        List<Task> tasks = new ArrayList<>(List.of(
                new Task("B", 2, 1),
                new Task("A", 1, 2),
                new Task("C", 1, 1)
        ));
        tasks.sort(Comparator.naturalOrder()); // [C, A, B]

        // Custom comparator chaining: by name descending
        tasks.sort(Comparator.comparing(Task::name).reversed());
    }
}
```

### Snippet 3: Custom String Concatenation Comparator (Largest Number)

```java
// collections/LargestNumberComparator.java
import java.util.*;

public class LargestNumberComparator {
    public static String largestNumber(int[] nums) {
        String[] strs = new String[nums.length];
        for (int i = 0; i < nums.length; i++) {
            strs[i] = String.valueOf(nums[i]);
        }
        Arrays.sort(strs, (a, b) -> (b + a).compareTo(a + b));
        if ("0".equals(strs[0])) return "0";
        StringBuilder sb = new StringBuilder();
        for (String s : strs) {
            sb.append(s);
        }
        return sb.toString();
    }
}
```

---

## 8. DSA Problems That Need It

1. **Merge Intervals:** Sort `int[][]` intervals by start time with `Integer.compare(a[0], b[0])` ([07-prefix-sums-and-sorting](../07-prefix-sums-and-sorting/README.md); *See also: LeetCode 56 — Merge Intervals*).
2. **Largest Number:** Custom transitive string-concatenation comparator `(b + a).compareTo(a + b)` ([07-prefix-sums-and-sorting](../07-prefix-sums-and-sorting/README.md); *See also: LeetCode 179 — Largest Number*).
3. **Reorder Data in Log Files:** Multi-key comparator separating letter-logs and digit-logs while preserving stability ([07-prefix-sums-and-sorting](../07-prefix-sums-and-sorting/README.md); *See also: LeetCode 937 — Reorder Data in Log Files*).
4. **Minimum Number of Arrows to Burst Balloons:** Sort by end coordinate `Integer.compare(a[1], b[1])` to avoid overflow on `[-2^31, 2^31 - 1]` ([17-greedy-and-divide-and-conquer](../17-greedy-and-divide-and-conquer/README.md); *See also: LeetCode 452 — Minimum Number of Arrows to Burst Balloons*).
5. **Sort Characters By Frequency:** Sort characters/entries by descending frequency using `Comparator` ([05-hashing](../05-hashing/README.md); *See also: LeetCode 451 — Sort Characters By Frequency*).

---

## 9. Interview Questions & Answers

<details>
<summary>1. Why does Arrays.sort() use Dual-Pivot Quicksort for int[] but TimSort for Object[]?</summary>

For `int[]`, elements have no identity, so **stability** doesn't matter; Dual-Pivot Quicksort sorts in-place ($O(\log n)$ stack) with excellent cache locality and minimal memory. For `Object[]`, stability is required by the spec (preserving relative order of equal keys), and TimSort guarantees $O(n \log n)$ worst-case and $O(n)$ on partially sorted data.

</details>

<details>
<summary>2. Why is (a, b) -> a - b dangerous in a Java Comparator?</summary>

Signed 32-bit integer subtraction overflows when `a` is very negative and `b` is very positive (e.g., `Integer.MIN_VALUE - 1 == Integer.MAX_VALUE > 0`). That flips the sign, breaking transitivity and potentially triggering TimSort's `IllegalArgumentException`. Always use `Integer.compare(a, b)`.

</details>

<details>
<summary>3. What is the difference between Comparable and Comparator?</summary>

`Comparable<T>` defines a class's **single natural ordering** inside the class itself (`compareTo(T other)`). `Comparator<T>` is an **external strategy** (`compare(T a, T b)`) that lets you define multiple alternative orderings or sort types you don't own.

</details>

---

## 10. Quick Revise Card

- **Backing Structure / Algorithms:** Primitives $\rightarrow$ Dual-Pivot Quicksort ($O(n \log n)$ avg, not stable). Objects/`List` $\rightarrow$ TimSort ($O(n \log n)$ worst, $O(n)$ best, **stable**).
- **Key Operations:** `Integer.compare(a, b)`, `Comparator.comparingInt(...)`, `.thenComparing(...)`, `.reversed()`.
- **Three Pitfalls:** (1) `(a, b) -> a - b` overflow; (2) `Arrays.sort(int[], Comparator)` doesn't compile; (3) violating strict weak ordering throws `IllegalArgumentException` in TimSort.
- **60-Second Spoken Recap:** "Java uses Dual-Pivot Quicksort for primitive arrays—fast and in-place—and TimSort for object arrays and lists—stable, $O(n \log n)$ worst-case, and $O(n)$ on nearly sorted runs. Always implement comparators with `Integer.compare` or `Comparator.comparingInt`, never subtraction, so you never overflow or violate strict weak ordering."
- **Flashcards:**
  - **Q:** Is `Arrays.sort(T[])` stable? **A:** Yes (TimSort).
  - **Q:** Best-case time complexity of TimSort on an already-sorted list? **A:** $O(n)$.
  - **Q:** How do you sort `int[]` in descending order? **A:** `Arrays.sort(arr)` then two-pointer reverse (or box to `Integer[]`).
  - **Q:** Safe alternative to `(a, b) -> a - b`? **A:** `Integer.compare(a, b)`.
  - **Q:** What exception does TimSort throw if transitivity/antisymmetry is violated? **A:** `IllegalArgumentException: Comparison method violates its general contract!`.

---

## 11. Further Reading

- [Oracle JDK 25 `Comparator` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html)
- [Oracle JDK 25 `Arrays` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)

---

**Navigation:** [<- Previous](./10-collections-and-arrays-utilities.md) | [Module Index](./README.md) | [Next ->](./12-iterators-fail-fast-and-concurrentmodification.md)
