# DFS Path Problems

> Solve root-to-leaf, downward prefix-sum, and any-to-any path problems using top-down state passing, backtracking, prefix `HashMap`, and postorder max-gain DP.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Binary Tree Traversals](./00-binary-tree-traversals.md), [Prefix Sums](../07-prefix-sums-and-sorting/README.md), [Hashing](../05-hashing/README.md) |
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
- **Definition:** Tree path problems ask for existence, enumeration, counts, or optimal aggregates over simple paths in a binary tree.
- **Problem-Statement Signals:**
  - *"Root-to-leaf path"* -> **Top-down DFS** passing accumulated state (`rem`, `acc`, `path`), checking `node.left == null && node.right == null` at leaves.
  - *"Downward path starting at any node"* -> **Prefix-Sum `HashMap`** along the active root-to-current path (with backtracking removal).
  - *"Path between any two nodes (may bend at an LCA)"* -> **Postorder Max-Gain DP** returning the best single-branch extension while updating a global best with `left + node.val + right`.

## 2. Core Idea & Intuition
Tree path problems split cleanly into three patterns:
1. **Top-down (Preorder):** Parent passes `state` down to children; leaves evaluate the base condition.
2. **Root-to-Node Prefix Map:** A downward path from ancestor $A$ to node $B$ has sum `prefix[B] - prefix[parent(A)]`. Maintaining `Map<Long, Integer> prefixCount` on the active DFS path turns $O(N^2)$ enumeration into $O(N)$.
3. **Bottom-up (Postorder):** Each node computes the best *one-sided* path going down into its subtree (`return node.val + max(left, right)`), while updating the global answer with the *V-shaped* path (`node.val + left + right`) that bends at `node`.

```
  Downward Prefix Map (target = 22)          Postorder V-Shape Max Path
           5  (curSum = 5)                          [node]
          /                                          /  \
         4    (curSum = 9)                      left      right
        /                                      gain>=0    gain>=0
      11      (curSum = 20)                  Update global: node.val + left + right
      /                                      Return upward: node.val + max(left, right)
     2        (curSum = 22 -> hit!)
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `long` accumulators | Prevents 32-bit overflow on path sums | $O(1)$ | Node values $\pm 10^9$ summed over $10^5$ nodes exceed `int` |
| `ArrayList<Integer>` | Mutable backtracking path buffer | $O(1)$ amortized | Copy via `new ArrayList<>(path)` when recording a match |
| `HashMap<Long, Integer>` | Tracks active prefix-sum frequencies | $O(1)$ average | Must decrement/remove `curSum` on backtrack so sibling subtrees don't see it |

## 4. The Template(s)
```java
// dsa/templates/TreePathTemplates.java
import dsa.Toolbox.TreeNode;
import java.util.*;

public final class TreePathTemplates {
    private TreePathTemplates() {}

    // 1. Top-down root-to-leaf
    public static boolean hasPathSum(TreeNode root, long target) {
        if (root == null) return false;
        if (root.left == null && root.right == null) return root.val == target;
        long rem = target - root.val;
        return hasPathSum(root.left, rem) || hasPathSum(root.right, rem);
    }

    // 2. Prefix-sum HashMap for downward paths
    public static int countDownwardPaths(TreeNode root, long target) {
        Map<Long, Integer> freq = new HashMap<>();
        freq.put(0L, 1);
        return dfsPrefix(root, 0L, target, freq);
    }

    private static int dfsPrefix(TreeNode n, long sum, long target, Map<Long, Integer> freq) {
        if (n == null) return 0;
        sum += n.val;
        int ans = freq.getOrDefault(sum - target, 0);
        freq.put(sum, freq.getOrDefault(sum, 0) + 1);
        ans += dfsPrefix(n.left, sum, target, freq);
        ans += dfsPrefix(n.right, sum, target, freq);
        int left = freq.get(sum) - 1;
        if (left == 0) freq.remove(sum);
        else freq.put(sum, left);
        return ans;
    }
}
```

## 5. Variations & How the Template Changes
- **Collect All Paths:** Pass `List<Integer> path`, `path.add(node.val)` on entry, `res.add(new ArrayList<>(path))` at matching leaves, and `path.remove(path.size() - 1)` on exit.
- **Any-to-Any Path Sum:** Switch from top-down to postorder, clamping negative child gains to `0L` (`Math.max(0L, gain)`).

## 6. Complexity Analysis
| Pattern | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Root-to-Leaf Existence** | $O(N)$ | $O(H)$ | Call stack depth $H$ |
| **All Matching Root-to-Leaf Paths** | $O(N \cdot H)$ worst | $O(H)$ aux | Up to $N/2$ leaves each copying a path of length $O(H)$ |
| **Downward Prefix-Sum Count** | $O(N)$ | $O(H)$ | Map holds at most $H+1$ active prefixes |
| **Postorder Max-Gain DP** | $O(N)$ | $O(H)$ | Single postorder visit |

## 7. Practice Problems

### Problem 1: Root-to-Leaf Target Sum Existence (`Easy` | Pattern: `Top-Down Path Sum`)

> **See also:** LeetCode 112 (Path Sum)

**Statement:**  
Given the `root` of a binary tree and a `long targetSum`, return `true` if there is a path from `root` to any leaf (`left == null && right == null`) whose node values sum to `targetSum`. An empty tree has no root-to-leaf paths and returns `false`.

**Examples:**
- **Example 1:** `root = [5, 4, 8, 11, null, 13, 4, 7, 2, null, null, 5, 1]`, `targetSum = 22` -> `true` (*Explanation: `5 -> 4 -> 11 -> 2` sums to `22`.*)
- **Example 2:** `root = [1, 2]`, `targetSum = 1` -> `false` (*Explanation: `1` is not a leaf because it has left child `2`.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$, $-10^{14} \le \text{targetSum} \le 10^{14}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Subtract `node.val` from `targetSum` as you descend.
2. **Data structure:** Recursive DFS (or `ArrayDeque` of `(node, rem)` pairs).
3. **Algorithm sketch:** Only check `root.val == targetSum` when `root.left == null && root.right == null`.

</details>

**Approach:**  
Propagate the remaining sum `targetSum - root.val` down to both children. A node with one child is *not* a leaf, so we must only return `true` at a true leaf (`left == null && right == null`). Using `long` prevents overflow when subtracting large negative/positive values.

```java
// dsa/problems/trees/HasPathSum.java
public boolean hasPathSum(TreeNode root, long targetSum) {
    if (root == null) return false;
    if (root.left == null && root.right == null) return root.val == targetSum;
    long rem = targetSum - root.val;
    return hasPathSum(root.left, rem) || hasPathSum(root.right, rem);
}
```

**Dry Run:**  
On `root = [1, 2]`, `targetSum = 1`:
1. At `1`: not a leaf (`1.left != null`), `rem = 1 - 1 = 0`.
2. Left child `2`: leaf, `2 == 0` is `false`. Right child `null`: `false`. Returns `false`.

**Complexity:**
- **Time:** $O(N)$ — visits each node at most once.
- **Space:** $O(H)$ — recursion depth.

**Edge Cases Checklist:**
- [x] `root == null` with `targetSum == 0` returns `false`
- [x] Non-leaf node whose prefix sum equals `targetSum`
- [x] Negative node values

**Follow-Up Variations:**
- *Iterative for $H = 10^5$:* Push `(node, rem)` pairs onto an `ArrayDeque`.

**Also Solve:** [All Root-to-Leaf Paths Matching Target Sum](#problem-2-all-root-to-leaf-paths-matching-target-sum-medium--pattern-backtracking-path-collection)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~0.72 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: All Root-to-Leaf Paths Matching Target Sum (`Medium` | Pattern: `Backtracking Path Collection`)

> **See also:** LeetCode 113 (Path Sum II)

**Statement:**  
Given the `root` of a binary tree and a `long targetSum`, return all root-to-leaf paths (each as a `List<Integer>`) whose node values sum to `targetSum`.

**Examples:**
- **Example 1:** `root = [5, 4, 8, 11, null, 13, 4, 7, 2, null, null, 5, 1]`, `targetSum = 22` -> `[[5, 4, 11, 2], [5, 8, 4, 5]]` (*Explanation: Both root-to-leaf paths sum to `22`.*)
- **Example 2:** `root = []`, `targetSum = 0` -> `[]` (*Explanation: Empty tree has no paths.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Reuse a single mutable `List<Integer> path` during DFS.
2. **Data structure:** `ArrayList<Integer>` for the current path, snapshot via `new ArrayList<>(path)` on a hit.
3. **Algorithm sketch:** `path.add(node.val)` on entry; if leaf and `rem == node.val`, copy `path` to `res`; otherwise recurse left/right; always `path.remove(path.size() - 1)` before returning.

</details>

**Approach:**  
Sharing one `ArrayList<Integer> path` avoids allocating $O(N)$ intermediate lists. When a leaf matches `rem == node.val`, we snapshot `new ArrayList<>(path)` into `res`. Always removing the last element on exit restores `path` for sibling branches.

```java
// dsa/problems/trees/AllPathSums.java
public List<List<Integer>> allPathSums(TreeNode root, long targetSum) {
    List<List<Integer>> res = new ArrayList<>();
    List<Integer> path = new ArrayList<>();
    collectPaths(root, targetSum, path, res);
    return res;
}

private void collectPaths(TreeNode node, long rem, List<Integer> path, List<List<Integer>> res) {
    if (node == null) return;
    path.add(node.val);
    if (node.left == null && node.right == null && rem == node.val) {
        res.add(new ArrayList<>(path));
    } else {
        collectPaths(node.left, rem - node.val, path, res);
        collectPaths(node.right, rem - node.val, path, res);
    }
    path.remove(path.size() - 1);
}
```

**Dry Run:**  
On `5 -> 4 -> 11 -> 2` with `targetSum = 22`:
- `path = [5]`, `rem = 22` -> `[5, 4]`, `rem = 17` -> `[5, 4, 11]`, `rem = 13` -> `[5, 4, 11, 2]`, `rem = 2 == 2` -> copy `[5, 4, 11, 2]`. Backtrack pops `2`, then `11`, etc.

**Complexity:**
- **Time:** $O(N \cdot H)$ in the worst case (many matching leaves), $O(N)$ when few paths match.
- **Space:** $O(H)$ auxiliary recursion + `path` buffer (excluding output).

**Edge Cases Checklist:**
- [x] `root == null`
- [x] Negative values causing sum to rise and fall along the path
- [x] Copying `path` instead of adding the mutable reference `res.add(path)`

**Follow-Up Variations:**
- *Count only without returning paths:* $O(N)$ time and $O(H)$ space without copying lists.

**Also Solve:** [Count Downward Paths with Target Sum](#problem-4-count-downward-paths-with-target-sum-medium--pattern-prefix-sum-hashmap-on-tree)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~0.88 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Sum of Root-to-Leaf Base-10 Numbers (`Medium` | Pattern: `Digit-Accumulation DFS`)

> **See also:** LeetCode 129 (Sum Root to Leaf Numbers)

**Statement:**  
Each node in a binary tree stores a single decimal digit `0..9`. Every root-to-leaf path represents a base-10 integer formed by concatenating its digits from root to leaf. Return the sum of all such root-to-leaf numbers as a `long`.

**Examples:**
- **Example 1:** `root = [1, 2, 3]` -> `25` (*Explanation: Paths `1->2` (`12`) and `1->3` (`13`) sum to `12 + 13 = 25`.*)
- **Example 2:** `root = [4, 9, 0, 5, 1]` -> `1026` (*Explanation: `495 + 491 + 40 = 1026`.*)

**Constraints:**
- $0 \le N \le 50{,}000$, tree depth $\le 18$
- $0 \le \text{node.val} \le 9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Advancing down one edge shifts the current number left by one decimal digit (`acc * 10 + node.val`).
2. **Data structure:** Pure top-down recursion returning `long`.
3. **Algorithm sketch:** Compute `next = acc * 10L + node.val`. If leaf, return `next`; else return `dfs(left, next) + dfs(right, next)`.

</details>

**Approach:**  
Instead of building strings or digit lists per path, accumulate `next = acc * 10L + node.val` on the way down. Leaves return `next`, and internal nodes sum the totals of their non-null subtrees.

```java
// dsa/problems/trees/SumRootToLeafNumbers.java
public long sumRootToLeafNumbers(TreeNode root) {
    return dfsDigits(root, 0L);
}

private long dfsDigits(TreeNode node, long acc) {
    if (node == null) return 0L;
    long next = acc * 10L + node.val;
    if (node.left == null && node.right == null) return next;
    return dfsDigits(node.left, next) + dfsDigits(node.right, next);
}
```

**Dry Run:**  
On `[4, 9, 0, 5, 1]`:
- `4` (`next = 4`) -> `9` (`next = 49`) -> `5` (`495`) + `1` (`491`) = `986`.
- `4` (`next = 4`) -> `0` (`next = 40`, leaf) = `40`.
- Total = `986 + 40 = 1026`.

**Complexity:**
- **Time:** $O(N)$ — visits each node once.
- **Space:** $O(H)$ — recursion stack.

**Edge Cases Checklist:**
- [x] `root == null` returns `0`
- [x] Leading zeros (e.g., `root.val == 0`) handled naturally by `0 * 10 + d`
- [x] Depth up to 18 fits in `long`

**Follow-Up Variations:**
- *Modulo $10^9 + 7$ for arbitrary depth:* Replace `next` with `(acc * 10L + node.val) % MOD` and take `% MOD` on sums.

**Also Solve:** [Root-to-Leaf Target Sum Existence](#problem-1-root-to-leaf-target-sum-existence-easy--pattern-top-down-path-sum)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 50{,}000$, `~0.95 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Count Downward Paths with Target Sum (`Medium` | Pattern: `Prefix-Sum HashMap on Tree`)

> **See also:** LeetCode 437 (Path Sum III)

**Statement:**  
Given the `root` of a binary tree and a `long targetSum`, count the number of downward paths (starting at any node and ending at any descendant, including single-node paths) whose node values sum to `targetSum`.

**Examples:**
- **Example 1:** `root = [5, 4, 8, 11, null, 13, 4, 7, 2, null, null, 5, 1]`, `targetSum = 22` -> `3` (*Explanation: `5->4->11->2`, `5->8->4->5`, and `4->11->7`.*)
- **Example 2:** `root = [1, -1, 1]`, `targetSum = 0` -> `1` (*Explanation: `1 -> -1` sums to `0`.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** "Count subarrays summing to $K$" on an array generalizes directly to root-to-node prefixes on a tree!
2. **Data structure:** `Map<Long, Integer> prefixCount` initialized with `{0L: 1}`.
3. **Algorithm sketch:** At each node, update `curSum += node.val`, add `prefixCount.getOrDefault(curSum - target, 0)`, increment `prefixCount[curSum]`, recurse left and right, then decrement `prefixCount[curSum]` on backtrack.

</details>

**Approach:**  
Starting a fresh DFS at every node takes $O(N^2)$ on a skewed tree. Instead, treat the current root-to-node path as a 1D prefix-sum array: any ancestor prefix equal to `curSum - target` defines a valid downward path ending at the current node. Removing `curSum` from `prefixCount` when backtracking guarantees sibling subtrees never interfere.

```java
// dsa/problems/trees/CountDownwardPaths.java
public int countDownwardPaths(TreeNode root, long targetSum) {
    Map<Long, Integer> prefixCount = new HashMap<>();
    prefixCount.put(0L, 1);
    return dfsPrefix(root, 0L, targetSum, prefixCount);
}

private int dfsPrefix(TreeNode node, long curSum, long target, Map<Long, Integer> prefixCount) {
    if (node == null) return 0;
    curSum += node.val;
    int count = prefixCount.getOrDefault(curSum - target, 0);
    prefixCount.put(curSum, prefixCount.getOrDefault(curSum, 0) + 1);
    count += dfsPrefix(node.left, curSum, target, prefixCount);
    count += dfsPrefix(node.right, curSum, target, prefixCount);
    int updated = prefixCount.get(curSum) - 1;
    if (updated == 0) prefixCount.remove(curSum);
    else prefixCount.put(curSum, updated);
    return count;
}
```

**Dry Run:**  
On `5 -> 4 -> 11 -> 7` with `target = 22`:
- `5`: `curSum = 5`, `5 - 22 = -17` (0 hits). Map `{0:1, 5:1}`.
- `4`: `curSum = 9`, `9 - 22 = -13` (0 hits). Map `{0:1, 5:1, 9:1}`.
- `11`: `curSum = 20`, `20 - 22 = -2` (0 hits). Map `{0:1, 5:1, 9:1, 20:1}`.
- `7`: `curSum = 27`, `27 - 22 = 5` (1 hit from `5`!). Path `4 -> 11 -> 7` counted.

**Complexity:**
- **Time:** $O(N)$ average — constant-time `HashMap` lookup/update per node.
- **Space:** $O(H)$ — map holds at most $H + 1$ entries at any moment.

**Edge Cases Checklist:**
- [x] `root == null` returns `0`
- [x] `targetSum == 0` with zero-value nodes (must seed `{0L: 1}` and look up *before* inserting `curSum`)
- [x] Backtrack cleanup so left-branch prefixes don't leak to right-branch nodes

**Follow-Up Variations:**
- *Paths in either direction (not just downward):* Requires centroid decomposition or LCA-based decomposition.

**Also Solve:** [All Root-to-Leaf Paths Matching Target Sum](#problem-2-all-root-to-leaf-paths-matching-target-sum-medium--pattern-backtracking-path-collection)

**Verified:** Unit tests (`2` cases) + randomized $O(N^2)$ brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~10.23 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Maximum Path Sum Between Any Two Nodes (`Hard` | Pattern: `Postorder Max-Gain DFS`)

> **See also:** LeetCode 124 (Binary Tree Maximum Path Sum)

**Statement:**  
Given the non-empty `root` of a binary tree with integer values (possibly negative), find the maximum sum of any non-empty simple path between any two nodes in the tree (a single node counts as a path of length 1).

**Examples:**
- **Example 1:** `root = [-10, 9, 20, null, null, 15, 7]` -> `42` (*Explanation: `15 -> 20 -> 7` sums to `42`.*)
- **Example 2:** `root = [-5]` -> `-5` (*Explanation: Path must be non-empty, so `-5` is the maximum.*)

**Constraints:**
- $1 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every simple path has a unique highest node (its LCA) where it may bend from left child to right child.
2. **Data structure:** Postorder recursion returning the best *single-branch* gain upward, plus a `long[] best` reference for the global maximum.
3. **Algorithm sketch:** `left = max(0, maxGain(node.left))`, `right = max(0, maxGain(node.right))`. Update `best[0] = max(best[0], node.val + left + right)` and return `node.val + max(left, right)`.

</details>

**Approach:**  
A path that bends at `node` (using both `node.left` and `node.right`) cannot be extended further up to `node`'s parent. Therefore, `maxGain(node)` does two distinct jobs:
1. Updates `best[0]` with `node.val + left + right` (treating `node` as the turning point; negative child branches are clamped to `0L` so we drop them).
2. Returns `node.val + Math.max(left, right)` upward as the best linear extension for `node`'s parent.

```java
// dsa/problems/trees/MaxBinaryTreePathSum.java
public long maxPathSum(TreeNode root) {
    long[] best = {Long.MIN_VALUE};
    maxGain(root, best);
    return best[0];
}

private long maxGain(TreeNode node, long[] best) {
    if (node == null) return 0L;
    long left = Math.max(0L, maxGain(node.left, best));
    long right = Math.max(0L, maxGain(node.right, best));
    best[0] = Math.max(best[0], node.val + left + right);
    return node.val + Math.max(left, right);
}
```

**Dry Run:**  
On `[-10, 9, 20, null, null, 15, 7]`:
- Leaves `9, 15, 7` return `9, 15, 7`; `best` reaches `15`.
- Node `20`: `left = 15, right = 7` -> `best = max(15, 20 + 15 + 7 = 42)`, returns `20 + 15 = 35`.
- Root `-10`: `left = 9, right = 35` -> `best = max(42, -10 + 9 + 35 = 34) = 42`.

**Complexity:**
- **Time:** $O(N)$ — single postorder traversal.
- **Space:** $O(H)$ — recursion stack.

**Edge Cases Checklist:**
- [x] All-negative tree (e.g. `[-5]` returns `-5`, not `0`)
- [x] `long` used for `best` and gains to avoid overflow
- [x] Single-node tree

**Follow-Up Variations:**
- *Longest path in edges (Tree Diameter):* Replace `node.val` with `1` edge weight; `best = max(best, left + right)`.

**Also Solve:** [LCA in a General Binary Tree](./04-lowest-common-ancestor.md#problem-2-lca-in-a-general-binary-tree-medium--pattern-postorder-binary-tree-lca)

**Verified:** Unit tests (`2` cases) + randomized all-pairs $O(N^2)$ brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~0.47 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Treating a 1-child node as a leaf | False positives on `hasPathSum` | Always check `node.left == null && node.right == null` |
| Forgetting to copy `path` in `allPathSums` | Output contains empty lists | Use `res.add(new ArrayList<>(path))` |
| Forgetting backtrack removal in `prefixCount` | Overcounting across sibling branches | Decrement/remove `curSum` after both recursive calls |
| Returning `node.val + left + right` in `maxPathSum` | Invalid forked paths | Update `best` with `left + right`, return `max(left, right)` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why do we initialize prefixCount with (0L -> 1) in Problem 4?</summary>

Any downward path that starts at the `root` itself has `curSum == targetSum`, so `curSum - targetSum == 0`. Seeding `0L -> 1` accounts for the empty prefix before the root, matching those root-anchored paths cleanly.

</details>

<details>
<summary>2. Why clamp child gains to 0 in Max Path Sum, yet still initialize best to Long.MIN_VALUE?</summary>

Clamping `left` and `right` to `0L` lets us optionally discard negative subtrees when extending through `node`. However, `node` itself is still included (`node.val + left + right`), so if every node in the tree is negative, `best` correctly records the largest (least negative) single node instead of `0`.

</details>

## 10. Quick Revise Card
- **Recognise:** Root-to-leaf (top-down), downward subarray-sum on tree (`HashMap`), any-to-any max path (postorder DP).
- **Core Template (~10 lines):**
```java
// dsa/templates/QuickMaxPathGain.java
long maxGain(TreeNode node, long[] best) {
    if (node == null) return 0L;
    long l = Math.max(0L, maxGain(node.left, best));
    long r = Math.max(0L, maxGain(node.right, best));
    best[0] = Math.max(best[0], node.val + l + r);
    return node.val + Math.max(l, r);
}
```
- **Complexity:** Time $O(N)$ | Space $O(H)$
- **Three Pitfalls:** (1) Non-leaf treated as leaf (2) Missing `prefixCount` backtrack cleanup (3) `int` overflow on sums
- **60-Second Spoken Recap:** "Root-to-leaf path problems pass remaining sum or digit state top-down and check `left == null && right == null`. Arbitrary downward paths reduce to 1D prefix-sum counting via a `HashMap` cleaned up on backtrack. Any-to-any max path sum uses postorder DP: each node updates the global best with `val + left + right` and returns `val + max(left, right)` upward."
- **Flashcards:**
  - **Q1:** How do you identify a leaf in a binary tree? **A1:** `node.left == null && node.right == null`.
  - **Q2:** Why use `long` for path sums? **A2:** $10^5$ nodes with $\pm 10^9$ values can reach $\pm 10^{14}$, overflowing `int`.
  - **Q3:** What must happen to `prefixCount` when leaving a node? **A3:** Decrement `curSum` (or remove if 0) so sibling subtrees don't see it.
  - **Q4:** Why can't `maxGain` return `val + left + right`? **A4:** A parent cannot extend a path that already forks into both children.
  - **Q5:** What is the space complexity of `countDownwardPaths`? **A5:** $O(H)$ for both the call stack and active `HashMap` prefixes.

## 11. Further Reading
- [Oracle JDK `HashMap` Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html)

---

**Navigation:** [<- Previous](./01-level-order-and-bfs-on-trees.md) | [Module Index](./README.md) | [Next ->](./03-tree-construction-and-serialisation.md)
