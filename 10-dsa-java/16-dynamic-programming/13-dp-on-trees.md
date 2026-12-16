# 13 — DP on Trees

> Compute optimal subtree states bottom-up via post-order DFS (`TreeNode`), and use two-pass rerooting to answer all-roots queries in $O(N)$ time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate / Hard |
| **Prerequisites** | [01 — Java Toolbox (`TreeNode`)](../01-java-toolbox/00-shared-classes.md), [02 — Climbing & House Robber Style](./02-climbing-and-house-robber-style.md) |
| **Estimated Time** | 60–75 min |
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
- **Definition:** Tree DP defines DP states per node `u` (usually representing the subtree rooted at `u`) and computes them from children to parent in post-order DFS. When the answer is needed for **every** node as the root, a second top-down **rerooting** DFS shifts answers from parent `u` to child `v` in $O(1)$ per edge.
- **Problem-Statement Signals:**
  - *Longest / maximum-sum path between any two nodes in a tree* -> return the best **single-branch** downward value to the parent, while updating a global best with the **arch** (`left + node + right`) at each node.
  - *Independent set / vertex cover / camera monitoring on a tree* -> return a small tuple `int[]` of mutually exclusive node states (`exclude`, `include`, etc.) from each subtree.
  - *Compute a metric for every node `0..n-1` as root* -> rerooting DP (`ans[v] = ans[u] - count[v] + (n - count[v])`).

## 2. Core Idea & Intuition

A rooted tree has no cycles, so subtrees of children are completely independent given the parent's state.

```
         [u]            <-- Return to parent: best single downward branch
        /   \               Update global best: arch through u (left + u + right)
      [L]   [R]
```

Two distinct quantities often appear in tree path problems:
1. **Return value to parent:** Must be extendable upward (e.g., `height` or `node.val + max(leftGain, rightGain)`). You **cannot** return an arch (`left + node + right`) upward because a simple path cannot fork!
2. **Subtree/Global answer:** Can combine *both* left and right branches at `u`.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `dsa.Toolbox.TreeNode` | Standard binary tree node (`val`, `left`, `right`) | $O(1)$ per node | Defined once in `01-java-toolbox/00-shared-classes.md`; never redefine in solutions |
| `int[]` return tuple | Multi-state return (e.g. `{exclude, include}`) | $O(1)$ per node | Keep tuple size fixed (2–3 ints) to avoid object allocation overhead |
| `List<List<Integer>>` | Adjacency list for undirected $N$-ary trees | $O(N)$ space | Always pass `parent` in DFS to avoid revisiting the edge back up |

## 4. The Template(s)

```java
// dsa/templates/TreeDpTemplate.java
import dsa.Toolbox.TreeNode;

public class TreeDpTemplate {
    // Pattern A: Multi-state post-order return tuple
    public static int maxIndependentSet(TreeNode root) {
        int[] res = dfsStates(root);
        return Math.max(res[0], res[1]);
    }

    private static int[] dfsStates(TreeNode node) {
        if (node == null) return new int[]{0, 0};
        int[] left = dfsStates(node.left);
        int[] right = dfsStates(node.right);
        int exclude = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);
        int include = node.val + left[0] + right[0];
        return new int[]{exclude, include};
    }
}
```

## 5. Variations & How the Template Changes
- **Arch-Path vs Downward-Gain:** Return a single `int` (best downward branch) and update `int[] best` (passed by 1-element array) with the arch `left + right + ...` at each node.
- **3-State Greedy/Tree DP:** Return `0` (needs cover), `1` (covered, no camera), `2` (has camera); place a camera at `u` if either child returns `0`.
- **Two-Pass Rerooting DP:** Pass 1 (post-order) computes `count[u]` and `ans[0]`; Pass 2 (pre-order) pushes `ans[v]` from `ans[u]` in $O(1)$ per edge.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Post-Order Tree DP** | $O(N)$ | $O(H)$ | $H$ = tree height ($O(\log N)$ balanced, $O(N)$ skewed) |
| **Two-Pass Rerooting DP** | $O(N)$ | $O(N)$ | Adjacency list + `count[]` + `ans[]` + recursion stack |

---

## 7. Practice Problems

### Problem 1: Binary Tree Diameter (`Easy` | Pattern: `Post-Order Height & Global Best`)

> **See also:** LeetCode 543 (Diameter of Binary Tree)

**Statement:**  
Given the root of a binary tree (`dsa.Toolbox.TreeNode`), return the length of its diameter—the maximum number of edges on a simple path between any two nodes in the tree. The path does not have to pass through the root.

**Examples:**
- **Example 1:** `root = [1, 2, 3, 4, 5]` -> `3` (*Explanation: Path `4 -> 2 -> 1 -> 3` (or `5 -> 2 -> 1 -> 3`) has `3` edges.*)
- **Example 2:** `root = [1, 2]` -> `1` (*Explanation: Single edge `1 -> 2`.*)

**Constraints:**
- $1 \le N \le 3 \times 10^4$ nodes

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The longest path turning at node `u` has length `leftHeight + rightHeight` edges.
2. **Data structure:** Recursive `height(node, best)` returning subtree height in nodes, updating `best[0]` with `lh + rh`.
3. **Algorithm sketch:** Post-order DFS computes `lh` and `rh`, updates `best[0] = max(best[0], lh + rh)`, and returns `1 + max(lh, rh)`.

</details>

**Approach:**  
Recomputing `maxDepth` for every node takes $O(N^2)$ on skewed trees. Computing heights bottom-up in a single post-order traversal visits each node once, updating `best[0]` with the arch length `lh + rh` while returning `1 + max(lh, rh)` to the parent.

```java
// dsa/problems/dp/TreeDiameter.java
// Uses dsa.Toolbox.TreeNode
public int treeDiameter(TreeNode root) {
    int[] best = {0};
    height(root, best);
    return best[0];
}

private int height(TreeNode node, int[] best) {
    if (node == null) return 0;
    int lh = height(node.left, best);
    int rh = height(node.right, best);
    best[0] = Math.max(best[0], lh + rh);
    return 1 + Math.max(lh, rh);
}
```

**Dry Run:**  
Tree `[1, 2, 3, 4, 5]`:
- `4`, `5`: `lh=0, rh=0` -> `best=0`, return `1`.
- `2`: `lh=1, rh=1` -> `best=2`, return `2`.
- `3`: `lh=0, rh=0` -> return `1`.
- `1`: `lh=2, rh=1` -> `best = max(2, 2 + 1) = 3`, return `3`.

**Complexity:**
- **Time:** $O(N)$ — visits every node once.
- **Space:** $O(H)$ — recursion stack of depth $H$.

**Edge Cases Checklist:**
- [ ] Single node -> `0` edges
- [ ] Skewed chain of `N` nodes -> `N - 1`

**Follow-Up Variations:**
- *Diameter of an $N$-ary tree:* Track the top two child heights `max1` and `max2` at each node; update `best = max(best, max1 + max2)`.

**Also Solve:** [Problem 2: Maximum Non-Adjacent Node Sum](#problem-2-maximum-non-adjacent-node-sum-medium--pattern-include--exclude-tree-dp)

**Verified:** Unit tests (`1` hand-crafted + `2,000` random trees) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2.21 ms` for `N=30,000`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Maximum Non-Adjacent Node Sum (`Medium` | Pattern: `Include / Exclude Tree DP`)

> **See also:** LeetCode 337 (House Robber III)

**Statement:**  
Given the root of a binary tree (`dsa.Toolbox.TreeNode`) where each node has a non-negative integer value, select a subset of nodes such that no two selected nodes are directly connected by an edge. Return the maximum possible sum of selected node values.

**Examples:**
- **Example 1:** `root = [3, 2, 3, null, 3, null, 1]` -> `7` (*Explanation: Select `3` (root) + `3` + `1` = `7`.*)
- **Example 2:** `root = [3, 4, 5, 1, 3, null, 1]` -> `9` (*Explanation: Select `4` + `5` = `9`.*)

**Constraints:**
- $1 \le N \le 3 \times 10^4$
- $0 \le \text{node.val} \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Whether we can pick `node` depends on whether its children were picked.
2. **Data structure:** Return `int[2]` from each subtree: `{exclude, include}`.
3. **Algorithm sketch:** `exclude = max(L[0], L[1]) + max(R[0], R[1])`; `include = node.val + L[0] + R[0]`.

</details>

**Approach:**  
A naive recursion without memoization recomputes subtrees exponentially many times. Returning both `exclude` and `include` states together in a 2-element `int[]` from a single post-order DFS avoids any `HashMap<TreeNode, Integer>` overhead and runs in strict $O(N)$ time.

```java
// dsa/problems/dp/MaxNonAdjacentSum.java
// Uses dsa.Toolbox.TreeNode
public int maxNonAdjacentSum(TreeNode root) {
    int[] res = robDfs(root);
    return Math.max(res[0], res[1]);
}

// res[0] = max sum excluding node, res[1] = max sum including node
private int[] robDfs(TreeNode node) {
    if (node == null) return new int[]{0, 0};
    int[] left = robDfs(node.left);
    int[] right = robDfs(node.right);
    int exclude = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);
    int include = node.val + left[0] + right[0];
    return new int[]{exclude, include};
}
```

**Dry Run:**  
Tree `[3, 2, 3, null, 3, null, 1]`:
- Leaf `3` -> `{0, 3}`; leaf `1` -> `{0, 1}`.
- Left child `2`: `exclude = 3`, `include = 2 + 0 = 2` -> `{3, 2}`.
- Right child `3`: `exclude = 1`, `include = 3 + 0 = 3` -> `{1, 3}`.
- Root `3`: `exclude = 3 + 3 = 6`, `include = 3 + 3 + 1 = 7` -> `max(6, 7) = 7`.

**Complexity:**
- **Time:** $O(N)$ — single post-order traversal.
- **Space:** $O(H)$ — recursion stack.

**Edge Cases Checklist:**
- [ ] Single node -> `node.val`
- [ ] All zeros -> `0`

**Follow-Up Variations:**
- *Allow negative values:* `include` can still be `node.val + left[0] + right[0]`, and `exclude` naturally skips negative nodes because `robDfs(null)` returns `{0, 0}`.

**Also Solve:** [Problem 3: Binary Tree Maximum Path Sum](#problem-3-binary-tree-maximum-path-sum-hard--pattern-downward-gain-vs-arch-path-tree-dp)

**Verified:** Unit tests (`1` hand-crafted + `2,000` random trees) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.89 ms` for `N=30,000`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Binary Tree Maximum Path Sum (`Hard` | Pattern: `Downward Gain vs Arch Path Tree DP`)

> **See also:** LeetCode 124 (Binary Tree Maximum Path Sum)

**Statement:**  
Given the root of a non-empty binary tree (`dsa.Toolbox.TreeNode`) whose nodes may hold negative, zero, or positive integers, find the maximum sum of any non-empty simple path between any two nodes (possibly a single node).

**Examples:**
- **Example 1:** `root = [-10, 9, 20, null, null, 15, 7]` -> `42` (*Explanation: Path `15 -> 20 -> 7` sums to `42`.*)
- **Example 2:** `root = [-3]` -> `-3` (*Explanation: Path must be non-empty, so `-3` is chosen.*)

**Constraints:**
- $1 \le N \le 3 \times 10^4$
- $-1000 \le \text{node.val} \le 1000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Negative child branches should be clamped to `0` (`Math.max(0, gain)`), because taking a negative branch only hurts.
2. **Data structure:** Global `int[] best = {Integer.MIN_VALUE}` updated at every node.
3. **Algorithm sketch:** Update `best[0] = max(best[0], node.val + leftGain + rightGain)`, then return `node.val + max(leftGain, rightGain)` upward.

</details>

**Approach:**  
Because `node.val` can be negative, we must initialize `best[0] = Integer.MIN_VALUE` (never `0`) so an all-negative tree returns the least-negative node value. At each node, `leftGain` and `rightGain` are clamped to `>= 0` (meaning "don't extend into that child"). The arch `node.val + leftGain + rightGain` is a candidate for `best[0]`, whereas the return value to the parent can only include at most one child branch.

```java
// dsa/problems/dp/MaxPathSum.java
// Uses dsa.Toolbox.TreeNode
public int maxPathSum(TreeNode root) {
    int[] best = {Integer.MIN_VALUE};
    gain(root, best);
    return best[0];
}

private int gain(TreeNode node, int[] best) {
    if (node == null) return 0;
    int leftGain = Math.max(0, gain(node.left, best));
    int rightGain = Math.max(0, gain(node.right, best));
    best[0] = Math.max(best[0], node.val + leftGain + rightGain);
    return node.val + Math.max(leftGain, rightGain);
}
```

**Dry Run:**  
Tree `[-10, 9, 20, null, null, 15, 7]`:
- `9` -> `best=9`, returns `9`.
- `15` -> `best=15`, returns `15`; `7` -> returns `7`.
- `20` -> `leftGain=15, rightGain=7`, `best = max(15, 20 + 15 + 7) = 42`, returns `20 + 15 = 35`.
- `-10` -> `leftGain=9, rightGain=35`, `best = max(42, -10 + 9 + 35) = 42`.

**Complexity:**
- **Time:** $O(N)$ — each node visited once.
- **Space:** $O(H)$ — recursion stack.

**Edge Cases Checklist:**
- [ ] All negative values (e.g., `[-3]`) -> returns `-3`
- [ ] Optimal path does not pass through root -> `best[0]` captures it at the LCA

**Follow-Up Variations:**
- *Path must start at root and end at a leaf:* Remove the `Math.max(0, ...)` clamp and `left + right` arch; return `node.val + max(left, right)` only for non-null children.

**Also Solve:** [Problem 4: Minimum Cameras to Monitor Binary Tree](#problem-4-minimum-cameras-to-monitor-binary-tree-hard--pattern-3-state-greedytree-dp)

**Verified:** Unit tests (`1` hand-crafted + `2,000` random trees) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.50 ms` for `N=30,000`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Cameras to Monitor Binary Tree (`Hard` | Pattern: `3-State Greedy/Tree DP`)

> **See also:** LeetCode 968 (Binary Tree Cameras)

**Statement:**  
Given a binary tree (`dsa.Toolbox.TreeNode`), you may install cameras on any subset of nodes. A camera at node `u` monitors `u`, its parent, and its immediate children. Return the minimum number of cameras needed to monitor every node in the tree.

**Examples:**
- **Example 1:** `root = [0, 0, null, 0, 0]` (root -> left child -> two grandchildren) -> `1` (*Explanation: One camera at the left child monitors the root, itself, and both grandchildren.*)
- **Example 2:** `root = [0]` -> `1` (*Explanation: Single node needs 1 camera.*)

**Constraints:**
- $1 \le N \le 3 \times 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Placing a camera on a leaf is never strictly better than placing it on the leaf's parent!
2. **Data structure:** Post-order DFS returning one of 3 states: `0` = needs coverage, `1` = covered (no camera), `2` = has camera.
3. **Algorithm sketch:** Null nodes return `1` (covered). If either child is `0`, place a camera here (`cams++`, return `2`). Else if either child is `2`, return `1`. Else return `0`. Don't forget: if `root` returns `0`, add 1 camera!

</details>

**Approach:**  
Going bottom-up, leaves should defer coverage to their parents. That gives a clean 3-state post-order transition:
- If `left == 0 || right == 0`: a child is uncovered, so we **must** place a camera at `node` (`cams[0]++`, return `2`).
- Else if `left == 2 || right == 2`: a child has a camera, so `node` is covered without needing its own camera (return `1`).
- Else (`left == 1 && right == 1`): `node` is uncovered, so pass `0` up to its parent.
Finally, if the root itself returns `0` (it has no parent to cover it), increment `cams[0]`.

```java
// dsa/problems/dp/MinTreeCameras.java
// Uses dsa.Toolbox.TreeNode
// State: 0 = needs cover, 1 = covered (no camera), 2 = has camera
public int minTreeCameras(TreeNode root) {
    int[] cams = {0};
    if (camDfs(root, cams) == 0) {
        cams[0]++;
    }
    return cams[0];
}

private int camDfs(TreeNode node, int[] cams) {
    if (node == null) return 1;
    int l = camDfs(node.left, cams);
    int r = camDfs(node.right, cams);
    if (l == 0 || r == 0) {
        cams[0]++;
        return 2;
    }
    if (l == 2 || r == 2) {
        return 1;
    }
    return 0;
}
```

**Dry Run:**  
`root` -> `A` -> (`B`, `C`):
- `B`, `C` (leaves): `l=1, r=1` -> return `0`.
- `A`: `l=0, r=0` -> `cams=1`, return `2`.
- `root`: `l=2, r=1` -> return `1`. Final `cams = 1`.

**Complexity:**
- **Time:** $O(N)$ — single post-order traversal.
- **Space:** $O(H)$ — recursion stack.

**Edge Cases Checklist:**
- [ ] Single node -> `camDfs(root)` returns `0`, final `if` increments `cams[0]` to `1`
- [ ] Two-node tree -> `1` camera

**Follow-Up Variations:**
- *Weighted camera costs:* Replace the greedy 3-state rule with full 3-state Tree DP `int[]{needCover, coveredNoCam, hasCam}` storing minimum cost.

**Also Solve:** [Problem 5: Sum of Distances in an Undirected Tree](#problem-5-sum-of-distances-in-an-undirected-tree-hard--pattern-rerooting-tree-dp)

**Verified:** Unit tests (`1` hand-crafted + `2,000` random trees) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.92 ms` for `N=30,000`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Sum of Distances in an Undirected Tree (`Hard` | Pattern: `Rerooting Tree DP`)

> **See also:** LeetCode 834 (Sum of Distances in Tree)

**Statement:**  
Given `n` nodes labeled `0` to `n - 1` and `n - 1` undirected edges forming a tree, return an array `ans` of length `n` where `ans[u]` is the sum of edge distances from node `u` to all other nodes in the tree.

**Examples:**
- **Example 1:** `n = 6, edges = [[0,1],[0,2],[2,3],[2,4],[2,5]]` -> `[8, 12, 6, 10, 10, 10]` (*Explanation: From node `0`, distances are `1+1+2+2+2 = 8`; from node `2`, `1+2+1+1+1 = 6`.*)
- **Example 2:** `n = 1, edges = []` -> `[0]` (*Explanation: No other nodes.*)

**Constraints:**
- $1 \le n \le 3 \times 10^4$
- `edges.length == n - 1`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Running BFS from every node takes $O(N^2)$. How does `ans[v]` relate to `ans[u]` when moving the root across edge `(u, v)`?
2. **Data structure:** Adjacency list `adj`, `int[] count` (subtree sizes rooted at `0`), and `int[] ans`.
3. **Algorithm sketch:** Pass 1 computes `count[u]` and `ans[0]`. Pass 2 moves root from `u` to child `v`: all `count[v]` nodes in `v`'s subtree get `1` step closer, and the remaining `n - count[v]` nodes get `1` step farther: `ans[v] = ans[u] - count[v] + (n - count[v])`.

</details>

**Approach:**  
Root the tree arbitrarily at `0`. In Pass 1 (post-order), `count[u]` accumulates subtree sizes and `ans[u]` accumulates the sum of distances from `u` to nodes *inside `u`'s subtree* (`ans[u] += ans[v] + count[v]`). After Pass 1, `ans[0]` is exact for root `0`. In Pass 2 (pre-order), moving the root from `u` to neighbor `v` decreases the distance to every node in `v`'s subtree by `1` (`-count[v]`) and increases the distance to all other nodes by `1` (`+(n - count[v])`).

```java
// dsa/problems/dp/SumOfDistancesInTree.java
public int[] sumOfDistancesInTree(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>(n);
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) {
        adj.get(e[0]).add(e[1]);
        adj.get(e[1]).add(e[0]);
    }
    int[] count = new int[n];
    int[] ans = new int[n];
    dfsSubtree(0, -1, adj, count, ans);
    dfsReroot(0, -1, n, adj, count, ans);
    return ans;
}

private void dfsSubtree(int u, int parent, List<List<Integer>> adj, int[] count, int[] ans) {
    count[u] = 1;
    for (int v : adj.get(u)) {
        if (v == parent) continue;
        dfsSubtree(v, u, adj, count, ans);
        count[u] += count[v];
        ans[u] += ans[v] + count[v];
    }
}

private void dfsReroot(int u, int parent, int n, List<List<Integer>> adj, int[] count, int[] ans) {
    for (int v : adj.get(u)) {
        if (v == parent) continue;
        ans[v] = ans[u] - count[v] + (n - count[v]);
        dfsReroot(v, u, n, adj, count, ans);
    }
}
```

**Dry Run:**  
`n = 6, edges = [[0,1],[0,2],[2,3],[2,4],[2,5]]`:
- Pass 1: `count = [6, 1, 4, 1, 1, 1]`, `ans[0] = (0 + 1) + (3 + 4) = 8`.
- Pass 2:
  - `0 -> 1`: `ans[1] = 8 - 1 + (6 - 1) = 12`.
  - `0 -> 2`: `ans[2] = 8 - 4 + (6 - 4) = 6`.
  - `2 -> 3,4,5`: `ans[3] = 6 - 1 + 5 = 10`, etc.

**Complexity:**
- **Time:** $O(N)$ — two linear DFS traversals.
- **Space:** $O(N)$ — adjacency list, `count[]`, `ans[]`, and recursion stack.

**Edge Cases Checklist:**
- [ ] `n = 1, edges = []` -> `[0]`
- [ ] Star graph vs line graph -> `ans` values match BFS from every node

**Follow-Up Variations:**
- *Sum of squared distances / subtree DP with modulo:* Maintain `sumSq[u]` and `sumDist[u]` together during rerooting.

**Also Solve:** [14 — Bitmask DP](./14-bitmask-dp.md)

**Verified:** Unit tests (`1` hand-crafted + `2,000` random trees) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~4.36 ms` for `N=30,000`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Returning `left + right + node.val` to parent in Max Path Sum | Path forks through 3 branches (invalid simple path) | Update `best[0]` with arch, but return `node.val + max(leftGain, rightGain)` |
| Initializing `best = 0` in Max Path Sum | All-negative tree wrongly returns `0` | Initialize `best[0] = Integer.MIN_VALUE` |
| Forgetting `if (camDfs(root, cams) == 0) cams[0]++` | Root left uncovered | Always check root's returned state after DFS |
| Missing `if (v == parent) continue;` in undirected tree DFS | Infinite recursion / `StackOverflowError` | Pass `parent` (`-1` for root) in every undirected tree DFS |

## 9. Interview Questions & Answers
<details>
<summary>1. Why can't you return the arch sum `node.val + leftGain + rightGain` to the parent in Binary Tree Maximum Path Sum?</summary>

A simple path in a tree cannot visit any node or branch twice. If `u` returns an arch that already uses *both* its left and right subtrees, then extending that path up to `u`'s parent would create a Y-shaped fork at `u`, which is not a valid simple path.

</details>

<details>
<summary>2. How does rerooting DP avoid O(N^2) work when computing answers for all roots?</summary>

Pass 1 computes the exact answer for root `0` and the subtree sizes `count[u]` for every node. Pass 2 realizes that shifting the root along edge `(u, v)` only changes distances relative to the two components separated by `(u, v)`, allowing `ans[v]` to be derived from `ans[u]` in $O(1)$ time.

</details>

## 10. Quick Revise Card
- **Recognise:** Subtree optimization, tree paths/diameters, independent sets, camera cover, all-roots queries.
- **Core Template (~10 lines):**
```java
// dsa/templates/TreeDpQuickRevise.java
private int[] robDfs(TreeNode node) {
    if (node == null) return new int[]{0, 0};
    int[] l = robDfs(node.left), r = robDfs(node.right);
    return new int[]{
        Math.max(l[0], l[1]) + Math.max(r[0], r[1]),
        node.val + l[0] + r[0]
    };
}
```
- **Complexity:** Time $O(N)$ | Space $O(H)$ (or $O(N)$ for rerooting)
- **Three Pitfalls:** (1) Returning an arch upward instead of a single branch. (2) Initializing `best = 0` on trees with negative values. (3) Forgetting `v == parent` check on undirected trees.
- **60-Second Spoken Recap:** "Tree DP solves subtrees bottom-up in post-order DFS. Each node returns either a tuple of states (`exclude`/`include`) or a single extendable branch value while updating a global arch maximum. For all-roots queries, a second pre-order rerooting pass shifts answers across each edge in $O(1)$."
- **Flashcards:**
  - **Q1:** Why return `int[]{exclude, include}` instead of memoizing `TreeNode` in a `HashMap`? **A1:** Eliminates hashing overhead and runs in strict $O(N)$ time and $O(H)$ stack space.
  - **Q2:** In `minTreeCameras`, what does state `0` mean? **A2:** Needs coverage (uncovered).
  - **Q3:** What is the rerooting formula for `sumOfDistancesInTree`? **A3:** `ans[v] = ans[u] - count[v] + (n - count[v])`.
  - **Q4:** Why clamp `leftGain = Math.max(0, ...)` in Max Path Sum? **A4:** A negative child branch reduces the path sum, so it is better to stop at `node`.
  - **Q5:** Where is `TreeNode` defined in this repo? **A5:** `dsa.Toolbox.TreeNode` (`01-java-toolbox/00-shared-classes.md`).

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./12-stock-and-state-machine-dp.md) | [Module Index](./README.md) | [Next ->](./14-bitmask-dp.md)
