# Counting Bits & Masks

> Count set bits in $O(n)$ via DP, compress 26-letter sets into `int` masks, compute bit-position contributions, and enumerate submasks cleanly.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [00: Bit Tricks & Java Bit Methods](./00-bit-tricks-and-java-bit-methods.md), [01: XOR Patterns & Single Number](./01-xor-patterns-and-single-number.md) |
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
- **Definition:** Popcount DP, bit-position independence, and compact 26-bit/5-bit character masks compress set membership and parity checks into single `int` operations.
- **Problem-Statement Signals:**
  - *"Lowercase English letters (`'a'`–`'z'`)"* + *"no shared letters / subset of letters"* -> 26-bit `int` mask (`mask |= 1 << (c - 'a')`).
  - *"Even/odd counts of $k$ characters in a substring"* -> $k$-bit prefix XOR parity mask + first-seen array of size $2^k$.
  - *"Sum of Hamming distances / XORs over all pairs"* -> process each of the 32 bits independently: `ones * (n - ones)`.
  - *"Words whose letters are a subset of a 7-letter puzzle"* -> submask enumeration `for (int sub = mask; sub > 0; sub = (sub - 1) & mask)`.

## 2. Core Idea & Intuition
1. **Popcount DP:** Shifting `i` right by 1 (`i >> 1`) drops its least significant bit, so:
   $$\text{popcount}(i) = \text{popcount}(i \gg 1) + (i \mathbin{\&} 1)$$
2. **26-Bit Alphabet Compression:** Since `'a'`–`'z'` has 26 letters and an `int` has 32 bits, any word's distinct letter set fits in one `int`:
   - Disjoint letters: `(maskA & maskB) == 0` in $O(1)$!
   - `word` is a subset of `puzzle`: `(wordMask & puzzleMask) == wordMask` in $O(1)$!

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `1 << (c - 'a')` | Maps `'a'..'z'` to bits `0..25` | $O(1)$ | Assumes lowercase ASCII; uppercase needs separate offset or `long` |
| `Integer.bitCount(mask)` | Counts distinct letters in a word mask | $O(1)$ | Do not confuse with `word.length()` |
| `sub = (sub - 1) & mask` | Iterates all non-empty submasks in descending order | $O(2^{\text{popcount}(\text{mask})})$ | Loop condition `sub > 0` skips `sub = 0`; handle `0` separately if needed |

## 4. The Template(s)
```java
// dsa/templates/BitMaskTemplates.java
public final class BitMaskTemplates {
    public static int wordMask(String s) {
        int mask = 0;
        for (int i = 0; i < s.length(); i++) {
            mask |= 1 << (s.charAt(i) - 'a');
        }
        return mask;
    }

    public static void iterateSubmasks(int mask) {
        for (int sub = mask; sub > 0; sub = (sub - 1) & mask) {
            // process non-empty submask 'sub'
        }
    }
}
```

## 5. Variations & How the Template Changes
- **Alternative Popcount DP:** `dp[i] = dp[i & (i - 1)] + 1` (clears lowest set bit instead of shifting right).
- **Prefix Parity Mask:** Toggle bit `b` with `mask ^= (1 << b)` and store the earliest index where each mask appeared in `int[1 << k]` initialized to `-2` (with `firstSeen[0] = -1`).

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Popcount DP `0..n`** | $O(n)$ | $O(n)$ | $O(1)$ per integer |
| **Bit-position pairwise sum** | $O(32n) = O(n)$ | $O(1)$ | Beats $O(n^2)$ pairwise loop |
| **Submask enumeration ($k$ bits)** | $O(2^k)$ | $O(1)$ | For 7-letter puzzles, $2^6 = 64$ iterations |

## 7. Practice Problems

### Problem 1: Popcount Array from `0` to `n` (`Easy` | Pattern: `DP Popcount Recurrence`)

> **See also:** LeetCode 338 (Counting Bits)

**Statement:**  
Given a non-negative integer `n`, return an integer array `ans` of length `n + 1` where `ans[i]` is the number of `1`-bits in the binary representation of `i`, computed in $O(n)$ time.

**Examples:**
- **Example 1:** `n = 5` -> `output = [0, 1, 1, 2, 1, 2]`
- **Example 2:** `n = 0` -> `output = [0]`

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `i` and `i >> 1` share all bits except `i`'s lowest bit.
2. **Data structure:** `int[] dp = new int[n + 1]`.
3. **Algorithm sketch:** `dp[i] = dp[i >> 1] + (i & 1)`.

</details>

**Approach:**  
Since `i >> 1 < i` for every `i >= 1`, `dp[i >> 1]` is already computed. Adding `(i & 1)` accounts for the shifted-out least significant bit in $O(1)$ per element.

```java
// dsa/problems/BitMath/CountBitsArray.java
public int[] countBits(int n) {
    int[] dp = new int[n + 1];
    for (int i = 1; i <= n; i++) {
        dp[i] = dp[i >> 1] + (i & 1);
    }
    return dp;
}
```

**Dry Run:**  
`n = 5`: `dp[0]=0`, `dp[1]=dp[0]+1=1`, `dp[2]=dp[1]+0=1`, `dp[3]=dp[1]+1=2`, `dp[4]=dp[2]+0=1`, `dp[5]=dp[2]+1=2`.

**Complexity:**
- **Time:** $O(n)$ — single linear pass.
- **Space:** $O(n)$ — output array.

**Edge Cases Checklist:**
- [x] `n = 0` returns `[0]`
- [x] `n = 100,000`

**Follow-Up Variations:**
- *Lowest-set-bit recurrence:* `dp[i] = dp[i & (i - 1)] + 1`.

**Also Solve:** [Note 00 P1: Minimum Bit Flips](./00-bit-tricks-and-java-bit-methods.md#problem-1-minimum-bit-flips-to-convert-number-easy--pattern-xor--popcount)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + $n = 10^5$ timing (`~1 ms` combined suite, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Maximum Product of Word Lengths Without Shared Letters (`Easy` | Pattern: `26-Bit Character Mask`)

> **See also:** LeetCode 318 (Maximum Product of Word Lengths)

**Statement:**  
Given an array of lowercase English strings `words`, return the maximum value of `words[i].length() * words[j].length()` across all pairs `(i, j)` with `i < j` that share **no** common characters. Return `0` if no such pair exists.

**Examples:**
- **Example 1:** `words = ["abcw", "baz", "foo", "bar", "xtfn", "abcdef"]` -> `output = 16` (*Explanation: `"abcw"` and `"xtfn"` share no letters; `4 * 4 = 16`.*)
- **Example 2:** `words = ["a", "aa", "aaa", "aaaa"]` -> `output = 0`

**Constraints:**
- $2 \le \text{words.length} \le 10^3$, $1 \le \text{words}[i].\text{length}() \le 10^3$, lowercase `'a'..'z'`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Alphabet size is 26, fitting inside a 32-bit `int`.
2. **Data structure:** `int[] masks` of length `n`.
3. **Algorithm sketch:** Precompute each word's 26-bit mask, then check `(masks[i] & masks[j]) == 0` in $O(1)$ per pair.

</details>

**Approach:**  
Precomputing a 26-bit mask per word reduces the character-intersection check from $O(L_i + L_j)$ to a single bitwise AND `(masks[i] & masks[j]) == 0`.

```java
// dsa/problems/BitMath/MaxProductWordLengths.java
public int maxProduct(String[] words) {
    int n = words.length;
    int[] masks = new int[n];
    int[] lens = new int[n];
    for (int i = 0; i < n; i++) {
        int mask = 0;
        String w = words[i];
        for (int j = 0; j < w.length(); j++) {
            mask |= 1 << (w.charAt(j) - 'a');
        }
        masks[i] = mask;
        lens[i] = w.length();
    }
    int best = 0;
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            if ((masks[i] & masks[j]) == 0) {
                best = Math.max(best, lens[i] * lens[j]);
            }
        }
    }
    return best;
}
```

**Dry Run:**  
`"abcw"` -> bits `{0,1,2,22}`, `"xtfn"` -> bits `{23,19,5,13}`. Their `&` is `0`, product `4 * 4 = 16`.

**Complexity:**
- **Time:** $O(\sum L_i + n^2)$ — $O(1)$ per pair check.
- **Space:** $O(n)$ — `masks` and `lens` arrays.

**Edge Cases Checklist:**
- [x] All words share at least one letter -> returns `0`
- [x] Duplicate letters within the same word (idempotent `|=`)

**Follow-Up Variations:**
- *Many duplicate masks:* Deduplicate by storing `Map<Integer, Integer>` mapping `mask -> maxLength`.

**Also Solve:** [Note 03 P5: Count Valid Words Matching Puzzle Masks](#problem-5-count-valid-words-matching-puzzle-masks-hard--pattern-submask-enumeration)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 3: Total Pairwise Hamming Distance (`Medium` | Pattern: `Bit-Position Contribution`)

> **See also:** LeetCode 477 (Total Hamming Distance)

**Statement:**  
Given an integer array `nums`, compute the sum of Hamming distances (number of differing bit positions) over all unordered pairs `(i, j)` with `0 <= i < j < nums.length`.

**Examples:**
- **Example 1:** `nums = [4, 14, 2]` -> `output = 6` (*Explanation: `H(4,14)=2`, `H(4,2)=2`, `H(14,2)=2`; sum = `6`.*)
- **Example 2:** `nums = [4, 14, 4]` -> `output = 4`

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$, $0 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Pairwise loops take $O(n^2)$—too slow for $n = 10^5$.
2. **Data structure:** Loop over the 32 bit positions instead of pairs.
3. **Algorithm sketch:** At bit `b`, if `ones` numbers have bit `b` set and `n - ones` have it clear, those contribute `ones * (n - ones)` differing pairs.

</details>

**Approach:**  
Each bit position contributes independently to the total Hamming distance. Counting `ones` at bit `b` gives `n - ones` zeros, and every `(1, 0)` pair contributes `1` to the sum, so bit `b` adds `ones * (n - ones)`.

```java
// dsa/problems/BitMath/TotalHammingDistance.java
public long totalHammingDistance(int[] nums) {
    long total = 0;
    long n = nums.length;
    for (int b = 0; b < 32; b++) {
        long ones = 0;
        for (int v : nums) {
            ones += (v >>> b) & 1;
        }
        total += ones * (n - ones);
    }
    return total;
}
```

**Dry Run:**  
`nums = [4 (0100), 14 (1110), 2 (0010)]`, `n = 3`:
- bit 0: `ones = 0` -> `0 * 3 = 0`
- bit 1: `ones = 2` -> `2 * 1 = 2`
- bit 2: `ones = 2` -> `2 * 1 = 2`
- bit 3: `ones = 1` -> `1 * 2 = 2`
- Total = `6`.

**Complexity:**
- **Time:** $O(32n) = O(n)$ — 32 passes over `nums`.
- **Space:** $O(1)$.

**Edge Cases Checklist:**
- [x] `n = 1` returns `0`
- [x] `long` return type prevents overflow when $n = 10^5$

**Follow-Up Variations:**
- *Total pairwise XOR sum:* Multiply `ones * (n - ones)` by `(1L << b)`!

**Also Solve:** [Note 01 P4: Unique Element Among Triples](./01-xor-patterns-and-single-number.md#problem-4-unique-element-among-triples-medium--pattern-bitwise-mod-3-counter)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + $n = 10^5$ timing (`~1 ms` combined suite, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Longest Substring with Even Counts of Target Vowels (`Medium` | Pattern: `Prefix Parity Bitmask`)

> **See also:** LeetCode 1371 (Find the Longest Substring Containing Vowels in Even Counts)

**Statement:**  
Given a lowercase string `s`, return the length of the longest contiguous substring in which each of the five vowels `'a'`, `'e'`, `'i'`, `'o'`, `'u'` appears an even number of times (zero counts as even).

**Examples:**
- **Example 1:** `s = "eleetminicoworoep"` -> `output = 13` (*Explanation: `"leetminicowor"` has `e:2, i:2, o:2, a:0, u:0`.*)
- **Example 2:** `s = "bcbcbc"` -> `output = 6` (*Explanation: all vowels appear `0` times.*)

**Constraints:**
- $1 \le s.\text{length}() \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Only even/odd parity matters for 5 characters -> $2^5 = 32$ states.
2. **Data structure:** `int[] firstSeen = new int[32]` initialized to `-2`, with `firstSeen[0] = -1`.
3. **Algorithm sketch:** Toggle the vowel's bit in `mask` as you scan; if `mask` was seen before at `firstSeen[mask]`, `i - firstSeen[mask]` is a valid substring.

</details>

**Approach:**  
A substring `s[l+1..i]` has even counts of all 5 vowels iff the prefix parity mask at `i` equals the prefix parity mask at `l`. Storing only the **earliest** index for each of the 32 possible masks maximizes `i - firstSeen[mask]`.

```java
// dsa/problems/BitMath/LongestEvenVowels.java
import java.util.Arrays;

public int longestEvenVowelsSubstring(String s) {
    int[] firstSeen = new int[32];
    Arrays.fill(firstSeen, -2);
    firstSeen[0] = -1;
    int mask = 0;
    int best = 0;
    for (int i = 0; i < s.length(); i++) {
        int bit = switch (s.charAt(i)) {
            case 'a' -> 0;
            case 'e' -> 1;
            case 'i' -> 2;
            case 'o' -> 3;
            case 'u' -> 4;
            default -> -1;
        };
        if (bit >= 0) {
            mask ^= (1 << bit);
        }
        if (firstSeen[mask] != -2) {
            best = Math.max(best, i - firstSeen[mask]);
        } else {
            firstSeen[mask] = i;
        }
    }
    return best;
}
```

**Dry Run:**  
`"bcbcbc"`: `mask` stays `0` at every index; `firstSeen[0] = -1`, so at `i = 5`, `best = 5 - (-1) = 6`.

**Complexity:**
- **Time:** $O(n)$ — single scan.
- **Space:** $O(1)$ — fixed 32-element array.

**Edge Cases Checklist:**
- [x] No vowels at all -> returns `s.length()`
- [x] Single vowel string (`"a"`) -> returns `0`

**Follow-Up Variations:**
- *Longest awesome substring (digits `0..9`, at most 1 odd count):* Use 10-bit mask (`1024` states) and also check `mask ^ (1 << d)` for `d = 0..9`.

**Also Solve:** [Note 01 P5: Count Subarrays with Given XOR Target](./01-xor-patterns-and-single-number.md#problem-5-count-subarrays-with-given-xor-target-hard--pattern-prefix-xor--subarray-counting)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + $n = 10^5$ timing (`~1 ms` combined suite, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Count Valid Words Matching Puzzle Masks (`Hard` | Pattern: `Submask Enumeration`)

> **See also:** LeetCode 1178 (Number of Valid Words for Each Puzzle)

**Statement:**  
Given an array `words` and an array `puzzles` where every `puzzles[i]` has 7 distinct lowercase letters, a word is **valid** for `puzzles[i]` if:
1. `word` contains the first letter `puzzles[i].charAt(0)`, and
2. every letter in `word` appears in `puzzles[i]`.

Return an array `ans` where `ans[i]` is the number of valid words for `puzzles[i]`.

**Examples:**
- **Example 1:** `words = ["aaaa","asas","able","ability","actt","actor","access"]`, `puzzles = ["aboveyz","abrodyz","abslute","absoryz","actresz","gaswxyz"]` -> `output = [1, 1, 3, 2, 4, 0]`

**Constraints:**
- $1 \le \text{words.length} \le 10^5$, $1 \le \text{puzzles.length} \le 10^4$, `puzzles[i].length() == 7`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Checking every word against every puzzle is $10^9$ ops. Instead, each puzzle has only 7 letters ($2^6 = 64$ subsets containing its mandatory first letter)!
2. **Data structure:** `HashMap<Integer, Integer>` mapping `wordMask -> count` (skipping words with $> 7$ distinct letters).
3. **Algorithm sketch:** Build `restMask` from `puzzles[i].substring(1)` and enumerate all submasks `sub` of `restMask`, looking up `sub | firstBit` in the map.

</details>

**Approach:**  
A word with more than 7 distinct letters can never fit inside a 7-letter puzzle. For all other words, compress them into 26-bit masks and count frequencies. For each puzzle, fix `firstBit` and enumerate all $2^6 = 64$ submasks of the remaining 6 letters (`sub = (sub - 1) & restMask`, plus `sub = 0`), summing `maskFreq.getOrDefault(sub | firstBit, 0)`.

```java
// dsa/problems/BitMath/ValidWordsForPuzzles.java
import java.util.HashMap;
import java.util.Map;

public int[] findNumOfValidWords(String[] words, String[] puzzles) {
    Map<Integer, Integer> maskFreq = new HashMap<>();
    for (String w : words) {
        int mask = 0;
        for (int i = 0; i < w.length(); i++) {
            mask |= 1 << (w.charAt(i) - 'a');
        }
        if (Integer.bitCount(mask) <= 7) {
            maskFreq.merge(mask, 1, Integer::sum);
        }
    }

    int[] ans = new int[puzzles.length];
    for (int i = 0; i < puzzles.length; i++) {
        String p = puzzles[i];
        int firstBit = 1 << (p.charAt(0) - 'a');
        int restMask = 0;
        for (int j = 1; j < p.length(); j++) {
            restMask |= 1 << (p.charAt(j) - 'a');
        }
        int count = maskFreq.getOrDefault(firstBit, 0);
        for (int sub = restMask; sub > 0; sub = (sub - 1) & restMask) {
            count += maskFreq.getOrDefault(sub | firstBit, 0);
        }
        ans[i] = count;
    }
    return ans;
}
```

**Dry Run:**  
Puzzle `"aboveyz"`: `firstBit` = `'a'`, `restMask` = bits of `"boveyz"`. Submask `0` checks `{ 'a' }` (`"aaaa"` -> `+1`). None of the other 63 submasks match words in the example, giving `1`.

**Complexity:**
- **Time:** $O(\sum |w| + 64 \cdot |\text{puzzles}|)$ — only 64 map lookups per puzzle!
- **Space:** $O(|\text{words}|)$ — `maskFreq` map.

**Edge Cases Checklist:**
- [x] Word with $> 7$ distinct letters is filtered out early
- [x] Word containing **only** `puzzles[i].charAt(0)` (`sub = 0`) is handled before the loop

**Follow-Up Variations:**
- *Trie alternative:* Insert sorted deduplicated character strings of each word into a Trie (avoids hashing, same $O(2^6)$ per puzzle).

**Also Solve:** [Note 03 P2: Maximum Product of Word Lengths](#problem-2-maximum-product-of-word-lengths-without-shared-letters-easy--pattern-26-bit-character-mask)

**Verified:** Unit tests (`1` complex multi-puzzle case) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Forgetting `sub = 0` in `for (int sub = mask; sub > 0; sub = (sub - 1) & mask)` | Misses the empty submask | Handle `0` before or after the loop |
| Initializing `firstSeen` array to `0` instead of `-2` | Confuses "unseen" with index `0` | Fill with `-2` and set `firstSeen[0] = -1` |
| Using `int` for `ones * (n - ones)` | Overflows when $n = 10^5$ ($5 \cdot 10^4 \times 5 \cdot 10^4 = 2.5 \cdot 10^9$) | Cast `ones` and `n` to `long` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does <code>sub = (sub - 1) &amp; mask</code> visit every submask of <code>mask</code> without duplicates?</summary>

Subtracting `1` from `sub` flips its lowest set bit to `0` and turns all bits below it to `1`. Masking with `& mask` clears any bits that weren't in `mask` to begin with, producing the exact next-smaller submask in binary order.

</details>
<details>
<summary>2. What is the total work of iterating submasks for all masks in <code>[0, 2^n)</code>?</summary>

Each of the $n$ elements can be in 3 states relative to `(mask, sub)`: not in `mask`, in `mask` but not `sub`, or in both. Thus $\sum_{\text{mask}} 2^{\text{popcount}(\text{mask})} = 3^n$.

</details>

## 10. Quick Revise Card
- **Recognise:** Alphabet masks, parity substrings, bit-position sums, submask loops.
- **Core Template (~10 lines):**
```java
// dsa/templates/CountingMasksQuick.java
int[] dp = new int[n + 1];
for (int i = 1; i <= n; i++) dp[i] = dp[i >> 1] + (i & 1);
for (int sub = mask; sub > 0; sub = (sub - 1) & mask) { /* submask */ }
```
- **Complexity:** Time $O(n)$ (popcount/Hamming) or $O(2^{\text{popcount}(\text{mask})})$ | Space $O(n)$ or $O(1)$
- **Three Pitfalls:** (1) `sub = 0` skipped by `sub > 0`; (2) `firstSeen` initialized to `0` instead of `-2`; (3) `int` overflow in `ones * (n - ones)`.
- **60-Second Spoken Recap:** "Popcount DP computes `0..n` in $O(n)$ via `dp[i >> 1] + (i & 1)`. Pairwise Hamming sums decompose by bit position into `ones * (n - ones)`. Lowercase alphabets fit in 26-bit `int` masks, and `sub = (sub - 1) & mask` enumerates all submasks cleanly."
- **Flashcards:**
  - **Q1:** Popcount DP recurrence? **A1:** `dp[i] = dp[i >> 1] + (i & 1)` (or `dp[i & (i - 1)] + 1`).
  - **Q2:** Condition for two words sharing no letters? **A2:** `(maskA & maskB) == 0`.
  - **Q3:** Bit `b` contribution to pairwise Hamming distance? **A3:** `ones * (n - ones)`.
  - **Q4:** Submask loop update? **A4:** `sub = (sub - 1) & mask`.
  - **Q5:** Size of `firstSeen` for 5 vowels? **A5:** `32` (`1 << 5`).

## 11. Further Reading
- [Oracle JDK 25 `Integer.bitCount` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#bitCount(int))

---

**Navigation:** [<- Previous](./02-subsets-with-bitmask.md) | [Module Index](./README.md) | [Next ->](./04-gcd-lcm-and-modular-arithmetic.md)
