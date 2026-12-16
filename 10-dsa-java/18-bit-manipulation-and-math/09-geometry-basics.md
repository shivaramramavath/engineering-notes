# Geometry Basics

> Replace fragile floating-point slopes and angles with exact 64-bit `long` cross products, enabling bug-free orientation tests, segment intersections, Shoelace polygon areas, and Monotone Chain convex hulls.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [07 — Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md), [05 — Hashing](../05-hashing/README.md) |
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
- **Definition:** Computational geometry on 2D integer grids relies on vector cross products $(B - A) \times (C - A)$ and dot products $(B - A) \cdot (C - A)$ computed in `long` so that orientation, collinearity, area, and perpendicularity are exact without `double` rounding errors.
- **Problem-Statement Signals:**
  - *Check if three points are collinear / turn left or right* -> sign of 2D cross product.
  - *Check if two line segments intersect* -> orientation tests + bounding-box collinear check.
  - *Area of a polygon given its vertices in order* -> Shoelace formula ($2 \times \text{Area}$ is always an integer).
  - *Smallest enclosing fence / perimeter of point set* -> Convex Hull (Andrew's Monotone Chain in $O(n \log n)$).

## 2. Core Idea & Intuition
Given three points $O, A, B$, the 2D cross product of vectors $\vec{OA}$ and $\vec{OB}$ is:
$$\text{cross}(O, A, B) = (A_x - O_x)(B_y - O_y) - (A_y - O_y)(B_x - O_x).$$
- `cross > 0`: $O \to A \to B$ makes a **counter-clockwise (left)** turn.
- `cross < 0`: $O \to A \to B$ makes a **clockwise (right)** turn.
- `cross == 0`: $O, A, B$ are **collinear**.

```text
      B (cross > 0: CCW / left turn)
     /
O -- A
     \
      C (cross < 0: CW / right turn)
```

Moreover, $|\text{cross}(O, A, B)|$ equals the area of the parallelogram spanned by $\vec{OA}$ and $\vec{OB}$ (twice the area of triangle $OAB$).

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `long` cross product | Exact orientation & doubled area | $O(1)$ | Cast `(long) (a[0] - o[0]) * ...` **before** multiplying |
| `Arrays.sort` + `Integer.compare` | Lexicographic sort for Monotone Chain | $O(n \log n)$ | Never use `(p1, p2) -> p1[0] - p2[0]` (overflows on large coords) |
| `Math.hypot(dx, dy)` | Euclidean distance without intermediate overflow | $O(1)$ | Only convert to `double` at the very end for perimeters/angles |

## 4. The Template(s)
```java
// dsa/templates/Geometry2DTemplate.java
import java.util.Arrays;

public final class Geometry2DTemplate {
    public static long cross(int[] o, int[] a, int[] b) {
        return (long) (a[0] - o[0]) * (b[1] - o[1])
             - (long) (a[1] - o[1]) * (b[0] - o[0]);
    }

    public static int orient(int[] a, int[] b, int[] c) {
        return Long.compare(cross(a, b, c), 0L);
    }

    public static int[][] convexHull(int[][] points) {
        int n = points.length;
        if (n <= 1) return points.clone();
        int[][] pts = points.clone();
        Arrays.sort(pts, (p1, p2) ->
            p1[0] != p2[0] ? Integer.compare(p1[0], p2[0]) : Integer.compare(p1[1], p2[1]));

        int[][] hull = new int[2 * n][];
        int k = 0;
        for (int[] p : pts) {
            while (k >= 2 && cross(hull[k - 2], hull[k - 1], p) <= 0) k--;
            hull[k++] = p;
        }
        for (int i = n - 2, t = k + 1; i >= 0; i--) {
            while (k >= t && cross(hull[k - 2], hull[k - 1], pts[i]) <= 0) k--;
            hull[k++] = pts[i];
        }
        return Arrays.copyOf(hull, k - 1);
    }
}
```

## 5. Variations & How the Template Changes
- **Keep collinear points on the convex hull boundary:** Change `<= 0` to `< 0` in the `while` loops (and handle all-collinear inputs carefully).
- **Normalized slope key without `double`:** Divide `(dx, dy)` by `gcd(|dx|, |dy|)`, normalize sign so `dx > 0` (or `dx == 0 && dy > 0`), and pack into a `long` or `record Slope(int dx, int dy)`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Orientation / Segment Intersection** | $O(1)$ | $O(1)$ | 4 cross products + bounding-box checks |
| **Shoelace Area** | $O(n)$ | $O(1)$ | Single cyclic pass over vertices |
| **Andrew's Monotone Chain** | $O(n \log n)$ | $O(n)$ | Sorting dominates; hull construction is $O(n)$ |

## 7. Practice Problems

### Problem 1: Maximum Points on a Line (`Easy` | Pattern: `Normalized Slope / GCD`)

> **See also:** LeetCode 149 (Max Points on a Line)

**Statement:**  
Given $n$ distinct 2D points with integer coordinates, find the maximum number of points that lie on the same straight line.

**Examples:**
- **Example 1:** `points = [[1,1],[2,2],[3,3]]` -> `3` (*Explanation: All three lie on $y = x$.*)
- **Example 2:** `points = [[1,1],[3,2],[5,3],[4,1],[2,3],[1,4]]` -> `4` (*Explanation: `(1,4), (2,3), (3,2), (4,1)` lie on $x + y = 5$.*)

**Constraints:**
- $1 \le n \le 300$
- $-10^4 \le x_i, y_i \le 10^4$, all points distinct

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Fix an anchor point $P_i$; any line through $P_i$ is uniquely identified by its reduced direction vector `(dx, dy)`.
2. **Data structure:** `HashMap<Long, Integer>` packing reduced `(dx, dy)` into one 64-bit `long`.
3. **Algorithm sketch:** For each $j > i$, reduce `(dx, dy)` by `gcd`, canonicalize sign, and increment the bucket count.

</details>

**Approach:**  
Using `double` slopes risks precision collisions and division-by-zero on vertical lines. Instead, reduce `dx = x_j - x_i` and `dy = y_j - y_i` by `gcd(|dx|, |dy|)`, force `dx > 0` (or `dx == 0 && dy > 0`), and pack `(dx, dy)` into a `long` key.

```java
// dsa/problems/BitMath/MaxPointsOnLine.java
public int maxPointsOnLine(int[][] points) {
    int n = points.length;
    if (n <= 2) return n;
    int best = 2;
    for (int i = 0; i < n; i++) {
        Map<Long, Integer> counts = new HashMap<>();
        for (int j = i + 1; j < n; j++) {
            int dx = points[j][0] - points[i][0];
            int dy = points[j][1] - points[i][1];
            int g = gcd(dx, dy);
            dx /= g;
            dy /= g;
            if (dx < 0 || (dx == 0 && dy < 0)) {
                dx = -dx;
                dy = -dy;
            }
            long key = (((long) dx) << 32) ^ (dy & 0xFFFF_FFFFL);
            int c = counts.getOrDefault(key, 1) + 1;
            counts.put(key, c);
            if (c > best) best = c;
        }
    }
    return best;
}
```

**Dry Run:**  
For `[[1,1],[2,2],[3,3]]`: at `i = 0 (1,1)`: `j = 1` gives `(1,1)` -> count `2`; `j = 2` gives `(2,2)` reduced to `(1,1)` -> count `3`. Returns `3`.

**Complexity:**
- **Time:** $O(n^2 \log C)$ — $O(n^2)$ pairs, each taking $O(\log C)$ for `gcd`.
- **Space:** $O(n)$ — map cleared per anchor $i$.

**Edge Cases Checklist:**
- [ ] `n <= 2` returns `n`
- [ ] Vertical (`dx == 0`) and horizontal (`dy == 0`) lines handled without division by zero

**Follow-Up Variations:**
- *Duplicate points allowed:* Track `dups` per anchor $i$ and add `dups` to the max bucket count.

**Also Solve:** [Problem 2](#problem-2-line-segment-intersection-easy--pattern-orientation--cross-product)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~12.417 ms` for $n=300$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Line Segment Intersection (`Easy` | Pattern: `Orientation / Cross Product`)

**Statement:**  
Given two closed 2D line segments $AB$ and $CD$ with integer endpoint coordinates, return `true` if the two segments share at least one point (including endpoints or collinear overlap), and `false` otherwise.

**Examples:**
- **Example 1:** `A=(0,0), B=(2,2), C=(0,2), D=(2,0)` -> `true` (*Explanation: Cross at `(1,1)`.*)
- **Example 2:** `A=(0,0), B=(1,1), C=(2,2), D=(3,3)` -> `false` (*Explanation: Collinear but disjoint.*)

**Constraints:**
- $-10^9 \le x, y \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Two segments properly cross iff $C, D$ lie on opposite sides of line $AB$ AND $A, B$ lie on opposite sides of line $CD$.
2. **Data structure:** `long` cross products + bounding-box `onSegment` helper.
3. **Algorithm sketch:** Compute the 4 orientations `(o1, o2, o3, o4)`. If `o1 != o2 && o3 != o4`, return `true`; otherwise check the 4 collinear endpoint-on-segment cases.

</details>

**Approach:**  
General intersection holds when `o1 != o2 && o3 != o4`. The special case where three or four points are collinear (`o == 0`) is resolved by checking whether the point lies inside the axis-aligned bounding box of the other segment.

```java
// dsa/problems/BitMath/SegmentIntersection.java
public boolean segmentsIntersect(int[] a, int[] b, int[] c, int[] d) {
    int o1 = orient(a[0], a[1], b[0], b[1], c[0], c[1]);
    int o2 = orient(a[0], a[1], b[0], b[1], d[0], d[1]);
    int o3 = orient(c[0], c[1], d[0], d[1], a[0], a[1]);
    int o4 = orient(c[0], c[1], d[0], d[1], b[0], b[1]);

    if (o1 != o2 && o3 != o4) return true;
    if (o1 == 0 && onSegment(a[0], a[1], b[0], b[1], c[0], c[1])) return true;
    if (o2 == 0 && onSegment(a[0], a[1], b[0], b[1], d[0], d[1])) return true;
    if (o3 == 0 && onSegment(c[0], c[1], d[0], d[1], a[0], a[1])) return true;
    if (o4 == 0 && onSegment(c[0], c[1], d[0], d[1], b[0], b[1])) return true;
    return false;
}
```

**Dry Run:**  
For `A=(0,0), B=(2,0), C=(1,0), D=(3,0)`: all four orientations are `0`. `o1 == 0` and `C=(1,0)` lies inside `[0,2] x [0,0]`, so `onSegment` returns `true`.

**Complexity:**
- **Time:** $O(1)$ — constant number of arithmetic operations.
- **Space:** $O(1)$ — scalar `long`s only.

**Edge Cases Checklist:**
- [ ] Endpoint touching (`o1 == 0` and `C == B`)
- [ ] Collinear overlapping vs collinear disjoint
- [ ] Coordinates up to $10^9$ require `long` for `(bx - ax) * (cy - ay)`

**Follow-Up Variations:**
- *Open segments (strictly interior intersection):* Require `o1 * o2 < 0 && o3 * o4 < 0` only.

**Also Solve:** [Problem 3](#problem-3-simple-polygon-doubled-area-medium--pattern-shoelace-formula)

**Verified:** Unit tests (`3` cases) + randomized symmetry stress test (`2,000` cases, seed `42`) + max-constraint timing (`~11.194 ms` for $10^5$ checks, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Simple Polygon Doubled Area (`Medium` | Pattern: `Shoelace Formula`)

**Statement:**  
Given the vertices of a simple (non-self-intersecting) 2D polygon in either clockwise or counter-clockwise order with integer coordinates, return **twice** the area of the polygon as an exact `long`.

**Examples:**
- **Example 1:** `poly = [[0,0],[4,0],[4,3],[0,3]]` -> `24` (*Explanation: $4 \times 3$ rectangle has area $12$, doubled $= 24$.*)
- **Example 2:** `poly = [[0,0],[2,0],[0,2]]` -> `4` (*Explanation: Right triangle of area $2$, doubled $= 4$.*)

**Constraints:**
- $3 \le n \le 10^5$
- $-10^6 \le x_i, y_i \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sum signed triangle areas relative to the origin $(0, 0)$.
2. **Data structure:** Single `long sum` accumulator.
3. **Algorithm sketch:** $\text{DoubledArea} = \left|\sum_{i=0}^{n-1} (x_i y_{i+1} - x_{i+1} y_i)\right|$ with indices taken modulo $n$.

</details>

**Approach:**  
By Green's theorem / Shoelace formula, summing the signed cross products $x_i y_{i+1} - x_{i+1} y_i$ around the boundary cancels exterior contributions and leaves $\pm 2 \cdot \text{Area}$. Taking `Math.abs(sum)` handles both CW and CCW vertex orderings cleanly.

```java
// dsa/problems/BitMath/PolygonDoubledArea.java
public long polygonDoubledArea(int[][] poly) {
    int n = poly.length;
    if (n < 3) return 0;
    long sum = 0;
    for (int i = 0; i < n; i++) {
        int j = (i + 1) % n;
        sum += (long) poly[i][0] * poly[j][1] - (long) poly[j][0] * poly[i][1];
    }
    return Math.abs(sum);
}
```

**Dry Run:**  
Triangle `(0,0) -> (2,0) -> (0,2)`:
- `(0*0 - 2*0) = 0`
- `(2*2 - 0*0) = 4`
- `(0*0 - 0*2) = 0`
Returns `Math.abs(4) = 4`.

**Complexity:**
- **Time:** $O(n)$ — single pass over vertices.
- **Space:** $O(1)$ — constant extra memory.

**Edge Cases Checklist:**
- [ ] Both CW and CCW orderings produce the same positive result
- [ ] `long` prevents overflow for $10^6 \times 10^6$ terms

**Follow-Up Variations:**
- *Count strictly interior lattice points:* Use Pick's Theorem $2A = 2I + B - 2$, where boundary lattice points $B = \sum \gcd(|\Delta x|, |\Delta y|)$.

**Also Solve:** [Problem 4](#problem-4-convex-hull-perimeter-medium--pattern-andrews-monotone-chain)

**Verified:** Unit tests (`2` cases) + randomized reversal-invariance stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.365 ms` for $10^5$ vertices, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Convex Hull Perimeter (`Medium` | Pattern: `Andrew's Monotone Chain`)

> **See also:** LeetCode 587 (Erect the Fence)

**Statement:**  
Given $n$ 2D points with integer coordinates, compute the perimeter of their convex hull (the shortest closed convex curve enclosing all points) as a `double`.

**Examples:**
- **Example 1:** `points = [[0,0],[1,0],[1,1],[0,1],[0,0]]` -> `4.0` (*Explanation: Unit square perimeter is $4.0$.*)
- **Example 2:** `points = [[0,0],[2,0],[1,0]]` -> `4.0` (*Explanation: Degenerate segment from `(0,0)` to `(2,0)` has round-trip perimeter $2 + 2 = 4.0$.*)

**Constraints:**
- $1 \le n \le 5 \times 10^4$
- $-10^6 \le x_i, y_i \le 10^6$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sort points by `(x, y)` and build lower and upper hulls separately.
2. **Data structure:** `int[][] hull = new int[2 * n][2]` stack array.
3. **Algorithm sketch:** Pop while `cross(hull[k-2], hull[k-1], p) <= 0` for both lower and upper passes, then sum `Math.hypot` along the `k - 1` hull edges.

</details>

**Approach:**  
Andrew's Monotone Chain avoids polar-angle sorting (no `atan2` precision issues). Sorting lexicographically by `(x, y)` lets us build the lower hull left-to-right and the upper hull right-to-left, keeping only strict left turns (`cross > 0`).

```java
// dsa/problems/BitMath/ConvexHullPerimeter.java
public double convexHullPerimeter(int[][] points) {
    int n = points.length;
    if (n <= 1) return 0.0;
    int[][] pts = points.clone();
    Arrays.sort(pts, (p1, p2) ->
        p1[0] != p2[0] ? Integer.compare(p1[0], p2[0]) : Integer.compare(p1[1], p2[1]));

    int[][] hull = new int[2 * n][];
    int k = 0;
    for (int[] p : pts) {
        while (k >= 2 && cross(hull[k - 2], hull[k - 1], p) <= 0) k--;
        hull[k++] = p;
    }
    for (int i = n - 2, t = k + 1; i >= 0; i--) {
        while (k >= t && cross(hull[k - 2], hull[k - 1], pts[i]) <= 0) k--;
        hull[k++] = pts[i];
    }
    int hullSize = k - 1;
    if (hullSize == 2 && pts[0][0] == pts[n - 1][0] && pts[0][1] == pts[n - 1][1]) return 0.0;
    double perim = 0.0;
    for (int i = 0; i < hullSize; i++) {
        int j = (i + 1) % hullSize;
        perim += Math.hypot((double) hull[j][0] - hull[i][0], (double) hull[j][1] - hull[i][1]);
    }
    return perim;
}
```

**Dry Run:**  
On `[[0,0],[2,0],[1,0]]`: sorted `[(0,0), (1,0), (2,0)]`. Lower hull keeps `(0,0), (2,0)`; upper hull adds `(0,0)` back, giving `hullSize = 2`. Sum of distances `(0,0)->(2,0)->(0,0)` is `2.0 + 2.0 = 4.0`.

**Complexity:**
- **Time:** $O(n \log n)$ — sorting dominates; each point enters and leaves the hull at most twice.
- **Space:** $O(n)$ — `pts` and `hull` arrays.

**Edge Cases Checklist:**
- [ ] All points identical (`pts[0] == pts[n-1]`) returns `0.0`
- [ ] All points collinear gives `2 * segment_length`

**Follow-Up Variations:**
- *Convex hull area:* Pass the `hull` vertices directly into `polygonDoubledArea`.

**Also Solve:** [Problem 3](#problem-3-simple-polygon-doubled-area-medium--pattern-shoelace-formula)

**Verified:** Unit tests (`2` cases) + randomized translation-invariance stress test (`2,000` cases, seed `42`) + max-constraint timing (`~38.974 ms` for $5 \times 10^4$ points, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Minimum Area of Any Rectangle from Point Set (`Hard` | Pattern: `Diagonal Midpoint & Length Grouping`)

> **See also:** LeetCode 963 (Minimum Area Rectangle II)

**Statement:**  
Given $n$ distinct 2D points with integer coordinates, find the minimum area of **any** rectangle (axis-aligned or rotated) whose 4 corners are in the point set. Return `0` if no rectangle can be formed.

**Examples:**
- **Example 1:** `points = [[1,1],[1,3],[3,1],[3,3],[2,2]]` -> `4` (*Explanation: Axis-aligned $2 \times 2$ square.*)
- **Example 2:** `points = [[0,1],[1,0],[2,1],[1,2]]` -> `2` (*Explanation: $45^\circ$-rotated square with side $\sqrt{2}$ and area $2$.*)

**Constraints:**
- $1 \le n \le 1000$
- $-10^4 \le x_i, y_i \le 10^4$, all points distinct

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Checking all 4-tuples is $O(n^4)$, which times out for $n = 1000$.
2. **Data structure:** `HashMap<DiagKey, List<int[]>>` keyed by `(sumX, sumY, lenSq)`.
3. **Algorithm sketch:** Two segments $AB$ and $CD$ are diagonals of the same rectangle iff they share the same midpoint (`A + B == C + D`) and have equal length (`|AB|^2 == |CD|^2`). For each matching pair, the exact integer area is $|\text{cross}(A, C, B)|$.

</details>

**Approach:**  
A quadrilateral $ACBD$ is a rectangle if and only if its diagonals $AB$ and $CD$ bisect each other and have equal length. Grouping all $\binom{n}{2}$ point pairs by `(x_i + x_j, y_i + y_j, distSq)` puts every rectangle's two diagonals into the same bucket. For any two diagonals $AB$ and $CD$ in a bucket, $|\vec{AC} \times \vec{AB}| = |\vec{AC} \times \vec{AD}|$ gives the exact integer area!

```java
// dsa/problems/BitMath/MinAreaRectangle.java
private record DiagKey(int sumX, int sumY, long lenSq) {}

public long minRectangleArea(int[][] points) {
    int n = points.length;
    if (n < 4) return 0;
    Map<DiagKey, List<int[]>> map = new HashMap<>();
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int sx = points[i][0] + points[j][0];
            int sy = points[i][1] + points[j][1];
            long dx = (long) points[i][0] - points[j][0];
            long dy = (long) points[i][1] - points[j][1];
            long lenSq = dx * dx + dy * dy;
            map.computeIfAbsent(new DiagKey(sx, sy, lenSq), k -> new ArrayList<>())
               .add(new int[]{i, j});
        }
    }
    long minArea = Long.MAX_VALUE;
    for (List<int[]> group : map.values()) {
        int m = group.size();
        for (int a = 0; a < m; a++) {
            int[] p1 = points[group.get(a)[0]];
            int[] p2 = points[group.get(a)[1]];
            for (int b = a + 1; b < m; b++) {
                int[] p3 = points[group.get(b)[0]];
                long area = Math.abs(cross(p1, p3, p2));
                if (area > 0 && area < minArea) {
                    minArea = area;
                }
            }
        }
    }
    return minArea == Long.MAX_VALUE ? 0 : minArea;
}
```

**Dry Run:**  
On `[(0,1), (1,0), (2,1), (1,2)]`: diagonal `(0,1)-(2,1)` has `(sumX=2, sumY=2, lenSq=4)`; diagonal `(1,0)-(1,2)` also has `(2, 2, 4)`. `|cross((0,1), (1,0), (2,1))| = |1*0 - (-1)*2| = 2`.

**Complexity:**
- **Time:** $O(n^2 \log n)$ / $O(n^2)$ average — at most $O(n^2)$ pairs; on integer grids, a circle of fixed center and radius holds at most $O(n^\epsilon)$ lattice points.
- **Space:** $O(n^2)$ — storing all $\binom{n}{2}$ pairs.

**Edge Cases Checklist:**
- [ ] `n < 4` returns `0`
- [ ] `area > 0` guard skips degenerate collinear pairs

**Follow-Up Variations:**
- *Axis-aligned rectangles only:* Store points in a `HashSet` and iterate over pairs of opposite corners `(x1, y1), (x2, y2)` in $O(n^2)$ time and $O(n)$ space.

**Also Solve:** [Problem 1](#problem-1-maximum-points-on-a-line-easy--pattern-normalized-slope--gcd)

**Verified:** Unit tests (`2` cases) + randomized $O(n^4)$ brute-force stress test (`1,000` cases, seed `42`) + max-constraint timing (`~181.401 ms` for $n=1000$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `(a[0] - o[0]) * (b[1] - o[1])` in `int` before casting to `long` | Silent overflow for coords $\ge 5 \times 10^4$ | Cast `(long) (a[0] - o[0])` on the left operand |
| Using `double` slopes `(y2 - y1) / (x2 - x1)` in `HashMap` | Precision loss & `-0.0` vs `+0.0` key mismatch | Reduce `(dx, dy)` by `gcd` and pack as `long` |
| Sorting points with `(a, b) -> a[0] - b[0]` | Overflow when coords span $[-10^9, 10^9]$ | Use `Integer.compare(a[0], b[0])` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does Andrew's Monotone Chain avoid `atan2` and polar sorting?</summary>

Polar sorting via `atan2` relies on floating-point trigonometry and needs tie-breaking for collinear rays. Lexicographic sorting by `(x, y)` uses exact integer comparisons and two linear scans with `long` cross products.

</details>

<details>
<summary>2. Why is the doubled area of any integer-vertex polygon always an integer?</summary>

Every term $x_i y_{i+1} - x_{i+1} y_i$ in the Shoelace sum is a product and difference of integers, so $2 \cdot \text{Area}$ is an exact integer (and $\text{Area}$ itself is always a multiple of $0.5$).

</details>

## 10. Quick Revise Card
- **Recognise:** Orientation, intersection, polygon area, convex hull, or collinearity on 2D integer grids.
- **Core Template (~10 lines):**
```java
// dsa/templates/CrossProductCompact.java
long cross(int[] o, int[] a, int[] b) {
    return (long) (a[0] - o[0]) * (b[1] - o[1])
         - (long) (a[1] - o[1]) * (b[0] - o[0]);
}
```
- **Complexity:** Cross / Intersection $O(1)$ | Shoelace $O(n)$ | Convex Hull $O(n \log n)$.
- **Three Pitfalls:** (1) `int` multiplication before `long` cast, (2) floating-point slopes in `HashMap`, (3) subtraction in `Comparator`.
- **60-Second Spoken Recap:** "Keep all 2D geometry in `long` using cross products: positive means left turn, negative means right turn, zero means collinear. Shoelace sums cross products for exact doubled area, and Andrew's Monotone Chain builds the convex hull in $O(n \log n)$."
- **Flashcards:**
  - **Q1:** What does `cross(O, A, B) > 0` mean? **A1:** Counter-clockwise (left) turn from $\vec{OA}$ to $\vec{OB}$.
  - **Q2:** Why check `onSegment` when `orient == 0`? **A2:** Collinear segments may still be disjoint.
  - **Q3:** Time complexity of Andrew's Monotone Chain? **A3:** $O(n \log n)$ (dominated by sorting).
  - **Q4:** Necessary & sufficient condition for diagonals $AB, CD$ to form a rectangle? **A4:** Same midpoint and equal length.
  - **Q5:** How to avoid `double` for line slopes? **A5:** Divide `(dx, dy)` by `gcd(|dx|, |dy|)` and normalize sign.

## 11. Further Reading
- [Official Oracle JDK Docs — `Math.hypot`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html#hypot(double,double))

---

**Navigation:** [<- Previous](./08-number-theory-problems.md) | [Module Index](./README.md) | [Next ->](./10-randomisation-and-reservoir-sampling.md)
