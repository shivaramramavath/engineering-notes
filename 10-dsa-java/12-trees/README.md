# Module 12: Trees

> Master hierarchical data structures in Java: recursive, iterative, and Morris traversals, level-order BFS, DFS path patterns, tree reconstruction and codecs, Lowest Common Ancestor, Binary Search Trees, Tree DP, balanced tree invariants, binary lifting, N-ary trees, and Euler tour flattening.

| Attribute | Value |
| :--- | :--- |
| **Module** | `12-trees` |
| **Level** | Beginner to Advanced |
| **Prerequisites** | [Module 09: Linked Lists](../09-linked-lists/README.md), [Module 10: Recursion & Backtracking](../15-recursion-and-backtracking/README.md), [Module 11: Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md) |
| **Notes** | 12 core notes (`00`–`11`) + 60 verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Part 1 (`00`–`05`) Complete; Part 2 (`06`–`11`) Indexed |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [Binary Tree Traversals](./00-binary-tree-traversals.md) | Recursive DFS, explicit `ArrayDeque` iterative preorder/inorder/postorder, $O(1)$-space Morris threading | P1–P5 (Easy -> Hard) |
| `01` | [Level-Order & BFS on Trees](./01-level-order-and-bfs-on-trees.md) | `ArrayDeque` queue BFS, level-size batching, zigzag deque, right-side view, indexed width, vertical coordinates | P1–P5 (Easy -> Hard) |
| `02` | [DFS Path Problems](./02-dfs-path-problems.md) | Top-down accumulation, backtracking path collection, prefix-sum `HashMap` on trees, postorder max-gain DP | P1–P5 (Easy -> Hard) |
| `03` | [Tree Construction & Serialisation](./03-tree-construction-and-serialisation.md) | Balanced BST from sorted array, Pre/Post + Inorder with `HashMap`, BST preorder bounds, lossless codecs | P1–P5 (Easy -> Hard) |
| `04` | [Lowest Common Ancestor](./04-lowest-common-ancestor.md) | BST property split, postorder binary tree LCA, $O(1)$-space parent-pointer intersection, optional targets, deepest leaves | P1–P5 (Easy -> Hard) |
| `05` | [BST Operations & Validation](./05-bst-operations-and-validation.md) | Iterative search/insert, `long`-bounded strict validation, $O(H)$ successor, 2-child deletion, Morris swapped-pair recovery | P1–P5 (Easy -> Hard) |
| `06` | [BST Iterators & Augmentation](./06-bst-iterators-and-augmentation.md) | Controlled-stack BST iterator, two-pointer BST sum, order-statistic augmentation ($K$-th smallest/rank) | P1–P5 (Easy -> Hard) |
| `07` | [Tree Diameter & Tree DP](./07-tree-diameter-and-tree-dp.md) | Subtree height/diameter, rerooting DP (all-roots distances), House Robber on trees, vertex cover / cameras | P1–P5 (Easy -> Hard) |
| `08` | [Balanced Trees: AVL & Red-Black Concepts](./08-balanced-trees-avl-and-red-black-concepts.md) | Balance factor, LL/RR/LR/RL rotations, Red-Black invariants, Java `TreeMap`/`TreeSet` internals | P1–P5 (Easy -> Hard) |
| `09` | [Binary Lifting & Tree Ancestors](./09-binary-lifting-and-tree-ancestors.md) | $2^k$-jump table `up[k][v]`, $O(\log N)$ $K$-th ancestor & LCA, path aggregates on weighted trees | P1–P5 (Easy -> Hard) |
| `10` | [N-ary Trees](./10-n-ary-trees.md) | Multi-child `Node` representation, N-ary traversals, level-order, depth, serialisation, forest encodings | P1–P5 (Easy -> Hard) |
| `11` | [Euler Tour & Tree Flattening](./11-euler-tour-and-tree-flattening.md) | Entry/exit timestamps `tin[u]`/`tout[u]`, ancestor check in $O(1)$, subtree queries via Fenwick/Segment Tree | P1–P5 (Easy -> Hard) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Visit nodes in pre/in/postorder without recursion or in $O(1)$ space | `ArrayDeque` stack / Morris threading | [`00`](./00-binary-tree-traversals.md) |
| Level-by-level grouping, minimum depth, zigzag, right view, column order | `ArrayDeque` BFS with level-size loop | [`01`](./01-level-order-and-bfs-on-trees.md) |
| Root-to-leaf paths, downward prefix sum count, any-to-any max path sum | Top-down DFS / Prefix `HashMap` / Postorder DP | [`02`](./02-dfs-path-problems.md) |
| Rebuild tree from two traversals or encode/decode tree to `String` | Index `HashMap` divide-and-conquer / Preorder codec | [`03`](./03-tree-construction-and-serialisation.md) |
| Nearest common ancestor of two nodes (BST, general, parent pointers, deepest) | Split check / Postorder bubble-up / Two-pointer | [`04`](./04-lowest-common-ancestor.md) |
| Validate BST, insert/delete node, find successor/predecessor, fix swapped nodes | `long` range bounds / Inorder successor / Morris | [`05`](./05-bst-operations-and-validation.md) |
| Pause/resume inorder scan or maintain dynamic rank/order statistics | Controlled `ArrayDeque` iterator / Subtree sizes | [`06`](./06-bst-iterators-and-augmentation.md) |
| Longest path, subtree independent set, or answer for every root | Postorder Tree DP / Rerooting DP | [`07`](./07-tree-diameter-and-tree-dp.md) |
| Guaranteed $O(\log N)$ height under dynamic inserts/deletes | AVL rotations / Red-Black `TreeMap` | [`08`](./08-balanced-trees-avl-and-red-black-concepts.md) |
| Many $K$-th ancestor or LCA queries on a static tree ($Q \le 10^5$) | Binary lifting `up[k][v]` | [`09`](./09-binary-lifting-and-tree-ancestors.md) |
| Variable branching factor ($k$ children per node) | `List<Node>` DFS/BFS & delimiter codecs | [`10`](./10-n-ary-trees.md) |
| Subtree sum/max updates & queries or $O(1)$ ancestor checks | Euler tour `tin`/`tout` flattening | [`11`](./11-euler-tour-and-tree-flattening.md) |

---

## Practice Problems Index (Part 1: `00`–`05`)

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| 00.1 | Preorder Traversal Without Recursion | `Easy` | Iterative Preorder | [`00`](./00-binary-tree-traversals.md#problem-1-preorder-traversal-without-recursion-easy--pattern-iterative-preorder) |
| 00.2 | Inorder Traversal with Explicit Stack | `Easy` | Iterative Inorder | [`00`](./00-binary-tree-traversals.md#problem-2-inorder-traversal-with-explicit-stack-easy--pattern-iterative-inorder) |
| 00.3 | Single-Pass Iterative Postorder Traversal | `Medium` | Iterative Postorder | [`00`](./00-binary-tree-traversals.md#problem-3-single-pass-iterative-postorder-traversal-medium--pattern-iterative-postorder) |
| 00.4 | $O(1)$-Space Inorder Traversal (Morris Threading) | `Medium` | Morris Inorder | [`00`](./00-binary-tree-traversals.md#problem-4-o1-space-inorder-traversal-morris-threading-medium--pattern-morris-inorder) |
| 00.5 | In-Place Right-Skewed Tree Flattening | `Hard` | Morris Preorder Rewiring | [`00`](./00-binary-tree-traversals.md#problem-5-in-place-right-skewed-tree-flattening-in-o1-extra-space-hard--pattern-morris-preorder-rewiring) |
| 01.1 | Level-by-Level Node Grouping | `Easy` | Level-Order BFS | [`01`](./01-level-order-and-bfs-on-trees.md#problem-1-level-by-level-node-grouping-easy--pattern-level-order-bfs) |
| 01.2 | Alternating Direction Level Traversal | `Medium` | Zigzag Level-Order | [`01`](./01-level-order-and-bfs-on-trees.md#problem-2-alternating-direction-level-traversal-medium--pattern-zigzag-level-order) |
| 01.3 | Rightmost Visible Nodes Per Level | `Medium` | Right-Side Projection | [`01`](./01-level-order-and-bfs-on-trees.md#problem-3-rightmost-visible-nodes-per-level-medium--pattern-right-side-projection) |
| 01.4 | Maximum Level Width with Null Gaps | `Medium` | Indexed Level-Order Width | [`01`](./01-level-order-and-bfs-on-trees.md#problem-4-maximum-level-width-with-null-gaps-medium--pattern-indexed-level-order-width) |
| 01.5 | Vertical Column Order Traversal | `Hard` | Coordinate-Sorted BFS | [`01`](./01-level-order-and-bfs-on-trees.md#problem-5-vertical-column-order-traversal-hard--pattern-coordinate-sorted-bfs) |
| 02.1 | Root-to-Leaf Target Sum Existence | `Easy` | Top-Down Path Sum | [`02`](./02-dfs-path-problems.md#problem-1-root-to-leaf-target-sum-existence-easy--pattern-top-down-path-sum) |
| 02.2 | All Root-to-Leaf Paths Matching Target Sum | `Medium` | Backtracking Path Collection | [`02`](./02-dfs-path-problems.md#problem-2-all-root-to-leaf-paths-matching-target-sum-medium--pattern-backtracking-path-collection) |
| 02.3 | Sum of Root-to-Leaf Base-10 Numbers | `Medium` | Digit-Accumulation DFS | [`02`](./02-dfs-path-problems.md#problem-3-sum-of-root-to-leaf-base-10-numbers-medium--pattern-digit-accumulation-dfs) |
| 02.4 | Count Downward Paths with Target Sum | `Medium` | Prefix-Sum `HashMap` on Tree | [`02`](./02-dfs-path-problems.md#problem-4-count-downward-paths-with-target-sum-medium--pattern-prefix-sum-hashmap-on-tree) |
| 02.5 | Maximum Path Sum Between Any Two Nodes | `Hard` | Postorder Max-Gain DFS | [`02`](./02-dfs-path-problems.md#problem-5-maximum-path-sum-between-any-two-nodes-hard--pattern-postorder-max-gain-dfs) |
| 03.1 | Height-Balanced BST from Sorted Array | `Easy` | Divide-and-Conquer Midpoint | [`03`](./03-tree-construction-and-serialisation.md#problem-1-height-balanced-bst-from-sorted-array-easy--pattern-sorted-array-to-balanced-bst) |
| 03.2 | Reconstruct Binary Tree from Preorder & Inorder | `Medium` | Preorder + Inorder `HashMap` | [`03`](./03-tree-construction-and-serialisation.md#problem-2-reconstruct-binary-tree-from-preorder--inorder-medium--pattern-preorder--inorder) |
| 03.3 | Reconstruct Binary Tree from Postorder & Inorder | `Medium` | Postorder + Inorder `HashMap` | [`03`](./03-tree-construction-and-serialisation.md#problem-3-reconstruct-binary-tree-from-postorder--inorder-medium--pattern-postorder--inorder) |
| 03.4 | Reconstruct BST from Preorder Only | `Medium` | BST Preorder Upper Bound | [`03`](./03-tree-construction-and-serialisation.md#problem-4-reconstruct-bst-from-preorder-only-medium--pattern-bst-preorder-bound) |
| 03.5 | Lossless Binary Tree Serialisation & Deserialisation | `Hard` | Preorder Null-Marker Codec | [`03`](./03-tree-construction-and-serialisation.md#problem-5-lossless-binary-tree-serialisation--deserialisation-hard--pattern-preorder-codec) |
| 04.1 | LCA in a Binary Search Tree | `Easy` | BST Split Property | [`04`](./04-lowest-common-ancestor.md#problem-1-lca-in-a-binary-search-tree-easy--pattern-bst-property-lca) |
| 04.2 | LCA in a General Binary Tree | `Medium` | Postorder Binary Tree LCA | [`04`](./04-lowest-common-ancestor.md#problem-2-lca-in-a-general-binary-tree-medium--pattern-postorder-binary-tree-lca) |
| 04.3 | LCA with Parent Pointers ($O(1)$ Space) | `Medium` | Two-Pointer Intersection | [`04`](./04-lowest-common-ancestor.md#problem-3-lca-with-parent-pointers-o1-space-medium--pattern-parent-pointer-two-pointer) |
| 04.4 | LCA When Targets May Be Absent | `Medium` | Full-Traversal Flagged LCA | [`04`](./04-lowest-common-ancestor.md#problem-4-lca-when-targets-may-be-absent-medium--pattern-optional-existence-lca) |
| 04.5 | LCA of All Deepest Leaves | `Hard` | Postorder Subtree-Depth LCA | [`04`](./04-lowest-common-ancestor.md#problem-5-lca-of-all-deepest-leaves-hard--pattern-postorder-subtree-depth-lca) |
| 05.1 | Iterative Search & Insertion in a BST | `Easy` | Iterative BST Insert | [`05`](./05-bst-operations-and-validation.md#problem-1-iterative-search--insertion-in-a-bst-easy--pattern-bst-search--insert) |
| 05.2 | Validate Strict Binary Search Tree | `Medium` | `long` Range-Bound DFS | [`05`](./05-bst-operations-and-validation.md#problem-2-validate-strict-binary-search-tree-medium--pattern-range-bound-validation) |
| 05.3 | Inorder Successor in a BST | `Medium` | $O(H)$ Candidate Tracking | [`05`](./05-bst-operations-and-validation.md#problem-3-inorder-successor-in-a-bst-o1-space-medium--pattern-inorder-successor) |
| 05.4 | Delete a Node from a BST | `Medium` | Successor Replacement | [`05`](./05-bst-operations-and-validation.md#problem-4-delete-a-node-from-a-bst-medium--pattern-bst-node-deletion) |
| 05.5 | Recover BST with Two Swapped Nodes | `Hard` | Morris Inorder Inversion | [`05`](./05-bst-operations-and-validation.md#problem-5-recover-bst-with-two-swapped-nodes-hard--pattern-swapped-pair-inorder-recovery) |

---

**Navigation:** [<- Previous Module](../11-heaps-and-priority-queues/README.md) | [00: Binary Tree Traversals ->](./00-binary-tree-traversals.md) | [Next Module ->](../14-graphs/README.md)
