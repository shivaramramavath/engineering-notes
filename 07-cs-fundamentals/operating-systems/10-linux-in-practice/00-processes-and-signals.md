# Linux Processes and Signals

> **Summary:** Linux represents every process and thread as a kernel `task_struct` identified by PID/PPID/PGID/SID, and coordinates asynchronous events and shutdowns using POSIX signals (`SIGTERM`, `SIGKILL`, `SIGINT`, `SIGHUP`, `SIGCHLD`).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [Process & PCB](../01-processes/README.md), [Interrupts & Traps](../00-foundations/README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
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
In Linux:
- A **process** is an executing program tracked by a kernel `task_struct` containing its **PID** (Process ID), **PPID** (Parent PID), **PGID** (Process Group ID), **SID** (Session ID), open file descriptors, and signal masks.
- A **signal** is a lightweight software interrupt delivered by the kernel to a process (or process group) to notify it of an event—such as a user pressing `Ctrl+C`, a child exiting, a segmentation fault, or a shutdown request.

---

## 2. Why It Exists
Processes need a fast, asynchronous mechanism to react to external events without constantly polling. Shells need to group pipelines (`cat a | grep b`) so `Ctrl+C` interrupts the entire pipeline at once (via **process groups**), and service managers need a clean two-step way to ask an application to flush buffers and exit (`SIGTERM`) before forcefully terminating a hung process (`SIGKILL`).

---

## 3. Intuition & Analogy
- **PID / PPID / PGID = Employee ID, Manager ID, and Project Team:** Every worker has a badge (PID) and reports to a manager (PPID). Workers collaborating on one pipeline belong to the same team (PGID) so a fire alarm (`SIGINT` to the foreground PGID) evacuates the whole team together.
- **`SIGTERM` vs `SIGKILL` = Polite Request vs Cutting the Power:** `SIGTERM` is tapping a chef on the shoulder: "Kitchen is closing—turn off the stove, save orders, and leave." `SIGKILL` is flipping the main breaker: the chef vanishes instantly, potentially leaving food burning on the grill (unflushed files, stale lockfiles).

---

## 4. How It Works
```mermaid
flowchart LR
    Sender["Sender (User Ctrl+C / kill / Kernel)"] -->|"kill(pid, sig)"| Kernel["Kernel sets pending bit in target task_struct"]
    Kernel -->|"Return to User Mode"| Check{"Blocked in signal mask?"}
    Check -->|"Yes (except SIGKILL/SIGSTOP)"| Pending["Stays pending until unmasked"]
    Check -->|"No"| Action{"Disposition"}
    Action -->|"SIG_DFL"| Default["Default action (Term / Core / Ign / Stop)"]
    Action -->|"SIG_IGN"| Ignore["Ignored"]
    Action -->|"Custom Handler"| Handler["Save context -> Run handler -> sigreturn()"]
```

### Key Standard Signals
| Signal | # | Default Action | Catchable / Ignorable? | Purpose |
| :--- | :-: | :--- | :---: | :--- |
| `SIGHUP` | 1 | Terminate | Yes | Terminal hangup; daemons often reload config |
| `SIGINT` | 2 | Terminate | Yes | Interrupt (`Ctrl+C` to foreground PGID) |
| `SIGQUIT` | 3 | Core dump | Yes | Quit with core dump (`Ctrl+\`) |
| `SIGKILL` | 9 | Terminate | **No** | Immediate kernel-enforced termination |
| `SIGSEGV` | 11 | Core dump | Yes | Invalid memory access (segfault) |
| `SIGPIPE` | 13 | Terminate | Yes | Writing to a pipe/socket with no reader |
| `SIGTERM` | 15 | Terminate | Yes | Polite termination request (graceful shutdown) |
| `SIGCHLD` | 17 | Ignore | Yes | Sent to parent when a child stops or exits |
| `SIGSTOP` | 19 | Stop (pause) | **No** | Pause process execution (`Ctrl+Z` sends `SIGTSTP` 20) |
| `SIGCONT` | 18 | Continue | Yes | Resume a stopped process |

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **`task_struct`** | Linux kernel C struct representing each process or kernel thread (PCB). |
| **PGID / SID** | Process Group ID (for job control/signals) and Session ID (controlling terminal). |
| **Signal Disposition** | Action on delivery: default (`SIG_DFL`), ignore (`SIG_IGN`), or custom handler (`sigaction`). |
| **Signal Mask** | Per-thread bitmask of signals temporarily blocked (`sigprocmask`) from delivery. |
| **Async-Signal-Safe** | Functions (like `write()`, `_exit()`) safe to call inside a signal handler without deadlocking. |
| **Exit Status (`$?`)** | 8-bit exit code (`0` = success; `128 + N` in shells when killed by signal `N`). |

---

## 6. Worked Example / Numerical
**Scenario:** A Kubernetes pod receives a stop request. Kubernetes sends `SIGTERM` (15) to PID 1 and waits a `terminationGracePeriodSeconds` of **30 s** before sending `SIGKILL` (9).
1. **Case A (Graceful Handler):** The server catches `SIGTERM`, stops accepting new HTTP requests, drains in-flight requests in **4.2 s**, closes DB pools, and calls `exit(0)`.
   - Total shutdown time = **4.2 s**; Exit code = **`0`**; Zero dropped requests.
2. **Case B (Hung / Ignored `SIGTERM`):** The server's main thread is deadlocked and ignores `SIGTERM`. After **30 s**, the kubelet sends `SIGKILL` (9).
   - Kernel terminates PID 1 immediately (cannot be caught).
   - Shell/container exit code = $128 + 9 = \mathbf{137}$ (`OOMKilled` also uses `SIGKILL` -> exit code `137`).
   - *(Similarly, `SIGSEGV` = 11 produces exit code $128 + 11 = \mathbf{139}$; `SIGTERM` without a handler produces $128 + 15 = \mathbf{143}$.)*

---

## 7. Advantages, Disadvantages & Trade-Offs
| Mechanism | Advantages | Disadvantages | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`SIGTERM` (Graceful)** | Allows closing sockets, flushing logs/buffers, and releasing locks cleanly. | Process can hang or intentionally ignore it, delaying shutdown. | Trades guaranteed instant kill for data integrity. |
| **`SIGKILL` (Forced)** | Guaranteed termination by the kernel even if user space is deadlocked. | No cleanup; can leave corrupted temp files or dropped connections. | Trades clean shutdown for guaranteed termination. |

---

## 8. Comparison Table
| Aspect | `SIGTERM` (15) | `SIGKILL` (9) | `SIGINT` (2) | `SIGHUP` (1) |
| :--- | :--- | :--- | :--- | :--- |
| **Catchable / Blockable?** | Yes | **No** | Yes | Yes |
| **Initiator** | `kill`, `systemd`, Kubernetes | `kill -9`, OOM killer | Terminal `Ctrl+C` | Terminal closed / `kill -HUP` |
| **Target** | Specific PID/PGID | Specific PID/PGID | Foreground PGID | Session leader / daemon |
| **Typical App Behaviour** | Graceful shutdown | Immediate kernel kill | Abort interactive work | Reload config without restart |

---

## 9. Real-World Usage
- **Container & Service Lifecycle:** `systemd`, Docker (`docker stop`), and Kubernetes all send `SIGTERM` first, wait a grace period (10 s in Docker, 30 s in K8s), and escalate to `SIGKILL` only if the process hasn't exited.
- **Zero-Downtime Reloads (Nginx / HAProxy):** Send `SIGHUP` to the master process to re-read `nginx.conf` and spawn new workers while old workers drain existing connections.

> **Practical Cross-Link:** For hands-on Linux process commands (`ps`, `top`, `kill`, `nohup`, job control), see [Linux](../../../04-devops/linux/README.md).

---

## 10. Common Misconceptions
1. **"`kill -9` is the normal way to stop a process."** — False. Always try `SIGTERM` (`kill <pid>`) first so the app can flush data and close DB connections; reserve `SIGKILL` (`kill -9`) as a last resort.
2. **"Signals are queued like a message queue."** — False for standard signals (1–31): they are stored as a **bitmask**, so sending `SIGUSR1` 10 times while it is blocked delivers it **only once** when unblocked (only POSIX real-time signals 34–64 are queued).
3. **"`SIGKILL` can kill a Zombie (`Z`) or Uninterruptible Sleep (`D`) process."** — False! A zombie is already dead (waiting for parent `wait()`), and a `D`-state process (stuck in kernel disk/NFS I/O) won't process any signal until its kernel I/O syscall returns.

---

## 11. Quick Revision
- Linux tracks processes/threads via **`task_struct`** with PID, PPID, PGID, and SID.
- **Signals** are asynchronous notifications delivered when returning from kernel mode to user mode.
- **`SIGTERM` (15)** = polite, catchable shutdown; **`SIGKILL` (9)** & **`SIGSTOP` (19)** = uncatchable kernel actions.
- Standard signals use a **pending bitmask** (coalesced, not queued).
- Shell exit code for signal $N$ is **$128 + N$** (`137` = `SIGKILL`, `139` = `SIGSEGV`, `143` = `SIGTERM`).
- Neither `SIGKILL` nor `SIGTERM` can terminate a **`Z` (zombie)** or **`D` (uninterruptible sleep)** process immediately.

- **1-Minute Spoken Interview Answer:** "In Linux, every process is represented by a `task_struct` with a PID, parent PID, process group ID, and session ID. Signals are lightweight asynchronous notifications delivered by the kernel—for instance, `SIGINT` when you press `Ctrl+C`, `SIGCHLD` when a child exits, or `SIGTERM` when a service manager requests shutdown. Standard signals are stored as a pending bitmask and handled when the process returns to user space. The crucial distinction is between `SIGTERM` (15), which a process can catch to drain requests and close files gracefully, and `SIGKILL` (9), which cannot be caught, blocked, or ignored because the kernel terminates the process immediately. In practice, systems like Docker and Kubernetes always send `SIGTERM` first, wait a grace period, and fall back to `SIGKILL` (exit code 137) only if the process hangs."

---

## 12. Interview Questions with Answers
> 8 distinct graded questions (`[Basic]`, `[Intermediate]`, `[Advanced]`).

<details>
<summary>1. [Basic] What is the difference between `SIGTERM` and `SIGKILL`?</summary>

- **Concise Answer (2–5 sentences):** `SIGTERM` (signal 15) is a polite termination request that a process can catch, block, or ignore—allowing it to flush buffers, close sockets, and exit cleanly. `SIGKILL` (signal 9) cannot be caught, blocked, or ignored; the kernel immediately destroys the process without letting user-space code run.
- **Go Deeper:** `docker stop` and Kubernetes pod termination send `SIGTERM`, wait a timeout (10 s / 30 s), and only send `SIGKILL` if the process is still alive.
- **Likely Follow-Up:** What exit code does a process killed by `SIGKILL` produce in Bash/Docker? *`137` ($128 + 9$).*
- **Common Trap:** Using `kill -9` by default, which can corrupt open files or leave orphaned locks.
</details>

<details>
<summary>2. [Basic] Why can't you `kill -9` a Zombie (`Z`) process?</summary>

- **Concise Answer (2–5 sentences):** A zombie process is already terminated—its memory, open files, and execution context have already been freed, so there is no running code left to receive a signal. It only remains as a tiny entry in the process table holding its exit status until its parent calls `wait()` / `waitpid()`.
- **Go Deeper:** To clear zombies, either signal the parent to reap (`SIGCHLD` if supported) or terminate the parent process so `init` (PID 1) adopts and reaps the zombies.
- **Likely Follow-Up:** What about a process in `D` (Uninterruptible Sleep) state? *`kill -9` stays pending and will not kill it until the blocking kernel I/O (e.g., hung NFS mount or failing disk) completes or times out.*
- **Common Trap:** Saying "zombies consume lots of RAM and CPU." They consume 0 CPU and 0 user-space RAM—only a PID slot.
</details>

<details>
<summary>3. [Intermediate] How does `Ctrl+C` terminate an entire pipeline like `cat big.log | grep error`?</summary>

- **Concise Answer (2–5 sentences):** The shell places all processes in a pipeline (`cat` and `grep`) into the same **foreground Process Group (PGID)**. When you press `Ctrl+C`, the terminal driver sends `SIGINT` to every process in that foreground PGID simultaneously, not just one PID.
- **Go Deeper:** Background jobs (`cmd &`) are placed in a separate PGID so `Ctrl+C` only hits the foreground job.
- **Likely Follow-Up:** What happens if `grep` exits early (e.g., `grep -q` finds a match)? *The kernel sends `SIGPIPE` to `cat` on its next write to the broken pipe, terminating `cat` cleanly.*
- **Common Trap:** Thinking the shell manually loops over PIDs to send `SIGINT`; the kernel TTY driver sends it to the foreground PGID.
</details>

<details>
<summary>4. [Intermediate] Why is it dangerous to call `printf()` or `malloc()` inside a C signal handler?</summary>

- **Concise Answer (2–5 sentences):** Signals interrupt normal execution asynchronously at any instruction. If the main thread was inside `malloc()` holding the heap mutex when the signal arrived, calling `malloc()` or `printf()` (which allocates/locks stdio buffers) inside the signal handler will **deadlock** the process on its own lock.
- **Go Deeper:** POSIX defines a strict list of **async-signal-safe** functions (e.g., `write()`, `_exit()`, `sig_atomic_t` flag updates). Best practice is to set a `volatile sig_atomic_t` flag or write 1 byte to a self-pipe and handle the logic in the main event loop.
- **Likely Follow-Up:** Why `_exit()` instead of `exit()`? *`exit()` flushes stdio buffers and runs `atexit` handlers (not async-signal-safe), whereas `_exit()` traps straight to the kernel.*
- **Common Trap:** Assuming single-threaded programs cannot deadlock on locks.
</details>

<details>
<summary>5. [Intermediate] Why do standard signals get lost if sent repeatedly in a tight loop?</summary>

- **Concise Answer (2–5 sentences):** Standard POSIX signals (1–31) are tracked in a per-process/per-thread **pending bitmask**, not a queue. If `SIGUSR1` is already pending (because the process hasn't returned from kernel mode or has masked it), sending `SIGUSR1` 50 more times simply sets the same bit to `1`, delivering the handler only once.
- **Go Deeper:** If you need queued signals with payloads, POSIX provides **real-time signals** (`SIGRTMIN` to `SIGRTMAX`), which are queued in order.
- **Likely Follow-Up:** How should a parent `SIGCHLD` handler reap children if multiple children exit at the exact same time? *Loop `while (waitpid(-1, &status, WNOHANG) > 0)` instead of calling `wait()` once, because multiple `SIGCHLD`s may coalesce into one.*
- **Common Trap:** Calling `wait()` only once inside a `SIGCHLD` handler, which leaks zombies under load.
</details>

<details>
<summary>6. [Intermediate] What is the difference between `SIGHUP` for a terminal shell vs a daemon like Nginx?</summary>

- **Concise Answer (2–5 sentences):** Originally, `SIGHUP` (hangup) notified processes that the user's serial/SSH terminal disconnected, causing them to terminate by default. Because background daemons have no controlling terminal, they repurpose `SIGHUP` as a convention to **reload configuration files** without dropping connections or restarting.
- **Go Deeper:** Running `nohup cmd &` sets `SIGHUP` to `SIG_IGN` so closing the SSH session does not kill the background job.
- **Likely Follow-Up:** Why does `kill -HUP 1` reload configs in some daemons? *Wait—never `kill -HUP 1` unless you know what PID 1 does (for `systemd`, `SIGHUP` reloads daemon config, whereas for a custom app it might kill PID 1!).*
- **Common Trap:** Assuming `SIGHUP` always reloads config for every program; if a program doesn't install a handler, `SIGHUP` kills it!
</details>

<details>
<summary>7. [Advanced] Why does PID 1 in Linux ignore `SIGTERM` and `SIGINT` unless it explicitly installs a handler?</summary>

- **Concise Answer (2–5 sentences):** The Linux kernel treats PID 1 specially: it suppresses default signal dispositions (`SIG_DFL` = Terminate) for `SIGTERM` and `SIGINT` unless PID 1 explicitly registers a custom signal handler. This protects `init` on a normal Linux host from accidental `kill` commands, but in a Docker container it means an app running as PID 1 (like `node` or `python`) ignores `SIGTERM` from `docker stop` unless wrapped in `tini` or given an explicit handler!
- **Go Deeper:** That is why `docker stop` often hangs for 10 seconds and then sends `SIGKILL` (exit 137) when a shell script or Node.js app runs directly as PID 1 without signal handling.
- **Likely Follow-Up:** How do you fix this in containers? *Use `docker run --init` (which injects `tini` as PID 1) or handle `SIGTERM` explicitly in the app.*
- **Common Trap:** Blaming Docker for ignoring `SIGTERM` when it's actually Linux's special PID 1 signal-protection rule.
</details>

<details>
<summary>8. [Advanced] In a multi-threaded process, which thread receives a signal?</summary>

- **Concise Answer (2–5 sentences):** It depends on how the signal was generated. Hardware-fault signals (`SIGSEGV`, `SIGFPE`, `SIGBUS`) are **thread-directed** to the exact thread that caused the fault. Asynchronous process-directed signals (`kill(pid, SIGTERM)`) are delivered to **any one** thread in the process that currently does not have that signal blocked in its thread signal mask.
- **Go Deeper:** Multi-threaded C/Go/Rust programs often block `SIGTERM`/`SIGINT` in all worker threads and dedicate a single thread (using `sigwait()`) to handle signals synchronously without async-signal-safety hazards.
- **Likely Follow-Up:** Can you send a signal to a specific thread? *Yes, via `pthread_kill()` or the `tgkill()` syscall.*
- **Common Trap:** Assuming signals always run on the `main()` thread.
</details>

---

## 13. Practice Problems with Solutions
**Problem 1:** A Kubernetes pod exits with status code **`143`**, and another exits with **`137`**. What signals terminated each pod?

<details>
<summary>Solution</summary>

Shells and container runtimes encode signal termination as $128 + \text{signal number}$:
- **Exit code `143`:** $143 - 128 = 15 \implies$ **`SIGTERM`** (process had no custom handler and terminated with default action).
- **Exit code `137`:** $137 - 128 = 9 \implies$ **`SIGKILL`** (either grace period expired or the kernel OOM killer terminated it).

</details>

---

## 14. Further Reading
- [`signal(7)` — Linux Manual Page](https://man7.org/linux/man-pages/man7/signal.7.html)
- [`signal-safety(7)` — Async-Signal-Safe Functions](https://man7.org/linux/man-pages/man7/signal-safety.7.html)
- [`credentials(7)` — PID, PGID, SID](https://man7.org/linux/man-pages/man7/credentials.7.html)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Permissions and Users](./01-permissions-and-users.md)
