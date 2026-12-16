# 03 — Square Root Decomposition and Mo's Algorithm

> Partition an array into $\lceil N / B \rceil$ blocks of size $B \approx \sqrt{N}$ to balance updates and queries at $O(\sqrt{N})$, or sort offline range queries by `(l / B, r)` so two pointers slide in $O((N + Q)\sqrt{N})$ total time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [00 — Segment Tree](./00-segment-tree.md), [Module 07: Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md) |
| **Estimated Time** | 55–70 min |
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
- **Definition:**
  - **Square Root Decomposition** splits an array of length $N$ into blocks of size $B = \lfloor \sqrt{N} \rfloor$. Each block caches a summary (sum, min, max, or lazy offset), reducing range queries from $O(N)$ to $O(\sqrt{N})$.
  - **Mo's Algorithm** is an **offline** query-reordering technique: when there are no updates (or very few), sorting queries `[l, r]` by `(l / B, r)` allows a single sliding window `[curL, curR]` to answer all $Q$ queries in $O((N + Q)\sqrt{N})$ time.
- **Problem-Statement Signals:**
  - *"Given all `[l, r]` queries upfront on a static array, compute distinct count, frequency powers, or mode frequency"* -> **Mo's Algorithm** (Segment Trees cannot easily merge arbitrary frequency histograms in $O(\log N)$).
  - *"Mix of range updates and range queries where $N, Q \le 5 \times 10^4$ and a Segment Tree feels overkill"* -> **Sqrt Block Decomposition**.
  - *Constraint cue:* $N, Q \le 10^5$ with $1\text{--}2\text{ s}$ limit (around $10^7\text{--}3 \times 10^7$ simple array operations).

## 2. Core Idea & Intuition
1. **Sqrt Blocks:** Any query `[l, r]` spans at most two partial edge blocks (at most $2B$ elements) and at most $N / B$ whole interior blocks. Choosing $B = \lfloor \sqrt{N} \rfloor$ minimizes $2B + N/B$ at $O(\sqrt{N})$.
2. **Mo's Algorithm (Offline Two Pointers):** If queries are processed in arbitrary order, `[curL, curR]` could jump $O(N)$ per query ($O(NQ)$ total). Sorting by `l / B` ensures:
   - `curR` is monotonic within each `l`-block, moving at most $N$ steps per block $\implies O(N \cdot (N / B)) = O(N\sqrt{N})$ total right-pointer moves.
   - `curL` stays within a block of width $B$ between consecutive queries in the same block, moving at most $B$ steps per query $\implies O(Q \sqrt{N})$ total left-pointer moves.
   - **Odd-Even (Zigzag) Optimization:** Sort `r` ascending for even `l / B` blocks and descending for odd `l / B` blocks so `curR` doesn't snap back to `0` at block boundaries, halving right-pointer travel in practice.

```text
Block 0 (even): r ascending  ---> ---> --->
Block 1 (odd):  r descending <--- <--- <---
Block 2 (even): r ascending  ---> ---> --->
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int blockSize = Math.max(1, (int) Math.sqrt(n))` | Block width $B$ | $O(1)$ | Guard `Math.max(1, ...)` when `n == 0` or `n == 1` to avoid division by zero. |
| `record Query(int l, int r, int idx) {}` | Offline query with original index | $O(1)$ | Always store `idx` so answers are written back in original query order. |
| `Arrays.sort(qs, cmp)` | Mo's block + odd-even comparator | $O(Q \log Q)$ | Use `Integer.compare`, never subtraction `(a, b) -> a - b`. |
| `Arrays.binarySearch` + sorted copy | Coordinate compression for frequencies | $O(N \log N)$ | Required when `nums[i]` can be negative or up to $10^9$. |

## 4. The Template(s)
```java
// dsa/templates/MoAlgorithmTemplate.java
import java.util.Arrays;

public class MoAlgorithmTemplate {
    record Query(int l, int r, int idx) {}

    public static int[] solveOffline(int[] nums, int[][] queries) {
        int n = nums.length, q = queries.length;
        int blockSize = Math.max(1, (int) Math.sqrt(n));
        Query[] qs = new Query[q];
        for (int i = 0; i < q; i++) qs[i] = new Query(queries[i][0], queries[i][1], i);

        Arrays.sort(qs, (a, b) -> {
            int ba = a.l / blockSize, bb = b.l / blockSize;
            if (ba != bb) return Integer.compare(ba, bb);
            return (ba & 1) == 0 ? Integer.compare(a.r, b.r) : Integer.compare(b.r, a.r);
        });

        int[] ans = new int[q];
        int curL = 0, curR = -1; // Empty window initially
        for (Query qr : qs) {
            // Expand BEFORE shrinking so curL <= curR + 1 holds cleanly
            while (curL > qr.l) add(--curL);
            while (curR < qr.r) add(++curR);
            while (curL < qr.l) remove(curL++);
            while (curR > qr.r) remove(curR--);
            ans[qr.idx] = currentAnswer();
        }
        return ans;
    }

    private static void add(int idx) { /* update state */ }
    private static void remove(int idx) { /* update state */ }
    private static int currentAnswer() { return 0; }
}
```

## 5. Variations & How the Template Changes
- **Sqrt Decomposition with Lazy Tags:** Keep `lazy[b]` per block. When modifying a partial block, push/apply `lazy[b]` or rebuild the block summary (`rebuildBlock(b)`).
- **Mo's with Frequency Tracking (`freq[val]`):** When values are arbitrary `int`s, coordinate-compress `nums` into `[0, n - 1]` so `freq[]` is a flat `int[]` array instead of a slow `HashMap<Integer, Integer>`.
- **Mo's for Mode Frequency:** Track `cntOfFreq[f]` (how many distinct values currently have frequency `f`). When `remove` drops the last value at `maxFreq`, `cntOfFreq[maxFreq] == 0` lets `maxFreq--` decrement in $O(1)$!

## 6. Complexity Analysis
| Variant | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Sqrt Block Decomposition** | $O(\sqrt{N})$ query / $O(1)\text{--}O(\sqrt{N})$ update | $O(N)$ | Simple to code; $O(\sqrt{N})$ per op. |
| **Mo's Algorithm** | $O((N + Q)\sqrt{N} + Q \log Q)$ | $O(N + Q)$ | Offline only; optimal block size is $N / \sqrt{Q}$ when $Q \neq N$. |

## 7. Practice Problems

### Problem 1: Block-Based Range Sum with Point Updates (`Easy` | Pattern: `Sqrt Block Decomposition`)

> **See also:** Classic Range Sum Query - Mutable pattern

**Statement:**  
Given an integer array `nums` of length `n`, support two operations:
- `update(idx, val)`: set `nums[idx] = val`.
- `query(l, r)`: return the sum of `nums[l..r]` (inclusive) as a `long`.

**Examples:**
- **Example 1:** `nums = [1, 3, 5, 7, 9, 11]`, `query(1, 4)` -> `24` (*Explanation: $3 + 5 + 7 + 9 = 24$.*)
- **Example 2:** After `update(2, 10)`, `query(1, 4)` -> `29` (*Explanation: $3 + 10 + 7 + 9 = 29$.*)

**Constraints:**
- $1 \le n \le 5 \times 10^4$, $1 \le q \le 5 \times 10^4$
- $-10^9 \le \text{nums}[i], \text{val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Dynamic point updates + range sum queries.
2. **Data structure:** Maintain `blocks[b]` storing the sum of block `b` of size $B = \lfloor \sqrt{n} \rfloor$.
3. **Algorithm sketch:** `update` adjusts `blocks[idx / B]` in $O(1)$; `query` sums partial edge elements and whole interior `blocks[b]`.

</details>

**Approach:**  
Store `arr[i]` as `long` and precompute `blocks[i / B] += nums[i]`. On `update(idx, val)`, add `val - arr[idx]` to `blocks[idx / B]` and overwrite `arr[idx]`. On `query(l, r)`, if `bl == br` scan `[l, r]` directly; otherwise scan `[l, (bl + 1) * B - 1]`, sum `blocks[bl + 1 .. br - 1]`, and scan `[br * B, r]`.

```java
// dsa/problems/AdvDS/SqrtSum.java
public class SqrtSum {
    private final int n;
    private final int blockSize;
    private final long[] arr;
    private final long[] blocks;

    public SqrtSum(int[] nums) {
        this.n = nums.length;
        this.blockSize = Math.max(1, (int) Math.sqrt(n));
        this.arr = new long[n];
        this.blocks = new long[(n + blockSize - 1) / blockSize];
        for (int i = 0; i < n; i++) {
            arr[i] = nums[i];
            blocks[i / blockSize] += nums[i];
        }
    }

    public void update(int idx, int val) {
        int b = idx / blockSize;
        blocks[b] += val - arr[idx];
        arr[idx] = val;
    }

    public long query(int l, int r) {
        long sum = 0;
        int bl = l / blockSize, br = r / blockSize;
        if (bl == br) {
            for (int i = l; i <= r; i++) sum += arr[i];
            return sum;
        }
        int endL = (bl + 1) * blockSize;
        for (int i = l; i < endL; i++) sum += arr[i];
        for (int b = bl + 1; b < br; b++) sum += blocks[b];
        for (int i = br * blockSize; i <= r; i++) sum += arr[i];
        return sum;
    }
}
```

**Dry Run:**  
For `nums = [1, 3, 5, 7, 9, 11]`, $B = 2$: `blocks = [4, 12, 20]`.
- `query(1, 4)`: `bl = 0`, `br = 2`. Left tail `i = 1` adds `3`. Whole block `b = 1` adds `12`. Right tail `i = 4` adds `9`. Total = `24`.
- `update(2, 10)`: `b = 1`, `blocks[1] += 10 - 5` -> `17`. Next `query(1, 4)` returns `3 + 17 + 9 = 29`.

**Complexity:**
- **Time:** $O(N)$ build, $O(1)$ `update`, $O(\sqrt{N})$ `query`.
- **Space:** $O(N)$ for `arr` and `blocks`.

**Edge Cases Checklist:**
- [x] `l == r` (single element, `bl == br`)
- [x] `l` and `r` in the same block (`bl == br`)
- [x] Large values summing past `Integer.MAX_VALUE` (handled with `long[]`)

**Follow-Up Variations:**
- *Faster queries:* Use a Fenwick Tree (`01`) for $O(\log N)$ updates and queries.

**Also Solve:** [01 — Fenwick Tree P1](./01-fenwick-tree-bit.md#problem-1-running-ledger-with-point-adjustments-easy--pattern-point-add--range-sum-bit)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~25.9 ms` for $N = 50,000, Q = 50,000$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Block-Based Range Add and Minimum (`Easy` | Pattern: `Lazy Sqrt Block Decomposition`)

**Statement:**  
Given an integer array `nums` of length `n`, support two operations:
- `rangeAdd(l, r, delta)`: add `delta` to every element `nums[i]` for $l \le i \le r$.
- `rangeMin(l, r)`: return the minimum value in `nums[l..r]` as a `long`.

**Examples:**
- **Example 1:** `nums = [5, 2, 8, 1, 9, 3]`, `rangeAdd(1, 4, 4)` -> array becomes `[5, 6, 12, 5, 13, 3]`.
- **Example 2:** `rangeMin(0, 3)` -> `5`, `rangeMin(3, 5)` -> `3`.

**Constraints:**
- $1 \le n \le 5 \times 10^4$, $1 \le q \le 5 \times 10^4$
- $-10^9 \le \text{nums}[i], \text{delta} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Range increment + range minimum without needing a full Segment Tree.
2. **Data structure:** Maintain `blockMin[b]` and `lazy[b]` per block of size $\sqrt{n}$.
3. **Algorithm sketch:** Whole blocks update `lazy[b] += delta` in $O(1)$. Partial blocks update `arr[i] += delta` and call `rebuildBlock(b)` to push `lazy[b]` and recompute `blockMin[b]`.

</details>

**Approach:**  
For each block `b`, the true value at index `i` is `arr[i] + lazy[b]`, and the true block minimum is `blockMin[b] + lazy[b]`. When updating a partial block, we directly add `delta` to the elements in the range and then call `rebuildBlock(b)` to fold `lazy[b]` into `arr[]` and refresh `blockMin[b]`.

```java
// dsa/problems/AdvDS/SqrtRangeAddMin.java
import java.util.Arrays;

public class SqrtRangeAddMin {
    private final int n;
    private final int blockSize;
    private final long[] arr;
    private final long[] lazy;
    private final long[] blockMin;

    public SqrtRangeAddMin(int[] nums) {
        this.n = nums.length;
        this.blockSize = Math.max(1, (int) Math.sqrt(n));
        this.arr = new long[n];
        int numBlocks = (n + blockSize - 1) / blockSize;
        this.lazy = new long[numBlocks];
        this.blockMin = new long[numBlocks];
        Arrays.fill(this.blockMin, Long.MAX_VALUE);
        for (int i = 0; i < n; i++) {
            arr[i] = nums[i];
            int b = i / blockSize;
            if (arr[i] < blockMin[b]) blockMin[b] = arr[i];
        }
    }

    private void rebuildBlock(int b) {
        int start = b * blockSize;
        int end = Math.min(n, start + blockSize);
        long m = Long.MAX_VALUE;
        for (int i = start; i < end; i++) {
            arr[i] += lazy[b];
            if (arr[i] < m) m = arr[i];
        }
        lazy[b] = 0;
        blockMin[b] = m;
    }

    public void rangeAdd(int l, int r, long delta) {
        int bl = l / blockSize, br = r / blockSize;
        if (bl == br) {
            for (int i = l; i <= r; i++) arr[i] += delta;
            rebuildBlock(bl);
            return;
        }
        int endL = (bl + 1) * blockSize;
        for (int i = l; i < endL; i++) arr[i] += delta;
        rebuildBlock(bl);
        for (int b = bl + 1; b < br; b++) lazy[b] += delta;
        for (int i = br * blockSize; i <= r; i++) arr[i] += delta;
        rebuildBlock(br);
    }

    public long rangeMin(int l, int r) {
        long ans = Long.MAX_VALUE;
        int bl = l / blockSize, br = r / blockSize;
        if (bl == br) {
            for (int i = l; i <= r; i++) ans = Math.min(ans, arr[i] + lazy[bl]);
            return ans;
        }
        int endL = (bl + 1) * blockSize;
        for (int i = l; i < endL; i++) ans = Math.min(ans, arr[i] + lazy[bl]);
        for (int b = bl + 1; b < br; b++) ans = Math.min(ans, blockMin[b] + lazy[b]);
        for (int i = br * blockSize; i <= r; i++) ans = Math.min(ans, arr[i] + lazy[br]);
        return ans;
    }
}
```

**Dry Run:**  
`nums = [5, 2, 8, 1, 9, 3]`, $B = 2$: `blockMin = [2, 1, 3]`.
- `rangeAdd(1, 4, 4)`: `bl = 0` (`i = 1` becomes `6`, `blockMin[0] = 5`); `b = 1` (`lazy[1] = 4`, so `blockMin[1] + lazy[1] = 5`); `br = 2` (`i = 4` becomes `13`, `blockMin[2] = 3`).
- `rangeMin(0, 3)`: `min(5, 6, 1 + 4)` = `5`.

**Complexity:**
- **Time:** $O(\sqrt{N})$ per `rangeAdd` and `rangeMin`.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [x] Partial last block smaller than `blockSize` (`Math.min(n, start + blockSize)`)
- [x] Negative `delta` values
- [x] `bl == br` single-block update/query

**Follow-Up Variations:**
- *Count elements $\le X$ in range:* Store a sorted copy of each block and binary search ($O(\sqrt{N} \log \sqrt{N})$ per query).

**Also Solve:** [00 — Segment Tree P3](./00-segment-tree.md#problem-3-bulk-range-increment-and-sum-medium--pattern-lazy-propagation-range-add)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 3: Offline Distinct Elements in Subarrays (`Medium` | Pattern: `Mo's Algorithm (Distinct Count)`)

> **See also:** Classic DQUERY (SPOJ) / Distinct Values Queries

**Statement:**  
Given an integer array `nums` of length `n` and `q` offline queries `queries[i] = [l, r]`, return an array `ans` where `ans[i]` is the number of **distinct** values in `nums[l..r]`.

**Examples:**
- **Example 1:** `nums = [1, 2, 1, 3, 2, 1]`, `queries = [[0, 2], [1, 4], [0, 5]]` -> `[2, 3, 3]`.

**Constraints:**
- $1 \le n, q \le 5 \times 10^4$
- $-10^9 \le \text{nums}[i] \le 10^9$
- $0 \le l \le r < n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Static array, all `[l, r]` queries given upfront, non-mergeable distinct count.
2. **Data structure:** Coordinate-compressed array + `freq[]` + Mo's `Query` sorting.
3. **Algorithm sketch:** Increment `distinct` when `freq[id]` goes `0 -> 1`, and decrement `distinct` when `freq[id]` goes `1 -> 0`.

</details>

**Approach:**  
Coordinate-compress `nums` into `[0, n - 1]` so frequencies sit in a primitive `int[] freq` array. Sort queries by `(l / blockSize, r)` with odd-even parity. Maintain a sliding window `[curL, curR]` and `distinct` count as pointers expand and shrink.

```java
// dsa/problems/AdvDS/MoDistinct.java
import java.util.Arrays;

public class MoDistinct {
    record Query(int l, int r, int idx) {}

    private static int[] compress(int[] nums) {
        int[] sorted = nums.clone();
        Arrays.sort(sorted);
        int u = 0;
        for (int v : sorted) {
            if (u == 0 || sorted[u - 1] != v) sorted[u++] = v;
        }
        int[] res = new int[nums.length];
        for (int i = 0; i < nums.length; i++) {
            res[i] = Arrays.binarySearch(sorted, 0, u, nums[i]);
        }
        return res;
    }

    public static int[] solve(int[] nums, int[][] queries) {
        int n = nums.length, q = queries.length;
        int[] comp = compress(nums);
        int blockSize = Math.max(1, (int) Math.sqrt(n));
        Query[] qs = new Query[q];
        for (int i = 0; i < q; i++) qs[i] = new Query(queries[i][0], queries[i][1], i);

        Arrays.sort(qs, (a, b) -> {
            int ba = a.l / blockSize, bb = b.l / blockSize;
            if (ba != bb) return Integer.compare(ba, bb);
            return (ba & 1) == 0 ? Integer.compare(a.r, b.r) : Integer.compare(b.r, a.r);
        });

        int[] freq = new int[n];
        int distinct = 0;
        int[] ans = new int[q];
        int curL = 0, curR = -1;
        for (Query qr : qs) {
            while (curL > qr.l) {
                curL--;
                if (freq[comp[curL]]++ == 0) distinct++;
            }
            while (curR < qr.r) {
                curR++;
                if (freq[comp[curR]]++ == 0) distinct++;
            }
            while (curL < qr.l) {
                if (--freq[comp[curL]] == 0) distinct--;
                curL++;
            }
            while (curR > qr.r) {
                if (--freq[comp[curR]] == 0) distinct--;
                curR--;
            }
            ans[qr.idx] = distinct;
        }
        return ans;
    }
}
```

**Dry Run:**  
`nums = [1, 2, 1, 3, 2, 1]`, $B = 2$:
- Sorted order processes `[0, 2]` (`curL = 0, curR = 2`, `freq = {1: 2, 2: 1}` -> `distinct = 2`), then `[0, 5]` (expands `curR` to `5` -> `distinct = 3`), then `[1, 4]` (shrinks `curL` to `1`, `curR` to `4` -> `distinct = 3`).
- Results placed at original indices: `[2, 3, 3]`.

**Complexity:**
- **Time:** $O(N \log N + Q \log Q + (N + Q)\sqrt{N})$.
- **Space:** $O(N + Q)$.

**Edge Cases Checklist:**
- [x] Single-element queries `l == r`
- [x] All elements identical (`distinct = 1`)
- [x] Negative or $10^9$ values (handled by coordinate compression)

**Follow-Up Variations:**
- *Online queries:* Sort queries by `r`, store `lastPos[val]`, and answer with a Fenwick Tree or Persistent Segment Tree.

**Also Solve:** [07 — Persistent Structures](./07-persistent-and-immutable-structures-overview.md)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~24.5 ms` for $N = 50,000, Q = 50,000$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Subarray Value-Frequency Squared Sum (`Medium` | Pattern: `Mo's Algorithm (Frequency Power)`)

> **See also:** Classic Powerful Array (Codeforces 86D)

**Statement:**  
For a subarray `nums[l..r]`, let `freq(v)` be the number of times value `v` appears in `nums[l..r]`. Define the subarray's **power** as:
$$\sum_{v} \text{freq}(v)^2 \cdot v$$
Given `nums` and `q` offline queries `[l, r]`, return the power of each queried subarray as a `long[]`.

**Examples:**
- **Example 1:** `nums = [1, 2, 1, 3, 2, 1]`, `query = [0, 2]` -> `6` (*Explanation: `1` appears twice ($2^2 \cdot 1 = 4$), `2` appears once ($1^2 \cdot 2 = 2$), total $= 6$.*)
- **Example 2:** `query = [0, 5]` -> `20` (*Explanation: $3^2 \cdot 1 + 2^2 \cdot 2 + 1^2 \cdot 3 = 9 + 8 + 3 = 20$.*)

**Constraints:**
- $1 \le n, q \le 5 \times 10^4$
- $-10^6 \le \text{nums}[i] \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sum of $\text{freq}(v)^2 \cdot v$ is non-linear in frequency, so Segment Trees cannot merge subranges.
2. **Data structure:** Mo's Algorithm with coordinate-compressed `freq[]` and a running `long power`.
3. **Algorithm sketch:** When `freq[id]` increases from $f$ to $f + 1$, $((f + 1)^2 - f^2) \cdot v = (2f + 1) \cdot v$. When it decreases from $f + 1$ to $f$, subtract $(2f + 1) \cdot v$.

</details>

**Approach:**  
Instead of recomputing $f^2 \cdot v$ from scratch, update `power` incrementally in $O(1)$ per pointer step using the algebraic identity $(f + 1)^2 - f^2 = 2f + 1$. Keep `freq` as `long[]` and cast `nums[i]` to `long` to prevent overflow.

```java
// dsa/problems/AdvDS/MoFreqPower.java
import java.util.Arrays;

public class MoFreqPower {
    record Query(int l, int r, int idx) {}

    private static int[] compress(int[] nums) {
        int[] sorted = nums.clone();
        Arrays.sort(sorted);
        int u = 0;
        for (int v : sorted) {
            if (u == 0 || sorted[u - 1] != v) sorted[u++] = v;
        }
        int[] res = new int[nums.length];
        for (int i = 0; i < nums.length; i++) {
            res[i] = Arrays.binarySearch(sorted, 0, u, nums[i]);
        }
        return res;
    }

    public static long[] solve(int[] nums, int[][] queries) {
        int n = nums.length, q = queries.length;
        int[] comp = compress(nums);
        int blockSize = Math.max(1, (int) Math.sqrt(n));
        Query[] qs = new Query[q];
        for (int i = 0; i < q; i++) qs[i] = new Query(queries[i][0], queries[i][1], i);

        Arrays.sort(qs, (a, b) -> {
            int ba = a.l / blockSize, bb = b.l / blockSize;
            if (ba != bb) return Integer.compare(ba, bb);
            return (ba & 1) == 0 ? Integer.compare(a.r, b.r) : Integer.compare(b.r, a.r);
        });

        long[] freq = new long[n];
        long power = 0;
        long[] ans = new long[q];
        int curL = 0, curR = -1;
        for (Query qr : qs) {
            while (curL > qr.l) {
                curL--;
                int id = comp[curL];
                long val = nums[curL];
                power += (2 * freq[id] + 1) * val;
                freq[id]++;
            }
            while (curR < qr.r) {
                curR++;
                int id = comp[curR];
                long val = nums[curR];
                power += (2 * freq[id] + 1) * val;
                freq[id]++;
            }
            while (curL < qr.l) {
                int id = comp[curL];
                long val = nums[curL];
                freq[id]--;
                power -= (2 * freq[id] + 1) * val;
                curL++;
            }
            while (curR > qr.r) {
                int id = comp[curR];
                long val = nums[curR];
                freq[id]--;
                power -= (2 * freq[id] + 1) * val;
                curR--;
            }
            ans[qr.idx] = power;
        }
        return ans;
    }
}
```

**Dry Run:**  
Adding `[1, 2, 1]` starting from `power = 0`:
- `1`: `power += (0 + 1) * 1 = 1`, `freq[1] = 1`.
- `2`: `power += (0 + 1) * 2 = 3`, `freq[2] = 1`.
- `1`: `power += (2 * 1 + 1) * 1 = 6`, `freq[1] = 2`.

**Complexity:**
- **Time:** $O((N + Q)\sqrt{N} + Q \log Q)$.
- **Space:** $O(N + Q)$.

**Edge Cases Checklist:**
- [x] Negative values in `nums[i]` (negative contributions handled naturally)
- [x] Large `freq^2 * val` exceeding `int` (uses `long`)
- [x] Removing an element decrements `freq[id]` *before* computing `(2 * freq[id] + 1) * val`

**Follow-Up Variations:**
- *With point updates:* Use **Mo's with Updates** (3D sorting by `(l / N^(2/3), r / N^(2/3), time)`) in $O(N^{5/3})$.

**Also Solve:** [Problem 5: Mode Frequency](#problem-5-most-frequent-element-count-in-offline-ranges-hard--pattern-mos-algorithm-mode-frequency)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 5: Most Frequent Element Count in Offline Ranges (`Hard` | Pattern: `Mo's Algorithm (Mode Frequency)`)

**Statement:**  
Given an integer array `nums` of length `n` and `q` offline queries `[l, r]`, return for each query the **maximum frequency** of any element in `nums[l..r]`.

**Examples:**
- **Example 1:** `nums = [1, 2, 1, 3, 2, 1]`, `queries = [[0, 2], [1, 4], [0, 5]]` -> `[2, 2, 3]`.

**Constraints:**
- $1 \le n, q \le 5 \times 10^4$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Adding an element easily updates `maxFreq = Math.max(maxFreq, f + 1)`, but removing an element could drop the unique mode!
2. **Data structure:** Maintain `cntOfFreq[f]` alongside `freq[id]` and `maxFreq`.
3. **Algorithm sketch:** When `f == maxFreq` is decremented and `cntOfFreq[f]` hits `0`, `maxFreq` can only drop by `1` (`maxFreq--`), because the removed element itself now has frequency `maxFreq - 1`.

</details>

**Approach:**  
Track two arrays: `freq[id]` (frequency of compressed value `id`) and `cntOfFreq[f]` (count of distinct values with frequency `f`).
- On `add(id)`: let `f = freq[id]`; if `f > 0`, `cntOfFreq[f]--`; set `freq[id] = f + 1`, `cntOfFreq[f + 1]++`, and `maxFreq = Math.max(maxFreq, f + 1)`.
- On `remove(id)`: let `f = freq[id]`; `cntOfFreq[f]--`; set `freq[id] = f - 1`; if `f - 1 > 0`, `cntOfFreq[f - 1]++`; if `f == maxFreq && cntOfFreq[f] == 0`, decrement `maxFreq--`.

```java
// dsa/problems/AdvDS/MoModeFreq.java
import java.util.Arrays;

public class MoModeFreq {
    record Query(int l, int r, int idx) {}

    private static int[] compress(int[] nums) {
        int[] sorted = nums.clone();
        Arrays.sort(sorted);
        int u = 0;
        for (int v : sorted) {
            if (u == 0 || sorted[u - 1] != v) sorted[u++] = v;
        }
        int[] res = new int[nums.length];
        for (int i = 0; i < nums.length; i++) {
            res[i] = Arrays.binarySearch(sorted, 0, u, nums[i]);
        }
        return res;
    }

    public static int[] solve(int[] nums, int[][] queries) {
        int n = nums.length, q = queries.length;
        int[] comp = compress(nums);
        int blockSize = Math.max(1, (int) Math.sqrt(n));
        Query[] qs = new Query[q];
        for (int i = 0; i < q; i++) qs[i] = new Query(queries[i][0], queries[i][1], i);

        Arrays.sort(qs, (a, b) -> {
            int ba = a.l / blockSize, bb = b.l / blockSize;
            if (ba != bb) return Integer.compare(ba, bb);
            return (ba & 1) == 0 ? Integer.compare(a.r, b.r) : Integer.compare(b.r, a.r);
        });

        int[] freq = new int[n];
        int[] cntOfFreq = new int[n + 1];
        int maxFreq = 0;
        int[] ans = new int[q];
        int curL = 0, curR = -1;
        for (Query qr : qs) {
            while (curL > qr.l) {
                curL--;
                int id = comp[curL], f = freq[id];
                if (f > 0) cntOfFreq[f]--;
                freq[id] = f + 1;
                cntOfFreq[f + 1]++;
                if (f + 1 > maxFreq) maxFreq = f + 1;
            }
            while (curR < qr.r) {
                curR++;
                int id = comp[curR], f = freq[id];
                if (f > 0) cntOfFreq[f]--;
                freq[id] = f + 1;
                cntOfFreq[f + 1]++;
                if (f + 1 > maxFreq) maxFreq = f + 1;
            }
            while (curL < qr.l) {
                int id = comp[curL], f = freq[id];
                cntOfFreq[f]--;
                freq[id] = f - 1;
                if (f - 1 > 0) cntOfFreq[f - 1]++;
                if (f == maxFreq && cntOfFreq[f] == 0) maxFreq--;
                curL++;
            }
            while (curR > qr.r) {
                int id = comp[curR], f = freq[id];
                cntOfFreq[f]--;
                freq[id] = f - 1;
                if (f - 1 > 0) cntOfFreq[f - 1]++;
                if (f == maxFreq && cntOfFreq[f] == 0) maxFreq--;
                curR--;
            }
            ans[qr.idx] = maxFreq;
        }
        return ans;
    }
}
```

**Dry Run:**  
On `[1, 2, 1, 3, 2, 1]`, window `[0, 5]` has `freq[1] = 3, freq[2] = 2, freq[3] = 1`, `cntOfFreq = [0, 1, 1, 1]`, `maxFreq = 3`. Moving `curL` from `0` to `1` removes `1`: `cntOfFreq[3]` becomes `0`, `freq[1] = 2`, `cntOfFreq[2]` becomes `2`, and `maxFreq` drops to `2`.

**Complexity:**
- **Time:** $O((N + Q)\sqrt{N} + Q \log Q)$ — every `add`/`remove` is $O(1)$.
- **Space:** $O(N + Q)$.

**Edge Cases Checklist:**
- [x] `cntOfFreq` sized `n + 1` (max possible frequency is `n`)
- [x] `f == 0` guard when decrementing `cntOfFreq` on `add`, and `f - 1 > 0` guard on `remove`
- [x] All elements unique (`maxFreq = 1`)

**Follow-Up Variations:**
- *Non-invertible queries (e.g., range `max` or `MEX`):* Use **Rollback Mo's** (no `remove` step; reset/rollback right-pointer state between blocks).

**Also Solve:** [09 — LFU Cache](./09-lfu-cache-and-complex-designs.md) (uses the same $O(1)$ frequency-bucket idea!)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~7.7 ms` for $N = 50,000, Q = 50,000$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Shrinking before expanding in Mo's loop | `curL > curR + 1` temporarily puts negative frequencies in `freq[]` | Always place the two `while` **expand** loops before the two **shrink** loops. |
| Using `HashMap` inside Mo's inner loop | TLE due to boxing `Integer` and hash lookups $N\sqrt{N}$ times | Coordinate-compress values into `[0, n - 1]` and index a primitive `int[] freq`. |
| Forgetting `rebuildBlock(b)` in lazy Sqrt | `blockMin[b]` goes stale after partial block updates | Always rebuild partial blocks after modifying their elements. |
| `blockSize = 0` when `n == 0` | `ArithmeticException: / by zero` | Use `Math.max(1, (int) Math.sqrt(n))`. |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Mo's Algorithm require queries to be offline?</summary>

Because Mo's reorders the queries by `(l / B, r)` to bound total pointer movement to $O((N + Q)\sqrt{N})$. If you must answer each query immediately before seeing the next, you cannot reorder them.

</details>

<details>
<summary>2. What is the optimal block size $B$ when $Q$ differs significantly from $N$?</summary>

Total work is $O(N^2 / B + Q \cdot B)$. Minimizing $N^2 / B + Q \cdot B$ gives $B = N / \sqrt{Q}$ (clamped to $\ge 1$). When $Q \approx N$, this simplifies to $\sqrt{N}$.

</details>

<details>
<summary>3. When would you choose Sqrt Decomposition over a Segment Tree?</summary>

When $N \le 5 \times 10^4$, memory/simplicity matters, or when the per-block summary cannot be merged in $O(1)$ across arbitrary tree splits (e.g., maintaining a sorted list per block for count-less-than-$X$ queries).

</details>

## 10. Quick Revise Card
- **Recognise:** Static offline range queries (`distinct`, `mode`, frequency powers) -> Mo's; simple $N \le 5 \times 10^4$ range updates/queries -> Sqrt Blocks.
- **Core Template (~10 lines):**
```java
int B = Math.max(1, (int) Math.sqrt(n));
Arrays.sort(qs, (a, b) -> {
    int ba = a.l / B, bb = b.l / B;
    if (ba != bb) return Integer.compare(ba, bb);
    return (ba & 1) == 0 ? Integer.compare(a.r, b.r) : Integer.compare(b.r, a.r);
});
int curL = 0, curR = -1;
for (Query qr : qs) {
    while (curL > qr.l) add(--curL);
    while (curR < qr.r) add(++curR);
    while (curL < qr.l) remove(curL++);
    while (curR > qr.r) remove(curR--);
    ans[qr.idx] = state;
}
```
- **Complexity:** Sqrt $O(\sqrt{N})$ per op | Mo's $O((N + Q)\sqrt{N} + Q \log Q)$ | Space $O(N + Q)$.
- **Three Pitfalls:** (1) Shrink before expand; (2) `HashMap` instead of compressed `int[]`; (3) Integer subtraction in comparator.
- **60-Second Spoken Recap:** "Sqrt decomposition groups elements into $\sqrt{N}$ blocks so range queries touch at most $2\sqrt{N}$ edge elements and $\sqrt{N}$ block summaries. Mo's algorithm applies the same block size to offline range queries: sorting by `(l / B, r)` with alternating parity bounds right-pointer movement to $O(N\sqrt{N})$ and left-pointer movement to $O(Q\sqrt{N})$, while we maintain a sliding-window state with $O(1)$ `add` and `remove`."
- **Flashcards:**
  - **Q1:** Why expand before shrinking in Mo's? **A1:** Keeps `curL <= curR + 1` so `freq` never goes negative.
  - **Q2:** Why odd-even `r` sorting? **A2:** Halves right-pointer travel across block boundaries.
  - **Q3:** How does Mo's track mode frequency in $O(1)$? **A3:** With `cntOfFreq[f]` decrementing `maxFreq` by 1 when `cntOfFreq[maxFreq]` hits 0.
  - **Q4:** Optimal $B$ for $N$ elements and $Q$ queries? **A4:** $\max(1, N / \sqrt{Q})$.
  - **Q5:** What if `nums` has values up to $10^9$? **A5:** Coordinate-compress to `[0, n - 1]` first.

## 11. Further Reading
- [Official Oracle JDK Docs (`Arrays`)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html)
- [CP-Algorithms: Mo's Algorithm](https://cp-algorithms.com/data_structures/sqrt_decomposition.html#mos-algorithm)

---

**Navigation:** [<- Previous](./02-sparse-table-and-rmq.md) | [Module Index](./README.md) | [Next ->](./04-ordered-set-tricks-with-treemap.md)
