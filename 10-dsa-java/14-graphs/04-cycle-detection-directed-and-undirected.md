# 04 — Cycle Detection: Directed and Undirected

> Distinguish undirected cycle detection (parent tracking) from directed cycle detection (3-color DFS) and functional-graph timestamp walks.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [01: BFS and DFS Patterns](./01-bfs-and-dfs-patterns.md) |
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
- **Definition:** A cycle is a non-empty path that starts and ends at the same vertex (without reusing the same undirected edge). Detecting cycles in **undirected** graphs only requires checking whether a visited neighbor is not the immediate `parent`, whereas **directed** graphs require tracking whether a visited neighbor is currently on the active recursion stack (`state == 1`).
- **Problem-Statement Signals:**
  - *Is this undirected graph a tree / forest?* -> Undirected cycle detection (or `DSU` / `E == V - 1` + connected).
  - *Deadlock / circular dependency / course feasibility* -> Directed cycle detection (3-color DFS or Kahn's).
  - *Eventual safe nodes (cannot reach a cycle)* -> 3-color DFS memoization.
  - *Functional graph (`edges[i]` = single outgoing edge)* -> Timestamp walk (`visitTime[cur] >= startTimer`).

## 2. Core Idea & Intuition
```
Why 2 states fail on Directed Graphs:
  0 -> 1 -> 2
  |         ^
  +---------+
From 0: visits 1 -> 2 (finished). Later 0 sees 2 (already visited, NOT on active stack!).
That's a cross/forward edge, NOT a cycle!

3-Color States (Directed):
  0 = Unvisited
  1 = Visiting (currently on active DFS path -> seeing state 1 = CYCLE!)
  2 = Visited  (all descendants explored -> safe, never a cycle)
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayDeque<int[]>` | Undirected BFS storing `{node, parent}` | $O(1)$ per op | Never treat `v == parent` as a cycle |
| `int[] state` (`0, 1, 2`) | Directed 3-color DFS state | $O(1)$ per check | Don't forget to set `state[u] = 2` on exit |
| `int[] visitTime` | Functional graph discovery timestamp | $O(1)$ per step | Compare `visitTime[cur] >= startTimer` |

## 4. The Template(s)
```java
// dsa/templates/CycleDetectionTemplate.java
// 1. Undirected BFS with parent tracking
public boolean hasUndirectedCycle(int n, List<List<Integer>> adj) {
    boolean[] vis = new boolean[n];
    for (int i = 0; i < n; i++) {
        if (!vis[i]) {
            Deque<int[]> q = new ArrayDeque<>();
            vis[i] = true;
            q.add(new int[]{i, -1});
            while (!q.isEmpty()) {
                int[] cur = q.poll();
                int u = cur[0], parent = cur[1];
                for (int v : adj.get(u)) {
                    if (!vis[v]) {
                        vis[v] = true;
                        q.add(new int[]{v, u});
                    } else if (v != parent) {
                        return true;
                    }
                }
            }
        }
    }
    return false;
}

// 2. Directed 3-color DFS (0 = unvisited, 1 = visiting, 2 = visited)
public boolean hasDirectedCycle(int u, List<List<Integer>> adj, int[] state) {
    state[u] = 1;
    for (int v : adj.get(u)) {
        if (state[v] == 1) return true;
        if (state[v] == 0 && hasDirectedCycle(v, adj, state)) return true;
    }
    state[u] = 2;
    return false;
}
```

## 5. Variations & How the Template Changes
- **Iterative 3-Color DFS:** Push `u` onto `ArrayDeque<Integer>` with an `iter` or push `~u` as an exit sentinel so `state[u] = 2` is set when popping `~u`.
- **Functional Graphs (Out-degree $\le 1$):** No adjacency list or recursion needed; walk `cur = edges[cur]` iteratively using `visitTime[]`.
- **Grid Cycles:** Treat `(r, c)` as a vertex and pass `(pr, pc)` as the parent coordinates in BFS.

## 6. Complexity Analysis
| Variant | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Undirected BFS (`{u, parent}`)** | $O(V + E)$ | $O(V)$ | Iterative, no stack overflow |
| **Directed 3-Color DFS** | $O(V + E)$ | $O(V)$ | Each vertex transitions `0 -> 1 -> 2` once |
| **Functional Graph Walk** | $O(V)$ | $O(V)$ | Each node visited once |

## 7. Practice Problems

### Problem 1: Detect Cycle in an Undirected Graph (`Easy` | Pattern: `Undirected Parent Check`)

**Statement:**  
Given `n` vertices (`0` to `n - 1`) and an undirected edge list `edges` (no self-loops or parallel edges), return `true` if the graph contains at least one cycle, and `false` otherwise.

**Examples:**
- **Example 1:** `n = 4, edges = [[0,1],[1,2],[2,0],[2,3]]` -> `true`
- **Example 2:** `n = 4, edges = [[0,1],[1,2],[2,3]]` -> `false`

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{edges.length} \le 2 \cdot 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** In an undirected graph, an edge `(u, v)` to an already-visited `v` is a cycle if and only if `v != parent`.
2. **Data structure:** `ArrayDeque<int[]>` storing `{u, parent}` + `boolean[n]`.
3. **Algorithm sketch:** Loop over all components; start BFS with `{i, -1}`. Return `true` if any neighbor `v` is visited and `v != parent`.

</details>

**Approach:**  
BFS with `{node, parent}` pairs avoids recursion limits on $10^5$-node graphs and checks every component cleanly.

```java
// dsa/problems/Graphs/UndirectedCycle.java
public boolean hasUndirectedCycle(int n, int[][] edges) {
    List<List<Integer>> adj = Toolbox.buildUndirectedGraph(n, edges);
    boolean[] vis = new boolean[n];
    for (int i = 0; i < n; i++) {
        if (!vis[i]) {
            Deque<int[]> q = new ArrayDeque<>();
            vis[i] = true;
            q.add(new int[]{i, -1});
            while (!q.isEmpty()) {
                int[] cur = q.poll();
                int u = cur[0], parent = cur[1];
                for (int v : adj.get(u)) {
                    if (!vis[v]) {
                        vis[v] = true;
                        q.add(new int[]{v, u});
                    } else if (v != parent) {
                        return true;
                    }
                }
            }
        }
    }
    return false;
}
```

**Dry Run:**  
`edges = [[0,1],[1,2],[2,0],[2,3]]`:
- Poll `{0, -1}` -> enqueue `{1, 0}` and `{2, 0}`.
- Poll `{1, 0}` -> neighbor `0` is `parent` (ok), neighbor `2` is already visited and `2 != 0` -> returns `true`.

**Complexity:**
- **Time:** $O(V + E)$ — each vertex and edge processed once.
- **Space:** $O(V + E)$ — adjacency list, `vis`, and queue.

**Edge Cases Checklist:**
- [ ] Disconnected graph where cycle is in component 2
- [ ] Forest of trees (returns `false`)

**Follow-Up Variations:**
- *Using DSU:* `for (int[] e : edges) if (!dsu.union(e[0], e[1])) return true;` (handles parallel edges too!).

**Also Solve:** [08: Union-Find (DSU) Patterns](./08-union-find-dsu-patterns.md)

**Verified:** Unit tests (2 cases) passed on JDK `25.0.1`.

---

### Problem 2: Detect Cycle in a Directed Graph (`Medium` | Pattern: `3-Color Directed DFS`)

**Statement:**  
Given `n` vertices (`0` to `n - 1`) and a directed edge list `edges` (`[u, v]` means `u -> v`), return `true` if the graph contains a directed cycle, and `false` otherwise.

**Examples:**
- **Example 1:** `n = 3, edges = [[0,1],[1,2],[2,0]]` -> `true`
- **Example 2:** `n = 3, edges = [[0,1],[1,2],[0,2]]` -> `false` (*Explanation: Diamond DAG—vertex `2` is reached twice, but never while on the active path.*)

**Constraints:**
- $1 \le n \le 10^4$
- $0 \le \text{edges.length} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Example 2 shows why `boolean[] visited` alone is wrong—`0 -> 2` sees `2` already visited, yet there is no cycle.
2. **Data structure:** `int[n] state` (`0 = unvisited`, `1 = visiting`, `2 = visited`).
3. **Algorithm sketch:** On entering `u`, set `state[u] = 1`. If any neighbor `v` has `state[v] == 1`, return `true`. On exiting `u`, set `state[u] = 2`.

</details>

**Approach:**  
A back-edge in DFS exists if and only if an edge leads to an ancestor currently on the active recursion stack (`state == 1`).

```java
// dsa/problems/Graphs/DirectedCycle.java
public boolean hasDirectedCycle(int n, int[][] edges) {
    List<List<Integer>> adj = Toolbox.buildDirectedGraph(n, edges);
    int[] state = new int[n];
    for (int i = 0; i < n; i++) {
        if (state[i] == 0 && dfsCycle(adj, i, state)) return true;
    }
    return false;
}

private boolean dfsCycle(List<List<Integer>> adj, int u, int[] state) {
    state[u] = 1;
    for (int v : adj.get(u)) {
        if (state[v] == 1) return true;
        if (state[v] == 0 && dfsCycle(adj, v, state)) return true;
    }
    state[u] = 2;
    return false;
}
```

**Dry Run:**  
`edges = [[0,1],[1,2],[0,2]]`:
- `0` (`state=1`) -> `1` (`state=1`) -> `2` (`state=1` -> `state=2`). `1` becomes `2`.
- Back at `0`, next neighbor `2` has `state[2] == 2` (safe, skipped). `0` becomes `2`. Returns `false`.

**Complexity:**
- **Time:** $O(V + E)$ — each vertex and edge is explored once.
- **Space:** $O(V + E)$ — adjacency list, `state`, and recursion stack.

**Edge Cases Checklist:**
- [ ] Self-loop `[u, u]` (`state[u] == 1` caught immediately -> `true`)
- [ ] Diamond DAG (`false`)

**Follow-Up Variations:**
- *Iterative / $V = 10^5$:* Use Kahn's algorithm (Note `05`)—if `visitedCount < n`, a directed cycle exists!

**Also Solve:** [05: Topological Sort](./05-topological-sort.md)

**Verified:** Unit tests (2 cases) passed on JDK `25.0.1`.

---

### Problem 3: Find Eventual Safe Nodes (`Medium` | Pattern: `3-Color Safe DFS`)

> **See also:** LeetCode 802 — Find Eventual Safe States

**Statement:**  
Given a directed graph as an adjacency array `graph` (`graph[u]` lists outgoing neighbors of `u`), a vertex is **terminal** if it has no outgoing edges, and **eventually safe** if every possible directed path starting from it eventually reaches a terminal vertex (i.e., cannot enter or reach any cycle). Return a sorted list of all eventually safe vertices.

**Examples:**
- **Example 1:** `graph = [[1,2],[2,3],[5],[0],[5],[],[]]` -> `[2, 4, 5, 6]` (*Explanation: `5` and `6` are terminal; `2` and `4` only lead to `5`. Nodes `0, 1, 3` can reach cycle `0 -> 1 -> 3 -> 0`.*)

**Constraints:**
- $1 \le n \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A node is safe iff it has no path to a cycle—which is the exact complement of 3-color cycle detection!
2. **Data structure:** `int[n] state` (`0 = unvisited, 1 = visiting/unsafe, 2 = safe`).
3. **Algorithm sketch:** `isSafe(u)` returns `state[u] == 2` if `state[u] != 0`. Otherwise set `state[u] = 1`; if all neighbors are `isSafe`, set `state[u] = 2` and return `true`.

</details>

**Approach:**  
Notice that if `u` hits a cycle or leads to a `state == 1` node, `isSafe(u)` returns `false` while *leaving* `state[u] = 1`—which permanently memoizes `u` as unsafe! Only when *all* outgoing neighbors are safe does `u` transition to `state[u] = 2`.

```java
// dsa/problems/Graphs/EventualSafeNodes.java
public List<Integer> eventualSafeNodes(int[][] graph) {
    int n = graph.length;
    int[] state = new int[n];
    List<Integer> safe = new ArrayList<>();
    for (int i = 0; i < n; i++) {
        if (isSafe(graph, i, state)) safe.add(i);
    }
    return safe;
}

private boolean isSafe(int[][] graph, int u, int[] state) {
    if (state[u] != 0) return state[u] == 2;
    state[u] = 1;
    for (int v : graph[u]) {
        if (!isSafe(graph, v, state)) return false;
    }
    state[u] = 2;
    return true;
}
```

**Dry Run:**  
In Example 1:
- `i = 0`: `0 -> 1 -> 2 -> 5` (`5` has no edges -> `state[5]=2`, `state[2]=2`). Back at `1 -> 3 -> 0` (`state[0]==1` -> returns `false`, leaving `0, 1, 3` at `state=1`).
- `i = 4`: `4 -> 5` (`state[5]==2` -> `state[4]=2`).
- `i = 6`: `state[6]=2`. Collects `[2, 4, 5, 6]`.

**Complexity:**
- **Time:** $O(V + E)$ — each vertex is fully explored at most once.
- **Space:** $O(V)$ — `state` array and recursion stack.

**Edge Cases Checklist:**
- [ ] All terminal nodes (no edges) -> returns `[0..n-1]`
- [ ] Self-loop on node `u` -> `u` is unsafe

**Follow-Up Variations:**
- *Reverse Kahn's BFS:* Reverse all edges, start from terminal nodes (`outDeg == 0`), and peel inward.

**Also Solve:** [05: Topological Sort](./05-topological-sort.md)

**Verified:** Unit test (1 case) passed on JDK `25.0.1`.

---

### Problem 4: Detect Cycle in 2D Grid of Identical Characters (`Medium` | Pattern: `Grid Cycle Detection`)

> **See also:** LeetCode 1559 — Detect Cycles in 2D Grid

**Statement:**  
Given an `m x n` character grid `grid`, return `true` if there exists a 4-directional simple cycle of length $\ge 4$ consisting entirely of identical characters.

**Examples:**
- **Example 1:** `grid = [['a','a','a','a'],['a','b','b','a'],['a','b','b','a'],['a','a','a','a']]` -> `true`
- **Example 2:** `grid = [['a','b','b'],['b','z','b'],['b','b','a']]` -> `false`

**Constraints:**
- $1 \le m, n \le 500$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** On a 2D grid, any simple cycle in an undirected graph has length $\ge 4$ automatically (no triangles exist on a 4-neighbor grid!).
2. **Data structure:** `boolean[m][n]` `vis` + `ArrayDeque<int[]>` storing `{r, c, pr, pc}`.
3. **Algorithm sketch:** For each unvisited cell `(r, c)`, run BFS over matching characters. If a neighbor `(nr, nc)` is already visited and `(nr != pr || nc != pc)`, return `true`.

</details>

**Approach:**  
A 4-connected grid is bipartite (checkerboard coloring), so it has **no odd cycles** and therefore no 3-cycles. Any undirected cycle on a 4-connected grid automatically has length $\ge 4$! Thus standard undirected parent-tracking BFS detects valid cycles directly.

```java
// dsa/problems/Graphs/GridCycle.java
public boolean containsGridCycle(char[][] grid) {
    int m = grid.length, n = grid[0].length;
    boolean[][] vis = new boolean[m][n];
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (!vis[r][c]) {
                Deque<int[]> q = new ArrayDeque<>();
                vis[r][c] = true;
                q.add(new int[]{r, c, -1, -1});
                char target = grid[r][c];
                while (!q.isEmpty()) {
                    int[] cur = q.poll();
                    int cr = cur[0], cc = cur[1], pr = cur[2], pc = cur[3];
                    for (int[] d : dirs) {
                        int nr = cr + d[0], nc = cc + d[1];
                        if (nr < 0 || nr >= m || nc < 0 || nc >= n || grid[nr][nc] != target) continue;
                        if (!vis[nr][nc]) {
                            vis[nr][nc] = true;
                            q.add(new int[]{nr, nc, cr, cc});
                        } else if (nr != pr || nc != pc) {
                            return true;
                        }
                    }
                }
            }
        }
    }
    return false;
}
```

**Dry Run:**  
In Example 1, `'a'` forms a $4 \times 4$ border ring. BFS from `(0, 0)` expands clockwise and counter-clockwise until both fronts meet at `(3, 3)` from different parents -> returns `true`.

**Complexity:**
- **Time:** $O(M \cdot N)$ — each cell is visited once.
- **Space:** $O(M \cdot N)$ — `vis` and queue.

**Edge Cases Checklist:**
- [ ] `1 x n` or `m x 1` grid -> cannot form a cycle (`false`)
- [ ] `2 x 2` block of identical characters -> forms a 4-cycle (`true`)

**Follow-Up Variations:**
- *Using DSU:* Union `(r, c)` with `(r, c + 1)` and `(r + 1, c)` when characters match; if `find` already matches, return `true`.

**Also Solve:** [09: Bipartite and Coloring](./09-bipartite-and-coloring.md)

**Verified:** Unit tests (2 cases) passed on JDK `25.0.1`.

---

### Problem 5: Longest Directed Cycle in a Functional Graph (`Hard` | Pattern: `Functional Graph Timestamps`)

> **See also:** LeetCode 2360 — Longest Cycle in a Graph

**Statement:**  
You are given a directed graph of `n` vertices (`0` to `n - 1`) where each vertex has **at most one** outgoing edge, given by `edges[i]` (`-1` if vertex `i` has no outgoing edge). Return the length of the longest directed cycle in the graph, or `-1` if no cycle exists.

**Examples:**
- **Example 1:** `edges = [3, 3, 4, 2, 3]` -> `3` (*Explanation: `2 -> 4 -> 3 -> 2` has length 3.*)
- **Example 2:** `edges = [2, -1, 3, 1]` -> `-1` (*Explanation: `0 -> 2 -> 3 -> 1`, no cycle.*)

**Constraints:**
- $2 \le n \le 10^5$
- $-1 \le \text{edges}[i] < n$, `edges[i] != i`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every vertex has out-degree $\le 1$, so each walk is a simple path that either hits `-1` or enters a single cycle.
2. **Data structure:** `int[n] visitTime` and a monotonically increasing `timer = 1`.
3. **Algorithm sketch:** For each unvisited `i`, record `startTimer = timer` and walk `cur = edges[cur]` assigning `visitTime[cur] = timer++`. If the walk hits an already-visited `cur` with `visitTime[cur] >= startTimer`, it's a cycle of length `timer - visitTime[cur]`.

</details>

**Approach:**  
Because `visitTime[cur] >= startTimer` distinguishes nodes visited during the **current** walk from nodes visited in **earlier** walks, we never need a separate `onPath[]` array or a `HashMap`, and we avoid recursion completely ($O(N)$ iterative).

```java
// dsa/problems/Graphs/LongestFunctionalCycle.java
public int longestCycle(int[] edges) {
    int n = edges.length;
    int[] visitTime = new int[n];
    int timer = 1;
    int best = -1;
    for (int i = 0; i < n; i++) {
        if (visitTime[i] != 0) continue;
        int startTimer = timer;
        int cur = i;
        while (cur != -1 && visitTime[cur] == 0) {
            visitTime[cur] = timer++;
            cur = edges[cur];
        }
        if (cur != -1 && visitTime[cur] >= startTimer) {
            best = Math.max(best, timer - visitTime[cur]);
        }
    }
    return best;
}
```

**Dry Run:**  
`edges = [3, 3, 4, 2, 3]`:
- `i = 0`: `startTimer = 1`. Walk `0(t=1) -> 3(t=2) -> 2(t=3) -> 4(t=4) -> 3` (`visitTime[3] = 2 >= 1`). Cycle length = `5 - 2 = 3`. `best = 3`.
- `i = 1`: `startTimer = 5`. Walk `1(t=5) -> 3` (`visitTime[3] = 2 < 5`, earlier component!). Ignored. Returns `3`.

**Complexity:**
- **Time:** $O(N)$ — each vertex is assigned a `visitTime` at most once.
- **Space:** $O(N)$ — `visitTime` array.

**Edge Cases Checklist:**
- [ ] No cycles (`-1` sinks) -> returns `-1`
- [ ] Path leading into an already-visited cycle (`visitTime[cur] < startTimer`) -> not double-counted
- [ ] Single cycle of length $10^5$ -> iterative walk, zero stack overflow

**Follow-Up Variations:**
- *Find the shortest cycle in a general unweighted graph:* Run BFS from each vertex `s` and check `dist[u] + dist[v] + 1` when `v != parent[u]`.

**Also Solve:** [05: Topological Sort](./05-topological-sort.md)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000`, `~0 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `boolean[] visited` for directed cycle detection | False positives on diamond DAGs | Use 3 states (`0 = unvisited, 1 = visiting, 2 = visited`) |
| Treating `v == parent` as a cycle in undirected graphs | Every edge immediately triggers `true` | Check `else if (v != parent)` |
| Forgetting to reset or scope `visitTime` in functional graphs | Earlier-walk nodes misidentified as cycles | Check `visitTime[cur] >= startTimer` |
| Recursive DFS on $N = 10^5$ directed chains | `StackOverflowError` | Use Kahn's algorithm or iterative walk |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is 2-state visited sufficient for undirected cycle detection, while directed graphs need 3 states?</summary>

In an undirected graph, every connected component is explored completely from its first vertex. If `u` sees an already-visited `v != parent`, `v` must be reachable via another path in the same component—forming a cycle. In a directed graph, `v` might have been fully explored in an earlier branch with no path back to `u` (a cross or forward edge), so we need `state == 1` to mean "`v` is currently an ancestor on the active path."

</details>

<details>
<summary>2. How does a 4-connected grid guarantee that any detected cycle has length at least 4?</summary>

A 4-connected grid is bipartite (color `(r + c) % 2`), so every cycle has even length. Since parallel edges don't exist between distinct grid cells, the minimum possible cycle length is `4`.

</details>

## 10. Quick Revise Card
- **Recognise:** Undirected cycle -> Parent check; Directed cycle -> 3-color DFS; Out-degree $\le 1$ -> Timestamp walk.
- **Core Template (~10 lines):**
```java
// dsa/templates/DirectedCycleQuick.java
boolean dfs(int u, List<List<Integer>> adj, int[] state) {
    state[u] = 1;
    for (int v : adj.get(u))
        if (state[v] == 1 || (state[v] == 0 && dfs(v, adj, state))) return true;
    state[u] = 2;
    return false;
}
```
- **Complexity:** Time $O(V + E)$ | Space $O(V)$
- **Three Pitfalls:** (1) 2-state DFS on directed graphs; (2) Missing `v != parent` in undirected; (3) Missing `visitTime[cur] >= startTimer`.
- **60-Second Spoken Recap:** "Undirected cycle detection uses BFS/DFS with parent tracking so we don't mistake the incoming edge for a cycle. Directed cycle detection uses 3-color DFS (`0/1/2`) to distinguish active-stack back-edges from harmless cross-edges. For functional graphs, an iterative timestamp walk finds the longest cycle in $O(N)$ time."
- **Flashcards:**
  - **Q1:** What do the 3 states mean in directed cycle detection? **A1:** `0` = unvisited, `1` = on active recursion stack, `2` = completely explored.
  - **Q2:** Why does a diamond DAG fail if you use `boolean[] visited`? **A2:** The shared sink is already visited from the first branch, causing a false-positive cycle on the second branch.
  - **Q3:** In a functional graph, how do you know a visited node belongs to the current walk? **A3:** `visitTime[cur] >= startTimer`.
  - **Q4:** What is the shortest possible cycle in a 4-connected grid? **A4:** Length 4 (grids are bipartite).
  - **Q5:** Which nodes are "eventually safe" in a directed graph? **A5:** Nodes that cannot reach any cycle.

## 11. Further Reading
- [05: Topological Sort](./05-topological-sort.md)
- [09: Bipartite and Coloring](./09-bipartite-and-coloring.md)

---

**Navigation:** [<- Previous](./03-multi-source-bfs-and-level-bfs.md) | [Module Index](./README.md) | [Next ->](./05-topological-sort.md)
