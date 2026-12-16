# BFS Queue Patterns Preview

> Master FIFO level-snapshot BFS, 4-directional grid shortest paths, multi-source simultaneous spread, 0-1 `ArrayDeque` BFS, and implicit state-space ladders.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Hard |
| **Prerequisites** | [04: Queue & Deque Problems](./04-queue-and-deque-problems.md), [01: Shared Toolbox](../01-java-toolbox/00-shared-classes.md) |
| **Estimated Time** | 60–75 min |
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
- **Definition:** Breadth-First Search (BFS) explores states in non-decreasing distance from one or more sources using a FIFO `Queue` (`ArrayDeque`), guaranteeing that the **first** time an unweighted state is reached, it is reached via a shortest path.
- **Problem-Statement Signals:**
  - *"Level-by-level tree traversal"* -> snapshot `int size = q.size()` per wave.
  - *"Minimum steps / shortest path in an unweighted grid or graph"* -> single-source BFS with `visited` marked **on enqueue**.
  - *"Time until all targets are reached from multiple starting points"* -> enqueue **all** sources at `t = 0` (multi-source BFS).
  - *"Shortest path where edges have weight `0` or `1`"* -> 0-1 BFS using `ArrayDeque` (`offerFirst` for `0`, `offerLast` for `1`).
  - *"Minimum single-character edits from start word to target word"* -> implicit state-space BFS.

## 2. Core Idea & Intuition
A FIFO queue naturally orders frontier nodes by distance: all nodes at distance $d$ sit ahead of all nodes at distance $d + 1$. Marking a node `visited = true` **when it is enqueued** (not when it is polled) prevents the same node from being pushed into the queue multiple times by different neighbors at distance $d$.

```
Multi-Source BFS Wavefronts:
  t=0: enqueue all sources -> q = [(0,0), (2,2)]
  t=1: poll t=0 snapshot, enqueue 4-dir neighbors -> dist = 1
  t=2: poll t=1 snapshot, enqueue 4-dir neighbors -> dist = 2
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Queue<T> q = new ArrayDeque<>()` | Standard unweighted BFS frontier | $O(1)$ per op | Rejects `null`; use `offer`/`poll` |
| `Deque<int[]> dq = new ArrayDeque<>()` | 0-1 BFS double-ended frontier | $O(1)$ per op | Use `offerFirst` (cost 0) and `offerLast` (cost 1) |
| `Toolbox.TreeNode` | Shared binary tree node (`01-java-toolbox/`) | — | Never redefine `TreeNode` in problem files |
| `boolean[][] visited` / `int[][] dist` | Prevents re-visiting states | $O(1)$ lookup | Mark `visited` **before** `q.offer(...)`, not after `q.poll()` |

## 4. The Template(s)
```java
// dsa/templates/BfsLevelSnapshotTemplate.java
public int bfsShortestPath(int start, int target, List<List<Integer>> adj) {
    if (start == target) return 0;
    boolean[] visited = new boolean[adj.size()];
    Queue<Integer> q = new ArrayDeque<>();
    q.offer(start);
    visited[start] = true;
    int steps = 0;

    while (!q.isEmpty()) {
        int size = q.size();
        steps++;
        for (int i = 0; i < size; i++) {
            int u = q.poll();
            for (int v : adj.get(u)) {
                if (v == target) return steps;
                if (!visited[v]) {
                    visited[v] = true;
                    q.offer(v);
                }
            }
        }
    }
    return -1;
}
```

## 5. Variations & How the Template Changes
- **Multi-Source BFS:** Before the `while` loop, push **all** initial sources into `q` and mark them visited. The rest of the loop is identical.
- **0-1 BFS (`ArrayDeque`):** Edge weights are `{0, 1}`. Maintain `dist[][]` initialized to `Integer.MAX_VALUE`. Relax `(u -> v)` with weight `w`: if `dist[u] + w < dist[v]`, update `dist[v]` and call `dq.offerFirst(v)` if `w == 0`, else `dq.offerLast(v)`. This replaces $O(E \log V)$ Dijkstra with $O(V + E)$.
- **Implicit State-Space BFS:** Neighbors are generated on the fly (e.g., mutating one character `a..z` in Word Ladder) and tracked via a `Set<String> dict` (removing a word on enqueue acts as `visited`).

## 6. Complexity Analysis
| Pattern | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Tree / Graph BFS** | $O(V + E)$ | $O(V)$ | Each vertex enqueued once |
| **Grid / Multi-Source BFS** | $O(R \cdot C)$ | $O(R \cdot C)$ | 4 neighbors per cell |
| **0-1 `ArrayDeque` BFS** | $O(V + E)$ | $O(V)$ | Beats Dijkstra's $O(E \log V)$ |
| **Word Ladder BFS** | $O(N \cdot L \cdot 26)$ | $O(N \cdot L)$ | $N$ words of length $L$ |

## 7. Practice Problems

### Problem 1: Binary Tree Level-Order Traversal (`Easy` | Pattern: `Level-Snapshot BFS`)

> **See also:** LeetCode 102 — Binary Tree Level Order Traversal

**Statement:**  
Given the `root` of a binary tree (`Toolbox.TreeNode`), return its node values grouped level by level from top to bottom, and left to right within each level. Return an empty list if `root` is `null`.

**Examples:**
- **Example 1:** `root = [3, 9, 20, null, null, 15, 7]` -> `[[3], [9, 20], [15, 7]]` (*Explanation: Level 0 has `3`, level 1 has `9, 20`, level 2 has `15, 7`.*)
- **Example 2:** `root = null` -> `[]` (*Explanation: Empty tree yields an empty outer list.*)

**Constraints:**
- $0 \le \text{nodes} \le 10^5$, $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Grouping by depth requires knowing where one level ends and the next begins.
2. **Data structure:** `Queue<TreeNode> q = new ArrayDeque<>()`.
3. **Algorithm sketch:** At the start of each `while (!q.isEmpty())` iteration, capture `int size = q.size()` and poll exactly `size` nodes into the current level's list.

</details>

**Approach:**  
Because `q` only holds nodes of the current depth when the outer `while` iteration begins, snapshotting `int size = q.size()` isolates the exact nodes belonging to that level. Polling `size` times and enqueuing non-null `left` and `right` children prepares the next level's snapshot.

```java
// dsa/problems/StacksQueues/LevelOrderBFS.java
// Reuses dsa.Toolbox.TreeNode
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> q = new ArrayDeque<>();
    q.offer(root);
    while (!q.isEmpty()) {
        int size = q.size();
        List<Integer> level = new ArrayList<>(size);
        for (int i = 0; i < size; i++) {
            TreeNode node = q.poll();
            level.add(node.val);
            if (node.left != null) q.offer(node.left);
            if (node.right != null) q.offer(node.right);
        }
        result.add(level);
    }
    return result;
}
```

**Dry Run:**  
1. `q=[3]` -> `size=1`, poll `3`, enqueue `9, 20` -> `result=[[3]]`.
2. `q=[9, 20]` -> `size=2`, poll `9`, poll `20`, enqueue `15, 7` -> `result=[[3], [9, 20]]`.
3. `q=[15, 7]` -> `size=2`, poll `15, 7` -> `result=[[3], [9, 20], [15, 7]]`.

**Complexity:**
- **Time:** $O(N)$ — each node is enqueued and polled once.
- **Space:** $O(W)$ auxiliary queue space where $W \le N/2$ is max tree width, plus $O(N)$ output.

**Edge Cases Checklist:**
- [ ] `root == null`
- [ ] Skewed tree (width `1`, depth `N`)
- [ ] Single-node tree

**Follow-Up Variations:**
- *Zigzag level order:* Reverse alternate levels or use `Collections.reverse(level)` when `depth % 2 == 1`.

**Also Solve:** [Problem 3: Multi-Source Grid Spread Time](#problem-3-multi-source-grid-spread-time-medium--pattern-multi-source-bfs)

**Verified:** Unit tests (2 cases) + randomized DFS-reference stress test (`2,000` cases, seed `42`) + max-constraint timing (`100k` nodes `~7.07 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Shortest Path in Binary Grid (4-Directional) (`Medium` | Pattern: `Grid BFS`)

**Statement:**  
Given an $m \times n$ binary grid where `0` is an open cell and `1` is a wall, return the minimum number of 4-directional steps required to walk from `(0, 0)` to `(m - 1, n - 1)`. Return `-1` if either endpoint is blocked or no valid path exists.

**Examples:**
- **Example 1:** `grid = [[0,0,0],[1,1,0],[0,0,0]]` -> `4` (*Explanation: `(0,0) -> (0,1) -> (0,2) -> (1,2) -> (2,2)` takes 4 steps.*)
- **Example 2:** `grid = [[0,1],[1,0]]` -> `-1` (*Explanation: 4-directional movement cannot cross diagonally.*)

**Constraints:**
- $1 \le m, n \le 500$, `grid[r][c] in {0, 1}`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** All steps have equal cost `1` on an unweighted 2D grid.
2. **Data structure:** `Queue<int[]> q = new ArrayDeque<>()` storing `{r, c, dist}` and `boolean[][] visited`.
3. **Algorithm sketch:** Handle `(0,0)` / `(m-1,n-1)` blocked and `1x1` grid first; mark `visited[nr][nc] = true` immediately upon enqueuing.

</details>

**Approach:**  
Every valid 4-directional move increases distance by `1`, so standard BFS explores cells in exact non-decreasing step order. Returning `dist + 1` as soon as `(m - 1, n - 1)` is generated avoids unnecessary expansion of the remaining frontier.

```java
// dsa/problems/StacksQueues/GridShortestPathBFS.java
public int shortestBinaryGridPath(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    if (grid[0][0] == 1 || grid[m - 1][n - 1] == 1) return -1;
    if (m == 1 && n == 1) return 0;

    boolean[][] visited = new boolean[m][n];
    Queue<int[]> q = new ArrayDeque<>();
    q.offer(new int[]{0, 0, 0});
    visited[0][0] = true;
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

    while (!q.isEmpty()) {
        int[] cur = q.poll();
        int r = cur[0], c = cur[1], dist = cur[2];
        for (int[] d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n
                    && grid[nr][nc] == 0 && !visited[nr][nc]) {
                if (nr == m - 1 && nc == n - 1) return dist + 1;
                visited[nr][nc] = true;
                q.offer(new int[]{nr, nc, dist + 1});
            }
        }
    }
    return -1;
}
```

**Dry Run:**  
On `[[0,0,0],[1,1,0],[0,0,0]]`:
- Start `{0,0,0}` -> enqueues `{0,1,1}`.
- Poll `{0,1,1}` -> enqueues `{0,2,2}`.
- Poll `{0,2,2}` -> enqueues `{1,2,3}`.
- Poll `{1,2,3}` -> neighbor `(2,2)` matches target -> returns `4`.

**Complexity:**
- **Time:** $O(m \cdot n)$ — each open cell is visited at most once.
- **Space:** $O(m \cdot n)$ for `visited` and `q`.

**Edge Cases Checklist:**
- [ ] `1 x 1` grid with `grid[0][0] == 0` -> `0` steps
- [ ] Start or destination cell is `1` -> `-1`
- [ ] Completely walled-off destination -> `-1`

**Follow-Up Variations:**
- *8-directional movement:* Add the 4 diagonal offsets `{1,1}, {1,-1}, {-1,1}, {-1,-1}` to `dirs`.

**Also Solve:** [Problem 4: Minimum Cost to Make Valid Grid Path](#problem-4-minimum-cost-to-make-valid-grid-path-hard--pattern-0-1-bfs-with-arraydeque)

**Verified:** Unit tests (3 cases) + randomized Dijkstra-reference stress test (`2,000` cases, seed `42`) + max-constraint timing (`500x500` `~19.72 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Multi-Source Grid Spread Time (`Medium` | Pattern: `Multi-Source BFS`)

> **See also:** LeetCode 994 — Rotting Oranges

**Statement:**  
Given an $m \times n$ grid where `0` is empty space, `1` is a susceptible target, and `2` is an active source, every minute each active source spreads simultaneously to all 4-adjacent `1` cells, turning them into active sources. Return the minimum minutes until no `1` remains, or `-1` if at least one `1` can never be reached.

**Examples:**
- **Example 1:** `grid = [[2,1,1],[1,1,0],[0,1,1]]` -> `4` (*Explanation: Spread reaches `(2,2)` at minute 4.*)
- **Example 2:** `grid = [[2,1,1],[0,1,1],[1,0,1]]` -> `-1` (*Explanation: Bottom-left `(2,0)` is isolated by `0`s.*)

**Constraints:**
- $1 \le m, n \le 500$, `grid[r][c] in {0, 1, 2}`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Multiple sources start spreading simultaneously at `t = 0`.
2. **Data structure:** `Queue<int[]> q = new ArrayDeque<>()`, `boolean[][] seen`, and `int targets`.
3. **Algorithm sketch:** Enqueue all `2`s upfront and count `1`s. Run level-snapshot BFS while `!q.isEmpty() && targets > 0`, decrementing `targets` on each newly infected `1`.

</details>

**Approach:**  
Running separate BFS passes from each `2` would take $O(K \cdot m \cdot n)$. Instead, seeding `q` with **all** `2` cells at `minutes = 0` computes the minimum distance from the *nearest* source to every reachable `1` in a single pass. Guarding the `while` loop with `targets > 0` stops immediately once the last `1` is reached, avoiding an extra trailing empty wave.

```java
// dsa/problems/StacksQueues/MultiSourceSpreadBFS.java
public int spreadTime(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    Queue<int[]> q = new ArrayDeque<>();
    int targets = 0;
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (grid[r][c] == 2) {
                q.offer(new int[]{r, c});
            } else if (grid[r][c] == 1) {
                targets++;
            }
        }
    }
    if (targets == 0) return 0;

    boolean[][] seen = new boolean[m][n];
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    int minutes = 0;
    while (!q.isEmpty() && targets > 0) {
        int size = q.size();
        minutes++;
        for (int i = 0; i < size; i++) {
            int[] cur = q.poll();
            for (int[] d : dirs) {
                int nr = cur[0] + d[0], nc = cur[1] + d[1];
                if (nr >= 0 && nr < m && nc >= 0 && nc < n
                        && grid[nr][nc] == 1 && !seen[nr][nc]) {
                    seen[nr][nc] = true;
                    targets--;
                    q.offer(new int[]{nr, nc});
                }
            }
        }
    }
    return targets == 0 ? minutes : -1;
}
```

**Dry Run:**  
On `[[2,1,1],[1,1,0],[0,1,1]]`:
- Init: `q=[(0,0)]`, `targets=6`, `minutes=0`.
- Min 1: infects `(0,1),(1,0)` -> `targets=4`.
- Min 2: infects `(0,2),(1,1)` -> `targets=2`.
- Min 3: infects `(2,1)` -> `targets=1`.
- Min 4: infects `(2,2)` -> `targets=0`, loop exits -> returns `4`.

**Complexity:**
- **Time:** $O(m \cdot n)$ — each cell enters `q` at most once.
- **Space:** $O(m \cdot n)$ for `seen` and `q`.

**Edge Cases Checklist:**
- [ ] Zero targets (`targets == 0`) -> immediately return `0`
- [ ] Targets exist but zero sources (`q` empty) -> `-1`
- [ ] Disconnected `1` surrounded by `0`s -> `-1`

**Follow-Up Variations:**
- *Nearest-exit distance matrix:* Store `dist[nr][nc] = dist[r][c] + 1` instead of a global `minutes` counter to return the full distance grid.

**Also Solve:** [Problem 2: Shortest Path in Binary Grid (4-Directional)](#problem-2-shortest-path-in-binary-grid-4-directional-medium--pattern-grid-bfs)

**Verified:** Unit tests (3 cases) + randomized round-simulation stress test (`2,000` cases, seed `42`) + max-constraint timing (`500x500` `~14.33 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Minimum Cost to Make Valid Grid Path (`Hard` | Pattern: `0-1 BFS with ArrayDeque`)

> **See also:** LeetCode 1368 — Minimum Cost to Make at Least One Valid Path in a Grid

**Statement:**  
Given an $m \times n$ grid where each cell `grid[r][c]` contains an arrow (`1` = right, `2` = left, `3` = down, `4` = up), following the arrow in `(r, c)` to its neighbor costs `0`, while changing the arrow to any of the other three 4-directional neighbors costs `1`. Return the minimum total cost to reach `(m - 1, n - 1)` from `(0, 0)`.

**Examples:**
- **Example 1:** `grid = [[1,1,1,1],[2,2,2,2],[1,1,1,1],[2,2,2,2]]` -> `3` (*Explanation: Walk right along row 0 for free, then pay `1` at each row boundary to step down 3 times.*)
- **Example 2:** `grid = [[1,1,3],[3,2,2],[1,1,4]]` -> `0` (*Explanation: A zero-cost arrow path already connects `(0,0)` to `(2,2)`.*)

**Constraints:**
- $1 \le m, n \le 400$, `grid[r][c] in {1, 2, 3, 4}`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Edge weights are strictly `0` or `1`, so a full `PriorityQueue` ($O(MN \log(MN))$) is overkill.
2. **Data structure:** `Deque<int[]> dq = new ArrayDeque<>()` and `int[][] dist`.
3. **Algorithm sketch:** When relaxing `(r, c) -> (nr, nc)` with weight `w in {0, 1}`, push `{nr, nc}` to the **front** if `w == 0` and to the **back** if `w == 1`.

</details>

**Approach:**  
In 0-1 BFS, `dq` maintains the Dijkstra invariant without a heap: every cell in `dq` has distance either $d$ (at the front) or $d + 1$ (at the back). Relaxing a `0`-cost edge preserves distance $d$ so `offerFirst` keeps it in the current $d$-front; relaxing a `1`-cost edge produces distance $d + 1$ so `offerLast` places it in the next wave.

```java
// dsa/problems/StacksQueues/MinCostGrid01BFS.java
public int minCostGridPath(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int[][] dist = new int[m][n];
    for (int[] row : dist) Arrays.fill(row, Integer.MAX_VALUE);
    dist[0][0] = 0;

    // 1: right, 2: left, 3: down, 4: up
    int[][] dirs = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};
    Deque<int[]> dq = new ArrayDeque<>();
    dq.offerFirst(new int[]{0, 0});

    while (!dq.isEmpty()) {
        int[] cur = dq.pollFirst();
        int r = cur[0], c = cur[1];
        if (r == m - 1 && c == n - 1) return dist[r][c];
        int arrow = grid[r][c];
        for (int k = 0; k < 4; k++) {
            int nr = r + dirs[k][0], nc = c + dirs[k][1];
            if (nr < 0 || nr >= m || nc < 0 || nc >= n) continue;
            int w = (arrow == k + 1) ? 0 : 1;
            if (dist[r][c] + w < dist[nr][nc]) {
                dist[nr][nc] = dist[r][c] + w;
                if (w == 0) {
                    dq.offerFirst(new int[]{nr, nc});
                } else {
                    dq.offerLast(new int[]{nr, nc});
                }
            }
        }
    }
    return dist[m - 1][n - 1];
}
```

**Dry Run:**  
On `[[1,1,3],[3,2,2],[1,1,4]]`:
- `(0,0)` -> `arrow=1` (right), `0`-cost `offerFirst(0,1)`; `1`-cost `offerLast(1,0)`.
- `(0,1)` -> `0`-cost `offerFirst(0,2)` -> `(0,2)` `0`-cost `offerFirst(1,2)` -> `(1,2)` `0`-cost `offerFirst(1,1)` -> `(1,1)` `0`-cost `offerFirst(1,0)` -> `(1,0)` `0`-cost `offerFirst(2,0)` -> `(2,0)` -> `(2,1)` -> `(2,2)` all at `dist = 0`!

**Complexity:**
- **Time:** $O(m \cdot n)$ — each cell is relaxed at most a constant number of times.
- **Space:** $O(m \cdot n)$ for `dist` and `dq`.

**Edge Cases Checklist:**
- [ ] `1 x 1` grid -> `0`
- [ ] Zero-cost cycle in arrows (guarded by `dist[r][c] + w < dist[nr][nc]`)
- [ ] `Integer.MAX_VALUE` overflow check (`dist[r][c]` is never `MAX_VALUE` when polled)

**Follow-Up Variations:**
- *Arbitrary non-negative edge weights:* Switch `ArrayDeque` to `PriorityQueue` (Dijkstra's algorithm) with `(a, b) -> Integer.compare(a[0], b[0])`.

**Also Solve:** [Problem 2: Shortest Path in Binary Grid (4-Directional)](#problem-2-shortest-path-in-binary-grid-4-directional-medium--pattern-grid-bfs)

**Verified:** Unit tests (2 cases) + randomized Dijkstra-reference stress test (`2,000` cases, seed `42`) + max-constraint timing (`400x400` `~6.65 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Word Ladder Shortest Transformation (`Hard` | Pattern: `State-Space BFS`)

> **See also:** LeetCode 127 — Word Ladder

**Statement:**  
Given `beginWord`, `endWord`, and a dictionary `wordList` of equal-length lowercase words, return the number of words in the shortest transformation sequence from `beginWord` to `endWord` such that each step changes **exactly one** character and every intermediate word (including `endWord`) is in `wordList`. Return `0` if no valid sequence exists.

**Examples:**
- **Example 1:** `beginWord = "cold"`, `endWord = "warm"`, `wordList = ["cord","card","ward","warm"]` -> `5` (*Explanation: `cold -> cord -> card -> ward -> warm` uses 5 words.*)
- **Example 2:** `beginWord = "cold"`, `endWord = "warm"`, `wordList = ["cord","card","ward"]` -> `0` (*Explanation: `"warm"` is not in `wordList`.*)

**Constraints:**
- $1 \le \text{word.length()} \le 10$, $1 \le \text{wordList.size()} \le 5000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Building an explicit all-pairs graph takes $O(N^2 L)$ (`2.5e7 * 10`), which is slower than generating 1-letter mutations (`26 * L <= 260`) per word.
2. **Data structure:** `Set<String> dict = new HashSet<>(wordList)` and `Queue<String> q = new ArrayDeque<>()`.
3. **Algorithm sketch:** For each polled word, mutate each position `'a'..'z'`; if `dict.remove(next)` succeeds, enqueue `next`.

</details>

**Approach:**  
Pre-checking `dict.contains(endWord)` rejects impossible targets in $O(1)$. During level-snapshot BFS, mutating a `char[]` buffer across `pos in 0..L-1` and `ch in 'a'..'z'` generates all 1-edit neighbors in $O(26 \cdot L)$ without quadratic pairwise comparisons. Calling `dict.remove(next)` atomically checks membership and marks `next` visited so it is never enqueued twice.

```java
// dsa/problems/StacksQueues/WordLadderBFS.java
public int wordLadderLength(String beginWord, String endWord, List<String> wordList) {
    Set<String> dict = new HashSet<>(wordList);
    if (!dict.contains(endWord)) return 0;
    if (beginWord.equals(endWord)) return 1;

    Queue<String> q = new ArrayDeque<>();
    q.offer(beginWord);
    dict.remove(beginWord);
    int steps = 1;

    while (!q.isEmpty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            char[] chars = q.poll().toCharArray();
            for (int pos = 0; pos < chars.length; pos++) {
                char orig = chars[pos];
                for (char ch = 'a'; ch <= 'z'; ch++) {
                    if (ch == orig) continue;
                    chars[pos] = ch;
                    String next = new String(chars);
                    if (next.equals(endWord)) return steps + 1;
                    if (dict.remove(next)) {
                        q.offer(next);
                    }
                }
                chars[pos] = orig;
            }
        }
        steps++;
    }
    return 0;
}
```

**Dry Run:**  
`begin="cold"`, `end="warm"`, `dict={"cord","card","ward","warm"}`:
- `steps=1`, `q=["cold"]` -> mutates `'l'->'r'` -> `"cord"` in `dict` -> `q=["cord"]`.
- `steps=2`, `"cord"` -> `"card"`.
- `steps=3`, `"card"` -> `"ward"`.
- `steps=4`, `"ward"` -> `"warm"` matches `endWord` -> returns `5`.

**Complexity:**
- **Time:** $O(N \cdot L \cdot 26)$ where $N = |wordList|$ and $L = \text{word.length()}$.
- **Space:** $O(N \cdot L)$ for `dict` and `q`.

**Edge Cases Checklist:**
- [ ] `endWord` missing from `wordList` -> `0`
- [ ] `beginWord.equals(endWord)` when `endWord` is in `wordList` -> `1`
- [ ] Restoring `chars[pos] = orig` after testing all 26 letters at `pos`

**Follow-Up Variations:**
- *Bidirectional BFS:* Expand from the smaller of `frontSet` and `backSet` to dramatically cut the search space when the branching factor is high.

**Also Solve:** [Problem 2: Shortest Path in Binary Grid (4-Directional)](#problem-2-shortest-path-in-binary-grid-4-directional-medium--pattern-grid-bfs)

**Verified:** Unit tests (2 cases) + randomized explicit-graph stress test (`2,000` cases, seed `42`) + max-constraint timing (`5k` words of len `10` `~44.79 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Marking `visited[r][c] = true` on `poll()` instead of `offer()` | Exponential duplicate entries in `q`, TLE/MLE on grids | Always mark `visited` **before** calling `q.offer(...)` |
| Using `offerLast` for all edges in 0-1 BFS | Wrong shortest cost when `0`-cost shortcuts exist | Use `offerFirst` for `w == 0` and `offerLast` for `w == 1` |
| Modifying `dict` while iterating over it | `ConcurrentModificationException` | Never iterate `dict` while removing; iterate `a..z` on `char[]` and call `dict.remove(next)` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does marking visited on poll() instead of offer() break grid BFS performance?</summary>

In a grid, cell `(r, c)` at distance $d + 1$ can be adjacent to two cells at distance $d$. If `(r, c)` isn't marked `visited` when the first neighbor enqueues it, the second neighbor enqueues it again—cascading across diagonals into $O(2^{R+C})$ queue entries.

</details>

<details>
<summary>2. Why is 0-1 BFS valid with ArrayDeque instead of a PriorityQueue?</summary>

At any moment, `dq` contains only distances $d$ and $d + 1$ in non-decreasing order from front to back. Pushing `0`-cost relaxations to the front (`d`) and `1`-cost relaxations to the back (`d + 1`) preserves this sorted two-level invariant in $O(1)$ per operation.

</details>

## 10. Quick Revise Card
- **Recognise:** Level-order, unweighted shortest path, simultaneous spread, `{0, 1}` weights, or 1-step state transitions.
- **Core Template (~10 lines):**
```java
Queue<int[]> q = new ArrayDeque<>();
q.offer(new int[]{0, 0});
visited[0][0] = true;
while (!q.isEmpty()) {
    int size = q.size();
    for (int i = 0; i < size; i++) {
        int[] cur = q.poll();
        // expand 4-dir neighbors: check bounds, !visited, mark visited, q.offer
    }
    steps++;
}
```
- **Complexity:** Grid/0-1 BFS $O(R \cdot C)$ | Word Ladder $O(N \cdot L \cdot 26)$.
- **Three Pitfalls:** (1) Marking `visited` on `poll()` (2) Missing `targets > 0` guard in multi-source BFS (3) Forgetting `chars[pos] = orig` in Word Ladder.
- **60-Second Spoken Recap:** "BFS uses an `ArrayDeque` to explore states in exact distance order. Snapshot `q.size()` for level-by-level waves, mark `visited` on `offer()` to prevent duplicate work, seed all sources upfront for multi-source spread, and use `offerFirst`/`offerLast` for $O(V+E)$ 0-1 shortest paths."
- **Flashcards:**
  - **Q1:** Why snapshot `int size = q.size()` before the inner BFS loop? **A1:** `q.size()` grows as children are enqueued; snapshotting isolates the current level.
  - **Q2:** When should `visited` be set to `true` in BFS? **A2:** Immediately when enqueuing (`offer`), never when polling.
  - **Q3:** How does multi-source BFS differ from single-source BFS? **A3:** Enqueue all sources at `t = 0` before starting the `while` loop.
  - **Q4:** What are the `ArrayDeque` methods for `0` and `1` weights in 0-1 BFS? **A4:** `offerFirst` for weight `0`, `offerLast` for weight `1`.
  - **Q5:** Why use `char[]` `a..z` mutation in Word Ladder instead of comparing all pairs? **A5:** $26 \cdot L \ll N \cdot L$ when $N$ is large (up to 5,000).

## 11. Further Reading
- [Official Oracle JDK `ArrayDeque` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)
- [Module 11: Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md)

---

**Navigation:** [<- Previous](./06-design-stack-and-queue-variants.md) | [Module Index](./README.md) | [Next ->](../11-heaps-and-priority-queues/README.md)
