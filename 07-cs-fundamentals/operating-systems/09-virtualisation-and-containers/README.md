# Module 09: Virtualisation & Containers

> **Scope:** OS and hardware virtualisation concepts—VMs vs containers, Type 1/Type 2 hypervisors and hardware extensions, Linux namespaces and cgroups, and the kernel features behind Docker (OverlayFS, `pivot_root`, capabilities, `seccomp-BPF`).

## Contents
| # | Note | Description | Status |
| :-: | :--- | :--- | :---: |
| 00 | [VMs vs Containers](./00-vms-vs-containers.md) | Hardware vs OS virtualisation, density numerical, microVMs | Complete |
| 01 | [Hypervisors](./01-hypervisors.md) | Type 1 vs Type 2, VT-x/AMD-V, VM-exit/entry, EPT, `virtio`, live migration | Complete |
| 02 | [Namespaces and cgroups](./02-namespaces-and-cgroups-concept.md) | 8 Linux namespaces, `clone`/`unshare`/`setns`, cgroups v1 vs v2, CFS throttling | Complete |
| 03 | [OS Features Behind Docker](./03-os-features-behind-docker.md) | OverlayFS copy-up/whiteouts, `pivot_root`, capabilities, `seccomp-BPF` | Complete |

## Learning Outcomes
- Explain the architectural, performance, and security trade-offs between VMs, microVMs, and containers.
- Trace how VT-x/AMD-V, EPT, and `virtio` minimise hypervisor overhead.
- Distinguish Linux **namespaces** (visibility) from **cgroups** (resource limits) and explain cgroups v2 CPU throttling.
- Describe how OverlayFS, `pivot_root`, capabilities, and `seccomp-BPF` work together inside an OCI container runtime.

## Prerequisites
- [Module 00: Foundations](../00-foundations/README.md) (kernel vs user mode, syscalls)
- [Module 01: Processes](../01-processes/README.md) (`fork`/`exec`/PCB)
- [Module 08: Protection & Security](../08-protection-and-security/README.md) (rings, sandboxing, seccomp)

## Cross-Link
- For hands-on Docker CLI, `Dockerfile` authoring, and Compose workflows, see [Docker](../../../04-devops/docker/README.md).

---
**Next Module:** [Module 10: Linux in Practice (Concepts)](../10-linux-in-practice/README.md)
