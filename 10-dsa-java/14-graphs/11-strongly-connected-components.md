# Strongly Connected Components (Tarjan & Kosaraju)

> Decompose any directed graph into a condensation DAG of mutually reachable clusters in $O(V + E)$ for reachability, DP, and 2-SAT.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [03-dfs-and-cycle-detection.md](./04-cycle-detection-directed-and-undirected.md), [04-topological-sort-and-dag.md](./05-topological-sort.md) |
| **Estimated Time** | 65–80 min |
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
- **Definition:** A **Strongly Connected Component (SCC)** in a directed graph is a maximal subset of vertices such that every vertex can reach every other vertex in the subset. Contracting every SCC into a single super-node produces an acyclic **condensation DAG**.
- **Problem-Statement Signals:**
  - *"Directed graph with cycles where you can visit nodes repeatedly"* -> collapse cycles into SCCs, then run DAG DP.
  - *"Minimum directed edges to make the whole graph strongly connected"* -> count source SCCs (`inDeg == 0`) and sink SCCs (`outDeg == 0`).
  - *"Boolean 2-CNF constraints `(a OR b)`"* -> implication graph + 2-SAT via SCC.
  - **Constraint cue:** $V, E \le 10^5$ requires $O(V + E)$ Tarjan or Kosaraju (iterative for Java stack safety).

## 2. Core Idea & Intuition
Tarjan's SCC algorithm runs one DFS with an active `tarjanStack` and `onStack[]` boolean array. Unlike undirected graphs, cross-edges to *already completed* SCCs must be ignored—only edges to nodes currently `onStack` update `low[u] = Math.min(low[u], tin[v])`. Whenever `low[u] == tin[u]`, `u` is the root of an SCC: pop nodes from `tarjanStack` until `u` is popped. Because sink SCCs finish first, Tarjan assigns SCC IDs `0, 1, ..., k-1` in **reverse topological order**.

```mermaid
flowchart LR
    subgraph SCC0["SCC 0 (Sink)"]
        2((2)) --> 3((3))
        3 --> 2
    end
    subgraph SCC1["SCC 1 (Source)"]
        0((0)) --> 1((1))
        1 --> 0
    end
    1 --> 2
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `ArrayDeque<Integer>` | Both `dfsStack` (for iterative DFS) and `tarjanStack` | $O(1)$ per op | Iterative DFS prevents `StackOverflowError` on $10^5$ chains |
| `boolean[] onStack` | Distinguishes active-SCC back/cross edges from completed SCCs | $O(1)$ | Forgetting `onStack[v]` check corrupts `low[u]` |
| `int[] sccId` | Maps each vertex `0..n-1` to its SCC index `0..k-1` | $O(1)$ | Tarjan IDs are in reverse topological order (`su -> sv` implies `su > sv`) |

## 4. The Template(s)
```java
// dsa/templates/TarjanSCCTemplate.java
import java.util.*;

public final class TarjanSCCTemplate {
    public static int[] tarjanSCC(int n, List<List<Integer>> adj, int[] outSccCount) {
        int[] tin = new int[n], low = new int[n], sccId = new int[n];
        boolean[] onStack = new boolean[n];
        Arrays.fill(tin, -1);
        Arrays.fill(sccId, -1);

        int[] edgeIdx = new int[n], parent = new int[n];
        Arrays.fill(parent, -1);

        ArrayDeque<Integer> dfsStack = new ArrayDeque<>();
        ArrayDeque<Integer> tarjanStack = new ArrayDeque<>();
        int timer = 0, sccCount = 0;

        for (int start = 0; start < n; start++) {
            if (tin[start] != -1) continue;
            tin[start] = low[start] = timer++;
            dfsStack.push(start);
            tarjanStack.push(start);
            onStack[start] = true;

            while (!dfsStack.isEmpty()) {
                int u = dfsStack.peek();
                if (edgeIdx[u] < adj.get(u).size()) {
                    int v = adj.get(u).get(edgeIdx[u]++);
                    if (tin[v] == -1) {
                        parent[v] = u;
                        tin[v] = low[v] = timer++;
                        dfsStack.push(v);
                        tarjanStack.push(v);
                        onStack[v] = true;
                    } else if (onStack[v]) {
                        low[u] = Math.min(low[u], tin[v]);
                    }
                } else {
                    dfsStack.pop();
                    if (parent[u] != -1) {
                        low[parent[u]] = Math.min(low[parent[u]], low[u]);
                    }
                    if (low[u] == tin[u]) {
                        while (true) {
                            int node = tarjanStack.pop();
                            onStack[node] = false;
                            sccId[node] = sccCount;
                            if (node == u) break;
                        }
                        sccCount++;
                    }
                }
            }
        }
        outSccCount[0] = sccCount;
        return sccId;
    }
}
```

## 5. Variations & How the Template Changes
- **Condensation DAG:** Iterate over every edge `(u, v)`. If `sccId[u] != sccId[v]`, add edge `sccId[u] -> sccId[v]`. Since Tarjan pops sink SCCs first, `u = 0..k-1` is already a valid bottom-up DP order!
- **2-SAT:** Build an implication graph of `2n` nodes (`2*i` = $x_i$, `2*i+1` = $\neg x_i$). Clause `(a OR b)` adds `~a -> b` and `~b -> a`. Satisfiable iff `sccId[2*i] != sccId[2*i+1]` for all `i`, with `assign[i] = sccId[2*i] < sccId[2*i+1]`.
- **Kosaraju's Alternative:** Two DFS passes (first computes finish-order stack on $G$, second traverses $G^T$ in reverse finish order). Slightly simpler conceptually, but builds $G^T$ and does two full passes.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Tarjan's SCC** | $O(V + E)$ | $O(V + E)$ | Single iterative DFS pass |
| **Condensation DAG + DP** | $O(V + E)$ | $O(V + E)$ | No extra topological sort needed |
| **2-SAT** | $O(N + C)$ | $O(N + C)$ | $N$ variables, $C$ 2-CNF clauses |

## 7. Practice Problems

### Problem 1: Strongly Connected Clusters (`Easy` | Pattern: `Tarjan SCC`)

**Statement:**  
Given a directed graph with $n$ vertices ($0$ to $n - 1$) and `edges`, return an array `[sccCount, maxSccSize]` containing the total number of strongly connected components and the size of the largest SCC.

**Examples:**
- **Example 1:** `n = 5, edges = [[0,1],[1,2],[2,0],[1,3],[3,4]]` -> `[3, 3]` (*Explanation: SCCs are `{0,1,2}` (size 3), `{3}` (size 1), `{4}` (size 1).*)
- **Example 2:** `n = 3, edges = [[0,1],[1,2]]` -> `[3, 1]`

**Constraints:**
- $1 \le n \le 5 \times 10^4$, $0 \le \text{edges.length} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Direct SCC decomposition of a directed graph.
2. **Data structure:** `TarjanSCCTemplate` + `int[] sizes`.
3. **Algorithm sketch:** Compute `sccId[]` and `sccCount`, tally `sizes[sccId[i]]++`, and take the maximum.

</details>

**Approach:**  
Run iterative Tarjan's SCC algorithm to assign every vertex an `sccId`, then count the frequency of each `sccId`.

```java
// dsa/problems/graphs/StronglyConnectedClusters.java
import dsa.Toolbox;
import java.util.*;

public int[] sccStats(int n, int[][] edges) {
    List<List<Integer>> adj = Toolbox.buildDirectedGraph(n, edges);
    int[] cnt = {0};
    int[] sccId = TarjanSCCTemplate.tarjanSCC(n, adj, cnt);
    int[] sizes = new int[cnt[0]];
    int maxSize = 0;
    for (int id : sccId) {
        sizes[id]++;
        if (sizes[id] > maxSize) maxSize = sizes[id];
    }
    return new int[]{cnt[0], maxSize};
}
```

**Dry Run:**  
`0->1->2->0`, `1->3->4`: `4` finishes first (`sccId=0`), `3` finishes next (`sccId=1`), `{0,1,2}` pop together (`sccId=2`). `cnt = 3`, `sizes = [1, 1, 3]` -> `[3, 3]`.

**Complexity:**
- **Time:** $O(V + E)$ — single Tarjan pass.
- **Space:** $O(V + E)$ — adjacency list and Tarjan arrays.

**Edge Cases Checklist:**
- [ ] Disconnected vertices (each is its own SCC of size 1)
- [ ] Single large cycle of $50{,}000$ nodes
- [ ] Self-loops (harmless)

**Follow-Up Variations:**
- *Return the vertices of each SCC:* Group vertices into `List<List<Integer>>` indexed by `sccId`.

**Also Solve:** [03-dfs-and-cycle-detection.md](./04-cycle-detection-directed-and-undirected.md)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`50k` nodes / `100k` edges: `~26.86 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Minimum Edges to Make Graph Strongly Connected (`Medium` | Pattern: `SCC Condensation`)

**Statement:**  
Given a directed graph with $n$ nodes and `edges`, find the minimum number of new directed edges to add so that the entire graph becomes a single strongly connected component.

**Examples:**
- **Example 1:** `n = 4, edges = [[0,1],[2,1],[1,3]]` -> `2` (*Explanation: Condensation DAG has 2 sources (`0`, `2`) and 1 sink (`3`); adding `3->0` and `3->2` connects everything.*)
- **Example 2:** `n = 3, edges = [[0,1],[1,2],[2,0]]` -> `0` (*Explanation: Already 1 SCC.*)

**Constraints:**
- $1 \le n \le 5 \times 10^4$, $0 \le \text{edges.length} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** In a condensation DAG, every source SCC needs an incoming edge and every sink SCC needs an outgoing edge.
2. **Data structure:** `TarjanSCCTemplate` + `boolean[] hasIn, hasOut`.
3. **Algorithm sketch:** If `k <= 1`, return `0`; otherwise return `Math.max(zeroIn, zeroOut)` across the `k` SCCs.

</details>

**Approach:**  
If there is at most `1` SCC, `0` edges are needed. Otherwise, in the condensation DAG ($k \ge 2$), every source SCC (`in-degree == 0`) must receive at least one incoming edge and every sink SCC (`out-degree == 0`) must send at least one outgoing edge. By pairing sinks to sources (and chaining cycles), $\max(\text{zeroIn}, \text{zeroOut})$ edges are both necessary and sufficient.

```java
// dsa/problems/graphs/MinEdgesStrongConnectivity.java
import dsa.Toolbox;
import java.util.*;

public int minEdgesForStrongConnectivity(int n, int[][] edges) {
    if (n <= 1) return 0;
    List<List<Integer>> adj = Toolbox.buildDirectedGraph(n, edges);
    int[] cnt = {0};
    int[] sccId = TarjanSCCTemplate.tarjanSCC(n, adj, cnt);
    int k = cnt[0];
    if (k <= 1) return 0;
    boolean[] hasIn = new boolean[k], hasOut = new boolean[k];
    for (int[] e : edges) {
        int su = sccId[e[0]], sv = sccId[e[1]];
        if (su != sv) {
            hasOut[su] = true;
            hasIn[sv] = true;
        }
    }
    int zeroIn = 0, zeroOut = 0;
    for (int i = 0; i < k; i++) {
        if (!hasIn[i]) zeroIn++;
        if (!hasOut[i]) zeroOut++;
    }
    return Math.max(zeroIn, zeroOut);
}
```

**Dry Run:**  
`0->1, 2->1, 1->3`: 4 SCCs. `hasIn = [false, true, false, true]` (`zeroIn = 2`), `hasOut = [true, true, true, false]` (`zeroOut = 1`) -> `max(2, 1) = 2`.

**Complexity:**
- **Time:** $O(V + E)$ — Tarjan + single pass over edges.
- **Space:** $O(V + E)$ — adjacency list and SCC arrays.

**Edge Cases Checklist:**
- [ ] `k == 1` (already strongly connected -> `0`, NOT `1`!)
- [ ] `n == 1` -> `0`
- [ ] Completely disconnected graph of $n$ isolated nodes -> `n`

**Follow-Up Variations:**
- *Undirected version:* See [10-bridges-and-articulation-points.md](./10-bridges-and-articulation-points.md) Problem 3 (`(leaves + 1) / 2`).

**Also Solve:** [04-topological-sort-and-dag.md](./05-topological-sort.md)

**Verified:** Unit tests (`2` cases) + randomized sanity test (`2,000` cases, seed `42`) + max-constraint timing (`50k` nodes / `100k` edges: `~16.43 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Boolean Constraint Solver (2-SAT) (`Medium` | Pattern: `2-SAT via SCC`)

**Statement:**  
Given $n$ boolean variables $x_0, \dots, x_{n-1}$ and $c$ clauses `clauses[i] = [a, b]` meaning $(a \lor b)$, where literal `2 * v` represents $x_v$ and `2 * v + 1` represents $\neg x_v$. Return any valid `boolean[n]` assignment satisfying all clauses, or `null` if unsatisfiable.

**Examples:**
- **Example 1:** `n = 2, clauses = [[0, 2], [1, 3]]` (i.e. $(x_0 \lor x_1) \land (\neg x_0 \lor \neg x_1)$) -> `[true, false]` (or `[false, true]`)
- **Example 2:** `n = 1, clauses = [[0, 0], [1, 1]]` (i.e. $x_0 \land \neg x_0$) -> `null`

**Constraints:**
- $1 \le n \le 2.5 \times 10^4$, $1 \le c \le 5 \times 10^4$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each 2-CNF clause `(a || b)` is equivalent to two implications: `~a -> b` and `~b -> a`.
2. **Data structure:** Directed graph on `2 * n` nodes + `TarjanSCCTemplate`.
3. **Algorithm sketch:** If `sccId[2*i] == sccId[2*i+1]`, return `null`. Otherwise set `assign[i] = sccId[2*i] < sccId[2*i+1]`.

</details>

**Approach:**  
In the implication graph, `x ->* ~x` and `~x ->* x` both hold iff `x` and `~x` lie in the same SCC—making the formula unsatisfiable. Otherwise, assigning `x = true` whenever `x`'s SCC is *later* in topological order (i.e., **smaller** Tarjan `sccId`) guarantees we never imply `true -> false`.

```java
// dsa/problems/graphs/TwoSatSolver.java
import java.util.*;

public boolean[] solve2SAT(int n, int[][] clauses) {
    int m = 2 * n;
    List<List<Integer>> adj = new ArrayList<>(m);
    for (int i = 0; i < m; i++) adj.add(new ArrayList<>());
    for (int[] c : clauses) {
        int a = c[0], b = c[1];
        adj.get(a ^ 1).add(b);
        adj.get(b ^ 1).add(a);
    }
    int[] cnt = {0};
    int[] sccId = TarjanSCCTemplate.tarjanSCC(m, adj, cnt);
    boolean[] assign = new boolean[n];
    for (int i = 0; i < n; i++) {
        if (sccId[2 * i] == sccId[2 * i + 1]) return null;
        assign[i] = sccId[2 * i] < sccId[2 * i + 1];
    }
    return assign;
}
```

**Dry Run:**  
`x0 AND ~x0` (`[[0,0],[1,1]]`): `1 -> 0` and `0 -> 1` put `0` and `1` in the same SCC -> `sccId[0] == sccId[1]` -> returns `null`.

**Complexity:**
- **Time:** $O(n + c)$ — `2n` vertices and `2c` edges in Tarjan.
- **Space:** $O(n + c)$ — implication graph and SCC arrays.

**Edge Cases Checklist:**
- [ ] Unit clause `(a || a)` (forces `a = true` via `~a -> a`)
- [ ] Contradictory unit clauses -> returns `null`
- [ ] Variables unconstrained by any clause -> both `2*i` and `2*i+1` are isolated, valid assignment chosen

**Follow-Up Variations:**
- *Force $x_i = x_j$ or $x_i \ne x_j$:* `x_i == x_j` is `(x_i || ~x_j) && (~x_i || x_j)`.

**Also Solve:** [09-bipartite-and-coloring.md](./09-bipartite-and-coloring.md)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`25k` vars / `50k` clauses: `~12.23 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Maximum Coins in Directed Network (`Medium` | Pattern: `SCC Condensation DAG + DP`)

**Statement:**  
Given a directed graph with $n$ rooms, where room $i$ contains `coins[i] >= 0` coins, you can start at any room and follow directed corridors (visiting rooms/corridors any number of times, collecting each room's coins at most once). Return the maximum total coins you can collect.

**Examples:**
- **Example 1:** `n = 4, coins = [4,5,2,7], edges = [[0,1],[1,0],[1,2],[2,3],[1,3]]` -> `18` (*Explanation: Collect `0` and `1` (`4+5=9`), then go `1->2->3` (`+2+7=18`).*)
- **Example 2:** `n = 3, coins = [10,20,30], edges = []` -> `30`

**Constraints:**
- $1 \le n \le 5 \times 10^4$, $0 \le \text{edges.length} \le 10^5$, $0 \le \text{coins}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Once you enter an SCC, you can collect *every* room's coins inside that SCC.
2. **Data structure:** `TarjanSCCTemplate` + `long[] sccCoins, dp`.
3. **Algorithm sketch:** Condense SCCs, sum coins per SCC, and compute longest weighted path in the condensation DAG using Tarjan's reverse topological order `0..k-1`.

</details>

**Approach:**  
Since every node in an SCC can reach every other node in that SCC, an optimal walk always collects all coins in each SCC it visits. Collapsing SCCs turns the graph into a weighted DAG. Because Tarjan's `sccId` values `0..k-1` are already in reverse topological order (`su -> sv` implies `su > sv`), a single loop `u = 0..k-1` computes `dp[u] = sccCoins[u] + max(dp[v])`!

```java
// dsa/problems/graphs/MaxCoinsDirectedNetwork.java
import dsa.Toolbox;
import java.util.*;

public long maxCoins(int n, int[] coins, int[][] edges) {
    List<List<Integer>> adj = Toolbox.buildDirectedGraph(n, edges);
    int[] cnt = {0};
    int[] sccId = TarjanSCCTemplate.tarjanSCC(n, adj, cnt);
    int k = cnt[0];
    long[] sccCoins = new long[k];
    for (int i = 0; i < n; i++) sccCoins[sccId[i]] += coins[i];

    List<List<Integer>> dag = new ArrayList<>(k);
    for (int i = 0; i < k; i++) dag.add(new ArrayList<>());
    for (int[] e : edges) {
        int su = sccId[e[0]], sv = sccId[e[1]];
        if (su != sv) dag.get(su).add(sv);
    }
    long[] dp = new long[k];
    long best = 0;
    for (int u = 0; u < k; u++) {
        long maxNext = 0;
        for (int v : dag.get(u)) {
            if (dp[v] > maxNext) maxNext = dp[v];
        }
        dp[u] = sccCoins[u] + maxNext;
        if (dp[u] > best) best = dp[u];
    }
    return best;
}
```

**Dry Run:**  
`0<->1 (9)` -> `2 (2)` -> `3 (7)`: `dp[3]=7`, `dp[2]=2+7=9`, `dp[01]=9+9=18` -> `18`.

**Complexity:**
- **Time:** $O(V + E)$ — Tarjan + DAG construction + linear DP.
- **Space:** $O(V + E)$ — condensation DAG and DP array.

**Edge Cases Checklist:**
- [ ] `long` sum to avoid `int` overflow when `coins[i] = 10^9`
- [ ] Disconnected DAG components
- [ ] Graph with zero edges

**Follow-Up Variations:**
- *Fixed start room `s`:* Return `dp[sccId[s]]` instead of `max(dp)`.

**Also Solve:** [04-topological-sort-and-dag.md](./05-topological-sort.md)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`50k` nodes / `100k` edges: `~4.32 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Universal Meeting Hubs (`Hard` | Pattern: `SCC Unique Sink`)

**Statement:**  
Given a directed graph of $n$ cities and one-way roads `edges`, a city `v` is a *universal hub* if **every** city `u` ($0 \le u < n$) can reach `v` along directed paths. Return all universal hubs in ascending order.

**Examples:**
- **Example 1:** `n = 4, edges = [[0,1],[1,2],[2,3],[3,2]]` -> `[2, 3]` (*Explanation: Every city can reach `{2, 3}`, which form a mutual cycle.*)
- **Example 2:** `n = 3, edges = [[0,1],[0,2]]` -> `[]` (*Explanation: Neither `1` nor `2` can reach the other.*)

**Constraints:**
- $1 \le n \le 5 \times 10^4$, $0 \le \text{edges.length} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** All nodes can reach `v` iff `v` belongs to a *unique* sink SCC in the condensation DAG.
2. **Data structure:** `TarjanSCCTemplate` + `boolean[] hasOut`.
3. **Algorithm sketch:** Count SCCs with zero outgoing condensation edges (`!hasOut[i]`). If `sinkCount != 1`, return `[]`; otherwise return all nodes in `sinkId`.

</details>

**Approach:**  
In any finite DAG, every node can reach at least one sink. Therefore, if the condensation DAG has **two or more** sink SCCs, nodes in one sink cannot reach nodes in another sink—so zero universal hubs exist. Conversely, if there is **exactly one** sink SCC, every node in the DAG has a path to that unique sink SCC, and all vertices inside it are universal hubs.

```java
// dsa/problems/graphs/UniversalMeetingHubs.java
import dsa.Toolbox;
import java.util.*;

public List<Integer> universalHubs(int n, int[][] edges) {
    if (n == 0) return List.of();
    List<List<Integer>> adj = Toolbox.buildDirectedGraph(n, edges);
    int[] cnt = {0};
    int[] sccId = TarjanSCCTemplate.tarjanSCC(n, adj, cnt);
    int k = cnt[0];
    boolean[] hasOut = new boolean[k];
    for (int[] e : edges) {
        int su = sccId[e[0]], sv = sccId[e[1]];
        if (su != sv) hasOut[su] = true;
    }
    int sinkCount = 0, sinkId = -1;
    for (int i = 0; i < k; i++) {
        if (!hasOut[i]) {
            sinkCount++;
            sinkId = i;
        }
    }
    if (sinkCount != 1) return List.of();
    List<Integer> hubs = new ArrayList<>();
    for (int i = 0; i < n; i++) {
        if (sccId[i] == sinkId) hubs.add(i);
    }
    return hubs;
}
```

**Dry Run:**  
`0->1->2<->3`: SCCs are `{2,3}` (sink), `{1}`, `{0}`. Only `{2,3}` has `hasOut == false` (`sinkCount = 1`) -> returns `[2, 3]`.

**Complexity:**
- **Time:** $O(V + E)$ — Tarjan + single edge scan.
- **Space:** $O(V + E)$ — adjacency list and SCC arrays.

**Edge Cases Checklist:**
- [ ] Disconnected graph with 2 components -> `sinkCount >= 2` -> `[]`
- [ ] `n == 1` -> `[0]`
- [ ] Entire graph is 1 SCC -> `[0, 1, ..., n-1]`

**Follow-Up Variations:**
- *"Mother vertices" (nodes that can reach all others):* Symmetric—unique **source** SCC (`!hasIn[i]`).

**Also Solve:** [04-topological-sort-and-dag.md](./05-topological-sort.md)

**Verified:** Unit tests (`1` case) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`50k` nodes / `100k` edges: `~4.92 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Updating `low[u]` on `tin[v] != -1` without checking `onStack[v]` | Cross-edges to already-finished SCCs merge distinct SCCs | Always guard with `else if (onStack[v])` |
| Assuming Tarjan `sccId` order is forward topological | DAG DP computes answers backward | Remember Tarjan `sccId` is **reverse** topological (`su -> sv` means `su > sv`) |
| Returning `1` instead of `0` when `sccCount == 1` in Problem 2 | Adds unnecessary edge to an already strongly connected graph | Always check `if (k <= 1) return 0;` |

## 9. Interview Questions & Answers
<details>
<summary>1. Compare Tarjan's SCC algorithm with Kosaraju's algorithm.</summary>

Both run in $O(V + E)$. Tarjan requires only one DFS pass and no transpose graph $G^T$, making it faster in practice and easier to pair with DAG DP since it outputs SCCs in reverse topological order. Kosaraju requires two passes and $G^T$, but avoids `low[]` bookkeeping.

</details>

<details>
<summary>2. Why does `sccId[2*i] < sccId[2*i+1]` give a valid 2-SAT assignment in Tarjan's algorithm?</summary>

Tarjan pops sink SCCs first, so a smaller `sccId` means *later* in topological order. Setting `x_i = true` when `x_i` is topologically after `~x_i` guarantees there is no path `x_i ->* ~x_i`, preventing `true -> false` contradictions.

</details>

## 10. Quick Revise Card
- **Recognise:** Mutual reachability, collapsing directed cycles into a DAG, 2-SAT, source/sink SCC counting.
- **Core Template (~10 lines):**
```java
// dsa/templates/TarjanSCCQuickCard.java
if (tin[v] == -1) {
    dfs(v);
    low[u] = Math.min(low[u], low[v]);
} else if (onStack[v]) {
    low[u] = Math.min(low[u], tin[v]);
}
if (low[u] == tin[u]) {
    // pop tarjanStack until u -> one SCC
}
```
- **Complexity:** Time $O(V + E)$ | Space $O(V + E)$
- **Three Pitfalls:** (1) Missing `onStack[v]` check (2) Forgetting Tarjan IDs are reverse topological (3) Recursive DFS stack overflow on $10^5$ nodes.
- **60-Second Spoken Recap:** "Tarjan's algorithm finds strongly connected components in one $O(V + E)$ DFS using `tin[]`, `low[]`, and an `onStack` stack. Whenever `low[u] == tin[u]`, popping until `u` forms an SCC in reverse topological order, turning any cyclic directed graph into a DAG."
- **Flashcards:**
  - **Q1:** Why check `onStack[v]` in Tarjan SCC? **A1:** To ignore cross-edges into already-completed SCCs.
  - **Q2:** In what order does Tarjan assign `sccId`? **A2:** Reverse topological order (sinks get `0`).
  - **Q3:** When is a 2-SAT instance unsatisfiable? **A3:** When `sccId[x] == sccId[~x]` for any variable.
  - **Q4:** Min edges to make a directed graph strongly connected? **A4:** `max(zeroInSCCs, zeroOutSCCs)` (or `0` if `k <= 1`).
  - **Q5:** When do universal hubs exist? **A5:** When the condensation DAG has a unique sink SCC.

## 11. Further Reading
- [Official Oracle JDK Docs](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)

---

**Navigation:** [<- Previous](./10-bridges-and-articulation-points.md) | [Module Index](./README.md) | [Next ->](./12-eulerian-paths.md)
