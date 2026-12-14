# Trees & Heaps (BST, AVL/Red-Black, B-Trees, Binary Heaps & Tries)

> **Summary:** Hierarchical structures organize data by key order (BSTs, AVL/Red-Black, B-Trees), priority order (Binary Heaps), or character prefixes (Tries) to achieve logarithmic or key-length operations.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DSA Concepts |
| **Level** | Intermediate |
| **Prerequisites** | [Stacks, Queues & Hashing](./02-stacks-queues-hashing.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 30–40 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
- **Binary Search Tree (BST):** A binary tree where every node's left subtree contains keys strictly smaller and right subtree contains keys larger (inorder traversal yields sorted order).
- **Self-Balancing BSTs (AVL & Red-Black Trees):** BSTs that automatically rebalance via **rotations** on insert/delete to guarantee height $h = O(\log n)$, preventing worst-case $O(n)$ skew.
- **B-Tree / B+ Tree:** Multi-way balanced search trees with high branching factor ($m$ children per node) designed so each node fits a disk page/cache block, keeping tree height tiny ($3$–$4$ levels for billions of keys).
- **Binary Heap (Priority Queue):** A **complete binary tree** (stored compactly in an array) satisfying the heap property: every parent is $\le$ its children (Min-Heap) or $\ge$ its children (Max-Heap).
- **Trie (Prefix Tree):** A multi-way tree where edges represent characters and paths from root to marked nodes represent strings, enabling $O(L)$ lookup/prefix search for a string of length $L$ independent of dictionary size $n$.

## 2. Why It Exists
Hash tables give $O(1)$ exact-match lookups, but they cannot answer "find all keys between 100 and 200," "find the minimum key," or "autocomplete all words starting with `pro`." Trees fill these gaps:
- **Balanced BSTs** maintain dynamic sorted order in $O(\log n)$ worst-case time.
- **B-Trees / B+ Trees** minimize expensive disk/SSD I/O round-trips by packing hundreds of keys per node.
- **Heaps** optimize repeated min/max extraction ($O(1)$ peek, $O(\log n)$ pop/push, $O(n)$ build) without needing full sorting.
- **Tries** eliminate hash collisions and key-comparison overhead for prefix-heavy string workloads.

## 3. Intuition & Analogy
- **BST / AVL / Red-Black:** A game of "Higher or Lower" where each guess halves the remaining search space—balancing ensures the game never degenerates into guessing one by one.
- **B+ Tree:** A library catalog: floor directory $\to$ aisle range $\to$ shelf range $\to$ book. Instead of opening 30 doors (binary tree), you make 3–4 wide jumps (multi-way tree) and read a whole shelf at once.
- **Binary Heap:** A corporate org chart where the CEO is always the highest priority, and when the CEO leaves, the top candidate promotes up the chain while preserving local hierarchy.
- **Trie:** A physical dictionary's thumb-index tabs (`A` $\to$ `Ap` $\to$ `App` $\to$ `Apple`) where words sharing a prefix share the exact same path.

## 4. How It Works

```mermaid
flowchart TD
    T["Tree & Heap Family"]
    T --> BST["Ordered Search (BST / AVL / Red-Black)"]
    T --> BT["Disk-Friendly Multi-Way (B-Tree / B+ Tree)"]
    T --> HP["Priority Access (Binary Heap in Array)"]
    T --> TR["Prefix Indexing (Trie)"]
    BST --> R["Rotations keep height = O(log n)"]
    BT --> P["High fan-out m matches 4KB–16KB pages"]
    HP --> I["Parent(i)=(i-1)/2, Children=2i+1, 2i+2"]
    TR --> L["Time = O(key length L), independent of n"]
```

### Balancing Mechanisms: AVL vs. Red-Black
- **AVL Tree:** Enforces $|\text{height}(L) - \text{height}(R)| \le 1$ at every node. Stricter balance ($h \le 1.44 \log_2 n$) means slightly faster lookups, at the cost of more rotations on deletions.
- **Red-Black Tree:** Enforces 5 coloring invariants (root is black, no two consecutive reds, every root-to-null path has the same **black-height**). Guarantees $h \le 2 \log_2(n+1)$ with at most $2$ rotations per insert and $3$ per delete—ideal for write-heavy in-memory maps (`TreeMap`, `std::map`, Linux CFS).

### Binary Heap Array Mapping & Floyd's `buildHeap`
Because a binary heap is a **complete binary tree**, it needs no pointers:
- For 0-based index `i`: `parent = (i - 1) / 2`, `left = 2*i + 1`, `right = 2*i + 2`.
- **Insert:** Append at end, **sift-up** ($O(\log n)$).
- **Extract Min/Max:** Swap root with last element, pop last, **sift-down** ($O(\log n)$).
- **Heapify (Floyd's Bottom-Up Build):** Sift-down from index $\lfloor n/2 \rfloor - 1$ down to `0` takes **$O(n)$** time (not $O(n \log n)$!) because most nodes are near the bottom and sift down only $0$–$2$ levels.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Tree Height ($h$)** | Longest path (in edges) from root to a leaf; governs BST operation time $O(h)$. |
| **Tree Rotation** | Local $O(1)$ pointer rewiring (Left/Right) that restores balance while preserving BST inorder property. |
| **Black-Height** | Number of black nodes on any root-to-null path in a Red-Black tree. |
| **Branching Factor / Order ($m$)** | Maximum number of children a B-Tree node can have. |
| **B+ Tree** | B-Tree variant storing all data/record pointers in leaf nodes, with leaves linked sequentially for fast range scans. |
| **Complete Binary Tree** | All levels completely filled except possibly the last, which is filled left-to-right. |
| **Sift-Up / Sift-Down** | Restoring heap order after insertion (moving up) or root extraction (moving down). |
| **Radix Tree (Compressed Trie)** | Space-optimized trie that merges single-child chains into multi-character edge labels. |

## 6. Worked Example / Numerical

### Example A: Why `buildHeap` Is $O(n)$
In a heap of $n$ elements (height $H = \lfloor \log_2 n \rfloor$), at level $k$ from the bottom ($k = 0$ is leaves):
- There are at most $\lceil n / 2^{k+1} \rceil$ nodes, each sifting down at most $k$ steps.
- Total work:
  $$\sum_{k=0}^{H} \frac{n}{2^{k+1}} \cdot k = \frac{n}{2} \sum_{k=0}^{H} \frac{k}{2^k} < \frac{n}{2} \cdot 2 = n = \Theta(n)$$
  *(Using the identity $\sum_{k=0}^{\infty} k / 2^k = 2$.)*

### Example B: B+ Tree Height for 1 Billion Keys
Suppose a 16 KB page holds keys (8 B) + child pointers (8 B) = 16 B per entry $\implies$ fan-out $m \approx 1000$ (conservatively $500$ average).
- Level 1 (Root): $1$ node $\to 500$ children
- Level 2: $500$ nodes $\to 250{,}000$ children
- Level 3: $250{,}000$ nodes $\to 125{,}000{,}000$ children
- Level 4 (Leaves): $125{,}000{,}000$ leaf pages $\to \mathbf{> 6 \times 10^{10}}$ keys!
A 1-billion-row database table needs only **3–4 page reads** to locate any key.

## 7. Advantages, Disadvantages & Trade-Offs
- **BSTs (AVL/Red-Black):** $O(\log n)$ worst-case ordered operations; poor cache locality due to pointer chasing and memory overhead for color/height + 2–3 pointers per node.
- **B+ Trees:** Minimizes disk I/O and maximizes cache-line utilization; slightly more complex split/merge logic and higher space per node when sparsely filled.
- **Binary Heaps:** $O(1)$ peek, $O(n)$ build, zero pointer overhead (array-backed); does *not* support fast arbitrary search ($O(n)$) or efficient merging of two heaps ($O(n)$).
- **Tries:** Fast $O(L)$ prefix matching without hash collisions; high memory footprint if every node allocates an alphabet-sized pointer array (mitigated by hash maps or Radix/compressed tries).

## 8. Comparison Table
| Structure | Search | Insert | Delete | Min / Max | Ordered Range Scan |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Unbalanced BST** | $O(n)$ worst | $O(n)$ worst | $O(n)$ worst | $O(n)$ worst | Yes ($O(n)$) |
| **AVL / Red-Black** | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | Yes ($O(\log n + k)$) |
| **B+ Tree** | $O(\log_m n)$ | $O(\log_m n)$ | $O(\log_m n)$ | $O(\log_m n)$ | Yes (linked leaves) |
| **Binary Heap** | $O(n)$ | $O(\log n)$ | $O(\log n)$ (root) | $O(1)$ peek | No |
| **Trie** | $O(L)$ | $O(L)$ | $O(L)$ | $O(L)$ (lex min) | Prefix scan $O(L + \text{out})$ |

## 9. Real-World Usage
- **Red-Black Trees:** Java `TreeMap`/`TreeSet`, C++ `std::map`/`std::set`, Linux kernel Completely Fair Scheduler (CFS) runqueue and virtual memory areas (`vma`).
- **B+ Trees:** Relational database indexes (InnoDB/MySQL, PostgreSQL) and filesystems (ext4, NTFS, Btrfs).
- **Binary Heaps:** Dijkstra's shortest path, Prim's MST, A* search, OS task/timer scheduling, top-$K$ streaming, median maintenance (two heaps).
- **Tries / Radix Trees:** Autocomplete, spellcheckers, IP longest-prefix routing tables, HTTP URL routers.
- For language-specific implementations (`TreeMap`, `PriorityQueue`, `heapq`), see [Java Notes](../../01-languages/java/README.md) and [Python Notes](../../01-languages/python/02-data-structures/README.md).

## 10. Common Misconceptions
1. **"Building a binary heap from an array takes $O(n \log n)$."** Only if you insert one by one; Floyd's bottom-up `heapify` takes **$O(n)$**.
2. **"A Binary Heap is sorted."** False—only parent-child order holds; siblings have no ordering relationship, and the $k$-th smallest element is *not* at index $k-1$.
3. **"AVL trees are always better than Red-Black trees because they are more balanced."** False—AVL trees pay more rotations on inserts/deletes; Red-Black trees are preferred in general-purpose libraries with mixed reads and writes.
4. **"Tries are always faster than Hash Maps for strings."** Both hash lookup and trie lookup scan the string in $O(L)$ time; hash maps use less memory for exact matches, while tries win on *prefix* queries and sorted lexicographical traversal.

## 11. Quick Revision
- **BST** degenerates to $O(n)$ on sorted input; **AVL** (strict height diff $\le 1$) and **Red-Black** (bounded black-height, $\le 2$ rotations on insert) guarantee $O(\log n)$.
- **B+ Trees** pack $m$ keys per page and link leaves, keeping height $\le 4$ for billions of rows.
- **Binary Heap** is an array-backed complete tree: $O(1)$ peek, $O(\log n)$ push/pop, **$O(n)$ build**.
- **Trie** gives $O(L)$ prefix lookup independent of $n$; **Radix Trees** compress single-child paths to save memory.
- **1-Minute Spoken Interview Answer:** "Balanced BSTs like AVL and Red-Black trees maintain sorted order in $O(\log n)$ worst-case time using rotations; AVL is stricter for read-heavy lookups while Red-Black uses fewer rotations for mixed workloads. For disk-backed databases, B+ Trees increase the branching factor to match page sizes, keeping tree height around 3 to 4 for billions of records and linking leaves for fast range scans. Binary heaps trade arbitrary search for an array-backed complete tree with $O(1)$ min/max peek, $O(\log n)$ updates, and $O(n)$ bottom-up construction. Finally, Tries index strings by character prefix in $O(L)$ time, making them ideal for autocomplete and IP routing."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a Binary Search Tree (BST) and a Binary Heap?</summary>

- **Concise Answer (2–5 sentences):** A BST orders keys globally so that all left-subtree keys are smaller and all right-subtree keys are larger, enabling $O(\log n)$ search (when balanced) and sorted inorder traversal. A Binary Heap only enforces local parent-child order (parent $\le$ children for a min-heap) on a complete binary tree, giving $O(1)$ min/max peek but $O(n)$ arbitrary search.
- **Go Deeper:** Because a heap is always complete, it lives in a flat array with zero pointer overhead and great cache locality, whereas a BST requires left/right pointers.
- **Likely Follow-Up:** When would you use a balanced BST instead of a heap as a priority queue? When you also need to search/delete arbitrary elements by key or query both min and max efficiently.
- **Common Trap:** Claiming a heap supports $O(\log n)$ search for an arbitrary value.
</details>

<details>
<summary>2. [Basic] Why can a Binary Heap be stored in an array without pointers, and why does `heapify` take $O(n)$?</summary>

- **Concise Answer (2–5 sentences):** A binary heap is always a *complete binary tree*, meaning there are no gaps between nodes in level-order, so child and parent indices map cleanly via `2i+1`, `2i+2`, and `(i-1)/2`. Bottom-up `heapify` takes $O(n)$ because half the nodes are leaves (0 work), a quarter sift down at most 1 level, an eighth at most 2 levels, forming a convergent series $\sum k/2^k = 2$.
- **Go Deeper:** By contrast, inserting $n$ elements one-by-one into an empty heap using `siftUp` takes $O(n \log n)$ because the bottom half of nodes can sift all the way up $\log n$ levels.
- **Likely Follow-Up:** How do you find the $K$-th largest element in a stream of $N$ numbers? Maintain a Min-Heap of size $K$; each element costs $O(\log K)$, totaling $O(N \log K)$ time and $O(K)$ space.
- **Common Trap:** Confusing $O(n)$ bottom-up `heapify` with $O(n \log n)$ heap sort (which extracts $n$ times).
</details>

<details>
<summary>3. [Basic] Compare BFS (level-order) and DFS (preorder, inorder, postorder) on binary trees.</summary>

- **Concise Answer (2–5 sentences):** DFS explores as deep as possible down one branch before backtracking (using recursion or an explicit stack) and uses $O(h)$ space; inorder on a BST yields sorted keys, and postorder is used for bottom-up deletion or subtree aggregation. BFS visits nodes level by level using a queue, finding shortest paths in unweighted trees and using $O(w)$ space where $w$ is max width.
- **Go Deeper:** For a balanced tree of $n$ nodes, DFS space is $O(\log n)$ while BFS space is $O(n/2) = O(n)$ at the bottom level; for a skewed tree, DFS takes $O(n)$ space while BFS takes $O(1)$.
- **Likely Follow-Up:** Can you do $O(1)$ space inorder traversal? Yes, **Morris Traversal** temporarily threads leaf right-pointers to inorder successors, then restores them.
- **Common Trap:** Saying DFS always uses less space than BFS—on a single-chain skewed tree, BFS uses $O(1)$ space while DFS uses $O(n)$ stack space.
</details>

<details>
<summary>4. [Intermediate] Compare AVL Trees and Red-Black Trees.</summary>

- **Concise Answer (2–5 sentences):** AVL trees enforce a strict height difference of at most $1$ between left and right subtrees, keeping height $\le 1.44 \log_2 n$ for slightly faster lookups. Red-Black trees allow height up to $2 \log_2(n+1)$ via color invariants, requiring at most $2$ rotations on insertion and $3$ on deletion, making them faster for write-heavy workloads.
- **Go Deeper:** AVL deletion can trigger $O(\log n)$ rotations all the way back to the root, whereas Red-Black deletion always finishes rebalancing in $O(1)$ rotations (though recoloring can propagate up).
- **Likely Follow-Up:** Which one do Java `TreeMap` and C++ `std::map` use? Red-Black trees.
- **Common Trap:** Claiming Red-Black trees have better asymptotic lookup than AVL—both are $\Theta(\log n)$.
</details>

<details>
<summary>5. [Intermediate] Why do databases use B+ Trees instead of Red-Black Trees or Hash Tables for primary indexes?</summary>

- **Concise Answer (2–5 sentences):** Disk and SSD reads happen in fixed-size pages (4–16 KB), not single bytes. A B+ Tree packs hundreds of keys per node to match page size, shrinking tree height to 3–4 levels instead of 30+ pointer-chasing page reads in a Red-Black tree. Additionally, B+ Trees link leaf nodes sequentially, making `BETWEEN` and `ORDER BY` range scans fast, which hash tables cannot do.
- **Go Deeper:** Storing actual row data or record pointers *only* in B+ Tree leaves lets internal nodes fit even more routing keys per page, maximizing fan-out.
- **Likely Follow-Up:** What is the difference between a B-Tree and a B+ Tree? A B-Tree stores data pointers in internal nodes too; a B+ Tree stores them only in leaves and links leaves together.
- **Common Trap:** Thinking B+ Trees reduce asymptotic CPU comparisons—total comparisons are still $O(\log_2 n)$, but **disk I/Os** drop from $O(\log_2 n)$ to $O(\log_m n)$.
</details>

<details>
<summary>6. [Intermediate] How does a Trie work, and when should you use a Radix Tree (Compressed Trie) instead?</summary>

- **Concise Answer (2–5 sentences):** A Trie stores strings character-by-character along root-to-node paths, supporting $O(L)$ insert, search, and prefix queries independent of the number of stored keys. A Radix Tree (or Patricia Trie) merges chains of single-child nodes into single multi-character edges, drastically reducing memory overhead and pointer hops for sparse string sets.
- **Go Deeper:** In a standard Trie with a 26-letter alphabet, each node might allocate 26 pointers even if only 1 is used; a Radix Tree collapses long unique suffixes like `"ization"` into one edge.
- **Likely Follow-Up:** How is a Trie different from a Hash Map for exact string lookup? Both take $O(L)$ time to read the string, but a Hash Map uses less memory and has better cache locality for exact matches, whereas a Trie supports prefix matching and lexicographical ordering.
- **Common Trap:** Claiming Trie lookup is $O(1)$—it is $O(L)$ where $L$ is the key length.
</details>

<details>
<summary>7. [Advanced] How do you maintain a running median of a data stream in $O(\log n)$ per insertion?</summary>

- **Concise Answer (2–5 sentences):** Use two heaps: a **Max-Heap** storing the smaller half of numbers and a **Min-Heap** storing the larger half, keeping their sizes equal (or differing by at most 1). Each new number goes into the appropriate heap and, if sizes drift by $> 1$, the top is moved to the other heap in $O(\log n)$. The median is read in $O(1)$ from the heap top(s).
- **Go Deeper:** This is a classic pattern where two complementary heaps partition ordered data without maintaining a full balanced BST.
- **Likely Follow-Up:** What if you also need to delete arbitrary old elements (e.g., sliding window median)? Either use **lazy deletion** (mark deleted in a hash map and pop when they reach the heap top) or a balanced BST / Fenwick tree.
- **Common Trap:** Forgetting to rebalance heap sizes or forgetting to compare the new element against the existing tops before choosing which heap receives it.
</details>

<details>
<summary>8. [Advanced] What is a Treap or Skip List, and why do some systems prefer them over Red-Black Trees?</summary>

- **Concise Answer (2–5 sentences):** A Treap combines a BST (by key) and a Heap (by random priority) to achieve $O(\log n)$ expected height without complex color rules. A Skip List layers linked lists with exponentially decaying random heights for $O(\log n)$ expected search. Both are far simpler to implement and easier to make lock-free/concurrent than rotation-heavy Red-Black trees.
- **Go Deeper:** Redis Sorted Sets (`ZSET`) use a Skip List + Hash Table because Skip Lists support simple lock-free reads and straightforward range/rank queries without rebalancing rotations.
- **Likely Follow-Up:** Can a Skip List degrade to $O(n)$? In theory yes with astronomically low probability ($O(1/n^c)$), just like randomized Quick Sort.
- **Common Trap:** Assuming Skip Lists are always faster than Red-Black trees in single-threaded memory—they use more pointers per node on average, though they shine in concurrency.
</details>

## 13. Practice Problems with Solutions
1. **A complete binary heap has $15$ elements. Which array indices are leaf nodes?**
   - *Solution:* In 0-based indexing, leaves start at $\lfloor n/2 \rfloor = 7$ through $14$ (8 leaves). Only indices `0..6` need `siftDown` during `buildHeap`.
2. **What is the minimum and maximum height of an AVL tree with $n = 7$ nodes?**
   - *Solution:* Minimum height (perfectly balanced) is $\lfloor \log_2 7 \rfloor = 2$ edges ($3$ levels). Maximum height of an AVL tree satisfies $N(h) = N(h-1) + N(h-2) + 1$ ($N(0)=1, N(1)=2, N(2)=4, N(3)=7$), so max height is $3$ edges ($4$ levels).
3. **Why does a B+ Tree node split when it reaches $m$ keys?**
   - *Solution:* Splitting promotes the median key to the parent and divides the remaining keys into two half-full nodes ($\ge \lceil m/2 \rceil - 1$ keys), maintaining balance and minimum occupancy invariants.

## 14. Further Reading
- [MIT 6.006: Binary Trees, AVL, Heaps](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- [CLRS — Ch. 6 (Heapsort), Ch. 12–13 (BST, Red-Black Trees), Ch. 18 (B-Trees)](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/)
- [Redis Sorted Sets Internals (Skip Lists)](https://redis.io/docs/latest/develop/data-types/sorted-sets/)

---
**Navigation:** [Previous: Stacks, Queues & Hashing](./02-stacks-queues-hashing.md) | [Module Index](./README.md) | [Next: Graphs & Traversals](./04-graphs-and-traversals.md)
