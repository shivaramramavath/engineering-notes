# Module 08: Protection and Security (`08-protection-and-security/`)

> **Scope:** Hardware protection rings & privilege levels (Ring 0–3, ARM EL0–EL3, SMEP/SMAP), access control & Linux permissions (DAC `rwx`, `setuid`/`setgid`/sticky, `umask`, POSIX ACLs, Capabilities, MAC/SELinux/AppArmor), memory-corruption mitigations (ASLR, PIE, NX/DEP, Stack Canaries, RELRO, Shadow Stacks), and OS sandboxing (`seccomp-bpf`, `chroot`/`pivot_root`, Namespaces, Landlock).

## Contents
| # | Note | Description | Status |
| :-: | :--- | :--- | :---: |
| 00 | [Protection Rings and Privilege Levels](./00-protection-rings.md) | Ring 0–3, ARM EL0–EL3, `syscall` transitions, SMEP/SMAP, KPTI, `vDSO` | Complete |
| 01 | [Access Control and Linux Permissions](./01-access-control-and-linux-permissions.md) | DAC `rwx`, dir `x` vs `w`, `setuid`/`sticky`, `umask`, Capabilities, MAC | Complete |
| 02 | [ASLR, NX, and Stack Protection Concepts](./02-aslr-nx-stack-protection-concepts.md) | `W^X` / NX, ASLR + PIE, Stack Canaries, Guard Pages, RELRO, Shadow Stacks | Complete |
| 03 | [Sandboxing and seccomp Overview](./03-sandboxing-and-seccomp-overview.md) | `seccomp-bpf`, `NO_NEW_PRIVS`, TOCTOU limits, `chroot` vs `pivot_root`, Landlock | Complete |

## Learning Outcomes
- Explain how CPU hardware enforces **Ring 0 vs. Ring 3** (and **EL1 vs. EL0**) using privileged instructions, `U/S` page-table bits, and **SMEP/SMAP**.
- Compute effective file/directory permissions with **`umask`**, explain `setuid`/`setgid`/`sticky` bits, and contrast **DAC**, **Capabilities**, and **MAC (SELinux/AppArmor)**.
- Articulate how **NX (`W^X`)**, **ASLR/PIE**, and **Stack Canaries** work together as layered defensive mitigations and understand their limitations.
- Design a layered Linux sandbox using **Namespaces**, **Landlock**, and **`seccomp-bpf`** (`PR_SET_NO_NEW_PRIVS` + arch validation).

## Prerequisites
- [Module 00: Foundations](../00-foundations/README.md)
- [Module 06: Memory Management](../06-memory-management/README.md)

---
**Next Module:** [Module 09: Virtualisation and Containers](../09-virtualisation-and-containers/README.md)
