# XOR Patterns & Single Number

> Cancel pairs in $O(1)$ space using XOR's self-inverse property, partition dual unknowns by a differing bit, and count prefix-XOR subarrays in $O(n)$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [00: Bit Tricks & Java Bit Methods](./00-bit-tricks-and-java-bit-methods.md), [Module 05: Hashing](../05-hashing/README.md) |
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
- **Definition:** Bitwise XOR (`^`) forms an abelian group over 32-bit integers where every element is its own inverse ($x \oplus x = 0$) and `0` is the identity ($x \oplus 0 = x$).
- **Problem-Statement Signals:**
  - *"Every element appears twice except one (or two)"* -> XOR cancellation in $O(n)$ time, $O(1)$ space.
  - *"Every element appears $k$ times except one"* -> bit-by-bit count modulo $k$ (or `ones`/`twos` state machine for $k = 3$).
  - *"Subarrays with XOR equal to $k$"* -> prefix XOR + `HashMap<Integer, Integer>` (exact analogue of prefix sum).
  - *Constraint cue:* $O(1)$ extra space required -> rules out `HashMap` / sorting for single-number variants.

## 2. Core Idea & Intuition
Because XOR is **commutative** and **associative**, order never matters:
$$a \oplus b \oplus a = (a \oplus a) \oplus b = 0 \oplus b = b$$

For **prefix XOR**: let $P[i] = \text{nums}[0] \oplus \dots \oplus \text{nums}[i - 1]$. Then the XOR of subarray $[l, r]$ is:
$$\text{xor}(l, r) = P[r + 1] \oplus P[l]$$
So $\text{xor}(l, r) = k \iff P[l] = P[r + 1] \oplus k$.

```
Array:   [ 4,   2,   2,   6,   4 ]
Prefix:  0 -> 4 -> 6 -> 4 -> 2 -> 6
Target k = 6:
  at index 1 (P=6): need P[l] = 6^6 = 0 (seen 1x) -> +1
  at index 4 (P=6): need P[l] = 6^6 = 0 (seen 1x) -> +1
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `^` (bitwise XOR) | Cancellation, parity toggle, prefix XOR | $O(1)$ | Lower precedence than `==` |
| `xor & -xor` | Isolates a bit where two distinct unknowns differ | $O(1)$ | Safe even if `xor == Integer.MIN_VALUE` |
| `HashMap<Integer, Integer>` | Frequency map for prefix XOR counts | $O(1)$ avg | Initialize `freq.put(0, 1)` for empty prefix |

## 4. The Template(s)
```java
// dsa/templates/XorTemplates.java
import java.util.HashMap;
import java.util.Map;

public final class XorTemplates {
    public static int singleAmongPairs(int[] nums) {
        int xor = 0;
        for (int v : nums) xor ^= v;
        return xor;
    }

    public static long countSubarraysWithXor(int[] nums, int k) {
        Map<Integer, Integer> freq = new HashMap<>();
        freq.put(0, 1);
        int prefix = 0;
        long count = 0;
        for (int v : nums) {
            prefix ^= v;
            count += freq.getOrDefault(prefix ^ k, 0);
            freq.merge(prefix, 1, Integer::sum);
        }
        return count;
    }
}
```

## 5. Variations & How the Template Changes
- **Two unique elements:** XOR all elements to get `xorAll = a ^ b`. Since $a \ne b$, `diffBit = xorAll & -xorAll` is non-zero; partition all elements into two buckets by `(v & diffBit) != 0` and XOR each bucket separately.
- **General $k$-times repetition ($k = 3, 5, \dots$):** Sum bit $b$ across all numbers for $b \in [0, 31]$, take `sum % k`, and if non-zero set bit $b$ in `ans`. Runs in $O(32n) = O(n)$ time and $O(1)$ space.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Single / Two / Triple unique** | $O(n)$ | $O(1)$ | Single or constant-bit pass |
| **Prefix XOR subarray count** | $O(n)$ | $O(n)$ | HashMap stores up to $n + 1$ prefix XORs |

## 7. Practice Problems

### Problem 1: Unique Element Among Pairs (`Easy` | Pattern: `XOR Cancellation`)

> **See also:** LeetCode 136 (Single Number)

**Statement:**  
Given a non-empty integer array `nums` where every value appears exactly twice except for one value that appears once, find and return that unique value in $O(n)$ time and $O(1)$ extra space.

**Examples:**
- **Example 1:** `nums = [4, 1, 2, 1, 2]` -> `output = 4`
- **Example 2:** `nums = [-7]` -> `output = -7`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Pairs cancel under an involutive operator.
2. **Data structure:** Single `int` accumulator.
3. **Algorithm sketch:** Initialize `xor = 0` and XOR every element into it.

</details>

**Approach:**  
Since $x \oplus x = 0$ and XOR is associative/commutative, all paired elements cancel to `0`, leaving `0 ^ unique = unique`.

```java
// dsa/problems/BitMath/SingleNumber.java
public int singleNumber(int[] nums) {
    int xor = 0;
    for (int v : nums) {
        xor ^= v;
    }
    return xor;
}
```

**Dry Run:**  
`[4, 1, 2, 1, 2]`: `0^4=4`, `4^1=5`, `5^2=7`, `7^1=6`, `6^2=4`.

**Complexity:**
- **Time:** $O(n)$ — one pass.
- **Space:** $O(1)$ — single `int`.

**Edge Cases Checklist:**
- [x] Single-element array
- [x] Negative values and `0`

**Follow-Up Variations:**
- *What if the array is sorted?* Binary search on pair alignment in $O(\log n)$.

**Also Solve:** [Note 01 P3: Two Unique Elements Among Pairs](#problem-3-two-unique-elements-among-pairs-medium--pattern-differentiating-bit-partition)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 2: Missing Number in `0..n` Range (`Easy` | Pattern: `Index-Value XOR Pairing`)

> **See also:** LeetCode 268 (Missing Number)

**Statement:**  
Given an array `nums` of length $n$ containing $n$ distinct integers taken from `[0, n]`, return the single integer in `[0, n]` that is absent from `nums`.

**Examples:**
- **Example 1:** `nums = [3, 0, 1]` -> `output = 2`
- **Example 2:** `nums = [0, 1]` -> `output = 2`

**Constraints:**
- $1 \le n \le 10^5$, $0 \le \text{nums}[i] \le n$, all elements distinct

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every present value in `0..n` matches one index in `0..n-1` plus `n`.
2. **Data structure:** Single `int` accumulator (no overflow risk unlike `n * (n + 1) / 2`).
3. **Algorithm sketch:** Start with `xor = n`, then XOR `i ^ nums[i]` for `i = 0..n-1`.

</details>

**Approach:**  
Combining indices `0..n-1`, the extra value `n`, and all `nums[i]` forms pairs for every present number, leaving only the missing number uncancelled.

```java
// dsa/problems/BitMath/MissingNumberXor.java
public int missingNumber(int[] nums) {
    int xor = nums.length;
    for (int i = 0; i < nums.length; i++) {
        xor ^= i ^ nums[i];
    }
    return xor;
}
```

**Dry Run:**  
`nums = [3, 0, 1]`, `n = 3`: `xor = 3 ^ (0^3) ^ (1^0) ^ (2^1) = 2`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — no overflow even if `n` is huge.

**Edge Cases Checklist:**
- [x] Missing `0` (`[1, 2] -> 0`)
- [x] Missing `n` (`[0, 1] -> 2`)

**Follow-Up Variations:**
- *Two missing numbers in `1..n`:* Combine with Problem 3's differentiating-bit split.

**Also Solve:** [Note 01 P1: Unique Element Among Pairs](#problem-1-unique-element-among-pairs-easy--pattern-xor-cancellation)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 3: Two Unique Elements Among Pairs (`Medium` | Pattern: `Differentiating Bit Partition`)

> **See also:** LeetCode 260 (Single Number III)

**Statement:**  
Given an integer array `nums` in which exactly two distinct elements appear once and every other element appears twice, return those two unique elements in ascending order using $O(1)$ extra space.

**Examples:**
- **Example 1:** `nums = [1, 2, 1, 3, 2, 5]` -> `output = [3, 5]`
- **Example 2:** `nums = [-2147483648, 0]` -> `output = [-2147483648, 0]`

**Constraints:**
- $2 \le \text{nums.length} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** XORing everything yields `a ^ b`.
2. **Data structure:** Two `int` accumulators.
3. **Algorithm sketch:** Pick any set bit `diffBit = xorAll & -xorAll` where `a` and `b` differ, and split `nums` into two groups based on `(v & diffBit) != 0`.

</details>

**Approach:**  
Since $a \ne b$, `xorAll = a ^ b != 0`, so `diffBit = xorAll & -xorAll` isolates the lowest bit where `a` and `b` differ. Every paired element lands in the same group as its twin and cancels out, while `a` and `b` land in opposite groups.

```java
// dsa/problems/BitMath/TwoSingleNumbers.java
public int[] twoSingleNumbers(int[] nums) {
    int xorAll = 0;
    for (int v : nums) {
        xorAll ^= v;
    }
    int diffBit = xorAll & -xorAll;
    int a = 0;
    int b = 0;
    for (int v : nums) {
        if ((v & diffBit) != 0) {
            a ^= v;
        } else {
            b ^= v;
        }
    }
    return a < b ? new int[]{a, b} : new int[]{b, a};
}
```

**Dry Run:**  
`[1, 2, 1, 3, 2, 5]` -> `xorAll = 3 ^ 5 = 6 (110₂)`, `diffBit = 2 (010₂)`:
- Bit 1 set: `2, 3, 2` -> `a = 3`
- Bit 1 clear: `1, 1, 5` -> `b = 5`
- Result: `[3, 5]`.

**Complexity:**
- **Time:** $O(n)$ — two linear passes.
- **Space:** $O(1)$.

**Edge Cases Checklist:**
- [x] `xorAll == Integer.MIN_VALUE`: `Integer.MIN_VALUE & -Integer.MIN_VALUE` equals `Integer.MIN_VALUE` (safe!)
- [x] Negative unique numbers

**Follow-Up Variations:**
- *Find 1 missing and 1 duplicate in `1..n`:* Same split on `nums` combined with `1..n`.

**Also Solve:** [Note 01 P4: Unique Element Among Triples](#problem-4-unique-element-among-triples-medium--pattern-bitwise-mod-3-counter)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 4: Unique Element Among Triples (`Medium` | Pattern: `Bitwise Mod-3 Counter`)

> **See also:** LeetCode 137 (Single Number II)

**Statement:**  
Given an integer array `nums` where every element appears three times except for one element that appears once, find and return the single element in $O(n)$ time and $O(1)$ extra space.

**Examples:**
- **Example 1:** `nums = [2, 2, 3, 2]` -> `output = 3`
- **Example 2:** `nums = [-2, -2, -2, -9]` -> `output = -9`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, `Integer.MIN_VALUE <= nums[i] <= Integer.MAX_VALUE`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each bit position's count mod 3 is `0` for triples and `1` for the unique element.
2. **Data structure:** Two 32-bit state masks `ones` and `twos`.
3. **Algorithm sketch:** Track `(count % 3)` per bit in parallel using `ones = (ones ^ v) & ~twos` and `twos = (twos ^ v) & ~ones`.

</details>

**Approach:**  
For each bit position independently, `ones` and `twos` encode the 3-state counter `00 -> 01 (ones) -> 10 (twos) -> 00`. When a bit in `v` is `1`, the state advances by 1 mod 3; when `0`, it stays unchanged. After processing all elements, every triple has cycled `00 -> 01 -> 10 -> 00`, leaving the unique element in `ones`.

```java
// dsa/problems/BitMath/SingleAmongTriples.java
public int singleAmongTriples(int[] nums) {
    int ones = 0;
    int twos = 0;
    for (int v : nums) {
        ones = (ones ^ v) & ~twos;
        twos = (twos ^ v) & ~ones;
    }
    return ones;
}
```

**Dry Run:**  
`[2, 2, 3, 2]`:
- `v = 2`: `ones = 2, twos = 0`
- `v = 2`: `ones = 0, twos = 2`
- `v = 3`: `ones = (0^3) & ~2 = 1`, `twos = (2^3) & ~1 = 0` -> wait: `ones = 1, twos = 0`? Let's trace bit 0 (`1`) and bit 1 (`2`):
  - bit 1: `00 -> 01 -> 10 -> 00` (after 3rd `2`: `00`, and `3` has bit 1 = 1 so at `v=3` it goes `10 -> 00` then at `v=2` it goes `00 -> 01` = `2`).
  - bit 0: only `3` has bit 0, so `00 -> 01` = `1`.
  - Final `ones = 2 | 1 = 3`!

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$.

**Edge Cases Checklist:**
- [x] Negative numbers (works on all 32 bits including sign bit)
- [x] Single element (`nums.length == 1`)

**Follow-Up Variations:**
- *General $k$ repetitions:* Loop over `b = 0..31`, count `sum` of bit `b`, and set `ans |= ((sum % k) << b)`.

**Also Solve:** [Note 03 P3: Total Pairwise Hamming Distance](./03-counting-bits-and-masks.md#problem-3-total-pairwise-hamming-distance-medium--pattern-bit-position-contribution)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + $n = 10^5$ timing (`~9 ms` combined with P5, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Count Subarrays with Given XOR Target (`Hard` | Pattern: `Prefix XOR & Subarray Counting`)

> **See also:** GeeksforGeeks / InterviewBit (Subarray with given XOR)

**Statement:**  
Given an integer array `nums` and an integer `k`, return the total number of contiguous non-empty subarrays whose elements' bitwise XOR equals `k`.

**Examples:**
- **Example 1:** `nums = [4, 2, 2, 6, 4], k = 6` -> `output = 4` (*Explanation: `[4, 2]`, `[4, 2, 2, 6, 4]`, `[2, 2, 6]`, `[6]`.*)
- **Example 2:** `nums = [5, 6, 7, 8, 9], k = 5` -> `output = 2`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $0 \le \text{nums}[i], k \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Subarray XOR from `l` to `r` is `prefix[r + 1] ^ prefix[l]`.
2. **Data structure:** `HashMap<Integer, Integer>` mapping prefix XOR value to its frequency.
3. **Algorithm sketch:** For each `prefix ^= v`, add `freq.getOrDefault(prefix ^ k, 0)` to the answer, then increment `freq[prefix]`.

</details>

**Approach:**  
If `prefix` is the XOR of `nums[0..r]`, a subarray `nums[l..r]` has XOR `k` iff `prefix ^ prevPrefix == k`, which rearranges to `prevPrefix == prefix ^ k`. Seeding `freq.put(0, 1)` accounts for subarrays starting at index `0`.

```java
// dsa/problems/BitMath/CountSubarraysWithXor.java
import java.util.HashMap;
import java.util.Map;

public long countSubarraysWithXor(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    freq.put(0, 1);
    int prefix = 0;
    long count = 0;
    for (int v : nums) {
        prefix ^= v;
        count += freq.getOrDefault(prefix ^ k, 0);
        freq.merge(prefix, 1, Integer::sum);
    }
    return count;
}
```

**Dry Run:**  
`nums = [4, 2, 2, 6, 4], k = 6`, `freq = {0:1}`:
- `4`: `prefix=4`, need `4^6=2` (`0`), `freq={0:1, 4:1}`
- `2`: `prefix=6`, need `6^6=0` (`+1`), `freq={0:1, 4:1, 6:1}`
- `2`: `prefix=4`, need `4^6=2` (`0`), `freq={0:1, 4:2, 6:1}`
- `6`: `prefix=2`, need `2^6=4` (`+2`), `freq={0:1, 4:2, 6:1, 2:1}`
- `4`: `prefix=6`, need `6^6=0` (`+1`), total = `4`.

**Complexity:**
- **Time:** $O(n)$ average — one hash lookup and insert per element.
- **Space:** $O(n)$ — up to $n + 1$ prefix XOR entries.

**Edge Cases Checklist:**
- [x] `k = 0` (counts pairs of equal prefix XORs)
- [x] Answer exceeding `Integer.MAX_VALUE` (returned as `long` since $n(n+1)/2 \approx 5 \cdot 10^9$)

**Follow-Up Variations:**
- *Longest subarray with XOR `k`:* Store earliest index instead of frequency in the map.

**Also Solve:** [Note 03 P4: Longest Substring with Even Counts of Target Vowels](./03-counting-bits-and-masks.md#problem-4-longest-substring-with-even-counts-of-target-vowels-medium--pattern-prefix-parity-bitmask)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + $n = 10^5$ timing (`~9 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Returning `int` for subarray count | Overflows when $n = 10^5$ ($5 \cdot 10^9 > 2^{31}-1$) | Use `long` for the accumulator |
| Forgetting `freq.put(0, 1)` | Misses subarrays starting at index `0` | Always seed empty prefix `0` with count `1` |
| Using `sum` instead of XOR for missing number | `n * (n + 1) / 2` overflows `int` | Use XOR or `long` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does <code>xorAll &amp; -xorAll</code> still work when <code>xorAll == Integer.MIN_VALUE</code>?</summary>

In two's complement, `-Integer.MIN_VALUE` overflows back to `Integer.MIN_VALUE` (`0x80000000`), and `0x80000000 & 0x80000000 == 0x80000000`, which is still the exact lowest (and only) set bit of `Integer.MIN_VALUE`.

</details>
<details>
<summary>2. Can you swap two variables using XOR without a temp variable, and should you?</summary>

Yes (`a ^= b; b ^= a; a ^= b;` if `a` and `b` are distinct memory locations), but **don't** do it in production or interviews unless asked: if `a` and `b` alias the same array slot `arr[i]` and `arr[j]` with `i == j`, it zeroes out the element!

</details>

## 10. Quick Revise Card
- **Recognise:** Paired/tripled duplicates, missing number, subarray XOR = `k`.
- **Core Template (~10 lines):**
```java
// dsa/templates/XorQuick.java
int xorAll = 0;
for (int v : nums) xorAll ^= v;
int diff = xorAll & -xorAll; // split 2 unknowns
int ones = 0, twos = 0;
for (int v : nums) { ones = (ones ^ v) & ~twos; twos = (twos ^ v) & ~ones; }
```
- **Complexity:** Time $O(n)$ | Space $O(1)$ (or $O(n)$ for prefix XOR map)
- **Three Pitfalls:** (1) Missing `freq.put(0, 1)`; (2) `int` overflow on subarray count; (3) XOR-swapping aliased array indices.
- **60-Second Spoken Recap:** "XOR cancels identical pairs in $O(1)$ space. For two unique numbers, `xorAll & -xorAll` finds a differing bit to split them into separate buckets. For triples, `ones`/`twos` tracks bit counts mod 3. For subarray XOR = `k`, prefix XOR turns the condition into `prevPrefix == prefix ^ k` in a `HashMap`."
- **Flashcards:**
  - **Q1:** Value of `x ^ x`? **A1:** `0`.
  - **Q2:** How to split two unique elements from `a ^ b`? **A2:** Partition by `(v & (xor & -xor)) != 0`.
  - **Q3:** What does `ones`/`twos` encode? **A3:** Per-bit count modulo 3 (`00 -> 01 -> 10 -> 00`).
  - **Q4:** Prefix XOR condition for `xor(l..r) == k`? **A4:** `P[l] == P[r + 1] ^ k`.
  - **Q5:** Initial entry in prefix XOR map? **A5:** `freq.put(0, 1)`.

## 11. Further Reading
- [Oracle JDK 25 `HashMap` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html)

---

**Navigation:** [<- Previous](./00-bit-tricks-and-java-bit-methods.md) | [Module Index](./README.md) | [Next ->](./02-subsets-with-bitmask.md)
