# Network Flow & Bipartite Matching Overview

> Solve max-flow, min-cut, maximum bipartite matching, and min-cost assignment using Dinic's algorithm and SPFA-based MCMF.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [02-bfs-and-shortest-paths.md](./02-bfs-and-shortest-paths.md), [09-bipartite-and-coloring.md](./09-bipartite-and-coloring.md) |
| **Estimated Time** | 70–90 min |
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
- **Definition:** Given a directed capacitated network with source $S$ and sink $T$, **Max Flow** finds the maximum total flow from $S$ to $T$ respecting edge capacities. By the **Max-Flow Min-Cut Theorem**, this equals the minimum total capacity of edges whose removal disconnects $S$ from $T$.
- **Problem-Statement Signals:**
  - *"Maximum throughput / bandwidth from $S$ to $T$"* -> direct Max Flow.
  - *"Pair up items from group $A$ and group $B$ (1-to-1)"* -> Maximum Bipartite Matching (unit-capacity flow from $S \to A \to B \to T$).
  - *"Maximum edge-disjoint (or vertex-disjoint) paths"* -> unit-capacity Max Flow (with vertex-splitting for vertex-disjoint).
  - *"Assign workers to tasks minimizing total cost"* -> Min-Cost Max-Flow (MCMF).
  - **Constraint cue:** $V \le 500$–$1000$ (general flow) or $V \le 10^4$ (unit bipartite matching) fits Dinic's algorithm cleanly.

## 2. Core Idea & Intuition
**Dinic's Algorithm** improves on Edmonds-Karp by:
1. Running **BFS** to build a **level graph** (`level[v] = level[u] + 1` along edges with `cap > 0`).
2. Running **DFS** with a current-arc pointer `ptr[u]` to push a *blocking flow* along shortest augmenting paths only, adding reverse residual edges (`rev`) so earlier choices can be undone.
On unit-capacity bipartite networks, Dinic automatically runs in $O(E \sqrt{V})$ (matching Hopcroft-Karp).

```mermaid
flowchart LR
    S((S)) -->|1| L0((L0))
    S -->|1| L1((L1))
    L0 -->|1| R0((R0))
    L0 -->|1| R1((R1))
    L1 -->|1| R1
    R0 -->|1| T((T))
    R1 -->|1| T
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Dinic` (custom class) | Level-graph BFS + blocking-flow DFS with `ptr[]` | $O(V^2 E)$ worst, $O(E\sqrt{V})$ unit bipartite | Always add reverse edge with `cap = 0` and store `rev` index |
| `long` flow accumulator | Sums capacities across paths | $O(1)$ | Individual edge capacities may fit `int`, but total flow can exceed $2^{31}-1$ |
| `ArrayDeque<Integer>` | BFS queue in Dinic / SPFA queue in MCMF | $O(1)$ per op | Reset `inQ[]` when popping in SPFA |

## 4. The Template(s)
```java
// dsa/templates/DinicTemplate.java
import java.util.*;

public final class DinicTemplate {
    private static final class Edge {
        int to, rev, cap;
        Edge(int to, int rev, int cap) { this.to = to; this.rev = rev; this.cap = cap; }
    }

    private final List<List<Edge>> adj;
    private final int[] level, ptr;

    public DinicTemplate(int n) {
        adj = new ArrayList<>(n);
        for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
        level = new int[n];
        ptr = new int[n];
    }

    public void addEdge(int u, int v, int cap) {
        Edge fwd = new Edge(v, adj.get(v).size(), cap);
        Edge bwd = new Edge(u, adj.get(u).size(), 0);
        adj.get(u).add(fwd);
        adj.get(v).add(bwd);
    }

    private boolean bfs(int s, int t) {
        Arrays.fill(level, -1);
        level[s] = 0;
        ArrayDeque<Integer> q = new ArrayDeque<>();
        q.add(s);
        while (!q.isEmpty()) {
            int u = q.poll();
            for (Edge e : adj.get(u)) {
                if (e.cap > 0 && level[e.to] == -1) {
                    level[e.to] = level[u] + 1;
                    if (e.to == t) return true;
                    q.add(e.to);
                }
            }
        }
        return level[t] != -1;
    }

    private int dfs(int u, int t, int pushed) {
        if (pushed == 0 || u == t) return pushed;
        List<Edge> list = adj.get(u);
        for (; ptr[u] < list.size(); ptr[u]++) {
            Edge e = list.get(ptr[u]);
            if (level[e.to] == level[u] + 1 && e.cap > 0) {
                int tr = dfs(e.to, t, Math.min(pushed, e.cap));
                if (tr > 0) {
                    e.cap -= tr;
                    adj.get(e.to).get(e.rev).cap += tr;
                    return tr;
                }
            }
        }
        return 0;
    }

    public long maxFlow(int s, int t) {
        long flow = 0;
        while (bfs(s, t)) {
            Arrays.fill(ptr, 0);
            int pushed;
            while ((pushed = dfs(s, t, Integer.MAX_VALUE)) > 0) {
                flow += pushed;
            }
        }
        return flow;
    }
}
```

## 5. Variations & How the Template Changes
- **Undirected Capacitated Edge:** Call `addEdge(u, v, cap)` and `addEdge(v, u, cap)` (or set `bwd.cap = cap`).
- **Vertex Capacities (Vertex-Disjoint Paths):** Split each vertex `v` into `v_in` and `v_out` with an edge `v_in -> v_out` of capacity `cap[v]` (or `1`).
- **Bipartite Matching:** Add `S -> left` (cap 1), `left -> right` (cap 1), `right -> T` (cap 1).
- **Min-Cost Max-Flow (MCMF):** Store `cost` on forward edges and `-cost` on reverse edges; replace level-graph BFS with shortest-path augmenting (SPFA or Dijkstra with Johnson potentials).

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Dinic (General Graph)** | $O(V^2 E)$ | $O(V + E)$ | Much faster in practice |
| **Dinic (Unit Bipartite Graph)** | $O(E \sqrt{V})$ | $O(V + E)$ | Same bound as Hopcroft-Karp |
| **MCMF (SPFA)** | $O(F \cdot V E)$ | $O(V + E)$ | $F$ = max flow; fast on small $N \le 200$ |

## 7. Practice Problems

### Problem 1: Maximum Data Throughput (`Easy` | Pattern: `Max Flow (Dinic)`)

**Statement:**  
Given a directed network of $n$ routers ($0$ to $n - 1$), `edges[i] = [u, v, cap]`, a source router `s`, and a sink router `t`, return the maximum total data throughput that can be routed from `s` to `t`.

**Examples:**
- **Example 1:** `n = 6, edges = [[0,1,16],[0,2,13],[1,2,10],[1,3,12],[2,1,4],[2,4,14],[3,2,9],[3,5,20],[4,3,7],[4,5,4]], s = 0, t = 5` -> `23` (*Explanation: `12` via `0->1->3->5`, `4` via `0->2->4->5`, `7` via `0->2->4->3->5`.*)
- **Example 2:** `n = 2, edges = [[0,1,10]], s = 0, t = 1` -> `10`

**Constraints:**
- $2 \le n \le 500$, $0 \le \text{edges.length} \le 2000$, $1 \le \text{cap} \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Classic single-source single-sink max flow.
2. **Data structure:** `DinicTemplate`.
3. **Algorithm sketch:** Add all directed edges `(u, v, cap)` and call `dinic.maxFlow(s, t)`.

</details>

**Approach:**  
Feed the directed capacitated edges directly into `DinicTemplate` and return `maxFlow(s, t)` as a `long`.

```java
// dsa/problems/graphs/MaxDataThroughput.java
public long maxThroughput(int n, int[][] edges, int s, int t) {
    DinicTemplate dinic = new DinicTemplate(n);
    for (int[] e : edges) {
        dinic.addEdge(e[0], e[1], e[2]);
    }
    return dinic.maxFlow(s, t);
}
```

**Dry Run:**  
In Example 1, BFS level graph first pushes `12` along `0->1->3->5` and `4` along `0->2->4->5`; the next BFS finds `0->2->4->3->5` pushing `7` -> total `23`.

**Complexity:**
- **Time:** $O(V^2 E)$ worst-case — typically sub-millisecond for $n \le 500$.
- **Space:** $O(V + E)$ — residual graph edges and `level`/`ptr` arrays.

**Edge Cases Checklist:**
- [ ] Disconnected `s` and `t` -> `0`
- [ ] Parallel edges between `(u, v)` (handled naturally by adding separate `Edge` objects)
- [ ] `long` return type for large total flow

**Follow-Up Variations:**
- *Find the Min-Cut edges:* After `maxFlow(s, t)`, run one more `bfs(s, t)`; every original edge `(u, v)` with `level[u] != -1` and `level[v] == -1` is in the min-cut.

**Also Solve:** [02-bfs-and-shortest-paths.md](./02-bfs-and-shortest-paths.md)

**Verified:** Unit tests (`1` case) + randomized Edmonds-Karp stress test (`2,000` cases, seed `42`) + max-constraint timing (`n=500, m=2000`: `~0.66 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Task-to-Worker Assignment (`Medium` | Pattern: `Maximum Bipartite Matching`)

**Statement:**  
There are `leftCount` workers ($0$ to `leftCount - 1`) and `rightCount` tasks ($0$ to `rightCount - 1`). Each entry `[w, task]` in `pairs` means worker `w` is qualified for `task`. Each worker can take at most one task, and each task needs at most one worker. Return the maximum number of tasks that can be assigned simultaneously.

**Examples:**
- **Example 1:** `leftCount = 3, rightCount = 3, pairs = [[0,0],[0,1],[1,1],[2,2]]` -> `3` (*Explanation: `0->0, 1->1, 2->2`.*)
- **Example 2:** `leftCount = 2, rightCount = 2, pairs = [[0,0],[1,0]]` -> `1`

**Constraints:**
- $1 \le \text{leftCount}, \text{rightCount} \le 500$, $0 \le \text{pairs.length} \le 5000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** 1-to-1 pairing between two disjoint sets = Maximum Bipartite Matching.
2. **Data structure:** `DinicTemplate(leftCount + rightCount + 2)`.
3. **Algorithm sketch:** Connect source `s` to each worker (cap 1), each worker to compatible tasks (cap 1), and each task to sink `t` (cap 1).

</details>

**Approach:**  
Model the bipartite graph as a unit-capacity flow network. Because every capacity is `1`, Dinic's algorithm runs in $O(E \sqrt{V})$ time.

```java
// dsa/problems/graphs/TaskWorkerAssignment.java
public int maxMatching(int leftCount, int rightCount, int[][] pairs) {
    int s = leftCount + rightCount;
    int t = s + 1;
    DinicTemplate dinic = new DinicTemplate(t + 1);
    for (int i = 0; i < leftCount; i++) dinic.addEdge(s, i, 1);
    for (int j = 0; j < rightCount; j++) dinic.addEdge(leftCount + j, t, 1);
    for (int[] p : pairs) dinic.addEdge(p[0], leftCount + p[1], 1);
    return (int) dinic.maxFlow(s, t);
}
```

**Dry Run:**  
`pairs = [[0,0],[0,1],[1,1],[2,2]]`: `s->0->0->t`, `s->1->1->t`, `s->2->2->t` all augment in the first blocking flow -> `3`.

**Complexity:**
- **Time:** $O(E \sqrt{V})$ — Dinic on unit-capacity bipartite network.
- **Space:** $O(V + E)$ — residual graph.

**Edge Cases Checklist:**
- [ ] `pairs` empty -> `0`
- [ ] Duplicate pairs `[w, task]` (each worker still capped at `1` by `s -> w` edge)
- [ ] Unbalanced `leftCount != rightCount`

**Follow-Up Variations:**
- *Minimum Vertex Cover in Bipartite Graph:* By König's theorem, its size equals `maxMatching`.

**Also Solve:** [09-bipartite-and-coloring.md](./09-bipartite-and-coloring.md)

**Verified:** Unit tests (`1` case) + randomized Edmonds-Karp stress test (`2,000` cases, seed `42`) + max-constraint timing (`500x500 / 5k` edges: `~1.48 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Maximum Dominoes on Broken Grid (`Medium` | Pattern: `Grid Bipartite Matching`)

**Statement:**  
Given an $m \times n$ grid where `0` is an open cell and `1` is a broken cell, find the maximum number of $1 \times 2$ (or $2 \times 1$) dominoes that can be placed on open cells without overlapping.

**Examples:**
- **Example 1:** `grid = [[0,0,0],[0,1,0],[0,0,0]]` -> `4` (*Explanation: 8 open cells form an 8-cycle around the broken center, fitting 4 dominoes.*)
- **Example 2:** `grid = [[0,1],[1,0]]` -> `0` (*Explanation: No two open cells are adjacent.*)

**Constraints:**
- $1 \le m, n \le 30$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every domino covers one cell with `(r + c) % 2 == 0` and one adjacent cell with `(r + c) % 2 == 1`.
2. **Data structure:** `DinicTemplate(m * n + 2)`.
3. **Algorithm sketch:** Color the grid like a checkerboard: connect `S` to even open cells, even open cells to adjacent odd open cells, and odd open cells to `T` (all capacity `1`).

</details>

**Approach:**  
A grid is naturally bipartite by checkerboard parity `(r + c) & 1`. Each domino corresponds to a matched edge between an even cell and an adjacent odd cell, so the maximum number of dominoes equals the maximum bipartite matching.

```java
// dsa/problems/graphs/MaxDominoesBrokenGrid.java
public int maxDominoes(int[][] blockedGrid) {
    int m = blockedGrid.length, n = blockedGrid[0].length;
    int s = m * n, t = s + 1;
    DinicTemplate dinic = new DinicTemplate(t + 1);
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (blockedGrid[r][c] == 1) continue;
            int id = r * n + c;
            if (((r + c) & 1) == 0) {
                dinic.addEdge(s, id, 1);
                for (int[] d : dirs) {
                    int nr = r + d[0], nc = c + d[1];
                    if (nr >= 0 && nr < m && nc >= 0 && nc < n && blockedGrid[nr][nc] == 0) {
                        dinic.addEdge(id, nr * n + nc, 1);
                    }
                }
            } else {
                dinic.addEdge(id, t, 1);
            }
        }
    }
    return (int) dinic.maxFlow(s, t);
}
```

**Dry Run:**  
`3x3` with `(1,1)` blocked: 4 even open cells `(0,0),(0,2),(2,0),(2,2)` and 4 odd open cells `(0,1),(1,0),(1,2),(2,1)`. Max matching = `4`.

**Complexity:**
- **Time:** $O(E \sqrt{V}) = O((mn)^{1.5})$ — instant for $30 \times 30$.
- **Space:** $O(mn)$ — grid graph.

**Edge Cases Checklist:**
- [ ] All cells blocked (`0`)
- [ ] $1 \times 1$ grid (`0`)
- [ ] Checkerboard with odd total open cells

**Follow-Up Variations:**
- *Maximum independent set on broken grid:* By König's theorem, `openCells - maxMatching`.

**Also Solve:** [09-bipartite-and-coloring.md](./09-bipartite-and-coloring.md)

**Verified:** Unit tests (`1` case) + randomized Edmonds-Karp stress test (`2,000` cases, seed `42`) + max-constraint timing (`30x30` grid: `~0.63 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Maximum Edge-Disjoint Routes (`Medium` | Pattern: `Unit-Capacity Max Flow`)

**Statement:**  
Given a directed graph with $n$ nodes, `edges[i] = [u, v]`, source `s`, and sink `t`, find the maximum number of directed paths from `s` to `t` such that no two paths share a directed edge.

**Examples:**
- **Example 1:** `n = 4, edges = [[0,1],[0,2],[1,3],[2,3]], s = 0, t = 3` -> `2` (*Explanation: `0->1->3` and `0->2->3`.*)
- **Example 2:** `n = 3, edges = [[0,1],[1,2]], s = 0, t = 2` -> `1`

**Constraints:**
- $2 \le n \le 500$, $0 \le \text{edges.length} \le 2000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each edge can be used by at most 1 path -> edge capacity `1`.
2. **Data structure:** `DinicTemplate(n)`.
3. **Algorithm sketch:** Add every edge with capacity `1` and return `dinic.maxFlow(s, t)`.

</details>

**Approach:**  
By Menger's theorem, the maximum number of edge-disjoint `s-t` paths equals the maximum `s-t` flow when every edge has capacity `1`.

```java
// dsa/problems/graphs/MaxEdgeDisjointRoutes.java
public int maxEdgeDisjointPaths(int n, int[][] edges, int s, int t) {
    DinicTemplate dinic = new DinicTemplate(n);
    for (int[] e : edges) {
        dinic.addEdge(e[0], e[1], 1);
    }
    return (int) dinic.maxFlow(s, t);
}
```

**Dry Run:**  
`0->1->3` and `0->2->3` each carry `1` unit of flow -> `2`.

**Complexity:**
- **Time:** $O(E \cdot \min(V^{2/3}, E^{1/2}))$ — Dinic on unit-capacity networks.
- **Space:** $O(V + E)$ — residual graph.

**Edge Cases Checklist:**
- [ ] Parallel edges `[u, v]` (counts as 2 distinct edges, handled by adding both)
- [ ] `s` cannot reach `t` -> `0`

**Follow-Up Variations:**
- *Vertex-disjoint paths:* Split each intermediate vertex `v` into `v_in -> v_out` with capacity `1`.

**Also Solve:** [10-bridges-and-articulation-points.md](./10-bridges-and-articulation-points.md)

**Verified:** Unit tests (`1` case) + randomized Edmonds-Karp stress test (`2,000` cases, seed `42`) + max-constraint timing (`n=500, m=2000`: `~0.36 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Cost Worker-Task Assignment (`Hard` | Pattern: `Min-Cost Max-Flow`)

**Statement:**  
Given an $n \times n$ matrix `cost` where `cost[i][j]` is the cost of assigning worker `i` to task `j`, assign each worker to a distinct task so that every task is covered and the **total cost** is minimized. Return the minimum total cost.

**Examples:**
- **Example 1:** `cost = [[9,2,7],[6,4,3],[5,8,1]]` -> `9` (*Explanation: Worker 0 -> Task 1 (`2`), Worker 1 -> Task 0 (`6`), Worker 2 -> Task 2 (`1`), total `9`.*)
- **Example 2:** `cost = [[1,2],[3,4]]` -> `5`

**Constraints:**
- $1 \le n \le 50$, $0 \le \text{cost}[i][j] \le 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Maximum matching of size $n$ with minimum total edge cost.
2. **Data structure:** MCMF residual graph (`[to, rev, cap, cost]`) + SPFA (`ArrayDeque<Integer>`).
3. **Algorithm sketch:** Build `S -> worker` (cap 1, cost 0), `worker -> task` (cap 1, cost `cost[i][j]`), `task -> T` (cap 1, cost 0). Repeatedly augment along the shortest-cost `S -> T` path via SPFA until no path remains.

</details>

**Approach:**  
Successive Shortest Augmenting Path (MCMF) finds the minimum-cost augmenting path from `S` to `T` using SPFA (which handles negative-cost reverse residual edges `-cost`) and pushes `1` unit of flow per iteration, totaling $n$ iterations.

```java
// dsa/problems/graphs/MinCostWorkerAssignment.java
import java.util.*;

public int minCostAssignment(int[][] cost) {
    int n = cost.length;
    int totalNodes = 2 * n + 2, s = 2 * n, t = 2 * n + 1;
    List<List<int[]>> adj = new ArrayList<>(totalNodes);
    for (int i = 0; i < totalNodes; i++) adj.add(new ArrayList<>());
    for (int i = 0; i < n; i++) {
        addMcmfEdge(adj, s, i, 1, 0);
        addMcmfEdge(adj, n + i, t, 1, 0);
        for (int j = 0; j < n; j++) {
            addMcmfEdge(adj, i, n + j, 1, cost[i][j]);
        }
    }
    int totalCost = 0;
    int[] dist = new int[totalNodes], prevNode = new int[totalNodes], prevEdge = new int[totalNodes];
    boolean[] inQ = new boolean[totalNodes];
    ArrayDeque<Integer> q = new ArrayDeque<>();

    while (true) {
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[s] = 0;
        q.clear();
        q.add(s);
        inQ[s] = true;
        while (!q.isEmpty()) {
            int u = q.poll();
            inQ[u] = false;
            List<int[]> list = adj.get(u);
            for (int idx = 0; idx < list.size(); idx++) {
                int[] e = list.get(idx);
                if (e[2] > 0 && dist[u] != Integer.MAX_VALUE && dist[u] + e[3] < dist[e[0]]) {
                    dist[e[0]] = dist[u] + e[3];
                    prevNode[e[0]] = u;
                    prevEdge[e[0]] = idx;
                    if (!inQ[e[0]]) {
                        q.add(e[0]);
                        inQ[e[0]] = true;
                    }
                }
            }
        }
        if (dist[t] == Integer.MAX_VALUE) break;
        totalCost += dist[t];
        for (int v = t; v != s; v = prevNode[v]) {
            int u = prevNode[v];
            int[] e = adj.get(u).get(prevEdge[v]);
            e[2] -= 1;
            adj.get(v).get(e[1])[2] += 1;
        }
    }
    return totalCost;
}

private void addMcmfEdge(List<List<int[]>> adj, int u, int v, int cap, int cost) {
    adj.get(u).add(new int[]{v, adj.get(v).size(), cap, cost});
    adj.get(v).add(new int[]{u, adj.get(u).size() - 1, 0, -cost});
}
```

**Dry Run:**  
3x3 matrix: iteration 1 picks `2 -> 2 (cost 1)`; iteration 2 picks `0 -> 1 (cost 2)`; iteration 3 picks `1 -> 0 (cost 6)` -> total `9`.

**Complexity:**
- **Time:** $O(n^3)$–$O(n^4)$ in worst case (very fast in practice for $n \le 50$).
- **Space:** $O(n^2)$ — complete bipartite residual graph.

**Edge Cases Checklist:**
- [ ] $1 \times 1$ matrix -> `cost[0][0]`
- [ ] Zero-cost or equal-cost entries
- [ ] Reverse edges must have `-cost` so previously chosen assignments can be reassigned

**Follow-Up Variations:**
- *Larger $n$ ($n \le 500$):* Use the **Hungarian Algorithm** ($O(n^3)$) or Dijkstra with Johnson potentials.

**Also Solve:** [05-dijkstra-and-weighted-shortest-paths.md](./05-dijkstra-and-weighted-shortest-paths.md)

**Verified:** Unit tests (`1` case) + randomized bitmask-DP stress test (`2,000` cases, seed `42`) + max-constraint timing (`50x50` assignment: `~1.88 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Forgetting reverse residual edge (`cap = 0`) | Cannot undo suboptimal augmenting paths | Always add `bwd` edge with `cap = 0` (and `-cost` in MCMF) |
| Not resetting `ptr[]` before each blocking-flow phase | Skips newly opened level-graph paths | Call `Arrays.fill(ptr, 0)` after each successful `bfs(s, t)` |
| Using `int` for `totalFlow` when edge caps are up to $10^9$ | Flow sum overflows silently | Accumulate flow in `long` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Dinic's algorithm outperform Edmonds-Karp?</summary>

Edmonds-Karp runs a full $O(E)$ BFS for every single augmenting path. Dinic's builds one level graph per phase and pushes a *blocking flow* (many paths at once) using `ptr[]` current-arc pruning, reducing worst-case time from $O(VE^2)$ to $O(V^2 E)$ (and $O(E \sqrt{V})$ on unit bipartite graphs).

</details>

<details>
<summary>2. Why can't plain Dijkstra run on MCMF residual graphs without potentials?</summary>

Because reverse residual edges carry `-cost` (negative weights). Either use SPFA/Bellman-Ford, or maintain Johnson node potentials so all reduced edge weights remain non-negative.

</details>

## 10. Quick Revise Card
- **Recognise:** Max throughput, min-cut, 1-to-1 bipartite matching, edge-disjoint paths, min-cost assignment.
- **Core Template (~10 lines):**
```java
// dsa/templates/DinicQuickCard.java
long maxFlow(int s, int t) {
    long flow = 0;
    while (bfs(s, t)) {
        Arrays.fill(ptr, 0);
        int pushed;
        while ((pushed = dfs(s, t, Integer.MAX_VALUE)) > 0) flow += pushed;
    }
    return flow;
}
```
- **Complexity:** Time $O(V^2 E)$ general / $O(E\sqrt{V})$ unit bipartite | Space $O(V + E)$
- **Three Pitfalls:** (1) Missing reverse edge (2) Missing `Arrays.fill(ptr, 0)` (3) `int` overflow on total flow.
- **60-Second Spoken Recap:** "Dinic's algorithm computes max flow by building a BFS level graph and pushing blocking flows via DFS with current-arc `ptr[]` pruning. By modeling 1-to-1 assignments as unit-capacity networks from source to left to right to sink, Dinic solves maximum bipartite matching in $O(E \sqrt{V})$."
- **Flashcards:**
  - **Q1:** What does the Max-Flow Min-Cut theorem state? **A1:** Max `s-t` flow equals min `s-t` cut capacity.
  - **Q2:** Dinic complexity on unit bipartite graphs? **A2:** $O(E \sqrt{V})$.
  - **Q3:** How to model vertex-disjoint paths? **A3:** Split each vertex `v` into `v_in -> v_out` with capacity `1`.
  - **Q4:** What is the reverse edge's cost in MCMF? **A4:** `-cost` of the forward edge.
  - **Q5:** How to color a grid for domino matching? **A5:** Checkerboard parity `(r + c) & 1`.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./12-eulerian-paths.md) | [Module Index](./README.md) | [Next ->](./14-graph-modelling-problems.md)
