# DSA Concepts (`dsa-concepts/`)

> **Scope:** Concept-level Data Structures & Algorithms theory—what each structure/algorithm is, why it exists, internal mechanics, complexity bounds, trade-offs, and interview Q&As (no language-specific coding solutions).

## Contents
| # | Note | Description | Status |
| :-: | :--- | :--- | :---: |
| 00 | [Complexity Analysis](./00-complexity-analysis.md) | Big-O, Theta, Omega, Master Theorem, amortized analysis (aggregate, accounting, potential) | Complete |
| 01 | [Arrays, Strings & Linked Lists](./01-arrays-strings-linked-lists.md) | Contiguous memory, cache locality, dynamic resizing, string immutability, singly/doubly linked lists, two pointers & sliding window | Complete |
| 02 | [Stacks, Queues & Hashing](./02-stacks-queues-hashing.md) | LIFO/FIFO, circular buffers, monotonic stacks/deques, hash functions, chaining vs. open addressing, load factor, HashDoS | Complete |
| 03 | [Trees & Heaps](./03-trees-and-heaps.md) | BST, AVL vs. Red-Black rotations, B/B+ Trees for disk pages, Binary Heaps & $O(n)$ heapify, Tries & Radix Trees | Complete |
| 04 | [Graphs & Traversals](./04-graphs-and-traversals.md) | Adjacency list vs. matrix, BFS, DFS, Dijkstra, Bellman-Ford, Topological Sort (Kahn's & DFS), Union-Find, MSTs | Complete |
| 05 | [Sorting & Searching](./05-sorting-and-searching.md) | $\Omega(n \log n)$ comparison lower bound, Merge, Quick, Heap, Counting/Radix, Timsort/Introsort, stability, Binary Search | Complete |
| 06 | [Recursion, DP, Greedy & Backtracking](./06-recursion-dp-greedy-backtracking.md) | Divide & Conquer, memoization vs. tabulation, exchange arguments, pruned DFS, state compression | Complete |
| 07 | [DSA Concepts Interview Bank](./07-interview-bank/README.md) | 70 graded `<details>` Q&As + 30 rapid-fire one-liners | Complete |

## Learning Outcomes
- Analyze time and auxiliary space complexity rigorously using asymptotic bounds, recurrences, and amortized analysis.
- Select the right data structure based on access patterns, memory layout, cache locality, and worst-case vs. expected guarantees.
- Reason about algorithmic trade-offs across graphs, sorting, searching, DP, greedy, and backtracking without relying on rote memorization.

## Prerequisites
- Basic programming fluency, algebra, and logarithms.
- **Language Implementations:** For concrete implementations in code, see [Java Notes](../../01-languages/java/README.md) and [Python Notes](../../01-languages/python/README.md).

## Next Module
- [Operating Systems](../operating-systems/README.md) | [DBMS](../dbms/README.md) | [DSA Concepts Interview Bank](./07-interview-bank/README.md)
