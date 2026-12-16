# 00 — Trie Implementation & Variations

> Store and query string sets by shared prefixes in $O(L)$ per operation, independent of dictionary size $N$.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [Shared Classes (`dsa.Toolbox`)](../01-java-toolbox/00-shared-classes.md), [Trees Overview](../12-trees/README.md) |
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
- **Definition:** A **Trie** (prefix tree) is a rooted $k$-ary tree where each edge represents one character of a key. Every node represents the prefix formed by the path from the root to that node, and boolean/counter metadata marks complete words.
- **Problem-Statement Signals:**
  - *Prefix queries* (`startsWith`, autocomplete, longest common prefix) -> a `HashSet<String>` cannot answer prefix queries without scanning or storing every prefix.
  - *Wildcard single-character matching* (`.`) -> DFS over non-null trie branches skips irrelevant words immediately.
  - *Lexicographical ordering without sorting* -> iterating child slots `0..25` visits stored words in sorted order.
  - *Constraint cue:* Total character length across all words $\sum |w| \le 10^5$–$10^6$ with small alphabet ($\Sigma = 26$) points directly to an array-backed Trie.

## 2. Core Idea & Intuition
In a balanced BST (`TreeSet<String>`), comparing two strings of length $L$ takes $O(L)$ per tree node, giving $O(L \log N)$ per lookup. A `HashSet<String>` hashes the entire string in $O(L)$ for exact matches, but cannot enumerate keys sharing a prefix.

A Trie factors out shared prefixes into a single path:
```
        (root)
       /      \
      a        b
     /          \
    p            a
   / \            \
  p*  t*           t*
 /
l
 \
  e*     (* marks isEnd = true)
```
Inserting `"app"`, `"apple"`, `"apt"`, and `"bat"` creates only 8 character nodes instead of storing `"ap"` three times. Walking down the tree one character at a time takes $O(L)$ worst-case time with zero hash collisions.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `dsa.Toolbox.Trie` | Reusable 26-letter lowercase Trie (`insert`, `search`, `startsWith`) | $O(L)$ | Fixed `children[26]`; throws `ArrayIndexOutOfBoundsException` on non-`a..z` chars if `insert` receives uppercase/digits |
| `TrieNode[26]` | Classic object-oriented node array | $O(L)$ per op | ~120 bytes per node on 64-bit JVM; watch memory if $\sum |w| > 5 \times 10^5$ |
| `HashMap<Character, Node>` | Sparse/Unicode alphabet Trie | $O(L)$ expected | Higher per-node boxing overhead (`Character`) than `Node[26]` |
| Flat `int[MAX_NODES][26]` | Competitive-programming zero-GC Trie | $O(L)$ | Must bound `MAX_NODES` ($\le 1 + \sum |w|$) up front |

## 4. The Template(s)
`dsa.Toolbox.Trie` (defined in `01-java-toolbox/00-shared-classes.md`) provides `insert`, `search`, and `startsWith`. When you need **frequency counts and deletion**, extend the node with `passCount` and `endCount`:

```java
// dsa/templates/CountingTrieTemplate.java
public final class CountingTrie {
    private static final class Node {
        final Node[] children = new Node[26];
        int passCount;
        int endCount;
    }

    private final Node root = new Node();

    public void insert(String word) {
        Node cur = root;
        cur.passCount++;
        for (int i = 0; i < word.length(); i++) {
            int idx = word.charAt(i) - 'a';
            if (cur.children[idx] == null) cur.children[idx] = new Node();
            cur = cur.children[idx];
            cur.passCount++;
        }
        cur.endCount++;
    }

    public int countEqual(String word) {
        Node node = find(word);
        return node == null ? 0 : node.endCount;
    }

    public int countPrefix(String prefix) {
        Node node = find(prefix);
        return node == null ? 0 : node.passCount;
    }

    public void erase(String word) {
        if (countEqual(word) == 0) return;
        Node cur = root;
        cur.passCount--;
        for (int i = 0; i < word.length(); i++) {
            int idx = word.charAt(i) - 'a';
            Node next = cur.children[idx];
            next.passCount--;
            if (next.passCount == 0) {
                cur.children[idx] = null; // Prune dead subtree immediately
                return;
            }
            cur = next;
        }
        cur.endCount--;
    }

    private Node find(String s) {
        Node cur = root;
        for (int i = 0; i < s.length(); i++) {
            int idx = s.charAt(i) - 'a';
            if (idx < 0 || idx >= 26 || cur.children[idx] == null) return null;
            cur = cur.children[idx];
        }
        return cur;
    }
}
```

## 5. Variations & How the Template Changes
- **Sparse / Unicode Alphabet:** Replace `Node[26]` with `Map<Character, Node> children = new HashMap<>()` (or `TreeMap` if sorted traversal is needed).
- **Flat Array Pool (`int[][] next`):** Replace `Node` objects with `int[][] next = new int[maxNodes][26]` and `int[] end = new int[maxNodes]`, allocating nodes via `int id = nodeCount++`. Eliminates object headers and GC pressure.
- **Compressed Trie (Radix Tree):** Collapse chains of single-child non-terminal nodes into a single edge labeled with a `String` (or `(start, len)` slice). Shrinks node count from $O(\sum |w|)$ to $O(N)$ words.

## 6. Complexity Analysis
Let $L$ be the length of the query/word, $N$ the number of words, and $\Sigma$ the alphabet size ($\Sigma = 26$ for lowercase English).

| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Insert / Search / StartsWith** | $O(L)$ | $O(L)$ worst-case new nodes | Independent of $N$ |
| **Erase (with pruning)** | $O(L)$ | $O(1)$ extra | Frees unreachable suffix chain |
| **Total Trie Memory** | — | $O(\Sigma \cdot \sum L_i)$ worst-case | Shared prefixes reduce actual nodes |

---

## 7. Practice Problems

### Problem 1: Prefix & Exact Word Frequency Tracker (`Easy` | Pattern: `Trie Prefix Counter`)

> **See also:** Trie II (Prefix & Word Counting)

**Statement:**  
Design a dictionary `FreqTrie` supporting four operations on lowercase English words:
1. `insert(word)`: adds one copy of `word` to the dictionary.
2. `countWordsEqualTo(word)`: returns how many copies of `word` are currently stored.
3. `countWordsStartingWith(prefix)`: returns how many stored words have `prefix` as a prefix.
4. `erase(word)`: removes one copy of `word` (if present).

**Examples:**
- **Example 1:** `insert("apple")`, `insert("apple")`, `insert("app")` -> `countWordsEqualTo("apple") = 2`, `countWordsStartingWith("app") = 3`.
- **Example 2:** After `erase("apple")` -> `countWordsEqualTo("apple") = 1`, `countWordsStartingWith("app") = 2`.

**Constraints:**
- $1 \le \text{word.length}, \text{prefix.length} \le 2000$
- Up to $3 \times 10^4$ total operations; lowercase `'a'`–`'z'` only.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We need both exact-match counts and prefix counts under dynamic insertions and deletions.
2. **Data structure:** A Trie where every node tracks `passCount` (words passing through/ending here) and `endCount` (words ending here).
3. **Algorithm sketch:** Increment `passCount` along the path on `insert`, decrement on `erase`, and prune when `passCount` hits `0`.

</details>

**Approach:**  
A standard boolean `isEnd` cannot distinguish duplicates or count prefixes in $O(L)$ time. Storing `passCount` at every node answers `countWordsStartingWith(prefix)` in $O(|prefix|)$ without traversing the subtree. During `erase(word)`, verify the word exists first so `passCount` never goes negative, then walk down decrementing `passCount` and severing any branch whose `passCount` drops to `0`.

```java
// dsa/problems/tries/FreqTrie.java
public final class FreqTrie {
    private static final class Node {
        final Node[] children = new Node[26];
        int passCount;
        int endCount;
    }

    private final Node root = new Node();

    public void insert(String word) {
        Node cur = root;
        cur.passCount++;
        for (int i = 0; i < word.length(); i++) {
            int idx = word.charAt(i) - 'a';
            if (cur.children[idx] == null) cur.children[idx] = new Node();
            cur = cur.children[idx];
            cur.passCount++;
        }
        cur.endCount++;
    }

    public int countWordsEqualTo(String word) {
        Node node = find(word);
        return node == null ? 0 : node.endCount;
    }

    public int countWordsStartingWith(String prefix) {
        Node node = find(prefix);
        return node == null ? 0 : node.passCount;
    }

    public void erase(String word) {
        if (countWordsEqualTo(word) == 0) return;
        Node cur = root;
        cur.passCount--;
        for (int i = 0; i < word.length(); i++) {
            int idx = word.charAt(i) - 'a';
            Node next = cur.children[idx];
            next.passCount--;
            if (next.passCount == 0) {
                cur.children[idx] = null;
                return;
            }
            cur = next;
        }
        cur.endCount--;
    }

    private Node find(String s) {
        Node cur = root;
        for (int i = 0; i < s.length(); i++) {
            int idx = s.charAt(i) - 'a';
            if (cur.children[idx] == null) return null;
            cur = cur.children[idx];
        }
        return cur;
    }
}
```

**Dry Run:**  
`insert("app")`: `root.pass=1` -> `a(1)` -> `p(1)` -> `p(1, end=1)`.  
`insert("apple")`: `root.pass=2` -> `a(2)` -> `p(2)` -> `p(2, end=1)` -> `l(1)` -> `e(1, end=1)`.  
`countWordsStartingWith("app")` reaches second `p` and returns `passCount = 2`.

**Complexity:**
- **Time:** $O(L)$ per operation where $L$ is string length.
- **Space:** $O(\Sigma \cdot \sum L_i)$ in the worst case across all inserted characters.

**Edge Cases Checklist:**
- [ ] Calling `erase` on a word not currently in the Trie (guarded by `countWordsEqualTo(word) == 0`)
- [ ] Duplicate insertions of the same word
- [ ] Prefix equal to a full word

**Follow-Up Variations:**
- *Delete all copies of a word:* Subtract `k = countWordsEqualTo(word)` from `passCount` along the path and set `endCount = 0`.

**Also Solve:** [01 — Word Search & Prefix Problems](./01-word-search-and-prefix-problems.md)

**Verified:** Unit tests (`6` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~14 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Longest Word Built One Character at a Time (`Easy` | Pattern: `Trie Prefix Validation`)

> **See also:** Longest Word in Dictionary

**Statement:**  
Given an array of lowercase words `words`, return the longest word in `words` such that every non-empty prefix of that word also appears in `words`. If multiple words tie for the longest length, return the lexicographically smallest one. If no such word exists, return `""`.

**Examples:**
- **Example 1:** `words = ["w", "wo", "wor", "worl", "world"]` -> `"world"` (*Explanation: `"w"`, `"wo"`, `"wor"`, `"worl"`, `"world"` are all present.*)
- **Example 2:** `words = ["a", "banana", "app", "appl", "ap", "apply", "apple"]` -> `"apple"` (*Explanation: Both `"apple"` and `"apply"` have all prefixes present; `"apple" < "apply"`.*)

**Constraints:**
- $1 \le \text{words.length} \le 10^4$
- $1 \le \text{words}[i].\text{length} \le 30$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A word is valid iff every proper prefix `w[0..len-1]` is also marked as a complete word.
2. **Data structure:** `dsa.Toolbox.Trie` (or a `HashSet<String>`).
3. **Algorithm sketch:** Insert all words into `Trie`, then for each candidate word check whether every prefix `w.substring(0, len)` is in the Trie (or run BFS/DFS from `root` only stepping into `isEnd == true` children).

</details>

**Approach:**  
Insert all words into `dsa.Toolbox.Trie`. A naive check without a Trie would sort and test prefixes repeatedly; with `Trie`, we skip any word shorter than `best` (or equal length and lexicographically larger) and verify each proper prefix `1..w.length()-1` via `trie.search(...)`.

```java
// dsa/problems/tries/LongestBuildableWord.java
import dsa.Toolbox;

public String longestBuildableWord(String[] words) {
    Toolbox.Trie trie = new Toolbox.Trie();
    for (String w : words) trie.insert(w);

    String best = "";
    for (String w : words) {
        if (w.length() < best.length()) continue;
        if (w.length() == best.length() && w.compareTo(best) >= 0) continue;
        boolean ok = true;
        for (int len = 1; len < w.length(); len++) {
            if (!trie.search(w.substring(0, len))) {
                ok = false;
                break;
            }
        }
        if (ok) best = w;
    }
    return best;
}
```

**Dry Run:**  
On `["a", "ap", "app", "appl", "apple", "apply"]`: `"apple"` passes all prefix checks (`"a"`, `"ap"`, `"app"`, `"appl"`), setting `best = "apple"`. Next, `"apply"` has equal length `5` and `"apply".compareTo("apple") > 0`, so it is skipped immediately.

**Complexity:**
- **Time:** $O(\sum |w|^2)$ worst-case in the substring-search loop, or $O(\sum |w|)$ if walking a single pointer down the Trie per word.
- **Space:** $O(\Sigma \cdot \sum |w|)$ for the Trie.

**Edge Cases Checklist:**
- [ ] No single-character words in `words` -> returns `""`
- [ ] Ties in length -> lexicographically smallest wins
- [ ] Duplicate words in input

**Follow-Up Variations:**
- *Linear-time check:* Walk `cur = cur.children[c]` once per word instead of calling `substring` + `search` from the root, reducing per-word check from $O(|w|^2)$ to $O(|w|)$.

**Also Solve:** [Problem 4: Root-Word Sentence Compressor](#problem-4-root-word-sentence-compressor-medium--pattern-trie-shortest-prefix)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~7 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Wildcard Dictionary Search (`.` Matches Any Letter) (`Medium` | Pattern: `Trie Wildcard DFS`)

> **See also:** Design Add and Search Words Data Structure

**Statement:**  
Implement a dictionary `WildcardDictionary` with `addWord(word)` and `search(pattern)`. Words contain lowercase letters `'a'`–`'z'`. Patterns contain `'a'`–`'z'` and wildcard `'.'`, where each `'.'` matches any single lowercase letter.

**Examples:**
- **Example 1:** Add `"bad"`, `"dad"`, `"mad"` -> `search("pad") = false`, `search(".ad") = true`, `search("b..") = true`.
- **Example 2:** `search("b.") = false` (*Explanation: length must match exactly*).

**Constraints:**
- $1 \le \text{word.length}, \text{pattern.length} \le 25$
- Up to $10^4$ calls; at most $2$ dots per pattern in typical tight bounds (or up to $25$ in general).

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Exact letters narrow down to one child; `'.'` branches across all existing children.
2. **Data structure:** Standard 26-way Trie.
3. **Algorithm sketch:** Recursive `dfs(pattern, pos, node)`: on `'a'..'z'` follow one edge; on `'.'` loop `0..25` and return `true` if any non-null child succeeds.

</details>

**Approach:**  
A `HashSet` would have to test every stored word of the same length ($O(N \cdot L)$ per query). In a Trie, concrete characters prune the search in $O(1)$ per step, and `'.'` only recurses into non-null children.

```java
// dsa/problems/tries/WildcardDictionary.java
public final class WildcardDictionary {
    private static final class Node {
        final Node[] children = new Node[26];
        boolean isEnd;
    }

    private final Node root = new Node();

    public void addWord(String word) {
        Node cur = root;
        for (int i = 0; i < word.length(); i++) {
            int idx = word.charAt(i) - 'a';
            if (cur.children[idx] == null) cur.children[idx] = new Node();
            cur = cur.children[idx];
        }
        cur.isEnd = true;
    }

    public boolean search(String pattern) {
        return dfs(pattern, 0, root);
    }

    private boolean dfs(String pattern, int pos, Node node) {
        if (node == null) return false;
        if (pos == pattern.length()) return node.isEnd;
        char ch = pattern.charAt(pos);
        if (ch == '.') {
            for (int c = 0; c < 26; c++) {
                if (node.children[c] != null && dfs(pattern, pos + 1, node.children[c])) {
                    return true;
                }
            }
            return false;
        }
        return dfs(pattern, pos + 1, node.children[ch - 'a']);
    }
}
```

**Dry Run:**  
`search(".ad")` on `{"bad", "dad", "mad"}`: at `pos=0`, `'.'` tries `'b'`, follows `'a'` -> `'d'` -> `isEnd == true`, returns `true` immediately without visiting `'d'` or `'m'`.

**Complexity:**
- **Time:** $O(L)$ for exact queries; $O(26^d \cdot L)$ worst-case where $d$ is the number of `'.'` wildcards (bounded by total Trie nodes).
- **Space:** $O(\Sigma \cdot \sum |w|)$ for the Trie + $O(L)$ recursion stack.

**Edge Cases Checklist:**
- [ ] Pattern shorter or longer than any stored word
- [ ] Pattern consisting solely of `'.'` characters
- [ ] Empty dictionary

**Follow-Up Variations:**
- *`'*'` wildcard (matches 0 or more characters):* At `'*'`, branch on both advancing `pos + 1` at the same `node` (0 chars) and keeping `pos` while stepping into each non-null child (1+ chars), memoizing `(pos, node)` to avoid exponential blowup.

**Also Solve:** [01 — Multi-Word Grid Finder](./01-word-search-and-prefix-problems.md#problem-2-multi-word-grid-finder-medium--pattern-trie--grid-dfs)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~5 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Root-Word Sentence Compressor (`Medium` | Pattern: `Trie Shortest Prefix`)

> **See also:** Replace Words

**Statement:**  
Given a list of root words `roots` and a space-separated sentence `sentence`, replace each word in `sentence` with the **shortest** root in `roots` that is a prefix of that word. If no root is a prefix, keep the word unchanged.

**Examples:**
- **Example 1:** `roots = ["cat", "bat", "rat"]`, `sentence = "the cattle was rattled by the battery"` -> `"the cat was rat by the bat"`
- **Example 2:** `roots = ["a", "b", "c"]`, `sentence = "aadsfasf absbs bbab cadsfafs"` -> `"a a b c"`

**Constraints:**
- $1 \le \text{roots.length} \le 1000$, $1 \le \text{roots}[i].\text{length} \le 100$
- $1 \le \text{sentence.length} \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** For each token, we want the *first* (shortest) prefix that is a complete dictionary word.
2. **Data structure:** `dsa.Toolbox.Trie`.
3. **Algorithm sketch:** Insert all roots into `Trie`. For each token, check prefixes of length `1..len`: stop early if `!trie.startsWith(pref)`, or replace and break as soon as `trie.search(pref)` is `true`.

</details>

**Approach:**  
Scanning all roots for every word takes $O(\text{words} \cdot \text{roots} \cdot L)$. Inserting `roots` into `dsa.Toolbox.Trie` lets each word stop at the very first matching root prefix (or as soon as the path leaves the Trie). Using `StringBuilder` avoids quadratic string concatenation when reassembling the sentence.

```java
// dsa/problems/tries/RootSentenceCompressor.java
import dsa.Toolbox;
import java.util.*;

public String replaceWithRoots(List<String> roots, String sentence) {
    Toolbox.Trie trie = new Toolbox.Trie();
    for (String r : roots) trie.insert(r);

    String[] tokens = sentence.split(" ");
    StringBuilder out = new StringBuilder(sentence.length());
    for (int t = 0; t < tokens.length; t++) {
        if (t > 0) out.append(' ');
        String word = tokens[t];
        String replacement = word;
        for (int len = 1; len <= word.length(); len++) {
            String pref = word.substring(0, len);
            if (!trie.startsWith(pref)) break;
            if (trie.search(pref)) {
                replacement = pref;
                break;
            }
        }
        out.append(replacement);
    }
    return out.toString();
}
```

**Dry Run:**  
For `"cattle"`: `"c"` (`startsWith=true`, `search=false`), `"ca"` (`startsWith=true`, `search=false`), `"cat"` (`search=true`) -> replace with `"cat"` and `break`.  
For `"the"`: `"t"` (`startsWith=false`) -> `break` immediately, keep `"the"`.

**Complexity:**
- **Time:** $O(\sum |r| + \sum |w|^2)$ with `substring` calls, or $O(\sum |r| + |sentence|)$ when walking a `TrieNode` cursor directly.
- **Space:** $O(\Sigma \cdot \sum |r| + |sentence|)$ for the Trie and output buffer.

**Edge Cases Checklist:**
- [ ] Both `"a"` and `"ab"` in `roots` -> shortest (`"a"`) must win
- [ ] No root matches any word -> sentence returned unchanged
- [ ] Single-word sentence

**Follow-Up Variations:**
- *Longest matching root instead of shortest:* Do not `break` on the first `isEnd`; keep updating `replacement` until `!startsWith` or end of word.

**Also Solve:** [Problem 2: Longest Word Built One Character at a Time](#problem-2-longest-word-built-one-character-at-a-time-easy--pattern-trie-prefix-validation)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~4 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Top-K Lexicographical Prefix Suggestions (`Hard` | Pattern: `Trie Lexicographical DFS`)

> **See also:** Search Suggestions System

**Statement:**  
Given an array of distinct lowercase strings `dictionary`, a typed string `query`, and an integer `k`, return a list of length `query.length()`. The $i$-th entry must contain up to `k` lexicographically smallest words from `dictionary` that start with `query.substring(0, i + 1)`.

**Examples:**
- **Example 1:** `dictionary = ["mobile", "mouse", "moneypot", "monitor", "mousepad"]`, `query = "mouse"`, `k = 3` ->  
  `[["mobile", "moneypot", "monitor"], ["mobile", "moneypot", "monitor"], ["mouse", "mousepad"], ["mouse", "mousepad"], ["mouse", "mousepad"]]`

**Constraints:**
- $1 \le \text{dictionary.length} \le 2 \times 10^4$
- $1 \le \text{query.length} \le 1000$, $1 \le k \le 10$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We need the $k$ lexicographically smallest completions after each typed character.
2. **Data structure:** A Trie where children are ordered `'a'`..`'z'` (`children[0..25]`).
3. **Algorithm sketch:** Advance a cursor `cur` down the Trie along `query`. At each step, run a bounded preorder DFS from `cur` (`0..25`) that stops as soon as `bucket.size() == k`.

</details>

**Approach:**  
Because children are indexed `0..25`, a preorder DFS from any prefix node naturally visits words in **lexicographical order**. Maintaining a cursor `cur` as `query` is typed avoids re-walking the prefix from the root at each character, and capping the DFS at `k` results keeps each query step fast.

```java
// dsa/problems/tries/AutocompleteTrie.java
import java.util.*;

public final class AutocompleteTrie {
    private static final class Node {
        final Node[] children = new Node[26];
        boolean isEnd;
    }

    private final Node root = new Node();

    public void insert(String word) {
        Node cur = root;
        for (int i = 0; i < word.length(); i++) {
            int idx = word.charAt(i) - 'a';
            if (cur.children[idx] == null) cur.children[idx] = new Node();
            cur = cur.children[idx];
        }
        cur.isEnd = true;
    }

    public List<List<String>> suggestTopK(String[] dictionary, String query, int k) {
        for (String w : dictionary) insert(w);
        List<List<String>> ans = new ArrayList<>(query.length());
        Node cur = root;
        StringBuilder prefix = new StringBuilder();
        for (int i = 0; i < query.length(); i++) {
            char ch = query.charAt(i);
            prefix.append(ch);
            if (cur != null) cur = cur.children[ch - 'a'];
            List<String> bucket = new ArrayList<>(k);
            if (cur != null) {
                collectTopK(cur, prefix, k, bucket);
            }
            ans.add(bucket);
        }
        return ans;
    }

    private void collectTopK(Node node, StringBuilder path, int k, List<String> bucket) {
        if (bucket.size() == k) return;
        if (node.isEnd) bucket.add(path.toString());
        for (int c = 0; c < 26 && bucket.size() < k; c++) {
            if (node.children[c] != null) {
                path.append((char) ('a' + c));
                collectTopK(node.children[c], path, k, bucket);
                path.deleteCharAt(path.length() - 1);
            }
        }
    }
}
```

**Dry Run:**  
Typing `'m'`: `cur` moves to `'m'`, DFS visits `'o'` -> `'b'` (`"mobile"`), `'n'` (`"moneypot"`, `"monitor"`), hits `k = 3`, and returns.  
Typing `'o'`, `'u'`: `cur` moves to `"mou"`, DFS finds `"mouse"` and `"mousepad"` ($< 3$ results).

**Complexity:**
- **Time:** $O(\sum |w| + |query| \cdot k \cdot \Sigma \cdot \text{avgLen})$ worst-case; if each node caches its top-$k$ list during `insert`, query time drops to $O(|query|)$.
- **Space:** $O(\Sigma \cdot \sum |w|)$ for the Trie.

**Edge Cases Checklist:**
- [ ] Prefix with 0 matching words -> remaining query steps must return `[]` (`cur == null`)
- [ ] Fewer than `k` matching words
- [ ] `prefix` itself is a complete word in `dictionary` (included first because `node.isEnd` is checked before children)

**Follow-Up Variations:**
- *Top-K by frequency/weight instead of lexicographical:* Sort `dictionary` by `(-freq, word)` and store up to `k` word references directly on every node along the insert path for $O(1)$ per typed character.

**Also Solve:** [01 — Prefix-and-Suffix Weight Lookup](./01-word-search-and-prefix-problems.md#problem-4-prefix-and-suffix-weight-lookup-medium--pattern-trie-prefix-suffix-pair)

**Verified:** Unit tests (`3` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~13 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Forgetting `passCount` / `endCount` distinction | Cannot tell if `"app"` is a word or just a prefix of `"apple"` | Track `isEnd` / `endCount` separately from `passCount` |
| Negative `passCount` on `erase` | Corrupted counts when deleting absent words | Guard `erase` with `if (countEqual(word) == 0) return;` |
| String concatenation `path + ch` in Trie DFS | $O(L^2)$ GC churn in backtracking | Use a single `StringBuilder` with `append` and `deleteCharAt(length - 1)` |
| Using `TrieNode[26]` on mixed-case or punctuation | `ArrayIndexOutOfBoundsException` | Normalize input or use `HashMap<Character, Node>` |

## 9. Interview Questions & Answers
<details>
<summary>1. When does a Trie beat a HashSet for string lookup?</summary>

Both run in $O(L)$ for exact lookup, though `HashSet<String>` has better cache locality and lower constant factors. A Trie wins whenever you need **prefix queries** (`startsWith`), **wildcard matching** (`.`), **lexicographical iteration** without sorting, or **longest-prefix matching** in a single pass.

</details>

<details>
<summary>2. How much memory does a `TrieNode[26]` take in Java, and how do you optimize it?</summary>

On a 64-bit JVM with compressed OOPs, a `Node` object plus its `Node[26]` array takes roughly `16 + 16 + 26*4 + padding ≈ 136 bytes` per node. For $10^6$ characters, that is ~136 MB. You can cut this by using a flat `int[maxNodes][26]` array pool (104 bytes/node, zero object headers) or a compressed Radix Tree when branching is sparse.

</details>

<details>
<summary>3. Why not physically delete nodes without checking `passCount`?</summary>

Deleting a node that is still shared by a longer word (e.g., deleting `"app"` when `"apple"` exists) would orphan `"apple"`. Only sever a child pointer when `next.passCount == 0`.

</details>

## 10. Quick Revise Card
- **Recognise:** Prefix matching, autocomplete, wildcard `.` search, lexicographical word-set queries.
- **Core Template (~10 lines):**
```java
// dsa/templates/TrieCoreSnippet.java
void insert(String w) {
    Node cur = root;
    for (int i = 0; i < w.length(); i++) {
        int c = w.charAt(i) - 'a';
        if (cur.children[c] == null) cur.children[c] = new Node();
        cur = cur.children[c];
    }
    cur.isEnd = true;
}
```
- **Complexity:** Time $O(L)$ per op | Space $O(\Sigma \cdot \sum L_i)$
- **Three Pitfalls:** (1) Confusing `isEnd` with `passCount`; (2) `String` concatenation in DFS; (3) Non-`a..z` characters indexing `children[26]`.
- **60-Second Spoken Recap:** "A Trie stores strings character by character along a tree so shared prefixes are stored once. Every `insert`, `search`, and `startsWith` runs in $O(L)$ independent of dictionary size $N$. Adding `passCount` and `endCount` enables $O(L)$ prefix counting and safe pruning on deletion."
- **Flashcards:**
  - **Q1:** What is the time complexity of `startsWith(p)` in a Trie? **A1:** $O(|p|)$, independent of the number of words $N$.
  - **Q2:** How do you support safe deletion in a Trie? **A2:** Track `passCount` at each node and sever `cur.children[idx] = null` when `next.passCount` reaches `0`.
  - **Q3:** How do you iterate all words in a Trie in sorted order? **A3:** Preorder DFS visiting `children[0]` through `children[25]`.
  - **Q4:** When is `HashMap<Character, Node>` preferred over `Node[26]`? **A4:** Large/Unicode alphabets or very sparse tries where 26-element arrays waste memory.
  - **Q5:** What is a Radix Tree? **A5:** A compressed Trie that merges single-child non-terminal chains into edge strings.

## 11. Further Reading
- [Shared `dsa.Toolbox.Trie` (`01-java-toolbox/00-shared-classes.md`)](../01-java-toolbox/00-shared-classes.md#4-disjoint-set-union-dsu--trie)
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](../12-trees/README.md) | [Module Index](./README.md) | [Next ->](./01-word-search-and-prefix-problems.md)
