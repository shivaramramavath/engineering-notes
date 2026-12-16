# Java & DSA Glossary (`GLOSSARY.md`)

> Alphabetized A–Z reference of 75+ core Java Collections and Data Structures & Algorithms terms, linked to their canonical notes in `10-dsa-java/`.

**Quick Links:** [Track README](./README.md) | [Full Index](./INDEX.md) | [Study Roadmaps](./ROADMAP.md) | [Quick Revise](./23-quick-revise/README.md)

---

### A
- **Amortized Analysis:** Averaging the cost of a sequence of operations over the entire sequence rather than a single worst-case resize or rehash (e.g., `ArrayList.add` is $O(1)$ amortized). -> [Amortised Analysis](./03-complexity-and-analysis/01-amortised-analysis.md)
- **`ArrayDeque`:** Resizable circular-array `Deque` implementation in Java; prohibits `null` elements and outperforms `Stack` and `LinkedList` for stack/queue workloads. -> [Queue and Deque (`ArrayDeque`)](./02-java-collections/07-queue-and-deque-arraydeque.md)
- **`ArrayList`:** Contiguous resizable array implementing `RandomAccess`; grows by ~1.5x (`oldCapacity + (oldCapacity >> 1)`). $O(1)$ `get(i)`, $O(n)$ `remove(0)`. -> [List (`ArrayList`, `LinkedList`)](./02-java-collections/01-list-arraylist-linkedlist-and-legacy.md)
- **Articulation Point (Cut Vertex):** A vertex whose removal increases the number of connected components in an undirected graph; found in $O(V + E)$ via Tarjan's low-link DFS. -> [Bridges and Articulation Points](./14-graphs/10-bridges-and-articulation-points.md)
- **AVL Tree:** Self-balancing Binary Search Tree maintaining height balance $|h_L - h_R| \le 1$ via single and double rotations. -> [Balanced Trees (AVL & Red-Black)](./12-trees/08-balanced-trees-avl-and-red-black-concepts.md)

### B
- **Backtracking:** Depth-first search over a decision tree that incrementally builds candidates and abandons ("prunes") invalid partial branches. -> [Backtracking with Pruning](./15-recursion-and-backtracking/02-backtracking-with-pruning.md)
- **Bellman-Ford Algorithm:** Single-source shortest path algorithm in $O(VE)$ that handles negative edge weights and detects negative cycles. -> [Shortest Paths](./14-graphs/06-shortest-paths.md)
- **Binary Lifting:** Precomputing $2^k$-th ancestors in a tree in $O(n \log n)$ so Lowest Common Ancestor (LCA) and $k$-th ancestor queries run in $O(\log n)$. -> [Binary Lifting and Tree Ancestors](./12-trees/09-binary-lifting-and-tree-ancestors.md)
- **Binary Search on the Answer:** Searching a monotonic feasibility predicate `check(mid)` over an answer space rather than an explicit array. -> [Binary Search on the Answer](./08-binary-search/02-binary-search-on-the-answer.md)
- **Binary Search Tree (BST):** Binary tree where every node's left subtree keys are smaller and right subtree keys are larger; inorder traversal yields sorted order. -> [BST Operations and Validation](./12-trees/05-bst-operations-and-validation.md)
- **Bipartite Graph:** Graph whose vertices can be 2-colored such that no edge connects same-colored vertices (equivalently, contains no odd-length cycles). -> [Bipartite and Coloring](./14-graphs/09-bipartite-and-coloring.md)
- **Bitmask DP:** Dynamic programming where a subset of up to ~20 items is encoded as an integer bitmask state. -> [Bitmask DP](./16-dynamic-programming/14-bitmask-dp.md)
- **`BitSet`:** Compact bit-vector backed by `long[]` supporting fast bitwise `and`, `or`, `xor`, and `cardinality()` in $O(n / 64)$ word operations. -> [BitSet](./02-java-collections/09-bitset.md)
- **Bloom Filter:** Space-efficient probabilistic set using multiple hash functions; zero false negatives, tunable false-positive rate. -> [Skip List and Bloom Filter Concepts](./19-advanced-data-structures/05-skip-list-and-bloom-filter-concepts.md)
- **Boyer-Moore Majority Vote:** Streaming $O(n)$ time, $O(1)$ space algorithm to find a majority element appearing more than $\lfloor n/2 \rfloor$ times. -> [Boyer-Moore Voting](./04-arrays-and-strings/05-boyer-moore-voting-and-majority.md)
- **Breadth-First Search (BFS):** Level-by-level graph/tree traversal using a `Queue`; guarantees shortest path in unweighted graphs. -> [BFS and DFS Patterns](./14-graphs/01-bfs-and-dfs-patterns.md)
- **Bridge (Cut Edge):** An edge whose removal disconnects a component in an undirected graph. -> [Bridges and Articulation Points](./14-graphs/10-bridges-and-articulation-points.md)

### C
- **Compact Strings:** Java 9+ optimization storing `String` internally as `byte[]` + 1-byte coder (`LATIN1` or `UTF16`) instead of `char[]`. -> [Strings, Chars, and `StringBuilder`](./01-java-toolbox/02-strings-chars-and-stringbuilder.md)
- **`Comparator`:** Functional interface defining a total ordering; must use `Integer.compare(a, b)` rather than `a - b` to prevent integer overflow. -> [Comparators and Sorting](./02-java-collections/11-comparators-and-sorting.md)
- **`ConcurrentModificationException`:** Exception thrown by fail-fast iterators when a collection's `modCount` changes structurally outside the iterator's own `remove()`. -> [Iterators and Fail-Fast](./02-java-collections/12-iterators-fail-fast-and-concurrentmodification.md)
- **Coordinate Compression:** Mapping sparse or large values into dense indices `0..k-1` while preserving relative order, enabling array/BIT/Segment Tree indexing. -> [Coordinate Compression](./07-prefix-sums-and-sorting/06-coordinate-compression.md)
- **Cyclic Sort:** In-place $O(n)$ time, $O(1)$ space sorting/hashing pattern when values lie in `[0, n]` or `[1, n]`. -> [Cyclic Sort and Index as Hash](./04-arrays-and-strings/04-cyclic-sort-and-index-as-hash.md)

### D
- **Depth-First Search (DFS):** Graph/tree traversal exploring as deep as possible before backtracking; underpins cycle detection, topological sort, and SCCs. -> [BFS and DFS Patterns](./14-graphs/01-bfs-and-dfs-patterns.md)
- **Difference Array:** Auxiliary array storing `diff[i] = a[i] - a[i-1]` so range additions `[l, r] += v` take $O(1)$ time. -> [Difference Arrays](./07-prefix-sums-and-sorting/01-difference-arrays.md)
- **Digit DP:** Counting or optimizing numbers in `[0, N]` by processing digits from most-significant to least-significant with a `tight` bound flag. -> [Digit DP](./16-dynamic-programming/15-digit-dp.md)
- **Dijkstra's Algorithm:** Greedy single-source shortest path algorithm for non-negative edge weights in $O((V + E) \log V)$ using a `PriorityQueue`. -> [Shortest Paths](./14-graphs/06-shortest-paths.md)
- **Disjoint Set Union (DSU / Union-Find):** Structure maintaining dynamic connected components with path compression and union by rank/size in $O(\alpha(n))$ amortized per op. -> [Union-Find DSU Patterns](./14-graphs/08-union-find-dsu-patterns.md)
- **Divide and Conquer:** Splitting a problem into independent subproblems, solving recursively, and merging results (e.g., Merge Sort, inversion count). -> [Divide and Conquer Patterns](./17-greedy-and-divide-and-conquer/05-divide-and-conquer-patterns.md)
- **Dual-Pivot Quicksort:** Algorithm used by `Arrays.sort()` on primitive arrays (`int[]`, `long[]`); $O(n \log n)$ average, **not stable**. -> [Sorting Algorithms](./07-prefix-sums-and-sorting/02-sorting-algorithms.md)
- **Dutch National Flag (3-Way Partition):** Single-pass $O(n)$ time, $O(1)$ space partitioning into `< pivot`, `== pivot`, and `> pivot` regions. -> [Dutch National Flag](./04-arrays-and-strings/06-dutch-national-flag-and-partitioning.md)
- **Dynamic Programming (DP):** Solving problems with overlapping subproblems and optimal substructure by storing state transitions (top-down or bottom-up). -> [DP Thinking Framework](./16-dynamic-programming/00-dp-thinking-framework.md)

### E
- **Edit Distance (Levenshtein):** Minimum insertions, deletions, and substitutions to transform one string into another in $O(nm)$ DP. -> [Edit Distance and Alignment](./16-dynamic-programming/07-edit-distance-and-alignment.md)
- **Euler Tour:** Flattening a tree into an array via entry/exit DFS timestamps so subtree queries map to contiguous array ranges. -> [Euler Tour and Tree Flattening](./12-trees/11-euler-tour-and-tree-flattening.md)
- **Eulerian Path / Circuit:** Path visiting every edge of a graph exactly once (Hierholzer's algorithm in $O(V + E)$). -> [Eulerian Paths](./14-graphs/12-eulerian-paths.md)
- **Exchange Argument:** Proof technique showing a greedy choice can replace any optimal solution's choice without worsening the objective. -> [Greedy Proofs and Exchange Argument](./17-greedy-and-divide-and-conquer/00-greedy-proofs-and-exchange-argument.md)

### F
- **Fast & Slow Pointers (Tortoise & Hare):** Two pointers moving at speeds 1 and 2 to find list midpoints or detect cycles in $O(1)$ space. -> [Fast and Slow Pointers](./06-two-pointers-and-sliding-window/02-fast-and-slow-pointers.md)
- **Fenwick Tree (Binary Indexed Tree / BIT):** Compact array-based structure supporting point updates and prefix sum queries in $O(\log n)$ using `i & -i`. -> [Fenwick Tree (BIT)](./19-advanced-data-structures/01-fenwick-tree-bit.md)
- **Floyd's Cycle Detection:** Detects a cycle and locates its entry node in $O(n)$ time and $O(1)$ space. -> [Cycle Detection and Floyd](./09-linked-lists/02-cycle-detection-and-floyd.md)
- **Floyd-Warshall Algorithm:** All-pairs shortest paths in $O(V^3)$ dynamic programming over intermediate vertices. -> [Shortest Paths](./14-graphs/06-shortest-paths.md)

### H
- **`HashMap` Treeification:** Since Java 8, `HashMap` buckets with $\ge 8$ entries (and table capacity $\ge 64$) convert from linked lists to Red-Black trees, bounding worst-case lookup to $O(\log n)$. -> [`HashMap` Internals](./02-java-collections/03-map-hashmap-internals.md)
- **Heapify:** Building a binary heap from an unsorted array bottom-up in $O(n)$ time. -> [Heap Fundamentals and Heapify](./11-heaps-and-priority-queues/00-heap-fundamentals-and-heapify.md)
- **Huffman Coding:** Greedy optimal prefix-free binary encoding built bottom-up with a min-heap in $O(n \log n)$. -> [Huffman and Priority Greedy](./17-greedy-and-divide-and-conquer/03-huffman-and-priority-greedy.md)

### I
- **`Integer` Cache:** `Integer.valueOf(int)` caches values in `[-128, 127]`; always use `.equals()` instead of `==` on boxed `Integer` objects. -> [Java Pitfalls in DSA](./01-java-toolbox/07-java-pitfalls-in-dsa.md)
- **Interval Scheduling:** Selecting maximum non-overlapping intervals by sorting by earliest end time. -> [Interval Scheduling](./17-greedy-and-divide-and-conquer/01-interval-scheduling-and-activity-selection.md)

### K
- **Kadane's Algorithm:** $O(n)$ time, $O(1)$ space dynamic programming for maximum-sum contiguous subarray. -> [Kadane and Subarray Problems](./04-arrays-and-strings/03-kadane-and-subarray-problems.md)
- **Kahn's Algorithm:** BFS-based topological sort using vertex in-degrees in $O(V + E)$; naturally detects cycles. -> [Topological Sort](./14-graphs/05-topological-sort.md)
- **KMP (Knuth-Morris-Pratt):** Linear $O(n + m)$ string pattern matching using the Longest Proper Prefix-Suffix (LPS) failure table. -> [KMP and Z-Algorithm](./13-tries-and-string-structures/04-kmp-and-z-algorithm.md)
- **Knapsack (0/1 & Unbounded):** Classic DP maximizing value within capacity when items can be taken at most once (0/1) or infinitely (unbounded). -> [Knapsack 0-1](./16-dynamic-programming/03-knapsack-0-1.md)
- **Kosaraju's / Tarjan's SCC:** $O(V + E)$ algorithms decomposing a directed graph into Strongly Connected Components. -> [Strongly Connected Components](./14-graphs/11-strongly-connected-components.md)
- **Kruskal's Algorithm:** Builds a Minimum Spanning Tree in $O(E \log E)$ by sorting edges and merging components with DSU. -> [Minimum Spanning Tree](./14-graphs/07-minimum-spanning-tree.md)

### L
- **Lazy Deletion:** Workaround for `PriorityQueue` lacking $O(\log n)$ decrease-key/arbitrary-remove: push updated entries or mark deleted keys and skip stale entries on `poll()`. -> [Heap with Lazy Deletion](./11-heaps-and-priority-queues/05-heap-with-lazy-deletion.md)
- **`LinkedHashMap`:** `HashMap` combined with a doubly linked list maintaining insertion or access order; foundation for $O(1)$ LRU caches. -> [`LinkedHashMap` and LRU](./02-java-collections/04-linkedhashmap-and-lru.md)
- **Longest Common Subsequence (LCS):** Classic 2D string DP finding the longest subsequence common to two strings in $O(nm)$. -> [LCS and String DP](./16-dynamic-programming/06-lcs-and-string-dp.md)
- **Longest Increasing Subsequence (LIS):** $O(n^2)$ DP or $O(n \log n)$ patience sorting with binary search on tails. -> [LIS and Patience Sorting](./16-dynamic-programming/08-lis-and-patience-sorting.md)
- **Lowest Common Ancestor (LCA):** Deepest node that is an ancestor of both `u` and `v` in a tree. -> [Lowest Common Ancestor](./12-trees/04-lowest-common-ancestor.md)
- **LRU / LFU Cache:** Eviction caches removing Least Recently Used or Least Frequently Used entries in $O(1)$ amortized time. -> [LRU Cache](./20-design-problems/00-lru-cache.md)

### M
- **Manacher's Algorithm:** Finds all palindromic substrings centered at every index in linear $O(n)$ time. -> [Manacher and Palindromes](./13-tries-and-string-structures/05-manacher-and-palindromes.md)
- **Master Theorem:** Closed-form asymptotic solver for divide-and-conquer recurrences $T(n) = aT(n/b) + f(n)$. -> [Recurrences and Master Theorem](./03-complexity-and-analysis/02-recurrences-and-master-theorem.md)
- **Memoisation:** Top-down caching of recursive subproblem results in a table or map to avoid recomputation. -> [Top-Down vs Bottom-Up](./16-dynamic-programming/18-top-down-vs-bottom-up-and-memoisation-in-java.md)
- **Monotonic Deque:** Double-ended queue maintaining increasing or decreasing elements to answer sliding-window min/max queries in $O(n)$ total time. -> [Monotonic Deque Window Maximum](./06-two-pointers-and-sliding-window/06-monotonic-deque-window-maximum.md)
- **Monotonic Stack:** Stack maintaining sorted order to find next/previous greater or smaller elements in $O(n)$ total time. -> [Monotonic Stack](./10-stacks-and-queues/01-monotonic-stack.md)
- **Mo's Algorithm:** Offline query-reordering technique using $\sqrt{n}$ block sorting to answer static range queries in $O((n + q)\sqrt{n})$. -> [Sqrt Decomposition and Mo](./19-advanced-data-structures/03-sqrt-decomposition-and-mo.md)
- **Multi-Source BFS:** Seeding a BFS queue with all source nodes simultaneously at distance 0 to compute minimum distance to the nearest source. -> [Multi-Source BFS](./14-graphs/03-multi-source-bfs-and-level-bfs.md)

### P
- **Prefix Sum:** Precomputed cumulative sums `pref[i]` enabling $O(1)$ range sum queries on static arrays or 2D grids. -> [Prefix Sums 1D and 2D](./07-prefix-sums-and-sorting/00-prefix-sums-1d-and-2d.md)
- **Prim's Algorithm:** Grows a Minimum Spanning Tree from a starting vertex using a min-heap in $O(E \log V)$. -> [Minimum Spanning Tree](./14-graphs/07-minimum-spanning-tree.md)
- **`PriorityQueue`:** Unbounded binary min-heap in Java; `offer`/`poll` are $O(\log n)$, `peek` is $O(1)$, `remove(Object)` and `contains(Object)` are $O(n)$. -> [`PriorityQueue` Internals](./02-java-collections/08-priorityqueue-internals-and-comparators.md)

### Q
- **Quickselect:** Randomized/Lomuto partitioning finding the $k$-th smallest element in $O(n)$ expected time. -> [Quickselect and Kth Element](./07-prefix-sums-and-sorting/05-quickselect-and-kth-element.md)

### R
- **Rabin-Karp (Rolling Hash):** String matching using polynomial rolling hashes updated in $O(1)$ per slide. -> [Rolling Hash and Rabin-Karp](./05-hashing/05-rolling-hash-and-rabin-karp.md)
- **Red-Black Tree:** Self-balancing BST backing Java's `TreeMap`, `TreeSet`, and treeified `HashMap` buckets; guarantees $O(\log n)$ height. -> [Balanced Trees (AVL & Red-Black)](./12-trees/08-balanced-trees-avl-and-red-black-concepts.md)
- **Reservoir Sampling:** Selecting $k$ uniformly random samples from an unknown-length stream in $O(n)$ time and $O(k)$ space. -> [Randomisation and Reservoir Sampling](./18-bit-manipulation-and-math/10-randomisation-and-reservoir-sampling.md)

### S
- **Segment Tree:** Binary tree over an array supporting $O(\log n)$ range queries and point/lazy range updates. -> [Segment Tree](./19-advanced-data-structures/00-segment-tree.md)
- **`SequencedCollection` `(Java 21+)`:** Interface introduced in Java 21 adding `getFirst()`, `getLast()`, and `reversed()` across `List`, `Deque`, and `LinkedHashSet`. -> [Choosing the Right Collection](./02-java-collections/16-choosing-the-right-collection.md)
- **Sieve of Eratosthenes:** Finding all primes up to $n$ in $O(n \log \log n)$ time. -> [Sieve and Prime Factorisation](./18-bit-manipulation-and-math/05-sieve-and-prime-factorisation.md)
- **Sliding Window:** Maintaining a contiguous `[left, right]` subarray/substring invariant in $O(n)$ time. -> [Variable-Size Window](./06-two-pointers-and-sliding-window/04-variable-size-window.md)
- **Sparse Table:** Static $O(n \log n)$ precomputation answering idempotent range queries (RMQ, GCD) in $O(1)$ time. -> [Sparse Table and RMQ](./19-advanced-data-structures/02-sparse-table-and-rmq.md)
- **Sweep Line:** Processing sorted interval/geometric events from left to right while maintaining active state. -> [Sweep Line](./04-arrays-and-strings/08-sweep-line.md)

### T
- **TimSort:** Stable adaptive merge sort used by `Arrays.sort(Object[])` and `Collections.sort(List<T>)`; $O(n \log n)$ worst, $O(n)$ on nearly sorted input. -> [Sorting Algorithms](./07-prefix-sums-and-sorting/02-sorting-algorithms.md)
- **Topological Sort:** Linear ordering of a Directed Acyclic Graph (DAG) where every edge `u -> v` has `u` before `v`. -> [Topological Sort](./14-graphs/05-topological-sort.md)
- **`TreeMap` / `TreeSet`:** Red-Black tree `NavigableMap` / `NavigableSet` providing $O(\log n)$ `floorKey`, `ceilingKey`, `lowerKey`, `higherKey`. -> [`TreeMap` and Navigable Operations](./02-java-collections/05-treemap-and-navigable-operations.md)
- **Trie (Prefix Tree):** Tree storing strings character-by-character along edges for $O(L)$ prefix and word lookups. -> [Trie Implementation and Variations](./13-tries-and-string-structures/00-trie-implementation-and-variations.md)
- **Two Heaps:** Pairing a max-heap (lower half) and min-heap (upper half) to maintain a running median in $O(\log n)$ per insertion. -> [Two Heaps and Running Median](./11-heaps-and-priority-queues/03-two-heaps-and-running-median.md)
- **Two Pointers:** Coordinating two indices across sorted arrays, partitions, or linked lists to reduce $O(n^2)$ scans to $O(n)$. -> [Opposite-Direction Two Pointers](./06-two-pointers-and-sliding-window/00-opposite-direction-two-pointers.md)

### Z
- **Z-Algorithm:** Linear $O(n)$ string algorithm computing for each index `i` the longest substring starting at `i` that matches a prefix of `s`. -> [KMP and Z-Algorithm](./13-tries-and-string-structures/04-kmp-and-z-algorithm.md)

---

**Navigation:** [Track README](./README.md) | [Full Index](./INDEX.md) | [Study Roadmaps](./ROADMAP.md)
