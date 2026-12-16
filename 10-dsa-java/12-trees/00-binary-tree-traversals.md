# Binary Tree Traversals (Recursive, Iterative, Morris)

> Visit every node in preorder, inorder, or postorder using the call stack, an explicit `ArrayDeque`, or $O(1)$ extra space via Morris threading.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [Shared Toolbox (`TreeNode`)](../01-java-toolbox/00-shared-classes.md), [Stacks & Queues (`ArrayDeque`)](../02-java-collections/README.md), [Recursion Basics](../15-recursion-and-backtracking/README.md) |
| **Estimated Time** | 45–60 min |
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
- **Definition:** Depth-First Search (DFS) on a binary tree visits each node in one of three canonical orders:
  - **Preorder (`N-L-R`):** Process node, then left subtree, then right subtree.
  - **Inorder (`L-N-R`):** Process left subtree, then node, then right subtree (yields sorted order on a BST).
  - **Postorder (`L-R-N`):** Process left subtree, then right subtree, then node (ideal for bottom-up cleanup/DP).
- **Problem-Statement Signals:**
  - *"Return the traversal without recursion"* -> explicit `ArrayDeque` simulating the call stack.
  - *"Use $O(1)$ auxiliary space"* -> Morris traversal (temporary threaded links to inorder predecessors).
  - *Constraint cue:* Skewed trees of $N = 10^5$ nodes will overflow the JVM call stack (`StackOverflowError` around depth $\sim 10^4$), requiring iterative `ArrayDeque` or Morris traversal.

## 2. Core Idea & Intuition
Every binary tree node is visited up to three times during a DFS: on arrival (Preorder), between its left and right subtrees (Inorder), and after both subtrees finish (Postorder).
- **Recursive DFS** delegates state to the JVM call stack.
- **Iterative DFS** replaces the call stack with `Deque<TreeNode> stack = new ArrayDeque<>()`, giving heap-allocated $O(H)$ memory that never throws `StackOverflowError`.
- **Morris Traversal** eliminates even the $O(H)$ stack by temporarily pointing the rightmost node of `cur.left` (its inorder predecessor) back to `cur` so we can return to `cur` without a stack, then restoring `pred.right = null` on the second visit.

```
        1
       / \
      2   3        Preorder  : 1, 2, 4, 5, 3
     / \           Inorder   : 4, 2, 5, 1, 3
    4   5          Postorder : 4, 5, 2, 3, 1

Morris Threading at cur = 1:
  pred = rightmost(1.left) = 5
  1st visit to 5: 5.right = 1  (thread created, move cur = 2)
  2nd visit to 5: 5.right == 1 -> restore 5.right = null, emit 1, move cur = 3
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `dsa.Toolbox.TreeNode` | Standard binary tree node (`val`, `left`, `right`) | $O(1)$ | Always guard `node == null` before dereferencing |
| `ArrayDeque<TreeNode>` | Explicit LIFO stack (`push`, `pop`, `peek`) | $O(1)$ amortized | Never use legacy `java.util.Stack` (synchronized); `push`/`pop` throw on `null` elements |
| `ArrayList<Integer>` | Collects traversal output | $O(1)$ amortized `add` | Excluded from auxiliary space when counting traversal working memory |

## 4. The Template(s)
```java
// dsa/templates/BinaryTreeTraversals.java
import dsa.Toolbox.TreeNode;
import java.util.*;

public final class BinaryTreeTraversals {
    private BinaryTreeTraversals() {}

    public static List<Integer> preorderIterative(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (root == null) return res;
        Deque<TreeNode> stack = new ArrayDeque<>();
        stack.push(root);
        while (!stack.isEmpty()) {
            TreeNode cur = stack.pop();
            res.add(cur.val);
            if (cur.right != null) stack.push(cur.right); // push right first
            if (cur.left != null) stack.push(cur.left);   // so left pops first
        }
        return res;
    }

    public static List<Integer> inorderIterative(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        Deque<TreeNode> stack = new ArrayDeque<>();
        TreeNode cur = root;
        while (cur != null || !stack.isEmpty()) {
            while (cur != null) {
                stack.push(cur);
                cur = cur.left;
            }
            cur = stack.pop();
            res.add(cur.val);
            cur = cur.right;
        }
        return res;
    }

    public static List<Integer> postorderIterative(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        Deque<TreeNode> stack = new ArrayDeque<>();
        TreeNode cur = root, prev = null;
        while (cur != null || !stack.isEmpty()) {
            while (cur != null) {
                stack.push(cur);
                cur = cur.left;
            }
            TreeNode peek = stack.peek();
            if (peek.right != null && peek.right != prev) {
                cur = peek.right;
            } else {
                res.add(peek.val);
                prev = stack.pop();
            }
        }
        return res;
    }

    public static List<Integer> morrisInorder(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        TreeNode cur = root;
        while (cur != null) {
            if (cur.left == null) {
                res.add(cur.val);
                cur = cur.right;
            } else {
                TreeNode pred = cur.left;
                while (pred.right != null && pred.right != cur) {
                    pred = pred.right;
                }
                if (pred.right == null) {
                    pred.right = cur;
                    cur = cur.left;
                } else {
                    pred.right = null;
                    res.add(cur.val);
                    cur = cur.right;
                }
            }
        }
        return res;
    }
}
```

## 5. Variations & How the Template Changes
- **Morris Preorder:** Emit `cur.val` when `pred.right == null` (before descending left) instead of when `pred.right == cur` (after returning from left).
- **Reverse-Preorder Postorder:** Perform `N-R-L` iterative preorder and reverse the result list (or `addFirst` into a `Deque<Integer>`). Simpler to write, but does not process nodes in true postorder online.
- **Controlled Iterator:** Pause `inorderIterative` after each `pop()` to implement an $O(H)$-space BST iterator (`next()` / `hasNext()`).

## 6. Complexity Analysis
| Method | Time | Auxiliary Space | Notes |
| :--- | :---: | :---: | :--- |
| **Recursive DFS** | $O(N)$ | $O(H)$ | Risk of `StackOverflowError` when $H > 10^4$ |
| **Iterative (`ArrayDeque`)** | $O(N)$ | $O(H)$ | $O(\log N)$ balanced, $O(N)$ skewed; heap-safe |
| **Morris Traversal** | $O(N)$ | $O(1)$ | Each edge traversed at most 3 times; temporarily mutates `right` pointers |

## 7. Practice Problems

### Problem 1: Preorder Traversal Without Recursion (`Easy` | Pattern: `Iterative Preorder`)

> **See also:** LeetCode 144 (Binary Tree Preorder Traversal)

**Statement:**  
Given the `root` of a binary tree, return a `List<Integer>` containing its node values in preorder (`root -> left -> right`) without using recursion.

**Examples:**
- **Example 1:** `root = [1, 2, 3, 4, 5, null, 6]` -> `[1, 2, 4, 5, 3, 6]` (*Explanation: Visit `1`, descend left to `2`, `4`, `5`, then right to `3`, `6`.*)
- **Example 2:** `root = []` -> `[]` (*Explanation: An empty tree produces an empty list.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Replace the call stack with an explicit LIFO stack.
2. **Data structure:** `Deque<TreeNode> stack = new ArrayDeque<>()`.
3. **Algorithm sketch:** Pop `cur`, record `cur.val`, push `cur.right` if non-null, then push `cur.left` if non-null so `left` is popped before `right`.

</details>

**Approach:**  
A recursive preorder processes `root`, then `root.left`, then `root.right`. Because a stack is LIFO, pushing `cur.right` before `cur.left` ensures `cur.left` sits on top and is processed immediately after `cur`. Using `ArrayDeque` avoids `Stack`'s synchronization overhead and handles $N = 10^5$ skewed trees without stack overflow.

```java
// dsa/problems/trees/IterativePreorder.java
public List<Integer> preorderIterative(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    if (root == null) return res;
    Deque<TreeNode> stack = new ArrayDeque<>();
    stack.push(root);
    while (!stack.isEmpty()) {
        TreeNode cur = stack.pop();
        res.add(cur.val);
        if (cur.right != null) stack.push(cur.right);
        if (cur.left != null) stack.push(cur.left);
    }
    return res;
}
```

**Dry Run:**  
On `[1, 2, 3, 4, 5, null, 6]`:
1. Stack `[1]` -> pop `1`, emit `1`, push `3`, `2`. Stack `[2, 3]`.
2. Pop `2`, emit `2`, push `5`, `4`. Stack `[4, 5, 3]`.
3. Pop `4`, emit `4`. Pop `5`, emit `5`. Pop `3`, emit `3`, push `6`. Pop `6`, emit `6`. Result: `[1, 2, 4, 5, 3, 6]`.

**Complexity:**
- **Time:** $O(N)$ — each node is pushed and popped exactly once.
- **Space:** $O(H)$ — stack holds at most $O(H)$ nodes ($O(N)$ worst-case skewed).

**Edge Cases Checklist:**
- [x] `root == null` returns empty list
- [x] Single-node tree
- [x] Left-skewed or right-skewed chain of length $10^5$

**Follow-Up Variations:**
- *N-ary tree preorder:* Push children in reverse order (`children.size() - 1` down to `0`).

**Also Solve:** [Level-by-Level Node Grouping](./01-level-order-and-bfs-on-trees.md#problem-1-level-by-level-node-grouping-easy--pattern-level-order-bfs)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~3.20 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Inorder Traversal with Explicit Stack (`Easy` | Pattern: `Iterative Inorder`)

> **See also:** LeetCode 94 (Binary Tree Inorder Traversal)

**Statement:**  
Given the `root` of a binary tree, return its node values in inorder (`left -> root -> right`) using an explicit `ArrayDeque` instead of recursion.

**Examples:**
- **Example 1:** `root = [1, 2, 3, 4, 5, null, 6]` -> `[4, 2, 5, 1, 3, 6]` (*Explanation: Leftmost `4`, then `2`, `5`, `1`, `3`, `6`.*)
- **Example 2:** `root = [10]` -> `[10]` (*Explanation: Single node returns `[10]`.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** You cannot emit a node until its entire left spine has been visited.
2. **Data structure:** `Deque<TreeNode>` + a `cur` pointer.
3. **Algorithm sketch:** Loop while `cur != null || !stack.isEmpty()`: walk `cur = cur.left` pushing every node, then pop, emit, and set `cur = cur.right`.

</details>

**Approach:**  
Maintain a cursor `cur` starting at `root`. The inner loop pushes the current left spine onto `stack`. Once `cur` hits `null`, the top of `stack` is the next inorder node: pop it, record its value, and pivot `cur = cur.right` to process its right subtree next.

```java
// dsa/problems/trees/IterativeInorder.java
public List<Integer> inorderIterative(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode cur = root;
    while (cur != null || !stack.isEmpty()) {
        while (cur != null) {
            stack.push(cur);
            cur = cur.left;
        }
        cur = stack.pop();
        res.add(cur.val);
        cur = cur.right;
    }
    return res;
}
```

**Dry Run:**  
On `[1, 2, 3, 4, 5, null, 6]`:
1. Push `1, 2, 4`. `cur == null`. Pop `4`, emit `4`, `cur = null`.
2. Pop `2`, emit `2`, `cur = 5`. Push `5`, pop `5`, emit `5`, `cur = null`.
3. Pop `1`, emit `1`, `cur = 3`. Push `3`, pop `3`, emit `3`, `cur = 6`. Push `6`, pop `6`, emit `6`.

**Complexity:**
- **Time:** $O(N)$ — every node is pushed and popped once.
- **Space:** $O(H)$ — explicit stack holds at most $H$ ancestors.

**Edge Cases Checklist:**
- [x] `root == null`
- [x] Purely left-skewed tree (stack grows to $N$)
- [x] Purely right-skewed tree (stack size never exceeds $1$)

**Follow-Up Variations:**
- *K-th smallest in a BST:* Stop early and return on the $K$-th pop in $O(H + K)$ time.

**Also Solve:** [Inorder Successor in a BST](./05-bst-operations-and-validation.md#problem-3-inorder-successor-in-a-bst-o1-space-medium--pattern-inorder-successor)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~7.00 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Single-Pass Iterative Postorder Traversal (`Medium` | Pattern: `Iterative Postorder`)

> **See also:** LeetCode 145 (Binary Tree Postorder Traversal)

**Statement:**  
Given the `root` of a binary tree, return its node values in postorder (`left -> right -> root`) using a single explicit `ArrayDeque` without reversing a preorder result.

**Examples:**
- **Example 1:** `root = [1, 2, 3, 4, 5, null, 6]` -> `[4, 5, 2, 6, 3, 1]` (*Explanation: Children are emitted before their parents.*)
- **Example 2:** `root = [1, null, 2, 3]` -> `[3, 2, 1]` (*Explanation: `3` then `2` then `1`.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** When returning to a node from its left child, you must still visit its right child before emitting the node.
2. **Data structure:** `Deque<TreeNode> stack` + `TreeNode prev` tracking the most recently emitted node.
3. **Algorithm sketch:** Peek at `stack.peek()`. If `peek.right != null && peek.right != prev`, descend into `peek.right`; otherwise emit `peek.val`, pop it, and set `prev = peek`.

</details>

**Approach:**  
Like iterative inorder, we first push the left spine onto `stack`. Before popping `peek = stack.peek()`, we check whether `peek` has an unvisited right subtree (`peek.right != null && peek.right != prev`). If so, we set `cur = peek.right` and leave `peek` on the stack. Otherwise, both subtrees are complete, so we emit `peek.val`, pop it, and update `prev`.

```java
// dsa/problems/trees/IterativePostorder.java
public List<Integer> postorderIterative(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode cur = root;
    TreeNode prev = null;
    while (cur != null || !stack.isEmpty()) {
        while (cur != null) {
            stack.push(cur);
            cur = cur.left;
        }
        TreeNode peek = stack.peek();
        if (peek.right != null && peek.right != prev) {
            cur = peek.right;
        } else {
            res.add(peek.val);
            prev = stack.pop();
        }
    }
    return res;
}
```

**Dry Run:**  
On `[1, 2, 3, 4, 5, null, 6]`:
1. Push `1, 2, 4`. `peek = 4`, `4.right == null` -> emit `4`, `prev = 4`.
2. `peek = 2`, `2.right = 5 != 4` -> `cur = 5`. Push `5`, emit `5`, `prev = 5`.
3. `peek = 2`, `2.right == prev (5)` -> emit `2`, `prev = 2`.
4. `peek = 1`, `1.right = 3 != 2` -> `cur = 3`. Push `3`, `3.right = 6` -> push `6`, emit `6`, emit `3`, emit `1`.

**Complexity:**
- **Time:** $O(N)$ — each node is pushed once, peeked at most twice, and popped once.
- **Space:** $O(H)$ — single stack of height $H$.

**Edge Cases Checklist:**
- [x] `root == null`
- [x] Nodes with only left or only right children
- [x] Skewed tree of size $10^5$

**Follow-Up Variations:**
- *Two-stack / reverse-preorder:* Push `root`, pop into a second stack/deque, push `left` then `right`; simpler, but uses $O(N)$ extra space.

**Also Solve:** [LCA in a General Binary Tree](./04-lowest-common-ancestor.md#problem-2-lca-in-a-general-binary-tree-medium--pattern-postorder-binary-tree-lca)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~4.88 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: $O(1)$-Space Inorder Traversal (Morris Threading) (`Medium` | Pattern: `Morris Inorder`)

> **See also:** LeetCode 94 (Binary Tree Inorder Traversal — Follow-up)

**Statement:**  
Given the `root` of a binary tree, return its inorder traversal using $O(1)$ auxiliary working memory (excluding the output list) and leave the tree's original pointer structure completely unmodified upon return.

**Examples:**
- **Example 1:** `root = [1, 2, 3, 4, 5, null, 6]` -> `[4, 2, 5, 1, 3, 6]` (*Explanation: Same inorder sequence, using temporary threads that are removed before returning.*)
- **Example 2:** `root = [2, 1, 3]` -> `[1, 2, 3]` (*Explanation: Thread `1.right = 2` is created, then cleared after visiting `1`.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $O(1)$ space forbids both recursion and an explicit stack.
2. **Data structure:** Temporary right-pointer threads to inorder predecessors.
3. **Algorithm sketch:** If `cur.left == null`, emit `cur.val` and go `cur.right`. Else find the rightmost node `pred` of `cur.left` (stopping if `pred.right == cur`). If `pred.right == null`, link `pred.right = cur` and go `cur.left`; else cut `pred.right = null`, emit `cur.val`, and go `cur.right`.

</details>

**Approach:**  
To return to `cur` after finishing `cur.left` without a stack, we link the rightmost node `pred` of `cur.left` (which otherwise has `pred.right == null`) to `cur`. When we later follow `pred.right` back to `cur`, we detect `pred.right == cur`, restore `pred.right = null`, emit `cur.val`, and move to `cur.right`. Because every edge is traversed at most once when finding `pred` and once when cutting the thread, total time is $O(N)$.

```java
// dsa/problems/trees/MorrisInorder.java
public List<Integer> morrisInorder(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    TreeNode cur = root;
    while (cur != null) {
        if (cur.left == null) {
            res.add(cur.val);
            cur = cur.right;
        } else {
            TreeNode pred = cur.left;
            while (pred.right != null && pred.right != cur) {
                pred = pred.right;
            }
            if (pred.right == null) {
                pred.right = cur;
                cur = cur.left;
            } else {
                pred.right = null;
                res.add(cur.val);
                cur = cur.right;
            }
        }
    }
    return res;
}
```

**Dry Run:**  
On `[2, 1, 3]`:
1. `cur = 2`, `pred = 1`, `1.right == null` -> set `1.right = 2`, `cur = 1`.
2. `cur = 1`, `1.left == null` -> emit `1`, `cur = 1.right = 2`.
3. `cur = 2`, `pred = 1`, `1.right == 2` -> set `1.right = null`, emit `2`, `cur = 3`.
4. `cur = 3`, `3.left == null` -> emit `3`, `cur = null`.

**Complexity:**
- **Time:** $O(N)$ — amortized $O(1)$ per node; each edge in the tree is traversed at most 3 times.
- **Space:** $O(1)$ — only `cur` and `pred` pointers beyond the output list.

**Edge Cases Checklist:**
- [x] `root == null`
- [x] Read-only / concurrent tree access (not safe if tree is read concurrently during traversal)
- [x] Tree structure verified identical after traversal

**Follow-Up Variations:**
- *Recover swapped BST:* Track `prev` during Morris inorder to find inverted pairs in $O(1)$ space.

**Also Solve:** [Recover BST with Two Swapped Nodes](./05-bst-operations-and-validation.md#problem-5-recover-bst-with-two-swapped-nodes-hard--pattern-swapped-pair-inorder-recovery)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test with post-traversal structural equality check (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~1.02 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: In-Place Right-Skewed Tree Flattening in $O(1)$ Extra Space (`Hard` | Pattern: `Morris Preorder Rewiring`)

> **See also:** LeetCode 114 (Flatten Binary Tree to Linked List)

**Statement:**  
Given the `root` of a binary tree, flatten it in-place into a right-skewed chain following preorder (`root -> left -> right`) order: every node's `left` pointer must be `null`, and its `right` pointer must point to the next node in preorder. Use $O(1)$ auxiliary space.

**Examples:**
- **Example 1:** `root = [1, 2, 5, 3, 4, null, 6]` -> `1 -> 2 -> 3 -> 4 -> 5 -> 6` (all `left == null`) (*Explanation: Preorder is `[1, 2, 3, 4, 5, 6]`.*)
- **Example 2:** `root = []` -> `[]` (*Explanation: Empty tree remains `null`.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** In preorder, the entire `cur.left` subtree comes immediately before `cur.right`.
2. **Data structure:** Find the rightmost node `pred` of `cur.left` — that is the last node visited in `cur.left`'s preorder!
3. **Algorithm sketch:** Splice `pred.right = cur.right`, move `cur.right = cur.left`, set `cur.left = null`, and advance `cur = cur.right`.

</details>

**Approach:**  
At any node `cur`, if `cur.left != null`, the last node visited in `cur.left` under preorder is the rightmost node `pred` of `cur.left`. Therefore, `cur.right` belongs immediately after `pred`. By setting `pred.right = cur.right`, moving `cur.left` to `cur.right`, and nulling `cur.left`, we preserve the exact preorder sequence while advancing `cur = cur.right` in $O(1)$ space.

```java
// dsa/problems/trees/FlattenTreeMorris.java
public void flatten(TreeNode root) {
    TreeNode cur = root;
    while (cur != null) {
        if (cur.left != null) {
            TreeNode pred = cur.left;
            while (pred.right != null) {
                pred = pred.right;
            }
            pred.right = cur.right;
            cur.right = cur.left;
            cur.left = null;
        }
        cur = cur.right;
    }
}
```

**Dry Run:**  
On `[1, 2, 5, 3, 4, null, 6]`:
1. `cur = 1`: `pred` of `2` is `4`. Link `4.right = 5`, `1.right = 2`, `1.left = null`. Advance `cur = 2`.
2. `cur = 2`: `pred` of `3` is `3`. Link `3.right = 4`, `2.right = 3`, `2.left = null`. Advance `cur = 3 -> 4 -> 5 -> 6 -> null`.

**Complexity:**
- **Time:** $O(N)$ — each node is visited by `cur` once and by `pred` at most once.
- **Space:** $O(1)$ — constant extra pointers.

**Edge Cases Checklist:**
- [x] `root == null`
- [x] Tree already right-skewed
- [x] Left-skewed chain of $10^5$ nodes

**Follow-Up Variations:**
- *Flatten to inorder doubly-linked list:* Use Morris inorder or reverse-inorder recursion.

**Also Solve:** [Reconstruct Binary Tree from Preorder & Inorder](./03-tree-construction-and-serialisation.md#problem-2-reconstruct-binary-tree-from-preorder--inorder-medium--pattern-preorder--inorder)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~0.29 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `java.util.Stack` | Unnecessary synchronization overhead | Always use `Deque<TreeNode> stack = new ArrayDeque<>()` |
| Pushing `left` before `right` in iterative preorder | Visits `root -> right -> left` | Push `right` first so `left` pops first |
| Forgetting `prev` check in iterative postorder | Infinite loop re-entering `peek.right` | Only enter `peek.right` when `peek.right != null && peek.right != prev` |
| Leaving Morris threads intact | Corrupted cyclic tree after traversal | Always reset `pred.right = null` when `pred.right == cur` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Morris traversal still run in O(N) time despite the inner while loop?</summary>

Each node's left subtree is searched along its right spine at most twice: once to create the thread (`pred.right = cur`) and once to remove it (`pred.right = null`). Every edge in the binary tree lies on at most one such right spine, so across the entire traversal the inner `while` loop executes $O(N)$ total steps.

</details>

<details>
<summary>2. Why prefer ArrayDeque over LinkedList or Stack for tree DFS?</summary>

`ArrayDeque` is backed by a resizable circular array with better cache locality and no per-node allocation. `Stack` extends `Vector` and synchronizes every `push`/`pop`. `LinkedList` allocates a wrapper node per push.

</details>

## 10. Quick Revise Card
- **Recognise:** Preorder/Inorder/Postorder without recursion (`ArrayDeque`) or $O(1)$ space (Morris).
- **Core Template (~10 lines):**
```java
// dsa/templates/QuickInorder.java
Deque<TreeNode> st = new ArrayDeque<>();
TreeNode cur = root;
while (cur != null || !st.isEmpty()) {
    while (cur != null) { st.push(cur); cur = cur.left; }
    cur = st.pop();
    res.add(cur.val);
    cur = cur.right;
}
```
- **Complexity:** Time $O(N)$ | Space $O(H)$ iterative, $O(1)$ Morris
- **Three Pitfalls:** (1) `Stack` instead of `ArrayDeque` (2) `left` pushed before `right` in preorder (3) forgetting `pred.right = null` in Morris
- **60-Second Spoken Recap:** "Recursive DFS takes $O(H)$ call-stack space and can overflow on $10^5$-deep skewed trees. Iterative DFS replaces the call stack with `ArrayDeque`: preorder pushes right then left; inorder walks left, pops, then goes right; postorder uses `prev` to avoid re-entering a finished right subtree. Morris threading achieves $O(1)$ auxiliary space by temporarily linking each node's inorder predecessor back to itself."
- **Flashcards:**
  - **Q1:** Which order do you push children in iterative preorder? **A1:** Right first, then left.
  - **Q2:** When is Morris traversal unsafe? **A2:** When the tree is read-only or shared concurrently across threads.
  - **Q3:** How do you detect a finished right child in single-stack postorder? **A3:** `peek.right == null || peek.right == prev`.
  - **Q4:** What is the amortized time of Morris inorder? **A4:** $O(N)$ (each edge visited $\le 3$ times).
  - **Q5:** What happens if you call `stack.push(null)` on `ArrayDeque`? **A5:** Throws `NullPointerException`.

## 11. Further Reading
- [Oracle JDK `ArrayDeque` Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)

---

**Navigation:** [<- Previous](../11-heaps-and-priority-queues/README.md) | [Module Index](./README.md) | [Next ->](./01-level-order-and-bfs-on-trees.md)
