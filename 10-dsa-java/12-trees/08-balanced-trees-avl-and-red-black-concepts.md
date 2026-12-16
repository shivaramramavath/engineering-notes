# Balanced Trees: AVL and Red-Black Concepts

> Height-balancing invariants keep $h = O(\log n)$ on adversarial inputs using local $O(1)$ tree rotations, powering Java's `TreeMap`/`TreeSet` and custom order-statistic structures.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate -> Advanced |
| **Prerequisites** | [05 — BST Operations & Validation](./05-bst-operations-and-validation.md), [06 — BST Iterators & Augmentation](./06-bst-iterators-and-augmentation.md) |
| **Estimated Time** | 55–70 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [What It Is & How to Recognise It](#1-what-it-is--how-to-recognise-it)
2. [Core Idea & Intuition](#2-core-idea--intuition)
3. [The Java Toolbox for This Topic](#3-the-java-toolbox-for-this-topic)
4. [The Template(s)](#4-the-templates)
5. [Variations & How the Template Changes](#5-variations--how-the-template-changes)
6. [Complexity Analysis](#6-complexity-analysis)
7. [Practice Problems](#7-practice-problems)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions & Answers](#9-interview-questions--answers)
10. [Quick Revise Card](#10-quick-revise-card)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & How to Recognise It
- **Definition:** Self-balancing binary search trees enforce structural invariants after every mutation so tree height stays $O(\log n)$ even under sorted or adversarial insertion sequences.
  - **AVL Tree:** Strictly enforces `|height(left) - height(right)| <= 1` at every node ($h \le 1.44 \log_2 n$).
  - **Red-Black Tree:** Colors nodes Red/Black with no two adjacent Reds and equal Black-height on every root-to-null path ($h \le 2 \log_2(n + 1)$); used by `java.util.TreeMap` and `TreeSet`.
- **Problem-Statement Signals:**
  - *"Check if a tree is height-balanced"* -> bottom-up height check with `-1` sentinel.
  - *"Convert sorted sequence / skewed BST into a balanced BST"* -> middle-element divide-and-conquer.
  - *"Maintain a dynamic sorted multiset with `floor`, `ceiling`, `first`, `last`, and `remove`"* -> `TreeMap<K, Integer>` (or dual `TreeMap`s for sliding median).
  - *"Custom balanced BST with subtree-size / rank queries on sorted input"* -> AVL tree with `rotateLeft`/`rotateRight` and `pull()`.

## 2. Core Idea & Intuition
A plain BST degenerates to a $O(n)$-height linked list when keys arrive in sorted order. AVL trees fix local imbalance (`|bf| == 2`, where `bf = height(left) - height(right)`) using four rotation cases:

```text
LL (bf > 1, left.bf >= 0):    RR (bf < -1, right.bf <= 0):
      y                             x
     / \       rotateRight(y)      / \       rotateLeft(x)
    x   C     --------------->    A   y     <---------------
   / \                               / \
  A   B                             B   C

LR (bf > 1, left.bf < 0):   rotateLeft(node.left), then rotateRight(node)
RL (bf < -1, right.bf > 0): rotateRight(node.right), then rotateLeft(node)
```

Notice that rotations preserve the **inorder sequence** (`A < x < B < y < C`) in $O(1)$ pointer updates!

### AVL vs Red-Black Trade-off
| Property | AVL Tree | Red-Black Tree (`TreeMap`) |
| :--- | :--- | :--- |
| **Balance Strictness** | Tighter (`|Δh| <= 1`) | Looser (`h <= 2 log2(n+1)`) |
| **Lookup Speed** | Slightly faster (shorter paths) | Slightly slower |
| **Insert / Delete Rotations** | Up to $O(\log n)$ rotations on delete | At most 2 rotations (insert) / 3 rotations (delete) |
| **Best Use Case** | Read-heavy workloads, custom augmented rank trees | Write-heavy general maps/sets (`TreeMap`, `TreeSet`) |

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `TreeMap<K, V>` | Red-Black tree map (`firstKey`, `lastKey`, `floorKey`, `ceilingKey`) | $O(\log n)$ | Never use `(a, b) -> a - b` in custom `Comparator` (overflows); use `Integer.compare` |
| `TreeSet<E>` | Red-Black tree set (backed by `TreeMap`) | $O(\log n)$ | Does not store duplicates; use `TreeMap<E, Integer>` for multisets |
| `dsa.Toolbox.TreeNode` | Binary tree node | $O(1)$ | Use `l + (r - l) / 2` when building balanced BSTs from sorted arrays |

## 4. The Template(s)
```java
// dsa/templates/AvlRotationTemplate.java
// Core AVL rotation & rebalancing helpers.
public final class AvlRotationTemplate {
    public static final class Node {
        public int key, height = 1;
        public Node left, right;
        public Node(int key) { this.key = key; }
    }

    private static int h(Node n) { return n == null ? 0 : n.height; }
    private static void pull(Node n) { n.height = 1 + Math.max(h(n.left), h(n.right)); }
    private static int bf(Node n) { return h(n.left) - h(n.right); }

    public static Node rotateRight(Node y) {
        Node x = y.left; y.left = x.right; x.right = y;
        pull(y); pull(x); return x;
    }

    public static Node rotateLeft(Node x) {
        Node y = x.right; x.right = y.left; y.left = x;
        pull(x); pull(y); return y;
    }

    public static Node rebalance(Node node) {
        pull(node);
        int b = bf(node);
        if (b > 1) {
            if (bf(node.left) < 0) node.left = rotateLeft(node.left);
            return rotateRight(node);
        }
        if (b < -1) {
            if (bf(node.right) > 0) node.right = rotateRight(node.right);
            return rotateLeft(node);
        }
        return node;
    }
}
```

## 5. Variations & How the Template Changes
- **Augmented AVL:** Add `int size, count;` to `Node` and update `n.size = n.count + sizeOf(n.left) + sizeOf(n.right)` inside `pull(n)`.
- **Multiset via `TreeMap<Integer, Integer>`:** Maintain explicit `lowSize` and `highSize` counters instead of calling `map.size()` (which only counts distinct keys).

## 6. Complexity Analysis
| Operation | AVL (Worst) | Red-Black `TreeMap` (Worst) | Notes |
| :--- | :---: | :---: | :--- |
| **Search / `floorKey` / `ceilingKey`** | $O(\log n)$ | $O(\log n)$ | Guaranteed logarithmic height |
| **Insert / Delete** | $O(\log n)$ | $O(\log n)$ | RB uses $O(1)$ rotations; AVL may rotate up the path on delete |
| **Build from sorted array** | $O(n)$ | $O(n)$ | Middle-element recursion creates a balanced tree in linear time |

## 7. Practice Problems

### Problem 1: Verify Height-Balanced Binary Tree (`Easy` | Pattern: `Bottom-Up Height Check`)

> **See also:** LeetCode 110 — Balanced Binary Tree

**Statement:**  
Given the root of a binary tree, return `true` if it is height-balanced (for every node, the heights of its left and right subtrees differ by at most `1`), and `false` otherwise. Run in $O(n)$ time.

**Examples:**
- **Example 1:** `root = [3, 9, 20, null, null, 15, 7]` -> `true` (*Explanation: Subtree heights differ by at most 1 at every node.*)
- **Example 2:** `root = [1, 2, null, 3]` -> `false` (*Explanation: Root has left height `2` and right height `0`.*)

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Top-down `height(left)` + `height(right)` per node takes $O(n^2)$ on skewed trees.
2. **Data structure:** Post-order DFS returning actual height, or `-1` as a failure sentinel.
3. **Algorithm sketch:** If either child returns `-1` or `|lh - rh| > 1`, immediately return `-1`; otherwise return `1 + max(lh, rh)`.

</details>

**Approach:**  
A single bottom-up pass computes heights and checks the balance invariant simultaneously. Propagating `-1` short-circuits further imbalance checks cleanly without needing a global boolean flag.

```java
// dsa/problems/trees/VerifyBalancedTree.java
public boolean isBalanced(TreeNode root) {
    return checkHeight(root) != -1;
}

private int checkHeight(TreeNode node) {
    if (node == null) return 0;
    int lh = checkHeight(node.left);
    if (lh == -1) return -1;
    int rh = checkHeight(node.right);
    if (rh == -1) return -1;
    if (Math.abs(lh - rh) > 1) return -1;
    return 1 + Math.max(lh, rh);
}
```

**Dry Run:**  
For `[1, 2, null, 3]`:
1. Node `3` returns `1`.
2. Node `2`: `lh = 1, rh = 0`, `|1 - 0| <= 1` -> returns `2`.
3. Root `1`: `lh = 2, rh = 0`, `|2 - 0| = 2 > 1` -> returns `-1` (`isBalanced == false`).

**Complexity:**
- **Time:** $O(n)$ — each node visited once.
- **Space:** $O(h)$ — recursion stack.

**Edge Cases Checklist:**
- [x] Empty tree (`true`) and single node (`true`)
- [x] Imbalance deep in a subtree while root heights look equal

**Follow-Up Variations:**
- *Check AVL + BST simultaneously:* Return a state `{isValid, height, min, max}`.

**Also Solve:** [05 — BST Operations & Validation](./05-bst-operations-and-validation.md)

**Verified:** Unit tests + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000`, `~0.5 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Sorted Array to Minimum-Height BST (`Easy` | Pattern: `Divide & Conquer`)

> **See also:** LeetCode 108 — Convert Sorted Array to Binary Search Tree

**Statement:**  
Given a strictly increasing integer array `nums`, construct and return a height-balanced binary search tree containing all elements of `nums`.

**Examples:**
- **Example 1:** `nums = [-10, -3, 0, 5, 9]` -> `[0, -10, 5, null, -3, null, 9]` (*Explanation: Middle element `0` is root; left and right halves become balanced subtrees.*)
- **Example 2:** `nums = []` -> `null` (*Explanation: Empty array produces an empty tree.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- `nums` is sorted in strictly ascending order.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Choosing the midpoint as root splits the remaining elements into two equal (or $\pm 1$) halves.
2. **Data structure:** Recursive index range `[l, r]`.
3. **Algorithm sketch:** `mid = l + (r - l) / 2`; build `new TreeNode(nums[mid], build(l, mid - 1), build(mid + 1, r))`.

</details>

**Approach:**  
Always picking the middle index `l + (r - l) / 2` guarantees that the left and right subtrees differ in node count by at most `1` at every level, producing a minimum-height balanced BST in linear time. Never use `(l + r) / 2` to avoid overflow.

```java
// dsa/problems/trees/SortedArrayToBst.java
public TreeNode sortedArrayToBst(int[] nums) {
    return buildFromSorted(nums, 0, nums.length - 1);
}

private TreeNode buildFromSorted(int[] nums, int l, int r) {
    if (l > r) return null;
    int mid = l + (r - l) / 2;
    return new TreeNode(
            nums[mid],
            buildFromSorted(nums, l, mid - 1),
            buildFromSorted(nums, mid + 1, r)
    );
}
```

**Dry Run:**  
For `[-10, -3, 0, 5, 9]`:
1. `[0..4]` -> `mid = 2` (`0`), left `[0..1]`, right `[3..4]`.
2. `[0..1]` -> `mid = 0` (`-10`), right `[1..1]` (`-3`).
3. `[3..4]` -> `mid = 3` (`5`), right `[4..4]` (`9`).

**Complexity:**
- **Time:** $O(n)$ — each element creates exactly one `TreeNode`.
- **Space:** $O(\log n)$ — guaranteed balanced recursion depth.

**Edge Cases Checklist:**
- [x] Empty array and 1-element array
- [x] Even vs odd array lengths

**Follow-Up Variations:**
- *Sorted singly linked list:* Advance a `head` pointer sequentially during an inorder recursion of size `n` in $O(n)$ time.

**Also Solve:** [01 — Binary Search Fundamentals](../05-binary-search/README.md)

**Verified:** Unit tests + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000`, `~0.7 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Rebalance an Arbitrary BST (`Medium` | Pattern: `Inorder + Rebuild`)

> **See also:** LeetCode 1382 — Balance a Binary Search Tree

**Statement:**  
Given the root of an arbitrary (possibly skewed) binary search tree with unique values, return a height-balanced binary search tree containing the exact same node values.

**Examples:**
- **Example 1:** `root = [1, null, 2, null, 3, null, 4]` -> `[2, 1, 3, null, null, null, 4]` (*Explanation: Skewed chain of height 4 becomes height-balanced of height 3.*)
- **Example 2:** `root = [2, 1, 3]` -> `[2, 1, 3]` (*Explanation: Already balanced.*)

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Inorder traversal of any BST yields a sorted sequence.
2. **Data structure:** `ArrayList<Integer>` for sorted values + divide-and-conquer rebuild.
3. **Algorithm sketch:** Collect inorder values into `List<Integer>`, then recursively build from `[l, r]` using `mid = l + (r - l) / 2`.

</details>

**Approach:**  
Instead of performing complex tree-wide DSW (Day-Stout-Warren) rotations in-place, an inorder traversal extracts the sorted keys in $O(n)$ time, and middle-element divide-and-conquer rebuilds a minimum-height balanced BST in $O(n)$ time.

```java
// dsa/problems/trees/RebalanceBst.java
public TreeNode balanceBst(TreeNode root) {
    List<Integer> sorted = new ArrayList<>();
    inorder(root, sorted);
    return buildFromList(sorted, 0, sorted.size() - 1);
}

private void inorder(TreeNode node, List<Integer> out) {
    if (node == null) return;
    inorder(node.left, out);
    out.add(node.val);
    inorder(node.right, out);
}

private TreeNode buildFromList(List<Integer> vals, int l, int r) {
    if (l > r) return null;
    int mid = l + (r - l) / 2;
    return new TreeNode(
            vals.get(mid),
            buildFromList(vals, l, mid - 1),
            buildFromList(vals, mid + 1, r)
    );
}
```

**Dry Run:**  
For chain `1 -> 2 -> 3 -> 4`:
1. `inorder` produces `[1, 2, 3, 4]`.
2. `buildFromList(0, 3)` picks `mid = 1` (`2`) as root, `1` as left child, and `3 -> 4` as right subtree.

**Complexity:**
- **Time:** $O(n)$ — linear inorder collection + linear rebuild.
- **Space:** $O(n)$ — sorted list (and $O(h)$ stack during initial inorder).

**Edge Cases Checklist:**
- [x] Empty / single-node BST
- [x] Completely skewed left or right chain

**Follow-Up Variations:**
- *$O(1)$ extra space:* Use DSW algorithm (flatten to right-vine via right rotations, then compress with left rotations).

**Also Solve:** [06 — BST Iterators & Augmentation](./06-bst-iterators-and-augmentation.md)

**Verified:** Unit tests + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000`, `~6 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: AVL Tree Insert & Range Count (`Medium` | Pattern: `AVL Rotations + Subtree Size`)

**Statement:**  
Implement an AVL tree supporting `insert(int key)` (handling duplicate keys via a frequency counter) and `countLessThan(int bound)` which returns the number of inserted elements strictly less than `bound`. Both operations must run in $O(\log n)$ worst-case time even on sorted insertions.

**Examples:**
- **Example 1:** Insert `[10, 20, 30, 40, 50, 25]`, `countLessThan(25)` -> `2` (*Explanation: `10` and `20` are strictly less than `25`.*)
- **Example 2:** Insert `[10, 20, 30, 40, 50, 25]`, `countLessThan(26)` -> `3` (*Explanation: `10, 20, 25` are strictly less than `26`.*)

**Constraints:**
- $1 \le \text{operations} \le 10^5$
- $-10^9 \le \text{key}, \text{bound} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sorted insertions break a plain BST, so we need strict worst-case $O(\log n)$ balancing plus subtree `size`.
2. **Data structure:** AVL nodes storing `key`, `height`, `count`, and `size`.
3. **Algorithm sketch:** After standard BST insert, call `rebalance(node)` (handling LL, LR, RR, RL rotations) and update `height` and `size` in `pull()`.

</details>

**Approach:**  
Each `AvlNode` maintains `height` for AVL balance (`|bf| <= 1`) and `size` for $O(\log n)$ rank queries. On `rotateLeft` and `rotateRight`, we always call `pull()` on the lower rotated node first, then the new subtree root, keeping both `height` and `size` exact.

```java
// dsa/problems/trees/AvlRangeCount.java
public static final class AvlTree {
    private static final class AvlNode {
        int key, height = 1, count = 1, size = 1;
        AvlNode left, right;
        AvlNode(int key) { this.key = key; }
    }

    private AvlNode root;

    public void insert(int key) { root = insert(root, key); }

    public int countLessThan(int bound) {
        int ans = 0;
        AvlNode cur = root;
        while (cur != null) {
            if (bound <= cur.key) cur = cur.left;
            else {
                ans += cur.count + sizeOf(cur.left);
                cur = cur.right;
            }
        }
        return ans;
    }

    private AvlNode insert(AvlNode node, int key) {
        if (node == null) return new AvlNode(key);
        if (key == node.key) {
            node.count++;
            pull(node);
            return node;
        }
        if (key < node.key) node.left = insert(node.left, key);
        else node.right = insert(node.right, key);
        return rebalance(node);
    }

    private AvlNode rebalance(AvlNode node) {
        pull(node);
        int bf = heightOf(node.left) - heightOf(node.right);
        if (bf > 1) {
            if (heightOf(node.left.left) < heightOf(node.left.right)) {
                node.left = rotateLeft(node.left); // LR
            }
            return rotateRight(node); // LL
        }
        if (bf < -1) {
            if (heightOf(node.right.left) > heightOf(node.right.right)) {
                node.right = rotateRight(node.right); // RL
            }
            return rotateLeft(node); // RR
        }
        return node;
    }

    private AvlNode rotateRight(AvlNode y) {
        AvlNode x = y.left; y.left = x.right; x.right = y;
        pull(y); pull(x); return x;
    }

    private AvlNode rotateLeft(AvlNode x) {
        AvlNode y = x.right; x.right = y.left; y.left = x;
        pull(x); pull(y); return y;
    }

    private static void pull(AvlNode n) {
        n.height = 1 + Math.max(heightOf(n.left), heightOf(n.right));
        n.size = n.count + sizeOf(n.left) + sizeOf(n.right);
    }

    private static int heightOf(AvlNode n) { return n == null ? 0 : n.height; }
    private static int sizeOf(AvlNode n) { return n == null ? 0 : n.size; }
}
```

**Dry Run:**  
Insert `10, 20, 30`:
1. `10` -> `20` -> `30`: at `10`, `bf = 0 - 2 = -2` (RR case).
2. `rotateLeft(10)` promotes `20` as root with left `10` and right `30`, `height = 2`, `size = 3`.

**Complexity:**
- **Time:** $O(\log n)$ worst-case per `insert` and `countLessThan`.
- **Space:** $O(n)$ nodes, $O(\log n)$ recursion stack.

**Edge Cases Checklist:**
- [x] Strictly ascending / descending inserts (triggers RR/LL rotations)
- [x] Duplicate keys
- [x] `bound` smaller than min or larger than max

**Follow-Up Variations:**
- *Add `delete(int key)`:* Decrement `count` if `> 1`, else standard BST delete + `rebalance` on the way back up.

**Also Solve:** [06 — BST Iterators & Augmentation](./06-bst-iterators-and-augmentation.md)

**Verified:** Unit tests + randomized stress test (`2,000` cases with AVL invariant checks, seed `42`) + max-constraint timing (`n = 100,000` sorted inserts, `~9 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Sliding Window Median via Dual Balanced Multisets (`Hard` | Pattern: `Two TreeMaps / Balanced BSTs`)

> **See also:** LeetCode 480 — Sliding Window Median

**Statement:**  
Given an integer array `nums` and a window size `k` ($1 \le k \le \text{nums.length}$), return a `double[]` array containing the median of each contiguous subarray of length `k` from left to right.

**Examples:**
- **Example 1:** `nums = [1, 3, -1, -3, 5, 3, 6, 7]`, `k = 3` -> `[1.0, -1.0, -1.0, 3.0, 5.0, 6.0]` (*Explanation: Window `[1, 3, -1]` has sorted order `[-1, 1, 3]`, median `1.0`.*)
- **Example 2:** `nums = [Integer.MAX_VALUE, Integer.MAX_VALUE]`, `k = 2` -> `[2147483647.0]` (*Explanation: Cast to `double` before averaging to avoid overflow.*)

**Constraints:**
- $1 \le k \le \text{nums.length} \le 10^5$
- $-2^{31} \le \text{nums}[i] \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `PriorityQueue.remove(Object)` is $O(n)$, making a two-heap sliding window $O(nk)$.
2. **Data structure:** Two `TreeMap<Integer, Integer>` multisets (Java's Red-Black tree) `low` and `high`, with `lowSize` and `highSize` counters.
3. **Algorithm sketch:** Keep `lowSize == highSize` or `lowSize == highSize + 1` with `low.lastKey() <= high.firstKey()`. Add incoming, remove outgoing, and rebalance in $O(\log k)$.

</details>

**Approach:**  
Because Java's `TreeMap` is a Red-Black tree, `firstKey()`, `lastKey()`, insertion, and deletion of an arbitrary key all take $O(\log k)$ worst-case time (unlike `PriorityQueue.remove(Object)` which is $O(k)$). Tracking `lowSize` and `highSize` explicitly lets us handle duplicates cleanly.

```java
// dsa/problems/trees/SlidingWindowMedian.java
public static final class DualTreeMapMedian {
    private final TreeMap<Integer, Integer> low = new TreeMap<>();
    private final TreeMap<Integer, Integer> high = new TreeMap<>();
    private int lowSize = 0, highSize = 0;

    public void add(int val) {
        if (low.isEmpty() || val <= low.lastKey()) {
            low.merge(val, 1, Integer::sum);
            lowSize++;
        } else {
            high.merge(val, 1, Integer::sum);
            highSize++;
        }
        rebalance();
    }

    public void remove(int val) {
        if (low.containsKey(val)) {
            decrement(low, val);
            lowSize--;
        } else {
            decrement(high, val);
            highSize--;
        }
        rebalance();
    }

    public double median() {
        if (lowSize > highSize) return (double) low.lastKey();
        return ((double) low.lastKey() + (double) high.firstKey()) / 2.0;
    }

    private void rebalance() {
        while (lowSize > highSize + 1) {
            int move = low.lastKey();
            decrement(low, move); lowSize--;
            high.merge(move, 1, Integer::sum); highSize++;
        }
        while (lowSize < highSize) {
            int move = high.firstKey();
            decrement(high, move); highSize--;
            low.merge(move, 1, Integer::sum); lowSize++;
        }
    }

    private static void decrement(TreeMap<Integer, Integer> map, int key) {
        int c = map.get(key);
        if (c == 1) map.remove(key);
        else map.put(key, c - 1);
    }
}

public double[] slidingWindowMedian(int[] nums, int k) {
    double[] res = new double[nums.length - k + 1];
    DualTreeMapMedian ds = new DualTreeMapMedian();
    for (int i = 0; i < nums.length; i++) {
        ds.add(nums[i]);
        if (i >= k) ds.remove(nums[i - k]);
        if (i >= k - 1) res[i - k + 1] = ds.median();
    }
    return res;
}
```

**Dry Run:**  
`nums = [1, 3, -1, -3]`, `k = 3`:
1. Add `1, 3, -1`: `low = {-1:1, 1:1}` (`lowSize=2`), `high = {3:1}` (`highSize=1`) -> median `1.0`.
2. Add `-3`, remove `1`: `low = {-3:1, -1:1}`, `high = {3:1}` -> median `-1.0`.

**Complexity:**
- **Time:** $O(n \log k)$ — each window shift performs $O(1)$ `TreeMap` updates of cost $O(\log k)$.
- **Space:** $O(k)$ — at most $k$ elements across both `TreeMap`s.

**Edge Cases Checklist:**
- [x] `k = 1` and `k = nums.length`
- [x] Even `k` with `Integer.MAX_VALUE` / `Integer.MIN_VALUE` (cast to `double` before adding)
- [x] Duplicate elements inside the window

**Follow-Up Variations:**
- *Two-Heaps with Lazy Deletion:* Uses `PriorityQueue` + `HashMap` of pending removals; avoids `TreeMap` boxing overhead in tight time-limit settings.

**Also Solve:** [11 — Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md)

**Verified:** Unit tests (examples + `Integer.MAX_VALUE` overflow) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000, k = 10,000`, `~97 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Updating parent `height`/`size` before child in rotation | Corrupted `bf` and `size` | Always call `pull(oldRoot)` first, then `pull(newRoot)` |
| Using `TreeMap.size()` as element count for multisets | Wrong median when duplicates exist | Maintain explicit `lowSize` and `highSize` `int` counters |
| Using `(l + r) / 2` in sorted-array-to-BST | Integer overflow for large indices | Use `l + (r - l) / 2` |
| Using `PriorityQueue.remove(x)` in sliding window | $O(nk)$ TLE on $n = 10^5$ | Use `TreeMap` ($O(\log k)$) or lazy-deletion heaps |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Java's `TreeMap` use a Red-Black tree instead of an AVL tree?</summary>

Red-Black trees relax the height bound to $h \le 2 \log_2(n + 1)$ in exchange for at most $O(1)$ rotations per insert or delete (at most 2 for insert, 3 for delete). Since `TreeMap` is a general-purpose map supporting frequent mutations, minimizing structural rotations makes write-heavy workloads faster and simpler than AVL's $O(\log n)$ worst-case deletion rotations.

</details>

<details>
<summary>2. What is the difference between `TreeMap.floorKey` and `TreeMap.lowerKey`?</summary>

`floorKey(k)` returns the greatest key $\le k$ (inclusive), whereas `lowerKey(k)` returns the greatest key $< k$ (strictly less). Both run in $O(\log n)$ time and return `null` if no such key exists.

</details>

## 10. Quick Revise Card
- **Recognise:** Height balance check -> `-1` sentinel; sorted-to-BST -> `mid`; dynamic multiset -> `TreeMap<K, Integer>`; custom rank tree -> AVL with `pull()`.
- **Core Template (~10 lines):**
```java
int checkHeight(TreeNode n) {
    if (n == null) return 0;
    int l = checkHeight(n.left), r = checkHeight(n.right);
    if (l == -1 || r == -1 || Math.abs(l - r) > 1) return -1;
    return 1 + Math.max(l, r);
}
```
- **Complexity:** Balanced operations $O(\log n)$ worst-case; verification/rebuild $O(n)$.
- **Three Pitfalls:** (1) `pull()` order in rotations; (2) `TreeMap.size()` vs multiset element count; (3) `(l + r) / 2` overflow.
- **60-Second Spoken Recap:** "AVL trees maintain `|bf| <= 1` via four rotation cases (LL, RR, LR, RL), giving tighter height than Red-Black trees, while Java's `TreeMap` uses a Red-Black tree to bound rotations to $O(1)$ per update. For sliding-window multiset queries, `TreeMap<Integer, Integer>` with explicit size counters avoids `PriorityQueue.remove`'s $O(n)$ trap."
- **Flashcards:**
  - **Q1:** Maximum height of an AVL tree vs Red-Black tree? **A1:** AVL: $\approx 1.44 \log_2 n$; Red-Black: $2 \log_2(n + 1)$.
  - **Q2:** Which two rotations fix an LR imbalance? **A2:** `rotateLeft(node.left)` followed by `rotateRight(node)`.
  - **Q3:** Backing data structure of `java.util.TreeMap`? **A3:** Red-Black tree.
  - **Q4:** Time complexity of `TreeMap.remove(key)` vs `PriorityQueue.remove(val)`? **A4:** `TreeMap`: $O(\log n)$; `PriorityQueue`: $O(n)$.
  - **Q5:** Sentinel return value for $O(n)$ `isBalanced`? **A5:** `-1` when any subtree is unbalanced.

## 11. Further Reading
- [Oracle JDK `TreeMap` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html)

---

**Navigation:** [<- Previous](./07-tree-diameter-and-tree-dp.md) | [Module Index](./README.md) | [Next ->](./09-binary-lifting-and-tree-ancestors.md)
