# Shells, File Descriptors, Pipes, and Redirection (Concepts)

> **Summary:** A Unix shell executes external commands via `fork()` + `execve()` + `waitpid()`, wiring standard file descriptors (`0` stdin, `1` stdout, `2` stderr) through kernel `pipe()` buffers and `dup2()` redirections.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [fork/exec/wait](../01-processes/README.md), [Processes and Signals](./00-processes-and-signals.md) |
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
A **shell** (`bash`, `zsh`, `sh`) is a user-space command interpreter that translates text commands into OS system calls:
- **File Descriptors (FDs):** Per-process integer handles (`0` = `stdin`, `1` = `stdout`, `2` = `stderr`) pointing to open kernel file/socket/pipe objects.
- **Pipe (`|`):** Unidirectional kernel ring buffer created by `pipe()`, connecting the `stdout` (`1`) of Process A to the `stdin` (`0`) of Process B.
- **Redirection (`>`, `2>&1`):** Rewiring FDs using `open()` + `dup2()` in the child process *before* calling `execve()`.

---

## 2. Why It Exists
The Unix philosophy builds small, single-purpose tools (`grep`, `sort`, `awk`, `wc`) that read from `stdin` and write to `stdout` without knowing whether they are talking to a keyboard, a file, or another program. Because the shell wires FDs via `dup2()` before `execve()`, any two programs can be composed into a streaming pipeline without temporary files or custom IPC code.

---

## 3. Intuition & Analogy
- **FDs (`0, 1, 2`) = Standardised Plumbing Ports on Every Appliance:** Every Unix tool has an "In" pipe (`0`), an "Out" pipe (`1`), and a "Warning Drain" (`2`). The shell is the plumber that snaps hoses (`pipe()`) or buckets (`> file.txt`) onto those ports before turning the appliance on (`execve()`). The appliance itself never knows or cares where the water comes from or goes.

---

## 4. How It Works
```mermaid
flowchart LR
    Shell["Shell Process"] -->|"pipe(pfd[0], pfd[1])"| KernelPipe["Kernel Pipe Buffer (64 KB default)"]
    Shell -->|"fork() Child 1 (ls)"| C1["Child 1: dup2(pfd[1], 1) -> execve('ls')"]
    Shell -->|"fork() Child 2 (grep)"| C2["Child 2: dup2(pfd[0], 0) -> execve('grep')"]
    C1 -->|"writes to FD 1"| KernelPipe
    KernelPipe -->|"reads from FD 0"| C2
```

### Step-by-Step Pipeline Execution (`ls | grep txt`)
1. Shell calls `pipe(pfd)`: kernel allocates a **64 KB** (default on Linux) ring buffer and returns two FDs: `pfd[0]` (read end) and `pfd[1]` (write end).
2. Shell calls `fork()` for **Child 1 (`ls`)**:
   - Child 1 calls `dup2(pfd[1], 1)` (redirects `stdout` to pipe write end), closes unused `pfd[0]`/`pfd[1]`, and calls `execve("/bin/ls", ...)`.
3. Shell calls `fork()` for **Child 2 (`grep`)**:
   - Child 2 calls `dup2(pfd[0], 0)` (redirects `stdin` to pipe read end), closes unused `pfd[0]`/`pfd[1]`, and calls `execve("/bin/grep", ...)`.
4. **Backpressure & EOF:**
   - If `ls` writes faster than `grep` reads and the 64 KB pipe buffer fills, `ls` blocks in `write()`.
   - When `ls` exits, its write FD closes; `grep` receives **EOF** (`read()` returns `0`) once the buffer drains.
   - If `grep` exits early (closing read end), `ls` receives **`SIGPIPE`** on its next `write()`.
5. Shell closes its own copies of `pfd[0]` and `pfd[1]` (critical—otherwise `grep` never sees EOF!) and calls `waitpid()` on both children.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **File Descriptor (FD)** | Per-process non-negative integer indexing the kernel's open-file table (`0`, `1`, `2`, ...). |
| **`pipe()`** | Syscall creating a unidirectional in-memory kernel buffer with a read FD and write FD. |
| **`dup2(oldfd, newfd)`** | Syscall atomically duplicating `oldfd` onto `newfd` (closing `newfd` first if open). |
| **`SIGPIPE`** | Signal sent when writing to a pipe/socket whose read end has been closed. |
| **Shell Builtin** | Command executed inside the shell process itself (`cd`, `export`, `exit`) without `fork()`. |
| **Subshell** | Child shell spawned for `( ... )`, command substitution `$(...)`, or pipeline stages. |

---

## 6. Worked Example / Numerical
**Scenario:** Compare `cmd > out.txt 2>&1` vs `cmd 2>&1 > out.txt`.
*(Bash evaluates redirections strictly **left to right**!)*

1. **`cmd > out.txt 2>&1` (Correct — both stdout & stderr go to `out.txt`):**
   - Initially: `FD 1 -> terminal`, `FD 2 -> terminal`.
   - Step 1 (`> out.txt`): `dup2(out_fd, 1)` $\implies$ `FD 1 -> out.txt`, `FD 2 -> terminal`.
   - Step 2 (`2>&1`): `dup2(1, 2)` copies whatever `FD 1` *currently* points to $\implies$ **`FD 1 -> out.txt`, `FD 2 -> out.txt`**.
2. **`cmd 2>&1 > out.txt` (Buggy — stderr still goes to terminal!):**
   - Step 1 (`2>&1`): `dup2(1, 2)` copies `FD 1` (currently terminal) $\implies$ `FD 2 -> terminal`.
   - Step 2 (`> out.txt`): `dup2(out_fd, 1)` redirects `FD 1` $\implies$ **`FD 1 -> out.txt`, `FD 2 -> terminal`**.

*(Lesson: `2>&1` copies the target of FD 1 at that exact moment; it does NOT create a dynamic link.)*

---

## 7. Advantages, Disadvantages & Trade-Offs
| Mechanism | Advantages | Disadvantages | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Unnamed Pipes (`\|`)** | Streaming (starts consumer immediately, no temp disk I/O); automatic kernel backpressure. | Unidirectional; only works between related processes (parent/child via `fork`); single-machine only. | Trades random-access seeking and persistence for zero-disk streaming. |
| **File Redirection (`>`)** | Persistent output; random-access seekable; survives process exit. | Consumes disk space; downstream tool must wait or tail the file. | Trades streaming backpressure for persistence. |

---

## 8. Comparison Table
| Feature | Unnamed Pipe (`\|`) | Named Pipe / FIFO (`mkfifo`) | File Redirection (`>`) |
| :--- | :--- | :--- | :--- |
| **Backing Store** | Kernel RAM (64 KB ring buffer) | Kernel RAM (no disk data) | Disk / Page Cache |
| **Process Relationship** | Related (shared ancestor via `fork`) | Unrelated processes (via path) | Any process |
| **Backpressure** | Yes (blocks writer when full) | Yes (blocks writer when full) | No (writes until disk full) |
| **Lifetime** | Destroyed when last FD closes | Path persists until `rm` | Data persists until `rm` |

---

## 9. Real-World Usage
- **Log & Data Pipelines:** `zcat access.log.gz | grep "500" | awk '{print $7}' | sort | uniq -c` processes multi-gigabyte logs with only ~64 KB of pipe buffer RAM because data streams stage-by-stage.
- **Container Entrypoints:** Containers write logs to `FD 1` (`stdout`) and `FD 2` (`stderr`) so the container runtime captures them via pipes without managing log rotation inside the container.

> **Practical Cross-Link:** For hands-on Bash scripting, `xargs`, `tee`, and pipeline recipes, see [Linux](../../../04-devops/linux/README.md).

---

## 10. Common Misconceptions
1. **"`cmd1 | cmd2` runs `cmd1` completely first, saves output, then runs `cmd2`."** — False! Both `cmd1` and `cmd2` are forked and run **concurrently**, streaming bytes through the kernel pipe buffer.
2. **"`cd` is a program in `/bin/cd`."** — False! If `cd` ran in a forked child process, it would change the *child's* working directory and exit, leaving the parent shell's directory unchanged. `cd` and `export` **must** be shell builtins.
3. **"Closing a pipe in the parent isn't necessary."** — False! If the parent shell forgets to `close(pfd[1])`, the reader (`cmd2`) never receives EOF because the kernel sees an open write FD still exists!

---

## 11. Quick Revision
- Shells execute external commands via **`fork()` + `dup2()` (redirection) + `execve()` + `waitpid()`**.
- Standard FDs: **`0` = stdin, `1` = stdout, `2` = stderr**.
- **Pipes (`|`)** run stages **concurrently** over a kernel ring buffer with automatic backpressure, **EOF** on writer close, and **`SIGPIPE`** on reader close.
- Redirections evaluate **left-to-right**: `> file 2>&1` redirects both; `2>&1 > file` leaves stderr on terminal.
- **`cd` and `export`** must be **shell builtins** because a child process cannot mutate its parent's CWD or environment.

- **1-Minute Spoken Interview Answer:** "When you run a command in a Linux shell, the shell forks a child process, wires up any file redirections or pipes using `dup2()`, and calls `execve()` to replace the child's image with the target program while the parent calls `waitpid()`. Every process inherits three standard file descriptors: `0` for stdin, `1` for stdout, and `2` for stderr. For a pipeline like `a | b`, the shell calls `pipe()` to create a kernel ring buffer, forks both `a` and `b` concurrently, maps `a`'s stdout to the write end and `b`'s stdin to the read end, and closes its own pipe FDs so `b` properly sees EOF when `a` exits. Commands like `cd` and `export` must be shell builtins rather than external binaries because a child process can't modify its parent shell's working directory or environment."

---

## 12. Interview Questions with Answers
> 8 distinct graded questions (`[Basic]`, `[Intermediate]`, `[Advanced]`).

<details>
<summary>1. [Basic] Why must `cd` and `export` be shell builtins instead of external executables like `/bin/ls`?</summary>

- **Concise Answer (2–5 sentences):** External executables run in a forked child process, and in Unix a child process receives a *copy* of the parent's working directory and environment variables. If `cd` were an external binary, it would change its own child directory and immediately exit, leaving the parent shell's directory untouched.
- **Go Deeper:** The same applies to `umask`, `alias`, and `ulimit`—all must execute inside the shell process itself via syscalls (`chdir()`, `umask()`, `setrlimit()`).
- **Likely Follow-Up:** What happens if you run `cd /tmp` inside a subshell `(cd /tmp)`? *The subshell changes to `/tmp`, exits, and your main shell stays in its original directory.*
- **Common Trap:** Saying `cd` is a builtin "for speed"; it is a builtin out of **OS necessity**.
</details>

<details>
<summary>2. [Basic] What is the difference between `cmd > file 2>&1` and `cmd 2>&1 > file`?</summary>

- **Concise Answer (2–5 sentences):** Shells apply redirections strictly from left to right. `> file 2>&1` first points `stdout` (1) to `file`, then points `stderr` (2) to whatever `stdout` currently points to (`file`)—sending both to `file`. `2>&1 > file` points `stderr` to the terminal first and only then redirects `stdout` to `file`, leaving `stderr` on the terminal.
- **Go Deeper:** Bash also offers `&> file` as shorthand for `> file 2>&1`, though `> file 2>&1` is POSIX-portable across `/bin/sh`.
- **Likely Follow-Up:** How do you silence both stdout and stderr? *`cmd > /dev/null 2>&1`.*
- **Common Trap:** Thinking `2>&1` means "permanently bind FD 2 to follow FD 1."
</details>

<details>
<summary>3. [Intermediate] Explain how a shell implements `ls | grep foo` using system calls.</summary>

- **Concise Answer (2–5 sentences):** The shell calls `pipe(pfd)` to create a kernel buffer with `pfd[0]` (read) and `pfd[1]` (write). It forks Child 1 (`ls`), uses `dup2(pfd[1], 1)` to wire `stdout` to the pipe's write end, closes both `pfd`s, and `execve`s `ls`. It forks Child 2 (`grep`), uses `dup2(pfd[0], 0)` to wire `stdin` to the read end, closes both `pfd`s, `execve`s `grep`, and finally the shell closes its own `pfd[0]`/`pfd[1]` and waits.
- **Go Deeper:** Both `ls` and `grep` execute concurrently, scheduled by the kernel CFS scheduler.
- **Likely Follow-Up:** What happens if the shell forgets to `close(pfd[1])` in the parent? *`grep` will hang forever waiting for EOF even after `ls` exits, because the parent still holds a write reference to the pipe.*
- **Common Trap:** Describing pipes as running `ls` to completion in memory before starting `grep`.
</details>

<details>
<summary>4. [Intermediate] Why does `cat big.txt | head -n 5` finish almost instantly even if `big.txt` is 50 GB?</summary>

- **Concise Answer (2–5 sentences):** `head -n 5` reads the first 5 lines from the pipe, prints them, and exits immediately—closing the pipe's read end. As soon as `cat` tries to write the next chunk into the pipe, the kernel sends `SIGPIPE` to `cat`, terminating it immediately without reading the remaining 50 GB.
- **Go Deeper:** In `bash` with `set -o pipefail`, note that `cat` dying with `SIGPIPE` (exit 141) will cause the whole pipeline to return a non-zero exit status!
- **Likely Follow-Up:** What happens if `cat` ignored `SIGPIPE`? *`write()` would fail with `errno = EPIPE`.*
- **Common Trap:** Thinking `cat` reads the entire 50 GB file before `head` starts.
</details>

<details>
<summary>5. [Intermediate] Why does `VAR=hello; echo a | VAR=world; echo $VAR` print `hello` instead of `world` in Bash?</summary>

- **Concise Answer (2–5 sentences):** Because every stage of a pipeline runs in a separate **subshell** (child process created via `fork()`). Assigning `VAR=world` only modifies the child subshell's memory, which disappears as soon as the pipeline finishes, leaving the parent shell's `VAR` unchanged.
- **Go Deeper:** This is a classic Bash gotcha when piping into `while read line; do ((count++)); done`—`count` resets to 0 after the loop! Use process substitution (`while read line; do ...; done < <(cmd)`) to avoid the subshell.
- **Likely Follow-Up:** Does `zsh` behave the same way? *`zsh` runs the last command of a pipeline in the current shell, whereas `bash` runs all pipeline stages in subshells (unless `lastpipe` is enabled).*
- **Common Trap:** Forgetting that `|` creates subshells.
</details>

<details>
<summary>6. [Intermediate] Why does `sudo echo 1 > /proc/sys/net/ipv4/ip_forward` fail with "Permission denied"?</summary>

- **Concise Answer (2–5 sentences):** Because the **current unprivileged shell** opens `/proc/sys/net/ipv4/ip_forward` for `>` redirection *before* `sudo` is even executed! `sudo` only elevates `echo`, not the shell performing the `open()` for `>`.
- **Go Deeper:** Fix it with `echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward > /dev/null` or `sudo sh -c 'echo 1 > ...'`.
- **Likely Follow-Up:** Which process executes `open()` for `>`? *The forked child shell, before `execve("sudo")`—so it still has the unprivileged user's EUID.*
- **Common Trap:** Thinking `sudo` wraps the `>` shell operator.
</details>

<details>
<summary>7. [Advanced] What happens if a child process calls `dup2()` *after* `execve()`?</summary>

- **Concise Answer (2–5 sentences):** It can't—`execve()` replaces the calling process's entire code and data segments with the new program, so any shell code after `execve()` never runs (unless `execve()` fails). That is why the shell *must* perform all `open()` and `dup2()` redirections in the forked child **between `fork()` and `execve()`**.
- **Go Deeper:** Open file descriptors (without `FD_CLOEXEC`) are preserved across `execve()`, which is the exact mechanism making Unix redirection possible.
- **Likely Follow-Up:** What is `FD_CLOEXEC` (`O_CLOEXEC`)? *A flag on an FD telling the kernel to automatically close it during `execve()` so internal FDs don't leak to child programs.*
- **Common Trap:** Thinking `execve()` closes FDs 0, 1, 2.
</details>

<details>
<summary>8. [Advanced] Compare an unnamed pipe (`|`) vs a Unix domain socket (`AF_UNIX`) vs shared memory (`shm_open`).</summary>

- **Concise Answer (2–5 sentences):** An unnamed pipe is unidirectional, works only between related processes, and copies data twice (user -> kernel buffer -> user). A Unix domain socket (`AF_UNIX`) is bidirectional and works between unrelated processes via a filesystem path. Shared memory (`shm_open` + `mmap`) maps the same physical pages into both processes for **zero-copy** IPC, requiring explicit synchronisation (mutex/semaphore).
- **Go Deeper:** Pipes are ideal for streaming text/bytes; `AF_UNIX` is ideal for client-server RPC (like Docker's `/var/run/docker.sock`); shared memory is ideal for high-throughput video/ML tensors.
- **Likely Follow-Up:** Does `pipe()` require user-space locking? *No, the kernel handles synchronisation and backpressure automatically.*
- **Common Trap:** Assuming pipes are zero-copy (unless using `splice()`/`sendfile()`).
</details>

---

## 13. Practice Problems with Solutions
**Problem 1:** A process opens `err.log` on `FD 3` and runs `dup2(1, 2)` followed by `dup2(3, 1)`. Where do `FD 1` (`stdout`) and `FD 2` (`stderr`) point afterward?

<details>
<summary>Solution</summary>

1. `dup2(1, 2)` points `FD 2` to wherever `FD 1` currently points (**terminal / original stdout**).
2. `dup2(3, 1)` points `FD 1` to **`err.log`**.
3. Result: **`FD 1 -> err.log`**, **`FD 2 -> original stdout`**. (Same bug as `2>&1 > err.log`!)

</details>

---

## 14. Further Reading
- [`pipe(2)` — Linux Manual Page](https://man7.org/linux/man-pages/man2/pipe.2.html)
- [`dup2(2)` — Linux Manual Page](https://man7.org/linux/man-pages/man2/dup.2.html)
- [`execve(2)` — Linux Manual Page](https://man7.org/linux/man-pages/man2/execve.2.html)

---
**Navigation:** [Previous: /proc and /sys Filesystems](./03-proc-and-sys-filesystems-concept.md) | [Module Index](./README.md) | Next: —
