# Module 09: Linked Lists

> Master pointer manipulation with zero `NullPointerException`s: dummy sentinel heads, in-place reversals, Floyd's cycle detection, $O(1)$-space bottom-up merge sort, slow/fast & gap two-pointers, sentinel doubly/circular lists, random-pointer cloning, and $O(1)$ LRU/LFU/AllOne cache structures.

| Attribute | Value |
| :--- | :--- |
| **Module** | `09-linked-lists` |
| **Level** | Beginner to Advanced |
| **Prerequisites** | [Module 01: Java Toolbox](../01-java-toolbox/README.md), [Module 03: Complexity Analysis](../03-complexity-and-analysis/README.md) |
| **Notes** | 8 core notes (`00`–`07`) + 40 verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [Linked List Basics & Dummy Nodes](./00-linked-list-basics-and-dummy-nodes.md) | `dsa.Toolbox.ListNode`, dummy sentinel head, lookahead skip, dual dummy partition | P1–P5 (Easy -> Hard) |
| `01` | [Reversal Patterns](./01-reversal-patterns.md) | Three-pointer iterative reversal, pairwise rewiring, head-insertion sublist, $k$-group reversal | P1–P5 (Easy -> Hard) |
| `02` | [Cycle Detection & Floyd's Algorithm](./02-cycle-detection-and-floyd.md) | Tortoise & hare detection, cycle length, Phase-2 entry reset, implicit functional graphs | P1–P5 (Easy -> Hard) |
| `03` | [Merge & Sort Lists](./03-merge-and-sort-lists.md) | Two-way merge, insertion sort, 3-bucket sort, $O(1)$-space bottom-up merge sort, $k$-way heap merge | P1–P5 (Easy -> Hard) |
| `04` | [Two-Pointer Techniques on Lists](./04-two-pointer-techniques-on-lists.md) | Slow/fast middle, fixed-gap $k$-th from end, path-equalized intersection, cycle rotation, fold/reorder | P1–P5 (Easy -> Hard) |
| `05` | [Doubly & Circular Lists](./05-doubly-and-circular-lists.md) | Circular seam insertion, DLL unlink + `HashSet`, browser cursor, multilevel flatten, circular deque | P1–P5 (Easy -> Hard) |
| `06` | [Copy List with Random Pointer & Clones](./06-copy-list-with-random-pointer-and-clones.md) | `IdentityHashMap` cloning, $O(1)$-space three-pass interleaving, circular split, iterative tree clone | P1–P5 (Easy -> Hard) |
| `07` | [LRU & LFU with Linked Structures](./07-lru-and-lfu-with-linked-structures.md) | `FirstUnique` stream, `LRUCache` (`LinkedHashMap` vs DLL), `MRUCache`, `LFUCache`, `AllOne` buckets | P1–P5 (Easy -> Hard) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Head may change on insert/delete/partition | Dummy sentinel head (`dummy.next`) | [`00`](./00-linked-list-basics-and-dummy-nodes.md) |
| Reverse whole list, `[left, right]` range, pairs, or $k$-groups | Three-pointer / head-insertion reversal | [`01`](./01-reversal-patterns.md) |
| Detect loop, find cycle entry, or $O(1)$-space duplicate in $[1, n]$ | Floyd's Tortoise & Hare | [`02`](./02-cycle-detection-and-floyd.md) |
| Sort list in $O(n \log n)$ / $O(1)$ space or merge $k$ sorted lists | Bottom-up merge sort / Min-Heap | [`03`](./03-merge-and-sort-lists.md) |
| Middle node, $k$-th from end, Y-intersection, rotate, or reorder | Slow/fast & fixed-gap two pointers | [`04`](./04-two-pointer-techniques-on-lists.md) |
| $O(1)$ arbitrary-node unlink, cursor navigation, or wrap-around ring | Sentinel DLL / circular list | [`05`](./05-doubly-and-circular-lists.md) |
| Deep-copy `random` pointers or split circular ring | `IdentityHashMap` / 3-pass interleaving | [`06`](./06-copy-list-with-random-pointer-and-clones.md) |
| $O(1)$ `get`/`put`/evict, `minFreq`, or `inc`/`dec`/`min`/`max` | `HashMap` + Sentinel DLL / bucket DLL | [`07`](./07-lru-and-lfu-with-linked-structures.md) |

---

## Practice Problems Index

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| 00.1 | Remove All Occurrences of Target | `Easy` | Dummy Head + Single Pass | [`00`](./00-linked-list-basics-and-dummy-nodes.md#problem-1-remove-all-occurrences-of-target-easy--pattern-dummy-head--single-pass) |
| 00.2 | Insert into a Sorted Singly Linked List | `Easy` | Dummy Head + Sorted Insertion | [`00`](./00-linked-list-basics-and-dummy-nodes.md#problem-2-insert-into-a-sorted-singly-linked-list-easy--pattern-dummy-head--sorted-insertion) |
| 00.3 | Remove Duplicates from Sorted List (Keep Unique Only) | `Medium` | Dummy Head + Lookahead Skip | [`00`](./00-linked-list-basics-and-dummy-nodes.md#problem-3-remove-duplicates-from-sorted-list-keep-unique-only-medium--pattern-dummy-head--lookahead-skip) |
| 00.4 | Add Two Numbers (Least-Significant Digit First) | `Medium` | Dummy Head + Carry Simulation | [`00`](./00-linked-list-basics-and-dummy-nodes.md#problem-4-add-two-numbers-least-significant-digit-first-medium--pattern-dummy-head--carry-simulation) |
| 00.5 | Partition List Around Pivot | `Hard` | Dual Dummy Heads | [`00`](./00-linked-list-basics-and-dummy-nodes.md#problem-5-partition-list-around-pivot-hard--pattern-dual-dummy-heads) |
| 01.1 | Reverse a Singly Linked List | `Easy` | Three-Pointer Iterative Reversal | [`01`](./01-reversal-patterns.md#problem-1-reverse-a-singly-linked-list-easy--pattern-three-pointer-iterative-reversal) |
| 01.2 | Swap Adjacent Nodes in Pairs | `Medium` | Dummy Head + Pairwise Rewiring | [`01`](./01-reversal-patterns.md#problem-2-swap-adjacent-nodes-in-pairs-medium--pattern-dummy-head--pairwise-rewiring) |
| 01.3 | Reverse Sublist Between Positions `left` and `right` | `Medium` | Head-Insertion Reversal | [`01`](./01-reversal-patterns.md#problem-3-reverse-sublist-between-positions-left-and-right-medium--pattern-head-insertion-reversal) |
| 01.4 | Palindrome Linked List Check | `Medium` | Middle + Half Reversal | [`01`](./01-reversal-patterns.md#problem-4-palindrome-linked-list-check-medium--pattern-middle--half-reversal) |
| 01.5 | Reverse Nodes in Groups of Size $k$ | `Hard` | Group Check + Sublist Reversal | [`01`](./01-reversal-patterns.md#problem-5-reverse-nodes-in-groups-of-size-k-hard--pattern-group-check--sublist-reversal) |
| 02.1 | Detect Cycle in Linked List | `Easy` | Floyd's Tortoise & Hare | [`02`](./02-cycle-detection-and-floyd.md#problem-1-detect-cycle-in-linked-list-easy--pattern-floyds-tortoise--hare) |
| 02.2 | Find Cycle Length | `Easy` | Floyd's Meeting + Loop Count | [`02`](./02-cycle-detection-and-floyd.md#problem-2-find-cycle-length-easy--pattern-floyds-meeting--loop-count) |
| 02.3 | Find Cycle Entry Node | `Medium` | Floyd's Phase 2 Reset | [`02`](./02-cycle-detection-and-floyd.md#problem-3-find-cycle-entry-node-medium--pattern-floyds-phase-2-reset) |
| 02.4 | Happy Number via Cycle Detection | `Medium` | Implicit Functional Graph Cycle | [`02`](./02-cycle-detection-and-floyd.md#problem-4-happy-number-via-cycle-detection-medium--pattern-implicit-functional-graph-cycle) |
| 02.5 | Find the Duplicate Number in $[1, n]$ | `Hard` | Array-as-Linked-List Floyd | [`02`](./02-cycle-detection-and-floyd.md#problem-5-find-the-duplicate-number-in-1-n-hard--pattern-array-as-linked-list-floyd) |
| 03.1 | Merge Two Sorted Lists | `Easy` | Dummy Head + Two-Way Merge | [`03`](./03-merge-and-sort-lists.md#problem-1-merge-two-sorted-lists-easy--pattern-dummy-head--two-way-merge) |
| 03.2 | Insertion Sort on a Linked List | `Medium` | Sorted Prefix + Pointer Insertion | [`03`](./03-merge-and-sort-lists.md#problem-2-insertion-sort-on-a-linked-list-medium--pattern-sorted-prefix--pointer-insertion) |
| 03.3 | Sort a List of 0s, 1s, and 2s | `Medium` | Three-Bucket Dummy Heads | [`03`](./03-merge-and-sort-lists.md#problem-3-sort-a-list-of-0s-1s-and-2s-medium--pattern-three-bucket-dummy-heads) |
| 03.4 | Sort Linked List in $O(n \log n)$ Time and $O(1)$ Space | `Medium` | Bottom-Up Merge Sort | [`03`](./03-merge-and-sort-lists.md#problem-4-sort-linked-list-in-on-log-n-time-and-o1-space-medium--pattern-bottom-up-merge-sort) |
| 03.5 | Merge $k$ Sorted Lists | `Hard` | Min-Heap / Divide-and-Conquer Merge | [`03`](./03-merge-and-sort-lists.md#problem-5-merge-k-sorted-lists-hard--pattern-min-heap--divide-and-conquer-merge) |
| 04.1 | Middle Node of a Linked List | `Easy` | Slow/Fast Half-Speed | [`04`](./04-two-pointer-techniques-on-lists.md#problem-1-middle-node-of-a-linked-list-easy--pattern-slowfast-half-speed) |
| 04.2 | Remove $k$-th Node From End | `Medium` | Fixed-Gap Two Pointers | [`04`](./04-two-pointer-techniques-on-lists.md#problem-2-remove-k-th-node-from-end-medium--pattern-fixed-gap-two-pointers) |
| 04.3 | Intersection of Two Linked Lists | `Medium` | Two-Pointer Path Equalization | [`04`](./04-two-pointer-techniques-on-lists.md#problem-3-intersection-of-two-linked-lists-medium--pattern-two-pointer-path-equalization) |
| 04.4 | Rotate List Right by $k$ Places | `Medium` | Cycle Closure + Tail Break | [`04`](./04-two-pointer-techniques-on-lists.md#problem-4-rotate-list-right-by-k-places-medium--pattern-cycle-closure--tail-break) |
| 04.5 | Reorder List (Fold Front & Back) | `Hard` | Middle + Reverse + Interleave | [`04`](./04-two-pointer-techniques-on-lists.md#problem-5-reorder-list-fold-front--back-hard--pattern-middle--reverse--interleave) |
| 05.1 | Insert into a Sorted Circular Singly Linked List | `Easy` | Circular Traversal + Boundary Check | [`05`](./05-doubly-and-circular-lists.md#problem-1-insert-into-a-sorted-circular-singly-linked-list-easy--pattern-circular-traversal--boundary-check) |
| 05.2 | Remove Duplicates from an Unsorted Doubly Linked List | `Medium` | DLL Unlink + `HashSet` | [`05`](./05-doubly-and-circular-lists.md#problem-2-remove-duplicates-from-an-unsorted-doubly-linked-list-medium--pattern-dll-unlink--hashset) |
| 05.3 | Browser History Navigation | `Medium` | Doubly Linked List Cursor | [`05`](./05-doubly-and-circular-lists.md#problem-3-browser-history-navigation-medium--pattern-doubly-linked-list-cursor) |
| 05.4 | Flatten a Multilevel Doubly Linked List | `Medium` | DFS / Iterative Splice | [`05`](./05-doubly-and-circular-lists.md#problem-4-flatten-a-multilevel-doubly-linked-list-medium--pattern-dfs--iterative-splice) |
| 05.5 | Design a Circular Deque | `Hard` | Circular Sentinel Doubly Linked List | [`05`](./05-doubly-and-circular-lists.md#problem-5-design-a-circular-deque-hard--pattern-circular-sentinel-doubly-linked-list) |
| 06.1 | Deep Copy a Singly Linked List | `Easy` | Dummy Head + Single Pass | [`06`](./06-copy-list-with-random-pointer-and-clones.md#problem-1-deep-copy-a-singly-linked-list-easy--pattern-dummy-head--single-pass) |
| 06.2 | Copy List with Random Pointer ($O(n)$ Map) | `Medium` | `IdentityHashMap` Node Mapping | [`06`](./06-copy-list-with-random-pointer-and-clones.md#problem-2-copy-list-with-random-pointer-on-map-medium--pattern-identityhashmap-node-mapping) |
| 06.3 | Copy List with Random Pointer ($O(1)$ Interleaving) | `Hard` | Three-Pass Interleave & Split | [`06`](./06-copy-list-with-random-pointer-and-clones.md#problem-3-copy-list-with-random-pointer-o1-interleaving-hard--pattern-three-pass-interleave--split) |
| 06.4 | Split Circular List into Two Halves | `Medium` | Slow/Fast Circular Split | [`06`](./06-copy-list-with-random-pointer-and-clones.md#problem-4-split-circular-list-into-two-halves-medium--pattern-slowfast-circular-split) |
| 06.5 | Clone a Binary Tree with Random Pointer | `Medium` | Iterative DFS + `IdentityHashMap` | [`06`](./06-copy-list-with-random-pointer-and-clones.md#problem-5-clone-a-binary-tree-with-random-pointer-medium--pattern-iterative-dfs--identityhashmap) |
| 07.1 | First Unique Number in a Data Stream | `Easy` | `HashMap` + Sentinel DLL | [`07`](./07-lru-and-lfu-with-linked-structures.md#problem-1-first-unique-number-in-a-data-stream-easy--pattern-hashmap--sentinel-dll) |
| 07.2 | LRU Cache (`LinkedHashMap` vs Custom DLL) | `Medium` | `HashMap` + Sentinel DLL | [`07`](./07-lru-and-lfu-with-linked-structures.md#problem-2-lru-cache-linkedhashmap-vs-custom-dll-medium--pattern-hashmap--sentinel-dll) |
| 07.3 | MRU (Most Recently Used) Cache | `Medium` | `HashMap` + Sentinel DLL | [`07`](./07-lru-and-lfu-with-linked-structures.md#problem-3-mru-most-recently-used-cache-medium--pattern-hashmap--sentinel-dll) |
| 07.4 | LFU Cache ($O(1)$ Operations) | `Hard` | Frequency-Bucket DLL + `MinFreq` | [`07`](./07-lru-and-lfu-with-linked-structures.md#problem-4-lfu-cache-o1-operations-hard--pattern-frequency-bucket-dll--minfreq) |
| 07.5 | All $O(1)$ Inc/Dec/Max/Min Key Structure | `Hard` | Ordered Count-Bucket DLL | [`07`](./07-lru-and-lfu-with-linked-structures.md#problem-5-all-o1-incdecmaxmin-key-structure-hard--pattern-ordered-count-bucket-dll) |

---

**Navigation:** [<- Previous Module](../05-hashing/README.md) | [Course Index](../README.md) | [Next Module ->](../10-stacks-and-queues/README.md)
