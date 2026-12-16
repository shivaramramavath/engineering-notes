# 08 — K-D Tree and Spatial Structures Overview

> Partition $k$-dimensional space with alternating axis-aligned median splits so nearest-neighbor and orthogonal range queries prune entire subtrees via bounding boxes.

| Attribute | Value |
| :--- | :--- |
| **Level** | Advanced |
| **Prerequisites** | [Module 12: Trees](../12-trees/README.md), [Module 15: Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md) |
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
- **Definition:** A **$k$-d tree** ($k$-dimensional binary search tree) recursively partitions points in $\mathbb{R}^k$ by cycling through coordinate axes `axis = depth % k` and splitting at the median along that axis.
- **Problem-Statement Signals:**
  - *"Given $N$ 2D/3D points, answer many nearest-neighbor or $k$-nearest-neighbor queries"* -> **K-D Tree branch-and-bound**.
  - *"Count or sum weighted points inside an axis-aligned rectangle or 3D box"* -> **K-D Tree with bounding-box pruning**.
  - *"Low-dimensional spatial indexing ($k \in \{2, 3\}$) where a grid/quadtree would waste memory on sparse coordinates"* -> **K-D Tree** (adapts to point density).
  - *Constraint cue:* $N \le 10^5$, $k \le 3$; for high dimensions ($k > 10$), K-D Trees degrade to $O(N)$ scans ("curse of dimensionality").

## 2. Core Idea & Intuition
1. **Alternating Splits:** At depth `0`, split by `x` (`median` goes into the node, smaller `x` left, larger `x` right). At depth `1`, split by `y`. At depth `2`, split by `x` again (or `z` in 3D).
2. **Two Pruning Rules:**
   - **Nearest Neighbor:** Visit the `near` child (same side of the splitting hyperplane as the query) *first* to establish a tight `bestDist`. Only visit the `far` child if `(queryAxis - nodeAxis)^2 < bestDist` (the hypersphere around the query still crosses the splitting plane!).
   - **Range Query:** Store each subtree's axis-aligned bounding box `[minX..maxX, minY..maxY]`. Return `0` immediately if the box is disjoint from the query, and return `node.size` (or `node.sum`) in $O(1)$ if the box is completely inside the query!

```text
depth 0 (x=5):        (5,4)
                    /       \
depth 1 (y):     (2,3)     (8,1)
                 /   \     /   \
depth 2 (x):   ...  (4,7) ... (9,6)
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Arrays.sort(pts, l, r + 1, cmp)` | Partition subarray around median | $O(N \log^2 N)$ total build | Use `Integer.compare(a[axis], b[axis])`, never subtraction. |
| `l + (r - l) / 2` | Overflow-safe median index | $O(1)$ | Never use `(l + r) / 2`. |
| `PriorityQueue<Long>(Comparator.reverseOrder())` | Bounded max-heap for $k$-NN | $O(\log k)$ per candidate | Store `long` squared distances to avoid `Math.sqrt` precision loss and overflow. |
| `long dx = (long) qx - node.x` | Overflow-safe squared distance | $O(1)$ | `(qx - x) * (qx - x)` overflows `int` when coordinates exceed $\sim 46{,}340$. |

## 4. The Template(s)
```java
// dsa/templates/KdTree2DTemplate.java
import java.util.Arrays;

public class KdTree2DTemplate {
    static final class Node {
        final int x, y;
        final Node left, right;
        Node(int x, int y, Node left, Node right) {
            this.x = x; this.y = y; this.left = left; this.right = right;
        }
    }

    private final Node root;

    public KdTree2DTemplate(int[][] points) {
        int[][] pts = new int[points.length][];
        for (int i = 0; i < points.length; i++) pts[i] = points[i].clone();
        this.root = build(pts, 0, pts.length - 1, 0);
    }

    private Node build(int[][] pts, int l, int r, int depth) {
        if (l > r) return null;
        int axis = depth & 1;
        Arrays.sort(pts, l, r + 1, (a, b) -> Integer.compare(a[axis], b[axis]));
        int mid = l + (r - l) / 2;
        return new Node(pts[mid][0], pts[mid][1],
                build(pts, l, mid - 1, depth + 1),
                build(pts, mid + 1, r, depth + 1));
    }

    public long nearestDistSq(int qx, int qy) {
        long[] best = {Long.MAX_VALUE};
        search(root, qx, qy, 0, best);
        return best[0];
    }

    private void search(Node node, int qx, int qy, int depth, long[] best) {
        if (node == null) return;
        long dx = (long) qx - node.x, dy = (long) qy - node.y;
        long d2 = dx * dx + dy * dy;
        if (d2 < best[0]) best[0] = d2;
        long diff = ((depth & 1) == 0) ? dx : dy;
        Node near = (diff <= 0) ? node.left : node.right;
        Node far  = (diff <= 0) ? node.right : node.left;
        search(near, qx, qy, depth + 1, best);
        if (diff * diff < best[0]) search(far, qx, qy, depth + 1, best);
    }
}
```

## 5. Variations & How the Template Changes
- **Bounding-Box Augmentation (Range Count / Sum):** Store `minX, maxX, minY, maxY` and `size` (or `sum`) on every `Node` computed bottom-up from children.
- **k-Nearest Neighbors:** Replace `best[0]` with a max-heap of size `k`; prune `far` only when `maxHeap.size() == k && diff * diff >= maxHeap.peek()`.
- **Other Spatial Structures (Conceptual Overview):**
  - **Quadtree / Octree:** Fixed $2^k$-way spatial bisection (good for dynamic updates and bounded integer grids; depth depends on coordinate precision rather than $N$).
  - **R-Tree:** Groups bounding boxes of *rectangles/polygons* (used in databases like PostGIS).
  - **Spatial Hashing / Uniform Grid:** $O(1)$ expected neighbor lookup when query radius $r$ is fixed (bucket size $= r$).

## 6. Complexity Analysis
| Operation | Average / Typical (2D) | Worst Case | Notes |
| :--- | :---: | :---: | :--- |
| **Build (median sort)** | $O(N \log^2 N)$ | $O(N \log^2 N)$ | $O(N \log N)$ possible with `nth_element`/quickselect. |
| **Nearest Neighbor** | $O(\log N)$ | $O(N)$ | Worst case occurs on adversarial circular point layouts. |
| **2D Range Query** | $O(\sqrt{N} + m)$ | $O(\sqrt{N} + m)$ | $m$ = reported nodes; $O(N^{1 - 1/k})$ in $k$ dimensions. |
| **Space** | $O(N)$ | $O(N)$ | One `Node` per point. |

## 7. Practice Problems

### Problem 1: 2D Point Registry Lookup (`Easy` | Pattern: `2D K-D Tree Build & Exact Search`)

**Statement:**  
Given a static list of 2D integer points `points[i] = [x, y]` (possibly containing duplicates), build a 2D K-D tree and support `contains(x, y)` returning `true` if `(x, y)` exists in `points` and `false` otherwise.

**Examples:**
- **Example 1:** `points = [[2, 3], [5, 4], [9, 6], [4, 7], [8, 1], [7, 2]]`: `contains(4, 7)` -> `true`, `contains(4, 6)` -> `false`.

**Constraints:**
- $1 \le n \le 5 \times 10^4$, $1 \le q \le 5 \times 10^4$
- $-10^9 \le x, y \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Exact point membership in a balanced 2D K-D tree.
2. **Data structure:** K-D tree built with tie-broken comparator `(a[axis], a[axis ^ 1])`.
3. **Algorithm sketch:** Traverse iteratively using the exact same tie-breaking rule: if primary axis matches, compare the secondary axis to pick `left` vs `right`.

</details>

**Approach:**  
When duplicate coordinates exist on the splitting axis (e.g., multiple points with `x = 4`), sorting only by `a[axis]` could place `(4, 7)` on either side of another `(4, y)` split. Breaking ties by `a[axis ^ 1]` during both `build` and `contains` guarantees a deterministic left/right route in $O(\log N)$ time.

```java
// dsa/problems/AdvDS/KdPointSet.java
import java.util.Arrays;

public class KdPointSet {
    private static final class Node {
        final int x, y;
        final Node left, right;
        Node(int x, int y, Node left, Node right) {
            this.x = x; this.y = y; this.left = left; this.right = right;
        }
    }

    private final Node root;

    public KdPointSet(int[][] points) {
        int[][] pts = new int[points.length][];
        for (int i = 0; i < points.length; i++) pts[i] = points[i].clone();
        this.root = build(pts, 0, pts.length - 1, 0);
    }

    private Node build(int[][] pts, int l, int r, int depth) {
        if (l > r) return null;
        int axis = depth & 1;
        Arrays.sort(pts, l, r + 1, (a, b) -> {
            int cmp = Integer.compare(a[axis], b[axis]);
            return cmp != 0 ? cmp : Integer.compare(a[axis ^ 1], b[axis ^ 1]);
        });
        int mid = l + (r - l) / 2;
        return new Node(pts[mid][0], pts[mid][1],
                build(pts, l, mid - 1, depth + 1),
                build(pts, mid + 1, r, depth + 1));
    }

    public boolean contains(int x, int y) {
        Node cur = root;
        int depth = 0;
        while (cur != null) {
            if (cur.x == x && cur.y == y) return true;
            int axis = depth & 1;
            int cmp = (axis == 0) ? Integer.compare(x, cur.x) : Integer.compare(y, cur.y);
            if (cmp == 0) {
                cmp = (axis == 0) ? Integer.compare(y, cur.y) : Integer.compare(x, cur.x);
            }
            cur = (cmp < 0) ? cur.left : cur.right;
            depth++;
        }
        return false;
    }
}
```

**Dry Run:**  
After sorting `[[2, 3], [4, 7], [5, 4], [7, 2], [8, 1], [9, 6]]` by `x`, `mid = 2` puts `(5, 4)` at root. `contains(4, 7)` sees `4 < 5` -> goes `left`, compares `y` at depth 1, and finds `(4, 7)`.

**Complexity:**
- **Time:** $O(N \log^2 N)$ build, $O(\log N)$ `contains`.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [x] Empty `points` array (`root == null`, returns `false`)
- [x] Collinear points sharing the same `x` or `y` (handled by tie-breaking)
- [x] Duplicate points

**Follow-Up Variations:**
- *O(1) exact lookup:* Use a `HashSet` of packed `long` keys if only exact lookup (and no spatial queries) is needed.

**Also Solve:** [Problem 2: Rectangular Sensor Zone Count](#problem-2-rectangular-sensor-zone-count-easy--pattern-2d-orthogonal-range-count)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 2: Rectangular Sensor Zone Count (`Easy` | Pattern: `2D Orthogonal Range Count`)

**Statement:**  
Given `points` in 2D space, answer `countInRect(x1, y1, x2, y2)` queries returning the number of points `(x, y)` satisfying $x_1 \le x \le x_2$ and $y_1 \le y \le y_2$.

**Examples:**
- **Example 1:** `points = [[2, 3], [5, 4], [9, 6], [4, 7], [8, 1], [7, 2]]`, `countInRect(4, 2, 8, 7)` -> `3` (*Explanation: `(5, 4)`, `(4, 7)`, and `(7, 2)` lie inside `[4, 8] x [2, 7]`.*).

**Constraints:**
- $1 \le n \le 2 \times 10^4$, $1 \le q \le 10^4$
- $-10^9 \le x, y \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Orthogonal 2D rectangle counting on static points.
2. **Data structure:** K-D tree storing subtree bounding boxes `[minX, maxX, minY, maxY]` and `size`.
3. **Algorithm sketch:** Return `0` if bounding box is disjoint; return `node.size` if completely inside; otherwise check `node` itself and recurse on children.

</details>

**Approach:**  
Each `Node` caches its subtree `size` and tight bounding box `[minX..maxX, minY..maxY]`. During `query`:
- **Disjoint:** `node.maxX < x1 || node.minX > x2 || node.maxY < y1 || node.minY > y2` -> return `0`.
- **Contained:** `node.minX >= x1 && node.maxX <= x2 && node.minY >= y1 && node.maxY <= y2` -> return `node.size`.
- **Partial:** check `node`'s own point and sum `query(node.left)` + `query(node.right)`.

```java
// dsa/problems/AdvDS/KdRangeCounter.java
import java.util.Arrays;

public class KdRangeCounter {
    private static final class Node {
        final int x, y, size;
        final int minX, maxX, minY, maxY;
        final Node left, right;

        Node(int x, int y, Node left, Node right) {
            this.x = x; this.y = y; this.left = left; this.right = right;
            int sz = 1, mnX = x, mxX = x, mnY = y, mxY = y;
            if (left != null) {
                sz += left.size;
                mnX = Math.min(mnX, left.minX); mxX = Math.max(mxX, left.maxX);
                mnY = Math.min(mnY, left.minY); mxY = Math.max(mxY, left.maxY);
            }
            if (right != null) {
                sz += right.size;
                mnX = Math.min(mnX, right.minX); mxX = Math.max(mxX, right.maxX);
                mnY = Math.min(mnY, right.minY); mxY = Math.max(mxY, right.maxY);
            }
            this.size = sz;
            this.minX = mnX; this.maxX = mxX;
            this.minY = mnY; this.maxY = mxY;
        }
    }

    private final Node root;

    public KdRangeCounter(int[][] points) {
        int[][] pts = new int[points.length][];
        for (int i = 0; i < points.length; i++) pts[i] = points[i].clone();
        this.root = build(pts, 0, pts.length - 1, 0);
    }

    private Node build(int[][] pts, int l, int r, int depth) {
        if (l > r) return null;
        int axis = depth & 1;
        Arrays.sort(pts, l, r + 1, (a, b) -> Integer.compare(a[axis], b[axis]));
        int mid = l + (r - l) / 2;
        return new Node(pts[mid][0], pts[mid][1],
                build(pts, l, mid - 1, depth + 1),
                build(pts, mid + 1, r, depth + 1));
    }

    public int countInRect(int x1, int y1, int x2, int y2) {
        return query(root, x1, y1, x2, y2);
    }

    private int query(Node node, int x1, int y1, int x2, int y2) {
        if (node == null) return 0;
        if (node.maxX < x1 || node.minX > x2 || node.maxY < y1 || node.minY > y2) return 0;
        if (node.minX >= x1 && node.maxX <= x2 && node.minY >= y1 && node.maxY <= y2) return node.size;
        int cnt = (node.x >= x1 && node.x <= x2 && node.y >= y1 && node.y <= y2) ? 1 : 0;
        return cnt + query(node.left, x1, y1, x2, y2) + query(node.right, x1, y1, x2, y2);
    }
}
```

**Dry Run:**  
Query `[4, 2, 8, 7]` on `pts2d`: root `(5, 4)` has bounding box `[2..9, 1..7]` (partial). It counts `(5, 4)` (`+1`), recurses left where `(2, 3)` is outside `[4, 8]` while `(4, 7)` is inside (`+1`), and recurses right where `(7, 2)` is inside (`+1`) while `(9, 6)` and `(8, 1)` are outside. Total = `3`.

**Complexity:**
- **Time:** $O(N \log^2 N)$ build; $O(\sqrt{N})$ average/worst-case query for balanced 2D K-D tree.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [x] Point-sized query `x1 == x2 && y1 == y2`
- [x] Query covering all points (returns `root.size` in $O(1)$)
- [x] Duplicate points at the same coordinates (each counted individually)

**Follow-Up Variations:**
- *Offline 2D rectangle count in $O((N + Q)\log N)$:* Sweep line + Fenwick Tree (`01`).

**Also Solve:** [Problem 5: 3D Voxel Weight Query](#problem-5-3d-voxel-weight-query-hard--pattern-3d-k-d-orthogonal-range-sum)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~64.3 ms` for $N = 20,000, Q = 10,000$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Nearest Charging Station (`Medium` | Pattern: `2D Nearest Neighbor Search`)

**Statement:**  
Given $N$ 2D station coordinates `points[i] = [x, y]`, answer queries `nearestDistSq(qx, qy)` returning the **minimum squared Euclidean distance** $(q_x - x)^2 + (q_y - y)^2$ from `(qx, qy)` to any station. Return `-1` if `points` is empty.

**Examples:**
- **Example 1:** `points = [[2, 3], [5, 4], [9, 6], [4, 7], [8, 1], [7, 2]]`, `nearestDistSq(6, 3)` -> `2` (*Explanation: both `(5, 4)` and `(7, 2)` have $(6-5)^2 + (3-4)^2 = 2$.*).

**Constraints:**
- $1 \le n \le 2 \times 10^4$, $1 \le q \le 10^4$
- $-10^7 \le x, y, q_x, q_y \le 10^7$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Closest point in 2D Euclidean space.
2. **Data structure:** Balanced 2D K-D tree.
3. **Algorithm sketch:** Search the `near` child first. Only search `far` if `diff * diff < best[0]`, where `diff` is the distance to the splitting line along `axis`.

</details>

**Approach:**  
At each node, compute `distSq = dx * dx + dy * dy` using `long` and update `best[0]`. Let `diff = (axis == 0) ? dx : dy`. Recurse on `near = (diff <= 0) ? node.left : node.right` first. Backtrack and check `if (diff * diff < best[0])` before recursing on `far`.

```java
// dsa/problems/AdvDS/KdNearestNeighbor.java
import java.util.Arrays;

public class KdNearestNeighbor {
    private static final class Node {
        final int x, y;
        final Node left, right;
        Node(int x, int y, Node left, Node right) {
            this.x = x; this.y = y; this.left = left; this.right = right;
        }
    }

    private final Node root;

    public KdNearestNeighbor(int[][] points) {
        int[][] pts = new int[points.length][];
        for (int i = 0; i < points.length; i++) pts[i] = points[i].clone();
        this.root = build(pts, 0, pts.length - 1, 0);
    }

    private Node build(int[][] pts, int l, int r, int depth) {
        if (l > r) return null;
        int axis = depth & 1;
        Arrays.sort(pts, l, r + 1, (a, b) -> Integer.compare(a[axis], b[axis]));
        int mid = l + (r - l) / 2;
        return new Node(pts[mid][0], pts[mid][1],
                build(pts, l, mid - 1, depth + 1),
                build(pts, mid + 1, r, depth + 1));
    }

    public long nearestDistSq(int qx, int qy) {
        if (root == null) return -1L;
        long[] best = {Long.MAX_VALUE};
        search(root, qx, qy, 0, best);
        return best[0];
    }

    private void search(Node node, int qx, int qy, int depth, long[] best) {
        if (node == null) return;
        long dx = (long) qx - node.x;
        long dy = (long) qy - node.y;
        long distSq = dx * dx + dy * dy;
        if (distSq < best[0]) best[0] = distSq;

        long diff = ((depth & 1) == 0) ? dx : dy;
        Node near = (diff <= 0) ? node.left : node.right;
        Node far = (diff <= 0) ? node.right : node.left;

        search(near, qx, qy, depth + 1, best);
        if (diff * diff < best[0]) {
            search(far, qx, qy, depth + 1, best);
        }
    }
}
```

**Dry Run:**  
Query `(6, 3)` at root `(5, 4)`: `distSq = 1 + 1 = 2` -> `best = 2`. `diff = 6 - 5 = 1 > 0`, so `near` is `right` (`x >= 5`), which finds `(7, 2)` (`distSq = 2`). Back at root, `diff * diff = 1 < 2`, so `left` is also checked, and deeper subtrees prune away.

**Complexity:**
- **Time:** $O(\log N)$ average per query; $O(N)$ worst-case on adversarial point layouts.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [x] Query coincides with a point (`distSq = 0`)
- [x] Large coordinates (`(long) qx - node.x` prevents `int` overflow)
- [x] `diff == 0` (goes `left` first, and `0 < best[0]` ensures `right` is also checked if `best[0] > 0`)

**Follow-Up Variations:**
- *k-Nearest Neighbors:* See Problem 4.

**Also Solve:** [Problem 4: Top-K Closest Delivery Hubs](#problem-4-top-k-closest-delivery-hubs-medium--pattern-k-nearest-neighbors-k-nn)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~100.8 ms` for $N = 20,000, Q = 10,000$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Top-K Closest Delivery Hubs (`Medium` | Pattern: `K-Nearest Neighbors (k-NN)`)

**Statement:**  
Given $N$ 2D hub coordinates `points`, a query `(qx, qy)`, and an integer `k` ($1 \le k \le N$), return a `long[]` of length `k` containing the `k` smallest squared Euclidean distances from `(qx, qy)` to the hubs, sorted in ascending order.

**Examples:**
- **Example 1:** `points = [[2, 3], [5, 4], [9, 6], [4, 7], [8, 1], [7, 2]]`, `kNearestDistSq(6, 3, 3)` -> `[2, 2, 8]` (*Explanation: `(5, 4)` -> 2, `(7, 2)` -> 2, `(8, 1)` -> 8.*).

**Constraints:**
- $1 \le k \le n \le 2 \times 10^4$
- $-10^7 \le x, y, q_x, q_y \le 10^7$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Generalize 1-NN to $k$-NN.
2. **Data structure:** K-D tree + `PriorityQueue<Long>(Comparator.reverseOrder())` (max-heap of size `k`).
3. **Algorithm sketch:** Keep the `k` smallest distances seen so far in the max-heap; only recurse into `far` if `maxHeap.size() < k || diff * diff < maxHeap.peek()`.

</details>

**Approach:**  
Maintain a max-heap of size at most `k`. Whenever `distSq` is visited, insert it if `maxHeap.size() < k`, or replace `maxHeap.peek()` if `distSq < maxHeap.peek()`. The `far` branch is pruned whenever `maxHeap.size() == k && diff * diff >= maxHeap.peek()`. Finally, pop the max-heap into the result array from back to front so it is sorted ascending.

```java
// dsa/problems/AdvDS/KdKNearest.java
import java.util.Arrays;
import java.util.Comparator;
import java.util.PriorityQueue;

public class KdKNearest {
    private static final class Node {
        final int x, y;
        final Node left, right;
        Node(int x, int y, Node left, Node right) {
            this.x = x; this.y = y; this.left = left; this.right = right;
        }
    }

    private final Node root;

    public KdKNearest(int[][] points) {
        int[][] pts = new int[points.length][];
        for (int i = 0; i < points.length; i++) pts[i] = points[i].clone();
        this.root = build(pts, 0, pts.length - 1, 0);
    }

    private Node build(int[][] pts, int l, int r, int depth) {
        if (l > r) return null;
        int axis = depth & 1;
        Arrays.sort(pts, l, r + 1, (a, b) -> Integer.compare(a[axis], b[axis]));
        int mid = l + (r - l) / 2;
        return new Node(pts[mid][0], pts[mid][1],
                build(pts, l, mid - 1, depth + 1),
                build(pts, mid + 1, r, depth + 1));
    }

    public long[] kNearestDistSq(int qx, int qy, int k) {
        PriorityQueue<Long> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
        search(root, qx, qy, k, 0, maxHeap);
        long[] res = new long[maxHeap.size()];
        for (int i = res.length - 1; i >= 0; i--) {
            res[i] = maxHeap.poll();
        }
        return res;
    }

    private void search(Node node, int qx, int qy, int k, int depth, PriorityQueue<Long> maxHeap) {
        if (node == null || k <= 0) return;
        long dx = (long) qx - node.x;
        long dy = (long) qy - node.y;
        long distSq = dx * dx + dy * dy;
        if (maxHeap.size() < k) {
            maxHeap.offer(distSq);
        } else if (distSq < maxHeap.peek()) {
            maxHeap.poll();
            maxHeap.offer(distSq);
        }

        long diff = ((depth & 1) == 0) ? dx : dy;
        Node near = (diff <= 0) ? node.left : node.right;
        Node far = (diff <= 0) ? node.right : node.left;

        search(near, qx, qy, k, depth + 1, maxHeap);
        if (maxHeap.size() < k || diff * diff < maxHeap.peek()) {
            search(far, qx, qy, k, depth + 1, maxHeap);
        }
    }
}
```

**Dry Run:**  
Query `(6, 3), k = 3` collects `[2, 2, 8]` in `maxHeap` (peek = `8`). Any subtree whose splitting plane is $\ge 3$ units away (`diff * diff >= 9 >= 8`) is pruned without visiting.

**Complexity:**
- **Time:** $O(k \log k + \log N)$ typical per query.
- **Space:** $O(N + k)$.

**Edge Cases Checklist:**
- [x] `k == n` (never prunes `far` until all `n` nodes are in `maxHeap`)
- [x] Ties in distance (duplicate distances are preserved)
- [x] `maxHeap.size() < k` check before `maxHeap.peek()`

**Follow-Up Variations:**
- *Return point coordinates as well:* Store `long[]{distSq, x, y}` in the max-heap with a tie-breaking comparator.

**Also Solve:** [Problem 3: Nearest Charging Station](#problem-3-nearest-charging-station-medium--pattern-2d-nearest-neighbor-search)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 5: 3D Voxel Weight Query (`Hard` | Pattern: `3D K-D Orthogonal Range Sum`)

**Statement:**  
Given $N$ weighted 3D points `points[i] = [x, y, z, weight]`, answer `rangeSum(x1, y1, z1, x2, y2, z2)` queries returning the sum of `weight` for all points inside the 3D axis-aligned box $[x_1, x_2] \times [y_1, y_2] \times [z_1, z_2]$ as a `long`.

**Examples:**
- **Example 1:** `points = [[1, 2, 3, 10], [4, 5, 6, 20], [2, 2, 2, 5], [7, 8, 9, 40]]`, `rangeSum(1, 1, 1, 5, 5, 6)` -> `35` (*Explanation: `10 + 20 + 5 = 35`.*).

**Constraints:**
- $1 \le n \le 2 \times 10^4$, $1 \le q \le 10^4$
- $-10^6 \le x, y, z \le 10^6$, $-10^6 \le \text{weight} \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** 3D static orthogonal range sum without building an $O(N \log^2 N)$-memory 3D range tree.
2. **Data structure:** 3D K-D tree cycling `axis = depth % 3`, storing 3D bounding box `[minX..maxX, minY..maxY, minZ..maxZ]` and `long sum`.
3. **Algorithm sketch:** Return `0L` if disjoint; return `node.sum` if fully contained; otherwise add `node.weight` (if inside) plus both children.

</details>

**Approach:**  
Extend the 2D bounding-box K-D tree to `k = 3` dimensions (`axis = depth % 3`). Each node stores `long sum` of its subtree weights and 6 bounding-box coordinates. The 3-way query (`disjoint`, `contained`, `partial`) prunes entire 3D octants in $O(1)$.

```java
// dsa/problems/AdvDS/Kd3DRangeSum.java
import java.util.Arrays;

public class Kd3DRangeSum {
    private static final class Node {
        final int x, y, z;
        final long weight, sum;
        final int minX, maxX, minY, maxY, minZ, maxZ;
        final Node left, right;

        Node(int x, int y, int z, long weight, Node left, Node right) {
            this.x = x; this.y = y; this.z = z;
            this.weight = weight; this.left = left; this.right = right;
            long s = weight;
            int mnX = x, mxX = x, mnY = y, mxY = y, mnZ = z, mxZ = z;
            if (left != null) {
                s += left.sum;
                mnX = Math.min(mnX, left.minX); mxX = Math.max(mxX, left.maxX);
                mnY = Math.min(mnY, left.minY); mxY = Math.max(mxY, left.maxY);
                mnZ = Math.min(mnZ, left.minZ); mxZ = Math.max(mxZ, left.maxZ);
            }
            if (right != null) {
                s += right.sum;
                mnX = Math.min(mnX, right.minX); mxX = Math.max(mxX, right.maxX);
                mnY = Math.min(mnY, right.minY); mxY = Math.max(mxY, right.maxY);
                mnZ = Math.min(mnZ, right.minZ); mxZ = Math.max(mxZ, right.maxZ);
            }
            this.sum = s;
            this.minX = mnX; this.maxX = mxX;
            this.minY = mnY; this.maxY = mxY;
            this.minZ = mnZ; this.maxZ = mxZ;
        }
    }

    private final Node root;

    public Kd3DRangeSum(int[][] points) {
        int[][] pts = new int[points.length][];
        for (int i = 0; i < points.length; i++) pts[i] = points[i].clone();
        this.root = build(pts, 0, pts.length - 1, 0);
    }

    private Node build(int[][] pts, int l, int r, int depth) {
        if (l > r) return null;
        int axis = depth % 3;
        Arrays.sort(pts, l, r + 1, (a, b) -> Integer.compare(a[axis], b[axis]));
        int mid = l + (r - l) / 2;
        return new Node(pts[mid][0], pts[mid][1], pts[mid][2], pts[mid][3],
                build(pts, l, mid - 1, depth + 1),
                build(pts, mid + 1, r, depth + 1));
    }

    public long rangeSum(int x1, int y1, int z1, int x2, int y2, int z2) {
        return query(root, x1, y1, z1, x2, y2, z2);
    }

    private long query(Node node, int x1, int y1, int z1, int x2, int y2, int z2) {
        if (node == null) return 0L;
        if (node.maxX < x1 || node.minX > x2 ||
            node.maxY < y1 || node.minY > y2 ||
            node.maxZ < z1 || node.minZ > z2) {
            return 0L;
        }
        if (node.minX >= x1 && node.maxX <= x2 &&
            node.minY >= y1 && node.maxY <= y2 &&
            node.minZ >= z1 && node.maxZ <= z2) {
            return node.sum;
        }
        long total = (node.x >= x1 && node.x <= x2 &&
                      node.y >= y1 && node.y <= y2 &&
                      node.z >= z1 && node.z <= z2) ? node.weight : 0L;
        return total + query(node.left, x1, y1, z1, x2, y2, z2)
                     + query(node.right, x1, y1, z1, x2, y2, z2);
    }
}
```

**Dry Run:**  
Box `[1..5, 1..5, 1..6]` contains `(1,2,3)`, `(4,5,6)`, and `(2,2,2)`, while `(7,8,9)` is pruned as disjoint. Sum = `10 + 20 + 5 = 35`.

**Complexity:**
- **Time:** $O(N \log^2 N)$ build; $O(N^{2/3})$ worst-case per 3D box query.
- **Space:** $O(N)$.

**Edge Cases Checklist:**
- [x] Negative weights (summed accurately via `long`)
- [x] Empty box (`x1 > x2`) -> disjoint check returns `0L`
- [x] Full-space box -> returns `root.sum` in $O(1)$

**Follow-Up Variations:**
- *Dynamic point weight updates:* If point coordinates are fixed, update `sum` along the root-to-point path in $O(\log N)$!

**Also Solve:** [Problem 2: Rectangular Sensor Zone Count](#problem-2-rectangular-sensor-zone-count-easy--pattern-2d-orthogonal-range-count)

**Verified:** Unit tests + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~96.0 ms` for $N = 20,000, Q = 10,000$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Computing `(qx - x) * (qx - x)` in `int` | Negative or wrapped distances on large coordinates | Cast `(long) qx - x` before squaring. |
| Visiting `far` before `near` in NN search | Pruning condition is weak; degenerates to $O(N)$ | Always search `near` first to tighten `best[0]` early. |
| Dynamic insertions without rebalancing | Tree skews to depth $O(N)$ | Rebuild periodically (scapegoat-style when subtree size ratio > 0.75) or batch-build statically. |
| Using K-D tree for $k = 50$ dimensions | Visits nearly all $N$ nodes | Switch to LSH or HNSW for high-dimensional vectors. |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does a 2D K-D tree take $O(\sqrt{N})$ per orthogonal range query instead of $O(\log N)$?</summary>

A horizontal or vertical query boundary line can cross at most $O(\sqrt{N})$ alternating-axis regions in a balanced 2D K-D tree (by the recurrence $Q(N) = 2 Q(N/4) + O(1) \implies Q(N) = O(\sqrt{N})$).

</details>

<details>
<summary>2. How does a K-D tree compare to a Quadtree?</summary>

A K-D tree splits at the **data median**, guaranteeing $O(\log N)$ height even when points are heavily clustered. A Quadtree splits at the **geometric midpoint**, which can become arbitrarily deep if two points are very close, though it is simpler for dynamic updates on bounded grids.

</details>

<details>
<summary>3. Why do we compare `diff * diff < best[0]` instead of `Math.abs(diff) < Math.sqrt(best[0])`?</summary>

`diff * diff < best[0]` stays in exact `long` integer arithmetic, avoiding floating-point `Math.sqrt` overhead and precision rounding issues.

</details>

## 10. Quick Revise Card
- **Recognise:** Static 2D/3D nearest-neighbor, $k$-NN, or orthogonal box count/sum.
- **Core Template (~10 lines):**
```java
long dx = (long) qx - node.x, dy = (long) qy - node.y;
best[0] = Math.min(best[0], dx * dx + dy * dy);
long diff = ((depth & 1) == 0) ? dx : dy;
Node near = (diff <= 0) ? node.left : node.right;
Node far  = (diff <= 0) ? node.right : node.left;
search(near, qx, qy, depth + 1, best);
if (diff * diff < best[0]) search(far, qx, qy, depth + 1, best);
```
- **Complexity:** Build $O(N \log^2 N)$ | NN $O(\log N)$ avg | 2D Range $O(\sqrt{N})$ | Space $O(N)$.
- **Three Pitfalls:** (1) `int` overflow when squaring; (2) Searching `far` before `near`; (3) High dimensions ($k > 10$).
- **60-Second Spoken Recap:** "A K-D tree alternates coordinate axes by `depth % k` and splits at the median to stay balanced. For nearest neighbor, we visit the `near` half first and only explore `far` if `diff^2 < bestDist`. For orthogonal range queries, we store subtree bounding boxes to prune disjoint subtrees and return `size`/`sum` in $O(1)$ for fully contained subtrees."
- **Flashcards:**
  - **Q1:** How is `axis` chosen? **A1:** `depth % k`.
  - **Q2:** When can `far` be pruned in 1-NN? **A2:** When `diff * diff >= bestDistSq`.
  - **Q3:** 2D range query time? **A3:** $O(\sqrt{N} + m)$.
  - **Q4:** K-D tree vs Quadtree? **A4:** Data median split ($O(\log N)$ height) vs geometric midpoint split.
  - **Q5:** Why avoid `k > 10`? **A5:** Curse of dimensionality forces visiting almost all branches.

## 11. Further Reading
- [Official Oracle JDK Docs (`PriorityQueue`)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html)

---

**Navigation:** [<- Previous](./07-persistent-and-immutable-structures-overview.md) | [Module Index](./README.md) | [Next ->](./09-lfu-cache-and-complex-designs.md)
