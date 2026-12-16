# Module 24: Extras

> Practical engineering craft around DSA in Java: reading and debugging code under pressure, TLE-to-AC optimization, JVM memory and GC budgeting, modern Java (17/21/25) idioms, contest habits, production-grade refactoring, and bridges to System Design & LLD.

| Attribute | Value |
| :--- | :--- |
| **Module** | `24-extras` |
| **Level** | All Levels (Foundation -> Production) |
| **Notes** | 7 (`00`–`06`) |
| **Java Baseline** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Contents

| # | Note | Focus |
| :---: | :--- | :--- |
| `00` | [Reading Code & Debugging Techniques](./00-reading-code-and-debugging-techniques.md) | Dry-run trace tables, invariant assertions, counterexample shrinking, and Java bug patterns |
| `01` | [Optimisation Checklist for Java](./01-optimisation-checklist-for-java.md) | Systematic TLE-to-AC checklist: I/O, primitive arrays, pre-sized maps, CSR graphs, regex avoidance |
| `02` | [Memory Limits & GC Considerations](./02-memory-limits-and-gc-considerations.md) | 256/512 MB judge budgets, object headers, `int[]` vs boxed overhead, rolling DP, GC pressure |
| `03` | [Modern Java for DSA](./03-modern-java-for-dsa.md) | `record`, `var`, enhanced `switch`, `SequencedCollection` (Java 21+) + Java 17 alternatives, `Stream` trade-offs |
| `04` | [Contest-Style Tips](./04-contest-style-tips.md) | Constraint reading, `INF` sentinels, `long` bit-packing, flat edge arrays, anti-Quicksort shuffle |
| `05` | [From LeetCode-Style to Production Code](./05-from-leetcode-style-to-production-code.md) | Replacing magic `int[]` tuples, validation, immutability, stateless APIs, and unit/property testing |
| `06` | [Links to System Design & Low-Level Design](./06-links-to-system-design-and-low-level-design.md) | Mapping DSA primitives (LRU, Trie, Heap, Consistent Hashing, DSU, DAGs) to real systems & LLD |

---

**Navigation:** [<- Previous Module: Quick Revise](../23-quick-revise/README.md) | [Module Index](./README.md) | [Track Home ->](../README.md)
