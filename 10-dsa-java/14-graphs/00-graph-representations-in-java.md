# 00 — Graph Representations in Java

> Choose the right graph representation—adjacency list, adjacency matrix, edge list, or implicit grid—to match density, edge weights, and query patterns without blowing memory or time budgets.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [Module 01: Java Toolbox](../01-java-toolbox/00-shared-classes.md), [Module 02: Java Collections](../02-java-collections/README.md) |
| **Estimated Time** | 40–55 min |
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
- **Definition:** A graph $G = (V, E)$ models pairwise relationships (edges $E$) among entities (vertices $V$). In Java, how you store $G$ determines whether neighbor iteration is $O(\deg(u))$ or $O(V)$, and whether edge lookup is $O(1)$ or $O(\deg(u))$.
- **Problem-Statement Signals:**
  - *Sparse graph ($V \le 10^5, E \le 2 \cdot 10^5$)* -> Adjacency list (`List<List<Integer>>` or `List<List<int[]>>`), because a $V \times V$ matrix would allocate $10^{10}$ entries and OOM.
  - *Dense graph or $O(1)$ edge existence check ($V \le 10^3$)* -> Adjacency matrix (`int[][]` or `boolean[][]`).
  - *Edge-sorting / DSU algorithms (Kruskal, Bellman-Ford)* -> Edge list (`int[][] edges`) directly.
  - *2D grid or state transitions* -> Implicit graph (no explicit edge list needed; neighbors are computed on the fly).

## 2. Core Idea & Intuition
Every graph representation trades off **neighbor iteration speed**, **edge-lookup speed**, and **memory**:

```
Undirected Edge List: [[0,1], [1,2], [2,0]]  (n = 3)

Adjacency List:          Adjacency Matrix:        Edge List:
0 -> [1, 2]                0  1  2                [0, 1]
1 -> [0, 2]             0 [0, 1, 1]               [1, 2]
2 -> [1, 0]             1 [1, 0, 1]               [2, 0]
                        2 [1, 1, 0]
Space: O(V + E)          Space: O(V^2)            Space: O(E)
```

In competitive programming and interviews, `List<List<Integer>>` (via `dsa.Toolbox`) is the default for unweighted graphs, and `List<List<int[]>>` (storing `{neighbor, weight}`) is the default for weighted graphs.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Toolbox.buildUndirectedGraph(n, edges)` | Builds `List<List<Integer>>` | $O(V + E)$ | Assumes `0`-indexed vertices in `[0, n - 1]` |
| `Toolbox.buildDirectedGraph(n, edges)` | Builds directed `List<List<Integer>>` | $O(V + E)$ | Direction is `e[0] -> e[1]` |
| `Toolbox.buildWeightedGraph(n, edges, dir)` | Builds `List<List<int[]>>` (`{v, w}`) | $O(V + E)$ | Remember index `0` is neighbor, `1` is weight |
| `Toolbox.Node` | Object-oriented graph node (`val`, `neighbors`) | $O(1)$ per link | Use `HashMap<Node, Node>` for cloning/visited |
| `int[][]` / `boolean[][]` | Adjacency matrix | $O(1)$ lookup | $O(V^2)$ memory; never use for $V > 3000$ |

## 4. The Template(s)
```java
// dsa/templates/GraphRepTemplate.java
// Reuse Toolbox builders for standard 0-indexed graphs:
List<List<Integer>> adj = Toolbox.buildUndirectedGraph(n, edges);
List<List<Integer>> dag = Toolbox.buildDirectedGraph(n, edges);
List<List<int[]>> wAdj = Toolbox.buildWeightedGraph(n, weightedEdges, false);

// For 1-indexed vertices (1..n), allocate n + 1 lists:
List<List<Integer>> adj1 = new ArrayList<>(n + 1);
for (int i = 0; i <= n; i++) adj1.add(new ArrayList<>());
for (int[] e : edges) {
    adj1.get(e[0]).add(e[1]);
    adj1.get(e[1]).add(e[0]);
}
```

## 5. Variations & How the Template Changes
- **String/Arbitrary Vertex Labels:** Map each label to an integer ID `0..k-1` using `Map<String, Integer> id = new HashMap<>()` (`id.computeIfAbsent(s, k -> id.size())`), or use `Map<String, List<String>>` directly when $V$ is small.
- **Compressed Sparse Row (CSR) / `int[] head, next, to`:** When $V, E \ge 5 \cdot 10^5$ and `ArrayList<Integer>` boxing overhead matters, use flat primitive arrays `head[u]`, `to[edgeIdx]`, `next[edgeIdx]` for zero-allocation traversal.
- **Directed vs Undirected:** Undirected graphs add both `(u, v)` and `(v, u)`, so total adjacency entries equal $2E$.

## 6. Complexity Analysis
| Representation | Space | Check Edge $(u, v)$ | Iterate Neighbors of $u$ | Add Edge |
| :--- | :---: | :---: | :---: | :---: |
| **Adjacency List** | $O(V + E)$ | $O(\deg(u))$ | $O(\deg(u))$ | $O(1)$ amortized |
| **Adjacency Matrix** | $O(V^2)$ | $O(1)$ | $O(V)$ | $O(1)$ |
| **Edge List** | $O(E)$ | $O(E)$ | $O(E)$ | $O(1)$ |

## 7. Practice Problems

### Problem 1: Degree Sequence & Simple-Graph Audit (`Easy` | Pattern: `Edge List Scan`)

**Statement:**  
Given `n` vertices (`0` to `n - 1`) and an undirected edge list `edges` where each entry is `[u, v]`, compute:
1. An integer array `degrees` of length `n` where `degrees[i]` is the degree of vertex `i` (a self-loop `[u, u]` contributes `2` to `degrees[u]`).
2. A boolean `isSimple` that is `true` if and only if the graph has no self-loops (`u == v`) and no parallel (duplicate) undirected edges.

**Examples:**
- **Example 1:** `n = 4, edges = [[0, 1], [1, 2], [2, 0]]` -> `degrees = [2, 2, 2, 0], isSimple = true` (*Explanation: Triangle on `0, 1, 2`; vertex `3` is isolated; no loops or duplicates.*)
- **Example 2:** `n = 3, edges = [[0, 0], [0, 1], [1, 0]]` -> `degrees = [4, 2, 0], isSimple = false` (*Explanation: `[0, 0]` is a self-loop adding 2 to vertex 0, and `[0, 1]`/`[1, 0]` are parallel edges.*)

**Constraints:**
- $1 \le n \le 10^5$
- $0 \le \text{edges.length} \le 2 \cdot 10^5$
- $0 \le u, v < n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We only need degrees and duplicate detection—building a full adjacency list is unnecessary.
2. **Data structure:** An `int[n]` array for degrees and a `HashSet<Long>` packing `(min(u, v), max(u, v))` into a 64-bit key.
3. **Algorithm sketch:** Loop over `edges`, increment `deg[u]` and `deg[v]`, check `u == v`, and check if the canonical `(lo, hi)` pair is already in the set.

</details>

**Approach:**  
Scanning the edge list once in $O(E)$ avoids allocating `n` `ArrayList`s. Packing `lo = Math.min(u, v)` in the upper 32 bits and `hi = Math.max(u, v)` in the lower 32 bits of a `long` creates a collision-free canonical key for undirected edges in `HashSet<Long>`.

```java
// dsa/problems/Graphs/GraphAudit.java
public record AuditResult(int[] degrees, boolean isSimple) {}

public AuditResult audit(int n, int[][] edges) {
    int[] deg = new int[n];
    boolean simple = true;
    Set<Long> seen = new HashSet<>(edges.length * 2 + 1);
    for (int[] e : edges) {
        int u = e[0], v = e[1];
        deg[u]++;
        deg[v]++;
        if (u == v) {
            simple = false;
        } else {
            int lo = Math.min(u, v), hi = Math.max(u, v);
            long key = (((long) lo) << 32) | (hi & 0xffffffffL);
            if (!seen.add(key)) simple = false;
        }
    }
    return new AuditResult(deg, simple);
}
```

**Dry Run:**  
For `edges = [[0, 0], [0, 1], [1, 0]]`:
- `[0, 0]`: `deg[0]` becomes `2`, `u == v` sets `simple = false`.
- `[0, 1]`: `deg[0] = 3, deg[1] = 1`, key `(0, 1)` added.
- `[1, 0]`: `deg[1] = 2, deg[0] = 4`, key `(0, 1)` already in `seen`, `simple` stays `false`.

**Complexity:**
- **Time:** $O(N + E)$ — initializing `deg` takes $O(N)$, and each edge does $O(1)$ expected `HashSet` work.
- **Space:** $O(N + E)$ — `deg` array plus at most $E$ keys in `seen`.

**Edge Cases Checklist:**
- [ ] Empty `edges` (`degrees` all zeros, `isSimple = true`)
- [ ] Reversed duplicate `[u, v]` and `[v, u]`
- [ ] Self-loop `[u, u]` contributing `2` to `degrees[u]`

**Follow-Up Variations:**
- *Directed graph:* Pack `(u, v)` without `Math.min`/`Math.max`, and track `inDeg[n]` and `outDeg[n]` separately.

**Also Solve:** [Module 05: Hashing](../05-hashing/README.md)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 100,000`, `~42 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Universal Sink Detection in Adjacency Matrix (`Easy` | Pattern: `Adjacency Matrix Elimination`)

**Statement:**  
You are given an `n x n` binary adjacency matrix `adj` representing a directed graph on vertices `0` to `n - 1`, where `adj[u][v] == 1` indicates a directed edge `u -> v`. A **universal sink** is a vertex `k` such that:
- `k` has no outgoing edges to any other vertex (`adj[k][i] == 0` for all `i != k`), and
- Every other vertex has a directed edge to `k` (`adj[i][k] == 1` for all `i != k`).

Return the index of the universal sink, or `-1` if none exists. Solve it in $O(N)$ time.

**Examples:**
- **Example 1:** `adj = [[0,1,1],[0,0,1],[0,0,0]]` -> `2` (*Explanation: Vertices 0 and 1 both point to 2, and row 2 has all zeros.*)
- **Example 2:** `adj = [[0,1,0],[0,0,1],[1,0,0]]` -> `-1` (*Explanation: Directed 3-cycle; no vertex has out-degree 0.*)

**Constraints:**
- $1 \le n \le 1000$
- `adj[i][j]` $\in \{0, 1\}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Checking every cell is $O(N^2)$, yet we can rule out a candidate in $O(1)$ per comparison.
2. **Data structure:** A single integer `cand` initialized to `0`.
3. **Algorithm sketch:** For `i = 1..n-1`, if `adj[cand][i] == 1`, `cand` has an outgoing edge so `cand` cannot be a sink—switch `cand = i`. Afterward, verify `cand`'s row and column in $O(N)$.

</details>

**Approach:**  
There can be at most one universal sink. Whenever we inspect `adj[cand][i]`:
- If `adj[cand][i] == 1`, `cand` has an outgoing edge and is eliminated; `i` becomes the new candidate.
- If `adj[cand][i] == 0`, `i` lacks an incoming edge from `cand` and is eliminated; `cand` remains.

Thus one linear pass leaves at most one valid candidate, which we verify in $O(N)$ time.

```java
// dsa/problems/Graphs/UniversalSink.java
public int findUniversalSink(int[][] adj) {
    int n = adj.length;
    if (n == 0) return -1;
    int cand = 0;
    for (int i = 1; i < n; i++) {
        if (adj[cand][i] == 1) {
            cand = i;
        }
    }
    for (int i = 0; i < n; i++) {
        if (i == cand) continue;
        if (adj[cand][i] != 0 || adj[i][cand] != 1) return -1;
    }
    return cand;
}
```

**Dry Run:**  
`adj = [[0,1,1],[0,0,1],[0,0,0]]`:
- Start `cand = 0`.
- `i = 1`: `adj[0][1] == 1` -> `cand = 1`.
- `i = 2`: `adj[1][2] == 1` -> `cand = 2`.
- Verification: for `i = 0, 1`, `adj[2][i] == 0` and `adj[i][2] == 1`. Returns `2`.

**Complexity:**
- **Time:** $O(N)$ — at most $3(N - 1)$ matrix lookups.
- **Space:** $O(1)$ — constant extra variables.

**Edge Cases Checklist:**
- [ ] `n == 1` (single vertex is trivially a universal sink)
- [ ] Self-loop `adj[k][k] == 1` (ignored per definition)
- [ ] No sink exists (verification pass catches it and returns `-1`)

**Follow-Up Variations:**
- *Hidden matrix via oracle:* Same algorithm works if `adj[u][v]` is replaced by a query function `hasEdge(u, v)` (see Problem 5).

**Also Solve:** [Problem 5: Celebrity Identification](#problem-5-celebrity-identification-via-query-elimination-hard--pattern-linear-candidate-elimination)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 1,000`, `~0 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Deep Clone of an Undirected Graph (`Medium` | Pattern: `Graph Cloning BFS`)

> **See also:** LeetCode 133 — Clone Graph

**Statement:**  
Given a reference to a node `start` in a connected undirected graph represented with `Toolbox.Node` (`int val`, `List<Node> neighbors`), return a deep copy of the entire graph. Every node in the cloned graph must be a newly allocated `Toolbox.Node` instance with the exact same `val` and neighbor structure. If `start` is `null`, return `null`.

**Examples:**
- **Example 1:** Triangle `0 -- 1 -- 2 -- 0` -> New graph with 3 distinct `Node` objects with values `0, 1, 2` and identical undirected edges.
- **Example 2:** `start = null` -> `null`.

**Constraints:**
- $0 \le V \le 100$
- Node values are unique integers.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A graph can have cycles, so we must map each original `Node` to its cloned `Node` to avoid infinite loops and duplicate allocations.
2. **Data structure:** `Map<Toolbox.Node, Toolbox.Node>` + `ArrayDeque<Toolbox.Node>`.
3. **Algorithm sketch:** Clone `start` and put `(start, clone)` in the map. During BFS, for each neighbor `nb`, create its clone if absent in the map, enqueue `nb`, and append `map.get(nb)` to `map.get(cur).neighbors`.

</details>

**Approach:**  
`HashMap<Toolbox.Node, Toolbox.Node>` serves simultaneously as the **visited set** and the **old-to-new node lookup table**. Creating a node's clone right when it is first discovered (before enqueuing) guarantees every node is enqueued at most once and every edge is wired cleanly.

```java
// dsa/problems/Graphs/CloneGraph.java
public Toolbox.Node cloneGraph(Toolbox.Node start) {
    if (start == null) return null;
    Map<Toolbox.Node, Toolbox.Node> map = new HashMap<>();
    Deque<Toolbox.Node> q = new ArrayDeque<>();
    map.put(start, new Toolbox.Node(start.val));
    q.add(start);
    while (!q.isEmpty()) {
        Toolbox.Node cur = q.poll();
        Toolbox.Node copy = map.get(cur);
        for (Toolbox.Node nb : cur.neighbors) {
            Toolbox.Node nbCopy = map.get(nb);
            if (nbCopy == null) {
                nbCopy = new Toolbox.Node(nb.val);
                map.put(nb, nbCopy);
                q.add(nb);
            }
            copy.neighbors.add(nbCopy);
        }
    }
    return map.get(start);
}
```

**Dry Run:**  
On triangle `0 -- 1 -- 2 -- 0` starting at `0`:
- `map` gets `0 -> 0'`, `q = [0]`.
- Poll `0`: neighbors `1, 2` are unmapped -> create `1', 2'`, add to `map` and `q`; `0'.neighbors = [1', 2']`.
- Poll `1`: neighbors `0, 2` already in `map` -> `1'.neighbors = [0', 2']`.
- Poll `2`: neighbors `1, 0` already in `map` -> `2'.neighbors = [1', 0']`.

**Complexity:**
- **Time:** $O(V + E)$ — each node is polled once and each directed adjacency entry is processed once.
- **Space:** $O(V)$ — `HashMap` and `ArrayDeque` hold at most $V$ entries (excluding the output graph itself).

**Edge Cases Checklist:**
- [ ] `start == null` returns `null`
- [ ] Single node with no neighbors (or with a self-loop)
- [ ] Disconnected components? (Statement specifies connected; if disconnected, iterate over a list of all nodes)

**Follow-Up Variations:**
- *DFS implementation:* Replace `ArrayDeque` with a recursive helper passing `map`.

**Also Solve:** [01: BFS and DFS Patterns](./01-bfs-and-dfs-patterns.md)

**Verified:** Unit tests (2 cases, verifying structural isomorphism and zero shared object references) passed on JDK `25.0.1`.

---

### Problem 4: Maximal Network Rank of Two Distinct Hubs (`Medium` | Pattern: `Degree Counting`)

> **See also:** LeetCode 1615 — Maximal Network Rank

**Statement:**  
There are `n` network hubs numbered `0` to `n - 1` and a list of undirected cables `edges` (no self-loops or duplicate cables). The **network rank** of a pair of distinct hubs `(u, v)` is the total number of cables directly connected to either `u` or `v` (a cable connecting `u` and `v` directly is counted only once). Return the maximum network rank among all pairs of distinct hubs.

**Examples:**
- **Example 1:** `n = 4, edges = [[0,1],[0,3],[1,2],[1,3]]` -> `4` (*Explanation: Hubs 0 and 1 have degrees 2 and 3, sharing cable `[0,1]`, so rank = `2 + 3 - 1 = 4`.*)
- **Example 2:** `n = 5, edges = [[0,1],[0,3],[1,2],[1,3],[2,3],[2,4]]` -> `5` (*Explanation: Hubs 1 and 2 have degrees 3 and 3, sharing `[1,2]`, rank = `5`.*)

**Constraints:**
- $2 \le n \le 200$
- $0 \le \text{edges.length} \le \frac{n(n - 1)}{2}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Notice $n \le 200$, so $O(N^2)$ pair enumeration is fast—if checking whether `(u, v)` is connected takes $O(1)$.
2. **Data structure:** `int[n]` for `deg` and `boolean[n][n]` for `connected`.
3. **Algorithm sketch:** Compute `deg[u]` and `connected[u][v]` in one pass over `edges`, then return $\max_{i < j} (\text{deg}[i] + \text{deg}[j] - (\text{connected}[i][j] ? 1 : 0))$.

</details>

**Approach:**  
Combining two graph representations—a degree array and an $n \times n$ `boolean` adjacency matrix—lets us evaluate each pair `(i, j)` in $O(1)$ without scanning neighbor lists.

```java
// dsa/problems/Graphs/MaximalNetworkRank.java
public int maximalNetworkRank(int n, int[][] edges) {
    int[] deg = new int[n];
    boolean[][] connected = new boolean[n][n];
    for (int[] e : edges) {
        int u = e[0], v = e[1];
        deg[u]++;
        deg[v]++;
        connected[u][v] = true;
        connected[v][u] = true;
    }
    int best = 0;
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int rank = deg[i] + deg[j] - (connected[i][j] ? 1 : 0);
            if (rank > best) best = rank;
        }
    }
    return best;
}
```

**Dry Run:**  
For `n = 4, edges = [[0,1],[0,3],[1,2],[1,3]]`:
- `deg = [2, 3, 1, 2]`.
- Pair `(0, 1)`: `2 + 3 - 1 = 4`. Pair `(1, 3)`: `3 + 2 - 1 = 4`. Maximum is `4`.

**Complexity:**
- **Time:** $O(E + N^2)$ — $O(E)$ to build degrees/matrix, $O(N^2)$ to check all pairs.
- **Space:** $O(N^2)$ — for `connected[n][n]`.

**Edge Cases Checklist:**
- [ ] `edges` is empty (answer is `0`)
- [ ] Disconnected hubs with highest degrees (no subtraction needed since `connected[i][j]` is `false`)

**Follow-Up Variations:**
- *Large $N \le 10^5$:* Only inspect vertices with the top-2 largest degrees (there are at most $O(V)$ candidate pairs when checking top degrees, solvable in $O(V + E)$).

**Also Solve:** [Problem 1: Degree Sequence & Simple-Graph Audit](#problem-1-degree-sequence--simple-graph-audit-easy--pattern-edge-list-scan)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`n = 200`, `~0 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Celebrity Identification via Query Elimination (`Hard` | Pattern: `Linear Candidate Elimination`)

> **See also:** LeetCode 277 — Find the Celebrity

**Statement:**  
At a gathering of `n` people (`0` to `n - 1`), a **celebrity** is defined as someone whom every other person knows, but who knows nobody else. You are given access to an adjacency relation `knows[a][b]` (`1` if person `a` knows person `b`, `0` otherwise). Find the celebrity's index, or return `-1` if no celebrity exists, using $O(N)$ queries and $O(1)$ extra space.

**Examples:**
- **Example 1:** `knows = [[1,1,0],[0,1,0],[1,1,1]]` -> `1` (*Explanation: Person 1 knows neither 0 nor 2, and both 0 and 2 know 1.*)
- **Example 2:** `knows = [[1,1,0],[0,1,1],[1,0,1]]` -> `-1` (*Explanation: Every person knows someone else.*)

**Constraints:**
- $1 \le n \le 10^4$ (if represented as an oracle; $n \le 1000$ if passed as a matrix)

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** This is the oracle form of Universal Sink Detection.
2. **Data structure:** A single integer `cand = 0` ($O(1)$ space).
3. **Algorithm sketch:** Eliminate `n - 1` non-celebrities in one pass using `knows(cand, i)`. Then verify `cand` against all `i != cand` in a second pass.

</details>

**Approach:**  
Each query `knows(cand, i)` eliminates one person: if `true`, `cand` knows someone and cannot be the celebrity (`cand = i`); if `false`, `i` is not known by `cand` and cannot be the celebrity. A second $O(N)$ pass confirms `cand` knows nobody else and everyone else knows `cand`.

```java
// dsa/problems/Graphs/FindCelebrity.java
public int findCelebrity(int n, int[][] knowsMat) {
    if (n == 0) return -1;
    int cand = 0;
    for (int i = 1; i < n; i++) {
        if (knowsMat[cand][i] == 1) {
            cand = i;
        }
    }
    for (int i = 0; i < n; i++) {
        if (i == cand) continue;
        if (knowsMat[cand][i] == 1 || knowsMat[i][cand] == 0) return -1;
    }
    return cand;
}
```

**Dry Run:**  
`knows = [[1,1,0],[0,1,0],[1,1,1]]`:
- `cand = 0`.
- `i = 1`: `knows[0][1] == 1` -> `cand = 1`.
- `i = 2`: `knows[1][2] == 0` -> `cand` stays `1`.
- Verify `cand = 1`: `knows[1][0] == 0, knows[0][1] == 1, knows[1][2] == 0, knows[2][1] == 1` -> returns `1`.

**Complexity:**
- **Time:** $O(N)$ — at most $3(N - 1)$ queries.
- **Space:** $O(1)$ — no extra arrays or lists.

**Edge Cases Checklist:**
- [ ] `n == 1` (single person is trivially a celebrity)
- [ ] Everyone knows someone (verification returns `-1`)
- [ ] Someone is isolated (verification catches `knows[i][cand] == 0`)

**Follow-Up Variations:**
- *Caching queries:* If `knows(a, b)` is expensive, cache results in a `HashMap` or `boolean[][]`, or skip re-querying `(cand, i)` for `i > cand` where `knows(cand, i)` was already `0`.

**Also Solve:** [Problem 2: Universal Sink Detection](#problem-2-universal-sink-detection-in-adjacency-matrix-easy--pattern-adjacency-matrix-elimination)

**Verified:** Unit tests (2 cases) + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `int[n][n]` matrix when $n = 10^5$ | `OutOfMemoryError` (10 billion ints) | Use `Toolbox.buildUndirectedGraph` / `List<List<Integer>>` |
| Adding only `adj.get(u).add(v)` for undirected graph | Half the edges missing during traversal | Use `Toolbox.buildUndirectedGraph` or add both directions |
| Forgetting `0`- vs `1`-indexed vertex offset | `IndexOutOfBoundsException` at index `n` | Allocate `n + 1` lists or subtract `1` on input |
| Using `HashSet<int[]>` to deduplicate edges | Duplicates not detected (`int[]` uses reference equality) | Pack `(lo, hi)` into a `long` or use `record Edge(int u, int v)` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Java's List&lt;List&lt;Integer&gt;&gt; use more memory than a C++ vector&lt;vector&lt;int&gt;&gt;, and when should you switch to primitive arrays?</summary>

Each `Integer` in `List<Integer>` is a boxed 16-byte object plus a 4-byte reference inside the backing `Object[]`. For $E \le 2 \cdot 10^5$ this is only a few megabytes and completely fine. When $E \ge 10^6$ under tight memory limits, switch to a flat CSR representation (`int[] head`, `int[] to`, `int[] next`) to eliminate object headers and boxing.

</details>

<details>
<summary>2. When is an adjacency matrix actually better than an adjacency list?</summary>

When $V$ is small ($V \le 1000$), the graph is dense ($E \approx V^2$), or the algorithm requires $O(1)$ edge-weight lookups/updates—such as Floyd-Warshall or checking whether arbitrary pairs `(u, v)` are connected.

</details>

## 10. Quick Revise Card
- **Recognise:** Sparse graphs -> Adjacency List; Dense/all-pairs -> Matrix; Edge-sorting/DSU -> Edge List; Grids -> Implicit.
- **Core Template (~10 lines):**
```java
// dsa/templates/GraphRepQuick.java
List<List<Integer>> adj = Toolbox.buildUndirectedGraph(n, edges);
List<List<int[]>> wAdj = Toolbox.buildWeightedGraph(n, weightedEdges, false);
for (int[] edge : wAdj.get(u)) {
    int v = edge[0], w = edge[1];
}
```
- **Complexity:** Adj List $O(V + E)$ space | Matrix $O(V^2)$ space | Edge List $O(E)$ space.
- **Three Pitfalls:** (1) Matrix OOM for large $V$; (2) Missing reverse edge in undirected graphs; (3) `int[]` in `HashSet` uses reference equality.
- **60-Second Spoken Recap:** "In Java, we default to `List<List<Integer>>` for unweighted graphs and `List<List<int[]>>` for weighted graphs via `dsa.Toolbox`. We reserve `int[][]` adjacency matrices for small dense graphs ($V \le 1000$) or $O(1)$ edge checks, and keep edge lists directly for Kruskal or Bellman-Ford."
- **Flashcards:**
  - **Q1:** What is the space complexity of an adjacency list for an undirected graph? **A1:** $O(V + 2E) = O(V + E)$.
  - **Q2:** How do you safely store undirected edges in a `HashSet`? **A2:** Pack `(Math.min(u, v), Math.max(u, v))` into a `long` or use a `record`.
  - **Q3:** In `Toolbox.buildWeightedGraph`, what is stored in each `int[]`? **A3:** `{neighbor, weight}`.
  - **Q4:** What is the time complexity to find a universal sink in an $N \times N$ matrix? **A4:** $O(N)$ using candidate elimination.
  - **Q5:** Why use `HashMap<Node, Node>` when cloning a graph? **A5:** It prevents infinite loops on cycles and maps each original node to its unique copy.

## 11. Further Reading
- [Oracle JDK 25 `ArrayList` & `HashMap` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/package-summary.html)
- [Module 01: Shared Classes (`dsa.Toolbox`)](../01-java-toolbox/00-shared-classes.md)

---

**Navigation:** [<- Previous](../13-tries-and-string-structures/README.md) | [Module Index](./README.md) | [Next ->](./01-bfs-and-dfs-patterns.md)
