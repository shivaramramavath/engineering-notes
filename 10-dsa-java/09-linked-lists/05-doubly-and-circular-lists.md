# 05 — Doubly & Circular Lists

> Gain $O(1)$ bidirectional navigation, self-unlinking, and wrap-around rings using `prev`/`next` pointers and sentinel head/tail pairs.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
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
- **Definition:** A **doubly linked list (DLL)** stores both `prev` and `next` references per node, allowing $O(1)$ removal of any node given only a reference to that node. A **circular linked list** connects the tail back to the head (`tail.next = head`), eliminating `null` terminators.
- **Problem-Statement Signals:**
  - *Delete a node in $O(1)$ given its reference, or move backward/forward (browser history, LRU)* -> Doubly Linked List with `head` and `tail` sentinels.
  - *Ring buffer / deque / round-robin / sorted wrap-around* -> Circular list or sentinel DLL.
  - *Multilevel child lists* -> Splicing child DLLs inline while updating both `next` and `prev`.

## 2. Core Idea & Intuition
With **two sentinels** (`head` and `tail` initialized as `head.next = tail; tail.prev = head;`), every real node always has a non-null `prev` and a non-null `next`:

```text
[head] <==> [A] <==> [B] <==> [tail]
```

Unlinking `node` is always two lines—no `if (node == head)` or `if (node == tail)` checks needed:
```java
node.prev.next = node.next;
node.next.prev = node.prev;
```

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `java.util.LinkedList<E>` | JDK doubly linked `List` & `Deque` | $O(1)$ ends, $O(n)$ index | Does not expose internal `Node<E>` for $O(1)$ arbitrary unlink |
| `ArrayDeque<E>` | Array-backed `Deque` | $O(1)$ amortized ends | Preferred over `LinkedList` for standard queue/deque needs |
| Custom `DNode` + Sentinels | Needed when $O(1)$ middle unlink is required | $O(1)$ `linkAfter` / `unlink` | Must update **4** pointers on insert and **2** on unlink |

## 4. The Template(s)
```java
// dsa/templates/SentinelDLLTemplate.java
static class DNode {
    int val;
    DNode prev, next;
    DNode(int val) { this.val = val; }
}

final DNode head = new DNode(0), tail = new DNode(0);
// Constructor: head.next = tail; tail.prev = head;

void linkAfter(DNode prev, DNode node) {
    DNode next = prev.next;
    prev.next = node;
    node.prev = prev;
    node.next = next;
    next.prev = node;
}

void unlink(DNode node) {
    node.prev.next = node.next;
    node.next.prev = node.prev;
}
```

## 5. Variations & How the Template Changes
- **Circular Singly Linked List:** Loop with `do { ... cur = cur.next; } while (cur != head);` instead of `while (cur != null)` to avoid infinite loops.
- **Sorted Circular Insertion:** Watch for the **drop-off point** where `cur.val > cur.next.val` (max to min wrap-around); values `>= cur.val` or `<= cur.next.val` belong right between `cur` and `cur.next`.
- **Multilevel DLL:** When `cur.child != null`, find `childTail`, splice `[cur.child .. childTail]` between `cur` and `cur.next`, and clear `cur.child = null`.

## 6. Complexity Analysis
| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Sentinel `linkAfter` / `unlink`** | $O(1)$ | $O(1)$ | Worst-case $O(1)$ (no resizing) |
| **Circular traversal** | $O(N)$ | $O(1)$ | Stop when `cur == start` |
| **Multilevel flatten (iterative)** | $O(N)$ | $O(1)$ | Each node visited at most twice |

---

## 7. Practice Problems

### Problem 1: Insert into a Sorted Circular Singly Linked List (`Easy` | Pattern: `Circular Traversal + Boundary Check`)

> **See also:** LeetCode 708 (Insert into a Sorted Circular Linked List)

**Statement:**  
Given a node `head` in a non-decreasing circular singly linked list (not necessarily the minimum node) and an integer `val`, insert a new node with value `val` so the ring remains sorted in non-decreasing order, and return `head` (or the newly created single-node ring if `head == null`).

**Examples:**
- **Example 1:** `ring = [3 -> 4 -> 1 -> (3)], val = 2` -> `[3 -> 4 -> 1 -> 2 -> (3)]` (*Explanation: `2` fits between `1` and `3`.*)
- **Example 2:** `head = null, val = 5` -> `[5 -> (5)]` (*Explanation: Single node points to itself.*)

**Constraints:**
- $0 \le n \le 10^5$
- $-10^9 \le \text{node.val}, \text{val} \le 10^9$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Three cases: `val` fits in a normal ascending pair, `val` is a new global min/max at the wrap-around drop, or all nodes in the ring have equal values.
2. **Data structure:** Single pointer `cur` walking the ring.
3. **Algorithm sketch:** Break if `cur.val <= val && val <= cur.next.val`, OR `cur.val > cur.next.val && (val >= cur.val || val <= cur.next.val)`, OR `cur.next == head` (full loop completed).

</details>

**Approach:**  
Walking `cur` around the ring, we stop as soon as `val` belongs between `cur` and `cur.next` (either monotonically or at the wrap-around seam where `cur.val > cur.next.val`). If we return to `head` without triggering either condition, all nodes have equal values, so inserting anywhere is valid.

```java
// dsa/linkedlists/Note05Test.java — insertCircularSorted
public static ListNode insertCircularSorted(ListNode head, int val) {
    ListNode node = new ListNode(val);
    if (head == null) {
        node.next = node;
        return node;
    }
    ListNode cur = head;
    while (true) {
        if (cur.val <= val && val <= cur.next.val) {
            break;
        }
        if (cur.val > cur.next.val && (val >= cur.val || val <= cur.next.val)) {
            break;
        }
        cur = cur.next;
        if (cur == head) break;
    }
    node.next = cur.next;
    cur.next = node;
    return head;
}
```

**Dry Run:**  
`3 -> 4 -> 1 -> (3)`, `val = 2`:
1. `cur = 3`: `3 <= 2` false; `3 > 4` false. Advance `cur = 4`.
2. `cur = 4`: `4 > 1` true and `2 >= 4 || 2 <= 1` false. Advance `cur = 1`.
3. `cur = 1`: `1 <= 2 && 2 <= 3` true -> break! Insert `2` after `1`.

**Complexity:**
- **Time:** $O(N)$ — at most one full loop around the ring.
- **Space:** $O(1)$ — one new node.

**Edge Cases Checklist:**
- [x] `head == null` -> self-loop `[val]`
- [x] Single-node ring -> `cur.next == head` breaks after 1 step
- [x] All equal values (`[3, 3, 3]`) -> breaks after full loop, inserts cleanly

**Follow-Up Variations:**
- *Split circular list into two halves:* See [Note 06, Problem 4](./06-copy-list-with-random-pointer-and-clones.md#problem-4-split-circular-list-into-two-halves-medium--pattern-slowfast-circular-split).

**Also Solve:** [Note 00, Problem 2: Insert into a Sorted Singly Linked List](./00-linked-list-basics-and-dummy-nodes.md#problem-2-insert-into-a-sorted-singly-linked-list-easy--pattern-dummy-head--sorted-insertion)

**Verified:** Unit tests (`2` cases) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Remove Duplicates from an Unsorted Doubly Linked List (`Medium` | Pattern: `DLL Unlink + HashSet`)

**Statement:**  
Given the `head` of an unsorted doubly linked list (`prev`, `next`), remove all duplicate occurrences of any value so that only the **first occurrence** of each value remains. Update both `next` and `prev` pointers properly and return `head`.

**Examples:**
- **Example 1:** `head = [1 <-> 2 <-> 3 <-> 2 <-> 1 <-> 4]` -> `[1 <-> 2 <-> 3 <-> 4]`
- **Example 2:** `head = [5 <-> 5 <-> 5]` -> `[5]`

**Constraints:**
- $0 \le n \le 10^5$

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Unsorted list requires tracking seen values in $O(1)$ average time.
2. **Data structure:** `HashSet<Integer>` + DLL `unlink` updating both `prev` and `next`.
3. **Algorithm sketch:** Walk `cur`; if `!seen.add(cur.val)`, unlink `cur` by wiring `cur.prev.next = cur.next` and `cur.next.prev = cur.prev` (null-guarded).

</details>

**Approach:**  
Because the first occurrence of `head.val` is always kept, `head` itself is never deleted (`cur.prev` is always non-null when unlinking a duplicate). Still, guarding `if (cur.prev != null)` and `if (cur.next != null)` keeps the unlinking logic defensive and clean.

```java
// dsa/linkedlists/Note05Test.java — removeDuplicatesDLL
public static DNode removeDuplicatesDLL(DNode head) {
    if (head == null) return null;
    Set<Integer> seen = new HashSet<>();
    DNode cur = head;
    while (cur != null) {
        DNode next = cur.next;
        if (!seen.add(cur.val)) {
            if (cur.prev != null) cur.prev.next = cur.next;
            if (cur.next != null) cur.next.prev = cur.prev;
        }
        cur = next;
    }
    return head;
}
```

**Dry Run:**  
`[1 <-> 2 <-> 1]`:
1. `cur = 1`: `seen = {1}`.
2. `cur = 2`: `seen = {1, 2}`.
3. `cur = 1`: `seen.add(1)` is `false` -> `2.next = null`. Return `[1 <-> 2]`.

**Complexity:**
- **Time:** $O(N)$ average — `HashSet.add` is $O(1)$ expected.
- **Space:** $O(N)$ — `HashSet` of distinct values.

**Edge Cases Checklist:**
- [x] Empty list -> `null`
- [x] Tail node is a duplicate (`cur.next == null`) -> `cur.next != null` guard prevents NPE
- [x] All `prev` links remain consistent

**Follow-Up Variations:**
- *$O(1)$ space allowed to sort first:* Merge sort the DLL, then remove adjacent duplicates.

**Also Solve:** [Note 00, Problem 3: Remove Duplicates from Sorted List](./00-linked-list-basics-and-dummy-nodes.md#problem-3-remove-duplicates-from-sorted-list-keep-unique-only-medium--pattern-dummy-head--lookahead-skip)

**Verified:** Unit tests (`1` case) + randomized stress test with `prev`-link validation (`2,000` cases, seed `42`) + max-constraint timing (`~3 ms` at $N=10^5$, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Browser History Navigation (`Medium` | Pattern: `Doubly Linked List Cursor`)

> **See also:** LeetCode 1472 (Design Browser History)

**Statement:**  
Design a `BrowserHistory` class initialized at a `homepage` URL that supports:
- `visit(url)`: Navigate to `url` from the current page, **clearing all forward history**.
- `back(steps)`: Move up to `steps` pages backward in history and return the current URL.
- `forward(steps)`: Move up to `steps` pages forward in history and return the current URL.

**Examples:**
- **Example 1:** `BrowserHistory("a.com")` -> `visit("b.com")` -> `visit("c.com")` -> `back(1)` (`"b.com"`) -> `forward(1)` (`"c.com"`) -> `visit("d.com")` -> `forward(2)` (`"d.com"`) -> `back(10)` (`"a.com"`).

**Constraints:**
- Up to $5{,}000$ calls; `steps >= 0`.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Bidirectional stepping + truncating the forward tail in $O(1)$.
2. **Data structure:** Doubly linked list with a `cur` pointer.
3. **Algorithm sketch:** `visit(url)` links `newNode` after `cur` (`cur.next = node; node.prev = cur; cur = node;`), automatically dropping any old `cur.next` chain!

</details>

**Approach:**  
Assigning `cur.next = node` in `visit(url)` discards the entire forward history in $O(1)$ time (eligible for GC). `back(steps)` and `forward(steps)` simply walk `cur.prev` or `cur.next` up to `steps` times.

```java
// dsa/linkedlists/Note05Test.java — BrowserHistory
public static class BrowserHistory {
    private DNode cur;

    public BrowserHistory(String homepage) {
        cur = new DNode(homepage);
    }

    public void visit(String url) {
        DNode node = new DNode(url);
        cur.next = node;
        node.prev = cur;
        cur = node;
    }

    public String back(int steps) {
        while (steps > 0 && cur.prev != null) {
            cur = cur.prev;
            steps--;
        }
        return cur.url;
    }

    public String forward(int steps) {
        while (steps > 0 && cur.next != null) {
            cur = cur.next;
            steps--;
        }
        return cur.url;
    }
}
```

**Dry Run:**  
`a <-> b <-> c` with `cur = b`: `visit("d")` sets `b.next = d`, `d.prev = b`, `cur = d`. `c` is unreachable and GC'd.

**Complexity:**
- **Time:** `visit` $O(1)$; `back`/`forward` $O(\min(\text{steps}, \text{history length}))$.
- **Space:** $O(\text{number of visits})$.

**Edge Cases Checklist:**
- [x] `steps` exceeds available history -> clamped at `homepage` or latest page
- [x] `visit` after `back` -> clears forward history

**Follow-Up Variations:**
- *$O(1)$ `back`/`forward`:* Use an `ArrayList<String>` + `curIdx` + `maxIdx` (logical size) to get $O(1)$ jumps.

**Also Solve:** [Problem 5: Design a Circular Deque](#problem-5-design-a-circular-deque-hard--pattern-circular-sentinel-doubly-linked-list)

**Verified:** Unit tests (`4` assertions) + randomized `ArrayList` cursor stress test (`2,000` cases, seed `42`) passed on JDK `25.0.1`.

---

### Problem 4: Flatten a Multilevel Doubly Linked List (`Medium` | Pattern: `DFS / Iterative Splice`)

> **See also:** LeetCode 430 (Flatten a Multilevel Doubly Linked List)

**Statement:**  
You are given the `head` of a doubly linked list where each node has `prev`, `next`, and an optional `child` pointer to another doubly linked list (which may itself have `child` lists). Flatten the structure into a single-level doubly linked list in depth-first order (child list inserted immediately after its parent node, before the parent's `next`), setting all `child` pointers to `null`.

**Examples:**
- **Example 1:** `1 <-> 2 <-> 3` where `2.child = 4 <-> 5` -> `1 <-> 2 <-> 4 <-> 5 <-> 3`

**Constraints:**
- $0 \le n \le 10^5$ total nodes

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Whenever `cur.child != null`, the child list must be inserted between `cur` and `cur.next`.
2. **Data structure:** Iterative `cur` pointer (no recursion or stack needed!).
3. **Algorithm sketch:** Walk `childTail` to the end of `cur.child`, splice `cur.child .. childTail` between `cur` and `next`, clear `cur.child = null`, then advance `cur = cur.next` (which now enters the child list and flattens any nested children!).

</details>

**Approach:**  
Splicing `cur.child` directly into `cur.next` and then advancing `cur = cur.next` naturally visits nested children in DFS pre-order without recursion or an explicit stack!

```java
// dsa/linkedlists/Note05Test.java — flattenMultilevel
public static MNode flattenMultilevel(MNode head) {
    MNode cur = head;
    while (cur != null) {
        if (cur.child != null) {
            MNode next = cur.next;
            MNode childTail = cur.child;
            while (childTail.next != null) {
                childTail = childTail.next;
            }
            cur.next = cur.child;
            cur.child.prev = cur;
            cur.child = null;
            childTail.next = next;
            if (next != null) next.prev = childTail;
        }
        cur = cur.next;
    }
    return head;
}
```

**Dry Run:**  
`1 <-> 2 <-> 3`, `2.child = 4 <-> 5`:
1. `cur = 1`: no child -> `cur = 2`.
2. `cur = 2`: `next = 3`, `childTail = 5`. Wire `2 <-> 4 <-> 5 <-> 3`, `2.child = null`.
3. `cur` advances through `4`, `5`, `3`, flattening any deeper children.

**Complexity:**
- **Time:** $O(N)$ — each node is visited at most twice (once by `childTail`, once by `cur`).
- **Space:** $O(1)$ — iterative, zero stack.

**Edge Cases Checklist:**
- [x] `cur.next == null` when `cur.child != null` -> `if (next != null)` guards `next.prev`
- [x] Deeply nested children -> handled automatically as `cur` walks into `cur.child`

**Follow-Up Variations:**
- *Flatten a binary tree to a singly linked list:* Similar Morris-style right-splice.

**Also Solve:** [Problem 2: Remove Duplicates from Unsorted DLL](#problem-2-remove-duplicates-from-an-unsorted-doubly-linked-list-medium--pattern-dll-unlink--hashset)

**Verified:** Unit test (`1` multilevel case verifying `next`, `prev`, and `child == null`) passed on JDK `25.0.1`.

---

### Problem 5: Design a Circular Deque (`Hard` | Pattern: `Circular Sentinel Doubly Linked List`)

> **See also:** LeetCode 641 (Design Circular Deque)

**Statement:**  
Design a fixed-capacity double-ended queue `MyCircularDeque(int k)` supporting `insertFront(v)`, `insertLast(v)`, `deleteFront()`, `deleteLast()`, `getFront()`, `getRear()`, `isEmpty()`, and `isFull()` all in $O(1)$ worst-case time. `getFront()` and `getRear()` return `-1` when empty; insert/delete methods return `boolean` indicating success.

**Examples:**
- **Example 1:** `MyCircularDeque(3)` -> `insertLast(1)` (`true`) -> `insertLast(2)` (`true`) -> `insertFront(3)` (`true`) -> `insertFront(4)` (`false`) -> `getRear()` (`2`) -> `isFull()` (`true`) -> `deleteLast()` (`true`) -> `insertFront(4)` (`true`) -> `getFront()` (`4`).

**Constraints:**
- $1 \le k \le 10^5$
- Up to $10^5$ operations

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Every operation must be $O(1)$ worst-case.
2. **Data structure:** Sentinel `head` and `tail` doubly linked list + `size` and `capacity` counters.
3. **Algorithm sketch:** `insertFront` = `linkAfter(head, node)`, `insertLast` = `linkAfter(tail.prev, node)`, `deleteFront` = `unlink(head.next)`, `deleteLast` = `unlink(tail.prev)`.

</details>

**Approach:**  
Sentinel `head` and `tail` eliminate all empty/single-element special cases: `head.next` is always the front element (when `size > 0`) and `tail.prev` is always the rear element. All 8 methods execute in strict $O(1)$ worst-case time.

```java
// dsa/linkedlists/Note05Test.java — MyCircularDeque
public static class MyCircularDeque {
    private final DNode head = new DNode(0), tail = new DNode(0);
    private final int capacity;
    private int size;

    public MyCircularDeque(int k) {
        capacity = k;
        head.next = tail;
        tail.prev = head;
    }

    public boolean insertFront(int value) {
        if (isFull()) return false;
        linkAfter(head, new DNode(value));
        size++;
        return true;
    }

    public boolean insertLast(int value) {
        if (isFull()) return false;
        linkAfter(tail.prev, new DNode(value));
        size++;
        return true;
    }

    public boolean deleteFront() {
        if (isEmpty()) return false;
        unlink(head.next);
        size--;
        return true;
    }

    public boolean deleteLast() {
        if (isEmpty()) return false;
        unlink(tail.prev);
        size--;
        return true;
    }

    public int getFront() { return isEmpty() ? -1 : head.next.val; }
    public int getRear() { return isEmpty() ? -1 : tail.prev.val; }
    public boolean isEmpty() { return size == 0; }
    public boolean isFull() { return size == capacity; }

    private void linkAfter(DNode prev, DNode node) {
        DNode next = prev.next;
        prev.next = node; node.prev = prev;
        node.next = next; next.prev = node;
    }

    private void unlink(DNode node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
}
```

**Dry Run:**  
`k = 2`: `insertFront(10)` links `10` after `head`: `head <-> 10 <-> tail`, `size = 1`. `getFront()` returns `10`, `getRear()` returns `10`. `deleteLast()` unlinks `tail.prev` (`10`), `size = 0`.

**Complexity:**
- **Time:** $O(1)$ worst-case for all 8 operations.
- **Space:** $O(\min(k, \text{active elements}))$.

**Edge Cases Checklist:**
- [x] `k = 1` (front == rear)
- [x] Operations on empty or full deque

**Follow-Up Variations:**
- *Zero-allocation circular deque:* Use an `int[k]` array with modular `front` and `rear` indices for better cache locality.

**Also Solve:** [Note 07, Problem 2: LRU Cache](./07-lru-and-lfu-with-linked-structures.md#problem-2-lru-cache-linkedhashmap-vs-custom-dll-medium--pattern-hashmap--sentinel-dll)

**Verified:** Unit tests (`9` assertions) + randomized `ArrayDeque` stress test (`2,000` cases, seed `42`) + max-constraint timing (`~2 ms` for $2 \times 10^5$ ops, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Updating only `next` and forgetting `prev` in DLL | Broken backward traversal or silent corruption on next `unlink` | Always update both `prev` and `next` |
| Using `while (cur != null)` on a circular list | Infinite loop | Track `start` and stop when `cur == start` |
| Forgetting `cur.child = null` when flattening | Invalid multilevel structure | Explicitly clear `cur.child = null` |

## 9. Interview Questions & Answers
<details>
<summary>1. Why use a sentinel `head` and `tail` in a DLL instead of `null`?</summary>

Without sentinels, inserting or deleting at either end requires updating `this.head` or `this.tail` conditionally. Sentinels guarantee every real node has non-null `prev` and `next`, making `linkAfter` and `unlink` branch-free.

</details>

<details>
<summary>2. When would you choose a circular array over a DLL for a bounded deque?</summary>

A circular array (`int[k]`) uses ~4 bytes/element instead of ~40 bytes/node and has far better CPU cache locality. Choose a DLL only when you need $O(1)$ arbitrary-node removal via external node references (like LRU/LFU caches).

</details>

## 10. Quick Revise Card
- **Recognise:** $O(1)$ arbitrary unlink, bidirectional cursor, or wrap-around ring.
- **Core Template (~10 lines):**
```java
void linkAfter(DNode prev, DNode node) {
    DNode next = prev.next;
    prev.next = node; node.prev = prev;
    node.next = next; next.prev = node;
}
void unlink(DNode node) {
    node.prev.next = node.next;
    node.next.prev = node.prev;
}
```
- **Complexity:** `linkAfter` / `unlink` $O(1)$ | Circular scan $O(N)$
- **Three Pitfalls:** (1) Forgetting `prev` pointers (2) Infinite loop on circular `next` (3) Leaving `cur.child` non-null.
- **60-Second Spoken Recap:** "Doubly linked lists with `head` and `tail` sentinels make insertion and unlinking branch-free $O(1)$ operations. For circular lists, loop until `cur == start` and handle the wrap-around seam where `cur.val > cur.next.val`."
- **Flashcards:**
  - **Q1:** How many pointers change in `unlink(node)`? **A1:** Two (`node.prev.next` and `node.next.prev`).
  - **Q2:** How many pointers change in `linkAfter(prev, node)`? **A2:** Four (`prev.next`, `node.prev`, `node.next`, `next.prev`).
  - **Q3:** How do you detect the wrap-around seam in a sorted circular list? **A3:** `cur.val > cur.next.val`.
  - **Q4:** How does `BrowserHistory.visit` clear forward history in $O(1)$? **A4:** Overwrites `cur.next = newNode`.
  - **Q5:** What is the space complexity of iterative multilevel DLL flattening? **A5:** $O(1)$.

## 11. Further Reading
- [07: LRU & LFU with Linked Structures](./07-lru-and-lfu-with-linked-structures.md)

---

**Navigation:** [<- Previous](./04-two-pointer-techniques-on-lists.md) | [Module Index](./README.md) | [Next ->](./06-copy-list-with-random-pointer-and-clones.md)
