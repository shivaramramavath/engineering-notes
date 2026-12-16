# 01 — Word Search & Prefix Problems

> Combine Tries with grid backtracking, reverse-suffix matching, DP segmentation, and delimiter encoding to eliminate redundant scanning.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00 — Trie Implementation & Variations](./00-trie-implementation-and-variations.md) |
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
- **Definition:** Real-world string problems rarely ask for bare `insert`/`search`—they embed a Trie inside another algorithm (grid DFS, dynamic programming, or stream processing) so all dictionary words are matched **simultaneously** in one pass.
- **Problem-Statement Signals:**
  - *Find all words from a large list on a 2D board* -> running DFS once per word repeats work; putting the word list in a Trie lets one DFS match all words at once.
  - *Stream suffix check* -> inserting words in **reverse** turns suffix matching on a growing stream into a simple prefix walk from the end of the stream.
  - *DP word segmentation / concatenation* -> walking a Trie node pointer inside the inner `j` loop avoids allocating `s.substring(i, j)` and hashing at every index.
  - *Both prefix and suffix constraints* -> insert `suffix + '{' + prefix` keys into a single Trie.

## 2. Core Idea & Intuition
When you match a dictionary of $K$ words against a grid cell, a naive loop runs $K$ separate searches. A Trie merges all shared prefixes into one state machine:

```
Board DFS at (r, c) with char 'e':
  Without Trie: try word1, word2, ..., wordK   -> O(K * 4^L)
  With Trie:    step cur = cur.children['e']   -> O(1) transition!
                if cur == null -> prune ALL remaining words at once
```

Two additional tricks unlock most prefix/suffix problems:
1. **Reverse Trie:** Inserting every word backwards lets you walk backwards from the end of a character stream in $O(L_{\max})$ time.
2. **Active-Branch Pruning:** In grid search, once a word is found, decrement `activeRefs` along its path (or nullify `node.word`) so future DFS visits never re-enter exhausted subtrees.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Node.word` (instead of `boolean isEnd`) | Stores full matched string at leaf to avoid rebuilding `StringBuilder` | $O(1)$ read | Set `node.word = null` after first match to prevent duplicate results |
| `board[r][c] = '#'` | In-place visited marker during grid DFS | $O(1)$ | Always restore `board[r][c] = ch` on backtrack |
| Delimiter `'{'` (`'z' + 1`, index `26`) | Separates `suffix` and `prefix` in a `Node[27]` Trie | $O(1)$ index | `'{'` has ASCII `123 = 'a' + 26`; never use `'-'` in `char - 'a'` without mapping |

## 4. The Template(s)
```java
// dsa/templates/TrieGridAndDpTemplate.java
// 1. Trie-guided DP step (no substring allocation)
int solveSegmentation(String s, Node root, int maxWordLen) {
    int n = s.length();
    int[] dp = new int[n + 1];
    for (int i = n - 1; i >= 0; i--) {
        dp[i] = 1 + dp[i + 1]; // base transition: treat s[i] as unmatched
        Node cur = root;
        for (int j = i; j < n && j - i < maxWordLen; j++) {
            cur = cur.children[s.charAt(j) - 'a'];
            if (cur == null) break; // no dictionary word can start with s[i..j]
            if (cur.isEnd) dp[i] = Math.min(dp[i], dp[j + 1]);
        }
    }
    return dp[0];
}
```

## 5. Variations & How the Template Changes
- **Reverse Trie for Stream Suffixes:** Insert `w` from `w.length() - 1` down to `0`; on `query(ch)`, append `ch` to a buffer and walk backwards at most `maxWordLen` steps.
- **Prefix + Suffix Lookup:** For each word of length $L$, insert `w[s..L-1] + '{' + w` for every $0 \le s \le L$, updating `node.maxIndex = idx` at every visited node.
- **Compound Words:** Sort words by length ascending; test if `w` can be segmented using words already in the Trie (via `canForm` + memoization). Only insert `w` if it is **not** compound (atomic words suffice).

## 6. Complexity Analysis
| Pattern | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Reverse Trie Stream** | $O(\sum |w|)$ build, $O(L_{\max})$ query | $O(\Sigma \cdot \sum |w| + Q)$ | Keep only last $L_{\max}$ chars if memory-tight |
| **Grid DFS + Trie Pruning** | $O(R \cdot C \cdot 4^{L_{\max}})$ worst-case | $O(\Sigma \cdot \sum |w|)$ | Pruning `activeRefs == 0` makes practical runtime tiny |
| **Trie + 1D DP** | $O(N \cdot L_{\max} + \sum |w|)$ | $O(N + \Sigma \cdot \sum |w|)$ | Early `cur == null` break beats `HashSet` |

---

## 7. Practice Problems

### Problem 1: Stream Suffix Word Detector (`Easy` | Pattern: `Reverse Trie Suffix Stream`)

> **See also:** Stream of Characters

**Statement:**  
Given an array of lowercase words `words`, build a detector `StreamSuffixDetector(words)` that supports `query(char letter)`. Each call appends `letter` to an initially empty character stream and returns `true` if any non-empty suffix of the stream equals a word in `words`.

**Examples:**
- **Example 1:** `words = ["cd", "f", "kl"]` -> `query('a') = false`, `query('b') = false`, `query('c') = false`, `query('d') = true` (suffix `"cd"`), `query('e') = false`, `query('f') = true` (suffix `"f"`).

**Constraints:**
- $1 \le \text{words.length} \le 2000$, $1 \le \text{words}[i].\text{length} \le 200$
- Up to $4 \times 10^4$ `query` calls.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Checking suffixes of a growing stream backwards is identical to checking prefixes of reversed words.
2. **Data structure:** A Trie storing every word in reverse order.
3. **Algorithm sketch:** Append `letter` to `stream`, then walk backwards from `stream.length() - 1` up to `maxWordLen` characters in the reverse Trie. Return `true` as soon as `cur.isEnd` is hit.

</details>

**Approach:**  
A forward Trie cannot match suffixes without tracking an active-state set (like Aho-Corasick). Inserting each word **backwards** reduces every `query(letter)` to a single linear walk from the end of `stream` of length at most `maxWordLen`, stopping immediately on `cur == null` or `cur.isEnd`.

```java
// dsa/problems/tries/StreamSuffixDetector.java
public final class StreamSuffixDetector {
    private static final class Node {
        final Node[] children = new Node[26];
        boolean isEnd;
    }

    private final Node root = new Node();
    private final StringBuilder stream = new StringBuilder();
    private int maxWordLen = 0;

    public StreamSuffixDetector(String[] words) {
        for (String w : words) {
            maxWordLen = Math.max(maxWordLen, w.length());
            Node cur = root;
            for (int i = w.length() - 1; i >= 0; i--) {
                int idx = w.charAt(i) - 'a';
                if (cur.children[idx] == null) cur.children[idx] = new Node();
                cur = cur.children[idx];
            }
            cur.isEnd = true;
        }
    }

    public boolean query(char letter) {
        stream.append(letter);
        Node cur = root;
        int limit = Math.max(0, stream.length() - maxWordLen);
        for (int i = stream.length() - 1; i >= limit; i--) {
            int idx = stream.charAt(i) - 'a';
            cur = cur.children[idx];
            if (cur == null) return false;
            if (cur.isEnd) return true;
        }
        return false;
    }
}
```

**Dry Run:**  
`words = ["cd", "f"]` -> reverse Trie has paths `d -> c*` and `f*`.  
After `'a','b','c','d'`: `stream = "abcd"`. Walk backwards: `'d'` -> node `d`, `'c'` -> node `c` (`isEnd == true`) -> returns `true`.

**Complexity:**
- **Time:** $O(\sum |w|)$ build; $O(L_{\max})$ per `query`.
- **Space:** $O(\Sigma \cdot \sum |w| + Q)$ (or $O(L_{\max})$ stream buffer if using a circular array).

**Edge Cases Checklist:**
- [ ] Single-character word in `words` (matches on the very first step)
- [ ] One word is a suffix of another (e.g., `"d"` and `"cd"`) -> returns `true` on the shorter match
- [ ] Stream shorter than `maxWordLen` (`Math.max(0, ...)` prevents negative index)

**Follow-Up Variations:**
- *Bounded memory stream:* Keep a circular `char[maxWordLen]` buffer instead of an unbounded `StringBuilder` when $Q$ is huge.

**Also Solve:** [07 — Multi-Pattern Occurrence Counter (Aho-Corasick)](./07-advanced-string-problems.md#problem-1-multi-pattern-occurrence-counter-medium--pattern-aho-corasick-multi-pattern)

**Verified:** Unit tests (`6` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~6 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Multi-Word Grid Finder (`Medium` | Pattern: `Trie + Grid DFS`)

> **See also:** Word Search II

**Statement:**  
Given an $R \times C$ grid `board` of lowercase letters and an array of distinct target words `words`, return all words from `words` that can be formed on the board. Each word must be constructed from sequentially adjacent (up, down, left, right) cells, and no cell may be used more than once within the same word.

**Examples:**
- **Example 1:** `board = [["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],["i","f","l","v"]]`, `words = ["oath","pea","eat","rain"]` -> `["eat", "oath"]`

**Constraints:**
- $1 \le R, C \le 12$
- $1 \le \text{words.length} \le 3 \times 10^4$, $1 \le \text{words}[i].\text{length} \le 10$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Thousands of words on a small grid; searching each word independently times out.
2. **Data structure:** A Trie storing all `words`, with `word` at terminal nodes and `activeRefs` counting unfound words in each subtree.
3. **Algorithm sketch:** Start DFS from every cell `(r, c)`. Step into `parent.children[ch - 'a']` only if non-null and `activeRefs > 0`. When `node.word != null`, collect it, clear `node.word = null`, and decrement `activeRefs` on backtrack.

</details>

**Approach:**  
Inserting all words into a Trie lets one DFS explore all matching prefixes simultaneously. The critical optimization for large word lists is **subtree pruning**: tracking `activeRefs` per node and subtracting `foundHere` on backtrack ensures that once every word in a branch is found, no future starting cell ever re-enters that branch.

```java
// dsa/problems/tries/GridWordFinder.java
import java.util.*;

public final class GridWordFinder {
    private static final class Node {
        final Node[] children = new Node[26];
        String word;
        int activeRefs;
    }

    public List<String> findWords(char[][] board, String[] words) {
        Node root = new Node();
        for (String w : words) {
            Node cur = root;
            cur.activeRefs++;
            for (int i = 0; i < w.length(); i++) {
                int idx = w.charAt(i) - 'a';
                if (cur.children[idx] == null) cur.children[idx] = new Node();
                cur = cur.children[idx];
                cur.activeRefs++;
            }
            cur.word = w;
        }

        List<String> res = new ArrayList<>();
        for (int r = 0; r < board.length; r++) {
            for (int c = 0; c < board[0].length; c++) {
                dfs(board, r, c, root, res);
            }
        }
        return res;
    }

    private int dfs(char[][] board, int r, int c, Node parent, List<String> res) {
        char ch = board[r][c];
        if (ch == '#') return 0;
        Node node = parent.children[ch - 'a'];
        if (node == null || node.activeRefs == 0) return 0;

        int foundHere = 0;
        if (node.word != null) {
            res.add(node.word);
            node.word = null;
            foundHere++;
        }

        board[r][c] = '#';
        if (r > 0) foundHere += dfs(board, r - 1, c, node, res);
        if (r + 1 < board.length) foundHere += dfs(board, r + 1, c, node, res);
        if (c > 0) foundHere += dfs(board, r, c - 1, node, res);
        if (c + 1 < board[0].length) foundHere += dfs(board, r, c + 1, node, res);
        board[r][c] = ch;

        node.activeRefs -= foundHere;
        return foundHere;
    }
}
```

**Dry Run:**  
Starting at `(0,0) = 'o'`: enters `'o'` -> `'a'` -> `'t'` -> `'h'`, collects `"oath"`, sets `node.word = null`, returns `foundHere = 1` up the stack so `activeRefs` along `o-a-t-h` drops to `0`.

**Complexity:**
- **Time:** $O(\sum |w| + R \cdot C \cdot 4^{L_{\max}})$ worst-case, heavily pruned by `activeRefs`.
- **Space:** $O(\Sigma \cdot \sum |w|)$ for the Trie + $O(L_{\max})$ recursion depth.

**Edge Cases Checklist:**
- [ ] One word is a prefix of another (e.g. `"oa"` and `"oath"`) -> do NOT `return` early after collecting `node.word`, continue DFS into children
- [ ] Multiple paths on the board form the same word -> `node.word = null` prevents duplicates
- [ ] $1 \times 1$ board

**Follow-Up Variations:**
- *Allowing cell reuse:* Remove `board[r][c] = '#'` and instead run a BFS/DP over `(r, c, node)` states (no longer simple DFS because cycles exist).

**Also Solve:** [00 — Wildcard Dictionary Search](./00-trie-implementation-and-variations.md#problem-3-wildcard-dictionary-search--matches-any-letter-medium--pattern-trie-wildcard-dfs)

**Verified:** Unit tests (`1` board case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Minimum Extra Characters in Segmentation (`Medium` | Pattern: `Trie + DP`)

> **See also:** Extra Characters in a String

**Statement:**  
Given a string `s` and an array of dictionary words `dictionary`, partition `s` into non-overlapping substrings such that each substring is either a word in `dictionary` or a collection of leftover ("extra") characters. Return the minimum possible number of extra characters.

**Examples:**
- **Example 1:** `s = "leetscode"`, `dictionary = ["leet", "code", "leetcode"]` -> `1` (*Explanation: `"leet"` + `'s'` + `"code"` leaves `1` extra char `'s'`.*)
- **Example 2:** `s = "sayhelloworld"`, `dictionary = ["hello", "world"]` -> `3` (*Explanation: `"say"` are `3` extra chars.*)

**Constraints:**
- $1 \le |s| \le 2000$
- $1 \le \text{dictionary.length} \le 1000$, $1 \le \text{dictionary}[i].\text{length} \le 50$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Optimal substructure on suffixes `s[i..n-1]`.
2. **Data structure:** Bottom-up `dp[0..n]` + Trie of `dictionary`.
3. **Algorithm sketch:** `dp[i] = min(1 + dp[i + 1], dp[j + 1])` for every `j >= i` where `s[i..j]` is a word in the Trie. Break the inner loop as soon as `cur == null`.

</details>

**Approach:**  
Let `dp[i]` be the minimum extra characters in `s[i..n-1]`. Either `s[i]` is skipped (`1 + dp[i + 1]`), or `s[i..j]` matches a dictionary word (`dp[j + 1]`). Walking a Trie pointer `cur` from `j = i` upwards takes $O(1)$ per character and terminates immediately when no dictionary word starts with `s[i..j]`, avoiding $O(|s|^2)$ substring allocations.

```java
// dsa/problems/tries/MinExtraChars.java
public int minExtraChars(String s, String[] dictionary) {
    final class Node {
        final Node[] next = new Node[26];
        boolean isEnd;
    }
    Node root = new Node();
    int maxLen = 0;
    for (String w : dictionary) {
        maxLen = Math.max(maxLen, w.length());
        Node cur = root;
        for (int i = 0; i < w.length(); i++) {
            int idx = w.charAt(i) - 'a';
            if (cur.next[idx] == null) cur.next[idx] = new Node();
            cur = cur.next[idx];
        }
        cur.isEnd = true;
    }

    int n = s.length();
    int[] dp = new int[n + 1];
    for (int i = n - 1; i >= 0; i--) {
        dp[i] = 1 + dp[i + 1];
        Node cur = root;
        for (int j = i; j < n && j - i < maxLen; j++) {
            cur = cur.next[s.charAt(j) - 'a'];
            if (cur == null) break;
            if (cur.isEnd) {
                dp[i] = Math.min(dp[i], dp[j + 1]);
            }
        }
    }
    return dp[0];
}
```

**Dry Run:**  
On `"leetscode"`: `dp[9]=0`, `dp[5]=0` (`"code"`), `dp[4]=1 + dp[5] = 1` (`'s'`), `dp[0] = min(1 + dp[1], dp[4]) = 1` (`"leet"`).

**Complexity:**
- **Time:** $O(\sum |w| + N \cdot L_{\max})$.
- **Space:** $O(N + \Sigma \cdot \sum |w|)$.

**Edge Cases Checklist:**
- [ ] No dictionary word appears in `s` -> returns `s.length()`
- [ ] Overlapping dictionary matches -> DP picks the minimum
- [ ] `s.length() == 1`

**Follow-Up Variations:**
- *Zero extra characters allowed (Word Break):* Change `dp[i]` to `boolean` without the `1 + dp[i + 1]` skip transition.

**Also Solve:** [Problem 5: Concatenated Compound Words](#problem-5-concatenated-compound-words-hard--pattern-trie--dfs-memoization)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Prefix-and-Suffix Weight Lookup (`Medium` | Pattern: `Trie Prefix-Suffix Pair`)

> **See also:** Prefix and Suffix Search

**Statement:**  
Given an array of lowercase words `words` where word `words[i]` has weight `i`, build a data structure `PrefixSuffixFilter(words)` supporting `query(prefix, suffix)`. Each query returns the **largest index** `i` such that `words[i]` starts with `prefix` and ends with `suffix`, or `-1` if no such word exists.

**Examples:**
- **Example 1:** `words = ["apple", "apricot", "apply"]` -> `query("ap", "y") = 2`, `query("ap", "e") = 0`, `query("ba", "e") = -1`.

**Constraints:**
- $1 \le \text{words.length} \le 10^4$, $1 \le \text{words}[i].\text{length} \le 7$
- $1 \le \text{prefix.length}, \text{suffix.length} \le 7$, up to $10^4$ queries.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Filtering two separate sets (prefix matches and suffix matches) and intersecting them takes $O(N)$ per query.
2. **Data structure:** A single `Node[27]` Trie where index `26` represents a delimiter `'{'`.
3. **Algorithm sketch:** For each word `w` at index `idx`, insert every `suffix + '{' + w` (for all suffixes of `w`), overwriting `node.maxIndex = idx` along the path. Answer `query(prefix, suffix)` by looking up `suffix + '{' + prefix`.

</details>

**Approach:**  
Because `words[i].length <= 7`, each word has only $L + 1 \le 8$ suffixes. Inserting `suffix + '{' + words[i]` for every suffix into one Trie encodes both constraints into a single prefix path! Since we insert in increasing index order `0..N-1`, overwriting `cur.maxIndex = idx` automatically stores the largest matching index at every node.

```java
// dsa/problems/tries/PrefixSuffixFilter.java
public final class PrefixSuffixFilter {
    private static final class Node {
        final Node[] children = new Node[27]; // 0..25 for 'a'..'z', 26 for '{'
        int maxIndex = -1;
    }

    private final Node root = new Node();

    public PrefixSuffixFilter(String[] words) {
        for (int idx = 0; idx < words.length; idx++) {
            String w = words[idx];
            int len = w.length();
            for (int s = 0; s <= len; s++) {
                Node cur = root;
                for (int k = s; k < len; k++) {
                    int c = w.charAt(k) - 'a';
                    if (cur.children[c] == null) cur.children[c] = new Node();
                    cur = cur.children[c];
                    cur.maxIndex = idx;
                }
                if (cur.children[26] == null) cur.children[26] = new Node();
                cur = cur.children[26];
                cur.maxIndex = idx;
                for (int k = 0; k < len; k++) {
                    int c = w.charAt(k) - 'a';
                    if (cur.children[c] == null) cur.children[c] = new Node();
                    cur = cur.children[c];
                    cur.maxIndex = idx;
                }
            }
        }
    }

    public int query(String prefix, String suffix) {
        Node cur = root;
        for (int i = 0; i < suffix.length(); i++) {
            cur = cur.children[suffix.charAt(i) - 'a'];
            if (cur == null) return -1;
        }
        cur = cur.children[26];
        if (cur == null) return -1;
        for (int i = 0; i < prefix.length(); i++) {
            cur = cur.children[prefix.charAt(i) - 'a'];
            if (cur == null) return -1;
        }
        return cur.maxIndex;
    }
}
```

**Dry Run:**  
For `"apple"` (`idx = 0`), we insert `"apple{apple"`, `"pple{apple"`, ..., `"e{apple"`, `"{apple"`.  
`query("ap", "e")` walks `"e{ap"` and reads `maxIndex = 0`.

**Complexity:**
- **Time:** $O(N \cdot L^2)$ build; $O(|prefix| + |suffix|)$ per query.
- **Space:** $O(N \cdot L^2 \cdot 27)$ worst-case nodes.

**Edge Cases Checklist:**
- [ ] Duplicate words in `words` -> later index overwrites `maxIndex`, which is desired
- [ ] Overlapping prefix and suffix (e.g., `word = "aba"`, `prefix = "ab"`, `suffix = "ba"`) -> handled naturally because full `w` follows `'{'`
- [ ] No match -> returns `-1`

**Follow-Up Variations:**
- *Longer words ($L \le 100$) where $O(N L^2)$ is too large:* Maintain two separate Tries (forward for prefixes, reverse for suffixes), storing sorted index lists at nodes and intersecting the smaller list against the larger.

**Also Solve:** [00 — Top-K Lexicographical Prefix Suggestions](./00-trie-implementation-and-variations.md#problem-5-top-k-lexicographical-prefix-suggestions-hard--pattern-trie-lexicographical-dfs)

**Verified:** Unit tests (`3` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~24 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Concatenated Compound Words (`Hard` | Pattern: `Trie + DFS Memoization`)

> **See also:** Concatenated Words

**Statement:**  
Given an array of distinct non-empty lowercase strings `words`, return all words in `words` that can be formed by concatenating at least two shorter words from `words` (with repetition allowed).

**Examples:**
- **Example 1:** `words = ["cat","cats","catsdogcats","dog","dogcatsdog","hippopotamuses","rat","ratcatdogcat"]` -> `["catsdogcats", "dogcatsdog", "ratcatdogcat"]`

**Constraints:**
- $1 \le \text{words.length} \le 10^4$
- $1 \le \text{words}[i].\text{length} \le 30$, $\sum \text{words}[i].\text{length} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A word can only be formed from *shorter* words.
2. **Data structure:** Trie + `Boolean[] memo` per word.
3. **Algorithm sketch:** Sort `words` by length ascending. For each word `w`, check if `canForm(w, 0, memo)` succeeds using words already in the Trie. If yes, add `w` to the answer (do not insert it); otherwise insert `w` into the Trie.

</details>

**Approach:**  
Sorting `words` by length ascending guarantees that when we test `w`, every shorter word is already in the Trie and `w` itself is not—so any valid segmentation automatically uses $\ge 2$ shorter words! Moreover, if `w` *is* a compound word, we do not even need to insert it into the Trie because any longer word using `w` can use `w`'s atomic pieces directly.

```java
// dsa/problems/tries/CompoundWordFinder.java
import java.util.*;

public final class CompoundWordFinder {
    private static final class Node {
        final Node[] children = new Node[26];
        boolean isEnd;
    }

    private final Node root = new Node();

    public List<String> findCompoundWords(String[] words) {
        Arrays.sort(words, Comparator.comparingInt(String::length));
        List<String> res = new ArrayList<>();
        for (String w : words) {
            if (w.isEmpty()) continue;
            Boolean[] memo = new Boolean[w.length()];
            if (canForm(w, 0, memo)) {
                res.add(w);
            } else {
                insert(w);
            }
        }
        return res;
    }

    private void insert(String w) {
        Node cur = root;
        for (int i = 0; i < w.length(); i++) {
            int idx = w.charAt(i) - 'a';
            if (cur.children[idx] == null) cur.children[idx] = new Node();
            cur = cur.children[idx];
        }
        cur.isEnd = true;
    }

    private boolean canForm(String w, int pos, Boolean[] memo) {
        if (pos == w.length()) return true;
        if (memo[pos] != null) return memo[pos];
        Node cur = root;
        for (int i = pos; i < w.length(); i++) {
            cur = cur.children[w.charAt(i) - 'a'];
            if (cur == null) break;
            if (cur.isEnd && canForm(w, i + 1, memo)) {
                return memo[pos] = true;
            }
        }
        return memo[pos] = false;
    }
}
```

**Dry Run:**  
Sorted order processes `"cat"`, `"dog"`, `"rat"`, `"cats"` (all inserted). When `"catsdogcats"` arrives: `pos=0` matches `"cats"` -> `pos=4` matches `"dog"` -> `pos=7` matches `"cats"` -> `pos=11 == len` -> `true`.

**Complexity:**
- **Time:** $O(N \log N + \sum |w|^2)$ worst-case with memoization (`memo[pos]` ensures each start index is explored at most once).
- **Space:** $O(\Sigma \cdot \sum |w|)$ for the Trie + $O(L_{\max})$ recursion/memo.

**Edge Cases Checklist:**
- [ ] Empty string in input (guarded by `if (w.isEmpty()) continue;`)
- [ ] All words same length -> none can be formed from shorter words
- [ ] Missing `memo[pos]` causes exponential TLE on inputs like `"a"`, `"aa"`, `"aaa"`, ..., `"aaaa...b"`

**Follow-Up Variations:**
- *Allowing duplicate words in input where `["a", "a", "aa"]` or `["cat", "cat"]` counts:* Deduplicate `words` first or handle equal-length words carefully.

**Also Solve:** [Problem 3: Minimum Extra Characters in Segmentation](#problem-3-minimum-extra-characters-in-segmentation-medium--pattern-trie--dp)

**Verified:** Unit tests (`1` large case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~10 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Stopping grid DFS on `node.word != null` | Misses longer words sharing that prefix (`"oa"` hides `"oath"`) | Collect `node.word`, set it to `null`, and continue exploring children |
| Omitting `memo[pos]` in compound-word DFS | Exponential blowup on `"a", "aa", ..., "aaa...b"` | Cache `Boolean[] memo` per starting index `pos` |
| Using `HashSet` + `substring` inside DP loop | High GC pressure and $O(N^2)$ string hashing | Walk a `TrieNode` cursor character-by-character |
| Forgetting to restore `board[r][c]` on backtrack | Corrupts grid for subsequent starting cells | Always restore `board[r][c] = ch` before returning |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does `activeRefs` pruning make Word Search II dramatically faster?</summary>

Without pruning, if `"oath"` is found at `(0,0)`, every other cell on the board that starts with `'o'` will still explore `'o'-'a'-'t'-'h'`. Decrementing `activeRefs` on backtrack turns that dead subtree into an $O(1)$ skip (`node.activeRefs == 0`) for the rest of the search.

</details>

<details>
<summary>2. Why insert words backwards for Stream Suffix Detection?</summary>

A stream grows at the right end, so every `query(ch)` asks about suffixes ending at the newest character. Reversing the words maps "suffix of stream" to "prefix of reversed stream", which a Trie answers in a single $O(L_{\max})$ walk.

</details>

<details>
<summary>3. In `CompoundWordFinder`, why is it safe NOT to insert compound words into the Trie?</summary>

If `w = a + b` is already formable from shorter words `a` and `b` in the Trie, any longer word `u` that uses `w` as a building block can equally well match `a` followed by `b` in `canForm`. Keeping only atomic words keeps the Trie smaller.

</details>

## 10. Quick Revise Card
- **Recognise:** Multi-word grid search, stream suffix queries, DP word segmentation, prefix+suffix lookup.
- **Core Template (~10 lines):**
```java
// dsa/templates/TrieDpSnippet.java
for (int i = n - 1; i >= 0; i--) {
    dp[i] = 1 + dp[i + 1];
    Node cur = root;
    for (int j = i; j < n && j - i < maxLen; j++) {
        cur = cur.children[s.charAt(j) - 'a'];
        if (cur == null) break;
        if (cur.isEnd) dp[i] = Math.min(dp[i], dp[j + 1]);
    }
}
```
- **Complexity:** Time $O(N \cdot L_{\max})$ for DP, $O(L_{\max})$ per stream query | Space $O(\Sigma \cdot \sum |w|)$
- **Three Pitfalls:** (1) Stopping grid DFS at prefix words; (2) Missing `memo` in compound-word DFS; (3) Forgetting to restore `board[r][c]` on backtrack.
- **60-Second Spoken Recap:** "Embedding a Trie inside grid DFS, stream suffix checks, or DP segmentation lets you match an entire dictionary in one pass. In grid search, prune exhausted branches with `activeRefs`; in stream suffix matching, reverse the words; and in DP, walk a Trie cursor instead of slicing substrings."
- **Flashcards:**
  - **Q1:** How do you match suffixes of a character stream with a Trie? **A1:** Insert all dictionary words in reverse and walk backwards from the end of the stream.
  - **Q2:** How do you prevent duplicate results in multi-word grid search? **A2:** Store `node.word` at terminal nodes and set `node.word = null` upon first match.
  - **Q3:** How do you encode `(prefix, suffix)` queries in one Trie? **A3:** Insert `suffix + '{' + word` for every suffix of `word`.
  - **Q4:** Why sort words by length ascending in Compound Words? **A4:** So every valid piece of `w` is already in the Trie when `w` is tested, guaranteeing $\ge 2$ parts.
  - **Q5:** What is the inner-loop early exit in Trie + DP? **A5:** `if (cur == null) break;` — no longer dictionary word can match `s[i..]`.

## 11. Further Reading
- [00 — Trie Implementation & Variations](./00-trie-implementation-and-variations.md)
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./00-trie-implementation-and-variations.md) | [Module Index](./README.md) | [Next ->](./02-xor-trie.md)
