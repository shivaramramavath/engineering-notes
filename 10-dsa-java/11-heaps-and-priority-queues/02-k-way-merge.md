# K-Way Merge

> Merge $K$ sorted sequences of total length $N$ in $O(N \log K)$ time and $O(K)$ heap space by keeping only the current frontier element from each sequence in a min-heap.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Heap Fundamentals & Heapify](./00-heap-fundamentals-and-heapify.md), [Module 09: Linked Lists](../09-linked-lists/README.md) |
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
- **Definition:** Combining $K$ independently sorted arrays, linked lists, matrix rows, or pair combinations into a single sorted order using a min-heap of size at most $K$.
- **Problem-Statement Signals:**
  - *"Merge $K$ sorted arrays / linked lists"* -> push the head of each non-empty sequence into a min-heap.
  - *"Find the $K$-th smallest element in a row-sorted matrix"* -> treat each row as a sorted stream.
  - *"Find $K$ pairs with smallest sums from two sorted arrays"* -> treat each `nums1[i] + nums2[0..m-1]` as a sorted row.
  - *"Smallest range covering at least one element from each of $K$ lists"* -> track `currentMax` alongside the min-heap of $K$ active elements.

## 2. Core Idea & Intuition
At any moment, the next global minimum across $K$ sorted lists must be one of the **$K$ current heads**. Putting all $N$ elements into one heap would cost $O(N \log N)$, whereas keeping only the $K$ heads costs $O(\log K)$ per step!

```text
Lists:  L0: [1, 4, 5]   L1: [1, 3, 4]   L2: [2, 6]
Init heap: [(1, L0, 0), (1, L1, 0), (2, L2, 0)]   size = 3
  poll (1, L0, 0) -> out: 1 -> push (4, L0, 1)
  poll (1, L1, 0) -> out: 1 -> push (3, L1, 1)
  poll (2, L2, 0) -> out: 2 -> push (6, L2, 1)
  ...
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `PriorityQueue<int[]>` | Stores `[value, listIdx, elemIdx]` | $O(\log K)$ | Always use `Integer.compare(a[0], b[0])` |
| `dsa.Toolbox.ListNode` | Linked list node (`val`, `next`) | $O(1)$ per link | Guard against `null` lists before `offer()` |

## 4. The Template(s)
```java
// dsa/templates/KWayMergeTemplate.java
import java.util.PriorityQueue;

public class KWayMergeTemplate {
    public static int[] mergeKSortedArrays(int[][] arrays) {
        int total = 0;
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
        for (int i = 0; i < arrays.length; i++) {
            total += arrays[i].length;
            if (arrays[i].length > 0) {
                pq.offer(new int[]{arrays[i][0], i, 0});
            }
        }
        int[] res = new int[total];
        int idx = 0;
        while (!pq.isEmpty()) {
            int[] cur = pq.poll();
            res[idx++] = cur[0];
            int arrIdx = cur[1], nextIdx = cur[2] + 1;
            if (nextIdx < arrays[arrIdx].length) {
                pq.offer(new int[]{arrays[arrIdx][nextIdx], arrIdx, nextIdx});
            }
        }
        return res;
    }
}
```

## 5. Variations & How the Template Changes
- **Early Stop at $K$:** When only the $K$-th smallest element is needed, stop after $K$ `poll()` calls.
- **Row-Only Sorted vs Row-and-Column Sorted:** If only rows are sorted, you must push **all** $R$ row heads initially; if columns are also sorted, you only need `min(R, K)` row heads.
- **Range Tracking:** Maintain `curMax` updated on every `offer()`, and stop the moment any list runs out (since all $K$ lists must be represented).

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Full Merge** | $O(N \log K)$ | $O(K)$ | $N$ = total elements across $K$ lists |
| **Early Stop ($M$-th smallest)** | $O((K + M) \log K)$ | $O(K)$ | Stops after $M$ extractions |

## 7. Practice Problems

### Problem 1: Merge $K$ Sorted Arrays (`Easy` | Pattern: `K-Way Merge`)

**Statement:**  
Given `arrays`, an array of $k$ sorted integer arrays (each in non-decreasing order, possibly empty), merge them into a single sorted `int[]`.

**Examples:**
- **Example 1:** `arrays = [[1, 4, 5], [1, 3, 4], [2, 6]]` -> `[1, 1, 2, 3, 4, 4, 5, 6]`
- **Example 2:** `arrays = [[], [-5, 0], []]` -> `[-5, 0]`

**Constraints:**
- $0 \le k \le 10^4$, total elements $N \le 10^5$
- $-2^{31} \le \text{arrays}[i][j] \le 2^{31} - 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each array is already sorted; only its current front element can be the next global minimum.
2. **Data structure:** Min-heap of `[value, arrayIndex, elementIndex]`.
3. **Algorithm sketch:** Seed heap with index `0` of every non-empty array; repeatedly poll min and push the next element from the same array.

</details>

**Approach:**  
Compute the total output length upfront, seed the min-heap with the first element of each non-empty array, and advance the pointer for whichever array yielded the minimum.

```java
// dsa/problems/Heaps/MergeKSortedArrays.java
public static int[] mergeKSortedArrays(int[][] arrays) {
    int total = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
    for (int i = 0; i < arrays.length; i++) {
        total += arrays[i].length;
        if (arrays[i].length > 0) {
            pq.offer(new int[]{arrays[i][0], i, 0});
        }
    }
    int[] res = new int[total];
    int idx = 0;
    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        res[idx++] = cur[0];
        int arrIdx = cur[1], elemIdx = cur[2] + 1;
        if (elemIdx < arrays[arrIdx].length) {
            pq.offer(new int[]{arrays[arrIdx][elemIdx], arrIdx, elemIdx});
        }
    }
    return res;
}
```

**Dry Run:**  
`[[1, 4], [2, 3]]` -> heap `[(1,0,0), (2,1,0)]` -> poll `1`, push `(4,0,1)` -> poll `2`, push `(3,1,1)` -> poll `3` -> poll `4`. Result `[1, 2, 3, 4]`.

**Complexity:**
- **Time:** $O(N \log K)$ — each of the $N$ elements is offered and polled once.
- **Space:** $O(K)$ extra heap space (plus $O(N)$ for output).

**Edge Cases Checklist:**
- [x] `arrays` is empty or all subarrays are empty
- [x] `Integer.MIN_VALUE` / `Integer.MAX_VALUE` handled via `Integer.compare`

**Follow-Up Variations:**
- *External disk sort:* Same $K$-way merge with buffered I/O streams.

**Also Solve:** [Merge $K$ Sorted Linked Lists](#problem-2-merge-k-sorted-linked-lists-easy--pattern-listnode-k-way-merge)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~15 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Merge $K$ Sorted Linked Lists (`Easy` | Pattern: `ListNode K-Way Merge`)

> **See also:** LeetCode 23 — Merge k Sorted Lists

**Statement:**  
Given an array `lists` of $k$ sorted singly linked lists using `dsa.Toolbox.ListNode`, merge all nodes in-place into one sorted linked list and return its head.

**Examples:**
- **Example 1:** `lists = [1->4->5, 1->3->4, 2->6]` -> `1->1->2->3->4->4->5->6`
- **Example 2:** `lists = [null, -3->7]` -> `-3->7`

**Constraints:**
- $0 \le k \le 10^4$, total nodes $N \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** A `ListNode` already carries its own `next` pointer, so no `(listIdx, elemIdx)` tuple is needed!
2. **Data structure:** `PriorityQueue<ListNode>` ordered by `Integer.compare(a.val, b.val)` + a dummy head.
3. **Algorithm sketch:** Offer every non-null head; poll smallest `cur`, attach to `tail.next`, and if `cur.next != null`, offer `cur.next`.

</details>

**Approach:**  
Rewire existing `ListNode` pointers in-place using a dummy sentinel node so we allocate $O(1)$ nodes and $O(K)$ heap references.

```java
// dsa/problems/Heaps/MergeKLists.java
// Uses dsa.Toolbox.ListNode
public static ListNode mergeKLists(ListNode[] lists) {
    if (lists == null || lists.length == 0) return null;
    PriorityQueue<ListNode> pq = new PriorityQueue<>((a, b) -> Integer.compare(a.val, b.val));
    for (ListNode node : lists) {
        if (node != null) pq.offer(node);
    }
    ListNode dummy = new ListNode(0);
    ListNode tail = dummy;
    while (!pq.isEmpty()) {
        ListNode cur = pq.poll();
        tail.next = cur;
        tail = tail.next;
        if (cur.next != null) pq.offer(cur.next);
    }
    tail.next = null;
    return dummy.next;
}
```

**Dry Run:**  
`[1->4, 2->3]` -> heap `[1, 2]` -> poll `1`, `tail` at `1`, offer `4` -> poll `2`, `tail` at `2`, offer `3` -> poll `3` -> poll `4`.

**Complexity:**
- **Time:** $O(N \log K)$ — each node enters and leaves the heap once.
- **Space:** $O(K)$ — heap holds at most $K$ `ListNode` references.

**Edge Cases Checklist:**
- [x] `lists` is empty or contains `null` heads
- [x] `tail.next = null` ensures clean termination

**Follow-Up Variations:**
- *Divide-and-conquer pair merge:* Also $O(N \log K)$ time with $O(1)$ heap space (iterative bottom-up).

**Also Solve:** [Merge $K$ Sorted Arrays](#problem-1-merge-k-sorted-arrays-easy--pattern-k-way-merge)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~13 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: $K$-th Smallest Element in a Row-Sorted Matrix (`Medium` | Pattern: `K-Way Matrix Merge`)

**Statement:**  
Given a matrix of $R$ rows where each row is independently sorted in non-decreasing order (columns are **not** necessarily sorted), and an integer `k`, return the $k$-th smallest element across the entire matrix.

**Examples:**
- **Example 1:** `matrix = [[1, 5, 9], [2, 6, 10], [3, 7, 11]], k = 5` -> `6`
- **Example 2:** `matrix = [[1, 2], [1, 3]], k = 2` -> `1`

**Constraints:**
- $1 \le R \le 10^3$, total elements $\le 10^5$, $1 \le k \le \text{total elements}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Columns are NOT sorted, so any row `r` might hold the global minimum at `matrix[r][0]`.
2. **Data structure:** Min-heap of `[value, row, col]`.
3. **Algorithm sketch:** Push `(matrix[r][0], r, 0)` for **all** non-empty rows `0..R-1`, then pop `k` times, advancing `col + 1` each time.

</details>

**Approach:**  
Because columns are not guaranteed to be sorted, we cannot skip rows `r >= k`—we must seed all $R$ row heads. Stopping after $k$ extractions avoids processing the remaining elements.

```java
// dsa/problems/Heaps/KthSmallestRowSorted.java
public static int kthSmallestRowSorted(int[][] matrix, int k) {
    int rows = matrix.length;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
    for (int r = 0; r < rows; r++) {
        if (matrix[r].length > 0) {
            pq.offer(new int[]{matrix[r][0], r, 0});
        }
    }
    int ans = 0;
    for (int step = 0; step < k; step++) {
        int[] cur = pq.poll();
        ans = cur[0];
        int r = cur[1], c = cur[2] + 1;
        if (c < matrix[r].length) {
            pq.offer(new int[]{matrix[r][c], r, c});
        }
    }
    return ans;
}
```

**Dry Run:**  
`[[1, 2], [1, 3]], k = 2`:
- Seed `(1, 0, 0)` and `(1, 1, 0)`.
- Step 1: poll `(1, 0, 0)`, push `(2, 0, 1)`.
- Step 2: poll `(1, 1, 0)` -> `ans = 1`.

**Complexity:**
- **Time:** $O((R + K) \log R)$ — $R$ initial offers + $K$ poll/offer pairs.
- **Space:** $O(R)$ — at most one entry per row in the heap.

**Edge Cases Checklist:**
- [x] $1 \times 1$ matrix
- [x] Row `r >= k` having smaller values than row `0`

**Follow-Up Variations:**
- *Row AND column sorted matrix:* Only push `min(R, k)` rows, or use binary search on value range in $O(R \log(\max - \min))$.

**Also Solve:** [Binary Search in Matrices](../08-binary-search/03-binary-search-in-matrices.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~6 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: $K$ Pairs with Smallest Sums (`Medium` | Pattern: `Frontier K-Way Merge`)

> **See also:** LeetCode 373 — Find K Pairs with Smallest Sums

**Statement:**  
Given two sorted integer arrays `nums1` and `nums2` (non-decreasing) and an integer `k`, return up to `k` pairs `[nums1[i], nums2[j]]` with the smallest sums `nums1[i] + nums2[j]`.

**Examples:**
- **Example 1:** `nums1 = [1, 7, 11], nums2 = [2, 4, 6], k = 3` -> `[[1, 2], [1, 4], [1, 6]]`
- **Example 2:** `nums1 = [1, 2], nums2 = [3], k = 5` -> `[[1, 3], [2, 3]]`

**Constraints:**
- $0 \le \text{nums1.length}, \text{nums2.length} \le 10^5$, $1 \le k \le 10^4$
- $-10^9 \le \text{nums1}[i], \text{nums2}[j] \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Each fixed `i` in `nums1` defines a sorted row `[(i, 0), (i, 1), ..., (i, m-1)]`.
2. **Data structure:** Min-heap of `[i, j]` ordered by `Long.compare((long) nums1[i] + nums2[j], ...)`.
3. **Algorithm sketch:** Push `(i, 0)` for `i = 0 .. min(k, nums1.length) - 1`. When `(i, j)` is polled, push `(i, j + 1)` only—no `visited` set needed!

</details>

**Approach:**  
Pushing only `(i, 0)` initially and advancing only `j + 1` guarantees every pair `(i, j)` is generated by a unique parent `(i, j - 1)`, eliminating duplicates and keeping heap size $\le \min(k, n_1)$.

```java
// dsa/problems/Heaps/KSmallestPairs.java
public static List<int[]> kSmallestPairs(int[] nums1, int[] nums2, int k) {
    List<int[]> res = new ArrayList<>();
    if (nums1.length == 0 || nums2.length == 0 || k <= 0) return res;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> {
        long sa = (long) nums1[a[0]] + nums2[a[1]];
        long sb = (long) nums1[b[0]] + nums2[b[1]];
        return Long.compare(sa, sb);
    });
    int limit = Math.min(k, nums1.length);
    for (int i = 0; i < limit; i++) {
        pq.offer(new int[]{i, 0});
    }
    while (k > 0 && !pq.isEmpty()) {
        int[] cur = pq.poll();
        int i = cur[0], j = cur[1];
        res.add(new int[]{nums1[i], nums2[j]});
        k--;
        if (j + 1 < nums2.length) {
            pq.offer(new int[]{i, j + 1});
        }
    }
    return res;
}
```

**Dry Run:**  
`nums1 = [1, 7, 11], nums2 = [2, 4, 6], k = 3`:
- Init: `(0,0)` sum 3, `(1,0)` sum 9, `(2,0)` sum 13.
- Poll `(0,0)` -> `[1,2]`, push `(0,1)` sum 5.
- Poll `(0,1)` -> `[1,4]`, push `(0,2)` sum 7.
- Poll `(0,2)` -> `[1,6]`.

**Complexity:**
- **Time:** $O(K \log(\min(K, N_1)))$ — at most $\min(K, N_1)$ initial pushes and $K$ extractions.
- **Space:** $O(\min(K, N_1))$ — heap size.

**Edge Cases Checklist:**
- [x] `k > nums1.length * nums2.length`
- [x] Empty `nums1` or `nums2`
- [x] `long` sum prevents overflow when `nums1[i] + nums2[j]` exceeds `Integer.MAX_VALUE`

**Follow-Up Variations:**
- *Only the $K$-th smallest pair sum:* Binary search on the sum value in $O((N_1 + N_2) \log(\text{range}))$.

**Also Solve:** [$K$-th Smallest Element in a Row-Sorted Matrix](#problem-3-k-th-smallest-element-in-a-row-sorted-matrix-medium--pattern-k-way-matrix-merge)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Smallest Range Covering All $K$ Lists (`Hard` | Pattern: `K-Way Window Range`)

> **See also:** LeetCode 632 — Smallest Range Covering Elements from K Lists

**Statement:**  
Given $k$ non-empty sorted lists of integers, find the smallest closed interval `[a, b]` such that every list contains at least one number in `[a, b]`. Range `[a, b]` is smaller than `[c, d]` if `b - a < d - c`, or if `b - a == d - c` and `a < c`.

**Examples:**
- **Example 1:** `lists = [[4, 10, 15, 24, 26], [0, 9, 12, 20], [5, 18, 22, 30]]` -> `[20, 24]`
- **Example 2:** `lists = [[1, 2, 3], [1, 2, 3], [1, 2, 3]]` -> `[1, 1]`

**Constraints:**
- $1 \le k \le 3500$, total elements $N \le 10^5$
- $-10^5 \le \text{val} \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** With one active element from each of the $K$ lists, the covering range is `[minActive, maxActive]`.
2. **Data structure:** Min-heap of `[val, listIdx, elemIdx]` + `int curMax`.
3. **Algorithm sketch:** Update best `[val, curMax]` on each poll, then advance the list that yielded the minimum (shrinking the left end is the only way to improve the range). Stop when that list ends.

</details>

**Approach:**  
Maintaining one element per list in the min-heap gives `minActive = pq.peek()[0]` and `maxActive = curMax`. Polling `minActive` and pushing the next element from its list (updating `curMax`) is the only move that can tighten `[minActive, maxActive]`. Once any list is exhausted, no further valid $K$-list cover exists.

```java
// dsa/problems/Heaps/SmallestRange.java
public static int[] smallestRange(List<List<Integer>> lists) {
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
    int curMax = Integer.MIN_VALUE;
    for (int i = 0; i < lists.size(); i++) {
        int val = lists.get(i).get(0);
        pq.offer(new int[]{val, i, 0});
        curMax = Math.max(curMax, val);
    }
    int bestLo = 0, bestHi = Integer.MAX_VALUE;
    long bestSpan = Long.MAX_VALUE;

    while (pq.size() == lists.size()) {
        int[] cur = pq.poll();
        int val = cur[0], listIdx = cur[1], elemIdx = cur[2];
        long span = (long) curMax - val;
        if (span < bestSpan || (span == bestSpan && val < bestLo)) {
            bestSpan = span;
            bestLo = val;
            bestHi = curMax;
        }
        if (elemIdx + 1 < lists.get(listIdx).size()) {
            int nextVal = lists.get(listIdx).get(elemIdx + 1);
            pq.offer(new int[]{nextVal, listIdx, elemIdx + 1});
            curMax = Math.max(curMax, nextVal);
        } else {
            break;
        }
    }
    return new int[]{bestLo, bestHi};
}
```

**Dry Run:**  
`[[4,10,15,24,26], [0,9,12,20], [5,18,22,30]]`:
- Init: `{0, 4, 5}`, `curMax = 5`, span `[0, 5]`.
- Advance `0 -> 9`: `{4, 5, 9}`, `curMax = 9`, span `[4, 9]`.
- ... Eventually `{20, 22, 24}`, `curMax = 24`, span `[20, 24]` (length 4).

**Complexity:**
- **Time:** $O(N \log K)$ — each element enters and leaves the size-$K$ heap at most once.
- **Space:** $O(K)$ — heap holds $K$ tuples.

**Edge Cases Checklist:**
- [x] Single list ($K = 1$) returns `[first, first]`
- [x] `long span = (long) curMax - val` avoids overflow on negative/positive extremes

**Follow-Up Variations:**
- *Sliding window alternative:* Merge all `(val, listIdx)` into one sorted list and run a two-pointer window covering all $K$ IDs in $O(N \log N)$.

**Also Solve:** [Sliding Window Minimum/Maximum](../10-stacks-and-queues/README.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~18 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Skipping rows `r >= k` when columns aren't sorted | Wrong $K$-th smallest in row-sorted matrix | Push all $R$ row heads unless columns are also sorted |
| Pushing `(i+1, j)` and `(i, j+1)` in `kSmallestPairs` | Duplicate pairs in output | Seed `(i, 0)` for all `i < min(k, n1)` and only push `(i, j+1)` |
| Forgetting `tail.next = null` in `mergeKLists` | Cycle or trailing nodes | Explicitly terminate `tail.next = null` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is $K$-way merge $O(N \log K)$ instead of $O(N \log N)$?</summary>

At most one element per sequence is in the heap at any time, so the heap size is bounded by $K$. Each of the $N$ elements is offered and polled once, costing $O(\log K)$ per element for $O(N \log K)$ total.

</details>

<details>
<summary>2. In `kSmallestPairs`, why don't we need a `visited` set if we seed `(i, 0)`?</summary>

Each pair `(i, j)` with `j > 0` has a single unique predecessor `(i, j - 1)` because we only ever increment `j` (never `i`) after polling. Thus no `(i, j)` can ever be pushed twice.

</details>

## 10. Quick Revise Card
- **Recognise:** Merge $K$ sorted sequences, $K$-th smallest across rows, or smallest range across $K$ lists.
- **Core Template (~10 lines):**
```java
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
for (int i = 0; i < lists.length; i++)
    if (lists[i].length > 0) pq.offer(new int[]{lists[i][0], i, 0});
while (!pq.isEmpty()) {
    int[] cur = pq.poll();
    // process cur[0], then push lists[cur[1]][cur[2] + 1] if in bounds
}
```
- **Complexity:** Time $O(N \log K)$ | Space $O(K)$
- **Three Pitfalls:** (1) `null` lists in `mergeKLists`, (2) skipping rows when columns are unsorted, (3) duplicate pairs without row-head frontier.
- **60-Second Spoken Recap:** "$K$-way merge keeps one active head per sorted sequence in a size-$K$ min-heap. Polling the global minimum and advancing only that sequence's pointer processes $N$ elements in $O(N \log K)$ time and $O(K)$ space."
- **Flashcards:**
  - **Q1:** Heap size during $K$-way merge? **A1:** At most $K$.
  - **Q2:** Time complexity to merge $K$ sorted lists of total size $N$? **A2:** $O(N \log K)$.
  - **Q3:** Extra state needed for Smallest Range across $K$ lists? **A3:** Running `curMax` of elements currently in the heap.
  - **Q4:** Can we skip rows `r >= k` if only rows are sorted? **A4:** No, only if columns are also sorted.
  - **Q5:** How to avoid overflow in `nums1[i] + nums2[j]`? **A5:** Cast to `long` and use `Long.compare`.

## 11. Further Reading
- [Official Oracle JDK Docs — `PriorityQueue`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html)

---

**Navigation:** [<- Previous](./01-top-k-patterns.md) | [Module Index](./README.md) | [Next ->](./03-two-heaps-and-running-median.md)
