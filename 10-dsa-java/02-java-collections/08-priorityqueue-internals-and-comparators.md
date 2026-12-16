# `PriorityQueue` Internals and Comparators

> Unbounded binary min-heap backed by `Object[]`, supporting $O(\log n)$ `offer`/`poll`, $O(1)$ `peek`, $O(n)$ `remove(Object)`, and lazy deletion for graph/greedy algorithms.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [07-queue-and-deque-arraydeque](./07-queue-and-deque-arraydeque.md), [11-comparators-and-sorting](./11-comparators-and-sorting.md) |
| **Estimated Time** | 40–50 min |
| **Java Version** | Java 17+ |
| **Status** | Complete |

## Table of Contents
1. [Purpose & Class Hierarchy](#1-purpose--class-hierarchy)
2. [Internal Structure & How It Works](#2-internal-structure--how-it-works)
3. [Operation Complexity Table](#3-operation-complexity-table)
4. [When to Use (and When NOT to Use)](#4-when-to-use-and-when-not-to-use)
5. [Iteration & Modification Rules](#5-iteration--modification-rules)
6. [Common Pitfalls](#6-common-pitfalls)
7. [Usage Snippets](#7-usage-snippets)
8. [DSA Problems That Need It](#8-dsa-problems-that-need-it)
9. [Interview Questions & Answers](#9-interview-questions--answers)
10. [Quick Revise Card](#10-quick-revise-card)
11. [Further Reading](#11-further-reading)

---

## 1. Purpose & Class Hierarchy

`PriorityQueue<E>` implements `Queue<E>` by ordering elements according to their **natural ordering** (`Comparable`) or a supplied **`Comparator<E>`**, rather than FIFO insertion order. By default, it is a **min-heap** (the smallest element sits at the head).

```mermaid
classDiagram
    class Queue~E~ {
        <<interface>>
    }
    class AbstractQueue~E~ {
        <<abstract>>
    }
    class PriorityQueue~E~

    Queue <|.. AbstractQueue
    AbstractQueue <|-- PriorityQueue
```

---

## 2. Internal Structure & How It Works

`PriorityQueue` stores a **complete binary tree** packed into a 0-indexed array `Object[] queue` (default initial capacity `11`):

```text
Tree view:            1 (idx 0)
                    /           \
               3 (idx 1)       2 (idx 2)
               /       \
          7 (idx 3)  5 (idx 4)

Array view: [ 1, 3, 2, 7, 5 ]
```

- **Index formulas** for node at index `i`:
  - `parent = (i - 1) >>> 1`
  - `leftChild = (i << 1) + 1`
  - `rightChild = (i << 1) + 2`
- **`offer(e)` ($O(\log n)$):** Places `e` at `queue[size]` and runs **`siftUp`**, swapping upward with its parent until the heap invariant (`parent <= child`) holds.
- **`poll()` ($O(\log n)$):** Saves `queue[0]`, moves `queue[size - 1]` to `queue[0]`, clears the last slot to `null`, and runs **`siftDown`**, swapping downward with the smaller child.
- **Bulk heapify (`new PriorityQueue<>(collection)`):** Runs Floyd's bottom-up `heapify()` from `(size >>> 1) - 1` down to `0` in **$O(n)$** time (not $O(n \log n)$!).
- **Growth:** Doubles capacity when `oldCapacity < 64`, otherwise grows by 50% (`oldCapacity + (oldCapacity >> 1)`).
- **No `decreaseKey`:** Java's `PriorityQueue` has no $O(\log n)$ decrease-key operation. In Dijkstra's algorithm or Prim's MST, push a new `(dist, node)` pair and skip stale entries upon `poll()` (**lazy deletion**).

---

## 3. Operation Complexity Table

| Operation | Average | Worst Case | Notes |
| :--- | :---: | :---: | :--- |
| `offer(E)` / `add(E)` | $O(\log n)$ | $O(n)$ on resize | `siftUp` along tree height; resize copies array |
| `poll()` / `remove()` | $O(\log n)$ | $O(\log n)$ | `siftDown` along tree height |
| `peek()` / `element()` | $O(1)$ | $O(1)$ | Reads `queue[0]` |
| `PriorityQueue(Collection)` | $O(n)$ | $O(n)$ | Bottom-up `heapify()` |
| `remove(Object)` / `contains(Object)` | $O(n)$ | $O(n)$ | Linear scan of `queue[]` + `siftDown` on remove |
| `size()` / `isEmpty()` | $O(1)$ | $O(1)$ | Direct field read |

---

## 4. When to Use (and When NOT to Use)

- **Use `PriorityQueue` when:**
  - You repeatedly need the minimum (or maximum) element: Top-$K$ problems, Dijkstra's shortest path, Prim's MST, Huffman coding, $K$-way merge, median maintenance (two heaps).
- **Do NOT use `PriorityQueue` when:**
  - You need $O(\log n)$ arbitrary deletion (`remove(Object)`) or predecessor/successor queries (`floor`, `ceiling`) $\rightarrow$ use `TreeSet` or `TreeMap` (counts for duplicates).
  - You need `null` elements $\rightarrow$ `PriorityQueue` forbids `null` (`NullPointerException`).
  - You need thread safety $\rightarrow$ use `PriorityBlockingQueue`.

---

## 5. Iteration & Modification Rules

- **Iteration order is NOT sorted order:** `for (E x : pq)` iterates over the internal `queue[]` array (level-order heap layout), **not** sorted order! To drain in sorted order, repeatedly call `pq.poll()`.
- **Do not mutate priority keys in place:** Changing a field used by `compareTo`/`Comparator` while the object is inside the heap silently corrupts the heap invariant. Remove and re-insert (or use immutable records with lazy deletion).
- Iterators are **fail-fast** (`ConcurrentModificationException`).

---

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| **Subtraction in Comparator `(a, b) -> a - b`** | Integer overflow when comparing `Integer.MIN_VALUE` and `Integer.MAX_VALUE`, inverting heap order. | Always use `Integer::compare` or `Comparator.comparingInt(...)`. |
| **Expecting enhanced `for` to be sorted** | Output appears out of order. | Drain with `while (!pq.isEmpty()) pq.poll()`. |
| **Calling `pq.remove(obj)` in a loop (e.g., sliding window)** | $O(n \cdot k)$ TLE because `remove(Object)` is $O(n)$. | Use lazy deletion (count map + skip stale top) or `TreeMap`. |
| **Mutating element priority in place** | `poll()` returns wrong minimum. | Use immutable `record` entries + lazy deletion. |

---

## 7. Usage Snippets

### Snippet 1: Overflow-Safe Min-Heap & Max-Heap

```java
// collections/PriorityQueueBasics.java
import java.util.*;

public class PriorityQueueBasics {
    public static void main(String[] args) {
        PriorityQueue<Integer> minHeap = new PriorityQueue<>(Integer::compare);
        minHeap.offer(Integer.MIN_VALUE);
        minHeap.offer(Integer.MAX_VALUE);
        System.out.println(minHeap.poll()); // -2147483648 (no overflow!)

        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
        maxHeap.addAll(List.of(3, 1, 4, 2));
        System.out.println(maxHeap.peek()); // 4
    }
}
```

### Snippet 2: Top-$K$ Largest Elements in $O(n \log k)$

```java
// collections/TopKLargest.java
import java.util.*;

public class TopKLargest {
    public static int kthLargest(int[] nums, int k) {
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();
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

### Snippet 3: Lazy Deletion Pattern (Dijkstra-Style)

```java
// collections/LazyDeletionHeap.java
import java.util.*;

public class LazyDeletionHeap {
    public static void main(String[] args) {
        int[] bestDist = {0, 10, 10};
        PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));

        pq.offer(new int[]{10, 1}); // pushed earlier
        bestDist[1] = 4;            // improved later
        pq.offer(new int[]{4, 1});  // push fresh entry instead of O(n) remove()

        while (!pq.isEmpty()) {
            int[] top = pq.poll();
            int d = top[0], u = top[1];
            if (d > bestDist[u]) continue; // skip stale entry
            System.out.println("Process node " + u + " at dist " + d);
        }
    }
}
```

---

## 8. DSA Problems That Need It

1. **Kth Largest Element in an Array:** Maintain a min-heap of size $k$ in $O(n \log k)$ time and $O(k)$ space ([11-heaps-and-priority-queues](../11-heaps-and-priority-queues/README.md); *See also: LeetCode 215 — Kth Largest Element in an Array*).
2. **Merge $K$ Sorted Lists:** Min-heap of size $k$ holding list heads for $O(N \log k)$ merge ([11-heaps-and-priority-queues](../11-heaps-and-priority-queues/README.md); *See also: LeetCode 23 — Merge k Sorted Lists*).
3. **Dijkstra's Shortest Path:** Min-heap of `(dist, node)` pairs with lazy deletion in $O((V + E)\log V)$ ([14-graphs](../14-graphs/README.md); *See also: LeetCode 743 — Network Delay Time*).
4. **Find Median from Data Stream:** Max-heap for lower half + min-heap for upper half ([11-heaps-and-priority-queues](../11-heaps-and-priority-queues/README.md); *See also: LeetCode 295 — Find Median from Data Stream*).
5. **Task Scheduler / Meeting Rooms II:** Sort intervals by start time and track earliest-ending room in a min-heap ([17-greedy-and-divide-and-conquer](../17-greedy-and-divide-and-conquer/README.md); *See also: LeetCode 253 — Meeting Rooms II*).

---

## 9. Interview Questions & Answers

<details>
<summary>1. Why is building a PriorityQueue from an existing Collection O(n) instead of O(n log n)?</summary>

`new PriorityQueue<>(collection)` copies the elements into `queue[]` and runs Floyd's bottom-up `heapify()` from the last non-leaf node `(n >>> 1) - 1` down to `0`. Most nodes sit near the bottom of the tree and sift down at most 1–2 levels, so the total work sums to $\sum_{h=0}^{\log n} \frac{n}{2^{h+1}} \cdot O(h) = O(n)$.

</details>

<details>
<summary>2. How do you handle "decrease-key" in Java's PriorityQueue?</summary>

`PriorityQueue` does not support $O(\log n)$ decrease-key, and `remove(Object)` is $O(n)$. Instead, use **lazy deletion**: push the new `(newDist, node)` pair onto the heap, and when `poll()` returns `(d, u)`, discard it if `d > dist[u]` (or if `u` is already finalized).

</details>

<details>
<summary>3. Why does PriorityQueue.iterator() not return elements in sorted order?</summary>

`PriorityQueue` only maintains the partial heap invariant (`parent <= children`), not total sorted order. Its iterator simply walks the backing `Object[]` from index `0` to `size - 1`, which is level-order traversal of the heap tree.

</details>

---

## 10. Quick Revise Card

- **Backing Structure:** 0-indexed binary min-heap in `Object[] queue`; parent `(i - 1) >>> 1`, children `2*i + 1`, `2*i + 2`.
- **Key Operations:** `offer`/`poll` $O(\log n)$; `peek` $O(1)$; bulk `heapify` $O(n)$; `remove(Object)`/`contains` $O(n)$.
- **Three Pitfalls:** (1) `(a, b) -> a - b` overflows; (2) enhanced `for` is NOT sorted; (3) `remove(Object)` is $O(n)$ (use lazy deletion).
- **60-Second Spoken Recap:** "`PriorityQueue` is an unbounded binary min-heap backed by an `Object[]`. `offer` and `poll` take $O(\log n)$, `peek` is $O(1)$, and bulk construction is $O(n)$ via bottom-up heapify. Because `remove(Object)` is $O(n)$ and there's no decrease-key, graph algorithms like Dijkstra use lazy deletion, and comparators must use `Integer.compare` to avoid overflow."
- **Flashcards:**
  - **Q:** What is the complexity of `PriorityQueue.remove(Object)`? **A:** $O(n)$.
  - **Q:** What is the complexity of `new PriorityQueue<>(list)`? **A:** $O(n)$ via bottom-up heapify.
  - **Q:** Does `PriorityQueue` allow `null`? **A:** No (`NullPointerException`).
  - **Q:** How do you create a max-heap of `Integer`? **A:** `new PriorityQueue<>(Comparator.reverseOrder())`.
  - **Q:** Why avoid `(a, b) -> a - b`? **A:** Signed 32-bit overflow (e.g., `Integer.MIN_VALUE - 1` wraps positive).

---

## 11. Further Reading

- [Oracle JDK 25 `PriorityQueue` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html)

---

**Navigation:** [<- Previous](./07-queue-and-deque-arraydeque.md) | [Module Index](./README.md) | [Next ->](./09-bitset.md)
