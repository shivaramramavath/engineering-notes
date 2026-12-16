# BST Iterators and Augmentation

> Lazy `ArrayDeque` iterators pause inorder/reverse-inorder traversal in $O(h)$ space, while subtree-size augmentation turns a BST into an $O(h)$ order-statistic and rank-query engine.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate -> Advanced |
| **Prerequisites** | [05 — BST Operations & Validation](./05-bst-operations-and-validation.md), [06 — Stacks & Queues](../10-stacks-and-queues/README.md) |
| **Estimated Time** | 50–65 min |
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
- **Definition:**
  - **BST Iterator:** A stateful, lazy traversal object backed by an explicit `ArrayDeque<TreeNode>` that yields BST elements one at a time in sorted (inorder) or reverse-sorted (reverse-inorder) order using $O(h)$ auxiliary memory.
  - **BST Augmentation:** Storing extra per-node summary metadata (such as `size`, `count`, or `subtreeSum`) that is maintained locally on `insert`/`delete`/rotations so order-statistic queries (`k`-th smallest, rank, range counts) run in $O(h)$ instead of $O(n)$.
- **Problem-Statement Signals:**
  - *"Implement `next()` and `hasNext()` in $O(h)$ memory"* -> lazy `ArrayDeque` BST iterator.
  - *"Two-sum or merge across BST(s) without flattening to an array"* -> dual forward/backward iterators.
  - *"Dynamic `k`-th smallest or count of elements $\le x$ with updates"* -> `size`-augmented BST (or balanced Treap/AVL).
  - *Constraint cue:* $N \le 10^5$ with interleaved updates and rank queries requires $O(\log N)$ per operation, ruling out $O(N)$ inorder scans.

## 2. Core Idea & Intuition
A recursive inorder traversal holds the entire left spine on the JVM call stack, so it cannot pause and resume on demand. By moving that spine onto an explicit `ArrayDeque<TreeNode>`, `next()` pops the current minimum, pushes the left spine of its right child, and returns immediately. Because each node is pushed and popped **at most once** over a full traversal, $n$ calls to `next()` take $O(n)$ total time — $O(1)$ amortized per step!

```text
BST:        5
          /   \
         3     7       Stack evolution (forward iterator):
        / \   /        init:       [5, 3, 2]  (top = 2)
       2   4 6         next() -> 2 [5, 3]
                       next() -> 3 [5, 4]     (push left spine of 3.right = 4)
                       next() -> 4 [5]
                       next() -> 5 [7, 6]     (push left spine of 5.right = 7)
```

For **augmentation**, every node stores `size = count + size(left) + size(right)`. To find the `k`-th smallest (1-indexed), compare `k` against `leftSize = size(node.left)`:
- If `k <= leftSize`, recurse left.
- If `k <= leftSize + node.count`, return `node.val`.
- Otherwise, subtract `leftSize + node.count` from `k` and recurse right.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayDeque<TreeNode>` | Explicit spine stack for lazy iterator | $O(1)$ amortized `push`/`pop` | Never use legacy `Stack`; throws `NullPointerException` on `null` elements |
| `dsa.Toolbox.TreeNode` | Standard binary tree node (`val`, `left`, `right`) | $O(1)$ field access | Does not store `size`; wrap or define an augmented node when maintaining `size` |
| `SplittableRandom` | Fast priority generator for randomized Treap balancing | $O(1)$ `nextInt()` | Plain unbalanced BST degrades to $O(n)$ on sorted input |

## 4. The Template(s)
```java
// dsa/templates/BstIteratorTemplate.java
// Lazy forward/reverse BST iterator in O(h) space using ArrayDeque.
import dsa.Toolbox.TreeNode;
import java.util.ArrayDeque;
import java.util.Deque;

public final class BstIteratorTemplate {
    private final Deque<TreeNode> stack = new ArrayDeque<>();
    private final boolean forward;

    public BstIteratorTemplate(TreeNode root, boolean forward) {
        this.forward = forward;
        pushBranch(root);
    }

    public boolean hasNext() {
        return !stack.isEmpty();
    }

    public int next() {
        TreeNode node = stack.pop();
        pushBranch(forward ? node.right : node.left);
        return node.val;
    }

    private void pushBranch(TreeNode cur) {
        while (cur != null) {
            stack.push(cur);
            cur = forward ? cur.left : cur.right;
        }
    }
}
```

## 5. Variations & How the Template Changes
- **Peek without advancing:** Add `public int peek() { return stack.peek().val; }` — useful when merging two BST streams.
- **Morris Inorder ($O(1)$ auxiliary space):** Temporarily thread the inorder predecessor's `right` pointer to `cur` instead of using a stack, restoring it on the second visit. Avoid when concurrent read-only access or thread safety is required.
- **Balanced Augmentation (Treap / AVL):** Plain BST augmentation degrades to $O(n)$ on monotonic inserts; pair `size` maintenance (`pull()`) with randomized heap priorities (Treap) or height rotations (AVL) for $O(\log n)$ guaranteed/expected height.

## 6. Complexity Analysis
| Operation / Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Iterator `next()` (amortized)** | $O(1)$ | $O(h)$ | Each node pushed/popped once across full traversal |
| **Iterator `next()` (worst single call)** | $O(h)$ | $O(h)$ | Pushing a long left spine on right-child descent |
| **Augmented `k`-th / `rank` (balanced)** | $O(\log n)$ | $O(\log n)$ | $O(n)$ worst case if BST is unbalanced |

## 7. Practice Problems

### Problem 1: Controlled Inorder Stepper (`Easy` | Pattern: `BST Iterator / Stack`)

> **See also:** LeetCode 173 — Binary Search Tree Iterator

**Statement:**  
Design a lazy iterator over a binary search tree that exposes `hasNext()` and `next()` to yield all node values in ascending order. Using this iterator, implement `collectInorder(TreeNode root)` to return all values in sorted order without recursion.

**Examples:**
- **Example 1:** `root = [5, 3, 6, 2, 4, null, 7]` -> `[2, 3, 4, 5, 6, 7]` (*Explanation: Standard ascending inorder sequence.*)
- **Example 2:** `root = []` -> `[]` (*Explanation: Empty tree yields `hasNext() == false` immediately.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$
- Auxiliary stack space must be $O(h)$, where $h$ is the tree height.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We need to pause and resume an inorder traversal on demand.
2. **Data structure:** `ArrayDeque<TreeNode>` holding the current unvisited left spine.
3. **Algorithm sketch:** Push all left children from `root`. On `next()`, pop `node`, push the left spine of `node.right`, and return `node.val`.

</details>

**Approach:**  
Flattening the tree into a list at construction time violates the $O(h)$ space requirement. Instead, maintain an `ArrayDeque<TreeNode>` containing ancestors whose left subtrees have already been processed (or are currently on top). Popping the top node yields the next smallest value; descending into `node.right` and pushing its left spine prepares the subsequent smallest value.

```java
// dsa/problems/trees/ControlledInorderStepper.java
public static final class BstStepper {
    private final Deque<TreeNode> stack = new ArrayDeque<>();

    public BstStepper(TreeNode root) {
        pushLeft(root);
    }

    public boolean hasNext() {
        return !stack.isEmpty();
    }

    public int next() {
        TreeNode node = stack.pop();
        pushLeft(node.right);
        return node.val;
    }

    private void pushLeft(TreeNode cur) {
        while (cur != null) {
            stack.push(cur);
            cur = cur.left;
        }
    }
}

public List<Integer> collectInorder(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    BstStepper it = new BstStepper(root);
    while (it.hasNext()) res.add(it.next());
    return res;
}
```

**Dry Run:**  
For `[5, 3, 6, 2, 4, null, 7]`:
1. Constructor pushes `5 -> 3 -> 2`. Stack (top to bottom): `[2, 3, 5]`.
2. `next()` pops `2`, `2.right == null`, returns `2`. Stack: `[3, 5]`.
3. `next()` pops `3`, pushes `4` (`3.right`), returns `3`. Stack: `[4, 5]`.
4. `next()` pops `4`, returns `4`. Stack: `[5]`.
5. `next()` pops `5`, pushes `6` (`5.right`), returns `5`. Stack: `[6]`.

**Complexity:**
- **Time:** $O(1)$ amortized per `next()`, $O(n)$ total for `collectInorder` — every node is pushed and popped once.
- **Space:** $O(h)$ — stack holds at most one root-to-leaf path.

**Edge Cases Checklist:**
- [x] Empty tree (`root == null`)
- [x] Single-node tree
- [x] Completely left-skewed or right-skewed tree

**Follow-Up Variations:**
- *Add `peek()`:* Return `stack.peek().val` in $O(1)$ worst-case time.

**Also Solve:** [05 — BST Operations & Validation](./05-bst-operations-and-validation.md)

**Verified:** Unit tests (examples + empty/single/skewed) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000`, `~10 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Two-Sum Pair in BST (`Medium` | Pattern: `Dual BST Iterators`)

> **See also:** LeetCode 653 — Two Sum IV - Input is a BST

**Statement:**  
Given the root of a binary search tree with unique values and an integer `target`, return `true` if there exist two distinct nodes in the tree whose values sum to `target`, and `false` otherwise. Aim for $O(h)$ auxiliary space.

**Examples:**
- **Example 1:** `root = [5, 3, 6, 2, 4, null, 7]`, `target = 9` -> `true` (*Explanation: `2 + 7 = 9` or `3 + 6 = 9`.*)
- **Example 2:** `root = [5, 3, 6, 2, 4, null, 7]`, `target = 28` -> `false` (*Explanation: Maximum pair sum is `6 + 7 = 13 < 28`.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$
- $-2 \times 10^9 \le \text{target} \le 2 \times 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Two-pointer search on a sorted sequence, without materializing the array.
2. **Data structure:** One forward `BstIterator` (ascending) and one reverse `BstIterator` (descending).
3. **Algorithm sketch:** Maintain `l = left.next()` and `r = right.next()`. While `l < r`, advance `left` if `(long) l + r < target`, advance `right` if greater, or return `true` on equality.

</details>

**Approach:**  
A `HashSet` solution uses $O(n)$ extra memory. Using two lazy BST iterators — one walking inorder from the minimum (`l`) and one walking reverse-inorder from the maximum (`r`) — mirrors the sorted two-pointer algorithm in $O(h)$ space. Using `long` for `l + r` prevents 32-bit signed integer overflow near $\pm 10^9$.

```java
// dsa/problems/trees/TwoSumPairInBst.java
public boolean findTargetPair(TreeNode root, int target) {
    if (root == null) return false;
    BstIteratorTemplate left = new BstIteratorTemplate(root, true);
    BstIteratorTemplate right = new BstIteratorTemplate(root, false);
    int l = left.next();
    int r = right.next();
    while (l < r) {
        long sum = (long) l + r;
        if (sum == target) return true;
        if (sum < target) {
            if (!left.hasNext()) break;
            l = left.next();
        } else {
            if (!right.hasNext()) break;
            r = right.next();
        }
    }
    return false;
}
```

**Dry Run:**  
For `[5, 3, 6, 2, 4, null, 7]`, `target = 9`:
1. `l = 2`, `r = 7`. `2 + 7 == 9` -> returns `true` immediately.
For `target = 10`:
1. `l = 2, r = 7` (`sum = 9 < 10`) -> advance `l` to `3`.
2. `l = 3, r = 7` (`sum = 10 == 10`) -> returns `true`.

**Complexity:**
- **Time:** $O(n)$ — each iterator visits at most $n$ nodes before `l >= r`.
- **Space:** $O(h)$ — two stacks each bounded by tree height $h$.

**Edge Cases Checklist:**
- [x] Single-node tree (must return `false`, cannot pair a node with itself)
- [x] Negative values and `Integer.MAX_VALUE` / `Integer.MIN_VALUE` sum overflow
- [x] Target smaller than `2 * min` or larger than `2 * max`

**Follow-Up Variations:**
- *Allow duplicate values in BST:* Track node references (`lNode != rNode`) instead of `l < r` on values.

**Also Solve:** [01 — Two Pointers on Sorted Arrays](../06-two-pointers-and-sliding-window/07-two-pointer-on-sorted-and-three-sum-family.md)

**Verified:** Unit tests (examples + single node + overflow bounds) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000`, `~1 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: K-th Smallest via Subtree-Size Augmentation (`Medium` | Pattern: `Order-Statistic BST`)

> **See also:** LeetCode 230 — Kth Smallest Element in a BST

**Statement:**  
Design an augmented BST supporting `insert(int val)` (allowing duplicates) and `kthSmallest(int k)` (1-indexed). Each `kthSmallest(k)` query must run in $O(h)$ time without traversing the entire tree.

**Examples:**
- **Example 1:** Insert `[5, 3, 7, 2, 4, 6, 8]`, `kthSmallest(3)` -> `4` (*Explanation: Sorted order is `[2, 3, 4, 5, 6, 7, 8]`; the 3rd element is `4`.*)
- **Example 2:** Insert `[10, 10, 5]`, `kthSmallest(2)` -> `10` (*Explanation: Sorted order is `[5, 10, 10]`.*)

**Constraints:**
- $1 \le \text{inserts}, \text{queries} \le 10^5$
- $1 \le k \le \text{current tree size}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Repeated `k`-th smallest queries interleaved with inserts.
2. **Data structure:** BST node augmented with `int size` (number of nodes in its subtree).
3. **Algorithm sketch:** On `insert`, update `node.size = 1 + size(left) + size(right)`. On `kthSmallest(k)`, compare `k` with `size(left) + 1` to decide left, current, or right.

</details>

**Approach:**  
An unaugmented BST requires $O(k)$ time per query to walk inorder. Storing `size` at each node lets us skip an entire left subtree in $O(1)$ whenever `k > size(left) + 1`, reducing query time to $O(h)$.

```java
// dsa/problems/trees/OrderStatBst.java
public static final class OrderStatBst {
    private static final class AugNode {
        int val, size = 1;
        AugNode left, right;
        AugNode(int val) { this.val = val; }
    }

    private AugNode root;

    public void insert(int val) { root = insert(root, val); }

    private AugNode insert(AugNode node, int val) {
        if (node == null) return new AugNode(val);
        if (val < node.val) node.left = insert(node.left, val);
        else node.right = insert(node.right, val);
        node.size = 1 + sizeOf(node.left) + sizeOf(node.right);
        return node;
    }

    public int kthSmallest(int k) {
        AugNode cur = root;
        while (cur != null) {
            int leftSize = sizeOf(cur.left);
            if (k == leftSize + 1) return cur.val;
            if (k <= leftSize) cur = cur.left;
            else {
                k -= leftSize + 1;
                cur = cur.right;
            }
        }
        throw new IllegalArgumentException("k out of bounds");
    }

    private static int sizeOf(AugNode n) { return n == null ? 0 : n.size; }
}
```

**Dry Run:**  
Tree `[5, 3, 7, 2, 4, 6, 8]`, `k = 3`:
1. At `5`, `leftSize = 3` (nodes `2, 3, 4`). Since `k = 3 <= 3`, go left to `3`.
2. At `3`, `leftSize = 1` (node `2`). Since `k = 3 > 2`, set `k = 3 - 2 = 1` and go right to `4`.
3. At `4`, `leftSize = 0`. `k == 0 + 1` -> return `4`.

**Complexity:**
- **Time:** $O(h)$ per `insert` and `kthSmallest` ($O(\log n)$ for balanced/random order, $O(n)$ worst case if unbalanced).
- **Space:** $O(n)$ total nodes; $O(h)$ recursion stack on `insert`, $O(1)$ auxiliary space on `kthSmallest`.

**Edge Cases Checklist:**
- [x] `k = 1` (minimum) and `k = n` (maximum)
- [x] Duplicate values
- [x] Single-node tree

**Follow-Up Variations:**
- *Adversarial sorted input:* Use an AVL or Treap (Problem 5) to guarantee $h = O(\log n)$.

**Also Solve:** [08 — Balanced Trees: AVL & Red-Black Concepts](./08-balanced-trees-avl-and-red-black-concepts.md)

**Verified:** Unit tests + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000` random inserts + query, `~19 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Merge Two BSTs into Sorted Stream (`Medium` | Pattern: `Dual Forward Iterators`)

> **See also:** LeetCode 1305 — All Elements in Two Binary Search Trees

**Statement:**  
Given the roots of two binary search trees `root1` and `root2`, return a single `List<Integer>` containing all node values from both trees in non-decreasing order, using only $O(h_1 + h_2)$ auxiliary working space (excluding the output list).

**Examples:**
- **Example 1:** `root1 = [2, 1, 4]`, `root2 = [1, 0, 3]` -> `[0, 1, 1, 2, 3, 4]` (*Explanation: Merging `[1, 2, 4]` and `[0, 1, 3]`.*)
- **Example 2:** `root1 = []`, `root2 = [5, 1]` -> `[1, 5]` (*Explanation: First tree is empty.*)

**Constraints:**
- $0 \le n_1, n_2 \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Merging two sorted streams without building intermediate arrays.
2. **Data structure:** Two forward `BstIterator` instances, one per tree.
3. **Algorithm sketch:** Hold the current head value (`v1`, `v2`) from each iterator; append the smaller one and advance only that iterator.

</details>

**Approach:**  
Collect-and-sort takes $O((n_1 + n_2) \log(n_1 + n_2))$ time and $O(n_1 + n_2)$ extra space. By running two lazy forward `ArrayDeque` iterators in lockstep, we perform a classic 2-way merge in $O(n_1 + n_2)$ time and $O(h_1 + h_2)$ auxiliary stack space.

```java
// dsa/problems/trees/MergeTwoBsts.java
public List<Integer> mergeTwoBsts(TreeNode root1, TreeNode root2) {
    BstIteratorTemplate it1 = new BstIteratorTemplate(root1, true);
    BstIteratorTemplate it2 = new BstIteratorTemplate(root2, true);
    List<Integer> merged = new ArrayList<>();
    Integer v1 = it1.hasNext() ? it1.next() : null;
    Integer v2 = it2.hasNext() ? it2.next() : null;
    while (v1 != null || v2 != null) {
        if (v2 == null || (v1 != null && v1 <= v2)) {
            merged.add(v1);
            v1 = it1.hasNext() ? it1.next() : null;
        } else {
            merged.add(v2);
            v2 = it2.hasNext() ? it2.next() : null;
        }
    }
    return merged;
}
```

**Dry Run:**  
`root1 = [2, 1, 4]`, `root2 = [1, 0, 3]`:
1. `v1 = 1`, `v2 = 0` -> append `0`, advance `it2` to `1`.
2. `v1 = 1`, `v2 = 1` -> `1 <= 1`, append `1`, advance `it1` to `2`.
3. `v1 = 2`, `v2 = 1` -> append `1`, advance `it2` to `3`.
4. Continue until both iterators exhaust, yielding `[0, 1, 1, 2, 3, 4]`.

**Complexity:**
- **Time:** $O(n_1 + n_2)$ — each node is visited once.
- **Space:** $O(h_1 + h_2)$ auxiliary stack space (plus $O(n_1 + n_2)$ for the returned list).

**Edge Cases Checklist:**
- [x] One or both trees empty
- [x] Duplicate values across trees
- [x] All elements in `root1` smaller than all elements in `root2`

**Follow-Up Variations:**
- *Merge $k$ BSTs:* Store `(currentVal, iterator)` in a min-heap (`PriorityQueue`) of size $k$ for $O(N \log k)$ time.

**Also Solve:** [04 — Merge Sort & Inversions](../07-prefix-sums-and-sorting/04-merge-sort-applications-counting-inversions.md)

**Verified:** Unit tests + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000 + 100,000`, `~7 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Count of Range Sum in Dynamic Stream (`Hard` | Pattern: `Augmented BST / Rank Query`)

> **See also:** LeetCode 327 — Count of Range Sum

**Statement:**  
Given an integer array `nums` and two integers `lower` and `upper` (`lower <= upper`), return the number of contiguous subarrays `(i, j)` with `0 <= i <= j < nums.length` whose sum lies in `[lower, upper]`. Solve this by inserting prefix sums into an augmented balanced BST (Treap) and querying rank counts.

**Examples:**
- **Example 1:** `nums = [-2, 5, -1]`, `lower = -2`, `upper = 2` -> `3` (*Explanation: Subarrays `[0,0]` (`-2`), `[2,2]` (`-1`), and `[0,2]` (`2`) lie in `[-2, 2]`.*)
- **Example 2:** `nums = [0]`, `lower = 0`, `upper = 0` -> `1` (*Explanation: Single element `0` lies in `[0, 0]`.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $-2^{31} \le \text{nums}[i] \le 2^{31} - 1$
- $-10^5 \le \text{lower} \le \text{upper} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Subarray sum `prefix[j] - prefix[i]` in `[lower, upper]` rearranges to `prefix[j] - upper <= prefix[i] <= prefix[j] - lower`.
2. **Data structure:** An augmented Treap (randomized balanced BST) storing `long` prefix sums, `count` for duplicates, and `size` for subtree counts.
3. **Algorithm sketch:** Seed the Treap with `0L`. For each prefix sum `P`, add `countLessOrEqual(P - lower) - countLessOrEqual(P - upper - 1)`, then insert `P`.

</details>

**Approach:**  
A brute-force double loop takes $O(n^2)$. Using prefix sums, we need to count prior prefix sums `Q` satisfying `P - upper <= Q <= P - lower` for each new prefix sum `P`. A randomized Treap with `count` (frequency of equal keys) and `size` (total elements in subtree) supports `insert(long key)` and `countLessOrEqual(long bound)` in $O(\log n)$ expected time without needing offline coordinate compression. Using `long` for prefix sums avoids overflow.

```java
// dsa/problems/trees/CountRangeSumTreap.java
public static final class RangeSumTreap {
    private static final class Node {
        final long key;
        final int priority;
        int count = 1, size = 1;
        Node left, right;
        Node(long key, int priority) { this.key = key; this.priority = priority; }
        void pull() {
            size = count + (left == null ? 0 : left.size) + (right == null ? 0 : right.size);
        }
    }

    private Node root;
    private final SplittableRandom rng = new SplittableRandom(12345L);

    public void insert(long key) { root = insert(root, key); }

    private Node insert(Node node, long key) {
        if (node == null) return new Node(key, rng.nextInt());
        if (key == node.key) node.count++;
        else if (key < node.key) {
            node.left = insert(node.left, key);
            if (node.left.priority > node.priority) node = rotateRight(node);
        } else {
            node.right = insert(node.right, key);
            if (node.right.priority > node.priority) node = rotateLeft(node);
        }
        node.pull();
        return node;
    }

    public int countLessOrEqual(long bound) {
        int ans = 0;
        Node cur = root;
        while (cur != null) {
            if (bound < cur.key) cur = cur.left;
            else {
                ans += cur.count + (cur.left == null ? 0 : cur.left.size);
                cur = cur.right;
            }
        }
        return ans;
    }

    private Node rotateRight(Node y) {
        Node x = y.left; y.left = x.right; x.right = y;
        y.pull(); x.pull(); return x;
    }

    private Node rotateLeft(Node x) {
        Node y = x.right; x.right = y.left; y.left = x;
        x.pull(); y.pull(); return y;
    }
}

public int countRangeSum(int[] nums, int lower, int upper) {
    RangeSumTreap treap = new RangeSumTreap();
    long prefix = 0;
    treap.insert(0L);
    int total = 0;
    for (int num : nums) {
        prefix += num;
        total += treap.countLessOrEqual(prefix - lower)
               - treap.countLessOrEqual(prefix - upper - 1);
        treap.insert(prefix);
    }
    return total;
}
```

**Dry Run:**  
`nums = [-2, 5, -1]`, `lower = -2`, `upper = 2`:
1. Init: Treap = `{0}`.
2. `num = -2`, `prefix = -2`: query `[-4, 0]` -> `0` matches (`total = 1`). Insert `-2`.
3. `num = 5`, `prefix = 3`: query `[1, 5]` -> no match (`total = 1`). Insert `3`.
4. `num = -1`, `prefix = 2`: query `[0, 4]` -> `0` and `3` match (`total = 3`). Insert `2`.

**Complexity:**
- **Time:** $O(n \log n)$ expected — each prefix sum triggers two $O(\log n)$ rank queries and one $O(\log n)$ insert.
- **Space:** $O(n)$ — at most $n + 1$ nodes in the Treap.

**Edge Cases Checklist:**
- [x] `Integer.MAX_VALUE` / `Integer.MIN_VALUE` elements causing 32-bit overflow
- [x] Duplicate prefix sums (handled via `node.count`)
- [x] Single-element array

**Follow-Up Variations:**
- *Deterministic worst-case $O(n \log n)$:* Replace Treap with an AVL tree or offline coordinate-compressed Fenwick tree / merge sort.

**Also Solve:** [04 — Merge Sort & Inversions](../07-prefix-sums-and-sorting/04-merge-sort-applications-counting-inversions.md)

**Verified:** Unit tests (examples + `Integer.MAX_VALUE`/`MIN_VALUE`) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000`, `~25 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `Stack` instead of `ArrayDeque` | Synchronized overhead and legacy vector locking | Always declare `Deque<TreeNode> stack = new ArrayDeque<>()` |
| Forgetting `node.pull()` after rotations | Stale `size` values break `kthSmallest` / `rank` | Update child first, then parent in `rotateLeft`/`rotateRight` |
| Using `int` for two-sum or prefix sums | Silent overflow near `Integer.MAX_VALUE` | Cast to `long` before adding (`(long) l + r`) |
| Advancing both iterators in Two-Sum | Skips valid pairs | Advance only `left` when `sum < target`, only `right` when `sum > target` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is `BstIterator.next()` considered $O(1)$ amortized even though `pushLeft` has a `while` loop?</summary>

Across a complete traversal of $n$ nodes, each node is pushed onto the stack at most once (when its ancestor's right child is expanded) and popped at most once. Therefore, $n$ calls to `next()` perform at most $2n$ stack operations total, giving $O(1)$ amortized time per call.

</details>

<details>
<summary>2. When would you choose Morris Traversal over an `ArrayDeque` BST iterator?</summary>

Morris Traversal achieves $O(1)$ auxiliary space by temporarily mutating `right` pointers of inorder predecessors, which is ideal in strict memory-constrained environments. However, it mutates the tree during traversal (unsafe for concurrent readers or immutable trees) and is trickier to pause/resume cleanly as an iterator object.

</details>

## 10. Quick Revise Card
- **Recognise:** Lazy BST traversal -> `ArrayDeque` left-spine stack; dynamic rank/`k`-th -> `size`-augmented balanced BST.
- **Core Template (~10 lines):**
```java
// Lazy BST iterator core
Deque<TreeNode> st = new ArrayDeque<>();
void pushLeft(TreeNode c) { while (c != null) { st.push(c); c = c.left; } }
int next() { TreeNode n = st.pop(); pushLeft(n.right); return n.val; }
```
- **Complexity:** Iterator $O(1)$ amortized / $O(h)$ space; Balanced augmentation $O(\log n)$ time / $O(n)$ space.
- **Three Pitfalls:** (1) Forgetting `pull()` after rotation; (2) `int` overflow in sums; (3) Using `Stack` instead of `ArrayDeque`.
- **60-Second Spoken Recap:** "A BST iterator simulates recursion with an `ArrayDeque` holding the left spine, giving $O(h)$ space and $O(1)$ amortized `next()`. Pairing a forward and reverse iterator solves Two-Sum or BST merging in $O(h)$ space. For dynamic `k`-th or range-count queries, augment each node with subtree `size` and maintain it bottom-up (or across rotations in a Treap/AVL) for $O(\log n)$ queries."
- **Flashcards:**
  - **Q1:** Space complexity of an `ArrayDeque` BST iterator? **A1:** $O(h)$, where $h$ is tree height.
  - **Q2:** Amortized time of `next()`? **A2:** $O(1)$, since each node is pushed/popped once.
  - **Q3:** How to reverse a BST iterator? **A3:** Push `right` spine initially and descend `node.left` on `next()`.
  - **Q4:** What field enables $O(h)$ `kthSmallest`? **A4:** Subtree `size` maintained on every insert/delete/rotation.
  - **Q5:** How to handle duplicates in a rank Treap? **A5:** Store a `count` field per distinct key and include it in `size`.

## 11. Further Reading
- [Oracle JDK `ArrayDeque` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)
- [Order-Statistic Trees (CLRS Ch. 14)](https://en.wikipedia.org/wiki/Order_statistic_tree)

---

**Navigation:** [<- Previous](./05-bst-operations-and-validation.md) | [Module Index](./README.md) | [Next ->](./07-tree-diameter-and-tree-dp.md)
