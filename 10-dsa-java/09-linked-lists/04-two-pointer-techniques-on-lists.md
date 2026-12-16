# 04 — Two-Pointer Techniques on Lists

> Use slow/fast pointers, fixed-gap offsets, path-equalizing swaps, and tail-to-head cycle closures to solve structural list problems in a single pass and $O(1)$ space.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Linked List Basics & Dummy Nodes](./00-linked-list-basics-and-dummy-nodes.md), [01: Reversal Patterns](./01-reversal-patterns.md) |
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
- **Definition:** Because singly linked lists cannot index from the back (`arr[n - k]`) or jump to `arr[n / 2]`, two pointers moving at different speeds or with a fixed offset let us locate relative positions in one pass and $O(1)$ space.
- **Problem-Statement Signals:**
  - *Find the middle node or split a list in half* -> `slow` (+1) / `fast` (+2).
  - *Find or delete the $k$-th node from the end in one pass* -> fixed gap of $k$ steps between `fast` and `slow`.
  - *Find where two Y-shaped lists merge* -> path equalization (`a` switches to `headB` at `null`, `b` switches to `headA`).
  - *Rotate or fold a list* -> locate cut point via length or middle, then rewire.

## 2. Core Idea & Intuition
1. **Middle Node Parity:**
   - `while (fast != null && fast.next != null)` stops `slow` at index $\lfloor n / 2 \rfloor$ (**second middle** on even length: `[1,2,3,4] -> 3`).
   - `while (fast.next != null && fast.next.next != null)` stops `slow` at index $\lfloor (n - 1) / 2 \rfloor$ (**left middle** on even length: `[1,2,3,4] -> 2`), which is ideal when splitting a list into two halves (`slow.next = null`).
2. **Intersection Path Equalization:**
   ```text
   List A:  a1 -> a2 ──┐
                       v
                       c1 -> c2 -> null
                       ^
   List B:  b1 -> b2 -> b3
   ```
   Walking `A + B` and `B + A` means both pointers travel exact length $|A| + |B|$ and therefore arrive at `c1` (or `null` if disjoint) simultaneously.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `dsa.Toolbox.ListNode` | Singly linked node (`val`, `next`) | $O(1)$ | Check `a == b` by reference, never `a.val == b.val` |
| `HashSet<ListNode>` | Alternative $O(N)$ space intersection check | $O(1)$ avg | Fails $O(1)$ space requirement |

## 4. The Template(s)
```java
// dsa/templates/TwoPointerListTemplate.java
import dsa.Toolbox.ListNode;

public ListNode removeNthFromEnd(ListNode head, int k) {
    ListNode dummy = new ListNode(0, head);
    ListNode fast = dummy, slow = dummy;
    for (int i = 0; i <= k; i++) fast = fast.next;
    while (fast != null) {
        fast = fast.next;
        slow = slow.next;
    }
    slow.next = slow.next.next;
    return dummy.next;
}
```

## 5. Variations & How the Template Changes
- **Left-Middle vs Right-Middle:** Use `fast.next != null && fast.next.next != null` when you need the node *before* the second half (e.g., `reorderList`, `isPalindrome`). Use `fast != null && fast.next != null` when you need the second middle directly.
- **Cycle Closure for Rotation:** Link `tail.next = head` to form a ring of length `len`, walk `len - (k % len)` steps from `tail` to reach `newTail`, then break `newTail.next = null`.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N)$ | $O(1)$ | Single pass (or two passes for `reorderList` / `rotateRight`) |
| **Average** | $O(N)$ | $O(1)$ | Constant pointer variables |
| **Worst** | $O(N + M)$ | $O(1)$ | Intersection walks at most $|A| + |B|$ steps |

---

## 7. Practice Problems

### Problem 1: Middle Node of a Linked List (`Easy` | Pattern: `Slow/Fast Half-Speed`)

> **See also:** LeetCode 876 (Middle of the Linked List)

**Statement:**  
Given the `head` of a non-empty singly linked list, return its middle node. If the list has an even number of nodes, return the **second** of the two middle nodes.

**Examples:**
- **Example 1:** `head = [1, 2, 3, 4, 5]` -> node `3`
- **Example 2:** `head = [1, 2, 3, 4, 5, 6]` -> node `4` (*Explanation: Middle nodes are `3` and `4`; return the second (`4`).*)

**Constraints:**
- $1 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need the $\lfloor n/2 \rfloor$-th node without counting `n` first.
2. **Data structure:** Two pointers `slow` (+1) and `fast` (+2).
3. **Algorithm sketch:** Loop `while (fast != null && fast.next != null)` advancing `slow = slow.next` and `fast = fast.next.next`.

</details>

**Approach:**  
Since `fast` moves twice as fast as `slow`, when `fast` reaches `null` (even length) or the last node (`fast.next == null`, odd length), `slow` sits at index $\lfloor n / 2 \rfloor$, which is the exact middle on odd lengths and the second middle on even lengths.

```java
// dsa/linkedlists/Note04Test.java — middleNode
public static ListNode middleNode(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```

**Dry Run:**  
`[1, 2, 3, 4]`:
1. `slow = 1, fast = 1`.
2. `slow = 2, fast = 3`.
3. `slow = 3, fast = null` -> loop ends, return `3`.

**Complexity:**
- **Time:** $O(N)$ — `fast` takes $\lfloor N/2 \rfloor$ iterations.
- **Space:** $O(1)$ — constant pointers.

**Edge Cases Checklist:**
- [x] Single node `[1]` -> returns `1`
- [x] Two nodes `[1, 2]` -> returns `2`

**Follow-Up Variations:**
- *Delete the middle node:* Start `fast = head.next.next` (for $n \ge 2$) so `slow` stops one node *before* the middle, then `slow.next = slow.next.next`.

**Also Solve:** [Problem 5: Reorder List](#problem-5-reorder-list-fold-front--back-hard--pattern-middle--reverse--interleave)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Remove $k$-th Node From End (`Medium` | Pattern: `Fixed-Gap Two Pointers`)

> **See also:** LeetCode 19 (Remove Nth Node From End of List)

**Statement:**  
Given the `head` of a singly linked list and a 1-indexed integer `k` ($1 \le k \le n$), remove the $k$-th node from the **end** of the list in a single pass and return the updated head.

**Examples:**
- **Example 1:** `head = [1, 2, 3, 4, 5], k = 2` -> `[1, 2, 3, 5]` (*Explanation: `4` is 2nd from the end.*)
- **Example 2:** `head = [1], k = 1` -> `[]` (*Explanation: Removing the only node leaves an empty list.*)

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le k \le n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Deleting the $k$-th node from the end requires stopping at the $(k+1)$-th node from the end.
2. **Data structure:** `dummy` node + `fast` and `slow` separated by `k + 1` steps.
3. **Algorithm sketch:** Advance `fast` `k + 1` times from `dummy`, then advance both until `fast == null`. Unlink `slow.next = slow.next.next`.

</details>

**Approach:**  
Starting both pointers at `dummy` and advancing `fast` by `k + 1` steps places `fast` at `null` exactly when `slow` sits on the predecessor of the target node—even when the target node is `head` itself (`k == n`).

```java
// dsa/linkedlists/Note04Test.java — removeNthFromEnd
public static ListNode removeNthFromEnd(ListNode head, int k) {
    ListNode dummy = new ListNode(0, head);
    ListNode fast = dummy;
    ListNode slow = dummy;
    for (int i = 0; i <= k; i++) {
        fast = fast.next;
    }
    while (fast != null) {
        fast = fast.next;
        slow = slow.next;
    }
    slow.next = slow.next.next;
    return dummy.next;
}
```

**Dry Run:**  
`head = [1, 2, 3], k = 3`:
1. `dummy -> 1 -> 2 -> 3 -> null`.
2. `fast` advances `4` steps (`i = 0..3`): `fast = null`.
3. `while (fast != null)` skipped; `slow` is `dummy`.
4. `dummy.next = 1.next = 2`. Return `[2, 3]`.

**Complexity:**
- **Time:** $O(N)$ — single pass.
- **Space:** $O(1)$ — constant pointers.

**Edge Cases Checklist:**
- [x] `k == n` (removing `head`) -> `slow` stays at `dummy`
- [x] `k == 1` (removing tail) -> `slow.next.next` is `null`
- [x] Single-node list -> returns `null`

**Follow-Up Variations:**
- *Swap $k$-th node from start and $k$-th node from end:* Find both nodes in one pass (`fast` gives $k$-th from start at step `k`, then continues with `slow` to find $k$-th from end) and swap values or nodes.

**Also Solve:** [Note 00, Problem 1: Remove All Occurrences](./00-linked-list-basics-and-dummy-nodes.md#problem-1-remove-all-occurrences-of-target-easy--pattern-dummy-head--single-pass)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Intersection of Two Linked Lists (`Medium` | Pattern: `Two-Pointer Path Equalization`)

> **See also:** LeetCode 160 (Intersection of Two Linked Lists)

**Statement:**  
Given the heads `headA` and `headB` of two acyclic singly linked lists, return the first `ListNode` reference where the two lists merge into a shared tail, or `null` if they do not intersect. You must not modify either list and must use $O(1)$ extra space.

**Examples:**
- **Example 1:** `A = [4, 1, 8, 4, 5]`, `B = [5, 6, 1, 8, 4, 5]` (sharing suffix `[8, 4, 5]`) -> node `8`
- **Example 2:** `A = [1, 2]`, `B = [3, 4]` -> `null`

**Constraints:**
- $0 \le |A|, |B| \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** The two prefixes before the intersection may have different lengths.
2. **Data structure:** Two pointers `a = headA`, `b = headB`.
3. **Algorithm sketch:** Advance `a` and `b` one step at a time; when `a` hits `null`, redirect `a = headB`; when `b` hits `null`, redirect `b = headA`. Stop when `a == b`.

</details>

**Approach:**  
Let $A = p_A + c$ and $B = p_B + c$ where $c$ is the shared suffix length. Pointer `a` traverses $p_A + c + p_B$ steps before reaching the intersection on its second pass, and `b` traverses $p_B + c + p_A$ steps—the exact same distance! If $c = 0$ (disjoint), both reach `null` simultaneously after $|A| + |B|$ steps, exiting the loop with `a == b == null`.

```java
// dsa/linkedlists/Note04Test.java — getIntersectionNode
public static ListNode getIntersectionNode(ListNode headA, ListNode headB) {
    if (headA == null || headB == null) return null;
    ListNode a = headA;
    ListNode b = headB;
    while (a != b) {
        a = (a == null) ? headB : a.next;
        b = (b == null) ? headA : b.next;
    }
    return a;
}
```

**Dry Run:**  
`A = [1, 8]`, `B = [5, 6, 8]` (sharing `8`):
1. `a=1, b=5` -> `a=8, b=6` -> `a=null, b=8` -> `a=5, b=null` -> `a=6, b=1` -> `a=8, b=8`!
2. `a == b == 8`, return `8`.

**Complexity:**
- **Time:** $O(|A| + |B|)$ — at most 2 passes per pointer.
- **Space:** $O(1)$ — two pointer references.

**Edge Cases Checklist:**
- [x] Either list `null` -> returns `null`
- [x] Disjoint lists -> both become `null` simultaneously, terminates cleanly
- [x] Equal-length intersecting lists -> meet on first pass

**Follow-Up Variations:**
- *Lists might contain cycles:* Check `detectCycleEntry` on both first; if both have cycles, check if they share the same cycle.

**Also Solve:** [Note 02, Problem 3: Find Cycle Entry Node](./02-cycle-detection-and-floyd.md#problem-3-find-cycle-entry-node-medium--pattern-floyds-phase-2-reset)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $10^5$ nodes, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Rotate List Right by $k$ Places (`Medium` | Pattern: `Cycle Closure + Tail Break`)

> **See also:** LeetCode 61 (Rotate List)

**Statement:**  
Given the `head` of a singly linked list and a non-negative integer `k`, rotate the list to the right by `k` places and return the new head.

**Examples:**
- **Example 1:** `head = [1, 2, 3, 4, 5], k = 2` -> `[4, 5, 1, 2, 3]` (*Explanation: Last 2 nodes move to the front.*)
- **Example 2:** `head = [0, 1, 2], k = 4` -> `[2, 0, 1]` (*Explanation: $4 \bmod 3 = 1$ right rotation.*)

**Constraints:**
- $0 \le n \le 10^5$
- $0 \le k \le 2 \times 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `k` can be much larger than `n`, so we must compute `k % len` first.
2. **Data structure:** Find `tail` and `len` in one pass, close `tail.next = head` into a ring.
3. **Algorithm sketch:** Walk `len - (k % len)` steps from `tail` to find `newTail`, set `newHead = newTail.next`, and break `newTail.next = null`.

</details>

**Approach:**  
Closing the list into a temporary ring turns right-rotation by `shift = k % len` into finding the `(len - shift)`-th node from `tail` (which is the `newTail`), setting `newHead = newTail.next`, and severing `newTail.next = null`.

```java
// dsa/linkedlists/Note04Test.java — rotateRight
public static ListNode rotateRight(ListNode head, int k) {
    if (head == null || head.next == null || k == 0) return head;
    int len = 1;
    ListNode tail = head;
    while (tail.next != null) {
        tail = tail.next;
        len++;
    }
    int shift = k % len;
    if (shift == 0) return head;
    tail.next = head;
    int stepsToNewTail = len - shift;
    ListNode newTail = tail;
    for (int i = 0; i < stepsToNewTail; i++) {
        newTail = newTail.next;
    }
    ListNode newHead = newTail.next;
    newTail.next = null;
    return newHead;
}
```

**Dry Run:**  
`head = [1, 2, 3, 4, 5], k = 2`:
1. `len = 5`, `tail = 5`, `shift = 2`, `stepsToNewTail = 3`.
2. `5.next = 1`. Walk 3 steps from `5`: `5 -> 1 -> 2 -> 3` (`newTail = 3`).
3. `newHead = 4`, `3.next = null`. Return `[4, 5, 1, 2, 3]`.

**Complexity:**
- **Time:** $O(N)$ — one pass to measure length, at most $N$ steps to break the ring.
- **Space:** $O(1)$ — constant pointers.

**Edge Cases Checklist:**
- [x] Empty / single-node list -> returned immediately
- [x] `k % len == 0` -> returns `head` without forming/breaking ring
- [x] $k = 2 \times 10^9$ -> `k % len` prevents $O(k)$ looping

**Follow-Up Variations:**
- *Rotate left by $k$:* Equivalent to rotating right by `len - (k % len)`.

**Also Solve:** [Problem 2: Remove $k$-th Node From End](#problem-2-remove-k-th-node-from-end-medium--pattern-fixed-gap-two-pointers)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5, k=10^9+7$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Reorder List (Fold Front & Back) (`Hard` | Pattern: `Middle + Reverse + Interleave`)

> **See also:** LeetCode 143 (Reorder List)

**Statement:**  
Given the `head` of a singly linked list $L_0 \to L_1 \to \dots \to L_{n-1}$, reorder the nodes in-place into:
$$L_0 \to L_{n-1} \to L_1 \to L_{n-2} \to L_2 \to \dots$$
You must rewire the nodes themselves rather than modifying values.

**Examples:**
- **Example 1:** `head = [1, 2, 3, 4]` -> `[1, 4, 2, 3]`
- **Example 2:** `head = [1, 2, 3, 4, 5]` -> `[1, 5, 2, 4, 3]`

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Interleaving from the front and back requires walking backward on the second half.
2. **Data structure:** Three classic primitives combined: left-middle split, iterative reversal, and two-list zip.
3. **Algorithm sketch:** Find left-middle `slow`, reverse `slow.next` into `second`, sever `slow.next = null`, then interleave `first` and `second`.

</details>

**Approach:**  
Splitting at the left-middle (`while (fast.next != null && fast.next.next != null)`) ensures `first` has $\lceil n/2 \rceil$ nodes and `second` has $\lfloor n/2 \rfloor$ nodes. Reversing `second` and severing `slow.next = null` turns the problem into a clean zip loop `while (second != null)`.

```java
// dsa/linkedlists/Note04Test.java — reorderList
public static void reorderList(ListNode head) {
    if (head == null || head.next == null) return;
    ListNode slow = head, fast = head;
    while (fast.next != null && fast.next.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    ListNode second = reverse(slow.next);
    slow.next = null;
    ListNode first = head;
    while (second != null) {
        ListNode fNext = first.next;
        ListNode sNext = second.next;
        first.next = second;
        second.next = fNext;
        first = fNext;
        second = sNext;
    }
}
```

**Dry Run:**  
Input `[1, 2, 3, 4, 5]`:
1. `slow` stops at `3`. `second = reverse([4, 5])` = `[5, 4]`. `3.next = null` (`first` = `[1, 2, 3]`).
2. Iter 1: `1 -> 5 -> 2`, `first = 2, second = 4`.
3. Iter 2: `2 -> 4 -> 3`, `first = 3, second = null`.
4. Result: `[1, 5, 2, 4, 3]`.

**Complexity:**
- **Time:** $O(N)$ — three linear passes (middle, reverse, zip).
- **Space:** $O(1)$ — constant pointers.

**Edge Cases Checklist:**
- [x] Empty / single-node / two-node list
- [x] Both even and odd lengths (severing `slow.next = null` prevents cycles)

**Follow-Up Variations:**
- *Unfold a folded list:* Split odd/even positioned nodes into two chains, reverse the second chain, and append.

**Also Solve:** [Note 01, Problem 4: Palindrome Linked List Check](./01-reversal-patterns.md#problem-4-palindrome-linked-list-check-medium--pattern-middle--half-reversal)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Forgetting `slow.next = null` in `reorderList` | Cycle formed between middle and tail | Always sever `slow.next = null` after reversing `slow.next` |
| Advancing `fast` only `k` steps instead of `k + 1` in `removeNthFromEnd` | Deletes `(k-1)`-th from end or NPE | Advance `k + 1` steps from `dummy` (`for (int i = 0; i <= k; i++)`) |
| Not checking `k % len == 0` in `rotateRight` | Extra work or off-by-one if `stepsToNewTail == len` | Return early if `k % len == 0` |
| Comparing `a.val == b.val` in `getIntersectionNode` | Returns wrong node when values repeat | Compare node identity `a != b` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why does `getIntersectionNode` terminate when the two lists do not intersect?</summary>

When disjoint, `a` walks `|A|` then `|B|`, and `b` walks `|B|` then `|A|`. After exactly `|A| + |B|` steps, both become `null` at the exact same iteration, so `a != b` becomes `false` (`null == null`) and the loop returns `null`.

</details>

<details>
<summary>2. What is the difference between `fast != null && fast.next != null` and `fast.next != null && fast.next.next != null`?</summary>

On an even-length list of size $2m$, the first stops `slow` at index $m$ (the second middle), while the second stops `slow` at index $m - 1$ (the first/left middle). Use the second whenever you need to split the list into two halves via `slow.next`.

</details>

## 10. Quick Revise Card
- **Recognise:** Middle node, $k$-th from end, Y-intersection, rotation, or front-back fold.
- **Core Template (~10 lines):**
```java
ListNode a = headA, b = headB;
while (a != b) {
    a = (a == null) ? headB : a.next;
    b = (b == null) ? headA : b.next;
}
return a;
```
- **Complexity:** Time $O(N)$ | Space $O(1)$
- **Three Pitfalls:** (1) Wrong middle parity on even lists (2) Off-by-one gap in `removeNthFromEnd` (3) Leaving a cycle by forgetting `slow.next = null`.
- **60-Second Spoken Recap:** "Two-pointer list techniques replace random indexing with relative motion: slow/fast finds the middle, a `k+1` gap from `dummy` deletes the $k$-th from end in one pass, and switching heads at `null` equalizes unequal prefixes in `getIntersectionNode`."
- **Flashcards:**
  - **Q1:** Which middle does `while (fast != null && fast.next != null)` return on `[1, 2, 3, 4]`? **A1:** `3` (the second middle).
  - **Q2:** How many steps ahead must `fast` start from `dummy` to delete the $k$-th node from the end? **A2:** `k + 1` steps.
  - **Q3:** How many steps does `getIntersectionNode` take in the worst case? **A3:** $|A| + |B|$.
  - **Q4:** What is `stepsToNewTail` when rotating right by `k`? **A4:** `len - (k % len)` from `tail`.
  - **Q5:** What are the three phases of `reorderList`? **A5:** Find left-middle, reverse second half, interleave.

## 11. Further Reading
- [01: Reversal Patterns](./01-reversal-patterns.md)
- [02: Cycle Detection & Floyd's Algorithm](./02-cycle-detection-and-floyd.md)

---

**Navigation:** [<- Previous](./03-merge-and-sort-lists.md) | [Module Index](./README.md) | [Next ->](./05-doubly-and-circular-lists.md)
