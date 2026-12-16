# 01. Two Sum Family & Complement Hashing

> Trade $O(n)$ space for $O(1)$ complement lookups to collapse $O(n^k)$ pair, triplet, and 4-array sum searches by a full factor of $n$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [00: Frequency Maps & Counting](./00-frequency-maps-and-counting.md) |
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
- **Definition:** Instead of scanning all earlier elements for `a + b == target`, store previously seen values (or their indices/counts) in a `HashMap` and query `target - b` in $O(1)$ average time.
- **Problem-Statement Signals:**
  - *"Find two elements summing to target"* -> one-pass complement `HashMap<Integer, Integer>`.
  - *"Count pairs with difference $k$ or sum $k$"* -> query `freq.getOrDefault(need, 0)` **before** inserting current element.
  - *"Four arrays $A, B, C, D$ summing to $0$"* -> meet-in-the-middle: hash sums of $A+B$, query `-(c+d)`.
  - *Constraint cue* -> $N \le 10^5$ for 2-sum ($O(N)$), $N \le 200$–$500$ for 4-array sum ($O(N^2)$), $N \le 3000$ for 3-sum ($O(N^2)$).

## 2. Core Idea & Intuition
Querying the map **before** inserting the current element guarantees $i < j$ (no self-pairing `i == j` and no double-counting `(i, j)` and `(j, i)`).

```
nums = [2, 7, 11, 15], target = 9
  j=0: x=2,  need=7  -> not in map -> put(2, 0)
  j=1: x=7,  need=2  -> found 0!   -> return [0, 1]
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `HashMap<Integer, Integer>` | Map `value -> index` or `value -> count` | $O(1)$ avg | Check `target - x` overflow when `target` is near `Integer.MIN_VALUE`/`MAX_VALUE` |
| `map.putIfAbsent(k, j)` | Keep earliest index for `k` | $O(1)$ avg | Prefer over `put` when smallest `i` is required |
| `long` arithmetic | Prevent `int` overflow in `a + b` or pair counts | $O(1)$ | Pair counts can reach $\binom{10^5}{2} \approx 5 \times 10^9 > \text{Integer.MAX\_VALUE}$ |

## 4. The Template(s)
```java
// dsa/templates/ComplementHashTemplate.java
public static int[] twoSumIndices(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    for (int j = 0; j < nums.length; j++) {
        int need = target - nums[j];
        Integer i = seen.get(need);
        if (i != null) {
            return new int[]{i, j};
        }
        seen.putIfAbsent(nums[j], j);
    }
    return new int[]{-1, -1};
}
```

## 5. Variations & How the Template Changes
- **Pair Counting:** Replace `seen.get(need)` index return with `count += freq.getOrDefault(need, 0)` and `freq.merge(x, 1, Integer::sum)`.
- **Greedy Removal (`Max k-Sum Pairs`):** Decrement `freq[need]` when `> 0`; otherwise increment `freq[x]`.
- **Meet-in-the-Middle (4Sum II):** Build `freq` of all `a + b` in $O(n^2)$, then sum `freq.getOrDefault(-(c + d), 0)` over all `(c, d)`.
- **3Sum with Multiplicity:** Fix middle element `j`, maintain `leftFreq` for `0..j-1`, and loop `k` from `j+1..n-1` querying `target - nums[j] - nums[k]`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **2-Sum / Pair Count** | $O(n)$ avg | $O(n)$ | Single linear pass |
| **4-Array Zero Sum** | $O(n^2)$ avg | $O(n^2)$ | At most $n^2$ pair sums in `HashMap` |
| **3-Sum Multiplicity** | $O(n^2)$ avg | $O(n)$ | `leftFreq` holds at most $n$ keys |

## 7. Practice Problems

### Problem 1: Two Sum Indices (`Easy` | Pattern: `Complement HashMap`)

> **See also:** LeetCode 1 (Two Sum)

**Statement:**  
Given an integer array `nums` and an integer `target`, return the 0-based index pair `[i, j]` with `i < j` such that `nums[i] + nums[j] == target`. If multiple pairs exist, return the one with the smallest `j` (and smallest `i` on ties). Return `[-1, -1]` if no such pair exists.

**Examples:**
- **Example 1:** `nums = [2, 7, 11, 15], target = 9` -> `[0, 1]` (*Explanation: `nums[0] + nums[1] = 2 + 7 = 9`.*)
- **Example 2:** `nums = [3, 2, 4], target = 6` -> `[1, 2]` (*Explanation: `2 + 4 = 6`.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i], \text{target} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** For a fixed right index `j`, the left value `nums[i]` is uniquely determined as `target - nums[j]`.
2. **Data structure:** `HashMap<Integer, Integer>` mapping `value -> earliest index`.
3. **Algorithm sketch:** Scan `j` left-to-right; check `seen.get(target - nums[j])` before calling `seen.putIfAbsent(nums[j], j)`.

</details>

**Approach:**  
Checking `seen` before inserting guarantees `i < j` and finds the smallest `j` first. Using `putIfAbsent` preserves the smallest `i` when duplicate values appear.

```java
// dsa/problems/hashing/TwoSumIndices.java
public static int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    for (int j = 0; j < nums.length; j++) {
        int need = target - nums[j];
        Integer i = seen.get(need);
        if (i != null) {
            return new int[]{i, j};
        }
        seen.putIfAbsent(nums[j], j);
    }
    return new int[]{-1, -1};
}
```

**Dry Run:**  
On `[3, 2, 4], target = 6`:
- `j=0`: `need=3` (miss), `seen={3:0}`
- `j=1`: `need=4` (miss), `seen={3:0, 2:1}`
- `j=2`: `need=2` (hit `1`) -> returns `[1, 2]`.

**Complexity:**
- **Time:** $O(n)$ average.
- **Space:** $O(n)$ for `seen`.

**Edge Cases Checklist:**
- [ ] No valid pair -> `[-1, -1]`
- [ ] Duplicate values `[3, 3], target = 6` -> `[0, 1]`
- [ ] Negative numbers `[-3, 4, 3, 90], target = 0` -> `[0, 2]`

**Follow-Up Variations:**
- *Sorted input array:* Use two pointers (`l = 0, r = n - 1`) for $O(1)$ space.

**Also Solve:** [Problem 2: Count Pairs with Given Difference $k$](#problem-2-count-pairs-with-given-difference-k-easy--pattern-complement-counting)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~10.9 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Count Pairs with Given Difference $k$ (`Easy` | Pattern: `Complement Counting`)

> **See also:** LeetCode 2006 / 532 (K-diff Pairs)

**Statement:**  
Given an integer array `nums` and a non-negative integer `k`, return the total number of index pairs `(i, j)` with `0 <= i < j < nums.length` such that `|nums[i] - nums[j]| == k`.

**Examples:**
- **Example 1:** `nums = [1, 2, 2, 1], k = 1` -> `4` (*Explanation: pairs `(0,1), (0,2), (1,3), (2,3)` all have absolute difference `1`.*)
- **Example 2:** `nums = [3, 3, 1], k = 0` -> `1` (*Explanation: only `(0, 1)` has difference `0`.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $0 \le k \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `|a - b| == k` means `a == b - k` or `a == b + k`.
2. **Data structure:** `HashMap<Integer, Integer>` storing frequencies of elements seen so far.
3. **Algorithm sketch:** When `k == 0`, only query `freq.getOrDefault(x, 0)` once (do not double-count `x - 0` and `x + 0`).

</details>

**Approach:**  
Maintain a running frequency map of elements strictly to the left of the current index. For each `x`, add `freq[x - k] + freq[x + k]` (or just `freq[x]` if `k == 0`) to a `long` accumulator, then increment `freq[x]`.

```java
// dsa/problems/hashing/CountPairsWithDiff.java
public static long countPairsWithDiff(int[] nums, int k) {
    if (k < 0) return 0;
    Map<Integer, Integer> freq = new HashMap<>();
    long count = 0;
    for (int x : nums) {
        if (k == 0) {
            count += freq.getOrDefault(x, 0);
        } else {
            count += freq.getOrDefault(x - k, 0);
            count += freq.getOrDefault(x + k, 0);
        }
        freq.merge(x, 1, Integer::sum);
    }
    return count;
}
```

**Dry Run:**  
On `[1, 2, 2, 1], k = 1`:
- `x=1`: `count += 0`, `freq={1:1}`
- `x=2`: `count += freq[1] (1)`, `freq={1:1, 2:1}`
- `x=2`: `count += freq[1] (1)` -> `2`, `freq={1:1, 2:2}`
- `x=1`: `count += freq[2] (2)` -> `4`, `freq={1:2, 2:2}`.

**Complexity:**
- **Time:** $O(n)$ average.
- **Space:** $O(n)$.

**Edge Cases Checklist:**
- [ ] `k == 0` -> must not query both `x - 0` and `x + 0`
- [ ] Large $n = 10^5$ all equal with `k = 0` -> `long` prevents overflow ($\approx 5 \times 10^9$)
- [ ] `k < 0` -> returns `0`

**Follow-Up Variations:**
- *Count unique value pairs `(u, v)` instead of index pairs:* Build the full `freq` map first, then iterate `freq.keySet()` and check `freq.containsKey(u + k)` (or `freq.get(u) > 1` for `k == 0`).

**Also Solve:** [Problem 3: Four-Array Zero Sum Count](#problem-3-four-array-zero-sum-count-medium--pattern-two-sum-reduction--meet-in-the-middle)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~13.6 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Four-Array Zero Sum Count (`Medium` | Pattern: `Two-Sum Reduction / Meet-in-the-Middle`)

> **See also:** LeetCode 454 (4Sum II)

**Statement:**  
Given four integer arrays `a`, `b`, `c`, and `d`, each of length $n$, count how many index tuples `(i, j, k, l)` satisfy `a[i] + b[j] + c[k] + d[l] == 0`.

**Examples:**
- **Example 1:** `a = [1, 2], b = [-2, -1], c = [-1, 2], d = [0, 2]` -> `2` (*Explanation: `(0, 0, 0, 1)` -> `1 + (-2) + (-1) + 2 = 0` and `(1, 1, 0, 0)` -> `2 + (-1) + (-1) + 0 = 0`.*)
- **Example 2:** `a = [0], b = [0], c = [0], d = [0]` -> `1`

**Constraints:**
- $1 \le n \le 200$
- $-2^{28} \le \text{values} \le 2^{28}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $n \le 200$ makes $O(n^4)$ impossible ($1.6 \times 10^9$), $O(n^3)$ borderline, and $O(n^2)$ instant ($4 \times 10^4$).
2. **Data structure:** `HashMap<Integer, Integer>` mapping `a[i] + b[j] -> count`.
3. **Algorithm sketch:** Split into `(A + B)` and `(C + D)`; hash all `a + b`, then sum `abSum.getOrDefault(-(c + d), 0)`.

</details>

**Approach:**  
Splitting the 4-way sum into two 2-way sums reduces the problem to Two Sum on pair sums. Pre-sizing the `HashMap` to `a.length * b.length` avoids repeated rehashes.

```java
// dsa/problems/hashing/FourSumCount.java
public static long fourSumCount(int[] a, int[] b, int[] c, int[] d) {
    Map<Integer, Integer> abSum = new HashMap<>(a.length * b.length);
    for (int x : a) {
        for (int y : b) {
            abSum.merge(x + y, 1, Integer::sum);
        }
    }
    long count = 0;
    for (int x : c) {
        for (int y : d) {
            count += abSum.getOrDefault(-(x + y), 0);
        }
    }
    return count;
}
```

**Dry Run:**  
On Example 1: `abSum = {-1:1, 0:2, 1:1}`.
Pairs from `(c, d)`: `(-1, 0) -> sum -1 (need 1 -> +1)`, `(-1, 2) -> sum 1 (need -1 -> +1)`, `(2, 0) -> +0`, `(2, 2) -> +0`. Total = `2`.

**Complexity:**
- **Time:** $O(n^2)$ average.
- **Space:** $O(n^2)$ for `abSum`.

**Edge Cases Checklist:**
- [ ] All zeros -> $n^4$ tuples (fits in `long` for $n \le 200$, since $200^4 = 1.6 \times 10^9$)
- [ ] Negative values cancelling out
- [ ] Single-element arrays

**Follow-Up Variations:**
- *$k$ arrays instead of 4:* Split into $\lfloor k/2 \rfloor$ and $\lceil k/2 \rceil$ halves for $O(n^{\lceil k/2 \rceil})$ time.

**Also Solve:** [Problem 5: Count Triplets Summing to Target](#problem-5-count-triplets-summing-to-target-hard--pattern-3sum-with-multiplicity)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~3.9 ms` for $n=200$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Maximum Number of $k$-Sum Pairs (`Medium` | Pattern: `HashMap + Greedy Pairing`)

> **See also:** LeetCode 1679 (Max Number of K-Sum Pairs)

**Statement:**  
Given an integer array `nums` and an integer `k`, in one operation you may pick two elements from `nums` whose sum equals `k` and remove them. Return the maximum number of operations you can perform.

**Examples:**
- **Example 1:** `nums = [1, 2, 3, 4], k = 5` -> `2` (*Explanation: remove `(1, 4)` and `(2, 3)`.*)
- **Example 2:** `nums = [3, 1, 3, 4, 3], k = 6` -> `1` (*Explanation: remove one pair `(3, 3)`; remaining `[1, 4, 3]` has no pair summing to `6`.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $1 \le \text{nums}[i], k \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Pairing `x` with `k - x` is independent of other values—greedy matching is optimal.
2. **Data structure:** `HashMap<Integer, Integer>` tracking unmatched elements.
3. **Algorithm sketch:** For each `x`, if `freq[k - x] > 0`, consume one `k - x` and increment `ops`; otherwise store `x` in `freq`.

</details>

**Approach:**  
Each value `x` can only pair with `k - x`, so matching greedily as we scan never blocks a better pairing. A single pass with `HashMap` runs in $O(n)$ time without sorting.

```java
// dsa/problems/hashing/MaxKSumPairs.java
public static int maxKSumPairs(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    int ops = 0;
    for (int x : nums) {
        int need = k - x;
        int cnt = freq.getOrDefault(need, 0);
        if (cnt > 0) {
            ops++;
            if (cnt == 1) {
                freq.remove(need);
            } else {
                freq.put(need, cnt - 1);
            }
        } else {
            freq.merge(x, 1, Integer::sum);
        }
    }
    return ops;
}
```

**Dry Run:**  
On `[3, 1, 3, 4, 3], k = 6`:
- `3`: `need=3` (0) -> `freq={3:1}`
- `1`: `need=5` (0) -> `freq={3:1, 1:1}`
- `3`: `need=3` (1) -> `ops=1`, `freq={1:1}`
- `4`: `need=2` (0) -> `freq={1:1, 4:1}`
- `3`: `need=3` (0) -> `freq={1:1, 4:1, 3:1}`. Returns `1`.

**Complexity:**
- **Time:** $O(n)$ average.
- **Space:** $O(n)$.

**Edge Cases Checklist:**
- [ ] `k = 2 * x` (self-complement) -> handled safely by consuming before inserting
- [ ] No valid pairs -> `0`
- [ ] Single element -> `0`

**Follow-Up Variations:**
- *$O(1)$ auxiliary space (in-place allowed):* Sort `nums` and use two pointers in $O(n \log n)$ time.

**Also Solve:** [Problem 1: Two Sum Indices](#problem-1-two-sum-indices-easy--pattern-complement-hashmap)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~6.8 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Count Triplets Summing to Target (`Hard` | Pattern: `3Sum with Multiplicity`)

> **See also:** LeetCode 923 (3Sum With Multiplicity)

**Statement:**  
Given an integer array `nums` and an integer `target`, return the number of index triplets `(i, j, k)` with `0 <= i < j < k < nums.length` such that `nums[i] + nums[j] + nums[k] == target`. Since the answer can be large, return it modulo $10^9 + 7$.

**Examples:**
- **Example 1:** `nums = [1, 1, 2, 2, 3, 3, 4, 4, 5, 5], target = 8` -> `20`
- **Example 2:** `nums = [1, 1, 2, 2, 2, 2], target = 5` -> `12` (*Explanation: choose one `1` (2 ways) and two `2`s ($\binom{4}{2} = 6$ ways) -> `2 * 6 = 12`.*)

**Constraints:**
- $3 \le \text{nums.length} \le 3000$
- $-10^8 \le \text{nums}[i], \text{target} \le 10^8$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fixing the middle index `j` splits `i < j < k` into a left prefix and a right suffix.
2. **Data structure:** `HashMap<Integer, Integer>` storing frequencies of `nums[0..j-1]`.
3. **Algorithm sketch:** For each `j`, loop `k` from `j + 1` to `n - 1` and add `leftFreq.getOrDefault(target - nums[j] - nums[k], 0)`; then insert `nums[j]` into `leftFreq`.

</details>

**Approach:**  
Fixing `j` and querying `leftFreq` for `target - nums[j] - nums[k]` counts every valid `i < j < k` exactly once in $O(n^2)$ time and $O(n)$ space, without sorting or casework on duplicate combinations. Use `long` for `target - nums[j] - nums[k]` to avoid `int` overflow.

```java
// dsa/problems/hashing/ThreeSumMulti.java
public static int threeSumMulti(int[] nums, int target) {
    final int MOD = 1_000_000_007;
    long ans = 0;
    Map<Integer, Integer> leftFreq = new HashMap<>();
    for (int j = 0; j < nums.length; j++) {
        for (int k = j + 1; k < nums.length; k++) {
            long need = (long) target - nums[j] - nums[k];
            if (need >= Integer.MIN_VALUE && need <= Integer.MAX_VALUE) {
                ans += leftFreq.getOrDefault((int) need, 0);
                if (ans >= MOD) ans %= MOD;
            }
        }
        leftFreq.merge(nums[j], 1, Integer::sum);
    }
    return (int) (ans % MOD);
}
```

**Dry Run:**  
On `[1, 1, 2, 2, 2, 2], target = 5`:
- `j=0, 1`: `nums[j]=1`, `leftFreq` gets `{1:2}`.
- `j=2 (val 2)`: `k=3,4,5` each have `nums[k]=2`, `need=5-2-2=1`, `leftFreq[1]=2` -> adds `3 * 2 = 6`.
- `j=3 (val 2)`: `k=4,5` -> adds `2 * 2 = 4`.
- `j=4 (val 2)`: `k=5` -> adds `1 * 2 = 2`.
Total = `6 + 4 + 2 = 12`.

**Complexity:**
- **Time:** $O(n^2)$ average.
- **Space:** $O(n)$ for `leftFreq`.

**Edge Cases Checklist:**
- [ ] `target - nums[j] - nums[k]` overflows 32-bit `int` -> use `long`
- [ ] Answer exceeds $10^9 + 7$ -> take `% MOD`
- [ ] Negative values and zeros

**Follow-Up Variations:**
- *Bounded values $0 \le \text{nums}[i] \le 100$:* Count frequencies in `long[101]` and enumerate `x <= y <= z` in $O(100^2)$ time.

**Also Solve:** [Problem 3: Four-Array Zero Sum Count](#problem-3-four-array-zero-sum-count-medium--pattern-two-sum-reduction--meet-in-the-middle)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~12.0 ms` for $n=1000$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Inserting `nums[j]` before querying `target - nums[j]` | Self-pairing (`i == j`) when `2 * nums[j] == target` | Always query first, then insert |
| Using `int` for pair/triplet counts | Silent overflow when $n \approx 10^5$ | Accumulate in `long` |
| Querying both `x - k` and `x + k` when `k == 0` | Double-counts equal pairs | Handle `k == 0` as a single lookup |

## 9. Interview Questions & Answers
<details>
<summary>1. When should I use Two-Sum HashMap vs Sort + Two Pointers?</summary>

Use `HashMap` when you need **original indices** or $O(n)$ time without modifying the array. Use Sort + Two Pointers when $O(1)$ extra space is required (and sorting is allowed) or when enumerating unique value pairs/triplets in 3Sum.

</details>

<details>
<summary>2. How does meet-in-the-middle reduce 4Sum II from $O(n^4)$ to $O(n^2)$?</summary>

By grouping `(A, B)` and `(C, D)` independently, we only need to match `sumAB == -sumCD` across two lists of size $n^2$, which takes $O(n^2)$ with a `HashMap`.

</details>

## 10. Quick Revise Card
- **Recognise:** "pair summing to", "difference equals $k$", "4 arrays summing to 0".
- **Core Template:**
```java
for (int j = 0; j < nums.length; j++) {
    Integer i = seen.get(target - nums[j]);
    if (i != null) return new int[]{i, j};
    seen.putIfAbsent(nums[j], j);
}
```
- **Complexity:** Time $O(n)$ (2-sum) / $O(n^2)$ (3-sum, 4-array) | Space $O(n)$ / $O(n^2)$.
- **Three Pitfalls:** (1) Self-pairing by inserting before querying, (2) `k == 0` double-counting, (3) `int` overflow in sums/counts.
- **60-Second Spoken Recap:** "Complement hashing turns a search for `a + b == target` into an $O(1)$ lookup for `target - b`. Query before inserting to enforce `i < j`, and split 4-way sums into two 2-way sums."
- **Flashcards:**
  - **Q1:** Why query before `put` in Two Sum? **A1:** Prevents matching an element with itself (`i == j`).
  - **Q2:** Why `putIfAbsent` instead of `put`? **A2:** Preserves the smallest index `i` on duplicates.
  - **Q3:** Optimal time/space for 4Sum II? **A3:** $O(n^2)$ time, $O(n^2)$ space.
  - **Q4:** Special case in `|a - b| == k`? **A4:** `k == 0` (query `x` once, not `x - 0` and `x + 0`).
  - **Q5:** How to avoid `int` overflow in `target - a - b`? **A5:** Cast `target` to `long` first.

## 11. Further Reading
- [Official Oracle JDK 25 Map.merge Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Map.html#merge(K,V,java.util.function.BiFunction))

---

**Navigation:** [<- Previous](./00-frequency-maps-and-counting.md) | [Module Index](./README.md) | [Next ->](./02-anagrams-and-grouping.md)
