# 03 — Modern Java for DSA

> Using Java 17, 21, and 25 features cleanly in coding interviews and contests: `record` types, `var`, enhanced `switch`, `SequencedCollection` `(Java 21+)` with Java 17 alternatives, and when `Stream` pipelines help vs hurt.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00 — Reading Code & Debugging Techniques](./00-reading-code-and-debugging-techniques.md), [02 — Memory Limits & GC Considerations](./02-memory-limits-and-gc-considerations.md) |
| **Estimated Time** | 25–30 min |
| **Java Version** | Java 17+ / 21+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [`record` for Immutable Tuples & Graph Edges](#1-record-for-immutable-tuples--graph-edges)
2. [`var` (Local Variable Type Inference)](#2-var-local-variable-type-inference)
3. [Enhanced `switch` Expressions & Pattern Matching](#3-enhanced-switch-expressions--pattern-matching)
4. [`SequencedCollection` `(Java 21+)` vs Java 17 Alternatives](#4-sequencedcollection-java-21-vs-java-17-alternatives)
5. [`Stream` API: When It Helps vs When It Hurts](#5-stream-api-when-it-helps-vs-when-it-hurts)
6. [Quick Revise Card](#6-quick-revise-card)

---

## 1. `record` for Immutable Tuples & Graph Edges

Instead of packing heterogeneous fields into `int[]` (where `edge[0]` vs `edge[1]` is easy to swap) or writing 40 lines of boilerplate `equals`/`hashCode`/`toString`, Java 16+ `record` gives you a concise, immutable data carrier:

```java
// dsa/extras/RecordExamples.java
record Edge(int to, int weight) {}
record Point(int x, int y) {}

// Works out of the box as HashMap / HashSet keys or PriorityQueue elements:
// var pq = new PriorityQueue<Edge>(Comparator.comparingInt(Edge::weight));
// var visited = new HashSet<Point>();
```

**When to use `record` vs primitives:**
- **Use `record`** in interviews, tree/graph problems with $N \le 10^5$, and LLD/production code where clarity and type safety prevent bugs.
- **Avoid `record` inside $10^6$-iteration hot loops** if memory/GC is tight—every `new Point(x, y)` allocates a 24-byte heap object. In $10^6$-node BFS/DP, pack two `int`s into a `long` or use parallel `int[]` arrays.

---

## 2. `var` (Local Variable Type Inference)

`var` (Java 10+) infers the local variable type from the right-hand side.

**Good uses (reduces noisy repetition):**
```java
// dsa/extras/VarGood.java
var adj = new ArrayList<List<Edge>>();
var freq = new HashMap<Integer, Integer>();
for (var entry : freq.entrySet()) {
    int key = entry.getKey();
    int count = entry.getValue();
}
```

**Pitfalls to avoid:**
1. **Diamond operator trap:** `var list = new ArrayList<>();` infers `ArrayList<Object>`, *not* `ArrayList<Integer>`. Always specify the type argument: `var list = new ArrayList<Integer>();`.
2. **Hidden return types:** `var res = helper(grid);` forces a reader (or interviewer) to look up `helper`'s signature. Prefer explicit `int`, `long`, or `List<Integer>` when the RHS is a method call.

---

## 3. Enhanced `switch` Expressions & Pattern Matching

Arrow `switch` expressions (Java 14+) eliminate accidental fall-through bugs and return values directly:

```java
// dsa/extras/SwitchDelta.java
static int[] directionDelta(int dir) {
    return switch (dir) {
        case 0 -> new int[]{-1, 0}; // Up
        case 1 -> new int[]{0, 1};  // Right
        case 2 -> new int[]{1, 0};  // Down
        case 3 -> new int[]{0, -1}; // Left
        default -> throw new IllegalArgumentException("Invalid dir: " + dir);
    };
}
```

With **Pattern Matching for `switch` + `sealed` interfaces `(Java 21+)`**, recursive AST or expression evaluators become exhaustive without `instanceof` casts:

```java
// dsa/extras/SealedExprEval.java (Java 21+)
sealed interface Expr permits Lit, Add, Mul {}
record Lit(int val) implements Expr {}
record Add(Expr left, Expr right) implements Expr {}
record Mul(Expr left, Expr right) implements Expr {}

static int eval(Expr e) {
    return switch (e) {
        case Lit(var v) -> v;
        case Add(var l, var r) -> eval(l) + eval(r);
        case Mul(var l, var r) -> eval(l) * eval(r);
    };
}
```
*Java 17 equivalent:* Use `if (e instanceof Lit l) { ... } else if (e instanceof Add a) { ... }` (pattern matching for `instanceof` is Java 16+).

---

## 4. `SequencedCollection` `(Java 21+)` vs Java 17 Alternatives

Java 21 (JEP 431) introduced `SequencedCollection`, `SequencedSet`, and `SequencedMap`, unifying `getFirst()`, `getLast()`, and `reversed()` across `List`, `Deque`, `LinkedHashSet`, `TreeSet`, `LinkedHashMap`, and `TreeMap`.

Because many online judges and enterprise codebases still run **Java 17**, know both:

| Operation | Java 21+ (`SequencedCollection` / `SequencedMap`) | Java 17 Equivalent |
| :--- | :--- | :--- |
| First element of `List` | `list.getFirst()` `(Java 21+)` | `list.get(0)` |
| Last element of `List` | `list.getLast()` `(Java 21+)` | `list.get(list.size() - 1)` |
| First/Last of `Deque` | `deque.getFirst()` / `deque.getLast()` | `deque.peekFirst()` / `deque.peekLast()` (returns `null` if empty) |
| First/Last of `LinkedHashSet` | `set.getFirst()` / `set.getLast()` `(Java 21+)` | `set.iterator().next()` / track last or use `TreeSet.first()`/`last()` |
| Reverse view of `List` | `list.reversed()` `(Java 21+)` | Reverse index loop `for (int i = list.size() - 1; i >= 0; i--)` |
| First/Last entry of `TreeMap` | `map.firstEntry()` / `map.lastEntry()` | `map.firstEntry()` / `map.lastEntry()` (already in `NavigableMap` since Java 6) |

---

## 5. `Stream` API: When It Helps vs When It Hurts

### When Streams Help
- **Concise setup & grouping:** Building a frequency map or sorting a small/medium list (`n <= 10^4`) in readable code:
  ```java
  // dsa/extras/StreamFrequency.java
  Map<Integer, Long> freq = Arrays.stream(arr)
          .boxed()
          .collect(Collectors.groupingBy(x -> x, Collectors.counting()));
  ```
- **Production/LLD pipelines:** Filtering, mapping, and collecting domain objects where clarity outweighs micro-optimizations.

### When Streams Hurt (Especially in Contests / Tight Loops)
1. **Boxing overhead:** `Arrays.stream(arr).boxed()` allocates an `Integer` object per element. On `N = 1,000,000` integers (indicative JDK 25 benchmark in `ExtrasPart2Verification`):
   - Plain `for` loop: **~3 ms**
   - Boxed `Stream<Integer>` (`filter` + `mapToLong` + `sum`): **~12 ms** (~4x slower, plus GC pressure).
2. **No clean early exit with index:** Breaking out of a `for` loop when a condition is met or tracking `i` and `i - 1` is awkward in a `Stream`.
3. **Harder debugging:** Stepping through lambdas in a debugger or inspecting intermediate state is slower than a plain loop.

**Verified:** Compiled and verified on JDK 25 (`ExtrasPart2Verification.testModernJava`: `record` equality/hashing, `switch` pattern matching, `SequencedCollection` vs Java 17 equivalents, and `1M` loop `3 ms` vs boxed `Stream` `12 ms` indicative).

---

## 6. Quick Revise Card

- **`record`:** Zero-boilerplate immutable tuples with `equals`/`hashCode`; avoid only in $10^6$-allocation hot loops.
- **`var`:** Great for `var map = new HashMap<Integer, List<Edge>>();`; never write `var list = new ArrayList<>();`.
- **`switch`:** Prefer `->` expressions to prevent fall-through; tag pattern-matching `switch` as `(Java 21+)`.
- **`SequencedCollection` `(Java 21+)`:** `getFirst()`/`getLast()`/`reversed()` — know the Java 17 equivalents (`list.get(0)`, `list.get(list.size() - 1)`).
- **`Stream`:** Use for readable setup/LLD; avoid boxed streams in $N \ge 10^5$ inner loops.

---

**Navigation:** [<- Previous](./02-memory-limits-and-gc-considerations.md) | [Module Index](./README.md) | [Next ->](./04-contest-style-tips.md)
