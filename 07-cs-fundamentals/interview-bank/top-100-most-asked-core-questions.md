# Top 100 Most-Asked Core CS Interview Questions

> **Summary:** 100 graded core interview questions across all 11 CS subjects (`[editorial judgement]` importance ratings; no fabricated company-frequency statistics).

> **Note on Ratings:** Difficulty (`[Basic]`, `[Intermediate]`, `[Advanced]`) and importance ratings (`Core`, `Common`, `Advanced`) reflect `[editorial judgement]` of foundational interview value, not empirical company-specific frequency data.

## Table of Contents
- [1. Database Management Systems (1–11)](#1-database-management-systems-111)
- [2. Operating Systems (12–22)](#2-operating-systems-1222)
- [3. Computer Networks (23–33)](#3-computer-networks-2333)
- [4. Cyber Security (34–42)](#4-cyber-security-3442)
- [5. Object-Oriented Programming (43–51)](#5-object-oriented-programming-4351)
- [6. Machine Learning Core (52–59)](#6-machine-learning-core-5259)
- [7. Computer Organization & Architecture (60–67)](#7-computer-organization--architecture-6067)
- [8. Software Engineering (68–74)](#8-software-engineering-6874)
- [9. Theory of Computation & Compilers (75–81)](#9-theory-of-computation--compilers-7581)
- [10. Data Structures & Algorithms Concepts (82–91)](#10-data-structures--algorithms-concepts-8291)
- [11. System Design Fundamentals (92–100)](#11-system-design-fundamentals-92100)

---

## 1. Database Management Systems (1–11)

<details>
<summary>1. [Basic] [Core — editorial judgement] Explain ACID properties with a concrete bank-transfer example.</summary>

- **Concise Answer:** ACID guarantees reliable transactions: **Atomicity** (all steps succeed or all roll back), **Consistency** (database invariants hold before and after), **Isolation** (concurrent transactions do not corrupt each other), and **Durability** (committed data survives crashes).
- **Go Deeper:** In a $100 transfer from A to B: Atomicity ensures debiting A without crediting B never persists; Consistency preserves total balance and non-negative constraints; Isolation prevents another reader from seeing money missing mid-transfer; Durability ensures the commit survives a power loss via Write-Ahead Logging (WAL).
- **Likely Follow-Up:** *Which ACID property is implemented by undo/redo logs?* -> Atomicity uses undo logs (rollback); Durability uses redo/WAL logs.
- **Common Trap:** Confusing ACID "Consistency" (application/schema invariants) with CAP "Consistency" (linearizability across replicas).
</details>

<details>
<summary>2. [Intermediate] [Core — editorial judgement] What are the four SQL isolation levels, and which anomalies does each prevent?</summary>

- **Concise Answer:** From weakest to strongest: `READ UNCOMMITTED` (allows dirty reads), `READ COMMITTED` (prevents dirty reads), `REPEATABLE READ` (prevents non-repeatable reads), and `SERIALIZABLE` (prevents phantom reads and write skew).
- **Go Deeper:** In PostgreSQL, `REPEATABLE READ` uses snapshot isolation and actually prevents phantom reads too, though it still allows write skew (unlike `SERIALIZABLE` SSI). In MySQL InnoDB, `REPEATABLE READ` uses gap/next-key locks for locking reads to prevent phantoms.
- **Likely Follow-Up:** *What is the difference between a non-repeatable read and a phantom read?* -> Non-repeatable read sees an existing row's value change; phantom read sees new rows appear or disappear in a range predicate.
- **Common Trap:** Assuming all databases implement `REPEATABLE READ` identically.
</details>

<details>
<summary>3. [Intermediate] [Core — editorial judgement] How does a B+ tree index work, and why do databases prefer it over a B-tree or hash index?</summary>

- **Concise Answer:** A B+ tree stores routing keys in internal nodes and all data pointers (or rows) in doubly linked leaf nodes, giving high fan-out (3–4 levels for millions of rows) and fast sequential range scans.
- **Go Deeper:** Unlike a B-tree (which stores data pointers in internal nodes too, reducing fan-out), a B+ tree packs more keys per internal page, reducing tree height and disk I/O. Unlike hash indexes, B+ trees preserve key order for `<`, `>`, `BETWEEN`, and `ORDER BY`.
- **Likely Follow-Up:** *When would a hash index outperform a B+ tree?* -> Pure equality (`=`) lookups on very large keys in memory-resident workloads.
- **Common Trap:** Claiming B+ trees make writes faster—indexes actually slow down `INSERT`/`UPDATE`/`DELETE` due to index maintenance.
</details>

<details>
<summary>4. [Intermediate] [Core — editorial judgement] What is the difference between a clustered and a non-clustered index?</summary>

- **Concise Answer:** A clustered index dictates the physical sort order of the table's rows on disk (at most one per table), whereas a non-clustered index stores sorted keys separately with pointers (row ID or primary key) to the base table.
- **Go Deeper:** In MySQL InnoDB, the primary key is the clustered index, and secondary indexes store the primary key as their pointer (causing a double lookup unless the query is covered). In PostgreSQL, tables are unordered heaps and all indexes are non-clustered (unless reordered once via `CLUSTER`).
- **Likely Follow-Up:** *Why are random UUIDv4 primary keys bad for clustered indexes?* -> Random inserts cause frequent B+ tree page splits and poor buffer-pool locality; sequential/time-ordered IDs (like UUIDv7 or `BIGSERIAL`) append cleanly.
- **Common Trap:** Thinking you can have multiple clustered indexes on one table.
</details>

<details>
<summary>5. [Intermediate] [Core — editorial judgement] Explain the leftmost prefix rule for composite indexes.</summary>

- **Concise Answer:** A composite index on `(a, b, c)` can efficiently satisfy queries filtering on `(a)`, `(a, b)`, or `(a, b, c)`, because entries are sorted hierarchically by `a`, then `b`, then `c`.
- **Go Deeper:** A query filtering only on `(b)` or `(c)` cannot use the sorted prefix directly without scanning the whole index. Also, a range filter on `a` (`a > 10`) stops further equality index narrowing on `b` in standard B+ tree traversal, though `b` can still be filtered in the index.
- **Likely Follow-Up:** *How should you order columns in a composite index `(status, created_at)` vs `(created_at, status)`?* -> Put equality columns (`status = 'OPEN'`) before range columns (`created_at > ...`).
- **Common Trap:** Creating separate single-column indexes on `a` and `b` expecting the same speed as a composite index `(a, b)`.
</details>

<details>
<summary>6. [Intermediate] [Core — editorial judgement] How does MVCC (Multi-Version Concurrency Control) let readers and writers run concurrently?</summary>

- **Concise Answer:** MVCC keeps multiple timestamped versions of each row so readers read a consistent historical snapshot without acquiring read locks, while writers create new row versions without blocking readers.
- **Go Deeper:** In PostgreSQL, each tuple stores `xmin` (creating transaction ID) and `xmax` (deleting/updating transaction ID); a transaction's snapshot defines which IDs are visible. In InnoDB, old versions live in the undo log. Dead versions must later be reclaimed (`VACUUM` / purge).
- **Likely Follow-Up:** *What happens if a long-running analytics query stays open for hours on an MVCC database?* -> It pins the oldest active snapshot, preventing `VACUUM`/purge from reclaiming dead row versions and causing table bloat.
- **Common Trap:** Thinking MVCC eliminates write-write locks—two writers updating the same row still serialize via row locks.
</details>

<details>
<summary>7. [Basic] [Core — editorial judgement] Explain 1NF, 2NF, 3NF, and BCNF—and when you intentionally denormalize.</summary>

- **Concise Answer:** 1NF requires atomic values; 2NF removes partial dependencies on a composite key; 3NF removes transitive dependencies; BCNF requires every determinant to be a candidate key.
- **Go Deeper:** Normalization eliminates update, insert, and delete anomalies and minimizes redundant storage. You intentionally denormalize (e.g., storing `order_total` or `author_name` on a read-heavy feed) when join latency dominates and you can tolerate or manage redundant writes.
- **Likely Follow-Up:** *Does 3NF always imply BCNF?* -> No; a table with overlapping composite candidate keys can be in 3NF while violating BCNF.
- **Common Trap:** Denormalizing prematurely before measuring whether joins are actually a bottleneck.
</details>

<details>
<summary>8. [Basic] [Common — editorial judgement] Compare `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, and `FULL OUTER JOIN`.</summary>

- **Concise Answer:** `INNER JOIN` returns only matching pairs; `LEFT JOIN` keeps all left rows (padding `NULL`s on the right when unmatched); `RIGHT JOIN` keeps all right rows; `FULL OUTER JOIN` keeps all rows from both sides.
- **Go Deeper:** A common pitfall with `LEFT JOIN` is placing a filter on the right table in the `WHERE` clause (`WHERE r.status = 'ACTIVE'`), which discards the `NULL`-padded rows and silently turns it into an `INNER JOIN`. Put right-table filters in the `ON` clause instead.
- **Likely Follow-Up:** *How do you find rows in Table A that have no match in Table B?* -> `LEFT JOIN B ... WHERE B.id IS NULL` (or `NOT EXISTS`).
- **Common Trap:** Filtering the nullable side of a `LEFT JOIN` inside `WHERE` instead of `ON`.
</details>

<details>
<summary>9. [Intermediate] [Common — editorial judgement] What is Write-Ahead Logging (WAL) and checkpointing?</summary>

- **Concise Answer:** WAL requires all modifications to be written sequentially to an append-only log on disk *before* dirty data pages are flushed, ensuring crash recovery without random-write overhead on every commit.
- **Go Deeper:** Sequential log appends are much faster than flushing scattered 8KB/16KB B+ tree pages. Checkpointing periodically flushes dirty pages from the buffer pool to disk and records a checkpoint LSN so crash recovery only replays WAL records after the last checkpoint.
- **Likely Follow-Up:** *How does WAL also enable replication?* -> Primary servers stream WAL/binlog records to read replicas, which replay them to stay in sync.
- **Common Trap:** Thinking every `COMMIT` immediately writes all modified table pages to their final disk locations.
</details>

<details>
<summary>10. [Intermediate] [Common — editorial judgement] Compare optimistic vs pessimistic locking.</summary>

- **Concise Answer:** Pessimistic locking locks rows upfront (`SELECT ... FOR UPDATE`) to block conflicting writers; optimistic locking reads without locking and verifies a `version` or timestamp at `UPDATE` time, retrying on conflict.
- **Go Deeper:** Pessimistic locking avoids wasted work under high contention but risks deadlocks and holds DB locks across application logic. Optimistic locking scales well for low-contention reads/edits (like web forms) and never holds DB locks across user think-time.
- **Likely Follow-Up:** *What happens if optimistic locking is used on a hot inventory counter during a flash sale?* -> High retry storms; pessimistic locking or atomic `UPDATE stock = stock - 1 WHERE stock > 0` is better.
- **Common Trap:** Using optimistic locking without a retry or conflict-handling path.
</details>

<details>
<summary>11. [Advanced] [Common — editorial judgement] How do you interpret `EXPLAIN ANALYZE` output to diagnose a slow query?</summary>

- **Concise Answer:** Compare **estimated vs actual rows** (large mismatches signal stale stats), look for **Sequential Scans** on large tables, **Nested Loop** joins over large inputs, and **Disk Sort/Hash** spills.
- **Go Deeper:** Inspect the deepest/most expensive nodes first: check `actual time` (per-loop × `loops`), `rows`, `Buffers: shared hit/read`, and `Filter` rows removed. Adding an index, rewriting non-SARGable predicates (e.g., `WHERE YEAR(created_at) = 2026` -> range), or running `ANALYZE` often fixes the plan.
- **Likely Follow-Up:** *What makes a predicate "SARGable"?* -> Search ARGument-able: column is not wrapped in a function or expression so the index can be searched directly.
- **Common Trap:** Looking only at `EXPLAIN` cost units without checking `EXPLAIN ANALYZE` actual row counts and loop multipliers.
</details>

---

## 2. Operating Systems (12–22)

<details>
<summary>12. [Basic] [Core — editorial judgement] Compare a process and a thread—what is shared and what is private?</summary>

- **Concise Answer:** A process is an isolated execution environment with its own virtual address space and file descriptors; threads within the same process share code, heap, globals, and FDs while keeping private stacks, registers, and program counters.
- **Go Deeper:** Process creation (`fork`) and IPC (pipes, sockets, shared memory) are heavier than thread creation and shared-memory communication, though processes provide fault and memory isolation (one crashing process doesn't corrupt another's heap).
- **Likely Follow-Up:** *Do threads share `errno` or thread-local storage?* -> No; modern C/POSIX runtimes make `errno` thread-local, and TLS (`thread_local`) gives per-thread variables.
- **Common Trap:** Saying threads share stacks—each thread must have its own call stack.
</details>

<details>
<summary>13. [Intermediate] [Core — editorial judgement] What happens during a context switch, and why is switching processes costlier than switching threads?</summary>

- **Concise Answer:** The OS saves the current CPU registers, stack pointer, and program counter to the PCB/TCB and restores the next task's state; switching processes also changes the virtual address space (page table pointer), invalidating/flushing TLB entries (unless tagged via ASID/PCID).
- **Go Deeper:** Beyond direct register save/restore (~microseconds), the hidden cost is **cache and TLB cold-start** (indirect cost) when the newly scheduled task's working set isn't in L1/L2 caches.
- **Likely Follow-Up:** *What is the difference between voluntary and involuntary context switches?* -> Voluntary happens when a task blocks on I/O or a lock; involuntary happens when the scheduler preempts a task whose time quantum expired.
- **Common Trap:** Thinking context switch cost is only the few nanoseconds of saving registers.
</details>

<details>
<summary>14. [Basic] [Core — editorial judgement] Explain virtual memory and how virtual addresses map to physical RAM.</summary>

- **Concise Answer:** Virtual memory gives each process an isolated, contiguous-looking address space; the MMU translates virtual pages to physical frames at runtime using OS-managed multi-level page tables cached in the TLB.
- **Go Deeper:** Multi-level page tables (e.g., 4-level on x86-64) avoid allocating gigabytes of contiguous page-table memory for sparse address spaces. Benefits include process isolation, memory overcommitment/swapping, shared libraries (mapping one physical frame into many processes), and copy-on-write.
- **Likely Follow-Up:** *If a 4-level page table requires 4 memory reads per lookup, why isn't memory 5x slower?* -> The hardware **TLB** caches recent translations with >99% hit rates.
- **Common Trap:** Confusing virtual memory with "swap space on disk"—virtual memory exists even with swap disabled.
</details>

<details>
<summary>15. [Intermediate] [Core — editorial judgement] Walk through the exact sequence of a page fault (minor vs major vs invalid).</summary>

- **Concise Answer:** When a process accesses an unmapped virtual page, the MMU raises a page fault trap; the OS checks if the access is valid—if yes, it maps a zeroed/cached frame (minor) or reads from disk (major), updates the PTE, and retries the instruction; if illegal, it sends `SIGSEGV`.
- **Go Deeper:** A **minor (soft) page fault** occurs when the page is already in RAM (e.g., CoW page, shared library, or newly touched `mmap` page) and only needs a PTE update. A **major (hard) page fault** requires disk I/O (swap-in or file-backed page read), costing milliseconds instead of microseconds.
- **Likely Follow-Up:** *How does Copy-on-Write (CoW) `fork()` trigger minor page faults?* -> Both parent and child pages are marked read-only; the first write traps, and the kernel copies the 4KB page and marks it writable.
- **Common Trap:** Assuming every page fault involves slow disk I/O.
</details>

<details>
<summary>16. [Intermediate] [Core — editorial judgement] Compare mutex, binary semaphore, and condition variable.</summary>

- **Concise Answer:** A **mutex** provides mutual exclusion with strict ownership (the locking thread must unlock it); a **semaphore** is a signaling counter without ownership; a **condition variable** lets threads sleep until a shared predicate becomes true while atomically releasing a mutex.
- **Go Deeper:** Condition variables must always be waited on inside a `while (!condition)` loop (not `if`) to guard against **spurious wakeups** and stolen wakeups before the waiter re-acquires the mutex.
- **Likely Follow-Up:** *Why can't a mutex solve priority inversion on its own?* -> A mutex needs **priority inheritance** (boosting the low-priority holder to the high-priority waiter's level) to prevent medium-priority preemption.
- **Common Trap:** Using `if (!ready) wait()` instead of `while (!ready) wait()`.
</details>

<details>
<summary>17. [Intermediate] [Core — editorial judgement] What are the four Coffman conditions for deadlock, and how do real systems handle deadlocks?</summary>

- **Concise Answer:** Deadlock requires **Mutual Exclusion**, **Hold and Wait**, **No Preemption**, and **Circular Wait**. Real systems mostly use **prevention** (global lock ordering to break circular wait) or **detection & recovery** (databases aborting a victim transaction).
- **Go Deeper:** Breaking circular wait via a strict lock hierarchy (`lock(min(A,B))` then `lock(max(A,B))`) is the most practical prevention in application code. Banker's algorithm (avoidance) is rarely used in general OS kernels because processes don't declare max resource needs upfront.
- **Likely Follow-Up:** *How does livelock differ from deadlock?* -> In deadlock, threads are blocked/sleeping; in livelock, threads actively keep changing state (e.g., retrying and backing off in lockstep) without making progress.
- **Common Trap:** Claiming "killing one thread is deadlock prevention"—that's recovery, not prevention.
</details>

<details>
<summary>18. [Intermediate] [Common — editorial judgement] Compare CPU scheduling algorithms: FCFS, SJF/SRTF, Round Robin, and MLFQ.</summary>

- **Concise Answer:** FCFS is simple but suffers the convoy effect; SJF/SRTF minimizes average wait time but needs burst-time knowledge and risks starvation; Round Robin bounds response time via time quanta; MLFQ approximates SJF without knowing burst times by demoting CPU-bound tasks.
- **Go Deeper:** Linux's CFS/EEVDF tracks virtual runtime (`vruntime`) to give fair CPU shares while favoring interactive tasks that sleep often. Choosing a Round Robin quantum involves balancing responsiveness (too large = sluggish) against context-switch overhead (too small).
- **Likely Follow-Up:** *What is the convoy effect?* -> Short I/O-bound processes pile up behind one long CPU-bound process in FCFS, tanking I/O utilization.
- **Common Trap:** Claiming Round Robin minimizes average turnaround time—it optimizes response time/fairness, not turnaround time.
</details>

<details>
<summary>19. [Basic] [Common — editorial judgement] What is the difference between user mode and kernel mode, and how does a system call cross between them?</summary>

- **Concise Answer:** User mode restricts direct hardware and memory-mapping access, while kernel mode has full privileged access; a system call executes a trap instruction (`syscall`/`svc`) that switches CPU privilege rings, jumps to a kernel handler, and returns to user space.
- **Go Deeper:** Syscalls validate all user pointers and copy data safely across the boundary. Frequent tiny syscalls (e.g., 1-byte `read()` loops) hurt performance, which is why libraries buffer I/O (`stdio`) and modern Linux offers `io_uring` to batch syscalls.
- **Likely Follow-Up:** *Why isn't `gettimeofday()` slow on modern Linux?* -> `vDSO` maps a read-only kernel clock page into user space so time reads avoid a full syscall trap.
- **Common Trap:** Thinking every C standard library call (like `strlen` or buffered `fwrite`) immediately triggers a kernel syscall.
</details>

<details>
<summary>20. [Intermediate] [Common — editorial judgement] Explain page replacement algorithms (FIFO, Optimal, LRU, Clock) and Belady's Anomaly.</summary>

- **Concise Answer:** FIFO evicts the oldest loaded page; Optimal (Belady's) evicts the page unused longest in the future (theoretical lower bound); LRU evicts the least recently used page; Clock approximates LRU cheaply using a reference bit in a circular scan.
- **Go Deeper:** **Belady's Anomaly** is the counterintuitive phenomenon where giving FIFO *more* physical frames can cause *more* page faults; stack algorithms like LRU never suffer from it.
- **Likely Follow-Up:** *Why don't OS kernels maintain exact LRU lists on every memory read?* -> Updating a linked list on every CPU memory access would destroy performance; hardware only sets a PTE accessed bit, which Clock/2Q sweeps periodically.
- **Common Trap:** Assuming FIFO always improves when you add RAM.
</details>

<details>
<summary>21. [Intermediate] [Common — editorial judgement] Compare user-level threads (M:N / goroutines) vs kernel-level threads (1:1).</summary>

- **Concise Answer:** Kernel threads (1:1) are scheduled directly by the OS across cores and handle blocking syscalls natively, while user-level threads/coroutines (M:N) multiplex many lightweight tasks onto fewer OS threads for fast switching and tiny stacks.
- **Go Deeper:** Go's runtime uses an M:N scheduler (`G` goroutines, `M` OS threads, `P` logical processors) with non-blocking network poller integration so a goroutine waiting on I/O parks in user space without blocking an OS thread.
- **Likely Follow-Up:** *What happens in a pure user-space thread library (N:1) if one thread makes a blocking disk `read()`?* -> The entire process stalls because the kernel only sees one OS thread.
- **Common Trap:** Thinking goroutines or async/await magically parallelize CPU-bound work on a single OS thread.
</details>

<details>
<summary>22. [Basic] [Common — editorial judgement] What is an inode in Unix/Linux filesystems, and how do hard links differ from soft (symbolic) links?</summary>

- **Concise Answer:** An inode stores file metadata (permissions, size, timestamps, block pointers) separately from the filename; a hard link is another directory entry pointing to the same inode, whereas a symlink is a special file storing a target path string.
- **Go Deeper:** Deleting a file only unlinks its directory entry and decrements the inode's link count; data blocks are freed only when both link count and open FD count reach zero. Symlinks can cross filesystems and point to directories, but break ("dangling") if the target moves.
- **Likely Follow-Up:** *Why can't hard links span across different mounted filesystems?* -> Inode numbers are only unique within a single filesystem.
- **Common Trap:** Thinking a filename is stored inside the inode—filenames live in directory entries mapping name -> inode number.
</details>

---

## 3. Computer Networks (23–33)

<details>
<summary>23. [Basic] [Core — editorial judgement] Walk through the OSI 7-layer model vs the TCP/IP 4-layer model.</summary>

- **Concise Answer:** OSI defines Physical, Data Link, Network, Transport, Session, Presentation, and Application layers; TCP/IP condenses them into Link, Internet, Transport, and Application.
- **Go Deeper:** Key PDUs and protocols: Layer 2 (Frames, Ethernet/MAC, switches), Layer 3 (Packets, IP/ICMP, routers), Layer 4 (Segments/Datagrams, TCP/UDP), Layer 7 (Messages, HTTP/DNS/TLS-application). Knowing the layers lets you isolate failures systematically (L3 `ping` vs L4 `nc` vs L7 `curl`).
- **Likely Follow-Up:** *Which layer does ARP belong to?* -> Between Layer 2 and Layer 3 (maps L3 IP to L2 MAC on a local link).
- **Common Trap:** Mixing up switches (L2) and routers (L3) or thinking TCP/IP has 7 distinct runtime layers.
</details>

<details>
<summary>24. [Basic] [Core — editorial judgement] Explain the TCP 3-way handshake and 4-way teardown (`TIME_WAIT`).</summary>

- **Concise Answer:** Handshake: Client sends `SYN(seq=x)`, Server replies `SYN-ACK(seq=y, ack=x+1)`, Client sends `ACK(ack=y+1)`. Teardown: each direction closes independently (`FIN` -> `ACK`, `FIN` -> `ACK`), and the active closer enters `TIME_WAIT` for `2*MSL`.
- **Go Deeper:** A 3-way handshake is needed so *both* sides confirm sequence numbers and live reachability (a 2-way handshake cannot reject delayed duplicate `SYN`s). `TIME_WAIT` prevents old in-flight packets from being accepted by a new connection on the same 4-tuple and ensures the passive closer gets the final `ACK`.
- **Likely Follow-Up:** *What happens if a client sends a `SYN` to a closed port?* -> The OS replies with `RST` (Connection Refused) instead of `SYN-ACK`.
- **Common Trap:** Confusing `TIME_WAIT` (active closer, normal) with `CLOSE_WAIT` (passive closer app hasn't called `close()`).
</details>

<details>
<summary>25. [Intermediate] [Core — editorial judgement] How does TCP congestion control work (Slow Start, Congestion Avoidance, Fast Retransmit/Recovery)?</summary>

- **Concise Answer:** TCP probes available bandwidth by doubling `cwnd` each RTT during **Slow Start** up to `ssthresh`, then grows linearly in **Congestion Avoidance**; on 3 duplicate `ACK`s, it triggers **Fast Retransmit/Recovery** (halving `cwnd`), while a timeout resets `cwnd` to 1 MSS.
- **Go Deeper:** Modern stacks often use **CUBIC** (cubic window growth, Linux default) or **BBR** (models bottleneck bandwidth and min RTT rather than reacting solely to packet loss). Effective send window is `min(cwnd, rwnd)`.
- **Likely Follow-Up:** *Why does Slow Start actually grow exponentially?* -> "Slow" means starting from a small initial `cwnd` (e.g., 10 MSS) rather than blasting at full line rate immediately.
- **Common Trap:** Confusing `rwnd` (receiver flow control) with `cwnd` (network congestion control).
</details>

<details>
<summary>26. [Basic] [Core — editorial judgement] Compare TCP and UDP—when is UDP the right choice?</summary>

- **Concise Answer:** TCP guarantees ordered, reliable, congestion-controlled byte streams; UDP sends independent, best-effort datagrams with low overhead and no head-of-line blocking.
- **Go Deeper:** Choose UDP when low latency or custom reliability beats strict in-order delivery: DNS queries, real-time audio/video (WebRTC/RTP), online gaming state updates, and **QUIC / HTTP/3** (which implements per-stream reliability and TLS 1.3 over UDP).
- **Likely Follow-Up:** *Why does HTTP/3 run on QUIC over UDP instead of TCP?* -> To eliminate TCP-level Head-of-Line blocking across multiplexed streams and enable 0-RTT/1-RTT connection setup.
- **Common Trap:** Claiming UDP is "only for unreliable apps"—QUIC proves you can build reliability on top of UDP without TCP's kernel constraints.
</details>

<details>
<summary>27. [Basic] [Core — editorial judgement] What happens step-by-step when you type `https://example.com` into a browser?</summary>

- **Concise Answer:** Browser checks DNS cache (then OS -> recursive resolver -> root/TLD/authoritative DNS), opens a TCP connection (3-way handshake), negotiates TLS (authenticates cert + derives symmetric keys), sends HTTP `GET`, and parses/renders the HTML/CSS/JS response.
- **Go Deeper:** Performance optimizations along the path include HSTS preload (skips HTTP->HTTPS redirect), TLS 1.3 1-RTT/0-RTT resumption, HTTP/2 stream multiplexing, and CDN edge termination close to the user.
- **Likely Follow-Up:** *Why does DNS primarily use UDP port 53 instead of TCP?* -> Most queries/responses fit in one packet, avoiding TCP's 3-way handshake overhead (though DNS falls back to TCP for large responses or zone transfers).
- **Common Trap:** Forgetting TLS negotiation or assuming the browser talks directly to the authoritative DNS server.
</details>

<details>
<summary>28. [Intermediate] [Core — editorial judgement] Explain the TLS 1.3 handshake and how it improves over TLS 1.2.</summary>

- **Concise Answer:** TLS 1.3 completes key exchange and server authentication in **1-RTT** (vs 2-RTT in TLS 1.2) by sending the client's ECDHE key share in `ClientHello`, mandates Forward Secrecy, and removes weak legacy ciphers (RSA key transport, CBC, SHA-1).
- **Go Deeper:** Server replies with `ServerHello` (key share), encrypted extensions, `Certificate`, `CertificateVerify`, and `Finished` in one flight. Both sides derive symmetric AEAD keys (AES-GCM or ChaCha20-Poly1305) from the ephemeral ECDHE shared secret.
- **Likely Follow-Up:** *What is the risk of TLS 1.3 0-RTT resumption?* -> Early data is vulnerable to **replay attacks**, so it must only be used for idempotent requests.
- **Common Trap:** Thinking TLS encrypts bulk HTTP traffic using the server's RSA/ECDSA private key—asymmetric crypto is only for authentication and key exchange.
</details>

<details>
<summary>29. [Intermediate] [Common — editorial judgement] Compare HTTP/1.1, HTTP/2, and HTTP/3.</summary>

- **Concise Answer:** HTTP/1.1 uses text framing and suffers application-layer HoL blocking (forcing 6+ parallel TCP connections); HTTP/2 adds binary framing, header compression (HPACK), and multiplexing over one TCP socket; HTTP/3 moves to QUIC over UDP to eliminate TCP HoL blocking and support connection migration.
- **Go Deeper:** On lossy mobile networks, a single dropped TCP packet stalls *all* HTTP/2 streams on that connection, whereas HTTP/3 only stalls the affected QUIC stream.
- **Likely Follow-Up:** *Does HTTP/2 still need domain sharding or sprite sheets?* -> No; those HTTP/1.1 workarounds actually hurt HTTP/2 by splitting connections and bypassing multiplexing.
- **Common Trap:** Saying HTTP/2 eliminates *all* Head-of-Line blocking—it only eliminates HTTP-layer HoL blocking, not TCP-layer HoL blocking.
</details>

<details>
<summary>30. [Basic] [Common — editorial judgement] Explain IP subnetting and CIDR (e.g., what does `192.168.10.0/26` mean?).</summary>

- **Concise Answer:** `/26` means the first 26 bits of the 32-bit IPv4 address are the network prefix, leaving $32 - 26 = 6$ host bits ($2^6 = 64$ total addresses, or 62 usable host IPs after subtracting network and broadcast addresses).
- **Go Deeper:** Subnet mask is `255.255.255.192`. The `/26` blocks in `192.168.10.0` are `.0–.63`, `.64–.127`, `.128–.191`, `.192–.255`. Routers use **Longest Prefix Match** across CIDR routes to forward packets.
- **Likely Follow-Up:** *How many usable hosts are in a `/30` point-to-point subnet?* -> $2^2 - 2 = 2$ usable IPs.
- **Common Trap:** Forgetting to subtract 2 (network + broadcast) for usable host count in standard IPv4 subnets.
</details>

<details>
<summary>31. [Intermediate] [Common — editorial judgement] How does NAT (Network Address Translation) work, and what problems does it introduce?</summary>

- **Concise Answer:** NAT rewrites private source IP:port tuples to a public IP:port at the gateway and tracks mappings in a translation table so return packets route back to the right internal host.
- **Go Deeper:** PAT (Port Address Translation / NAPT) lets thousands of internal hosts share one public IPv4 address. Downsides include breaking end-to-end reachability (requiring STUN/TURN/ICE for peer-to-peer WebRTC), conntrack table exhaustion under high connection churn, and hiding client IPs unless `X-Forwarded-For` or PROXY protocol is used.
- **Likely Follow-Up:** *Does IPv6 typically need NAT?* -> No; IPv6's 128-bit address space restores end-to-end addressing without NAT.
- **Common Trap:** Confusing NAT with a firewall—NAT is address translation, though stateful NAT incidentally drops unsolicited inbound packets.
</details>

<details>
<summary>32. [Intermediate] [Common — editorial judgement] Compare BGP and OSPF routing protocols.</summary>

- **Concise Answer:** OSPF is an interior gateway protocol (IGP) using link-state (Dijkstra) within a single Autonomous System for fast convergence; BGP is an exterior gateway protocol (EGP) using path-vector routing between Autonomous Systems based on policy and AS-path length.
- **Go Deeper:** OSPF floods link-state advertisements (LSAs) so every router builds a full topology map. BGP runs over TCP (port 179) and prioritizes business/peering policies (local preference, AS-path, MED) over raw hop count.
- **Likely Follow-Up:** *Why doesn't the global internet use OSPF?* -> Flooding full link-state topology updates across ~100,000 ASes wouldn't scale or respect administrative policies.
- **Common Trap:** Thinking BGP simply picks the physically shortest or fastest path.
</details>

<details>
<summary>33. [Basic] [Common — editorial judgement] Explain `GET` vs `POST` vs `PUT` vs `PATCH` vs `DELETE` in terms of safety and idempotency.</summary>

- **Concise Answer:** `GET` is safe and idempotent; `PUT` and `DELETE` are not safe but are idempotent; `POST` is neither safe nor idempotent; `PATCH` is not safe and is only idempotent if designed to be (e.g., setting a field vs incrementing).
- **Go Deeper:** **Safe** means no server state mutation; **Idempotent** means repeating the same request $N$ times leaves the same server state as once, which lets clients/proxies safely retry on network timeouts.
- **Likely Follow-Up:** *Why is `PUT /users/42` idempotent while `POST /users` is not?* -> `PUT` replaces the specific resource at `/users/42`, whereas `POST` creates a new resource on each call.
- **Common Trap:** Confusing "idempotent" with "returns the exact same HTTP response code every time" (`DELETE` can return `200` then `404` and still be idempotent in state).
</details>

---

## 4. Cyber Security (34–42)

<details>
<summary>34. [Basic] [Core — editorial judgement] Explain the CIA triad with a practical example for each pillar.</summary>

- **Concise Answer:** **Confidentiality** keeps data secret from unauthorized parties (e.g., TLS encryption + RBAC); **Integrity** prevents unauthorized tampering (e.g., HMAC/digital signatures); **Availability** ensures reliable access for authorized users (e.g., redundancy + rate limiting).
- **Go Deeper:** Real security trade-offs often tension these pillars: strict availability-preserving fail-open caches risk confidentiality/integrity, while aggressive rate limiting or lockouts can hurt availability.
- **Likely Follow-Up:** *Which pillar does a ransomware attack primarily target, and how does it also affect the others?* -> Availability (encrypts systems) and Confidentiality (double-extortion data exfiltration).
- **Common Trap:** Treating encryption as a silver bullet that automatically solves Integrity and Availability.
</details>

<details>
<summary>35. [Basic] [Core — editorial judgement] Compare hashing, encryption, and encoding—when do you use each?</summary>

- **Concise Answer:** **Encoding** transforms data for transport/compatibility without secrecy (e.g., Base64, UTF-8); **Encryption** reversibly hides data using a key (e.g., AES-GCM); **Hashing** produces a one-way fixed-size digest for integrity or password verification (e.g., SHA-256, Argon2).
- **Go Deeper:** Never store passwords with encryption (key compromise exposes all passwords) or Base64 (zero security). Use salted, slow, memory-hard KDFs (Argon2id, bcrypt) for passwords, SHA-256/512 for file checksums, and AEAD (AES-GCM/ChaCha20-Poly1305) for confidential + authenticated storage/transit.
- **Likely Follow-Up:** *Why is AES-ECB mode insecure for structured data?* -> Identical plaintext blocks produce identical ciphertext blocks, leaking patterns.
- **Common Trap:** Calling Base64 or JWT payload encoding "encryption."
</details>

<details>
<summary>36. [Intermediate] [Core — editorial judgement] How should passwords be stored securely, and why do salt, pepper, and Argon2id matter?</summary>

- **Concise Answer:** Hash passwords with a unique per-user random **salt** using a slow, memory-hard KDF like **Argon2id** (or bcrypt/scrypt), and optionally add an application-level secret **pepper** stored separately from the database.
- **Go Deeper:** Salts defeat precomputed rainbow tables and ensure identical passwords produce different hashes. Memory-hard KDFs (Argon2id) resist GPU/ASIC brute-forcing far better than fast hashes like SHA-256.
- **Likely Follow-Up:** *What happens if a user changes their password—should the salt change?* -> Yes, generate a fresh cryptographic random salt on every password set/change.
- **Common Trap:** Using a single static global salt, or using fast `SHA-256(password + salt)` without key stretching.
</details>

<details>
<summary>37. [Intermediate] [Core — editorial judgement] Compare symmetric encryption, asymmetric encryption, and digital signatures.</summary>

- **Concise Answer:** Symmetric encryption uses one shared key for fast bulk confidentiality (AES-GCM); asymmetric encryption uses a public/private key pair for key exchange and encryption; digital signatures use a private key to sign a hash so anyone with the public key can verify authenticity and integrity.
- **Go Deeper:** In practice, systems use **hybrid encryption** (e.g., TLS): asymmetric ECDHE/RSA establishes trust and a shared session key, then symmetric AEAD encrypts the bulk payload.
- **Likely Follow-Up:** *How does a digital signature provide non-repudiation?* -> Only the holder of the private key could have generated the valid signature for that message digest.
- **Common Trap:** Thinking you encrypt a 10 GB file directly with RSA—RSA only encrypts small blocks (less than key size) and is orders of magnitude slower than AES.
</details>

<details>
<summary>38. [Intermediate] [Core — editorial judgement] Explain SQL Injection conceptually and the layered defenses against it.</summary>

- **Concise Answer:** SQL injection occurs when untrusted input is concatenated directly into a SQL string, altering query structure; the primary defense is **parameterized queries (prepared statements)**, reinforced by strict input validation and least-privilege DB accounts.
- **Go Deeper:** Prepared statements separate SQL code from data parameters at the protocol/AST level so user strings are never parsed as SQL keywords. Note that table/column names in dynamic `ORDER BY` cannot be parameterized—use an explicit allowlist mapping instead.
- **Likely Follow-Up:** *Does an ORM automatically make an app immune to SQL injection?* -> No; raw query escape hatches (`raw()`, string interpolation inside `.where(...)`) reintroduce SQLi if misused.
- **Common Trap:** Relying on regex blacklists (e.g., stripping `SELECT` or `'`) instead of parameterized queries.
</details>

<details>
<summary>39. [Intermediate] [Core — editorial judgement] Explain Cross-Site Scripting (XSS) and how to prevent it defensively.</summary>

- **Concise Answer:** XSS occurs when untrusted data is rendered into a web page without proper escaping, letting scripts run in the victim's browser origin; defend with **context-aware output encoding**, safe DOM APIs (`textContent` vs `innerHTML`), `HttpOnly` cookies, and a strict **Content Security Policy (CSP)**.
- **Go Deeper:** Reflected, Stored, and DOM-based XSS all stem from mixing untrusted data into HTML/JS/attribute/URL contexts. Modern frameworks (React/Angular) auto-escape text nodes by default, except when bypassing safety (e.g., `dangerouslySetInnerHTML`, `javascript:` URLs).
- **Likely Follow-Up:** *Does `HttpOnly` prevent XSS?* -> No; it only stops JavaScript from reading the cookie, limiting session theft—scripts can still perform actions as the user if XSS exists.
- **Common Trap:** Using HTML-entity encoding inside a `<script>` or `href="javascript:..."` context where different encoding/URL-scheme validation is needed.
</details>

<details>
<summary>40. [Intermediate] [Common — editorial judgement] Explain CSRF (Cross-Site Request Forgery) and modern defenses.</summary>

- **Concise Answer:** CSRF tricks an authenticated user's browser into sending an unintended state-changing request to a target site because browsers attach cookies automatically; defend with `SameSite=Lax/Strict` cookies, **anti-CSRF synchronizer tokens**, and `Origin`/`Referer` checks.
- **Go Deeper:** `SameSite=Lax` blocks cookies on cross-site `POST` forms while allowing top-level `GET` navigations (which must never mutate state!). APIs using `Authorization: Bearer <token>` headers (not cookies) are naturally immune to classic CSRF because browsers don't auto-attach `Authorization` headers.
- **Likely Follow-Up:** *Why shouldn't `GET` endpoints ever perform state changes like `/delete-account`?* -> `GET` requests can be triggered via `<img>` tags, links, or prefetchers, bypassing `SameSite=Lax`.
- **Common Trap:** Assuming CORS alone blocks CSRF—a simple HTML `<form>` `POST` doesn't even trigger a CORS preflight!
</details>

<details>
<summary>41. [Basic] [Common — editorial judgement] Compare OAuth 2.0 and OpenID Connect (OIDC) conceptually.</summary>

- **Concise Answer:** **OAuth 2.0** is an *authorization* framework for delegated API access (issues access tokens), whereas **OIDC** is an *authentication* identity layer built on top of OAuth 2.0 (issues a signed `ID Token` JWT describing who the user is).
- **Go Deeper:** Modern web/mobile apps use the **Authorization Code Flow with PKCE** so authorization codes cannot be intercepted and exchanged without the client's code verifier. Never use the deprecated Implicit Flow.
- **Likely Follow-Up:** *Why shouldn't a backend API accept an OIDC `ID Token` as an access token for third-party APIs?* -> `ID Token` audience (`aud`) is the client app for login, whereas `Access Token` audience and scopes govern resource server permissions.
- **Common Trap:** Saying "OAuth 2.0 is an authentication protocol."
</details>

<details>
<summary>42. [Basic] [Common — editorial judgement] What are Least Privilege and Defense in Depth, and how do they apply to cloud/backend services?</summary>

- **Concise Answer:** **Least Privilege** grants each user, IAM role, or container only the minimum permissions needed for its task; **Defense in Depth** stacks independent controls (network segmentation, WAF, authz, encryption, logging) so no single failure causes a full breach.
- **Go Deeper:** Examples: separate read-only vs migration DB users, drop Linux capabilities in containers, enforce service-to-service mTLS, and run object-level authorization checks at the API layer even behind an internal gateway.
- **Likely Follow-Up:** *What is "Zero Trust" architecture in one sentence?* -> Never trust implicit network location (like "inside the VPC"); authenticate, authorize, and encrypt every request explicitly.
- **Common Trap:** Giving a microservice wildcard `*` IAM permissions "just for convenience" and relying solely on a perimeter firewall.
</details>

---

## 5. Object-Oriented Programming (43–51)

<details>
<summary>43. [Basic] [Core — editorial judgement] Explain the four pillars of OOP with concrete software examples.</summary>

- **Concise Answer:** **Encapsulation** bundles state and invariants behind controlled methods; **Abstraction** exposes essential behavior while hiding implementation details; **Inheritance** reuses/extends a base class ("is-a"); **Polymorphism** lets callers use a uniform interface across distinct concrete types.
- **Go Deeper:** Encapsulation is not just "private fields with getters/setters"—true encapsulation protects invariants (e.g., `BankAccount.withdraw()` enforcing non-negative balance).
- **Likely Follow-Up:** *Does adding public getters and setters for every private field preserve encapsulation?* -> Not really; it exposes internal representation and lets callers mutate state without enforcing invariants.
- **Common Trap:** Confusing abstraction (hiding complexity behind a clean contract) with encapsulation (bundling state + access control).
</details>

<details>
<summary>44. [Intermediate] [Core — editorial judgement] Explain all five SOLID principles concisely.</summary>

- **Concise Answer:** **S**ingle Responsibility (one reason to change), **O**pen/Closed (open for extension, closed for modification), **L**iskov Substitution (subtypes honor base contracts), **I**nterface Segregation (small, client-specific interfaces), **D**ependency Inversion (depend on abstractions, not concretions).
- **Go Deeper:** Classic LSP violation: `Square` extending `Rectangle` where `setWidth()` mutates height, breaking callers expecting independent width/height. Classic DIP: `OrderService` depending on a `PaymentGateway` interface rather than a concrete `StripeClient`.
- **Likely Follow-Up:** *How do you apply Open/Closed without over-engineering?* -> Use interfaces/strategies at genuine variation points (e.g., payment providers, exporters), not for every single class upfront.
- **Common Trap:** Treating SRP as "every class can only have one method."
</details>

<details>
<summary>45. [Intermediate] [Core — editorial judgement] Why should you "favor composition over inheritance"? Give an example.</summary>

- **Concise Answer:** Inheritance creates tight compile-time coupling to parent internals (fragile base-class problem) and rigid hierarchies, whereas composition ("has-a") delegates behavior to injected components that can be swapped and tested independently.
- **Go Deeper:** If `Duck` inherits from `FlyingBird` and you later need a `RubberDuck` or `Penguin`, inheritance forces awkward overrides or empty methods. Composing `FlyBehavior` and `QuackBehavior` interfaces lets you mix behaviors cleanly at runtime.
- **Likely Follow-Up:** *When is inheritance still appropriate?* -> Genuine stable "is-a" taxonomies (e.g., AST node hierarchies, UI widget base classes, or `Exception` subtypes) where Liskov Substitution holds strictly.
- **Common Trap:** Thinking "favor composition" means "never use inheritance."
</details>

<details>
<summary>46. [Intermediate] [Core — editorial judgement] How does runtime polymorphism work under the hood (vtable / vptr)?</summary>

- **Concise Answer:** Each polymorphic class has a **vtable** (array of function pointers to its virtual methods), and each object instance holds a hidden **vptr** pointing to its class's vtable; calling a virtual method looks up the slot via `vptr` at runtime.
- **Go Deeper:** This adds one pointer per object (`vptr`) and one pointer indirection per virtual call (which can also inhibit inlining unless devirtualized by the compiler/JIT). Non-virtual methods are resolved statically at compile time with zero indirection.
- **Likely Follow-Up:** *Why shouldn't you call virtual methods inside a C++ constructor or destructor?* -> During base construction/destruction, the `vptr` points to the base vtable, so derived overrides will not be called.
- **Common Trap:** Thinking every object stores its own copy of all method pointers—the vtable is shared per class, not per instance.
</details>

<details>
<summary>47. [Basic] [Core — editorial judgement] Compare an abstract class and an interface.</summary>

- **Concise Answer:** An **interface** defines a pure behavioral contract (multiple can be implemented by one class), whereas an **abstract class** can hold shared mutable state, constructors, and partial implementation (single inheritance in Java/C#).
- **Go Deeper:** Even in modern Java/C# where interfaces allow `default` methods, interfaces still cannot hold instance fields or constructors. Use interfaces for capabilities (`Serializable`, `Comparable`, `Repository`) and abstract classes for shared template-method skeletons.
- **Likely Follow-Up:** *How does C++ represent an interface?* -> An abstract class with only pure virtual functions (`= 0`) and a `virtual` destructor.
- **Common Trap:** Saying "interfaces can never have method bodies" (modern Java/C# support default/static interface methods).
</details>

<details>
<summary>48. [Basic] [Common — editorial judgement] Compare method overloading vs method overriding.</summary>

- **Concise Answer:** **Overloading** defines multiple methods with the same name and different parameter lists in the same scope (resolved at compile time); **Overriding** redefines an inherited virtual method with the same signature in a subclass (resolved at runtime).
- **Go Deeper:** Overloading cannot differ *only* by return type in Java/C++. Overriding in Java/C++ supports covariant return types (returning a subtype of the base return type) and should be marked `@Override` / `override` to catch signature typos at compile time.
- **Likely Follow-Up:** *What happens if you overload a method in a subclass and call it through a base-class reference?* -> Compile-time overload resolution sees only the base-class methods unless overridden.
- **Common Trap:** Confusing static/compile-time overload resolution with dynamic/runtime dispatch.
</details>

<details>
<summary>49. [Intermediate] [Common — editorial judgement] What is Dependency Injection (DI), and how does it improve testability?</summary>

- **Concise Answer:** Dependency Injection passes a class's dependencies (e.g., DB repo, clock, mailer) from the outside—typically via constructor parameters—rather than instantiating them inside the class, making unit tests trivial with fakes or mocks.
- **Go Deeper:** Constructor injection makes dependencies explicit, enforces required invariants at construction time, and avoids hidden global state/singletons. You don't even need a heavy DI framework—plain constructor wiring ("pure DI") works cleanly in small-to-medium apps.
- **Likely Follow-Up:** *Compare constructor injection vs setter/field injection.* -> Constructor injection guarantees immutability and valid initial state; field/setter injection risks partially initialized objects and hides dependencies.
- **Common Trap:** Confusing Dependency Inversion (the SOLID principle) with Dependency Injection (the wiring technique) or a DI container library.
</details>

<details>
<summary>50. [Intermediate] [Common — editorial judgement] Explain the Diamond Problem in multiple inheritance and how languages solve it.</summary>

- **Concise Answer:** When class `D` inherits from `B` and `C`, both of which inherit from `A`, ambiguity arises over which `A` subobject or overridden method `D` inherits; C++ solves it with `virtual` base inheritance, Python with C3 linearization (MRO), and Java/C# by disallowing multiple class inheritance.
- **Go Deeper:** In Java, if two implemented interfaces define conflicting `default` methods, the implementing class must explicitly override the method and resolve the conflict (`InterfaceA.super.foo()`).
- **Likely Follow-Up:** *What is Python's MRO?* -> Method Resolution Order computed via C3 linearization, preserving local precedence and monotonicity.
- **Common Trap:** Saying Java interfaces can never have conflicts—Java 8+ `default` methods can conflict and require explicit disambiguation.
</details>

<details>
<summary>51. [Basic] [Common — editorial judgement] Compare `equals()`/`hashCode()` contracts (or object equality vs reference identity).</summary>

- **Concise Answer:** Reference equality (`==` in Java, `is` in Python) checks whether two references point to the exact same memory object; value equality (`equals()`) checks logical equivalence—and if two objects are equal, their `hashCode()`s **must** be equal.
- **Go Deeper:** If you override `equals()` without overriding `hashCode()`, hash-based collections (`HashMap`, `HashSet`) will place logically equal objects into different buckets, breaking lookups and deduplication. Also avoid mutating fields used in `hashCode()` while an object is a key in a `HashMap`.
- **Likely Follow-Up:** *If two objects have the same `hashCode()`, must `equals()` return `true`?* -> No; hash collisions are allowed, just keep them rare for $O(1)$ performance.
- **Common Trap:** Overriding `equals()` without `hashCode()`, or using mutable fields in hash keys.
</details>

---

## 6. Machine Learning Core (52–59)

<details>
<summary>52. [Basic] [Core — editorial judgement] Explain the bias-variance tradeoff and how to diagnose each.</summary>

- **Concise Answer:** **Bias** is error from overly rigid model assumptions (underfitting—high train and high val error); **Variance** is sensitivity to training-set fluctuations (overfitting—very low train error, high val error).
- **Go Deeper:** Total expected MSE decomposes into $\text{Bias}^2 + \text{Variance} + \text{Irreducible Noise}$. Fix high bias with richer features, more complex models, or less regularization; fix high variance with more training data, regularization (L1/L2/dropout), early stopping, or bagging.
- **Likely Follow-Up:** *Does adding more training data help a high-bias (underfitting) linear model?* -> Usually no; both training and validation errors remain high until you increase model capacity/features.
- **Common Trap:** Recommending "get more data" as the cure for underfitting.
</details>

<details>
<summary>53. [Intermediate] [Core — editorial judgement] Compare L1 (Lasso) and L2 (Ridge) regularization geometrically and practically.</summary>

- **Concise Answer:** L1 adds $\lambda \sum |w_i|$ (diamond constraint region whose corners lie on axes, producing **sparse** exact-zero weights for feature selection); L2 adds $\lambda \sum w_i^2$ (circular/spherical constraint, shrinking correlated weights smoothly toward zero).
- **Go Deeper:** L2 has a closed-form analytical solution in linear regression and handles multicollinearity well by splitting weight across correlated features, whereas L1 tends to pick one feature arbitrarily. ElasticNet combines both penalties.
- **Likely Follow-Up:** *Why should you standardize features before applying L1 or L2 regularization?* -> Regularization penalizes raw weight magnitudes; unscaled features with tiny units (e.g., kilometers vs millimeters) would be penalized unfairly.
- **Common Trap:** Forgetting to exclude the bias/intercept term from regularization.
</details>

<details>
<summary>54. [Basic] [Core — editorial judgement] Compare Precision, Recall, F1, ROC-AUC, and PR-AUC—when do you choose each?</summary>

- **Concise Answer:** Precision = $TP/(TP+FP)$ (minimize false alarms); Recall = $TP/(TP+FN)$ (catch all positives); F1 is their harmonic mean; ROC-AUC measures ranking across thresholds; **PR-AUC** is preferred over ROC-AUC on heavily imbalanced datasets.
- **Go Deeper:** On a 99.9% negative fraud/disease dataset, a huge number of false positives barely moves False Positive Rate ($FP/(FP+TN)$) because $TN$ is massive, making ROC-AUC look misleadingly optimistic—whereas Precision drops sharply and PR-AUC exposes the weakness.
- **Likely Follow-Up:** *Give an example where Recall matters more than Precision, and vice versa.* -> Cancer screening prioritizes Recall (don't miss sick patients); spam filtering or auto-blocking accounts prioritizes Precision (don't block legitimate users).
- **Common Trap:** Reporting accuracy or ROC-AUC alone on rare-class detection problems.
</details>

<details>
<summary>55. [Intermediate] [Core — editorial judgement] Compare Gradient Descent, Stochastic Gradient Descent (SGD), Mini-batch SGD, and Adam.</summary>

- **Concise Answer:** Batch GD computes exact gradients over the entire dataset (slow per step); SGD uses 1 sample (noisy, fast updates); Mini-batch uses $B$ samples (balances GPU vectorization and noise); **Adam** adds momentum (1st moment) and per-parameter adaptive step sizes (2nd moment).
- **Go Deeper:** Adam converges quickly with minimal tuning, making it default for deep learning, though SGD + momentum with cosine learning-rate decay sometimes generalizes slightly better on vision benchmarks.
- **Likely Follow-Up:** *Why does mini-batch noise sometimes help generalization?* -> Noisy gradient steps can escape sharp local minima toward flatter, wider minima.
- **Common Trap:** Thinking Adam eliminates the need to tune the learning rate or learning-rate schedule.
</details>

<details>
<summary>56. [Intermediate] [Core — editorial judgement] Compare Bagging (Random Forest) vs Boosting (XGBoost/LightGBM).</summary>

- **Concise Answer:** Bagging trains independent deep trees in parallel on bootstrap samples and averages them to reduce **variance**; Boosting trains shallow trees sequentially, each fitting the prior ensemble's residuals/gradients to reduce **bias**.
- **Go Deeper:** Random Forest also subsamples features at each split to decorrelate trees. GBDTs typically achieve higher accuracy on structured tabular data, but require tuning learning rate, depth, and early stopping to avoid overfitting noisy labels.
- **Likely Follow-Up:** *Which is easier to parallelize across machines during training?* -> Bagging/Random Forest (trees are completely independent), whereas boosting builds trees sequentially (though split-finding within a tree is parallelized).
- **Common Trap:** Saying Random Forest reduces bias—it primarily reduces variance.
</details>

<details>
<summary>57. [Intermediate] [Common — editorial judgement] What is data leakage, and what are the three most common ways it happens?</summary>

- **Concise Answer:** Data leakage occurs when training features or preprocessing use information unavailable at prediction time, inflating offline metrics while failing in production.
- **Go Deeper:** Three classic sources: (1) fitting scalers/imputers/encoders on the full dataset before `train_test_split`, (2) **target leakage** (including a post-outcome column like `loan_late_fee` when predicting loan default), and (3) **temporal leakage** (random k-fold splitting on time-series data, training on the future to predict the past).
- **Likely Follow-Up:** *How do you split user-session or time-series data safely?* -> Group by entity (`GroupKFold`) or split strictly chronologically (`TimeSeriesSplit`).
- **Common Trap:** Celebrating a 0.999 validation AUC without auditing feature generation timestamps.
</details>

<details>
<summary>58. [Intermediate] [Common — editorial judgement] Explain vanishing/exploding gradients and how modern architectures mitigate them.</summary>

- **Concise Answer:** Repeatedly multiplying small (<1) or large (>1) derivatives across many layers during backpropagation shrinks or explodes early-layer gradients; mitigate with **ReLU/GELU activations**, **He/Xavier initialization**, **residual skip connections**, **LayerNorm/BatchNorm**, and **gradient clipping**.
- **Go Deeper:** Sigmoid's max derivative is $0.25$, so across 10 layers $0.25^{10} \approx 10^{-6}$. Residual connections ($y = F(x) + x$) create an unimpeded identity gradient highway ($\frac{\partial y}{\partial x} = \frac{\partial F}{\partial x} + 1$).
- **Likely Follow-Up:** *Which mitigates exploding gradients more directly: ReLU or gradient clipping?* -> Gradient clipping (caps gradient norm) directly stops exploding gradients; ReLU prevents saturation on the positive side.
- **Common Trap:** Thinking BatchNorm alone fixes exploding gradients without proper initialization or clipping.
</details>

<details>
<summary>59. [Basic] [Common — editorial judgement] How do you handle missing values and categorical features cleanly in tabular ML?</summary>

- **Concise Answer:** Impute missing values inside a CV pipeline (median/mode + optional missingness indicator flag); encode low-cardinality nominals with **One-Hot Encoding**, ordinals with ordered integers, and high-cardinality nominals with **out-of-fold Target Encoding** or embeddings.
- **Go Deeper:** Tree ensembles (XGBoost/LightGBM) natively route missing values to the best split direction, whereas linear models and neural nets require explicit imputation and feature scaling.
- **Likely Follow-Up:** *Why is naive target encoding (replacing category with global mean target) a leakage bug?* -> It leaks the row's own label into its feature; compute target statistics strictly out-of-fold with smoothing.
- **Common Trap:** Integer-encoding unordered categories (`Red=1, Blue=2, Green=3`) for linear models, inventing fake numeric ordering.
</details>

---

## 7. Computer Organization & Architecture (60–67)

<details>
<summary>60. [Intermediate] [Core — editorial judgement] Explain the 5-stage RISC pipeline and the three types of pipeline hazards.</summary>

- **Concise Answer:** Classic stages are **IF** (Instruction Fetch), **ID** (Decode), **EX** (Execute), **MEM** (Memory Access), and **WB** (Write Back); hazards are **Structural** (hardware conflict), **Data** (operand dependency like RAW), and **Control** (branch direction/target unknown).
- **Go Deeper:** Data hazards are mostly resolved by **forwarding (bypassing)** from EX/MEM or MEM/WB directly back to the ALU input, though a load-use hazard still requires a 1-cycle stall. Control hazards are mitigated via **branch prediction** and speculative execution.
- **Likely Follow-Up:** *Does pipelining reduce the latency of a single instruction?* -> No (it slightly increases single-instruction latency due to pipeline register overhead); it increases **throughput** (instructions per second).
- **Common Trap:** Confusing instruction latency with instruction throughput.
</details>

<details>
<summary>61. [Intermediate] [Core — editorial judgement] Explain CPU cache mapping (Direct-Mapped, Set-Associative, Fully Associative) and cache misses (3Cs).</summary>

- **Concise Answer:** **Direct-mapped** maps each memory block to 1 slot (fast, high conflict misses); **N-way Set-Associative** maps to any of $N$ slots in a set (standard balance); **Fully Associative** allows any slot (high hardware cost). The 3Cs of misses are **Compulsory** (cold), **Capacity** (working set > cache), and **Conflict** (set collisions).
- **Go Deeper:** Addresses split into `[Tag | Set Index | Block Offset]`. Larger cache lines (typically 64 bytes) exploit spatial locality, but can worsen **false sharing** on multi-core CPUs when two cores write independent variables on the same 64B cache line.
- **Likely Follow-Up:** *How do you fix false sharing in multi-threaded code?* -> Pad or align per-thread counters to cache-line boundaries (`alignas(64)`).
- **Common Trap:** Assuming a larger cache size eliminates conflict misses in a direct-mapped cache when addresses stride by a power-of-2 cache size.
</details>

<details>
<summary>62. [Intermediate] [Core — editorial judgement] Compare Write-Through vs Write-Back caches and cache coherency (MESI).</summary>

- **Concise Answer:** **Write-Through** updates cache and memory together (simple, high memory bandwidth); **Write-Back** writes only to cache, marks the line dirty, and flushes on eviction (fast writes, requires coherency). **MESI** keeps multi-core L1/L2 caches coherent via Modified, Exclusive, Shared, and Invalid states.
- **Go Deeper:** When Core A writes to a Shared cache line, it broadcasts an invalidation (RFO — Read For Ownership) so other cores mark their copies Invalid before Core A transitions the line to Modified.
- **Likely Follow-Up:** *Why do write-through caches often pair with a write buffer?* -> So the CPU doesn't stall waiting for slow main-memory writes.
- **Common Trap:** Confusing cache coherency (all cores see a consistent view of one address) with memory consistency (ordering of reads/writes across different addresses).
</details>

<details>
<summary>63. [Basic] [Common — editorial judgement] State Amdahl's Law and solve a quick speedup example.</summary>

- **Concise Answer:** Amdahl's Law bounds maximum speedup by the sequential portion $(1 - p)$: $S = \frac{1}{(1 - p) + p/N}$. Even with infinite cores ($N \to \infty$), $S_{\max} = \frac{1}{1 - p}$.
- **Go Deeper:** Example: If 80% of a program is parallelizable ($p = 0.8, 1-p = 0.2$) and you run on $N = 4$ cores, $S = \frac{1}{0.2 + 0.8/4} = \frac{1}{0.4} = 2.5\times$. With infinite cores, $S_{\max} = 1/0.2 = 5\times$.
- **Likely Follow-Up:** *What does Gustafson's Law say in contrast?* -> As problem size scales with more cores, the parallel portion grows while sequential overhead stays roughly fixed, enabling near-linear scaled speedup.
- **Common Trap:** Multiplying speedup linearly by core count without accounting for the serial fraction and synchronization overhead.
</details>

<details>
<summary>64. [Basic] [Common — editorial judgement] Compare RISC and CISC architectures—and how modern x86 blurs the line.</summary>

- **Concise Answer:** **RISC** (ARM, RISC-V) uses fixed-length, simple load/store instructions for clean pipelining; **CISC** (x86) uses variable-length instructions that can operate directly on memory. Modern x86 CPUs decode complex CISC instructions into RISC-like micro-ops (`µops`) internally.
- **Go Deeper:** RISC's fixed 32-bit instruction width simplifies fetch/decode, while x86's dense variable-length encoding saves instruction cache space at the cost of complex decode logic.
- **Likely Follow-Up:** *Why is ARM dominant in mobile/edge and growing in servers?* -> High performance-per-watt from simpler decode and power-efficient microarchitectures.
- **Common Trap:** Thinking modern x86 CPUs execute CISC instructions directly without internal micro-op translation.
</details>

<details>
<summary>65. [Intermediate] [Common — editorial judgement] Explain Interrupts vs Polling vs DMA for I/O.</summary>

- **Concise Answer:** **Polling** wastes CPU cycles checking device status; **Interrupts** let the device signal the CPU only when ready; **DMA** offloads bulk memory-to-device transfers to a dedicated controller, interrupting the CPU only once the entire block finishes.
- **Go Deeper:** Under extreme high-packet-rate networking (10G–100G NICs), pure per-packet interrupts cause "interrupt storms" (livelock), so Linux NAPI switches dynamically to **hybrid interrupt + polling** (and DPDK uses user-space polling).
- **Likely Follow-Up:** *What cache hazard does DMA introduce?* -> DMA writes directly to RAM; systems must maintain cache-DMA coherency (or flush/invalidate caches) so the CPU doesn't read stale cached data.
- **Common Trap:** Assuming polling is always worse than interrupts—at ultra-high IOPS/packet rates, batched polling avoids interrupt overhead.
</details>

<details>
<summary>66. [Basic] [Common — editorial judgement] Compare Big-Endian vs Little-Endian and why network byte order matters.</summary>

- **Concise Answer:** **Big-Endian** stores the most significant byte (MSB) at the lowest memory address; **Little-Endian** (x86-64, most ARM) stores the least significant byte (LSB) first. Network protocols standardize on Big-Endian ("network byte order") so heterogeneous machines agree on multi-byte headers.
- **Go Deeper:** For `0x12345678` at address `0x100`: Big-Endian stores `12 34 56 78`; Little-Endian stores `78 56 34 12`. Functions `htons`/`htonl` and `ntohs`/`ntohl` convert between host and network byte order.
- **Likely Follow-Up:** *Does endianness affect single-byte `char` arrays or bit order within a byte?* -> No; endianness only orders multi-byte integers (`uint16`, `uint32`, `uint64`).
- **Common Trap:** Reversing individual bits inside each byte instead of reversing byte order.
</details>

<details>
<summary>67. [Intermediate] [Common — editorial judgement] What is Branch Prediction and Speculative Execution?</summary>

- **Concise Answer:** Branch prediction guesses whether a conditional jump will be taken before the condition resolves, allowing the CPU to **speculatively execute** instructions ahead; on misprediction, the CPU flushes speculative state and rolls back, costing ~10–20 cycles.
- **Go Deeper:** Sorting data before a conditional branch (e.g., `if (arr[i] >= 128)`) can dramatically speed up loops by making branch outcomes predictable (>95% accuracy vs 50% random). Speculative execution side-channels (Spectre) arise when flushed speculative reads leave traces in the CPU cache.
- **Likely Follow-Up:** *What is a branchless alternative to a simple `if/else` assignment?* -> Conditional move (`CMOV`) or bitwise arithmetic, avoiding misprediction penalties on unpredictable data.
- **Common Trap:** Thinking a mispredicted branch corrupts architectural registers—architectural state is only committed on retirement; only microarchitectural cache/predictor state leaks.
</details>

---

## 8. Software Engineering (68–74)

<details>
<summary>68. [Basic] [Core — editorial judgement] Compare Unit, Integration, Contract, and End-to-End (E2E) tests using the Testing Pyramid.</summary>

- **Concise Answer:** Unit tests isolate single functions/classes (fast, many); Integration tests verify real DB/cache/module boundaries; Contract tests check API/event schemas between services; E2E tests exercise full user flows (slow, brittle, fewest).
- **Go Deeper:** Avoid the "Ice Cream Cone" anti-pattern (mostly manual/E2E tests, few unit tests), which makes CI slow and flaky. Use real ephemeral DBs (e.g., Testcontainers) for SQL/migration integration tests instead of mocking SQL queries.
- **Likely Follow-Up:** *Why shouldn't you mock your database in repository-layer tests?* -> Mocking SQL hides syntax errors, index/constraint bugs, and transaction isolation issues.
- **Common Trap:** Chasing 100% line coverage with trivial getter/setter tests while skipping boundary and error-path assertions.
</details>

<details>
<summary>69. [Basic] [Core — editorial judgement] Compare Coupling and Cohesion—what combination should we aim for?</summary>

- **Concise Answer:** Aim for **Low Coupling** (modules know as little as possible about each other's internals) and **High Cohesion** (everything inside a module belongs together around one clear responsibility).
- **Go Deeper:** High coupling creates shotgun surgery (one change ripples across 10 files). Low cohesion creates "God classes" or `utils.py` dumping grounds. Bounded contexts and clean interfaces keep coupling low and cohesion high.
- **Likely Follow-Up:** *Can you eliminate coupling completely?* -> No; modules must interact—aim for narrow, stable, explicit interfaces rather than zero coupling.
- **Common Trap:** Splitting a cohesive flow into 15 tiny microservices, trading code coupling for distributed network coupling.
</details>

<details>
<summary>70. [Basic] [Common — editorial judgement] Explain CI/CD and compare Blue-Green, Canary, and Rolling deployments.</summary>

- **Concise Answer:** CI automates build/lint/test on every commit; CD automates release readiness/deployment. **Rolling** updates instances incrementally; **Blue-Green** switches traffic between two full environments for instant rollback; **Canary** shifts a small traffic percentage (e.g., 1% -> 5% -> 100%) to validate metrics live.
- **Go Deeper:** All zero-downtime deployment strategies require **backward-compatible database migrations** (expand-and-contract) because old and new app versions run concurrently during rollout.
- **Likely Follow-Up:** *What happens if you drop a DB column during a rolling deploy?* -> Old pods still running queries against that column immediately crash.
- **Common Trap:** Confusing Continuous Delivery (manual approval gate to prod) with Continuous Deployment (every green commit auto-deploys to prod).
</details>

<details>
<summary>71. [Intermediate] [Common — editorial judgement] How do you manage Technical Debt pragmatically without halting feature delivery?</summary>

- **Concise Answer:** Treat technical debt as deliberate engineering risk: track high-interest debt (areas blocking velocity or causing incidents) alongside features, pay it down incrementally ("Boy Scout Rule" + scoped refactors), and tie cleanup proposals to measurable impact.
- **Go Deeper:** Not all messy code is worth refactoring—dead or rarely touched code has low interest. Focus on hot spots (high churn × high bug rate). Never pitch a "6-month rewrite" when incremental strangler-fig refactoring works.
- **Likely Follow-Up:** *When is a full rewrite justified?* -> Almost never—only when the underlying platform/language is EOL or fundamentally unable to meet core requirements, and even then migrate slice-by-slice.
- **Common Trap:** Calling every piece of code written by someone else "technical debt."
</details>

<details>
<summary>72. [Basic] [Common — editorial judgement] Compare Verification vs Validation and Functional vs Non-Functional Requirements.</summary>

- **Concise Answer:** **Verification** checks conformance to specs (*"building the thing right"*); **Validation** checks user fit (*"building the right thing"*). **Functional** requirements define *what* the system does; **Non-Functional** requirements define *how well* (latency, availability, security, scalability).
- **Go Deeper:** Missing non-functional requirements (like p99 latency SLOs, retention limits, or audit logging) is a leading cause of late-stage architecture rewrites.
- **Likely Follow-Up:** *Give three non-functional requirements for a payment API.* -> 99.99% availability, idempotent retries, PCI-DSS encryption/auditability, p99 < 300 ms.
- **Common Trap:** Treating testing as only verification and forgetting validation with real user scenarios.
</details>

<details>
<summary>73. [Intermediate] [Common — editorial judgement] What makes an effective Code Review, and how do you keep reviews fast and constructive?</summary>

- **Concise Answer:** Keep PRs small (<300–400 lines) with clear context, automate formatting/linting/tests in CI, focus human review on correctness, edge cases, security, and maintainability, and phrase feedback objectively on the code—not the author.
- **Go Deeper:** Distinguish blocking issues (`[blocker]`) from optional nits (`[nit]`). Approving with minor nits avoids unnecessary round-trips.
- **Likely Follow-Up:** *What should you check first when reviewing a database-backed PR?* -> Query efficiency (N+1, missing indexes), transaction boundaries, backward compatibility of migrations, and authorization checks.
- **Common Trap:** Bikeshedding variable names or formatting in human reviews instead of automating style checks.
</details>

<details>
<summary>74. [Basic] [Common — editorial judgement] What is Semantic Versioning (`MAJOR.MINOR.PATCH`), and how do APIs evolve without breaking clients?</summary>

- **Concise Answer:** `MAJOR` = breaking changes, `MINOR` = backward-compatible additions, `PATCH` = backward-compatible bug fixes. Evolve APIs safely via additive changes (new optional fields), deprecation headers/windows, and explicit versioning (`/v1/`, `/v2/`) only for breaking changes.
- **Go Deeper:** Never reuse or change the type/meaning of an existing JSON field, and ignore unknown fields on deserialization (Postel's Law / tolerant reader).
- **Likely Follow-Up:** *Is adding a required field to a `POST` request body a `MINOR` or `MAJOR` change?* -> `MAJOR` (breaking), because existing clients omitting it will now fail.
- **Common Trap:** Making "small" field renames or enum removals in a `PATCH` release.
</details>

---

## 9. Theory of Computation & Compilers (75–81)

<details>
<summary>75. [Basic] [Core — editorial judgement] Compare DFA, NFA, and Regular Expressions—are they equally expressive?</summary>

- **Concise Answer:** Yes—DFA, NFA, and theoretical regular expressions all recognize the exact same class of **Regular Languages**. Every NFA can be converted to a DFA via **subset construction** (at a potential $2^n$ state blowup).
- **Go Deeper:** Practical regex engines (PCRE, Python, JS) add backreferences and lookarounds that go *beyond* regular languages and use backtracking—which can suffer catastrophic exponential backtracking (ReDoS) on crafted inputs, unlike linear-time DFA engines (RE2, Rust `regex`).
- **Likely Follow-Up:** *Why use an NFA when writing a regex engine if a DFA runs in $O(n)$?* -> Converting some regexes to a full DFA causes exponential state explosion; engines like RE2 simulate NFAs on-the-fly or lazily cache DFA states.
- **Common Trap:** Assuming all programming-language "regexes" are strictly regular.
</details>

<details>
<summary>76. [Intermediate] [Core — editorial judgement] Why can't finite automata or pure regex recognize $\{a^n b^n \mid n \ge 0\}$ or balanced parentheses?</summary>

- **Concise Answer:** Finite automata have a fixed finite number of states and cannot count unbounded $n$; by the **Pumping Lemma**, any sufficiently long string in a regular language must have a repeatable middle substring, which breaks equal counts of $a$'s and $b$'s.
- **Go Deeper:** Recognizing $a^n b^n$ or balanced parentheses requires a **Pushdown Automaton (PDA)** (a finite state machine + an unbounded stack) and a **Context-Free Grammar (CFG)** (e.g., $S \to aSb \mid \varepsilon$).
- **Likely Follow-Up:** *What language is context-sensitive (Type 1) but NOT context-free?* -> $\{a^n b^n c^n \mid n \ge 0\}$ (a single stack cannot match three independent counts).
- **Common Trap:** Thinking you can match arbitrary nesting depth in pure regex by just nesting `(...)` groups.
</details>

<details>
<summary>77. [Intermediate] [Core — editorial judgement] Explain the Chomsky Hierarchy and the corresponding automaton for each level.</summary>

- **Concise Answer:** From weakest to strongest: **Type 3 Regular** (Finite Automaton), **Type 2 Context-Free** (Pushdown Automaton), **Type 1 Context-Sensitive** (Linear Bounded Automaton), and **Type 0 Recursively Enumerable** (Turing Machine).
- **Go Deeper:** Each level strictly contains the previous: Regular $\subset$ CFL $\subset$ CSL $\subset$ RE. Programming language tokens are Type 3 (lexed by DFAs), syntax is largely Type 2 (parsed by CFGs), and semantic/type checking (e.g., variable declared before use) goes beyond pure CFGs.
- **Likely Follow-Up:** *What is the difference between Recursive (decidable) and Recursively Enumerable (recognizable) languages?* -> A decider Turing machine always halts (`accept` or `reject`), whereas a recognizer may loop forever on strings not in the language.
- **Common Trap:** Confusing Context-Free Grammars with Turing-complete computation.
</details>

<details>
<summary>78. [Intermediate] [Core — editorial judgement] Explain the Halting Problem and why it is undecidable.</summary>

- **Concise Answer:** The Halting Problem asks whether an arbitrary program $M$ halts on input $w$; Alan Turing proved via **diagonalization (contradiction)** that no general algorithm can decide it for all $(M, w)$.
- **Go Deeper:** Proof sketch: suppose decider $H(M, w)$ exists. Construct $D(M)$ that runs $H(M, M)$ and does the *opposite* (loops if $H$ says halt; halts if $H$ says loop). Running $D(D)$ yields a contradiction. Rice's Theorem generalizes this: *any* non-trivial semantic property of a program's behavior is undecidable.
- **Likely Follow-Up:** *If halting is undecidable, how do static analyzers and linters still work?* -> They are conservative approximations (sound or complete, never both): they either report false positives or miss some bugs, and enforce termination/bounds on restricted subsets.
- **Common Trap:** Thinking the Halting Problem means you can't tell if *any* specific program halts—many specific programs are trivially decidable; it's *general* decidability for all programs that's impossible.
</details>

<details>
<summary>79. [Basic] [Core — editorial judgement] Explain `P`, `NP`, `NP-Hard`, and `NP-Complete`—and what `P = NP` would mean.</summary>

- **Concise Answer:** `P`: decision problems solvable in polynomial time; `NP`: solutions verifiable in polynomial time; `NP-Hard`: at least as hard as every problem in `NP`; `NP-Complete`: both in `NP` and `NP-Hard` (e.g., 3-SAT, TSP-decision, Clique).
- **Go Deeper:** If `P = NP` (widely believed false), every efficiently verifiable problem—including breaking public-key cryptography and optimal scheduling—would be efficiently solvable. In practice, engineers tackle `NP-Hard` problems with **heuristics, approximation algorithms, DP/branch-and-bound, or SAT/ILP solvers**.
- **Likely Follow-Up:** *Are all `NP-Hard` problems in `NP`?* -> No; optimization problems or undecidable problems (like the Halting Problem) can be `NP-Hard` without being in `NP`.
- **Common Trap:** Saying "`NP` stands for Non-Polynomial"—it stands for **Nondeterministic Polynomial** time!
</details>

<details>
<summary>80. [Intermediate] [Common — editorial judgement] Walk through the phases of a compiler (Frontend, Middle-End, Backend).</summary>

- **Concise Answer:** **Frontend**: Lexical Analysis (tokens) -> Parsing (AST) -> Semantic Analysis (type/scope checking) -> IR generation. **Middle-End**: Target-independent IR optimizations (constant folding, dead-code elimination, inlining). **Backend**: Instruction selection, register allocation, and machine-code emission.
- **Go Deeper:** Separating Frontend and Backend around a shared **IR** (like LLVM IR in SSA form) means $M$ languages × $N$ CPU targets require $M + N$ components instead of $M \times N$.
- **Likely Follow-Up:** *What is SSA (Static Single Assignment) form and why do optimizers love it?* -> Every variable is assigned exactly once, making data-flow analysis, dead-code elimination, and constant propagation vastly simpler.
- **Common Trap:** Thinking syntax errors are caught by the lexer or type errors by the parser—lexers catch invalid characters/tokens, parsers catch grammar violations, and semantic analysis catches type mismatches.
</details>

<details>
<summary>81. [Intermediate] [Common — editorial judgement] Compare Top-Down (`LL`) vs Bottom-Up (`LR`) parsing and grammar ambiguity.</summary>

- **Concise Answer:** `LL(k)` parses top-down from start symbol (leftmost derivation, easy to hand-write as recursive descent, struggles with left recursion); `LR(k)` parses bottom-up by shifting tokens and reducing handles (rightmost derivation in reverse, handles left recursion and larger grammar classes).
- **Go Deeper:** An **ambiguous grammar** allows two distinct parse trees for one input (e.g., `E -> E + E | E * E` or the dangling `else` problem); resolve ambiguity by encoding operator precedence/associativity into grammar levels or precedence rules.
- **Likely Follow-Up:** *How do you eliminate immediate left recursion ($A \to A\alpha \mid \beta$) for an LL parser?* -> Rewrite as $A \to \beta A'$ and $A' \to \alpha A' \mid \varepsilon$.
- **Common Trap:** Confusing ambiguity of a *grammar* with ambiguity of a *language* (most ambiguous grammars can be rewritten unambiguously).
</details>

---

## 10. Data Structures & Algorithms Concepts (82–91)

<details>
<summary>82. [Basic] [Core — editorial judgement] Compare Array/Dynamic Array vs Linked List on cache locality, indexing, and insertion/deletion.</summary>

- **Concise Answer:** Dynamic arrays give $O(1)$ random access, contiguous memory, and huge CPU cache locality, with amortized $O(1)$ append and $O(N)$ mid-insert/delete; linked lists give $O(1)$ insert/delete *given a node pointer*, $O(N)$ indexing, and poor cache locality due to pointer chasing.
- **Go Deeper:** In practice, dynamic arrays (`std::vector`, `ArrayList`) almost always beat linked lists even for small-to-medium mid-insertions because contiguous `memmove` is cache-friendly while linked list nodes scatter across the heap and add pointer overhead.
- **Likely Follow-Up:** *When is a doubly linked list genuinely better than a dynamic array?* -> Combining with a HashMap for an **$O(1)$ LRU Cache**, or intrusive kernel lists where elements move between queues without allocation.
- **Common Trap:** Claiming linked lists are always faster for insertions—finding the insertion point is still $O(N)$.
</details>

<details>
<summary>83. [Basic] [Core — editorial judgement] How does a Hash Table work, and how do Separate Chaining and Open Addressing handle collisions?</summary>

- **Concise Answer:** A hash function maps keys to bucket indices modulo capacity for $O(1)$ average lookup; **Separate Chaining** stores a linked list (or balanced tree) per bucket, while **Open Addressing** probes alternative array slots (linear, quadratic, or double hashing) on collision.
- **Go Deeper:** To keep $O(1)$ average operations, resize (rehash) when **load factor** $\alpha = n/m$ exceeds a threshold (e.g., 0.75). Java `HashMap` converts long bucket chains (>8 nodes) into Red-Black trees to prevent $O(N)$ worst-case hash-flooding DoS.
- **Likely Follow-Up:** *Why is deletion trickier in Open Addressing than in Separate Chaining?* -> Simply clearing a slot breaks probe chains for later keys; you must insert a **tombstone** marker (or backward-shift elements).
- **Common Trap:** Saying hash tables guarantee $O(1)$ worst-case lookup—worst case is $O(N)$ if all keys collide.
</details>

<details>
<summary>84. [Intermediate] [Core — editorial judgement] Compare Binary Search Trees (AVL / Red-Black), Heaps, and Tries.</summary>

- **Concise Answer:** **Balanced BSTs** (AVL/Red-Black) maintain full sorted order for $O(\log N)$ search, insert, delete, and range queries; **Heaps** maintain partial parent-child order for $O(1)$ min/max peek and $O(\log N)$ push/pop; **Tries** index strings character-by-character for $O(L)$ prefix lookup.
- **Go Deeper:** AVL trees are more strictly balanced (faster reads); Red-Black trees require fewer rotations on insert/delete (used in C++ `std::map`, Java `TreeMap`, Linux CFS).
- **Likely Follow-Up:** *Can you build a binary heap from an unsorted array in $O(N)$ instead of $O(N \log N)$?* -> Yes—Floyd's bottom-up `heapify` runs in $O(N)$ because most nodes are near the bottom and sift down very few levels.
- **Common Trap:** Using a sorted BST when you only ever need the minimum/maximum element (a Heap is simpler and faster in memory).
</details>

<details>
<summary>85. [Basic] [Core — editorial judgement] Compare BFS and DFS—time/space complexity and classic use cases.</summary>

- **Concise Answer:** Both visit every vertex and edge in $O(V + E)$ time. **BFS** uses a queue ($O(V)$ space, wide) and finds **shortest paths in unweighted graphs**; **DFS** uses a stack/recursion ($O(H)$ space, deep) and suits cycle detection, topological sort, and connected components.
- **Go Deeper:** On a deep narrow tree, BFS uses less memory; on a wide shallow tree (like a social graph with high branching factor), DFS uses less memory, though **Bidirectional BFS** cuts shortest-path search from $O(b^d)$ to $O(b^{d/2})$.
- **Likely Follow-Up:** *When must you mark a node `visited` in BFS?* -> **When pushing onto the queue**, not when popping—otherwise the same node gets enqueued multiple times, causing exponential blowup.
- **Common Trap:** Marking nodes visited only after popping from the BFS queue.
</details>

<details>
<summary>86. [Intermediate] [Core — editorial judgement] Compare shortest-path algorithms: BFS, Dijkstra, Bellman-Ford, and Floyd-Warshall.</summary>

- **Concise Answer:** **BFS** ($O(V+E)$) for unweighted graphs; **Dijkstra** ($O((V+E)\log V)$ with min-heap) for non-negative edge weights; **Bellman-Ford** ($O(VE)$) handles negative weights and detects negative cycles; **Floyd-Warshall** ($O(V^3)$) computes all-pairs shortest paths.
- **Go Deeper:** Dijkstra fails with negative edges because once a node is popped as "finalized," a later path through a negative edge could make it shorter.
- **Likely Follow-Up:** *How do you adapt Dijkstra to find the shortest path in a 0-1 weighted graph?* -> **0-1 BFS** using a deque (push 0-weight neighbors to front, 1-weight neighbors to back) in $O(V + E)$.
- **Common Trap:** Running Dijkstra on graphs with negative edge weights.
</details>

<details>
<summary>87. [Intermediate] [Core — editorial judgement] Explain Dynamic Programming (Top-Down Memoization vs Bottom-Up Tabulation) and when DP applies.</summary>

- **Concise Answer:** DP applies when a problem exhibits **optimal substructure** and **overlapping subproblems**. **Memoization** is top-down recursion + cache (computes only reachable states); **Tabulation** is bottom-up iteration over a table (no recursion stack, often allows space optimization).
- **Go Deeper:** Design steps: (1) define state clearly (`dp[i][j]` = ...), (2) write recurrence relation, (3) identify base cases and iteration order, (4) optimize rolling array space if `dp[i]` only depends on `dp[i-1]`.
- **Likely Follow-Up:** *How do you distinguish a DP problem from a Greedy problem?* -> Test if a local greedy choice can ever be invalidated by future choices (e.g., 0/1 Knapsack needs DP; Fractional Knapsack works with Greedy).
- **Common Trap:** Trying to force DP onto problems without overlapping subproblems (where divide-and-conquer suffices).
</details>

<details>
<summary>88. [Intermediate] [Common — editorial judgement] Compare QuickSort, MergeSort, and HeapSort on time, space, stability, and cache behavior.</summary>

- **Concise Answer:** **QuickSort**: $O(N \log N)$ avg / $O(N^2)$ worst, $O(\log N)$ stack, unstable, great cache locality. **MergeSort**: $O(N \log N)$ guaranteed, $O(N)$ extra space, **stable**, great for external/linked-list sorting. **HeapSort**: $O(N \log N)$ worst, $O(1)$ space, unstable, poor cache locality.
- **Go Deeper:** Production sorts use hybrids: **Timsort** (Python/Java objects: MergeSort + InsertionSort on natural runs, stable) and **Introsort** (C++ `std::sort`: QuickSort + HeapSort fallback if recursion exceeds $2\log N$ + InsertionSort for small partitions).
- **Likely Follow-Up:** *Why does stability matter in multi-key sorting?* -> Sorting by `name` then stably sorting by `department` preserves alphabetical `name` order within each `department`.
- **Common Trap:** Claiming QuickSort uses $O(1)$ space—recursion stack takes $O(\log N)$ average and $O(N)$ worst case.
</details>

<details>
<summary>89. [Intermediate] [Common — editorial judgement] Explain Topological Sort (Kahn's BFS vs DFS) and Cycle Detection.</summary>

- **Concise Answer:** Topological sort orders a Directed Acyclic Graph (DAG) so every edge $u \to v$ puts $u$ before $v$. **Kahn's algorithm** repeatedly pops nodes with in-degree `0` using a queue; if fewer than $V$ nodes are output, the graph has a cycle.
- **Go Deeper:** DFS-based cycle detection in directed graphs uses **3 states** (`unvisited`, `visiting/in-stack`, `visited`); seeing a `visiting` neighbor indicates a back-edge (cycle). Undirected cycle detection only needs 2 states (plus tracking `parent`).
- **Likely Follow-Up:** *Give a real-world use case for topological sort.* -> Build systems (`Make`/Bazel), task/DAG schedulers (Airflow), package dependency resolution, and course prerequisites.
- **Common Trap:** Using 2-state visited tracking for directed cycle detection (a cross-edge to an already finished node is not a cycle!).
</details>

<details>
<summary>90. [Intermediate] [Common — editorial judgement] Explain Union-Find (Disjoint Set Union) with Path Compression and Union by Rank.</summary>

- **Concise Answer:** DSU maintains disjoint sets with `find(x)` and `union(a, b)`. **Union by rank/size** attaches the shorter/smaller tree under the taller/larger one; **Path Compression** flattens trees during `find()`, giving $O(\alpha(N))$ amortized time per operation (inverse Ackermann, effectively constant).
- **Go Deeper:** Classic applications: Kruskal's Minimum Spanning Tree, dynamic connectivity queries, and detecting cycles in undirected graphs.
- **Likely Follow-Up:** *Can standard Union-Find handle edge deletions efficiently?* -> No; removing edges breaks compressed parent pointers (requires offline rollback or link-cut trees).
- **Common Trap:** Implementing `union` without rank/size or `find` without path compression, degrading to $O(N)$ chains.
</details>

<details>
<summary>91. [Basic] [Common — editorial judgement] Explain Big-O, Big-Omega, Big-Theta, and Amortized Analysis.</summary>

- **Concise Answer:** $O$ is an asymptotic upper bound, $\Omega$ is a lower bound, $\Theta$ is a tight bound; **Amortized analysis** averages total cost over a worst-case sequence of operations (e.g., dynamic array doubling is $O(1)$ amortized per push, even though individual resizes cost $O(N)$).
- **Go Deeper:** Unlike "average-case" analysis (which assumes random inputs), amortized $O(1)$ holds for *any* worst-case sequence of operations.
- **Likely Follow-Up:** *What happens if a dynamic array grows by a fixed `+10` elements instead of multiplying by `2x`?* -> Resizes happen every 10 pushes, making total cost $\Theta(N^2)$ and amortized cost $\Theta(N)$ per push!
- **Common Trap:** Confusing amortized time complexity with average-case (probabilistic) time complexity.
</details>

---

## 11. System Design Fundamentals (92–100)

<details>
<summary>92. [Intermediate] [Core — editorial judgement] Explain the CAP theorem and PACELC—and give concrete DB examples.</summary>

- **Concise Answer:** **CAP** says during a network partition (`P`), a distributed store must choose between Consistency (`C`, linearizability) and Availability (`A`). **PACELC** adds that *even without a partition* (`E`), systems trade off Latency (`L`) vs Consistency (`C`).
- **Go Deeper:** Because partitions are inevitable in distributed networks, "CA" isn't viable for distributed clusters. CP examples: ZooKeeper, etcd, HBase. AP examples: DynamoDB (eventual mode), Cassandra (tunable quorum). PACELC captures why Dynamo/Cassandra choose low latency over synchronous cross-DC consensus in normal operation.
- **Likely Follow-Up:** *What does $R + W > N$ mean in quorum-based stores?* -> Read quorum + Write quorum exceeds replication factor $N$, ensuring at least one overlapping node holds the latest write.
- **Common Trap:** Claiming a distributed system can guarantee C, A, and P simultaneously, or confusing CAP Availability ("every non-failing node responds") with 99.99% uptime.
</details>

<details>
<summary>93. [Intermediate] [Core — editorial judgement] Explain Consistent Hashing and why virtual nodes matter.</summary>

- **Concise Answer:** Consistent hashing maps both servers and keys onto a circular hash ring ($[0, 2^{32}-1]$); each key routes to the next server clockwise, so adding or removing a node only remaps $\approx K/N$ keys instead of shuffling nearly all keys as `hash(key) % N` does.
- **Go Deeper:** **Virtual nodes (vnodes)** place each physical server at many positions on the ring (e.g., 100–200 points), smoothing out uneven load distribution and allowing heterogeneous servers to take proportional shares.
- **Likely Follow-Up:** *What happens when a cache node dies in a consistent-hashing ring?* -> Only the keys owned by that node shift to its clockwise neighbor, avoiding a full cache-cluster cold miss.
- **Common Trap:** Thinking basic consistent hashing without virtual nodes distributes keys evenly across a small cluster (e.g., 3–5 nodes).
</details>

<details>
<summary>94. [Intermediate] [Core — editorial judgement] Compare caching strategies: Cache-Aside, Read-Through, Write-Through, and Write-Behind.</summary>

- **Concise Answer:** **Cache-Aside**: app reads cache, on miss reads DB and populates cache. **Read-Through**: cache itself fetches from DB on miss. **Write-Through**: writes go synchronously to cache and DB. **Write-Behind**: writes buffer in cache and flush asynchronously to DB (high throughput, data-loss risk on crash).
- **Go Deeper:** Cache-Aside is the most common pattern (Redis + Postgres). On updates, **update DB then invalidate (delete) cache** rather than updating cache directly to reduce stale-race windows.
- **Likely Follow-Up:** *How do you prevent a cache stampede when a hot key expires?* -> Singleflight/request coalescing, TTL jitter, or probabilistic early refresh.
- **Common Trap:** Using Write-Behind for financial/critical writes where losing un-flushed cache memory is unacceptable.
</details>

<details>
<summary>95. [Intermediate] [Core — editorial judgement] Compare Database Replication vs Sharding (Partitioning) and how to pick a shard key.</summary>

- **Concise Answer:** **Replication** copies the *same* data across nodes to scale reads and provide failover/HA; **Sharding** splits *different* subsets of rows across independent nodes to scale writes and total storage.
- **Go Deeper:** A good **shard key** has high cardinality, distributes writes evenly (no hot shards), and aligns with primary query patterns (e.g., `tenant_id` or `user_id`) so most queries hit a single shard instead of scatter-gathering all shards.
- **Likely Follow-Up:** *What becomes hard once you shard a relational database?* -> Cross-shard joins, cross-shard ACID transactions (requires 2PC/sagas), and global secondary indexes.
- **Common Trap:** Sharding by `created_at` timestamp, which directs 100% of current writes to the single newest shard!
</details>

<details>
<summary>96. [Intermediate] [Core — editorial judgement] Compare L4 vs L7 Load Balancing and common routing algorithms.</summary>

- **Concise Answer:** **L4 (Transport)** load balancers route based on IP/TCP/UDP ports with minimal overhead (can pass through TLS); **L7 (Application)** load balancers terminate TLS/HTTP and route by URL path, headers, or cookies. Algorithms: Round Robin, Weighted, Least Connections, and Consistent Hashing.
- **Go Deeper:** **Least Connections** outperforms Round Robin when request durations vary widely (e.g., fast metadata vs slow exports). L7 enables Canary routing, auth/rate-limiting at the edge, and HTTP/2->HTTP/1.1 translation.
- **Likely Follow-Up:** *Why do L7 load balancers need `X-Forwarded-For`?* -> Because the L7 proxy opens a new backend TCP connection, replacing the original client IP unless forwarded in a header (or PROXY protocol).
- **Common Trap:** Assuming Round Robin distributes load evenly when requests have heterogeneous processing times.
</details>

<details>
<summary>97. [Intermediate] [Common — editorial judgement] Compare Rate Limiting algorithms: Token Bucket, Leaky Bucket, Fixed Window, and Sliding Window Log/Counter.</summary>

- **Concise Answer:** **Token Bucket** allows controlled bursts up to capacity while enforcing steady refill rate; **Leaky Bucket** smooths output to a constant rate; **Fixed Window** is simple but allows `2x` boundary bursts; **Sliding Window Counter** approximates sliding-window accuracy with $O(1)$ memory.
- **Go Deeper:** Distributed rate limiters typically store counters in Redis using atomic Lua scripts to avoid race conditions between read-check-increment.
- **Likely Follow-Up:** *What HTTP status code and header should a rate-limited API return?* -> `429 Too Many Requests` with `Retry-After` (and optional `X-RateLimit-*` headers).
- **Common Trap:** Using Fixed Window counters for strict limits without noticing the boundary-spike loophole (e.g., 100 req at `00:59` + 100 req at `01:00` = 200 req in 2 seconds).
</details>

<details>
<summary>98. [Intermediate] [Common — editorial judgement] Compare Message Queues (RabbitMQ/SQS) vs Event Streaming Logs (Kafka) and Dead Letter Queues (DLQ).</summary>

- **Concise Answer:** **Task Queues** (SQS/RabbitMQ) route work items to competing consumers and delete messages after `ack`; **Event Logs** (Kafka) append immutable partitioned records retained by time/size, allowing multiple consumer groups to replay history independently.
- **Go Deeper:** A **Dead Letter Queue (DLQ)** captures messages that fail processing after $K$ retries so "poison pills" don't block the main queue/partition forever. Ordering in Kafka is guaranteed *within a partition*, not globally across partitions.
- **Likely Follow-Up:** *How do you preserve per-user event ordering in Kafka while scaling horizontally?* -> Partition by `user_id` so all events for one user land in the same partition.
- **Common Trap:** Assuming Kafka deletes messages as soon as a consumer reads them, or expecting global ordering across multiple partitions.
</details>

<details>
<summary>99. [Intermediate] [Common — editorial judgement] Compare SQL (Relational) vs NoSQL (Document, Key-Value, Wide-Column, Graph)—how do you choose?</summary>

- **Concise Answer:** Choose **SQL** (Postgres/MySQL) for structured schemas, complex joins, ad-hoc queries, and strong ACID transactions; choose **NoSQL** for massive horizontal write scale, simple key/partition access patterns (DynamoDB/Cassandra), flexible documents, or deep relationship traversal (Graph DB).
- **Go Deeper:** Modern Postgres handles JSONB, full-text search, and vectors well up to tens of terabytes; don't abandon SQL prematurely unless write throughput, multi-region active-active, or specialized data models demand it.
- **Likely Follow-Up:** *Why are joins expensive or unsupported in distributed NoSQL stores like DynamoDB/Cassandra?* -> Data is partitioned across nodes by partition key; cross-node joins would require expensive network scatter-gather.
- **Common Trap:** Saying "NoSQL is always faster and more scalable than SQL" without specifying the access pattern.
</details>

<details>
<summary>100. [Advanced] [Common — editorial judgement] Explain the Outbox Pattern and Saga Pattern for reliable distributed transactions.</summary>

- **Concise Answer:** **Transactional Outbox** writes domain state and an outbox event in the *same local DB transaction*, then a relay publishes events to the broker (avoiding dual-write inconsistency). **Saga** coordinates multi-service workflows as sequential local transactions paired with **compensating actions** on failure.
- **Go Deeper:** Never update a DB and publish to Kafka in two separate non-atomic calls—if the app crashes in between, state and events diverge. Sagas trade strict isolation (intermediate states are visible) for high availability over 2PC (Two-Phase Commit), which blocks if a coordinator fails.
- **Likely Follow-Up:** *Compare Choreography vs Orchestration in Sagas.* -> Choreography: services react to events directly (decoupled, harder to trace for complex flows); Orchestration: a central coordinator directs steps (clearer state machine, one extra component).
- **Common Trap:** Relying on Two-Phase Commit (2PC) across independent microservices over WANs, creating a blocking single point of failure.
</details>

---

**Navigation:** [Previous: How to Answer Technical Questions](./how-to-answer-technical-questions.md) | [Interview Bank Index](./README.md) | [Next: Rapid-Fire One-Liners by Subject](./rapid-fire-one-liners-by-subject.md)
