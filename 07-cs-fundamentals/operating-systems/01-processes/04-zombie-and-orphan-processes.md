# Zombie & Orphan Processes

> **Summary:** A Zombie process has terminated and freed its memory but retains a PCB slot until its parent reaps its exit status via `wait()`, whereas an Orphan process is still running after its parent dies and gets adopted by `PID 1` (or a subreaper).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [`fork()`, `exec()`, and `wait()`](./02-fork-exec-wait.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–20 min |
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
- **Zombie Process (`Z` state / `<defunct>`):** A child process that has finished execution (`exit()`), released all its user-space memory, file descriptors, and CPU resources, *but* still has an entry in the kernel process table (PCB) because its parent has **not yet called `wait()` / `waitpid()`** to read its exit status.
- **Orphan Process:** A **living, running** child process whose parent process has terminated before it did. The kernel immediately **re-parents** the orphan to `PID 1` (`init`/`systemd`) or the nearest registered **subreaper**, which will call `wait()` when the orphan eventually exits.

## 2. Why It Exists
Why doesn't the kernel immediately delete a process's PCB on `exit()`?
Because a parent process often needs to know *how* its child finished (e.g., `make` checking if `gcc` returned exit code `0` or `1`, or a shell setting `$?`). If the child finished *before* the parent called `wait()`, deleting the PCB immediately would lose the exit code and PID. Thus, the kernel keeps a minimal zombie stub until the parent collects it.

## 3. Intuition & Analogy
- **Zombie:** A student finishes an exam, packs their bag, and leaves the classroom (memory & FDs freed), but leaves their **graded score sheet on the teacher's desk** (`PID` + exit code in PCB). Until the teacher (`parent`) picks up and records the score (`wait()`), that desk slot cannot be reused for a new student.
- **Orphan:** A child whose parent leaves the store early—a store manager (`PID 1` / `systemd`) immediately steps in as the child's guardian so that when the child finishes shopping, someone is there to sign them out (`wait()`).

## 4. How It Works
Compare the two lifecycles:

```mermaid
flowchart TB
    subgraph Z["Zombie Lifecycle (Child exits first)"]
        ZP["Parent (Running, never calls wait)"] -->|"fork()"| ZC["Child"]
        ZC -->|"exit(0)"| ZStub["Zombie (Z): Memory freed, PCB kept"]
        ZStub -->|"Only cleared when Parent calls wait() or exits"| ZGone["Reaped (PID freed)"]
    end

    subgraph O["Orphan Lifecycle (Parent exits first)"]
        OP["Parent"] -->|"fork()"| OC["Child (Still running)"]
        OP -->|"exit()"| Reparent["Kernel sets Child PPID = 1 (systemd / subreaper)"]
        OC -->|"Later exits"| InitWait["PID 1 catches SIGCHLD & calls wait()"]
    end
```

How to prevent zombies in parent code:
1. Call `waitpid(-1, &status, WNOHANG)` inside a `SIGCHLD` signal handler (looping until `<= 0` since `SIGCHLD` can coalesce!).
2. Explicitly set `signal(SIGCHLD, SIG_IGN)` (POSIX/Linux auto-reaps children without creating zombies).
3. Double-fork trick (child forks grandchild and exits immediately, so grandchild becomes an orphan adopted by `PID 1`).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Reaping** | The act of a parent calling `wait()` / `waitpid()` to collect a dead child's exit status and free its PCB/PID. |
| **`SIGCHLD`** | Signal sent by the kernel to a parent process whenever one of its children terminates or stops. |
| **`<defunct>` / `Z` state** | How `ps` and `top` label a Zombie process. |
| **Subreaper (`PR_SET_CHILD_SUBREAPER`)** | Linux `prctl` flag allowing a process (like a container init or supervisor) to adopt orphans in its subtree instead of `PID 1`. |
| **PID Exhaustion** | System-wide failure (`fork()` returns `EAGAIN`) when too many unreaped zombies consume all available PIDs (`pid_max`). |

## 6. Worked Example / Numerical
**Scenario — Zombie PID Exhaustion in a Buggy Server:**
Suppose a Linux system has `kernel.pid_max = 32,768`, with `500` normal processes already running (`32,268` free PID slots).
A buggy web server spawns a short-lived worker process via `fork()` for every incoming request (`10` requests/sec) and **never calls `wait()`**:
1. **RAM impact:** Each zombie has freed its heap/stack/page tables; only its `task_struct` remains (`~6–8 KiB` in kernel slab). `32,268 * 8 KiB ≈ 258 MiB`—not an OOM crash!
2. **PID exhaustion time:** `32,268 / 10 req/s = 3,226.8 seconds ≈ 53.8 minutes`.
3. **Failure mode:** After ~54 minutes, the **entire system** fails to `fork()` any new process (even `ssh` login or `ls` fails with `fork: Resource temporarily unavailable`), even though plenty of RAM and CPU are free!

## 7. Advantages, Disadvantages & Trade-Offs
- **Zombies:**
  - *Purpose:* Preserves exit status, CPU usage (`rusage`), and PID for asynchronous parent inspection.
  - *Risk:* If a long-lived parent forgets to reap children, it leaks **PIDs** and small amounts of kernel slab memory.
- **Orphans:**
  - *Purpose:* Ensures no running process is ever left without a reaper.
  - *Container Gotcha:* In Docker containers, if your app runs directly as `PID 1` (e.g., `CMD ["node", "server.js"]`) and spawns subprocesses without a `SIGCHLD` reaper, `PID 1` will **never reap orphans**, filling the container with zombies! (Solved by `docker run --init` / `tini`.)

## 8. Comparison Table
| Attribute | Zombie Process (`Z`) | Orphan Process (`R`/`S`) |
| :--- | :--- | :--- |
| **Is it still running?** | **No** (already called `exit()`) | **Yes** (actively executing or sleeping) |
| **Memory / FDs held** | Freed (only minimal PCB entry remains) | Full virtual memory, FDs, and PCB |
| **Cause** | Child exited, parent hasn't called `wait()` | Parent exited while child was still alive |
| **New Parent (`PPID`)** | Still the original living parent | Re-parented to `PID 1` (or subreaper) |
| **Can `kill -9` remove it?** | **No** (it is already dead!) | Yes (it is a live process) |
| **How to clean it up** | Parent must `wait()`, or kill the *parent* | `PID 1` automatically reaps it on exit |

## 9. Real-World Usage
- **Inspecting Zombies:** `ps aux | awk '$8 ~ /Z/'` or `top` (shows zombie count in the header).
- **Container `PID 1` Zombie Problem:** Using `tini` or `dumb-init` as container `PID 1` ensures `SIGCHLD` is caught and all adopted orphans are reaped.
- **Daemonization:** Classic Unix daemons double-fork so the daemon becomes an orphan adopted by `PID 1` (`systemd`), detaching from the user's terminal session. See [Linux](../../../04-devops/linux/README.md).

## 10. Common Misconceptions
1. **"`kill -9 <zombie_pid>` kills a zombie process."** — **False!** A zombie is *already dead*. Signals cannot kill a dead process. To clear a zombie, either the parent must call `wait()`, or you must kill the **parent** process (turning the zombie into an orphan that `PID 1` immediately reaps).
2. **"Zombies consume huge amounts of RAM and CPU."** — False. Zombies consume **0% CPU** and **0 user-space RAM**; their damage is leaking **PID slots** and a few kilobytes of kernel PCB memory.
3. **"Orphan processes are bad/leaks."** — False. Being an orphan is completely normal (all background daemons started by a closed terminal become orphans adopted by `PID 1`) and is cleanly reaped on exit.

## 11. Quick Revision
- **Zombie:** Dead child waiting for living parent to call `wait()`; holds `0` user RAM/CPU, leaks **PIDs**.
- **Orphan:** Live child whose parent died; re-parented to `PID 1` (or subreaper).
- **`kill -9` on a Zombie does nothing** — kill/fix the **parent** instead.
- **Prevention:** `waitpid(-1, &st, WNOHANG)` loop on `SIGCHLD`, `SIG_IGN` on `SIGCHLD`, or `tini` as container `PID 1`.
- **1-Minute Spoken Interview Answer:** "A zombie process is a child that has already terminated and freed its memory and file descriptors, but still occupies a slot in the kernel's process table because its parent hasn't called `wait()` to collect its exit status. Because it's already dead, `kill -9` on the zombie does nothing; you either have the parent reap it via `waitpid`, or kill the parent so `PID 1` adopts and reaps it. An orphan process, by contrast, is a *live* child whose parent has exited; the kernel immediately re-parents it to `PID 1` (or a subreaper), which will cleanly reap it when it eventually finishes. In practice, zombies don't waste CPU or user RAM, but leaking them can exhaust system-wide PIDs."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a Zombie process and an Orphan process?</summary>

- **Concise Answer (2–5 sentences):** A **zombie** is a *dead* child process whose PCB remains in the kernel because its living parent has not called `wait()`. An **orphan** is a *living* child process whose parent died before it; the kernel re-parents the orphan to `PID 1` (`systemd`/`init`), which will reap it when it exits.
- **Go Deeper:** In `ps`, a zombie shows state `Z` (`<defunct>`), whereas an orphan shows normal states like `R` or `S` with `PPID = 1`.
- **Likely Follow-Up:** Which one is a bug if it accumulates over time? *Answer:* Zombies—accumulating zombies indicates a parent forgot to reap its children and can exhaust `pid_max`.
- **Common Trap:** Confusing which one is dead (zombie) and which one is alive (orphan).
</details>

<details>
<summary>2. [Basic] Why can't you kill a Zombie process with `kill -9`?</summary>

- **Concise Answer (2–5 sentences):** Because a zombie process is already terminated—it has no running threads or user-space execution context to receive `SIGKILL`. The only ways to remove a zombie are for its parent to call `wait()`/`waitpid()`, or to terminate the **parent** process so `PID 1` adopts the zombie and immediately reaps it.
- **Go Deeper:** Sending `SIGCHLD` to a buggy parent *might* nudge it to run its reaper handler if it has one, but `SIGKILL` to the zombie itself is a no-op.
- **Likely Follow-Up:** What if the parent itself is stuck in `D` state and can't be killed? *Answer:* Neither can be cleared without resolving the underlying kernel I/O hang or rebooting.
- **Common Trap:** Answering "try `kill -9` as root."
</details>

<details>
<summary>3. [Basic] Why does the OS create Zombie processes in the first place instead of deleting them immediately?</summary>

- **Concise Answer (2–5 sentences):** The parent process may need the child's exit code (e.g., whether a build command succeeded or failed) or resource usage stats (`rusage`). Since the child can exit *before* the parent gets around to calling `wait()`, the kernel keeps a minimal zombie PCB entry until the parent retrieves that status.
- **Go Deeper:** On Linux, if the parent explicitly sets `SA_NOCLDWAIT` or `signal(SIGCHLD, SIG_IGN)`, it tells the kernel "I don't care about exit statuses," so the kernel skips the zombie state and reaps children immediately.
- **Likely Follow-Up:** What information is kept in the zombie's PCB? *Answer:* `PID`, exit status / terminating signal, and basic CPU/memory accounting (`rusage`).
- **Common Trap:** Thinking zombies exist due to an OS bug or memory leak in the kernel.
</details>

<details>
<summary>4. [Intermediate] How do you prevent Zombie processes in a C/Unix parent server?</summary>

- **Concise Answer (2–5 sentences):** Register a `SIGCHLD` handler that loops `while (waitpid(-1, &status, WNOHANG) > 0) {}` to reap all terminated children without blocking. Alternatively, if you don't need exit statuses, set `signal(SIGCHLD, SIG_IGN)` (or `SA_NOCLDWAIT`), or use the double-fork technique so `PID 1` adopts the worker.
- **Go Deeper:** Looping `waitpid` with `WNOHANG` is critical because if two children exit simultaneously, standard `SIGCHLD` signals coalesce into one delivery—a single `wait()` would leave the second child as a zombie!
- **Likely Follow-Up:** Why use `WNOHANG` inside the `SIGCHLD` handler? *Answer:* Without `WNOHANG`, if a child is still running, `waitpid` would block the entire main thread.
- **Common Trap:** Calling `wait()` just *once* inside `SIGCHLD`, which still leaks zombies under concurrent child exits.
</details>

<details>
<summary>5. [Intermediate] Explain the "Docker `PID 1` Zombie Problem" and how to fix it.</summary>

- **Concise Answer (2–5 sentences):** In a Linux container, the container's entrypoint runs as `PID 1` inside its PID namespace. If your application (e.g., a Python or Node script) runs directly as `PID 1` and spawns helper processes (or inherits orphans from a shell), it typically lacks a `SIGCHLD` reaper loop—causing zombies to accumulate inside the container.
- **Go Deeper:** Adding `--init` to `docker run` (which injects `tini` as `PID 1`) or using `dumb-init` in the `Dockerfile` ensures `PID 1` forwards signals and reaps all adopted orphans.
- **Likely Follow-Up:** Why does `PID 1` also ignore `SIGTERM` by default in Linux if it hasn't registered a handler? *Answer:* The Linux kernel protects `PID 1` from accidental unhandled signals, so a bare Node/Python `PID 1` without a `SIGTERM` handler won't even stop cleanly on `docker stop` until the 10-second `SIGKILL` timeout!
- **Common Trap:** Assuming the *host* `systemd` will reap zombies inside a container's isolated PID namespace (host `systemd` is outside that namespace; only the container's `PID 1` or a subreaper can reap them).
</details>

<details>
<summary>6. [Intermediate] What is a Subreaper (`PR_SET_CHILD_SUBREAPER`)?</summary>

- **Concise Answer (2–5 sentences):** Historically, all orphans were adopted directly by `PID 1`. Linux's `prctl(PR_SET_CHILD_SUBREAPER)` lets a process manager (like a user-level `systemd --user` or container supervisor) mark itself as a **subreaper**, so any orphan in its descendant tree is adopted by that supervisor instead of jumping all the way up to `PID 1`.
- **Go Deeper:** This preserves process-tree hierarchy and cgroup/service tracking when daemonizing processes under user service managers.
- **Likely Follow-Up:** Who adopts an orphan if the subreaper itself dies? *Answer:* The next ancestor subreaper up the tree, or ultimately `PID 1`.
- **Common Trap:** Assuming `PID 1` is *always* the adopter of every orphan in modern Linux.
</details>

<details>
<summary>7. [Advanced] What happens if a system accumulates thousands of Zombies—does it run out of RAM or PIDs first?</summary>

- **Concise Answer (2–5 sentences):** Almost always **PIDs** (`kernel.pid_max`, often `32,768` by default on older/32-bit configs, or `4,194,304` on 64-bit) or the user's `RLIMIT_NPROC` limit first. A zombie frees its entire user address space and page tables, leaving only a ~6–8 KiB `task_struct` in kernel slab, so even 30,000 zombies use only ~200 MiB of RAM while completely blocking new `fork()` calls.
- **Go Deeper:** Because `RLIMIT_NPROC` counts zombies against the user's process limit, a single buggy service can lock that user out of spawning any new processes (even `ssh` or `su`) long before system-wide `pid_max` is hit.
- **Likely Follow-Up:** How can an admin recover a box hit by `RLIMIT_NPROC` zombie exhaustion? *Answer:* Kill the offending parent process (as root or via an existing shell) so `PID 1` reaps all the zombies immediately.
- **Common Trap:** Claiming zombies cause an OOM kill before PID exhaustion.
</details>

<details>
<summary>8. [Advanced] Why does the classic Unix daemonization pattern call `fork()` *twice*?</summary>

- **Concise Answer (2–5 sentences):** First `fork()` creates a child that calls `setsid()` to become a new session leader, detaching from the controlling terminal. The second `fork()` creates a grandchild that is *not* a session leader (so it can never accidentally re-acquire a controlling terminal) and whose immediate parent exits—turning the daemon into an orphan cleanly adopted by `PID 1`.
- **Go Deeper:** Modern `systemd` services actually prefer *not* double-forking (`Type=simple`), letting `systemd` supervise the foreground process directly.
- **Likely Follow-Up:** Why can't a non-session-leader acquire a controlling terminal? *Answer:* POSIX restricts `TIOCSCTTY` / opening a terminal as controlling TTY to session leaders.
- **Common Trap:** Thinking the second `fork()` is only for "making a backup process."
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Parent `P` (`PID 100`) forks Child `C` (`PID 101`). Identify the state of `C` in each case:
   (a) `C` calls `exit(0)` while `P` is in `sleep(60)` without calling `wait()`.
   (b) `P` calls `exit(0)` while `C` is in `sleep(60)`.
   (c) `P` calls `waitpid(101, NULL, 0)` after `C` exits.
   - **Solution:** (a) `C` is a **Zombie** (`Z` state, `PPID=100`). (b) `C` is an **Orphan** (`S` state, re-parented to `PPID=1`). (c) `C` is **reaped** and removed from the process table.
2. **Problem:** `ps aux` shows `1,200` processes with state `Z` all having `PPID = 4512` (`python3 worker_mgr.py`). Running `kill -9` on those 1,200 PIDs has no effect. What command actually clears them?
   - **Solution:** `kill -TERM 4512` (or `kill -9 4512` if unresponsive) to terminate the parent `worker_mgr.py`. All 1,200 zombies will then be adopted by `PID 1` and reaped immediately.

## 14. Further Reading
- [Linux Man-Page: `wait(2)`](https://man7.org/linux/man-pages/man2/wait.2.html)
- [Linux Man-Page: `prctl(2)` (`PR_SET_CHILD_SUBREAPER`)](https://man7.org/linux/man-pages/man2/prctl.2.html)
- [Tini — A tiny but valid `init` for containers](https://github.com/krallin/tini)

---
**Navigation:** [Previous: Inter-Process Communication (IPC)](./03-ipc.md) | [Module Index](./README.md) | Next: —
