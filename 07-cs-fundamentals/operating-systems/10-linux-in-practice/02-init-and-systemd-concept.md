# Init Systems and `systemd` (Concepts)

> **Summary:** PID 1 (`init` / `systemd`) is the first user-space process booted by the Linux kernel, responsible for starting services in dependency order, reaping orphaned zombies, and managing cgroups and sockets.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Processes and Signals](./00-processes-and-signals.md), [Boot Process](../00-foundations/README.md), [Zombie & Orphan Processes](../01-processes/README.md) |
| **Interview Importance** | Editorial judgement: Common |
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
When the Linux kernel finishes hardware initialisation, it executes a single user-space binary as **PID 1** (historically `/sbin/init`, on modern Linux distributions `/lib/systemd/systemd`).
- **PID 1** is the ancestor of every user-space process, the **adopter of all orphaned processes**, and the **service supervisor** that boots, monitors, restarts, and shuts down the system.

---

## 2. Why It Exists
Legacy **SysVinit** booted services sequentially using shell scripts and PID files (`/var/run/app.pid`), which was slow, fragile (forking daemons could lose track of worker PIDs), and lacked automatic restarts or resource limits. **`systemd`** replaced it with parallel dependency-graph activation, cgroup-per-service tracking, and socket activation.

---

## 3. Intuition & Analogy
- **SysVinit = Single-File Checklist:** Start network -> wait -> start database -> wait -> start web server. If a worker spawns a background child and loses its PID file, the manager can't clean it up.
- **`systemd` = Modern Air-Traffic & Utility Grid:** Starts independent services in parallel, opens listening sockets early (queuing incoming connections until the app finishes booting), and puts every service inside its own fenced **cgroup** yard so zero stray worker processes escape supervision.

---

## 4. How It Works
```mermaid
flowchart TB
    Kernel["Linux Kernel Boot"] -->|"exec /sbin/init"| PID1["systemd (PID 1)"]
    PID1 -->|"Parallel Dependency Graph"| Targets["multi-user.target / graphical.target"]
    Targets --> SvcA["nginx.service (cgroup slice)"]
    Targets --> SvcB["postgres.service (cgroup slice)"]
    PID1 -->|"waitpid(-1)"| Reap["Reaps all adopted orphan/zombie processes"]
```

1. **Kernel Handoff:** Kernel mounts rootfs and starts `/sbin/init` as PID 1. (If PID 1 ever exits on a host or inside a PID namespace, the kernel **panics** on the host or kills the container!)
2. **Dependency Graph & Targets:** Instead of numeric SysV runlevels (0–6), `systemd` resolves declarative **Unit files** (`.service`, `.socket`, `.target`, `.mount`) and starts independent units in parallel.
3. **Socket Activation:** `systemd` binds the listening TCP/Unix socket *before* the service starts, passes the open file descriptor to the service when the first connection arrives, and buffers packets in the kernel meanwhile—enabling parallel boot without race conditions.
4. **Cgroup Tracking:** Every service runs in its own cgroup (e.g., `system.slice/nginx.service`), so `systemd` can track, cap, and cleanly stop all child workers without relying on brittle `.pid` files.
5. **Orphan Reaping:** Whenever any parent process dies before its child, the kernel re-parents the child to PID 1 (`systemd`), which calls `waitpid()` to prevent zombie accumulation.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **PID 1** | First user-space process; cannot be killed with `SIGTERM` without a handler; exiting panics the kernel. |
| **Unit** | `systemd` configuration object (`.service`, `.socket`, `.target`, `.timer`, `.mount`). |
| **Target** | Grouping unit equivalent to SysV runlevels (e.g., `multi-user.target` $\approx$ runlevel 3). |
| **Socket Activation** | `systemd` opens a socket early and launches the daemon on demand or in parallel. |
| **Orphan Reaping** | PID 1 calling `waitpid()` on adopted child processes whose original parents exited. |
| **`tini` / `dumb-init`** | Minimal PID 1 init shims used inside containers to reap zombies and forward `SIGTERM`. |

---

## 6. Worked Example / Numerical
**Scenario:** Compare boot time of **5 services** under sequential SysVinit vs parallel `systemd` with socket activation:
- Network (`2.0 s`)
- Logging (`1.5 s`, needs nothing)
- Database (`4.0 s`, needs Network)
- Auth API (`3.0 s`, needs Network; uses socket activation for DB)
- Web Frontend (`2.5 s`, needs Network)

1. **Sequential (SysVinit):**
   $$2.0 + 1.5 + 4.0 + 3.0 + 2.5 = \mathbf{13.0\text{ s}}$$
2. **Parallel (`systemd`):**
   - `t = 0`: Logging (`1.5 s`) and Network (`2.0 s`) start in parallel.
   - `t = 2.0 s`: Database (`4.0 s`), Auth API (`3.0 s`), and Web Frontend (`2.5 s`) all start in parallel.
   - Critical path = $2.0\text{ s (Network)} + 4.0\text{ s (Database)} = \mathbf{6.0\text{ s}}$ (**2.17x faster**).

---

## 7. Advantages, Disadvantages & Trade-Offs
| Init System | Advantages | Disadvantages | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`systemd`** | Parallel boot; cgroup process tracking; automatic restarts; socket activation; unified `journald` logs. | Large feature scope (not "do one thing" Unix minimalism); binary journal logs. | Trades Unix minimalism for reliability, speed, and unified service management. |
| **SysVinit / OpenRC** | Simple shell scripts; tiny footprint; easy to read sequentially. | Slow serial boot; brittle PID-file tracking; no built-in cgroup supervision. | Trades parallel speed and cgroup tracking for simplicity. |

---

## 8. Comparison Table
| Dimension | SysVinit | `systemd` | Container Init (`tini`) |
| :--- | :--- | :--- | :--- |
| **Boot Model** | Sequential runlevel scripts | Parallel dependency graph + sockets | Single child process |
| **Process Tracking** | `.pid` files (brittle) | Linux cgroups (exact) | Direct child PID |
| **Config Format** | Bash scripts (`/etc/init.d/`) | Declarative INI units | CLI flags / env |
| **Primary Use** | Legacy Linux | Modern Linux servers/desktops | Docker/Kubernetes PID 1 |

---

## 9. Real-World Usage
- **Modern Linux Distributions (Ubuntu, RHEL, Fedora, Debian, Arch):** All standardise on `systemd` for service supervision, timers (cron replacement), and cgroup resource limits.
- **Containers (`docker run --init`):** Containers usually don't run `systemd` (too heavy for a single microservice), so they use `tini` as PID 1 to forward `SIGTERM` and reap zombies from multi-process apps.

> **Practical Cross-Link:** For hands-on `systemctl`, `journalctl`, and unit file commands, see [Linux](../../../04-devops/linux/README.md).

---

## 10. Common Misconceptions
1. **"`systemd` is just a slow boot replacement for `init`."** — False. Its main operational value is **runtime supervision** via cgroups, automatic restarts, socket activation, and resource isolation.
2. **"You should run `systemd` inside every Docker container."** — False. Containers are designed for one primary process/concern; running full `systemd` inside containers adds unnecessary complexity unless specifically emulating a full VM-like OS environment.
3. **"If a child's parent dies, the child dies too."** — False. Orphaned processes are re-parented to PID 1 (`init`/`systemd`) and keep running unless explicitly killed (e.g., via `SIGHUP` or cgroup teardown).

---

## 11. Quick Revision
- **PID 1** is the first user-space process; if it exits on a host, the kernel panics.
- **`systemd`** replaces sequential SysVinit scripts with a **parallel dependency graph** and **targets**.
- **Cgroup-per-service** lets `systemd` track and kill every worker process reliably without `.pid` files.
- **Socket activation** eliminates startup ordering races by buffering connections in kernel sockets.
- PID 1 **reaps orphaned zombies** via `waitpid()`.
- In containers, use **`tini`** (`--init`) or explicit signal handling because Linux protects PID 1 from default `SIGTERM`/`SIGINT`.

- **1-Minute Spoken Interview Answer:** "PID 1 is the first user-space process started by the Linux kernel—on modern distributions, that's `systemd`. It has three core responsibilities: starting and supervising system services, managing system shutdown, and adopting and reaping orphaned processes so zombies don't accumulate. Unlike legacy SysVinit, which ran shell scripts sequentially and tracked services with fragile PID files, `systemd` boots independent units in parallel using a dependency graph and socket activation, and places every service in its own Linux cgroup so all worker processes are cleanly tracked and resource-capped. Inside containers, we usually don't run full `systemd`, but we still need a lightweight PID 1 like `tini` to reap zombies and forward `SIGTERM` properly."

---

## 12. Interview Questions with Answers
> 8 distinct graded questions (`[Basic]`, `[Intermediate]`, `[Advanced]`).

<details>
<summary>1. [Basic] What happens if PID 1 exits on a Linux host vs inside a container?</summary>

- **Concise Answer (2–5 sentences):** On a Linux host, if PID 1 exits, the kernel triggers an immediate **kernel panic** (`Attempted to kill init!`), halting the machine. Inside a container (a PID namespace), if the container's PID 1 exits, the kernel immediately sends `SIGKILL` to all other processes in that PID namespace and tears down the container.
- **Go Deeper:** That is why Docker containers stop as soon as their main `ENTRYPOINT`/`CMD` process finishes.
- **Likely Follow-Up:** Why shouldn't you start a container with `service nginx start` in the background? *Because `service` forks `nginx` and exits immediately, causing PID 1 to exit and killing the container!*
- **Common Trap:** Thinking other background processes keep a container alive after PID 1 exits.
</details>

<details>
<summary>2. [Basic] Why does `systemd` boot faster than SysVinit?</summary>

- **Concise Answer (2–5 sentences):** SysVinit executes startup scripts one-by-one in strict sequence, whereas `systemd` builds a dependency graph and starts independent services in parallel across all CPU cores. Additionally, socket activation lets `systemd` create listening sockets upfront so dependent services don't have to wait for each other to finish initialising.
- **Go Deeper:** `systemd` also replaces slow `/bin/sh` forks in init scripts with native C binaries.
- **Likely Follow-Up:** What replaced SysV runlevels in `systemd`? **Targets** (e.g., `multi-user.target` for text/server mode, `graphical.target` for GUI).
- **Common Trap:** Thinking `systemd` only parallelises services without dependency ordering; it strictly honours `After=`/`Requires=` dependencies.
</details>

<details>
<summary>3. [Intermediate] How does `systemd` solve the "orphan zombie" problem?</summary>

- **Concise Answer (2–5 sentences):** When a process spawns a grandchild and the intermediate parent exits, the grandchild becomes an orphan and the Linux kernel automatically re-parents it (`PPID = 1`) to PID 1 (`systemd`). `systemd` listens for `SIGCHLD` and calls `waitpid(-1, ..., WNOHANG)` in a loop to reap every adopted zombie's exit status.
- **Go Deeper:** In Linux 3.4+, a non-PID-1 supervisor can also opt into becoming a **subreaper** via `prctl(PR_SET_CHILD_SUBREAPER)` so orphans re-parent to it instead of PID 1.
- **Likely Follow-Up:** What happens in a Docker container if your Python/Node PID 1 spawns subprocesses and doesn't call `wait()`? *Zombies accumulate inside the container until the PID table (`pids.max`) fills up—unless you use `--init` (`tini`).*
- **Common Trap:** Assuming the kernel automatically reaps zombies without PID 1 calling `wait()`.
</details>

<details>
<summary>4. [Intermediate] Explain `systemd` Socket Activation.</summary>

- **Concise Answer (2–5 sentences):** In socket activation, `systemd` creates and binds the listening TCP or Unix socket itself before the target daemon even starts. Incoming connections are buffered in the kernel's `listen()` backlog, and `systemd` spawns the daemon on demand (passing the already-open socket FD), avoiding startup race conditions and saving RAM for rarely used services.
- **Go Deeper:** This also enables zero-downtime daemon restarts: `systemd` holds the listening socket open while the service restarts and drains.
- **Likely Follow-Up:** Does the service need code support for socket activation? *Yes, it calls `sd_listen_fds()` (or reads `LISTEN_FDS` env var) to inherit FD 3+ instead of calling `bind()` itself.*
- **Common Trap:** Thinking socket activation is a user-space TCP proxy; `systemd` hands the real kernel socket FD directly to the service.
</details>

<details>
<summary>5. [Intermediate] Why is cgroup-based process tracking in `systemd` superior to `.pid` files?</summary>

- **Concise Answer (2–5 sentences):** A `.pid` file is just a text file written by a daemon—if the daemon crashes without deleting it, or if a worker forks detached grandchildren, `kill $(cat app.pid)` misses the stray workers or kills an unrelated process that reused the PID. Because `systemd` places every service in a dedicated Linux cgroup, it knows the exact set of processes belonging to that service and can kill all of them cleanly.
- **Go Deeper:** `systemctl status <svc>` displays the entire cgroup process tree and live memory/CPU usage directly from `/sys/fs/cgroup/`.
- **Likely Follow-Up:** Can a malicious or buggy worker escape its `systemd` cgroup? *No—child processes automatically inherit their parent's cgroup.*
- **Common Trap:** Thinking `systemd` only uses cgroups for resource limits; its primary use is reliable process grouping.
</details>

<details>
<summary>6. [Intermediate] Compare `Requires=` vs `Wants=` and `After=` in a `systemd` unit file.</summary>

- **Concise Answer (2–5 sentences):** `Requires=` and `Wants=` define **activation** dependencies (if A `Requires` B, starting A starts B, and if B fails, A won't start; `Wants` is weaker and starts A even if B fails). `After=` defines **ordering** only—without `After=`, `systemd` starts both A and B simultaneously!
- **Go Deeper:** Almost every `Requires=network.target` or `Wants=postgresql.service` needs a paired `After=` if ordering matters.
- **Likely Follow-Up:** Which one should you prefer by default: `Wants=` or `Requires=`? *`Wants=` is recommended for resilience unless the service literally cannot run without the dependency.*
- **Common Trap:** Writing `Requires=db.service` and assuming `systemd` will wait for `db.service` before starting your app (you still need `After=db.service`).
</details>

<details>
<summary>7. [Advanced] Why do containers often fail to respond to `docker stop` when running a shell script or Node.js as PID 1?</summary>

- **Concise Answer (2–5 sentences):** Two reasons: first, the Linux kernel protects PID 1 from `SIGTERM` and `SIGINT` unless PID 1 explicitly registers a signal handler. Second, if a shell script (`/bin/sh -c "node app.js"`) runs as PID 1 without `exec`, `/bin/sh` holds PID 1, ignores `SIGTERM`, and never forwards it to `node`.
- **Go Deeper:** Using **exec form** in Dockerfile (`CMD ["node", "app.js"]`) avoids `/bin/sh`, and adding `--init` (`tini`) or `exec "$@"` in entrypoint scripts ensures signals reach the app and zombies are reaped.
- **Likely Follow-Up:** What does `exec` do in an entrypoint shell script? *It replaces the shell process image (`execve`) with the target binary, making the app itself PID 1.*
- **Common Trap:** Blaming `SIGTERM` delivery instead of PID 1 signal-protection rules and shell-form `CMD`.
</details>

<details>
<summary>8. [Advanced] What is `Type=notify` vs `Type=simple` in a `systemd` service unit?</summary>

- **Concise Answer (2–5 sentences):** With `Type=simple`, `systemd` considers the service "active/ready" the instant `execve()` succeeds, even if the app still needs 5 seconds to load caches or bind ports. With `Type=notify`, the app explicitly sends a `READY=1` datagram over `$NOTIFY_SOCKET` once it is truly ready to serve traffic, so dependent services wait accurately.
- **Go Deeper:** `Type=notify` also supports watchdog heartbeats (`WATCHDOG=1`) so `systemd` can automatically restart a deadlocked service that stopped responding.
- **Likely Follow-Up:** What is `Type=forking`? *Used for legacy daemons that double-fork into the background and exit the initial process.*
- **Common Trap:** Assuming `Type=simple` waits for the service to bind its TCP port before starting `After=` dependents.
</details>

---

## 13. Practice Problems with Solutions
**Problem 1:** A `systemd` unit has `Requires=redis.service` but omits `After=redis.service`. When you run `systemctl start api.service`, in what order do `redis.service` and `api.service` start?

<details>
<summary>Solution</summary>

They start **in parallel (simultaneously)**! `Requires=` only states that `redis.service` must also be activated; only `After=redis.service` enforces startup ordering.

</details>

---

## 14. Further Reading
- [`systemd(1)` — Linux Manual Page](https://man7.org/linux/man-pages/man1/systemd.1.html)
- [`systemd.unit(5)` — Unit Configuration](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
- [`tini` — A tiny but valid `init` for containers](https://github.com/krallin/tini)

---
**Navigation:** [Previous: Permissions and Users](./01-permissions-and-users.md) | [Module Index](./README.md) | [Next: /proc and /sys Filesystems](./03-proc-and-sys-filesystems-concept.md)
