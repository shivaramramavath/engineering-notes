# Inter-Process Communication (IPC)

> **Summary:** Because processes have isolated virtual address spaces, the OS provides IPC mechanisms—pipes, shared memory, message queues, sockets, and signals—to exchange data and coordinate execution safely.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [`fork()`, `exec()`, and `wait()`](./02-fork-exec-wait.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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
**Inter-Process Communication (IPC)** is the set of OS-provided mechanisms that allow independent processes to share data or synchronize actions across isolated address spaces. The five classic IPC mechanisms are:
1. **Pipes (Anonymous & Named FIFOs):** Unidirectional byte streams buffered in the kernel.
2. **Shared Memory (`shm_open` + `mmap`):** Maps the *same* physical RAM frames into two or more processes' virtual address spaces for zero-copy communication.
3. **Message Queues (POSIX `mq_*` / System V):** Kernel-managed linked lists of structured, discrete messages (often with priorities).
4. **Sockets (Unix Domain & Network TCP/UDP):** Bidirectional endpoints supporting same-host (`AF_UNIX`) or cross-network (`AF_INET`) communication.
5. **Signals (`kill`, `sigaction`):** Asynchronous software notifications of events (`SIGINT`, `SIGTERM`, `SIGCHLD`), carrying no arbitrary payload (except `sigqueue` integer/pointer).

## 2. Why It Exists
Process isolation is a superpower for security and stability, but real systems are built from cooperating processes:
- A shell pipeline (`cat log.txt | grep ERROR | wc -l`) needs to stream stdout from one process to stdin of the next.
- A web server (`nginx`) needs to forward HTTP requests to an application worker (`gunicorn`) or database (`postgres`).
- A video decoder needs to pass 4K frames to a compositor without copying gigabytes per second through the kernel.

## 3. Intuition & Analogy
Think of **isolated office cubicles** (processes):
- **Pipe:** A pneumatic tube connecting two adjacent desks—one-way, FIFO byte stream.
- **Shared Memory:** A shared whiteboard in the hallway—fastest way to share huge diagrams (zero copying!), *but* two people writing at once will smear it unless they coordinate with a talking stick (**semaphore/mutex**).
- **Message Queue:** An office mailbox with numbered priority slots—discrete envelopes, no need for both people to be at their desks simultaneously.
- **Socket:** An intercom/telephone—works inside the building (`Unix Domain Socket`) or across the world (`TCP/IP`).
- **Signal:** Tapping someone on the shoulder or pulling a fire alarm—instant notification ("stop!" / "reload config!"), not meant for sending documents.

## 4. How It Works
Two fundamental IPC models exist: **Message Passing (Kernel-Mediated)** vs. **Shared Memory (Direct RAM)**:

```mermaid
flowchart TB
    subgraph MP["Message Passing (Pipes, Message Queues, Sockets)"]
        P1["Process A"] -->|"1. write() syscall (Copy to Kernel)"| KBuf["Kernel Buffer"]
        KBuf -->|"2. read() syscall (Copy to User)"| P2["Process B"]
    end

    subgraph SM["Shared Memory (shm_open + mmap)"]
        PA["Process A (User VA)"] -->|"Direct load/store (0 syscalls)"| Phys["Shared Physical RAM Frames"]
        PB["Process B (User VA)"] -->|"Direct load/store (0 syscalls)"| Phys
    end
```

- **Message Passing (Pipes, Sockets, MQs):** Requires at least **two copies** (User A -> Kernel Buffer -> User B) and syscalls on every transfer, *but* the kernel automatically handles synchronization (blocking readers when empty, writers when full).
- **Shared Memory:** Requires syscalls *only* during setup (`shm_open`, `mmap`). Afterward, processes read/write at RAM speed with **zero kernel involvement**—but the programmer *must* add explicit synchronization (POSIX semaphores or shared mutexes) to prevent race conditions.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Anonymous Pipe (`pipe()`)** | Unidirectional kernel buffer (`fd[0]` read, `fd[1]` write) usable only between related processes (parent/child via `fork`). |
| **Named Pipe (FIFO, `mkfifo`)** | A pipe with a filesystem path entry, allowing unrelated processes to open and communicate through it. |
| **Unix Domain Socket (`AF_UNIX`)** | Bidirectional local socket using filesystem paths or abstract names; skips TCP/IP network stack overhead. |
| **Shared Memory (`shm_open`/`mmap`)** | Fastest IPC; maps shared physical pages into multiple processes' page tables. |
| **Signal (`SIGTERM`, `SIGKILL`)** | Asynchronous kernel-delivered notification interrupting a process's normal flow. |
| **Zero-Copy** | Transferring data without CPU copying between user and kernel buffers. |

## 6. Worked Example / Numerical
**Scenario — Transferring `1 GiB` (`1,073,741,824` bytes) Between Two Processes:**
Compare a **Pipe** (`64 KiB` kernel buffer, `64 KiB` chunks) vs. **Shared Memory** (`mmap` + semaphore):
Assume:
- Syscall overhead (`read` or `write`) = `0.25 µs`
- Kernel-user `memcpy` bandwidth = `20 GiB/s` (`50 ms` per GiB)

1. **Pipe (`64 KiB` chunks):**
   - Number of chunks = `1 GiB / 64 KiB = 16,384` chunks.
   - Syscalls = `16,384 write + 16,384 read = 32,768` syscalls -> `32,768 * 0.25 µs = 8.19 ms`.
   - Memory copies = `2` copies per byte (User A -> Pipe -> User B) -> `2 * 50 ms = 100 ms`.
   - **Total pipe transfer overhead ≈ `108.2 ms`** (plus context switches).
2. **Shared Memory:**
   - Producer writes directly into shared RAM (`1` write = `~50 ms`, or `0 ms` if data is generated in-place!), posts 1 semaphore, Consumer reads in-place.
   - **Zero kernel copies, ~2 syscalls total** (saving >50% bandwidth and tens of thousands of syscalls).

## 7. Advantages, Disadvantages & Trade-Offs
- **Pipes:** Dead simple, built-in flow control, great for streaming pipelines; but unidirectional, byte-stream only (no message boundaries), and anonymous pipes only work between related processes.
- **Shared Memory:** Unbeatable throughput/latency for large payloads; but **no built-in synchronization** (easy to introduce race conditions) and tricky across separate machines.
- **Message Queues:** Built-in message boundaries and priorities; but extra kernel copies and size limits (`msgmax`).
- **Sockets (`AF_UNIX` / `AF_INET`):** Bidirectional, supports multiple clients (`accept()`), and `AF_INET` scales seamlessly across hosts; slightly heavier setup than pipes.
- **Signals:** Great for lifecycle/control (`SIGTERM`, `SIGHUP` config reload); terrible for data transfer (async-signal-safety hazards, signals can coalesce/drop if queued).

## 8. Comparison Table
| Mechanism | Direction | Scope | Data Unit | Sync Included? | Relative Speed |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Anonymous Pipe** | Unidirectional | Related processes | Byte stream | Yes (kernel) | Fast |
| **Named Pipe (FIFO)** | Unidirectional* | Same host (any proc) | Byte stream | Yes (kernel) | Fast |
| **Message Queue** | Bidirectional | Same host (any proc) | Discrete messages | Yes (kernel) | Medium |
| **Shared Memory** | Bidirectional | Same host (any proc) | Raw RAM bytes | **No** (user must sync) | **Fastest** |
| **Unix Domain Socket** | Bidirectional | Same host (any proc) | Stream or Datagrams | Yes (kernel) | Fast |
| **TCP/UDP Socket** | Bidirectional | Local or Network | Stream or Datagrams | Yes (kernel) | Slower (net stack) |
| **Signals** | One-way notify | Same host | Signal # (+ small int) | Asynchronous | N/A (control only) |

*\*Note: A FIFO can be opened read-write, though two separate FIFOs are normally used for full-duplex.*

## 9. Real-World Usage
- **Shell Pipelines:** `ps aux | grep nginx` uses anonymous `pipe()` + `dup2()`.
- **Docker / Postgres / Nginx:** `AF_UNIX` Unix Domain Sockets (`/var/run/docker.sock`, `/run/postgresql/.s.PGSQL.5432`) for fast local client-server IPC without TCP handshake/checksum overhead.
- **Browsers & Wayland:** Chromium and Wayland compositors pass multi-megabyte rendered framebuffers via `memfd_create` + `mmap` shared memory while sending small control commands over Unix Domain Sockets.
- **Graceful Shutdown (`SIGTERM` vs. `SIGKILL`):** Kubernetes/systemd send `SIGTERM` (catchable) first, waiting before sending `SIGKILL` (uncatchable). See [Linux](../../../04-devops/linux/README.md).

## 10. Common Misconceptions
1. **"Shared memory is automatically thread/process-safe."** — False! The kernel maps the same physical pages into both processes, but it does *not* serialize reads and writes. Without a semaphore or atomic/futex, concurrent writes cause data corruption.
2. **"Signals are queued reliably like a message queue."** — False for standard POSIX signals (`1–31`): if `SIGINT` arrives three times while blocked or being handled, the kernel sets a single pending bitmask—two of them are **lost/coalesced** (only POSIX Real-Time signals `SIGRTMIN..SIGRTMAX` queue).
3. **"Unix Domain Sockets (`AF_UNIX`) go through the TCP/IP network stack."** — False. `AF_UNIX` stays strictly inside the kernel's local socket layer—no IP routing, no TCP congestion control, and can even pass open **file descriptors** (`SCM_RIGHTS`) between unrelated processes!

## 11. Quick Revision
- **5 Core IPCs:** Pipes, Shared Memory, Message Queues, Sockets, Signals.
- **Fastest IPC:** Shared Memory (`shm_open` + `mmap`) — zero kernel copies after setup, *requires* external synchronization.
- **Pipes:** Unidirectional byte streams; anonymous pipes require parent/child (`fork`); FIFOs use a filesystem path.
- **Unix Domain Sockets (`AF_UNIX`):** Bidirectional, local-only, faster than `127.0.0.1` TCP, can pass FDs.
- **Signals:** Async notifications (`SIGTERM` catchable, `SIGKILL`/`SIGSTOP` uncatchable); standard signals coalesce.
- **1-Minute Spoken Interview Answer:** "Because processes have isolated virtual address spaces, the OS provides IPC mechanisms to communicate. Pipes give a simple unidirectional byte stream between related processes (or unrelated ones via named FIFOs). Message queues pass discrete, prioritized messages through the kernel. Sockets—especially Unix Domain Sockets locally or TCP sockets over a network—provide bidirectional client-server channels. Signals are asynchronous notifications like `SIGTERM` for control events, not bulk data. Finally, shared memory (`mmap`/`shm_open`) is the fastest IPC because it maps the same physical RAM into multiple processes for zero-copy access, though unlike kernel-buffered IPCs, it requires explicit synchronization like semaphores or mutexes to avoid race conditions."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is Shared Memory the fastest IPC mechanism, and what is its main catch?</summary>

- **Concise Answer (2–5 sentences):** Shared memory maps the same physical RAM pages directly into the virtual address spaces of multiple processes. Once mapped, processes read and write data at native memory speed with zero system calls and zero kernel-to-user buffer copies. The catch is that the OS provides **no built-in synchronization**, so processes must use semaphores, mutexes, or atomics to prevent race conditions.
- **Go Deeper:** In Linux, `shm_open()` + `mmap(MAP_SHARED)` (or `memfd_create()`) sets up the shared mapping; a `pthread_mutex_t` with `PTHREAD_PROCESS_SHARED` can live inside the shared region itself.
- **Likely Follow-Up:** What happens if Process A crashes while holding a shared-memory mutex? *Answer:* Process B deadlocks unless `PTHREAD_MUTEX_ROBUST` is used to detect `EOWNERDEAD` and recover.
- **Common Trap:** Saying shared memory is faster "because it doesn't use virtual memory"—it *does* use virtual memory, mapping different virtual addresses to the same physical frames.
</details>

<details>
<summary>2. [Basic] What is the difference between an Anonymous Pipe and a Named Pipe (FIFO)?</summary>

- **Concise Answer (2–5 sentences):** An **anonymous pipe** (`pipe()`) has no filesystem name and can only be shared between processes with a common ancestor (inherited across `fork()`). A **named pipe / FIFO** (`mkfifo`) creates a special file entry in the filesystem so completely unrelated processes can open it by path and communicate.
- **Go Deeper:** Both are unidirectional kernel ring buffers (default `64 KiB` on modern Linux) and do not store data on disk—even a FIFO's path is just a rendezvous point.
- **Likely Follow-Up:** What happens if a process writes to a pipe whose read end is closed by all readers? *Answer:* The kernel sends `SIGPIPE` to the writer (defaulting to termination) or returns `-1` with `EPIPE` if `SIGPIPE` is ignored.
- **Common Trap:** Thinking a Named Pipe writes data to the hard drive/SSD.
</details>

<details>
<summary>3. [Basic] Why can't `SIGKILL` (`kill -9`) or `SIGSTOP` be caught or ignored by a process?</summary>

- **Concise Answer (2–5 sentences):** The OS reserves `SIGKILL` and `SIGSTOP` as uncatchable, unblockable kernel controls so an administrator or the OOM killer always has a guaranteed way to terminate or pause a hung or misbehaving process. By contrast, `SIGTERM` (`kill -15`) *can* be caught so a program can flush buffers, close DB connections, and exit cleanly.
- **Go Deeper:** Even `SIGKILL` cannot interrupt a process stuck in `D` (uninterruptible sleep) state until its underlying kernel I/O returns.
- **Likely Follow-Up:** What is `SIGHUP` commonly used for in daemons like Nginx? *Answer:* Reloading configuration files without dropping active connections.
- **Common Trap:** Using `kill -9` as the first choice in production scripts, bypassing graceful shutdown hooks.
</details>

<details>
<summary>4. [Intermediate] Compare Unix Domain Sockets (`AF_UNIX`) vs. Loopback TCP (`127.0.0.1`).</summary>

- **Concise Answer (2–5 sentences):** Both provide reliable, bidirectional byte streams on the same host, but **Unix Domain Sockets** operate entirely inside the kernel's local IPC layer, skipping IP routing, TCP headers, checksums, and congestion control—yielding lower latency and higher throughput. `AF_UNIX` also supports filesystem permission checks (`chmod` on the `.sock` file) and passing open file descriptors (`SCM_RIGHTS`).
- **Go Deeper:** `127.0.0.1` TCP is still preferred when you want uniform network config or plan to move the service to a remote host later without code changes.
- **Likely Follow-Up:** Can an `AF_UNIX` socket work across two Docker containers? *Answer:* Yes, if you bind-mount the `.sock` file into both containers (which is how Docker-in-Docker tools mount `/var/run/docker.sock`).
- **Common Trap:** Assuming `127.0.0.1` skips all TCP/IP overhead—it still builds TCP/IP packets in software on the loopback interface.
</details>

<details>
<summary>5. [Intermediate] Why is writing complex code (like `malloc` or `printf`) inside a signal handler dangerous?</summary>

- **Concise Answer (2–5 sentences):** A signal can interrupt a process at *any* arbitrary instruction, including right in the middle of `malloc()` while the thread holds the heap's internal lock. If the signal handler also calls `malloc()` or `printf()`, it will try to re-acquire the same lock and **self-deadlock** (or corrupt global state).
- **Go Deeper:** Only **async-signal-safe** functions (listed in `signal-safety(7)`, like `write()`, `_exit()`, or setting a `volatile sig_atomic_t` flag) are safe inside a signal handler.
- **Likely Follow-Up:** What is the "self-pipe trick" or `signalfd`? *Answer:* Converting async signals into bytes written to a pipe (or `signalfd`) so an `epoll` event loop can handle them synchronously and safely.
- **Common Trap:** Thinking `volatile` alone makes arbitrary C library calls safe inside signal handlers.
</details>

<details>
<summary>6. [Intermediate] Compare Pipes vs. Message Queues.</summary>

- **Concise Answer (2–5 sentences):** A **pipe** provides an unstructured byte stream—if a writer sends two 100-byte writes, the reader might read all 200 bytes in one `read()`. A **message queue** preserves **message boundaries** (each `mq_receive` returns one complete message), supports message **priorities**, and persists in the kernel even if no process currently holds it open.
- **Go Deeper:** Pipes have simpler `poll`/`epoll` integration in standard POSIX, whereas Linux POSIX message queues (`mq_open`) also return file descriptors compatible with `epoll`.
- **Likely Follow-Up:** When is a pipe preferred over a message queue? *Answer:* Streaming large continuous data (like `tar | gzip`) where framing isn't needed and `stdin`/`stdout` redirection is used.
- **Common Trap:** Assuming `write(pipe_fd, msg, 100)` guarantees the reader receives *exactly* 100 bytes per `read()` (though writes <= `PIPE_BUF`, 4096 B on Linux, are guaranteed atomic/non-interleaved).
</details>

<details>
<summary>7. [Advanced] How does `PIPE_BUF` affect concurrent writers to a single pipe?</summary>

- **Concise Answer (2–5 sentences):** POSIX guarantees that any `write()` to a pipe of size `<= PIPE_BUF` (`4,096 bytes` on Linux) is **atomic**—its bytes will not be interleaved with bytes from another concurrent writer process. Writes larger than `PIPE_BUF` may be split and interleaved arbitrarily with other writers.
- **Go Deeper:** Note that `PIPE_BUF` (4 KiB atomicity limit) is distinct from the total pipe buffer capacity (default 64 KiB on Linux).
- **Likely Follow-Up:** How do worker processes safely log short lines to a shared pipe? *Answer:* Keep each log write under `4 KiB` in a single `write()` call.
- **Common Trap:** Confusing `PIPE_BUF` (4 KiB) with total pipe capacity (64 KiB).
</details>

<details>
<summary>8. [Advanced] How can two unrelated processes pass an open file descriptor (e.g., an accepted TCP connection) from one process to another?</summary>

- **Concise Answer (2–5 sentences):** Using a **Unix Domain Socket** (`AF_UNIX`) with `sendmsg()` / `recvmsg()` and the `SCM_RIGHTS` ancillary control message. The kernel duplicates the underlying open file description into the receiving process's file descriptor table (assigning it a new FD number in the receiver that points to the exact same open socket/file).
- **Go Deeper:** This is how privilege-separated daemons (like OpenSSH) or zero-downtime server upgrades hand off live TCP connections from a privileged listener process to an unprivileged worker.
- **Likely Follow-Up:** Why can't you just send the integer `fd = 5` over a pipe? *Answer:* FD integers are strictly local indices into each process's own FD table; `5` in Process B means something completely different (or nothing) than `5` in Process A.
- **Common Trap:** Thinking you can share FDs between unrelated processes just by passing the integer number.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Choose the best IPC mechanism for each requirement:
   (a) Streaming stdout of `find` into `xargs` on the command line.
   (b) Sharing a `30 MB` 4K video frame 60 times/sec between a decoder and renderer on the same machine.
   (c) Telling a background daemon to reload its config file.
   (d) A local database server accepting queries from 50 client processes on the same Linux host.
   - **Solution:** (a) Anonymous Pipe, (b) Shared Memory (`mmap` + semaphore/futex), (c) Signal (`SIGHUP`), (d) Unix Domain Socket (`AF_UNIX`).
2. **Problem:** Two processes communicate via a `1 GiB` shared memory ring buffer. Process A writes `1,000` messages/sec, and Process B reads them. Explain why you need *two* synchronization primitives (or a mutex + two condition variables / two semaphores: `empty_slots` and `full_slots`).
   - **Solution:** `full_slots` (initialized to 0) blocks Process B when the buffer is empty; `empty_slots` (initialized to `N`) blocks Process A when the buffer is full; and a mutex (if multiple producers/consumers) protects head/tail indices.

## 14. Further Reading
- [Linux Man-Page: `pipe(7)`](https://man7.org/linux/man-pages/man7/pipe.7.html)
- [Linux Man-Page: `shm_overview(7)`](https://man7.org/linux/man-pages/man7/shm_overview.7.html)
- [Linux Man-Page: `unix(7)`](https://man7.org/linux/man-pages/man7/unix.7.html)
- [Linux Man-Page: `signal-safety(7)`](https://man7.org/linux/man-pages/man7/signal-safety.7.html)

---
**Navigation:** [Previous: `fork()`, `exec()`, and `wait()`](./02-fork-exec-wait.md) | [Module Index](./README.md) | [Next: Zombie & Orphan Processes](./04-zombie-and-orphan-processes.md)
