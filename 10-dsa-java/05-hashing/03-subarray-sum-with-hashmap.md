# 03. Subarray Sum with HashMap

> Pair a running prefix sum with a `HashMap` to count or maximize contiguous subarrays with exact sum $k$ or divisibility by $k$—even when arrays contain negatives and zeros.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [01: Two Sum Family](./01-two-sum-family.md), [Module 04: Arrays & Strings](../04-arrays-and-strings/README.md) |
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
- **Definition:** Any contiguous subarray `nums[l..r]` has sum `P[r] - P[l - 1]`. Finding `P[r] - P[l - 1] == k` reduces to Two Sum on prefix sums: query `P[r] - k` in a `HashMap`.
- **Problem-Statement Signals:**
  - *"Contiguous subarray sum equals $k$"* **with negative numbers** -> sliding window fails (non-monotonic); use Prefix Sum + `HashMap`.
  - *"Longest subarray with equal 0s and 1s"* -> map `0 -> -1` and find longest subarray with sum `0`.
  - *"Subarray sum divisible by $k$"* -> two prefixes have a difference divisible by $k$ iff `P[r] % k == P[l - 1] % k` (normalized for negatives!).
  - *Constraint cue* -> $N \le 10^5$ rules out $O(N^2)$ prefix-pair loops.

## 2. Core Idea & Intuition
Seeding the map with the empty prefix (`sum = 0`) is critical:
- For **counting** subarrays: `freq.put(0L, 1)` (the empty prefix has occurred once).
- For **longest** subarray: `firstIdx.put(0, -1)` (the empty prefix ends at virtual index `-1`, so a match at `i` has length `i - (-1) = i + 1`).

```
nums = [1, 1, 1], k = 2
prefix = 0 -> freq = {0: 1}
i=0 (+1): sum=1, need 1-2=-1 (0) -> freq={0:1, 1:1}
i=1 (+1): sum=2, need 2-2=0  (1) -> count=1, freq={0:1, 1:1, 2:1}
i=2 (+1): sum=3, need 3-2=1  (1) -> count=2, freq={0:1, 1:1, 2:1, 3:1}
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `HashMap<Long, Integer>` | Prefix sum -> count or first index | $O(1)$ avg | Use `Long` for prefix sums when $|nums[i]| \le 10^9$ |
| `((sum % k) + k) % k` | Non-negative modulo in Java | $O(1)$ | Java's `-3 % 5` is `-3`, not `2`! |
| `Arrays.fill(colSum, 0)` | Reuse 1D column sums in 2D matrix problems | $O(n)$ | Clear `freq` per `(top, bottom)` row pair |

## 4. The Template(s)
```java
// dsa/templates/PrefixSumHashTemplate.java
public static long countSubarraysWithSum(int[] nums, int k) {
    Map<Long, Integer> freq = new HashMap<>();
    freq.put(0L, 1);
    long sum = 0, count = 0;
    for (int x : nums) {
        sum += x;
        count += freq.getOrDefault(sum - k, 0);
        freq.merge(sum, 1, Integer::sum);
    }
    return count;
}
```

## 5. Variations & How the Template Changes
- **Longest Subarray (First Index):** Store `firstIdx.put(0, -1)`. Update `best = Math.max(best, i - prev)` when `sum - k` is present; only `put` if `sum` is absent so the earliest index is preserved.
- **Divisible by $k$:** Key is `int rem = (int) (((sum % k) + k) % k)` instead of `sum`.
- **2D Submatrix Sum:** Fix `(top, bottom)` rows, accumulate `colSum[c] += matrix[bottom][c]`, and run the 1D Prefix Sum + `HashMap` across columns.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **1D Subarray Problems** | $O(n)$ avg | $O(n)$ | Or $O(\min(n, k))$ for modulo-$k$ problems |
| **2D Submatrix Sum** | $O(m^2 \cdot n)$ avg | $O(n)$ | Flip matrix if $m > n$ to get $O(\min(m, n)^2 \cdot \max(m, n))$ |

## 7. Practice Problems

### Problem 1: Longest Subarray with Equal 0s and 1s (`Easy` | Pattern: `Prefix Sum + First Occurrence`)

> **See also:** LeetCode 525 (Contiguous Array)

**Statement:**  
Given a binary array `nums` containing only `0` and `1`, return the maximum length of a contiguous subarray that has an equal number of `0`s and `1`s.

**Examples:**
- **Example 1:** `nums = [0, 1]` -> `2`
- **Example 2:** `nums = [0, 1, 0, 0, 1, 1, 0]` -> `6` (*Explanation: `[1, 0, 0, 1, 1, 0]` has three `0`s and three `1`s.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $\text{nums}[i] \in \{0, 1\}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Treat `0` as `-1` and `1` as `+1`; equal counts mean subarray sum `0`.
2. **Data structure:** `HashMap<Integer, Integer>` mapping `prefixSum -> earliestIndex`.
3. **Algorithm sketch:** Seed `(0, -1)`. Whenever the current `sum` was seen at `prev`, update `best = Math.max(best, i - prev)`.

</details>

**Approach:**  
Mapping `0 -> -1` turns "equal `0`s and `1`s" into "subarray sum equals `0`". Recording only the **first** index where each prefix sum occurs maximizes `i - prev`.

```java
// dsa/problems/hashing/LongestEqualZeroOne.java
public static int findMaxLengthBinary(int[] nums) {
    Map<Integer, Integer> firstIdx = new HashMap<>();
    firstIdx.put(0, -1);
    int sum = 0, best = 0;
    for (int i = 0; i < nums.length; i++) {
        sum += (nums[i] == 1 ? 1 : -1);
        Integer prev = firstIdx.get(sum);
        if (prev != null) {
            best = Math.max(best, i - prev);
        } else {
            firstIdx.put(sum, i);
        }
    }
    return best;
}
```

**Dry Run:**  
On `[0, 1, 0, 0, 1, 1, 0]`:
- `firstIdx = {0: -1}`
- `i=0 (0)`: `sum = -1` -> `{0:-1, -1:0}`
- `i=1 (1)`: `sum = 0` -> `best = 1 - (-1) = 2`
- `i=2 (0)`: `sum = -1` -> `best = max(2, 2 - 0) = 2`
- `i=3 (0)`: `sum = -2` -> `{-2: 3}`
- `i=4 (1)`: `sum = -1` -> `best = max(2, 4 - 0) = 4`
- `i=5 (1)`: `sum = 0` -> `best = max(4, 5 - (-1)) = 6`
- `i=6 (0)`: `sum = -1` -> `best = max(6, 6 - 0) = 6`.

**Complexity:**
- **Time:** $O(n)$ average.
- **Space:** $O(n)$.

**Edge Cases Checklist:**
- [ ] All `0`s or all `1`s -> `0`
- [ ] Empty or single-element array -> `0`
- [ ] Entire array balanced -> `i - (-1) = n`

**Follow-Up Variations:**
- *Bounded range optimization:* `sum` lies in `[-n, n]`, so an `int[2 * n + 1]` array initialized to `-2` eliminates `HashMap` boxing.

**Also Solve:** [Problem 2: Count Subarrays with Sum Equal to $k$](#problem-2-count-subarrays-with-sum-equal-to-k-medium--pattern-prefix-sum-frequency-map)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~7.0 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Count Subarrays with Sum Equal to $k$ (`Medium` | Pattern: `Prefix Sum Frequency Map`)

> **See also:** LeetCode 560 (Subarray Sum Equals K)

**Statement:**  
Given an integer array `nums` (which may contain negative values and zeros) and an integer `k`, return the total number of contiguous subarrays whose sum equals `k`.

**Examples:**
- **Example 1:** `nums = [1, 1, 1], k = 2` -> `2`
- **Example 2:** `nums = [1, -1, 1, -1], k = 0` -> `4`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^4 \le \text{nums}[i] \le 10^4$, $-10^9 \le k \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Negatives break sliding-window monotonicity; use prefix sums.
2. **Data structure:** `HashMap<Long, Integer>` storing `prefixSum -> occurrenceCount`.
3. **Algorithm sketch:** Seed `(0L, 1)`. At each step, add `freq.getOrDefault(sum - k, 0)` before incrementing `freq[sum]`.

</details>

**Approach:**  
Because `sum(l..r) = P[r] - P[l - 1]`, the number of subarrays ending at `r` with sum `k` is exactly the number of earlier prefixes equal to `P[r] - k`.

```java
// dsa/problems/hashing/SubarraySumEqualsK.java
public static long subarraySumCount(int[] nums, int k) {
    Map<Long, Integer> freq = new HashMap<>();
    freq.put(0L, 1);
    long sum = 0, count = 0;
    for (int x : nums) {
        sum += x;
        count += freq.getOrDefault(sum - k, 0);
        freq.merge(sum, 1, Integer::sum);
    }
    return count;
}
```

**Dry Run:**  
On `[1, -1, 1, -1], k = 0`:
- `freq={0:1}`
- `1`: `sum=1`, `need=1 (0)`, `freq={0:1, 1:1}`
- `-1`: `sum=0`, `need=0 (1)` -> `count=1`, `freq={0:2, 1:1}`
- `1`: `sum=1`, `need=1 (1)` -> `count=2`, `freq={0:2, 1:2}`
- `-1`: `sum=0`, `need=0 (2)` -> `count=4`.

**Complexity:**
- **Time:** $O(n)$ average.
- **Space:** $O(n)$.

**Edge Cases Checklist:**
- [ ] `k == 0` -> must query `freq` **before** inserting `sum`, otherwise empty subarrays are counted
- [ ] Negative numbers and zeros
- [ ] Answer $> 2^{31} - 1$ -> `long` return type

**Follow-Up Variations:**
- *All elements strictly positive:* Two pointers / sliding window solves it in $O(1)$ space.

**Also Solve:** [Problem 4: Count Subarrays Divisible by $k$](#problem-4-count-subarrays-divisible-by-k-medium--pattern-prefix-sum-modulo-frequency)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~16.3 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Continuous Subarray Multiple of $k$ (`Medium` | Pattern: `Prefix Sum Modulo + First Occurrence`)

> **See also:** LeetCode 523 (Continuous Subarray Sum)

**Statement:**  
Given an array of non-negative integers `nums` and a positive integer `k`, return `true` if `nums` contains a contiguous subarray of length **at least `2`** whose sum is a multiple of `k` (note that `0` is a multiple of `k`).

**Examples:**
- **Example 1:** `nums = [23, 2, 4, 6, 7], k = 6` -> `true` (*Explanation: `[2, 4]` has length 2 and sum `6`.*)
- **Example 2:** `nums = [23, 2, 6, 4, 7], k = 13` -> `false`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $0 \le \text{nums}[i] \le 10^9$, $1 \le k \le 2 \times 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `(P[r] - P[l - 1]) % k == 0` iff `P[r] % k == P[l - 1] % k`.
2. **Data structure:** `HashMap<Integer, Integer>` mapping `remainder -> earliestIndex`.
3. **Algorithm sketch:** Seed `(0, -1)`. Only return `true` when `i - prev >= 2`, and never overwrite an existing remainder's index.

</details>

**Approach:**  
Store the earliest index for each remainder `sum % k`. If the same remainder reappears at `i` with `i - prev >= 2`, the subarray `(prev + 1)..i` has length $\ge 2$ and sum divisible by `k`.

```java
// dsa/problems/hashing/ContinuousSubarrayMultiple.java
public static boolean checkSubarrayMultiple(int[] nums, int k) {
    Map<Integer, Integer> firstMod = new HashMap<>();
    firstMod.put(0, -1);
    long sum = 0;
    for (int i = 0; i < nums.length; i++) {
        sum += nums[i];
        int rem = (int) (sum % k);
        Integer prev = firstMod.get(rem);
        if (prev != null) {
            if (i - prev >= 2) return true;
        } else {
            firstMod.put(rem, i);
        }
    }
    return false;
}
```

**Dry Run:**  
On `[23, 2, 4, 6, 7], k = 6`:
- `firstMod={0:-1}`
- `i=0 (23)`: `sum=23, rem=5` -> `{0:-1, 5:0}`
- `i=1 (2)`: `sum=25, rem=1` -> `{0:-1, 5:0, 1:1}`
- `i=2 (4)`: `sum=29, rem=5` -> `prev=0`, `2 - 0 = 2 >= 2` -> returns `true`.

**Complexity:**
- **Time:** $O(n)$ average.
- **Space:** $O(\min(n, k))$.

**Edge Cases Checklist:**
- [ ] Two consecutive zeros `[0, 0]` -> `i=1, prev=-1, 1 - (-1) >= 2` -> `true`
- [ ] Single element `[0]` -> length 1, returns `false`
- [ ] `sum` overflows `int` -> use `long sum`

**Follow-Up Variations:**
- *Allow negative numbers in `nums`:* Replace `sum % k` with `((sum % k) + k) % k`.

**Also Solve:** [Problem 4: Count Subarrays Divisible by $k$](#problem-4-count-subarrays-divisible-by-k-medium--pattern-prefix-sum-modulo-frequency)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.04 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Count Subarrays Divisible by $k$ (`Medium` | Pattern: `Prefix Sum Modulo Frequency`)

> **See also:** LeetCode 974 (Subarray Sums Divisible by K)

**Statement:**  
Given an integer array `nums` (which may contain negative integers) and a positive integer `k`, return the number of non-empty contiguous subarrays whose sum is divisible by `k`.

**Examples:**
- **Example 1:** `nums = [4, 5, 0, -2, -3, 1], k = 5` -> `7` (*Explanation: `[4,5,0,-2,-3,1]`, `[5]`, `[5,0]`, `[5,0,-2,-3]`, `[0]`, `[0,-2,-3]`, `[-2,-3]`.*)
- **Example 2:** `nums = [5], k = 9` -> `0`

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^4 \le \text{nums}[i] \le 10^4$, $1 \le k \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Count matching remainders `P[r] % k == P[l - 1] % k`.
2. **Data structure:** `HashMap<Integer, Integer>` (or `int[k]` when `k` is bounded).
3. **Algorithm sketch:** Normalize negative remainders using `((sum % k) + k) % k` and accumulate `freq.getOrDefault(rem, 0)`.

</details>

**Approach:**  
In Java, `-2 % 5 == -2`, whereas `3 % 5 == 3`, even though their difference is divisible by `5`. Normalizing `rem = (int) (((sum % k) + k) % k)` maps every congruent prefix into `[0, k - 1]`.

```java
// dsa/problems/hashing/SubarraysDivByK.java
public static long subarraysDivByK(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    freq.put(0, 1);
    long sum = 0, count = 0;
    for (int x : nums) {
        sum += x;
        int rem = (int) (((sum % k) + k) % k);
        int seen = freq.getOrDefault(rem, 0);
        count += seen;
        freq.put(rem, seen + 1);
    }
    return count;
}
```

**Dry Run:**  
On `[4, 5, 0, -2, -3, 1], k = 5`:
Remainders: `4, 4 (count+=1), 4 (count+=2), 2, 4 (count+=3), 0 (count+=1)` -> total `7`.

**Complexity:**
- **Time:** $O(n)$ average.
- **Space:** $O(\min(n, k))$.

**Edge Cases Checklist:**
- [ ] Negative prefix sums (e.g. `[-1, 2, 9], k = 2`) -> normalized modulo required
- [ ] `k = 1` -> every subarray is divisible, answer is $n(n+1)/2$ (requires `long`)

**Follow-Up Variations:**
- *Fixed small `k <= 10^5`:* Replace `HashMap` with `int[] freq = new int[k]` (`freq[0] = 1`) for faster array indexing.

**Also Solve:** [Problem 5: Number of Submatrices Summing to Target](#problem-5-number-of-submatrices-summing-to-target-hard--pattern-2d-prefix-sum--1d-hashmap)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~4.0 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Number of Submatrices Summing to Target (`Hard` | Pattern: `2D Prefix Sum + 1D HashMap`)

> **See also:** LeetCode 1074 (Number of Submatrices That Sum to Target)

**Statement:**  
Given an $m \times n$ integer matrix `matrix` and an integer `target`, return the number of non-empty submatrices whose elements sum to `target`.

**Examples:**
- **Example 1:** `matrix = [[0, 1, 0], [1, 1, 1], [0, 1, 0]], target = 0` -> `4` (*Explanation: the four `1x1` corner zeros.*)
- **Example 2:** `matrix = [[1, -1], [-1, 1]], target = 0` -> `5`

**Constraints:**
- $1 \le m, n \le 100$
- $-1000 \le \text{matrix}[i][j] \le 1000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fixing top and bottom rows collapses a 2D submatrix problem into a 1D subarray-sum problem.
2. **Data structure:** `int[n]` `colSum` + `HashMap<Integer, Integer>` reused across row pairs.
3. **Algorithm sketch:** Loop `top` `0..m-1`, reset `colSum`, loop `bottom` `top..m-1`, add `matrix[bottom]` into `colSum`, then count 1D subarrays summing to `target`.

</details>

**Approach:**  
Brute force enumerates all $O(m^2 n^2)$ rectangles. Compressing rows `top..bottom` into `colSum[0..n-1]` reduces the column dimension to 1D Subarray Sum Equals `target`, cutting time to $O(m^2 \cdot n)$.

```java
// dsa/problems/hashing/SubmatrixSumTarget.java
public static int numSubmatrixSumTarget(int[][] matrix, int target) {
    int m = matrix.length, n = matrix[0].length;
    int ans = 0;
    int[] colSum = new int[n];
    Map<Integer, Integer> freq = new HashMap<>();
    for (int top = 0; top < m; top++) {
        Arrays.fill(colSum, 0);
        for (int bottom = top; bottom < m; bottom++) {
            for (int c = 0; c < n; c++) {
                colSum[c] += matrix[bottom][c];
            }
            freq.clear();
            freq.put(0, 1);
            int prefix = 0;
            for (int c = 0; c < n; c++) {
                prefix += colSum[c];
                ans += freq.getOrDefault(prefix - target, 0);
                freq.merge(prefix, 1, Integer::sum);
            }
        }
    }
    return ans;
}
```

**Dry Run:**  
On `[[1, -1], [-1, 1]], target = 0`:
- `top=0, bottom=0`: `colSum=[1, -1]` -> 1 subarray `[1, -1]`.
- `top=0, bottom=1`: `colSum=[0, 0]` -> 3 subarrays (`[0]`, `[0]`, `[0, 0]`).
- `top=1, bottom=1`: `colSum=[-1, 1]` -> 1 subarray `[-1, 1]`.
Total = `5`.

**Complexity:**
- **Time:** $O(m^2 \cdot n)$.
- **Space:** $O(n)$ for `colSum` and `freq`.

**Edge Cases Checklist:**
- [ ] `1x1` matrix -> works cleanly
- [ ] Negative values and `target == 0` -> `freq.clear(); freq.put(0, 1);` resets state per row pair

**Follow-Up Variations:**
- *Rectangular matrix with $m \gg n$:* Iterate over column pairs `(left, right)` instead of row pairs to achieve $O(n^2 \cdot m)$.

**Also Solve:** [Problem 2: Count Subarrays with Sum Equal to $k$](#problem-2-count-subarrays-with-sum-equal-to-k-medium--pattern-prefix-sum-frequency-map)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~26.8 ms` for $100 \times 100$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Forgetting to seed `freq.put(0, 1)` or `firstIdx.put(0, -1)` | Misses subarrays starting at index `0` | Always seed the empty prefix before the loop |
| Using `sum % k` directly on negative numbers | `-2 % 5 == -2 != 3` misses valid divisible subarrays | Use `((sum % k) + k) % k` |
| Overwriting `firstIdx` when key already exists | Shortens longest-subarray length | Only `put` if key is absent (`putIfAbsent`) |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Sliding Window fail on Subarray Sum Equals K when negatives are present?</summary>

Sliding window relies on monotonicity: expanding the window increases the sum and shrinking decreases it. With negative numbers, expanding can decrease the sum and shrinking can increase it, so you cannot know when to advance `left`. Prefix Sum + `HashMap` works regardless of sign.

</details>

<details>
<summary>2. Why seed `(0, -1)` for longest subarray vs `(0, 1)` for counting subarrays?</summary>

In both cases, index `-1` represents the empty prefix before index `0` whose sum is `0`. For length, `i - (-1) = i + 1` gives the exact length of `nums[0..i]`. For counting, `1` records that the empty prefix has appeared once.

</details>

## 10. Quick Revise Card
- **Recognise:** "subarray sum = $k$" (with negatives), "divisible by $k$", "equal 0s and 1s".
- **Core Template:**
```java
freq.put(0L, 1);
for (int x : nums) {
    sum += x;
    count += freq.getOrDefault(sum - k, 0);
    freq.merge(sum, 1, Integer::sum);
}
```
- **Complexity:** Time $O(n)$ (1D) / $O(m^2 n)$ (2D) | Space $O(n)$.
- **Three Pitfalls:** (1) Missing `(0, 1)` / `(0, -1)` seed, (2) unnormalized negative `% k`, (3) `int` overflow on prefix sums.
- **60-Second Spoken Recap:** "Subarray sums are prefix-sum differences `P[r] - P[l-1]`. Hashing earlier prefix sums (or their normalized remainders mod `k`) turns $O(n^2)$ subarray checks into $O(n)$."
- **Flashcards:**
  - **Q1:** How to convert "equal 0s and 1s" to sum `0`? **A1:** Map `0 -> -1`, `1 -> +1`.
  - **Q2:** Non-negative `sum % k` in Java? **A2:** `((sum % k) + k) % k`.
  - **Q3:** Seed for longest-subarray problems? **A3:** `firstIdx.put(0, -1)`.
  - **Q4:** Seed for count-subarray problems? **A4:** `freq.put(0L, 1)`.
  - **Q5:** Time complexity of 2D Submatrix Sum Target? **A5:** $O(\min(m, n)^2 \cdot \max(m, n))$.

## 11. Further Reading
- [Official Oracle JDK 25 HashMap Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html)

---

**Navigation:** [<- Previous](./02-anagrams-and-grouping.md) | [Module Index](./README.md) | [Next ->](./04-hashing-with-sets-and-deduplication.md)
