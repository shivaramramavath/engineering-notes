# Randomisation & Reservoir Sampling

> Sample uniformly from unknown-length streams in $O(k)$ space, shuffle arrays in-place in $O(n)$, pick weighted items in $O(\log n)$, and convert biased generators via rejection sampling.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [07 — Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md), [08 — Binary Search](../08-binary-search/README.md) |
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
- **Definition:** Randomized algorithms use uniform randomness to guarantee unbiased sampling or expected $O(n)$ performance (Las Vegas algorithms like Randomized Quickselect always return the exact answer; Monte Carlo algorithms trade a tiny failure probability for speed).
- **Problem-Statement Signals:**
  - *Generate all $n!$ permutations with equal probability* -> Fisher-Yates shuffle.
  - *Sample $k$ items uniformly from a stream whose length $N$ is unknown* -> Reservoir Sampling.
  - *Pick index $i$ with probability proportional to $w[i]$* -> Prefix-sum array + Binary Search.
  - *Simulate `randM()` using only `randN()`* -> Rejection Sampling (base-$N$ expansion).

## 2. Core Idea & Intuition
In **Reservoir Sampling** ($k$ items from a stream), keep the first $k$ items in `res[0..k-1]`. When item `i` ($i \ge k$, 0-indexed) arrives, pick `j = rng.nextInt(i + 1)`; if `j < k`, replace `res[j] = stream[i]`.

Why is every item equally likely to survive? By induction: at step `i`, item `i` enters with probability $\frac{k}{i + 1}$. Any earlier survivor stays with probability:
$$\frac{k}{i} \cdot \left(1 - \frac{k}{i + 1} \cdot \frac{1}{k}\right) = \frac{k}{i} \cdot \frac{i}{i + 1} = \frac{k}{i + 1}.$$

```text
Stream: [x0, x1, x2, x3, x4, ...]   k = 2
  i=0,1: res = [x0, x1]              (each has prob 1)
  i=2:   j in [0..2]; if j < 2 replace res[j] = x2   (each has prob 2/3)
  i=3:   j in [0..3]; if j < 2 replace res[j] = x3   (each has prob 2/4)
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `java.util.Random` | Seedable PRNG for reproducible tests | $O(1)$ per call | `rng.nextInt(bound)` is `[0, bound - 1]`; `rng.nextLong(bound)` requires **Java 17+** |
| `ThreadLocalRandom.current()` | Contention-free PRNG in concurrent code | $O(1)$ per call | Cannot be seeded; use `new Random(seed)` for deterministic tests |
| `Arrays.binarySearch` / custom loop | Weighted prefix-sum lookup | $O(\log n)$ | Use `lo + (hi - lo) / 2` to avoid `(lo + hi) / 2` overflow |

## 4. The Template(s)
```java
// dsa/templates/RandomSamplingTemplate.java
import java.util.Random;

public final class RandomSamplingTemplate {
    public static void fisherYates(int[] arr, Random rng) {
        for (int i = arr.length - 1; i > 0; i--) {
            int j = rng.nextInt(i + 1);
            int tmp = arr[i];
            arr[i] = arr[j];
            arr[j] = tmp;
        }
    }

    public static int[] reservoirSample(int[] stream, int k, Random rng) {
        int[] res = new int[k];
        System.arraycopy(stream, 0, res, 0, k);
        for (int i = k; i < stream.length; i++) {
            int j = rng.nextInt(i + 1);
            if (j < k) {
                res[j] = stream[i];
            }
        }
        return res;
    }
}
```

## 5. Variations & How the Template Changes
- **Weighted Reservoir Sampling (A-Res):** Assign each item a key $u^{1/w_i}$ (or $\ln(u) / w_i$) and maintain a size-$k$ min-heap.
- **Distributed / Parallel Reservoir Sampling:** Sample $k$ items per shard, track shard size $n_s$, then merge with weighted sampling proportional to $n_s$.
- **Rejection Sampling waste minimization:** In `rand7 -> rand10`, instead of discarding `41..49` immediately, you can feed `idx - 40` (uniform in `[1, 9]`) into the next `rand7` roll (`rand9 * 7 + rand7` -> `[1, 63]`).

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Fisher-Yates Shuffle** | $O(n)$ | $O(1)$ auxiliary | $n!$ equally likely outcomes |
| **Reservoir Sampling ($k$)** | $O(N)$ | $O(k)$ | Single pass over unknown-length stream |
| **Weighted Binary Search** | $O(n)$ prep, $O(\log n)$ pick | $O(n)$ | Prefix-sum array |
| **Rejection Sampling** | $O(1)$ expected | $O(1)$ | Worst-case unbounded, geometric decay |

## 7. Practice Problems

### Problem 1: Uniform Array Shuffle (`Easy` | Pattern: `Fisher-Yates Shuffle`)

> **See also:** LeetCode 384 (Shuffle an Array)

**Statement:**  
Design a class initialized with an integer array `nums` supporting two operations:
- `reset()`: restores the array to its original configuration and returns it.
- `shuffle()`: returns a uniformly random permutation of `nums` where all $n!$ permutations are equally likely.

**Examples:**
- **Example 1:** `nums = [1, 2, 3]` -> `shuffle()` returns e.g. `[3, 1, 2]`; `reset()` returns `[1, 2, 3]`.

**Constraints:**
- $1 \le n \le 10^5$
- At most $10^4$ calls to `reset()` and `shuffle()`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Naive `rng.nextInt(n)` at every index produces $n^n$ outcomes, which is NOT divisible by $n!$, causing bias.
2. **Data structure:** `original[]` backup + `work[]` working copy.
3. **Algorithm sketch:** For `i = n - 1` down to `1`, pick `j` uniformly in `[0, i]` and swap `work[i]` with `work[j]`.

</details>

**Approach:**  
Fisher-Yates gives exactly $n \cdot (n - 1) \cdots 1 = n!$ equally likely execution paths, each mapping to a unique permutation. Keeping `original` separate makes `reset()` a fast `System.arraycopy`.

```java
// dsa/problems/BitMath/ArrayShuffler.java
public static class ArrayShuffler {
    private final int[] original;
    private final int[] work;
    private final Random rng;

    public ArrayShuffler(int[] nums, long seed) {
        this.original = nums.clone();
        this.work = nums.clone();
        this.rng = new Random(seed);
    }

    public int[] reset() {
        System.arraycopy(original, 0, work, 0, original.length);
        return work;
    }

    public int[] shuffle() {
        for (int i = work.length - 1; i > 0; i--) {
            int j = rng.nextInt(i + 1);
            int tmp = work[i];
            work[i] = work[j];
            work[j] = tmp;
        }
        return work;
    }
}
```

**Dry Run:**  
On `[0, 1, 2]`: `i = 2`, `j` in `{0,1,2}` (3 choices); `i = 1`, `j` in `{0,1}` (2 choices). $3 \times 2 = 6 = 3!$ equally likely permutations.

**Complexity:**
- **Time:** $O(n)$ per `shuffle()` and `reset()`.
- **Space:** $O(n)$ for `original` and `work`.

**Edge Cases Checklist:**
- [ ] `n = 1` loop does 0 swaps and returns `[nums[0]]`
- [ ] `reset()` restores exact original order after multiple shuffles

**Follow-Up Variations:**
- *Shuffle a linked list:* Convert to array or use merge-sort with random 50/50 split.

**Also Solve:** [Problem 2](#problem-2-stream-reservoir-sampling-of-size-k-medium--pattern-reservoir-sampling)

**Verified:** Uniformity test (`60,000` trials over 6 permutations, seed `42`) + max-constraint timing (`~1.701 ms` for $n=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Stream Reservoir Sampling of Size K (`Medium` | Pattern: `Reservoir Sampling`)

> **See also:** LeetCode 382 (Linked List Random Node)

**Statement:**  
Given a stream of $N \ge k$ integers (whose total length is not known in advance) and an integer $k \ge 1$, select $k$ elements uniformly at random without replacement using $O(k)$ auxiliary space.

**Examples:**
- **Example 1:** `stream = [0..9], k = 3` -> any 3 distinct elements, each appearing with probability $3/10$.

**Constraints:**
- $1 \le k \le N \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** You cannot store the entire stream in memory.
2. **Data structure:** Fixed-size array `int[k]`.
3. **Algorithm sketch:** Fill `res[0..k-1]` with the first $k$ items; for index $i \ge k$, draw `j = rng.nextInt(i + 1)` and if `j < k`, set `res[j] = stream[i]`.

</details>

**Approach:**  
Each element arriving at 0-based index $i \ge k$ replaces a random slot in the $k$-element reservoir with probability $k / (i + 1)$, preserving the invariant that every seen element is in the reservoir with probability $k / (i + 1)$.

```java
// dsa/problems/BitMath/ReservoirSamplingK.java
public int[] reservoirSample(int[] stream, int k, Random rng) {
    int[] res = new int[k];
    for (int i = 0; i < k; i++) {
        res[i] = stream[i];
    }
    for (int i = k; i < stream.length; i++) {
        int j = rng.nextInt(i + 1);
        if (j < k) {
            res[j] = stream[i];
        }
    }
    return res;
}
```

**Dry Run:**  
For `stream = [0..9], k = 3`: first `res = [0, 1, 2]`. At `i = 3`, `j = rng.nextInt(4)`; if `j = 1`, `res` becomes `[0, 3, 2]`.

**Complexity:**
- **Time:** $O(N)$ — single pass over the stream.
- **Space:** $O(k)$ — only the output reservoir.

**Edge Cases Checklist:**
- [ ] `k == N` copies all elements with no replacements
- [ ] `k == 1` reduces to single-item reservoir sampling

**Follow-Up Variations:**
- *Known $N$ and $k \ll N$:* Algorithm L jumps between replaced indices in $O(k (1 + \log(N / k)))$ time.

**Also Solve:** [Problem 1](#problem-1-uniform-array-shuffle-easy--pattern-fisher-yates-shuffle)

**Verified:** Uniformity test (`20,000` trials, seed `42`) + max-constraint timing (`~4.651 ms` for $N=10^5, k=1000$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Weighted Index Picker (`Medium` | Pattern: `Prefix Sums + Binary Search`)

> **See also:** LeetCode 528 (Random Pick with Weight)

**Statement:**  
Given an array `weights` of positive integers, implement `pickIndex()` so that index `i` is returned with probability `weights[i] / sum(weights)`.

**Examples:**
- **Example 1:** `weights = [1, 3, 6]` -> returns `0` (~10%), `1` (~30%), `2` (~60%).

**Constraints:**
- $1 \le \text{weights.length} \le 10^4$, $1 \le \text{weights}[i] \le 10^5$
- At most $10^4$ calls to `pickIndex()`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Map each index $i$ to a contiguous interval of length `weights[i]` on $[1, \text{total}]$.
2. **Data structure:** Prefix-sum array `int[] prefix`.
3. **Algorithm sketch:** Pick `target = rng.nextInt(total) + 1`, then binary search for the smallest `mid` with `prefix[mid] >= target`.

</details>

**Approach:**  
Prefix sums partition $[1, \text{total}]$ into disjoint intervals of lengths $w_0, w_1, \dots, w_{n-1}$. Drawing `target` uniformly in $[1, \text{total}]$ and finding the first `prefix[mid] >= target` hits index `i` with exact probability $w_i / \text{total}$.

```java
// dsa/problems/BitMath/WeightedPicker.java
public static class WeightedPicker {
    private final int[] prefix;
    private final int total;
    private final Random rng;

    public WeightedPicker(int[] weights, long seed) {
        prefix = new int[weights.length];
        int sum = 0;
        for (int i = 0; i < weights.length; i++) {
            sum += weights[i];
            prefix[i] = sum;
        }
        this.total = sum;
        this.rng = new Random(seed);
    }

    public int pickIndex() {
        int target = rng.nextInt(total) + 1;
        int lo = 0, hi = prefix.length - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (prefix[mid] < target) lo = mid + 1;
            else hi = mid;
        }
        return lo;
    }
}
```

**Dry Run:**  
For `weights = [1, 3, 6]`, `prefix = [1, 4, 10]`, `total = 10`. If `target = 4`, `mid = 1` (`prefix[1] = 4 >= 4`), `hi = 1`; `mid = 0` (`prefix[0] = 1 < 4`), `lo = 1`. Returns `1`.

**Complexity:**
- **Time:** $O(n)$ constructor, $O(\log n)$ per `pickIndex()`.
- **Space:** $O(n)$ for `prefix`.

**Edge Cases Checklist:**
- [ ] `n = 1` always returns `0`
- [ ] Midpoint uses `lo + (hi - lo) / 2`

**Follow-Up Variations:**
- *$O(1)$ `pickIndex()` after $O(n)$ setup:* Use **Vose's Alias Method**.

**Also Solve:** [Problem 5](#problem-5-random-point-in-non-overlapping-rectangles-hard--pattern-area-weighted-prefix-sums--binary-search)

**Verified:** Uniformity test (`20,000` trials, seed `42`) + max-constraint timing (`~1.309 ms` for $10^4$ picks, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Uniform `rand10()` from `rand7()` (`Medium` | Pattern: `Rejection Sampling`)

> **See also:** LeetCode 470 (Implement Rand10() Using Rand7())

**Statement:**  
Using only a uniform random integer generator `rand7()` that returns integers in `[1, 7]`, implement `rand10()` returning integers in `[1, 10]` uniformly.

**Examples:**
- **Example 1:** Calling `rand10()` returns `1..10`, each with probability $1/10$.

**Constraints:**
- Only `rand7()` may be called; minimize expected calls to `rand7()`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** $7^1 = 7 < 10$, so one call is not enough; $7^2 = 49 \ge 10$.
2. **Data structure:** None (two scalar rolls).
3. **Algorithm sketch:** Compute `idx = (r1 - 1) * 7 + r2` uniformly in `[1, 49]`. Accept if `idx <= 40` and return `(idx - 1) % 10 + 1`; otherwise reject and retry.

</details>

**Approach:**  
Two independent `rand7()` calls generate $49$ equally likely pairs. Mapping `[1, 40]` modulo `10` gives exactly $4$ outcomes per value `1..10`, while `[41, 49]` is rejected. The acceptance probability per pair is $40 / 49$, so the expected number of `rand7()` calls is $2 \cdot \frac{49}{40} = 2.45$.

```java
// dsa/problems/BitMath/Rand10FromRand7.java
public int rand10(Random rng) {
    while (true) {
        int r1 = rng.nextInt(7) + 1;
        int r2 = rng.nextInt(7) + 1;
        int idx = (r1 - 1) * 7 + r2; // uniform in [1, 49]
        if (idx <= 40) {
            return (idx - 1) % 10 + 1;
        }
    }
}
```

**Dry Run:**  
If `r1 = 3, r2 = 5`, `idx = 2 * 7 + 5 = 19 <= 40`. Returns `(19 - 1) % 10 + 1 = 9`.

**Complexity:**
- **Time:** $O(1)$ expected ($2.45$ calls to `rand7()` on average); $O(\infty)$ worst-case theoretical.
- **Space:** $O(1)$.

**Edge Cases Checklist:**
- [ ] `[41, 49]` must be rejected (mapping `41..49` would bias `1..9`)

**Follow-Up Variations:**
- *Even fewer expected calls ($\approx 2.21$):* Recycle rejected `idx - 40` (uniform in `[1, 9]`) with another `rand7()` to get `[1, 63]`, accepting `<= 60`.

**Also Solve:** [Problem 3](#problem-3-weighted-index-picker-medium--pattern-prefix-sums--binary-search)

**Verified:** Uniformity test (`20,000` trials, seed `42`) + max-constraint timing (`~0.377 ms` for $10^4$ calls, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Random Point in Non-Overlapping Rectangles (`Hard` | Pattern: `Area-Weighted Prefix Sums + Binary Search`)

> **See also:** LeetCode 497 (Random Point in Non-overlapping Rectangles)

**Statement:**  
Given a list of non-overlapping axis-aligned rectangles `rects[i] = [x1, y1, x2, y2]` with integer coordinates, implement `pick()` to return an integer point `(x, y)` inside (or on the boundary of) one of the rectangles such that every integer point covered by the union of rectangles is equally likely.

**Examples:**
- **Example 1:** `rects = [[0,0,0,0], [10,10,11,11]]` -> `(0,0)` is picked with probability $1/5$ (1 point), and each of the 4 points in `[10,10,11,11]` with probability $1/5$.

**Constraints:**
- $1 \le \text{rects.length} \le 100$
- $-10^9 \le x_1 \le x_2 \le 10^9$, $x_2 - x_1 \le 2000$, $y_2 - y_1 \le 2000$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Weight each rectangle by the **number of integer points** it contains: $(x_2 - x_1 + 1) \times (y_2 - y_1 + 1)$, NOT $(x_2 - x_1) \times (y_2 - y_1)$.
2. **Data structure:** `long[] prefix` of point counts.
3. **Algorithm sketch:** Draw `target` in `[0, totalPoints - 1]`, binary search for the rectangle, then map `offset = target - prev` into `(x, y)` via `% width` and `/ width`.

</details>

**Approach:**  
A common bug is weighting by continuous area `(x2 - x1) * (y2 - y1)`, which gives `0` weight to $1 \times k$ line rectangles. Counting integer lattice points `(x2 - x1 + 1) * (y2 - y1 + 1)` and mapping a single 0-indexed `target` via binary search + row-major offset (`offset % width`, `offset / width`) uses only one random draw per `pick()`.

```java
// dsa/problems/BitMath/RectPointPicker.java
public static class RectPointPicker {
    private final int[][] rects;
    private final long[] prefix;
    private final long totalPoints;
    private final Random rng;

    public RectPointPicker(int[][] rects, long seed) {
        this.rects = rects;
        this.prefix = new long[rects.length];
        long sum = 0;
        for (int i = 0; i < rects.length; i++) {
            long w = (long) rects[i][2] - rects[i][0] + 1;
            long h = (long) rects[i][3] - rects[i][1] + 1;
            sum += w * h;
            prefix[i] = sum;
        }
        this.totalPoints = sum;
        this.rng = new Random(seed);
    }

    public int[] pick() {
        long target = rng.nextLong(totalPoints); // Java 17+: [0, totalPoints - 1]
        int lo = 0, hi = prefix.length - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (prefix[mid] <= target) lo = mid + 1;
            else hi = mid;
        }
        int[] r = rects[lo];
        long prev = lo == 0 ? 0 : prefix[lo - 1];
        long offset = target - prev;
        long width = (long) r[2] - r[0] + 1;
        int x = (int) (r[0] + offset % width);
        int y = (int) (r[1] + offset / width);
        return new int[]{x, y};
    }
}
```

**Dry Run:**  
`rects = [[0,0,0,0], [10,10,11,11]]` -> `prefix = [1, 5]`, `totalPoints = 5`. If `target = 3`: binary search lands on `lo = 1`. `prev = 1`, `offset = 2`, `width = 2`. `x = 10 + 2 % 2 = 10`, `y = 10 + 2 / 2 = 11` -> `(10, 11)`.

**Complexity:**
- **Time:** $O(n)$ setup, $O(\log n)$ per `pick()`.
- **Space:** $O(n)$ for `prefix`.

**Edge Cases Checklist:**
- [ ] Degenerate $1 \times 1$ point rectangle (`x1 == x2 && y1 == y2`) gets weight `1`
- [ ] `prefix` uses `long` to avoid overflow

**Follow-Up Variations:**
- *Overlapping rectangles:* Sweep-line / inclusion-exclusion decomposition into disjoint rectangles.

**Also Solve:** [Problem 3](#problem-3-weighted-index-picker-medium--pattern-prefix-sums--binary-search)

**Verified:** Uniformity test (`20,000` trials, seed `42`) + max-constraint timing (`~0.989 ms` for $10^4$ picks, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Picking `rng.nextInt(n)` at every step of shuffle | $n^n$ outcomes $\neq n!$ (biased permutations) | Use `rng.nextInt(i + 1)` in Fisher-Yates |
| Weighting rectangles by `(x2 - x1) * (y2 - y1)` | Point/line rectangles get `0` weight | Add `+ 1` to both width and height |
| Using `rng.nextInt(total)` without `+ 1` when `prefix` is 1-indexed | Index `0` gets `w[0] + 1` probability | Match `0`-indexed vs `1`-indexed bounds (`<` vs `<=`) |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does naive `swap(i, rng.nextInt(n))` for `i = 0..n-1` fail to be uniform?</summary>

It generates $n^n$ equally likely execution paths. Since $n!$ does not divide $n^n$ for $n \ge 3$ (e.g. $3^3 = 27$ is not divisible by $3! = 6$), some permutations must occur more often than others.

</details>

<details>
<summary>2. How do you test a randomized algorithm in unit tests without flakiness?</summary>

Pass an explicit `new Random(seed)` so test runs are 100% deterministic, and assert both structural invariants and empirical frequencies over $10{,}000+$ trials within a $4\sigma$–$5\sigma$ statistical tolerance.

</details>

## 10. Quick Revise Card
- **Recognise:** Uniform shuffle, unknown-length stream sampling, weighted pick, or `randM` from `randN`.
- **Core Template (~10 lines):**
```java
// dsa/templates/ReservoirCompact.java
int[] res = Arrays.copyOf(stream, k);
for (int i = k; i < stream.length; i++) {
    int j = rng.nextInt(i + 1);
    if (j < k) res[j] = stream[i];
}
```
- **Complexity:** Shuffle $O(n)$ | Reservoir $O(N)$ time / $O(k)$ space | Weighted Pick $O(\log n)$.
- **Three Pitfalls:** (1) `nextInt(n)` instead of `nextInt(i + 1)` in shuffle, (2) forgetting `+ 1` on integer rectangle dimensions, (3) off-by-one `<` vs `<=` in binary search.
- **60-Second Spoken Recap:** "Fisher-Yates swaps `i` with `[0..i]` for $n!$ uniform paths. Reservoir sampling keeps the first $k$ items and replaces a random slot with probability $k/(i+1)$. Weighted pick maps cumulative weights to intervals and binary searches."
- **Flashcards:**
  - **Q1:** Probability that item `i` (0-indexed) enters a size-$k$ reservoir? **A1:** $k / (i + 1)$.
  - **Q2:** Expected `rand7()` calls for `rand10()` via `[1, 40]` rejection? **A2:** $2 \times 49 / 40 = 2.45$.
  - **Q3:** Data structure for $O(\log n)$ weighted random pick? **A3:** Prefix sums + binary search.
  - **Q4:** Difference between Las Vegas and Monte Carlo algorithms? **A4:** Las Vegas is always exact (random runtime); Monte Carlo is fast with small error probability.
  - **Q5:** Number of integer points in `[x1, y1, x2, y2]`? **A5:** `(x2 - x1 + 1) * (y2 - y1 + 1)`.

## 11. Further Reading
- [Official Oracle JDK Docs — `java.util.Random`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Random.html)

---

**Navigation:** [<- Previous](./09-geometry-basics.md) | [Module Index](./README.md) | [Next ->](./11-game-theory-basics.md)
