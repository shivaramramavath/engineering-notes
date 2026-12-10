# Module 10: Linux in Practice (Concepts)

> **Scope:** Conceptual OS mechanics behind everyday Linux usage—processes & signals, users/permissions/`umask`, `init` & `systemd`, `/proc` & `/sys` virtual filesystems, and shells, file descriptors, pipes, and redirections.

## Contents
| # | Note | Description | Status |
| :-: | :--- | :--- | :---: |
| 00 | [Processes and Signals](./00-processes-and-signals.md) | `task_struct`, PID/PPID/PGID, `SIGTERM` vs `SIGKILL`, signal masks, exit codes | Complete |
| 01 | [Permissions and Users](./01-permissions-and-users.md) | UID/EUID, `rwx`, SUID/SGID/Sticky, `umask` numericals, capabilities | Complete |
| 02 | [Init and systemd](./02-init-and-systemd-concept.md) | PID 1 duties, SysVinit vs `systemd`, socket activation, cgroup tracking, `tini` | Complete |
| 03 | [`/proc` and `/sys` Filesystems](./03-proc-and-sys-filesystems-concept.md) | `procfs` vs `sysfs`, `/proc/<pid>/fd`, `maps`, `sysctl`, zero-disk VFS | Complete |
| 04 | [Shells and Pipes](./04-shells-and-pipes-concept.md) | `fork`+`dup2`+`execve`, FDs `0/1/2`, `pipe()`, `2>&1` order, builtins vs subshells | Complete |

## Learning Outcomes
- Distinguish `SIGTERM` from `SIGKILL`, explain PID 1 signal rules, and decode `128 + N` exit codes.
- Evaluate Linux DAC permissions (`u/g/o`), special bits (`SUID`, `SGID`, `Sticky`), and `umask` calculations.
- Explain `systemd` parallel dependency graphs, socket activation, cgroup tracking, and orphan reaping.
- Use `/proc` and `/sys` concepts to explain how `ps`, `free`, `lsof`, and `sysctl` work.
- Trace `fork()`, `pipe()`, `dup2()`, and `execve()` for shell pipelines and redirections.

## Prerequisites
- [Module 00: Foundations](../00-foundations/README.md)
- [Module 01: Processes](../01-processes/README.md)
- [Module 07: Storage & File Systems](../07-storage-and-file-systems/README.md)

## Cross-Link
- For hands-on Linux shell commands, networking tools, and server administration, see [Linux](../../../04-devops/linux/README.md).

---
**Next Module:** [Module 11: OS Interview Question Bank](../11-interview-bank/README.md)
