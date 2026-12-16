# Contributing to `10-dsa-java/` (`CONTRIBUTING.md`)

> Authoring, verification, and hygiene standards for maintaining the `10-dsa-java/` curriculum.

**Quick Links:** [Track README](./README.md) | [DSA Conventions](./DSA_CONVENTIONS.md) | [Verified JDK Facts](./DSA_FACTS.md) | [Full Index](./INDEX.md)

---

## 1. Core Rules

1. **Markdown-Only Inside Repository:** Only `.md` files (plus `LICENSE`) may exist inside `10-dsa-java/`. Never commit `.java`, `.class`, `.jar`, `.py`, `.js`, or build tool files inside `10-dsa-java/`.
2. **Scratch Verification Workspace:** All Java compilation, unit tests, randomized stress tests, and timing checks live outside the repository in `E:\Learning\dsa-java-scratch\`.
3. **JDK Baseline:** Compile and verify against **JDK 25.0.1 LTS** (`javac --release 25 -Xlint:all`). Keep core solutions **Java 17+** compatible; any **Java 21+** API (such as `SequencedCollection.getFirst()`, `getLast()`, or `reversed()`) MUST be tagged `(Java 21+)` with the Java 17 equivalent shown alongside it.
4. **Shared Toolbox:** Reuse `ListNode`, `TreeNode`, `Node`, `Pair<A, B>`, `Interval`, `DSU`, `Trie`, and graph builders from [01-java-toolbox/00-shared-classes.md](./01-java-toolbox/00-shared-classes.md) instead of redefining them in topic notes.
5. **Originality:** Write every problem statement, example, constraint, and explanation in your own words. Never copy problem text or editorials from external platforms, and never claim specific companies asked a question. Optional `See also:` lines may reference only a public platform problem number/title.

---

## 2. Verification Workflow (`E:\Learning\dsa-java-scratch\`)

Every problem in `10-dsa-java/` must pass three verification tiers in `E:\Learning\dsa-java-scratch\` before being marked verified:

1. **Unit Tests:** All stated examples plus boundary edge cases (empty/single-element inputs, duplicates, negative numbers, `Integer.MIN_VALUE` / `Integer.MAX_VALUE` bounds).
2. **Randomized Brute-Force Stress Test:** Compare the optimal solution against a simple brute-force oracle on **`2,000` randomized cases** using a fixed seed (e.g., `new Random(42)`).
3. **Max-Constraint Timing Check:** Run the optimal solution on maximum-constraint inputs and record the runtime labeled `(indicative)`.

Compile with warnings enabled:

```powershell
javac --release 25 -Xlint:all -d E:\Learning\dsa-java-scratch\out E:\Learning\dsa-java-scratch\src\...\*.java
```

Record the result on the problem using the standard line:

```markdown
**Verified:** Unit tests (`N` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~X ms`, indicative) passed on JDK `25.0.1`.
```

---

## 3. Audit Guardrails (Zero Tolerance)

All Java code blocks and explanations must satisfy these rules:

- **No legacy synchronized collections:** Never use `Stack` or `Vector`; use `ArrayDeque` for stacks and queues, and `ArrayList` for dynamic arrays.
- **Overflow-safe midpoints:** Never write `(left + right) / 2`; use `left + (right - left) / 2` or `(left + right) >>> 1`.
- **Overflow-safe `Comparator`s:** Never use subtraction `(a, b) -> a - b` (overflows on `Integer.MIN_VALUE`); use `Integer.compare(a, b)` or `Comparator.comparingInt(...)`.
- **`Integer` equality:** Never compare boxed `Integer` values with `==` beyond `[-128, 127]`; use `.equals()` or unbox to `int`.
- **Safe iteration:** Never mutate a collection inside an enhanced `for` loop (`ConcurrentModificationException`); use `Iterator.remove()`, `removeIf()`, or collect keys first.
- **String building:** Never concatenate `String` with `+` inside loops; use `StringBuilder`.
- **Accurate complexities:** Always distinguish amortized vs. worst-case complexity, and call out linear-time traps such as `PriorityQueue.remove(Object)` $O(n)$, `ArrayList.remove(0)` $O(n)$, and `LinkedList.get(i)` $O(n)$.

---

## 4. Using `_templates/`

All notes follow one of the four templates in `_templates/`:

| Template | Use For |
| :--- | :--- |
| [`_templates/topic-template.md`](./_templates/topic-template.md) | Standard DSA topic notes (intuition, Java toolbox, reusable template, variations, 5–10 problems, mistakes, Q&A, quick revise card) |
| [`_templates/collection-template.md`](./_templates/collection-template.md) | `02-java-collections/` deep dives (class hierarchy, internals, operation table, iteration rules, pitfalls, usage snippets) |
| [`_templates/problem-template.md`](./_templates/problem-template.md) | Individual problem blocks (original statement, collapsible hint ladder, Java solution with `// dsa/...` header, dry run, `**Verified:**`) |
| [`_templates/quick-revise-template.md`](./_templates/quick-revise-template.md) | Compact 1-page recall cards and flashcard summaries |

Every `java` code block must start with a first-line comment identifying its class/method or problem (for example, `// dsa/templates/TwoPointersTemplate.java` or `// dsa/problems/Hashing/TwoSum.java`).

---

## 5. Hygiene Checklist Before Finishing Any Note

- [ ] Only `.md` files added/modified inside `10-dsa-java/`.
- [ ] Every problem has a passing `**Verified:**` line backed by scratch tests on JDK `25.0.1`.
- [ ] Zero `placeholder`, `unfilled`, or placeholder text anywhere in the file.
- [ ] All relative links resolve to existing files on disk.
- [ ] Note ends with a valid navigation footer:
  `**Navigation:** [<- Previous](./...) | [Module Index](./README.md) | [Next ->](./...)`

---

**Navigation:** [Track README](./README.md) | [Full Index](./INDEX.md) | [DSA Conventions](./DSA_CONVENTIONS.md)
