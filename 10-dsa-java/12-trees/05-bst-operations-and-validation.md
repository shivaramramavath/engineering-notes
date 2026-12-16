# BST Operations & Validation

> Maintain and repair Binary Search Trees in $O(H)$ time: iterative search and insertion, `long`-bounded strict validation, $O(1)$-space inorder successor, 2-child deletion, and Morris swapped-pair recovery.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [Binary Tree Traversals](./00-binary-tree-traversals.md), [Tree Construction](./03-tree-construction-and-serialisation.md) |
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
- **Definition:** A strict Binary Search Tree (BST) satisfies the global invariant that for every node `u`, all keys in `u.left` are strictly `< u.val` and all keys in `u.right` are strictly `> u.val`.
- **Problem-Statement Signals:**
  - *"Validate BST"* -> Never just check `left.val < cur.val < right.val`; propagate `(lo, hi)` `long` bounds down the tree (or verify strictly increasing inorder).
  - *"Insert / Search / Successor in BST"* -> Walk a single root-to-leaf path in $O(H)$ time and $O(1)$ iterative space.
  - *"Delete node in BST"* -> Handle 0, 1, and 2 children (replace 2-child node with its inorder successor: leftmost node of `node.right`).
  - *"Recover swapped BST in $O(1)$ space"* -> Morris inorder detecting 1 adjacent inversion or 2 non-adjacent inversions.

## 2. Core Idea & Intuition
Every BST operation exploits two complementary views:
1. **Structural (Vertical) View:** `cur.val` partitions the key space into `(lo, cur.val)` on the left and `(cur.val, hi)` on the right, giving $O(H)$ search, insert, delete, and successor.
2. **Linear (Inorder) View:** An inorder traversal of a valid strict BST yields a strictly increasing sequence. Any violation (`prev.val >= cur.val`) immediately identifies an invalid or swapped BST.

```
BST Validation Trap:
       5
      / \
     1   6        <- 6 > 5 (local check passes!)
        / \
       3   7      <- 3 < 6, YET 3 < 5! Violates ancestor lower bound (5, +INF).
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `long lo, long hi` | Safe open interval `(lo, hi)` for BST validation | $O(1)$ | Using `Integer.MIN_VALUE` / `MAX_VALUE` fails when nodes hold those boundary ints |
| `TreeMap` / `TreeSet` | JDK's self-balancing Red-Black BST | $O(\log N)$ | Use `higherKey(k)` for strict successor when you don't need a custom tree |

## 4. The Template(s)
```java
// dsa/templates/BstOperationsTemplate.java
import dsa.Toolbox.TreeNode;

public final class BstOperationsTemplate {
    private BstOperationsTemplate() {}

    public static boolean isValidBST(TreeNode root) {
        return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
    }

    private static boolean validate(TreeNode node, long lo, long hi) {
        if (node == null) return true;
        if (node.val <= lo || node.val >= hi) return false;
        return validate(node.left, lo, node.val) && validate(node.right, node.val, hi);
    }

    public static TreeNode insertIterative(TreeNode root, int val) {
        TreeNode node = new TreeNode(val);
        if (root == null) return node;
        TreeNode cur = root;
        while (true) {
            if (val < cur.val) {
                if (cur.left == null) { cur.left = node; break; }
                cur = cur.left;
            } else {
                if (cur.right == null) { cur.right = node; break; }
                cur = cur.right;
            }
        }
        return root;
    }
}
```

## 5. Variations & How the Template Changes
- **Non-strict BST (duplicates allowed on left):** Change `node.val <= lo` to `node.val < lo` (or `>= hi` to `> hi` depending on convention).
- **Inorder Predecessor:** Mirror `inorderSuccessor`: when `cur.val < key`, save `ans = cur.val` and go `cur = cur.right`; else go `cur = cur.left`.

## 6. Complexity Analysis
| Operation | Balanced BST | Skewed BST (Worst) | Space |
| :--- | :---: | :---: | :---: |
| **Search / Insert (Iterative)** | $O(\log N)$ | $O(N)$ | $O(1)$ |
| **Inorder Successor (Iterative)** | $O(\log N)$ | $O(N)$ | $O(1)$ |
| **Delete Node (Recursive)** | $O(\log N)$ | $O(N)$ | $O(H)$ |
| **Validate BST** | $O(N)$ | $O(N)$ | $O(H)$ |
| **Recover Swapped BST (Morris)** | $O(N)$ | $O(N)$ | $O(1)$ |

## 7. Practice Problems

### Problem 1: Iterative Search & Insertion in a BST (`Easy` | Pattern: `BST Search & Insert`)

> **See also:** LeetCode 701 (Insert into a Binary Search Tree)

**Statement:**  
Given the `root` of a strict Binary Search Tree and an integer `val` not currently present in the tree, insert `val` into the BST as a new leaf while preserving the BST invariant, using $O(1)$ auxiliary space, and return the root.

**Examples:**
- **Example 1:** `root = [4, 2, 7, 1, 3]`, `val = 5` -> `[4, 2, 7, 1, 3, 5]` (*Explanation: `5 > 4` -> right to `7`; `5 < 7` -> inserted as `7.left`.*)
- **Example 2:** `root = null`, `val = 10` -> `[10]` (*Explanation: New node becomes the root.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val}, \text{val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every new key can always be inserted as a leaf without restructuring existing nodes.
2. **Data structure:** Iterative `cur` pointer.
3. **Algorithm sketch:** Walk down comparing `val` with `cur.val`. When the target child pointer (`left` or `right`) is `null`, attach `new TreeNode(val)` and `break`.

</details>

**Approach:**  
Walking iteratively from `root` to the first empty slot (`null`) avoids recursion overhead and guarantees $O(1)$ extra space even on a skewed tree of depth $10^5$.

```java
// dsa/problems/trees/InsertIntoBst.java
public TreeNode insertIntoBST(TreeNode root, int val) {
    TreeNode node = new TreeNode(val);
    if (root == null) return node;
    TreeNode cur = root;
    while (true) {
        if (val < cur.val) {
            if (cur.left == null) {
                cur.left = node;
                break;
            }
            cur = cur.left;
        } else {
            if (cur.right == null) {
                cur.right = node;
                break;
            }
            cur = cur.right;
        }
    }
    return root;
}
```

**Dry Run:**  
On `root = [4, 2, 7, 1, 3]`, `val = 5`:
1. `cur = 4`: `5 > 4` -> `4.right != null` -> `cur = 7`.
2. `cur = 7`: `5 < 7` -> `7.left == null` -> `7.left = TreeNode(5)`, break. Return `root`.

**Complexity:**
- **Time:** $O(H)$ — $O(\log N)$ balanced, $O(N)$ skewed.
- **Space:** $O(1)$ — constant extra memory.

**Edge Cases Checklist:**
- [x] `root == null`
- [x] Inserting smaller than minimum or larger than maximum
- [x] Skewed tree of depth $10^5$ (no stack overflow)

**Follow-Up Variations:**
- *Self-balancing insert:* Use AVL rotations or Red-Black recoloring (see Note `08`).

**Also Solve:** [LCA in a Binary Search Tree](./04-lowest-common-ancestor.md#problem-1-lca-in-a-binary-search-tree-easy--pattern-bst-property-lca)

**Verified:** Unit tests (`2` cases) + randomized BST invariant stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `< 0.1 ms` / `0.00 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Validate Strict Binary Search Tree (`Medium` | Pattern: `Range-Bound Validation`)

> **See also:** LeetCode 98 (Validate Binary Search Tree)

**Statement:**  
Given the `root` of a binary tree, determine whether it is a valid strict Binary Search Tree: every node's left subtree contains only values strictly less than `node.val`, every node's right subtree contains only values strictly greater than `node.val`, and both subtrees are valid BSTs.

**Examples:**
- **Example 1:** `root = [5, 1, 6, null, null, 3, 7]` -> `false` (*Explanation: `3` is in `5`'s right subtree, violating `3 > 5`.*)
- **Example 2:** `root = [Integer.MIN_VALUE, null, Integer.MAX_VALUE]` -> `true` (*Explanation: Boundary `int` values are valid when using `long` bounds.*)

**Constraints:**
- $0 \le N \le 10^5$
- `Integer.MIN_VALUE` $\le \text{node.val} \le$ `Integer.MAX_VALUE`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Local parent-child comparisons miss ancestor constraints deeper in the tree.
2. **Data structure:** Top-down recursion passing `(long lo, long hi)` open bounds.
3. **Algorithm sketch:** Reject if `node.val <= lo || node.val >= hi`; recurse left with `(lo, node.val)` and right with `(node.val, hi)`.

</details>

**Approach:**  
Each node narrows the valid open interval `(lo, hi)` for its descendants. Starting at `(Long.MIN_VALUE, Long.MAX_VALUE)` ensures that even `Integer.MIN_VALUE` and `Integer.MAX_VALUE` are strictly inside the initial bounds without needing nullable `Integer` boxing.

```java
// dsa/problems/trees/ValidateBst.java
public boolean isValidBST(TreeNode root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}

private boolean validate(TreeNode node, long lo, long hi) {
    if (node == null) return true;
    if (node.val <= lo || node.val >= hi) return false;
    return validate(node.left, lo, node.val) && validate(node.right, node.val, hi);
}
```

**Dry Run:**  
On `[5, 1, 6, null, null, 3, 7]`:
1. `5` in `(-INF, +INF)` -> valid.
2. `6` in `(5, +INF)` -> valid.
3. `3` in `(5, 6)` -> `3 <= 5` -> returns `false`.

**Complexity:**
- **Time:** $O(N)$ — visits each node at most once (stops early on violation).
- **Space:** $O(H)$ — recursion stack.

**Edge Cases Checklist:**
- [x] `root == null` returns `true`
- [x] Duplicate values (`[2, 2, null]`) return `false`
- [x] `Integer.MIN_VALUE` and `Integer.MAX_VALUE` handled cleanly by `long`

**Follow-Up Variations:**
- *Iterative validation:* Run iterative inorder and check `prev < cur.val` using a `boolean hasPrev` flag.

**Also Solve:** [Recover BST with Two Swapped Nodes](#problem-5-recover-bst-with-two-swapped-nodes-hard--pattern-swapped-pair-inorder-recovery)

**Verified:** Unit tests (`2` cases) + randomized inorder-check stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~0.37 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Inorder Successor in a BST ($O(H)$ Time, $O(1)$ Space) (`Medium` | Pattern: `Inorder Successor`)

> **See also:** LeetCode 285 (Inorder Successor in BST)

**Statement:**  
Given the `root` of a strict BST and an integer `key` (which may or may not exist in the tree), return the smallest node value in the BST that is **strictly greater** than `key`, or `null` if no such value exists. Achieve $O(H)$ time and $O(1)$ auxiliary space.

**Examples:**
- **Example 1:** `root = [5, 3, 7, 2, 4, 6, 8]`, `key = 4` -> `5` (*Explanation: `5` is the smallest value `> 4`.*)
- **Example 2:** `root = [5, 3, 7, 2, 4, 6, 8]`, `key = 8` -> `null` (*Explanation: No value is `> 8`.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val}, \text{key} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Binary search on the BST! Every node `> key` is a candidate successor.
2. **Data structure:** Iterative `cur` pointer + `Integer ans = null`.
3. **Algorithm sketch:** If `cur.val > key`, record `ans = cur.val` and try to find an even smaller candidate in `cur.left`. Otherwise (`cur.val <= key`), discard `cur` and its left subtree by moving `cur = cur.right`.

</details>

**Approach:**  
Whenever `cur.val > key`, `cur` is a valid upper bound, and any tighter upper bound must reside in `cur.left`. Whenever `cur.val <= key`, neither `cur` nor anything in `cur.left` can exceed `key`, so we step into `cur.right`. This single downward pass finds the exact successor in $O(H)$ time and $O(1)$ space—even if `key` itself is not in the tree.

```java
// dsa/problems/trees/InorderSuccessorBst.java
public Integer inorderSuccessor(TreeNode root, int key) {
    Integer ans = null;
    TreeNode cur = root;
    while (cur != null) {
        if (cur.val > key) {
            ans = cur.val;
            cur = cur.left;
        } else {
            cur = cur.right;
        }
    }
    return ans;
}
```

**Dry Run:**  
On `root = [5, 3, 7, 2, 4, 6, 8]`, `key = 4`:
1. `cur = 5`: `5 > 4` -> `ans = 5`, `cur = 3`.
2. `cur = 3`: `3 <= 4` -> `cur = 4`.
3. `cur = 4`: `4 <= 4` -> `cur = null`. Return `5`.

**Complexity:**
- **Time:** $O(H)$ — single root-to-leaf walk.
- **Space:** $O(1)$ — constant extra variables.

**Edge Cases Checklist:**
- [x] `root == null` returns `null`
- [x] `key` larger than or equal to maximum element returns `null`
- [x] `key` not present in the BST

**Follow-Up Variations:**
- *Inorder Predecessor (`< key`):* Save `ans = cur.val` when `cur.val < key` and go `cur.right`; else go `cur.left`.

**Also Solve:** [Delete a Node from a BST](#problem-4-delete-a-node-from-a-bst-medium--pattern-bst-node-deletion)

**Verified:** Unit tests (`2` cases) + randomized inorder-scan stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `< 0.1 ms` / `0.00 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Delete a Node from a BST (`Medium` | Pattern: `BST Node Deletion`)

> **See also:** LeetCode 450 (Delete Node in a BST)

**Statement:**  
Given the `root` of a strict BST and an integer `key`, delete the node with value `key` (if it exists) while preserving the BST invariant, and return the updated `root`.

**Examples:**
- **Example 1:** `root = [5, 3, 7, 2, 4, 6, 8]`, `key = 5` -> `[6, 3, 7, 2, 4, null, 8]` (*Explanation: `5` has two children; replaced by its inorder successor `6`, then `6` is deleted from `5.right`.*)
- **Example 2:** `root = [5, 3, 7]`, `key = 99` -> `[5, 3, 7]` (*Explanation: `99` is absent; tree is unchanged.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val}, \text{key} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Split deletion into 0/1-child bypass vs. 2-child successor replacement.
2. **Data structure:** Recursive BST search and relinking.
3. **Algorithm sketch:** Locate `key`. If `root.left == null`, return `root.right`; if `root.right == null`, return `root.left`. Otherwise find `succ = leftmost(root.right)`, copy `root.val = succ.val`, and set `root.right = deleteNode(root.right, succ.val)`.

</details>

**Approach:**  
A node with 0 or 1 child can be spliced out directly by returning its non-null child (or `null`). A node with 2 children cannot be spliced out directly without breaking the binary structure; instead, we overwrite its value with its inorder successor (the minimum node of `root.right`, which is guaranteed to have `left == null`) and recursively delete that successor from `root.right`.

```java
// dsa/problems/trees/DeleteNodeBst.java
public TreeNode deleteNode(TreeNode root, int key) {
    if (root == null) return null;
    if (key < root.val) {
        root.left = deleteNode(root.left, key);
    } else if (key > root.val) {
        root.right = deleteNode(root.right, key);
    } else {
        if (root.left == null) return root.right;
        if (root.right == null) return root.left;
        TreeNode succ = root.right;
        while (succ.left != null) succ = succ.left;
        root.val = succ.val;
        root.right = deleteNode(root.right, succ.val);
    }
    return root;
}
```

**Dry Run:**  
On `root = [5, 3, 7, 2, 4, 6, 8]`, `key = 5`:
1. `key == 5`, both children non-null. `succ` = leftmost of `7` = `6`.
2. `root.val = 6`, then `root.right = deleteNode(7, 6)` which sets `7.left = null`.

**Complexity:**
- **Time:** $O(H)$ — one search path down to `key` plus at most one path down to `succ`.
- **Space:** $O(H)$ — recursion stack.

**Edge Cases Checklist:**
- [x] `root == null` or `key` not found
- [x] Deleting the root node
- [x] Deleting a leaf, 1-child node, and 2-child node

**Follow-Up Variations:**
- *Avoid copying `val` (e.g., if nodes hold large payloads):* Rewire `succ`'s pointers directly instead of overwriting `root.val`.

**Also Solve:** [Inorder Successor in a BST](#problem-3-inorder-successor-in-a-bst-o1-space-medium--pattern-inorder-successor)

**Verified:** Unit tests (`2` cases) + randomized BST-delete stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `< 0.1 ms` / `0.00 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Recover BST with Two Swapped Nodes (`Hard` | Pattern: `Swapped-Pair Inorder Recovery`)

> **See also:** LeetCode 99 (Recover Binary Search Tree)

**Statement:**  
Exactly two nodes in a strict BST had their `val` fields swapped by mistake. Restore the BST in-place without modifying its pointer structure, using $O(1)$ auxiliary space.

**Examples:**
- **Example 1:** `root = [3, 1, 4, null, null, 2]` -> `[2, 1, 4, null, null, 3]` (*Explanation: Inorder `[1, 3, 2, 4]` has inversion `3 > 2`; swapping `3` and `2` restores `[1, 2, 3, 4]`.*)
- **Example 2:** `root = [1, 3, null, null, 2]` -> `[3, 1, null, null, 2]` (*Explanation: Inorder `[3, 2, 1]` has two inversions `3 > 2` and `2 > 1`; `first = 3`, `second = 1`.*)

**Constraints:**
- $2 \le N \le 10^5$
- Original tree (before the swap) was a valid strict BST

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Swapping two elements in a sorted array creates either **1** adjacent inversion (`[1, 3, 2, 4]`) or **2** inversions (`[1, 5, 3, 4, 2, 6]`: `5 > 3` and `4 > 2`).
2. **Data structure:** Morris inorder traversal for $O(1)$ space, tracking `prev`, `first`, `second`.
3. **Algorithm sketch:** Whenever `prev != null && prev.val > cur.val`, set `if (first == null) first = prev;` and **always** update `second = cur;`. After traversal, swap `first.val` and `second.val`.

</details>

**Approach:**  
In a sorted inorder sequence, swapping two elements at indices $i < j$:
- If $j = i + 1$ (adjacent), there is one inversion `prev > cur`, so `first = prev` and `second = cur`.
- If $j > i + 1$ (non-adjacent), there are two inversions: the first (`a[i] > a[i+1]`) sets `first = a[i]` and temporarily `second = a[i+1]`; the second (`a[j-1] > a[j]`) keeps `first` unchanged and overwrites `second = a[j]`.
Running this inside Morris inorder completes in $O(N)$ time and $O(1)$ space.

```java
// dsa/problems/trees/RecoverSwappedBst.java
public void recoverTree(TreeNode root) {
    TreeNode first = null, second = null, prev = null;
    TreeNode cur = root;
    while (cur != null) {
        if (cur.left == null) {
            if (prev != null && prev.val > cur.val) {
                if (first == null) first = prev;
                second = cur;
            }
            prev = cur;
            cur = cur.right;
        } else {
            TreeNode pred = cur.left;
            while (pred.right != null && pred.right != cur) pred = pred.right;
            if (pred.right == null) {
                pred.right = cur;
                cur = cur.left;
            } else {
                pred.right = null;
                if (prev != null && prev.val > cur.val) {
                    if (first == null) first = prev;
                    second = cur;
                }
                prev = cur;
                cur = cur.right;
            }
        }
    }
    if (first != null && second != null) {
        int tmp = first.val;
        first.val = second.val;
        second.val = tmp;
    }
}
```

**Dry Run:**  
On inorder `[1, 5, 3, 4, 2, 6]` (swapped `5` and `2`):
1. `prev = 5, cur = 3` (`5 > 3`): `first = 5, second = 3`.
2. `prev = 3, cur = 4` (`3 < 4`): ok.
3. `prev = 4, cur = 2` (`4 > 2`): `first` stays `5`, `second` updates to `2`.
4. Swap `first.val` (`5`) and `second.val` (`2`) -> `[1, 2, 3, 4, 5, 6]`.

**Complexity:**
- **Time:** $O(N)$ — Morris inorder traverses each edge at most 3 times.
- **Space:** $O(1)$ — constant pointer variables.

**Edge Cases Checklist:**
- [x] Adjacent swap in inorder (1 inversion)
- [x] Non-adjacent swap in inorder (2 inversions)
- [x] `first == null` guard so `first` is only assigned on the *first* inversion

**Follow-Up Variations:**
- *O(H) space version:* Use iterative `ArrayDeque` inorder with the exact same `prev`/`first`/`second` logic.

**Also Solve:** [$O(1)$-Space Inorder Traversal (Morris Threading)](./00-binary-tree-traversals.md#problem-4-o1-space-inorder-traversal-morris-threading-medium--pattern-morris-inorder)

**Verified:** Unit tests (`2` cases) + randomized swap-and-recover stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~0.55 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Checking only `node.left.val < node.val < node.right.val` | False `true` when deeper descendants violate ancestor bounds | Propagate `(lo, hi)` bounds top-down |
| Using `Integer.MIN_VALUE` / `Integer.MAX_VALUE` as BST bounds | Fails when tree contains `Integer.MIN_VALUE` or `MAX_VALUE` | Use `long` (`Long.MIN_VALUE`, `Long.MAX_VALUE`) |
| Breaking out of `recoverTree` on the first inversion | Fails for non-adjacent swaps (2 inversions) | Always finish full inorder traversal and overwrite `second = cur` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does BST deletion use the inorder successor (or predecessor) for a 2-child node?</summary>

The inorder successor `succ` is the smallest key in `node.right` (guaranteed to have `succ.left == null`), and the inorder predecessor is the largest key in `node.left` (guaranteed to have `pred.right == null`). Both sit adjacent to `node.val` in sorted order, so promoting either preserves the BST invariant while reducing the remaining deletion to an easy 0-or-1-child case.

</details>

<details>
<summary>2. What is the worst-case time of BST search, insert, and delete on an unbalanced BST?</summary>

$O(N)$ when keys are inserted in sorted or reverse-sorted order (forming a skewed chain of height $N$). Balanced BSTs like AVL or Red-Black trees (`java.util.TreeMap`) enforce $H = O(\log N)$ via rotations.

</details>

## 10. Quick Revise Card
- **Recognise:** `long` `(lo, hi)` validation, $O(H)$ iterative search/insert/successor, 3-case delete, Morris `prev > cur` recovery.
- **Core Template (~10 lines):**
```java
// dsa/templates/QuickValidateBst.java
boolean validate(TreeNode node, long lo, long hi) {
    if (node == null) return true;
    if (node.val <= lo || node.val >= hi) return false;
    return validate(node.left, lo, node.val) && validate(node.right, node.val, hi);
}
```
- **Complexity:** Time $O(H)$ single-path ops, $O(N)$ validation/recovery | Space $O(1)$ iterative/Morris, $O(H)$ recursive
- **Three Pitfalls:** (1) Local-only BST check (2) `int` bounds failing on `Integer.MIN_VALUE` (3) Stopping early on first inversion in `recoverTree`
- **60-Second Spoken Recap:** "BST validation must pass `(lo, hi)` `long` bounds down the tree rather than checking immediate children. Search, insertion, and inorder successor run iteratively in $O(H)$ time and $O(1)$ space. Deletion handles 0/1-child bypass and replaces 2-child nodes with their inorder successor. Finally, Morris inorder recovers two swapped BST nodes in $O(1)$ space by capturing the first and last inversion."
- **Flashcards:**
  - **Q1:** Why use `long` bounds in `isValidBST`? **A1:** So `Integer.MIN_VALUE` and `Integer.MAX_VALUE` are strictly inside `(Long.MIN_VALUE, Long.MAX_VALUE)`.
  - **Q2:** In `inorderSuccessor(root, key)`, which way do you go when `cur.val > key`? **A2:** Save `ans = cur.val` and go `cur = cur.left`.
  - **Q3:** How many children can the inorder successor of a 2-child node have on its left? **A3:** Zero (`succ.left == null`).
  - **Q4:** How many inversions appear in inorder when two non-adjacent BST nodes are swapped? **A4:** Two (`first` from the 1st inversion's `prev`, `second` from the 2nd inversion's `cur`).
  - **Q5:** What is the space complexity of iterative BST insertion? **A5:** $O(1)$.

## 11. Further Reading
- [Module 12.06: BST Iterators & Augmentation](./06-bst-iterators-and-augmentation.md)
- [Module 12.08: Balanced Trees (AVL & Red-Black Concepts)](./08-balanced-trees-avl-and-red-black-concepts.md)

---

**Navigation:** [<- Previous](./04-lowest-common-ancestor.md) | [Module Index](./README.md) | [Next ->](./06-bst-iterators-and-augmentation.md)
