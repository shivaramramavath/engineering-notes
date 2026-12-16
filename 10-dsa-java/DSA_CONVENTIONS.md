# DSA with Java — Authoring Conventions (`DSA_CONVENTIONS.md`)

1. **Markdown-Only Inside Repository:** Only `.md` files (plus `LICENSE`) may exist inside `10-dsa-java/`. Never place `.java`, `.class`, `.jar`, or build files inside `10-dsa-java/`.
2. **Scratch Verification Workspace:** All Java compilation, unit tests, randomized brute-force stress tests, and max-constraint timing checks run in `E:\Learning\dsa-java-scratch\` (outside the repo).
   - Every `java` code block uses a first-line comment naming the class/method (e.g., `// dsa/templates/TwoPointersTemplate.java` or `// Problem: Two Sum (Optimal)`).
   - Every problem includes a `**Verified:**` line summarizing unit tests, randomized stress test count/seed, and indicative max-constraint runtime.
3. **Java Baseline & Features:**
   - Verified on **JDK 25.0.1 LTS** (`javac --release 25`).
   - Core templates and solutions target **Java 17+** (`record`, `var`, enhanced `switch`, `List.of`, `Map.of`).
   - Any API requiring **Java 21+** (such as `SequencedCollection.getFirst()` / `reversed()`) MUST be tagged `(Java 21+)` with the Java 17 equivalent shown alongside it.
4. **Shared Toolbox (`01-java-toolbox/`):**
   - `ListNode`, `TreeNode`, `Node`, `Pair<A, B>`, `Interval`, `DSU`, `Trie`, graph builders, and math helpers are defined **once** in `01-java-toolbox/00-shared-classes.md` and reused everywhere by import/reference without redefining them in topic notes.
5. **Problem Originality & Sourcing:**
   - Write every problem statement, example, and constraint in our own words.
   - Optional `"See also:"` reference with platform problem number/title only; never copy problem text, examples, or editorials, and never claim companies asked a question.
6. **Audit Guardrails (Zero Tolerance):**
   - Never use `Stack` or `Vector` (use `ArrayDeque`).
   - Never use `(left + right) / 2` (use `left + (right - left) / 2` or `(left + right) >>> 1`).
   - Never use subtraction in `Comparator` (`(a, b) -> a - b` overflows on `Integer.MIN_VALUE`; use `Integer.compare(a, b)`).
   - Never compare `Integer` with `==` beyond `[-128, 127]`.
   - Never modify a collection while iterating with enhanced `for` (use `Iterator.remove()` or collect keys).
   - Never teach `String` concatenation inside loops (use `StringBuilder`).
   - Always distinguish amortized vs worst-case complexity, `PriorityQueue.remove(Object)` $O(n)$, `ArrayList.remove(0)` $O(n)$, and `LinkedList.get(i)` $O(n)$.
7. **Navigation & Links:**
   - Every note ends with `**Navigation:** [<- Previous](...) | [Module Index](./README.md) | [Next ->](...)`.
   - Relative links only; zero `placeholder` / `unfilled` markers in completed notes.
