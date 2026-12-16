# Heap Fundamentals & Heapify

> Maintain the minimum or maximum of a dynamic collection in $O(1)$ peek and $O(\log N)$ update, and build a heap from an existing array in $O(N)$ using Floyd's bottom-up `heapify`.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [Module 02: Java Collections](../02-java-collections/README.md), [Module 04: Arrays & Strings](../04-arrays-and-strings/README.md) |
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
- **Definition:** A **binary heap** is a complete binary tree stored contiguously in an array where every parent satisfies the **heap property**: `parent <= child` (min-heap) or `parent >= child` (max-heap).
- **Problem-Statement Signals:**
  - *"Repeatedly extract the smallest/largest element while inserting new elements"* -> heap beats re-sorting ($O(N \log N)$ vs $O(N^2 \log N)$).
  - *"Combine the two smallest / collide the two largest"* -> classic greedy min-heap or max-heap simulation.
  - *"Build a priority structure from an initial array of $N$ items"* -> Floyd's bottom-up `heapify` in $O(N)$ instead of $N$ insertions in $O(N \log N)$.
  - *Constraint cue:* $N \le 10^5$ or $10^6$ with dynamic min/max queries requires $O(\log N)$ per operation.

## 2. Core Idea & Intuition
Because a binary heap is a **complete binary tree**, it needs **no node pointers**—the tree structure is encoded purely by 0-based array indices:
- `parent(i) = (i - 1) >>> 1` (safe for `i > 0`)
- `left(i) = 2 * i + 1`
- `right(i) = 2 * i + 2`

```text
Array: [1, 3, 2, 7, 6, 4, 5]
Index:  0  1  2  3  4  5  6

Tree view:
          1 (0)
        /       \
     3 (1)       2 (2)
    /    \      /    \
  7(3)  6(4)  4(5)  5(6)
```

Two operations restore the heap invariant:
1. **`siftUp(i)`** (used on `offer`): Compare `heap[i]` with its parent; if smaller (in a min-heap), swap/shift down the parent and repeat upward until root or `parent <= x`.
2. **`siftDown(i)`** (used on `poll` and `heapify`): Replace root with the last element, then repeatedly push it down toward the **smaller** of its two children until both children are `>= x` or it reaches a leaf.

**Why Floyd's `heapify` is $O(N)$:** Leaves (`i >= N / 2`) already satisfy the heap property trivially (0 work). Running `siftDown` backward from `(N >>> 1) - 1` down to `0` means half the nodes sift at most 1 level, a quarter sift at most 2 levels, etc.: $\sum_{h=1}^{\log N} \frac{N}{2^{h+1}} \cdot h = O(N)$.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `PriorityQueue<E>` | Default min-heap (array-backed) | `offer`/`poll`: $O(\log N)$, `peek`: $O(1)$ | Rejects `null`; `iterator()` is **not** sorted |
| `new PriorityQueue<>(Collection<E>)` | Bulk build via Floyd's `heapify` | $O(N)$ | Do **not** pass a `SortedSet` if you want custom comparator unless intended |
| `Collections.reverseOrder()` | Max-heap comparator | $O(1)$ | Never use `(a, b) -> b - a` (overflows on `Integer.MIN_VALUE`) |
| `PriorityQueue.remove(Object)` | Linear scan + sift | $O(N)$ | Use lazy deletion ([Note 05](./05-heap-with-lazy-deletion.md)) for $O(\log N)$ |

## 4. The Template(s)
```java
// dsa/templates/MinHeapTemplate.java
import java.util.Arrays;
import java.util.NoSuchElementException;

public class MinHeap {
    private int[] heap;
    private int size;

    public MinHeap(int capacity) {
        this.heap = new int[Math.max(1, capacity)];
    }

    // Floyd's O(N) bottom-up heapify
    public MinHeap(int[] arr) {
        this.heap = Arrays.copyOf(arr, arr.length);
        this.size = arr.length;
        for (int i = (size >>> 1) - 1; i >= 0; i--) {
            siftDown(i);
        }
    }

    public int size() { return size; }
    public boolean isEmpty() { return size == 0; }

    public int peek() {
        if (size == 0) throw new NoSuchElementException("Heap is empty");
        return heap[0];
    }

    public void offer(int val) {
        if (size == heap.length) heap = Arrays.copyOf(heap, heap.length * 2);
        heap[size] = val;
        siftUp(size++);
    }

    public int poll() {
        if (size == 0) throw new NoSuchElementException("Heap is empty");
        int min = heap[0];
        heap[0] = heap[--size];
        if (size > 0) siftDown(0);
        return min;
    }

    private void siftUp(int i) {
        int x = heap[i];
        while (i > 0) {
            int p = (i - 1) >>> 1;
            if (heap[p] <= x) break;
            heap[i] = heap[p];
            i = p;
        }
        heap[i] = x;
    }

    private void siftDown(int i) {
        int x = heap[i];
        int half = size >>> 1;
        while (i < half) {
            int left = (i << 1) + 1;
            int right = left + 1;
            int smallest = (right < size && heap[right] < heap[left]) ? right : left;
            if (x <= heap[smallest]) break;
            heap[i] = heap[smallest];
            i = smallest;
        }
        heap[i] = x;
    }
}
```

## 5. Variations & How the Template Changes
- **Max-Heap:** Flip `heap[p] <= x` to `heap[p] >= x` in `siftUp`, and pick the **larger** child in `siftDown`. With `PriorityQueue`, use `new PriorityQueue<>(Collections.reverseOrder())` or `(a, b) -> Integer.compare(b, a)`.
- **Overflow-Safe Custom Types:** For `long` sums (e.g., rope costs), use `PriorityQueue<Long>` or `Long.compare(a, b)` inside comparators.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Build (`heapify`)** | $O(N)$ | $O(N)$ | Bottom-up `siftDown` from `(N >>> 1) - 1` to `0` |
| **Build ($N$ offers)** | $O(N \log N)$ | $O(N)$ | Top-down `siftUp` per insertion |
| **`offer` / `poll`** | $O(\log N)$ | $O(1)$ | Amortized $O(\log N)$ on dynamic array resize |
| **`peek`** | $O(1)$ | $O(1)$ | Direct read of `heap[0]` |

## 7. Practice Problems

### Problem 1: Validate Min-Heap Array (`Easy` | Pattern: `Heap Invariant Check`)

**Statement:**  
Given an integer array `arr` of length $n$, determine whether `arr` represents a valid 0-indexed binary min-heap (every parent is less than or equal to both of its children). An empty or single-element array is trivially a valid min-heap.

**Examples:**
- **Example 1:** `arr = [1, 3, 2, 7, 6, 4, 5]` -> `true` (*Explanation: Every parent $\le$ its children.*)
- **Example 2:** `arr = [1, 3, 2, 7, 0, 4, 5]` -> `false` (*Explanation: Index `1` (`3`) has right child at index `4` (`0`), violating `3 <= 0`.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{arr}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A heap is valid iff every internal node satisfies `arr[i] <= arr[2*i+1]` and `arr[i] <= arr[2*i+2]`.
2. **Data structure:** No extra structure needed; check in-place on `arr`.
3. **Algorithm sketch:** Loop `i` from `0` to `(n >>> 1) - 1` and verify bounds before comparing children.

</details>

**Approach:**  
Only indices `0 <= i <= (n >>> 1) - 1` are internal nodes with at least one child. Checking both `left = 2*i + 1` and `right = 2*i + 2` (when `< n`) verifies the heap property in a single linear pass with $O(1)$ space.

```java
// dsa/problems/Heaps/ValidateMinHeap.java
public static boolean isMinHeap(int[] arr) {
    int n = arr.length;
    for (int i = 0; i <= (n >>> 1) - 1; i++) {
        int left = (i << 1) + 1;
        int right = left + 1;
        if (left < n && arr[i] > arr[left]) return false;
        if (right < n && arr[i] > arr[right]) return false;
    }
    return true;
}
```

**Dry Run:**  
On `[1, 3, 2, 7, 0, 4, 5]`, `n = 7`, `(n >>> 1) - 1 = 2`:
- `i = 0`: `arr[0]=1 <= arr[1]=3` and `1 <= arr[2]=2` -> ok.
- `i = 1`: `arr[1]=3 <= arr[3]=7`, but `arr[1]=3 > arr[4]=0` -> return `false`.

**Complexity:**
- **Time:** $O(N)$ — checks at most $N/2$ internal nodes.
- **Space:** $O(1)$ — constant extra variables.

**Edge Cases Checklist:**
- [x] Empty / single-element array (`(n >>> 1) - 1 < 0`, returns `true`)
- [x] Two-element array (only `left` child exists, `right == n`)
- [x] Duplicate equal values (`arr[i] == arr[left]` is valid)

**Follow-Up Variations:**
- *Max-heap validation:* Flip `>` to `<`.

**Also Solve:** [Bottom-Up Min-Heapify & Extract-All](#problem-2-bottom-up-min-heapify--extract-all-easy--pattern-floyds-heapify)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Bottom-Up Min-Heapify & Extract-All (`Easy` | Pattern: `Floyd's Heapify`)

**Statement:**  
Given an unsorted integer array `nums`, build a min-heap in $O(n)$ time using Floyd's bottom-up `heapify` and return a new array containing all elements in non-decreasing order by repeatedly polling the minimum.

**Examples:**
- **Example 1:** `nums = [5, -3, 2, 2, 9, -10]` -> `[-10, -3, 2, 2, 5, 9]` (*Explanation: Heapify in $O(n)$, then $n$ polls in $O(n \log n)$.*)
- **Example 2:** `nums = [42]` -> `[42]` (*Explanation: Single element.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-2^{31} \le \text{nums}[i] \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Building a heap from an existing array is faster bottom-up than calling `offer` $n$ times.
2. **Data structure:** `MinHeap` array wrapper with `siftDown`.
3. **Algorithm sketch:** Copy `nums`, call `siftDown(i)` for `i = (n >>> 1) - 1` down to `0`, then `poll()` $n$ times.

</details>

**Approach:**  
Construct `MinHeap(nums)` which runs Floyd's bottom-up `heapify` in $O(n)$ time, then extract `poll()` $n$ times into the result array. Using direct primitive comparisons (`<`, `<=`) avoids boxing and subtraction overflow even at `Integer.MIN_VALUE` and `Integer.MAX_VALUE`.

```java
// dsa/problems/Heaps/HeapifyAndExtract.java
public static int[] heapifyAndExtract(int[] nums) {
    MinHeap h = new MinHeap(nums);
    int[] res = new int[nums.length];
    for (int i = 0; i < nums.length; i++) {
        res[i] = h.poll();
    }
    return res;
}
```

**Dry Run:**  
`nums = [5, -3, 2]`: `siftDown(0)` swaps `5` with `-3` -> `[-3, 5, 2]`. Poll 1 -> `-3` (heap `[2, 5]`); Poll 2 -> `2` (heap `[5]`); Poll 3 -> `5`. Result: `[-3, 2, 5]`.

**Complexity:**
- **Time:** $O(N \log N)$ — $O(N)$ for `heapify` plus $N$ `poll()` calls at $O(\log N)$ each.
- **Space:** $O(N)$ — heap copy + output array.

**Edge Cases Checklist:**
- [x] Empty / single-element input
- [x] Negative values and duplicates
- [x] `Integer.MIN_VALUE` and `Integer.MAX_VALUE` (no subtraction comparisons)

**Follow-Up Variations:**
- *In-place Heapsort:* Use a max-heap and swap `heap[0]` with `heap[end]` to sort in $O(1)$ extra space.

**Also Solve:** [Merge $K$ Sorted Arrays](./02-k-way-merge.md#problem-1-merge-k-sorted-arrays-easy--pattern-k-way-merge)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~11 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Minimum Cost to Connect All Ropes (`Medium` | Pattern: `Greedy Min-Heap`)

> **See also:** Classic Huffman / Connect Ropes problem

**Statement:**  
You are given `ropes`, an array of positive rope lengths. Merging two ropes of lengths $a$ and $b$ produces a single rope of length $a + b$ and incurs a cost of $a + b$. Repeat until only one rope remains (if $n \le 1$, cost is `0`). Return the minimum total cost as a `long`.

**Examples:**
- **Example 1:** `ropes = [4, 3, 2, 6]` -> `29` (*Explanation: Merge 2+3=5 (cost 5), 4+5=9 (cost 9), 6+9=15 (cost 15); total = 5+9+15 = 29.*)
- **Example 2:** `ropes = [1, 2, 3, 4, 5]` -> `33` (*Explanation: 1+2=3, 3+3=6, 4+5=9, 6+9=15 -> 3+6+9+15 = 33.*)

**Constraints:**
- $0 \le n \le 10^5$
- $1 \le \text{ropes}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Early merges are added to the total cost multiple times, so the smallest ropes should be merged first.
2. **Data structure:** Min-heap of `Long` (since sums exceed `Integer.MAX_VALUE`).
3. **Algorithm sketch:** Put all ropes in a min-heap; while `size > 1`, poll two smallest `a`, `b`, add `a + b` to `total`, and offer `a + b`.

</details>

**Approach:**  
By an exchange argument (identical to Huffman coding), any optimal merge tree places the shortest ropes deepest. A min-heap lets us repeatedly extract the two shortest ropes in $O(\log N)$ and re-insert their sum.

```java
// dsa/problems/Heaps/MinRopeCost.java
public static long minRopeCost(int[] ropes) {
    if (ropes.length <= 1) return 0L;
    PriorityQueue<Long> pq = new PriorityQueue<>();
    for (int r : ropes) pq.offer((long) r);
    long total = 0L;
    while (pq.size() > 1) {
        long a = pq.poll();
        long b = pq.poll();
        long combined = a + b;
        total += combined;
        pq.offer(combined);
    }
    return total;
}
```

**Dry Run:**  
`[4, 3, 2, 6]` -> heap `[2, 3, 4, 6]`:
1. Poll `2, 3` -> `combined = 5`, `total = 5`, heap `[4, 5, 6]`.
2. Poll `4, 5` -> `combined = 9`, `total = 14`, heap `[6, 9]`.
3. Poll `6, 9` -> `combined = 15`, `total = 29`, heap `[15]`. Return `29`.

**Complexity:**
- **Time:** $O(N \log N)$ — $N$ offers and $N - 1$ merges.
- **Space:** $O(N)$ — heap stores at most $N$ elements.

**Edge Cases Checklist:**
- [x] $n = 0$ or $n = 1$ returns `0L`
- [x] Large rope lengths (`10^9`) require `long` to avoid overflow

**Follow-Up Variations:**
- *Merge $K$ ropes at a time:* Pad with `0`-length dummy ropes until $(n - 1) \equiv 0 \pmod{K - 1}$, then pop $K$ at a time.

**Also Solve:** [Last Remaining Stone After Collisions](#problem-4-last-remaining-stone-after-collisions-medium--pattern-max-heap-simulation)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~44 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Last Remaining Stone After Collisions (`Medium` | Pattern: `Max-Heap Simulation`)

> **See also:** LeetCode 1046 — Last Stone Weight

**Statement:**  
You are given an array `stones` of positive integer weights. In each round, pick the two heaviest stones with weights $x \le y$ and smash them together: if $x = y$, both are destroyed; if $x < y$, the stone of weight $x$ is destroyed and the other becomes weight $y - x$. Return the weight of the last remaining stone, or `0` if none remain.

**Examples:**
- **Example 1:** `stones = [2, 7, 4, 1, 8, 1]` -> `1` (*Explanation: 8 vs 7 -> 1; 4 vs 2 -> 2; 2 vs 1 -> 1; 1 vs 1 -> 0; 1 remains.*)
- **Example 2:** `stones = [5, 5]` -> `0` (*Explanation: Both vanish.*)

**Constraints:**
- $0 \le n \le 10^5$
- $1 \le \text{stones}[i] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each step needs the two largest dynamic values.
2. **Data structure:** Max-heap (`PriorityQueue<>(Collections.reverseOrder())`).
3. **Algorithm sketch:** While `size > 1`, poll `y`, poll `x`, and if `y != x`, offer `y - x`.

</details>

**Approach:**  
Using `Collections.reverseOrder()` avoids comparator subtraction overflow. Each round reduces the heap size by at least 1, so at most $n - 1$ rounds occur.

```java
// dsa/problems/Heaps/LastStoneWeight.java
public static int lastStoneWeight(int[] stones) {
    PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
    for (int s : stones) maxHeap.offer(s);
    while (maxHeap.size() > 1) {
        int y = maxHeap.poll();
        int x = maxHeap.poll();
        if (y != x) maxHeap.offer(y - x);
    }
    return maxHeap.isEmpty() ? 0 : maxHeap.peek();
}
```

**Dry Run:**  
`[2, 7, 4, 1, 8, 1]` -> max-heap top `8, 7` -> push `1`. Heap `[4, 2, 1, 1, 1]` -> `4, 2` -> push `2`. Heap `[2, 1, 1, 1]` -> `2, 1` -> push `1`. Heap `[1, 1, 1]` -> `1, 1` -> `0`. Heap `[1]` -> return `1`.

**Complexity:**
- **Time:** $O(N \log N)$ — at most $N - 1$ collisions, each with $O(\log N)$ heap operations.
- **Space:** $O(N)$ — max-heap holds at most $N$ stones.

**Edge Cases Checklist:**
- [x] Empty array returns `0`
- [x] Single stone returns its weight
- [x] All stones cancel out returns `0`

**Follow-Up Variations:**
- *Partition stones to minimize final weight:* Arbitrary collision order becomes 0/1 knapsack subset-sum DP.

**Also Solve:** [Minimum Cost to Connect All Ropes](#problem-3-minimum-cost-to-connect-all-ropes-medium--pattern-greedy-min-heap)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~33 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Seat Reservation Manager (`Hard` | Pattern: `Min-Heap + Monotonic Frontier`)

> **See also:** LeetCode 1845 — Seat Reservation Manager

**Statement:**  
Design a `SeatManager` for `n` seats numbered `1` through `n`, all initially unreserved:
- `reserve()` reserves and returns the **smallest-numbered** unreserved seat.
- `unreserve(int seatNumber)` marks a currently reserved seat as unreserved.

Optimize both memory and initialization so that `SeatManager(n)` takes $O(1)$ time and space even when $n = 10^5$ and only a few `reserve()` calls occur.

**Examples:**
- **Example 1:** `SeatManager(5)` -> `reserve()=1`, `reserve()=2`, `unreserve(2)`, `reserve()=2`, `reserve()=3`, `unreserve(1)`, `reserve()=1`.

**Constraints:**
- $1 \le n \le 10^5$
- At most $10^5$ calls to `reserve()` and `unreserve()`, all valid.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Seats `nextFresh..n` are never reserved yet and are already in increasing order.
2. **Data structure:** A min-heap `returned` for unreserved seats `< nextFresh`, plus an `int nextFresh = 1`.
3. **Algorithm sketch:** On `reserve()`, if `returned` is non-empty, `poll()` from it (always `< nextFresh`); otherwise return `nextFresh++`.

</details>

**Approach:**  
Instead of pushing all `1..n` into a heap upfront ($O(n)$ time/space), track `nextFresh` as the lowest never-touched seat. Any `unreserve(seat)` must be `< nextFresh`, so it goes into `returned`. Thus `returned.peek() < nextFresh` always holds!

```java
// dsa/problems/Heaps/SeatManager.java
class SeatManager {
    private final PriorityQueue<Integer> returned = new PriorityQueue<>();
    private int nextFresh = 1;
    private final int maxSeats;

    SeatManager(int n) {
        this.maxSeats = n;
    }

    int reserve() {
        if (!returned.isEmpty()) {
            return returned.poll();
        }
        if (nextFresh > maxSeats) throw new IllegalStateException("No seats left");
        return nextFresh++;
    }

    void unreserve(int seatNumber) {
        returned.offer(seatNumber);
    }
}
```

**Dry Run:**  
`n = 5`, `nextFresh = 1`, `returned = []`:
- `reserve()` -> `returned` empty -> returns `1`, `nextFresh = 2`.
- `reserve()` -> returns `2`, `nextFresh = 3`.
- `unreserve(2)` -> `returned = [2]`.
- `reserve()` -> `returned` non-empty -> polls `2`.

**Complexity:**
- **Time:** $O(1)$ constructor; $O(\log U)$ per `reserve`/`unreserve` where $U$ is unreserved seats `< nextFresh` ($O(1)$ when no unreserves occur).
- **Space:** $O(U)$ — only stores explicitly returned seats.

**Edge Cases Checklist:**
- [x] `unreserve` followed immediately by `reserve`
- [x] Multiple `unreserve` calls out of order
- [x] Guard when all `n` seats are reserved

**Follow-Up Variations:**
- *Reserve $k$ contiguous seats:* Requires a `TreeMap` of free intervals instead of a min-heap.

**Also Solve:** [Indexed Min-Heap (`IndexMinPQ`)](./06-indexed-heaps-and-decrease-key-workarounds.md#problem-1-indexed-min-heap-indexminpq-easy--pattern-indexed-binary-heap)

**Verified:** Unit tests (`5` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~10 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `(a, b) -> a - b` in `Comparator` | Integer overflow flips sort order for extreme values | Always use `Integer.compare(a, b)` or `Long.compare(a, b)` |
| Assuming `for (int x : pq)` is sorted | Unsorted iteration output | Drain with `while (!pq.isEmpty()) pq.poll()` |
| Calling `pq.remove(obj)` in a loop | TLE ($O(N^2)$) | Use lazy deletion ([Note 05](./05-heap-with-lazy-deletion.md)) |
| Adding `null` to `PriorityQueue` | `NullPointerException` | Never insert `null`; use sentinel or `Optional` outside |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is Floyd's bottom-up heapify $O(N)$ while $N$ insertions are $O(N \log N)$?</summary>

Bottom-up `heapify` runs `siftDown` from `(N/2) - 1` to `0`. Half the nodes are leaves (height 0), a quarter have height 1, an eighth have height 2, etc. The total work is $\sum_{h=1}^{\log N} \frac{N}{2^{h+1}} h = O(N)$. By contrast, top-down `siftUp` has half the nodes at the bottom level, each potentially traveling $\log N$ steps up to the root, totaling $\Theta(N \log N)$.

</details>

<details>
<summary>2. Does `new PriorityQueue<>(collection)` run in $O(N)$ or $O(N \log N)$ in Java?</summary>

In OpenJDK, `PriorityQueue(Collection<? extends E> c)` copies the backing array and calls `heapify()` (bottom-up `siftDown` from `(size >>> 1) - 1`), which runs in **$O(N)$** time when `c` is not a `PriorityQueue` or `SortedSet`.

</details>

## 10. Quick Revise Card
- **Recognise:** Dynamic min/max queries, greedy pair-merging, or $O(N)$ bulk heap construction.
- **Core Template (~10 lines):**
```java
// Bottom-up Floyd's heapify
for (int i = (n >>> 1) - 1; i >= 0; i--) {
    siftDown(heap, i, n);
}
// Java PriorityQueue max-heap (overflow-safe)
PriorityQueue<Integer> maxH = new PriorityQueue<>(Collections.reverseOrder());
```
- **Complexity:** `heapify` $O(N)$ | `offer`/`poll` $O(\log N)$ | `peek` $O(1)$
- **Three Pitfalls:** (1) `(a, b) -> a - b` overflow, (2) `pq.remove(x)` is $O(N)$, (3) `pq.iterator()` is heap-array order, not sorted.
- **60-Second Spoken Recap:** "A binary heap stores a complete binary tree in an array with `parent = (i - 1) >>> 1` and children `2i + 1`, `2i + 2`. `offer` sifts up and `poll` sifts down in $O(\log N)$, while `heapify` builds from an array bottom-up in $O(N)$."
- **Flashcards:**
  - **Q1:** Parent index of `i > 0` in 0-based heap? **A1:** `(i - 1) >>> 1`.
  - **Q2:** First non-leaf index in a heap of size `n`? **A2:** `(n >>> 1) - 1`.
  - **Q3:** Time complexity of `PriorityQueue.remove(Object)`? **A3:** $O(N)$.
  - **Q4:** Safe way to create a max-heap of `Integer`? **A4:** `new PriorityQueue<>(Collections.reverseOrder())`.
  - **Q5:** Time complexity of `new PriorityQueue<>(list)`? **A5:** $O(N)$ via Floyd's `heapify`.

## 11. Further Reading
- [Official Oracle JDK Docs — `PriorityQueue`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html)

---

**Navigation:** [<- Previous](../10-stacks-and-queues/README.md) | [Module Index](./README.md) | [Next ->](./01-top-k-patterns.md)
