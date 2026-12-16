# Module 21: Java Interview Questions on Collections and DSA

> Comprehensive Q&A bank, `HashMap` internals deep dive, complexity traps, design trade-offs, and JDK 25-verified output-based Java snippets.

| Attribute | Value |
| :--- | :--- |
| **Module** | `21-java-interview-questions-on-collections-and-dsa` |
| **Prerequisites** | [Module 02: Java Collections](../02-java-collections/README.md), [Module 03: Complexity and Analysis](../03-complexity-and-analysis/README.md) |
| **Java Version** | Java 17+ baseline; Java 21+ `SequencedCollection` / `SequencedMap` tagged `(Java 21+)`; snippets verified on JDK 25.0.1 LTS |
| **Status** | Complete |

---

## Module Roadmap (5 Notes)

| # | Note | Focus |
| :---: | :--- | :--- |
| `00` | [Collections Interview Questions with Answers](./00-collections-interview-questions-with-answers.md) | 64 grouped Q&As in `<details>` blocks: List, Set, Map, Queue/Deque, Internals, Concurrency, Comparators |
| `01` | [HashMap Deep-Dive Questions](./01-hashmap-deep-dive-questions.md) | Hashing, `(n - 1) & hash`, load factor `0.75f`, treeification (`8`/`6`/`64`), resizing, `equals`/`hashCode`, mutable keys, `ConcurrentHashMap` |
| `02` | [Complexity and Analysis Questions](./02-complexity-and-analysis-questions.md) | Amortized vs worst-case bounds, hidden $O(n)$ collection traps, Dual-Pivot Quicksort vs TimSort, space and recursion stack |
| `03` | [Design and Trade-Off Questions](./03-design-and-tradeoff-questions.md) | Choosing the right collection, LRU/LFU cache trade-offs, lazy deletion vs indexed heap, `BitSet` vs `HashSet`, concurrent designs |
| `04` | [Output-Based Java Snippet Questions](./04-output-based-java-snippet-questions.md) | 22 tricky deterministic Java snippets with exact outputs verified on JDK `25.0.1` |

---

## How to Use This Module

1. **Active Recall First:** Read each question or snippet and commit to an answer before expanding the `<details>` block.
2. **Trace the Contracts:** For `HashMap`, `TreeSet`, and `Comparator` questions, always verify `equals`/`hashCode` consistency, overflow safety, and fail-fast `modCount` behavior.
3. **Spot Hidden $O(n)$ Operations:** Watch for `PriorityQueue.remove(Object)`, `ArrayList.remove(0)`, `LinkedList.get(i)`, and `String` concatenation in loops.

---

**Navigation:** [<- Previous](../20-design-problems/README.md) | [Course Index](../README.md) | [Next ->](./00-collections-interview-questions-with-answers.md)
