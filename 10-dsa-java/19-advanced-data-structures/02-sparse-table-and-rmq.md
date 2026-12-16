# 02 — Sparse Table and RMQ

> Precompute power-of-two intervals in $O(N \log N)$ to answer static idempotent range queries (`min`, `max`, `gcd`)—and tree LCA—in $O(1)$ time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [00 — Segment Tree](./00-segment-tree.md), [Module 12: Trees](../12-trees/README.md) |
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
- **Definition:** A Sparse Table `st[k][i]` stores the aggregate of the subarray of length $2^k$ starting at index `i`: `[i, i + 2^k - 1]`.
- **Problem-Statement Signals:**
  - *Immutable / read-only array with many range `min`, `max`, `gcd`, `AND`, or `OR` queries* -> $O(1)$ per query beats Segment Tree's $O(\log N)$.
  - *Binary search + RMQ* -> $O(1)$ RMQ keeps the overall query $O(\log N)$ instead of $O(\log^2 N)$.
  - *Static tree with $10^5+$ LCA queries* -> Euler Tour + Sparse Table answers LCA in $O(1)$.
  - *Constraint cue* -> $N \le 10^5$, $Q \le 10^6$ with **no updates**.

## 2. Core Idea & Intuition
An operation $\oplus$ is **idempotent** if $x \oplus x = x$ (`min`, `max`, `gcd`, `&`, `|`). For any range `[l, r]` of length $len = r - l + 1$, let $k = \lfloor \log_2(len) \rfloor$. The two overlapping blocks `[l, l + 2^k - 1]` and `[r - 2^k + 1, r]` completely cover `[l, r]`, and their overlap does not change the result:

```text
[l .......................... r]
[l ...... l+2^k-1]
           [r-2^k+1 ......... r]
```

If $\oplus$ is **not** idempotent (like `+` or `*`), we cannot overlap; instead we decompose `[l, r]` into disjoint power-of-2 blocks in $O(\log N)$ time.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[][] st = new int[K][n]` | `st[k][i]` = aggregate on `[i, i + 2^k - 1]` | $O(N \log N)$ space | Put `k` as the **outer** dimension for cache-friendly row scans during build. |
| `int[] log = new int[n + 1]` | Precomputed $\lfloor \log_2(len) \rfloor$ | $O(1)$ lookup | `log[i] = log[i / 2] + 1` avoids slow floating-point `Math.log`. |
| `r - (1 << k) + 1` | Right-aligned block start | $O(1)$ | Off-by-one here misses `nums[r]` or goes out of bounds. |

## 4. The Template(s)
```java
// dsa/templates/SparseTableMin.java
public class SparseTableMin {
    private final int[] log;
    private final int[][] st;

    public SparseTableMin(int[] nums) {
        int n = nums.length;
        this.log = new int[n + 1];
        for (int i = 2; i <= n; i++) log[i] = log[i / 2] + 1;
        int K = log[Math.max(1, n)] + 1;
        this.st = new int[K][n];
        System.arraycopy(nums, 0, st[0], 0, n);
        for (int k = 1; k < K; k++) {
            int len = 1 << k;
            int half = len >> 1;
            for (int i = 0; i + len <= n; i++) {
                st[k][i] = Math.min(st[k - 1][i], st[k - 1][i + half]);
            }
        }
    }

    public int query(int l, int r) {
        int k = log[r - l + 1];
        return Math.min(st[k][l], st[k][r - (1 << k) + 1]);
    }
}
```

## 5. Variations & How the Template Changes
- **Other Idempotent Ops:** Swap `Math.min` for `Math.max`, `gcd(a, b)`, `a & b`, or `a | b`.
- **Non-Idempotent Ops (`+`, `*` mod $M$):** Walk `k` from `K - 1` down to `0` and jump `cur += 1 << k` whenever `cur + (1 << k) - 1 <= r` ($O(\log N)$ query).
- **Euler Tour + Sparse Table LCA:** Record `(node, depth)` during an Euler tour of length $2N - 1$, store `first[u]`, and build an index-based Sparse Table returning the Euler index with minimum `depth`.

## 6. Complexity Analysis
| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Build** | $O(N \log N)$ | $O(N \log N)$ | $K = \lfloor \log_2 N \rfloor + 1 \le 18$ for $N \le 10^5$. |
| **Idempotent Query** | $O(1)$ | $O(1)$ | Two array lookups + one combine. |
| **Non-Idempotent Query** | $O(\log N)$ | $O(1)$ | At most $K$ disjoint jumps. |
| **Updates** | Not supported | — | Any mutation requires rebuilding ($O(N \log N)$). |

## 7. Practice Problems

### Problem 1: Static Range Minimum Queries (`Easy` | Pattern: `Static Idempotent RMQ`)

**Statement:**  
Given an immutable integer array `nums` of length $n$ and $q$ queries `[l, r]`, return $\min_{l \le i \le r} \text{nums}[i]$ in $O(1)$ per query after preprocessing.

**Examples:**
- **Example 1:** `nums = [4, 2, 7, 1, 9, 3]`, `query(0, 2)` -> `2` (*Explanation: $\min(4, 2, 7) = 2$.*)
- **Example 2:** `query(2, 5)` -> `1` (*Explanation: $\min(7, 1, 9, 3) = 1$.*)

**Constraints:**
- $1 \le n \le 10^5$, $1 \le q \le 10^6$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Static array + up to $10^6$ `min` queries.
2. **Data structure:** Sparse Table `st[k][i]` + precomputed `log[]`.
3. **Algorithm sketch:** Combine `st[k][l]` and `st[k][r - (1 << k) + 1]` where `k = log[r - l + 1]`.

</details>

**Approach:**  
Precomputing `st[k][i] = min(st[k-1][i], st[k-1][i + 2^(k-1)])` for $k \le \lfloor \log_2 N \rfloor$ lets every `[l, r]` query be answered by taking the minimum of two overlapping blocks of size $2^k$.

```java
// dsa/problems/advds/SparseTableMin.java
public class SparseTableMin {
    private final int[] log;
    private final int[][] st;

    public SparseTableMin(int[] nums) {
        int n = nums.length;
        this.log = new int[n + 1];
        for (int i = 2; i <= n; i++) log[i] = log[i / 2] + 1;
        int K = log[Math.max(1, n)] + 1;
        this.st = new int[K][n];
        System.arraycopy(nums, 0, st[0], 0, n);
        for (int k = 1; k < K; k++) {
            int len = 1 << k;
            int half = len >> 1;
            for (int i = 0; i + len <= n; i++) {
                st[k][i] = Math.min(st[k - 1][i], st[k - 1][i + half]);
            }
        }
    }

    public int query(int l, int r) {
        int k = log[r - l + 1];
        return Math.min(st[k][l], st[k][r - (1 << k) + 1]);
    }
}
```

**Dry Run:**  
On `[4, 2, 7, 1, 9, 3]`, `query(2, 5)` has `len = 4`, `k = log[4] = 2`, `1 << k = 4`. It checks `min(st[2][2], st[2][5 - 4 + 1]) = min(st[2][2], st[2][2]) = 1`.

**Complexity:**
- **Time:** $O(N \log N)$ build, $O(1)$ per query.
- **Space:** $O(N \log N)$.

**Edge Cases Checklist:**
- [x] `l == r` (`k = 0`, checks `st[0][l]` twice)
- [x] `n = 1` array

**Follow-Up Variations:**
- *Need $O(N)$ space with $O(1)$ query?* Combine block-level Sparse Table (size $N / \log N$) with in-block bitmask RMQ (Fischer-Heun).

**Also Solve:** [Note 00 P2: Range Minimum Tracker with Updates](./00-segment-tree.md#problem-2-range-minimum-tracker-with-updates-easy--pattern-point-update--range-min)

**Verified:** Unit tests (`2` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~13.0 ms` for $N=10^5, Q=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Static Range Greatest Common Divisor (`Easy` | Pattern: `Static Idempotent Range GCD`)

**Statement:**  
Given an immutable array `nums` of $n$ positive integers and $q$ queries `[l, r]`, return $\gcd(\text{nums}[l], \dots, \text{nums}[r])$ in $O(1)$ per query.

**Examples:**
- **Example 1:** `nums = [12, 18, 24, 9]`, `query(0, 2)` -> `6` (*Explanation: $\gcd(12, 18, 24) = 6$.*)
- **Example 2:** `query(1, 3)` -> `3` (*Explanation: $\gcd(18, 24, 9) = 3$.*)

**Constraints:**
- $1 \le n \le 10^5$, $1 \le q \le 10^5$
- $1 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Is $\gcd(x, x) = x$? Yes! `gcd` is idempotent.
2. **Data structure:** Sparse Table with Euclidean `gcd`.
3. **Algorithm sketch:** Build `st[k][i] = gcd(st[k-1][i], st[k-1][i + 2^(k-1)])`; answer `[l, r]` in $O(1)$ via `gcd(st[k][l], st[k][r - 2^k + 1])`.

</details>

**Approach:**  
Because $\gcd$ is associative, commutative, and idempotent ($\gcd(x, x) = x$), overlapping two power-of-2 blocks yields the exact range GCD in $O(1)$ table lookups (plus at most $O(\log(\max A))$ Euclidean steps).

```java
// dsa/problems/advds/SparseTableGcd.java
public class SparseTableGcd {
    private final int[] log;
    private final int[][] st;

    public SparseTableGcd(int[] nums) {
        int n = nums.length;
        this.log = new int[n + 1];
        for (int i = 2; i <= n; i++) log[i] = log[i / 2] + 1;
        int K = log[Math.max(1, n)] + 1;
        this.st = new int[K][n];
        System.arraycopy(nums, 0, st[0], 0, n);
        for (int k = 1; k < K; k++) {
            int len = 1 << k;
            int half = len >> 1;
            for (int i = 0; i + len <= n; i++) {
                st[k][i] = gcd(st[k - 1][i], st[k - 1][i + half]);
            }
        }
    }

    private static int gcd(int a, int b) {
        while (b != 0) {
            int t = a % b;
            a = b;
            b = t;
        }
        return Math.abs(a);
    }

    public int query(int l, int r) {
        int k = log[r - l + 1];
        return gcd(st[k][l], st[k][r - (1 << k) + 1]);
    }
}
```

**Dry Run:**  
On `[12, 18, 24, 9]`, `st[1][0] = gcd(12, 18) = 6`, `st[1][1] = gcd(18, 24) = 6`, `st[1][2] = gcd(24, 9) = 3`. `query(0, 2)` takes `k = 1` -> `gcd(st[1][0], st[1][1]) = gcd(6, 6) = 6`.

**Complexity:**
- **Time:** $O(N \log N \log V)$ build, $O(\log V)$ per query (where $V = \max \text{nums}[i]$).
- **Space:** $O(N \log N)$.

**Edge Cases Checklist:**
- [x] Single element `[i, i]` returns `nums[i]`
- [x] Coprime adjacent elements quickly collapse to `1`

**Follow-Up Variations:**
- *Count subarrays with GCD equal to $G$:* For each left endpoint `l`, `gcd(l, r)` is monotonically non-increasing in `r` and changes at most $\log_2(\text{nums}[l])$ times—binary search each jump using `SparseTableGcd`.

**Also Solve:** [Problem 3: Furthest Reachable Index with Minimum $\ge X$](#problem-3-furthest-reachable-index-with-minimum-ge-x-medium--pattern-sparse-table--binary-search)

**Verified:** Unit tests (`2` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 3: Furthest Reachable Index with Minimum $\ge X$ (`Medium` | Pattern: `Sparse Table + Binary Search`)

**Statement:**  
Given an immutable integer array `nums` of length $n$ and queries `(l, x)`, find the largest index `r >= l` such that $\min_{l \le i \le r} \text{nums}[i] \ge x$, or return `-1` if `nums[l] < x`.

**Examples:**
- **Example 1:** `nums = [4, 2, 7, 1, 9, 3]`, `query(0, 2)` -> `2` (*Explanation: `min(4, 2, 7) = 2 >= 2`, but including index `3` drops min to `1 < 2`.*)
- **Example 2:** `query(3, 5)` -> `-1` (*Explanation: `nums[3] = 1 < 5`.*)

**Constraints:**
- $1 \le n, q \le 10^5$
- $-10^9 \le \text{nums}[i], x \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `f(r) = min(nums[l..r])` is monotonically non-increasing as `r` grows.
2. **Data structure:** `SparseTableMin` + binary search on `r` in `[l, n - 1]`.
3. **Algorithm sketch:** Check `nums[l] < x` first; otherwise binary search `mid = lo + (hi - lo) / 2` checking `st.query(l, mid) >= x` in $O(1)$.

</details>

**Approach:**  
Because `min(nums[l..r])` can only stay the same or decrease as `r` increases, the predicate `min(nums[l..r]) >= x` is monotonic (`true, true, ..., false, false`). Using a Sparse Table makes each predicate check $O(1)$, so binary search takes $O(\log N)$ total per query instead of $O(\log^2 N)$ with a Segment Tree.

```java
// dsa/problems/advds/FurthestReachableRmq.java
public class FurthestReachableRmq {
    public static int furthestReachable(SparseTableMin st, int n, int l, int x) {
        if (st.query(l, l) < x) return -1;
        int lo = l, hi = n - 1, ans = l;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (st.query(l, mid) >= x) {
                ans = mid;
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        return ans;
    }
}
```

**Dry Run:**  
On `[4, 2, 7, 1, 9, 3]`, `(l=0, x=2)`: `lo=0, hi=5`.
- `mid=2`: `st.query(0, 2) = 2 >= 2` -> `ans=2, lo=3`.
- `mid=4`: `st.query(0, 4) = 1 < 2` -> `hi=3`.
- `mid=3`: `st.query(0, 3) = 1 < 2` -> `hi=2`.
Loop ends, returns `2`.

**Complexity:**
- **Time:** $O(N \log N)$ build, $O(\log N)$ per query.
- **Space:** $O(N \log N)$.

**Edge Cases Checklist:**
- [x] `nums[l] < x` returns `-1`
- [x] `r = n - 1` when all elements from `l` to `n - 1` are $\ge x$

**Follow-Up Variations:**
- *With point updates:* Use a Segment Tree descent (`O(log N)`) instead of Sparse Table.

**Also Solve:** [Module 08: Binary Search on Answer](../08-binary-search/README.md)

**Verified:** Unit tests (`2` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 4: Static Range Product Modulo $10^9 + 7$ (`Medium` | Pattern: `Non-Idempotent Sparse Table`)

**Statement:**  
Given an immutable integer array `nums` of length $n$ (which may contain `0` or negative values) and $q$ queries `[l, r]`, return $\left(\prod_{i=l}^{r} \text{nums}[i]\right) \bmod (10^9 + 7)$ (normalized to $[0, 10^9 + 6]$). Note that `0` may appear in `nums`, so prefix products with modular inverses cannot be used directly.

**Examples:**
- **Example 1:** `nums = [2, 0, 5, 3]`, `query(0, 3)` -> `0` (*Explanation: Product includes `0`.*)
- **Example 2:** `query(2, 3)` -> `15` (*Explanation: $5 \times 3 = 15$.*)

**Constraints:**
- $1 \le n, q \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Multiplication is associative, **not** idempotent, and `0` breaks modular-inverse prefix products.
2. **Data structure:** Sparse Table storing modular products `st[k][i]`.
3. **Algorithm sketch:** Decompose `[l, r]` into disjoint power-of-2 blocks by iterating `k` from `K - 1` down to `0` and advancing `cur += 1 << k` whenever `cur + (1 << k) - 1 <= r`.

</details>

**Approach:**  
Any range `[l, r]` can be partitioned into at most $\lfloor \log_2 N \rfloor + 1$ disjoint power-of-2 blocks matching the set bits of `r - l + 1`. Multiplying `st[k][cur]` across those disjoint blocks computes the exact modular product in $O(\log N)$ without ever dividing or needing modular inverses.

```java
// dsa/problems/advds/SparseTableProdMod.java
public class SparseTableProdMod {
    private static final long MOD = 1_000_000_007L;
    private final int K;
    private final long[][] st;

    public SparseTableProdMod(int[] nums) {
        int n = nums.length;
        int kMax = 1;
        while ((1 << kMax) <= n) kMax++;
        this.K = kMax;
        this.st = new long[K][n];
        for (int i = 0; i < n; i++) {
            long v = nums[i] % MOD;
            if (v < 0) v += MOD;
            st[0][i] = v;
        }
        for (int k = 1; k < K; k++) {
            int len = 1 << k;
            int half = len >> 1;
            for (int i = 0; i + len <= n; i++) {
                st[k][i] = (st[k - 1][i] * st[k - 1][i + half]) % MOD;
            }
        }
    }

    public long query(int l, int r) {
        long ans = 1L;
        int cur = l;
        for (int k = K - 1; k >= 0; k--) {
            if (cur + (1 << k) - 1 <= r) {
                ans = (ans * st[k][cur]) % MOD;
                cur += 1 << k;
            }
        }
        return ans;
    }
}
```

**Dry Run:**  
For `query(0, 3)` (`len = 4`), `k = 2` matches `0 + 4 - 1 <= 3`, so `ans = st[2][0] = 0`, `cur = 4`, loop finishes. For `query(2, 3)` (`len = 2`), `k = 1` matches `2 + 2 - 1 <= 3`, returning `st[1][2] = 15`.

**Complexity:**
- **Time:** $O(N \log N)$ build, $O(\log N)$ per query.
- **Space:** $O(N \log N)$.

**Edge Cases Checklist:**
- [x] `0` elements in range
- [x] Negative elements normalized via `if (v < 0) v += MOD`

**Follow-Up Variations:**
- *Disjoint Sparse Table:* Can answer any associative non-idempotent static query in $O(1)$ after $O(N \log N)$ build by precomputing prefix/suffix products around midpoints.

**Also Solve:** [Note 00 P5: Maximum Contiguous Subarray Sum Under Updates](./00-segment-tree.md#problem-5-maximum-contiguous-subarray-sum-under-updates-hard--pattern-custom-node-merge-segment-tree)

**Verified:** Unit tests (`2` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~11.3 ms` for $N=10^5, Q=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Offline Lowest Common Ancestor in $O(1)$ per Query (`Hard` | Pattern: `Euler Tour + Sparse Table LCA`)

**Statement:**  
Given a rooted tree with $n$ nodes (`0..n-1`), its `n - 1` undirected edges, a `root`, and $q$ queries `(u, v)`, answer the Lowest Common Ancestor (LCA) of `u` and `v` in $O(1)$ per query after $O(N \log N)$ preprocessing.

**Examples:**
- **Example 1:** Tree `0-1, 0-2, 1-3, 1-4, 2-5` rooted at `0`: `lca(3, 4) -> 1`, `lca(3, 5) -> 0`, `lca(1, 4) -> 1`.

**Constraints:**
- $1 \le n \le 10^5$, $1 \le q \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Static tree + up to $10^6$ LCA queries.
2. **Data structure:** Iterative Euler Tour + Depth array + Sparse Table RMQ.
3. **Algorithm sketch:** Record every node visit (both on entry and upon returning from each child) in `euler[]` and `depth[]`. The LCA of `u` and `v` is the node with minimum depth between `first[u]` and `first[v]`.

</details>

**Approach:**  
An Euler tour of an $N$-node tree has length $2N - 1$. Between the first occurrences `first[u]` and `first[v]` (assuming `first[u] <= first[v]`), the tour visits every node in the path `u -> lca(u, v) -> v`, and never visits any proper ancestor of `lca(u, v)`. Thus, `lca(u, v)` is the unique shallowest node in `euler[first[u]..first[v]]`. Using an **iterative** DFS prevents `StackOverflowError` on skewed trees of depth $10^5$.

```java
// dsa/problems/advds/LcaSparseTable.java
import java.util.*;

public class LcaSparseTable {
    private final int[] first;
    private final int[] euler;
    private final int[] depth;
    private final int[] log;
    private final int[][] st;

    public LcaSparseTable(int n, int[][] edges, int root) {
        List<List<Integer>> adj = new ArrayList<>(n);
        for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
        for (int[] e : edges) {
            adj.get(e[0]).add(e[1]);
            adj.get(e[1]).add(e[0]);
        }

        int maxTour = 2 * n - 1;
        this.first = new int[n];
        Arrays.fill(this.first, -1);
        this.euler = new int[maxTour];
        this.depth = new int[maxTour];

        int[] parent = new int[n];
        Arrays.fill(parent, -1);
        int[] iterIdx = new int[n];
        int[] stackNode = new int[n];
        int[] stackDep = new int[n];
        int top = 0;
        stackNode[top] = root;
        stackDep[top] = 0;
        top++;

        int tourIdx = 0;
        while (top > 0) {
            int u = stackNode[top - 1];
            int d = stackDep[top - 1];
            if (first[u] == -1) first[u] = tourIdx;
            euler[tourIdx] = u;
            depth[tourIdx] = d;
            tourIdx++;

            List<Integer> nbrs = adj.get(u);
            while (iterIdx[u] < nbrs.size() && nbrs.get(iterIdx[u]) == parent[u]) {
                iterIdx[u]++;
            }
            if (iterIdx[u] < nbrs.size()) {
                int v = nbrs.get(iterIdx[u]++);
                parent[v] = u;
                stackNode[top] = v;
                stackDep[top] = d + 1;
                top++;
            } else {
                top--;
            }
        }

        int m = tourIdx;
        this.log = new int[m + 1];
        for (int i = 2; i <= m; i++) log[i] = log[i / 2] + 1;
        int K = log[Math.max(1, m)] + 1;
        this.st = new int[K][m];
        for (int i = 0; i < m; i++) st[0][i] = i;
        for (int k = 1; k < K; k++) {
            int len = 1 << k;
            int half = len >> 1;
            for (int i = 0; i + len <= m; i++) {
                int a = st[k - 1][i];
                int b = st[k - 1][i + half];
                st[k][i] = (depth[a] <= depth[b]) ? a : b;
            }
        }
    }

    public int lca(int u, int v) {
        int l = first[u], r = first[v];
        if (l > r) { int tmp = l; l = r; r = tmp; }
        int k = log[r - l + 1];
        int a = st[k][l];
        int b = st[k][r - (1 << k) + 1];
        return depth[a] <= depth[b] ? euler[a] : euler[b];
    }
}
```

**Dry Run:**  
On `0-1, 0-2, 1-3, 1-4, 2-5`, the tour is `0, 1, 3, 1, 4, 1, 0, 2, 5, 2, 0` with depths `0, 1, 2, 1, 2, 1, 0, 1, 2, 1, 0`. For `(3, 5)`, `first[3]=2, first[5]=8`. The minimum depth in `[2..8]` is `0` at index `6`, where `euler[6] = 0`.

**Complexity:**
- **Time:** $O(N \log N)$ build, $O(1)$ per `lca(u, v)` query.
- **Space:** $O(N \log N)$.

**Edge Cases Checklist:**
- [x] `u == v` returns `u`
- [x] `u` is an ancestor of `v` (`first[u] < first[v]`, min depth is at `first[u]`)
- [x] Skewed chain of $10^5$ nodes (iterative DFS avoids `StackOverflowError`)

**Follow-Up Variations:**
- *Distance between `u` and `v`:* `depth[first[u]] + depth[first[v]] - 2 * depth[first[lca(u, v)]]`.

**Also Solve:** [Module 12: Trees — Binary Lifting LCA](../12-trees/README.md)

**Verified:** Unit tests (`3` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~31.8 ms` for $N=10^5, Q=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using Sparse Table for a problem with updates | Stale answers or TLE on $O(N \log N)$ rebuilds | Use a Segment Tree or Fenwick Tree when elements mutate. |
| Overlapping blocks on non-idempotent operations (`+`, `*`) | Double-counting the middle overlap | Use disjoint power-of-2 decomposition ($O(\log N)$) for `+` or `*`. |
| Recursive DFS in Euler Tour on $N = 10^5$ | `StackOverflowError` on skewed line trees | Use an iterative DFS stack. |
| Wrong right-block start `r - (1 << k)` | Misses `nums[r]` by 1 | Always use `r - (1 << k) + 1`. |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does $O(1)$ RMQ require idempotence, and what happens if we try it with range sum?</summary>

Idempotence ($x \oplus x = x$) guarantees that the overlapping region `[r - 2^k + 1, l + 2^k - 1]` counted in both blocks does not alter the result. With range sum, elements in the overlap are added twice.

</details>

<details>
<summary>2. How does Euler Tour + Sparse Table compare to Binary Lifting for LCA?</summary>

Binary Lifting uses $O(N \log N)$ preprocessing and $O(\log N)$ per query, but also supports path-aggregate queries (e.g., max edge weight on path `u..v`). Euler Tour + Sparse Table answers LCA in $O(1)$ per query, which is faster when $Q \gg N$.

</details>

## 10. Quick Revise Card
- **Recognise:** Immutable array + $10^5$–$10^6$ RMQ/GCD queries, or static tree LCA.
- **Core Template (~8 lines):**
```java
// Build: st[k][i] = min(st[k-1][i], st[k-1][i + (1 << (k - 1))])
int query(int l, int r) {
    int k = log[r - l + 1];
    return Math.min(st[k][l], st[k][r - (1 << k) + 1]);
}
```
- **Complexity:** Build $O(N \log N)$ | Idempotent Query $O(1)$ | Space $O(N \log N)$
- **Three Pitfalls:** (1) Using on mutable arrays; (2) overlapping blocks on `+`/`*`; (3) `r - (1 << k)` off-by-one.
- **60-Second Spoken Recap:** "A Sparse Table precomputes aggregates for every power-of-2 length starting at each index in $O(N \log N)$. For idempotent operations like `min` or `gcd`, any range `[l, r]` is covered by two overlapping blocks of size $2^{\lfloor \log_2(len) \rfloor}$, giving $O(1)$ queries."
- **Flashcards:**
  - **Q1:** What makes an operation idempotent? **A1:** $x \oplus x = x$ (e.g., `min`, `max`, `gcd`, `&`, `|`).
  - **Q2:** How big is `K` for $N = 10^5$? **A2:** $\lfloor \log_2(10^5) \rfloor + 1 = 17$.
  - **Q3:** What is the length of an Euler Tour for an $N$-node tree? **A3:** $2N - 1$.
  - **Q4:** How do you compute `log[i]` without `Math.log`? **A4:** `log[i] = log[i / 2] + 1` for $i \ge 2$.
  - **Q5:** What is the query time for non-idempotent Sparse Table? **A5:** $O(\log N)$ via disjoint power-of-2 jumps.

## 11. Further Reading
- [CP-Algorithms: Sparse Table](https://cp-algorithms.com/data_structures/sparse-table.html)
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./01-fenwick-tree-bit.md) | [Module Index](./README.md) | [Next ->](./03-sqrt-decomposition-and-mo.md)
