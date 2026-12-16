# Greedy on Strings & Arrays

> Build lexicographically optimal strings with monotonic stacks, partition by last occurrence, sort concatenations by exchange order, and interleave frequencies.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [Stacks & Queues](../10-stacks-and-queues/README.md), [Greedy Proofs & Exchange Argument](./00-greedy-proofs-and-exchange-argument.md) |
| **Estimated Time** | 50–60 min |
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
- **Definition:** String and array greedy patterns optimize lexicographical order, partition counts, or adjacency constraints using `lastIndex[]` arrays, `StringBuilder`-backed monotonic stacks, custom concatenation comparators, and even/odd index interleaving.
- **Problem-Statement Signals:**
  - *Lexicographically smallest/largest subsequence or after $k$ deletions* -> Monotonic stack (`StringBuilder`) popping larger preceding characters when safe.
  - *Split string so characters don't cross parts* -> `last[c]` array + running `end = max(end, last[s[i]])`.
  - *Concatenate numbers for largest/smallest string* -> Sort strings with `(b + a).compareTo(a + b)`.
  - *No two identical characters adjacent* -> Place most frequent character at even indices `0, 2, 4, ...`, then fill remaining even/odd slots.

## 2. Core Idea & Intuition
In **Monotonic Stack on Strings**, an earlier smaller character always beats a later larger character lexicographically:

```
s = "cbacdcbc"  (last: a=2, b=6, c=7, d=4)
  'c' -> stack "c"
  'b' -> 'b' < 'c' and last['c']=7 > 1 -> pop 'c', push 'b' -> "b"
  'a' -> 'a' < 'b' and last['b']=6 > 2 -> pop 'b', push 'a' -> "a"
  'c' -> push 'c' -> "ac"
  'd' -> push 'd' -> "acd"
  'c' -> already in stack -> skip
  'b' -> 'b' < 'd' but last['d']=4 < 6 (no more 'd' later!) -> cannot pop 'd', push 'b' -> "acdb"
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `StringBuilder` as a stack | `append()`, `charAt(len-1)`, `deleteCharAt(len-1)` | $O(1)$ amortized | Never concatenate `String` in loops (`+=`); always use `StringBuilder` |
| `int[26]` `last[]` / `freq[]` | $O(1)$ character lookup for lowercase `'a'..'z'` | $O(1)$ | Much faster and lighter than `HashMap<Character, Integer>` |
| `Arrays.sort(String[], Comparator)` | `(a, b) -> (b + a).compareTo(a + b)` | $O(N \log N \cdot L)$ | Watch out for all-zero arrays `["0", "0"]` -> return `"0"` |

## 4. The Template(s)
```java
// dsa/templates/MonotonicStringStackTemplate.java
public final class MonotonicStringStackTemplate {
    public static String smallestDistinctSubsequence(String s) {
        int[] last = new int[26];
        for (int i = 0; i < s.length(); i++) {
            last[s.charAt(i) - 'a'] = i;
        }
        boolean[] inStack = new boolean[26];
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            int idx = c - 'a';
            if (inStack[idx]) continue;
            while (sb.length() > 0) {
                char top = sb.charAt(sb.length() - 1);
                if (top > c && last[top - 'a'] > i) {
                    inStack[top - 'a'] = false;
                    sb.deleteCharAt(sb.length() - 1);
                } else {
                    break;
                }
            }
            sb.append(c);
            inStack[idx] = true;
        }
        return sb.toString();
    }
}
```

## 5. Variations & How the Template Changes
- **Fixed Deletion Budget (`Remove K Digits`):** Instead of checking `last[top] > i`, decrement a budget `rem--` on each pop; if `rem > 0` after the loop, trim `rem` characters from the tail (`sb.setLength(sb.length() - rem)`).
- **Disjoint Partitioning (`Partition Labels`):** No stack needed; just expand `end = Math.max(end, last[c])` and emit `end - start + 1` whenever `i == end`.
- **Frequency Interleaving (`Reorganize String`):** Check `maxF > (n + 1) / 2` first; if feasible, fill even indices `0, 2, 4...` with `maxChar`, then continue filling remaining characters wrapping to `1, 3, 5...`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N)$ | $O(1)$ / $O(N)$ | Partition, Remove K, Smallest Subsequence, Reorganize are all $O(N)$ |
| **Average** | $O(N)$ or $O(N \log N \cdot L)$ | $O(N)$ | Largest Number sorts $N$ strings of average length $L$ |
| **Worst** | $O(N \log N \cdot L)$ | $O(N \cdot L)$ | String concatenation comparator in Largest Number |

## 7. Practice Problems

### Problem 1: Partition String into Disjoint Character Segments (`Easy` | Pattern: `Greedy Last-Occurrence Partition`)

> **See also:** LeetCode 763 (Partition Labels)

**Statement:**  
Given a lowercase English string `s`, partition `s` into as many contiguous parts as possible so that each letter appears in at most one part. Return a list of the sizes of these parts in order.

**Examples:**
- **Example 1:** `s = "ababcbacadefegdehijhklij"` -> `output = [9, 7, 8]` (*Explanation: `"ababcbaca"`, `"defegde"`, `"hijhklij"`.*)
- **Example 2:** `s = "eccbbbbdec"` -> `output = [10]`

**Constraints:**
- $1 \le \text{s.length()} \le 10^5$
- `s` consists of lowercase letters `'a'..'z'`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every character inside the current segment forces the segment to extend at least to that character's last index in `s`.
2. **Data structure:** `int[26] last` storing the rightmost index of each letter.
3. **Algorithm sketch:** Scan `i` from `0` to `n - 1`, updating `end = max(end, last[s.charAt(i) - 'a'])`. When `i == end`, close the segment (`end - start + 1`) and set `start = i + 1`.

</details>

**Approach:**  
Precomputing `last[c]` tells us the minimum right boundary required by every character seen since `start`. The moment `i == end`, no character in `[start, end]` appears anywhere after `end`, so cutting immediately maximizes the number of parts.

```java
// dsa/problems/greedy/PartitionLabels.java
public static List<Integer> partitionLabels(String s) {
    int[] last = new int[26];
    for (int i = 0; i < s.length(); i++) {
        last[s.charAt(i) - 'a'] = i;
    }
    List<Integer> res = new ArrayList<>();
    int start = 0;
    int end = 0;
    for (int i = 0; i < s.length(); i++) {
        end = Math.max(end, last[s.charAt(i) - 'a']);
        if (i == end) {
            res.add(end - start + 1);
            start = i + 1;
        }
    }
    return res;
}
```

**Dry Run:**  
`s = "eccbbbbdec"`: `last['e']=8, last['c']=9, last['b']=6, last['d']=7`.  
At `i = 0 ('e')`: `end = 8`. At `i = 1 ('c')`: `end = 9`. `i` reaches `9 == end`, emits `[10]`.

**Complexity:**
- **Time:** $O(n)$ — two passes over `s`.
- **Space:** $O(1)$ — fixed `int[26]` array (excluding output list).

**Edge Cases Checklist:**
- [ ] All distinct characters -> `[1, 1, ..., 1]`
- [ ] Single character string -> `[1]`

**Follow-Up Variations:**
- *Merge intervals `[first[c], last[c]]`:* Equivalent to merging overlapping character-span intervals in $O(n)$.

**Also Solve:** [Maximum Non-Overlapping Intervals](./01-interval-scheduling-and-activity-selection.md#problem-1-maximum-non-overlapping-intervals-easy--pattern-earliest-end-time)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`<1 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Smallest Number After Removing K Digits (`Medium` | Pattern: `Monotonic Stack + Digit Removal`)

> **See also:** LeetCode 402 (Remove K Digits)

**Statement:**  
Given a non-negative integer represented as a digit string `num` and an integer `k`, remove exactly `k` digits from `num` so that the remaining digits form the smallest possible non-negative integer. Return the result as a string without leading zeros (or `"0"` if all digits are removed or all remaining digits are `'0'`).

**Examples:**
- **Example 1:** `num = "1432219", k = 3` -> `output = "1219"` (*Explanation: Remove `4, 3, 2`.*)
- **Example 2:** `num = "10200", k = 1` -> `output = "200"` (*Explanation: Remove `1`, then strip leading `0`.*)
- **Example 3:** `num = "10", k = 2` -> `output = "0"`

**Constraints:**
- $1 \le \text{num.length()} \le 10^5$
- $0 \le k \le \text{num.length()}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A smaller digit in a more significant position always beats a larger digit, regardless of what follows.
2. **Data structure:** `StringBuilder` used as an increasing monotonic stack.
3. **Algorithm sketch:** Pop larger trailing digits from `sb` while `rem > 0`. After scanning, trim any remaining `rem` digits from the right end, then strip leading `'0'`s.

</details>

**Approach:**  
Scanning left to right, whenever `c < sb.charAt(sb.length() - 1)` and `rem > 0`, deleting the previous larger digit strictly decreases the resulting number. If `num` is already non-decreasing, `rem` stays positive and we delete the largest digits at the right end.

```java
// dsa/problems/greedy/RemoveKDigits.java
public static String removeKDigits(String num, int k) {
    int n = num.length();
    if (k >= n) return "0";
    StringBuilder sb = new StringBuilder();
    int rem = k;
    for (int i = 0; i < n; i++) {
        char c = num.charAt(i);
        while (rem > 0 && sb.length() > 0 && sb.charAt(sb.length() - 1) > c) {
            sb.deleteCharAt(sb.length() - 1);
            rem--;
        }
        sb.append(c);
    }
    if (rem > 0) {
        sb.setLength(sb.length() - rem);
    }
    int idx = 0;
    while (idx < sb.length() && sb.charAt(idx) == '0') idx++;
    return idx == sb.length() ? "0" : sb.substring(idx);
}
```

**Dry Run:**  
`num = "1432219", k = 3`:  
- `'1'` -> `"1"`  
- `'4'` -> `"14"`  
- `'3'` -> pop `'4'` (`rem=2`), push `'3'` -> `"13"`  
- `'2'` -> pop `'3'` (`rem=1`), push `'2'` -> `"12"`  
- `'2'` -> push `'2'` -> `"122"`  
- `'1'` -> pop `'2'` (`rem=0`), push `'1'` -> `"121"`  
- `'9'` -> `"1219"`. Return `"1219"`.

**Complexity:**
- **Time:** $O(n)$ — each digit is pushed and popped at most once.
- **Space:** $O(n)$ — `StringBuilder` buffer.

**Edge Cases Checklist:**
- [ ] `k >= num.length()` returns `"0"`
- [ ] Leading zeros stripped (`"00200"` -> `"200"`, `"000"` -> `"0"`)
- [ ] Non-decreasing input like `"12345", k = 2` -> `"123"`

**Follow-Up Variations:**
- *Maximize the number after removing `k` digits:* Flip `>` to `<` in the `while` condition.

**Also Solve:** [Smallest Subsequence of Distinct Characters](#problem-3-smallest-subsequence-of-distinct-characters-medium--pattern-monotonic-stack--last-index--seen)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Smallest Subsequence of Distinct Characters (`Medium` | Pattern: `Monotonic Stack + Last Index + Seen`)

> **See also:** LeetCode 316 / 1081 (Remove Duplicate Letters)

**Statement:**  
Given a lowercase English string `s`, remove duplicate characters so that every distinct character in `s` appears exactly once, and the resulting string is the lexicographically smallest possible subsequence of `s`.

**Examples:**
- **Example 1:** `s = "bcabc"` -> `output = "abc"`
- **Example 2:** `s = "cbacdcbc"` -> `output = "acdb"`

**Constraints:**
- $1 \le \text{s.length()} \le 10^5$
- `s` consists of `'a'..'z'`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Only pop a larger character `top` from the stack if `top` still appears later in `s`.
2. **Data structure:** `int[26] last`, `boolean[26] inStack`, and `StringBuilder` stack.
3. **Algorithm sketch:** Skip `c` if `inStack[c]`. Otherwise pop `top` while `top > c && last[top] > i`, marking `inStack[top] = false`. Then push `c` and mark `inStack[c] = true`.

</details>

**Approach:**  
If `c` is already in our partial result, pushing a second copy and deleting the earlier one could only worsen or leave unchanged the prefix before `c` (because everything before `c` in `sb` is smaller than `c` or locked in place). If `c` is not yet in `sb`, popping larger `top` characters that appear again later (`last[top] > i`) strictly improves the lexicographical prefix while preserving completeness.

```java
// dsa/problems/greedy/SmallestDistinctSubsequence.java
public static String smallestSubsequence(String s) {
    int[] last = new int[26];
    for (int i = 0; i < s.length(); i++) {
        last[s.charAt(i) - 'a'] = i;
    }
    boolean[] inStack = new boolean[26];
    StringBuilder sb = new StringBuilder();
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        int idx = c - 'a';
        if (inStack[idx]) continue;
        while (sb.length() > 0) {
            char top = sb.charAt(sb.length() - 1);
            if (top > c && last[top - 'a'] > i) {
                inStack[top - 'a'] = false;
                sb.deleteCharAt(sb.length() - 1);
            } else {
                break;
            }
        }
        sb.append(c);
        inStack[idx] = true;
    }
    return sb.toString();
}
```

**Dry Run:**  
`s = "bcabc"`, `last = {a:2, b:3, c:4}`:  
- `'b'` -> `"b"`  
- `'c'` -> `"bc"`  
- `'a'` -> pop `'c'` (`4 > 2`), pop `'b'` (`3 > 2`), push `'a'` -> `"a"`  
- `'b'` -> `"ab"`  
- `'c'` -> `"abc"`.

**Complexity:**
- **Time:** $O(n)$ — each character is pushed and popped at most once.
- **Space:** $O(1)$ — `last[26]`, `inStack[26]`, and `sb` of length $\le 26$.

**Edge Cases Checklist:**
- [ ] All identical characters `"aaaa"` -> `"a"`
- [ ] Strictly decreasing string `"zyx"` -> `"zyx"` (none can be popped because `last[top] == i - 1 < i`)

**Follow-Up Variations:**
- *Each distinct character must appear at least `k` times (or exact frequency):* Replace `inStack` with `usedCount[c]` and `remCount[c]`.

**Also Solve:** [Smallest Number After Removing K Digits](#problem-2-smallest-number-after-removing-k-digits-medium--pattern-monotonic-stack--digit-removal)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Largest Number Formed by Concatenation (`Medium` | Pattern: `Custom String Exchange Sort`)

> **See also:** LeetCode 179 (Largest Number)

**Statement:**  
Given an array of non-negative integers `nums`, arrange them in an order such that their decimal concatenation forms the largest possible integer, and return it as a string.

**Examples:**
- **Example 1:** `nums = [10, 2]` -> `output = "210"`
- **Example 2:** `nums = [3, 30, 34, 5, 9]` -> `output = "9534330"`
- **Example 3:** `nums = [0, 0]` -> `output = "0"`

**Constraints:**
- $1 \le \text{nums.length} \le 10^4$
- $0 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Between two strings `a` and `b`, `a` should precede `b` if `a + b` is lexicographically larger than `b + a`.
2. **Data structure:** `String[]` sorted with `(a, b) -> (b + a).compareTo(a + b)`.
3. **Algorithm sketch:** Convert `nums` to `String[]`, sort with the concatenation comparator, handle leading `"0"` (`arr[0].equals("0")`), and join with `StringBuilder`.

</details>

**Approach:**  
By an exchange argument, placing `a` before `b` in any adjacent pair is better iff `a + b > b + a` (which defines a transitive total preorder on non-empty digit strings!). If the largest element after sorting is `"0"`, every element is `"0"`, so we return `"0"` instead of `"00...0"`.

```java
// dsa/problems/greedy/LargestConcatNumber.java
public static String largestNumber(int[] nums) {
    String[] arr = new String[nums.length];
    for (int i = 0; i < nums.length; i++) {
        arr[i] = String.valueOf(nums[i]);
    }
    Arrays.sort(arr, (a, b) -> (b + a).compareTo(a + b));
    if (arr.length == 0 || arr[0].equals("0")) return "0";
    StringBuilder sb = new StringBuilder();
    for (String s : arr) sb.append(s);
    return sb.toString();
}
```

**Dry Run:**  
`nums = [3, 30, 34]`:  
`"34" + "3" = "343" > "334"`, `"3" + "30" = "330" > "303"`.  
Sorted: `["34", "3", "30"]` -> `"34330"`.

**Complexity:**
- **Time:** $O(n \log n \cdot L)$ — $O(n \log n)$ comparisons, each comparing strings of length $\le 2L$ ($L \le 10$).
- **Space:** $O(n \cdot L)$ — `String[]` and `StringBuilder`.

**Edge Cases Checklist:**
- [ ] All zeros `[0, 0, 0]` returns `"0"`
- [ ] Prefix ties like `[3, 30]` and `[3, 34]` handled cleanly by `b + a` vs `a + b`

**Follow-Up Variations:**
- *Smallest number without leading zeros:* Sort ascending by `(a + b).compareTo(b + a)` and swap the first non-`"0"` string to index `0` if needed.

**Also Solve:** [Minimum Weighted Completion Time](./00-greedy-proofs-and-exchange-argument.md#problem-3-minimum-weighted-completion-time-medium--pattern-exchange-argument-ratio--product)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~18 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Reorganize String with No Adjacent Duplicates (`Hard` | Pattern: `Frequency Counting + Interleaving`)

> **See also:** LeetCode 767 (Reorganize String)

**Statement:**  
Given a lowercase English string `s`, rearrange its characters so that no two adjacent characters are identical. Return any valid rearrangement, or `""` if no such rearrangement exists.

**Examples:**
- **Example 1:** `s = "aab"` -> `output = "aba"`
- **Example 2:** `s = "aaab"` -> `output = ""`

**Constraints:**
- $1 \le \text{s.length()} \le 10^5$
- `s` consists of `'a'..'z'`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** By Pigeonhole Principle, if any character occurs more than `(n + 1) / 2` times, no valid arrangement exists.
2. **Data structure:** `int[26] freq` + `char[n] res`.
3. **Algorithm sketch:** Place the most frequent character at even indices `0, 2, 4, ...`. Then place all remaining characters into `res[idx]` (`idx += 2`), wrapping `idx = 1` once `idx >= n`.

</details>

**Approach:**  
A heap-based simulation takes $O(n \log 26)$, but even/odd interleaving solves it in pure $O(n)$ time with zero heap overhead. Placing `maxChar` at `0, 2, 4, ...` succeeds iff `maxF <= (n + 1) / 2`. Because every other character has `freq[c] <= maxF <= (n + 1) / 2`, filling the remaining even slots and then wrapping to odd slots `1, 3, 5, ...` guarantees that identical characters are spaced by at least `2` indices (never adjacent!).

```java
// dsa/problems/greedy/ReorganizeString.java
public static String reorganizeString(String s) {
    int n = s.length();
    int[] freq = new int[26];
    int maxF = 0;
    int maxChar = 0;
    for (int i = 0; i < n; i++) {
        int c = s.charAt(i) - 'a';
        if (++freq[c] > maxF) {
            maxF = freq[c];
            maxChar = c;
        }
    }
    if (maxF > (n + 1) / 2) return "";

    char[] res = new char[n];
    int idx = 0;
    while (freq[maxChar] > 0) {
        res[idx] = (char) ('a' + maxChar);
        idx += 2;
        freq[maxChar]--;
    }
    for (int c = 0; c < 26; c++) {
        while (freq[c] > 0) {
            if (idx >= n) idx = 1;
            res[idx] = (char) ('a' + c);
            idx += 2;
            freq[c]--;
        }
    }
    return new String(res);
}
```

**Dry Run:**  
`s = "aaabbc"` (`n = 6`, `(n+1)/2 = 3`): `maxChar = 'a'` (`3 <= 3`).  
- Place `'a'` at `0, 2, 4` -> `a _ a _ a _`. `idx = 6 >= 6`.  
- `'b'` (`freq=2`): `idx` wraps to `1` -> `res[1] = 'b'`, `res[3] = 'b'`.  
- `'c'` (`freq=1`): `res[5] = 'c'` -> `"ababac"`.

**Complexity:**
- **Time:** $O(n)$ — single count pass + single placement pass.
- **Space:** $O(n)$ — `char[n]` output array (auxiliary `freq[26]` is $O(1)$).

**Edge Cases Checklist:**
- [ ] `maxF > (n + 1) / 2` returns `""`
- [ ] Single character `"a"` returns `"a"`
- [ ] `maxChar` placed *before* all other characters so it never wraps from even to odd and touches itself

**Follow-Up Variations:**
- *Distance at least `d` between identical characters:* Use a max-heap + `ArrayDeque` cooldown queue of size `d - 1`.

**Also Solve:** [Task Scheduler with Cooldown](./03-huffman-and-priority-greedy.md#problem-3-task-scheduler-with-cooldown-medium--pattern-max-heap--cooldown-queue)

**Verified:** Unit tests (`2` cases) + randomized validator stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `String` concatenation (`res += c`) in loops | $O(N^2)$ time and GC churn | Always use `StringBuilder` |
| Forgetting to place `maxChar` first in `ReorganizeString` | Same character wraps from `n-2` (even) to `1` (odd) or `n-1` to `0` | Always place `maxChar` first starting at `idx = 0` |
| Returning `"00"` in `LargestNumber` | Fails all-zero test case `[0, 0]` | Check `if (arr[0].equals("0")) return "0";` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does `(b + a).compareTo(a + b)` define a valid total preorder in `LargestNumber`?</summary>

Comparing `a + b` vs `b + a` is equivalent to comparing the infinite repeating rational numbers $a / (10^{|a|} - 1)$ vs $b / (10^{|b|} - 1)$. Because real-number comparison is transitive, `(b + a).compareTo(a + b)` satisfies strict weak ordering and never violates TimSort's contract.

</details>

<details>
<summary>2. In `SmallestSubsequence`, why don't we pop `top` if `inStack[c]` is already true?</summary>

Because our stack maintains the invariant that `sb` is as lexicographically small as possible for the characters chosen so far. If `c` is already in `sb`, removing that earlier `c` would shift a larger character left into `c`'s position, making the prefix strictly larger.

</details>

## 10. Quick Revise Card
- **Recognise:** Lexicographical string minimization, character-span partitioning, concatenation ordering, or non-adjacent rearrangement.
- **Core Template (~10 lines):**
```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < num.length(); i++) {
    char c = num.charAt(i);
    while (rem > 0 && sb.length() > 0 && sb.charAt(sb.length() - 1) > c) {
        sb.deleteCharAt(sb.length() - 1);
        rem--;
    }
    sb.append(c);
}
```
- **Complexity:** Time $O(N)$ (or $O(N \log N \cdot L)$ for Largest Number) | Space $O(N)$
- **Three Pitfalls:** (1) `String` concatenation in loops (2) Missing `inStack` or `last[top] > i` guard (3) All-zero `"00"` output.
- **60-Second Spoken Recap:** "For lexicographical string problems, use `StringBuilder` as a monotonic stack and pop larger characters when budget or `last[top] > i` allows. For Partition Labels, track `end = max(end, last[c])` and cut at `i == end`. For Largest Number, sort by `(b + a).compareTo(a + b)`. For Reorganize String, verify `maxF <= (n + 1) / 2` and interleave starting with `maxChar` at even indices."
- **Flashcards:**
  - **Q1:** What condition allows popping `top` in `SmallestSubsequence`? **A1:** `top > c && last[top - 'a'] > i`.
  - **Q2:** What is the feasibility bound for `ReorganizeString`? **A2:** `maxFreq <= (n + 1) / 2`.
  - **Q3:** How do you avoid `"00"` in `LargestNumber`? **A3:** Check `if (arr[0].equals("0")) return "0";`.
  - **Q4:** What happens if `rem > 0` after the loop in `RemoveKDigits`? **A4:** Truncate `rem` digits from the end: `sb.setLength(sb.length() - rem)`.
  - **Q5:** When does `PartitionLabels` close a segment? **A5:** When `i == end` (where `end` is max `last[c]` seen so far).

## 11. Further Reading
- [Module 10: Stacks & Queues](../10-stacks-and-queues/README.md)

---

**Navigation:** [<- Previous](./03-huffman-and-priority-greedy.md) | [Module Index](./README.md) | [Next ->](./05-divide-and-conquer-patterns.md)
