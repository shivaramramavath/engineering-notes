# Grid & Word Search Backtracking

> Explore 4-directional grid paths with in-place sentinel marking (`'#'` / `-1` / `0`), frequency pre-checks, Hamiltonian cell counting, and Trie-guided multi-word pruning.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [01-subsets-permutations-and-combinations](./01-subsets-permutations-and-combinations.md), [13-tries-and-string-structures](../13-tries-and-string-structures/README.md) |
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
- **Definition:** Grid backtracking searches for simple paths (visiting each cell at most once along the current path) on an $M \times N$ matrix, restoring the cell's visited state when returning so sibling paths can reuse it.
- **Problem-Statement Signals:**
  - *"Find a word / all paths / max-value path without revisiting cells"* -> grid DFS with **unmarking** (`board[r][c] = saved`) on return. (Contrast with standard graph BFS/DFS reachability, where `visited` is never cleared!)
  - *"Search a dictionary of $W$ words on one board"* -> build a **Trie** of `words` and walk board + Trie simultaneously.

## 2. Core Idea & Intuition
In-place sentinel marking saves allocating a `boolean[m][n]` array:
1. Save `char saved = board[r][c];`
2. Mark `board[r][c] = '#';` (or `0` / `-1` for `int[][]` grids)
3. Explore 4 neighbors `(r±1, c)`, `(r, c±1)`
4. Restore `board[r][c] = saved;`

When searching many words simultaneously, a **Trie with `passCount`** lets you prune exhausted branches in $O(1)$ as soon as all words in a subtrie have been found (`child.passCount == 0`).

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `DR`, `DC` direction arrays | Clean 4-way loop `{1, 0, 0, -1}` (`D, L, R, U`) | $O(1)$ | Order `D, L, R, U` automatically yields lexicographical path order |
| In-place sentinel `'#'` / `-1` | $O(1)$ extra visited space | $O(1)$ | Must restore **before** returning `true` or `false` if caller inspects the grid |
| `TrieNode` with `passCount` | Multi-word prefix pruning | $O(1)$ per step | Decrement `passCount` as words are found so matched subtrees aren't re-explored |

## 4. The Template(s)
```java
// dsa/templates/GridBacktrackTemplate.java
public final class GridBacktrackTemplate {
    private GridBacktrackTemplate() {}

    private static final int[] DR = {1, 0, 0, -1};
    private static final int[] DC = {0, -1, 1, 0};

    public static boolean dfsGrid(char[][] board, int r, int c, String word, int idx) {
        if (idx == word.length()) return true;
        if (r < 0 || r >= board.length || c < 0 || c >= board[0].length) return false;
        if (board[r][c] != word.charAt(idx)) return false;

        char saved = board[r][c];
        board[r][c] = '#';
        boolean ok = false;
        for (int d = 0; d < 4; d++) {
            if (dfsGrid(board, r + DR[d], c + DC[d], word, idx + 1)) {
                ok = true;
                break;
            }
        }
        board[r][c] = saved; // always restore!
        return ok;
    }
}
```

## 5. Variations & How the Template Changes
- **Lexicographical Paths (`Rat in a Maze`):** Iterate directions in `'D', 'L', 'R', 'U'` alphabetical order with a `StringBuilder` path.
- **Max-Sum Path (`Path with Maximum Gold`):** Return `val + max(4 neighbors)` and set `grid[r][c] = 0` temporarily.
- **Hamiltonian Path Count (`Unique Paths III`):** Count total walkable cells `toVisit` upfront; only count `1` at the target cell when `rem == 0`.
- **Multi-Word Search (`Word Search II`):** Replace `word.charAt(idx)` with `TrieNode` transitions and prune `child.passCount == 0`.

## 6. Complexity Analysis
| Problem | Time | Space (Aux) | Notes |
| :--- | :---: | :---: | :--- |
| **Single Word Search** | $O(M \cdot N \cdot 3^L)$ | $O(L)$ | Branching factor is $3$ after the first cell (cannot go back to parent) |
| **Trie Word Search** | $O(M \cdot N \cdot 3^{L_{\max}})$ | $O(\sum |w|)$ | Single board pass shared across all dictionary words |

## 7. Practice Problems

### Problem 1: Word Search in Character Grid (`Easy` | Pattern: `Grid Path Existence`)

> **See also:** LeetCode 79 — Word Search

**Statement:**  
Given an $m \times n$ grid of characters `board` and a string `word`, return `true` if `word` can be formed by sequentially adjacent (horizontally or vertically) cells without using any cell more than once.

**Examples:**
- **Example 1:** `board = [['A','B','C','E'],['S','F','C','S'],['A','D','E','E']], word = "ABCCED"` -> `true`
- **Example 2:** `board = same, word = "ABCB"` -> `false`

**Constraints:**
- $1 \le m, n \le 6$, $1 \le \text{word.length()} \le 15$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Try starting DFS from every cell matching `word.charAt(0)`.
2. **Data structure:** In-place `'#'` sentinel + 128-char frequency pre-check.
3. **Algorithm sketch:** Before DFS, verify `board` has at least as many of each character as `word`. Then DFS with `board[r][c] = '#'` and restore `board[r][c] = saved`.

</details>

**Approach:**  
A quick character-frequency check rejects impossible queries in $O(MN + L)$ before any exponential DFS runs. Restoring `board[r][c] = saved` even when `found == true` keeps the caller's input grid intact.

```java
// dsa/problems/Recursion/WordSearchGrid.java
public static boolean exist(char[][] board, String word) {
    int m = board.length, n = board[0].length;
    if (word.length() > m * n) return false;
    int[] freq = new int[128];
    for (char[] row : board) for (char c : row) freq[c]++;
    for (int i = 0; i < word.length(); i++) {
        if (--freq[word.charAt(i)] < 0) return false;
    }
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (board[r][c] == word.charAt(0) && dfsWord(board, r, c, word, 0)) {
                return true;
            }
        }
    }
    return false;
}

private static boolean dfsWord(char[][] board, int r, int c, String word, int idx) {
    if (idx == word.length()) return true;
    if (r < 0 || r >= board.length || c < 0 || c >= board[0].length) return false;
    if (board[r][c] != word.charAt(idx)) return false;
    char saved = board[r][c];
    board[r][c] = '#';
    boolean found = dfsWord(board, r + 1, c, word, idx + 1)
                 || dfsWord(board, r - 1, c, word, idx + 1)
                 || dfsWord(board, r, c + 1, word, idx + 1)
                 || dfsWord(board, r, c - 1, word, idx + 1);
    board[r][c] = saved;
    return found;
}
```

**Dry Run:**  
`"ABCCED"` starts at `(0,0)` -> `'A'#'` -> `(0,1) 'B'#'` -> `(0,2) 'C'#'` -> `(1,2) 'C'#'` -> `(2,2) 'E'#'` -> `(2,1) 'D'#'` -> `idx == 6` returns `true` and restores all `'#'`.

**Complexity:**
- **Time:** $O(M \cdot N \cdot 3^L)$ worst case.
- **Space:** $O(L)$ recursion stack.

**Edge Cases Checklist:**
- [ ] `word.length() > m * n` -> `false`
- [ ] `1 x 1` grid with 1-char word

**Follow-Up Variations:**
- *Reverse heuristic:* If `word` starts with a frequent character and ends with a rare one, reverse `word` before searching.

**Also Solve:** [Problem 5: Multi-Word Dictionary Search on Board](#problem-5-multi-word-dictionary-search-on-board-hard--pattern-trie--grid-backtracking)

**Verified:** Unit tests (`3` cases) + randomized grid-restoration stress test (`2,000` cases, seed `42`) + max-constraint timing (`6x6`, `~10.43 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Rat in a Maze All Paths (`Medium` | Pattern: `Lexicographical Grid Paths`)

**Statement:**  
Given an $n \times n$ binary grid where `1` is an open cell and `0` is blocked, find all simple paths from `(0, 0)` to `(n - 1, n - 1)` using moves `'D'`, `'L'`, `'R'`, `'U'`, returned in **lexicographical order**.

**Examples:**
- **Example 1:** `grid = [[1,0,0,0],[1,1,0,1],[1,1,0,0],[0,1,1,1]]` -> `["DDRDRR", "DRDDRR"]`
- **Example 2:** `grid = [[1,0],[0,0]]` -> `[]`

**Constraints:**
- $1 \le n \le 5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Trying `'D'`, `'L'`, `'R'`, `'U'` in alphabetical order produces sorted output without a post-sort.
2. **Data structure:** `boolean[][] vis` + `StringBuilder path`.
3. **Algorithm sketch:** Guard `grid[0][0] == 0 || grid[n - 1][n - 1] == 0`, mark `vis[0][0] = true`, and explore `D, L, R, U` with `append`/`deleteCharAt`.

</details>

**Approach:**  
Ordering the direction arrays `D < L < R < U` guarantees the DFS visits paths in exact dictionary order, eliminating an $O(P \log P)$ sort at the end.

```java
// dsa/problems/Recursion/RatInMaze.java
private static final int[] DR = {1, 0, 0, -1};
private static final int[] DC = {0, -1, 1, 0};
private static final char[] DCH = {'D', 'L', 'R', 'U'};

public static List<String> findMazePaths(int[][] grid) {
    int n = grid.length;
    List<String> res = new ArrayList<>();
    if (n == 0 || grid[0][0] == 0 || grid[n - 1][n - 1] == 0) return res;
    boolean[][] vis = new boolean[n][n];
    vis[0][0] = true;
    dfsMaze(grid, 0, 0, n, vis, new StringBuilder(), res);
    return res;
}

private static void dfsMaze(int[][] grid, int r, int c, int n, boolean[][] vis,
                            StringBuilder path, List<String> res) {
    if (r == n - 1 && c == n - 1) {
        res.add(path.toString());
        return;
    }
    for (int d = 0; d < 4; d++) {
        int nr = r + DR[d], nc = c + DC[d];
        if (nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] == 1 && !vis[nr][nc]) {
            vis[nr][nc] = true;
            path.append(DCH[d]);
            dfsMaze(grid, nr, nc, n, vis, path, res);
            path.deleteCharAt(path.length() - 1);
            vis[nr][nc] = false;
        }
    }
}
```

**Dry Run:**  
At `(0, 0)`, `'D'` goes to `(1, 0)`, `'L'`/`'U'` out-of-bounds, `'R'` blocked. Eventually reaches `(3, 3)` with `"DDRDRR"` before `"DRDDRR"`.

**Complexity:**
- **Time:** $O(3^{n^2})$ worst case (all-1s grid).
- **Space:** $O(n^2)$ for `vis` and `path`.

**Edge Cases Checklist:**
- [ ] Start or destination cell is `0` -> `[]`
- [ ] `1 x 1` grid with `[[1]]` -> `[""]`

**Follow-Up Variations:**
- *Shortest path only:* Use BFS in $O(n^2)$ instead of backtracking.

**Also Solve:** [Problem 3: Maximum Gold Path in Grid](#problem-3-maximum-gold-path-in-grid-medium--pattern-grid-max-collect-backtracking)

**Verified:** Unit tests (`1` case) + randomized lexicographical-order stress test (`2,000` cases, seed `42`) + max-constraint timing (`4x4` all-open `184` paths, `~0.10 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Maximum Gold Path in Grid (`Medium` | Pattern: `Grid Max-Collect Backtracking`)

> **See also:** LeetCode 1219 — Path with Maximum Gold

**Statement:**  
In an $m \times n$ `grid`, each cell holds an integer amount of gold (`0` means empty/impassable). You may start and stop at any cell with gold, moving 4-directionally to cells with $> 0$ gold without revisiting any cell. Return the maximum total gold collectible.

**Examples:**
- **Example 1:** `grid = [[0,6,0],[5,8,7],[0,9,0]]` -> `24` (*Explanation: `9 -> 8 -> 7` = 24.*)
- **Example 2:** `grid = [[1,0,7],[2,0,6],[3,4,5]]` -> `28` (*Explanation: `1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7` = 28.*)

**Constraints:**
- $1 \le m, n \le 15$, at most $25$ cells contain gold

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Try starting at every non-zero cell; temporarily zero out `grid[r][c]` while exploring.
2. **Data structure:** In-place `grid[r][c] = 0` sentinel.
3. **Algorithm sketch:** `dfsGold(r, c)` returns `0` if out-of-bounds or `0`; otherwise saves `val`, sets `0`, takes `max` over 4 neighbors, restores `val`, and returns `val + bestNext`.

</details>

**Approach:**  
Setting `grid[r][c] = 0` simultaneously marks the cell as visited and impassable, reusing the base-case check `grid[r][c] == 0`.

```java
// dsa/problems/Recursion/MaxGoldPath.java
public static int getMaximumGold(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int best = 0;
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (grid[r][c] > 0) {
                best = Math.max(best, dfsGold(grid, r, c));
            }
        }
    }
    return best;
}

private static int dfsGold(int[][] grid, int r, int c) {
    if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] == 0) {
        return 0;
    }
    int val = grid[r][c];
    grid[r][c] = 0;
    int bestNext = 0;
    bestNext = Math.max(bestNext, dfsGold(grid, r + 1, c));
    bestNext = Math.max(bestNext, dfsGold(grid, r - 1, c));
    bestNext = Math.max(bestNext, dfsGold(grid, r, c + 1));
    bestNext = Math.max(bestNext, dfsGold(grid, r, c - 1));
    grid[r][c] = val;
    return val + bestNext;
}
```

**Dry Run:**  
Starting at `(2, 1)` (`9`): visits `(1, 1)` (`8`), branches to `6` (`14`), `5` (`13`), `7` (`15` -> total `24`). Restores `8` and `9`.

**Complexity:**
- **Time:** $O(G \cdot 3^G)$ where $G \le 25$ is the number of gold cells.
- **Space:** $O(G)$ recursion stack.

**Edge Cases Checklist:**
- [ ] All zeros -> `0`
- [ ] Single non-zero cell

**Follow-Up Variations:**
- *Total-gold upper-bound prune:* Precompute component sums; if `curSum + remainingComponentGold <= best`, prune.

**Also Solve:** [Problem 4: Count Paths Visiting Every Open Cell Once](#problem-4-count-paths-visiting-every-open-cell-once-medium--pattern-hamiltonian-grid-path)

**Verified:** Unit tests (`1` case) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`3x4` full grid, `~0.06 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Count Paths Visiting Every Open Cell Once (`Medium` | Pattern: `Hamiltonian Grid Path`)

> **See also:** LeetCode 980 — Unique Paths III

**Statement:**  
On an $m \times n$ grid: `1` is the start cell, `2` is the end cell, `0` is an empty cell to walk over, and `-1` is an obstacle. Return the number of 4-directional paths from `1` to `2` that walk over **every** non-obstacle cell (`0`) exactly once.

**Examples:**
- **Example 1:** `grid = [[1,0,0,0],[0,0,0,0],[0,0,2,-1]]` -> `2`
- **Example 2:** `grid = [[1,0,0,0],[0,0,0,0],[0,0,0,2]]` -> `4`

**Constraints:**
- $1 \le m \cdot n \le 20$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Count how many cells must be stepped on (`toVisit = 1 + count(0)`), then decrement `rem` on each step.
2. **Data structure:** In-place `grid[r][c] = -1` sentinel.
3. **Algorithm sketch:** When reaching `grid[r][c] == 2`, return `rem == 0 ? 1 : 0` (must NOT continue past `2`).

</details>

**Approach:**  
Tracking `rem` (number of cells still to visit before `2`) turns the Hamiltonian-path check into a single `rem == 0` comparison at the destination.

```java
// dsa/problems/Recursion/HamiltonianGridPaths.java
public static int uniquePathsIII(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int sr = 0, sc = 0, toVisit = 1;
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (grid[r][c] == 1) { sr = r; sc = c; }
            else if (grid[r][c] == 0) toVisit++;
        }
    }
    return dfsHam(grid, sr, sc, toVisit);
}

private static int dfsHam(int[][] grid, int r, int c, int rem) {
    if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] == -1) {
        return 0;
    }
    if (grid[r][c] == 2) {
        return rem == 0 ? 1 : 0;
    }
    int saved = grid[r][c];
    grid[r][c] = -1;
    int paths = dfsHam(grid, r + 1, c, rem - 1)
              + dfsHam(grid, r - 1, c, rem - 1)
              + dfsHam(grid, r, c + 1, rem - 1)
              + dfsHam(grid, r, c - 1, rem - 1);
    grid[r][c] = saved;
    return paths;
}
```

**Dry Run:**  
In Example 1, there are nine `0`s so `toVisit = 10`. Any path reaching `2` early has `rem > 0` and returns `0`; only the 2 full-coverage paths return `1`.

**Complexity:**
- **Time:** $O(3^{MN})$ worst case (for $MN \le 20$).
- **Space:** $O(MN)$ recursion depth.

**Edge Cases Checklist:**
- [ ] Reaches `2` before visiting all `0`s -> returns `0` without stepping past `2`
- [ ] Unreachable `2` -> returns `0`

**Follow-Up Variations:**
- *Bitmask DP:* $O(MN \cdot 2^{MN})$ when counting paths on larger grids without backtracking.

**Also Solve:** [Problem 5: Multi-Word Dictionary Search on Board](#problem-5-multi-word-dictionary-search-on-board-hard--pattern-trie--grid-backtracking)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`4x5` grid, `20` paths, `~0.22 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Multi-Word Dictionary Search on Board (`Hard` | Pattern: `Trie + Grid Backtracking`)

> **See also:** LeetCode 212 — Word Search II

**Statement:**  
Given an $m \times n$ lowercase character `board` and an array of distinct `words`, return all words from `words` that can be formed by sequentially adjacent cells on the board without reusing a cell within the same word.

**Examples:**
- **Example 1:** `board = [['o','a','a','n'],['e','t','a','e'],['i','h','k','r'],['i','f','l','v']], words = ["oath","pea","eat","rain"]` -> `["oath", "eat"]`
- **Example 2:** `board = [['a','b'],['c','d']], words = ["abcb"]` -> `[]`

**Constraints:**
- $1 \le m, n \le 12$, $1 \le \text{words.length} \le 3 \times 10^4$, $1 \le \text{words}[i].\text{length()} \le 10$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Calling single-word `exist()` $3 \times 10^4$ times re-walks shared prefixes endlessly; invert it—walk the board **once** guided by a Trie.
2. **Data structure:** `TrieNode` with `next[26]`, `String word`, and `int passCount`.
3. **Algorithm sketch:** When `child.word != null`, add it to `res`, set `child.word = null` (dedup), and propagate `found` back up to decrement `child.passCount`. Skip any `child.passCount == 0`!

</details>

**Approach:**  
Storing `passCount` on each Trie node lets us prune dead subtries dynamically: as soon as every word under a Trie node has been discovered, `passCount` drops to `0` and the DFS never enters that branch again.

```java
// dsa/problems/Recursion/TrieWordSearch.java
static class TrieNode {
    TrieNode[] next = new TrieNode[26];
    String word;
    int passCount;
}

public static List<String> findWords(char[][] board, String[] words) {
    TrieNode root = new TrieNode();
    for (String w : words) {
        TrieNode cur = root;
        cur.passCount++;
        for (int i = 0; i < w.length(); i++) {
            int idx = w.charAt(i) - 'a';
            if (cur.next[idx] == null) cur.next[idx] = new TrieNode();
            cur = cur.next[idx];
            cur.passCount++;
        }
        cur.word = w;
    }
    List<String> res = new ArrayList<>();
    for (int r = 0; r < board.length; r++) {
        for (int c = 0; c < board[0].length; c++) {
            dfsTrie(board, r, c, root, res);
        }
    }
    return res;
}

private static int dfsTrie(char[][] board, int r, int c, TrieNode node, List<String> res) {
    if (r < 0 || r >= board.length || c < 0 || c >= board[0].length) return 0;
    char ch = board[r][c];
    if (ch == '#') return 0;
    TrieNode child = node.next[ch - 'a'];
    if (child == null || child.passCount == 0) return 0;

    int found = 0;
    if (child.word != null) {
        res.add(child.word);
        child.word = null;
        found++;
    }
    board[r][c] = '#';
    found += dfsTrie(board, r + 1, c, child, res);
    found += dfsTrie(board, r - 1, c, child, res);
    found += dfsTrie(board, r, c + 1, child, res);
    found += dfsTrie(board, r, c - 1, child, res);
    board[r][c] = ch;
    child.passCount -= found;
    return found;
}
```

**Dry Run:**  
Walking `(0,0) 'o' -> (0,1) 'a' -> (1,1) 't' -> (1,0) 'h'` matches `"oath"`, sets `child.word = null`, returns `1`, and decrements `passCount` along `'h' -> 't' -> 'a' -> 'o'` to `0`, pruning `"oath"`'s branch permanently.

**Complexity:**
- **Time:** $O(\sum |w| + M \cdot N \cdot 3^{L_{\max}})$ worst case, with dynamic Trie pruning eliminating repeated finds.
- **Space:** $O(\sum |w|)$ for the Trie + $O(L_{\max})$ stack.

**Edge Cases Checklist:**
- [ ] Same word reachable via multiple board paths (prevented by `child.word = null`)
- [ ] One word is a prefix of another (`"oa"` and `"oath"` — continue DFS after recording `"oa"`)

**Follow-Up Variations:**
- *Using `dsa.Toolbox.Trie`:* Reuse `Toolbox.Trie` for standard insert/search when `passCount` pruning isn't needed.

**Also Solve:** [Partition & Generation Problems](./05-partition-and-generation-problems.md)

**Verified:** Unit tests (`1` case) + randomized single-word reference stress test (`2,000` cases, seed `42`) + max-constraint timing (`12x12` board, `~0.04 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Returning `true` in `exist()` without restoring `board[r][c]` | Caller's grid retains `'#'` | Store `boolean found = ...`, restore `board[r][c] = saved`, then return `found` |
| Stopping DFS at `child.word != null` in Word Search II | Misses longer words sharing that prefix (`"car"` vs `"card"`) | Record `child.word`, null it out, and keep recursing to children |
| Forgetting to check `ch == '#'` before `node.next[ch - 'a']` | `ArrayIndexOutOfBoundsException` on `'#' - 'a'` | Check `if (ch == '#') return 0;` first |

## 9. Interview Questions & Answers
<details>
<summary>1. How does `visited` in grid backtracking differ from `visited` in graph BFS/DFS?</summary>

In graph reachability (e.g., Number of Islands), once a node is visited we never need to visit it again, so `visited` is permanent ($O(MN)$ total). In grid backtracking (Word Search, Hamiltonian paths), we ask whether a *simple path* exists, so a cell blocked on one path must be unmarked on backtrack so other paths can use it.

</details>

<details>
<summary>2. Why does `passCount` pruning matter in Word Search II?</summary>

Without pruning, if `"aaaaaaaaaa"` is found early, the DFS keeps re-exploring `'a'`-filled regions for that already-found word. Decrementing `passCount` prunes exhausted Trie subtries in $O(1)$.

</details>

## 10. Quick Revise Card
- **Recognise:** 2D matrix simple-path search / max path / Hamiltonian count / multi-word board search.
- **Core Template (~10 lines):**
```java
// dsa/templates/GridBacktrackQuickCard.java
boolean dfs(char[][] g, int r, int c, String w, int i) {
    if (i == w.length()) return true;
    if (r < 0 || r >= g.length || c < 0 || c >= g[0].length || g[r][c] != w.charAt(i)) return false;
    char s = g[r][c]; g[r][c] = '#';
    boolean ok = dfs(g,r+1,c,w,i+1) || dfs(g,r-1,c,w,i+1) || dfs(g,r,c+1,w,i+1) || dfs(g,r,c-1,w,i+1);
    g[r][c] = s;
    return ok;
}
```
- **Complexity:** $O(M \cdot N \cdot 3^L)$ time, $O(L)$ space.
- **Three Pitfalls:** (1) Leaving `'#'` unrestored (2) Indexing `next['#' - 'a']` (3) Stopping at `child.word != null`.
- **60-Second Spoken Recap:** "Grid backtracking explores 4-directional simple paths by saving the cell, overwriting it with a sentinel (`'#'`, `0`, or `-1`), recursing, and always restoring it. For multi-word searches, build a Trie with `passCount` so matched subtries are pruned in $O(1)$."
- **Flashcards:**
  - **Q1:** Why is the branching factor $3$ (not $4$) after the first cell? **A1:** The cell we came from is marked visited, leaving at most 3 unvisited neighbors.
  - **Q2:** Which direction order gives lexicographical paths? **A2:** `'D', 'L', 'R', 'U'`.
  - **Q3:** How do you prevent duplicate words in Word Search II? **A3:** Set `child.word = null` after adding it to `res`.
  - **Q4:** In Unique Paths III, why return immediately when `grid[r][c] == 2`? **A4:** The path must end at `2`, not pass through it to visit remaining cells.
  - **Q5:** What pre-check speeds up single-word `exist()`? **A5:** Verify board character frequencies cover `word` in $O(MN + L)$.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./03-constraint-problems.md) | [Module Index](./README.md) | [Next ->](./05-partition-and-generation-problems.md)
