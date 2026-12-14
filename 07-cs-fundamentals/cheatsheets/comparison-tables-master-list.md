# Comparison Tables Master List

> **Summary:** Side-by-side comparison tables for the 12 highest-frequency CS fundamentals interview contrasts.

---

## Table of Contents

1. [Process vs Thread](#1-process-vs-thread)
2. [Mutex vs Semaphore vs Spinlock](#2-mutex-vs-semaphore-vs-spinlock)
3. [TCP vs UDP](#3-tcp-vs-udp)
4. [HTTP/1.1 vs HTTP/2 vs HTTP/3](#4-http11-vs-http2-vs-http3)
5. [SQL vs NoSQL](#5-sql-vs-nosql)
6. [B-Tree (B+ Tree) vs LSM-Tree](#6-b-tree-b-tree-vs-lsm-tree)
7. [SQL Transaction Isolation Levels](#7-sql-transaction-isolation-levels)
8. [Symmetric vs Asymmetric vs Hashing](#8-symmetric-vs-asymmetric-vs-hashing)
9. [Supervised vs Unsupervised vs Reinforcement Learning](#9-supervised-vs-unsupervised-vs-reinforcement-learning)
10. [Abstract Class vs Interface](#10-abstract-class-vs-interface)
11. [Git Merge vs Git Rebase](#11-git-merge-vs-git-rebase)
12. [REST vs GraphQL vs gRPC](#12-rest-vs-graphql-vs-grpc)

---

## 1. Process vs Thread

| Dimension | Process | Thread |
| :--- | :--- | :--- |
| **Address Space** | Isolated virtual address space | Shares process address space (code, heap, globals, FDs) |
| **Private State** | Own PCB, page table, heap, stack, FDs | Own TCB, stack, registers, program counter, `errno` |
| **Creation / Context Switch** | Heavyweight (TLB flush / page-table switch) | Lightweight (same page table; no TLB flush) |
| **Communication (IPC)** | Requires explicit IPC (pipes, sockets, shared memory) | Direct via shared memory (requires synchronisation) |
| **Fault Isolation** | Crash stays isolated to the process | Unhandled exception/segfault can crash entire process |

---

## 2. Mutex vs Semaphore vs Spinlock

| Dimension | Mutex | Semaphore | Spinlock |
| :--- | :--- | :--- | :--- |
| **Purpose** | Mutual exclusion (binary ownership) | Signalling or counting access to $N$ resources | Mutual exclusion for ultra-short critical sections |
| **Ownership** | Owned by locking thread (only owner unlocks) | No ownership (any thread can `post`/`signal`) | Held by CPU/thread (must release on same core/context) |
| **Waiting Behaviour** | Sleeps / blocks (OS deschedules thread) | Sleeps / blocks when count reaches `0` | Busy-waits in a tight loop (burns CPU cycles) |
| **Best Use Case** | Protecting shared state across user/kernel threads | Producer-consumer queues, rate/resource pools | Short kernel critical sections on multi-core (SMP) |
| **Deadlock / Starvation Risk** | Priority inversion (mitigated by priority inheritance) | Missed signals or resource leaks if unbalanced | Deadlocks on single-core if interrupts/preemption off |

---

## 3. TCP vs UDP

| Dimension | TCP (RFC 9293) | UDP (RFC 768) |
| :--- | :--- | :--- |
| **Connection Model** | Connection-oriented (3-way handshake, 4-way teardown) | Connectionless (stateless datagrams) |
| **Delivery Guarantee** | Reliable, ordered, deduplicated byte stream | Best-effort, unordered, no retransmission |
| **Header Overhead** | 20 bytes minimum (up to 60 B with options) | 8 bytes fixed |
| **Flow & Congestion Control** | Yes (rwnd + cwnd: Slow Start, AIMD, etc.) | None at transport layer (app-managed if needed) |
| **Typical Use Cases** | HTTP/1.1, HTTP/2, SSH, SMTP, database connections | DNS queries, QUIC (HTTP/3), VoIP, live streaming, gaming |

---

## 4. HTTP/1.1 vs HTTP/2 vs HTTP/3

| Dimension | HTTP/1.1 (RFC 9110 / 9112) | HTTP/2 (RFC 9113) | HTTP/3 (RFC 9114) |
| :--- | :--- | :--- | :--- |
| **Transport Protocol** | TCP | TCP (typically + TLS 1.2/1.3) | QUIC (RFC 9000) over UDP + TLS 1.3 (RFC 8446) |
| **Wire Format** | Plain text | Binary framing | Binary framing |
| **Multiplexing** | No (1 req/resp at a time per TCP conn; pipelining broken) | Yes (multiple streams over 1 TCP connection) | Yes (independent QUIC streams) |
| **Head-of-Line (HoL) Blocking** | App-layer + TCP-layer HoL blocking | App-layer solved; **TCP-layer HoL blocking remains** | **Eliminated** at both app and transport layers |
| **Header Compression** | None (repeated verbose headers) | HPACK | QPACK (out-of-order resilient) |
| **Handshake Latency** | TCP (1 RTT) + TLS 1.3 (1 RTT) = 2 RTT | TCP + TLS 1.3 = 2 RTT | QUIC + TLS 1.3 combined = **1 RTT** (0-RTT resumption) |

---

## 5. SQL vs NoSQL

| Dimension | SQL (Relational DBMS) | NoSQL (Document, KV, Wide-Column, Graph) |
| :--- | :--- | :--- |
| **Data Model** | Normalised tables with rows and columns | Flexible: JSON documents, key-value, column families, graphs |
| **Schema** | Schema-on-write (strict) | Schema-on-read (flexible/dynamic) |
| **Transactions** | Full ACID by default | Often BASE / eventual consistency (some support ACID) |
| **Scaling Pattern** | Primarily vertical; horizontal via sharding/read replicas | Designed for horizontal scale-out & partitioning |
| **Joins & Queries** | Rich ad-hoc `JOIN`s and declarative SQL | Denormalised / pre-joined; optimised for known access paths |

---

## 6. B-Tree (B+ Tree) vs LSM-Tree

| Dimension | B+ Tree | LSM-Tree (Log-Structured Merge-Tree) |
| :--- | :--- | :--- |
| **Write Path** | In-place page updates (random disk I/O + WAL) | Append to MemTable + WAL, sequential SSTable flush |
| **Read Path** | Predictable $O(\log_B N)$ tree traversal | Checks MemTable + multiple SSTables (aided by Bloom filters) |
| **Write Amplification** | Higher (whole 4–16 KB page rewritten for small change) | Lower on ingest; compaction causes background write amp |
| **Space Amplification** | Internal page fragmentation (~30–50% overhead) | Lower until compaction; temporary spikes during compaction |
| **Best Workload** | Read-heavy / balanced OLTP (PostgreSQL, MySQL InnoDB) | Write-heavy ingest, time-series (RocksDB, Cassandra, LevelDB) |

---

## 7. SQL Transaction Isolation Levels

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Typical Implementation Note |
| :--- | :--- | :--- | :--- | :--- |
| **Read Uncommitted** | Possible | Possible | Possible | PostgreSQL treats this as Read Committed |
| **Read Committed** | Prevented | Possible | Possible | **PostgreSQL default** (fresh MVCC snapshot per statement) |
| **Repeatable Read** | Prevented | Prevented | Possible (SQL std) / Prevented (InnoDB) | **MySQL InnoDB default** (MVCC + Next-Key Locks) |
| **Serializable** | Prevented | Prevented | Prevented | Strict 2PL or Serializable Snapshot Isolation (SSI) |

---

## 8. Symmetric vs Asymmetric vs Hashing

| Dimension | Symmetric Encryption | Asymmetric Encryption | Cryptographic Hashing |
| :--- | :--- | :--- | :--- |
| **Keys Used** | Single shared secret key | Key pair (public key + private key) | Keyless (or secret key for HMAC) |
| **Reversibility** | Reversible (decrypt with same key) | Reversible (decrypt with private key) | One-way (preimage resistant) |
| **Speed** | Very fast (hardware AES-NI) | Slow ($100\times$–$1000\times$ slower) | Very fast (passwords need slow KDFs like Argon2id) |
| **Primary Use** | Bulk data confidentiality & integrity (AES-GCM) | Key exchange (ECDH, ML-KEM), signatures (ECDSA, ML-DSA) | Integrity checks (SHA-256), password storage (Argon2id) |

---

## 9. Supervised vs Unsupervised vs Reinforcement Learning

| Dimension | Supervised Learning | Unsupervised Learning | Reinforcement Learning (RL) |
| :--- | :--- | :--- | :--- |
| **Training Signal** | Labelled pairs $(x_i, y_i)$ | Unlabelled inputs $x_i$ only | Scalar reward $r_t$ from environment interaction |
| **Goal** | Predict target $y$ accurately | Discover hidden structure / clusters / compression | Learn policy $\pi(a \mid s)$ maximising cumulative return |
| **Feedback Loop** | Immediate ground-truth error | No ground-truth labels | Delayed, sequential feedback (credit assignment) |
| **Examples** | Linear/Logistic Regression, XGBoost, ResNet | K-Means, DBSCAN, PCA, Autoencoders | Q-Learning, PPO, AlphaZero, RLHF |

---

## 10. Abstract Class vs Interface

| Dimension | Abstract Class | Interface |
| :--- | :--- | :--- |
| **Purpose** | Share partial implementation & state among closely related classes (`is-a`) | Define a behavioural capability contract (`can-do`) |
| **State / Fields** | Can hold mutable instance fields and constructors | Stateless (constants only; no instance state) |
| **Inheritance** | Single inheritance (in Java/C#/etc.) | A class can implement multiple interfaces |
| **Methods** | Abstract + concrete methods + access modifiers | Abstract methods (plus `default`/static helpers in modern langs) |

---

## 11. Git Merge vs Git Rebase

| Dimension | `git merge` | `git rebase` |
| :--- | :--- | :--- |
| **History Shape** | Non-linear; preserves branch topology with merge commit | Linear; replays commits onto target branch tip |
| **Commit Hashes** | Existing commits remain unchanged | Rewrites commit hashes for replayed commits |
| **Conflict Resolution** | Resolved once in the merge commit | Resolved per replayed commit if conflicts occur |
| **Golden Rule** | Safe on shared/public branches | **Never rebase shared branches** others have pulled |

---

## 12. REST vs GraphQL vs gRPC

| Dimension | REST | GraphQL | gRPC |
| :--- | :--- | :--- | :--- |
| **Transport & Format** | HTTP/1.1 or HTTP/2 + JSON | HTTP + JSON (single `/graphql` endpoint) | HTTP/2 + Protocol Buffers (binary) |
| **Contract** | OpenAPI / Swagger (optional) | Strongly typed SDL schema | Strict `.proto` IDL schema |
| **Over/Under-fetching** | Common (fixed endpoint payloads) | Solved (client requests exact fields) | Fixed RPC response messages |
| **Caching** | Native HTTP caching (`GET`, `ETag`, CDN) | Harder (mostly `POST`; needs client cache) | Custom / app-level |
| **Best Use Case** | Public APIs, CRUD resources, cacheable reads | Complex/nested UI data aggregation | Internal microservice-to-microservice RPC, streaming |

---

**Navigation:** [Previous: Formulas & Numericals Quick Reference](./formulas-and-numericals-quick-reference.md) | [Module Index](./README.md) | [Next: Port Numbers & Protocol Table](./port-numbers-and-protocol-table.md)
