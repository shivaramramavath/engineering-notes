# `fork()`, `exec()`, and `wait()`

> **Summary:** Unix/Linux separates process creation (`fork`), program replacement (`exec`), and parent synchronization (`wait`) into three orthogonal system calls, optimized by Copy-on-Write (CoW).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Process States & Context Switching](./01-process-states-and-context-switch.md) |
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
In POSIX/Unix operating systems, launching a new program uses three distinct primitives:
- **`fork()`:** Clones the calling (parent) process to create a nearly identical **child process**. Returns `0` to the child, the child's `PID` (`> 0`) to the parent, and `-1` on error.
- **`exec` family (`execve`, `execl`, `execvp`):** Replaces the calling process's *entire* virtual address space (Text, Data, BSS, Heap, Stack) with a new executable program from disk—keeping the **same PID** and open file descriptors (unless `FD_CLOEXEC` is set). Does not return on success.
- **`wait()` / `waitpid()`:** Blocks the parent until a child terminates, retrieves the child's exit status, and **reaps** the child's remaining PCB entry.

## 2. Why It Exists
Why not a single `spawn("ls", ...)` syscall like Windows `CreateProcess()`?
Because separating `fork()` and `exec()` gives the child a window *between* `fork()` and `exec()`—while it still runs the parent's code—to:
- Redirect `stdin`/`stdout`/`stderr` via `dup2()` (how `ls > out.txt` and pipes `cmd1 | cmd2` work!).
- Change working directory (`chdir`), drop privileges (`setuid`), or set resource limits (`setrlimit`)—all without touching the parent's environment or needing dozens of extra parameters in `exec()`.

## 3. Intuition & Analogy
Think of **cloning a chef and handing them a new recipe**:
1. **`fork()`:** You clone yourself at the kitchen counter. Both chefs now have the exact same ingredients and recipe in front of them, except the original chef has a note saying "Parent (Child ID = 42)" and the clone has a note saying "Child (0)".
2. **Between `fork` and `exec`:** The clone swaps out the output tray (`stdout` -> `file.txt`) while leaving the original chef's tray untouched.
3. **`exec()`:** The clone throws away the old recipe and ingredients completely and loads a brand-new recipe (`ls`) at the *same* kitchen station (`PID 42`).
4. **`wait()`:** The original chef pauses until the clone finishes cooking and collects the final dish/status report.

## 4. How It Works
A shell running `ls > out.txt` uses `fork()`, `dup2()`, `execve()`, and `waitpid()`:

```mermaid
sequenceDiagram
    participant Shell as "Shell (PID 100)"
    participant Kernel as "OS Kernel"
    participant Child as "Child (PID 101)"

    Shell->>Kernel: "fork()"
    Kernel-->>Shell: "Returns 101 (child PID)"
    Kernel-->>Child: "Returns 0 (CoW pages shared)"
    Shell->>Kernel: "waitpid(101)"
    Note over Child: "dup2(fd_out, STDOUT)"
    Child->>Kernel: "execve('/bin/ls', ...)"
    Kernel->>Child: "Replaces address space with /bin/ls (same PID 101)"
    Child->>Kernel: "exit(0)"
    Kernel-->>Shell: "Wakes waitpid(101), reaps Child PCB"
```

**Copy-on-Write (CoW) Optimization:**
If a 4 GiB parent database calls `fork()` just to `exec()` a tiny `1 MiB` helper, copying 4 GiB of RAM would be absurdly slow and wasteful. Instead:
- `fork()` only copies the parent's **page tables** (not the physical data pages) and marks all writable pages **Read-Only** in both parent and child.
- Both processes share the exact same physical RAM frames.
- Only if either process attempts a **write** does the CPU raise a page fault; the kernel then allocates a fresh physical copy of just that `4 KiB` page for the writer and marks both copies writable.
- When `exec()` runs immediately after `fork()`, almost zero data pages are ever copied!

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **`fork()`** | Syscall creating a child process; called once, returns twice (once in parent, once in child). |
| **`execve()`** | Underlying Linux syscall that replaces the current process image with a new ELF binary. |
| **`wait()` / `waitpid()`** | Syscalls allowing a parent to block on child termination and reap its exit status. |
| **Copy-on-Write (CoW)** | Lazy-copying technique sharing physical pages between parent and child until one writes to a page. |
| **`vfork()` / `posix_spawn()`** | Faster alternatives when `fork` + `exec` is used without modifying parent memory (avoids duplicating large page tables). |
| **`FD_CLOEXEC`** | File descriptor flag that automatically closes an FD when `execve()` succeeds, preventing FD leaks. |

## 6. Worked Example / Numerical
**Scenario 1 — Counting Processes Created by Nested `fork()` Calls:**
Consider this pseudocode:
```pseudo
fork()
fork()
fork()
print("Hello")
```
- Initially: `1` process (`P0`).
- After 1st `fork()`: `2` processes (`2^1`).
- After 2nd `fork()`: `4` processes (`2^2`).
- After 3rd `fork()`: `8` processes (`2^3`).
- **Formula:** `n` unconditional sequential `fork()` calls create **`2^n` total processes** (or `2^n - 1` new children), printing `"Hello"` **8 times**.

**Scenario 2 — Copy-on-Write Memory Savings:**
A parent process uses `2 GiB` (`524,288` pages of `4 KiB`) of RAM and calls `fork()`. Before `exec()`, the child only modifies `10` stack/data pages (`40 KiB`), and the parent modifies `5` pages (`20 KiB`):
- **Without CoW:** Copies `2 GiB` (`524,288` pages).
- **With CoW:** Copies only `10 + 5 = 15` pages (`60 KiB`) + page table structures — a **99.997% reduction** in copied memory!

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Clean, composable Unix design (pipes, redirection, privilege dropping), CoW makes `fork()` fast for normal processes.
- **Disadvantages:**
  - **Multi-threaded `fork()` hazard:** `fork()` only clones the *calling thread*; if another thread held a `malloc` lock at the moment of `fork()`, the child inherits a permanently locked mutex (deadlock unless it calls `exec()` immediately).
  - **Large page-table copy:** Even with CoW, a `100 GiB` process has hundreds of MBs of page tables that `fork()` must duplicate, causing latency spikes (why Redis/JVM prefer `posix_spawn` or `vfork`).

## 8. Comparison Table
| Syscall | Creates New PID? | Replaces Code/Memory? | Returns Twice? | Primary Purpose |
| :--- | :---: | :---: | :---: | :--- |
| **`fork()`** | Yes (new child PID) | No (CoW clone of parent) | Yes (`0` & `child_pid`) | Duplicate process |
| **`execve()`** | No (keeps same PID) | **Yes** (loads new binary) | Never returns on success | Run a different program |
| **`waitpid()`** | No | No | Returns once (child PID) | Sync & reap child exit status |

## 9. Real-World Usage
- **Shells (`bash`, `zsh`):** Every external command (`grep`, `git`, `python`) is launched via `fork()` + optional `dup2()` + `execve()` + `waitpid()`.
- **Pre-fork Worker Servers:** Nginx, Apache `prefork`, and Gunicorn `fork()` worker processes at startup so they share read-only code/config pages via CoW.
- **Redis `BGSAVE`:** Redis `fork()`s a child process to snapshot the in-memory dataset to disk (`RDB`), relying on CoW so the parent can keep serving reads/writes while the child sees a consistent point-in-time snapshot.
- See [Linux](../../../04-devops/linux/README.md) for shell redirection and process management.

## 10. Common Misconceptions
1. **"`exec()` creates a new process."** — False! `exec()` overwrites the *existing* process's memory with a new program and keeps the exact same `PID`. `fork()` creates the new process.
2. **"After `fork()`, the child always runs before the parent (or vice versa)."** — False! Execution order after `fork()` is **non-deterministic** and decided by the OS scheduler.
3. **"CoW means `fork()` is completely free regardless of process size."** — False. Even without copying data pages, `fork()` must still copy the process's page tables—which can take tens of milliseconds for multi-gigabyte processes.

## 11. Quick Revision
- **`fork()`:** Clones caller -> returns `0` in child, `child_pid` in parent.
- **`exec()`:** Replaces address space with a new binary -> same `PID`, never returns on success.
- **`wait()` / `waitpid()`:** Parent waits for child exit and reaps its PCB (preventing zombies).
- **Copy-on-Write (CoW):** Shares physical pages read-only until a write occurs, avoiding wasteful copies.
- **`n` sequential `fork()`s** produce **`2^n` processes**.
- **1-Minute Spoken Interview Answer:** "Unix separates process creation from program loading using `fork()`, `exec()`, and `wait()`. Calling `fork()` clones the current process, returning `0` to the child and the child's PID to the parent. Thanks to Copy-on-Write, `fork()` doesn't copy physical RAM immediately—it duplicates page tables and marks pages read-only, copying a page only if either process writes to it. In the child, the program can adjust file descriptors for pipes or redirection before calling `exec()`, which replaces the child's address space with a new executable while keeping the same PID. Finally, the parent calls `wait()` or `waitpid()` to collect the child's exit status and reap its PCB."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why does `fork()` return twice, and what are its return values?</summary>

- **Concise Answer (2–5 sentences):** `fork()` is called once in the parent, but the kernel creates a second process (the child) whose execution resumes at the exact same instruction right after `fork()`. The kernel sets the return value to **`0`** in the child (so it knows it is the child and can call `getppid()` if needed) and **`child_pid` (`> 0`)** in the parent (so the parent can track/wait on it), or **`-1`** in the parent if creation failed.
- **Go Deeper:** The return value is simply placed in the `RAX` register of each process's saved PCB before returning to user space.
- **Likely Follow-Up:** Which runs first after `fork()`, parent or child? *Answer:* Neither is guaranteed; the OS scheduler decides.
- **Common Trap:** Thinking `0` means `fork()` failed (`-1` is failure; `0` is success in the child).
</details>

<details>
<summary>2. [Basic] What does `exec()` do, and why does it not return on success?</summary>

- **Concise Answer (2–5 sentences):** `exec()` (e.g., `execve()`) replaces the calling process's entire virtual address space—Text, Data, BSS, Heap, and Stack—with a new executable loaded from disk, keeping the same PID and open file descriptors. Because the old code and stack no longer exist in memory, there is nowhere to return to on success; it only returns `-1` if loading the new binary fails.
- **Go Deeper:** The kernel sets the new instruction pointer (`RIP`) to the entry point (`_start`) of the new ELF binary.
- **Likely Follow-Up:** Does `exec()` change the process's `PID`? *Answer:* No, the `PID` stays identical.
- **Common Trap:** Saying "`exec()` spawns a new child process."
</details>

<details>
<summary>3. [Basic] Why did Unix designers separate `fork()` and `exec()` instead of having a single `spawn()` call?</summary>

- **Concise Answer (2–5 sentences):** Separating them creates a clean window in the child *after* `fork()` and *before* `exec()` where the child can set up I/O redirection (`dup2` for `<`, `>`, `|`), change directories, or drop privileges without affecting the parent. A single `spawn()` call would need dozens of complex parameters to support all those combinations.
- **Go Deeper:** Modern POSIX also added `posix_spawn()` for performance-critical cases (like JVM/Go launching subprocesses) where a full `fork` is too expensive.
- **Likely Follow-Up:** How does a shell implement `ls | grep foo` using `fork` and `exec`? *Answer:* It creates a `pipe()`, `fork()`s two children, wires child 1's `stdout` to the pipe write-end and child 2's `stdin` to the pipe read-end via `dup2()`, then `exec()`s `ls` and `grep`.
- **Common Trap:** Claiming `fork()` + `exec()` is always faster than `spawn()`—historically it was simpler and more composable, not necessarily faster.
</details>

<details>
<summary>4. [Intermediate] Explain how Copy-on-Write (CoW) makes `fork()` fast.</summary>

- **Concise Answer (2–5 sentences):** Instead of eagerly copying all of the parent's physical RAM pages during `fork()`, the kernel duplicates only the page tables and marks all writable pages as **read-only** in both parent and child. Both share the same physical frames until one writes to a page, triggering a page fault where the kernel copies only that single `4 KiB` page.
- **Go Deeper:** If the child immediately calls `exec()`, the shared CoW mappings are discarded without ever copying the parent's heap or data pages.
- **Likely Follow-Up:** How does Redis `BGSAVE` exploit CoW? *Answer:* Redis `fork()`s a child that sees a frozen point-in-time snapshot of RAM to write to disk, while the parent only copies pages that actually get mutated during the save.
- **Common Trap:** Thinking CoW avoids copying *page tables* too—`fork()` still copies page tables (which is why `vfork` or `posix_spawn` exist for huge processes).
</details>

<details>
<summary>5. [Intermediate] What happens if a process calls `fork()`, `fork()`, and `if (fork() == 0) fork();`? How many total processes exist?</summary>

- **Concise Answer (2–5 sentences):** Trace step-by-step: after the first two unconditional `fork()`s, there are `4` processes. On the third `fork()`, each of the `4` spawns `1` child (`8` total), and only the `4` new children (where `fork() == 0`) enter the `if` and call the fourth `fork()`, adding `4` more. Total = `8 + 4 = 12` processes.
- **Go Deeper:** Drawing a binary process tree for each `fork()` line prevents off-by-one errors in interviews.
- **Likely Follow-Up:** How many *new* child processes were created (excluding the original parent)? *Answer:* `12 - 1 = 11`.
- **Common Trap:** Blindly applying `2^4 = 16` without checking the `if (fork() == 0)` condition.
</details>

<details>
<summary>6. [Intermediate] Why is calling `fork()` inside a multi-threaded program dangerous?</summary>

- **Concise Answer (2–5 sentences):** `fork()` only duplicates the *calling thread* into the child process; all other threads vanish instantaneously. If another thread was holding a user-space lock (such as `malloc`'s internal heap mutex) at the moment of `fork()`, that lock remains permanently locked in the child with no thread left to release it—causing a deadlock if the child calls `malloc()`.
- **Go Deeper:** POSIX specifies that after `fork()` in a multi-threaded process, the child may only call **async-signal-safe** functions until it calls `exec()`.
- **Likely Follow-Up:** How do you safely launch a subprocess from a multi-threaded app? *Answer:* Use `posix_spawn()`, or call only async-signal-safe syscalls before `execve()`.
- **Common Trap:** Assuming `fork()` clones all threads of the parent process.
</details>

<details>
<summary>7. [Advanced] What is `vfork()`, and how does it differ from `fork()`?</summary>

- **Concise Answer (2–5 sentences):** `vfork()` creates a child that **shares the parent's address space and page tables directly** (no CoW, no page-table copy) and **suspends the parent** until the child calls `exec()` or `_exit()`. Because it doesn't even copy page tables, it is much faster for huge processes, but if the child mutates variables or returns from the current function, it corrupts the parent's memory/stack.
- **Go Deeper:** Modern Linux `posix_spawn()` uses `clone(CLONE_VM | CLONE_VFORK)` safely under the hood so user code never risks corrupting the parent's stack.
- **Likely Follow-Up:** Why did `vfork()` become less critical for small processes? *Answer:* Copy-on-Write made normal `fork()` fast for small/medium processes, though `vfork`/`posix_spawn` still matter for multi-gigabyte processes.
- **Common Trap:** Thinking `vfork()` uses Copy-on-Write—it explicitly avoids CoW and shares memory directly.
</details>

<details>
<summary>8. [Advanced] What is `FD_CLOEXEC`, and why does it matter for `fork()` + `exec()`?</summary>

- **Concise Answer (2–5 sentences):** `exec()` preserves open file descriptors by default. If a server has sensitive FDs open (database sockets, secret key files) and `fork()+exec()`s an untrusted helper binary, those FDs leak into the new program. Setting `FD_CLOEXEC` (via `O_CLOEXEC` on `open()`) instructs the kernel to automatically close that FD during `exec()`.
- **Go Deeper:** Using `O_CLOEXEC` atomically at `open()`/`socket()` time prevents a race condition in multi-threaded apps where another thread calls `fork()+exec()` before `fcntl(fd, F_SETFD, FD_CLOEXEC)` runs.
- **Likely Follow-Up:** Which standard FDs (`0, 1, 2`) do *not* normally have `FD_CLOEXEC` set? *Answer:* `stdin`, `stdout`, and `stderr` are intentionally inherited across `exec()`.
- **Common Trap:** Assuming `exec()` closes all open files automatically.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** How many times is `"X"` printed by this pseudocode (assuming `fflush(stdout)` after `printf`)?
   ```pseudo
   for i = 1 to 3:
       fork()
   print("X")
   ```
   - **Solution:** `3` sequential `fork()` calls -> `2^3 = 8` processes -> `"X"` is printed **8 times**.
   *(Bonus nuance: without `fflush`, if `printf("X")` happened *before* `fork()` without a newline, buffered output in `stdio` would be duplicated across CoW pages and flushed by every child!)*
2. **Problem:** A `16 GiB` process has `32 MiB` of page tables. Compare `fork()` + `exec()` vs. `posix_spawn()` (`CLONE_VM | CLONE_VFORK`) when launching a `100 KiB` helper binary.
   - **Solution:** `fork()` + `exec()` must allocate and copy `32 MiB` of page tables (and mark millions of PTEs read-only for CoW) only to throw them away milliseconds later in `exec()`. `posix_spawn()` skips copying the `32 MiB` page table entirely, launching the helper orders of magnitude faster.

## 14. Further Reading
- [OSTEP — Interlude: Process API (`fork`, `exec`, `wait`)](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-api.pdf)
- [Linux Man-Page: `fork(2)`](https://man7.org/linux/man-pages/man2/fork.2.html)
- [Linux Man-Page: `execve(2)`](https://man7.org/linux/man-pages/man2/execve.2.html)
- [Linux Man-Page: `waitpid(2)`](https://man7.org/linux/man-pages/man2/waitpid.2.html)

---
**Navigation:** [Previous: Process States & Context Switching](./01-process-states-and-context-switch.md) | [Module Index](./README.md) | [Next: Inter-Process Communication (IPC)](./03-ipc.md)
