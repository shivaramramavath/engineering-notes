# One-Page Revision Per Subject

> **Summary:** Crisp, one-screen high-yield revision summaries covering all 11 CS fundamentals subjects for rapid pre-interview recall.

---

## Table of Contents

1. [DBMS](#1-dbms)
2. [Operating Systems (OS)](#2-operating-systems-os)
3. [Computer Networks (CN)](#3-computer-networks-cn)
4. [Cyber Security](#4-cyber-security)
5. [Object-Oriented Programming (OOP)](#5-object-oriented-programming-oop)
6. [Machine Learning Core (ML Core)](#6-machine-learning-core-ml-core)
7. [Computer Organization & Architecture (COA)](#7-computer-organization--architecture-coa)
8. [Software Engineering (SE)](#8-software-engineering-se)
9. [Theory of Computation & Compilers (TOC & Compilers)](#9-theory-of-computation--compilers-toc--compilers)
10. [DSA Concepts](#10-dsa-concepts)
11. [System Design Fundamentals](#11-system-design-fundamentals)

---

## 1. DBMS

**Core Mental Model:** Structured data stored on disk pages, accessed via B+ Tree / LSM indexes, protected by ACID transactions using MVCC or 2PL, and recovered via Write-Ahead Logging (WAL).

- **Normalisation:** 1NF (atomic values), 2NF (no partial dependency on composite key), 3NF (no transitive dependency on non-prime attributes), BCNF (every determinant is a candidate key). Denormalise selectively for read-heavy OLAP workloads.
- **ACID & Isolation:** Atomicity (WAL undo), Consistency (constraints/invariants), Isolation (Read Uncommitted, Read Committed, Repeatable Read, Serializable), Durability (WAL redo + `fsync`).
  - *PostgreSQL default:* **Read Committed** (fresh MVCC snapshot per statement; Serializable uses SSI).
  - *MySQL InnoDB default:* **Repeatable Read** (MVCC snapshot at first consistent read; Next-Key Locking prevents phantoms on locking reads).
- **Indexing:** B+ Trees keep all data pointers in sorted leaf pages linked doubly for $O(\log_B N)$ point and range queries. Covering indexes avoid table heap lookups; leftmost prefix rule governs composite indexes.
- **Query Execution:** `FROM/JOIN` -> `WHERE` -> `GROUP BY` -> `HAVING` -> `SELECT` -> `DISTINCT` -> `ORDER BY` -> `LIMIT`.
- **Common Traps:** Assuming `COUNT(*)` is $O(1)$ in MVCC databases (it requires scanning/visibility checks); forgetting that `NULL = NULL` evaluates to `UNKNOWN`, not `TRUE`.

-> Deep dive: [DBMS Index](../dbms/README.md) | [DBMS Cheatsheets](../dbms/10-cheatsheets/README.md)

---

## 2. Operating Systems (OS)

**Core Mental Model:** The kernel virtualises CPU (processes/threads + scheduling), memory (paging + TLB + page replacement), and I/O (file systems + device drivers) while enforcing user/kernel privilege separation.

- **Process vs Thread:** Processes have isolated virtual address spaces; threads share code, heap, and open FDs within a process but own separate stacks, registers, and PCs.
- **CPU Scheduling:** FCFS (convoy effect), SJF/SRTF (optimal average wait, starvation risk), Round Robin (time quantum $q$ balances responsiveness vs context-switch overhead), MLFQ (adapts to I/O-bound vs CPU-bound).
- **Synchronisation & Deadlocks:** Mutual exclusion primitives: Mutex (ownership, sleeps), Semaphore (signaling/counting), Spinlock (busy-waits, useful only for very short kernel critical sections on SMP). Coffman's 4 deadlock conditions: Mutual Exclusion, Hold & Wait, No Preemption, Circular Wait.
- **Virtual Memory:** Virtual address = VPN + Offset -> TLB lookup -> Page Table walk -> PFN + Offset. Page fault triggers OS disk load + page replacement (LRU, Clock/Second-Chance; Belady's anomaly affects FIFO).
- **Common Traps:** Confusing concurrency (interleaved progress) with parallelism (simultaneous execution); thinking `fork()` copies all physical pages immediately (it uses Copy-on-Write).

-> Deep dive: [OS Index](../operating-systems/README.md) | [OS Cheatsheets](../operating-systems/12-cheatsheets/README.md)

---

## 3. Computer Networks (CN)

**Core Mental Model:** Layered encapsulation (Application -> Transport -> Network -> Data Link -> Physical) decouples end-to-end reliability from hop-by-hop packet forwarding.

- **TCP (RFC 9293) vs UDP:** TCP provides reliable, ordered byte streams via 3-way handshake (`SYN`, `SYN-ACK`, `ACK`), flow control (rwnd), congestion control (cwnd: Slow Start, Congestion Avoidance, Fast Retransmit/Recovery), and 4-way teardown (`TIME_WAIT` = $2 \times MSL$). UDP is connectionless, message-oriented, low-overhead.
- **HTTP Evolution:** HTTP/1.1 (RFC 9110/9112, text, head-of-line blocking), HTTP/2 (RFC 9113, binary frames + multiplexing over 1 TCP connection, HPACK, still has TCP HoL blocking), HTTP/3 (RFC 9114, over QUIC RFC 9000 + UDP + TLS 1.3 RFC 8446, eliminates transport HoL blocking).
- **IP & Routing:** CIDR (`a.b.c.d/prefix`) + Longest Prefix Match. NAT translates private IPs (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) to public IPs. Intra-AS routing: OSPF (link-state, Dijkstra); Inter-AS: BGP-4 (RFC 4271, path-vector).
- **DNS (RFC 1034/1035):** Hierarchical resolution (Stub -> Recursive Resolver -> Root -> TLD -> Authoritative) over UDP/53 (TCP/53 for large responses/AXFR).
- **Common Traps:** Confusing flow control (protecting receiver buffer) with congestion control (protecting network); forgetting ARP operates at Layer 2/3 boundary on local LANs only.

-> Deep dive: [CN Index](../computer-networks/README.md) | [CN Cheatsheets](../computer-networks/09-cheatsheets/README.md)

---

## 4. Cyber Security

**Core Mental Model:** Protect Confidentiality, Integrity, and Availability (CIA) via defense-in-depth, least privilege, zero trust, and verified cryptography rather than obscurity.

- **Cryptography:** Symmetric (AES-GCM for authenticated encryption — fast, shared key), Asymmetric (RSA/ECDH/ECDSA for key exchange & signatures; migrating to NIST PQC FIPS 203 ML-KEM & FIPS 204 ML-DSA), Hashing (SHA-256/SHA-3 for integrity; Argon2id/bcrypt for password storage with per-user salt).
- **TLS 1.3 (RFC 8446):** 1-RTT standard handshake using ephemeral `(EC)DHE` for Forward Secrecy; removes static RSA, RC4, CBC, SHA-1.
- **AuthN vs AuthZ:** Authentication verifies identity (MFA, OIDC, passkeys/FIDO2); Authorization enforces permissions (RBAC, ABAC, OAuth 2.0 scopes). NIST SP 800-63B Rev. 4 requires >=15 chars single-factor (8 with MFA), forbids forced periodic rotation, mandates breached-password checks.
- **OWASP Top 10:2025:** `A01` Broken Access Control (includes SSRF), `A02` Security Misconfiguration, `A03` Software Supply Chain Failures, `A04` Cryptographic Failures, `A05` Injection. Prevention: parameterised queries, context-aware output encoding (XSS), CSRF tokens/`SameSite` cookies, strict server-side authz checks.
- **Common Traps:** Treating Base64 or JWT signing as encryption; using plain SHA-256 for passwords instead of a slow memory-hard KDF like Argon2id.

-> Deep dive: [Cyber Security Index](../cyber-security/README.md) | [Cyber Security Cheatsheets](../cyber-security/11-cheatsheets/README.md)

---

## 5. Object-Oriented Programming (OOP)

**Core Mental Model:** Model systems as collaborating objects that encapsulate state behind behavioural contracts, favouring composition over deep inheritance hierarchies.

- **4 Pillars:** Encapsulation (hide invariants behind methods), Abstraction (expose essential interface), Inheritance (`is-a`, code/contract reuse), Polymorphism (compile-time overloading vs runtime dynamic dispatch via vtable).
- **SOLID Principles:** Single Responsibility, Open/Closed (extend without modifying), Liskov Substitution (subtypes must honour base contracts), Interface Segregation (small role-specific interfaces), Dependency Inversion (depend on abstractions, not concretions).
- **Composition vs Inheritance:** Composition (`has-a`) avoids the fragile base-class problem and allows runtime behaviour swapping (Strategy pattern).
- **Memory & Lifecycle:** Stack (local frames, deterministic) vs Heap (dynamic allocation, GC or RAII/smart pointers). Shallow copy shares nested references; deep copy clones the object graph.
- **Common Traps:** Violating LSP (e.g., `Square` inheriting `Rectangle` and breaking `setWidth`/`setHeight` independence); thinking `private` prevents reflection or serialization access.

-> Deep dive: [OOP Index](../oop/README.md) | [OOP Cheatsheets](../oop/16-cheatsheets/README.md)

---

## 6. Machine Learning Core (ML Core)

**Core Mental Model:** Generalise from finite training data to unseen distributions by balancing bias (underfitting) and variance (overfitting) under a chosen loss function and regularisation.

- **Paradigms:** Supervised (labelled $y$: Regression, Classification), Unsupervised (unlabelled: K-Means, PCA, DBSCAN), Reinforcement Learning (agent maximises cumulative discounted reward in an MDP).
- **Core Algorithms:** Linear/Logistic Regression (convex, interpretable), Decision Trees/Random Forests (bagging reduces variance), Gradient Boosted Trees (XGBoost/LightGBM — sequential residual fitting reduces bias), SVM (margin maximisation + kernel trick), Neural Networks (backprop + SGD/Adam).
- **Evaluation:** Accuracy fails on imbalanced data -> use Precision, Recall, $F_1$, PR-AUC, ROC-AUC. Regression: MAE (robust to outliers), RMSE (penalises large errors), $R^2$.
- **Data Hygiene:** Fit scalers, imputers, and encoders **only on the training fold** inside cross-validation to prevent data leakage.
- **Common Traps:** Using L1/L2 regularisation without feature scaling; evaluating time-series models with random K-Fold instead of chronological splits.

-> Deep dive: [ML Core Index](../machine-learning-core/README.md) | [ML Cheatsheets](../machine-learning-core/11-cheatsheets/README.md)

---

## 7. Computer Organization & Architecture (COA)

**Core Mental Model:** Instructions flow through a pipelined datapath fed by a memory hierarchy (Registers -> L1/L2/L3 Cache -> DRAM -> SSD) exploiting spatial and temporal locality.

- **Performance Equation:** $CPU\ Time = IC \times CPI \times T_{clk}$. RISC (fixed-length instructions, load-store, simpler pipeline) vs CISC (variable-length, memory-operand instructions, microcode).
- **Pipelining & Hazards:** Classic 5-stage (IF, ID, EX, MEM, WB). Hazards: Structural (hardware conflict), Data (RAW — solved by forwarding/stalling), Control (branches — solved by branch prediction + speculative execution).
- **Cache Memory:** Direct-mapped (fast, high conflict misses), Set-associative ($N$-way, balanced), Fully associative (low conflict, expensive CAM lookup). Write-through vs Write-back (dirty bit).
- **Amdahl's Law:** Speedup is bounded by the non-parallelisable serial fraction $(1 - p)$.
- **Common Traps:** Confusing Big-Endian (MSB at lowest address) vs Little-Endian (LSB at lowest address, x86/ARM default); ignoring cache coherence overhead (MESI protocol) in multi-core scaling.

-> Deep dive: [COA Index](../computer-organization-and-architecture/README.md) | [COA Cheatsheets](../computer-organization-and-architecture/13-cheatsheets/README.md)

---

## 8. Software Engineering (SE)

**Core Mental Model:** Deliver maintainable software reliably through iterative feedback, automated testing, modular architecture, and disciplined version control.

- **SDLC Models:** Waterfall (sequential, rigid scope), Agile/Scrum (time-boxed sprints, iterative value), Kanban (continuous flow, WIP limits).
- **Testing Pyramid:** Many fast Unit tests (isolated, mocked deps) -> Integration tests (DB/API boundaries) -> Few E2E tests (full user flows). Regression tests guard against reintroducing fixed bugs.
- **Version Control:** `git merge` preserves true history with a merge commit; `git rebase` replays commits linearly onto a new base (never rebase shared public branches).
- **Quality & Estimation:** Cyclomatic Complexity $V(G) = E - N + 2P$ measures independent paths (testability). PERT estimates $E = (O + 4M + P)/6$. Coupling (low is good) vs Cohesion (high is good).
- **Common Traps:** Chasing 100% code coverage with assertion-free tests; treating Agile as "no planning or documentation".

-> Deep dive: [SE Index](../software-engineering/README.md) | [SE Cheatsheets](../software-engineering/11-cheatsheets/README.md)

---

## 9. Theory of Computation & Compilers (TOC & Compilers)

**Core Mental Model:** Computation forms a strict hierarchy of expressive power (Regular -> Context-Free -> Decidable -> Recursively Enumerable), mirrored by compiler stages from tokens to machine code.

- **Chomsky Hierarchy:**
  - Regular (DFA/NFA/Regex) -> Context-Free (PDA/CFG) -> Context-Sensitive (LBA) -> Recursively Enumerable (Turing Machine).
  - Pumping Lemma proves a language is *not* regular or *not* context-free.
- **Decidability & Complexity:** Halting Problem is undecidable (reduction/diagonalisation). $P$ (poly-time solvable), $NP$ (poly-time verifiable), $NP$-Complete (hardest in $NP$; e.g., SAT, 3-SAT, TSP-decision).
- **Compiler Pipeline:** Lexer (tokens via DFA) -> Parser (AST via CFG: LL top-down vs LR bottom-up) -> Semantic Analysis (type checking, symbol table) -> IR Generation (Three-Address Code / SSA) -> Optimisation (dead-code elimination, constant folding) -> Code Gen (register allocation via graph colouring).
- **Common Traps:** Thinking NFA is strictly more powerful than DFA (they recognise the exact same class of regular languages); claiming $NP$ means "non-polynomial" (it means Non-deterministic Polynomial time).

-> Deep dive: [TOC & Compilers Index](../theory-of-computation-and-compilers/README.md) | [TOC & Compilers Cheatsheets](../theory-of-computation-and-compilers/11-cheatsheets/README.md)

---

## 10. DSA Concepts

**Core Mental Model:** Choose data structures to match access patterns and invariants, reducing brute-force $O(N^2)$ or $O(2^N)$ search into $O(N \log N)$ or $O(N)$.

- **Asymptotic Analysis:** Big-$O$ (upper bound), $\Omega$ (lower bound), $\Theta$ (tight bound). Amortised $O(1)$ (e.g., dynamic array append) averages occasional $O(N)$ resizes. Master Theorem solves $T(n) = aT(n/b) + f(n)$.
- **Core Structures:** Hash Table ($O(1)$ avg lookup, unordered), Balanced BST / Heap ($O(\log N)$ ordered/priority), Trie (prefix lookup $O(L)$), Union-Find (disjoint sets, $O(\alpha(N))$ with path compression + union by rank), Graph (adjacency list $O(V+E)$ for sparse).
- **Core Paradigms:** Two Pointers / Sliding Window, Binary Search (on index or monotonic answer space), Divide & Conquer, Greedy (exchange argument / optimal substructure), Dynamic Programming (overlapping subproblems + memoisation/tabulation), BFS (unweighted shortest path) / DFS (cycles, topological sort).
- **Common Traps:** Assuming Hash Table worst-case is $O(1)$ (it is $O(N)$ on hash collisions); applying Dijkstra on graphs with negative edge weights (use Bellman-Ford).

-> Deep dive: [DSA Concepts Index](../dsa-concepts/README.md) | [DSA Interview Bank](../dsa-concepts/07-interview-bank/README.md)

---

## 11. System Design Fundamentals

**Core Mental Model:** Scale reads and writes horizontally using stateless services, caching, partitioning, and asynchronous queues while trading consistency against availability and latency.

- **CAP & PACELC:** Under network Partition (`P`), choose Consistency (`C`) or Availability (`A`); Else (`E`) in normal operation, trade Latency (`L`) vs Consistency (`C`).
- **Scalability Building Blocks:** Load Balancers (L4 vs L7), CDN (edge caching for static/cacheable content), Caching (Cache-Aside, Write-Through, Write-Back; handle thundering herd with singleflight/jitter), Message Queues (Kafka/SQS for decoupling & backpressure).
- **Data Partitioning:** Sharding by key hash (consistent hashing minimises key movement on node resize) or range (risks hot shards). Replication: Single-leader (read replicas, replication lag), Multi-leader, Leaderless (quorum $W + R > N$).
- **Reliability Patterns:** Rate limiting (Token Bucket, Sliding Window), Circuit Breaker (fail fast), Idempotency keys (safe retries), Outbox Pattern (atomic DB write + event publish).
- **Common Traps:** Adding a cache without an eviction/invalidation strategy or TTL; assuming distributed transactions (2PC) scale cleanly across high-throughput microservices (prefer Sagas).

-> Deep dive: [System Design Index](../system-design-fundamentals/README.md) | [System Design Interview Bank](../system-design-fundamentals/11-interview-bank/README.md)

---

**Navigation:** [Previous: Module Index](./README.md) | [Module Index](./README.md) | [Next: Formulas & Numericals Quick Reference](./formulas-and-numericals-quick-reference.md)
