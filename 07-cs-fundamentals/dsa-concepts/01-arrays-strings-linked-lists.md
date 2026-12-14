# Arrays, Strings & Linked Lists

> **Summary:** Contiguous linear structures (arrays and strings) optimize for $O(1)$ random access and CPU cache locality, whereas pointer-linked structures (linked lists) optimize for $O(1)$ structural splicing at known positions.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DSA Concepts |
| **Level** | Beginner |
| **Prerequisites** | [Complexity Analysis](./00-complexity-analysis.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
- **Static Array:** A fixed-size, contiguous block of memory storing homogeneous elements, where element $i$ sits at `base_address + i * element_size`.
- **Dynamic Array:** A resizable array wrapper that allocates a contiguous buffer and grows geometrically (typically $1.5\times$ or $2\times$) when capacity is exhausted.
- **String:** A sequence of characters (code units/code points), implemented either as a mutable byte/char array or an **immutable** contiguous buffer (as in Java and Python).
- **Linked List:** A sequence of heap-allocated nodes connected by pointers/references—**Singly Linked** (`next`), **Doubly Linked** (`prev` + `next`), or **Circular**.

## 2. Why It Exists
Linear data structures model ordered sequences, but no single memory layout wins at everything. Contiguous layouts give $O(1)$ indexing and hardware cache prefetching, yet inserting in the middle requires shifting $O(n)$ elements and resizing requires copying. Linked layouts eliminate shifting and contiguous allocation requirements by scattering nodes across the heap, trading away $O(1)$ random access and spatial locality for $O(1)$ pointer rewiring.

## 3. Intuition & Analogy
- **Array:** Numbered lockers in a single hallway. Knowing locker #42 lets you walk straight to it in one step, but squeezing a new locker between #5 and #6 forces you to renumber and shift every locker after #5.
- **Linked List:** A scavenger hunt where each clue tells you where the next clue is hidden. You can insert a new clue anywhere by changing one note, but to find clue #42 you must follow clues #1 through #41 first.

## 4. How It Works

```mermaid
flowchart LR
    subgraph Array["Contiguous Array (Base = 1000, size = 4B)"]
        direction LR
        A0["[0] @1000"] --- A1["[1] @1004"] --- A2["[2] @1008"] --- A3["[3] @1012"]
    end
    subgraph List["Doubly Linked List (Scattered Heap Nodes)"]
        direction LR
        N0["Head: val | next"] <--> N1["val | prev/next"] <--> N2["Tail: val | prev"]
    end
```

### Key Algorithmic Patterns (Conceptual)
- **Two Pointers:** Maintain two indices/references moving toward each other (e.g., sorted pair sum, palindrome check) or in the same direction (sliding window, fast/slow cycle detection).
- **Prefix Sums:** Precompute cumulative sums $P[i] = \sum_{k=0}^{i-1} A[k]$ in $O(n)$ so any range sum $[L, R]$ is answered in $O(1)$ via $P[R+1] - P[L]$.
- **Floyd's Cycle Detection (Tortoise & Hare):** Two pointers moving at speeds $1$ and $2$ meet inside a cycle if and only if one exists, in $O(n)$ time and $O(1)$ space.
- **Dummy (Sentinel) Head:** A placeholder node before the real head of a linked list that eliminates special-case `head == null` branching during insertions/deletions.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Contiguous Memory** | Elements stored back-to-back with zero gaps, enabling pointer arithmetic and cache-line prefetching. |
| **Cache Locality (Spatial)** | Tendency of CPU caches to load an entire 64-byte cache line; sequential array reads hit L1/L2 cache. |
| **Pointer Chasing** | Following heap references in a linked list, causing frequent CPU cache misses. |
| **String Immutability** | Design where a string's characters cannot be modified in place; edits produce a new string object. |
| **String Interning** | Storing a single shared copy of identical immutable string literals to save memory. |
| **Sentinel / Dummy Node** | Artificial boundary node simplifying edge cases at the head or tail of a linked list. |
| **Sliding Window** | Maintaining a contiguous subarray/substring $[L, R]$ that expands and shrinks monotonically in $O(n)$ total time. |

## 6. Worked Example / Numerical
**Cache-Line Impact & Memory Overhead (64-bit System):**
Suppose we store $1{,}000{,}000$ 64-bit integers (`8 bytes` each):
- **Contiguous Array:** $10^6 \times 8\text{ B} = 8\text{ MB}$. A 64-byte CPU cache line holds $8$ consecutive integers per fetch. Sequential scan needs $\sim 125{,}000$ cache-line loads.
- **Doubly Linked List:** Each node holds `value` (8 B) + `prev` (8 B) + `next` (8 B) + allocator header ($\approx 16$ B) $\approx 40\text{ B}$ per node $\implies 40\text{ MB}$ ($5\times$ memory). Every step can jump to a different cache line, causing up to $1{,}000{,}000$ cache misses ($8\times$ more cache traffic, plus stall latency).

**Immutable String Concatenation Trap:**
Concatenating $n$ single-character strings in a loop (`s = s + ch`) allocates buffers of size $1, 2, 3, \dots, n$:
$$\text{Total bytes copied} = \sum_{k=1}^{n} k = \frac{n(n+1)}{2} = \Theta(n^2)$$
Using a mutable buffer (`StringBuilder` / `list` + `join`) reduces this to $\Theta(n)$ amortized.

## 7. Advantages, Disadvantages & Trade-Offs
- **Arrays:** Fast $O(1)$ indexing and superior cache performance; expensive $O(n)$ mid-array insert/delete and occasional $O(n)$ resize spikes.
- **Linked Lists:** $O(1)$ insert/delete *given the node pointer* and no contiguous allocation needed; $O(n)$ search/indexing, high per-node pointer overhead, and poor cache locality.
- **Immutable Strings:** Thread-safe, hash-cacheable, safe for interning and map keys; $O(n)$ cost per modification.

## 8. Comparison Table
| Operation | Static Array | Dynamic Array | Singly Linked List | Doubly Linked List |
| :--- | :---: | :---: | :---: | :---: |
| **Access by index** | $O(1)$ | $O(1)$ | $O(n)$ | $O(n)$ |
| **Search (unsorted)** | $O(n)$ | $O(n)$ | $O(n)$ | $O(n)$ |
| **Insert at head** | $O(n)$ | $O(n)$ | $O(1)$ | $O(1)$ |
| **Insert at tail** | N/A (fixed) | $O(1)$ amortized | $O(1)$ (with tail ptr) | $O(1)$ |
| **Delete given node ref** | $O(n)$ | $O(n)$ | $O(n)$ (need prev)* | $O(1)$ |
| **Memory overhead** | Minimal | Unused capacity | 1 ptr/node | 2 ptrs/node |
| **Cache locality** | Excellent | Excellent | Poor | Poor |

*\*Except the copy-next-and-delete trick for non-tail nodes.*

## 9. Real-World Usage
- **Arrays/Dynamic Arrays:** Default sequence container in nearly all applications, matrix/tensor storage, image framebuffers, and hash table buckets.
- **Doubly Linked Lists:** LRU Cache eviction queues (paired with a hash map for $O(1)$ lookup + $O(1)$ move-to-front), OS process/run queues, browser history, and undo/redo chains.
- **Strings:** Text editors often use **Ropes** (trees of string chunks) or **Gap Buffers** instead of flat arrays to avoid $O(n)$ mid-document shifts.
- For language-specific implementations (`ArrayList`, `LinkedList`, `StringBuilder`, Python `list`/`str`), see [Java Notes](../../01-languages/java/README.md) and [Python Notes](../../01-languages/python/02-data-structures/README.md).

## 10. Common Misconceptions
1. **"Linked lists are faster than arrays for insertions."** Only at the head, or *when you already hold a pointer to the target node*. Finding the $k$-th position still costs $O(n)$, and in practice arrays often beat linked lists even for mid-list edits up to thousands of elements due to cache locality.
2. **"Strings are always $O(1)$ to index."** True for fixed-width encodings (ASCII, UTF-32), but **false** for variable-width encodings like UTF-8 when indexing by Unicode code point rather than byte offset.
3. **"Singly linked list deletion at a given node is $O(1)$."** Not cleanly—you need the *previous* node to rewire `prev.next`, unless you overwrite the node with `node.next`'s data (which fails for the tail node).

## 11. Quick Revision
- **Arrays:** $O(1)$ index, $O(n)$ mid-insert/delete, high cache locality.
- **Dynamic Arrays:** Geometric growth ($1.5\times$–$2\times$) gives $O(1)$ amortized append.
- **Linked Lists:** $O(1)$ splice with node reference, $O(n)$ lookup, high pointer overhead, poor cache locality.
- **Immutable Strings:** Safe as map keys and across threads, but naive loop concatenation is $O(n^2)$.
- **Core Patterns:** Two Pointers, Sliding Window, Prefix Sums, Floyd's Cycle Detection, Dummy Head.
- **1-Minute Spoken Interview Answer:** "Arrays store elements contiguously in memory, giving $O(1)$ random access and great CPU cache locality, while dynamic arrays use geometric resizing for $O(1)$ amortized appends. Their weakness is $O(n)$ mid-array insertion or deletion due to shifting. Linked lists scatter nodes on the heap connected by pointers, giving $O(1)$ insertion or deletion when you already have the node reference, at the cost of $O(n)$ indexing, extra pointer memory, and cache misses. In practice, arrays win by default for most workloads, while doubly linked lists shine when paired with a hash map—such as in an LRU cache—where $O(1)$ node eviction is required."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is array random access $O(1)$ while linked list access is $O(n)$?</summary>

- **Concise Answer (2–5 sentences):** An array occupies a contiguous block of memory, so the address of index $i$ is computed directly in one arithmetic step: `base + i * element_size`. A linked list scatters nodes across the heap, so finding the $i$-th node requires following $i$ `next` pointers sequentially.
- **Go Deeper:** Beyond asymptotic complexity, array access benefits from hardware prefetching, whereas linked list traversal triggers dependent memory loads that stall the CPU pipeline.
- **Likely Follow-Up:** Does a 2D array still have $O(1)$ access? Yes, via row-major (`base + (r * cols + c) * size`) or column-major offset math (or two pointer dereferences for jagged arrays).
- **Common Trap:** Saying arrays are $O(1)$ because "memory is fast"—the real reason is contiguous layout enabling direct address arithmetic.
</details>

<details>
<summary>2. [Basic] Compare Singly Linked Lists and Doubly Linked Lists.</summary>

- **Concise Answer (2–5 sentences):** A singly linked list stores one `next` pointer per node, using less memory and simpler updates, but can only traverse forward. A doubly linked list stores both `prev` and `next` pointers, allowing bidirectional traversal and $O(1)$ deletion of any arbitrary node given only a reference to that node.
- **Go Deeper:** Doubly linked lists are essential when you hold direct references to middle nodes (e.g., from a hash map in an LRU cache) and need to unlink them without scanning from the head to find `prev`.
- **Likely Follow-Up:** Can you simulate a doubly linked list with one pointer field? Yes, an XOR linked list stores `prev ^ next`, though it breaks garbage collectors and is rarely used in practice.
- **Common Trap:** Claiming singly linked lists can delete any node in $O(1)$—they cannot delete the tail node in $O(1)$ without a `prev` pointer.
</details>

<details>
<summary>3. [Basic] Why are strings immutable in languages like Java and Python, and what is the performance risk?</summary>

- **Concise Answer (2–5 sentences):** Immutability makes strings thread-safe, prevents accidental mutation when shared, enables string interning, and allows their hash codes to be cached safely for hash maps. The performance risk is that repeated concatenation in a loop creates $O(n)$ intermediate copies, leading to $O(n^2)$ total time and garbage-collection pressure.
- **Go Deeper:** If a mutable string were used as a hash map key and then modified, its hash code would change and the key would become unreachable in the wrong bucket.
- **Likely Follow-Up:** How do you avoid the $O(n^2)$ concatenation trap? Use a mutable buffer (`StringBuilder` in Java, or append to a `list` and `"".join()` in Python) for $O(n)$ total time.
- **Common Trap:** Thinking `s += ch` is $O(1)$ just because it looks like a single-line assignment.
</details>

<details>
<summary>4. [Intermediate] Explain why arrays often outperform linked lists even for workloads with frequent insertions.</summary>

- **Concise Answer (2–5 sentences):** Modern CPUs rely heavily on L1/L2 caches and hardware prefetchers that load contiguous 64-byte cache lines. Arrays fit multiple elements per cache line and allow vectorized `memmove` shifts, whereas linked lists incur pointer-chasing cache misses just to locate the insertion point.
- **Go Deeper:** Shifting $1{,}000$ contiguous integers with `memmove` takes nanoseconds inside L1 cache, while chasing $1{,}000$ scattered heap pointers across RAM can take microseconds.
- **Likely Follow-Up:** When does a linked list actually win? When you already hold a direct pointer to the insertion/deletion node (so no $O(n)$ search is needed) and elements are large or cannot be moved in memory (e.g., intrusive kernel lists).
- **Common Trap:** Relying purely on Big-O without accounting for cache-miss latency.
</details>

<details>
<summary>5. [Intermediate] How does Floyd's Cycle Detection algorithm work, and why do the pointers always meet?</summary>

- **Concise Answer (2–5 sentences):** Floyd's algorithm uses a slow pointer advancing $1$ step and a fast pointer advancing $2$ steps per iteration. If there is no cycle, the fast pointer reaches `null`; if there is a cycle, both enter it and the fast pointer closes the gap to the slow pointer by $1$ node per step, guaranteeing a meeting in $O(n)$ time and $O(1)$ space.
- **Go Deeper:** Once they meet inside the cycle, resetting one pointer to `head` and advancing both at speed $1$ makes them meet at the exact cycle entry node. This works because $2(F + a) = F + a + kC \implies F + a = kC \implies F \equiv C - a \pmod C$.
- **Likely Follow-Up:** What is the alternative if $O(n)$ space is allowed? A hash set of visited node references.
- **Common Trap:** Thinking the fast pointer might "jump over" the slow pointer without meeting; because the relative speed difference is $2 - 1 = 1$, the gap shrinks by exactly $1$ each step.
</details>

<details>
<summary>6. [Intermediate] What is the Sliding Window pattern, and what property must hold for it to stay $O(n)$?</summary>

- **Concise Answer (2–5 sentences):** Sliding Window maintains a contiguous range $[L, R]$ over an array or string, expanding $R$ and shrinking $L$ to track a constraint (like sum $\le K$ or unique characters). It runs in $O(n)$ time because both $L$ and $R$ move monotonically forward at most $n$ times each.
- **Go Deeper:** Monotonicity is crucial: adding an element must consistently move the window toward/away from validity (e.g., non-negative numbers for sum $\le K$).
- **Likely Follow-Up:** Why does Sliding Window fail for "longest subarray with sum $= K$" when negative numbers are allowed? Because shrinking $L$ could either increase or decrease the sum, breaking monotonicity; you need Prefix Sums + Hash Map instead.
- **Common Trap:** Applying Sliding Window to arrays with negative numbers for sum-bounded problems.
</details>

<details>
<summary>7. [Advanced] How would you design a text editor's internal buffer for large documents with frequent cursor edits?</summary>

- **Concise Answer (2–5 sentences):** A flat array costs $O(n)$ per mid-file keystroke, and a per-character linked list wastes huge memory. Production editors use a **Gap Buffer** (an array with an unused gap positioned at the cursor, making local edits $O(1)$), a **Rope** (a balanced binary tree of string chunks giving $O(\log n)$ edits), or a **Piece Table** (an append-only buffer + descriptor spans).
- **Go Deeper:** VS Code switched from an array-of-lines to a Piece Tree (red-black tree of piece table nodes) to keep memory low and undo/redo fast on multi-megabyte files.
- **Likely Follow-Up:** What is the trade-off of a Gap Buffer? Moving the cursor far away requires shifting the gap, which is $O(\text{distance})$, though local typing is $O(1)$.
- **Common Trap:** Suggesting a linked list of characters—pointer overhead would exceed the text size by $8\times$–$16\times$.
</details>

<details>
<summary>8. [Advanced] What is an intrusive linked list, and why do OS kernels use it instead of standard node wrappers?</summary>

- **Concise Answer (2–5 sentences):** An intrusive linked list embeds the `prev`/`next` link fields directly inside the data struct itself rather than wrapping the data in a separate heap-allocated node. This eliminates an extra heap allocation per element, improves cache locality, and allows an object to be unlinked in $O(1)$ without searching.
- **Go Deeper:** In the Linux kernel (`struct list_head`), a single struct can even belong to multiple lists simultaneously by embedding multiple `list_head` fields, and `container_of` recovers the enclosing struct pointer from the link address.
- **Likely Follow-Up:** What is the main downside of intrusive lists? The data type is coupled to the container, and an object cannot easily be placed in the same list twice.
- **Common Trap:** Assuming standard library linked lists (`std::list`, `java.util.LinkedList`) are intrusive; they allocate separate wrapper nodes.
</details>

## 13. Practice Problems with Solutions
1. **In a singly linked list of length $10^6$, what is the cost of reversing it in-place?**
   - *Solution:* $O(n)$ time and $O(1)$ auxiliary space using three pointers (`prev`, `curr`, `next`).
2. **Given an array of $n$ integers and $q$ static range-sum queries, compare brute force vs. prefix sums.**
   - *Solution:* Brute force takes $O(q \cdot n)$ time and $O(1)$ space. Prefix sums take $O(n)$ preprocessing + $O(1)$ per query = $O(n + q)$ time and $O(n)$ space.
3. **Why is finding the middle of a singly linked list $O(n)$ even with fast/slow pointers?**
   - *Solution:* Fast/slow pointers avoid a *second* pass (one pass instead of two), but the fast pointer still traverses $n/2$ steps, which is $\Theta(n)$.

## 14. Further Reading
- [MIT 6.006: Sequences & Linked Lists](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- [VS Code Text Buffer Reimplementation (Piece Tree)](https://code.visualstudio.com/blogs/2018/03/23/text-buffer-reimplementation)
- [Wikipedia: Dynamic Array](https://en.wikipedia.org/wiki/Dynamic_array)

---
**Navigation:** [Previous: Complexity Analysis](./00-complexity-analysis.md) | [Module Index](./README.md) | [Next: Stacks, Queues & Hashing](./02-stacks-queues-hashing.md)
