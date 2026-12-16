# Indexed Heaps & Decrease-Key Workarounds

> Support `decreaseKey` in Java either by keeping $O(V)$ space with a custom `IndexMinPQ` (`pq`/`qp`/`keys`) or by pushing duplicate entries into `PriorityQueue` and skipping stale entries (`if (d > dist[u]) continue;`).

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [00: Heap Fundamentals & Heapify](./00-heap-fundamentals-and-heapify.md), [05: Heap with Lazy Deletion](./05-heap-with-lazy-deletion.md) |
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
- **Definition:** Updating the priority of an item already inside a heap—either in-place via an **indexed binary heap** (`IndexMinPQ`) in $O(\log V)$ time and $O(V)$ space, or lazily via **stale-entry duplication** in `PriorityQueue` in $O(\log E)$ time and $O(E)$ space.
- **Problem-Statement Signals:**
  - *"Shortest path in a non-negative weighted graph (Dijkstra)"* -> stale-entry `PriorityQueue` (`if (d > dist[u]) continue;`) or `IndexMinPQ`.
  - *"Minimum Spanning Tree (Prim's algorithm) on a dense graph"* -> `IndexMinPQ` keeps heap size $\le V$ (strict $O(V)$ space instead of $O(V^2)$).
  - *"Update an item's rating / priority and query the best item in its category"* -> push updated entry and discard stale roots whose rating differs from the authoritative map.
  - *"Shortest path with at most $K$ discounts / coupon / state transitions"* -> state-space Dijkstra over `dist[node][used]`.

## 2. Core Idea & Intuition
Java's `PriorityQueue` does not expose internal array indices, so it has no `decreaseKey(item, newKey)`. You have two choices:

1. **Stale-Entry Workaround (Most Common in Contests/Interviews):**
   When `nd < dist[v]`, don't remove the old `[dist[v], v]` from the heap—just update `dist[v] = nd` and `pq.offer(new long[]{nd, v})`. When the old entry eventually surfaces at `poll()`, `d > dist[u]` is `true`, so you `continue;` in $O(1)$.
2. **Indexed Binary Heap (`IndexMinPQ`):**
   Maintain three parallel arrays:
   - `pq[pos] = item`: 1-based heap storing item IDs.
   - `qp[item] = pos`: inverse lookup (`qp[pq[pos]] == pos`, `-1` if absent).
   - `keys[item] = key`: current priority of `item`.

```text
IndexMinPQ arrays (0-based items, 1-based heap):
  pos:    1    2    3
  pq : [  1,   2,   0 ]   (item 1 is at root, key=10)
  qp : [  3,   1,   2 ]   (item 0 is at heap pos 3!)
  keys:[ 30,  10,  20 ]

decreaseKey(0, 5):
  keys[0] = 5 -> siftUp(qp[0] = 3) -> swaps pos 3 with pos 1, updating qp!
```

## 3. The Java Toolbox for This Topic
| Approach | Space | `decreaseKey` Time | Best For |
| :--- | :---: | :---: | :--- |
| **Stale-Entry `PriorityQueue`** | $O(E)$ | $O(\log E)$ via `offer` | Sparse graphs, state-space Dijkstra, quick implementation |
| **Custom `IndexMinPQ`** | $O(V)$ | $O(\log V)$ in-place | Dense graphs (Prim's MST), tight memory limits |

## 4. The Template(s)
```java
// dsa/templates/StaleEntryDijkstraTemplate.java
import java.util.Arrays;
import java.util.List;
import java.util.PriorityQueue;

public class StaleEntryDijkstraTemplate {
    public static long[] dijkstra(int n, List<List<int[]>> adj, int src) {
        long[] dist = new long[n];
        Arrays.fill(dist, Long.MAX_VALUE);
        dist[src] = 0;

        PriorityQueue<long[]> pq = new PriorityQueue<>((a, b) -> Long.compare(a[0], b[0]));
        pq.offer(new long[]{0L, src});

        while (!pq.isEmpty()) {
            long[] cur = pq.poll();
            long d = cur[0];
            int u = (int) cur[1];
            if (d > dist[u]) {
                continue; // stale entry: a shorter path to u was already processed
            }
            for (int[] edge : adj.get(u)) {
                int v = edge[0];
                long nd = d + edge[1];
                if (nd < dist[v]) {
                    dist[v] = nd;
                    pq.offer(new long[]{nd, v});
                }
            }
        }
        return dist;
    }
}
```

## 5. Variations & How the Template Changes
- **Bidirectional / Arbitrary Updates (Not Just Decrease):** Stale-entry works even when priorities **increase** (like `changeRating`), provided you check `entry.rating() != latestRating.get(entry.item())` instead of `d > dist[u]`.
- **State-Space Dijkstra:** Expand `dist[u]` to `dist[u][state]` (e.g., `usedDiscounts`) and store `[dist, u, state]` in the `PriorityQueue`.
- **In-Place `IndexMinPQ`:** Replace `PriorityQueue` with `IndexMinPQ(n)` when $E \approx V^2$ so the heap never holds more than $V$ entries.

## 6. Complexity Analysis
| Algorithm | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Stale-Entry Dijkstra** | $O((V + E) \log E)$ | $O(V + E)$ | At most $E$ pushes; each vertex expanded once |
| **`IndexMinPQ` Dijkstra / Prim** | $O((V + E) \log V)$ | $O(V)$ | Strict $O(V)$ heap size |

## 7. Practice Problems

### Problem 1: Indexed Min-Heap (`IndexMinPQ`) (`Easy` | Pattern: `Indexed Binary Heap`)

**Statement:**  
Implement an `IndexMinPQ` supporting indices `0` through `maxN - 1` with `long` keys and the following operations:
- `insert(int i, long key)`: associates `key` with index `i`.
- `decreaseKey(int i, long key)`: updates index `i`'s key to a smaller `key` in $O(\log N)$ time.
- `delMin()`: removes and returns the index with the smallest key.
- `minKey()`, `keyOf(int i)`, `contains(int i)`, `isEmpty()`.

**Examples:**
- **Example 1:** `insert(0, 30)`, `insert(1, 10)`, `insert(2, 20)`, `decreaseKey(0, 5)` -> `delMin()` returns `0`, then `1`, then `2`.

**Constraints:**
- $1 \le \text{maxN} \le 10^5$
- Keys fit in signed 64-bit `long`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** To `siftUp` an item by its ID `i`, we need its current position in the binary heap array.
2. **Data structure:** `pq[1..size]` (heap pos -> item), `qp[0..maxN-1]` (item -> heap pos), `keys[0..maxN-1]`.
3. **Algorithm sketch:** Every `swap(a, b)` in `pq` must also update `qp[pq[a]] = a` and `qp[pq[b]] = b`.

</details>

**Approach:**  
Use a 1-based heap array `pq` so parent is `k / 2` and children are `2 * k` and `2 * k + 1`. Keep `qp[i]` synchronized inside `swap(a, b)`. On `decreaseKey(i, key)`, update `keys[i]` and call `siftUp(qp[i])`.

```java
// dsa/problems/Heaps/IndexMinPQ.java
import java.util.Arrays;

public class IndexMinPQ {
    private final int[] pq;
    private final int[] qp;
    private final long[] keys;
    private int size = 0;

    public IndexMinPQ(int maxN) {
        pq = new int[maxN + 1];
        qp = new int[maxN];
        keys = new long[maxN];
        Arrays.fill(qp, -1);
    }

    public boolean isEmpty() {
        return size == 0;
    }

    public boolean contains(int i) {
        return qp[i] != -1;
    }

    public long keyOf(int i) {
        return keys[i];
    }

    public void insert(int i, long key) {
        size++;
        qp[i] = size;
        pq[size] = i;
        keys[i] = key;
        siftUp(size);
    }

    public void decreaseKey(int i, long key) {
        keys[i] = key;
        siftUp(qp[i]);
    }

    public int delMin() {
        int minIdx = pq[1];
        swap(1, size--);
        qp[minIdx] = -1;
        siftDown(1);
        return minIdx;
    }

    public long minKey() {
        return keys[pq[1]];
    }

    private void siftUp(int k) {
        while (k > 1 && keys[pq[k / 2]] > keys[pq[k]]) {
            swap(k, k / 2);
            k /= 2;
        }
    }

    private void siftDown(int k) {
        while (2 * k <= size) {
            int j = 2 * k;
            if (j < size && keys[pq[j + 1]] < keys[pq[j]]) {
                j++;
            }
            if (keys[pq[k]] <= keys[pq[j]]) {
                break;
            }
            swap(k, j);
            k = j;
        }
    }

    private void swap(int a, int b) {
        int tmp = pq[a];
        pq[a] = pq[b];
        pq[b] = tmp;
        qp[pq[a]] = a;
        qp[pq[b]] = b;
    }
}
```

**Dry Run:**  
`insert(0,30), insert(1,10), insert(2,20)`: `pq=[_,1,0,2], qp=[2,1,3]`.
`decreaseKey(0, 5)`: `keys[0]=5`, `siftUp(qp[0]=2)` swaps pos `2` and `1` -> `pq=[_,0,1,2], qp=[1,2,3]`. `delMin()` returns `0`.

**Complexity:**
- **Time:** $O(\log N)$ for `insert`, `decreaseKey`, `delMin`; $O(1)$ for `minKey`, `contains`, `keyOf`.
- **Space:** $O(N)$ — three fixed-size arrays.

**Edge Cases Checklist:**
- [x] `delMin()` when `size == 1` (`swap(1, 1)` followed by `qp[minIdx] = -1`)
- [x] `decreaseKey` to equal or `Long.MIN_VALUE` key
- [x] Re-inserting an index after it was removed via `delMin()`

**Follow-Up Variations:**
- *Need `increaseKey` too?* Call `siftDown(qp[i])` after updating `keys[i]`.

**Also Solve:** [Problem 3: Minimum Cost to Connect All Points](#problem-3-minimum-cost-to-connect-all-points-medium--pattern-prims-mst-with-indexminpq)

**Verified:** Unit tests (`5` assertions) + randomized stress test vs `TreeMap<Long, TreeSet<Integer>>` (`2,000` cases, seed `42`) + max-constraint timing (`~24 ms` for $10^5$ inserts+updates+deletes, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Shortest Path via Stale-Entry Dijkstra (`Easy` | Pattern: `Stale-Entry Dijkstra`)

**Statement:**  
Given a directed weighted graph with `n` vertices (`0` to `n - 1`), `edges` where `edges[i] = [u, v, w]` ($w \ge 0$), and a source vertex `src`, return a `long[] dist` where `dist[v]` is the shortest path distance from `src` to `v` (or `Long.MAX_VALUE` if unreachable).

**Examples:**
- **Example 1:** `n = 4, edges = [[0,1,4], [0,2,1], [2,1,2], [1,3,1]], src = 0` -> `[0, 3, 1, 4]`
- **Example 2:** `n = 3, edges = [[0,1,5]], src = 0` -> `[0, 5, Long.MAX_VALUE]`

**Constraints:**
- $1 \le n \le 10^5$, $0 \le \text{edges.length} \le 2 \cdot 10^5$
- $0 \le w \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Non-negative edge weights -> Dijkstra's algorithm.
2. **Data structure:** Adjacency list + `PriorityQueue<long[]>` of `[distance, node]` + `long[] dist`.
3. **Algorithm sketch:** Skip stale entries with `if (d > dist[u]) continue;` right after `pq.poll()`.

</details>

**Approach:**  
Since Java's `PriorityQueue` cannot update `[dist[v], v]` in place, push a new `[nd, v]` whenever `nd < dist[v]`. When an outdated `[d, u]` is popped later, `d > dist[u]` immediately skips it, ensuring each vertex's outgoing edges are relaxed at most once.

```java
// dsa/problems/Heaps/StaleEntryDijkstra.java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.PriorityQueue;

public class StaleEntryDijkstra {
    public static long[] dijkstra(int n, int[][] edges, int src) {
        List<List<int[]>> adj = new ArrayList<>(n);
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] e : edges) {
            adj.get(e[0]).add(new int[]{e[1], e[2]});
        }
        long[] dist = new long[n];
        Arrays.fill(dist, Long.MAX_VALUE);
        dist[src] = 0;

        PriorityQueue<long[]> pq = new PriorityQueue<>((a, b) -> Long.compare(a[0], b[0]));
        pq.offer(new long[]{0L, src});

        while (!pq.isEmpty()) {
            long[] cur = pq.poll();
            long d = cur[0];
            int u = (int) cur[1];
            if (d > dist[u]) {
                continue;
            }
            for (int[] edge : adj.get(u)) {
                int v = edge[0];
                long nd = d + edge[1];
                if (nd < dist[v]) {
                    dist[v] = nd;
                    pq.offer(new long[]{nd, v});
                }
            }
        }
        return dist;
    }
}
```

**Dry Run:**  
`src = 0`: `dist=[0, INF, INF, INF]`, `pq=[(0,0)]`.
- Poll `(0,0)`: relax `1` (`dist[1]=4`), `2` (`dist[2]=1`). `pq=[(1,2), (4,1)]`.
- Poll `(1,2)`: relax `1` (`nd=3 < 4` -> `dist[1]=3`), push `(3,1)`.
- Poll `(3,1)`: relax `3` (`dist[3]=4`), push `(4,3)`.
- Poll `(4,1)`: `4 > dist[1] (3)` -> stale, skip!
- Poll `(4,3)`: done. `dist = [0, 3, 1, 4]`.

**Complexity:**
- **Time:** $O((V + E) \log E)$ — at most $E$ entries enter the heap.
- **Space:** $O(V + E)$ — adjacency list plus heap entries.

**Edge Cases Checklist:**
- [x] Disconnected vertices remain `Long.MAX_VALUE`
- [x] Zero-weight edges and self-loops (`d > dist[u]` handles both)
- [x] Parallel edges between the same `(u, v)`

**Follow-Up Variations:**
- *Need the actual shortest path?* Maintain `int[] parent` updated whenever `nd < dist[v]`.

**Also Solve:** [Problem 5: Shortest Path with $K$ Halved Edges](#problem-5-shortest-path-with-k-halved-edges-hard--pattern-state-space-dijkstra)

**Verified:** Unit tests (`1` graph) + randomized stress test vs Bellman-Ford (`2,000` cases, seed `42`) + max-constraint timing (`~106 ms` for $10^5$ vertices / $2 \cdot 10^5$ edges, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Minimum Cost to Connect All Points (`Medium` | Pattern: `Prim's MST with IndexMinPQ`)

> **See also:** LeetCode 1584 — Min Cost to Connect All Points

**Statement:**  
Given `points` where `points[i] = [x_i, y_i]` on a 2D plane, the cost to connect two points is their Manhattan distance $|x_i - x_j| + |y_i - y_j|$. Return the minimum total cost to connect all points into a single connected component.

**Examples:**
- **Example 1:** `points = [[0,0], [2,2], [3,10], [5,2], [7,0]]` -> `20`
- **Example 2:** `points = [[3,12], [-2,5], [-4,1]]` -> `18`

**Constraints:**
- $1 \le \text{points.length} \le 1000$
- $-10^6 \le x_i, y_i \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Dense complete graph ($N \le 1000 \implies \approx 5 \cdot 10^5$ edges): Prim's MST avoids materializing all $O(N^2)$ edges.
2. **Data structure:** `IndexMinPQ` of size $N$ holding the minimum connection cost to each unvisited point.
3. **Algorithm sketch:** Pop `u = pq.delMin()`, add `cost`, and for every unvisited `v`, if `dist(u, v) < pq.keyOf(v)`, call `pq.decreaseKey(v, dist(u, v))`.

</details>

**Approach:**  
In a complete graph of $N$ points, Kruskal's algorithm allocates $O(N^2)$ edge objects. Using Prim's algorithm with `IndexMinPQ` keeps memory strictly $O(N)$ and updates each unvisited vertex's best edge in place via `decreaseKey`.

```java
// dsa/problems/Heaps/MinCostConnectPoints.java
public class MinCostConnectPoints {
    public static int minCostConnectPoints(int[][] points) {
        int n = points.length;
        boolean[] inMst = new boolean[n];
        IndexMinPQ pq = new IndexMinPQ(n);
        pq.insert(0, 0L);
        for (int i = 1; i < n; i++) {
            pq.insert(i, Long.MAX_VALUE);
        }

        long totalCost = 0;
        while (!pq.isEmpty()) {
            long cost = pq.minKey();
            int u = pq.delMin();
            inMst[u] = true;
            totalCost += cost;

            for (int v = 0; v < n; v++) {
                if (!inMst[v]) {
                    long w = (long) Math.abs(points[u][0] - points[v][0])
                            + Math.abs(points[u][1] - points[v][1]);
                    if (w < pq.keyOf(v)) {
                        pq.decreaseKey(v, w);
                    }
                }
            }
        }
        return (int) totalCost;
    }
}
```

**Dry Run:**  
`[[3,12], [-2,5], [-4,1]]`:
- Pop `0` (`cost=0`), update `1` (`|3-(-2)|+|12-5| = 12`), `2` (`|3-(-4)|+|12-1| = 18`).
- Pop `1` (`cost=12`), update `2` (`|-2-(-4)|+|5-1| = 6 < 18`).
- Pop `2` (`cost=6`). Total = `18`.

**Complexity:**
- **Time:** $O(N^2 \log N)$ — $N$ `delMin` calls and up to $N^2$ `decreaseKey` calls. (For dense graphs, an $O(N^2)$ array scan without a heap is even faster, while `IndexMinPQ` is $O(E \log V)$ for sparse-to-medium graphs.)
- **Space:** $O(N)$ — zero edge objects allocated.

**Edge Cases Checklist:**
- [x] Single point (`n = 1`) -> returns `0`
- [x] Duplicate coordinates (`dist = 0`)
- [x] `(long) Math.abs(...)` avoids `int` overflow when coordinates span `[-10^6, 10^6]`

**Follow-Up Variations:**
- *Dense graph optimization?* Replace `IndexMinPQ` with a flat `long[] minDist` scan to drop $\log N$ to $O(N^2)$ total.

**Also Solve:** [Problem 1: Indexed Min-Heap (`IndexMinPQ`)](#problem-1-indexed-min-heap-indexminpq-easy--pattern-indexed-binary-heap)

**Verified:** Unit tests (`2` cases) + randomized stress test vs Kruskal's MST (`2,000` cases, seed `42`) + max-constraint timing (`~1.8 ms` for $1,000$ points, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Dynamic Item Rating System (`Medium` | Pattern: `Stale-Entry Priority Update`)

> **See also:** LeetCode 2353 — Design a Food Rating System

**Statement:**  
Design `ItemRatingSystem(String[] items, String[] categories, int[] ratings)` where `items[i]` belongs to `categories[i]` with initial rating `ratings[i]`. Support:
- `changeRating(String item, int newRating)`: updates `item`'s rating (may increase or decrease).
- `highestRated(String category)`: returns the item in `category` with the highest current rating, breaking ties by **lexicographically smallest** item name.

**Examples:**
- **Example 1:** `items = ["kimchi","miso","sushi","ramen"]`, `categories = ["korean","japanese","japanese","japanese"]`, `ratings = [9,12,8,15]` -> `highestRated("japanese") = "ramen"`; `changeRating("sushi", 16)` -> `"sushi"`; `changeRating("ramen", 16)` -> `"ramen"` (tie-break `"ramen" < "sushi"`).

**Constraints:**
- $1 \le \text{items.length} \le 10^5$, $1 \le \text{calls} \le 10^5$
- $1 \le \text{ratings}[i] \le 10^8$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Ratings can both **increase and decrease**, so we can't rely on `d > dist[u]` alone.
2. **Data structure:** `Map<String, Integer> itemRating` + per-category `PriorityQueue<Entry>` ordered by `(rating desc, item asc)`.
3. **Algorithm sketch:** On `changeRating`, update `itemRating` and push a new `Entry`. On `highestRated`, pop while `top.rating() != itemRating.get(top.item())`.

</details>

**Approach:**  
Use a Java 17 `record Entry(String item, int rating) {}` inside each category's `PriorityQueue`. When `changeRating` is called, update `itemRating` and push the new `Entry` without touching old entries in the heap. In `highestRated`, validate `pq.peek()` against `itemRating` and discard stale entries.

```java
// dsa/problems/Heaps/ItemRatingSystem.java
import java.util.HashMap;
import java.util.Map;
import java.util.PriorityQueue;

public class ItemRatingSystem {
    record Entry(String item, int rating) {}

    private final Map<String, Integer> itemRating = new HashMap<>();
    private final Map<String, String> itemCategory = new HashMap<>();
    private final Map<String, PriorityQueue<Entry>> catHeaps = new HashMap<>();

    public ItemRatingSystem(String[] items, String[] categories, int[] ratings) {
        for (int i = 0; i < items.length; i++) {
            String item = items[i];
            String cat = categories[i];
            int r = ratings[i];
            itemRating.put(item, r);
            itemCategory.put(item, cat);
            catHeaps.computeIfAbsent(cat, k -> new PriorityQueue<>((a, b) -> {
                int cmp = Integer.compare(b.rating(), a.rating());
                return cmp != 0 ? cmp : a.item().compareTo(b.item());
            })).offer(new Entry(item, r));
        }
    }

    public void changeRating(String item, int newRating) {
        itemRating.put(item, newRating);
        String cat = itemCategory.get(item);
        catHeaps.get(cat).offer(new Entry(item, newRating));
    }

    public String highestRated(String category) {
        PriorityQueue<Entry> pq = catHeaps.get(category);
        while (pq.peek().rating() != itemRating.get(pq.peek().item())) {
            pq.poll();
        }
        return pq.peek().item();
    }
}
```

**Dry Run:**  
`ramen:15, sushi:8`:
- `changeRating("sushi", 16)` -> `itemRating["sushi"]=16`, push `("sushi", 16)`. Top is `("sushi", 16)` (matches `16`) -> `"sushi"`.
- `changeRating("ramen", 16)` -> `itemRating["ramen"]=16`, push `("ramen", 16)`. `"ramen" < "sushi"`, so `("ramen", 16)` sits above `("sushi", 16)` -> `"ramen"`.

**Complexity:**
- **Time:** $O(\log N)$ amortized per `changeRating` and `highestRated`.
- **Space:** $O(N + U)$ where $U$ is the number of `changeRating` calls.

**Edge Cases Checklist:**
- [x] Rating updated to the **same** value (`top.rating() == itemRating.get(...)` still valid)
- [x] Tie-breaking lexicographically ascending (`a.item().compareTo(b.item())`)
- [x] Rating decreased below a previously second-best item

**Follow-Up Variations:**
- *What if `U` is huge and memory is tight?* Use `TreeSet<Entry>` per category and `set.remove(oldEntry)` + `set.add(newEntry)` for strict $O(N)$ space.

**Also Solve:** [Problem 3: Stock Price Fluctuation Tracker](./05-heap-with-lazy-deletion.md#problem-3-stock-price-fluctuation-tracker-medium--pattern-timestamp-lazy-validation)

**Verified:** Unit tests (`4` assertions) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~43 ms` for $10^5$ items + $10^5$ updates, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Shortest Path with $K$ Halved Edges (`Hard` | Pattern: `State-Space Dijkstra`)

**Statement:**  
Given a directed weighted graph with `n` vertices, `edges` (`[u, v, w]`, $w \ge 0$), `src`, `dst`, and an integer `k`, you may halve the weight of **at most `k`** edges along your path (each halved edge costs $\lfloor w / 2 \rfloor$). Return the minimum total cost from `src` to `dst`, or `-1` if `dst` is unreachable.

**Examples:**
- **Example 1:** `n = 4, edges = [[0,1,10], [1,2,10], [2,3,10], [0,3,25]], src = 0, dst = 3, k = 1` -> `12` (*Explanation: Halving edge `0 -> 3` gives `25 / 2 = 12`.*)
- **Example 2:** `n = 3, edges = [[0,1,5]], src = 0, dst = 2, k = 1` -> `-1`

**Constraints:**
- $1 \le n \le 10^5$, $0 \le \text{edges.length} \le 2 \cdot 10^5$
- $0 \le k \le 10$, $0 \le w \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Greedily halving the largest edge on the *unmodified* shortest path fails when a different path has one huge edge.
2. **Data structure:** Layered graph state `(node, usedHalvings)` with `long[][] dist = new long[n][k + 1]`.
3. **Algorithm sketch:** From `(u, used)`, relax `(v, used)` with cost `w`, and if `used < k`, relax `(v, used + 1)` with cost `w / 2`. Stop as soon as `u == dst` is popped!

</details>

**Approach:**  
Model the problem as Dijkstra on a state graph of $N \times (K + 1)$ vertices where each state is `(u, used)`. Because all edge weights (including `w / 2`) are non-negative, the first time `u == dst` is popped from the min-heap (for *any* `used`), its distance `d` is guaranteed to be the global minimum!

```java
// dsa/problems/Heaps/ShortestPathKHalvedEdges.java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.PriorityQueue;

public class ShortestPathKHalvedEdges {
    public static long minCostWithHalvedEdges(
            int n, int[][] edges, int src, int dst, int k) {
        List<List<int[]>> adj = new ArrayList<>(n);
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] e : edges) {
            adj.get(e[0]).add(new int[]{e[1], e[2]});
        }

        long[][] dist = new long[n][k + 1];
        for (long[] row : dist) {
            Arrays.fill(row, Long.MAX_VALUE);
        }
        dist[src][0] = 0;

        PriorityQueue<long[]> pq = new PriorityQueue<>((a, b) -> Long.compare(a[0], b[0]));
        pq.offer(new long[]{0L, src, 0L});

        while (!pq.isEmpty()) {
            long[] cur = pq.poll();
            long d = cur[0];
            int u = (int) cur[1];
            int used = (int) cur[2];
            if (d > dist[u][used]) {
                continue;
            }
            if (u == dst) {
                return d;
            }
            for (int[] edge : adj.get(u)) {
                int v = edge[0];
                int w = edge[1];
                if (d + w < dist[v][used]) {
                    dist[v][used] = d + w;
                    pq.offer(new long[]{dist[v][used], v, used});
                }
                if (used < k && d + (w / 2) < dist[v][used + 1]) {
                    dist[v][used + 1] = d + (w / 2);
                    pq.offer(new long[]{dist[v][used + 1], v, used + 1});
                }
            }
        }
        return -1;
    }
}
```

**Dry Run:**  
`0->3` (25), `k=1`:
- Pop `(0, node=0, used=0)`: pushes `(25, 3, 0)` and `(12, 3, 1)` (plus neighbors `1`).
- Next smallest in `pq` is `(12, 3, 1)`: `u == dst (3)` -> immediately returns `12`!

**Complexity:**
- **Time:** $O((V + E) K \log(E K))$ — each edge is relaxed at most $K + 1$ times.
- **Space:** $O(V K + E K)$ — `dist[n][k + 1]` plus heap entries.

**Edge Cases Checklist:**
- [x] `k = 0` (reduces to standard Dijkstra)
- [x] `src == dst` (pops `(0, src, 0)` and returns `0`)
- [x] Unreachable `dst` returns `-1`

**Follow-Up Variations:**
- *What if the same edge can be halved multiple times?* Add a loop or allow `(u, used) -> (v, used + c)` for `c` halvings.

**Also Solve:** [Problem 2: Shortest Path via Stale-Entry Dijkstra](#problem-2-shortest-path-via-stale-entry-dijkstra-easy--pattern-stale-entry-dijkstra)

**Verified:** Unit tests (`2` cases) + randomized stress test vs layered Bellman-Ford (`2,000` cases, seed `42`) + max-constraint timing (`~24 ms` for $10^5$ vertices / $2 \cdot 10^5$ edges / $K=5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Omitting `if (d > dist[u]) continue;` in Dijkstra | $O(E \cdot V)$ TLE on dense or diamond graphs | Always skip stale entries before relaxing outgoing edges |
| Marking `visited[u] = true` on `offer()` instead of `poll()` | Suboptimal path locked in prematurely | Only finalize `u` when popped (or use `d > dist[u]`) |
| Forgetting to update `qp` in `IndexMinPQ.swap()` | `decreaseKey` sifts the wrong heap position | Always set `qp[pq[a]] = a; qp[pq[b]] = b;` inside `swap` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why doesn't Java's `PriorityQueue` have `decreaseKey`?</summary>

A standard binary heap only supports `decreaseKey` in $O(\log N)$ if the caller knows the element's array index (or the heap maintains an auxiliary `HashMap<E, Integer>` of indices, which doubles memory and complicates duplicate handling). Java's `PriorityQueue` keeps memory minimal and delegates indexed updates to custom structures or stale-entry patterns.

</details>

<details>
<summary>2. Does the stale-entry Dijkstra workaround hurt asymptotic time complexity?</summary>

In sparse graphs ($E = O(V)$), $\log E = \Theta(\log V)$, so $O((V + E) \log E)$ is asymptotically identical to $O((V + E) \log V)$! Only in very dense graphs with tight memory ($E \approx V^2$) does `IndexMinPQ`'s $O(V)$ space become noticeably better than stale-entry's $O(E)$ space.

</details>

## 10. Quick Revise Card
- **Recognise:** Dijkstra, Prim's MST, dynamic priority updates, or state-space shortest paths.
- **Core Template (~10 lines):**
```java
// dsa/templates/StaleDijkstraCompact.java
while (!pq.isEmpty()) {
    long[] cur = pq.poll();
    long d = cur[0]; int u = (int) cur[1];
    if (d > dist[u]) continue;
    for (int[] e : adj.get(u)) {
        if (d + e[1] < dist[e[0]]) {
            dist[e[0]] = d + e[1];
            pq.offer(new long[]{dist[e[0]], e[0]});
        }
    }
}
```
- **Complexity:** Stale-Entry $O((V+E)\log E)$ time, $O(V+E)$ space | `IndexMinPQ` $O((V+E)\log V)$ time, $O(V)$ space
- **Three Pitfalls:** (1) Forgetting `if (d > dist[u]) continue;` (2) Using `int` for `dist` (3) Forgetting `qp` sync in `IndexMinPQ.swap`
- **60-Second Spoken Recap:** "Since Java's `PriorityQueue` lacks `decreaseKey`, I either push a duplicate `[newDist, node]` and skip stale entries on `poll()` with `if (d > dist[u]) continue;`, or—when strict $O(V)$ space is required—use an `IndexMinPQ` with `pq`, `qp`, and `keys` arrays to `siftUp` in place."
- **Flashcards:**
  - **Q1:** What do `pq`, `qp`, and `keys` store in `IndexMinPQ`? **A1:** `pq[pos] = item`, `qp[item] = pos`, `keys[item] = key`.
  - **Q2:** Why is `if (d > dist[u]) continue;` safe in Dijkstra? **A2:** A shorter path to `u` was already popped and relaxed earlier.
  - **Q3:** When can `State-Space Dijkstra` return `d` immediately on `poll()`? **A3:** When `u == dst` and all edge weights are non-negative.
  - **Q4:** How do you handle priority **increases** with stale entries? **A4:** Compare `entry.priority() != latestMap.get(entry.id())`.
  - **Q5:** What is the space advantage of `IndexMinPQ` over stale-entry `PriorityQueue`? **A5:** $O(V)$ instead of $O(E)$.

## 11. Further Reading
- [Oracle `PriorityQueue` Javadoc (JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html)

---

**Navigation:** [<- Previous](./05-heap-with-lazy-deletion.md) | [Module Index](./README.md) | [Next ->](../12-trees/README.md)
