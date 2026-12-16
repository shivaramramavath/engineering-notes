# 02 — XOR Trie (Binary Bitwise Trie)

> Answer maximum XOR and bounded-XOR pair queries in $O(\log V)$ per element by walking bits from MSB to LSB.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [00 — Trie Implementation & Variations](./00-trie-implementation-and-variations.md), Bit Manipulation |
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
- **Definition:** A **Binary (XOR) Trie** is a 2-way Trie (`children[0]` and `children[1]`) where every non-negative integer is stored as a fixed-length 31-bit binary string from most-significant bit (`30`) down to least-significant bit (`0`).
- **Problem-Statement Signals:**
  - *Maximize `a ^ b` over an array or dynamic set* -> bit $b$ has value $2^b > \sum_{k=0}^{b-1} 2^k$, so maximizing XOR is **strictly greedy from MSB to LSB**.
  - *Maximize subarray XOR* -> `xor(l..r) = pref[r+1] ^ pref[l]` reduces subarray XOR to pairwise XOR on prefix XORs!
  - *Count pairs with `a ^ b <= K`* -> at each bit where `K` has a `1`, an entire subtree where `a` and `b` share the same bit produces `0 < 1` at that bit and can be counted in $O(1)$.
  - *Constraint cue:* $N \le 10^5$ with $0 \le \text{nums}[i] \le 10^9$ ($2^{30} > 10^9$) requires $O(N \log V)$ rather than $O(N^2)$.

## 2. Core Idea & Intuition
Because $2^{b} > 2^{b-1} + \dots + 2^0$, matching the **opposite bit** (`want = bit ^ 1`) at bit `b` always beats any combination of lower bits:
```
Query x = 5 (0101), Trie holds {3 (0011), 2 (0010)}:
  bit 3: x=0 -> want 1 (absent) -> take 0
  bit 2: x=1 -> want 0 (present!) -> take 0 (XOR bit = 1)
  bit 1: x=0 -> want 1 (present!) -> take 1 (XOR bit = 1)
  bit 0: x=1 -> want 0 (2 has 0!)  -> take 0 (XOR bit = 1)
  Result: 5 ^ 2 = 7 (0111)
```
Storing the Trie in a flat `int[cap][2]` pool with a parallel `int[cap] count` array avoids millions of `Node` object allocations and supports $O(31)$ deletion and subtree counting.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| Flat `int[cap][2]` + `int[cap] count` | Zero-GC binary trie pool (`0` is root) | $O(B)$ per op ($B=31$) | `cap` must be $\ge 1 + \text{maxInsertions} \times (B + 1)$ |
| `(x >>> b) & 1` | Extract bit `b` safely | $O(1)$ | Use `>>>` (unsigned shift) if bit 31 could ever be set |
| `Integer.compare(a, b)` | Safe comparator for offline query sorting | $O(1)$ | Never use `a - b` in comparators (overflow hazard) |

## 4. The Template(s)
```java
// dsa/templates/BinaryTrieTemplate.java
public final class BinaryTrie {
    private static final int MAX_BIT = 30; // covers [0, 2^31 - 1]
    private final int[][] next;
    private final int[] count;
    private int nodes = 1; // 0 is root

    public BinaryTrie(int maxInsertions) {
        int cap = 1 + maxInsertions * (MAX_BIT + 1);
        next = new int[cap][2];
        count = new int[cap];
    }

    public void insert(int x) {
        int cur = 0;
        count[cur]++;
        for (int b = MAX_BIT; b >= 0; b--) {
            int bit = (x >>> b) & 1;
            if (next[cur][bit] == 0) next[cur][bit] = nodes++;
            cur = next[cur][bit];
            count[cur]++;
        }
    }

    public void remove(int x) {
        int cur = 0;
        count[cur]--;
        for (int b = MAX_BIT; b >= 0; b--) {
            int bit = (x >>> b) & 1;
            cur = next[cur][bit];
            count[cur]--;
        }
    }

    public int maxXor(int x) {
        if (count[0] == 0) return -1;
        int cur = 0, ans = 0;
        for (int b = MAX_BIT; b >= 0; b--) {
            int bit = (x >>> b) & 1;
            int want = bit ^ 1;
            if (next[cur][want] != 0 && count[next[cur][want]] > 0) {
                ans |= (1 << b);
                cur = next[cur][want];
            } else {
                cur = next[cur][bit];
            }
        }
        return ans;
    }

    public int countLessThan(int x, int limit) {
        if (limit <= 0 || count[0] == 0) return 0;
        int cur = 0, ans = 0;
        for (int b = MAX_BIT; b >= 0; b--) {
            int xBit = (x >>> b) & 1;
            int lBit = (limit >>> b) & 1;
            if (lBit == 1) {
                int same = next[cur][xBit];
                if (same != 0) ans += count[same];
                cur = next[cur][xBit ^ 1];
            } else {
                cur = next[cur][xBit];
            }
            if (cur == 0) break;
        }
        return ans;
    }
}
```

## 5. Variations & How the Template Changes
- **Subarray XOR:** Insert `0` first, maintain `pref ^= v`, query `maxXor(pref)`, then `insert(pref)`.
- **Offline Upper-Bound Queries (`nums[j] <= m`):** Sort `nums` ascending and sort query indices by `m` ascending; insert elements `<= m` lazily before answering each query.
- **Range XOR Counting (`[low, high]`):** `countLessThan(v, high + 1) - countLessThan(v, low)`.
- **64-bit (`long`) Values:** Change `MAX_BIT = 62`, `long x`, and `1L << b`.

## 6. Complexity Analysis
Let $B = 31$ (bit-width of non-negative `int`, $\log_2 V$).

| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Insert / Remove / MaxXor / CountLessThan** | $O(B)$ | $O(B)$ new slots on insert | $31$ iterations per operation |
| **Total Memory (`N` insertions)** | — | $O(N \cdot B)$ ints | `~31 * N * 12 bytes` ($\approx 37$ MB for $N = 10^5$) |

---

## 7. Practice Problems

### Problem 1: Maximum Pairwise XOR in Array (`Easy` | Pattern: `Binary Trie Max XOR`)

> **See also:** Maximum XOR of Two Numbers in an Array

**Statement:**  
Given an array `nums` of non-negative integers, find the maximum possible value of `nums[i] ^ nums[j]` over all pairs $0 \le i \le j < n$.

**Examples:**
- **Example 1:** `nums = [3, 10, 5, 25, 2, 8]` -> `28` (*Explanation: `5 ^ 25 = 28`.*)
- **Example 2:** `nums = [7]` -> `0` (*Explanation: `7 ^ 7 = 0`.*)

**Constraints:**
- $1 \le n \le 10^5$, $0 \le \text{nums}[i] \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Checking all pairs is $O(n^2)$; maximizing XOR is greedy from bit `30` down to `0`.
2. **Data structure:** `BinaryTrie`.
3. **Algorithm sketch:** Insert each `v` into `BinaryTrie` and update `best = Math.max(best, trie.maxXor(v))`.

</details>

**Approach:**  
Inserting `v` before querying `maxXor(v)` handles `i == j` (`v ^ v == 0`) naturally and compares `v` against every earlier element in $O(31)$ time, yielding $O(n \log V)$ total time.

```java
// dsa/problems/tries/MaxPairwiseXor.java
public int maxPairwiseXor(int[] nums) {
    BinaryTrie trie = new BinaryTrie(nums.length);
    int best = 0;
    for (int v : nums) {
        trie.insert(v);
        best = Math.max(best, trie.maxXor(v));
    }
    return best;
}
```

**Dry Run:**  
`[3, 10, 5, 25, 2, 8]`: inserting `5` then `25` -> `maxXor(25)` chooses opposite bits at bits `4, 3, 2` against `5 (00101)` vs `25 (11001)`, producing `11100_2 = 28`.

**Complexity:**
- **Time:** $O(n \cdot 31)$ = $O(n \log V)$.
- **Space:** $O(n \cdot 31)$ for the flat Trie pool.

**Edge Cases Checklist:**
- [ ] Single-element array (`[7]`) -> `0`
- [ ] All zeros -> `0`
- [ ] Large values up to $2^{31} - 1$

**Follow-Up Variations:**
- *Bitmask + HashSet alternative:* Build the answer bit by bit from `30` down to `0` using `HashSet<Integer>` of prefixes (`p & mask`).

**Also Solve:** [Problem 2: Maximum Subarray XOR](#problem-2-maximum-subarray-xor-medium--pattern-binary-trie--prefix-xor)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~155 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Maximum Subarray XOR (`Medium` | Pattern: `Binary Trie + Prefix XOR`)

> **See also:** Maximum XOR Subarray

**Statement:**  
Given an array `nums` of non-negative integers, find the maximum XOR sum of any non-empty contiguous subarray `nums[l..r]`.

**Examples:**
- **Example 1:** `nums = [1, 2, 3, 4]` -> `7` (*Explanation: Subarray `[3, 4]` has XOR `3 ^ 4 = 7`.*)
- **Example 2:** `nums = [8, 1, 2, 12]` -> `15` (*Explanation: Subarray `[1, 2, 12]` has XOR `1 ^ 2 ^ 12 = 15`.*)

**Constraints:**
- $1 \le n \le 10^5$, $0 \le \text{nums}[i] \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Contiguous subarray XOR `nums[l] ^ ... ^ nums[r]` equals `pref[r+1] ^ pref[l]`.
2. **Data structure:** `BinaryTrie` seeded with `0`.
3. **Algorithm sketch:** Maintain running `pref ^= v`. Before inserting `pref`, query `trie.maxXor(pref)` so only non-empty subarrays (`l <= r`) are considered.

</details>

**Approach:**  
Because `x ^ x = 0`, any subarray XOR is the XOR of two prefix XORs. Seeding the Trie with `0` (representing the empty prefix before index `0`) and querying `maxXor(pref)` *before* `insert(pref)` guarantees every candidate subarray is non-empty.

```java
// dsa/problems/tries/MaxSubarrayXor.java
public int maxSubarrayXor(int[] nums) {
    BinaryTrie trie = new BinaryTrie(nums.length + 1);
    trie.insert(0);
    int pref = 0;
    int best = 0;
    for (int v : nums) {
        pref ^= v;
        best = Math.max(best, trie.maxXor(pref));
        trie.insert(pref);
    }
    return best;
}
```

**Dry Run:**  
`[8, 1, 2, 12]`: `trie = {0}`.  
- `v=8`: `pref=8`, `maxXor(8)=8`, insert `8`.  
- `v=1`: `pref=9`, `maxXor(9)=9^0=9`, insert `9`.  
- `v=2`: `pref=11`, `maxXor(11)=11^0=11`, insert `11`.  
- `v=12`: `pref=7`, `maxXor(7)=7^8=15`, insert `7`. Result `15`.

**Complexity:**
- **Time:** $O(n \log V)$.
- **Space:** $O(n \log V)$.

**Edge Cases Checklist:**
- [ ] Best subarray starts at index `0` -> covered by seeding `trie.insert(0)`
- [ ] Single element `[0]` -> returns `0`
- [ ] Best subarray is a single element in the middle

**Follow-Up Variations:**
- *Return `[l, r]` indices of the winning subarray:* Store the earliest prefix index in leaf nodes of the Trie.

**Also Solve:** [Problem 3: Maximum XOR with Upper-Bound Queries](#problem-3-maximum-xor-with-upper-bound-queries-medium--pattern-offline-sorted-binary-trie)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~223 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Maximum XOR with Upper-Bound Queries (`Medium` | Pattern: `Offline Sorted Binary Trie`)

> **See also:** Maximum XOR With an Element From Array

**Statement:**  
Given an array `nums` of non-negative integers and a list of queries `queries[i] = [x, m]`, return an array `ans` where `ans[i]` is the maximum value of `x ^ nums[j]` over all `nums[j] <= m`, or `-1` if no element in `nums` is $\le m$.

**Examples:**
- **Example 1:** `nums = [0, 1, 2, 3, 4]`, `queries = [[3, 1], [1, 3], [5, 6]]` -> `[3, 3, 7]`
- **Example 2:** `nums = [5, 2, 4, 6, 6, 3]`, `queries = [[12, 4], [8, 1], [6, 3]]` -> `[15, -1, 5]`

**Constraints:**
- $1 \le n, q \le 10^5$, $0 \le \text{nums}[i], x, m \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Filtering `nums[j] <= m` per query takes $O(n \cdot q)$ unless we process queries in increasing order of `m`.
2. **Data structure:** Sorted `nums`, query-index permutation sorted by `m`, and `BinaryTrie`.
3. **Algorithm sketch:** Sort `nums` ascending and query indices by `queries[i][1]` ascending. Advance a pointer `ptr` inserting `nums[ptr] <= m` into `BinaryTrie`, then answer `trie.maxXor(x)`.

</details>

**Approach:**  
Sorting both `nums` and the queries by their upper bound `m` makes the eligible subset monotonically grow. Each element of `nums` is inserted into the `BinaryTrie` at most once across all $Q$ queries, and `trie.maxXor(x)` returns `-1` automatically when `count[0] == 0`.

```java
// dsa/problems/tries/MaxXorWithLimit.java
import java.util.*;

public int[] maxXorWithLimit(int[] nums, int[][] queries) {
    Arrays.sort(nums);
    int q = queries.length;
    Integer[] order = new Integer[q];
    for (int i = 0; i < q; i++) order[i] = i;
    Arrays.sort(order, (a, b) -> Integer.compare(queries[a][1], queries[b][1]));

    BinaryTrie trie = new BinaryTrie(nums.length);
    int[] ans = new int[q];
    int ptr = 0;
    for (int qi : order) {
        int x = queries[qi][0];
        int m = queries[qi][1];
        while (ptr < nums.length && nums[ptr] <= m) {
            trie.insert(nums[ptr++]);
        }
        ans[qi] = trie.maxXor(x);
    }
    return ans;
}
```

**Dry Run:**  
`nums = [2, 3, 4, 5, 6, 6]`, sorted queries: `[8, 1]` -> `ptr=0`, `trie` empty -> `-1`; `[6, 3]` -> inserts `2, 3` -> `6^3=5`; `[12, 4]` -> inserts `4` -> `12^3=15`.

**Complexity:**
- **Time:** $O((n + q) \log n + (n + q) \log V)$.
- **Space:** $O(n \log V + q)$.

**Edge Cases Checklist:**
- [ ] Query `m < min(nums)` -> returns `-1`
- [ ] Duplicate values in `nums`
- [ ] Comparator uses `Integer.compare` (never `a - b`)

**Follow-Up Variations:**
- *Online queries (no offline sorting allowed):* Store `minVal` at each Trie node and only enter a child if `child.minVal <= m`.

**Also Solve:** [Problem 4: Count Pairs with XOR in Range `[low, high]`](#problem-4-count-pairs-with-xor-in-range-low-high-medium--pattern-binary-trie-bounded-count)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~202 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Count Pairs with XOR in Range `[low, high]` (`Medium` | Pattern: `Binary Trie Bounded Count`)

> **See also:** Count Pairs With XOR in a Range

**Statement:**  
Given an array `nums` of non-negative integers and two integers `low <= high`, return the number of pairs `(i, j)` with $0 \le i < j < n$ such that `low <= (nums[i] ^ nums[j]) <= high`.

**Examples:**
- **Example 1:** `nums = [1, 4, 2, 7]`, `low = 2`, `high = 6` -> `6` (*Explanation: `(1,4)=5, (1,2)=3, (1,7)=6, (4,2)=6, (4,7)=3, (2,7)=5`.*)
- **Example 2:** `nums = [9, 8, 4, 2, 1]`, `low = 5`, `high = 14` -> `8`

**Constraints:**
- $1 \le n \le 2 \times 10^4$, $1 \le \text{nums}[i] \le 2 \times 10^4$
- $1 \le \text{low} \le \text{high} \le 2 \times 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Range count `[low, high]` splits cleanly into `count(< high + 1) - count(< low)`.
2. **Data structure:** `BinaryTrie` with `count[node]` tracking subtree sizes.
3. **Algorithm sketch:** For each `v` in `nums`, query `countLessThan(v, high + 1) - countLessThan(v, low)` against previously inserted elements, then `insert(v)`.

</details>

**Approach:**  
In `countLessThan(x, limit)`, we compare `x ^ y` with `limit` bit by bit from MSB to LSB:
- If `limit` has bit `1`, choosing `yBit == xBit` makes `(x ^ y)` have bit `0 < 1`, so **every** element in `next[cur][xBit]` is strictly less than `limit`; add `count[next[cur][xBit]]` and continue along `xBit ^ 1` (the `==` branch).
- If `limit` has bit `0`, we **must** follow `xBit` so `(x ^ y)` also has bit `0`.

```java
// dsa/problems/tries/CountXorInRange.java
public int countXorInRange(int[] nums, int low, int high) {
    BinaryTrie trie = new BinaryTrie(nums.length);
    int ans = 0;
    for (int v : nums) {
        ans += trie.countLessThan(v, high + 1) - trie.countLessThan(v, low);
        trie.insert(v);
    }
    return ans;
}
```

**Dry Run:**  
On `[1, 4, 2, 7]`, `low=2, high=6`:  
- `v=1`: `0` pairs, insert `1`.  
- `v=4`: `1^4=5 in [2,6]` -> `+1`, insert `4`.  
- `v=2`: `2^1=3, 2^4=6` -> `+2`, insert `2`.  
- `v=7`: `7^1=6, 7^4=3, 7^2=5` -> `+3`, total `6`.

**Complexity:**
- **Time:** $O(n \log V)$.
- **Space:** $O(n \log V)$.

**Edge Cases Checklist:**
- [ ] `low == high` -> `countLessThan(v, low + 1) - countLessThan(v, low)`
- [ ] Duplicate values in `nums` (`v ^ v = 0`)
- [ ] `n == 1` -> `0` pairs

**Follow-Up Variations:**
- *Return `long` if $n \le 10^5$:* Total pairs can reach $\binom{10^5}{2} \approx 5 \times 10^9$, which overflows 32-bit `int`.

**Also Solve:** [Problem 5: Dynamic Maximum XOR with Insert/Remove](#problem-5-dynamic-maximum-xor-with-insertremove-hard--pattern-binary-trie-with-deletion)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~22 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Dynamic Maximum XOR with Insert/Remove (`Hard` | Pattern: `Binary Trie with Deletion`)

> **See also:** Maximum Strong Pair XOR II

**Statement:**  
Process a sequence of operations `ops[i] = [type, val]` on an initially empty multiset of non-negative integers:
- `type == 0` (`ADD`): insert one copy of `val`.
- `type == 1` (`REMOVE`): remove one copy of `val` (guaranteed to exist in the multiset).
- `type == 2` (`QUERY`): return the maximum `val ^ y` over all `y` currently in the multiset, or `-1` if the multiset is empty.

**Examples:**
- **Example 1:** `ops = [[0, 3], [0, 10], [2, 5], [1, 10], [2, 5]]` -> `[15, 6]` (*Explanation: First query `5 ^ 10 = 15`; after removing `10`, `5 ^ 3 = 6`.*)

**Constraints:**
- $1 \le \text{ops.length} \le 10^5$, $0 \le \text{val} \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Elements are both added and removed dynamically.
2. **Data structure:** `BinaryTrie` with `count[node]` per node.
3. **Algorithm sketch:** On `ADD`, increment `count` along the path. On `REMOVE`, decrement `count` along the path. On `maxXor`, only take `want = bit ^ 1` if `next[cur][want] != 0 && count[next[cur][want]] > 0`.

</details>

**Approach:**  
Because `BinaryTrie` already maintains `count[node]` at every node, deletion does not need to free array slots—decrementing `count` along the 31-bit path and checking `count[child] > 0` during `maxXor` ensures logically deleted branches are never traversed.

```java
// dsa/problems/tries/DynamicMaxXor.java
public int[] dynamicMaxXor(int[][] ops) {
    int adds = 0, queries = 0;
    for (int[] op : ops) {
        if (op[0] == 0) adds++;
        else if (op[0] == 2) queries++;
    }
    BinaryTrie trie = new BinaryTrie(Math.max(1, adds));
    int[] res = new int[queries];
    int qi = 0;
    for (int[] op : ops) {
        if (op[0] == 0) trie.insert(op[1]);
        else if (op[0] == 1) trie.remove(op[1]);
        else res[qi++] = trie.maxXor(op[1]);
    }
    return res;
}
```

**Dry Run:**  
Insert `3` and `10`: `maxXor(5)` takes `10` -> `15`.  
Remove `10`: `count` along `10`'s unique nodes drops to `0`.  
`maxXor(5)`: bit `3` wants `1` (`10`'s branch has `count == 0`), so it falls back to `0` (`3`'s branch) and returns `5 ^ 3 = 6`.

**Complexity:**
- **Time:** $O(Q \log V)$ across all $Q$ operations.
- **Space:** $O(A \log V)$ where $A$ is the number of `ADD` operations.

**Edge Cases Checklist:**
- [ ] Query when multiset is empty -> returns `-1`
- [ ] Duplicate insertions followed by single removal -> `count > 0` keeps remaining copies active
- [ ] `ADD` count is 0 -> `Math.max(1, adds)` prevents zero-capacity root access

**Follow-Up Variations:**
- *Sliding-window max XOR (`|x - y| <= k`):* Sort `nums`, maintain a two-pointer window `[l, r]`, `insert(nums[r])` and `remove(nums[l])` as the window slides.

**Also Solve:** [Problem 4: Count Pairs with XOR in Range `[low, high]`](#problem-4-count-pairs-with-xor-in-range-low-high-medium--pattern-binary-trie-bounded-count)

**Verified:** Unit tests (`1` sequence) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~61 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Traversing LSB to MSB (`0..30`) | Suboptimal XOR because higher bits are not prioritized | Always walk **MSB to LSB** (`30..0`) |
| Checking `next[cur][want] != 0` without `count > 0` | Walks into logically deleted nodes after `remove()` | Always check `next[cur][want] != 0 && count[next[cur][want]] > 0` |
| Querying `maxXor` on an empty Trie | Walks `cur = 0` repeatedly and returns `0` instead of `-1` | Guard with `if (count[0] == 0) return -1;` |
| Using `a - b` in query sorting comparator | Integer overflow when `m` spans negative/large values | Use `Integer.compare(queries[a][1], queries[b][1])` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does greedy MSB-to-LSB bit selection guarantee the global maximum XOR?</summary>

Because $2^b > \sum_{k=0}^{b-1} 2^k$. Winning bit $b$ adds $2^b$ to the XOR, which is strictly larger than the maximum possible gain from all lower bits combined ($2^b - 1$).

</details>

<details>
<summary>2. Why use a flat `int[cap][2]` pool instead of `Node` objects for Binary Trie?</summary>

Each `Node` object in Java carries a 12–16 byte header plus array overhead. For $10^5$ integers ($3.1 \times 10^6$ nodes), object allocation can exceed memory limits or trigger heavy GC pauses. A flat `int[][]` pool uses contiguous memory and zero GC after initialization.

</details>

<details>
<summary>3. How does `countLessThan(x, limit)` avoid double counting?</summary>

When `limit` has bit `1`, any `y` in `next[cur][xBit]` has `(x ^ y)` bit `0 < 1`, so its path strictly diverges below `limit` right here and is counted once; we then continue *only* down `xBit ^ 1` (the tie branch). Thus every matching `y` is counted in exactly one disjoint subtree.

</details>

## 10. Quick Revise Card
- **Recognise:** Max pairwise XOR, max subarray XOR, XOR range counting, dynamic XOR queries.
- **Core Template (~10 lines):**
```java
// dsa/templates/MaxXorSnippet.java
int maxXor(int x) {
    int cur = 0, ans = 0;
    for (int b = 30; b >= 0; b--) {
        int want = ((x >>> b) & 1) ^ 1;
        if (next[cur][want] != 0 && count[next[cur][want]] > 0) {
            ans |= (1 << b);
            cur = next[cur][want];
        } else {
            cur = next[cur][want ^ 1];
        }
    }
    return ans;
}
```
- **Complexity:** Time $O(N \log V)$ | Space $O(N \log V)$
- **Three Pitfalls:** (1) Walking LSB-to-MSB; (2) Ignoring `count > 0` after `remove`; (3) Querying empty Trie without guard.
- **60-Second Spoken Recap:** "A Binary XOR Trie stores 31-bit integers from MSB to LSB in a flat `int[cap][2]` pool. Because higher bits dominate all lower bits combined, greedy opposite-bit traversal finds the maximum XOR in $O(31)$ steps. Tracking `count` per node also supports $O(31)$ deletion and `< limit` range counting."
- **Flashcards:**
  - **Q1:** Which bit is checked first in an XOR Trie? **A1:** The most-significant bit (bit `30` for non-negative `int`).
  - **Q2:** How do you reduce Maximum Subarray XOR to Maximum Pairwise XOR? **A2:** Compute prefix XORs (`pref[0] = 0`) and find the max XOR pair among prefix XORs.
  - **Q3:** How do you answer offline `max(x ^ nums[j])` with `nums[j] <= m`? **A3:** Sort both `nums` and queries by `m` ascending, inserting `nums` lazily.
  - **Q4:** How do you count pairs with `low <= (a ^ b) <= high`? **A4:** `countLessThan(x, high + 1) - countLessThan(x, low)`.
  - **Q5:** How do you delete a number from a flat Binary Trie? **A5:** Decrement `count` along its 31-bit path and require `count[child] > 0` during traversal.

## 11. Further Reading
- [00 — Trie Implementation & Variations](./00-trie-implementation-and-variations.md)
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./01-word-search-and-prefix-problems.md) | [Module Index](./README.md) | [Next ->](./03-suffix-structures-overview.md)
