# Stacks, Queues & Hashing

> **Summary:** Stacks and queues enforce restricted linear access (LIFO and FIFO) for $O(1)$ endpoint operations, while hash tables map arbitrary keys to array indices via hash functions for $O(1)$ expected lookup.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DSA Concepts |
| **Level** | Beginner |
| **Prerequisites** | [Arrays, Strings & Linked Lists](./01-arrays-strings-linked-lists.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
- **Stack:** An abstract data type (ADT) following **LIFO** (Last-In, First-Out)—elements are pushed onto and popped from a single end (the top) in $O(1)$ time.
- **Queue:** An ADT following **FIFO** (First-In, First-Out)—elements are enqueued at the rear and dequeued from the front in $O(1)$ time.
- **Deque (Double-Ended Queue):** Supports $O(1)$ insertion and deletion at *both* front and rear.
- **Hash Table (Hash Map / Hash Set):** An associative structure mapping keys to values by passing each key through a **hash function** $h(k) \bmod m$ to compute a bucket index in an array of size $m$.

## 2. Why It Exists
- **Stacks & Queues** intentionally *restrict* access compared to general arrays or lists. Restricting operations makes invariants explicit, prevents accidental mid-structure corruption, and powers fundamental execution models (call stacks, DFS, BFS, task scheduling, monotonic stacks/queues for $O(n)$ range-extremum queries).
- **Hash Tables** solve the dictionary problem (insert, delete, lookup by arbitrary key) in $O(1)$ expected time without requiring keys to be small integers or comparable in sorted order.

## 3. Intuition & Analogy
- **Stack:** A stack of cafeteria plates—you always take the top plate and place clean plates on top.
- **Queue:** A checkout line at a grocery store—the first person in line is served first.
- **Hash Table:** A coat-check room with numbered cubbies. Instead of searching every cubby for "Alice's coat," a deterministic rule (e.g., first letter + length mod 26) tells the attendant which cubby to check immediately. When two coats map to the same cubby (**collision**), you either hang both on hooks inside that cubby (**chaining**) or walk to the next empty cubby (**open addressing**).

## 4. How It Works

```mermaid
flowchart LR
    K["Key k"] --> H["Hash Function h(k)"]
    H --> M["Index = h(k) mod m"]
    M --> C{"Collision?"}
    C -- "Separate Chaining" --> SC["Append to bucket list / tree"]
    C -- "Open Addressing" --> OA["Probe next slot: (idx + f(i)) mod m"]
```

### Collision Resolution Strategies
1. **Separate Chaining:** Each bucket $i$ holds a linked list (or balanced tree when chain length exceeds a threshold, as in Java `HashMap`) of all entries hashing to $i$.
2. **Open Addressing:** All entries live directly in the table array. On collision, probe a sequence of slots:
   - **Linear Probing:** $(h(k) + i) \bmod m$ — great cache locality, suffers from **primary clustering** (long contiguous runs of occupied slots).
   - **Quadratic Probing:** $(h(k) + c_1 i + c_2 i^2) \bmod m$ — avoids primary clustering, suffers from **secondary clustering** (keys with the same initial hash follow the same probe path).
   - **Double Hashing:** $(h_1(k) + i \cdot h_2(k)) \bmod m$ — eliminates both clusterings; $h_2(k)$ must be non-zero and coprime to $m$.

### Load Factor & Rehashing
The **load factor** is $\alpha = \frac{n}{m}$ (number of stored entries $n$ divided by bucket count $m$).
- When $\alpha$ exceeds a threshold (e.g., $0.75$ for chaining, $0.5$–$0.7$ for open addressing), the table allocates a larger array (typically $2\times$ or next prime) and **rehashes** all existing keys.
- Rehashing costs $O(n)$ occasionally, yielding $O(1)$ **amortized** insertion under uniform hashing.

### Monotonic Stack & Monotonic Queue
- **Monotonic Stack:** Maintains elements in strictly increasing or decreasing order by popping violating elements before pushing. Solves "Next Greater Element" and "Largest Rectangle in Histogram" in $O(n)$ because each element is pushed and popped at most once.
- **Monotonic Deque:** Maintains a decreasing/increasing deque of candidates within a sliding window, solving "Sliding Window Maximum" in $O(n)$.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **LIFO / FIFO** | Last-In First-Out (Stack) / First-In First-Out (Queue). |
| **Circular Buffer (Ring Buffer)** | Fixed-size array with `head` and `tail` indices wrapping via modulo arithmetic for $O(1)$ queue operations without shifting. |
| **Hash Function** | Deterministic function mapping keys of arbitrary size to fixed-width integers. |
| **Uniform Hashing Assumption** | Idealized model where each key is equally likely to hash to any of the $m$ buckets independently. |
| **Collision** | Two distinct keys $k_1 \ne k_2$ producing the same bucket index $h(k_1) \bmod m = h(k_2) \bmod m$. |
| **Load Factor ($\alpha$)** | Ratio $n/m$ of stored elements to table capacity; governs collision probability. |
| **Tombstone (Open Addressing)** | Marker left in a deleted slot so probe chains for later keys are not prematurely broken. |
| **Hash Flooding (DoS)** | Adversarial crafting of keys that all collide into one bucket, degrading $O(1)$ to $O(n)$ per operation. |

## 6. Worked Example / Numerical

### Example A: Open Addressing (Linear Probing)
Table size $m = 7$, $h(k) = k \bmod 7$. Insert keys `10, 17, 24, 3`:
1. `10 mod 7 = 3` $\to$ place at index `3`.
2. `17 mod 7 = 3` $\to$ collision at `3`, probe `4` $\to$ place at `4`.
3. `24 mod 7 = 3` $\to$ collision at `3`, `4`, probe `5` $\to$ place at `5`.
4. `3 mod 7 = 3` $\to$ collision at `3, 4, 5`, probe `6` $\to$ place at `6`.

Notice how all four keys formed a contiguous cluster `[3, 4, 5, 6]`: any future key hashing to `3, 4, 5,` or `6` must probe past `6`.

### Example B: Expected Probes in Separate Chaining
With $n = 750$ keys and $m = 1000$ buckets, load factor $\alpha = 0.75$. Under uniform hashing:
- Expected unsuccessful lookup probes: $\Theta(1 + \alpha) = 1.75$.
- Expected successful lookup probes: $\Theta(1 + \alpha/2) \approx 1.375$.

## 7. Advantages, Disadvantages & Trade-Offs
- **Stacks & Queues:** Simple, cache-friendly (when backed by arrays/ring buffers), $O(1)$ operations; no random access or fast search.
- **Separate Chaining vs. Open Addressing:**
  - *Chaining* tolerates $\alpha > 1$, handles deletions cleanly without tombstones, and degrades gracefully, but pays pointer/allocation overhead and cache misses.
  - *Open Addressing* packs everything into one contiguous array for superior CPU cache performance, but requires $\alpha < 1$ (usually $\le 0.7$), needs tombstones on delete, and is sensitive to clustering.

## 8. Comparison Table
| Structure | Access / Lookup | Insert | Delete | Ordering Guarantee |
| :--- | :---: | :---: | :---: | :--- |
| **Stack (array/list)** | $O(1)$ (top only) | $O(1)$ amortized | $O(1)$ | LIFO |
| **Queue (ring buffer)** | $O(1)$ (front only) | $O(1)$ amortized | $O(1)$ | FIFO |
| **Hash Table (Chaining)** | $O(1)$ exp / $O(n)$ worst | $O(1)$ exp | $O(1)$ exp | Unordered (unless linked) |
| **Hash Table (Open Addr.)** | $O(1)$ exp / $O(n)$ worst | $O(1)$ exp | $O(1)$ exp (tombstone) | Unordered |
| **Balanced BST (for contrast)** | $O(\log n)$ worst | $O(\log n)$ worst | $O(\log n)$ worst | Sorted |

## 9. Real-World Usage
- **Stacks:** CPU call stack (return addresses, local variables), expression parsing, undo history, DFS traversal.
- **Queues:** OS job/message queues, network packet buffers, BFS traversal, producer-consumer pipelines.
- **Hash Tables:** Database hash indexes and hash joins, compiler symbol tables, caching/memoization, deduplication, Python `dict`/`set`, Java `HashMap`/`HashSet`.
- For language-specific implementations (`ArrayDeque`, `HashMap`, `collections.deque`, `dict`), see [Java Notes](../../01-languages/java/README.md) and [Python Notes](../../01-languages/python/02-data-structures/README.md).

## 10. Common Misconceptions
1. **"Hash tables are always $O(1)$."** $O(1)$ is *expected* (average) time under a good hash function and bounded load factor; worst-case (all keys collide) is $O(n)$ (or $O(\log n)$ if buckets treeify).
2. **"A queue implemented with a dynamic array's `pop(0)` is $O(1)$."** False—removing index `0` shifts $n-1$ elements in $O(n)$. You need a **circular buffer** or **linked list** for $O(1)$ dequeue.
3. **"In Open Addressing, you can simply set a deleted slot to `empty`."** False—doing so breaks the probe chain for keys inserted *after* a collision at that slot, causing false-negative lookups. You must place a **tombstone**.

## 11. Quick Revision
- **Stack = LIFO**, **Queue = FIFO**, **Deque = both ends $O(1)$** (use ring buffer or doubly linked list).
- **Monotonic Stack/Queue** solves next-greater and sliding-window-extremum problems in $O(n)$.
- **Hash Table:** $h(k) \bmod m$ gives $O(1)$ expected lookup, $O(n)$ worst-case.
- **Chaining** handles high $\alpha$ and easy deletes; **Open Addressing** has better cache locality but needs $\alpha < 0.7$ and tombstones.
- **Rehashing** triggers when $\alpha$ exceeds threshold, keeping amortized insert $O(1)$.
- **1-Minute Spoken Interview Answer:** "Stacks enforce LIFO and queues enforce FIFO, giving $O(1)$ operations at their endpoints when backed by a circular buffer or linked list; monotonic variants also solve range-extremum problems in $O(n)$. Hash tables map keys to array buckets via a hash function for $O(1)$ expected lookup, insert, and delete. Collisions are resolved either by separate chaining—which handles high load factors and simple deletions at the cost of pointer chasing—or open addressing, which improves cache locality by probing within the array but requires tombstones on deletion and a lower load factor. When the load factor exceeds a threshold, rehashing doubles capacity to keep operations $O(1)$ amortized."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why should a queue be implemented with a circular buffer or linked list instead of a plain dynamic array?</summary>

- **Concise Answer (2–5 sentences):** In a plain dynamic array, enqueuing at the tail is $O(1)$ amortized, but dequeuing from index `0` requires shifting all remaining elements left, which costs $O(n)$. A circular buffer uses `head` and `tail` indices that wrap around with modulo arithmetic, making both enqueue and dequeue $O(1)$.
- **Go Deeper:** Circular buffers also outperform linked lists in practice because they avoid per-node heap allocations and keep elements contiguous in cache.
- **Likely Follow-Up:** How do you distinguish a full circular buffer from an empty one? Either track an explicit `size` counter or leave one slot empty (`(tail + 1) % cap == head`).
- **Common Trap:** Assuming Python's `list.pop(0)` is $O(1)$—it is $O(n)$; `collections.deque` should be used instead.
</details>

<details>
<summary>2. [Basic] What makes a good hash function for a hash table?</summary>

- **Concise Answer (2–5 sentences):** A good hash function is deterministic (the same key always yields the same hash), fast to compute ($O(1)$ or $O(\text{key length})$), and distributes keys uniformly across all buckets to minimize collisions even for patterned inputs.
- **Go Deeper:** Hash tables need *non-cryptographic* speed (e.g., MurmurHash, SipHash, wyhash) rather than cryptographic collision resistance—except when defending against hash-flooding DoS attacks, where keyed hashes like SipHash are used.
- **Likely Follow-Up:** What contract must `equals()` and `hashCode()` satisfy? Equal objects must produce equal hash codes (the converse is not required).
- **Common Trap:** Confusing hash-table hash functions with cryptographic hashes like SHA-256, which are needlessly slow for in-memory maps.
</details>

<details>
<summary>3. [Basic] How can you implement a Queue using two Stacks, and what is the amortized complexity?</summary>

- **Concise Answer (2–5 sentences):** Maintain an `in` stack for `enqueue` and an `out` stack for `dequeue`. Push new elements onto `in` in $O(1)$. On `dequeue`, if `out` is empty, pop all elements from `in` and push them onto `out` (reversing their order), then pop from `out`. Each element is moved at most once from `in` to `out`, giving $O(1)$ amortized time per operation.
- **Go Deeper:** By the accounting method, charge 3 credits per `enqueue`: 1 to push onto `in`, 1 saved to pop from `in`, and 1 saved to push onto `out`.
- **Likely Follow-Up:** What is the worst-case time of a single `dequeue`? $O(n)$ when `out` is empty and `in` holds $n$ elements.
- **Common Trap:** Moving elements back from `out` to `in` after every `dequeue`, which degrades complexity to $O(n)$ per operation.
</details>

<details>
<summary>4. [Intermediate] Compare Separate Chaining and Open Addressing.</summary>

- **Concise Answer (2–5 sentences):** Separate chaining stores colliding keys in per-bucket lists or trees, tolerating load factors $> 1$ and supporting straightforward deletion. Open addressing stores all entries directly in the table array and probes for empty slots, yielding better cache locality and lower memory overhead for small values, but requiring load factors $\le 0.7$ and tombstones for deletion.
- **Go Deeper:** Modern high-performance hash maps (like SwissTable / `absl::flat_hash_map`) use open addressing with SIMD metadata bytes to probe 16 slots in parallel.
- **Likely Follow-Up:** Why do tombstones hurt open addressing over time? Too many tombstones keep probe chains long even when `size` is small; periodic rehashing clears them.
- **Common Trap:** Saying open addressing can store more items than its array capacity ($m$). It cannot—$\alpha$ is strictly $\le 1$.
</details>

<details>
<summary>5. [Intermediate] What is Hash Flooding (HashDoS), and how do modern runtimes mitigate it?</summary>

- **Concise Answer (2–5 sentences):** Hash Flooding is a denial-of-service attack where an adversary sends inputs (like HTTP query parameters) crafted to collide into the same bucket, degrading $O(1)$ lookups to $O(n)$ and exhausting CPU. Mitigations include randomized per-process hash seeds (e.g., SipHash in Python/Rust) and treeifying long buckets into balanced BSTs (e.g., Java 8+ `HashMap` switches chains of length $\ge 8$ to Red-Black trees).
- **Go Deeper:** Treeification guarantees $O(\log n)$ worst-case lookup even under total collision, provided keys are comparable; randomized seeds prevent attackers from predicting collisions offline.
- **Likely Follow-Up:** Why doesn't Java `HashMap` use Red-Black trees for all buckets from the start? Tree nodes take roughly $2\times$ the memory of linked-list nodes, which is wasteful when most buckets have 0–2 entries.
- **Common Trap:** Thinking increasing the table size fixes HashDoS—if the hash function is deterministic and unseeded, colliding keys still collide after resizing.
</details>

<details>
<summary>6. [Intermediate] How does a Monotonic Stack achieve $O(n)$ time despite having a nested `while` loop?</summary>

- **Concise Answer (2–5 sentences):** Although there is a `while` loop inside the `for` loop, each element is pushed onto the stack exactly once and popped at most once across the entire execution. Therefore, total stack operations are bounded by $2n$, giving $O(n)$ amortized (and $O(n)$ total) time.
- **Go Deeper:** This is a classic **aggregate amortized** argument: you cannot charge the inner `while` loop $O(n)$ per outer iteration because popped elements never return to the stack.
- **Likely Follow-Up:** Give a problem where a monotonic stack is used. Next Greater Element, Daily Temperatures, Stock Span, or Largest Rectangle in Histogram.
- **Common Trap:** Misreading the nested `for` + `while` structure as $O(n^2)$.
</details>

<details>
<summary>7. [Advanced] Why do Hash Tables use $O(1)$ expected time while Balanced BSTs guarantee $O(\log n)$ worst-case time—when would you choose a BST over a Hash Table?</summary>

- **Concise Answer (2–5 sentences):** Choose a Balanced BST when you need sorted iteration, range queries (`[low, high]`), predecessor/successor lookups, or strict worst-case $O(\log n)$ latency without rehashing spikes. Hash tables only support exact-match equality and can suffer $O(n)$ resize pauses or adversarial collisions.
- **Go Deeper:** Databases use B+ Trees (disk-friendly balanced trees) for range scans and `ORDER BY`, while using hash tables for equi-joins and point lookups.
- **Likely Follow-Up:** How does Consistent Hashing differ from standard `hash(k) % m`? Consistent hashing maps both nodes and keys onto a ring so adding/removing a server only remaps $O(K/N)$ keys instead of nearly all keys.
- **Common Trap:** Trying to answer range queries with a hash table—it requires scanning all keys or buckets.
</details>

<details>
<summary>8. [Advanced] What is Robin Hood Hashing, and what problem does it solve?</summary>

- **Concise Answer (2–5 sentences):** Robin Hood Hashing is an open-addressing variant that tracks each key's probe distance from its ideal bucket (DIB: Distance from Initial Bucket). During insertion, if the incoming key has traveled farther than the resident key in a slot, it swaps places with the resident key—"stealing from the rich, giving to the poor."
- **Go Deeper:** This drastically reduces the *variance* of probe lengths, bounding worst-case search times tightly and allowing safe early termination during lookups as soon as the resident key's DIB is smaller than the search key's current probe distance.
- **Likely Follow-Up:** Does Robin Hood hashing change the *average* probe length? No, the average remains the same, but the tail/maximum probe length shrinks dramatically.
- **Common Trap:** Thinking Robin Hood hashing eliminates the need to bound the load factor $\alpha < 1$.
</details>

## 13. Practice Problems with Solutions
1. **A hash table of size $100$ holds $80$ items under linear probing ($\alpha = 0.8$). What happens to average lookup time if $\alpha$ approaches $0.99$?**
   - *Solution:* Under linear probing, expected unsuccessful search probes scale roughly as $\frac{1}{2}\left(1 + \frac{1}{(1-\alpha)^2}\right)$. At $\alpha = 0.99$, $(1-\alpha)^2 = 10^{-4}$, exploding to $\sim 5{,}000$ probes! This is why open-addressed tables rehash around $\alpha = 0.5$–$0.7$.
2. **Design a Stack supporting `push`, `pop`, `top`, and `getMin` in $O(1)$ time.**
   - *Solution:* Maintain a parallel auxiliary stack storing the running minimum (or push `(val, currentMin)` pairs) so `getMin` always reads the top in $O(1)$.
3. **Why does double hashing require $h_2(k)$ to be coprime to table size $m$?**
   - *Solution:* If $\gcd(h_2(k), m) = d > 1$, the probe sequence only visits $m/d$ slots instead of all $m$ slots, potentially failing to find an empty slot even when the table is not full. Making $m$ prime (and $1 \le h_2(k) < m$) guarantees $\gcd = 1$.

## 14. Further Reading
- [MIT 6.006: Hashing & Open Addressing](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- [CLRS — Introduction to Algorithms, Ch. 10 & 11 (Elementary Data Structures & Hash Tables)](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/)
- [Abseil Swiss Tables Design Notes](https://abseil.io/about/design/swisstables)

---
**Navigation:** [Previous: Arrays, Strings & Linked Lists](./01-arrays-strings-linked-lists.md) | [Module Index](./README.md) | [Next: Trees & Heaps](./03-trees-and-heaps.md)
