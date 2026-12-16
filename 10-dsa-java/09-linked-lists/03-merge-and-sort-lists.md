# 03 — Merge & Sort Lists

> Sort and combine linked lists in-place by splicing pointers—from two-way merge and $O(1)$-space bottom-up merge sort to $k$-way min-heap merging.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Linked List Basics & Dummy Nodes](./00-linked-list-basics-and-dummy-nodes.md), [Module 07: Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md) |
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
- **Definition:** Linked lists lack random access ($O(1)$ indexing), which makes quicksort awkward, but excel at **merge sort** because merging two sorted chains takes $O(1)$ extra space (just pointer relinking, no auxiliary array!).
- **Problem-Statement Signals:**
  - *Combine two or $k$ sorted lists* -> two-way dummy-tail merge or `PriorityQueue<ListNode>` / divide-and-conquer.
  - *Sort an arbitrary linked list in $O(N \log N)$ time and $O(1)$ space* -> bottom-up iterative merge sort.
  - *Sort a small fixed alphabet of values (e.g. `0, 1, 2`)* -> multi-bucket dummy heads in $O(N)$ time.

## 2. Core Idea & Intuition
In **bottom-up merge sort**, we avoid recursion's $O(\log N)$ stack frames by merging pairs of sublists of size `1`, then `2`, then `4`, ..., doubling `size <<= 1` until `size >= n`:

```text
size = 1:  [4] [2]  [1] [3]  ──merge──>  [2 -> 4]  [1 -> 3]
size = 2:  [2 -> 4] [1 -> 3] ──merge──>  [1 -> 2 -> 3 -> 4]
```

Each pass uses two helpers: `split(head, size)` cuts off `size` nodes and returns the remainder, and `mergeInto(l1, l2, prev)` splices the merged pair after `prev` and returns the new tail.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `PriorityQueue<ListNode>` | $k$-way merge min-heap | $O(\log k)$ `offer`/`poll` | Never use `(a, b) -> a.val - b.val` (overflows!); use `Integer.compare(a.val, b.val)` |
| `dsa.Toolbox.ListNode` | Singly linked node (`val`, `next`) | $O(1)$ splice | Always `head.next = null` when splitting a sublist |

## 4. The Template(s)
```java
// dsa/templates/MergeTwoListsTemplate.java
import dsa.Toolbox.ListNode;

public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0);
    ListNode tail = dummy;
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) {
            tail.next = l1;
            l1 = l1.next;
        } else {
            tail.next = l2;
            l2 = l2.next;
        }
        tail = tail.next;
    }
    tail.next = (l1 != null) ? l1 : l2;
    return dummy.next;
}
```

## 5. Variations & How the Template Changes
- **Top-Down vs Bottom-Up Merge Sort:** Top-down splits at the middle with slow/fast pointers and recurses ($O(\log N)$ stack space). Bottom-up doubles `size` iteratively ($O(1)$ space).
- **$k$-Way Merge (`PriorityQueue` vs Pairwise D&C):** Min-heap holds at most $k$ heads ($O(k)$ space, $O(N \log k)$ time). Pairwise divide-and-conquer merges pairs of lists in $\lceil \log_2 k \rceil$ rounds ($O(1)$ space iteratively, $O(N \log k)$ time).

## 6. Complexity Analysis
| Algorithm | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Two-Way Merge** | $O(N + M)$ | $O(1)$ | Splices existing nodes |
| **Insertion Sort** | $O(N^2)$ | $O(1)$ | $O(N)$ best case on already-sorted input |
| **Bottom-Up Merge Sort** | $O(N \log N)$ | $O(1)$ | Strictly $O(1)$ auxiliary space |
| **$k$-Way Min-Heap Merge** | $O(N \log k)$ | $O(k)$ | $N$ = total nodes across all $k$ lists |

---

## 7. Practice Problems

### Problem 1: Merge Two Sorted Lists (`Easy` | Pattern: `Dummy Head + Two-Way Merge`)

> **See also:** LeetCode 21 (Merge Two Sorted Lists)

**Statement:**  
Given the heads `l1` and `l2` of two singly linked lists sorted in non-decreasing order, merge them into a single sorted linked list by splicing together the existing nodes. Return the head of the merged list.

**Examples:**
- **Example 1:** `l1 = [1, 2, 4], l2 = [1, 3, 4]` -> `[1, 1, 2, 3, 4, 4]` (*Explanation: Nodes are interleaved in non-decreasing order.*)
- **Example 2:** `l1 = [], l2 = [0]` -> `[0]` (*Explanation: Empty list merges cleanly.*)

**Constraints:**
- $0 \le |l_1|, |l_2| \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Both inputs are already sorted; pick the smaller front node at each step.
2. **Data structure:** `dummy` + `tail` pointer.
3. **Algorithm sketch:** While both `l1` and `l2` are non-null, attach the smaller one to `tail.next` and advance. Afterward attach whichever list remains.

</details>

**Approach:**  
Because `tail.next = (l1 != null) ? l1 : l2;` attaches the entire remaining suffix in $O(1)$, we do not need to drain the leftover list node by node.

```java
// dsa/linkedlists/Note03Test.java — mergeTwoLists
public static ListNode mergeTwoLists(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0);
    ListNode tail = dummy;
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) {
            tail.next = l1;
            l1 = l1.next;
        } else {
            tail.next = l2;
            l2 = l2.next;
        }
        tail = tail.next;
    }
    tail.next = (l1 != null) ? l1 : l2;
    return dummy.next;
}
```

**Dry Run:**  
`l1 = [1, 4]`, `l2 = [2, 3]`:
1. `1 <= 2`: attach `1`, `l1 = [4]`.
2. `4 > 2`: attach `2`, `l2 = [3]`.
3. `4 > 3`: attach `3`, `l2 = null`.
4. `l2 == null`, attach remaining `l1` (`4`). Return `[1, 2, 3, 4]`.

**Complexity:**
- **Time:** $O(|l_1| + |l_2|)$ — each node is visited once.
- **Space:** $O(1)$ — no new nodes allocated.

**Edge Cases Checklist:**
- [x] One or both lists empty
- [x] Equal values (`<=` preserves stability)

**Follow-Up Variations:**
- *Merge $k$ sorted lists:* See [Problem 5](#problem-5-merge-k-sorted-lists-hard--pattern-min-heap--divide-and-conquer-merge).

**Also Solve:** [Problem 4: Sort Linked List ($O(n \log n)$, $O(1)$ Space)](#problem-4-sort-linked-list-in-on-log-n-time-and-o1-space-medium--pattern-bottom-up-merge-sort)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $2 \times 10^5$ total nodes, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Insertion Sort on a Linked List (`Medium` | Pattern: `Sorted Prefix + Pointer Insertion`)

> **See also:** LeetCode 147 (Insertion Sort List)

**Statement:**  
Given the `head` of a singly linked list, sort the list using **insertion sort** in-place and return the sorted head.

**Examples:**
- **Example 1:** `head = [4, 2, 1, 3]` -> `[1, 2, 3, 4]`
- **Example 2:** `head = [-1, 5, 3, 4, 0]` -> `[-1, 0, 3, 4, 5]`

**Constraints:**
- $0 \le n \le 5{,}000$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Build a sorted prefix starting from an empty `dummy` list, inserting one node at a time.
2. **Data structure:** `dummy` node (note: `dummy.next` starts as `null`, **not** `head`!).
3. **Algorithm sketch:** For each `cur` in the unsorted suffix, save `next = cur.next`, scan `prev` from `dummy` until `prev.next == null || prev.next.val >= cur.val`, and splice `cur` after `prev`.

</details>

**Approach:**  
Starting with `dummy.next = null` keeps the sorted prefix cleanly separated from the unsorted suffix. For each node `cur`, we find its insertion predecessor `prev` in the sorted prefix and splice `cur` in $O(1)$ without shifting elements.

```java
// dsa/linkedlists/Note03Test.java — insertionSortList
public static ListNode insertionSortList(ListNode head) {
    ListNode dummy = new ListNode(Integer.MIN_VALUE);
    ListNode cur = head;
    while (cur != null) {
        ListNode next = cur.next;
        ListNode prev = dummy;
        while (prev.next != null && prev.next.val < cur.val) {
            prev = prev.next;
        }
        cur.next = prev.next;
        prev.next = cur;
        cur = next;
    }
    return dummy.next;
}
```

**Dry Run:**  
Input `[4, 2, 1]`:
1. `cur = 4`: `dummy -> 4 -> null`.
2. `cur = 2`: `prev = dummy`, `2 < 4` -> `dummy -> 2 -> 4 -> null`.
3. `cur = 1`: `prev = dummy`, `1 < 2` -> `dummy -> 1 -> 2 -> 4 -> null`.

**Complexity:**
- **Time:** $O(N^2)$ worst case (reverse-sorted input), $O(N)$ if we cache `lastSorted` and skip scanning when `cur.val >= lastSorted.val` on already-sorted input.
- **Space:** $O(1)$ — constant pointers.

**Edge Cases Checklist:**
- [x] Empty / single-node list
- [x] `Integer.MIN_VALUE` in input (safe because `dummy.val` is never compared—we only compare `prev.next.val`)

**Follow-Up Variations:**
- *Need $O(N \log N)$ for $N = 10^5$:* Use Bottom-Up Merge Sort ([Problem 4](#problem-4-sort-linked-list-in-on-log-n-time-and-o1-space-medium--pattern-bottom-up-merge-sort)).

**Also Solve:** [Problem 4: Sort Linked List](#problem-4-sort-linked-list-in-on-log-n-time-and-o1-space-medium--pattern-bottom-up-merge-sort)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~22 ms` at $N=5{,}000$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Sort a List of 0s, 1s, and 2s (`Medium` | Pattern: `Three-Bucket Dummy Heads`)

**Statement:**  
Given the `head` of a singly linked list whose node values are strictly from `{0, 1, 2}`, sort the list in non-decreasing order in a single pass and $O(1)$ space by relinking nodes (do not overwrite `.val` fields).

**Examples:**
- **Example 1:** `head = [2, 1, 0, 2, 1, 0]` -> `[0, 0, 1, 1, 2, 2]`
- **Example 2:** `head = [2, 2, 0, 0]` -> `[0, 0, 2, 2]` (*Explanation: Empty `1`-bucket is skipped cleanly.*)

**Constraints:**
- $0 \le n \le 10^5$
- $\text{node.val} \in \{0, 1, 2\}$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Only 3 distinct keys -> counting sort by relinking into 3 chains.
2. **Data structure:** Three dummy heads (`zeroD`, `oneD`, `twoD`) and three tails (`z`, `o`, `t`).
3. **Algorithm sketch:** Detach each node and append to its bucket tail. Stitch `o.next = twoD.next; z.next = oneD.next;` and return `zeroD.next`.

</details>

**Approach:**  
Stitching `o.next = twoD.next` **before** `z.next = oneD.next` handles an empty `1`-bucket automatically: if `oneD.next` was `null`, `o == oneD`, so `o.next = twoD.next` sets `oneD.next = twoD.next`, and then `z.next = oneD.next` links `0`s directly to `2`s!

```java
// dsa/linkedlists/Note03Test.java — sortZeroOneTwo
public static ListNode sortZeroOneTwo(ListNode head) {
    ListNode zeroD = new ListNode(0), oneD = new ListNode(0), twoD = new ListNode(0);
    ListNode z = zeroD, o = oneD, t = twoD;
    ListNode cur = head;
    while (cur != null) {
        ListNode next = cur.next;
        cur.next = null;
        if (cur.val == 0) {
            z.next = cur; z = cur;
        } else if (cur.val == 1) {
            o.next = cur; o = cur;
        } else {
            t.next = cur; t = cur;
        }
        cur = next;
    }
    o.next = twoD.next;
    z.next = oneD.next;
    return zeroD.next;
}
```

**Dry Run:**  
Input `[2, 0]`:
1. `2` -> `twoD -> 2`.
2. `0` -> `zeroD -> 0`. `oneD -> null` (`o == oneD`).
3. `o.next = twoD.next` (`oneD.next = 2`).
4. `z.next = oneD.next` (`0.next = 2`).
5. Return `zeroD.next` = `[0, 2]`.

**Complexity:**
- **Time:** $O(N)$ — single pass.
- **Space:** $O(1)$ — three dummy nodes.

**Edge Cases Checklist:**
- [x] Any subset of `{0, 1, 2}` missing
- [x] Empty list -> `null`

**Follow-Up Variations:**
- *Arbitrary pivot partition:* See [Note 00, Problem 5](./00-linked-list-basics-and-dummy-nodes.md#problem-5-partition-list-around-pivot-hard--pattern-dual-dummy-heads).

**Also Solve:** [Note 00, Problem 5: Partition List Around Pivot](./00-linked-list-basics-and-dummy-nodes.md#problem-5-partition-list-around-pivot-hard--pattern-dual-dummy-heads)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Sort Linked List in $O(n \log n)$ Time and $O(1)$ Space (`Medium` | Pattern: `Bottom-Up Merge Sort`)

> **See also:** LeetCode 148 (Sort List)

**Statement:**  
Given the `head` of an arbitrary singly linked list, sort it in non-decreasing order in $O(n \log n)$ worst-case time and **$O(1)$ auxiliary space** (no recursion stack).

**Examples:**
- **Example 1:** `head = [4, 2, 1, 3]` -> `[1, 2, 3, 4]`
- **Example 2:** `head = [-1, 5, 3, 4, 0]` -> `[-1, 0, 3, 4, 5]`

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Top-down merge sort uses $O(\log n)$ recursion stack; we need $O(1)$ space.
2. **Data structure:** Iterative `size = 1, 2, 4, ...` doubling loop + `split` + `mergeInto`.
3. **Algorithm sketch:** Count length `n`. For each `size`, walk `cur = dummy.next`, split `left` (of `size`), split `right` (of `size`), merge `left` and `right` onto `prev`, and advance `prev` to the merged tail.

</details>

**Approach:**  
Bottom-up merge sort runs $\lceil \log_2 n \rceil$ passes. In each pass, `split(head, size)` walks `size - 1` steps, severs `head.next = null`, and returns the remainder. `mergeInto(l1, l2, prev)` merges the two sublists onto `prev` and walks to the end of the merged segment so the next pair attaches seamlessly.

```java
// dsa/linkedlists/Note03Test.java — sortList
public static ListNode sortList(ListNode head) {
    if (head == null || head.next == null) return head;
    int n = 0;
    for (ListNode cur = head; cur != null; cur = cur.next) n++;

    ListNode dummy = new ListNode(0, head);
    for (int size = 1; size < n; size <<= 1) {
        ListNode prev = dummy;
        ListNode cur = dummy.next;
        while (cur != null) {
            ListNode left = cur;
            ListNode right = split(left, size);
            cur = split(right, size);
            prev = mergeInto(left, right, prev);
        }
    }
    return dummy.next;
}

private static ListNode split(ListNode head, int size) {
    if (head == null) return null;
    for (int i = 1; i < size && head.next != null; i++) {
        head = head.next;
    }
    ListNode second = head.next;
    head.next = null;
    return second;
}

private static ListNode mergeInto(ListNode l1, ListNode l2, ListNode prev) {
    ListNode cur = prev;
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) {
            cur.next = l1; l1 = l1.next;
        } else {
            cur.next = l2; l2 = l2.next;
        }
        cur = cur.next;
    }
    cur.next = (l1 != null) ? l1 : l2;
    while (cur.next != null) cur = cur.next;
    return cur;
}
```

**Dry Run:**  
Input `[4, 2, 1, 3]`, `n = 4`:
1. `size = 1`: merges `(4, 2) -> [2, 4]` and `(1, 3) -> [1, 3]`. List is `[2, 4, 1, 3]`.
2. `size = 2`: merges `([2, 4], [1, 3]) -> [1, 2, 3, 4]`.
3. `size = 4` (`>= n`): loop ends, return `[1, 2, 3, 4]`.

**Complexity:**
- **Time:** $O(N \log N)$ — $\lceil \log_2 N \rceil$ passes, each touching $N$ nodes.
- **Space:** $O(1)$ — no recursion, constant pointers.

**Edge Cases Checklist:**
- [x] Empty / single node
- [x] Non-power-of-two length (`right` shorter than `size` or `null`)

**Follow-Up Variations:**
- *Top-down merge sort:* Simpler to write in interviews if $O(\log N)$ stack space is acceptable.

**Also Solve:** [Problem 5: Merge $k$ Sorted Lists](#problem-5-merge-k-sorted-lists-hard--pattern-min-heap--divide-and-conquer-merge)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~17 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Merge $k$ Sorted Lists (`Hard` | Pattern: `Min-Heap / Divide-and-Conquer Merge`)

> **See also:** LeetCode 23 (Merge k Sorted Lists)

**Statement:**  
Given an array `lists` of $k$ singly linked lists, where each list is sorted in non-decreasing order, merge all $k$ lists into one sorted linked list and return its head.

**Examples:**
- **Example 1:** `lists = [[1, 4, 5], [1, 3, 4], [2, 6]]` -> `[1, 1, 2, 3, 4, 4, 5, 6]`
- **Example 2:** `lists = [null, null]` -> `[]`

**Constraints:**
- $0 \le k \le 10^4$
- Total number of nodes $N \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Merging lists one-by-one into an accumulator takes $O(Nk)$ time; we want $O(N \log k)$.
2. **Data structure:** `PriorityQueue<ListNode>` ordered by `Integer.compare(a.val, b.val)`.
3. **Algorithm sketch:** Push the non-null head of each list into the min-heap. Repeatedly `poll()` the smallest node `min`, attach it to `tail`, and if `min.next != null`, `offer(min.next)`.

</details>

**Approach:**  
The min-heap holds at most one active node per list ($k$ nodes total). Each of the $N$ nodes is offered and polled once, giving $O(N \log k)$ time and $O(k)$ space.

```java
// dsa/linkedlists/Note03Test.java — mergeKLists
public static ListNode mergeKLists(ListNode[] lists) {
    if (lists == null || lists.length == 0) return null;
    PriorityQueue<ListNode> pq = new PriorityQueue<>(
            lists.length, (a, b) -> Integer.compare(a.val, b.val));
    for (ListNode node : lists) {
        if (node != null) pq.offer(node);
    }
    ListNode dummy = new ListNode(0);
    ListNode tail = dummy;
    while (!pq.isEmpty()) {
        ListNode min = pq.poll();
        tail.next = min;
        tail = min;
        if (min.next != null) pq.offer(min.next);
    }
    return dummy.next;
}
```

**Dry Run:**  
`[[1, 4], [1, 3], [2, 6]]`:
1. Heap initially: `{1(L0), 1(L1), 2(L2)}`.
2. Poll `1(L0)` -> attach `1`, offer `4(L0)`.
3. Poll `1(L1)` -> attach `1`, offer `3(L1)`.
4. Poll `2(L2)` -> attach `2`, offer `6(L2)`.
5. Continue until heap empty -> `[1, 1, 2, 3, 4, 6]`.

**Complexity:**
- **Time:** $O(N \log k)$ — $N$ heap operations of size $\le k$.
- **Space:** $O(k)$ — heap capacity. (Iterative pairwise divide-and-conquer achieves $O(1)$ space.)

**Edge Cases Checklist:**
- [x] Empty `lists` array or all elements `null`
- [x] Extreme `Integer.MIN_VALUE` / `Integer.MAX_VALUE` values (`Integer.compare` avoids subtraction overflow)

**Follow-Up Variations:**
- *O(1) space requirement:* Merge pairs `(lists[0], lists[1])`, `(lists[2], lists[3])`, ... in rounds, halving the number of lists each round.

**Also Solve:** [Problem 1: Merge Two Sorted Lists](#problem-1-merge-two-sorted-lists-easy--pattern-dummy-head--two-way-merge)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~7 ms` at $N=10^5, k=10^3$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| `(a, b) -> a.val - b.val` in `PriorityQueue` | Wrong order when `a.val < 0` and `b.val > 0` overflows `int` | Use `Integer.compare(a.val, b.val)` |
| Passing `null` into `PriorityQueue.offer(null)` | `NullPointerException` | Guard with `if (node != null)` |
| Forgetting `head.next = null` in `split` | Cycles or infinite loops during merge sort | Always sever `head.next = null` after `ListNode second = head.next;` |
| Setting `dummy.next = head` in `insertionSortList` | Original list stays attached behind sorted nodes | Initialize `ListNode dummy = new ListNode(Integer.MIN_VALUE);` with `dummy.next == null` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is Merge Sort preferred over Quicksort for singly linked lists?</summary>

Merge sort accesses elements sequentially and merges in $O(1)$ extra space via pointer relinking. Quicksort relies on random-access swaps and cache-friendly partitioning; on a singly linked list it cannot walk backward and degrades to $O(N^2)$ on sorted inputs without random pivot selection.

</details>

<details>
<summary>2. Compare `PriorityQueue` vs Divide-and-Conquer for merging $k$ sorted lists.</summary>

Both run in $O(N \log k)$ time. `PriorityQueue` is simpler and streams well when lists arrive dynamically, using $O(k)$ space. Pairwise divide-and-conquer uses $O(1)$ extra space iteratively and often has lower constant-factor overhead.

</details>

## 10. Quick Revise Card
- **Recognise:** Combine sorted lists or sort a list in $O(N \log N)$ / $O(1)$ space.
- **Core Template (~10 lines):**
```java
ListNode dummy = new ListNode(0), tail = dummy;
while (l1 != null && l2 != null) {
    if (l1.val <= l2.val) { tail.next = l1; l1 = l1.next; }
    else { tail.next = l2; l2 = l2.next; }
    tail = tail.next;
}
tail.next = (l1 != null) ? l1 : l2;
return dummy.next;
```
- **Complexity:** Merge Sort Time $O(N \log N)$ | Bottom-up Space $O(1)$ | $k$-Way Time $O(N \log k)$
- **Three Pitfalls:** (1) Comparator subtraction overflow (2) Offering `null` to `PriorityQueue` (3) Not severing `head.next = null` when splitting.
- **60-Second Spoken Recap:** "Linked lists merge in $O(1)$ space by relinking pointers. Bottom-up merge sort doubles chunk size `1, 2, 4, ...` in $O(N \log N)$ time and $O(1)$ space. For $k$ sorted lists, a `PriorityQueue` with `Integer.compare` merges $N$ total nodes in $O(N \log k)$ time."
- **Flashcards:**
  - **Q1:** Why use `Integer.compare(a.val, b.val)` instead of `a.val - b.val`? **A1:** Subtraction overflows on large negative/positive `int` values.
  - **Q2:** What is the space complexity of bottom-up merge sort on a linked list? **A2:** $O(1)$.
  - **Q3:** What is the space complexity of top-down merge sort on a linked list? **A3:** $O(\log N)$ due to recursion stack.
  - **Q4:** How do you stitch `0`, `1`, `2` buckets if the `1` bucket may be empty? **A4:** Set `o.next = twoD.next;` first, then `z.next = oneD.next;`.
  - **Q5:** What is the time complexity of merging $k$ sorted lists of total size $N$? **A5:** $O(N \log k)$.

## 11. Further Reading
- [00: Linked List Basics & Dummy Nodes](./00-linked-list-basics-and-dummy-nodes.md)
- [04: Two-Pointer Techniques on Lists](./04-two-pointer-techniques-on-lists.md)

---

**Navigation:** [<- Previous](./02-cycle-detection-and-floyd.md) | [Module Index](./README.md) | [Next ->](./04-two-pointer-techniques-on-lists.md)
