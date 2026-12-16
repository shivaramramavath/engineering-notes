# Iterator Design

> Decouple traversal state from underlying containers using one-element lookahead buffers, explicit `ListIterator` stacks, 2D cursors, and $k$-way min-heaps so streaming runs lazily in $O(1)$ or $O(\log k)$ per element.

| Attribute | Value |
| :--- | :--- |
| **Level** | Easy to Hard |
| **Prerequisites** | [Module 10: Stacks & Queues](../10-stacks-and-queues/README.md), [Module 11: Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md) |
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
- **Definition:** **Lazy Iterator Design** wraps a nested, compressed, jagged, or multi-source data stream behind a standard `hasNext()` / `next()` (or `peek()`) contract without materializing the entire flattened sequence in memory.
- **Problem-Statement Signals:**
  - *"Implement `hasNext()` and `next()` without copying all elements into a list"* -> explicit cursor or stack state.
  - *"Support `peek()` on top of an existing `Iterator`"* -> one-element lookahead buffer.
  - *"Flatten nested lists / skip empty rows / decode run-length pairs on demand"* -> advance-to-next-valid-element invariant inside `hasNext()`.
  - *"Stream $k$ sorted iterators in global sorted order"* -> $k$-way min-heap holding at most one frontier element per stream.

## 2. Core Idea & Intuition
Every stateful iterator obeys one golden rule: **`hasNext()` must be idempotent and leave the cursor positioned at the next valid element.**

```
Constructor / next() ──▶ advance() skips empty buckets/lists ──▶ stops at next valid item (or EOF)
                                                                      │
hasNext() ◀── calls advance() (no-op if already positioned) ◀─────────┘
```

If you put all skipping/flattening logic in `hasNext()` (or a shared `advance()` helper called by both `hasNext()` and `next()`), then:
- Calling `hasNext()` zero times before `next()` still works.
- Calling `hasNext()` ten times in a row never skips elements.
- Empty sub-lists (`[]`), zero-count RLE runs (`[0, 9]`), and exhausted streams are skipped transparently.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `Iterator<T>` | Standard forward cursor (`hasNext`, `next`) | $O(1)$ | Calling `next()` when empty throws `NoSuchElementException` |
| `ListIterator<T>` | Bidirectional list cursor (`previous()`) | $O(1)$ | Calling `previous()` right after `next()` rewinds one step cleanly |
| `ArrayDeque<ListIterator<T>>` | Explicit DFS stack for nested structures | $O(1)$ push/pop | Never use `java.util.Stack` |
| `PriorityQueue<Cursor>` | Min-heap for $k$-way sorted stream merge | $O(\log k)$ | Use `Integer.compare(a.head, b.head)`, never `a.head - b.head` |

## 4. The Template(s)
```java
// dsa/templates/PeekingIteratorTemplate.java
import java.util.Iterator;
import java.util.NoSuchElementException;

public class PeekingIteratorTemplate<T> implements Iterator<T> {
    private final Iterator<T> it;
    private T buffered;
    private boolean hasBuffered;

    public PeekingIteratorTemplate(Iterator<T> iterator) {
        this.it = iterator;
        advance();
    }

    public T peek() {
        if (!hasBuffered) throw new NoSuchElementException();
        return buffered;
    }

    @Override
    public T next() {
        if (!hasBuffered) throw new NoSuchElementException();
        T res = buffered;
        advance();
        return res;
    }

    @Override
    public boolean hasNext() {
        return hasBuffered;
    }

    private void advance() {
        if (it.hasNext()) {
            buffered = it.next();
            hasBuffered = true;
        } else {
            buffered = null;
            hasBuffered = false;
        }
    }
}
```

## 5. Variations & How the Template Changes
- **Nested Tree/List Flattening:** Replace the single `T buffered` field with `Deque<ListIterator<NestedInteger>>`. In `hasNext()`, loop until the top `ListIterator` points to an integer (rewinding via `top.previous()`), pushing sub-list iterators and popping exhausted ones.
- **2D Jagged Matrix:** Replace the `Iterator` with `(row, col)` indices. `hasNext()` advances `while (row < vec.length && col == vec[row].length) { row++; col = 0; }`.
- **Run-Length Encoded Stream:** Track `(idx, remaining)` and consume `n` items across multiple runs in a `while` loop without mutating the input array.
- **$k$-Way Sorted Merge:** Store one `Cursor(it, head)` per non-empty stream inside a `PriorityQueue` of size $\le k$.

## 6. Complexity Analysis
| Iterator | Constructor | `hasNext()` | `next()` | Extra Space |
| :--- | :---: | :---: | :---: | :---: |
| **PeekingIterator** | $O(1)$ | $O(1)$ | $O(1)$ | $O(1)$ |
| **NestedIterator** | $O(1)$ | $O(1)$ amortized | $O(1)$ amortized | $O(D)$ (max nesting depth) |
| **Vector2D** | $O(1)$ | $O(1)$ amortized | $O(1)$ amortized | $O(1)$ |
| **RLEIterator** | $O(1)$ | — | $O(1)$ amortized per step | $O(1)$ |
| **MergingIterator** | $O(k \log k)$ | $O(1)$ | $O(\log k)$ | $O(k)$ |

## 7. Practice Problems

### Problem 1: Peeking Iterator (`Easy` | Pattern: `One-Element Lookahead Buffer`)

> **See also:** LeetCode 284 (Peeking Iterator)

**Statement:**  
Wrap a generic `Iterator<T>` in `PeekingIterator<T>` that supports `T peek()` (returning the next element without advancing the cursor) in addition to `T next()` and `boolean hasNext()`. Your implementation must also work correctly if the underlying iterator yields `null` elements.

**Examples:**
- **Example 1:** Stream `[1, 2, 3]`: `next() -> 1`, `peek() -> 2`, `next() -> 2`, `next() -> 3`, `hasNext() -> false`.

**Constraints:**
- Stream length $0 \le N \le 10^5$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `Iterator<T>` has no `peek()` method, so we must read one element ahead.
2. **Data structure:** `T buffered` + `boolean hasBuffered` (instead of checking `buffered != null`, which breaks on `null` elements).
3. **Algorithm sketch:** Eagerly load the first element in the constructor via `advance()`, and reload in `next()`.

</details>

**Approach:**  
Using a separate `boolean hasBuffered` flag alongside `T buffered` lets `PeekingIterator<T>` distinguish between "end of stream" and "the next element is `null`." Both `peek()` and `hasNext()` run in $O(1)$ worst-case time without touching the underlying iterator.

```java
// dsa/problems/Design/PeekingIterator.java
// Uses PeekingIteratorTemplate<T> from Section 4
public class PeekingIterator<T> extends PeekingIteratorTemplate<T> {
    public PeekingIterator(java.util.Iterator<T> iterator) {
        super(iterator);
    }
}
```
*(See [Section 4](#4-the-templates) for the complete `PeekingIteratorTemplate<T>` implementation.)*

**Dry Run:**  
Stream `[1, 2, 3]`:
1. Constructor calls `advance()`: `buffered = 1, hasBuffered = true`.
2. `next()`: returns `1`, calls `advance()` -> `buffered = 2, hasBuffered = true`.
3. `peek()`: returns `buffered` (`2`), cursor unchanged.
4. `next()`: returns `2`, loads `3`. `next()`: returns `3`, sets `hasBuffered = false`.

**Complexity:**
- **Time:** $O(1)$ for `peek()`, `next()`, and `hasNext()`.
- **Space:** $O(1)$ extra space.

**Edge Cases Checklist:**
- [ ] Empty iterator (`hasNext()` is immediately `false`)
- [ ] `null` elements inside the underlying stream (`hasBuffered` tracks validity)
- [ ] Multiple consecutive `peek()` calls return the same element

**Follow-Up Variations:**
- *$k$-element lookahead:* Replace `buffered` with an `ArrayDeque<T>` of size $\le k$.

**Also Solve:** [Problem 3: 2D Jagged Vector Iterator](#problem-3-2d-jagged-vector-iterator-medium--pattern-2d-cursor--empty-row-skip)

**Verified:** Unit tests (5 assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1 ms` for 100k elements, indicative) passed on JDK `25.0.1`.

---

### Problem 2: Nested Integer List Flattener (`Easy` | Pattern: `Explicit Stack of ListIterators`)

> **See also:** LeetCode 341 (Flatten Nested List Iterator)

**Statement:**  
Given a nested list of `NestedInteger` objects (each is either an `Integer` or a `List<NestedInteger>`), implement `NestedIterator` with `hasNext()` and `next()` to yield all integers in left-to-right depth-first order **lazily** (without flattening the whole structure in the constructor).

**Examples:**
- **Example 1:** `[[1, 1], 2, [], [1, [4, [6]]]]` -> `[1, 1, 2, 1, 4, 6]`.

**Constraints:**
- Total integers $\le 10^5$, nesting depth $\le 500$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Recursion flattens eagerly; an explicit stack of iterators flattens lazily.
2. **Data structure:** `ArrayDeque<ListIterator<NestedInteger>>`.
3. **Algorithm sketch:** In `hasNext()`, pop exhausted iterators; if `top.next()` is an integer, call `top.previous()` and return `true`; if it is a list, push `x.getList().listIterator()`.

</details>

**Approach:**  
Storing `ListIterator<NestedInteger>` frames on an `ArrayDeque` uses $O(D)$ space (where $D$ is the current nesting depth) instead of $O(N)$. Calling `top.previous()` when an integer is found leaves the iterator positioned right before that integer so `next()` can simply return `stack.peek().next().getInteger()`, and repeated `hasNext()` calls remain idempotent.

```java
// dsa/problems/Design/NestedIterator.java
import java.util.*;

public class NestedIterator implements Iterator<Integer> {
    public interface NestedInteger {
        boolean isInteger();
        Integer getInteger();
        List<NestedInteger> getList();
    }

    private final Deque<ListIterator<NestedInteger>> stack = new ArrayDeque<>();

    public NestedIterator(List<NestedInteger> nestedList) {
        stack.push(nestedList.listIterator());
    }

    @Override
    public Integer next() {
        if (!hasNext()) throw new NoSuchElementException();
        return stack.peek().next().getInteger();
    }

    @Override
    public boolean hasNext() {
        while (!stack.isEmpty()) {
            ListIterator<NestedInteger> top = stack.peek();
            if (!top.hasNext()) {
                stack.pop();
                continue;
            }
            NestedInteger x = top.next();
            if (x.isInteger()) {
                top.previous();
                return true;
            }
            stack.push(x.getList().listIterator());
        }
        return false;
    }
}
```

**Dry Run:**  
Input `[[1, 1], 2]`:
1. Constructor: `stack = [iter([1,1], 2)]`.
2. `hasNext()`: `top.next()` is `[1, 1]` (list) -> pushes `iter(1, 1)`. Next loop: `top.next()` is `1` (int) -> `top.previous()`, returns `true`.
3. `next()`: returns `1`.
4. `next()` (without calling `hasNext()` first): `next()` calls `hasNext()`, returns `1`.
5. Next `hasNext()`: `iter(1, 1)` is exhausted -> popped! `iter([1,1], 2)` yields `2` -> `previous()`, returns `true`.

**Complexity:**
- **Time:** $O(1)$ amortized per `hasNext()` / `next()` (each `NestedInteger` is pushed and popped once).
- **Space:** $O(D)$ where $D$ is the maximum nesting depth.

**Edge Cases Checklist:**
- [ ] Empty nested lists `[[], [[]]]` -> `hasNext()` returns `false`
- [ ] Calling `next()` directly without calling `hasNext()` first
- [ ] Calling `hasNext()` multiple times consecutively

**Follow-Up Variations:**
- *If `getList()` only returns `Iterator<NestedInteger>` (no `ListIterator`):* Store `Integer buffered` on the class instead of calling `previous()`.

**Also Solve:** [Problem 1: Peeking Iterator](#problem-1-peeking-iterator-easy--pattern-one-element-lookahead-buffer)

**Verified:** Unit tests (1 assertion) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~6 ms` for 100k elements, indicative) passed on JDK `25.0.1`.

---

### Problem 3: 2D Jagged Vector Iterator (`Medium` | Pattern: `2D Cursor + Empty-Row Skip`)

> **See also:** LeetCode 251 (Flatten 2D Vector)

**Statement:**  
Design `Vector2D(int[][] vec)` to iterate over a 2D jagged integer array (rows may have different lengths or be empty) using `int next()` and `boolean hasNext()` in $O(1)$ extra space.

**Examples:**
- **Example 1:** `vec = [[], [1, 2], [], [3], []]` -> `next()` yields `1, 2, 3`, then `hasNext() = false`.

**Constraints:**
- $0 \le \text{vec.length} \le 10^4$, total elements $\le 10^5$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Maintain `(row, col)` indices without copying into a 1D list.
2. **Data structure:** Two `int` fields: `row` and `col`.
3. **Algorithm sketch:** In `hasNext()`, advance `row` and reset `col = 0` while `row < vec.length && col == vec[row].length`.

</details>

**Approach:**  
`hasNext()` advances `(row, col)` past any empty or exhausted rows until `vec[row][col]` is valid or `row == vec.length`. `next()` delegates to `hasNext()` first, then returns `vec[row][col++]`.

```java
// dsa/problems/Design/Vector2D.java
import java.util.NoSuchElementException;

public class Vector2D {
    private final int[][] vec;
    private int row = 0;
    private int col = 0;

    public Vector2D(int[][] vec) {
        this.vec = vec;
    }

    public int next() {
        if (!hasNext()) throw new NoSuchElementException();
        return vec[row][col++];
    }

    public boolean hasNext() {
        while (row < vec.length && col == vec[row].length) {
            row++;
            col = 0;
        }
        return row < vec.length;
    }
}
```

**Dry Run:**  
`vec = [[], [1, 2], [], [3]]`:
1. `hasNext()`: `row=0, col=0 == vec[0].length(0)` -> `row=1, col=0 < 2` -> `true`.
2. `next()` -> returns `vec[1][0] = 1`, `col = 1`.
3. `next()` -> `hasNext()` true, returns `vec[1][1] = 2`, `col = 2`.
4. `hasNext()`: skips `row=1` (`col=2==2`), skips `row=2` (`col=0==0`), stops at `row=3, col=0` -> `true`.

**Complexity:**
- **Time:** $O(1)$ amortized per `next()` and `hasNext()` (each row and element is visited once).
- **Space:** $O(1)$ extra space.

**Edge Cases Checklist:**
- [ ] All rows empty (`[[], []]`) or 0 rows (`[]`)
- [ ] Trailing empty rows (`[[1], [], []]`)

**Follow-Up Variations:**
- *Support `remove()` (like `Iterator.remove()`):* Track `lastRow, lastCol` or use `List<List<Integer>>` with `Iterator<List<Integer>>` + `Iterator<Integer>`.

**Also Solve:** [Problem 4: Run-Length Encoded Sequence Iterator](#problem-4-run-length-encoded-sequence-iterator-medium--pattern-run-length-decoding-cursor)

**Verified:** Unit tests (1 assertion) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~1 ms` for 100k elements, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Run-Length Encoded Sequence Iterator (`Medium` | Pattern: `Run-Length Decoding Cursor`)

> **See also:** LeetCode 900 (RLE Iterator)

**Statement:**  
Given an even-length array `encoding` where `encoding[2*i]` is the repeat count ($\ge 0$) of value `encoding[2*i + 1]`, implement `RLEIterator(int[] encoding)` with `int next(int n)`: exhaust the next `n` elements and return the last element exhausted, or return `-1` if fewer than `n` elements remain. Do not mutate the caller's `encoding` array.

**Examples:**
- **Example 1:** `encoding = [3, 8, 0, 9, 2, 5]` (represents `[8, 8, 8, 5, 5]`): `next(2) -> 8`, `next(1) -> 8`, `next(1) -> 5`, `next(2) -> -1`.

**Constraints:**
- $0 \le \text{encoding.length} \le 2000$ (even), $0 \le \text{encoding}[2i] \le 10^9$, $1 \le n \le 10^9$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Counts can be up to $10^9$, so expanding the array takes too much time and memory.
2. **Data structure:** Even index `idx` + `int remaining` tracking unconsumed count in the current run.
3. **Algorithm sketch:** While `idx < encoding.length`: if `remaining >= n`, subtract `n` and return `encoding[idx + 1]`; else subtract `remaining` from `n` and advance `idx += 2`.

</details>

**Approach:**  
By tracking `idx` (current pair) and `remaining` (elements left in `encoding[idx]`), we skip whole runs in $O(1)$ per run without allocating or mutating `encoding`. Zero-count runs like `[0, 9]` naturally have `remaining = 0 < n` (since $n \ge 1$) and are skipped in one iteration.

```java
// dsa/problems/Design/RLEIterator.java
public class RLEIterator {
    private final int[] encoding;
    private int idx = 0;
    private int remaining;

    public RLEIterator(int[] encoding) {
        this.encoding = encoding;
        this.remaining = encoding.length > 0 ? encoding[0] : 0;
    }

    public int next(int n) {
        while (idx < encoding.length) {
            if (remaining >= n) {
                remaining -= n;
                return encoding[idx + 1];
            }
            n -= remaining;
            idx += 2;
            remaining = idx < encoding.length ? encoding[idx] : 0;
        }
        return -1;
    }
}
```

**Dry Run:**  
`encoding = [3, 8, 0, 9, 2, 5]`, `idx=0, remaining=3`:
1. `next(2)`: `3 >= 2` -> `remaining = 1`, returns `8`.
2. `next(1)`: `1 >= 1` -> `remaining = 0`, returns `8`.
3. `next(1)`: `0 < 1` -> `n=1, idx=2, remaining=0`; `0 < 1` -> `n=1, idx=4, remaining=2`; `2 >= 1` -> `remaining=1`, returns `5`.
4. `next(2)`: `1 < 2` -> `n=1, idx=6` (loop ends) -> returns `-1`.

**Complexity:**
- **Time:** $O(P)$ total across all `next(n)` calls where $P = \text{encoding.length} / 2$ ($O(1)$ amortized per step).
- **Space:** $O(1)$ extra space.

**Edge Cases Checklist:**
- [ ] Empty `encoding` array (`encoding.length == 0`)
- [ ] Zero-count runs `[0, 9]`
- [ ] Exhausting the stream partway through a `next(n)` call returns `-1` and leaves `idx >= encoding.length`

**Follow-Up Variations:**
- *`long n` steps:* Change `n` and `remaining` to `long` if step counts can exceed `Integer.MAX_VALUE`.

**Also Solve:** [Problem 3: 2D Jagged Vector Iterator](#problem-3-2d-jagged-vector-iterator-medium--pattern-2d-cursor--empty-row-skip)

**Verified:** Unit tests (4 assertions) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~0.5 ms` for 100k calls, indicative) passed on JDK `25.0.1`.

---

### Problem 5: Sorted $k$-List Merging Iterator (`Hard` | Pattern: `$k$-Way Min-Heap Iterator`)

> **See also:** Streaming iterator version of LeetCode 23 (Merge k Sorted Lists)

**Statement:**  
Given `k` sorted lists of integers `List<List<Integer>> lists` (some of which may be empty), implement `MergingIterator` supporting `boolean hasNext()` and `Integer next()` to yield all elements in non-decreasing global order lazily.

**Examples:**
- **Example 1:** `[[1, 4, 5], [], [1, 3, 4], [2, 6]]` -> `1, 1, 2, 3, 4, 4, 5, 6`.

**Constraints:**
- $0 \le k \le 10^4$, total elements $N \le 10^5$, values in $[-10^9, 10^9]$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** At any moment, the next global minimum must be the head of one of the $k$ active lists.
2. **Data structure:** `PriorityQueue<Cursor>` ordered by `Integer.compare(a.head, b.head)` (never `a.head - b.head`!).
3. **Algorithm sketch:** Seed the heap with one `Cursor(it, it.next())` per non-empty list. On `next()`, poll the smallest `Cursor`, yield `cur.head`, and if `cur.it.hasNext()`, update `cur.head` and re-offer `cur`.

</details>

**Approach:**  
Wrapping each active list's `Iterator<Integer>` in a lightweight `Cursor` holding its current `head` element lets the `PriorityQueue` maintain the $k$ frontier elements in $O(k)$ space. Polling the minimum and advancing that single iterator takes $O(\log k)$ per element.

```java
// dsa/problems/Design/MergingIterator.java
import java.util.*;

public class MergingIterator implements Iterator<Integer> {
    private static final class Cursor {
        final Iterator<Integer> it;
        int head;

        Cursor(Iterator<Integer> it) {
            this.it = it;
            this.head = it.next();
        }
    }

    private final PriorityQueue<Cursor> pq = new PriorityQueue<>(
            (a, b) -> Integer.compare(a.head, b.head)
    );

    public MergingIterator(List<List<Integer>> lists) {
        for (List<Integer> list : lists) {
            Iterator<Integer> it = list.iterator();
            if (it.hasNext()) {
                pq.offer(new Cursor(it));
            }
        }
    }

    @Override
    public boolean hasNext() {
        return !pq.isEmpty();
    }

    @Override
    public Integer next() {
        if (pq.isEmpty()) throw new NoSuchElementException();
        Cursor cur = pq.poll();
        int val = cur.head;
        if (cur.it.hasNext()) {
            cur.head = cur.it.next();
            pq.offer(cur);
        }
        return val;
    }
}
```

**Dry Run:**  
`[[1, 4], [], [1, 3], [2]]`:
1. Constructor seeds `pq` with `1 (list 0)`, `1 (list 2)`, `2 (list 3)` (skips empty list 1).
2. `next()` polls `1 (list 0)`, advances it to `4`, re-offers `4`. Heap: `{1, 2, 4}`.
3. `next()` polls `1 (list 2)`, advances it to `3`, re-offers `3`. Heap: `{2, 3, 4}`.
4. `next()` polls `2 (list 3)`, exhausted -> not re-offered. Heap: `{3, 4}`.

**Complexity:**
- **Time:** $O(k \log k)$ construction; $O(1)$ `hasNext()`; $O(\log k)$ per `next()`.
- **Space:** $O(k)$ for the heap.

**Edge Cases Checklist:**
- [ ] All lists empty or `lists` itself empty -> `hasNext()` is `false`
- [ ] Values spanning `Integer.MIN_VALUE` to `Integer.MAX_VALUE` (handled safely via `Integer.compare`)

**Follow-Up Variations:**
- *Deduplicating merge:* Loop `while (hasNext() && peek == lastYielded) next()` by wrapping `MergingIterator` in `PeekingIterator` (Problem 1)!

**Also Solve:** [05: Twitter Feed & News Feed Design (Problem 2: Pull-Model News Feed)](./05-twitter-feed-and-news-feed-design.md#problem-2-pull-model-news-feed-k-way-heap-merge-medium--pattern-pull-on-read-k-way-heap-merge)

**Verified:** Unit tests (1 assertion) + randomized stress test (`2,000` cases, seed `42`) + max-constraint timing (`~8 ms` for 100k elements across 100 lists, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Advancing the cursor inside `next()` only, not `hasNext()` | `hasNext()` returns `true` before empty trailing rows/lists, then `next()` crashes | Put skipping logic in `hasNext()` and have `next()` call `hasNext()` |
| Checking `buffered != null` in `PeekingIterator` | Fails if the stream legitimately contains `null` | Use a dedicated `boolean hasBuffered` flag |
| Using `(a, b) -> a.head - b.head` in `MergingIterator` | Integer overflow flips sort order on extreme values | Always use `Integer.compare(a.head, b.head)` |
| Mutating `encoding[idx]` in `RLEIterator` | Corrupts caller's array if reused | Keep a separate `int remaining` field |

## 9. Interview Questions & Answers
<details>
<summary>1. Why should a NestedIterator avoid flattening into an ArrayList in the constructor?</summary>

Eager flattening takes $O(N)$ time and $O(N)$ space upfront even if the caller only reads the first 5 elements and stops. An explicit `ListIterator` stack uses $O(D)$ space (nesting depth) and pays $O(1)$ amortized work per consumed element.

</details>

<details>
<summary>2. What is the idempotence contract of Iterator.hasNext()?</summary>

Calling `hasNext()` multiple times in a row without calling `next()` must return the same boolean result and must not consume or skip any element. Placing `top.previous()` in `NestedIterator` and keeping `hasBuffered` in `PeekingIterator` preserves this invariant.

</details>

## 10. Quick Revise Card
- **Recognise:** "Lazy `hasNext()` / `next()`", "flatten nested/2D/RLE", "$k$-way sorted stream".
- **Core Template (~10 lines):**
```java
// Idempotent 2D cursor
public boolean hasNext() {
    while (row < vec.length && col == vec[row].length) {
        row++; col = 0;
    }
    return row < vec.length;
}
public int next() {
    if (!hasNext()) throw new NoSuchElementException();
    return vec[row][col++];
}
```
- **Complexity:** $O(1)$ amortized for Peeking/Nested/2D/RLE; $O(\log k)$ for $k$-way merge.
- **Three Pitfalls:** (1) Non-idempotent `hasNext()` (2) `null` elements breaking lookahead (3) comparator subtraction overflow.
- **60-Second Spoken Recap:** "Good iterators keep traversal lazy by doing all skipping in `hasNext()` so it stays idempotent. Use a one-element buffer for `peek()`, an explicit `ListIterator` stack for nested lists, `(row, col)` for 2D jagged arrays, `(idx, remaining)` for RLE, and a size-$k$ min-heap for $k$-way sorted merging."
- **Flashcards:**
  - **Q1:** Why use `hasBuffered` in `PeekingIterator`? **A1:** To support `null` stream elements.
  - **Q2:** How much extra space does `NestedIterator` use? **A2:** $O(D)$ where $D$ is max nesting depth.
  - **Q3:** How do you rewind a `ListIterator` after peeking an integer? **A3:** `top.previous()`.
  - **Q4:** What is the space complexity of `MergingIterator`? **A4:** $O(k)$ for $k$ streams.
  - **Q5:** Why not `a.head - b.head` in the heap comparator? **A5:** Signed 32-bit overflow.

## 11. Further Reading
- [Official Oracle JDK Docs — `Iterator`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Iterator.html)
- [Module 11: Heaps & Priority Queues](../11-heaps-and-priority-queues/README.md)

---

**Navigation:** [<- Previous](./02-min-stack-and-max-stack.md) | [Module Index](./README.md) | [Next ->](./04-randomized-set-and-insert-delete-getrandom.md)
