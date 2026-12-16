# 01 — Reversal Patterns

> Master three-pointer iterative reversal, head-insertion sublist reversal, half-list reversal for palindromes, and $k$-group rewiring in $O(1)$ space.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [00: Linked List Basics & Dummy Nodes](./00-linked-list-basics-and-dummy-nodes.md) |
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
- **Definition:** Reversing a linked list (or a contiguous segment of it) flips `next` pointers so they point backward instead of forward, without allocating new nodes or copying values.
- **Problem-Statement Signals:**
  - *Reverse the entire list, a range `[left, right]`, pairs, or groups of $k$* -> iterative pointer reversal.
  - *Check symmetry / palindrome or fold front-to-back in $O(1)$ space* -> find middle, reverse the second half, compare/merge, and optionally restore.
  - *Constraint cue* -> "$O(1)$ extra space" rules out recursion ($O(N)$ call stack) and stacks/arrays.

## 2. Core Idea & Intuition
To reverse a pointer `cur.next = prev`, we must first save `cur.next` in `next` so we do not lose the rest of the list:

```text
Before:  prev <- [1]    [2] -> [3] -> null
                 ^       ^      ^
                prev    cur    next

Step 1:  cur.next = prev     (2 now points to 1)
Step 2:  prev = cur          (prev advances to 2)
Step 3:  cur = next          (cur advances to 3)
```

For a **sublist** `[left, right]`, **head-insertion** keeps `pre` fixed just before `left` and repeatedly plucks `cur.next` (`move`) and inserts it right after `pre`. That reverses the range in a single pass without needing to find `right` first.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `dsa.Toolbox.ListNode` | Singly linked node (`val`, `next`) | $O(1)$ pointer flip | Never use recursive reversal when $N \le 10^5$ (risks `StackOverflowError`) |
| `ArrayDeque<ListNode>` | Only if $O(N)$ stack-based reversal is explicitly allowed | $O(N)$ time/space | Fails $O(1)$ space constraint |

## 4. The Template(s)
```java
// dsa/templates/ReverseListTemplate.java
import dsa.Toolbox.ListNode;

public ListNode reverse(ListNode head) {
    ListNode prev = null;
    ListNode cur = head;
    while (cur != null) {
        ListNode next = cur.next;
        cur.next = prev;
        prev = cur;
        cur = next;
    }
    return prev;
}
```

```java
// dsa/templates/ReverseSublistTemplate.java
import dsa.Toolbox.ListNode;

public ListNode reverseBetween(ListNode head, int left, int right) {
    ListNode dummy = new ListNode(0, head);
    ListNode pre = dummy;
    for (int i = 1; i < left; i++) pre = pre.next;
    ListNode cur = pre.next;
    for (int i = 0; i < right - left; i++) {
        ListNode move = cur.next;
        cur.next = move.next;
        move.next = pre.next;
        pre.next = move;
    }
    return dummy.next;
}
```

## 5. Variations & How the Template Changes
- **Pairwise Swap ($k = 2$):** Use `dummy` + `prev` and rewire `first` and `second` in 3 assignments, then `prev = first`.
- **$k$-Group Reversal:** Look ahead $k$ steps from `groupPrev` to find `kth`. If fewer than $k$ nodes remain, stop. Otherwise reverse `[groupPrev.next, kth]` by initializing `prev = kth.next` (so the reversed group's tail automatically links to the next group!).
- **Half-Reversal (Palindrome / Fold):** Stop `slow` at the left-middle (`while (fast.next != null && fast.next.next != null)`), reverse `slow.next`, compare, then reverse again to restore the caller's list.

## 6. Complexity Analysis
| Case | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Best** | $O(N)$ | $O(1)$ | Iterative 3-pointer reversal |
| **Average** | $O(N)$ | $O(1)$ | Each node's `next` pointer is reassigned a constant number of times |
| **Worst** | $O(N)$ | $O(1)$ | Recursive reversal would be $O(N)$ stack space; iterative stays $O(1)$ |

---

## 7. Practice Problems

### Problem 1: Reverse a Singly Linked List (`Easy` | Pattern: `Three-Pointer Iterative Reversal`)

> **See also:** LeetCode 206 (Reverse Linked List)

**Statement:**  
Given the `head` of a singly linked list, reverse the list in-place and return the new head.

**Examples:**
- **Example 1:** `head = [1, 2, 3, 4, 5]` -> `[5, 4, 3, 2, 1]` (*Explanation: All `next` pointers are flipped.*)
- **Example 2:** `head = []` -> `[]` (*Explanation: Empty list stays empty.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need $O(1)$ space and $N$ can be $10^5$ (too deep for recursion).
2. **Data structure:** Three pointers: `prev`, `cur`, `next`.
3. **Algorithm sketch:** Save `cur.next`, point `cur.next = prev`, shift `prev = cur`, `cur = next`.

</details>

**Approach:**  
Initialize `prev = null` and `cur = head`. On each iteration, save `next = cur.next`, reverse `cur.next = prev`, and advance both `prev` and `cur`. When `cur` reaches `null`, `prev` is the new head.

```java
// dsa/linkedlists/Note01Test.java — reverseList
public static ListNode reverseList(ListNode head) {
    ListNode prev = null;
    ListNode cur = head;
    while (cur != null) {
        ListNode next = cur.next;
        cur.next = prev;
        prev = cur;
        cur = next;
    }
    return prev;
}
```

**Dry Run:**  
Input `[1, 2, 3]`:
1. `prev = null, cur = 1`: `1.next = null`, `prev = 1, cur = 2`.
2. `prev = 1, cur = 2`: `2.next = 1`, `prev = 2, cur = 3`.
3. `prev = 2, cur = 3`: `3.next = 2`, `prev = 3, cur = null`.
4. Return `prev` = `[3, 2, 1]`.

**Complexity:**
- **Time:** $O(N)$ — single pass.
- **Space:** $O(1)$ — constant pointer variables.

**Edge Cases Checklist:**
- [x] Empty list -> `null`
- [x] Single node -> `[x]`

**Follow-Up Variations:**
- *Recursive version:* `ListNode newHead = reverse(head.next); head.next.next = head; head.next = null;` — $O(N)$ stack space, unsafe for $N = 10^5$.

**Also Solve:** [Problem 3: Reverse Sublist](#problem-3-reverse-sublist-between-positions-left-and-right-medium--pattern-head-insertion-reversal)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Swap Adjacent Nodes in Pairs (`Medium` | Pattern: `Dummy Head + Pairwise Rewiring`)

> **See also:** LeetCode 24 (Swap Nodes in Pairs)

**Statement:**  
Given the `head` of a singly linked list, swap every two adjacent nodes and return the new head. You must rewire the nodes themselves rather than modifying `val` fields.

**Examples:**
- **Example 1:** `head = [1, 2, 3, 4]` -> `[2, 1, 4, 3]` (*Explanation: `(1,2)` becomes `(2,1)` and `(3,4)` becomes `(4,3)`.*)
- **Example 2:** `head = [1, 2, 3]` -> `[2, 1, 3]` (*Explanation: Trailing odd node `3` remains in place.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Special case of $k$-group reversal with $k = 2$.
2. **Data structure:** `dummy` node + `prev` pointer before each pair.
3. **Algorithm sketch:** While `prev.next != null && prev.next.next != null`, swap `first` and `second`, then set `prev = first`.

</details>

**Approach:**  
With `prev` standing right before `(first, second)`, rewiring requires three steps: `first.next = second.next`, `second.next = first`, `prev.next = second`. Afterward `first` is the second node of the swapped pair, so `prev = first` positions `prev` right before the next pair.

```java
// dsa/linkedlists/Note01Test.java — swapPairs
public static ListNode swapPairs(ListNode head) {
    ListNode dummy = new ListNode(0, head);
    ListNode prev = dummy;
    while (prev.next != null && prev.next.next != null) {
        ListNode first = prev.next;
        ListNode second = first.next;
        first.next = second.next;
        second.next = first;
        prev.next = second;
        prev = first;
    }
    return dummy.next;
}
```

**Dry Run:**  
Input `[1, 2, 3]`:
1. `prev = dummy, first = 1, second = 2`: `1.next = 3`, `2.next = 1`, `dummy.next = 2`, `prev = 1`.
2. `prev.next = 3`, `prev.next.next = null` -> loop stops.
3. Return `dummy.next` = `[2, 1, 3]`.

**Complexity:**
- **Time:** $O(N)$ — each pair is visited once.
- **Space:** $O(1)$ — constant pointers.

**Edge Cases Checklist:**
- [x] Empty / single-node list -> unchanged
- [x] Odd length -> last node untouched

**Follow-Up Variations:**
- *Swap nodes in groups of $k$:* See [Problem 5](#problem-5-reverse-nodes-in-groups-of-size-k-hard--pattern-group-check--sublist-reversal).

**Also Solve:** [Problem 5: Reverse Nodes in Groups of Size $k$](#problem-5-reverse-nodes-in-groups-of-size-k-hard--pattern-group-check--sublist-reversal)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Reverse Sublist Between Positions `left` and `right` (`Medium` | Pattern: `Head-Insertion Reversal`)

> **See also:** LeetCode 92 (Reverse Linked List II)

**Statement:**  
Given the `head` of a singly linked list and two 1-indexed integers `left` and `right` ($1 \le \text{left} \le \text{right} \le n$), reverse the nodes from position `left` to position `right` inclusive in a single pass, and return the head.

**Examples:**
- **Example 1:** `head = [1, 2, 3, 4, 5], left = 2, right = 4` -> `[1, 4, 3, 2, 5]` (*Explanation: Nodes at positions 2..4 (`[2, 3, 4]`) become `[4, 3, 2]`.*)
- **Example 2:** `head = [5], left = 1, right = 1` -> `[5]` (*Explanation: Single-element range is unchanged.*)

**Constraints:**
- $1 \le n \le 10^5$
- $1 \le \text{left} \le \text{right} \le n$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** "Single pass" means we should reverse nodes as we encounter them rather than scanning to `right` first.
2. **Data structure:** `dummy` node + `pre` at position `left - 1` + `cur` fixed at the original `left`-th node.
3. **Algorithm sketch:** Repeat `right - left` times: pluck `move = cur.next` and insert it immediately after `pre`.

</details>

**Approach:**  
`pre` stays anchored before the sublist and `cur` stays anchored at the original `left`-th node (which slides rightward as nodes are moved in front of it). Each of the `right - left` steps detaches `move = cur.next` and splices it at `pre.next`.

```java
// dsa/linkedlists/Note01Test.java — reverseBetween
public static ListNode reverseBetween(ListNode head, int left, int right) {
    if (head == null || left >= right) return head;
    ListNode dummy = new ListNode(0, head);
    ListNode pre = dummy;
    for (int i = 1; i < left; i++) {
        pre = pre.next;
    }
    ListNode cur = pre.next;
    for (int i = 0; i < right - left; i++) {
        ListNode move = cur.next;
        cur.next = move.next;
        move.next = pre.next;
        pre.next = move;
    }
    return dummy.next;
}
```

**Dry Run:**  
Input `[1, 2, 3, 4, 5]`, `left = 2, right = 4`:
1. `pre = 1`, `cur = 2`.
2. `i = 0`: `move = 3` moves after `1` -> `[1, 3, 2, 4, 5]`.
3. `i = 1`: `move = 4` moves after `1` -> `[1, 4, 3, 2, 5]`.
4. Return `[1, 4, 3, 2, 5]`.

**Complexity:**
- **Time:** $O(N)$ — single pass up to `right`.
- **Space:** $O(1)$ — constant pointers.

**Edge Cases Checklist:**
- [x] `left == right` -> no-op
- [x] `left == 1` (reversing from head) -> `dummy` handles it seamlessly
- [x] `right == n` (reversing to tail)

**Follow-Up Variations:**
- *Reverse multiple disjoint ranges:* Chain `pre` forward between ranges.

**Also Solve:** [Problem 5: Reverse Nodes in Groups of Size $k$](#problem-5-reverse-nodes-in-groups-of-size-k-hard--pattern-group-check--sublist-reversal)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Palindrome Linked List Check (`Medium` | Pattern: `Middle + Half Reversal`)

> **See also:** LeetCode 234 (Palindrome Linked List)

**Statement:**  
Given the `head` of a singly linked list, return `true` if the sequence of node values reads the same forward and backward, and `false` otherwise. Your solution must run in $O(N)$ time and $O(1)$ auxiliary space, and should leave the input list restored to its original structure.

**Examples:**
- **Example 1:** `head = [1, 2, 2, 1]` -> `true` (*Explanation: Forward `[1, 2, 2, 1]` equals backward.*)
- **Example 2:** `head = [1, 2]` -> `false` (*Explanation: `1 != 2`.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Singly linked lists cannot walk backward from the tail unless we reverse the second half.
2. **Data structure:** Slow/fast pointers to find the left-middle, plus iterative reversal.
3. **Algorithm sketch:** Reverse `slow.next`, compare `head` and `secondHalf` node-by-node, then reverse `secondHalf` again and reattach to `slow.next`.

</details>

**Approach:**  
Advancing `slow` by 1 and `fast` by 2 while `fast.next != null && fast.next.next != null` stops `slow` at the end of the first half (even length) or the exact middle (odd length). Reversing `slow.next` lets us compare the two halves in $O(N/2)$ time. Reversing `secondHalf` back and reattaching `slow.next` ensures we never corrupt the caller's list.

```java
// dsa/linkedlists/Note01Test.java — isPalindrome
public static boolean isPalindrome(ListNode head) {
    if (head == null || head.next == null) return true;
    ListNode slow = head;
    ListNode fast = head;
    while (fast.next != null && fast.next.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    ListNode secondHalf = reverseList(slow.next);
    ListNode p1 = head;
    ListNode p2 = secondHalf;
    boolean ok = true;
    while (p2 != null) {
        if (p1.val != p2.val) {
            ok = false;
            break;
        }
        p1 = p1.next;
        p2 = p2.next;
    }
    slow.next = reverseList(secondHalf);
    return ok;
}
```

**Dry Run:**  
Input `[1, 2, 3, 2, 1]`:
1. `slow` stops at `3`, `fast` at `1`.
2. `secondHalf = reverse([2, 1])` = `[1, 2]`.
3. Compare `p1` (`1 -> 2 -> ...`) with `p2` (`1 -> 2`): all match -> `ok = true`.
4. Restore `slow.next = reverse([1, 2])` = `[2, 1]`. Return `true`.

**Complexity:**
- **Time:** $O(N)$ — middle search + two half reversals + comparison.
- **Space:** $O(1)$ — constant pointers.

**Edge Cases Checklist:**
- [x] Empty / single-node list -> `true`
- [x] Even length vs odd length
- [x] Input list restored after check

**Follow-Up Variations:**
- *Maximum twin sum in even-length list:* Same middle + half-reversal, tracking `max(p1.val + p2.val)`.

**Also Solve:** [Note 04, Problem 5: Reorder List](./04-two-pointer-techniques-on-lists.md#problem-5-reorder-list-fold-front--back-hard--pattern-middle--reverse--interleave)

**Verified:** Unit tests (`4` cases) + randomized stress test with restoration check (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Reverse Nodes in Groups of Size $k$ (`Hard` | Pattern: `Group Check + Sublist Reversal`)

> **See also:** LeetCode 25 (Reverse Nodes in k-Group)

**Statement:**  
Given the `head` of a singly linked list and a positive integer `k`, reverse the nodes of the list $k$ at a time and return the modified head. If the number of remaining nodes at the end is strictly less than $k$, leave those remaining nodes in their original order.

**Examples:**
- **Example 1:** `head = [1, 2, 3, 4, 5], k = 2` -> `[2, 1, 4, 3, 5]` (*Explanation: `[1,2]` and `[3,4]` reverse; `[5]` has size $1 < 2$ and stays.*)
- **Example 2:** `head = [1, 2, 3, 4, 5], k = 3` -> `[3, 2, 1, 4, 5]` (*Explanation: `[1,2,3]` reverses; `[4,5]` has size $2 < 3$ and stays.*)

**Constraints:**
- $0 \le n \le 10^5$
- $1 \le k \le n + 1$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Do not reverse a group unless you first verify $k$ nodes exist.
2. **Data structure:** `dummy` + `groupPrev` pointer before the current group.
3. **Algorithm sketch:** Walk `kth` $k$ steps from `groupPrev`. If `kth == null`, break. Reverse `[groupPrev.next .. kth]` starting with `prev = kth.next`, then connect `groupPrev.next = kth` and advance `groupPrev` to the group's old head (now tail).

</details>

**Approach:**  
Initializing `prev = groupNext` (where `groupNext = kth.next`) during the inner reversal loop makes the first reversed node (`oldHead = groupPrev.next`) point directly to `groupNext`. After the loop, `groupPrev.next = kth` links the previous group to the new head of the current group, and `groupPrev = oldHead` advances to the tail of the reversed group.

```java
// dsa/linkedlists/Note01Test.java — reverseKGroup
public static ListNode reverseKGroup(ListNode head, int k) {
    if (head == null || k <= 1) return head;
    ListNode dummy = new ListNode(0, head);
    ListNode groupPrev = dummy;
    while (true) {
        ListNode kth = groupPrev;
        for (int i = 0; i < k && kth != null; i++) {
            kth = kth.next;
        }
        if (kth == null) break;
        ListNode groupNext = kth.next;
        ListNode prev = groupNext;
        ListNode cur = groupPrev.next;
        while (cur != groupNext) {
            ListNode tmp = cur.next;
            cur.next = prev;
            prev = cur;
            cur = tmp;
        }
        ListNode oldHead = groupPrev.next;
        groupPrev.next = kth;
        groupPrev = oldHead;
    }
    return dummy.next;
}
```

**Dry Run:**  
Input `[1, 2, 3, 4, 5]`, `k = 3`:
1. `groupPrev = dummy`, `kth = 3`, `groupNext = 4`.
2. Reverse `1 -> 2 -> 3` with `prev = 4`: `1.next = 4`, `2.next = 1`, `3.next = 2`.
3. `oldHead = 1`, `dummy.next = 3`, `groupPrev = 1`.
4. Next iteration: `kth` walks `1 -> 4 -> 5 -> null` -> `kth == null`, break.
5. Return `[3, 2, 1, 4, 5]`.

**Complexity:**
- **Time:** $O(N)$ — each node is visited at most twice (once by `kth`, once by `cur`).
- **Space:** $O(1)$ — constant extra pointers.

**Edge Cases Checklist:**
- [x] `k == 1` or empty list -> unchanged
- [x] `k > n` -> unchanged
- [x] `n % k == 0` -> all groups reversed cleanly

**Follow-Up Variations:**
- *Reverse alternating $k$-groups:* Reverse $k$ nodes, then skip $k$ nodes by advancing `groupPrev` $k$ times.

**Also Solve:** [Problem 2: Swap Adjacent Nodes in Pairs](#problem-2-swap-adjacent-nodes-in-pairs-medium--pattern-dummy-head--pairwise-rewiring)

**Verified:** Unit tests (`2` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using recursive reversal on $N = 10^5$ | `StackOverflowError` | Always use iterative pointer reversal |
| Not saving `cur.next` before `cur.next = prev` | Remainder of list is lost / NPE | `ListNode next = cur.next;` must come first |
| Reversing a partial trailing group in $k$-group | Trailing $< k$ nodes get reversed | Check `kth != null` before reversing |
| Not restoring the second half in `isPalindrome` | Caller's list is mutated | Reverse `secondHalf` again and reattach to `slow.next` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why is iterative reversal preferred over recursive reversal in Java?</summary>

Java does not perform tail-call optimization. Recursive reversal uses $O(N)$ call-stack frames (~40–64 bytes each), which overflows the default 1 MB thread stack around $N \approx 10{,}000\text{–}20{,}000$. Iterative reversal uses $O(1)$ space and handles $N = 10^5+$ safely.

</details>

<details>
<summary>2. In `reverseKGroup`, why initialize `prev = groupNext` instead of `prev = null`?</summary>

Setting `prev = groupNext` causes the first node reversed (which becomes the tail of the reversed group) to immediately point to `groupNext`, saving an extra tail-stitching step.

</details>

## 10. Quick Revise Card
- **Recognise:** Flip list/sublist/$k$-group direction, or compare front vs back in $O(1)$ space.
- **Core Template (~10 lines):**
```java
ListNode prev = null, cur = head;
while (cur != null) {
    ListNode next = cur.next;
    cur.next = prev;
    prev = cur;
    cur = next;
}
return prev;
```
- **Complexity:** Time $O(N)$ | Space $O(1)$
- **Three Pitfalls:** (1) Recursive stack overflow (2) Losing `cur.next` before reassignment (3) Forgetting to restore list after half-reversal.
- **60-Second Spoken Recap:** "Iterative reversal tracks `prev`, `cur`, and `next` in $O(1)$ space. For a range `[left, right]`, anchor `pre` before `left` and pluck `cur.next` to `pre.next` one by one. For $k$-groups, verify $k$ nodes exist before reversing with `prev = groupNext`."
- **Flashcards:**
  - **Q1:** What is `prev` initialized to in full-list reversal? **A1:** `null`.
  - **Q2:** How many passes does head-insertion `reverseBetween` take? **A2:** One pass ($O(N)$).
  - **Q3:** How do you find the left-middle for palindrome check? **A3:** `while (fast.next != null && fast.next.next != null)`.
  - **Q4:** What is the space complexity of recursive list reversal? **A4:** $O(N)$ call-stack space.
  - **Q5:** In `reverseKGroup`, what happens if `kth == null`? **A5:** Break immediately; fewer than $k$ nodes remain.

## 11. Further Reading
- [00: Linked List Basics & Dummy Nodes](./00-linked-list-basics-and-dummy-nodes.md)
- [04: Two-Pointer Techniques on Lists](./04-two-pointer-techniques-on-lists.md)

---

**Navigation:** [<- Previous](./00-linked-list-basics-and-dummy-nodes.md) | [Module Index](./README.md) | [Next ->](./02-cycle-detection-and-floyd.md)
