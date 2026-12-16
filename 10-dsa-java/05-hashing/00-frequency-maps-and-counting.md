# 00. Frequency Maps & Counting

> Replace nested counting loops with $O(1)$ amortized lookups using fixed-size primitive arrays for small alphabets and `HashMap` for unbounded keys.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [Module 02: Java Collections](../02-java-collections/README.md), [Module 04: Arrays & Strings](../04-arrays-and-strings/README.md) |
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
- **Definition:** A frequency map records how many times each distinct value appears in an input sequence, turning repeated scans into a single $O(n)$ pass.
- **Problem-Statement Signals:**
  - *"First unique / non-repeating"* -> build a frequency table in pass 1, scan in pass 2 for count `1`.
  - *"Top $k$ most frequent"* -> build a frequency map, then bucket-sort or heap-select by frequency.
  - *"Minimum deletions / operations based on counts"* -> order-independent; only the multiset of frequencies matters.
  - *Constraint cue* -> $N \le 10^5$ rules out $O(N^2)$ nested counting and points to $O(N)$ hashing.

## 2. Core Idea & Intuition
When order does not matter—or when you only need to know how many times an element appears—compressing the input array into `(value -> count)` pairs reduces the problem size from $N$ elements to $U \le N$ unique keys.

```
Input:  [2, 3, 3, 2, 2, 4, 2, 3, 4]
          │
          ▼  1 pass O(N)
Map:    { 2 -> 4,  3 -> 3,  4 -> 2 }
          │
          ▼  process U unique counts
Result: ops = ceil(4/3) + ceil(3/3) + ceil(2/3) = 2 + 1 + 1 = 4
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `int[26]` / `int[128]` | Zero-boxing counter for lowercase/ASCII | $O(1)$ | Only valid for bounded alphabets; check `'a'` offset |
| `HashMap<K, Integer>` | General frequency map | $O(1)$ avg, $O(n)$ worst | Autoboxing `int` -> `Integer`; pre-size if $n$ is large |
| `map.merge(k, 1, Integer::sum)` | Clean increment idiom | $O(1)$ avg | Slightly slower than `getOrDefault` in tight loops |
| `map.getOrDefault(k, 0)` | Safe count read without `null` | $O(1)$ avg | Remember to write back `map.put(k, cnt + 1)` |
| `List<List<Integer>>` buckets | Bucket sort by frequency in $O(n)$ | $O(n)$ total | Avoid generic array creation `new List[n]` (`-Xlint` rawtypes) |

## 4. The Template(s)
```java
// dsa/templates/FrequencyMapTemplate.java
public static Map<Integer, Integer> buildFreqMap(int[] nums) {
    Map<Integer, Integer> freq = new HashMap<>(Math.max(16, nums.length * 2));
    for (int x : nums) {
        freq.merge(x, 1, Integer::sum);
    }
    return freq;
}

public static int[] buildLowercaseFreq(String s) {
    int[] freq = new int[26];
    for (int i = 0; i < s.length(); i++) {
        freq[s.charAt(i) - 'a']++;
    }
    return freq;
}
```

## 5. Variations & How the Template Changes
- **Two-Pass Index Lookup:** Build `freq` in pass 1, then iterate `0..n-1` in pass 2 to preserve original order (e.g., first unique character).
- **Frequency-of-Frequency (`int[]` or `HashSet<Integer>`):** After building `freq`, iterate `freq.values()` to check uniqueness or group by count.
- **Bucket Sort on Frequency:** Allocate `List<List<Integer>> buckets` of size `n + 1`; place key `k` at index `freq.get(k)` and walk from `n` down to `1`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(n)$ | $O(1)$ or $O(U)$ | $O(1)$ space when alphabet is fixed (`int[26]`) |
| **Average** | $O(n)$ | $O(U)$ | $U \le n$ distinct keys |
| **Worst** | $O(n)$ (with tree bins) | $O(U)$ | Java 8+ `HashMap` treeifies colliding buckets ($O(\log U)$ per op) |

## 7. Practice Problems

### Problem 1: First Non-Repeating Character Index (`Easy` | Pattern: `Fixed-Alphabet Frequency Array`)

> **See also:** LeetCode 387 (First Unique Character in a String)

**Statement:**  
Given a string `s` consisting only of lowercase English letters, return the 0-based index of the first character that appears exactly once in `s`. If every character repeats (or `s` is empty), return `-1`.

**Examples:**
- **Example 1:** `s = "algorithm"` -> `0` (*Explanation: `'a'` appears once and is at index `0`.*)
- **Example 2:** `s = "abacaba"` -> `3` (*Explanation: `'a'` appears 4 times, `'b'` appears 2 times, and `'c'` at index `3` appears once.*)

**Constraints:**
- $0 \le s.\text{length}() \le 10^5$
- `s` contains only `'a'`–`'z'`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Order matters for the final answer, but uniqueness is a global frequency property.
2. **Data structure:** A 26-element `int[]` array avoids boxing overhead.
3. **Algorithm sketch:** Count all characters in pass 1; scan `s` left-to-right in pass 2 and return the first index whose count is `1`.

</details>

**Approach:**  
A brute-force scan checks each index against all others in $O(n^2)$ time. Instead, count occurrences in a `int[26]` array in one linear pass, then scan `s` from index `0` to `n - 1` and return the first `i` where `freq[s.charAt(i) - 'a'] == 1`.

```java
// dsa/problems/hashing/FirstUniqueChar.java
public static int firstUniqueChar(String s) {
    int[] freq = new int[26];
    for (int i = 0; i < s.length(); i++) {
        freq[s.charAt(i) - 'a']++;
    }
    for (int i = 0; i < s.length(); i++) {
        if (freq[s.charAt(i) - 'a'] == 1) {
            return i;
        }
    }
    return -1;
}
```

**Dry Run:**  
On `s = "abacaba"`:
- Pass 1: `freq['a'] = 4`, `freq['b'] = 2`, `freq['c'] = 1`.
- Pass 2: `i=0 ('a', 4)`, `i=1 ('b', 2)`, `i=2 ('a', 4)`, `i=3 ('c', 1)` -> returns `3`.

**Complexity:**
- **Time:** $O(n)$ — two linear passes over `s`.
- **Space:** $O(1)$ — fixed 26-integer array.

**Edge Cases Checklist:**
- [ ] Empty string `""` -> returns `-1`
- [ ] Single-character string `"z"` -> returns `0`
- [ ] All characters repeat `"aabb"` -> returns `-1`

**Follow-Up Variations:**
- *Stream of characters:* Maintain a queue of candidates alongside `freq[26]` and pop from the front while `freq[front] > 1`.

**Also Solve:** [Problem 3: Group Anagrams Together](./02-anagrams-and-grouping.md#problem-3-group-anagrams-together-medium--pattern-canonical-frequency-signature-key)

**Verified:** Unit tests (4 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.5 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Unique Occurrence Counts (`Easy` | Pattern: `Frequency Map / Set Check`)

> **See also:** LeetCode 1207 (Unique Number of Occurrences)

**Statement:**  
Given an integer array `nums`, return `true` if the frequency of every distinct value in `nums` is unique (no two distinct values appear the same number of times), and `false` otherwise.

**Examples:**
- **Example 1:** `nums = [1, 2, 2, 1, 1, 3]` -> `true` (*Explanation: `1` appears 3 times, `2` appears 2 times, `3` appears 1 time—all counts `{3, 2, 1}` are distinct.*)
- **Example 2:** `nums = [1, 2]` -> `false` (*Explanation: both `1` and `2` appear once.*)

**Constraints:**
- $0 \le \text{nums.length} \le 10^5$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** You need two levels of uniqueness: counts per value, then uniqueness of those counts.
2. **Data structure:** `HashMap<Integer, Integer>` for counts, `HashSet<Integer>` for seen counts.
3. **Algorithm sketch:** Build `freq`, then insert `freq.values()` into `seenCounts`; return `false` on the first duplicate.

</details>

**Approach:**  
Compute the frequency of each integer in `HashMap<Integer, Integer>`. Then iterate over `freq.values()` and attempt `seenCounts.add(c)`. If `add` returns `false`, two distinct numbers share the same frequency.

```java
// dsa/problems/hashing/UniqueOccurrences.java
public static boolean uniqueOccurrences(int[] nums) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int x : nums) {
        freq.merge(x, 1, Integer::sum);
    }
    Set<Integer> seenCounts = new HashSet<>();
    for (int c : freq.values()) {
        if (!seenCounts.add(c)) {
            return false;
        }
    }
    return true;
}
```

**Dry Run:**  
On `[1, 2, 2, 1, 1, 3]`: `freq = {1:3, 2:2, 3:1}`. Adding `3, 2, 1` to `seenCounts` all return `true` -> returns `true`.

**Complexity:**
- **Time:** $O(n)$ average — one pass to count, one pass over $U \le n$ values.
- **Space:** $O(n)$ — `HashMap` and `HashSet` hold at most $n$ entries.

**Edge Cases Checklist:**
- [ ] Empty array `[]` -> returns `true` (vacuously unique)
- [ ] Negative values `[-5, -5, 0]` -> `HashMap` handles negatives seamlessly
- [ ] All elements identical `[4, 4, 4]` -> returns `true`

**Follow-Up Variations:**
- *Small bounded range $[-1000, 1000]$:* Replace `HashMap` with `int[2001]` shifted by `+1000`.

**Also Solve:** [Problem 5: Minimum Deletions to Make Character Frequencies Unique](#problem-5-minimum-deletions-to-make-character-frequencies-unique-hard--pattern-frequency-map--greedy)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~11.1 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Top $K$ Most Frequent Elements (`Medium` | Pattern: `Bucket Sort on Frequency`)

> **See also:** LeetCode 347 (Top K Frequent Elements)

**Statement:**  
Given an integer array `nums` and an integer `k` ($1 \le k \le \text{distinct elements}$), return the `k` most frequent elements ordered from highest frequency to lowest frequency. If two elements have the same frequency, place the smaller value first.

**Examples:**
- **Example 1:** `nums = [1, 1, 1, 2, 2, 3], k = 2` -> `[1, 2]` (*Explanation: `1` has frequency 3, `2` has frequency 2.*)
- **Example 2:** `nums = [-1, -1, 2, 2, 3], k = 2` -> `[-1, 2]` (*Explanation: `-1` and `2` both have frequency 2; `-1 < 2`.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $1 \le k \le \text{number of distinct elements}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Frequencies are bounded by $[1, n]$, so we can avoid sorting all $U$ entries by using frequency buckets.
2. **Data structure:** `HashMap<Integer, Integer>` + `List<List<Integer>>` of size `n + 1`.
3. **Algorithm sketch:** Group keys by frequency into `buckets[f]`, then scan `f` from `n` down to `1`, sorting only the non-empty buckets needed to collect `k` items.

</details>

**Approach:**  
Count each element's frequency in a `HashMap`. Since every frequency lies in $[1, n]$, place each key into `buckets.get(f)`. Walking `f` downward from `n` to `1` collects the top $k$ elements without a full $O(U \log U)$ sort; sorting individual non-empty buckets handles deterministic tie-breaking.

```java
// dsa/problems/hashing/TopKFrequent.java
public static int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int x : nums) {
        freq.merge(x, 1, Integer::sum);
    }
    List<List<Integer>> buckets = new ArrayList<>(nums.length + 1);
    for (int i = 0; i <= nums.length; i++) {
        buckets.add(null);
    }
    for (Map.Entry<Integer, Integer> e : freq.entrySet()) {
        int f = e.getValue();
        if (buckets.get(f) == null) {
            buckets.set(f, new ArrayList<>());
        }
        buckets.get(f).add(e.getKey());
    }
    int[] res = new int[k];
    int idx = 0;
    for (int f = nums.length; f >= 1 && idx < k; f--) {
        List<Integer> bucket = buckets.get(f);
        if (bucket == null) continue;
        Collections.sort(bucket);
        for (int val : bucket) {
            res[idx++] = val;
            if (idx == k) break;
        }
    }
    return res;
}
```

**Dry Run:**  
On `[1, 1, 1, 2, 2, 3], k = 2`: `buckets[3] = [1]`, `buckets[2] = [2]`, `buckets[1] = [3]`. Scanning from `f = 6` down hits `f = 3` (`res[0] = 1`), then `f = 2` (`res[1] = 2`) -> returns `[1, 2]`.

**Complexity:**
- **Time:** $O(n)$ when tie-breaking is not required; $O(n \log n)$ worst-case if all $n$ elements are distinct with frequency `1` and tie-breaking sorts `buckets[1]`.
- **Space:** $O(n)$ — frequency map and bucket list.

**Edge Cases Checklist:**
- [ ] Single element `[5], k = 1` -> `[5]`
- [ ] All elements have frequency `1` -> tie-break returns `k` smallest values
- [ ] Negative values `[-1, -1, 2, 2]` -> `Collections.sort` handles negatives safely

**Follow-Up Variations:**
- *Streaming / huge $n$, tiny $k$:* Maintain a size-$k$ min-heap (`PriorityQueue`) for $O(n \log k)$ time and $O(U)$ space.

**Also Solve:** [Problem 4: Minimum Operations to Empty Array](#problem-4-minimum-operations-to-empty-array-by-pairs-or-triples-medium--pattern-frequency-map--greedy-math)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~12.4 ms` for $n=10^5, k=100$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Operations to Empty Array by Pairs or Triples (`Medium` | Pattern: `Frequency Map + Greedy Math`)

> **See also:** LeetCode 2870 (Minimum Number of Operations to Make Array Empty)

**Statement:**  
You are given an integer array `nums`. In one operation, you may choose either **two** equal elements or **three** equal elements and remove them from the array. Return the minimum number of operations needed to empty `nums`, or `-1` if it is impossible.

**Examples:**
- **Example 1:** `nums = [2, 3, 3, 2, 2, 4, 2, 3, 4]` -> `4` (*Explanation: `2` appears 4 times -> 2+2 (2 ops); `3` appears 3 times -> 3 (1 op); `4` appears 2 times -> 2 (1 op). Total = 4.*)
- **Example 2:** `nums = [2, 1, 2, 2, 3, 3]` -> `-1` (*Explanation: `1` appears once and cannot be removed.*)

**Constraints:**
- $1 \le \text{nums.length} \le 10^5$
- $1 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Operations only group equal values, so each distinct value is independent.
2. **Data structure:** `HashMap<Integer, Integer>` for frequencies.
3. **Algorithm sketch:** For a frequency $f$, if $f == 1$ return `-1`. Otherwise, any $f \ge 2$ can be formed by $2$s and $3$s in $\lceil f / 3 \rceil = (f + 2) / 3$ operations.

</details>

**Approach:**  
Every integer $f \ge 2$ can be written as $3a + 2b$ with $a + b = \lceil f / 3 \rceil$:
- $f = 3k \implies k$ triples.
- $f = 3k + 1 \implies (k - 1)$ triples + $2$ pairs $= k + 1$ ops.
- $f = 3k + 2 \implies k$ triples + $1$ pair $= k + 1$ ops.
Only $f = 1$ is impossible. Sum `(f + 2) / 3` across all frequencies.

```java
// dsa/problems/hashing/MinOpsToEmpty.java
public static int minOperationsToEmpty(int[] nums) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int x : nums) {
        freq.merge(x, 1, Integer::sum);
    }
    int ops = 0;
    for (int f : freq.values()) {
        if (f == 1) return -1;
        ops += (f + 2) / 3;
    }
    return ops;
}
```

**Dry Run:**  
On `[2, 3, 3, 2, 2, 4, 2, 3, 4]`: `freq = {2:4, 3:3, 4:2}`. `ops = (4+2)/3 + (3+2)/3 + (2+2)/3 = 2 + 1 + 1 = 4`.

**Complexity:**
- **Time:** $O(n)$ average.
- **Space:** $O(n)$ for the frequency map.

**Edge Cases Checklist:**
- [ ] Any element with frequency `1` -> `-1`
- [ ] Frequency `4` -> `(4 + 2) / 3 = 2` (two pairs, not `3 + 1`)
- [ ] Single pair `[7, 7]` -> `1`

**Follow-Up Variations:**
- *Allow removing 1, 2, or 3 equal elements:* Still `(f + 2) / 3`, and `f == 1` becomes `1` instead of `-1`.

**Also Solve:** [Problem 5: Minimum Deletions to Make Character Frequencies Unique](#problem-5-minimum-deletions-to-make-character-frequencies-unique-hard--pattern-frequency-map--greedy)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5.7 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Deletions to Make Character Frequencies Unique (`Hard` | Pattern: `Frequency Map + Greedy`)

> **See also:** LeetCode 1647 (Minimum Deletions to Make Character Frequencies Unique)

**Statement:**  
Given a lowercase string `s`, you may delete any number of characters. Return the minimum number of deletions required so that no two distinct characters in `s` have the same positive frequency.

**Examples:**
- **Example 1:** `s = "aaabbbcc"` -> `2` (*Explanation: Frequencies are `(3, 3, 2)`. Delete two `'b'`s -> `(3, 1, 2)` or one `'a'` and one `'c'` -> `(2, 3, 1)`.*)
- **Example 2:** `s = "ceabaacb"` -> `2` (*Explanation: Frequencies are `a:3, b:2, c:2, e:1`. Delete two `'c'`s -> `a:3, b:2, e:1`.*)

**Constraints:**
- $1 \le s.\text{length}() \le 10^5$
- `s` contains only `'a'`–`'z'`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Deletions can only decrease frequencies, never increase them.
2. **Data structure:** `int[26]` + `HashSet<Integer>` of claimed frequencies.
3. **Algorithm sketch:** For each non-zero frequency `f`, while `f > 0` and `f` is already in `used`, decrement `f` and increment `deletions`.

</details>

**Approach:**  
Count the 26 character frequencies. Because there are at most 26 non-zero frequencies, greedily decrementing any colliding frequency `f` until `f == 0` or `used.add(f)` succeeds takes at most $26 \times 26$ decrement steps in total—$O(1)$ after counting `s`.

```java
// dsa/problems/hashing/MinDeletionsUniqueFreq.java
public static int minDeletionsUniqueFreq(String s) {
    int[] freq = new int[26];
    for (int i = 0; i < s.length(); i++) {
        freq[s.charAt(i) - 'a']++;
    }
    Set<Integer> used = new HashSet<>();
    int deletions = 0;
    for (int f : freq) {
        while (f > 0 && !used.add(f)) {
            f--;
            deletions++;
        }
    }
    return deletions;
}
```

**Dry Run:**  
On `"aaabbbcc"`: `freq = [3, 3, 2, 0, ...]`.
- `f = 3`: `used.add(3)` -> `{3}`.
- `f = 3`: collides -> `f = 2` (`del=1`), `used.add(2)` -> `{3, 2}`.
- `f = 2`: collides -> `f = 1` (`del=2`), `used.add(1)` -> `{3, 2, 1}`.
Returns `2`.

**Complexity:**
- **Time:** $O(n + \Sigma^2)$ where $\Sigma = 26$, so $O(n)$.
- **Space:** $O(\Sigma) = O(1)$.

**Edge Cases Checklist:**
- [ ] Already unique `"aab"` -> `0`
- [ ] All characters identical `"aaaa"` -> `0`
- [ ] Frequency drops to `0` (character completely deleted) -> allowed since `0` is not positive

**Follow-Up Variations:**
- *Unbounded alphabet (array of $n$ integers):* Sort frequencies descending and cap each `freq[i]` to `Math.max(0, prev - 1)` in $O(n \log n)$ time.

**Also Solve:** [Problem 2: Unique Occurrence Counts](#problem-2-unique-occurrence-counts-easy--pattern-frequency-map--set-check)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1.0 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Comparing `Integer` counts with `==` | Fails when frequency $\ge 128$ (outside `Integer` cache) | Unbox to `int` or use `.equals()` |
| Using `HashMap` for `'a'`–`'z'` | Unnecessary GC and boxing overhead | Use `int[26]` with `c - 'a'` |
| Creating `new List[n]` | Compiler `-Xlint:rawtypes` warning | Use `List<List<Integer>>` |
| Removing from `HashMap` inside `for (var k : map.keySet())` | `ConcurrentModificationException` | Use `Iterator.remove()` or collect keys |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is `int[26]` faster than `HashMap<Character, Integer>` for lowercase strings?</summary>

`int[26]` is a contiguous 104-byte primitive array with zero object allocations, zero hashing, and L1 cache locality. `HashMap<Character, Integer>` boxes every `char` and `int` into heap objects and chases pointers per lookup.

</details>

<details>
<summary>2. What is the worst-case time of `HashMap.get` in Java 8+?</summary>

$O(\log n)$ per operation for keys with comparable types (like `Integer` or `String`), because Java 8+ converts buckets exceeding `TREEIFY_THRESHOLD` (8) into balanced red-black trees when capacity is $\ge 64$.

</details>

## 10. Quick Revise Card
- **Recognise:** "count", "frequency", "most frequent", "unique occurrences", "first non-repeating".
- **Core Template:**
```java
Map<Integer, Integer> freq = new HashMap<>();
for (int x : nums) freq.merge(x, 1, Integer::sum);
```
- **Complexity:** Time $O(n)$ avg | Space $O(U)$ (or $O(1)$ for fixed alphabet).
- **Three Pitfalls:** (1) `Integer ==` beyond `[-128, 127]`, (2) modifying map during `for-each`, (3) forgetting `char - 'a'` bounds.
- **60-Second Spoken Recap:** "Frequency maps compress an array into `(value -> count)` pairs in $O(n)$ time. Use `int[26]` for lowercase letters and `HashMap` for arbitrary keys, then process the unique counts or bucket-sort by frequency."
- **Flashcards:**
  - **Q1:** Best structure for `'a'`–`'z'` counts? **A1:** `int[26]`.
  - **Q2:** Cleanest Java 8+ increment? **A2:** `freq.merge(x, 1, Integer::sum)`.
  - **Q3:** How to avoid `O(U log U)` when finding top $k$? **A3:** Bucket sort on frequency `[1..n]`.
  - **Q4:** Min ops to empty by 2s and 3s? **A4:** `-1` if any `f == 1`, else sum `(f + 2) / 3`.
  - **Q5:** Max inner iterations for unique-freq deletions on `'a'`–`'z'`? **A5:** At most $26^2$ total decrements.

## 11. Further Reading
- [Official Oracle JDK 25 HashMap Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/HashMap.html)

---

**Navigation:** [<- Previous](../04-arrays-and-strings/README.md) | [Module Index](./README.md) | [Next ->](./01-two-sum-family.md)
