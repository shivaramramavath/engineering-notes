# 06 — Copy List with Random Pointer & Clones

> Deep-copy linked structures with arbitrary cross-links using `IdentityHashMap` node-to-clone mapping or $O(1)$-space three-pass node interleaving.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Linked List Basics & Dummy Nodes](./00-linked-list-basics-and-dummy-nodes.md), [04: Two-Pointer Techniques on Lists](./04-two-pointer-techniques-on-lists.md) |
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
- **Definition:** Deep cloning creates an isomorphic copy of a linked structure where every node is freshly allocated and all `next`, `random`, `left`, or `right` pointers reference **only** newly allocated nodes—never any node from the original structure.
- **Problem-Statement Signals:**
  - *"Return a deep copy of a list where each node has a `random` pointer"* -> Node-to-clone map or $O(1)$ interleaving.
  - *"Clone a tree/graph with arbitrary or cyclic cross-links"* -> `IdentityHashMap<Node, Node>` + iterative/BFS traversal.
  - *"Split a circular linked list into two independent circular halves"* -> Slow/fast pointer split with clean ring rewiring.
  - *Constraint cue:* $N \le 10^5$ requires $O(N)$ time; $O(1)$ auxiliary space requires temporary in-place interleaving.

## 2. Core Idea & Intuition
When a node's `random` pointer can jump forward to a node not yet created (or backward to an earlier node), a single linear pass cannot wire `clone.random` directly. There are two classic ways to resolve forward/backward references:

1. **Map-Based Two-Pass (or Lazy Memoized) Cloning:** Store `originalNode -> clonedNode` in an `IdentityHashMap`. Pass 1 allocates every clone; Pass 2 wires `clone.next = map.get(orig.next)` and `clone.random = map.get(orig.random)`.
2. **$O(1)$-Space Three-Pass Interleaving:** Temporarily store each clone right after its original (`orig.next = clone`). Then `orig.random`'s clone is simply `orig.random.next`! Finally, unzip the interleaved list back into two separate lists, restoring the original list intact.

```text
Pass 1 (Interleave):  A -> A' -> B -> B' -> C -> C' -> null
Pass 2 (Random):      If A.random = C, then A'.random = A.random.next = C'
Pass 3 (Unzip):       Orig: A -> B -> C -> null   |   Clone: A' -> B' -> C' -> null
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `dsa.Toolbox.Node` | Shared node with `val`, `next`, `random` | $O(1)$ | Always check `cur.random != null` before dereferencing |
| `dsa.Toolbox.ListNode` | Shared singly linked node | $O(1)$ | Use dummy head to avoid `null` head special cases |
| `IdentityHashMap<K, V>` | Reference-equality (`==`) node-to-clone map | $O(1)$ avg | Safer than `HashMap` if a custom `Node` overrides `equals`/`hashCode` |
| `ArrayDeque<T>` | Explicit stack/queue for iterative tree/graph cloning | $O(1)$ push/pop | Prevents `StackOverflowError` on $N = 10^5$ chains |

## 4. The Template(s)
```java
// dsa/templates/CloneRandomListTemplate.java
// Three-pass O(1) auxiliary space deep copy using dsa.Toolbox.Node
public static Node copyRandomListO1(Node head) {
    if (head == null) return null;
    // Pass 1: interleave cloned nodes
    for (Node cur = head; cur != null; ) {
        Node clone = new Node(cur.val);
        clone.next = cur.next;
        cur.next = clone;
        cur = clone.next;
    }
    // Pass 2: assign random pointers
    for (Node cur = head; cur != null; cur = cur.next.next) {
        if (cur.random != null) {
            cur.next.random = cur.random.next;
        }
    }
    // Pass 3: separate original and cloned lists
    Node dummy = new Node(0);
    Node cloneTail = dummy;
    for (Node cur = head; cur != null; ) {
        Node clone = cur.next;
        cur.next = clone.next;
        cloneTail.next = clone;
        cloneTail = clone;
        cur = cur.next;
    }
    return dummy.next;
}
```

## 5. Variations & How the Template Changes
- **Read-only / Concurrent Input:** If the input list cannot be mutated even temporarily, use `IdentityHashMap<Node, Node>` ($O(N)$ space) instead of interleaving.
- **Trees or Graphs with Random/Neighbor Links:** Interleaving does not work on branching structures; use `IdentityHashMap` with an `ArrayDeque` (BFS or iterative DFS) so deep chains never overflow the JVM call stack.
- **Circular Lists:** Track the starting node (`head`) instead of `null` when traversing or splitting.

## 6. Complexity Analysis
| Approach | Time | Auxiliary Space | Notes |
| :--- | :---: | :---: | :--- |
| **Brute Force (Linear Scan per `random`)** | $O(N^2)$ | $O(1)$ | Finds `random` index by scanning from `head` each time |
| **`IdentityHashMap` Two-Pass** | $O(N)$ | $O(N)$ | Works on any pointer graph without mutating input |
| **Three-Pass Interleaving** | $O(N)$ | $O(1)$ | Mutates `orig.next` temporarily, then restores it |

## 7. Practice Problems

### Problem 1: Deep Copy a Singly Linked List (`Easy` | Pattern: `Dummy Head + Single Pass`)

> **See also:** Warm-up baseline for linked structure cloning

**Statement:**  
Given the `head` of a singly linked list (`dsa.Toolbox.ListNode`), construct and return a completely independent deep copy of the list. Modifying any node's `val` or `next` in the returned list must not affect the original list.

**Examples:**
- **Example 1:** `head = [1, 2, 3]` -> `[1, 2, 3]` (*Explanation: Three newly allocated `ListNode` objects with matching values.*)
- **Example 2:** `head = []` -> `[]` (*Explanation: An empty list clones to `null`.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Sequential singly linked list with no backward/random jumps.
2. **Data structure:** A `ListNode dummy = new ListNode(0)` sentinel and a `tail` pointer.
3. **Algorithm sketch:** Walk `cur` from `head` to `null`, appending `new ListNode(cur.val)` to `tail`.

</details>

**Approach:**  
Use a dummy sentinel node so the first element needs no special `if (newHead == null)` branch. Advance `tail` as you allocate each new `ListNode(cur.val)` and return `dummy.next`.

```java
// dsa/linkedlists/Note06Test.java — copySinglyList
public static ListNode copySinglyList(ListNode head) {
    ListNode dummy = new ListNode(0);
    ListNode tail = dummy;
    for (ListNode cur = head; cur != null; cur = cur.next) {
        tail.next = new ListNode(cur.val);
        tail = tail.next;
    }
    return dummy.next;
}
```

**Dry Run:**  
`head = 1 -> 2 -> 3`: `dummy -> 1` (`tail = 1`), then `dummy -> 1 -> 2` (`tail = 2`), then `dummy -> 1 -> 2 -> 3`. Returns `dummy.next` (`1`).

**Complexity:**
- **Time:** $O(N)$ — visits each node once.
- **Space:** $O(1)$ auxiliary (excluding the $O(N)$ output nodes).

**Edge Cases Checklist:**
- [x] Empty list (`head == null`) returns `null`
- [x] Single-node list returns a distinct `ListNode` instance (`copy != head`)
- [x] Duplicate values

**Follow-Up Variations:**
- *Copy a doubly linked list:* Set `copy.prev = tail` (when `tail != dummy`) in the same single pass.

**Also Solve:** [Note 00: Linked List Basics & Dummy Nodes](./00-linked-list-basics-and-dummy-nodes.md)

**Verified:** Unit tests (`2` assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` for $N = 10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Copy List with Random Pointer ($O(n)$ Map) (`Medium` | Pattern: `IdentityHashMap Node Mapping`)

> **See also:** LeetCode 138 — Copy List with Random Pointer

**Statement:**  
Given the `head` of a linked list where each `dsa.Toolbox.Node` has an integer `val`, a `next` pointer, and a `random` pointer that may point to any node in the list or `null`, return a deep copy of the list without modifying the original list.

**Examples:**
- **Example 1:** `nodes = [7, 13, 11]`, `random = [null, 0, 0]` -> `[7, 13, 11]` with `clone[1].random == clone[0]` and `clone[2].random == clone[0]` (*Explanation: Every `random` reference points to the corresponding cloned node, never to an original node.*)
- **Example 2:** `head = null` -> `null` (*Explanation: Empty list returns `null`.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `random` can point forward to a node not yet visited.
2. **Data structure:** `IdentityHashMap<Node, Node>` mapping each original node to its clone.
3. **Algorithm sketch:** Pass 1 creates all clones in the map; Pass 2 sets `clone.next` and `clone.random` via `map.get(...)`.

</details>

**Approach:**  
Because `random` pointers can jump arbitrarily forward or backward, we first materialize a `1-to-1` bijection `orig -> clone` in an `IdentityHashMap`. In the second pass, `map.get(cur.next)` and `map.get(cur.random)` naturally return `null` when the original pointer is `null` and the exact cloned node otherwise. Using `IdentityHashMap` compares node references by `==`, avoiding any dependency on `equals`/`hashCode`.

```java
// dsa/linkedlists/Note06Test.java — copyRandomListMap
public static Node copyRandomListMap(Node head) {
    if (head == null) return null;
    Map<Node, Node> map = new IdentityHashMap<>();
    for (Node cur = head; cur != null; cur = cur.next) {
        map.put(cur, new Node(cur.val));
    }
    for (Node cur = head; cur != null; cur = cur.next) {
        Node clone = map.get(cur);
        clone.next = map.get(cur.next);
        clone.random = map.get(cur.random);
    }
    return map.get(head);
}
```

**Dry Run:**  
`7 -> 13 -> 11`: Pass 1 puts `(7, 7')`, `(13, 13')`, `(11, 11')`. Pass 2 sets `7'.next = 13'`, `13'.random = 7'`, `11'.random = 7'`. Returns `7'`.

**Complexity:**
- **Time:** $O(N)$ — two linear passes over the list.
- **Space:** $O(N)$ — `IdentityHashMap` stores $N$ node pairs.

**Edge Cases Checklist:**
- [x] `head == null`
- [x] Self-loop `node.random == node`
- [x] Duplicate `val` across different nodes (handled cleanly by reference identity)

**Follow-Up Variations:**
- *O(1) auxiliary space:* See Problem 3 below.

**Also Solve:** [Problem 5: Clone a Binary Tree with Random Pointer](#problem-5-clone-a-binary-tree-with-random-pointer-medium--pattern-iterative-dfs--identityhashmap)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~19 ms` for $N = 10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Copy List with Random Pointer ($O(1)$ Interleaving) (`Hard` | Pattern: `Three-Pass Interleave & Split`)

> **See also:** LeetCode 138 — Copy List with Random Pointer (Follow-up: $O(1)$ Space)

**Statement:**  
Solve the same deep-copy problem for a `dsa.Toolbox.Node` list with `next` and `random` pointers, but use only $O(1)$ auxiliary space (excluding the $N$ newly allocated clone nodes). The original list must be restored to its exact initial state before returning.

**Examples:**
- **Example 1:** `nodes = [7, 13, 11]`, `random = [null, 0, 0]` -> `[7, 13, 11]` (*Explanation: Original `7 -> 13 -> 11` is intact and `clone` is completely independent.*)
- **Example 2:** `nodes = [42]`, `random = [0]` -> `[42]` with `clone.random == clone` (*Explanation: Self-referencing `random` points to the clone itself.*)

**Constraints:**
- $0 \le N \le 10^5$
- $O(1)$ auxiliary memory (no `HashMap` or array of size $N$)

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need to look up `orig.random`'s clone in $O(1)$ without a hash map.
2. **Data structure:** No extra container—use `orig.next` itself to store `clone`.
3. **Algorithm sketch:** Interleave `A -> A' -> B -> B'`, wire `A'.random = A.random.next`, then unzip into `A -> B` and `A' -> B'`.

</details>

**Approach:**  
Instead of a `HashMap`, place each cloned node `A'` immediately after its original node `A`. Now the mapping `orig -> clone` is simply `orig.next`. In Pass 2, whenever `cur.random != null`, `cur.next.random = cur.random.next`. In Pass 3, detangle the two lists in lockstep so both the original list and the cloned list are properly `null`-terminated.

```java
// dsa/linkedlists/Note06Test.java — copyRandomListO1
public static Node copyRandomListO1(Node head) {
    if (head == null) return null;
    // Pass 1: interleave cloned nodes
    for (Node cur = head; cur != null; ) {
        Node clone = new Node(cur.val);
        clone.next = cur.next;
        cur.next = clone;
        cur = clone.next;
    }
    // Pass 2: assign random pointers
    for (Node cur = head; cur != null; cur = cur.next.next) {
        if (cur.random != null) {
            cur.next.random = cur.random.next;
        }
    }
    // Pass 3: separate original and cloned lists
    Node dummy = new Node(0);
    Node cloneTail = dummy;
    for (Node cur = head; cur != null; ) {
        Node clone = cur.next;
        cur.next = clone.next;
        cloneTail.next = clone;
        cloneTail = clone;
        cur = cur.next;
    }
    return dummy.next;
}
```

**Dry Run:**  
`7 -> 13`:
1. Interleave: `7 -> 7' -> 13 -> 13' -> null`.
2. Random (`13.random = 7`): `13'.random = 7.next = 7'`.
3. Unzip: `7.next = 13`, `cloneTail -> 7'`; `13.next = null`, `cloneTail -> 13'`.

**Complexity:**
- **Time:** $O(N)$ — three linear passes.
- **Space:** $O(1)$ auxiliary (only pointer variables and `dummy`).

**Edge Cases Checklist:**
- [x] `head == null`
- [x] Single node with `random == head`
- [x] Original list `next` pointers fully restored

**Follow-Up Variations:**
- *Thread-safety:* Cannot be used if another thread reads the original list concurrently; use `IdentityHashMap` instead.

**Also Solve:** [Note 04, Problem 5: Reorder List](./04-two-pointer-techniques-on-lists.md#problem-5-reorder-list-fold-front--back-hard--pattern-middle--reverse--interleave)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~67 ms` for $N = 10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Split Circular List into Two Halves (`Medium` | Pattern: `Slow/Fast Circular Split`)

> **See also:** GeeksforGeeks — Split a Circular Linked List into Two Halves

**Statement:**  
Given the `head` of a circular singly linked list (`tail.next == head`), split it into two separate circular singly linked lists `[head1, head2]`. If the list has an odd number of nodes $N$, the first half must receive $\lceil N / 2 \rceil$ nodes and the second half $\lfloor N / 2 \rfloor$ nodes. If $N = 1$, return `[head, null]`.

**Examples:**
- **Example 1:** `head = 1 -> 2 -> 3 -> 4 -> 5 -> (back to 1)` -> `head1 = 1 -> 2 -> 3 -> (back to 1)`, `head2 = 4 -> 5 -> (back to 4)` (*Explanation: $N = 5$ splits into sizes $3$ and $2$.*)
- **Example 2:** `head = 1 -> (back to 1)` -> `head1 = 1 -> (back to 1)`, `head2 = null` (*Explanation: Single node cannot form two non-empty halves.*)

**Constraints:**
- $0 \le N \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Need the middle node and the tail node of a circular list in one pass.
2. **Data structure:** `slow` and `fast` pointers starting at `head`.
3. **Algorithm sketch:** Advance while `fast.next != head && fast.next.next != head`; if `fast.next.next == head`, step `fast` once more so `fast` lands on the tail.

</details>

**Approach:**  
Start `slow = head` and `fast = head`. Stopping when `fast.next == head` (odd $N$) or `fast.next.next == head` (even $N$) places `slow` at the exact last node of the first half (giving $\lceil N / 2 \rceil$ nodes). For even $N$, `fast.next` is the tail, so advance `fast = fast.next` once. Then `head2 = slow.next`, close the first ring with `slow.next = head`, and close the second ring with `fast.next = head2`.

```java
// dsa/linkedlists/Note06Test.java — splitCircularList
public static ListNode[] splitCircularList(ListNode head) {
    if (head == null) return new ListNode[]{null, null};
    if (head.next == head) return new ListNode[]{head, null};
    ListNode slow = head, fast = head;
    while (fast.next != head && fast.next.next != head) {
        slow = slow.next;
        fast = fast.next.next;
    }
    if (fast.next.next == head) {
        fast = fast.next;
    }
    ListNode head2 = slow.next;
    slow.next = head;
    fast.next = head2;
    return new ListNode[]{head, head2};
}
```

**Dry Run:**  
`1 -> 2 -> 3 -> 4 -> 5 -> 1`:
- Start: `slow = 1, fast = 1`.
- Iter 1: `slow = 2, fast = 3`.
- Iter 2: `slow = 3, fast = 5`. Now `fast.next == 1 (head)`, loop stops.
- `head2 = 4`, `3.next = 1`, `5.next = 4`. Returns `[1, 4]`.

**Complexity:**
- **Time:** $O(N)$ — single pass with `slow` and `fast`.
- **Space:** $O(1)$ — constant pointer state.

**Edge Cases Checklist:**
- [x] `head == null` returns `[null, null]`
- [x] Single-node ring (`head.next == head`) returns `[head, null]`
- [x] Even and odd lengths

**Follow-Up Variations:**
- *Split into $k$ equal circular rings:* Compute length $N$ first, then cut every $\lfloor N/k \rfloor$ (+1 for remainder) nodes.

**Also Solve:** [Note 05: Doubly & Circular Lists](./05-doubly-and-circular-lists.md)

**Verified:** Unit tests (`1` case) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` for $N = 10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Clone a Binary Tree with Random Pointer (`Medium` | Pattern: `Iterative DFS + IdentityHashMap`)

> **See also:** LeetCode 1485 — Clone Binary Tree With Random Pointer

**Statement:**  
Given the `root` of a binary tree where each `RandomTreeNode` has `val`, `left`, `right`, and a `random` pointer (pointing to any node in the tree or `null`), return a deep copy of the tree. Your solution must handle deep trees ($N = 10^5$) without overflowing the JVM call stack.

**Examples:**
- **Example 1:** `root = 1 (left: 2, right: 3)`, `2.random = 3`, `3.random = 1` -> deep-cloned tree with `clone.left.random == clone.right` and `clone.right.random == clone` (*Explanation: All structural and random links point exclusively to cloned nodes.*)
- **Example 2:** `root = null` -> `null` (*Explanation: Empty tree returns `null`.*)

**Constraints:**
- $0 \le N \le 10^5$
- $-10^9 \le \text{node.val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `random` can cross between subtrees or form cycles with `left`/`right`.
2. **Data structure:** `IdentityHashMap<RandomTreeNode, RandomTreeNode>` + explicit `ArrayDeque<RandomTreeNode>` stack.
3. **Algorithm sketch:** Allocate each node on first discovery via `computeIfAbsent` and push it to the stack; wire `left`, `right`, and `random` iteratively.

</details>

**Approach:**  
A recursive DFS can hit `StackOverflowError` when `left`/`right`/`random` chains reach depth $10^5$. Using an `ArrayDeque` stack and `IdentityHashMap` keeps all state on the heap. Whenever a neighbor (`left`, `right`, or `random`) is not yet in `map`, `computeIfAbsent` creates its clone and pushes the original node onto `stack` so its own children get wired.

```java
// dsa/linkedlists/Note06Test.java — cloneRandomTree
public static RandomTreeNode cloneRandomTree(RandomTreeNode root) {
    if (root == null) return null;
    Map<RandomTreeNode, RandomTreeNode> map = new IdentityHashMap<>();
    ArrayDeque<RandomTreeNode> stack = new ArrayDeque<>();
    map.put(root, new RandomTreeNode(root.val));
    stack.push(root);
    while (!stack.isEmpty()) {
        RandomTreeNode cur = stack.pop();
        RandomTreeNode copy = map.get(cur);
        if (cur.left != null) {
            copy.left = map.computeIfAbsent(cur.left, k -> {
                stack.push(k);
                return new RandomTreeNode(k.val);
            });
        }
        if (cur.right != null) {
            copy.right = map.computeIfAbsent(cur.right, k -> {
                stack.push(k);
                return new RandomTreeNode(k.val);
            });
        }
        if (cur.random != null) {
            copy.random = map.computeIfAbsent(cur.random, k -> {
                stack.push(k);
                return new RandomTreeNode(k.val);
            });
        }
    }
    return map.get(root);
}
```

**Dry Run:**  
`1` pushed (`map: {1 -> 1'}`). Pop `1`: creates `2'` (pushed), `3'` (pushed), sets `1'.left = 2'`, `1'.right = 3'`. Pop `3`: `3.random = 1` already in `map`, so `3'.random = 1'`. Pop `2`: `2.random = 3` already in `map`, so `2'.random = 3'`.

**Complexity:**
- **Time:** $O(N)$ — each node is pushed and popped once.
- **Space:** $O(N)$ — `IdentityHashMap` and `ArrayDeque` hold at most $N$ nodes.

**Edge Cases Checklist:**
- [x] `root == null`
- [x] `random` forming cycles (`2.random = 3`, `3.random = 2`)
- [x] Skewed tree / $N = 10^5$ depth (no `StackOverflowError`)

**Follow-Up Variations:**
- *General undirected graph clone (`dsa.Toolbox.Node` with `neighbors` list):* Same `IdentityHashMap` + `ArrayDeque` pattern looping over `cur.neighbors`.

**Also Solve:** [Problem 2: Copy List with Random Pointer ($O(n)$ Map)](#problem-2-copy-list-with-random-pointer-on-map-medium--pattern-identityhashmap-node-mapping)

**Verified:** Unit tests (`1` case) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~60 ms` for $N = 10^5$, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `orig.random.next` without checking `orig.random != null` | `NullPointerException` in Pass 2 | Guard with `if (cur.random != null)` |
| Advancing `cur = cur.next` instead of `cur = cur.next.next` in Pass 2 | Wires `random` on cloned nodes as originals or skips nodes | Step by `cur.next.next` in Pass 2 |
| Leaving original list mutated after Pass 3 | Caller's input list contains interleaved clones | Always restore `cur.next = clone.next` |
| Using recursive DFS on $N = 10^5$ random trees | `StackOverflowError` on skewed/long random chains | Use `ArrayDeque` + `IdentityHashMap` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why use <code>IdentityHashMap</code> instead of <code>HashMap</code> when cloning nodes?</summary>

`IdentityHashMap` compares keys with reference equality (`==`) and `System.identityHashCode`. If a `Node` class overrides `equals`/`hashCode` based on `val`, two distinct nodes with the same `val` would collide in a `HashMap`, corrupting the clone. `IdentityHashMap` guarantees 1-to-1 object identity mapping.

</details>

<details>
<summary>2. Why can't we use the $O(1)$ interleaving trick on a binary tree or graph?</summary>

A singly linked list has a single outgoing `next` pointer, so inserting `clone` after `orig` is reversible. A binary tree node has `left` and `right` (and a graph node has a list of neighbors), and `random` pointers can form arbitrary cycles; temporarily hijacking `left` or `right` without extra metadata breaks tree structure invariants.

</details>

## 10. Quick Revise Card
- **Recognise:** Deep copy with `random`/cross pointers or circular list splitting.
- **Core Template (~10 lines):**
```java
// Pass 1: A -> A' -> B -> B'
// Pass 2: if (cur.random != null) cur.next.random = cur.random.next;
// Pass 3: unzip cur.next = clone.next; cloneTail = cloneTail.next = clone;
```
- **Complexity:** Map-based $O(N)$ time, $O(N)$ space | Interleave $O(N)$ time, $O(1)$ space.
- **Three Pitfalls:** (1) `NullPointerException` on `cur.random == null` (2) Corrupting original `next` pointers (3) Recursive `StackOverflowError` on $N = 10^5$ trees.
- **60-Second Spoken Recap:** "To deep-copy a list with random pointers in $O(N)$ time and $O(1)$ space, interleave each clone right after its original node, copy random pointers via `cur.next.random = cur.random.next`, and unzip the two lists. For trees or graphs, use `IdentityHashMap` with an iterative `ArrayDeque`."
- **Flashcards:**
  - **Q1:** How do you find `cur.random`'s clone during interleaving? **A1:** `cur.random.next`.
  - **Q2:** Why `IdentityHashMap` over `HashMap`? **A2:** Uses `==` reference equality, safe even if `val` repeats or `equals` is overridden.
  - **Q3:** How do you avoid `StackOverflowError` cloning a $10^5$-node random tree? **A3:** Iterative DFS/BFS with `ArrayDeque`.
  - **Q4:** What is the loop condition to split a circular list? **A4:** `fast.next != head && fast.next.next != head`.
  - **Q5:** What happens to the original list after Pass 3 of interleaving? **A5:** It is fully restored to its initial `next` pointers.

## 11. Further Reading
- [07: LRU & LFU with Linked Structures](./07-lru-and-lfu-with-linked-structures.md)
- [Official Oracle JDK Docs — IdentityHashMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/IdentityHashMap.html)

---

**Navigation:** [<- Previous](./05-doubly-and-circular-lists.md) | [Module Index](./README.md) | [Next ->](./07-lru-and-lfu-with-linked-structures.md)
