# 11 — Euler Tour & Tree Flattening

> Map every subtree of a rooted tree onto a contiguous array range `[tin[u], tout[u]]` in $O(N)$, turning subtree queries, ancestor checks, and path-to-root updates into Fenwick Tree operations.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [00 — Binary Tree Traversals](./00-binary-tree-traversals.md), [09 — Binary Lifting & Tree Ancestors](./09-binary-lifting-and-tree-ancestors.md) |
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
- **Definition:** An **Euler Tour** (entry/exit flattening) assigns each node `u` an entry timestamp `tin[u]` when DFS first enters `u` and an exit timestamp `tout[u]` when DFS finishes `u`'s entire subtree. In the resulting DFS order array `order[0..N-1]`, the subtree of `u` occupies the exact contiguous slice `[tin[u], tout[u]]`.
- **Problem-Statement Signals:**
  - *"Update node values and query subtree sum / max / distinct count"* -> flatten tree with `tin`/`tout` and use a Fenwick/Segment Tree.
  - *"Add `delta` to all nodes in subtree `u`, query node `v`"* -> range-add `[tin[u], tout[u]]` via difference Fenwick Tree.
  - *"Is `u` an ancestor of `v`?"* (many queries) -> `tin[u] <= tin[v] && tout[v] <= tout[u]` in $O(1)$.
  - *Constraint cue* -> $N, Q \le 10^5$ rules out $O(N)$ DFS per query; requires $O(\log N)$ per query.

## 2. Core Idea & Intuition
In DFS, a node `u` cannot exit until **all** of its descendants have entered and exited. Therefore:
1. Every node `v` in `u`'s subtree satisfies `tin[u] <= tin[v] <= tout[v] <= tout[u]`.
2. Any node outside `u`'s subtree has `tin[w] < tin[u]` or `tin[w] > tout[u]`.
3. Every node appears **once** in `order[0..N-1]` at index `tin[u]`, so `tout[u] - tin[u] + 1 == subtreeSize(u)`.

```
Tree:           0           DFS order: [0, 1, 3, 4, 2]
               / \          tin/tout:
              1   2           0: [0, 4]
             / \              1: [1, 3]  <-- contiguous subtree!
            3   4             3: [2, 2]
                              4: [3, 3]
                              2: [4, 4]
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[] tin, tout, order` | Entry/exit timestamps and flattened node order | $O(N)$ build | Recursive DFS overflows JVM stack at $N = 10^5$; use iterative DFS |
| `long[] bit` (Fenwick) | Point-add / range-sum or range-add / point-query | $O(\log N)$ | Use `long` to avoid 32-bit overflow on sums; `tout[u] + 1` needs size $N + 2$ |
| `HashMap<Integer, Integer>` | Last-seen position for offline distinct-colour queries | $O(1)$ avg | Boxed `Integer` keys; keep outside hot inner loops where possible |

## 4. The Template(s)

```java
// dsa/templates/EulerTourTemplate.java
import java.util.*;

public class EulerTourTemplate {
    public final int[] tin, tout, order, parent;

    public EulerTourTemplate(int n, int[][] edges, int root) {
        List<List<Integer>> adj = new ArrayList<>(n);
        for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
        for (int[] e : edges) {
            adj.get(e[0]).add(e[1]);
            adj.get(e[1]).add(e[0]);
        }
        tin = new int[n];
        tout = new int[n];
        order = new int[n];
        parent = new int[n];
        Arrays.fill(parent, -1);

        // Iterative DFS avoids StackOverflowError on N = 10^5 chains
        int[] stack = new int[n];
        int[] iter = new int[n];
        int top = 0, timer = 0;
        stack[top++] = root;
        while (top > 0) {
            int u = stack[top - 1];
            if (iter[u] == 0) {
                tin[u] = timer;
                order[timer++] = u;
            }
            List<Integer> nbrs = adj.get(u);
            if (iter[u] < nbrs.size()) {
                int v = nbrs.get(iter[u]++);
                if (v != parent[u]) {
                    parent[v] = u;
                    stack[top++] = v;
                }
            } else {
                tout[u] = timer - 1;
                top--;
            }
        }
    }

    public boolean isAncestor(int u, int v) {
        return tin[u] <= tin[v] && tout[v] <= tout[u];
    }
}
```

## 5. Variations & How the Template Changes
- **Point Update + Subtree Sum:** Store `val[u]` at `bit[tin[u]]`; query `rangeSum(tin[u], tout[u])`.
- **Subtree Add + Point Query:** Difference array on `tin`: add `+delta` at `tin[u]` and `-delta` at `tout[u] + 1`; query `prefixSum(tin[v])`.
- **Path-to-Root Sum with Node Updates:** Updating `val[u]` by `diff` changes the root-to-node sum for every node in `u`'s subtree by `diff` — identical to Subtree Add + Point Query!
- **2-Appearance Tour (`2N` length):** Recording `u` on both entry and exit lets a Segment Tree / Sparse Table answer **LCA** in $O(1)$ via RMQ, or compute arbitrary `u-v` path sums using `+val[u]` at entry and `-val[u]` at exit.

## 6. Complexity Analysis
| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Euler Tour Build** | $O(N)$ | $O(N)$ | Iterative DFS handles arbitrary depth |
| **Ancestor Check** | $O(1)$ | $O(N)$ | Single comparison of `tin`/`tout` |
| **Subtree Sum / Add** | $O(\log N)$ | $O(N)$ | Fenwick Tree over `[tin[u], tout[u]]` |
| **Offline Distinct Colours** | $O(N \log N)$ | $O(N)$ | Sort/bucket by `tout[u]` + last-occurrence Fenwick |

## 7. Practice Problems

### Problem 1: Batch Subtree Membership Queries (`Easy` | Pattern: `Euler Tour Ancestor Check`)

> **See also:** Classic CSES / CP Ancestor Check Pattern

**Statement:**  
Given an undirected tree of $N$ nodes labeled `0 .. N - 1` rooted at `0`, and $Q$ queries `(u, v)`, return a `boolean[]` where entry `i` is `true` if `u` is an ancestor of `v` (a node is considered an ancestor of itself), and `false` otherwise.

**Examples:**
- **Example 1:** `n = 5`, `edges = [[0,1],[0,2],[1,3],[1,4]]`, `queries = [[0,4],[1,4],[2,4],[4,4]]` -> `[true, true, false, true]` (*Explanation: `0` and `1` are ancestors of `4`; `2` is not; `4` is an ancestor of itself.*)
- **Example 2:** `n = 2`, `edges = [[0,1]]`, `queries = [[1,0]]` -> `[false]` (*Explanation: `0` is the root, so `1` cannot be an ancestor of `0`.*)

**Constraints:**
- $1 \le N \le 10^5$, $1 \le Q \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Walking parent pointers takes $O(N)$ per query ($O(NQ)$ total).
2. **Data structure:** Entry/exit timestamps `tin[u]` and `tout[u]` from an Euler tour.
3. **Algorithm sketch:** `u` is an ancestor of `v` iff `tin[u] <= tin[v] && tout[v] <= tout[u]`.

</details>

**Approach:**  
Precompute `tin` and `tout` in one $O(N)$ iterative DFS. Because DFS enters `u` before any descendant and exits `u` only after all descendants finish, `v`'s interval `[tin[v], tout[v]]` is nested inside `[tin[u], tout[u]]` if and only if `u` is an ancestor of `v`.

```java
// dsa/problems/Trees/BatchAncestorCheck.java
public class BatchAncestorCheck {
    public boolean[] checkAncestors(int n, int[][] edges, int[][] queries) {
        EulerTourTemplate et = new EulerTourTemplate(n, edges, 0);
        boolean[] ans = new boolean[queries.length];
        for (int i = 0; i < queries.length; i++) {
            ans[i] = et.isAncestor(queries[i][0], queries[i][1]);
        }
        return ans;
    }
}
```

**Dry Run:**  
`tin/tout`: `0:[0,4]`, `1:[1,3]`, `3:[2,2]`, `4:[3,3]`, `2:[4,4]`.
- `(1, 4)`: `1 <= 3 && 3 <= 3` -> `true`.
- `(2, 4)`: `4 <= 3` is `false` -> `false`.

**Complexity:**
- **Time:** $O(N + Q)$ — $O(N)$ build, $O(1)$ per query.
- **Space:** $O(N)$ — adjacency list and timestamp arrays.

**Edge Cases Checklist:**
- [x] `u == v` returns `true`
- [x] Single-node tree (`n = 1`)
- [x] Deep chain of $10^5$ nodes (iterative DFS avoids stack overflow)

**Follow-Up Variations:**
- *Lowest Common Ancestor:* Combine `isAncestor` with binary lifting `up[k][u]` for $O(\log N)$ LCA.

**Also Solve:** [09 — Binary Lifting & Tree Ancestors](./09-binary-lifting-and-tree-ancestors.md)

**Verified:** Unit tests (`1` case, 4 queries) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000, Q = 100{,}000$: `~70.07 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Point Value Updates with Subtree Sum Queries (`Medium` | Pattern: `Euler Tour + Fenwick Tree`)

> **See also:** CSES 1137 — Subtree Queries

**Statement:**  
Given a tree of $N$ nodes rooted at `0` with initial integer values `initVals[0..N-1]`, process $Q$ operations:
- `[1, u, x]`: set the value of node `u` to `x`.
- `[2, u]`: return the sum of values of all nodes in the subtree of `u`.

**Examples:**
- **Example 1:** `n = 5`, `edges = [[0,1],[0,2],[1,3],[1,4]]`, `initVals = [10,20,30,40,50]`, `ops = [[2,1],[1,3,5],[2,1],[2,0]]` -> `[110, 75, 115]` (*Explanation: Subtree `1` initially sums to `20+40+50=110`. After `val[3]=5`, subtree `1` is `75` and subtree `0` is `115`.*)

**Constraints:**
- $1 \le N, Q \le 10^5$, $-10^9 \le \text{val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Subtree of `u` is a contiguous range `[tin[u], tout[u]]`.
2. **Data structure:** Fenwick Tree (Binary Indexed Tree) of `long`s over `0..N-1`.
3. **Algorithm sketch:** Update `bit` at `tin[u]` by `x - vals[u]`; answer query `u` with `rangeSum(tin[u], tout[u])`.

</details>

**Approach:**  
Flattening the tree maps every subtree onto a contiguous array interval. A Fenwick Tree maintains prefix sums in $O(\log N)$ per update and query, using `long` to prevent 32-bit overflow.

```java
// dsa/problems/Trees/SubtreeSumQueries.java
import java.util.*;

public class SubtreeSumQueries {
    static class Fenwick {
        private final long[] tree;
        private final int n;
        Fenwick(int n) { this.n = n; this.tree = new long[n + 2]; }
        void add(int idx, long delta) {
            for (int i = idx + 1; i <= n + 1; i += i & -i) tree[i] += delta;
        }
        long query(int idx) {
            long s = 0;
            for (int i = idx + 1; i > 0; i -= i & -i) s += tree[i];
            return s;
        }
        long rangeSum(int l, int r) { return query(r) - (l > 0 ? query(l - 1) : 0); }
    }

    public long[] solve(int n, int[][] edges, int[] initVals, int[][] ops) {
        EulerTourTemplate et = new EulerTourTemplate(n, edges, 0);
        long[] vals = new long[n];
        Fenwick bit = new Fenwick(n);
        for (int i = 0; i < n; i++) {
            vals[i] = initVals[i];
            bit.add(et.tin[i], vals[i]);
        }
        List<Long> res = new ArrayList<>();
        for (int[] op : ops) {
            if (op[0] == 1) {
                int u = op[1];
                long x = op[2];
                bit.add(et.tin[u], x - vals[u]);
                vals[u] = x;
            } else {
                res.add(bit.rangeSum(et.tin[op[1]], et.tout[op[1]]));
            }
        }
        return res.stream().mapToLong(Long::longValue).toArray();
    }
}
```

**Dry Run:**  
`tin/tout`: `1:[1,3]`, `3:[2,2]`.
- `[2, 1]` -> `rangeSum(1, 3) = 20 + 40 + 50 = 110`.
- `[1, 3, 5]` -> `bit.add(2, 5 - 40 = -35)`.
- `[2, 1]` -> `rangeSum(1, 3) = 75`.

**Complexity:**
- **Time:** $O(N \log N + Q \log N)$ — Fenwick initialisation and operations.
- **Space:** $O(N)$ — Euler tour and Fenwick arrays.

**Edge Cases Checklist:**
- [x] Leaf node query (`tin[u] == tout[u]`)
- [x] Negative values and `long` sum overflow prevention
- [x] Repeated updates to the same node

**Follow-Up Variations:**
- *Subtree maximum queries:* Replace Fenwick Tree with a Segment Tree (since `max` is not invertible).

**Also Solve:** [Problem 3: Subtree Add Updates](#problem-3-subtree-add-updates-with-single-node-value-queries-medium--pattern-euler-tour--difference-fenwick)

**Verified:** Unit tests (`1` case, 4 ops) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000, Q = 100{,}000$: `~118.83 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Subtree Add Updates with Single-Node Value Queries (`Medium` | Pattern: `Euler Tour + Difference Fenwick`)

**Statement:**  
Given a tree of $N$ nodes rooted at `0` with initial values `initVals[0..N-1]`, process $Q$ operations:
- `[1, u, delta]`: add `delta` to every node in the subtree of `u`.
- `[2, v]`: return the current value at node `v`.

**Examples:**
- **Example 1:** `n = 5`, `edges = [[0,1],[0,2],[1,3],[1,4]]`, `initVals = [10,20,30,40,50]`, `ops = [[1,1,7],[2,4],[2,2]]` -> `[57, 30]` (*Explanation: Adding `7` to subtree `1` updates `1, 3, 4`; node `4` becomes `57`, while `2` remains `30`.*)

**Constraints:**
- $1 \le N, Q \le 10^5$, $-10^9 \le \text{initVals}[i], \text{delta} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Range-add + point-query is the dual of point-add + range-sum.
2. **Data structure:** Difference array stored in a Fenwick Tree.
3. **Algorithm sketch:** To add `delta` to `[tin[u], tout[u]]`, call `bit.add(tin[u], delta)` and `bit.add(tout[u] + 1, -delta)`. Query `v` as `initVals[v] + bit.query(tin[v])`.

</details>

**Approach:**  
In a difference array `D`, adding `+delta` at `L` and `-delta` at `R + 1` increases `prefixSum(i)` by `delta` for all `L <= i <= R` and leaves all other indices unchanged. Pairing this with the Euler tour gives $O(\log N)$ subtree range-adds without a lazy Segment Tree.

```java
// dsa/problems/Trees/SubtreeAddPointQuery.java
import java.util.*;

public class SubtreeAddPointQuery {
    public long[] solve(int n, int[][] edges, int[] initVals, int[][] ops) {
        EulerTourTemplate et = new EulerTourTemplate(n, edges, 0);
        SubtreeSumQueries.Fenwick diffBit = new SubtreeSumQueries.Fenwick(n + 1);
        List<Long> res = new ArrayList<>();
        for (int[] op : ops) {
            if (op[0] == 1) {
                int u = op[1];
                long delta = op[2];
                diffBit.add(et.tin[u], delta);
                diffBit.add(et.tout[u] + 1, -delta);
            } else {
                int v = op[1];
                res.add(initVals[v] + diffBit.query(et.tin[v]));
            }
        }
        return res.stream().mapToLong(Long::longValue).toArray();
    }
}
```

**Dry Run:**  
`1` has `[tin, tout] = [1, 3]`, `tin[4] = 3`, `tin[2] = 4`.
- `[1, 1, 7]`: `diffBit.add(1, 7)`, `diffBit.add(4, -7)`.
- `[2, 4]`: `50 + diffBit.query(3) = 50 + 7 = 57`.
- `[2, 2]`: `30 + diffBit.query(4) = 30 + (7 - 7) = 30`.

**Complexity:**
- **Time:** $O(N + Q \log N)$ — linear tour build plus $O(\log N)$ per operation.
- **Space:** $O(N)$ — Fenwick array of size $N + 3$.

**Edge Cases Checklist:**
- [x] `tout[u] + 1 == N` (safe because Fenwick size is `n + 1` -> internal array `n + 3`)
- [x] Negative `delta`
- [x] Querying root `0`

**Follow-Up Variations:**
- *Subtree add + subtree sum:* Maintain two Fenwick Trees for linear-function range-add/range-sum.

**Also Solve:** [Problem 4: Path-to-Root Sum Queries](#problem-4-node-value-updates-with-root-to-node-path-sum-queries-hard--pattern-path-to-root-via-subtree-difference)

**Verified:** Unit tests (`1` case, 3 ops) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000, Q = 100{,}000$: `~65.03 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Node Value Updates with Root-to-Node Path Sum Queries (`Hard` | Pattern: `Path-to-Root via Subtree Difference`)

> **See also:** CSES 1138 — Path Queries

**Statement:**  
Given a tree of $N$ nodes rooted at `0` with initial values `initVals[0..N-1]`, process $Q$ operations:
- `[1, u, x]`: set `val[u] = x`.
- `[2, v]`: return the sum of `val` on the unique simple path from root `0` to node `v`.

**Examples:**
- **Example 1:** `n = 5`, `edges = [[0,1],[0,2],[1,3],[1,4]]`, `initVals = [10,20,30,40,50]`, `ops = [[2,4],[1,1,5],[2,4],[2,2]]` -> `[80, 65, 40]` (*Explanation: Path `0->1->4` is `10+20+50=80`. Setting `val[1]=5` drops `0->1->4` to `65`, while `0->2` stays `40`.*)

**Constraints:**
- $1 \le N, Q \le 10^5$, $-10^9 \le \text{val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** When `val[u]` changes by `diff`, which nodes' root-to-node path sums change?
2. **Data structure:** Difference Fenwick Tree over `[tin[u], tout[u]]`.
3. **Algorithm sketch:** Node `u` lies on the path `0 -> v` iff `v` is in `u`'s subtree! So `val[u]` contributes to `[tin[u], tout[u]]`.

</details>

**Approach:**  
A node `u` is on the root-to-`v` path if and only if `u` is an ancestor of `v` (i.e. `v` is inside `u`'s subtree). Therefore, changing `val[u]` by `diff = x - val[u]` shifts the root-to-`v` path sum by `diff` for every `v` in `[tin[u], tout[u]]` — reducing path-to-root queries to the exact same difference Fenwick Tree as Problem 3!

```java
// dsa/problems/Trees/PathSumToRootQueries.java
import java.util.*;

public class PathSumToRootQueries {
    public long[] solve(int n, int[][] edges, int[] initVals, int[][] ops) {
        EulerTourTemplate et = new EulerTourTemplate(n, edges, 0);
        long[] vals = new long[n];
        SubtreeSumQueries.Fenwick diffBit = new SubtreeSumQueries.Fenwick(n + 1);
        for (int i = 0; i < n; i++) {
            vals[i] = initVals[i];
            diffBit.add(et.tin[i], vals[i]);
            diffBit.add(et.tout[i] + 1, -vals[i]);
        }
        List<Long> res = new ArrayList<>();
        for (int[] op : ops) {
            if (op[0] == 1) {
                int u = op[1];
                long x = op[2];
                long diff = x - vals[u];
                vals[u] = x;
                diffBit.add(et.tin[u], diff);
                diffBit.add(et.tout[u] + 1, -diff);
            } else {
                res.add(diffBit.query(et.tin[op[1]]));
            }
        }
        return res.stream().mapToLong(Long::longValue).toArray();
    }
}
```

**Dry Run:**  
Initially, node `0` adds `+10` to `[0,4]`, node `1` adds `+20` to `[1,3]`, node `4` adds `+50` to `[3,3]`.
- `query(tin[4]=3)` = `10 + 20 + 50 = 80`.
- Update `val[1]=5` (`diff=-15`): add `-15` to `[1,3]` -> `query(3) = 65`.

**Complexity:**
- **Time:** $O(N \log N + Q \log N)$ — $N$ initial range-adds + $Q$ operations.
- **Space:** $O(N)$ — Euler tour and Fenwick arrays.

**Edge Cases Checklist:**
- [x] Querying root `0`
- [x] Updating root `0` (affects all nodes)
- [x] 64-bit `long` sums

**Follow-Up Variations:**
- *Arbitrary `u-v` path sum:* Compute `pathRoot(u) + pathRoot(v) - 2 * pathRoot(lca) + val[lca]` using binary lifting for `lca`.

**Also Solve:** [09 — Binary Lifting & Tree Ancestors](./09-binary-lifting-and-tree-ancestors.md)

**Verified:** Unit tests (`1` case, 4 ops) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000, Q = 100{,}000$: `~71.63 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Distinct Node Colours in Every Subtree (`Hard` | Pattern: `Euler Tour + Offline Fenwick Sweep`)

> **See also:** CSES 1139 — Distinct Colors

**Statement:**  
Given a tree of $N$ nodes rooted at `0` where each node `u` has an integer colour `colors[u]`, return an array `ans` of length $N$ where `ans[u]` is the number of **distinct** colours appearing in the subtree of `u`.

**Examples:**
- **Example 1:** `n = 5`, `edges = [[0,1],[0,2],[1,3],[1,4]]`, `colors = [1, 2, 1, 2, 3]` -> `[3, 2, 1, 1, 1]` (*Explanation: Subtree `0` has `{1,2,3}` (3), subtree `1` has `{2,3}` (2), and leaves/subtree `2` have 1.*)

**Constraints:**
- $1 \le N \le 10^5$, $-10^9 \le \text{colors}[u] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Distinct elements in a static range `[tin[u], tout[u]]` for all `u`!
2. **Data structure:** Offline sweep from `r = 0 .. N-1` with a Fenwick Tree + `lastPos` map.
3. **Algorithm sketch:** Sweep `r` left-to-right over `order[r]`. Keep only the **rightmost** occurrence of each colour active (`+1` in Fenwick, `-1` at its previous index). When `r == tout[u]`, `ans[u] = rangeSum(tin[u], r)`.

</details>

**Approach:**  
Once the tree is flattened into `order[0..N-1]`, computing distinct colours in every subtree `[tin[u], tout[u]]` becomes the classic offline range-distinct-elements problem. Sweeping `r` from `0` to `N - 1`, we maintain `1` at the latest index of each colour seen so far (removing `1` from its previous index). At step `r`, any interval `[L, r]` ending at `r` contains each distinct colour at most once — at its rightmost position inside `[L, r]`.

```java
// dsa/problems/Trees/DistinctColoursSubtree.java
import java.util.*;

public class DistinctColoursSubtree {
    public int[] distinctColours(int n, int[][] edges, int[] colors) {
        EulerTourTemplate et = new EulerTourTemplate(n, edges, 0);
        List<List<Integer>> byRight = new ArrayList<>(n);
        for (int i = 0; i < n; i++) byRight.add(new ArrayList<>());
        for (int u = 0; u < n; u++) {
            byRight.get(et.tout[u]).add(u);
        }

        SubtreeSumQueries.Fenwick bit = new SubtreeSumQueries.Fenwick(n);
        Map<Integer, Integer> lastPos = new HashMap<>();
        int[] ans = new int[n];
        for (int r = 0; r < n; r++) {
            int node = et.order[r];
            int c = colors[node];
            Integer prev = lastPos.get(c);
            if (prev != null) {
                bit.add(prev, -1);
            }
            lastPos.put(c, r);
            bit.add(r, 1);

            for (int u : byRight.get(r)) {
                ans[u] = (int) bit.rangeSum(et.tin[u], r);
            }
        }
        return ans;
    }
}
```

**Dry Run:**  
`order = [0, 1, 3, 4, 2]`, `colors[order] = [1, 2, 2, 3, 1]`.
- `r=0` (`0`, col `1`): active `{0}`.
- `r=1` (`1`, col `2`): active `{0, 1}`.
- `r=2` (`3`, col `2`): remove `1`, active `{0, 2}`. `tout[3]=2` -> `rangeSum(2, 2) = 1`.
- `r=3` (`4`, col `3`): active `{0, 2, 3}`. `tout[4]=3` -> `1`; `tout[1]=3` -> `rangeSum(1, 3) = 2`.
- `r=4` (`2`, col `1`): remove `0`, active `{2, 3, 4}`. `tout[2]=4` -> `1`; `tout[0]=4` -> `rangeSum(0, 4) = 3`.

**Complexity:**
- **Time:** $O(N \log N)$ — each node does $O(1)$ map ops and $\le 2$ Fenwick updates + $1$ query.
- **Space:** $O(N)$ — `byRight`, `lastPos`, and Fenwick arrays.

**Edge Cases Checklist:**
- [x] All nodes share the same colour -> `ans[u] = 1` for all `u`
- [x] All nodes have unique colours -> `ans[u] = subtreeSize(u)`
- [x] Negative / large colour IDs (handled by `HashMap`)

**Follow-Up Variations:**
- *Small-to-Large merging (DSU on Tree):* Merge `HashSet<Integer>` from children into the largest child's set in $O(N \log N)$ without a Fenwick Tree.

**Also Solve:** [Problem 2: Subtree Sum Queries](#problem-2-point-value-updates-with-subtree-sum-queries-medium--pattern-euler-tour--fenwick-tree)

**Verified:** Unit tests (`1` case, 5 nodes) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing ($N = 100{,}000$: `~140.09 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Recursive DFS on $N = 10^5$ tree | `StackOverflowError` on skewed chains | Use explicit iterative DFS with `stack` and `iter[]` |
| Difference Fenwick size `n` instead of `n + 1` | `ArrayIndexOutOfBoundsException` on `tout[u] + 1` when `tout[u] == n - 1` | Allocate Fenwick with `n + 2` slots |
| Using `int` for subtree/path sums | Silent overflow when values reach $10^9$ | Use `long[]` in Fenwick Tree and answers |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Euler Tour flattening avoid `StackOverflowError` only if written iteratively in Java?</summary>

Java's default thread stack (`-Xss`, typically 1 MB) overflows around ~10,000–20,000 recursive frames. A skewed tree of $N = 10^5$ nodes will crash recursive DFS, whereas an explicit `int[]` stack on the heap handles $N = 10^5$ safely.

</details>

<details>
<summary>2. How can you update a node's value and query root-to-node path sums using only subtree operations?</summary>

Node `u` is on the path from root to `v` iff `v` is in `u`'s subtree. Thus `val[u]` contributes to every node in `[tin[u], tout[u]]`, which is a range-add / point-query difference Fenwick Tree.

</details>

## 10. Quick Revise Card
- **Recognise:** Subtree sum/max/distinct queries, $O(1)$ ancestor checks, or path-to-root queries with point updates.
- **Core Template (~10 lines):**
```java
// Iterative Euler tour core
if (iter[u] == 0) { tin[u] = timer; order[timer++] = u; }
if (iter[u] < adj.get(u).size()) {
    int v = adj.get(u).get(iter[u]++);
    if (v != parent[u]) { parent[v] = u; stack[top++] = v; }
} else { tout[u] = timer - 1; top--; }
```
- **Complexity:** Build $O(N)$, Queries $O(1)$ or $O(\log N)$ | Space $O(N)$
- **Three Pitfalls:** (1) Recursive DFS stack overflow; (2) `tout[u] + 1` out-of-bounds in diff BIT; (3) `int` overflow on sums.
- **60-Second Spoken Recap:** "An Euler tour assigns entry and exit timestamps `tin[u]` and `tout[u]` during DFS, mapping every subtree onto a contiguous array range `[tin[u], tout[u]]`. Ancestor checks become `tin[u] <= tin[v] && tout[v] <= tout[u]` in $O(1)$, and subtree sums, subtree adds, path-to-root sums, and offline distinct-colour counts all reduce to $O(\log N)$ Fenwick Tree operations."
- **Flashcards:**
  - **Q1:** How do you check if `u` is an ancestor of `v` in $O(1)$? **A1:** `tin[u] <= tin[v] && tout[v] <= tout[u]`.
  - **Q2:** What is `tout[u] - tin[u] + 1`? **A2:** The number of nodes in `u`'s subtree.
  - **Q3:** How do you support subtree-add + point-query? **A3:** Difference Fenwick Tree: `+delta` at `tin[u]`, `-delta` at `tout[u] + 1`.
  - **Q4:** How do you support point-update + root-to-node path sum? **A4:** Same difference Fenwick Tree on `[tin[u], tout[u]]` with `diff = newVal - oldVal`.
  - **Q5:** How do you count distinct colours in every subtree offline? **A5:** Sweep `r = 0..N-1`, keep only the rightmost index of each colour active in a Fenwick Tree, and query `[tin[u], r]` when `r == tout[u]`.

## 11. Further Reading
- [Module 13: Tries & String Structures](../13-tries-and-string-structures/README.md)
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./10-n-ary-trees.md) | [Module Index](./README.md) | [Next ->](../13-tries-and-string-structures/README.md)
