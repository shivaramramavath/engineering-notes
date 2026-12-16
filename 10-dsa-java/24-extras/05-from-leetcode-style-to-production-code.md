# 05 — From LeetCode-Style to Production Code

> Bridging the gap between 40-line contest/interview snippets and maintainable production Java: domain types over magic `int[]` tuples, explicit validation, immutability, stateless APIs, and unit/property testing.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate -> Production |
| **Prerequisites** | [03 — Modern Java for DSA](./03-modern-java-for-dsa.md) |
| **Estimated Time** | 25–30 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [Replace Magic `int[]` Tuples with Domain Types](#1-replace-magic-int-tuples-with-domain-types)
2. [Input Validation & Defensive Copying](#2-input-validation--defensive-copying)
3. [Stateless Pure Functions vs Shared Mutable State](#3-stateless-pure-functions-vs-shared-mutable-state)
4. [Clean Naming, Small Helpers & Complexity Contracts](#4-clean-naming-small-helpers--complexity-contracts)
5. [Testing Beyond Sample Cases](#5-testing-beyond-sample-cases)
6. [Before & After: Interval Merger Refactoring](#6-before--after-interval-merger-refactoring)
7. [Quick Revise Card](#7-quick-revise-card)

---

## 1. Replace Magic `int[]` Tuples with Domain Types

In contest code, `int[][] intervals` or `int[]{node, dist}` is fast to type—but in production, `a[0]` vs `a[1]` causes silent bugs when another engineer reads or modifies the code.

- **Contest style:** `int[][] intervals` (`iv[0]` is start, `iv[1]` is end).
- **Production style:** `record TimeWindow(int start, int end)` with a compact constructor enforcing invariants (`start <= end`).
- **Benefit:** Self-documenting field names (`window.start()`), compile-time type safety, and automatic `equals`/`hashCode`/`toString`.

---

## 2. Input Validation & Defensive Copying

Online judges guarantee valid inputs matching constraints. Production services do not:

1. **Fail fast on bad inputs:** Use `Objects.requireNonNull(arg, "arg must not be null")` and `IllegalArgumentException` for invalid bounds (`capacity <= 0`, `start > end`).
2. **Do not mutate caller-owned collections:** If your method sorts `List<TimeWindow> windows`, copy it first (`new ArrayList<>(windows)`). Calling `windows.sort(...)` directly throws `UnsupportedOperationException` on `List.of(...)` or corrupts the caller's list order.
3. **Return unmodifiable views or copies:** Return `List.of()` or `Collections.unmodifiableList(result)` so callers cannot accidentally mutate internal state.
4. **Avoid magic `-1` or `null` returns when ambiguous:** Prefer `Optional<T>` (for single lookup results) or an empty collection (`List.of()`) over `null`.

---

## 3. Stateless Pure Functions vs Shared Mutable State

A common interview/LeetCode habit is storing answers or `visited` arrays as instance fields:

```java
// Anti-pattern in production services:
class PathFinder {
    int best = Integer.MAX_VALUE; // Race condition if singleton bean is shared!
}
```

In a Spring/backend service, a singleton instance is called concurrently by many threads. **Always keep algorithm state local to the method invocation** (or inside a per-call context object), making the service class stateless and thread-safe.

---

## 4. Clean Naming, Small Helpers & Complexity Contracts

- **Name for intent, not brevity:** Replace `vis`, `cur`, `ans`, `pq` with `visited`, `current`, `mergedWindows`, `minHeap`.
- **Decompose deep nesting:** Extract helper methods (`mergeOverlapping`, `relaxNeighbors`) so each method fits on one screen and has shallow nesting.
- **Document complexity & thread-safety:** State time/space complexity and null/mutability contracts in concise Javadoc on public methods.

---

## 5. Testing Beyond Sample Cases

Sample cases in problem statements only test the happy path. For production algorithms, write three layers of tests:

1. **Boundary & edge cases:** Empty input (`List.of()`), single element, all-overlapping, already-sorted, reverse-sorted, `Integer.MIN_VALUE` / `Integer.MAX_VALUE`, and invalid inputs (`start > end` throws `IllegalArgumentException`).
2. **Randomized oracle (property) testing:** Generate 1,000+ random inputs with a fixed seed (`new Random(42L)`) and compare your fast $O(n \log n)$ implementation against a simple, obviously-correct $O(n^2)$ brute-force oracle.
3. **Performance / allocation check:** Verify behavior at target scale (e.g., $N = 10^5$) so accidental $O(n^2)$ regressions are caught before deployment.

---

## 6. Before & After: Interval Merger Refactoring

**Before (contest-style):**
```java
// dsa/extras/ContestIntervalMerge.java
static int[][] merge(int[][] iv) {
    Arrays.sort(iv, (a, b) -> Integer.compare(a[0], b[0]));
    List<int[]> res = new ArrayList<>();
    for (int[] x : iv) {
        if (res.isEmpty() || res.get(res.size() - 1)[1] < x[0]) res.add(x);
        else res.get(res.size() - 1)[1] = Math.max(res.get(res.size() - 1)[1], x[1]);
    }
    return res.toArray(new int[0][]);
}
```
*Issues:* Mutates caller's `iv` array, crashes on `null` or empty `iv` if unchecked, leaks mutable `int[]` references into `res`, and does not validate `start <= end`.

**After (production-style):**
```java
// dsa/extras/ProductionIntervalMerge.java
public record TimeWindow(int start, int end) {
    public TimeWindow {
        if (start > end) {
            throw new IllegalArgumentException("start (" + start + ") > end (" + end + ")");
        }
    }
}

public static List<TimeWindow> mergeWindows(List<TimeWindow> windows) {
    Objects.requireNonNull(windows, "windows must not be null");
    if (windows.isEmpty()) {
        return List.of();
    }
    List<TimeWindow> sorted = new ArrayList<>(windows);
    sorted.sort(Comparator.comparingInt(TimeWindow::start).thenComparingInt(TimeWindow::end));

    List<TimeWindow> merged = new ArrayList<>();
    TimeWindow current = sorted.get(0);
    for (int i = 1; i < sorted.size(); i++) {
        TimeWindow next = sorted.get(i);
        if (next.start() <= current.end()) {
            current = new TimeWindow(current.start(), Math.max(current.end(), next.end()));
        } else {
            merged.add(current);
            current = next;
        }
    }
    merged.add(current);
    return Collections.unmodifiableList(merged);
}
```

**Verified:** Compiled and verified on JDK 25 (`ExtrasPart2Verification.testProductionCode`: empty input, overlapping/unsorted `TimeWindow` merge, and `IllegalArgumentException` on `start > end`).

---

## 7. Quick Revise Card

- **Domain types:** Use `record` with compact-constructor validation instead of `int[]` tuples.
- **Safety:** Validate inputs (`Objects.requireNonNull`, `IllegalArgumentException`), copy before sorting, return unmodifiable lists.
- **Statelessness:** Never store per-request `ans`/`visited` as instance fields on shared service classes.
- **Testing:** Pair edge-case unit tests with fixed-seed randomized oracle tests.

---

**Navigation:** [<- Previous](./04-contest-style-tips.md) | [Module Index](./README.md) | [Next ->](./06-links-to-system-design-and-low-level-design.md)
