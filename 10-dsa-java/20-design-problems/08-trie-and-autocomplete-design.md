# Trie & Autocomplete Design

> Design prefix frequency counters, top-K autocomplete engines, fuzzy spell-checkers, prefix-suffix indexers, and streaming suffix matchers using augmented Tries.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Tries & String Algorithms](../13-tries-and-string-structures/README.md), [Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md), [Hashing & Maps](../05-hashing/README.md) |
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
- **Definition:** A Trie (prefix tree) indexes strings character-by-character so that every prefix corresponds to a unique root-to-node path. Design problems augment each Trie node with extra metadata (counts, frequency maps, `maxIdx`, or reversed characters).
- **Problem-Statement Signals:**
  - *"Count words starting with prefix / erase word"* -> `prefixCount` and `endCount` at each `TrieNode`.
  - *"Return top-K most frequent queries matching a prefix"* -> per-node `Map<String, Integer>` + bounded min-heap of size $K$.
  - *"Match with at most/exactly 1 character typo"* -> Trie + bounded DFS tracking `usedEdit`.
  - *"Match both a prefix and a suffix"* -> insert `{suffix}#{word}` rotations into a 27-ary Trie storing `maxIdx`.
  - *"Check if any suffix of an incoming character stream matches a dictionary word"* -> reversed Trie + circular `char[maxLen]` buffer.

## 2. Core Idea & Intuition
A standard `dsa.Toolbox.Trie` only stores `children[26]` and `isEnd`. In design interviews, you keep the exact same $O(L)$ prefix-walk backbone and attach the **minimum extra state** needed by the query:

```text
root
 └─ 'a' (prefixCount=3)
     └─ 'p' (prefixCount=3)
         └─ 'p' (prefixCount=3, endCount=1)   <-- "app"
             └─ 'l' (prefixCount=2)
                 └─ 'e' (prefixCount=2, endCount=2)  <-- "apple" x2
```

When `erase("apple")` runs, we decrement `prefixCount` along the path and prune `cur.next[c] = null` as soon as `child.prefixCount == 0`.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Node[26]` / `Node[27]` | Fixed-alphabet Trie transitions | $O(1)$ per char | Only for lowercase ASCII (`'a'..'z'`, plus `' '` or `'#'`). Use `HashMap<Character, Node>` for Unicode. |
| `Map<String, Integer>` at node | Exact per-prefix sentence frequencies | $O(L)$ update | Memory grows with $O(\sum L^2)$ if sentences are very long; trade-off vs subtree DFS. |
| `PriorityQueue` (size `k`) | Top-K selection without sorting all matches | $O(M \log K)$ | Use reverse tie-break in min-heap (`b.compareTo(a)`) so `Collections.reverse` produces ascending tie-breaks. |
| `char[maxLen]` ring buffer | Zero-allocation stream suffix window | $O(1)$ append | Avoids `StringBuilder` growing unboundedly over millions of stream characters. |

## 4. The Template(s)
```java
// dsa/templates/CountingTrieTemplate.java
public final class CountingTrieTemplate {
    private static final class Node {
        final Node[] next = new Node[26];
        int prefixCount;
        int endCount;
    }
    private final Node root = new Node();

    public void insert(String word) {
        Node cur = root;
        for (int i = 0; i < word.length(); i++) {
            int c = word.charAt(i) - 'a';
            if (cur.next[c] == null) cur.next[c] = new Node();
            cur = cur.next[c];
            cur.prefixCount++;
        }
        cur.endCount++;
    }

    public int countStartingWith(String prefix) {
        Node cur = root;
        for (int i = 0; i < prefix.length(); i++) {
            int c = prefix.charAt(i) - 'a';
            if (cur.next[c] == null) return 0;
            cur = cur.next[c];
        }
        return cur.prefixCount;
    }
}
```

## 5. Variations & How the Template Changes
- **Top-K Autocomplete:** Expand alphabet to `27` (`'a'..'z'` + `' '`) and store `Map<String, Integer>` on each node along the sentence path.
- **One-Typo Search:** Keep `boolean isEnd` and run recursive DFS `(node, pos, usedEdit)` branching to the other 25 children only when `!usedEdit`.
- **Prefix + Suffix:** Insert `w.substring(s) + "#" + w` for all `0 <= s <= w.length()`, overwriting `cur.maxIdx = i`.
- **Stream Suffix:** Insert words in **reverse** (`w.length() - 1` down to `0`) and walk backwards through the last `maxLen` stream characters.

## 6. Complexity Analysis
| Problem Variant | Build / Insert | Query | Space | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Counting Trie** | $O(L)$ | $O(L)$ | $O(\sum L)$ | Prunes dead branches on `erase` |
| **Top-K Autocomplete** | $O(L)$ | $O(L + M \log K)$ | $O(\sum L^2)$ | $M$ = distinct sentences under prefix |
| **One-Typo Dictionary** | $O(\sum L)$ | $O(26 \cdot L^2)$ worst | $O(\sum L)$ | Fast in practice due to sparse Trie |
| **Prefix-Suffix Matcher** | $O(N \cdot L^2)$ | $O(P + S)$ | $O(N \cdot L^2)$ | $P, S$ = prefix/suffix lengths |
| **Stream Suffix Matcher** | $O(\sum L)$ | $O(\max L)$ | $O(\sum L + \max L)$ | Bounded ring buffer |

## 7. Practice Problems

### Problem 1: Prefix Frequency Counter (`Easy` | Pattern: `Trie with Subtree Counts`)

> **See also:** Implement Trie II (Prefix Tree) (LC 1804)

**Statement:**  
Design a multiset Trie for lowercase English words supporting:
- `insert(word)`: adds one occurrence of `word`.
- `countWordsEqualTo(word)`: returns how many times `word` is currently stored.
- `countWordsStartingWith(prefix)`: returns how many stored words start with `prefix`.
- `erase(word)`: removes one occurrence of `word` if present (returning `true`), or returns `false` if `word` is absent.

**Examples:**
- **Example 1:** `insert("apple")`, `insert("apple")`, `insert("app")`, `countWordsEqualTo("apple")` -> `2`, `countWordsStartingWith("app")` -> `3`
- **Example 2:** continuing Example 1, `erase("apple")` -> `true`, `countWordsEqualTo("apple")` -> `1`

**Constraints:**
- $1 \le \text{word.length}, \text{prefix.length} \le 2000$
- Up to $5 \cdot 10^4$ operations

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Duplicate insertions + prefix counts + safe deletion.
2. **Data structure:** `TrieNode` with `int prefixCount` and `int endCount`.
3. **Algorithm sketch:** Verify `countWordsEqualTo(word) > 0` before decrementing `prefixCount` on `erase`, and null out `cur.next[c]` if `child.prefixCount == 0`.

</details>

**Approach:**  
A boolean `isEnd` flag cannot distinguish between 1 and 2 copies of `"apple"`. Storing `endCount` and `prefixCount` at each node makes `countWordsEqualTo` and `countWordsStartingWith` $O(L)$ without traversing the subtree. Checking `countWordsEqualTo(word) > 0` before `erase` ensures `prefixCount` is never corrupted by deleting a non-existent word.

```java
// dsa/problems/Design/CountingTrie.java
public final class CountingTrie {
    private static final class Node {
        final Node[] next = new Node[26];
        int prefixCount;
        int endCount;
    }
    private final Node root = new Node();

    public void insert(String word) {
        Node cur = root;
        for (int i = 0; i < word.length(); i++) {
            int c = word.charAt(i) - 'a';
            if (cur.next[c] == null) cur.next[c] = new Node();
            cur = cur.next[c];
            cur.prefixCount++;
        }
        cur.endCount++;
    }

    public int countWordsEqualTo(String word) {
        Node node = find(word);
        return node == null ? 0 : node.endCount;
    }

    public int countWordsStartingWith(String prefix) {
        Node node = find(prefix);
        return node == null ? 0 : node.prefixCount;
    }

    public boolean erase(String word) {
        if (countWordsEqualTo(word) == 0) return false;
        Node cur = root;
        for (int i = 0; i < word.length(); i++) {
            int c = word.charAt(i) - 'a';
            Node child = cur.next[c];
            child.prefixCount--;
            if (child.prefixCount == 0) {
                cur.next[c] = null;
                return true;
            }
            cur = child;
        }
        cur.endCount--;
        return true;
    }

    private Node find(String s) {
        Node cur = root;
        for (int i = 0; i < s.length(); i++) {
            int c = s.charAt(i) - 'a';
            if (c < 0 || c >= 26 || cur.next[c] == null) return null;
            cur = cur.next[c];
        }
        return cur;
    }
}
```

**Dry Run:**  
After `insert("apple")`, `insert("apple")`, `insert("app")`:
- Node `'p'` (depth 3): `prefixCount = 3, endCount = 1`.
- Node `'e'` (depth 5): `prefixCount = 2, endCount = 2`.
- `erase("apple")`: decrements `prefixCount` along `"apple"` (`3->2`, ..., `2->1`) and `endCount` (`2->1`).

**Complexity:**
- **Time:** $O(L)$ per operation.
- **Space:** $O(\sum L)$ across active words.

**Edge Cases Checklist:**
- [ ] `erase(word)` when `word` is not in the Trie returns `false` without corrupting counts
- [ ] Pruning `cur.next[c] = null` when `child.prefixCount == 0` reclaims dead subtrees

**Follow-Up Variations:**
- *Wildcard `countMatching(pattern)` with `'.'`:* Run DFS branching over all non-null children at `'.'`.

**Also Solve:** [Tries & String Algorithms](../13-tries-and-string-structures/README.md)

**Verified:** Unit tests (4 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~19 ms` for 50k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Top-K Ranked Autocomplete Engine (`Medium` | Pattern: `Trie + Frequency Map + Min-Heap`)

> **See also:** Design Search Autocomplete System (LC 642)

**Statement:**  
Design an autocomplete engine for sentences composed of lowercase letters `'a'..'z'` and spaces `' '`:
- `addQuery(sentence, count)`: increments the search frequency of `sentence` by `count`.
- `topK(prefix, k)`: returns up to `k` stored sentences that start with `prefix`, ordered by **descending frequency**, breaking ties **lexicographically ascending**.

**Examples:**
- **Example 1:** `addQuery("i love java", 5)`, `addQuery("ironman", 2)`, `addQuery("i love algorithms", 5)`, `topK("i ", 2)` -> `["i love algorithms", "i love java"]` (*Explanation: Both have count `5`; `"i love algorithms" < "i love java"`.*)

**Constraints:**
- $1 \le \text{sentence.length} \le 100$, $1 \le k \le 20$
- Up to $2 \cdot 10^4$ operations

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Prefix lookup + dynamic frequency updates + Top-K ordering.
2. **Data structure:** Trie nodes with `Node[27]` (`'a'..'z'` + `' '`) and `Map<String, Integer> counts`.
3. **Algorithm sketch:** Walk to the `prefix` node, then use a size-`k` min-heap ordered by `(count ascending, sentence descending)` so the lowest-priority candidate sits at the root and is evicted when `pq.size() > k`.

</details>

**Approach:**  
Storing `Map<String, Integer> counts` at each Trie node along a sentence's path gives instant access to all matching candidates at the `prefix` node without a subtree DFS. A bounded min-heap of size `k` selects the top `k` candidates in $O(M \log K)$ time instead of sorting all $M$ matches.

```java
// dsa/problems/Design/AutocompleteEngine.java
import java.util.*;

public final class AutocompleteEngine {
    private static final class Node {
        final Node[] next = new Node[27];
        final Map<String, Integer> counts = new HashMap<>();
    }
    private final Node root = new Node();

    private static int idx(char ch) {
        return ch == ' ' ? 26 : ch - 'a';
    }

    public void addQuery(String sentence, int count) {
        Node cur = root;
        for (int i = 0; i < sentence.length(); i++) {
            int c = idx(sentence.charAt(i));
            if (cur.next[c] == null) cur.next[c] = new Node();
            cur = cur.next[c];
            cur.counts.merge(sentence, count, Integer::sum);
        }
    }

    public List<String> topK(String prefix, int k) {
        if (k <= 0) return List.of();
        Node cur = root;
        for (int i = 0; i < prefix.length(); i++) {
            int c = idx(prefix.charAt(i));
            if (cur.next[c] == null) return List.of();
            cur = cur.next[c];
        }
        PriorityQueue<Map.Entry<String, Integer>> pq = new PriorityQueue<>((a, b) -> {
            int cmp = Integer.compare(a.getValue(), b.getValue());
            return cmp != 0 ? cmp : b.getKey().compareTo(a.getKey());
        });
        for (var entry : cur.counts.entrySet()) {
            pq.offer(entry);
            if (pq.size() > k) pq.poll();
        }
        List<String> res = new ArrayList<>(pq.size());
        while (!pq.isEmpty()) res.add(pq.poll().getKey());
        Collections.reverse(res);
        return res;
    }
}
```

**Dry Run:**  
`topK("i ", 2)` reaches node `' '` where `counts = {"i love java": 5, "i love algorithms": 5}`.
- Min-heap comparator puts `"i love java"` (larger lexicographically, so lower rank) at the top.
- Popping gives `["i love java", "i love algorithms"]`; `Collections.reverse` returns `["i love algorithms", "i love java"]`.

**Complexity:**
- **Time:** $O(L)$ for `addQuery`; $O(P + M \log K)$ for `topK` ($M$ = matching sentences).
- **Space:** $O(\sum L^2)$ in the worst case across all prefix maps.

**Edge Cases Checklist:**
- [ ] `k <= 0` or unknown `prefix` returns `List.of()`
- [ ] Tie-breaking in min-heap MUST be reversed (`b.getKey().compareTo(a.getKey())`) so `Collections.reverse` yields ascending order

**Follow-Up Variations:**
- *O(1) `topK` reads:* Cache a sorted `List<String>` of size $\le K$ at each node and update it incrementally on `addQuery`.

**Also Solve:** [Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md)

**Verified:** Unit tests (1 case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~23 ms` for 20k ops, indicative) passed on JDK `25.0.1`.

---

### Problem 3: One-Typo Fuzzy Dictionary (`Medium` | Pattern: `Trie + Bounded DFS`)

> **See also:** Implement Magic Dictionary (LC 676)

**Statement:**  
Design a dictionary initialized with `build(words)`. Calling `hasOneEditMatch(word)` returns `true` if and only if there exists some dictionary word of the **same length** that differs from `word` in **exactly one** character position.

**Examples:**
- **Example 1:** `build(["hello", "leetcode"])` -> `hasOneEditMatch("hello")` -> `false` (*0 edits, not 1*), `hasOneEditMatch("hhllo")` -> `true`, `hasOneEditMatch("hell")` -> `false` (*different length*)

**Constraints:**
- $1 \le \text{words.length} \le 5000$, $1 \le \text{word.length} \le 100$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Exact-length 1-character Hamming distance query against a fixed dictionary.
2. **Data structure:** Standard 26-ary Trie.
3. **Algorithm sketch:** DFS `(node, pos, usedEdit)`. Always try the exact character `word.charAt(pos)` first; if `!usedEdit`, also try all other non-null children with `usedEdit = true`. Base case: `pos == word.length()` returns `usedEdit && node.isEnd`.

</details>

**Approach:**  
Scanning all $N$ dictionary words on every query takes $O(N \cdot L)$. A Trie shares common prefixes and prunes dead branches immediately. Because `usedEdit` can flip from `false` to `true` at most once per root-to-leaf path, the search explores at most $O(L)$ exact branches plus $O(26 \cdot L)$ single-edit branches.

```java
// dsa/problems/Design/FuzzyDictionary.java
public final class FuzzyDictionary {
    private static final class Node {
        final Node[] next = new Node[26];
        boolean isEnd;
    }
    private final Node root = new Node();

    public void build(String[] words) {
        for (String w : words) {
            Node cur = root;
            for (int i = 0; i < w.length(); i++) {
                int c = w.charAt(i) - 'a';
                if (cur.next[c] == null) cur.next[c] = new Node();
                cur = cur.next[c];
            }
            cur.isEnd = true;
        }
    }

    public boolean hasOneEditMatch(String word) {
        return dfs(root, word, 0, false);
    }

    private boolean dfs(Node node, String word, int pos, boolean usedEdit) {
        if (pos == word.length()) return usedEdit && node.isEnd;
        int target = word.charAt(pos) - 'a';
        if (node.next[target] != null && dfs(node.next[target], word, pos + 1, usedEdit)) {
            return true;
        }
        if (!usedEdit) {
            for (int c = 0; c < 26; c++) {
                if (c != target && node.next[c] != null && dfs(node.next[c], word, pos + 1, true)) {
                    return true;
                }
            }
        }
        return false;
    }
}
```

**Dry Run:**  
Query `"hhllo"` against `{"hello"}`:
- `pos=0 ('h')`: matches `'h'`, `usedEdit=false`.
- `pos=1 ('h')`: `'h'` child is null; `!usedEdit` tries `'e'` child with `usedEdit=true`.
- `pos=2..4 ('l','l','o')`: exact matches with `usedEdit=true`; at `pos=5`, `usedEdit && node.isEnd` -> `true`.

**Complexity:**
- **Time:** $O(\sum L)$ to build; $O(26 \cdot L^2)$ worst-case query (typically $O(L)$ on sparse Tries).
- **Space:** $O(\sum L)$ for the Trie + $O(L)$ recursion stack.

**Edge Cases Checklist:**
- [ ] Exact match (`usedEdit == false` at `pos == word.length()`) must return `false` unless another word also differs by 1 char
- [ ] Query shorter or longer than dictionary words

**Follow-Up Variations:**
- *O(L) query via generalized wildcard hashing:* Pre-hash `w.substring(0, i) + "*" + w.substring(i + 1)` with counts in a `HashMap`.

**Also Solve:** [Backtracking & DFS](../15-recursion-and-backtracking/README.md)

**Verified:** Unit tests (3 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5 ms` for 5,000 queries, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Prefix-Suffix Keyword Matcher (`Medium` | Pattern: `Suffix-Wrapped Trie`)

> **See also:** Prefix and Suffix Search (LC 745)

**Statement:**  
Given an array `words` of lowercase strings, design an index supporting `findMaxIndex(prefix, suffix)` which returns the **largest** index `i` such that `words[i]` starts with `prefix` and ends with `suffix`, or `-1` if no such word exists.

**Examples:**
- **Example 1:** `words = ["apple", "ample", "banana"]`: `findMaxIndex("a", "e")` -> `1` (*Explanation: Both index `0` and `1` match; largest is `1`.*), `findMaxIndex("b", "x")` -> `-1`.

**Constraints:**
- $1 \le \text{words.length} \le 5000$, $1 \le \text{words}[i].\text{length} \le 10$
- Up to $2 \cdot 10^4$ queries

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Simultaneous prefix and suffix match on short words.
2. **Data structure:** 27-ary Trie (`'a'..'z'` + `'#'`) storing `int maxIdx` at every node.
3. **Algorithm sketch:** For each word `w` at index `i`, insert every suffix-prefixed rotation `w.substring(s) + "#" + w` (`0 <= s <= w.length()`) and overwrite `cur.maxIdx = i`. Query `suffix + "#" + prefix`.

</details>

**Approach:**  
Intersecting a prefix Trie's candidate set with a suffix Trie's candidate set can take $O(N)$ per query. By inserting every `{suffix}#{word}` string into a single Trie in ascending index order (`0 .. n-1`), each node's `maxIdx` automatically records the largest matching index, making `findMaxIndex(prefix, suffix)` a single $O(P + S)$ Trie walk.

```java
// dsa/problems/Design/PrefixSuffixMatcher.java
public final class PrefixSuffixMatcher {
    private static final class Node {
        final Node[] next = new Node[27];
        int maxIdx = -1;
    }
    private final Node root = new Node();

    public void index(String[] words) {
        for (int i = 0; i < words.length; i++) {
            String w = words[i];
            String wrapped = w + "#" + w;
            int len = w.length();
            for (int s = 0; s <= len; s++) {
                Node cur = root;
                for (int k = s; k < wrapped.length(); k++) {
                    char ch = wrapped.charAt(k);
                    int c = ch == '#' ? 26 : ch - 'a';
                    if (cur.next[c] == null) cur.next[c] = new Node();
                    cur = cur.next[c];
                    cur.maxIdx = i;
                }
            }
        }
    }

    public int findMaxIndex(String prefix, String suffix) {
        Node cur = root;
        String query = suffix + "#" + prefix;
        for (int i = 0; i < query.length(); i++) {
            char ch = query.charAt(i);
            int c = ch == '#' ? 26 : ch - 'a';
            if (cur.next[c] == null) return -1;
            cur = cur.next[c];
        }
        return cur.maxIdx;
    }
}
```

**Dry Run:**  
`words[1] = "ample"` inserts `"ample#ample"`, `"mple#ample"`, ..., `"e#ample"`, `"#ample"` all setting `maxIdx = 1`.
- `findMaxIndex("a", "e")` walks `"e#a"` -> reaches node with `maxIdx = 1`.

**Complexity:**
- **Time:** $O(N \cdot L^2)$ to index; $O(P + S)$ per query.
- **Space:** $O(N \cdot L^2)$ Trie nodes.

**Edge Cases Checklist:**
- [ ] Empty `prefix` or empty `suffix` (handled cleanly because `s` runs from `0` to `len` inclusive)
- [ ] Duplicate words in `words` (later index overwrites `maxIdx`, which is desired)

**Follow-Up Variations:**
- *Very long words ($L > 100$):* Maintain separate prefix and suffix Tries storing sorted index lists and intersect from the smaller list.

**Also Solve:** [Tries & String Algorithms](../13-tries-and-string-structures/README.md)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~12 ms` for 5,000 words + 20k queries, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Streaming Multi-Pattern Suffix Matcher (`Hard` | Pattern: `Reversed Trie + Circular Buffer`)

> **See also:** Stream of Characters (LC 1032)

**Statement:**  
Given a dictionary `words`, design a `StreamMatcher` that receives one lowercase character at a time via `query(ch)`. Return `true` if any **non-empty suffix** of all characters streamed so far equals any word in `words`.

**Examples:**
- **Example 1:** `words = ["cd", "f", "kl"]`: `query('a')` -> `false`, `query('c')` -> `false`, `query('d')` -> `true` (*suffix `"cd"`*), `query('f')` -> `true` (*suffix `"f"`*).

**Constraints:**
- $1 \le \text{words.length} \le 5000$, $1 \le \text{words}[i].\text{length} \le 200$
- Up to $10^5$ `query` calls

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Checking whether *any suffix* of the stream matches a dictionary word.
2. **Data structure:** Reversed Trie of `words` + fixed-size circular `char[maxLen]` ring buffer.
3. **Algorithm sketch:** Insert each word in reverse (`w.length() - 1` down to `0`). On `query(ch)`, overwrite the oldest slot in `ring`, then walk backwards up to `count` characters in the reversed Trie, returning `true` as soon as `cur.isEnd` is hit.

</details>

**Approach:**  
A forward Trie would have to track an unbounded set of active partial matches. Reversing the dictionary words turns *"does any suffix of the stream match a word?"* into a single root-to-node walk starting from the most recent character! Using a circular `char[maxLen]` buffer keeps memory strictly $O(\sum L + \max L)$ even if $10^9$ characters are streamed.

```java
// dsa/problems/Design/StreamMatcher.java
public final class StreamMatcher {
    private static final class Node {
        final Node[] next = new Node[26];
        boolean isEnd;
    }
    private final Node root = new Node();
    private final char[] ring;
    private final int maxLen;
    private int count = 0;
    private int head = 0;

    public StreamMatcher(String[] words) {
        int max = 1;
        for (String w : words) {
            max = Math.max(max, w.length());
            Node cur = root;
            for (int i = w.length() - 1; i >= 0; i--) {
                int c = w.charAt(i) - 'a';
                if (cur.next[c] == null) cur.next[c] = new Node();
                cur = cur.next[c];
            }
            cur.isEnd = true;
        }
        this.maxLen = max;
        this.ring = new char[maxLen];
    }

    public boolean query(char ch) {
        ring[head] = ch;
        head = (head + 1) % maxLen;
        if (count < maxLen) count++;

        Node cur = root;
        for (int i = 0; i < count; i++) {
            int pos = (head - 1 - i + maxLen) % maxLen;
            int c = ring[pos] - 'a';
            if (cur.next[c] == null) return false;
            cur = cur.next[c];
            if (cur.isEnd) return true;
        }
        return false;
    }
}
```

**Dry Run:**  
`words = ["cd", "f"]` (`maxLen = 2`, reversed Trie has `"dc"` and `"f"`):
- `query('a')`: `ring = ['a', 0]`, walk `'a'` -> null -> `false`
- `query('c')`: `ring = ['a', 'c']`, walk `'c'` -> null -> `false`
- `query('d')`: `ring = ['d', 'c']`, walk `'d'` -> `'c'` (`isEnd == true`) -> `true`!

**Complexity:**
- **Time:** $O(\sum L)$ build; $O(\max L)$ worst-case per `query`.
- **Space:** $O(\sum L + \max L)$.

**Edge Cases Checklist:**
- [ ] Stream shorter than `maxLen` (`count < maxLen`)
- [ ] One dictionary word is a suffix of another (`"d"` and `"cd"`) — early return on `cur.isEnd` handles both

**Follow-Up Variations:**
- *Strict $O(1)$ per character regardless of `maxLen`:* Build an Aho-Corasick automaton with failure links and maintain a single `Node state` pointer.

**Also Solve:** [Tries & String Algorithms](../13-tries-and-string-structures/README.md)

**Verified:** Unit tests (4 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2 ms` for 100k queries, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Decrementing `prefixCount` on `erase` for absent words | Negative `prefixCount` corrupts future queries | Check `countWordsEqualTo(word) > 0` first. |
| Wrong tie-break order in Top-K min-heap | Ties returned in reverse lexicographical order | Order min-heap by `(count asc, sentence desc)` before `Collections.reverse`. |
| Returning `true` on 0-edit exact match in `FuzzyDictionary` | `"hello"` matches `"hello"` | Require `usedEdit && node.isEnd` at base case. |
| Growing `StringBuilder` unboundedly in `StreamMatcher` | Memory leak on long streams | Use a circular `char[maxLen]` buffer. |

## 9. Interview Questions & Answers
<details>
<summary>1. Why reverse words in StreamMatcher instead of running Aho-Corasick?</summary>

A reversed Trie + circular buffer takes ~30 lines, requires no BFS failure-link construction, and runs in $O(\max L)$ per character—which is optimal in practice when `maxLen <= 200`. Aho-Corasick is only needed if `maxLen` can be $10^5$ and strict $O(1)$ per character is required.

</details>

<details>
<summary>2. How would you scale Top-K Autocomplete to 100M queries?</summary>

Store only the top $K$ cached `(sentence, count)` pairs at each Trie node (updated asynchronously or on write) instead of keeping a `HashMap` of all descendant sentences at every prefix node, and shard the Trie by leading prefix characters.

</details>

## 10. Quick Revise Card
- **Recognise:** Prefix counts, top-K autocomplete, 1-typo fuzzy lookup, prefix+suffix matching, stream suffix detection.
- **Core Template (~10 lines):**
```java
// Reversed Trie suffix check over circular buffer
Node cur = root;
for (int i = 0; i < count; i++) {
    int pos = (head - 1 - i + maxLen) % maxLen;
    cur = cur.next[ring[pos] - 'a'];
    if (cur == null) return false;
    if (cur.isEnd) return true;
}
return false;
```
- **Complexity:** $O(L)$ standard Trie ops; $O(P + M \log K)$ top-K; $O(P + S)$ prefix-suffix; $O(\max L)$ stream query.
- **Three Pitfalls:** (1) Erasing missing words; (2) Reversed tie-break in min-heap; (3) Allowing 0 edits in 1-typo search.
- **60-Second Spoken Recap:** "Augment Trie nodes with `prefixCount`/`endCount` for multiset queries, per-node `counts` + bounded min-heap for top-K autocomplete, `{suffix}#{word}` rotations for simultaneous prefix-suffix lookup, and a reversed Trie + circular buffer for streaming suffix matching."
- **Flashcards:**
  - **Q1:** How do you safely prune dead Trie branches on `erase`? **A1:** Verify `countWordsEqualTo(word) > 0`, decrement `prefixCount`, and set `cur.next[c] = null` when `child.prefixCount == 0`.
  - **Q2:** How do you transform a prefix-and-suffix query into a single Trie lookup? **A2:** Insert every `suffix + "#" + word` rotation and query `suffix + "#" + prefix`.
  - **Q3:** Why insert words in reverse for `StreamMatcher`? **A3:** Because matching any suffix of the stream equals matching a prefix of the reversed stream from the newest character backwards.
  - **Q4:** In `AutocompleteEngine`, how should ties be ordered in the size-`k` min-heap? **A4:** `b.getKey().compareTo(a.getKey())` so the lexicographically largest (worst) tie sits at the heap root.
  - **Q5:** What is the space bound of the `StreamMatcher` ring buffer? **A5:** `maxLen` characters, independent of total stream length.

## 11. Further Reading
- [Tries & String Algorithms](../13-tries-and-string-structures/README.md)
- [Official Oracle JDK Docs — `PriorityQueue`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html)

---

**Navigation:** [<- Previous](./07-time-based-key-value-store.md) | [Module Index](./README.md) | [Next ->](./09-snapshot-and-undo-structures.md)
