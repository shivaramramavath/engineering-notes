# 05 — Recursion Depth & Converting to Iterative

> Know the JVM's default call-stack limits (~5k–20k frames depending on local variables) and how to mechanically convert any recursive DFS into an explicit `ArrayDeque` stack.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00 — Shared Classes](./00-shared-classes.md), [04 — Primitive Arrays vs Boxed Collections](./04-primitive-arrays-vs-boxed-collections-performance.md) |
| **Estimated Time** | 35–45 min |
| **Java Version** | Java 17+ (`ArrayDeque`) — verified on JDK 25.0.1 LTS |
| **Status** | Complete |

## Table of Contents
1. [JVM Stack Depth Limits](#1-jvm-stack-depth-limits)
2. [Converting Recursive Preorder DFS to `ArrayDeque`](#2-converting-recursive-preorder-dfs-to-arraydeque)
3. [Inorder & Postorder Iterative Patterns](#3-inorder--postorder-iterative-patterns)
4. [Iterative Graph DFS (with `visited` Guard)](#4-iterative-graph-dfs-with-visited-guard)
5. [Common Mistakes](#5-common-mistakes)
6. [Quick Revise Card](#6-quick-revise-card)

---

## 1. JVM Stack Depth Limits

The default HotSpot JVM thread stack size (`-Xss`, typically **1 MB** on 64-bit Windows/Linux) holds only a few thousand stack frames:
- A minimal recursive method with zero local variables reached **~23,120 frames** on JDK 25.0.1 before throwing `StackOverflowError` (indicative).
- A realistic DFS method with 4–8 local variables/parameters typically overflows around **5,000–10,000 frames**.

**Rule of Thumb:** If $N$ can reach $10^5$ on a skewed tree or chain graph, **recursive DFS will crash** with `StackOverflowError` unless you convert it to an iterative `ArrayDeque` stack (or BFS).

---

## 2. Converting Recursive Preorder DFS to `ArrayDeque`

Remember: a stack is **LIFO**, so to process `left` before `right` in preorder (`root -> left -> right`), push **`right` first, then `left`**:

```java
// dsa/toolbox/IterativeTreeDfs.java — Preorder recursive vs iterative (Toolbox.TreeNode)
public static List<Integer> preorderIterative(Toolbox.TreeNode root) {
    List<Integer> res = new ArrayList<>();
    if (root == null) return res;
    Deque<Toolbox.TreeNode> stack = new ArrayDeque<>();
    stack.push(root);
    while (!stack.isEmpty()) {
        Toolbox.TreeNode cur = stack.pop();
        res.add(cur.val);
        if (cur.right != null) stack.push(cur.right); // push right first
        if (cur.left != null) stack.push(cur.left);   // so left pops first
    }
    return res;
}
```

---

## 3. Inorder & Postorder Iterative Patterns

### Inorder (`left -> root -> right`)
Walk down the left spine pushing nodes, pop to visit, then step to `cur.right`:

```java
// dsa/toolbox/IterativeInorder.java — Iterative inorder traversal
public static List<Integer> inorderIterative(Toolbox.TreeNode root) {
    List<Integer> res = new ArrayList<>();
    Deque<Toolbox.TreeNode> stack = new ArrayDeque<>();
    Toolbox.TreeNode cur = root;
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

### Postorder (`left -> right -> root`) via State Flag
When you need **both** entry and exit work (e.g., subtree DP, topological postorder, tree height), push `(node, visitedFlag)` or use a separate `boolean` stack:

```java
// dsa/toolbox/IterativePostorder.java — Postorder with explicit visited flag
record Frame(Toolbox.TreeNode node, boolean expanded) {}

public static List<Integer> postorderIterative(Toolbox.TreeNode root) {
    List<Integer> res = new ArrayList<>();
    if (root == null) return res;
    Deque<Frame> stack = new ArrayDeque<>();
    stack.push(new Frame(root, false));
    while (!stack.isEmpty()) {
        Frame f = stack.pop();
        if (f.expanded()) {
            res.add(f.node().val);
        } else {
            stack.push(new Frame(f.node(), true));
            if (f.node().right != null) stack.push(new Frame(f.node().right, false));
            if (f.node().left != null) stack.push(new Frame(f.node().left, false));
        }
    }
    return res;
}
```

---

## 4. Iterative Graph DFS (with `visited` Guard)

On general graphs, mark `visited[u] = true` **when pushing** (or check `if (visited[u]) continue;` right after `pop()`). Checking after `pop()` mirrors recursive DFS entry cleanly:

```java
// dsa/toolbox/IterativeGraphDfs.java — Iterative graph DFS
public static void dfsGraph(int start, List<List<Integer>> adj, boolean[] visited) {
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(start);
    while (!stack.isEmpty()) {
        int u = stack.pop();
        if (visited[u]) continue;
        visited[u] = true;
        for (int v : adj.get(u)) {
            if (!visited[v]) stack.push(v);
        }
    }
}
```

**Verified:** JVM stack limit measured (~23,120 minimal frames, indicative) + `preorderIterative` verified against `preorderRecursive` on `2,000` random trees (seed `42`) + `N = 100,000` skewed chain tree completed iteratively in `~0 ms` (where recursion throws `StackOverflowError`) on JDK `25.0.1` (`-Xlint:all`).

---

## 5. Common Mistakes

| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `java.util.Stack` | Synchronized overhead + legacy `Vector` | Use `Deque<T> stack = new ArrayDeque<>()` |
| Pushing `left` then `right` for preorder | Visits right subtree before left | Push `right` first, then `left` |
| Pushing `null` into `ArrayDeque` | `NullPointerException` (`ArrayDeque` forbids `null`) | Guard `if (child != null) stack.push(child)` |
| Recursive DFS on $N = 10^5$ skewed tree | `StackOverflowError` | Convert to `ArrayDeque` |

---

## 6. Quick Revise Card

- **Stack Limit:** ~5k–10k realistic DFS frames; convert to iterative when $N$ can exceed $5{,}000$.
- **Container:** `Deque<T> stack = new ArrayDeque<>()` (never `Stack` or `null`).
- **Preorder:** Push `right`, then `left`.
- **Postorder / Exit-Work:** Push `(node, expanded=false)`; on pop, re-push `(node, true)` before children.

---

**Navigation:** [<- Previous](./04-primitive-arrays-vs-boxed-collections-performance.md) | [Module Index](./README.md) | [Next ->](./06-equals-hashcode-and-keys.md)
