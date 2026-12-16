# Module 14: Graphs

> Master graph algorithms in Java from the ground up: adjacency representations, BFS/DFS traversals, grid flood-fill, multi-source wavefronts, cycle detection, topological sorting, shortest-path algorithms (BFS, Dijkstra, 0-1 BFS, Bellman-Ford, Floyd-Warshall), Minimum Spanning Trees (Kruskal & Prim), DSU, bipartiteness, Tarjan bridges/SCCs, Eulerian paths, and graph modelling.

| Attribute | Value |
| :--- | :--- |
| **Module** | `14-graphs` |
| **Level** | Beginner to Advanced |
| **Prerequisites** | [Module 01: Java Toolbox](../01-java-toolbox/00-shared-classes.md), [Module 10: Stacks & Queues](../10-stacks-and-queues/README.md), [Module 11: Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md), [Module 12: Trees](../12-trees/README.md) |
| **Notes** | 15 core notes (`00`–`14`) + 75 verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Part 1 (`00`–`07`) Complete; Part 2 (`08`–`14`) Indexed |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [Graph Representations in Java](./00-graph-representations-in-java.md) | Adjacency list (`List<List<Integer>>`), weighted `List<List<int[]>>`, matrix, edge list, `Toolbox` builders | P1–P5 (Easy -> Hard) |
| `01` | [BFS and DFS Patterns](./01-bfs-and-dfs-patterns.md) | `ArrayDeque` BFS/DFS, visited-on-enqueue invariant, backtracking paths, implicit state-space BFS | P1–P5 (Easy -> Hard) |
| `02` | [Connected Components and Flood Fill on Grids](./02-connected-components-and-flood-fill-on-grids.md) | Component counting, 4-directional `DIRS`, border flood fill, component-ID labeling | P1–P5 (Easy -> Hard) |
| `03` | [Multi-Source BFS and Level BFS](./03-multi-source-bfs-and-level-bfs.md) | Simultaneous multi-source wavefronts, level-size batching, `(r, c, state)` BFS | P1–P5 (Easy -> Hard) |
| `04` | [Cycle Detection: Directed and Undirected](./04-cycle-detection-directed-and-undirected.md) | Undirected parent-check BFS/DFS, 3-color directed DFS, functional graph cycle length | P1–P5 (Easy -> Hard) |
| `05` | [Topological Sort](./05-topological-sort.md) | Kahn's `indegree[]` BFS, `PriorityQueue` lex-smallest topo order, DFS postorder, DAG DP | P1–P5 (Easy -> Hard) |
| `06` | [Shortest Paths](./06-shortest-paths.md) | Unweighted BFS, Dijkstra (`PriorityQueue`, `long`), 0-1 BFS (`ArrayDeque`), Bellman-Ford, Floyd-Warshall | P1–P5 (Easy -> Hard) |
| `07` | [Minimum Spanning Tree](./07-minimum-spanning-tree.md) | Kruskal (`Toolbox.DSU`), lazy/dense Prim's, virtual source node, bottleneck paths, critical edges | P1–P5 (Easy -> Hard) |
| `08` | [Union-Find (DSU) Patterns](./08-union-find-dsu-patterns.md) | Path compression, union by size, offline queries, cycle detection, weighted DSU | P1–P5 (Easy -> Hard) |
| `09` | [Bipartite and Coloring](./09-bipartite-and-coloring.md) | 2-coloring BFS/DFS, odd-cycle obstruction, conflict graphs | P1–P5 (Easy -> Hard) |
| `10` | [Bridges and Articulation Points](./10-bridges-and-articulation-points.md) | Tarjan's `tin[]` and `low[]` timestamps, bridge edges, cut vertices | P1–P5 (Easy -> Hard) |
| `11` | [Strongly Connected Components](./11-strongly-connected-components.md) | Kosaraju's two-pass DFS, Tarjan's SCC stack, condensation DAG | P1–P5 (Easy -> Hard) |
| `12` | [Eulerian Paths](./12-eulerian-paths.md) | Degree parity conditions, Hierholzer's algorithm (`ArrayDeque`), itinerary reconstruction | P1–P5 (Easy -> Hard) |
| `13` | [Network Flow and Matching Overview](./13-network-flow-and-matching-overview.md) | Edmonds-Karp, Dinic's level graph, max-flow min-cut, bipartite matching | P1–P5 (Easy -> Hard) |
| `14` | [Graph Modelling Problems](./14-graph-modelling-problems.md) | Turning word ladders, equations, states, and constraints into graphs | P1–P5 (Easy -> Hard) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Convert edge list / matrix / object pointers to adjacency structure | `Toolbox` builders / `HashMap<Node, Node>` | [`00`](./00-graph-representations-in-java.md) |
| Reachability, all paths, shortest unweighted path from 1 source | `ArrayDeque` BFS / Recursive DFS | [`01`](./01-bfs-and-dfs-patterns.md) |
| Count islands, region area, enclosed regions, merge 2 islands | Grid 4-dir DFS/BFS + `DIRS` | [`02`](./02-connected-components-and-flood-fill-on-grids.md) |
| Nearest source, simultaneous spread time, min-steps with $k$ overrides | Multi-source BFS / State-space BFS | [`03`](./03-multi-source-bfs-and-level-bfs.md) |
| Detect cycle in undirected/directed/functional graph | Parent-tracking / 3-color DFS | [`04`](./04-cycle-detection-directed-and-undirected.md) |
| Dependency ordering, prerequisites, longest path in DAG | Kahn's `indegree[]` BFS / DAG DP | [`05`](./05-topological-sort.md) |
| Weighted shortest path ($w \ge 0$, $w \in \{0,1\}$, $w < 0$, all-pairs) | Dijkstra / 0-1 BFS / Bellman-Ford / Floyd-Warshall | [`06`](./06-shortest-paths.md) |
| Connect all nodes with minimum total edge cost | Kruskal (`Toolbox.DSU`) / Prim's | [`07`](./07-minimum-spanning-tree.md) |
| Dynamic connectivity, equivalence classes, offline merging | `Toolbox.DSU` | [`08`](./08-union-find-dsu-patterns.md) |
| Split vertices into 2 conflict-free groups | 2-coloring BFS/DFS | [`09`](./09-bipartite-and-coloring.md) |
| Single edge/vertex whose removal disconnects the network | Tarjan's `tin[]`/`low[]` | [`10`](./10-bridges-and-articulation-points.md) |
| Mutual reachability groups / condensation DAG | Tarjan's / Kosaraju's SCC | [`11`](./11-strongly-connected-components.md) |
| Visit every edge exactly once | Hierholzer's Eulerian trail | [`12`](./12-eulerian-paths.md) |
| Max throughput, min cut, maximum bipartite matching | Dinic / Edmonds-Karp | [`13`](./13-network-flow-and-matching-overview.md) |
| Non-obvious state transitions (strings, locks, ratios) | Implicit graph modelling | [`14`](./14-graph-modelling-problems.md) |

---

## Practice Problems Index (Part 1: `00`–`07`)

| # | Problem | Difficulty | Pattern | Note |
| :---: | :--- | :---: | :--- | :--- |
| 00.1 | Degree Sequence & Simple-Graph Audit | `Easy` | Edge List Scan + Pair Hash | [`00`](./00-graph-representations-in-java.md#problem-1-degree-sequence--simple-graph-audit-easy--pattern-edge-list-scan) |
| 00.2 | Universal Sink Detection in Adjacency Matrix | `Easy` | Matrix Row/Column Elimination | [`00`](./00-graph-representations-in-java.md#problem-2-universal-sink-detection-in-adjacency-matrix-easy--pattern-adjacency-matrix-elimination) |
| 00.3 | Deep Clone of an Undirected Graph | `Medium` | `HashMap<Node, Node>` + BFS | [`00`](./00-graph-representations-in-java.md#problem-3-deep-clone-of-an-undirected-graph-medium--pattern-graph-cloning-bfs) |
| 00.4 | Maximal Network Rank of Two Distinct Hubs | `Medium` | Degree Array + Adjacency Matrix | [`00`](./00-graph-representations-in-java.md#problem-4-maximal-network-rank-of-two-distinct-hubs-medium--pattern-degree-counting) |
| 00.5 | Celebrity Identification via Query Elimination | `Hard` | Two-Pass Candidate Elimination | [`00`](./00-graph-representations-in-java.md#problem-5-celebrity-identification-via-query-elimination-hard--pattern-linear-candidate-elimination) |
| 01.1 | Path Existence Between Two Vertices | `Easy` | Iterative BFS | [`01`](./01-bfs-and-dfs-patterns.md#problem-1-path-existence-between-two-vertices-easy--pattern-bfs-reachability) |
| 01.2 | All Nodes at Exact Distance $K$ from Source | `Easy` | BFS Distance Array | [`01`](./01-bfs-and-dfs-patterns.md#problem-2-all-nodes-at-exact-distance-k-from-source-easy--pattern-bfs-distance-layer) |
| 01.3 | All Simple Paths from Source to Target in a DAG | `Medium` | Backtracking DFS | [`01`](./01-bfs-and-dfs-patterns.md#problem-3-all-simple-paths-from-source-to-target-in-a-dag-medium--pattern-dag-backtracking-dfs) |
| 01.4 | Lexicographically Smallest Shortest Path | `Medium` | Reverse BFS + Sorted Greedy Walk | [`01`](./01-bfs-and-dfs-patterns.md#problem-4-lexicographically-smallest-shortest-path-medium--pattern-reverse-bfs--greedy-reconstruction) |
| 01.5 | Minimum Operations to Reach Target State | `Hard` | Implicit State-Space BFS | [`01`](./01-bfs-and-dfs-patterns.md#problem-5-minimum-operations-to-reach-target-state-hard--pattern-implicit-state-space-bfs) |
| 02.1 | Count Connected Components in Undirected Graph | `Easy` | Component Loop BFS/DFS | [`02`](./02-connected-components-and-flood-fill-on-grids.md#problem-1-count-connected-components-in-undirected-graph-easy--pattern-connected-components-bfs) |
| 02.2 | 4-Directional Flood Fill Recoloring | `Easy` | Grid BFS Flood Fill | [`02`](./02-connected-components-and-flood-fill-on-grids.md#problem-2-4-directional-flood-fill-recoloring-easy--pattern-grid-flood-fill) |
| 02.3 | Largest Island Area | `Medium` | Iterative Grid DFS | [`02`](./02-connected-components-and-flood-fill-on-grids.md#problem-3-largest-island-area-medium--pattern-grid-component-area) |
| 02.4 | Count Closed Islands | `Medium` | Border Flood Fill | [`02`](./02-connected-components-and-flood-fill-on-grids.md#problem-4-count-closed-islands-medium--pattern-border-elimination-flood-fill) |
| 02.5 | Making a Large Island by Flipping One Water Cell | `Hard` | Component-ID Labeling | [`02`](./02-connected-components-and-flood-fill-on-grids.md#problem-5-making-a-large-island-by-flipping-one-water-cell-hard--pattern-component-id-labeling) |
| 03.1 | Nearest Zero Distance in Binary Matrix | `Easy` | Multi-Source BFS | [`03`](./03-multi-source-bfs-and-level-bfs.md#problem-1-nearest-zero-distance-in-binary-matrix-easy--pattern-multi-source-bfs) |
| 03.2 | Time for Signal to Spread Across Grid | `Medium` | Level-Size Multi-Source BFS | [`03`](./03-multi-source-bfs-and-level-bfs.md#problem-2-time-for-signal-to-spread-across-grid-medium--pattern-level-order-multi-source-bfs) |
| 03.3 | Shortest Bridge Between Two Islands | `Medium` | DFS Seed + Multi-Source BFS | [`03`](./03-multi-source-bfs-and-level-bfs.md#problem-3-shortest-bridge-between-two-islands-medium--pattern-dfs-seed--multi-source-bfs) |
| 03.4 | Farthest Water Cell from Any Land | `Medium` | Multi-Source Wavefront Expansion | [`03`](./03-multi-source-bfs-and-level-bfs.md#problem-4-farthest-water-cell-from-any-land-medium--pattern-multi-source-wavefront) |
| 03.5 | Shortest Path in Grid with Up to $K$ Obstacle Eliminations | `Hard` | State-Space BFS `(r, c, rem)` | [`03`](./03-multi-source-bfs-and-level-bfs.md#problem-5-shortest-path-in-grid-with-up-to-k-obstacle-eliminations-hard--pattern-state-space-bfs) |
| 04.1 | Detect Cycle in an Undirected Graph | `Easy` | Parent-Tracking BFS | [`04`](./04-cycle-detection-directed-and-undirected.md#problem-1-detect-cycle-in-an-undirected-graph-easy--pattern-undirected-parent-check) |
| 04.2 | Detect Cycle in a Directed Graph | `Medium` | 3-Color Directed DFS | [`04`](./04-cycle-detection-directed-and-undirected.md#problem-2-detect-cycle-in-a-directed-graph-medium--pattern-3-color-directed-dfs) |
| 04.3 | Find Eventual Safe Nodes | `Medium` | 3-Color Safe-State Memoization | [`04`](./04-cycle-detection-directed-and-undirected.md#problem-3-find-eventual-safe-nodes-medium--pattern-3-color-safe-dfs) |
| 04.4 | Detect Cycle in 2D Grid of Identical Characters | `Medium` | Grid Parent-Tracking BFS | [`04`](./04-cycle-detection-directed-and-undirected.md#problem-4-detect-cycle-in-2d-grid-of-identical-characters-medium--pattern-grid-cycle-detection) |
| 04.5 | Longest Directed Cycle in a Functional Graph | `Hard` | Timestamp Functional Walk | [`04`](./04-cycle-detection-directed-and-undirected.md#problem-5-longest-directed-cycle-in-a-functional-graph-hard--pattern-functional-graph-timestamps) |
| 05.1 | Course Schedule Feasibility | `Easy` | Kahn's Cycle Check | [`05`](./05-topological-sort.md#problem-1-course-schedule-feasibility-easy--pattern-kahns-algorithm) |
| 05.2 | Valid Course Order | `Medium` | Kahn's Topological Sort | [`05`](./05-topological-sort.md#problem-2-valid-course-order-medium--pattern-kahns-topological-order) |
| 05.3 | Lexicographically Smallest Topological Order | `Medium` | Min-Heap Kahn's Algorithm | [`05`](./05-topological-sort.md#problem-3-lexicographically-smallest-topological-order-medium--pattern-priority-queue-kahns) |
| 05.4 | Alien Dictionary Character Ordering | `Medium` | Adjacent Word Comparison + Kahn's | [`05`](./05-topological-sort.md#problem-4-alien-dictionary-character-ordering-medium--pattern-character-dag-topological-sort) |
| 05.5 | Minimum Time to Complete Parallel Courses | `Hard` | Kahn's + DAG Longest-Path DP | [`05`](./05-topological-sort.md#problem-5-minimum-time-to-complete-parallel-courses-hard--pattern-dag-longest-path-dp) |
| 06.1 | Network Signal Delay Time | `Easy` | Dijkstra with `PriorityQueue` | [`06`](./06-shortest-paths.md#problem-1-network-signal-delay-time-easy--pattern-dijkstra) |
| 06.2 | Minimum-Cost Grid Path with 0/1 Edge Weights | `Medium` | 0-1 BFS (`ArrayDeque`) | [`06`](./06-shortest-paths.md#problem-2-minimum-cost-grid-path-with-01-edge-weights-medium--pattern-0-1-bfs) |
| 06.3 | Cheapest Flight with at Most $K$ Stops | `Medium` | Edge-Relaxation Bellman-Ford | [`06`](./06-shortest-paths.md#problem-3-cheapest-flight-with-at-most-k-stops-medium--pattern-k-round-bellman-ford) |
| 06.4 | City with Smallest Number of Reachable Neighbors | `Medium` | Floyd-Warshall All-Pairs | [`06`](./06-shortest-paths.md#problem-4-city-with-smallest-number-of-reachable-neighbors-medium--pattern-floyd-warshall) |
| 06.5 | Number of Shortest Paths Modulo $10^9 + 7$ | `Hard` | Dijkstra + Path-Count DP | [`06`](./06-shortest-paths.md#problem-5-number-of-shortest-paths-modulo-109--7-hard--pattern-dijkstra--path-count-dp) |
| 07.1 | Minimum Cost to Connect All Cities | `Easy` | Kruskal's MST (`Toolbox.DSU`) | [`07`](./07-minimum-spanning-tree.md#problem-1-minimum-cost-to-connect-all-cities-easy--pattern-kruskals-mst) |
| 07.2 | Minimum Cost to Connect Points on a 2D Plane | `Medium` | Dense Prim's $O(N^2)$ | [`07`](./07-minimum-spanning-tree.md#problem-2-minimum-cost-to-connect-points-on-a-2d-plane-medium--pattern-dense-prims-mst) |
| 07.3 | Optimize Water Distribution with Wells and Pipes | `Medium` | Virtual Source Node MST | [`07`](./07-minimum-spanning-tree.md#problem-3-optimize-water-distribution-with-wells-and-pipes-medium--pattern-virtual-source-mst) |
| 07.4 | Minimum-Bottleneck Path Between Two Vertices | `Medium` | Kruskal Stop-Early Property | [`07`](./07-minimum-spanning-tree.md#problem-4-minimum-bottleneck-path-between-two-vertices-medium--pattern-kruskal-bottleneck-mst) |
| 07.5 | Critical and Pseudo-Critical Edges in MST | `Hard` | Edge-Exclusion & Forced-Inclusion MST | [`07`](./07-minimum-spanning-tree.md#problem-5-critical-and-pseudo-critical-edges-in-mst-hard--pattern-mst-sensitivity-analysis) |

---

**Navigation:** [<- Previous Module](../13-tries-and-string-structures/README.md) | [00: Graph Representations in Java ->](./00-graph-representations-in-java.md) | [Next Module ->](../15-dynamic-programming/README.md)
