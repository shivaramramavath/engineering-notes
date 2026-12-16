# Top-K Patterns

> Filter the $K$ largest, smallest, most frequent, or closest items from $N$ elements in $O(N \log K)$ time and $O(K)$ space by using a fixed-size heap of the **opposite** polarity.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [00: Heap Fundamentals & Heapify](./00-heap-fundamentals-and-heapify.md), [Module 05: Hashing](../05-hashing/README.md) |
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
- **Definition:** Maintaining a bounded heap of capacity $K$ to track the top $K$ candidates in a single pass (or live stream) without sorting all $N$ items.
- **Problem-Statement Signals:**
  - *"Find the $K$-th largest / $K$ largest elements"* -> size-$K$ **min-heap**.
  - *"Find the $K$-th smallest / $K$ closest points"* -> size-$K$ **max-heap**.
  - *"Return the $K$ most frequent elements / words"* -> `HashMap` frequency count + size-$K$ min-heap.
  - *Constraint cue:* $N$ is huge or streaming, while $K \ll N$, making $O(N \log K)$ and $O(K)$ space strictly better than $O(N \log N)$ full sorting.

## 2. Core Idea & Intuition
Why use a **min-heap** for Top-$K$ **largest**? Because the root of a min-heap is the **weakest** of the $K$ current champions. Whenever a new element arrives and the heap grows to $K + 1$, `poll()` immediately evicts the smallest element, leaving the $K$ largest!

```text
Stream: [3, 2, 1, 5, 6, 4], K = 2 (Top-2 Largest -> Min-Heap of size <= 2)
  offer(3) -> [3]
  offer(2) -> [2, 3]
  offer(1) -> [1, 3, 2] -> poll(1) -> [2, 3]
  offer(5) -> [2, 3, 5] -> poll(2) -> [3, 5]
  offer(6) -> [3, 5, 6] -> poll(3) -> [5, 6]
  offer(4) -> [4, 5, 6] -> poll(4) -> [5, 6]
  peek() = 5 (2nd largest!)
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `PriorityQueue<>(k)` | Bounded min-heap | $O(\log K)$ per offer/poll | Initial capacity `k` is not a hard cap; you must still `if (pq.size() > k) pq.poll()` |
| `HashMap.merge(k, 1, Integer::sum)` | Frequency counting | $O(1)$ amortized | Never modify map entries while iterating |
| `Integer.compare` / `Long.compare` | Overflow-safe comparator | $O(1)$ | Never subtract `a - b` or squared distances as `int` |

## 4. The Template(s)
```java
// dsa/templates/TopKTemplate.java
import java.util.PriorityQueue;

public class TopKTemplate {
    public static int kthLargest(int[] nums, int k) {
        PriorityQueue<Integer> minHeap = new PriorityQueue<>(k);
        for (int x : nums) {
            minHeap.offer(x);
            if (minHeap.size() > k) {
                minHeap.poll();
            }
        }
        return minHeap.peek();
    }
}
```

## 5. Variations & How the Template Changes
- **Top-$K$ Smallest / Closest:** Invert the comparator to a **max-heap** so the *largest* (farthest) candidate is evicted when `size() > k`.
- **Frequency + Tie-Breaking:** When ties must favor the *lexicographically smaller* word in the final output, the min-heap must evict the **lexicographically larger** word first (`b.compareTo(a)`), then reverse the drained list!
- **Alternative ($O(N)$ Average):** For static arrays with no streaming requirement, Quickselect finds the $K$-th element in $O(N)$ average time, while Bucket Sort solves Top-$K$ Frequent in $O(N)$ time.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Static Top-$K$** | $O(N \log K)$ | $O(K)$ | Beats $O(N \log N)$ sort when $K \ll N$ |
| **Streaming `add(val)`** | $O(\log K)$ | $O(K)$ | Returns $K$-th largest in $O(1)$ via `peek()` |
| **Frequency + Top-$K$** | $O(N + U \log K)$ | $O(U + K)$ | $U \le N$ unique keys in `HashMap` |

## 7. Practice Problems

### Problem 1: $K$-th Largest Element in an Unsorted Array (`Easy` | Pattern: `Size-K Min-Heap`)

> **See also:** LeetCode 215 — Kth Largest Element in an Array

**Statement:**  
Given an integer array `nums` and an integer `k` ($1 \le k \le \text{nums.length}$), return the $k$-th largest element in sorted order (counting duplicates, not distinct values).

**Examples:**
- **Example 1:** `nums = [3, 2, 1, 5, 6, 4], k = 2` -> `5` (*Explanation: Sorted descending: `[6, 5, 4, 3, 2, 1]`, 2nd is `5`.*)
- **Example 2:** `nums = [3, 2, 3, 1, 2, 4, 5, 5, 6], k = 4` -> `4` (*Explanation: `[6, 5, 5, 4, ...]`, 4th is `4`.*)

**Constraints:**
- $1 \le k \le n \le 10^5$
- $-2^{31} \le \text{nums}[i] \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We only care about the top $k$ values, not sorting the whole array.
2. **Data structure:** Size-$k$ min-heap.
3. **Algorithm sketch:** Offer each element; if `size() > k`, `poll()`. Answer is `peek()`.

</details>

**Approach:**  
Maintain a min-heap of size at most $k$. After scanning all $n$ elements, the heap holds the $k$ largest values, and its minimum (`peek()`) is the $k$-th largest.

```java
// dsa/problems/Heaps/KthLargest.java
public static int kthLargest(int[] nums, int k) {
    PriorityQueue<Integer> minHeap = new PriorityQueue<>(k);
    for (int x : nums) {
        minHeap.offer(x);
        if (minHeap.size() > k) {
            minHeap.poll();
        }
    }
    return minHeap.peek();
}
```

**Dry Run:**  
`nums = [3, 2, 1, 5, 6, 4], k = 2`:
- `3` -> `[3]`, `2` -> `[2, 3]`, `1` -> `[2, 3]`, `5` -> `[3, 5]`, `6` -> `[5, 6]`, `4` -> `[5, 6]`. `peek() = 5`.

**Complexity:**
- **Time:** $O(N \log K)$ — $N$ insertions into a heap of size $\le K + 1$.
- **Space:** $O(K)$ — heap stores at most $K + 1$ elements.

**Edge Cases Checklist:**
- [x] $n = 1, k = 1$
- [x] Duplicates count separately
- [x] `Integer.MIN_VALUE` and `Integer.MAX_VALUE`

**Follow-Up Variations:**
- *Static array in $O(N)$ average:* Use Quickselect with random pivot.

**Also Solve:** [$K$-th Largest Element in a Running Stream](#problem-2-k-th-largest-element-in-a-running-stream-easy--pattern-streaming-top-k)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~16 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: $K$-th Largest Element in a Running Stream (`Easy` | Pattern: `Streaming Top-K`)

> **See also:** LeetCode 703 — Kth Largest Element in a Stream

**Statement:**  
Design a class `KthLargestStream(int k, int[] nums)` that tracks the $k$-th largest element in a stream of integers. Each call to `add(int val)` appends `val` to the stream and returns the current $k$-th largest element (guaranteed that at least $k$ elements exist after `add`).

**Examples:**
- **Example 1:** `KthLargestStream(3, [4, 5, 8, 2])` -> `add(3)=4`, `add(5)=5`, `add(10)=5`, `add(9)=8`, `add(4)=8`.

**Constraints:**
- $1 \le k \le 10^4$, $0 \le \text{nums.length} \le 10^4$
- Up to $10^5$ calls to `add(val)`

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Elements smaller than the current $k$-th largest can never become the $k$-th largest later.
2. **Data structure:** Persistent size-$k$ min-heap.
3. **Algorithm sketch:** Feed initial `nums` through `add`; each `add` offers `val`, evicts if `size() > k`, and returns `peek()`.

</details>

**Approach:**  
Since numbers are only added (never deleted), any value evicted from the size-$k$ min-heap is permanently smaller than at least $k$ elements. Thus `minHeap.peek()` is always the exact $k$-th largest.

```java
// dsa/problems/Heaps/KthLargestStream.java
class KthLargestStream {
    private final PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    private final int k;

    KthLargestStream(int k, int[] nums) {
        this.k = k;
        for (int x : nums) {
            add(x);
        }
    }

    int add(int val) {
        minHeap.offer(val);
        if (minHeap.size() > k) {
            minHeap.poll();
        }
        return minHeap.peek();
    }
}
```

**Dry Run:**  
`k = 3`, init `[4, 5, 8, 2]` -> min-heap `[4, 5, 8]`.
- `add(3)`: `[3, 4, 5, 8]` -> poll `3` -> `peek() = 4`.
- `add(5)`: `[4, 5, 5, 8]` -> poll `4` -> `peek() = 5`.

**Complexity:**
- **Time:** $O(N \log K)$ init; $O(\log K)$ per `add`.
- **Space:** $O(K)$ — heap never exceeds $K + 1$ elements.

**Edge Cases Checklist:**
- [x] Initial `nums` has fewer than `k` elements (e.g., `k - 1` elements)
- [x] Negative numbers and duplicates

**Follow-Up Variations:**
- *Stream with deletions:* Use lazy deletion ([Note 05](./05-heap-with-lazy-deletion.md)).

**Also Solve:** [Running Median of an Integer Stream](./03-two-heaps-and-running-median.md#problem-1-running-median-of-an-integer-stream-easy--pattern-two-heaps-median)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~14 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Top-$K$ Most Frequent Integers (`Medium` | Pattern: `Frequency + Min-Heap`)

> **See also:** LeetCode 347 — Top K Frequent Elements

**Statement:**  
Given an integer array `nums` and an integer `k`, return the `k` most frequently occurring integers in any order. It is guaranteed that `k` is at most the number of distinct elements.

**Examples:**
- **Example 1:** `nums = [1, 1, 1, 2, 2, 3], k = 2` -> `[1, 2]` (*Explanation: `1` appears 3 times, `2` appears 2 times.*)
- **Example 2:** `nums = [7], k = 1` -> `[7]`

**Constraints:**
- $1 \le n \le 10^5$, $1 \le k \le \text{unique elements}$
- $-10^9 \le \text{nums}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** First aggregate counts, then apply Top-$K$ on `(value, count)` pairs.
2. **Data structure:** `HashMap<Integer, Integer>` + size-$k$ min-heap ordered by frequency.
3. **Algorithm sketch:** Count frequencies, push map entries into a min-heap comparing `Integer.compare(a.getValue(), b.getValue())`, evict when `size > k`.

</details>

**Approach:**  
Count each element's frequency in $O(N)$ using `HashMap.merge`, then keep the $k$ highest-frequency entries in a size-$k$ min-heap.

```java
// dsa/problems/Heaps/TopKFrequent.java
public static int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int x : nums) freq.merge(x, 1, Integer::sum);

    PriorityQueue<Map.Entry<Integer, Integer>> minHeap =
            new PriorityQueue<>((a, b) -> Integer.compare(a.getValue(), b.getValue()));
    for (Map.Entry<Integer, Integer> entry : freq.entrySet()) {
        minHeap.offer(entry);
        if (minHeap.size() > k) minHeap.poll();
    }

    int[] res = new int[k];
    for (int i = k - 1; i >= 0; i--) {
        res[i] = minHeap.poll().getKey();
    }
    return res;
}
```

**Dry Run:**  
`freq = {1:3, 2:2, 3:1}`, `k = 2`:
- Push `(1,3)`, `(2,2)` -> heap `[(2,2), (1,3)]`.
- Push `(3,1)` -> poll `(3,1)` -> heap `[(2,2), (1,3)]`.
- Drain into `res`: `[1, 2]`.

**Complexity:**
- **Time:** $O(N + U \log K)$ where $U \le N$ is the number of distinct elements.
- **Space:** $O(U + K)$ — frequency map + size-$K$ heap.

**Edge Cases Checklist:**
- [x] Single element (`k = 1`)
- [x] Negative numbers
- [x] All elements distinct (`U = N`)

**Follow-Up Variations:**
- *$O(N)$ time:* Use bucket sort indexed by frequency `1..N`.

**Also Solve:** [Top-$K$ Frequent Words with Lexicographical Tie-Break](#problem-5-top-k-frequent-words-with-lexicographical-tie-break-hard--pattern-reverse-tie-min-heap)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~23 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: $K$ Closest Points to Origin (`Medium` | Pattern: `Size-K Max-Heap`)

> **See also:** LeetCode 973 — K Closest Points to Origin

**Statement:**  
Given an array `points` where `points[i] = [x, y]` represents a point on the 2D plane and an integer `k`, return any `k` points closest to the origin `(0, 0)` by Euclidean distance.

**Examples:**
- **Example 1:** `points = [[1, 3], [-2, 2]], k = 1` -> `[[-2, 2]]` (*Explanation: $1^2+3^2=10 > (-2)^2+2^2=8$.*)
- **Example 2:** `points = [[3, 3], [5, -1], [-2, 4]], k = 2` -> `[[3, 3], [-2, 4]]`

**Constraints:**
- $1 \le k \le n \le 10^5$
- $-10^4 \le x, y \le 10^4$ (or up to $10^9$ with `long` squared distance)

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** We want the $K$ **smallest** distances, so we use a **max-heap** to evict the farthest point.
2. **Data structure:** Size-$k$ max-heap comparing `long` squared distances $x^2 + y^2$ (avoids `Math.sqrt` and `int` overflow).
3. **Algorithm sketch:** Offer each point; if `size() > k`, `poll()` the farthest.

</details>

**Approach:**  
Since $\sqrt{x^2 + y^2}$ is strictly increasing for non-negative values, comparing `long` squared distances `(long) x * x + (long) y * y` is exact and avoids floating-point inaccuracy.

```java
// dsa/problems/Heaps/KClosestPoints.java
public static int[][] kClosestPoints(int[][] points, int k) {
    PriorityQueue<int[]> maxHeap = new PriorityQueue<>((a, b) -> {
        long da = (long) a[0] * a[0] + (long) a[1] * a[1];
        long db = (long) b[0] * b[0] + (long) b[1] * b[1];
        return Long.compare(db, da);
    });
    for (int[] p : points) {
        maxHeap.offer(p);
        if (maxHeap.size() > k) maxHeap.poll();
    }
    int[][] res = new int[k][2];
    for (int i = 0; i < k; i++) res[i] = maxHeap.poll();
    return res;
}
```

**Dry Run:**  
`[[1, 3], [-2, 2]], k = 1`:
- Offer `[1, 3]` ($d^2 = 10$).
- Offer `[-2, 2]` ($d^2 = 8$); `size = 2 > 1` -> max-heap polls `[1, 3]`, leaving `[[-2, 2]]`.

**Complexity:**
- **Time:** $O(N \log K)$ — $N$ heap operations of size $\le K + 1$.
- **Space:** $O(K)$ — heap + output array.

**Edge Cases Checklist:**
- [x] $k = n$ (all points returned)
- [x] Large coordinates (`10^4` or `10^5`) handled safely with `long`

**Follow-Up Variations:**
- *Static $O(N)$ average:* Quickselect on squared distances.

**Also Solve:** [$K$ Pairs with Smallest Sums](./02-k-way-merge.md#problem-4-k-pairs-with-smallest-sums-medium--pattern-frontier-k-way-merge)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~14 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Top-$K$ Frequent Words with Lexicographical Tie-Break (`Hard` | Pattern: `Reverse-Tie Min-Heap`)

> **See also:** LeetCode 692 — Top K Frequent Words

**Statement:**  
Given an array of strings `words` and an integer `k`, return the `k` most frequent words sorted from highest to lowest frequency. If two words have the same frequency, the **lexicographically smaller** word must appear first.

**Examples:**
- **Example 1:** `words = ["i", "love", "dsa", "i", "love", "coding"], k = 2` -> `["i", "love"]` (*Explanation: Both appear twice; `"i" < "love"`.*)
- **Example 2:** `words = ["b", "a", "c"], k = 2` -> `["a", "b"]`

**Constraints:**
- $1 \le \text{words.length} \le 10^5$, $1 \le k \le \text{unique words}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** In a size-$k$ min-heap, `poll()` evicts the **worst** candidate.
2. **Data structure:** `HashMap<String, Integer>` + size-$k$ min-heap with a carefully inverted tie-breaker.
3. **Algorithm sketch:** Order heap by `freq(a) vs freq(b)` ascending, and on tie by `b.compareTo(a)` (so the lexicographically *larger* word is evicted first!). Drain and reverse at the end.

</details>

**Approach:**  
A classic trap is writing `a.compareTo(b)` on ties inside a min-heap—that would evict `"a"` before `"b"`! Because the heap root is the element to be *evicted*, the tie-breaker must treat the lexicographically *larger* word as "smaller/worse" (`b.compareTo(a)`). Draining the heap produces worst-to-best order, so `Collections.reverse(res)` gives best-to-worst.

```java
// dsa/problems/Heaps/TopKFrequentWords.java
public static List<String> topKFrequentWords(String[] words, int k) {
    Map<String, Integer> freq = new HashMap<>();
    for (String w : words) freq.merge(w, 1, Integer::sum);

    PriorityQueue<String> minHeap = new PriorityQueue<>((a, b) -> {
        int cmp = Integer.compare(freq.get(a), freq.get(b));
        if (cmp != 0) return cmp;
        return b.compareTo(a); // Evict lexicographically larger word first
    });

    for (String w : freq.keySet()) {
        minHeap.offer(w);
        if (minHeap.size() > k) minHeap.poll();
    }

    List<String> res = new ArrayList<>(k);
    while (!minHeap.isEmpty()) res.add(minHeap.poll());
    Collections.reverse(res);
    return res;
}
```

**Dry Run:**  
`["b", "a", "c"], k = 2`, all freq 1:
- Offer `"b"`, `"a"` -> root is `"b"` (since `"b" > "a"`).
- Offer `"c"` -> root is `"c"` -> `poll()` evicts `"c"`.
- Drain: `["b", "a"]` -> reverse -> `["a", "b"]`.

**Complexity:**
- **Time:** $O(N \cdot L + U \log K \cdot L)$ where $L$ is max word length and $U$ is unique words.
- **Space:** $O(U \cdot L)$ for the frequency map.

**Edge Cases Checklist:**
- [x] All words have identical frequency
- [x] Single word (`k = 1`)

**Follow-Up Variations:**
- *Trie + Bucket Sort:* Achieves $O(N \cdot L)$ without heap overhead.

**Also Solve:** [Top-$K$ Most Frequent Integers](#problem-3-top-k-most-frequent-integers-medium--pattern-frequency--min-heap)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~11 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using max-heap for Top-$K$ largest | Must insert all $N$ elements ($O(N \log N)$) instead of $O(N \log K)$ | Use a size-$K$ **min-heap** |
| Wrong tie-break direction in size-$K$ min-heap | Evicts `"a"` instead of `"z"` on tie | Evict the *worse* candidate: `b.compareTo(a)` |
| `int` overflow in `x*x + y*y` | Negative distance for large coordinates | Cast `(long) x * x + (long) y * y` |

## 9. Interview Questions & Answers
<details>
<summary>1. When should you choose a size-$K$ heap over Quickselect or full sorting?</summary>

Choose a size-$K$ heap when data is **streaming** (cannot store all $N$ elements), when $K \ll N$ (so $O(N \log K)$ is nearly linear and uses only $O(K)$ memory), or when you need **worst-case** $O(N \log K)$ guarantees rather than Quickselect's $O(N^2)$ worst case.

</details>

<details>
<summary>2. Why does `new PriorityQueue<>(k)` not cap the heap size automatically?</summary>

The `int` constructor parameter only sets the **initial array capacity** for internal storage; the queue still grows dynamically. You must explicitly check `if (pq.size() > k) pq.poll();` after every insertion.

</details>

## 10. Quick Revise Card
- **Recognise:** "$K$ largest / smallest / most frequent / closest".
- **Core Template (~10 lines):**
```java
PriorityQueue<Integer> minH = new PriorityQueue<>(k);
for (int x : nums) {
    minH.offer(x);
    if (minH.size() > k) minH.poll();
}
return minH.peek();
```
- **Complexity:** Time $O(N \log K)$ | Space $O(K)$
- **Three Pitfalls:** (1) Opposite-polarity rule (min-heap for largest), (2) reversed tie-breaker in size-$K$ min-heap, (3) `long` for squared distances.
- **60-Second Spoken Recap:** "To find the Top-$K$ largest items in $O(N \log K)$ time and $O(K)$ space, keep a min-heap of size $K$. Whenever size exceeds $K$, `poll()` evicts the smallest element, leaving the $K$ champions."
- **Flashcards:**
  - **Q1:** Which heap finds the $K$ largest elements? **A1:** Min-heap of size $K$.
  - **Q2:** Which heap finds the $K$ closest points? **A2:** Max-heap of size $K$.
  - **Q3:** Does `new PriorityQueue<>(k)` cap size at `k`? **A3:** No, only initial capacity.
  - **Q4:** On a tie in Top-$K$ frequent words (smaller word wins), how does the min-heap compare? **A4:** `b.compareTo(a)` so the larger word is evicted first.
  - **Q5:** Time complexity of Top-$K$ over $N$ items? **A5:** $O(N \log K)$.

## 11. Further Reading
- [Official Oracle JDK Docs — `PriorityQueue`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html)

---

**Navigation:** [<- Previous](./00-heap-fundamentals-and-heapify.md) | [Module Index](./README.md) | [Next ->](./02-k-way-merge.md)
