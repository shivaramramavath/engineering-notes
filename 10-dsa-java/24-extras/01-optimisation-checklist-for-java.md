# 01 — Optimisation Checklist for Java

> A prioritized TLE-to-AC checklist for Java: fix asymptotic complexity first, then eliminate I/O bottlenecks, boxing, collection resizing, regex parsing, and pointer-chasing overhead.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate -> Advanced |
| **Prerequisites** | [00 — Input Size to Complexity Cheat Sheet](../00-start-here/03-input-size-to-complexity-cheat.md), [01 — Primitive Arrays vs Boxed Collections](../01-java-toolbox/04-primitive-arrays-vs-boxed-collections-performance.md) |
| **Estimated Time** | 25–30 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [Step 0: Fix the Big-O Before Touching Constants](#1-step-0-fix-the-big-o-before-touching-constants)
2. [The Java TLE-to-AC Checklist (Ordered by Impact)](#2-the-java-tle-to-ac-checklist-ordered-by-impact)
3. [Pre-Sizing Collections & Avoiding Boxing](#3-pre-sizing-collections--avoiding-boxing)
4. [Flat Graph Representation (CSR / Edge Arrays)](#4-flat-graph-representation-csr--edge-arrays)
5. [Micro-Benchmarking Caveats on HotSpot JIT](#5-micro-benchmarking-caveats-on-hotspot-jit)
6. [Quick Revise Card](#6-quick-revise-card)

---

## 1. Step 0: Fix the Big-O Before Touching Constants

Java can execute roughly $10^8$ simple primitive operations per second. No constant-factor trick will rescue an $O(N^2)$ loop at $N = 2 \times 10^5$ ($4 \times 10^{10}$ operations). Always verify your asymptotic complexity fits the constraint budget first; only then apply the Java constant-factor checklist below.

---

## 2. The Java TLE-to-AC Checklist (Ordered by Impact)

| Priority | Bottleneck | Slow Pattern | Fast Java Replacement | Typical Gain |
| :---: | :--- | :--- | :--- | :--- |
| **1** | Input / Output | `Scanner` + `System.out.println` per line | `BufferedReader` + `StringTokenizer` (or byte `FastInput`) + `StringBuilder` | **5x–20x** |
| **2** | String concatenation | `res += ch` inside a loop | `StringBuilder(expectedLen)` | **$O(N^2) \to O(N)$** |
| **3** | Boxed collections | `ArrayList<Integer>`, `Integer[]`, `Stream<Integer>` in hot loops | `int[]`, `long[]`, `boolean[]` | **3x–6x** |
| **4** | `LinkedList` / `Stack` | `new LinkedList<>()` for queue/stack | `new ArrayDeque<>()` | **2x–4x** |
| **5** | `PriorityQueue.remove(x)` | Removing arbitrary elements from a heap ($O(N)$) | Lazy deletion (push new entry, skip stale on `poll`) | **$O(N) \to O(\log N)$** |
| **6** | Regex in hot loops | `line.split("\\s+")` or `String.replaceAll` per row | `StringTokenizer` or manual `indexOf` / `charAt` scan | **3x–10x** |
| **7** | `HashMap` resizing & boxing | Default `new HashMap<>()` for $10^5+$ entries | `HashMap.newHashMap(n)` (Java 19+) or `int[]` / coordinate compression | **~2x** |
| **8** | `List<List<int[]>>` graphs | Millions of `ArrayList` + `int[]` edge allocations | Flat `head[]` / `to[]` / `next[]` arrays | **3x–5x** |

---

## 3. Pre-Sizing Collections & Avoiding Boxing

When you know a `HashMap` or `HashSet` will hold `n` entries, pre-size it to avoid repeated rehashes (and remember `HashMap`'s default load factor is `0.75f`):

```java
// dsa/extras/OptimisationSnippets.java
// Java 19+ (verified on JDK 25): accounts for 0.75 load factor automatically
Map<Integer, Integer> map19 = HashMap.newHashMap(n);

// Java 17 equivalent:
Map<Integer, Integer> map17 = new HashMap<>((int) (n / 0.75f) + 1);
```

**Observed JDK 25 Benchmark** (`ExtrasVerification.java`, $N = 200{,}000$ `Integer` insertions, indicative):
- Default `new HashMap<>()`: **13.52 ms**
- `HashMap.newHashMap(200_000)`: **6.79 ms** (~2x faster)

Even better: if keys are dense integers in `[0, M)` with $M \le 10^6$, replace `HashMap<Integer, Integer>` with `int[] freq = new int[M]`.

---

## 4. Flat Graph Representation (CSR / Edge Arrays)

For $N = 2 \times 10^5$ nodes and $M = 10^6$ edges, `ArrayList<List<Integer>>` allocates $2 \times 10^5$ `ArrayList` objects + backing arrays. A forward-star (linked-list-in-arrays) representation uses zero object allocations per node or edge:

```java
// dsa/extras/FlatGraph.java
static final class FlatGraph {
    final int[] head;
    final int[] to;
    final int[] next;
    int edgeCount = 0;

    FlatGraph(int n, int m) {
        head = new int[n];
        Arrays.fill(head, -1);
        to = new int[m];
        next = new int[m];
    }

    void addEdge(int u, int v) {
        to[edgeCount] = v;
        next[edgeCount] = head[u];
        head[u] = edgeCount++;
    }

    // Iterate neighbors of u:
    // for (int e = head[u]; e != -1; e = next[e]) { int v = to[e]; ... }
}
```

---

## 5. Micro-Benchmarking Caveats on HotSpot JIT

- **Warmup matters:** The first few thousand iterations run in the interpreter / C1 before C2 JIT compiles and vectorizes hot loops. Competitive judges run your `main` **once** (cold start), so avoid abstractions that rely on heavy JIT inlining (e.g., nested boxed `Stream` pipelines) on tight 1-second limits.
- **Dead-code elimination:** When timing locally, accumulate a `checksum` and print it so the JIT cannot optimize away your loop.

---

## 6. Quick Revise Card

- **Order of attack:** Big-O -> I/O (`FastScanner` + `StringBuilder`) -> Primitives (`int[]`) -> `ArrayDeque` -> Pre-sized `HashMap` / flat arrays.
- **Never in hot loops:** `Scanner`, `println`, `String +`, `String.split`, `LinkedList`, `PriorityQueue.remove(Object)`.
- **Pre-size `HashMap`:** `HashMap.newHashMap(n)` (Java 19+) or `new HashMap<>((int) (n / 0.75f) + 1)` (Java 17).

---

**Navigation:** [<- Previous](./00-reading-code-and-debugging-techniques.md) | [Module Index](./README.md) | [Next ->](./02-memory-limits-and-gc-considerations.md)
