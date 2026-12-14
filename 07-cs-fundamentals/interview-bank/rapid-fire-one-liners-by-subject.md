# Rapid-Fire One-Liners by Subject

> **Summary:** 121 crisp one-line technical Q&As (11 per subject across all 11 core CS subjects) for fast pre-interview recall.

## Table of Contents
- [1. Database Management Systems (DBMS)](#1-database-management-systems-dbms)
- [2. Operating Systems (OS)](#2-operating-systems-os)
- [3. Computer Networks (CN)](#3-computer-networks-cn)
- [4. Cyber Security](#4-cyber-security)
- [5. Object-Oriented Programming (OOP)](#5-object-oriented-programming-oop)
- [6. Machine Learning Core (ML)](#6-machine-learning-core-ml)
- [7. Computer Organization & Architecture (COA)](#7-computer-organization--architecture-coa)
- [8. Software Engineering (SE)](#8-software-engineering-se)
- [9. Theory of Computation & Compilers (TOC)](#9-theory-of-computation--compilers-toc)
- [10. Data Structures & Algorithms Concepts (DSA)](#10-data-structures--algorithms-concepts-dsa)
- [11. System Design Fundamentals](#11-system-design-fundamentals)

---

## 1. Database Management Systems (DBMS)

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 1 | What is the difference between a primary key and a unique key? | A primary key uniquely identifies each row, disallows `NULL`, and allows only one per table, whereas a unique key can allow `NULL`s and appear multiple times. |
| 2 | What does 3NF eliminate? | Third Normal Form eliminates transitive dependencies of non-key attributes on candidate keys. |
| 3 | What is the difference between `WHERE` and `HAVING`? | `WHERE` filters individual rows before grouping, whereas `HAVING` filters grouped rows after `GROUP BY`. |
| 4 | What is a covering index? | An index that contains every column required by a query so the engine answers it without reading the base table heap. |
| 5 | What is MVCC? | Multi-Version Concurrency Control keeps multiple row versions so readers see a consistent snapshot without blocking writers. |
| 6 | What is a phantom read? | A phenomenon where re-executing a range query within the same transaction returns newly inserted or deleted rows committed by another transaction. |
| 7 | Why do databases prefer B+ trees over hash indexes for general queries? | B+ trees keep keys sorted in linked leaf nodes, supporting both equality lookups and efficient range scans. |
| 8 | What is write-ahead logging (WAL)? | A durability protocol requiring log records to be flushed to stable storage before the corresponding dirty data pages are written to disk. |
| 9 | What is the difference between `DELETE`, `TRUNCATE`, and `DROP`? | `DELETE` removes rows with per-row logging and rollback, `TRUNCATE` deallocates all table pages rapidly, and `DROP` removes the table definition and data. |
| 10 | What is a clustered index? | An index that determines the physical storage order of the table's rows, meaning a table can have at most one. |
| 11 | What does `EXPLAIN ANALYZE` show that `EXPLAIN` does not? | `EXPLAIN` shows only the planner's estimated plan and costs, while `EXPLAIN ANALYZE` executes the query and reports actual row counts and timings. |

---

## 2. Operating Systems (OS)

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 12 | What is the core difference between a process and a thread? | A process has its own isolated virtual address space, whereas threads within a process share memory and file descriptors while keeping separate stacks and registers. |
| 13 | What is a context switch? | Saving the CPU state (registers, program counter, stack pointer) of the running thread/process and loading the state of the next one. |
| 14 | What is the difference between a mutex and a binary semaphore? | A mutex has thread ownership (only the locking thread can unlock it), whereas a semaphore is a signaling mechanism any thread can signal. |
| 15 | What are the four Coffman conditions for deadlock? | Mutual exclusion, hold and wait, no preemption, and circular wait. |
| 16 | What is a page fault? | A hardware exception raised when a process accesses a virtual page not currently mapped to a physical frame in RAM. |
| 17 | What is the purpose of the TLB? | The Translation Lookaside Buffer caches recent virtual-to-physical page translations to avoid walking multi-level page tables on every memory access. |
| 18 | What is thrashing? | A state where the OS spends more time swapping pages between RAM and disk than executing useful instructions because the working set exceeds physical memory. |
| 19 | What is a zombie process? | A terminated process whose exit status has not yet been reaped by its parent via `wait()` or `waitpid()`. |
| 20 | What is priority inversion? | A scheduling hazard where a high-priority task is blocked waiting for a resource held by a low-priority task that is preempted by a medium-priority task. |
| 21 | What is copy-on-write (CoW) in `fork()`? | Parent and child initially share physical pages marked read-only, and a private copy is allocated only when either process writes to a page. |
| 22 | What is the difference between internal and external fragmentation? | Internal fragmentation is wasted space inside an allocated block, while external fragmentation is unusable free memory scattered in small non-contiguous gaps. |

---

## 3. Computer Networks (CN)

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 23 | What is the difference between TCP and UDP? | TCP is connection-oriented with reliable, ordered, congestion-controlled byte streams, while UDP is connectionless and sends best-effort datagrams with minimal overhead. |
| 24 | What happens during the TCP three-way handshake? | The client sends `SYN`, the server replies `SYN-ACK`, and the client sends `ACK` to synchronize sequence numbers and establish the connection. |
| 25 | Why does TCP have a `TIME_WAIT` state? | To ensure delayed duplicate packets from the old connection expire in the network and that the final `ACK` can be retransmitted if lost. |
| 26 | What is the difference between flow control and congestion control in TCP? | Flow control prevents a fast sender from overflowing the receiver's buffer (`rwnd`), while congestion control prevents overloading the network (`cwnd`). |
| 27 | What does ARP do? | Address Resolution Protocol maps a known IPv4 address on a local subnet to its corresponding MAC (layer-2) address. |
| 28 | What is the difference between a hub, a switch, and a router? | A hub broadcasts at Layer 1, a switch forwards frames by MAC address at Layer 2, and a router forwards packets across networks by IP address at Layer 3. |
| 29 | What is DNS caching and TTL? | DNS resolvers store queried records locally for the record's Time-To-Live (TTL) in seconds to reduce latency and authoritative server load. |
| 30 | How does HTTPS achieve both confidentiality and integrity? | TLS uses asymmetric cryptography during the handshake to authenticate and agree on keys, then encrypts and authenticates bulk data with symmetric AEAD ciphers. |
| 31 | What is Head-of-Line (HoL) blocking in HTTP/1.1 vs HTTP/2? | HTTP/2 eliminates application-layer HoL blocking by multiplexing streams over one TCP connection, though TCP-level packet loss still stalls all streams on that socket. |
| 32 | What is NAT? | Network Address Translation rewrites private source IP/port tuples to a public IP/port at a gateway so multiple hosts can share one public IPv4 address. |
| 33 | What is CIDR notation (e.g., `/24`)? | Classless Inter-Domain Routing specifies the number of leading network-prefix bits in an IP address, replacing rigid classful subnet boundaries. |

---

## 4. Cyber Security

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 34 | What is the CIA triad? | Confidentiality (authorized access only), Integrity (no unauthorized modification), and Availability (reliable access for authorized users). |
| 35 | What is the difference between authentication and authorization? | Authentication verifies *who* a principal is, whereas authorization determines *what* that principal is permitted to do. |
| 36 | Why must passwords be salted before hashing? | A unique per-user random salt ensures identical passwords produce different hashes, defeating precomputed rainbow tables. |
| 37 | Why use slow KDFs like Argon2 or bcrypt instead of SHA-256 for passwords? | Slow, memory-hard key derivation functions dramatically increase the cost of brute-force guessing compared to fast general-purpose hashes like SHA-256. |
| 38 | What is the difference between symmetric and asymmetric encryption? | Symmetric encryption uses one shared secret key for speed on bulk data, while asymmetric encryption uses a public/private key pair for key exchange and signatures. |
| 39 | How do parameterized queries prevent SQL injection? | They send the SQL structure and user-supplied parameters separately so the database never parses user input as executable SQL syntax. |
| 40 | What is XSS and its primary defense? | Cross-Site Scripting injects untrusted script into a victim's browser; the primary defense is context-aware output encoding paired with a strict Content Security Policy (CSP). |
| 41 | What is CSRF and how do `SameSite` cookies mitigate it? | Cross-Site Request Forgery tricks a victim's browser into sending authenticated requests; `SameSite=Lax/Strict` stops browsers from attaching cookies on cross-site state-changing requests. |
| 42 | What is the principle of least privilege? | Granting every user, process, or service only the minimum permissions required to perform its intended function. |
| 43 | What is defense in depth? | Layering independent security controls (network, host, app, data, monitoring) so a single control failure does not compromise the system. |
| 44 | What is a digital signature? | A cryptographic hash of a message encrypted/signed with the sender's private key, proving authenticity, integrity, and non-repudiation. |

---

## 5. Object-Oriented Programming (OOP)

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 45 | What are the four pillars of OOP? | Encapsulation, Abstraction, Inheritance, and Polymorphism. |
| 46 | What is the difference between compile-time and runtime polymorphism? | Compile-time polymorphism resolves overloaded methods/templates statically, whereas runtime polymorphism dispatches overridden virtual methods dynamically via a vtable. |
| 47 | Why favor composition over inheritance? | Composition avoids fragile base-class coupling and lets behavior be swapped at runtime without rigid class hierarchies. |
| 48 | What does the Liskov Substitution Principle (LSP) state? | Subtypes must be substitutable for their base types without breaking the correctness or invariants expected by callers. |
| 49 | What is the difference between an abstract class and an interface? | An interface defines a behavioral contract without shared mutable state, while an abstract class can hold fields, constructors, and partial implementation. |
| 50 | What is Dependency Inversion (DIP)? | High-level policy modules should depend on abstractions rather than concrete low-level implementations. |
| 51 | What is a vtable? | A per-class lookup table of function pointers used at runtime to resolve virtual method calls on polymorphic objects. |
| 52 | What is the difference between shallow copy and deep copy? | A shallow copy duplicates top-level references, while a deep copy recursively clones referenced objects so mutations do not leak. |
| 53 | Why should base class destructors be `virtual` in C++? | Without a virtual destructor, deleting a derived object through a base pointer skips the derived destructor and leaks resources. |
| 54 | What is the Single Responsibility Principle (SRP)? | A module or class should have one cohesive reason to change, aligned to a single actor or concern. |
| 55 | What is method overloading vs method overriding? | Overloading defines multiple methods with the same name and different parameter signatures; overriding redefines an inherited virtual method in a subclass. |

---

## 6. Machine Learning Core (ML)

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 56 | What is the bias-variance tradeoff? | High bias causes underfitting from overly simple models, while high variance causes overfitting to training noise; total error balances both. |
| 57 | What is the difference between L1 (Lasso) and L2 (Ridge) regularization? | L1 penalizes absolute weights and drives irrelevant features to exact zero (sparsity), while L2 penalizes squared weights to shrink them smoothly. |
| 58 | Why is accuracy misleading on imbalanced datasets? | Predicting only the majority class can yield 99% accuracy while completely failing to detect the rare positive class. |
| 59 | What is the difference between precision and recall? | Precision is the fraction of predicted positives that are truly positive, while recall is the fraction of actual positives that the model catches. |
| 60 | What is data leakage? | Using information during training or feature scaling that would not be available at prediction time, inflating validation scores artificially. |
| 61 | How does Random Forest reduce variance compared to a single decision tree? | It trains many deep trees on bootstrap samples with random feature subsets (bagging) and averages their predictions. |
| 62 | How does Gradient Boosting differ from Bagging? | Bagging trains independent models in parallel to cut variance, whereas boosting trains weak learners sequentially to correct prior residual errors and cut bias. |
| 63 | What is the vanishing gradient problem? | Gradients shrink exponentially as they backpropagate through many layers, stalling weight updates in early layers. |
| 64 | Why use ReLU instead of sigmoid in hidden layers? | ReLU has a constant gradient of 1 for positive inputs, avoiding saturation and computing much faster than exponentials. |
| 65 | What is cross-validation? | Splitting data into $k$ folds and rotating validation folds so every sample is evaluated out-of-sample, giving a more reliable performance estimate. |
| 66 | What does ROC-AUC measure? | The probability that a classifier ranks a randomly chosen positive instance higher than a randomly chosen negative instance across all thresholds. |

---

## 7. Computer Organization & Architecture (COA)

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 67 | What is instruction pipelining? | Overlapping the fetch, decode, execute, memory, and writeback stages of consecutive instructions to increase instruction throughput. |
| 68 | What are the three types of pipeline hazards? | Structural hazards (resource conflict), data hazards (operand dependency), and control hazards (branch uncertainty). |
| 69 | What is the difference between spatial and temporal locality? | Temporal locality means recently accessed data will likely be accessed soon, while spatial locality means nearby memory addresses will likely be accessed soon. |
| 70 | What is a write-through vs write-back cache? | Write-through updates cache and main memory together, while write-back updates only the cache and flushes dirty lines to memory upon eviction. |
| 71 | What is false sharing? | Two CPU cores modify independent variables that happen to sit on the same cache line, causing unnecessary cache-coherency invalidations. |
| 72 | What does Amdahl's Law tell us? | The maximum speedup from parallelizing a program is strictly bounded by its sequential fraction: $S = \frac{1}{(1 - p) + p/N}$. |
| 73 | What is the difference between RISC and CISC? | RISC uses fixed-length, load/store instructions for simple pipelining, whereas CISC offers variable-length instructions that can combine memory access and computation. |
| 74 | What is DMA (Direct Memory Access)? | A hardware controller that transfers bulk data between I/O devices and RAM without occupying the CPU for every byte or word. |
| 75 | What is endianness? | The byte ordering in memory: big-endian stores the most significant byte at the lowest address, while little-endian stores the least significant byte first. |
| 76 | What is branch prediction? | Hardware that guesses a conditional branch's direction before it resolves so the pipeline stays full, flushing only on misprediction. |
| 77 | What is the difference between SRAM and DRAM? | SRAM uses flip-flops (fast, expensive, no refresh—used in CPU caches), whereas DRAM uses capacitors (dense, slower, needs periodic refresh—used in main RAM). |

---

## 8. Software Engineering (SE)

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 78 | What is the difference between verification and validation? | Verification asks *"Are we building the product right?"* (spec compliance), while validation asks *"Are we building the right product?"* (user need). |
| 79 | What is the testing pyramid? | A strategy emphasizing many fast unit tests at the base, fewer integration tests in the middle, and a small number of slow end-to-end tests at the top. |
| 80 | What is the difference between CI and CD? | Continuous Integration automatically builds and tests every commit, while Continuous Delivery/Deployment keeps the artifact release-ready or deploys it automatically. |
| 81 | What is technical debt? | The future maintenance and velocity cost incurred by choosing a quicker, suboptimal design or implementation today. |
| 82 | What is coupling vs cohesion? | Coupling measures interdependence between modules (aim for low), while cohesion measures how focused a single module's responsibilities are (aim for high). |
| 83 | What is idempotency in APIs? | Calling an operation multiple times produces the same server state as calling it once, enabling safe retries after network timeouts. |
| 84 | What is a blue-green deployment? | Running two identical environments (blue and green) and switching router traffic to the newly verified environment for instant rollout and rollback. |
| 85 | What is a canary release? | Routing a small percentage of live traffic to a new version first to catch regressions before rolling out to 100%. |
| 86 | What is the difference between unit testing and integration testing? | Unit tests isolate a single function or class with mocked dependencies, while integration tests verify that multiple real components or services work together. |
| 87 | What is semantic versioning (`MAJOR.MINOR.PATCH`)? | `MAJOR` signals breaking API changes, `MINOR` adds backward-compatible features, and `PATCH` delivers backward-compatible bug fixes. |
| 88 | What is a blameless postmortem? | An incident review focused on systemic causes, detection gaps, and concrete action items rather than blaming individuals. |

---

## 9. Theory of Computation & Compilers (TOC)

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 89 | What is the difference between a DFA and an NFA? | A DFA has exactly one deterministic transition per state and symbol, while an NFA allows multiple transitions and $\varepsilon$-moves—yet both recognize the exact same regular languages. |
| 90 | Why can't a regular expression match arbitrary balanced parentheses? | Balanced parentheses require unbounded counting memory, which exceeds the finite state memory of finite automata (Pumping Lemma). |
| 91 | What is the Chomsky hierarchy in order of increasing power? | Regular (Type 3) $\subset$ Context-Free (Type 2) $\subset$ Context-Sensitive (Type 1) $\subset$ Recursively Enumerable (Type 0). |
| 92 | What is the Halting Problem? | The undecidable problem of determining whether an arbitrary program and input will eventually halt or run forever. |
| 93 | What is the difference between `P` and `NP`? | `P` is the class of problems solvable in polynomial time, whereas `NP` is the class of decision problems whose solutions can be *verified* in polynomial time. |
| 94 | What does `NP-Complete` mean? | A problem that is both in `NP` and `NP-Hard` (every problem in `NP` reduces to it in polynomial time). |
| 95 | What is the difference between lexical analysis and parsing? | The lexer groups raw characters into tokens using regular expressions, while the parser builds a syntax tree from tokens using a context-free grammar. |
| 96 | What is an Abstract Syntax Tree (AST)? | A condensed tree representation of source code structure that omits punctuation/grouping tokens irrelevant to semantics. |
| 97 | What is an ambiguous grammar? | A context-free grammar that can produce two or more distinct parse trees (or leftmost derivations) for the same input string. |
| 98 | Why do compilers use Intermediate Representation (IR)? | IR decouples language-specific frontends from target-specific backends, allowing optimization passes to be written once. |
| 99 | What is the difference between a compiler and an interpreter? | A compiler translates the whole program into lower-level code ahead of execution, whereas an interpreter directly executes source or bytecode statement by statement. |

---

## 10. Data Structures & Algorithms Concepts (DSA)

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 100 | What is amortized $O(1)$ complexity in a dynamic array? | Occasional $O(N)$ capacity-doubling copies are spread across $N$ appends, making the average cost per append constant. |
| 101 | How does a hash table handle collisions? | Primarily via separate chaining (linked lists/buckets per slot) or open addressing (probing for another empty slot). |
| 102 | When is a Trie better than a hash map? | When you need prefix matching, autocomplete, or lexicographical ordering of strings in $O(L)$ key-length time. |
| 103 | What is the difference between BFS and DFS? | BFS explores level by level using a queue (finding shortest unweighted paths), while DFS explores depth-first using recursion or a stack. |
| 104 | Why can't Dijkstra's algorithm handle negative edge weights? | Dijkstra greedily finalizes the closest unvisited vertex assuming path lengths only grow, which negative edges can later undercut. |
| 105 | What two properties indicate a problem suits Dynamic Programming? | Optimal substructure and overlapping subproblems. |
| 106 | What is the difference between greedy algorithms and DP? | Greedy commits to a locally optimal choice without revisiting it, whereas DP evaluates overlapping subproblems and combines their optimal solutions. |
| 107 | What is a heap's time complexity for `insert` vs `peek-min`? | `insert` and `extract-min` take $O(\log N)$ time, while `peek-min` takes $O(1)$ time. |
| 108 | What is topological sort and when does it exist? | A linear ordering of vertices where every directed edge $u \to v$ places $u$ before $v$; it exists if and only if the graph is a DAG. |
| 109 | What is Union-Find (Disjoint Set Union) used for? | Tracking connected components and merging sets in near-$O(1)$ amortized time using path compression and union by rank. |
| 110 | Why is QuickSort often faster in practice than MergeSort despite $O(N^2)$ worst case? | QuickSort sorts in-place with superior CPU cache locality and low constant factors, and randomized/median pivots avoid the worst case. |

---

## 11. System Design Fundamentals

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 111 | What is the difference between vertical and horizontal scaling? | Vertical scaling adds CPU/RAM to one machine (hits hardware limits), while horizontal scaling adds more machines behind a load balancer. |
| 112 | What does the CAP theorem state? | During a network partition (`P`), a distributed data store must choose between linearizable consistency (`C`) and full availability (`A`). |
| 113 | What is consistent hashing? | A hashing ring that maps both servers and keys to angles so adding or removing a node only remaps $O(K/N)$ keys. |
| 114 | What is the difference between write-through and write-behind caching? | Write-through updates cache and DB synchronously for consistency, while write-behind buffers writes in cache and flushes asynchronously for higher write throughput. |
| 115 | What is a cache stampede (thundering herd)? | Many concurrent requests miss an expired hot key simultaneously and overwhelm the database recomputing it. |
| 116 | What is the difference between L4 and L7 load balancing? | L4 routes packets using IP/TCP ports without inspecting payloads, while L7 terminates HTTP and routes based on URLs, headers, or cookies. |
| 117 | Why use a message queue between services? | To decouple producers from consumers, absorb traffic bursts via buffering, and enable asynchronous retries. |
| 118 | What is database sharding? | Horizontally partitioning a table across multiple independent database instances by a shard key to scale writes and storage. |
| 119 | What is a rate limiter's token bucket algorithm? | A bucket refills tokens at a steady rate up to a burst capacity, allowing controlled bursts while enforcing a long-term average rate. |
| 120 | What is a CDN? | A Content Delivery Network caches static and edge-cacheable responses at geographically distributed PoPs to cut user latency and origin load. |
| 121 | What is the circuit breaker pattern? | Temporarily failing fast on calls to a struggling downstream dependency so threads do not exhaust waiting on timeouts and the dependency can recover. |

---

**Navigation:** [Previous: Top 100 Most-Asked Core Questions](./top-100-most-asked-core-questions.md) | [Interview Bank Index](./README.md) | [Next: Scenario & Troubleshooting Questions](./scenario-and-troubleshooting-questions.md)
