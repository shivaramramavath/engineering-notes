# `Queue`, `Deque`, and `ArrayDeque`

> Resizable circular-array double-ended queue (`ArrayDeque`) — Java's standard $O(1)$ amortized structure for both FIFO queues (BFS) and LIFO stacks (DFS, monotonic stacks).

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [01-arraylist-and-dynamic-arrays](./01-list-arraylist-linkedlist-and-legacy.md), [02-linkedlist-and-list-comparison](./01-list-arraylist-linkedlist-and-legacy.md) |
| **Estimated Time** | 30–40 min |
| **Java Version** | Java 17+ (`Deque`); Java 21+ adds `SequencedCollection` (`reversed()`) |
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

`Queue<E>` models a FIFO (First-In, First-Out) sequence, while `Deque<E>` ("double-ended queue") extends `Queue<E>` to support $O(1)$ insertion and removal at **both** ends. In Java 21+, `Deque<E>` also extends `SequencedCollection<E>` `(Java 21+)`.

```mermaid
classDiagram
    class Collection~E~ {
        <<interface>>
    }
    class SequencedCollection~E~ {
        <<interface Java 21+>>
        +reversed()
    }
    class Queue~E~ {
        <<interface>>
        +offer(E)
        +poll()
        +peek()
    }
    class Deque~E~ {
        <<interface>>
        +addFirst(E)
        +addLast(E)
        +pollFirst()
        +pollLast()
    }
    class ArrayDeque~E~
    class LinkedList~E~

    Collection <|-- SequencedCollection
    SequencedCollection <|-- Deque
    Collection <|-- Queue
    Queue <|-- Deque
    Deque <|.. ArrayDeque
    Deque <|.. LinkedList
```

`ArrayDeque<E>` is the default choice for **both** queues and stacks in Java:
- Faster than legacy `Stack<E>` (which extends `Vector` and synchronizes every method).
- Faster and more memory-efficient than `LinkedList<E>` (contiguous array, better CPU cache locality, zero per-node allocation).

---

## 2. Internal Structure & How It Works

`ArrayDeque` is backed by a **circular array** `Object[] elements` with two indices: `head` (index of the front element) and `tail` (index where the next back element will be inserted).

```text
Index:   0     1     2     3     4     5     6     7
       [ 40 |  50 | null | null | null | 10 | 20 | 30 ]
                   ^                     ^
                  tail                  head
Logical deque order: 10, 20, 30, 40, 50
```

- **Wrap-around:** Advancing past `elements.length - 1` wraps to `0`; retreating past `0` wraps to `elements.length - 1`.
- **Resizing:** When `head == tail` after an insertion (array is full), `ArrayDeque` allocates a larger `Object[]` and copies the two contiguous segments (`[head..len-1]` followed by `[0..tail-1]`) into `[0..oldLen-1]`, resetting `head = 0` and `tail = oldLen`.
- **Nulls prohibited:** `null` is used internally to mark empty slots in `elements[]` so they can be GC'd; therefore `ArrayDeque` throws `NullPointerException` if you insert `null`.

### `Queue` vs `Deque` Method Cheat Sheet

| Action | Throws on Empty / Full | Returns `null` / `false` |
| :--- | :--- | :--- |
| **Insert at tail** | `add(e)` / `addLast(e)` | `offer(e)` / `offerLast(e)` |
| **Remove from head** | `remove()` / `removeFirst()` | `poll()` / `pollFirst()` |
| **Inspect head** | `element()` / `getFirst()` | `peek()` / `peekFirst()` |
| **Stack push / pop / peek** | `push(e)` / `pop()` | `offerFirst(e)` / `pollFirst()` / `peekFirst()` |

---

## 3. Operation Complexity Table

| Operation | Average | Worst Case | Notes |
| :--- | :---: | :---: | :--- |
| `addFirst` / `addLast` / `offerFirst` / `offerLast` | $O(1)$ amortized | $O(n)$ | Resizes circular array when full |
| `pollFirst` / `pollLast` / `removeFirst` / `removeLast` | $O(1)$ | $O(1)$ | Clears slot to `null` for GC |
| `peekFirst` / `peekLast` / `getFirst` / `getLast` | $O(1)$ | $O(1)$ | Direct array read at `head` or `tail - 1` |
| `push` / `pop` | $O(1)$ amortized / $O(1)$ | $O(n)$ / $O(1)$ | Delegates to `addFirst` / `removeFirst` |
| `remove(Object)` / `contains(Object)` | $O(n)$ | $O(n)$ | Linear scan through circular buffer |
| `size()` / `isEmpty()` | $O(1)$ | $O(1)$ | Computed from `head`, `tail`, `elements.length` |

---

## 4. When to Use (and When NOT to Use)

- **Use `ArrayDeque` when:**
  - Implementing BFS (`offerLast` / `pollFirst`), DFS or parenthesis/expression parsing (`push` / `pop`), or sliding-window monotonic queues (`offerLast` / `pollLast` / `pollFirst`).
- **Do NOT use `ArrayDeque` when:**
  - You need `null` elements $\rightarrow$ use `LinkedList` (rarely needed in DSA).
  - You need random access by index (`get(i)`) $\rightarrow$ use `ArrayList`.
  - You need priority ordering $\rightarrow$ use `PriorityQueue`.
  - You need thread-safe blocking queues $\rightarrow$ use `ArrayBlockingQueue` or `ConcurrentLinkedDeque`.

---

## 5. Iteration & Modification Rules

- Iterating an `ArrayDeque` with enhanced `for` traverses from `head` to `tail` (FIFO order).
- **Reverse iteration:**
  - **Java 21+:** `deque.reversed()` `(Java 21+)` returns a reverse-ordered `Deque` view.
  - **Java 17 equivalent:** Use `Iterator<E> it = deque.descendingIterator();` in a `while (it.hasNext())` loop.
- Iterators are **fail-fast** (`ConcurrentModificationException` if structurally modified outside `Iterator.remove()`).

---

## 6. Common Pitfalls

| Pitfall | Symptom | Fix |
| :--- | :--- | :--- |
| **Inserting `null` into `ArrayDeque`** | `NullPointerException` at runtime. | Use a sentinel value or `LinkedList` if `null` elements are genuinely required. |
| **Mixing `push`/`pop` with `offer`/`poll`** | `push` inserts at `head`, `offer` inserts at `tail` — mixing them scrambles order. | Stick to `push`/`pop`/`peek` for stacks, and `offerLast`/`pollFirst`/`peekFirst` for queues. |
| **Using legacy `Stack<E>`** | Unnecessary synchronization overhead on every call; violates modern Java conventions. | Always use `Deque<E> stack = new ArrayDeque<>();`. |
| **Calling `remove()` / `pop()` on empty deque** | `NoSuchElementException`. | Check `!deque.isEmpty()` first, or use `poll()` / `pollFirst()` which returns `null`. |

---

## 7. Usage Snippets

### Snippet 1: FIFO Queue & LIFO Stack with `ArrayDeque`

```java
// collections/ArrayDequeQueueAndStack.java
import java.util.*;

public class ArrayDequeQueueAndStack {
    public static void main(String[] args) {
        // 1. FIFO Queue (BFS)
        Deque<Integer> queue = new ArrayDeque<>();
        queue.offerLast(10);
        queue.offerLast(20);
        System.out.println(queue.pollFirst()); // 10

        // 2. LIFO Stack (Valid Parentheses)
        Deque<Character> stack = new ArrayDeque<>();
        String s = "({[]})";
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (c == '(' || c == '{' || c == '[') {
                stack.push(c);
            } else if (!stack.isEmpty()) {
                stack.pop();
            }
        }
        System.out.println(stack.isEmpty()); // true
    }
}
```

### Snippet 2: Monotonic Deque for Sliding Window Maximum

```java
// collections/SlidingWindowMaxDeque.java
import java.util.*;

public class SlidingWindowMaxDeque {
    public static int[] maxSlidingWindow(int[] nums, int k) {
        int[] res = new int[nums.length - k + 1];
        Deque<Integer> dq = new ArrayDeque<>(); // stores indices in decreasing value order
        for (int i = 0; i < nums.length; i++) {
            while (!dq.isEmpty() && dq.peekFirst() <= i - k) {
                dq.pollFirst();
            }
            while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) {
                dq.pollLast();
            }
            dq.offerLast(i);
            if (i >= k - 1) {
                res[i - k + 1] = nums[dq.peekFirst()];
            }
        }
        return res;
    }
}
```

### Snippet 3: Reverse Iteration (Java 21+ `reversed()` vs Java 17 `descendingIterator()`)

```java
// collections/DequeReverseIteration.java
import java.util.*;

public class DequeReverseIteration {
    public static void main(String[] args) {
        Deque<Integer> d = new ArrayDeque<>(List.of(1, 2, 3));

        // Java 21+ (SequencedCollection)
        for (int x : d.reversed()) {
            System.out.print(x + " "); // 3 2 1
        }
        System.out.println();

        // Java 17 equivalent
        Iterator<Integer> it = d.descendingIterator();
        while (it.hasNext()) {
            System.out.print(it.next() + " "); // 3 2 1
        }
    }
}
```

---

## 8. DSA Problems That Need It

1. **Sliding Window Maximum:** Maintain a monotonic decreasing `ArrayDeque` of indices for $O(n)$ window maximums ([06-two-pointers-and-sliding-window](../06-two-pointers-and-sliding-window/README.md); *See also: LeetCode 239 — Sliding Window Maximum*).
2. **Shortest Path in Unweighted Graph / Grid (BFS):** Standard $O(V + E)$ level-by-level traversal with `offerLast` / `pollFirst` ([14-graphs](../14-graphs/README.md); *See also: LeetCode 994 — Rotting Oranges*).
3. **0-1 BFS:** Push `0`-weight edges to `offerFirst` and `1`-weight edges to `offerLast` for $O(V + E)$ shortest paths without a `PriorityQueue` ([14-graphs](../14-graphs/README.md)).
4. **Valid Parentheses & Expression Evaluation:** Fast LIFO stack with `push` / `pop` ([10-stacks-and-queues](../10-stacks-and-queues/README.md); *See also: LeetCode 20 — Valid Parentheses*).
5. **Next Greater Element / Largest Rectangle in Histogram:** Monotonic stack using `ArrayDeque` ([10-stacks-and-queues](../10-stacks-and-queues/README.md); *See also: LeetCode 84 — Largest Rectangle in Histogram*).

---

## 9. Interview Questions & Answers

<details>
<summary>1. Why should you prefer ArrayDeque over Stack and LinkedList in Java?</summary>

`Stack` extends `Vector`, so every `push`/`pop`/`peek` acquires a synchronization lock, adding unnecessary single-threaded overhead. `LinkedList` allocates a heap `Node` object per element and scatters nodes across memory (poor cache locality). `ArrayDeque` uses a single contiguous circular `Object[]`, giving $O(1)$ amortized operations with minimal memory and better cache performance.

</details>

<details>
<summary>2. Why does ArrayDeque forbid null elements?</summary>

Internally, `ArrayDeque` checks `elements[head] == null` (and clears removed slots to `null`) to distinguish empty slots from occupied ones and to avoid keeping dead references. Allowing `null` would break that sentinel convention.

</details>

<details>
<summary>3. How does 0-1 BFS leverage Deque?</summary>

When edge weights are only `0` or `1`, relaxing a `0`-weight edge does not increase the current distance, so the neighbor belongs at the **front** (`offerFirst`). Relaxing a `1`-weight edge increases distance by `1`, so it belongs at the **back** (`offerLast`). This keeps the deque sorted by distance in $O(V + E)$ time instead of Dijkstra's $O((V + E)\log V)$.

</details>

---

## 10. Quick Revise Card

- **Backing Structure:** Circular `Object[] elements` with `head` and `tail` pointers; no `null` elements.
- **Key Operations:** `offerFirst`/`offerLast`/`pollFirst`/`pollLast`/`push`/`pop` are $O(1)$ amortized; `peek*` is $O(1)$; `contains`/`remove(Object)` are $O(n)$.
- **Three Pitfalls:** (1) `null` throws `NPE`; (2) mixing `push` (head) with `offer` (tail); (3) using legacy `Stack`.
- **60-Second Spoken Recap:** "`ArrayDeque` is a resizable circular-array `Deque` that replaces both `Stack` and `LinkedList` for queues, stacks, and monotonic deques. It gives $O(1)$ amortized operations at both ends with great cache locality, forbids `null` elements, and supports `reversed()` in Java 21+ or `descendingIterator()` in Java 17."
- **Flashcards:**
  - **Q:** Does `ArrayDeque.push(x)` add to the head or tail? **A:** Head (`addFirst`).
  - **Q:** What happens when `ArrayDeque` becomes full? **A:** It allocates a larger `Object[]` and unwraps `[head..end]` + `[0..tail]` into a linear prefix.
  - **Q:** What does `pollFirst()` return on an empty deque? **A:** `null` (whereas `removeFirst()` throws `NoSuchElementException`).
  - **Q:** What is the Java 17 equivalent of `deque.reversed()` `(Java 21+)`? **A:** `deque.descendingIterator()`.
  - **Q:** Time complexity of `ArrayDeque.remove(Object)`? **A:** $O(n)$ linear scan.

---

## 11. Further Reading

- [Oracle JDK 25 `ArrayDeque` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html)
- [Oracle JDK 25 `Deque` Docs](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Deque.html)

---

**Navigation:** [<- Previous](./06-enummap-identitymap-weakhashmap.md) | [Module Index](./README.md) | [Next ->](./08-priorityqueue-internals-and-comparators.md)
