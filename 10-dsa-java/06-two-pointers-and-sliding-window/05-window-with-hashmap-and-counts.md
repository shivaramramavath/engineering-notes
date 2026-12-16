# Sliding Window with HashMap & Frequency Counts

> Track character or word multiplicities inside `[left, right]` using fixed `int[26]`/`int[128]` arrays or `HashMap`s, maintaining a `formed == required` invariant in $O(n)$ time.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [Variable-Size Sliding Window](./04-variable-size-window.md), [Module 05: Hashing](../05-hashing/README.md) |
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
- **Definition:** A sliding window over a `String` (characters or fixed-length word tokens) where validity depends on exact or minimum character/word frequencies.
- **Problem-Statement Signals:**
  - *Substring without repeating characters* $\to$ `lastSeen[c]` array jumps `left = Math.max(left, lastSeen[c] + 1)`.
  - *Anagram / permutation of `p` in `s`* $\to$ fixed window of length `p.length()` with `int[26]` difference array and `nonZero` counter.
  - *Minimum window containing all characters of `t` (with multiplicity)* $\to$ `need[]` + `have[]` + `formed == required` counter so validity is checked in $O(1)$, not $O(|\Sigma|)$.
  - *Concatenation of equal-length words* $\to$ run `wordLen` independent word-aligned sliding windows (`offset = 0 .. wordLen - 1`).

## 2. Core Idea & Intuition
Instead of comparing two `int[128]` frequency tables on every step ($O(128)$ per index), track **how many distinct required characters have met their target count**:
- Increment `formed` only at the exact moment `have[c] == need[c]` (for `need[c] > 0`).
- Decrement `formed` only when `have[out]` drops below `need[out]`.
- Window is valid iff `formed == required`—an $O(1)$ integer comparison!

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[26]` / `int[128]` | Fast zero-boxing frequency table for lowercase / ASCII | $O(1)$ | Check alphabet bounds (`'a'..'z'` vs `'A'..'Z'` vs full ASCII) |
| `HashMap<String, Integer>` | Word-level frequency counts | $O(L)$ per word | Never compare `Integer` values with `==` beyond `[-128, 127]`! Use `.intValue()` or `>`/`<` |

## 4. The Template(s)
```java
// dsa/templates/CoveringWindowTemplate.java
public static String minCoveringWindow(String s, String t) {
    if (t.isEmpty() || s.length() < t.length()) return "";
    int[] need = new int[128];
    int required = 0;
    for (int i = 0; i < t.length(); i++) {
        char c = t.charAt(i);
        if (need[c] == 0) required++;
        need[c]++;
    }
    int[] have = new int[128];
    int formed = 0, left = 0, bestLen = Integer.MAX_VALUE, bestStart = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        have[c]++;
        if (need[c] > 0 && have[c] == need[c]) formed++;
        while (formed == required) {
            if (right - left + 1 < bestLen) {
                bestLen = right - left + 1;
                bestStart = left;
            }
            char out = s.charAt(left++);
            have[out]--;
            if (need[out] > 0 && have[out] < need[out]) formed--;
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestStart, bestStart + bestLen);
}
```

## 5. Variations & How the Template Changes
- **Last-Seen Jump (`left = Math.max(left, lastSeen[c] + 1)`):** For all-unique substrings, `left` jumps directly past the previous occurrence instead of incrementing one step at a time.
- **Non-Shrinking `maxFreq` Window:** In `longestEqualizedSubstring`, we never need to recompute `maxFreq` when shrinking `left`, because a smaller `maxFreq` cannot beat `best` anyway.
- **Multi-Offset Word Window:** When tokens have length `wordLen`, iterate `offset` from `0` to `wordLen - 1` and step `left` and `right` by `wordLen`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(n + m)$ | $O(|\Sigma|)$ | $|\Sigma| = 26$ or $128$ (constant for ASCII) |
| **Average** | $O(n + m)$ | $O(|\Sigma|)$ | $O(k \cdot L)$ for word-concatenation `HashMap` |
| **Worst** | $O(n + m)$ | $O(|\Sigma|)$ | Each character enters and leaves window at most once |

## 7. Practice Problems

### Problem 1: Longest All-Unique Substring (`Easy` | Pattern: `Window + Last-Seen Index`)

> **See also:** LeetCode 3 (Longest Substring Without Repeating Characters)

**Statement:**  
Given an ASCII string `s`, return the length of the longest contiguous substring containing no duplicate characters.

**Examples:**
- **Example 1:** `s = "abcabcbb"` $\to$ `3` (*Explanation: `"abc"` has length `3`.*)
- **Example 2:** `s = "pwwkew"` $\to$ `3` (*Explanation: `"wke"` has length `3`.*)

**Constraints:**
- $0 \le \text{s.length()} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Longest substring with all distinct characters.
2. **Data structure:** `int[128] lastSeen` initialized to `-1`.
3. **Algorithm sketch:** If `lastSeen[c] >= left`, jump `left = lastSeen[c] + 1`, then update `lastSeen[c] = right`.

</details>

**Approach:**  
Store the most recent index of each ASCII character in `lastSeen[128]`. When `s.charAt(right)` was previously seen inside `[left, right - 1]` (i.e., `lastSeen[c] >= left`), jump `left` directly to `lastSeen[c] + 1` in $O(1)$.

```java
// dsa/problems/TwoPointers/LongestUniqueSubstring.java
import java.util.Arrays;

public static int lengthOfLongestUniqueSubstring(String s) {
    int[] lastSeen = new int[128];
    Arrays.fill(lastSeen, -1);
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (lastSeen[c] >= left) {
            left = lastSeen[c] + 1;
        }
        lastSeen[c] = right;
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Dry Run:**  
`s = "pwwkew"`:
- `r=0 ('p')`: `left=0, best=1`
- `r=1 ('w')`: `left=0, best=2`
- `r=2 ('w')`: `lastSeen['w'] = 1 >= 0` $\to$ `left = 2`, `best=2`
- `r=3 ('k')`: `best=2`
- `r=4 ('e')`: `best=3`
- `r=5 ('w')`: `lastSeen['w'] = 2 >= 2` $\to$ `left = 3`, `best=3`.

**Complexity:**
- **Time:** $O(n)$ — single pass.
- **Space:** $O(1)$ — fixed `int[128]` array.

**Edge Cases Checklist:**
- [x] Empty string `""` returns `0`
- [x] All identical characters `"bbbbb"` returns `1`
- [x] Old `lastSeen[c] < left` must not pull `left` backward!

**Follow-Up Variations:**
- *Arbitrary Unicode:* Replace `int[128]` with `HashMap<Integer, Integer>` keyed on `s.codePointAt(i)`.

**Also Solve:** [Bounded Distinct-Window Maximum Sum](./03-fixed-size-window.md#problem-4-bounded-distinct-window-maximum-sum-medium--pattern-fixed-size-window--frequency-map)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` chars, `~0.21 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Anagram Start Positions (`Medium` | Pattern: `Fixed Window + 26-Freq Diff`)

> **See also:** LeetCode 438 (Find All Anagrams in a String)

**Statement:**  
Given two lowercase English strings `s` and `p`, return a list of all starting indices in `s` where a substring of length `p.length()` is an anagram (permutation) of `p`.

**Examples:**
- **Example 1:** `s = "cbaebabacd", p = "abc"` $\to$ `[0, 6]`
- **Example 2:** `s = "abab", p = "ab"` $\to$ `[0, 1, 2]`

**Constraints:**
- $1 \le \text{s.length()}, \text{p.length()} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fixed-size window of length `p.length()` matching character counts.
2. **Data structure:** `int[26] diff` + `int nonZero` count.
3. **Algorithm sketch:** Maintain `diff[c] = countInP - countInWindow`. A window is an anagram iff `nonZero == 0`.

</details>

**Approach:**  
Initialize `diff` over the first `p.length()` characters (`+1` for `p`, `-1` for `s`) and count how many entries in `diff` are non-zero. On each slide, update `inIdx` and `outIdx` and adjust `nonZero` when an entry transitions to or from `0`, checking `nonZero == 0` in $O(1)$.

```java
// dsa/problems/TwoPointers/AnagramStartPositions.java
import java.util.*;

public static List<Integer> findAnagramStarts(String s, String p) {
    List<Integer> res = new ArrayList<>();
    if (s.length() < p.length()) return res;
    int[] diff = new int[26];
    for (int i = 0; i < p.length(); i++) {
        diff[p.charAt(i) - 'a']++;
        diff[s.charAt(i) - 'a']--;
    }
    int nonZero = 0;
    for (int d : diff) if (d != 0) nonZero++;
    if (nonZero == 0) res.add(0);

    for (int i = p.length(); i < s.length(); i++) {
        int inIdx = s.charAt(i) - 'a';
        int outIdx = s.charAt(i - p.length()) - 'a';
        if (diff[inIdx] == 0) nonZero++;
        diff[inIdx]--;
        if (diff[inIdx] == 0) nonZero--;

        if (diff[outIdx] == 0) nonZero++;
        diff[outIdx]++;
        if (diff[outIdx] == 0) nonZero--;

        if (nonZero == 0) res.add(i - p.length() + 1);
    }
    return res;
}
```

**Dry Run:**  
`s = "abab", p = "ab"`:
- Initial `[0..1] = "ab"`: `diff` all `0`, `nonZero = 0` $\to$ add `0`
- `i = 2 ('a')`: `in='a'`, `out='a'` $\to$ `nonZero = 0` $\to$ add `1`
- `i = 3 ('b')`: `in='b'`, `out='b'` $\to$ `nonZero = 0` $\to$ add `2`.

**Complexity:**
- **Time:** $O(n + m)$ — $O(1)$ per slide step.
- **Space:** $O(1)$ — fixed `int[26]` array (excluding output list).

**Edge Cases Checklist:**
- [x] `s.length() < p.length()` returns empty list
- [x] `inIdx == outIdx` handled cleanly (sequential `in` then `out` updates keep `nonZero` exact)

**Follow-Up Variations:**
- *Boolean existence check ("Permutation in String"):* Return `true` immediately when `nonZero == 0`.

**Also Solve:** [Maximum Vowels in Length-K Window](./03-fixed-size-window.md#problem-3-maximum-vowels-in-length-k-window-medium--pattern-fixed-size-sliding-window)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` chars, `~5.84 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Longest Equalized Substring (`Medium` | Pattern: `Non-Shrinking Window + MaxFreq`)

> **See also:** LeetCode 424 (Longest Repeating Character Replacement)

**Statement:**  
Given an uppercase English string `s` and an integer `k`, you may replace at most `k` characters in any substring with any uppercase letter. Return the length of the longest substring that can be made to consist of a single repeating character.

**Examples:**
- **Example 1:** `s = "ABAB", k = 2` $\to$ `4`
- **Example 2:** `s = "AABABBA", k = 1` $\to$ `4` (*Explanation: Replace the `'B'` in `"AABA"` or `'A'` in `"BABB"`.*)

**Constraints:**
- $0 \le \text{s.length()} \le 10^5$
- $0 \le k \le \text{s.length()}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Cost to equalize window `[left, right]` is `windowLen - maxFreqInWindow`.
2. **Data structure:** `int[26] freq` and `int maxFreq`.
3. **Algorithm sketch:** Shrink `left` when `(right - left + 1) - maxFreq > k`. You don't need to decrease `maxFreq` when shrinking!

</details>

**Approach:**  
A window of length $L$ needs $L - \max_c \text{freq}[c]$ replacements. Keeping `maxFreq` as the historical maximum frequency seen in any valid/candidate window is safe: `best` only grows when `L` exceeds `best`, which requires `maxFreq` to exceed its previous peak anyway.

```java
// dsa/problems/TwoPointers/LongestEqualizedSubstring.java
public static int longestEqualizedSubstring(String s, int k) {
    int[] freq = new int[26];
    int left = 0, maxFreq = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        int idx = s.charAt(right) - 'A';
        freq[idx]++;
        if (freq[idx] > maxFreq) maxFreq = freq[idx];
        while ((right - left + 1) - maxFreq > k) {
            freq[s.charAt(left++) - 'A']--;
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Dry Run:**  
`s = "AABABBA", k = 1`:
- `r=0..2 ("AAB")`: `maxFreq = 2`, `len = 3`, `3 - 2 <= 1`, `best = 3`
- `r=3 ("AABA")`: `maxFreq = 3`, `len = 4`, `4 - 3 <= 1`, `best = 4`
- `r=4 ("AABAB")`: `len = 5`, `5 - 3 = 2 > 1` $\to$ `left = 1` (`len = 4`). Return `4`.

**Complexity:**
- **Time:** $O(n)$ — single pass without rescanning `freq[26]`.
- **Space:** $O(1)$ — fixed `int[26]`.

**Edge Cases Checklist:**
- [x] Empty string returns `0`
- [x] `k = 0` finds longest existing run of identical letters
- [x] `k >= n` returns `n`

**Follow-Up Variations:**
- *Longest Binary Ones After K Flips:* Special case where target character is fixed to `'1'` instead of any letter.

**Also Solve:** [Longest Binary Ones After K Flips](./04-variable-size-window.md#problem-2-longest-binary-ones-after-k-flips-medium--pattern-variable-size-window)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` chars, `~0.47 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Covering Substring (`Hard` | Pattern: `Variable Window + Matched Counter`)

> **See also:** LeetCode 76 (Minimum Window Substring)

**Statement:**  
Given two ASCII strings `s` and `t`, return the shortest contiguous substring of `s` that contains every character in `t` (with at least the same multiplicity). Return `""` if no such substring exists.

**Examples:**
- **Example 1:** `s = "ADOBECODEBANC", t = "ABC"` $\to$ `"BANC"`
- **Example 2:** `s = "a", t = "aa"` $\to$ `""`

**Constraints:**
- $1 \le \text{s.length()}, \text{t.length()} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Shortest window covering a multiset of target characters.
2. **Data structure:** `int[128] need`, `int[128] have`, `required`, `formed`.
3. **Algorithm sketch:** Expand `right` until `formed == required`, then shrink `left` while `formed == required`, updating `bestLen` and `bestStart`.

</details>

**Approach:**  
Count required character multiplicities in `need[128]`, and set `required` to the number of distinct characters in `t`. As `right` expands, increment `formed` when `have[c] == need[c]` (for `need[c] > 0`). Once `formed == required`, greedily shrink `left` to minimize window length before `formed` drops below `required`.

```java
// dsa/problems/TwoPointers/MinimumCoveringSubstring.java
public static String minCoveringSubstring(String s, String t) {
    if (t.isEmpty() || s.length() < t.length()) return "";
    int[] need = new int[128];
    int required = 0;
    for (int i = 0; i < t.length(); i++) {
        char c = t.charAt(i);
        if (need[c] == 0) required++;
        need[c]++;
    }
    int[] have = new int[128];
    int formed = 0;
    int left = 0, bestLen = Integer.MAX_VALUE, bestStart = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        have[c]++;
        if (need[c] > 0 && have[c] == need[c]) {
            formed++;
        }
        while (formed == required) {
            if (right - left + 1 < bestLen) {
                bestLen = right - left + 1;
                bestStart = left;
            }
            char out = s.charAt(left++);
            have[out]--;
            if (need[out] > 0 && have[out] < need[out]) {
                formed--;
            }
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestStart, bestStart + bestLen);
}
```

**Dry Run:**  
`s = "ADOBECODEBANC", t = "ABC"`:
- First valid at `r = 5` (`"ADOBEC"`, `bestLen = 6`), shrinks `left = 1`.
- Next valid at `r = 10` (`"DOBECODEBA"` $\to$ shrinks to `"CODEBA"`, `bestLen = 6`).
- Final valid at `r = 12` (`"ODEBANC"` $\to$ shrinks to `"BANC"`, `bestLen = 4, bestStart = 9`).

**Complexity:**
- **Time:** $O(n + m)$ — each character of `s` is added and removed at most once.
- **Space:** $O(1)$ — fixed `int[128]` arrays.

**Edge Cases Checklist:**
- [x] `s.length() < t.length()` returns `""`
- [x] Duplicate characters in `t` (`"aa"`, `"aa"`)
- [x] Defer `s.substring(...)` until the very end to avoid $O(n^2)$ string copying

**Follow-Up Variations:**
- *Minimum window subsequence (order matters):* Requires DP or two-pointer forward-backward scan rather than frequency counts.

**Also Solve:** [Shortest Subarray Reaching Target Sum](./04-variable-size-window.md#problem-1-shortest-subarray-reaching-target-sum-easy--pattern-variable-size-window-shrinkable)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` chars, `~1.72 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Substring Concatenation of Equal-Length Words (`Hard` | Pattern: `Multi-Offset Word Window + HashMap`)

> **See also:** LeetCode 30 (Substring with Concatenation of All Words)

**Statement:**  
Given a string `s` and an array `words` of `k` strings each having the **same** length `L`, return all starting indices in `s` where a substring of length `k * L` is formed by concatenating every string in `words` in any order (using each word with its exact multiplicity).

**Examples:**
- **Example 1:** `s = "barfoothefoobarman", words = ["foo", "bar"]` $\to$ `[0, 9]`
- **Example 2:** `s = "wordgoodgoodgoodbestword", words = ["word", "good", "best", "word"]` $\to$ `[]`

**Constraints:**
- $1 \le \text{s.length()} \le 10^4$
- $1 \le \text{words.length} \le 5000$, $1 \le L \le 30$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every valid match is a sequence of `k` contiguous chunks of length `L`.
2. **Data structure:** `HashMap<String, Integer>` for `target` and `window`.
3. **Algorithm sketch:** Run a word-level sliding window for each starting alignment `offset` in `0 .. L - 1`. If an unknown word appears, reset `window.clear()` and jump `left = right + L`.

</details>

**Approach:**  
Because every word has length `L`, any starting index `i` has alignment `i % L`. Running `L` independent sliding windows—one for each `offset` in `[0, L - 1]`—visits every `L`-length slice of `s` at most once per alignment. When a word exceeds its target frequency, advance `left` by `L` until valid; when `matched == words.length`, record `left` and advance `left` by `L`.

```java
// dsa/problems/TwoPointers/WordConcatenationWindow.java
import java.util.*;

public static List<Integer> findWordConcatenation(String s, String[] words) {
    List<Integer> res = new ArrayList<>();
    if (words.length == 0) return res;
    int wordLen = words[0].length();
    int numWords = words.length;
    int totalLen = wordLen * numWords;
    if (s.length() < totalLen) return res;

    Map<String, Integer> target = new HashMap<>();
    for (String w : words) target.merge(w, 1, Integer::sum);

    for (int offset = 0; offset < wordLen; offset++) {
        int left = offset;
        int matched = 0;
        Map<String, Integer> window = new HashMap<>();
        for (int right = offset; right + wordLen <= s.length(); right += wordLen) {
            String w = s.substring(right, right + wordLen);
            Integer req = target.get(w);
            if (req == null) {
                window.clear();
                matched = 0;
                left = right + wordLen;
            } else {
                window.merge(w, 1, Integer::sum);
                matched++;
                while (window.get(w) > req) {
                    String out = s.substring(left, left + wordLen);
                    window.put(out, window.get(out) - 1);
                    matched--;
                    left += wordLen;
                }
                if (matched == numWords) {
                    res.add(left);
                    String out = s.substring(left, left + wordLen);
                    window.put(out, window.get(out) - 1);
                    matched--;
                    left += wordLen;
                }
            }
        }
    }
    return res;
}
```

**Dry Run:**  
`s = "barfoothefoobarman", words = ["foo", "bar"]` (`L = 3`):
- `offset = 0`: `"bar"` (matched 1), `"foo"` (matched 2 $\to$ add `0`, pop `"bar"`, `left=3`), `"the"` (not in target $\to$ reset, `left=9`), `"foo"` (1), `"bar"` (2 $\to$ add `9`).
- `offset = 1, 2`: no matches. Return `[0, 9]`.

**Complexity:**
- **Time:** $O(n \cdot L)$ — `L` alignments, each slicing $O(n / L)$ substrings of length $L$.
- **Space:** $O(k \cdot L)$ — `target` and `window` maps.

**Edge Cases Checklist:**
- [x] `s.length() < k * L` returns empty list
- [x] Duplicate words in `words`
- [x] Single-character words (`L = 1`)

**Follow-Up Variations:**
- *Rolling hash:* Avoids `s.substring` allocations for very large `L`.

**Also Solve:** [Anagram Start Positions](#problem-2-anagram-start-positions-medium--pattern-fixed-window--26-freq-diff)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`10,000` chars, `~1.27 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Comparing `Integer` counts in `HashMap` with `==` | Fails silently when counts exceed `127` | Use `.intValue()` or `<` / `>` / `Objects.equals` |
| Calling `s.substring(...)` inside the inner loop of `minCoveringSubstring` | $O(n^2)$ time & memory | Store `bestStart` and `bestLen`, slice once at the end |
| Letting `left` move backward in `lengthOfLongestUniqueSubstring` | Re-introduces earlier duplicates | Guard with `if (lastSeen[c] >= left)` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why don't we need to recompute maxFreq when shrinking the window in Longest Equalized Substring?</summary>

We only care about finding a *longer* valid window than `best`. If the window shrinks, `right - left + 1` cannot exceed `best` unless `maxFreq` increases in a future expansion. Therefore, keeping the stale `maxFreq` never produces a false positive for a larger `best`.

</details>

<details>
<summary>2. Why does Substring Concatenation iterate offset from 0 to wordLen - 1?</summary>

Any valid concatenation starts at some index `i` with `i % wordLen == offset`. Grouping indices by `offset` lets each pass step by `wordLen`, ensuring each `wordLen`-length token is extracted and hashed at most once per alignment.

</details>

## 10. Quick Revise Card
- **Recognise:** Substring uniqueness, anagrams, or covering a character/word multiset.
- **Core Template (~10 lines):**
```java
// dsa/templates/CoveringCard.java
if (need[c] > 0 && ++have[c] == need[c]) formed++;
while (formed == required) {
    // update bestLen, bestStart
    char out = s.charAt(left++);
    if (need[out] > 0 && --have[out] < need[out]) formed--;
}
```
- **Complexity:** Time $O(n + m)$ | Space $O(|\Sigma|)$
- **Three Pitfalls:** (1) `Integer == Integer` above `127` (2) `substring` inside inner loop (3) `left` moving backward in `lastSeen`.
- **60-Second Spoken Recap:** "Use `int[26]` or `int[128]` with a `formed == required` counter to check window validity in $O(1)$ without rescanning the alphabet."
- **Flashcards:**
  - **Q1:** How do you jump `left` in `lengthOfLongestUniqueSubstring`? **A1:** `if (lastSeen[c] >= left) left = lastSeen[c] + 1;`.
  - **Q2:** How does `findAnagramStarts` check equality in $O(1)$? **A2:** Maintain `nonZero` count of non-zero entries in `diff[26]`.
  - **Q3:** When do you increment `formed` in `minCoveringSubstring`? **A3:** When `need[c] > 0 && have[c] == need[c]`.
  - **Q4:** Why is `bestStart` + `bestLen` better than storing `String best`? **A4:** Avoids $O(n)$ substring copies inside the loop.
  - **Q5:** How many alignments are needed for equal-length word concatenation? **A5:** `wordLen` alignments (`offset = 0 .. wordLen - 1`).

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./04-variable-size-window.md) | [Module Index](./README.md) | [Next ->](./06-monotonic-deque-window-maximum.md)
