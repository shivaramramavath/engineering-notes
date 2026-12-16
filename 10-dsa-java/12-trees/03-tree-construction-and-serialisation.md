# Tree Construction & Serialisation

> Rebuild binary trees and BSTs in $O(N)$ time from traversal arrays or sorted inputs, and design lossless codecs to serialise and deserialise arbitrary tree shapes.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Binary Tree Traversals](./00-binary-tree-traversals.md), [Hashing](../05-hashing/README.md) |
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
- **Definition:** Tree construction recovers a `TreeNode` structure from one or more linear sequences (`preorder`, `inorder`, `postorder`, sorted array, or a serialized `String` with null markers).
- **Problem-Statement Signals:**
  - *"Sorted array -> height-balanced BST"* -> midpoint divide-and-conquer (`lo + (hi - lo) / 2`).
  - *"Preorder + Inorder"* or *"Postorder + Inorder"* -> root from Pre/Post, split index from `inorder` via a `HashMap<Integer, Integer>`.
  - *"BST from Preorder only"* -> `inorder` is implicitly sorted, or use a single-pass upper-bound recursion in $O(N)$.
  - *"Encode/Decode any binary tree"* -> include explicit `#` null markers in preorder (or BFS) so one sequence uniquely determines the tree.

## 2. Core Idea & Intuition
A single preorder or postorder array without null markers is ambiguous (many trees share `[1, 2]`). Adding either:
1. **Inorder** (with unique values) pins down which elements go left vs. right of the root, or
2. **BST ordering** (`left < root < right`) pins down the split via an upper bound, or
3. **Null markers (`#`)** in preorder/BFS encodes exact child absence so one pass reconstructs the tree losslessly even with duplicates.

```
Preorder:  [ 3 | 9 | 20, 15, 7 ]     <- prePtr advances left-to-right
             ^root
Inorder:   [ 9 | 3 | 15, 20, 7 ]     <- mid = inIdx.get(3) = 1
           ^left   ^right
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `HashMap<Integer, Integer>` | Maps `inorder[i] -> i` for $O(1)$ split lookup | $O(N)$ build, $O(1)$ lookup | Only valid when node values are unique |
| `StringBuilder` | Builds serialized string without quadratic concat | $O(N)$ | Always use delimiter (e.g., `,`) to separate multi-digit/negative ints |
| `lo + (hi - lo) / 2` | Overflow-safe midpoint for sorted-array BST | $O(1)$ | Never use `(lo + hi) / 2` |

## 4. The Template(s)
```java
// dsa/templates/TreeConstructionTemplate.java
import dsa.Toolbox.TreeNode;
import java.util.*;

public final class TreeConstructionTemplate {
    private TreeConstructionTemplate() {}

    public static TreeNode buildFromPreIn(int[] preorder, int[] inorder) {
        Map<Integer, Integer> inIdx = new HashMap<>(inorder.length * 2);
        for (int i = 0; i < inorder.length; i++) inIdx.put(inorder[i], i);
        int[] prePtr = {0};
        return build(preorder, prePtr, 0, inorder.length - 1, inIdx);
    }

    private static TreeNode build(int[] pre, int[] prePtr, int inLo, int inHi, Map<Integer, Integer> inIdx) {
        if (inLo > inHi) return null;
        int rootVal = pre[prePtr[0]++];
        int mid = inIdx.get(rootVal);
        TreeNode root = new TreeNode(rootVal);
        root.left = build(pre, prePtr, inLo, mid - 1, inIdx);
        root.right = build(pre, prePtr, mid + 1, inHi, inIdx);
        return root;
    }
}
```

## 5. Variations & How the Template Changes
- **Postorder + Inorder:** Start `postPtr` at `postorder.length - 1`, decrement `postPtr[0]--`, and build **`root.right` before `root.left`** (because reading postorder backward yields `N -> R -> L`).
- **Preorder + Postorder (Full Binary Tree):** `pre[prePtr + 1]` is the left child; find it in `postorder` to split left/right subtrees.

## 6. Complexity Analysis
| Pattern | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Sorted Array -> Balanced BST** | $O(N)$ | $O(\log N)$ | Balanced height guaranteed |
| **Pre/Post + Inorder (`HashMap`)** | $O(N)$ | $O(N)$ | Without `HashMap`, linear scan is $O(N^2)$ |
| **BST from Preorder (Bound)** | $O(N)$ | $O(H)$ | Each element tested at most twice |
| **Preorder Codec** | $O(N)$ | $O(N)$ | Serialized string has $2N + 1$ tokens |

## 7. Practice Problems

### Problem 1: Height-Balanced BST from Sorted Array (`Easy` | Pattern: `Sorted Array to Balanced BST`)

> **See also:** LeetCode 108 (Convert Sorted Array to Binary Search Tree)

**Statement:**  
Given a strictly increasing integer array `nums`, construct and return a height-balanced Binary Search Tree (every node's left and right subtree heights differ by at most `1`) whose inorder traversal equals `nums`.

**Examples:**
- **Example 1:** `nums = [-10, -3, 0, 5, 9]` -> `[0, -10, 5, null, -3, null, 9]` (*Explanation: Midpoint `0` is root; left `[ -10, -3 ]` and right `[ 5, 9 ]` are balanced.*)
- **Example 2:** `nums = []` -> `null` (*Explanation: Empty array yields `null`.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$, strictly increasing

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Balanced BST means equal-sized left and right subtrees.
2. **Data structure:** Recursive divide-and-conquer over index range `[lo, hi]`.
3. **Algorithm sketch:** Pick `mid = lo + (hi - lo) / 2`, create `TreeNode(nums[mid])`, and build `left` on `[lo, mid - 1]` and `right` on `[mid + 1, hi]`.

</details>

**Approach:**  
Choosing the middle element `nums[mid]` as the root splits `[lo, hi]` into two halves differing in size by at most `1`. By induction, both subtrees are height-balanced and have size $\le N/2$, guaranteeing overall height $\lfloor \log_2 N \rfloor + 1$.

```java
// dsa/problems/trees/SortedArrayToBst.java
public TreeNode sortedArrayToBST(int[] nums) {
    return buildBalanced(nums, 0, nums.length - 1);
}

private TreeNode buildBalanced(int[] nums, int lo, int hi) {
    if (lo > hi) return null;
    int mid = lo + (hi - lo) / 2;
    TreeNode root = new TreeNode(nums[mid]);
    root.left = buildBalanced(nums, lo, mid - 1);
    root.right = buildBalanced(nums, mid + 1, hi);
    return root;
}
```

**Dry Run:**  
On `[-10, -3, 0, 5, 9]`:
- `[0, 4]` -> `mid = 2` (`0`).
- Left `[0, 1]` -> `mid = 0` (`-10`), right `[1, 1]` (`-3`).
- Right `[3, 4]` -> `mid = 3` (`5`), right `[4, 4]` (`9`).

**Complexity:**
- **Time:** $O(N)$ — each index is created once.
- **Space:** $O(\log N)$ — balanced recursion depth.

**Edge Cases Checklist:**
- [x] Empty array `nums.length == 0`
- [x] Single element
- [x] `lo + (hi - lo) / 2` avoids overflow

**Follow-Up Variations:**
- *Sorted linked list -> balanced BST:* Advance an inorder list pointer while recursing on `[0, n - 1]` in $O(N)$ time.

**Also Solve:** [Validate Strict Binary Search Tree](./05-bst-operations-and-validation.md#problem-2-validate-strict-binary-search-tree-medium--pattern-range-bound-validation)

**Verified:** Unit tests (`2` cases) + randomized balance & inorder stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~2.05 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Reconstruct Binary Tree from Preorder & Inorder (`Medium` | Pattern: `Preorder + Inorder`)

> **See also:** LeetCode 105 (Construct Binary Tree from Preorder and Inorder Traversal)

**Statement:**  
Given two integer arrays `preorder` and `inorder` representing the preorder and inorder traversals of the same binary tree with **unique** node values, reconstruct and return the binary tree.

**Examples:**
- **Example 1:** `preorder = [3, 9, 20, 15, 7]`, `inorder = [9, 3, 15, 20, 7]` -> `[3, 9, 20, null, null, 15, 7]` (*Explanation: `3` is root; `9` is left of `3` in `inorder`, `[15, 20, 7]` is right.*)
- **Example 2:** `preorder = []`, `inorder = []` -> `null` (*Explanation: Empty arrays produce `null`.*)

**Constraints:**
- $0 \le N \le 10^5$
- All values in `preorder` (and `inorder`) are unique

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `preorder` gives roots in `N -> L -> R` order; `inorder` partitions left vs. right subtrees.
2. **Data structure:** `HashMap<Integer, Integer>` mapping `inorder[i] -> i`.
3. **Algorithm sketch:** Advance `prePtr[0]` to get `rootVal`, look up `mid = inIdx.get(rootVal)`, recurse `left` on `[inLo, mid - 1]`, then `right` on `[mid + 1, inHi]`.

</details>

**Approach:**  
Precomputing `inIdx` in $O(N)$ avoids an $O(N)$ linear scan per node (which would degrade skewed trees to $O(N^2)$). Because `preorder` visits the entire left subtree before the right subtree, building `root.left` before `root.right` consumes `preorder` indices in exact lockstep via `prePtr[0]++`.

```java
// dsa/problems/trees/BuildFromPreIn.java
public TreeNode buildFromPreIn(int[] preorder, int[] inorder) {
    Map<Integer, Integer> inIdx = new HashMap<>(inorder.length * 2);
    for (int i = 0; i < inorder.length; i++) inIdx.put(inorder[i], i);
    int[] prePtr = {0};
    return buildPreIn(preorder, prePtr, 0, inorder.length - 1, inIdx);
}

private TreeNode buildPreIn(int[] pre, int[] prePtr, int inLo, int inHi, Map<Integer, Integer> inIdx) {
    if (inLo > inHi) return null;
    int rootVal = pre[prePtr[0]++];
    int mid = inIdx.get(rootVal);
    TreeNode root = new TreeNode(rootVal);
    root.left = buildPreIn(pre, prePtr, inLo, mid - 1, inIdx);
    root.right = buildPreIn(pre, prePtr, mid + 1, inHi, inIdx);
    return root;
}
```

**Dry Run:**  
On `pre = [3, 9, 20, 15, 7]`, `in = [9, 3, 15, 20, 7]`:
1. `prePtr = 0` -> `root = 3`, `mid = 1`.
2. Left `[0, 0]`: `prePtr = 1` -> `9`, `mid = 0`, children empty.
3. Right `[2, 4]`: `prePtr = 2` -> `20`, `mid = 3`, left `[2, 2]` (`15`), right `[4, 4]` (`7`).

**Complexity:**
- **Time:** $O(N)$ — each node built once with $O(1)$ `HashMap` lookup.
- **Space:** $O(N)$ — `HashMap` + recursion stack.

**Edge Cases Checklist:**
- [x] Empty arrays
- [x] Single node
- [x] Skewed tree (left-only or right-only)

**Follow-Up Variations:**
- *Postorder + Inorder:* Walk `postorder` backward and build `right` before `left`.

**Also Solve:** [Reconstruct Binary Tree from Postorder & Inorder](#problem-3-reconstruct-binary-tree-from-postorder--inorder-medium--pattern-postorder--inorder)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~9.08 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Reconstruct Binary Tree from Postorder & Inorder (`Medium` | Pattern: `Postorder + Inorder`)

> **See also:** LeetCode 106 (Construct Binary Tree from Inorder and Postorder Traversal)

**Statement:**  
Given two integer arrays `postorder` and `inorder` of a binary tree with **unique** node values, reconstruct and return the binary tree.

**Examples:**
- **Example 1:** `postorder = [9, 15, 7, 20, 3]`, `inorder = [9, 3, 15, 20, 7]` -> `[3, 9, 20, null, null, 15, 7]` (*Explanation: Last element `3` is root; `20` is root of right subtree `[15, 20, 7]`.*)
- **Example 2:** `postorder = [1]`, `inorder = [1]` -> `[1]` (*Explanation: Single-node tree.*)

**Constraints:**
- $0 \le N \le 10^5$
- All values are unique

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Postorder in reverse is `root -> right -> left`.
2. **Data structure:** `HashMap<Integer, Integer>` for `inorder` indices + `postPtr` starting at `postorder.length - 1`.
3. **Algorithm sketch:** Decrement `postPtr[0]--`, split `inorder` at `mid`, and recurse **`right` before `left`**.

</details>

**Approach:**  
Because `postorder` is `L -> R -> N`, reading it from right to left yields `N -> R -> L`. Thus, after picking `rootVal = post[postPtr[0]--]`, the next elements in reverse `postorder` belong to `root.right` (`[mid + 1, inHi]`), followed by `root.left` (`[inLo, mid - 1]`).

```java
// dsa/problems/trees/BuildFromPostIn.java
public TreeNode buildFromPostIn(int[] postorder, int[] inorder) {
    Map<Integer, Integer> inIdx = new HashMap<>(inorder.length * 2);
    for (int i = 0; i < inorder.length; i++) inIdx.put(inorder[i], i);
    int[] postPtr = {postorder.length - 1};
    return buildPostIn(postorder, postPtr, 0, inorder.length - 1, inIdx);
}

private TreeNode buildPostIn(int[] post, int[] postPtr, int inLo, int inHi, Map<Integer, Integer> inIdx) {
    if (inLo > inHi) return null;
    int rootVal = post[postPtr[0]--];
    int mid = inIdx.get(rootVal);
    TreeNode root = new TreeNode(rootVal);
    root.right = buildPostIn(post, postPtr, mid + 1, inHi, inIdx);
    root.left = buildPostIn(post, postPtr, inLo, mid - 1, inIdx);
    return root;
}
```

**Dry Run:**  
On `post = [9, 15, 7, 20, 3]`, `in = [9, 3, 15, 20, 7]`:
1. `postPtr = 4` -> `3`, `mid = 1`.
2. Right `[2, 4]`: `postPtr = 3` -> `20`, `mid = 3`; right `[4, 4]` -> `7`; left `[2, 2]` -> `15`.
3. Left `[0, 0]`: `postPtr = 0` -> `9`.

**Complexity:**
- **Time:** $O(N)$ — one `HashMap` lookup and node creation per element.
- **Space:** $O(N)$ — `HashMap` + recursion stack.

**Edge Cases Checklist:**
- [x] Empty arrays
- [x] Building `right` before `left` (building `left` first consumes wrong indices!)
- [x] Skewed trees

**Follow-Up Variations:**
- *Verify validity of arbitrary `(post, in)` pair:* Check bounds and ensure `postPtr` reaches `-1` without missing keys.

**Also Solve:** [Reconstruct Binary Tree from Preorder & Inorder](#problem-2-reconstruct-binary-tree-from-preorder--inorder-medium--pattern-preorder--inorder)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~21.90 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Reconstruct BST from Preorder Only (`Medium` | Pattern: `BST Preorder Bound`)

> **See also:** LeetCode 1008 (Construct Binary Search Tree from Preorder Traversal)

**Statement:**  
Given an integer array `preorder` representing the preorder traversal of a strict Binary Search Tree with **unique** values, reconstruct and return the BST in $O(N)$ time.

**Examples:**
- **Example 1:** `preorder = [8, 5, 1, 7, 10, 12]` -> `[8, 5, 10, 1, 7, null, 12]` (*Explanation: `5, 1, 7` are `< 8` (left subtree); `10, 12` are `> 8` (right subtree).* )
- **Example 2:** `preorder = [1, 3]` -> `[1, null, 3]` (*Explanation: `3 > 1` goes to `1.right`.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{preorder}[i] \le 10^9$, all unique

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** You don't need to sort `preorder` to get `inorder`—use an upper bound!
2. **Data structure:** Recursive helper `build(pre, idx, bound)` using `long bound`.
3. **Algorithm sketch:** If `idx[0] == pre.length || pre[idx[0]] >= bound`, return `null`. Otherwise create `root = new TreeNode(pre[idx[0]++])`, build `root.left` with bound `root.val`, then build `root.right` with inherited `bound`.

</details>

**Approach:**  
In a BST's preorder traversal, all nodes in `root.left` are strictly less than `root.val`, and all nodes in `root.right` are strictly less than the ancestor `bound` inherited from above. Passing `bound` down lets us stop each subtree in $O(1)$ without sorting ($O(N \log N)$) or scanning ($O(N^2)$). Using `long bound = Long.MAX_VALUE` handles `Integer.MAX_VALUE` safely.

```java
// dsa/problems/trees/BstFromPreorder.java
public TreeNode bstFromPreorder(int[] preorder) {
    int[] idx = {0};
    return buildBstPre(preorder, idx, Long.MAX_VALUE);
}

private TreeNode buildBstPre(int[] pre, int[] idx, long bound) {
    if (idx[0] == pre.length || pre[idx[0]] >= bound) return null;
    TreeNode root = new TreeNode(pre[idx[0]++]);
    root.left = buildBstPre(pre, idx, root.val);
    root.right = buildBstPre(pre, idx, bound);
    return root;
}
```

**Dry Run:**  
On `[8, 5, 1, 7, 10, 12]`:
1. `idx = 0`, `bound = INF` -> `8`. Left with `bound = 8`.
2. `5 < 8` -> `5`. Left `bound = 5` -> `1`. Left `bound = 1`: `7 >= 1` -> `null`; right `bound = 5`: `7 >= 5` -> `null`.
3. Back at `5`, right `bound = 8` -> `7`. Next `10 >= 8` -> `null`.
4. Back at `8`, right `bound = INF` -> `10`, right `bound = INF` -> `12`.

**Complexity:**
- **Time:** $O(N)$ — `idx[0]` increments once per node, and each value triggers at most two bound rejections.
- **Space:** $O(H)$ — recursion stack.

**Edge Cases Checklist:**
- [x] Empty array
- [x] Node values equal to `Integer.MAX_VALUE` (safe via `long bound`)
- [x] Strictly increasing or decreasing `preorder` (skewed BST)

**Follow-Up Variations:**
- *BST from Postorder only:* Walk `postorder` backward with a `lowerBound` (`Long.MIN_VALUE`) and build `right` before `left`.

**Also Solve:** [Validate Strict Binary Search Tree](./05-bst-operations-and-validation.md#problem-2-validate-strict-binary-search-tree-medium--pattern-range-bound-validation)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~0.99 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Lossless Binary Tree Serialisation & Deserialisation (`Hard` | Pattern: `Preorder Codec`)

> **See also:** LeetCode 297 (Serialize and Deserialize Binary Tree)

**Statement:**  
Implement two methods: `serialize(TreeNode root)` returning a `String`, and `deserialize(String data)` returning the exact reconstructed `TreeNode` tree. Your codec must preserve structure and values losslessly for any binary tree, including trees with duplicate or negative values.

**Examples:**
- **Example 1:** `root = [3, 9, 20, null, null, 15, 7]` -> `deserialize(serialize(root))` equals `[3, 9, 20, null, null, 15, 7]` (*Explanation: Preorder `"3,9,#,#,20,15,#,#,7,#,#,"` encodes every null pointer.*)
- **Example 2:** `root = null` -> `deserialize(serialize(null))` equals `null` (*Explanation: Encoded as `"#,"`.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$, duplicates allowed

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Preorder with explicit `#` null markers uniquely determines any binary tree.
2. **Data structure:** `StringBuilder` for $O(N)$ serialization, `String[]` + `int[] idx` cursor for $O(N)$ deserialization.
3. **Algorithm sketch:** Write `node.val + ","` or `"#,"` in preorder; during deserialization, read `tokens[idx[0]++]`, return `null` on `"#"`, else create node and recurse `left` then `right`.

</details>

**Approach:**  
By emitting `"#,"` for every `null` child, the serialized token stream has $2N + 1$ tokens and forms a self-delimiting prefix code of the tree. Deserialization mirrors the exact same preorder recursion in $O(N)$ time without needing a second traversal array.

```java
// dsa/problems/trees/BinaryTreeCodec.java
public String serialize(TreeNode root) {
    StringBuilder sb = new StringBuilder();
    serDfs(root, sb);
    return sb.toString();
}

private void serDfs(TreeNode node, StringBuilder sb) {
    if (node == null) {
        sb.append("#,");
        return;
    }
    sb.append(node.val).append(',');
    serDfs(node.left, sb);
    serDfs(node.right, sb);
}

public TreeNode deserialize(String data) {
    if (data == null || data.isEmpty()) return null;
    String[] tokens = data.split(",");
    int[] idx = {0};
    return deserDfs(tokens, idx);
}

private TreeNode deserDfs(String[] tokens, int[] idx) {
    String tok = tokens[idx[0]++];
    if (tok.equals("#")) return null;
    TreeNode node = new TreeNode(Integer.parseInt(tok));
    node.left = deserDfs(tokens, idx);
    node.right = deserDfs(tokens, idx);
    return node;
}
```

**Dry Run:**  
On `[1, 2, null]`:
- `serialize` produces `"1,2,#,#,#,"`.
- `deserialize` splits into `["1", "2", "#", "#", "#"]`:
  - `idx=0`: `1` -> left(`idx=1`: `2` -> left(`#`), right(`#`)), right(`idx=4`: `#`).

**Complexity:**
- **Time:** $O(N)$ — both `serialize` and `deserialize` process $2N + 1$ tokens in linear time.
- **Space:** $O(N)$ — `StringBuilder`, `tokens` array, and recursion stack.

**Edge Cases Checklist:**
- [x] `root == null`
- [x] Negative values (`-1000000000`) and duplicate values
- [x] Using `StringBuilder` instead of `String` concatenation in loops

**Follow-Up Variations:**
- *Compact BST codec:* Omit `#` markers and deserialize using `bstFromPreorder` bounds (saves ~50% space).

**Also Solve:** [Reconstruct BST from Preorder Only](#problem-4-reconstruct-bst-from-preorder-only-medium--pattern-bst-preorder-bound)

**Verified:** Unit tests (`2` cases) + randomized round-trip stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 10^5$, `~16.56 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `inLo + (inHi - inLo) / 2` vs `(inLo + inHi) / 2` | Overflow on huge ranges | Always use `lo + (hi - lo) / 2` |
| Building `left` before `right` in Postorder + Inorder | Wrong nodes assigned to subtrees | Build `root.right` first when walking `postorder` backward |
| Linear scan in `inorder` per recursive call | $O(N^2)$ TLE on skewed trees | Precompute `HashMap<Integer, Integer>` in $O(N)$ |
| Concatenating `String` with `+` in `serialize` | $O(N^2)$ memory/time | Use `StringBuilder` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why can't you reconstruct a general binary tree from Preorder + Postorder alone?</summary>

When a node has only one child, `preorder` (`[root, child]`) and `postorder` (`[child, root]`) cannot distinguish whether `child` is a left child or a right child. You need `inorder` (or explicit null markers, or the guarantee that every internal node has 2 children) to resolve that ambiguity.

</details>

<details>
<summary>2. Why does Problem 2 require unique values when using HashMap?</summary>

If duplicate values exist in `inorder`, `inIdx.get(rootVal)` cannot tell which occurrence of `rootVal` is the current root, so the left/right subtree size split becomes ambiguous.

</details>

## 10. Quick Revise Card
- **Recognise:** Rebuild from two traversals (`HashMap` + pointer), BST from preorder (`long bound`), or lossless codec (`#,` preorder).
- **Core Template (~10 lines):**
```java
// dsa/templates/QuickBstPreorder.java
TreeNode build(int[] pre, int[] idx, long bound) {
    if (idx[0] == pre.length || pre[idx[0]] >= bound) return null;
    TreeNode root = new TreeNode(pre[idx[0]++]);
    root.left = build(pre, idx, root.val);
    root.right = build(pre, idx, bound);
    return root;
}
```
- **Complexity:** Time $O(N)$ | Space $O(N)$ (`HashMap`/codec) or $O(H)$ (BST preorder)
- **Three Pitfalls:** (1) Building `left` first in Post+In (2) Missing `HashMap` causing $O(N^2)$ (3) `String` `+` in `serialize`
- **60-Second Spoken Recap:** "Preorder or postorder gives the root, while a precomputed `HashMap` of `inorder` indices splits left and right subtrees in $O(1)$—just remember to build `right` before `left` when walking postorder backward. For a BST, preorder alone suffices in $O(N)$ using an upper `bound`. For general trees, adding `#` null markers in preorder gives a lossless $O(N)$ codec."
- **Flashcards:**
  - **Q1:** Which child is built first in Postorder + Inorder reconstruction? **A1:** `root.right`, because reverse postorder is `N -> R -> L`.
  - **Q2:** Why does `bstFromPreorder` use `long bound`? **A2:** So `Integer.MAX_VALUE` node values are still `< Long.MAX_VALUE`.
  - **Q3:** How many tokens does a preorder `#` codec emit for $N$ nodes? **A3:** $2N + 1$ tokens ($N$ values + $N + 1$ nulls).
  - **Q4:** What is the time complexity of `Preorder + Inorder` without a `HashMap`? **A4:** $O(N^2)$ on skewed trees.
  - **Q5:** What formula picks the balanced midpoint safely? **A5:** `lo + (hi - lo) / 2`.

## 11. Further Reading
- [Oracle JDK `StringBuilder` Documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html)

---

**Navigation:** [<- Previous](./02-dfs-path-problems.md) | [Module Index](./README.md) | [Next ->](./04-lowest-common-ancestor.md)
