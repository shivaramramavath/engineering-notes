# Lowest Common Ancestor (LCA)

> Find the deepest shared ancestor of two or more nodes across BSTs, general binary trees, parent-pointer trees, optional-target trees, and deepest-leaf subtrees.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [Binary Tree Traversals](./00-binary-tree-traversals.md), [DFS Path Problems](./02-dfs-path-problems.md) |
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
- **Definition:** The Lowest Common Ancestor (LCA) of nodes $p$ and $q$ in a rooted tree is the deepest node $u$ that has both $p$ and $q$ as descendants (where a node is considered a descendant of itself).
- **Problem-Statement Signals:**
  - *"LCA in a BST"* -> Follow the split point where `p` and `q` diverge to opposite sides of `cur.val` in $O(H)$ time, $O(1)$ space.
  - *"LCA in a binary tree (targets exist)"* -> Postorder bubble-up returning `root` when both sides return non-null.
  - *"Nodes have `parent` pointers, no `root` given"* -> Linked-list two-pointer intersection in $O(H)$ time, $O(1)$ space.
  - *"Targets might not exist"* -> Do **not** short-circuit early at `p` or `q`; traverse the whole tree and track found flags.

## 2. Core Idea & Intuition
Every LCA algorithm answers one question: *where do the paths from `root` to `p` and `root` to `q` last coincide?*
- In a **BST**, ordering tells us whether both lie left (`p < cur && q < cur`), both lie right (`p > cur && q > cur`), or they split at `cur`!
- In a **general binary tree**, a postorder DFS returns whichever of `{p, q, LCA}` is found in each subtree. The unique node where `left != null && right != null` is the LCA.

```
        6
       / \
      2   8        LCA(2, 8) = 6  (2 < 6 < 8 -> split at 6)
     / \           LCA(3, 5) = 4  (both < 6, both > 2 -> split at 4)
    0   4
       / \
      3   5
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `dsa.Toolbox.TreeNode` | Standard tree node (`val`, `left`, `right`) | $O(1)$ | Compare references (`==`) when `p`, `q` are `TreeNode`s, or `.val` when unique ints |
| `int[] found` bitmask | Tracks whether both `p` (`1`) and `q` (`2`) exist | $O(1)$ | Must visit both subtrees even after seeing `p` or `q` |
| `record Result(TreeNode lca, int depth)` | Clean Java 17 postorder return tuple | $O(1)$ | Avoids `Object[]` casts |

## 4. The Template(s)
```java
// dsa/templates/LcaTemplates.java
import dsa.Toolbox.TreeNode;

public final class LcaTemplates {
    private LcaTemplates() {}

    // 1. BST LCA (O(H) time, O(1) space)
    public static TreeNode lcaBST(TreeNode root, int p, int q) {
        TreeNode cur = root;
        while (cur != null) {
            if (p < cur.val && q < cur.val) cur = cur.left;
            else if (p > cur.val && q > cur.val) cur = cur.right;
            else return cur;
        }
        return null;
    }

    // 2. General Binary Tree LCA (targets guaranteed present)
    public static TreeNode lcaBinaryTree(TreeNode root, TreeNode p, TreeNode q) {
        if (root == null || root == p || root == q) return root;
        TreeNode left = lcaBinaryTree(root.left, p, q);
        TreeNode right = lcaBinaryTree(root.right, p, q);
        if (left != null && right != null) return root;
        return left != null ? left : right;
    }
}
```

## 5. Variations & How the Template Changes
- **Targets May Be Absent:** Recurse into `left` and `right` *before* checking `node.val == p || node.val == q` so the second target is still discovered if it sits inside the first target's subtree.
- **Many Queries ($Q \le 10^5$):** Preprocess Euler tour + RMQ or Binary Lifting (`09-binary-lifting-and-tree-ancestors.md`) for $O(\log N)$ or $O(1)$ per query.

## 6. Complexity Analysis
| Variant | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **BST LCA (Iterative)** | $O(H)$ | $O(1)$ | $O(\log N)$ balanced, $O(N)$ skewed |
| **General Binary Tree LCA** | $O(N)$ | $O(H)$ | Single postorder traversal |
| **Parent-Pointer Two-Pointer** | $O(H)$ | $O(1)$ | Zero extra memory |
| **Deepest Leaves LCA** | $O(N)$ | $O(H)$ | Single postorder returning `(lca, depth)` |

## 7. Practice Problems

### Problem 1: LCA in a Binary Search Tree (`Easy` | Pattern: `BST Property LCA`)

> **See also:** LeetCode 235 (Lowest Common Ancestor of a Binary Search Tree)

**Statement:**  
Given the `root` of a strict Binary Search Tree with unique values and two integers `p` and `q` guaranteed to exist in the tree, return their Lowest Common Ancestor node in $O(H)$ time and $O(1)$ auxiliary space.

**Examples:**
- **Example 1:** `root = [6, 2, 8, 0, 4, 7, 9, null, null, 3, 5]`, `p = 2`, `q = 8` -> `6` (*Explanation: `2 < 6 < 8`, so they diverge at `6`.*)
- **Example 2:** `root = [6, 2, 8, 0, 4, 7, 9, null, null, 3, 5]`, `p = 2`, `q = 4` -> `2` (*Explanation: `2` is an ancestor of `4`.*)

**Constraints:**
- $1 \le N \le 10^5$
- All node values are unique; `p` and `q` exist in the BST

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A BST orders keys left `< cur <` right.
2. **Data structure:** Single `TreeNode cur` pointer in a `while` loop.
3. **Algorithm sketch:** If both `p, q < cur.val`, go left; if both `p, q > cur.val`, go right; otherwise `cur` is the split point (or equals `p` or `q`), so return `cur`.

</details>

**Approach:**  
As long as `p` and `q` lie on the *same* side of `cur.val`, their LCA must lie deeper in that subtree. The very first node where they no longer lie on the same side—either because one is `< cur.val` and the other `> cur.val`, or because `cur.val` equals `p` or `q`—is their LCA.

```java
// dsa/problems/trees/LcaBst.java
public TreeNode lcaBST(TreeNode root, int p, int q) {
    TreeNode cur = root;
    while (cur != null) {
        if (p < cur.val && q < cur.val) {
            cur = cur.left;
        } else if (p > cur.val && q > cur.val) {
            cur = cur.right;
        } else {
            return cur;
        }
    }
    return null;
}
```

**Dry Run:**  
On `root = 6`, `p = 3`, `q = 5`:
1. `cur = 6`: both `3, 5 < 6` -> `cur = 2`.
2. `cur = 2`: both `3, 5 > 2` -> `cur = 4`.
3. `cur = 4`: `3 < 4 < 5` -> return `4`.

**Complexity:**
- **Time:** $O(H)$ — descends at most one root-to-leaf path.
- **Space:** $O(1)$ — iterative loop.

**Edge Cases Checklist:**
- [x] `p == q` returns that node
- [x] One target is an ancestor of the other (`p = 2, q = 4` -> `2`)
- [x] Balanced $N = 10^5$ runs in $\sim 17$ steps

**Follow-Up Variations:**
- *Targets not guaranteed to exist:* Verify `contains(cur, p) && contains(cur, q)` from the candidate `cur`.

**Also Solve:** [Iterative Search & Insertion in a BST](./05-bst-operations-and-validation.md#problem-1-iterative-search--insertion-in-a-bst-easy--pattern-bst-search--insert)

**Verified:** Unit tests (`2` cases) + randomized path-comparison stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `< 0.1 ms` / `0.01 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: LCA in a General Binary Tree (`Medium` | Pattern: `Postorder Binary Tree LCA`)

> **See also:** LeetCode 236 (Lowest Common Ancestor of a Binary Tree)

**Statement:**  
Given the `root` of a binary tree and two nodes `p` and `q` guaranteed to exist in the tree, return their Lowest Common Ancestor.

**Examples:**
- **Example 1:** `root = [3, 5, 1, 6, 2, 0, 8, null, null, 7, 4]`, `p = 5`, `q = 1` -> `3` (*Explanation: `5` is in left subtree, `1` is in right subtree.*)
- **Example 2:** `root = [3, 5, 1, 6, 2, 0, 8, null, null, 7, 4]`, `p = 5`, `q = 4` -> `5` (*Explanation: `5` is an ancestor of `4`.*)

**Constraints:**
- $1 \le N \le 10^5$
- `p` and `q` are valid nodes in the tree

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Ask each subtree: "Do you contain `p`, `q`, or their LCA?"
2. **Data structure:** Postorder recursion.
3. **Algorithm sketch:** Base case `root == null || root == p || root == q` returns `root`. Otherwise recurse `left` and `right`; if both are non-null, return `root`; else return whichever is non-null.

</details>

**Approach:**  
If `root == p` or `root == q`, we can immediately return `root` because `p` and `q` are guaranteed to exist: even if the other target sits inside `root`'s subtree, `root` *is* the LCA; if the other target sits elsewhere, `root` signals its presence upward to the true LCA where `left != null && right != null`.

```java
// dsa/problems/trees/LcaBinaryTree.java
public TreeNode lcaBinaryTree(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    TreeNode left = lcaBinaryTree(root.left, p, q);
    TreeNode right = lcaBinaryTree(root.right, p, q);
    if (left != null && right != null) return root;
    return left != null ? left : right;
}
```

**Dry Run:**  
On `p = 5, q = 4`:
1. At `3`: `left = lca(5, 5, 4)` immediately returns `5`.
2. `right = lca(1, 5, 4)` returns `null`.
3. `left != null && right == null` -> returns `5`.

**Complexity:**
- **Time:** $O(N)$ — visits each node at most once.
- **Space:** $O(H)$ — recursion stack.

**Edge Cases Checklist:**
- [x] `p == q`
- [x] One node is an ancestor of the other
- [x] Nodes at opposite ends of the tree

**Follow-Up Variations:**
- *Distance between `p` and `q`:* Find `lca = lcaBinaryTree(root, p, q)`, then `depth(p) + depth(q) - 2 * depth(lca)`.

**Also Solve:** [LCA When Targets May Be Absent](#problem-4-lca-when-targets-may-be-absent-medium--pattern-optional-existence-lca)

**Verified:** Unit tests (`2` cases) + randomized path-comparison stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~0.22 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: LCA with Parent Pointers ($O(1)$ Space) (`Medium` | Pattern: `Parent-Pointer Two-Pointer`)

> **See also:** LeetCode 1650 (Lowest Common Ancestor of a Binary Tree III)

**Statement:**  
Given two nodes `p` and `q` in a binary tree where every node has `left`, `right`, and `parent` pointers (`root.parent == null`), find their Lowest Common Ancestor **without** being given `root`, using $O(1)$ extra space.

**Examples:**
- **Example 1:** `p = 5` (depth 1), `q = 4` (depth 3, under `5`) -> `5` (*Explanation: Two pointers align after switching heads.*)
- **Example 2:** `p = 6` (depth 2), `q = 8` (depth 2) -> `3` (*Explanation: Both reach `3` at the same step.*)

**Constraints:**
- $1 \le N \le 10^5$
- `p` and `q` belong to the same tree

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Walking up `parent` pointers from `p` and `q` is identical to finding the intersection of two singly linked lists!
2. **Data structure:** Two `PNode` pointers `a = p`, `b = q` (no `HashSet`).
3. **Algorithm sketch:** Loop `while (a != b)`: advance `a = (a == null) ? q : a.parent` and `b = (b == null) ? p : b.parent`.

</details>

**Approach:**  
Let $d_p$ be the distance from `p` to the LCA, $d_q$ from `q` to the LCA, and $c$ from the LCA to `root` (including `null`). Pointer `a` travels $d_p + c + d_q$ steps and pointer `b` travels $d_q + c + d_p$ steps—both arrive at the exact same LCA node simultaneously in $O(H)$ time and $O(1)$ space.

```java
// dsa/problems/trees/LcaWithParent.java
public PNode lcaWithParent(PNode p, PNode q) {
    PNode a = p;
    PNode b = q;
    while (a != b) {
        a = (a == null) ? q : a.parent;
        b = (b == null) ? p : b.parent;
    }
    return a;
}
```

**Dry Run:**  
If `p` is at depth 1 and `q` is at depth 3 under `5`:
- `a` goes `5 -> 3 -> null -> 4 -> 2 -> 5`.
- `b` goes `4 -> 2 -> 5 -> 3 -> null -> 5`.
- Both meet at `5`!

**Complexity:**
- **Time:** $O(H)$ — each pointer traverses at most $H_p + H_q + 2$ steps.
- **Space:** $O(1)$ — two pointers only.

**Edge Cases Checklist:**
- [x] `p == q` (loop terminates immediately)
- [x] `p` is `root` (`p.parent == null`)
- [x] Equal-depth nodes (meet on first pass without switching)

**Follow-Up Variations:**
- *Two nodes might be in different trees:* Check if both reach the same root before switching, or track switch count $\le 1$.

**Also Solve:** [LCA in a General Binary Tree](#problem-2-lca-in-a-general-binary-tree-medium--pattern-postorder-binary-tree-lca)

**Verified:** Unit tests (`2` cases) + randomized `HashSet` stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `< 0.1 ms` / `0.01 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: LCA When Targets May Be Absent (`Medium` | Pattern: `Optional Existence LCA`)

> **See also:** LeetCode 1644 (Lowest Common Ancestor of a Binary Tree II)

**Statement:**  
Given the `root` of a binary tree with unique values and two integers `p` and `q` that **may or may not** exist in the tree, return their LCA node if **both** `p` and `q` exist in the tree, or `null` otherwise.

**Examples:**
- **Example 1:** `root = [6, 2, 8, 0, 4]`, `p = 2`, `q = 99` -> `null` (*Explanation: `99` is not in the tree.*)
- **Example 2:** `root = [6, 2, 8, 0, 4]`, `p = 2`, `q = 4` -> `2` (*Explanation: Both `2` and `4` exist, and `2` is their LCA.*)

**Constraints:**
- $0 \le N \le 10^5$
- All node values are unique

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The standard Problem 2 template short-circuits when `root == p`, which would miss checking if `q` actually exists!
2. **Data structure:** Postorder DFS + `int[] found = {0}` bitmask (`1` for `p`, `2` for `q`).
3. **Algorithm sketch:** Recurse into `left` and `right` **first**, then check `node.val == p || node.val == q` to set bits in `found[0]`. Return `cand` only if `found[0] == 3`.

</details>

**Approach:**  
By recursing into `left` and `right` *before* testing `node.val == p || node.val == q`, every node in the tree is visited so `found[0]` accurately records whether both `p` and `q` are present (even if `q` is inside `p`'s subtree). Returning `found[0] == 3 ? cand : null` handles missing targets cleanly in one pass.

```java
// dsa/problems/trees/LcaOptionalTargets.java
public TreeNode lcaOptional(TreeNode root, int p, int q) {
    int[] found = {0}; // bit 1 for p, bit 2 for q
    TreeNode cand = dfs(root, p, q, found);
    return found[0] == 3 ? cand : null;
}

private TreeNode dfs(TreeNode node, int p, int q, int[] found) {
    if (node == null) return null;
    TreeNode left = dfs(node.left, p, q, found);
    TreeNode right = dfs(node.right, p, q, found);
    if (node.val == p || node.val == q) {
        if (node.val == p) found[0] |= 1;
        if (node.val == q) found[0] |= 2;
        return node;
    }
    if (left != null && right != null) return node;
    return left != null ? left : right;
}
```

**Dry Run:**  
On `root = [6, 2, 8, 0, 4]`, `p = 2`, `q = 99`:
- `2` sets `found[0] = 1` and returns `2`. `99` is never seen, so `found[0] == 1 != 3` -> returns `null`.

**Complexity:**
- **Time:** $O(N)$ — full postorder traversal.
- **Space:** $O(H)$ — recursion stack.

**Edge Cases Checklist:**
- [x] Neither `p` nor `q` exists
- [x] Only one of `p` or `q` exists
- [x] `p == q` and exists in tree (`found[0] |= 1 | 2 == 3`)

**Follow-Up Variations:**
- *LCA of $K$ targets:* Track `count` of matched targets in `Set<Integer> targets`; return `cand` when `count == targets.size()`.

**Also Solve:** [LCA in a General Binary Tree](#problem-2-lca-in-a-general-binary-tree-medium--pattern-postorder-binary-tree-lca)

**Verified:** Unit tests (`2` cases) + randomized path-comparison stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~0.21 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: LCA of All Deepest Leaves (`Hard` | Pattern: `Postorder Subtree-Depth LCA`)

> **See also:** LeetCode 1123 (Lowest Common Ancestor of Deepest Leaves)

**Statement:**  
Given the `root` of a binary tree, return the Lowest Common Ancestor of **all** nodes that have the maximum depth in the tree. If there is a unique deepest leaf, that leaf itself is the answer.

**Examples:**
- **Example 1:** `root = [6, 2, 8, 0, 4, 7, 9, null, null, 3, 5]` -> `4` (*Explanation: Deepest leaves are `3` and `5` at depth 3; their LCA is `4`.*)
- **Example 2:** `root = [1]` -> `1` (*Explanation: Single node is the unique deepest leaf.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A node is the LCA of all deepest leaves in its subtree iff its left and right subtrees have the **same** maximum height!
2. **Data structure:** Postorder DFS returning `(TreeNode lca, int depth)`.
3. **Algorithm sketch:** If `l.depth > r.depth`, the deepest leaves all live on the left, so return `(l.lca, l.depth + 1)`. If `r.depth > l.depth`, return `(r.lca, r.depth + 1)`. If equal, `node` itself is the LCA: return `(node, l.depth + 1)`.

</details>

**Approach:**  
In a single postorder pass, each subtree reports `(lca, height)`. Whenever one child subtree is strictly deeper than the other, all deepest leaves in the combined subtree must reside in that deeper child, so its `lca` propagates unchanged. Only when both children have equal height do deepest leaves exist on both sides, making the current `node` their new LCA.

```java
// dsa/problems/trees/LcaDeepestLeaves.java
public TreeNode lcaDeepestLeaves(TreeNode root) {
    record Result(TreeNode lca, int depth) {}
    return new Object() {
        Result dfs(TreeNode n) {
            if (n == null) return new Result(null, 0);
            Result l = dfs(n.left);
            Result r = dfs(n.right);
            if (l.depth() > r.depth()) return new Result(l.lca(), l.depth() + 1);
            if (r.depth() > l.depth()) return new Result(r.lca(), r.depth() + 1);
            return new Result(n, l.depth() + 1);
        }
    }.dfs(root).lca();
}
```

**Dry Run:**  
On `[6, 2, 8, 0, 4, 7, 9, null, null, 3, 5]`:
- `3` -> `(3, 1)`, `5` -> `(5, 1)` -> at `4`: equal depth `1 == 1` -> `(4, 2)`.
- `0` -> `(0, 1)`, `4` -> `(4, 2)` -> at `2`: `r > l` -> `(4, 3)`.
- `8` has depth `2` (`(8, 2)`). At `6`: `l.depth (3) > r.depth (2)` -> `(4, 4)`. Returns `4`.

**Complexity:**
- **Time:** $O(N)$ — single postorder pass.
- **Space:** $O(H)$ — recursion stack.

**Edge Cases Checklist:**
- [x] `root == null` returns `null`
- [x] Unique deepest leaf returns that leaf itself
- [x] Complete tree returns `root`

**Follow-Up Variations:**
- *Two-pass BFS + LCA:* Find the first and last nodes of the last BFS level and return `lcaBinaryTree(root, first, last)`.

**Also Solve:** [Maximum Path Sum Between Any Two Nodes](./02-dfs-path-problems.md#problem-5-maximum-path-sum-between-any-two-nodes-hard--pattern-postorder-max-gain-dfs)

**Verified:** Unit tests (`2` cases) + randomized BFS+LCA stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~1.07 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Short-circuiting `if (root == p)` when targets may be absent | Misses checking if `q` exists | Recurse `left` and `right` *before* checking `node.val == p` |
| Using `HashSet` in parent-pointer LCA | $O(H)$ extra space instead of $O(1)$ | Use two-pointer head-switching loop |
| Comparing `cur.val` with `==` on `Integer` objects | Fails outside `[-128, 127]` | Use primitive `int` or `.equals()` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Problem 2 short-circuit at root == p whereas Problem 4 cannot?</summary>

In Problem 2, both `p` and `q` are guaranteed to exist in the tree. If `q` is inside `p`'s subtree, `p` is the LCA anyway; if `q` is elsewhere, `p` simply needs to return itself upward. In Problem 4, `q` might not exist anywhere in the tree, so returning early at `p` would skip searching `p`'s subtree for `q`.

</details>

<details>
<summary>2. How would you handle 100,000 LCA queries on a static tree of 100,000 nodes?</summary>

Running $O(N)$ per query would take $O(NQ) = 10^{10}$ operations. Instead, preprocess the tree with **Binary Lifting** (`up[k][v]`) or **Euler Tour + RMQ** in $O(N \log N)$ time so each LCA query answers in $O(\log N)$ or $O(1)$.

</details>

## 10. Quick Revise Card
- **Recognise:** BST split (`O(H)`), general postorder (`left != null && right != null`), parent two-pointer (`O(1)` space), deepest leaves (`l.depth == r.depth`).
- **Core Template (~10 lines):**
```java
// dsa/templates/QuickLca.java
TreeNode lca(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    TreeNode l = lca(root.left, p, q);
    TreeNode r = lca(root.right, p, q);
    if (l != null && r != null) return root;
    return l != null ? l : r;
}
```
- **Complexity:** Time $O(N)$ general, $O(H)$ BST/parent | Space $O(H)$ recursive, $O(1)$ iterative BST/parent
- **Three Pitfalls:** (1) Short-circuiting when targets may be absent (2) `O(H)` `HashSet` when `O(1)` two-pointer works (3) Recursive BST LCA when iterative is `O(1)` space
- **60-Second Spoken Recap:** "In a BST, LCA is the first node where `p` and `q` diverge, found iteratively in $O(H)$ time and $O(1)$ space. In a general binary tree, postorder DFS bubbles up matches and returns `root` where both subtrees are non-null—unless targets may be absent, in which case we must traverse both subtrees first to verify both exist. With parent pointers, two-pointer head-switching finds the LCA in $O(1)$ space."
- **Flashcards:**
  - **Q1:** What is the space complexity of iterative BST LCA? **A1:** $O(1)$.
  - **Q2:** When does `lcaBinaryTree` return `root`? **A2:** When `root == p`, `root == q`, or `left != null && right != null`.
  - **Q3:** How do you find LCA with `parent` pointers in $O(1)$ space? **A3:** Advance `a` and `b`, switching `a == null ? q : a.parent` and `b == null ? p : b.parent`.
  - **Q4:** In `lcaDeepestLeaves`, when is `node` the LCA? **A4:** When `left.depth == right.depth`.
  - **Q5:** What if `p` or `q` might be missing from the tree? **A5:** Traverse the full tree (recurse before matching) and verify a `found` bitmask equals `3`.

## 11. Further Reading
- [Module 12.09: Binary Lifting & Tree Ancestors](./09-binary-lifting-and-tree-ancestors.md)

---

**Navigation:** [<- Previous](./03-tree-construction-and-serialisation.md) | [Module Index](./README.md) | [Next ->](./05-bst-operations-and-validation.md)
