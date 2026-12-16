# 00 — Segment Tree (Point & Range Updates, Lazy Propagation)

> A binary tree over array intervals that answers associative range queries and applies point or range updates in $O(\log N)$ time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [Module 07: Prefix Sums](../07-prefix-sums-and-sorting/README.md), [Module 12: Trees](../12-trees/README.md) |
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
- **Definition:** A Segment Tree is a complete-style binary tree stored in a flat array of size $4N$, where each node stores the aggregate (sum, min, max, gcd, or a custom struct) of a contiguous subarray `[l, r]`. Leaves represent single elements `[i, i]`, and internal node `u` merges children `2*u` (`[l, mid]`) and `2*u + 1` (`[mid + 1, r]`).
- **Problem-Statement Signals:**
  - *Interleaved range queries and updates* -> Prefix sums fail when values mutate; a Segment Tree keeps both in $O(\log N)$.
  - *Range updates (add `delta` or assign `val` to `[l, r]`)* -> Lazy propagation defers pushing updates down until a child is actually visited.
  - *Non-invertible range operations (`min`, `max`, `gcd`, max subarray sum)* -> Fenwick Trees cannot subtract `min`/`max`, whereas Segment Trees merge any associative operation.
  - *Constraint cue* -> $N, Q \le 10^5$ or $2 \times 10^5$ requires $O((N + Q) \log N)$.

## 2. Core Idea & Intuition
Splitting `[0, n - 1]` in half at every level produces a tree of height $\lceil \log_2 N \rceil$. Any query range `[ql, qr]` decomposes into at most $2 \lceil \log_2 N \rceil$ canonical tree nodes (at most 2 nodes per level).

```text
                  [0..7] (node 1)
                 /               \
          [0..3] (2)           [4..7] (3)
          /       \            /        \
      [0..1](4) [2..3](5)  [4..5](6)  [6..7](7)
```

With **Lazy Propagation**, when an update `[ql, qr]` completely covers node `u` (`ql <= l && r <= qr`), we update `tree[u]` immediately, record the pending operation in `lazy[u]`, and **stop**. Only when a future query or partial update descends into `u`'s children do we `push(u)` down to `2*u` and `2*u + 1`.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `long[] tree = new long[4 * n]` | Flat 1-indexed binary tree storage | $O(N)$ space | Using `2 * n` is only safe for iterative power-of-2; recursive needs `4 * n`. |
| `long[] lazy`, `boolean[] hasLazy` | Deferred range updates | $O(1)$ per push | Using `0` as "no lazy" breaks range-assign when `0` is a valid assigned value. |
| `record Node(...)` | Immutable custom node state | $O(1)$ merge | Allocate carefully in tight loops if GC pressure matters; use primitive arrays for extreme constraints. |
| `l + (r - l) / 2` | Overflow-safe midpoint | $O(1)$ | Never write `(l + r) / 2`. |

## 4. The Template(s)
```java
// dsa/templates/LazySegmentTree.java
public class LazySegmentTree {
    private final int n;
    private final long[] tree;
    private final long[] lazy;

    public LazySegmentTree(int[] nums) {
        this.n = nums.length;
        this.tree = new long[4 * Math.max(1, n)];
        this.lazy = new long[4 * Math.max(1, n)];
        if (n > 0) build(1, 0, n - 1, nums);
    }

    private void build(int node, int l, int r, int[] nums) {
        if (l == r) {
            tree[node] = nums[l];
            return;
        }
        int mid = l + (r - l) / 2;
        build(2 * node, l, mid, nums);
        build(2 * node + 1, mid + 1, r, nums);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }

    private void push(int node, int l, int r) {
        if (lazy[node] != 0) {
            int mid = l + (r - l) / 2;
            long add = lazy[node];
            tree[2 * node] += add * (mid - l + 1);
            lazy[2 * node] += add;
            tree[2 * node + 1] += add * (r - mid);
            lazy[2 * node + 1] += add;
            lazy[node] = 0;
        }
    }

    public void rangeAdd(int ql, int qr, long delta) {
        rangeAdd(1, 0, n - 1, ql, qr, delta);
    }

    private void rangeAdd(int node, int l, int r, int ql, int qr, long delta) {
        if (qr < l || r < ql) return;
        if (ql <= l && r <= qr) {
            tree[node] += delta * (r - l + 1);
            lazy[node] += delta;
            return;
        }
        push(node, l, r);
        int mid = l + (r - l) / 2;
        rangeAdd(2 * node, l, mid, ql, qr, delta);
        rangeAdd(2 * node + 1, mid + 1, r, ql, qr, delta);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }

    public long query(int ql, int qr) {
        return query(1, 0, n - 1, ql, qr);
    }

    private long query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0L;
        if (ql <= l && r <= qr) return tree[node];
        push(node, l, r);
        int mid = l + (r - l) / 2;
        return query(2 * node, l, mid, ql, qr) + query(2 * node + 1, mid + 1, r, ql, qr);
    }
}
```

## 5. Variations & How the Template Changes
- **Iterative Bottom-Up Segment Tree:** Uses `2 * n` space (`tree[n + i]` for leaves) and a `while (l <= r)` loop for point updates + range queries with tiny constant factors, though lazy propagation is trickier.
- **Range Assign vs Range Add:** For range assignment (`nums[l..r] = val`), use `boolean[] hasLazy` so assigning `0` is distinguishable from "no pending tag".
- **Segment Tree Walk (Descent):** Find the leftmost index `i >= ql` with `nums[i] >= target` in a single $O(\log N)$ descent without binary search ($O(\log^2 N)$).
- **Dynamic / Sparse Segment Tree:** Allocate left/right child pointers on demand when coordinates reach $10^9$ without coordinate compression.

## 6. Complexity Analysis
| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Build** | $O(N)$ | $O(N)$ | Visits each of the $\le 2N - 1$ active nodes once; `4N` array avoids bounds issues. |
| **Point Update** | $O(\log N)$ | $O(\log N)$ stack | Updates one root-to-leaf path. |
| **Range Update (Lazy)** | $O(\log N)$ | $O(\log N)$ stack | Visits at most $4 \lceil \log_2 N \rceil$ nodes. |
| **Range Query** | $O(\log N)$ | $O(\log N)$ stack | Combines at most $2 \lceil \log_2 N \rceil$ canonical segments. |

## 7. Practice Problems

### Problem 1: Dynamic Subarray Sum Queries (`Easy` | Pattern: `Point Update + Range Sum`)

> **See also:** Classic Range Sum Query - Mutable

**Statement:**  
Given an integer array `nums` of length $n$, process $q$ operations of two types:
1. `update(idx, val)`: set `nums[idx] = val`.
2. `query(l, r)`: return the sum of elements `nums[l..r]` inclusive as a `long`.

**Examples:**
- **Example 1:** `nums = [2, -1, 5, 3, -4]`, `query(0, 4)` -> `5` (*Explanation: $2 - 1 + 5 + 3 - 4 = 5$.*)
- **Example 2:** After `update(1, 4)` on Example 1, `query(1, 3)` -> `12` (*Explanation: $4 + 5 + 3 = 12$.*)

**Constraints:**
- $1 \le n \le 10^5$, $1 \le q \le 10^5$
- $-10^9 \le \text{nums}[i], \text{val} \le 10^9$, $0 \le l \le r < n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Interleaved point assignments and range sums.
2. **Data structure:** Standard recursive Segment Tree storing `long` sums.
3. **Algorithm sketch:** Build in $O(N)$; on `update`, descend to leaf `idx` and recompute parent sums on the way back; on `query`, return `0` outside `[ql, qr]` and `tree[node]` when `[l, r]` is inside `[ql, qr]`.

</details>

**Approach:**  
A prefix sum array handles static queries in $O(1)$ but costs $O(N)$ per update. A Segment Tree stores partial sums over dyadic intervals so both `update` and `query` touch $O(\log N)$ nodes. Using `long[]` prevents 32-bit overflow when summing up to $10^5$ values of magnitude $10^9$.

```java
// dsa/problems/advds/SegTreeSum.java
public class SegTreeSum {
    private final int n;
    private final long[] tree;

    public SegTreeSum(int[] nums) {
        this.n = nums.length;
        this.tree = new long[4 * Math.max(1, n)];
        if (n > 0) build(1, 0, n - 1, nums);
    }

    private void build(int node, int l, int r, int[] nums) {
        if (l == r) {
            tree[node] = nums[l];
            return;
        }
        int mid = l + (r - l) / 2;
        build(2 * node, l, mid, nums);
        build(2 * node + 1, mid + 1, r, nums);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }

    public void update(int idx, int val) {
        update(1, 0, n - 1, idx, val);
    }

    private void update(int node, int l, int r, int idx, int val) {
        if (l == r) {
            tree[node] = val;
            return;
        }
        int mid = l + (r - l) / 2;
        if (idx <= mid) update(2 * node, l, mid, idx, val);
        else update(2 * node + 1, mid + 1, r, idx, val);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }

    public long query(int ql, int qr) {
        return query(1, 0, n - 1, ql, qr);
    }

    private long query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0L;
        if (ql <= l && r <= qr) return tree[node];
        int mid = l + (r - l) / 2;
        return query(2 * node, l, mid, ql, qr) + query(2 * node + 1, mid + 1, r, ql, qr);
    }
}
```

**Dry Run:**  
For `nums = [2, -1, 5, 3, -4]`: root `[0..4]` has sum `5`, left `[0..2]` has `6`, right `[3..4]` has `-1`. Calling `update(1, 4)` updates leaf `[1..1]` to `4`, then `[0..1]` becomes `2 + 4 = 6`, `[0..2]` becomes `6 + 5 = 11`, root becomes `11 + (-1) = 10`. `query(1, 3)` combines `[1..1]` (`4`), `[2..2]` (`5`), and `[3..3]` (`3`) -> `12`.

**Complexity:**
- **Time:** $O(N)$ build, $O(\log N)$ per `update` / `query`.
- **Space:** $O(N)$ (`4 * n` longs).

**Edge Cases Checklist:**
- [x] Single-element array (`n = 1`)
- [x] Negative values and `Integer.MAX_VALUE` sums (handled by `long[]`)
- [x] Full-range query `[0, n - 1]` and single-index query `[i, i]`

**Follow-Up Variations:**
- *Delta updates instead of assignment:* Change `tree[node] = val` to `tree[node] += delta` in the leaf case.

**Also Solve:** [Note 01 P1: Running Ledger with Point Adjustments](./01-fenwick-tree-bit.md#problem-1-running-ledger-with-point-adjustments-easy--pattern-point-add--range-sum-bit)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~24.6 ms` for $N=10^5, Q=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Range Minimum Tracker with Updates (`Easy` | Pattern: `Point Update + Range Min`)

**Statement:**  
Given an integer array `nums` of length $n$, support:
1. `update(idx, val)`: set `nums[idx] = val`.
2. `query(l, r)`: return $\min_{l \le i \le r} \text{nums}[i]$.

**Examples:**
- **Example 1:** `nums = [7, 2, 9, 4, 1]`, `query(0, 3)` -> `2` (*Explanation: $\min(7, 2, 9, 4) = 2$.*)
- **Example 2:** After `update(1, 10)`, `query(0, 3)` -> `4` (*Explanation: $\min(7, 10, 9, 4) = 4$.*)

**Constraints:**
- $1 \le n \le 10^5$, $1 \le q \le 10^5$
- $-10^9 \le \text{nums}[i], \text{val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `min` is not invertible, so Fenwick Tree cannot handle arbitrary `[l, r]` queries with updates.
2. **Data structure:** Segment Tree storing `int` minimums.
3. **Algorithm sketch:** Replace `+` with `Math.min` and the out-of-range identity `0` with `Integer.MAX_VALUE`.

</details>

**Approach:**  
Because `Math.min` is associative with identity `Integer.MAX_VALUE`, a Segment Tree merges child minimums in $O(1)$ per node and answers `[ql, qr]` in $O(\log N)$ time.

```java
// dsa/problems/advds/SegTreeMin.java
public class SegTreeMin {
    private final int n;
    private final int[] tree;

    public SegTreeMin(int[] nums) {
        this.n = nums.length;
        this.tree = new int[4 * Math.max(1, n)];
        java.util.Arrays.fill(this.tree, Integer.MAX_VALUE);
        if (n > 0) build(1, 0, n - 1, nums);
    }

    private void build(int node, int l, int r, int[] nums) {
        if (l == r) {
            tree[node] = nums[l];
            return;
        }
        int mid = l + (r - l) / 2;
        build(2 * node, l, mid, nums);
        build(2 * node + 1, mid + 1, r, nums);
        tree[node] = Math.min(tree[2 * node], tree[2 * node + 1]);
    }

    public void update(int idx, int val) {
        update(1, 0, n - 1, idx, val);
    }

    private void update(int node, int l, int r, int idx, int val) {
        if (l == r) {
            tree[node] = val;
            return;
        }
        int mid = l + (r - l) / 2;
        if (idx <= mid) update(2 * node, l, mid, idx, val);
        else update(2 * node + 1, mid + 1, r, idx, val);
        tree[node] = Math.min(tree[2 * node], tree[2 * node + 1]);
    }

    public int query(int ql, int qr) {
        return query(1, 0, n - 1, ql, qr);
    }

    private int query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return Integer.MAX_VALUE;
        if (ql <= l && r <= qr) return tree[node];
        int mid = l + (r - l) / 2;
        return Math.min(query(2 * node, l, mid, ql, qr), query(2 * node + 1, mid + 1, r, ql, qr));
    }
}
```

**Dry Run:**  
On `[7, 2, 9, 4, 1]`, `[0..2]` holds `2`, `[3..4]` holds `1`. `query(0, 3)` takes `[0..2]` (`2`) and `[3..3]` (`4`), returning `2`. Updating index `1` to `10` raises `[0..2]` to `7`, so `query(0, 3)` returns `min(7, 4) = 4`.

**Complexity:**
- **Time:** $O(N)$ build, $O(\log N)$ per operation.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [x] Array containing `Integer.MAX_VALUE` or `Integer.MIN_VALUE`
- [x] Single-element queries `[i, i]`

**Follow-Up Variations:**
- *Static array (no updates):* Use a [Sparse Table](./02-sparse-table-and-rmq.md) for $O(1)$ query time.

**Also Solve:** [Note 02 P1: Static Range Minimum Queries](./02-sparse-table-and-rmq.md#problem-1-static-range-minimum-queries-easy--pattern-static-idempotent-rmq)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 3: Bulk Range Increment and Sum (`Medium` | Pattern: `Lazy Propagation (Range Add)`)

**Statement:**  
Given an integer array `nums` of length $n$, process $q$ operations:
1. `rangeAdd(l, r, delta)`: add `delta` to every `nums[i]` for $l \le i \le r$.
2. `query(l, r)`: return the sum of `nums[l..r]` as a `long`.

**Examples:**
- **Example 1:** `nums = [1, 2, 3, 4, 5]`, `rangeAdd(1, 3, 10)`, `query(0, 4)` -> `45` (*Explanation: Array becomes `[1, 12, 13, 14, 5]`, sum = `45`.*)
- **Example 2:** Continuing Example 1, `query(2, 3)` -> `27` (*Explanation: $13 + 14 = 27$.*)

**Constraints:**
- $1 \le n, q \le 10^5$
- $-10^6 \le \text{nums}[i], \text{delta} \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Updating every element in `[l, r]` one by one would take $O(N)$ per update.
2. **Data structure:** Segment Tree with `long[] lazy` additive tags.
3. **Algorithm sketch:** When `[l, r]` is inside `[ql, qr]`, add `delta * (r - l + 1)` to `tree[node]` and `delta` to `lazy[node]`. Push `lazy[node]` to children before descending.

</details>

**Approach:**  
Lazy propagation defers updating descendants until a partial overlap forces us to descend. Because addition distributes over range length, adding `delta` to all `r - l + 1` elements in a node increases `tree[node]` by `delta * (r - l + 1)`.

```java
// dsa/problems/advds/LazySegTreeAddSum.java
public class LazySegTreeAddSum {
    private final int n;
    private final long[] tree;
    private final long[] lazy;

    public LazySegTreeAddSum(int[] nums) {
        this.n = nums.length;
        this.tree = new long[4 * Math.max(1, n)];
        this.lazy = new long[4 * Math.max(1, n)];
        if (n > 0) build(1, 0, n - 1, nums);
    }

    private void build(int node, int l, int r, int[] nums) {
        if (l == r) {
            tree[node] = nums[l];
            return;
        }
        int mid = l + (r - l) / 2;
        build(2 * node, l, mid, nums);
        build(2 * node + 1, mid + 1, r, nums);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }

    private void push(int node, int l, int r) {
        if (lazy[node] != 0) {
            int mid = l + (r - l) / 2;
            long add = lazy[node];
            tree[2 * node] += add * (mid - l + 1);
            lazy[2 * node] += add;
            tree[2 * node + 1] += add * (r - mid);
            lazy[2 * node + 1] += add;
            lazy[node] = 0;
        }
    }

    public void rangeAdd(int ql, int qr, long delta) {
        rangeAdd(1, 0, n - 1, ql, qr, delta);
    }

    private void rangeAdd(int node, int l, int r, int ql, int qr, long delta) {
        if (qr < l || r < ql) return;
        if (ql <= l && r <= qr) {
            tree[node] += delta * (r - l + 1);
            lazy[node] += delta;
            return;
        }
        push(node, l, r);
        int mid = l + (r - l) / 2;
        rangeAdd(2 * node, l, mid, ql, qr, delta);
        rangeAdd(2 * node + 1, mid + 1, r, ql, qr, delta);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }

    public long query(int ql, int qr) {
        return query(1, 0, n - 1, ql, qr);
    }

    private long query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0L;
        if (ql <= l && r <= qr) return tree[node];
        push(node, l, r);
        int mid = l + (r - l) / 2;
        return query(2 * node, l, mid, ql, qr) + query(2 * node + 1, mid + 1, r, ql, qr);
    }
}
```

**Dry Run:**  
`rangeAdd(1, 3, 10)` on `[1, 2, 3, 4, 5]` splits `[0..4]` into `[0..2]` and `[3..4]`. On `[0..2]`, it pushes down to `[1..1]` (+10) and `[2..2]` (+10), updating `[0..2]` to `26`. On `[3..4]`, it pushes down to `[3..3]` (+10), updating `[3..4]` to `19`. Root `[0..4]` becomes `45`.

**Complexity:**
- **Time:** $O(N)$ build, $O(\log N)$ per `rangeAdd` and `query`.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [x] `delta = 0` or negative `delta`
- [x] Overlapping consecutive `rangeAdd` calls before any `query`

**Follow-Up Variations:**
- *Without recursion:* A [Dual Fenwick Tree](./01-fenwick-tree-bit.md#problem-4-dual-bit-range-increment-and-sum-medium--pattern-dual-fenwick-tree) achieves the same in $O(\log N)$ with smaller constant factor.

**Also Solve:** [Note 01 P4: Dual-BIT Range Increment and Sum](./01-fenwick-tree-bit.md#problem-4-dual-bit-range-increment-and-sum-medium--pattern-dual-fenwick-tree)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~27.7 ms` for $N=10^5, Q=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Range Overwrite and Peak Query (`Medium` | Pattern: `Lazy Propagation (Range Assign)`)

**Statement:**  
Given an integer array `nums` of length $n$, process $q$ operations:
1. `rangeAssign(l, r, val)`: overwrite every `nums[i]` in `[l, r]` with `val`.
2. `query(l, r)`: return the maximum value in `nums[l..r]`.

**Examples:**
- **Example 1:** `nums = [-5, -2, -8, -1]`, `query(0, 2)` -> `-2` (*Explanation: $\max(-5, -2, -8) = -2$.*)
- **Example 2:** After `rangeAssign(0, 3, -10)`, `query(1, 2)` -> `-10` (*Explanation: All elements are overwritten to `-10`.*)

**Constraints:**
- $1 \le n, q \le 10^5$
- $-10^9 \le \text{nums}[i], \text{val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Range assignment replaces previous values instead of adding to them.
2. **Data structure:** Segment Tree with `long[] lazy` and `boolean[] hasLazy`.
3. **Algorithm sketch:** When pushing `lazy[node]`, overwrite both children's `tree` and `lazy` values and set their `hasLazy` to `true`, then clear `hasLazy[node] = false`.

</details>

**Approach:**  
Unlike additive lazy tags where `0` is a natural no-op, any integer (including `0` or `-1`) can be a valid assigned value. Tracking `boolean[] hasLazy` eliminates sentinel bugs completely.

```java
// dsa/problems/advds/LazySegTreeAssignMax.java
public class LazySegTreeAssignMax {
    private final int n;
    private final long[] tree;
    private final long[] lazy;
    private final boolean[] hasLazy;

    public LazySegTreeAssignMax(int[] nums) {
        this.n = nums.length;
        this.tree = new long[4 * Math.max(1, n)];
        this.lazy = new long[4 * Math.max(1, n)];
        this.hasLazy = new boolean[4 * Math.max(1, n)];
        if (n > 0) build(1, 0, n - 1, nums);
    }

    private void build(int node, int l, int r, int[] nums) {
        if (l == r) {
            tree[node] = nums[l];
            return;
        }
        int mid = l + (r - l) / 2;
        build(2 * node, l, mid, nums);
        build(2 * node + 1, mid + 1, r, nums);
        tree[node] = Math.max(tree[2 * node], tree[2 * node + 1]);
    }

    private void push(int node) {
        if (hasLazy[node]) {
            long val = lazy[node];
            tree[2 * node] = val;
            lazy[2 * node] = val;
            hasLazy[2 * node] = true;
            tree[2 * node + 1] = val;
            lazy[2 * node + 1] = val;
            hasLazy[2 * node + 1] = true;
            hasLazy[node] = false;
        }
    }

    public void rangeAssign(int ql, int qr, long val) {
        rangeAssign(1, 0, n - 1, ql, qr, val);
    }

    private void rangeAssign(int node, int l, int r, int ql, int qr, long val) {
        if (qr < l || r < ql) return;
        if (ql <= l && r <= qr) {
            tree[node] = val;
            lazy[node] = val;
            hasLazy[node] = true;
            return;
        }
        push(node);
        int mid = l + (r - l) / 2;
        rangeAssign(2 * node, l, mid, ql, qr, val);
        rangeAssign(2 * node + 1, mid + 1, r, ql, qr, val);
        tree[node] = Math.max(tree[2 * node], tree[2 * node + 1]);
    }

    public long query(int ql, int qr) {
        return query(1, 0, n - 1, ql, qr);
    }

    private long query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return Long.MIN_VALUE;
        if (ql <= l && r <= qr) return tree[node];
        push(node);
        int mid = l + (r - l) / 2;
        return Math.max(query(2 * node, l, mid, ql, qr), query(2 * node + 1, mid + 1, r, ql, qr));
    }
}
```

**Dry Run:**  
`rangeAssign(0, 3, -10)` covers the entire root `[0..3]`, setting `tree[1] = -10`, `lazy[1] = -10`, `hasLazy[1] = true`. When `query(1, 2)` descends, `push(1)` copies `-10` to `[0..1]` and `[2..3]` and clears `hasLazy[1]`.

**Complexity:**
- **Time:** $O(N)$ build, $O(\log N)$ per operation.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [x] Assigning `0` or negative values
- [x] All-negative array (identity `Long.MIN_VALUE` instead of `0`)

**Follow-Up Variations:**
- *Both range-assign and range-add:* Store two tags (`hasAssign`, `assignVal`, `addVal`) where an assign clears `addVal` and an add modifies `assignVal` if `hasAssign` is true.

**Also Solve:** [Note 03 P2: Block-Based Range Add and Minimum](./03-sqrt-decomposition-and-mo.md#problem-2-block-based-range-add-and-minimum-easy--pattern-lazy-sqrt-block-decomposition)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 5: Maximum Contiguous Subarray Sum Under Updates (`Hard` | Pattern: `Custom Node Merge Segment Tree`)

**Statement:**  
Given an integer array `nums` of length $n$, process $q$ operations:
1. `update(idx, val)`: set `nums[idx] = val`.
2. `query(l, r)`: return the maximum sum of any **non-empty** contiguous subarray wholly contained in `nums[l..r]`.

**Examples:**
- **Example 1:** `nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`, `query(0, 8)` -> `6` (*Explanation: Subarray `[4, -1, 2, 1]` sums to `6`.*)
- **Example 2:** After `update(4, 3)`, `query(3, 6)` -> `10` (*Explanation: Subarray `[4, 3, 2, 1]` sums to `10`.*)

**Constraints:**
- $1 \le n, q \le 10^5$
- $-10^4 \le \text{nums}[i], \text{val} \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Kadane's algorithm takes $O(N)$ per query; we need $O(\log N)$ with point updates.
2. **Data structure:** Segment Tree where each node stores a 4-tuple `(sum, pref, suff, best)`.
3. **Algorithm sketch:** When merging left child `A` and right child `B`, the best subarray either lies inside `A`, lies inside `B`, or crosses the boundary as `A.suff + B.pref`.

</details>

**Approach:**  
A single `best` value per node is not associative because a maximum subarray in `[l, r]` might cross `mid`. By also storing `sum` (total range sum), `pref` (max non-empty prefix sum), and `suff` (max non-empty suffix sum), `merge(A, B)` is closed and associative:
- `sum = A.sum + B.sum`
- `pref = max(A.pref, A.sum + B.pref)`
- `suff = max(B.suff, B.sum + A.suff)`
- `best = max(A.best, B.best, A.suff + B.pref)`

```java
// dsa/problems/advds/SegTreeMaxSubarray.java
public class SegTreeMaxSubarray {
    public record Node(long sum, long pref, long suff, long best) {}
    private static final Node NEUTRAL =
        new Node(0, Long.MIN_VALUE / 4, Long.MIN_VALUE / 4, Long.MIN_VALUE / 4);

    private final int n;
    private final Node[] tree;

    public SegTreeMaxSubarray(int[] nums) {
        this.n = nums.length;
        this.tree = new Node[4 * Math.max(1, n)];
        if (n > 0) build(1, 0, n - 1, nums);
    }

    private Node merge(Node a, Node b) {
        if (a == NEUTRAL) return b;
        if (b == NEUTRAL) return a;
        long sum = a.sum + b.sum;
        long pref = Math.max(a.pref, a.sum + b.pref);
        long suff = Math.max(b.suff, b.sum + a.suff);
        long best = Math.max(Math.max(a.best, b.best), a.suff + b.pref);
        return new Node(sum, pref, suff, best);
    }

    private void build(int node, int l, int r, int[] nums) {
        if (l == r) {
            long v = nums[l];
            tree[node] = new Node(v, v, v, v);
            return;
        }
        int mid = l + (r - l) / 2;
        build(2 * node, l, mid, nums);
        build(2 * node + 1, mid + 1, r, nums);
        tree[node] = merge(tree[2 * node], tree[2 * node + 1]);
    }

    public void update(int idx, int val) {
        update(1, 0, n - 1, idx, val);
    }

    private void update(int node, int l, int r, int idx, int val) {
        if (l == r) {
            long v = val;
            tree[node] = new Node(v, v, v, v);
            return;
        }
        int mid = l + (r - l) / 2;
        if (idx <= mid) update(2 * node, l, mid, idx, val);
        else update(2 * node + 1, mid + 1, r, idx, val);
        tree[node] = merge(tree[2 * node], tree[2 * node + 1]);
    }

    public long query(int ql, int qr) {
        return query(1, 0, n - 1, ql, qr).best;
    }

    private Node query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return NEUTRAL;
        if (ql <= l && r <= qr) return tree[node];
        int mid = l + (r - l) / 2;
        return merge(query(2 * node, l, mid, ql, qr), query(2 * node + 1, mid + 1, r, ql, qr));
    }
}
```

**Dry Run:**  
After `update(4, 3)`, `[3..4]` has `nums = [4, 3]` -> `Node(7, 7, 7, 7)`. `[5..6]` has `[2, 1]` -> `Node(3, 3, 3, 3)`. Merging `[3..4]` and `[5..6]` yields `best = max(7, 3, 7 + 3) = 10`.

**Complexity:**
- **Time:** $O(N)$ build, $O(\log N)$ per `update` and `query`.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [x] All-negative subarray (returns the largest single negative value, never `0`)
- [x] `NEUTRAL` identity check avoids `Long.MIN_VALUE` underflow

**Follow-Up Variations:**
- *Maximum alternating-sum or matrix-multiplication DP:* Store $2 \times 2$ transition matrices at each node and merge via matrix multiplication.

**Also Solve:** [Note 02 P4: Static Range Product Modulo $10^9 + 7$](./02-sparse-table-and-rmq.md#problem-4-static-range-product-modulo-109--7-medium--pattern-non-idempotent-sparse-table)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~49.1 ms` for $N=10^5, Q=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Allocating `new long[2 * n]` for recursive tree | `ArrayIndexOutOfBoundsException` when $n$ is not a power of 2 | Always allocate `4 * n` for recursive 1-indexed Segment Trees. |
| Using `lazy[node] == 0` as "no tag" in range-assign | Assigning `0` is silently ignored on `push()` | Maintain a separate `boolean[] hasLazy` array. |
| Forgetting `push(node)` before descending in `query()` | Stale values returned for subranges | Call `push(node, l, r)` in both `update()` and `query()` before recursing. |
| Using `int[]` for sums | Overflow when $N \cdot \max(|a_i|) > 2^{31}-1$ | Use `long[]` for sums and `long` for `delta`. |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does a recursive Segment Tree require `4 * N` space instead of `2 * N`?</summary>

When $N$ is not a power of 2, the tree is not a full complete binary tree with all leaves on the same level. The deepest leaf can sit at level $\lceil \log_2 N \rceil + 1$, whose node index can approach $2 \cdot 2^{\lceil \log_2 N \rceil} < 4N$ (e.g., for $N = 6$, index `13` is accessed, which is $> 2 \times 6$).

</details>

<details>
<summary>2. When should you pick a Segment Tree over a Fenwick Tree (BIT)?</summary>

Pick a Fenwick Tree when you only need invertible prefix/range aggregates (sum, XOR) with point updates—it uses $N$ space and runs 2–3x faster. Pick a Segment Tree when you need non-invertible range queries (`min`, `max`, `gcd`, max subarray sum) or range updates on non-sum aggregates.

</details>

<details>
<summary>3. Why must `merge(a, b)` preserve operand order (`a` on left, `b` on right)?</summary>

For operations like `maxSubarraySum` (`a.suff + b.pref`) or matrix multiplication, the combine operation is associative but **not commutative**. Querying the left child first and right child second preserves array order.

</details>

## 10. Quick Revise Card
- **Recognise:** Dynamic range queries + updates on any associative operation (`sum`, `min`, `max`, `gcd`, custom struct).
- **Core Template (~10 lines):**
```java
// Query [ql, qr] on node [l, r]
long query(int u, int l, int r, int ql, int qr) {
    if (qr < l || r < ql) return IDENTITY;
    if (ql <= l && r <= qr) return tree[u];
    push(u, l, r);
    int mid = l + (r - l) / 2;
    return merge(query(2 * u, l, mid, ql, qr), query(2 * u + 1, mid + 1, r, ql, qr));
}
```
- **Complexity:** Build $O(N)$ | Update/Query $O(\log N)$ | Space $O(N)$ (`4 * N`)
- **Three Pitfalls:** (1) `2 * N` array size crashes on non-power-of-2; (2) `lazy == 0` breaks `assign(0)`; (3) `int` overflow on range sums.
- **60-Second Spoken Recap:** "A Segment Tree partitions `[0, n-1]` recursively into halves in a `4*n` array. Every query decomposes into $O(\log N)$ canonical nodes. When range updates are present, lazy propagation stores pending tags at covered nodes and pushes them down only when a partial overlap descends."
- **Flashcards:**
  - **Q1:** How many nodes can a range query `[ql, qr]` visit in a Segment Tree? **A1:** At most $4 \lceil \log_2 N \rceil$ nodes.
  - **Q2:** What property must the combine function satisfy? **A2:** Associativity (commutativity is not required).
  - **Q3:** How do you represent "no pending lazy assign" when `0` is a valid value? **A3:** Use a separate `boolean[] hasLazy` array.
  - **Q4:** What is the identity element for `rangeMax`? **A4:** `Long.MIN_VALUE` (or `Integer.MIN_VALUE`).
  - **Q5:** What 4 fields allow `maxSubarraySum` to merge across children? **A5:** `sum`, `maxPrefix`, `maxSuffix`, `maxSubarray`.

## 11. Further Reading
- [CP-Algorithms: Segment Tree](https://cp-algorithms.com/data_structures/segment_tree.html)
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](../18-bit-manipulation-and-math/README.md) | [Module Index](./README.md) | [Next ->](./01-fenwick-tree-bit.md)
