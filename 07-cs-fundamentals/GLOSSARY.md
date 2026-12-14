# CS Fundamentals Glossary (`GLOSSARY.md`)

> **Summary:** Comprehensive A–Z reference of 90+ core computer science terms across all 11 subjects, with concise definitions and direct links to the relevant subject modules and notes.

**Jump to:** [A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) | [H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) | [O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) | [V](#v) | [W](#w) | [Z](#z)

---

## A

- **Abstract Class:** A class that cannot be instantiated directly and may contain both abstract (unimplemented) and concrete methods, used to share base state and behavior. ([`oop/03-abstract-class-vs-interface.md`](./oop/03-abstract-class-vs-interface.md))
- **ACID (Atomicity, Consistency, Isolation, Durability):** The four properties guaranteeing reliable database transaction processing even under concurrent access and crashes. ([`dbms/04-transactions-and-concurrency/README.md`](./dbms/04-transactions-and-concurrency/README.md))
- **Amdahl's Law:** A formula bounding the theoretical speedup of a program when only a fraction $P$ of it can be parallelized: $S = \frac{1}{(1 - P) + P/N}$. ([`computer-organization-and-architecture/10-performance-metrics-and-amdahl.md`](./computer-organization-and-architecture/10-performance-metrics-and-amdahl.md))
- **Amortized Analysis:** Evaluating the average time per operation over a worst-case sequence of operations (e.g., dynamic array doubling). ([`dsa-concepts/00-complexity-analysis.md`](./dsa-concepts/00-complexity-analysis.md))
- **Anycast:** A network addressing/routing technique where multiple servers share the same IP address and packets route to the topologically nearest node. ([`computer-networks/06-modern-networking/README.md`](./computer-networks/06-modern-networking/README.md))
- **ARP (Address Resolution Protocol):** A Layer 2/3 bridge protocol that resolves an IPv4 address to a physical MAC address on a local network segment. ([`computer-networks/01-physical-and-data-link/07-arp.md`](./computer-networks/01-physical-and-data-link/07-arp.md))
- **ASLR (Address Space Layout Randomization):** An OS/endpoint defense that randomizes memory locations of stack, heap, and libraries to thwart memory corruption exploits. ([`cyber-security/05-malware-and-endpoint/README.md`](./cyber-security/05-malware-and-endpoint/README.md))

## B

- **B+ Tree:** A self-balancing, high-fanout search tree storing all data pointers in linked leaf nodes, optimized for disk block reads and range queries in databases. ([`dbms/06-storage-and-indexing/README.md`](./dbms/06-storage-and-indexing/README.md))
- **Banker's Algorithm:** A deadlock-avoidance algorithm that checks whether granting a resource request leaves the system in a safe state. ([`operating-systems/05-deadlocks/README.md`](./operating-systems/05-deadlocks/README.md))
- **BCNF (Boyce-Codd Normal Form):** A relational database normal form stricter than 3NF where every non-trivial functional dependency $X \rightarrow Y$ has a superkey $X$. ([`dbms/03-normalisation/README.md`](./dbms/03-normalisation/README.md))
- **BGP (Border Gateway Protocol):** The path-vector routing protocol (RFC 4271) that exchanges reachability information between Autonomous Systems on the Internet. ([`computer-networks/02-network-layer/07-rip-ospf-bgp.md`](./computer-networks/02-network-layer/07-rip-ospf-bgp.md))
- **Bias-Variance Trade-Off:** The balance between underfitting error from overly simple models (high bias) and overfitting error from sensitivity to training noise (high variance). ([`machine-learning-core/00-foundations/README.md`](./machine-learning-core/00-foundations/README.md))
- **Big-O Notation:** An asymptotic upper bound describing how an algorithm's time or space grows as input size $n \rightarrow \infty$. ([`dsa-concepts/00-complexity-analysis.md`](./dsa-concepts/00-complexity-analysis.md))

## C

- **Cache Coherence (MESI):** Protocols ensuring multiple CPU cores observe a consistent view of shared memory across private L1/L2 caches (Modified, Exclusive, Shared, Invalid). ([`computer-organization-and-architecture/11-parallelism-and-multicore.md`](./computer-organization-and-architecture/11-parallelism-and-multicore.md))
- **CAP Theorem:** States that a distributed data store can simultaneously guarantee at most two of Consistency, Availability, and Partition Tolerance during a network partition. ([`system-design-fundamentals/04-cap-and-consistency.md`](./system-design-fundamentals/04-cap-and-consistency.md))
- **CFS / EEVDF:** Linux's Completely Fair Scheduler (and its successor EEVDF), which allocates CPU time proportionally using virtual runtime. ([`operating-systems/03-cpu-scheduling/README.md`](./operating-systems/03-cpu-scheduling/README.md))
- **cgroups (Control Groups):** A Linux kernel feature that limits, accounts for, and isolates CPU, memory, and I/O resources for process groups (used by containers). ([`operating-systems/09-virtualisation-and-containers/README.md`](./operating-systems/09-virtualisation-and-containers/README.md))
- **CIA Triad:** The foundational security model of Confidentiality, Integrity, and Availability. ([`cyber-security/00-foundations/README.md`](./cyber-security/00-foundations/README.md))
- **CIDR (Classless Inter-Domain Routing):** IP addressing using variable-length subnet masks (e.g., `/24`) instead of fixed classes to aggregate routes and conserve IP space. ([`computer-networks/02-network-layer/00-ipv4-addressing-and-cidr.md`](./computer-networks/02-network-layer/00-ipv4-addressing-and-cidr.md))
- **Circuit Breaker:** A resilience pattern that stops cascading failures by failing fast when a downstream dependency exceeds an error threshold. ([`system-design-fundamentals/09-reliability-and-observability.md`](./system-design-fundamentals/09-reliability-and-observability.md))
- **Context-Free Grammar (CFG):** A formal grammar whose production rules are of the form $A \rightarrow \alpha$, used to define programming language syntax. ([`theory-of-computation-and-compilers/01-context-free-grammars-and-pda.md`](./theory-of-computation-and-compilers/01-context-free-grammars-and-pda.md))
- **Context Switch:** Saving the CPU state (registers, program counter) of one process/thread and restoring another's so multiple tasks share a core. ([`operating-systems/01-processes/README.md`](./operating-systems/01-processes/README.md))
- **Consistent Hashing:** A distributed hashing scheme that minimizes key remapping to $O(K/N)$ when nodes are added or removed. ([`system-design-fundamentals/01-load-balancing.md`](./system-design-fundamentals/01-load-balancing.md))
- **CRC (Cyclic Redundancy Check):** An error-detecting code based on polynomial division over $\text{GF}(2)$ used in Ethernet and storage frames. ([`computer-networks/01-physical-and-data-link/01-framing-and-error-detection.md`](./computer-networks/01-physical-and-data-link/01-framing-and-error-detection.md))
- **CSRF (Cross-Site Request Forgery):** A web vulnerability where an attacker tricks a victim's authenticated browser into submitting an unintended state-changing request. ([`cyber-security/03-web-security/README.md`](./cyber-security/03-web-security/README.md))

## D

- **Deadlock:** A state where a set of processes are permanently blocked, each holding a resource and waiting for another held by a process in the set (Coffman conditions). ([`operating-systems/05-deadlocks/README.md`](./operating-systems/05-deadlocks/README.md))
- **Decidability:** Whether a Turing machine exists that halts on every input and correctly answers yes/no for a language. ([`theory-of-computation-and-compilers/02-turing-machines-and-decidability.md`](./theory-of-computation-and-compilers/02-turing-machines-and-decidability.md))
- **DFA (Deterministic Finite Automaton):** A finite-state machine with exactly one transition per state-symbol pair, recognizing regular languages. ([`theory-of-computation-and-compilers/00-finite-automata-and-regular-expressions.md`](./theory-of-computation-and-compilers/00-finite-automata-and-regular-expressions.md))
- **Diamond Problem:** Ambiguity in multiple inheritance when a class inherits from two parents that share a common ancestor. ([`oop/06-inheritance-types-and-diamond-problem.md`](./oop/06-inheritance-types-and-diamond-problem.md))
- **DMA (Direct Memory Access):** Hardware mechanism allowing I/O controllers to transfer data directly to/from RAM without continuous CPU intervention. ([`computer-organization-and-architecture/09-io-organisation-and-dma.md`](./computer-organization-and-architecture/09-io-organisation-and-dma.md))
- **DNS (Domain Name System):** The hierarchical distributed directory (RFC 1034/1035) translating human-readable hostnames to IP addresses and service records. ([`computer-networks/04-application-layer/README.md`](./computer-networks/04-application-layer/README.md))
- **Dynamic Programming (DP):** Solving problems with overlapping subproblems and optimal substructure by storing subproblem results (memoization or tabulation). ([`dsa-concepts/06-recursion-dp-greedy-backtracking.md`](./dsa-concepts/06-recursion-dp-greedy-backtracking.md))

## E

- **Effective Access Time (EAT):** The average memory access latency accounting for TLB hit ratio, TLB lookup time, and main memory access time. ([`operating-systems/06-memory-management/README.md`](./operating-systems/06-memory-management/README.md))
- **Encapsulation:** Bundling data and methods together while restricting direct external access to internal state via visibility modifiers. ([`oop/02-encapsulation-abstraction-inheritance-polymorphism.md`](./oop/02-encapsulation-abstraction-inheritance-polymorphism.md))
- **Eventual Consistency:** A consistency model guaranteeing that if no new updates occur, all replicas will eventually converge to the same value. ([`system-design-fundamentals/04-cap-and-consistency.md`](./system-design-fundamentals/04-cap-and-consistency.md))

## F

- **Functional Dependency ($X \rightarrow Y$):** A constraint between two attribute sets in a relation where each value of $X$ uniquely determines $Y$. ([`dbms/03-normalisation/README.md`](./dbms/03-normalisation/README.md))

## G

- **Gradient Descent:** An iterative first-order optimization algorithm that updates parameters in the opposite direction of the loss function's gradient. ([`machine-learning-core/05-optimisation/README.md`](./machine-learning-core/05-optimisation/README.md))

## H

- **Halting Problem:** The classic undecidable problem proved by Alan Turing: no general algorithm can decide whether an arbitrary program halts on a given input. ([`theory-of-computation-and-compilers/02-turing-machines-and-decidability.md`](./theory-of-computation-and-compilers/02-turing-machines-and-decidability.md))
- **HMAC (Hash-based Message Authentication Code):** A keyed cryptographic MAC combining a secret key with a hash function to verify both integrity and authenticity. ([`cyber-security/01-cryptography/README.md`](./cyber-security/01-cryptography/README.md))
- **HTTP/2 & HTTP/3:** Modern HTTP versions: HTTP/2 (RFC 9113) adds binary multiplexing over TCP; HTTP/3 (RFC 9114) runs over QUIC to eliminate TCP head-of-line blocking. ([`computer-networks/04-application-layer/README.md`](./computer-networks/04-application-layer/README.md))

## I

- **Idempotency:** Property of an operation where executing it multiple times produces the same effect as executing it once (crucial for HTTP `PUT`/`DELETE` and message queues). ([`system-design-fundamentals/06-api-design-basics.md`](./system-design-fundamentals/06-api-design-basics.md))
- **Inode:** A Unix/Linux filesystem data structure storing file metadata (permissions, size, block pointers) separately from its filename. ([`operating-systems/07-storage-and-file-systems/README.md`](./operating-systems/07-storage-and-file-systems/README.md))
- **Instruction Pipelining:** Overlapping fetch, decode, execute, memory, and writeback stages of multiple instructions to increase CPU throughput. ([`computer-organization-and-architecture/06-pipelining-and-hazards.md`](./computer-organization-and-architecture/06-pipelining-and-hazards.md))

## J

- **Journaling File System:** A filesystem that logs metadata/data changes to a write-ahead journal before applying them in-place to ensure crash consistency. ([`operating-systems/07-storage-and-file-systems/README.md`](./operating-systems/07-storage-and-file-systems/README.md))

## K

- **Kanban:** An Agile workflow method visualizing work on a board and enforcing Work-In-Progress (WIP) limits to optimize flow. ([`software-engineering/01-agile-scrum-and-kanban.md`](./software-engineering/01-agile-scrum-and-kanban.md))

## L

- **Lexical Analysis:** The first compiler phase that scans source characters and groups them into a stream of tokens. ([`theory-of-computation-and-compilers/05-lexical-analysis.md`](./theory-of-computation-and-compilers/05-lexical-analysis.md))
- **LRU (Least Recently Used):** A cache/page-replacement policy that evicts the item that has not been accessed for the longest time. ([`system-design-fundamentals/02-caching.md`](./system-design-fundamentals/02-caching.md))

## M

- **MDP (Markov Decision Process):** A mathematical framework $(S, A, P, R, \gamma)$ for sequential decision-making in reinforcement learning. ([`machine-learning-core/08-reinforcement-learning-basics/README.md`](./machine-learning-core/08-reinforcement-learning-basics/README.md))
- **MMU (Memory Management Unit):** Hardware unit that translates virtual addresses to physical addresses using page tables and the TLB. ([`computer-organization-and-architecture/08-virtual-memory-link-os.md`](./computer-organization-and-architecture/08-virtual-memory-link-os.md))
- **Mutex:** A mutual-exclusion locking primitive with ownership: only the thread that acquires the lock may release it. ([`operating-systems/04-synchronisation/README.md`](./operating-systems/04-synchronisation/README.md))
- **MVCC (Multi-Version Concurrency Control):** A database technique maintaining multiple row versions so readers do not block writers and writers do not block readers. ([`dbms/04-transactions-and-concurrency/README.md`](./dbms/04-transactions-and-concurrency/README.md))

## N

- **NAT (Network Address Translation):** Rewriting private source IP/port tuples to public ones at a router/gateway to conserve IPv4 addresses. ([`computer-networks/02-network-layer/02-nat-and-private-addresses.md`](./computer-networks/02-network-layer/02-nat-and-private-addresses.md))
- **NIST CSF 2.0:** Cybersecurity Framework defining six core functions: Govern, Identify, Protect, Detect, Respond, Recover. ([`cyber-security/09-governance-and-law/README.md`](./cyber-security/09-governance-and-law/README.md))
- **NP-Complete:** Problems in NP to which every other problem in NP can be reduced in polynomial time. ([`theory-of-computation-and-compilers/03-complexity-classes-p-np.md`](./theory-of-computation-and-compilers/03-complexity-classes-p-np.md))

## O

- **OAuth 2.0 & OIDC:** OAuth 2.0 is an authorization delegation framework; OpenID Connect (OIDC) is an authentication identity layer built on top of OAuth 2.0 using ID tokens. ([`cyber-security/02-identity-and-access/README.md`](./cyber-security/02-identity-and-access/README.md))
- **OSPF (Open Shortest Path First):** A link-state interior gateway routing protocol using Dijkstra's shortest-path-first algorithm. ([`computer-networks/02-network-layer/07-rip-ospf-bgp.md`](./computer-networks/02-network-layer/07-rip-ospf-bgp.md))
- **OWASP Top 10:2025:** The industry-standard awareness list of the 10 most critical web application security risks (headed by `A01:2025` Broken Access Control). ([`cyber-security/03-web-security/README.md`](./cyber-security/03-web-security/README.md))

## P

- **PACELC Theorem:** Extends CAP: if Partitioned (P), trade off Availability (A) vs. Consistency (C); Else (E), trade off Latency (L) vs. Consistency (C). ([`system-design-fundamentals/04-cap-and-consistency.md`](./system-design-fundamentals/04-cap-and-consistency.md))
- **Page Fault:** A hardware trap raised when a process accesses a virtual memory page not currently mapped in physical RAM. ([`operating-systems/06-memory-management/README.md`](./operating-systems/06-memory-management/README.md))
- **PCA (Principal Component Analysis):** An unsupervised linear dimensionality reduction technique projecting data onto orthogonal axes of maximum variance. ([`machine-learning-core/03-unsupervised/README.md`](./machine-learning-core/03-unsupervised/README.md))
- **Polymorphism:** The ability of different object types to respond to the same interface/message—resolved statically (overloading) or dynamically via vtable (overriding). ([`oop/05-method-overloading-vs-overriding.md`](./oop/05-method-overloading-vs-overriding.md))
- **PQC (Post-Quantum Cryptography):** Cryptographic algorithms (NIST FIPS 203 ML-KEM, FIPS 204 ML-DSA, FIPS 205 SLH-DSA) designed to resist quantum computer attacks. ([`cyber-security/01-cryptography/README.md`](./cyber-security/01-cryptography/README.md))

## Q

- **QUIC:** A UDP-based, multiplexed, encrypted transport protocol (RFC 9000) integrating TLS 1.3 and eliminating TCP head-of-line blocking. ([`computer-networks/03-transport-layer/README.md`](./computer-networks/03-transport-layer/README.md))
- **Quorum ($W + R > N$):** A distributed replication rule ensuring read quorums ($R$) and write quorums ($W$) overlap on at least one up-to-date node out of $N$ replicas. ([`system-design-fundamentals/04-cap-and-consistency.md`](./system-design-fundamentals/04-cap-and-consistency.md))

## R

- **RAG (Retrieval-Augmented Generation):** Grounding an LLM's output by retrieving relevant external documents from a vector/keyword index at inference time. ([`machine-learning-core/07-nlp-cv-genai-overview/README.md`](./machine-learning-core/07-nlp-cv-genai-overview/README.md))
- **RAII (Resource Acquisition Is Initialization):** Binding resource lifetime (memory, file handles, locks) to object scope so destructors deterministically release them. ([`oop/08-object-lifecycle-and-memory.md`](./oop/08-object-lifecycle-and-memory.md))
- **Rate Limiting:** Controlling request traffic to protect services from abuse or overload using token bucket, leaky bucket, or sliding window algorithms. ([`system-design-fundamentals/07-rate-limiting.md`](./system-design-fundamentals/07-rate-limiting.md))
- **Regularisation (L1/L2):** Adding a penalty term ($\lambda \sum |w_i|$ or $\lambda \sum w_i^2$) to the loss function to prevent overfitting and shrink model weights. ([`machine-learning-core/05-optimisation/README.md`](./machine-learning-core/05-optimisation/README.md))
- **RISC vs. CISC:** CPU ISA philosophies: RISC favors fixed-length load-store instructions and pipelining; CISC favors complex variable-length instructions. ([`computer-organization-and-architecture/05-risc-vs-cisc.md`](./computer-organization-and-architecture/05-risc-vs-cisc.md))
- **ROC-AUC:** Area Under the Receiver Operating Characteristic curve (TPR vs. FPR across thresholds), measuring ranking quality independent of a single cutoff. ([`machine-learning-core/04-evaluation/README.md`](./machine-learning-core/04-evaluation/README.md))

## S

- **Semaphore:** A signaling/synchronization integer counter supporting atomic `wait` ($P$) and `signal` ($V$) operations without strict thread ownership. ([`operating-systems/04-synchronisation/README.md`](./operating-systems/04-synchronisation/README.md))
- **Serialisability:** Correctness criterion for concurrent database schedules requiring equivalence to some serial execution order (conflict or view serialisable). ([`dbms/04-transactions-and-concurrency/README.md`](./dbms/04-transactions-and-concurrency/README.md))
- **Sharding:** Horizontal partitioning of a database across independent machines by a shard key to scale storage and write throughput. ([`system-design-fundamentals/03-databases-at-scale.md`](./system-design-fundamentals/03-databases-at-scale.md))
- **SSA (Static Single Assignment):** An intermediate representation where every variable is assigned exactly once, simplifying compiler data-flow optimizations. ([`theory-of-computation-and-compilers/08-intermediate-code-and-optimisation.md`](./theory-of-computation-and-compilers/08-intermediate-code-and-optimisation.md))
- **SSRF (Server-Side Request Forgery):** A vulnerability (merged into OWASP `A01:2025`) where an attacker induces a server to make HTTP/network requests to unintended internal destinations. ([`cyber-security/03-web-security/README.md`](./cyber-security/03-web-security/README.md))

## T

- **TCP (Transmission Control Protocol):** Connection-oriented, reliable, byte-stream transport protocol (RFC 9293) providing flow control, congestion control, and ordered delivery. ([`computer-networks/03-transport-layer/02-tcp-segment-and-header.md`](./computer-networks/03-transport-layer/02-tcp-segment-and-header.md))
- **Technical Debt:** The implied cost of future rework caused by choosing an expedient or suboptimal implementation now instead of a cleaner design. ([`software-engineering/09-maintenance-and-technical-debt.md`](./software-engineering/09-maintenance-and-technical-debt.md))
- **Thrashing:** Severe OS performance degradation when a process spends more time paging data between RAM and disk than executing instructions. ([`operating-systems/06-memory-management/README.md`](./operating-systems/06-memory-management/README.md))
- **TLB (Translation Lookaside Buffer):** A fast hardware cache inside the MMU storing recent virtual-to-physical page translations. ([`operating-systems/06-memory-management/README.md`](./operating-systems/06-memory-management/README.md))
- **TLS 1.3:** Cryptographic transport security protocol (RFC 8446) featuring a 1-RTT handshake, forward secrecy via ephemeral key exchange, and removal of legacy weak ciphers. ([`computer-networks/05-network-security/README.md`](./computer-networks/05-network-security/README.md))
- **Topological Sort:** A linear ordering of vertices in a Directed Acyclic Graph (DAG) such that for every edge $u \rightarrow v$, $u$ appears before $v$. ([`dsa-concepts/04-graphs-and-traversals.md`](./dsa-concepts/04-graphs-and-traversals.md))
- **Transformer:** A deep learning architecture relying on self-attention mechanisms rather than recurrence to model sequence dependencies in parallel. ([`machine-learning-core/07-nlp-cv-genai-overview/README.md`](./machine-learning-core/07-nlp-cv-genai-overview/README.md))
- **Two-Phase Locking (2PL):** A concurrency protocol where transactions acquire all locks in a growing phase before releasing any in a shrinking phase, guaranteeing conflict serialisability. ([`dbms/04-transactions-and-concurrency/README.md`](./dbms/04-transactions-and-concurrency/README.md))

## U

- **UDP (User Datagram Protocol):** A minimal, connectionless, unreliable transport protocol offering low-overhead datagram delivery without handshake or congestion control. ([`computer-networks/03-transport-layer/01-udp.md`](./computer-networks/03-transport-layer/01-udp.md))
- **Union-Find (Disjoint Set Union):** A data structure supporting near-$O(1)$ amortized `find` and `union` operations using path compression and union by rank. ([`dsa-concepts/04-graphs-and-traversals.md`](./dsa-concepts/04-graphs-and-traversals.md))

## V

- **Virtual Memory:** An OS + MMU abstraction giving each process an isolated, contiguous virtual address space backed by physical RAM and disk swap. ([`operating-systems/06-memory-management/README.md`](./operating-systems/06-memory-management/README.md))
- **VLSM (Variable Length Subnet Masking):** Subnetting a network into differently sized subnetworks to match host requirements without wasting IP addresses. ([`computer-networks/02-network-layer/01-subnetting-and-vlsm.md`](./computer-networks/02-network-layer/01-subnetting-and-vlsm.md))

## W

- **WAL (Write-Ahead Logging):** A durability technique where all modifications are written to an append-only log on stable storage before updating database pages in place. ([`dbms/05-recovery/README.md`](./dbms/05-recovery/README.md))

## Z

- **Zero Trust:** A security architecture model ("never trust, always verify") requiring continuous authentication, authorization, and least-privilege checks regardless of network location. ([`cyber-security/00-foundations/README.md`](./cyber-security/00-foundations/README.md))
