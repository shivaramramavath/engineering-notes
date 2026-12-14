# DSA Concepts Interview Question Bank

> **Target Count:** 70 graded questions + 30 rapid-fire one-liners | **Editorial Importance:** Core

## 1. How to Structure Your Answer
1. **Direct Answer First:** State the definition, complexity, or outcome in 1–2 sentences.
2. **Mechanism:** Explain how it works internally or give a concrete example.
3. **Trade-Offs ("It Depends"):** Name the deciding factors, edge cases, and when an alternative wins.

---

## 2. Rapid-Fire One-Liners
| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 1 | Big-O vs. Big-Theta? | Big-O is an asymptotic upper bound ($\le$); Big-Theta is a tight bound ($\le$ and $\ge$). |
| 2 | Amortized vs. average-case? | Amortized is a deterministic worst-case average over any sequence; average-case assumes probability. |
| 3 | Auxiliary space of recursion? | $O(\text{maximum call-stack depth})$, even if no arrays are allocated. |
| 4 | Why does `array[i]` take $O(1)$? | Contiguous memory enables direct `base + i * size` address arithmetic. |
| 5 | Why are linked lists slower in practice? | Scattered heap nodes cause pointer-chasing CPU cache misses. |
| 6 | Singly vs. Doubly Linked List? | Doubly uses an extra `prev` pointer per node to allow $O(1)$ deletion given only the node reference. |
| 7 | Why are strings immutable in Java/Python? | Thread-safety, safe hash caching for map keys, and string interning. |
| 8 | Why use a circular buffer for a queue? | Modulo-wrapping `head`/`tail` avoids $O(n)$ array shifting on dequeue. |
| 9 | Monotonic stack time complexity? | $O(n)$ total because each element is pushed and popped at most once. |
| 10 | Hash table load factor $\alpha$? | Ratio $n/m$ of stored entries to buckets; triggers rehashing when exceeded. |
| 11 | Why do open-addressed tables need tombstones? | Setting a deleted slot to `empty` breaks probe chains for later colliding keys. |
| 12 | AVL vs. Red-Black tree? | AVL is stricter ($h \le 1.44\log n$, faster reads); Red-Black uses $\le 2$ rotations on insert (faster writes). |
| 13 | Why B+ Trees for databases? | High fan-out matches 4–16 KB disk pages (height 3–4) and linked leaves speed up range scans. |
| 14 | Complexity of Floyd's bottom-up `heapify`? | $O(n)$, because most nodes are near the bottom and sift down at most 0–2 levels. |
| 15 | Trie lookup time complexity? | $O(L)$ where $L$ is key length, independent of the number of stored strings $n$. |
| 16 | Adjacency List vs. Matrix space? | List is $O(V + E)$ (sparse graphs); Matrix is $O(V^2)$ (dense graphs, $O(1)$ edge check). |
| 17 | Why mark BFS nodes visited on enqueue? | Prevents the same node from being pushed multiple times by different neighbors. |
| 18 | When does Dijkstra fail? | When any edge has a negative weight, invalidating the greedy finalized-distance invariant. |
| 19 | Bellman-Ford negative cycle detection? | A $|V|$-th relaxation pass that still shortens any distance proves a reachable negative cycle. |
| 20 | Which graphs have a Topological Sort? | Only Directed Acyclic Graphs (DAGs). |
| 21 | Union-Find amortized complexity? | $O(\alpha(n))$ (inverse Ackermann, $\le 4$) with path compression + union by rank. |
| 22 | Comparison sort lower bound? | $\Omega(n \log n)$ via decision tree height $\log_2(n!)$. |
| 23 | Stable vs. unstable sort? | Stable preserves the relative order of equal-key elements; unstable may reorder them. |
| 24 | Quick Sort vs. Merge Sort space? | Quick Sort uses $O(\log n)$ avg stack; Merge Sort uses $O(n)$ auxiliary buffer on arrays. |
| 25 | Why `lo + (hi - lo) / 2` in Binary Search? | Prevents signed integer overflow when `lo + hi > INT_MAX`. |
| 26 | Quickselect expected time? | $O(n)$, because it recurses into only one side of the partition. |
| 27 | Two requirements for DP? | Optimal substructure and overlapping subproblems (forming a DAG). |
| 28 | Memoization vs. Tabulation? | Top-down recursive caching vs. bottom-up iterative table filling. |
| 29 | Greedy vs. DP? | Greedy commits to a local optimum without backtracking; DP evaluates all subproblem choices. |
| 30 | Backtracking vs. Branch & Bound? | Backtracking prunes invalid constraints via DFS; Branch & Bound prunes suboptimal bounds. |

---

## 3. Questions by Topic & Difficulty

### Complexity Analysis
<details>
<summary>1. [Basic] What is the difference between Big-O, Big-Omega, and Big-Theta?</summary>

- **Concise Answer:** Big-O ($O$) is an asymptotic upper bound, Big-Omega ($\Omega$) is an asymptotic lower bound, and Big-Theta ($\Theta$) is a tight bound holding when both $O$ and $\Omega$ apply.
- **Go Deeper:** Think of $O$ as $\le$, $\Omega$ as $\ge$, and $\Theta$ as $=$ on growth rates as $n \to \infty$.
- **Likely Follow-Up:** Is Binary Search $O(n)$? Technically yes (since $\log n \le n$), though $\Theta(\log n)$ is the tight bound.
- **Common Trap:** Confusing Big-O with "worst-case"—you can state Big-O for best, average, or worst case.
</details>

<details>
<summary>2. [Basic] What is the difference between Time Complexity and Wall-Clock Execution Time?</summary>

- **Concise Answer:** Time complexity counts elementary operations as a function of input size $n$, independent of hardware. Wall-clock time measures actual milliseconds on a specific CPU, compiler, and memory hierarchy, including constant factors and cache effects.
- **Go Deeper:** For small $n$, an $O(n^2)$ algorithm with tight L1 cache locality can beat an $O(n \log n)$ algorithm with heap allocations.
- **Likely Follow-Up:** At $10^8$ ops/sec, what is the largest $n$ feasible for $O(n^2)$ in 1 second? Roughly $n \approx 10^4$.
- **Common Trap:** Ignoring constant factors completely during performance tuning.
</details>

<details>
<summary>3. [Basic] Does an in-place recursive function use $O(1)$ auxiliary space?</summary>

- **Concise Answer:** No. Every active recursive call pushes a frame onto the call stack, so auxiliary space is $O(\text{max recursion depth})$ unless tail-call optimization (TCO) eliminates the frames.
- **Go Deeper:** Quick Sort is called "in-place" because it doesn't allocate an $O(n)$ array, yet it still uses $O(\log n)$ average and $O(n)$ worst-case stack space.
- **Likely Follow-Up:** How do you bound Quick Sort's stack to $O(\log n)$ even in the worst case? Recurse on the smaller partition first and tail-iterate on the larger one.
- **Common Trap:** Claiming Quick Sort uses $O(1)$ total auxiliary space.
</details>

<details>
<summary>4. [Intermediate] Explain the three cases of the Master Theorem.</summary>

- **Concise Answer:** For $T(n) = aT(n/b) + f(n)$, compare $f(n)$ with leaf work $n^{\log_b a}$. Case 1 (leaves dominate): $T(n) = \Theta(n^{\log_b a})$; Case 2 (balanced across levels): $T(n) = \Theta(n^{\log_b a} \log^{k+1} n)$; Case 3 (root dominates, with regularity): $T(n) = \Theta(f(n))$.
- **Go Deeper:** Case 2 handles $f(n) = \Theta(n^{\log_b a} \log^k n)$ for $k \ge 0$, adding one extra $\log n$ factor from summing $\log n$ tree levels.
- **Likely Follow-Up:** Solve $T(n) = 2T(n/2) + n$. $n^{\log_2 2} = n$, matching $f(n)$ ($k=0$) $\implies \Theta(n \log n)$.
- **Common Trap:** Applying Master Theorem to subtractive recurrences like $T(n) = T(n-1) + n$.
</details>

<details>
<summary>5. [Intermediate] When does the Master Theorem NOT apply?</summary>

- **Concise Answer:** It fails when subproblems have unequal sizes (e.g., $T(n/3) + T(2n/3)$), when $a$ or $b$ is non-constant, when the recurrence is subtractive ($T(n-1)$), or when $f(n)$ falls in a non-polynomial gap between cases (like $n / \log n$).
- **Go Deeper:** In those cases, use a Recursion Tree, Substitution (induction), or the Akra-Bazzi theorem.
- **Likely Follow-Up:** What is $T(n) = T(n/3) + T(2n/3) + n$? $\Theta(n \log n)$, because every level does $\le n$ work and the longest path has depth $\log_{3/2} n$.
- **Common Trap:** Forgetting the regularity condition $a f(n/b) \le k f(n)$ in Case 3.
</details>

<details>
<summary>6. [Intermediate] Compare Aggregate, Accounting, and Potential methods of Amortized Analysis.</summary>

- **Concise Answer:** Aggregate computes total cost $T(n)$ for $n$ operations and divides by $n$. Accounting assigns artificial credits to cheap operations to prepay for expensive ones. Potential defines a non-negative state energy function $\Phi(D_i)$ where $\hat{c}_i = c_i + \Phi(D_i) - \Phi(D_{i-1})$.
- **Go Deeper:** All three yield the same deterministic worst-case average bound over *any* valid operation sequence without probabilistic assumptions.
- **Likely Follow-Up:** Why must $\Phi(D_i) \ge \Phi(D_0)$ always hold? So the sum of amortized costs upper-bounds the sum of actual costs.
- **Common Trap:** Confusing amortized $O(1)$ with randomized expected $O(1)$.
</details>

<details>
<summary>7. [Intermediate] Why does shrinking a dynamic array at 50% capacity cause $O(n)$ thrashing?</summary>

- **Concise Answer:** If you double at 100% and halve at 50%, alternating `push` and `pop` right at the capacity boundary triggers an $O(n)$ resize on *every single operation*. Shrinking only when load drops to 25% keeps a $O(n)$ distance between resize thresholds, preserving $O(1)$ amortized cost.
- **Go Deeper:** At 25% load, halving capacity leaves the array 50% full, requiring at least $n/4$ operations before another resize can occur.
- **Likely Follow-Up:** Why do some libraries use $1.5\times$ growth instead of $2\times$? $1.5 < \phi \approx 1.618$ allows previously freed chunks to be coalesced and reused by the allocator.
- **Common Trap:** Thinking shrinking at 50% is fine because "halving is geometric."
</details>

<details>
<summary>8. [Advanced] What is the time complexity of `for (i = 1; i <= n; i++) for (j = i; j <= n; j += i)`?</summary>

- **Concise Answer:** The inner loop runs $\lfloor n/i \rfloor$ times, so total iterations equal $\sum_{i=1}^n n/i = n H_n = \Theta(n \log n)$, where $H_n$ is the $n$-th harmonic number.
- **Go Deeper:** If `i` only iterates over prime numbers (Sieve of Eratosthenes), the sum of $1/p$ up to $n$ is $\Theta(\log \log n)$, yielding $\Theta(n \log \log n)$.
- **Likely Follow-Up:** Why is $H_n = \Theta(\ln n)$? By bounding the discrete sum between $\int_1^{n+1} \frac{dx}{x}$ and $1 + \int_1^n \frac{dx}{x}$.
- **Common Trap:** Guessing $\Theta(n^2)$ simply because there are two nested loops.
</details>

<details>
<summary>9. [Advanced] Why is $O(\log n!)$ equal to $\Theta(n \log n)$?</summary>

- **Concise Answer:** Upper bound: $n! \le n^n \implies \log(n!) \le n \log n$. Lower bound: the top $n/2$ factors of $n!$ are each $\ge n/2$, so $n! \ge (n/2)^{n/2} \implies \log(n!) \ge \frac{n}{2} \log(n/2) = \Omega(n \log n)$.
- **Go Deeper:** Stirling's approximation gives the sharper $\ln(n!) = n \ln n - n + O(\ln n)$.
- **Likely Follow-Up:** Where is this identity used? Proving the $\Omega(n \log n)$ lower bound for comparison-based sorting.
- **Common Trap:** Claiming $\log(n!) = \Theta(\log n)$.
</details>

<details>
<summary>10. [Advanced] What is the difference between Polynomial ($O(n^k)$) and Pseudo-Polynomial ($O(n \cdot W)$) time?</summary>

- **Concise Answer:** Polynomial time is polynomial in the *bit-length* of the input ($\log W$ bits to represent integer $W$). Pseudo-polynomial time is polynomial in the *numeric value* $W$, which is exponential ($2^{\log W}$) in the number of input bits.
- **Go Deeper:** 0/1 Knapsack DP takes $O(n \cdot W)$—fast when $W$ is small, but exponential if $W = 2^{60}$.
- **Likely Follow-Up:** Give another pseudo-polynomial algorithm. Trial division primality testing ($O(\sqrt{N})$) is exponential in the bit-length $\log N$.
- **Common Trap:** Thinking 0/1 Knapsack is in P because its DP is $O(n \cdot W)$.
</details>

---

### Arrays, Strings & Linked Lists
<details>
<summary>11. [Basic] Why does array indexing take $O(1)$ while linked list indexing takes $O(n)$?</summary>

- **Concise Answer:** Arrays are contiguous in memory, so element $i$ is at `base + i * sizeof(T)` in one calculation. Linked lists scatter nodes on the heap, forcing sequential traversal of $i$ `next` pointers.
- **Go Deeper:** Arrays also benefit from hardware cache-line prefetching, whereas linked list traversal stalls on dependent memory loads.
- **Likely Follow-Up:** How is a 2D matrix laid out in memory? Row-major (C/Python) or column-major (Fortran/NumPy option) contiguous 1D buffer, or array-of-pointers (Java jagged arrays).
- **Common Trap:** Ignoring cache-line effects when comparing arrays and lists.
</details>

<details>
<summary>12. [Basic] When is a Linked List genuinely better than a Dynamic Array?</summary>

- **Concise Answer:** When you already hold a direct pointer/reference to the insertion/deletion node (e.g., LRU cache eviction queue), when $O(1)$ worst-case head/tail splicing without resize pauses is required, or when elements cannot be moved in memory.
- **Go Deeper:** If you first have to *search* for the position in $O(n)$, a dynamic array usually wins in practice due to cache locality.
- **Likely Follow-Up:** How do you merge two sorted linked lists? In $O(n + m)$ time and $O(1)$ auxiliary space using a dummy sentinel node.
- **Common Trap:** Saying linked lists are always faster for mid-list insertions.
</details>

<details>
<summary>13. [Basic] What is a Sentinel (Dummy) Node in Linked Lists?</summary>

- **Concise Answer:** A placeholder node placed before `head` (and optionally after `tail`) so that empty-list and head-modification cases use the exact same pointer-rewiring code as middle nodes.
- **Go Deeper:** Eliminates `if (head == null)` branching bugs in merge, partition, and delete-matching-nodes algorithms.
- **Likely Follow-Up:** What is the space cost? Strictly $O(1)$—one extra node.
- **Common Trap:** Returning `dummy` instead of `dummy.next` at the end.
</details>

<details>
<summary>14. [Intermediate] How do you delete a middle node from a Singly Linked List given ONLY a reference to that node?</summary>

- **Concise Answer:** Copy the data from `node.next` into `node`, then set `node.next = node.next.next`, effectively deleting the successor node in $O(1)$ time.
- **Go Deeper:** This trick fails if `node` is the **tail** (no `node.next` exists) or if external pointers still reference the skipped `node.next` object.
- **Likely Follow-Up:** Why does this not work cleanly in C++ if callers hold pointers to objects? It mutates/moves the object's identity rather than unlinking the node.
- **Common Trap:** Claiming it works for the tail node too.
</details>

<details>
<summary>15. [Intermediate] Explain Floyd's Cycle Detection and how to find the cycle's entry node.</summary>

- **Concise Answer:** Advance `slow` by 1 and `fast` by 2; if they meet, a cycle exists in $O(n)$ time and $O(1)$ space. To find the entry node, reset one pointer to `head` and advance both by 1—their meeting point is the cycle start.
- **Go Deeper:** If distance from `head` to entry is $F$, entry to meeting is $a$, and cycle length is $C$, then $2(F+a) = F+a+kC \implies F = kC - a$, so both reach the entry simultaneously.
- **Likely Follow-Up:** How do you find the length of the cycle? Keep one pointer fixed at the meeting point and step the other until it returns.
- **Common Trap:** Thinking `fast` can skip over `slow` without meeting; relative speed is $1$ node/step.
</details>

<details>
<summary>16. [Intermediate] Why is string concatenation in a loop $O(n^2)$ in Java/Python, and how do you fix it?</summary>

- **Concise Answer:** Because strings are immutable, `s += ch` allocates a new string of length $1, 2, \dots, n$ and copies all prior characters, totaling $\Theta(n^2)$ work. Use a mutable buffer (`StringBuilder` or `list` + `"".join()`) for $O(n)$ amortized time.
- **Go Deeper:** CPython sometimes optimizes isolated `s += ...` when refcount is 1, but relying on this is fragile and non-portable.
- **Likely Follow-Up:** Why are strings immutable in the first place? Thread-safety, hash-code caching, and interning.
- **Common Trap:** Assuming `+=` mutates the string in-place.
</details>

<details>
<summary>17. [Intermediate] When does the Sliding Window pattern fail?</summary>

- **Concise Answer:** Sliding Window requires monotonicity (expanding `R` or shrinking `L` moves the window metric in a predictable direction). When negative numbers are present in sum-bounded subarray problems, shrinking `L` can increase or decrease the sum, breaking the $O(n)$ invariant.
- **Go Deeper:** For "subarray sum equals $K$" with negatives, use **Prefix Sums + Hash Map** in $O(n)$ time and $O(n)$ space.
- **Likely Follow-Up:** Does Sliding Window work for "longest substring with at most $K$ distinct characters"? Yes, distinct count is monotonic as the window grows/shrinks.
- **Common Trap:** Applying Sliding Window to arrays with negative numbers for target-sum problems.
</details>

<details>
<summary>18. [Intermediate] Compare Prefix Sums vs. Fenwick Tree (Binary Indexed Tree) for range sums.</summary>

- **Concise Answer:** Static Prefix Sums preprocess in $O(n)$ and answer range sums in $O(1)$, but point updates cost $O(n)$ to rebuild. A Fenwick Tree supports both point updates and prefix/range sums in $O(\log n)$ time and $O(n)$ space.
- **Go Deeper:** If the array is immutable, Prefix Sums win ($O(1)$ query); if updates and queries interleave, use a Fenwick Tree or Segment Tree.
- **Likely Follow-Up:** When do you need a Segment Tree over a Fenwick Tree? For non-invertible range queries like `min`/`max` or range-assignment lazy updates.
- **Common Trap:** Using Prefix Sums when frequent updates are required.
</details>

<details>
<summary>19. [Advanced] What is an XOR Linked List and what are its practical drawbacks?</summary>

- **Concise Answer:** An XOR Linked List stores `prev XOR next` in a single pointer field per node, enabling bidirectional traversal using the current and previous addresses. In practice, it breaks garbage collectors, confuses debuggers/profilers, and prevents starting traversal from an arbitrary middle node.
- **Go Deeper:** In garbage-collected languages (Java, Python, Go), hiding pointers via XOR prevents the GC from tracing live nodes, causing premature collection.
- **Likely Follow-Up:** What is a better low-overhead list in systems code? An intrusive doubly linked list (`struct list_head`).
- **Common Trap:** Thinking you can traverse an XOR list from a single middle node pointer without knowing its neighbor.
</details>

<details>
<summary>20. [Advanced] How do Gap Buffers and Ropes solve text-editor buffer performance?</summary>

- **Concise Answer:** A Gap Buffer keeps an unused gap inside an array at the cursor position so local typing/deleting is $O(1)$ without shifting the rest of the file. A Rope is a balanced binary tree of string chunks supporting $O(\log n)$ insert, delete, and substring split/concat anywhere in huge documents.
- **Go Deeper:** Piece Tables (used in VS Code's Piece Tree) keep an immutable original buffer plus an append-only add buffer, making undo/redo cheap.
- **Likely Follow-Up:** What is a Gap Buffer's worst-case? Moving the cursor across the entire file shifts $O(n)$ bytes to relocate the gap.
- **Common Trap:** Suggesting a per-character linked list, which wastes $8\times$–$16\times$ memory on pointers.
</details>

---

### Stacks, Queues & Hashing
<details>
<summary>21. [Basic] How do you implement a Stack using two Queues?</summary>

- **Concise Answer:** Either make `push` $O(n)$ (enqueue to `q2`, move all of `q1` to `q2`, swap names) so `pop` is $O(1)$, or make `push` $O(1)$ and `pop` $O(n)$ by rotating $n-1$ elements.
- **Go Deeper:** Unlike "Queue using two Stacks" (which is $O(1)$ amortized), "Stack using two Queues" cannot achieve $O(1)$ amortized for both because FIFO cannot reverse order without moving elements on each cycle.
- **Likely Follow-Up:** Can you do it with *one* queue? Yes, on `push`, enqueue `x` then dequeue and re-enqueue the previous `size - 1` elements.
- **Common Trap:** Claiming Stack-with-Queues has $O(1)$ amortized `push` and `pop`.
</details>

<details>
<summary>22. [Basic] Why is `collections.deque` or `ArrayDeque` preferred over a linked list for stacks/queues?</summary>

- **Concise Answer:** `ArrayDeque` (a resizable circular buffer) and `deque` (a doubly linked list of fixed-size blocks) avoid per-element heap allocations and keep elements contiguous in CPU cache, making them much faster in practice.
- **Go Deeper:** Java's legacy `Stack` class is also synchronized (locking every method) and extends `Vector`, so `ArrayDeque` is the modern recommendation.
- **Likely Follow-Up:** What is the space overhead of a linked-list queue vs. a ring buffer? 1–2 pointers + allocator header per element vs. 0 per-element pointer overhead.
- **Common Trap:** Using `java.util.Stack` or `list.pop(0)` in Python.
</details>

<details>
<summary>23. [Basic] What is the `equals()` and `hashCode()` contract in hash-based collections?</summary>

- **Concise Answer:** If two objects are equal (`a.equals(b)` is true), they MUST return the exact same `hashCode()`. Unequal objects are allowed (though discouraged) to share a hash code (a collision).
- **Go Deeper:** If you override `equals` without overriding `hashCode`, two logically equal keys can land in different buckets, causing `map.get()` to return `null`.
- **Likely Follow-Up:** What happens if a key's fields used in `hashCode()` are mutated after insertion? The entry becomes stranded in the wrong bucket and cannot be found or deleted cleanly.
- **Common Trap:** Thinking equal `hashCode()` values imply `equals()` must be true.
</details>

<details>
<summary>24. [Intermediate] Compare Linear Probing, Quadratic Probing, and Double Hashing.</summary>

- **Concise Answer:** Linear probing (`+i`) has the best cache locality but suffers from primary clustering (long runs). Quadratic probing (`+c1*i + c2*i^2`) avoids primary clustering but has secondary clustering for identical initial hashes. Double hashing (`+i*h2(k)`) eliminates both clusterings at the cost of a second hash computation and poorer cache locality.
- **Go Deeper:** Modern SIMD hash tables (SwissTable) use short linear-probing groups with 1-byte metadata tags to combine cache locality with low collision overhead.
- **Likely Follow-Up:** Why must `h2(k)` never return `0`? Because `h1(k) + i * 0` would probe the same slot infinitely.
- **Common Trap:** Thinking quadratic probing always visits every slot in the table (it only guarantees visiting $\ge m/2$ slots when $m$ is prime and $\alpha \le 0.5$).
</details>

<details>
<summary>25. [Intermediate] How does a Monotonic Deque solve Sliding Window Maximum in $O(n)$?</summary>

- **Concise Answer:** Maintain a deque of indices whose values are strictly decreasing. Before pushing index `i`, pop smaller/equal elements from the back (they can never be the max while `i` is in the window), and pop from the front if the front index fell outside `[i - k + 1, i]`. The front is always the window maximum.
- **Go Deeper:** Every index enters and leaves the deque at most once, guaranteeing $O(n)$ total time and $O(k)$ space.
- **Likely Follow-Up:** What is the alternative without a monotonic deque? A Max-Heap with lazy deletion ($O(n \log n)$) or a two-pass block-prefix/suffix max ($O(n)$).
- **Common Trap:** Storing values instead of indices in the deque, making it impossible to tell when the front element has expired out of the window.
</details>

<details>
<summary>26. [Intermediate] Explain how an LRU Cache achieves $O(1)$ `get` and `put`.</summary>

- **Concise Answer:** Combine a **Hash Map** (`key -> node`) with a **Doubly Linked List** ordered from most-recently-used (head) to least-recently-used (tail). On `get` or `put`, look up the node in $O(1)$ and move it to the head in $O(1)$; on capacity overflow, evict the tail node in $O(1)$.
- **Go Deeper:** A singly linked list cannot unlink a middle node in $O(1)$ because it lacks the `prev` pointer, which is why a *doubly* linked list is mandatory.
- **Likely Follow-Up:** How would you design an **LFU Cache** (Least Frequently Used) in $O(1)$? Use a `key -> node` map plus a `freq -> DoublyLinkedList` map and a `minFreq` tracker.
- **Common Trap:** Forgetting to delete the evicted key from the Hash Map when removing the tail node.
</details>

<details>
<summary>27. [Intermediate] Why does Java's `HashMap` convert long buckets into Red-Black Trees?</summary>

- **Concise Answer:** To prevent HashDoS / worst-case $O(n)$ degradation when many keys collide into one bucket. When a bucket's chain reaches length 8 (and table size $\ge 64$), it converts to a Red-Black tree, bounding worst-case lookup to $O(\log n)$.
- **Go Deeper:** It reverts back to a linked list when bucket size shrinks to 6 (hysteresis prevents thrashing at the boundary).
- **Likely Follow-Up:** What if keys don't implement `Comparable`? Java falls back to tie-breaking by class name and `System.identityHashCode`.
- **Common Trap:** Thinking treeification makes lookup $O(1)$ under total collision—it makes it $O(\log n)$.
</details>

<details>
<summary>28. [Advanced] What is Consistent Hashing and why is it used in distributed caches?</summary>

- **Concise Answer:** Consistent Hashing maps both servers and keys onto a circular hash ring $[0, 2^{32}-1]$, assigning each key to the next clockwise server. When a server is added or removed, only $O(K/N)$ keys need to move instead of nearly all keys under `hash(k) % N`.
- **Go Deeper:** Adding **virtual nodes** (multiple ring positions per physical server) prevents uneven load distribution and hotspots when $N$ is small.
- **Likely Follow-Up:** What data structure implements the ring lookup? A Balanced BST (`TreeMap`) or sorted array with binary search in $O(\log(\text{vnodes}))$.
- **Common Trap:** Using `hash(k) % N` in a dynamic cluster, which causes a cache-miss storm on resize.
</details>

<details>
<summary>29. [Advanced] What is a Bloom Filter, and what are its error guarantees?</summary>

- **Concise Answer:** A Bloom Filter is a space-efficient probabilistic bit-array using $k$ independent hash functions to test set membership in $O(k) = O(1)$ time. It has **zero false negatives** (if a bit is 0, the item is definitely absent) but **possible false positives** (if all $k$ bits are 1, the item is *probably* present).
- **Go Deeper:** Standard Bloom Filters do not support deletion because clearing a bit could affect other keys; **Counting Bloom Filters** or **Cuckoo Filters** solve deletion.
- **Likely Follow-Up:** Where are Bloom Filters used? LSM-tree databases (RocksDB/Cassandra) to skip disk SSTable reads for missing keys, and web caches to filter one-hit wonders.
- **Common Trap:** Confusing false positives with false negatives.
</details>

<details>
<summary>30. [Advanced] How does Cuckoo Hashing guarantee $O(1)$ worst-case lookup?</summary>

- **Concise Answer:** Cuckoo Hashing uses two hash functions $h_1(k), h_2(k)$ (and two tables or buckets), guaranteeing a key lives at *either* $h_1(k)$ or $h_2(k)$, so lookup checks at most 2 slots in $O(1)$ worst-case time. On insertion collision, it evicts the resident key to its alternate slot, cascading until empty (or rehashing if a cycle forms).
- **Go Deeper:** Keeping load factor $\alpha < 0.5$ (or using 4-slot buckets) keeps insertion cycles rare and amortized $O(1)$.
- **Likely Follow-Up:** What is a Cuckoo Filter? A compact Bloom-filter alternative using cuckoo hashing of key fingerprints that supports deletion.
- **Common Trap:** Assuming Cuckoo Hashing has $O(1)$ *worst-case* insertion—only lookup and deletion are $O(1)$ worst-case; insertion is $O(1)$ amortized.
</details>

---

### Trees & Heaps
<details>
<summary>31. [Basic] What property defines a valid Binary Search Tree (BST)?</summary>

- **Concise Answer:** For every node, *all* keys in its entire left subtree must be strictly smaller than the node's key, and *all* keys in its entire right subtree must be larger (not just immediate children).
- **Go Deeper:** Equivalently, an inorder traversal of a valid BST produces a strictly increasing sequence.
- **Likely Follow-Up:** How do you validate a BST in $O(n)$? Pass `(min_bound, max_bound)` down recursively, narrowing bounds at each step.
- **Common Trap:** Only checking `node.left.val < node.val < node.right.val`, which misses violations deeper in subtrees.
</details>

<details>
<summary>32. [Basic] Compare Preorder, Inorder, Postorder, and Level-Order traversals.</summary>

- **Concise Answer:** Preorder (Root-Left-Right) is used to serialize/clone a tree; Inorder (Left-Root-Right) yields sorted keys on a BST; Postorder (Left-Right-Root) is used for bottom-up deletion and subtree size/height aggregation; Level-Order (BFS) visits level by level for shortest depth.
- **Go Deeper:** A unique binary tree can be reconstructed from Preorder + Inorder (or Postorder + Inorder), provided keys are distinct, but *not* from Preorder + Postorder alone.
- **Likely Follow-Up:** Why can't Preorder + Postorder uniquely reconstruct a general binary tree? A single child cannot be distinguished as left vs. right.
- **Common Trap:** Forgetting that DFS recursion consumes $O(h)$ stack space ($O(n)$ on skewed trees).
</details>

<details>
<summary>33. [Basic] How do you find the $K$-th largest element in an unsorted array or stream?</summary>

- **Concise Answer:** Maintain a **Min-Heap** of size $K$. For each element, push it (or compare with root) and pop if heap size exceeds $K$; after processing $N$ elements, the root is the $K$-th largest in $O(N \log K)$ time and $O(K)$ space.
- **Go Deeper:** For a static in-memory array (not a stream), **Quickselect** finds it in $O(N)$ expected time and $O(1)$ space.
- **Likely Follow-Up:** Why a Min-Heap for $K$-th *largest* instead of a Max-Heap? A Min-Heap of size $K$ keeps the $K$ largest seen so far and lets us evict the smallest of those $K$ in $O(\log K)$.
- **Common Trap:** Building a Max-Heap of size $N$ ($O(N + K \log N)$), which uses $O(N)$ space instead of $O(K)$ for streams.
</details>

<details>
<summary>34. [Intermediate] Why do self-balancing BSTs use rotations, and what is the invariant they preserve?</summary>

- **Concise Answer:** A tree rotation restructures a parent-child pair in $O(1)$ pointer updates to shift height from a taller subtree to a shorter one while strictly preserving the BST **inorder sequence**.
- **Go Deeper:** Left rotation on `x` with right child `y` promotes `y` to root and moves `y.left` to `x.right`, keeping `A < x < B < y < C` intact.
- **Likely Follow-Up:** How many rotations can an AVL insertion vs. deletion trigger? At most 1 (single or double) for insertion, but up to $O(\log n)$ for deletion.
- **Common Trap:** Thinking rotations change the sorted inorder sequence of keys.
</details>

<details>
<summary>35. [Intermediate] Compare B-Trees and B+ Trees.</summary>

- **Concise Answer:** Both are high-fan-out balanced disk trees, but a B-Tree stores data/record pointers in both internal and leaf nodes, whereas a B+ Tree stores data pointers *only* in leaf nodes and links all leaves in a doubly linked list.
- **Go Deeper:** Because B+ Tree internal nodes hold only routing keys, their branching factor is higher (shallower tree), and linked leaves make range queries (`BETWEEN`) sequential without backtracking up the tree.
- **Likely Follow-Up:** Which one do PostgreSQL and MySQL InnoDB use? B+ Trees.
- **Common Trap:** Claiming B-Tree search is always faster because a key might be found in an internal node—in practice B+ Tree's shallower height and uniform leaf access win.
</details>

<details>
<summary>36. [Intermediate] Why is a Binary Heap NOT ideal for merging two priority queues?</summary>

- **Concise Answer:** Merging two array-backed binary heaps of sizes $n$ and $m$ requires concatenating the arrays and running `heapify`, which takes $O(n + m)$ time. Pointer-based mergeable heaps like **Binomial Heaps** or **Leftist/Skew Heaps** merge in $O(\log n)$ (or $O(1)$ amortized for Fibonacci Heaps).
- **Go Deeper:** Despite better theoretical merge bounds, Binary Heaps (or 4-ary heaps) still dominate in practice due to cache locality.
- **Likely Follow-Up:** Why do 4-ary ($d$-ary) heaps sometimes beat Binary Heaps in Dijkstra? A $d$-ary heap has shallower depth ($\log_d n$), speeding up `decreaseKey`/`siftUp` at the cost of $d$ comparisons per `siftDown`.
- **Common Trap:** Assuming merging two binary heaps is $O(\log n)$.
</details>

<details>
<summary>37. [Intermediate] What are the space trade-offs of a Trie, and how are they mitigated?</summary>

- **Concise Answer:** A naive Trie allocates an alphabet-sized array (e.g., 26 or 256 pointers) at every node, wasting massive memory when sparse. Mitigations include storing children in a hash map/sorted array, or using a **Radix Tree (Compressed Trie)** to collapse single-child chains.
- **Go Deeper:** Ternary Search Trees (TSTs) store 3 pointers per node (`left`, `eq`, `right`), balancing binary-tree space efficiency with prefix search.
- **Likely Follow-Up:** What is the complexity of searching a word of length $L$ in a Trie? $O(L)$ worst-case (with array children), independent of dictionary size $n$.
- **Common Trap:** Forgetting the `isEndOfWord` boolean flag on Trie nodes (which causes `"app"` to falsely match when only `"apple"` was inserted).
</details>

<details>
<summary>38. [Intermediate] How do you find the Lowest Common Ancestor (LCA) of two nodes in a Binary Tree vs. a BST?</summary>

- **Concise Answer:** In a general Binary Tree, use postorder DFS in $O(n)$: a node is the LCA if both `p` and `q` are found in different subtrees (or the node itself equals `p`/`q` and the other is in a subtree). In a BST, use key comparisons to walk down in $O(h)$ time and $O(1)$ iterative space until `p` and `q` split to opposite sides.
- **Go Deeper:** For multiple LCA queries on a static tree, **Binary Lifting** preprocesses $2^k$-th ancestors in $O(n \log n)$ and answers each LCA query in $O(\log n)$.
- **Likely Follow-Up:** What if parent pointers are given? Treat it like finding the intersection of two linked lists (or use a visited set up to root) in $O(h)$ time and $O(1)$ space.
- **Common Trap:** Using the $O(n)$ general-tree DFS on a BST without exploiting the BST ordering property.
</details>

<details>
<summary>39. [Advanced] Explain Morris Traversal and how it achieves $O(1)$ auxiliary space.</summary>

- **Concise Answer:** Morris Traversal performs inorder/preorder traversal in $O(n)$ time and $O(1)$ auxiliary space without recursion or a stack by temporarily threading each node's **inorder predecessor's** `right` pointer back to the current node. Once visited a second time, it restores the `right` pointer to `null`.
- **Go Deeper:** Each edge is traversed at most 3 times (once to find predecessor, once to visit, once to clean up), keeping time strictly $O(n)$.
- **Likely Follow-Up:** When is Morris Traversal unsafe? In concurrent/multi-threaded readers or on read-only memory, because it temporarily mutates tree pointers.
- **Common Trap:** Forgetting to restore the temporary `right` pointer, leaving a cycle in the tree.
</details>

<details>
<summary>40. [Advanced] Compare Segment Trees and Fenwick Trees (BIT).</summary>

- **Concise Answer:** Fenwick Trees use a single $O(n)$ array with bit-tricks (`i & -i`) for $O(\log n)$ point updates and prefix queries of **invertible** operations (sum, XOR). Segment Trees use $\sim 4n$ memory, handle **non-invertible** range queries (`min`, `max`, `gcd`), and support **lazy propagation** for $O(\log n)$ range updates.
- **Go Deeper:** A Fenwick Tree has smaller constants and simpler code when you only need point-update + range-sum.
- **Likely Follow-Up:** Why does a Segment Tree allocate $4n$ space? When $n$ is not a power of 2, the complete binary tree's last level can extend up to $2 \cdot 2^{\lceil \log_2 n \rceil} < 4n$.
- **Common Trap:** Trying to answer range-minimum queries (RMQ) with a standard Fenwick Tree.
</details>

---

### Graphs & Traversals
<details>
<summary>41. [Basic] Compare BFS and DFS in terms of data structures, space, and use cases.</summary>

- **Concise Answer:** BFS uses a Queue, explores level-by-level, uses $O(\text{max width})$ space, and finds unweighted shortest paths. DFS uses Recursion/Stack, explores branch-by-branch, uses $O(\text{max depth})$ space, and excels at cycle detection, topological sort, and connected components.
- **Go Deeper:** In a grid or tree, BFS space can reach $O(V)$ at the widest frontier, while DFS only holds the current path.
- **Likely Follow-Up:** Which traversal is better for finding a node known to be close to the root in an infinite/huge graph? BFS (or Iterative Deepening DFS for $O(d)$ space).
- **Common Trap:** Using DFS to find the shortest path in an unweighted graph.
</details>

<details>
<summary>42. [Basic] How do you check if a graph is Bipartite?</summary>

- **Concise Answer:** Run BFS or DFS attempting to 2-color vertices (e.g., Red/Blue) so every edge connects opposite colors. If you ever encounter an edge between two same-colored vertices, an odd-length cycle exists and the graph is not bipartite.
- **Go Deeper:** A graph is bipartite if and only if it contains **no odd-length cycles**. Remember to loop over all vertices in case the graph is disconnected.
- **Likely Follow-Up:** Where do bipartite graphs appear? Matching problems (jobs to applicants, stable marriage, network flow).
- **Common Trap:** Only running BFS from vertex `0` and missing an odd cycle in a disconnected component.
</details>

<details>
<summary>43. [Basic] What is the difference between a Tree and a Connected Acyclic Graph?</summary>

- **Concise Answer:** They are identical for undirected graphs: an undirected graph is a tree if and only if it is connected and acyclic (equivalently, connected with exactly $|V| - 1$ edges).
- **Go Deeper:** Any two of the three properties—(1) connected, (2) acyclic, (3) $|E| = |V| - 1$—automatically imply the third.
- **Likely Follow-Up:** Is a DAG a tree? Not necessarily—a DAG can have multiple parents per node (e.g., a diamond) as long as edges are directed without directed cycles.
- **Common Trap:** Checking only $|E| = |V| - 1$ without checking connectivity (a disconnected graph with a cycle in one component and an isolated node can have $|E| = |V| - 1$).
</details>

<details>
<summary>44. [Intermediate] Why is Dijkstra's complexity $O((V + E) \log V)$ with a Binary Heap?</summary>

- **Concise Answer:** Each vertex is extracted from the Min-Heap once ($O(V \log V)$), and each edge triggers at most one relaxation push/decrease-key ($O(E \log V)$), totaling $O((V + E) \log V)$.
- **Go Deeper:** If you push duplicate `(dist, v)` pairs instead of `decreaseKey` (standard in Python/Java), the heap can grow to $O(E)$ entries, still giving $O(E \log E) = O(E \log V)$ because $\log(V^2) = 2 \log V$. Skip stale entries when `d > dist[u]`.
- **Likely Follow-Up:** What does a Fibonacci Heap improve this to? $O(E + V \log V)$, though it is rarely faster in practice due to pointer overhead.
- **Common Trap:** Forgetting to skip stale popped entries when using lazy-deletion in Dijkstra's priority queue.
</details>

<details>
<summary>45. [Intermediate] How do you find shortest paths in a DAG with negative edge weights in $O(V + E)$?</summary>

- **Concise Answer:** Compute a **Topological Sort** of the DAG, then iterate through vertices in topological order relaxing all outgoing edges once. Because every predecessor of $v$ is finalized before $v$ is processed, no heap or repeated passes are needed.
- **Go Deeper:** This also works for **Longest Path in a DAG** (e.g., critical path in project scheduling) by negating weights or taking `max` during relaxation—a problem that is NP-hard on general graphs with cycles!
- **Likely Follow-Up:** Why does Longest Path become easy on a DAG? Acyclicity guarantees there are no positive cycles to loop infinitely and provides a valid topological order.
- **Common Trap:** Using Bellman-Ford ($O(VE)$) when the graph is known to be a DAG.
</details>

<details>
<summary>46. [Intermediate] Compare Dijkstra, Bellman-Ford, and Floyd-Warshall.</summary>

- **Concise Answer:** Dijkstra is single-source shortest path for non-negative weights in $O((V+E)\log V)$. Bellman-Ford is single-source supporting negative weights and negative-cycle detection in $O(VE)$. Floyd-Warshall is **all-pairs** shortest path in $O(V^3)$ time and $O(V^2)$ space, also handling negative weights (no negative cycles).
- **Go Deeper:** For all-pairs on *sparse* graphs with negative weights, **Johnson's Algorithm** runs Bellman-Ford once to reweight edges non-negatively, then runs Dijkstra from every vertex in $O(V^2 \log V + VE)$.
- **Likely Follow-Up:** How does Floyd-Warshall detect a negative cycle? Check if any diagonal entry `dist[i][i] < 0` after completion.
- **Common Trap:** Running Dijkstra $V$ times when negative edges exist.
</details>

<details>
<summary>47. [Intermediate] How does Union-Find detect cycles in an undirected graph, and why doesn't it work for directed graphs?</summary>

- **Concise Answer:** For each undirected edge $(u, v)$, if `find(u) == find(v)`, $u$ and $v$ are already connected by another path, so adding $(u, v)$ creates a cycle; otherwise `union(u, v)`. It fails on directed graphs because reachability is asymmetric (e.g., $A \to B$ and $A \to C, C \to B$ share an undirected cycle without a directed cycle).
- **Go Deeper:** For directed cycle detection, use 3-color DFS or Kahn's Topological Sort.
- **Likely Follow-Up:** What is the time complexity of checking $E$ edges with Union-Find? $O(E \cdot \alpha(V))$.
- **Common Trap:** Applying Union-Find to detect cycles in a directed graph.
</details>

<details>
<summary>48. [Intermediate] What is A* Search, and what makes a heuristic "admissible"?</summary>

- **Concise Answer:** A* is an informed best-first search that prioritizes nodes by $f(n) = g(n) + h(n)$, where $g(n)$ is the exact cost from start and $h(n)$ is a heuristic estimate to the goal. A heuristic is **admissible** if it never overestimates the true remaining distance ($h(n) \le h^*(n)$), guaranteeing A* finds the optimal shortest path.
- **Go Deeper:** If $h(n) = 0$ everywhere, A* reduces to Dijkstra's algorithm. For grid pathfinding, Manhattan distance (4-directional) or Euclidean distance (free movement) are admissible.
- **Likely Follow-Up:** What is a *consistent* (monotone) heuristic? $h(u) \le w(u, v) + h(v)$ for every edge, ensuring no node ever needs to be re-expanded.
- **Common Trap:** Using an inadmissible heuristic (overestimating) and still expecting guaranteed shortest paths.
</details>

<details>
<summary>49. [Advanced] Explain Tarjan's / Kosaraju's Strongly Connected Components (SCC) intuition.</summary>

- **Concise Answer:** A Strongly Connected Component is a maximal subgraph where every vertex can reach every other vertex. Kosaraju runs DFS to record finish order, transposes (reverses) all edges, and runs DFS on the reversed graph in decreasing finish order—each DFS tree is one SCC in $O(V + E)$.
- **Go Deeper:** Contracting each SCC into a single super-node turns *any* directed graph into a **condensation DAG**, enabling topological DP over cyclic graphs.
- **Likely Follow-Up:** How does Tarjan's algorithm improve on Kosaraju's? Tarjan finds all SCCs in a **single** DFS pass using discovery times (`disc`) and `low-link` values without building a transposed graph.
- **Common Trap:** Confusing undirected connected components with directed SCCs.
</details>

<details>
<summary>50. [Advanced] What are Articulation Points (Cut Vertices) and Bridges in a graph?</summary>

- **Concise Answer:** A Bridge is an edge whose removal increases the number of connected components; an Articulation Point is a vertex whose removal (along with its edges) disconnects a component. Tarjan's DFS finds them in $O(V + E)$ by comparing a child's `low[v]` (earliest reachable ancestor via back-edges) against `disc[u]`.
- **Go Deeper:** Edge $(u, v)$ is a bridge iff `low[v] > disc[u]` (no back-edge from $v$'s subtree reaches $u$ or above); $u$ is an articulation point if `low[v] >= disc[u]` (or $u$ is root with $\ge 2$ DFS children).
- **Likely Follow-Up:** Where is this used? Identifying single points of failure in network/road topologies.
- **Common Trap:** Using the bridge condition `low[v] > disc[u]` for articulation points (which needs `>=` for non-roots and child count $\ge 2$ for the root).
</details>

---

### Sorting & Searching
<details>
<summary>51. [Basic] Compare Merge Sort, Quick Sort, and Heap Sort.</summary>

- **Concise Answer:** Merge Sort is stable and $O(n \log n)$ worst-case, using $O(n)$ extra space. Quick Sort is fastest on average in-place ($O(\log n)$ stack) due to cache locality, but is unstable and $O(n^2)$ worst-case. Heap Sort is $O(n \log n)$ worst-case and $O(1)$ space, but unstable with poor cache locality.
- **Go Deeper:** Standard libraries combine them: C++ `std::sort` uses Introsort (Quick + Heap + Insertion); Python/Java use Timsort (Merge + Insertion).
- **Likely Follow-Up:** Which sort is best for nearly-sorted data? Insertion Sort ($O(n)$) or Timsort ($O(n)$).
- **Common Trap:** Claiming Quick Sort is $O(n \log n)$ worst-case without Introsort fallback.
</details>

<details>
<summary>52. [Basic] When does Insertion Sort beat Quick Sort or Merge Sort?</summary>

- **Concise Answer:** For very small arrays ($n \le 16$–$32$) due to tiny constant factors and zero recursion overhead, and for nearly-sorted arrays where each element is at most $k$ positions from its sorted spot ($O(n \cdot k)$ time).
- **Go Deeper:** Insertion Sort is also **online**—it can sort elements as they arrive one by one.
- **Likely Follow-Up:** How many swaps does Insertion Sort perform? Exactly equal to the number of **inversions** in the input.
- **Common Trap:** Dismissing Insertion Sort as useless because its worst-case is $O(n^2)$.
</details>

<details>
<summary>53. [Basic] What is the difference between Lomuto and Hoare partitioning in Quick Sort?</summary>

- **Concise Answer:** Lomuto uses one pointer scanning left-to-right and performs more swaps, degrading to $O(n^2)$ even when all elements are equal. Hoare uses two pointers moving inward from both ends, performing ~$3\times$ fewer swaps and splitting equal-element arrays evenly.
- **Go Deeper:** For inputs with many duplicates, **3-way partitioning (Dutch National Flag)** groups `< pivot`, `== pivot`, and `> pivot` so duplicates are never recursed on again.
- **Likely Follow-Up:** What happens to basic Lomuto Quick Sort on an array of all identical values `[5, 5, 5, 5]`? It degrades to $O(n^2)$!
- **Common Trap:** Assuming all Quick Sort implementations handle duplicate-heavy inputs efficiently without Hoare or 3-way partitioning.
</details>

<details>
<summary>54. [Intermediate] Why must Counting Sort inside Radix Sort be stable?</summary>

- **Concise Answer:** Radix Sort sorts digit-by-digit from least significant (LSD) to most significant (MSD). When sorting by a higher digit, any tie must preserve the ordering established by all lower digits—which only happens if the per-digit subroutine is **stable**.
- **Go Deeper:** If you use an unstable sort per digit, higher-digit ties scramble the lower-digit order and produce an incorrect result.
- **Likely Follow-Up:** What is the time complexity of Radix Sort? $O(d(n + b))$ where $d$ is number of digits and $b$ is base/radix.
- **Common Trap:** Trying to use Quick Sort or Heap Sort as the per-digit subroutine in LSD Radix Sort.
</details>

<details>
<summary>55. [Intermediate] How do you sort a 100 GB file on a machine with 4 GB of RAM?</summary>

- **Concise Answer:** Use **External K-Way Merge Sort**: read 4 GB chunks into RAM, sort each chunk with Quick/Timsort, and write sorted runs back to disk. Then open all $K = 25$ runs simultaneously and merge them into the output file using a Min-Heap of size $K$.
- **Go Deeper:** Using buffered sequential reads/writes for each run minimizes disk seeks, keeping I/O throughput high.
- **Likely Follow-Up:** What if $K$ is too large to hold one buffer per run in RAM? Do a multi-pass $K$-way merge (e.g., merge 10 runs at a time in $\lceil \log_{10} K \rceil$ passes).
- **Common Trap:** Suggesting Quick Sort on disk, which triggers catastrophic random disk seeks.
</details>

<details>
<summary>56. [Intermediate] How does Binary Search work on a Rotated Sorted Array, and what happens with duplicates?</summary>

- **Concise Answer:** With distinct elements, at least one half (`[lo..mid]` or `[mid..hi]`) is always sorted, letting you check if `target` falls in the sorted half and discard the other in $O(\log n)$. With **duplicates**, `nums[lo] == nums[mid] == nums[hi]` makes it impossible to tell which half is sorted, forcing `lo++; hi--` and degrading worst-case to $O(n)$.
- **Go Deeper:** Finding the rotation pivot (minimum element) follows the exact same `nums[mid] > nums[hi]` comparison.
- **Likely Follow-Up:** Can any comparison algorithm beat $O(n)$ worst-case on a rotated array with arbitrary duplicates? No—e.g., `[1,1,1,2,1,1,1]` hides `2` at an arbitrary index, requiring $\Omega(n)$ inspection.
- **Common Trap:** Claiming rotated-array binary search is $O(\log n)$ worst-case even when duplicates are allowed.
</details>

<details>
<summary>57. [Intermediate] How do you count Inversions in an array in $O(n \log n)$ time?</summary>

- **Concise Answer:** Modify **Merge Sort**: during the merge step, whenever an element `right[j]` is smaller than `left[i]`, it forms an inversion with `left[i]` and all remaining elements in `left` (`mid - i + 1` inversions). Sum these counts across all merges in $O(n \log n)$.
- **Go Deeper:** Alternatively, coordinate-compress values and sweep with a Fenwick Tree in $O(n \log n)$.
- **Likely Follow-Up:** What is the maximum number of inversions in an array of size $n$? $\frac{n(n-1)}{2}$ (a strictly reverse-sorted array).
- **Common Trap:** Counting `1` inversion instead of `left.length - i` when `right[j] < left[i]`.
</details>

<details>
<summary>58. [Advanced] What is Bucket Sort's complexity, and when does it degrade?</summary>

- **Concise Answer:** Bucket Sort distributes $n$ elements into $n$ uniform buckets, sorts each bucket (e.g., Insertion Sort), and concatenates them. Under a **uniform distribution**, expected bucket size is $O(1)$, giving $O(n)$ expected time; if data is skewed into one bucket, it degrades to $O(n^2)$ (or $O(n \log n)$ if buckets use Merge Sort).
- **Go Deeper:** Bucket Sort is ideal for floating-point numbers uniformly distributed in $[0, 1)$, where Counting Sort cannot index directly.
- **Likely Follow-Up:** How is Bucket Sort related to Radix Sort? Radix Sort is essentially multi-pass stable Bucket Sort over digits.
- **Common Trap:** Assuming Bucket Sort is $O(n)$ for arbitrary skewed distributions.
</details>

<details>
<summary>59. [Advanced] What is Ternary Search, and when is it used instead of Binary Search?</summary>

- **Concise Answer:** Ternary Search finds the extremum (maximum or minimum) of a strictly **unimodal** function over $[L, R]$ by evaluating two interior points `m1` and `m2` and discarding one-third of the interval per step in $O(\log_{3/2} n)$.
- **Go Deeper:** On discrete arrays, Binary Search on the derivative (`f(mid) < f(mid+1)`) is usually faster because it makes 1 comparison per step ($\log_2 n$) vs. 2 comparisons per step ($2 \log_3 n$).
- **Likely Follow-Up:** Does Ternary Search work if the function has flat plateaus? No—if `f(m1) == f(m2)` on a flat region, you cannot safely discard either outer third.
- **Common Trap:** Using Ternary Search to search for a target value in a sorted array (Binary Search is strictly faster).
</details>

<details>
<summary>60. [Advanced] How does Introsort combine three sorting algorithms?</summary>

- **Concise Answer:** Introsort starts with Quick Sort, switches to **Heap Sort** if recursion depth exceeds $2\lfloor \log_2 n \rfloor$ (guaranteeing $O(n \log n)$ worst-case), and uses **Insertion Sort** for small subarrays ($n \le 16$).
- **Go Deeper:** This gives Quick Sort's cache-friendly speed on normal inputs while neutralizing adversarial $O(n^2)$ inputs.
- **Likely Follow-Up:** Is Introsort stable? No, because both Quick Sort and Heap Sort are unstable.
- **Common Trap:** Thinking `std::sort` in C++ is pure Quick Sort.
</details>

---

### Recursion, DP, Greedy & Backtracking
<details>
<summary>61. [Basic] How do you recognize whether a problem needs DP vs. Greedy vs. Backtracking?</summary>

- **Concise Answer:** If it asks for *all* valid configurations/permutations, use **Backtracking**. If it asks for an optimal value or count and a local choice can be proven safe (exchange argument), use **Greedy**. Otherwise, if subproblems overlap with optimal substructure, use **DP**.
- **Go Deeper:** Look at constraints too: $N \le 20$ hints at Backtracking or Bitmask DP; $N \le 10^3$ hints at $O(N^2)$ DP; $N \ge 10^5$ hints at Greedy, $O(N)$ DP, or Binary Search.
- **Likely Follow-Up:** Can DP ever be used when a problem asks to *count* ways? Yes—counting paths or combinations with overlapping subproblems is a classic DP use case.
- **Common Trap:** Trying to force Greedy onto a DP problem because it's easier to code.
</details>

<details>
<summary>62. [Basic] What is Tail Recursion, and why doesn't Python/Java optimize it?</summary>

- **Concise Answer:** Tail recursion occurs when the recursive call is the very last operation in the function (no pending work after it returns), allowing a compiler to reuse the current stack frame ($O(1)$ space). Java and Python intentionally omit Tail Call Optimization (TCO) to preserve full stack traces for debugging and security checks.
- **Go Deeper:** Functional languages (Scheme, Haskell, Scala `@tailrec`) guarantee TCO so tail recursion runs in constant stack space.
- **Likely Follow-Up:** Is `return n * fact(n - 1)` tail recursive? No, because multiplication happens *after* `fact(n - 1)` returns.
- **Common Trap:** Assuming `return f(n-1) + f(n-2)` is tail-recursive.
</details>

<details>
<summary>63. [Basic] Why does naive recursive Fibonacci take $O(2^n)$ (more precisely $\Theta(\phi^n)$)?</summary>

- **Concise Answer:** Each call branches into two smaller calls (`n-1` and `n-2`), creating a binary recursion tree of height $n$ that recomputes the same subproblems exponentially many times.
- **Go Deeper:** Adding memoization collapses the tree into a linear chain of $n+1$ states, reducing time to $O(n)$.
- **Likely Follow-Up:** Can Fibonacci be computed even faster than $O(n)$? Yes, $O(\log n)$ using **Matrix Exponentiation** of $\begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}^n$.
- **Common Trap:** Thinking memoization still takes $O(n)$ space when $O(1)$ iterative variables suffice.
</details>

<details>
<summary>64. [Intermediate] Explain the difference between 0/1 Knapsack and Unbounded Knapsack transitions.</summary>

- **Concise Answer:** In 0/1 Knapsack, each item is used at most once, so `dp[i][w]` depends on `dp[i-1][w - w_i]` (and in 1D space, `w` loops **backward** from $W$ down to $w_i$). In Unbounded Knapsack, items can be reused infinitely, so `dp[w]` loops **forward** from $w_i$ up to $W$ to reuse the current item.
- **Go Deeper:** The exact same forward-vs-backward distinction applies to Coin Change (unbounded) vs. Subset Sum (0/1).
- **Likely Follow-Up:** In Coin Change "number of ways," what changes if you loop `coins` outer vs. `amount` outer? `coins` outer counts **combinations** (order doesn't matter); `amount` outer counts **permutations** (order matters).
- **Common Trap:** Looping `w` forward in 0/1 Knapsack with a 1D array.
</details>

<details>
<summary>65. [Intermediate] Why does Interval Scheduling (max non-overlapping intervals) sort by earliest finish time?</summary>

- **Concise Answer:** Picking the interval that finishes earliest leaves the maximum possible remaining time for all subsequent intervals, which can be proven optimal via an exchange argument.
- **Go Deeper:** Counterexamples break sorting by earliest start time (a long interval starting at `0` blocks many short ones) and shortest duration (a short interval straddling the boundary of two valid ones).
- **Likely Follow-Up:** What if intervals have **weights/profits** and you want maximum total weight? Greedy fails; sort by end time and use **Weighted Interval Scheduling DP** with binary search ($O(n \log n)$).
- **Common Trap:** Sorting by start time or duration for unweighted max-interval selection.
</details>

<details>
<summary>66. [Intermediate] How do you avoid duplicate combinations in Backtracking when the input has duplicate elements?</summary>

- **Concise Answer:** First **sort** the input array so identical elements are adjacent. Then, at each recursion level (inside the `for` loop), skip `i > start` whenever `nums[i] == nums[i - 1]` so the same value is never chosen twice at the same tree depth.
- **Go Deeper:** Notice the condition `i > start` (not `i > 0`): you *are* allowed to pick a duplicate at a deeper recursion level (`[1, 1]`), just not as a sibling branch at the same level.
- **Likely Follow-Up:** How does deduplication differ for *Permutations* with duplicates? Use a `used[]` boolean array and skip when `nums[i] == nums[i-1] && !used[i-1]`.
- **Common Trap:** Using `i > 0` instead of `i > start`, which wrongly forbids `[1, 1]`.
</details>

<details>
<summary>67. [Intermediate] What is Kadane's Algorithm, and how does it relate to DP?</summary>

- **Concise Answer:** Kadane's Algorithm finds the maximum-sum contiguous subarray in $O(n)$ time and $O(1)$ space by tracking `curr_max = max(nums[i], curr_max + nums[i])` and updating `global_max`. It is a space-optimized 1D DP where `dp[i]` is the max subarray ending at index `i`.
- **Go Deeper:** At each index, the optimal subarray ending at `i` either extends the previous subarray or starts fresh at `nums[i]`.
- **Likely Follow-Up:** What if all numbers in the array are negative? Initializing `curr_max = global_max = nums[0]` (instead of `0`) correctly returns the largest negative number.
- **Common Trap:** Initializing `global_max = 0`, which fails when all elements are negative.
</details>

<details>
<summary>68. [Advanced] What is Interval DP (e.g., Matrix Chain Multiplication), and what is its typical complexity?</summary>

- **Concise Answer:** Interval DP defines `dp[i][j]` as the optimal answer for subarray `[i..j]`, computing shorter intervals (`len = 2..n`) before longer ones and trying every split point `k` between `i` and `j`. With $O(n^2)$ states and $O(n)$ split choices per state, it typically runs in $O(n^3)$ time and $O(n^2)$ space.
- **Go Deeper:** Classic examples include Matrix Chain Multiplication, Burst Balloons, and Minimum Cost to Cut a Stick.
- **Likely Follow-Up:** Why must you iterate by interval `length` (or `i` descending, `j` ascending) instead of standard row-major order? Because `dp[i][j]` depends on `dp[k+1][j]` (larger row index) and `dp[i][k]` (smaller column index).
- **Common Trap:** Filling `dp[i][j]` in top-to-bottom row-major order before `dp[k+1][j]` is computed.
</details>

<details>
<summary>69. [Advanced] Explain Tree DP (e.g., House Robber III or Tree Diameter) conceptually.</summary>

- **Concise Answer:** Tree DP computes optimal values bottom-up via postorder DFS, returning a small state tuple from each child to its parent (e.g., `(include_node, exclude_node)`). Because a tree has no cycles, postorder guarantees all child subtrees are finalized before the parent combines them in $O(n)$ total time.
- **Go Deeper:** For Tree Diameter, each node returns its max downward height to its parent while updating a global `max_diameter = max(max_diameter, left_h + right_h)`.
- **Likely Follow-Up:** How do you solve "all-roots" tree queries (e.g., sum of distances from *every* node) in $O(n)$? Use **Rerooting DP**: one bottom-up DFS for root `0`, then one top-down DFS adjusting answers as the root shifts to each child.
- **Common Trap:** Running an $O(n)$ DFS from every node, turning $O(n)$ into $O(n^2)$.
</details>

<details>
<summary>70. [Advanced] How does Bitmask DP solve Traveling Salesperson (TSP) in $O(n^2 \cdot 2^n)$ instead of $O(n!)$?</summary>

- **Concise Answer:** TSP's future cost depends only on the *set* of already-visited cities (a bitmask of $n$ bits) and the *current* city, not the order those cities were visited. By memoizing `dp[mask][last]`, there are only $2^n \cdot n$ states, each transitioning over $n$ next cities in $O(n^2 \cdot 2^n)$ total time.
- **Go Deeper:** For $n = 20$, $20! \approx 2.4 \times 10^{18}$ (impossible), whereas $20^2 \cdot 2^{20} \approx 4 \times 10^8$ (feasible in seconds).
- **Likely Follow-Up:** What is the space complexity? $O(n \cdot 2^n)$ for the DP table.
- **Common Trap:** Attempting Bitmask DP when $n > 25$, where $2^n$ exceeds memory and time budgets.
</details>

---
**Navigation:** [Interview Bank Index](./README.md) | [Module Index](../README.md)
