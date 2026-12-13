# Container Security

> **Summary:** Container security protects the container lifecycle—base images, registries, runtime isolation (namespaces, cgroups, seccomp), and orchestrators like Kubernetes—against privilege escalation, supply-chain tampering, and lateral movement.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Software Supply Chain Security](../06-application-security-and-sdlc/04-software-supply-chain-security.md), [System Hardening](../05-malware-and-endpoint/05-system-hardening.md) |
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
**Container security** is the defence-in-depth practice of securing containerised workloads across four layers:
1. **Image & Build Security:** Minimal/distroless base images, CVE scanning, non-root `USER`, and cryptographic signing (`cosign`).
2. **Registry Security:** Private registries, vulnerability gating, and immutable image digests (`@sha256:...`).
3. **Runtime & Host Security:** Linux kernel isolation (namespaces, cgroups), dropping Linux capabilities, `seccomp`/AppArmor profiles, and read-only root filesystems.
4. **Orchestrator Security (Kubernetes):** Pod Security Standards, RBAC, NetworkPolicies, and `etcd` encryption.

## 2. Why It Exists
Unlike Virtual Machines—which each run their own guest OS kernel—**containers share the host Linux kernel**. If a container runs as `root` with excessive capabilities (`--privileged`) or an unpatched kernel vulnerability, an attacker who gains RCE inside the app may **escape the container** onto the host node and compromise every other workload on that machine.

## 3. Intuition & Analogy
- A **Virtual Machine** is a **detached house**: it has its own foundation, plumbing, and walls (guest kernel + hypervisor).
- A **Container** is a **locked apartment inside a shared building**: all apartments share the same building foundation and plumbing (**host Linux kernel**). Linux **namespaces** are the apartment walls (you only see your own processes and files), **cgroups** are the utility meters (preventing one tenant from consuming all electricity/CPU), and **seccomp / capabilities** are rules forbidding tenants from knocking on the landlord's boiler room door (dangerous kernel syscalls).

## 4. How It Works
Container isolation relies on combining Linux kernel primitives with strict orchestrator admission policies:

```mermaid
flowchart TB
    subgraph Build["1. Build & Registry"]
        Img["Distroless / Minimal Image<br/>Non-root USER + CVE Scan + Signed"]
    end
    subgraph Runtime["2. Container Runtime Sandbox"]
        NS["Namespaces<br/>(PID, Net, Mnt, User Isolation)"]
        CG["cgroups<br/>(CPU / Memory Limits)"]
        Sec["Drop ALL Capabilities +<br/>seccomp + Read-Only RootFS"]
    end
    subgraph K8s["3. Kubernetes Orchestrator"]
        Adm["Admission Policy<br/>(Pod Security: Restricted)"]
        NetPol["NetworkPolicy<br/>(Default-Deny Pod Traffic)"]
    end
    Build --> K8s --> Runtime
```

Key defensive controls:
1. **Minimal / Distroless Images:** Removing `bash`, `curl`, `apt`, and package managers shrinks both CVE count and post-exploitation utility.
2. **Non-Root & Read-Only RootFS:** Running as `UID 10001` with `readOnlyRootFilesystem: true` prevents attackers from modifying binaries or writing persistence scripts.
3. **Drop Capabilities & Enable `seccomp`:** Drop `ALL` Linux capabilities (`CAP_NET_RAW`, `CAP_SYS_ADMIN`, etc.) and apply `RuntimeDefault` seccomp profile to block ~40+ dangerous syscalls.
4. **No `--privileged` & No `hostPath` / `docker.sock` Mounts:** Mounting `/var/run/docker.sock` or running `privileged: true` is equivalent to giving the container full root access to the host.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Linux Namespaces** | Kernel feature isolating what a process can *see* (PIDs, network interfaces, mounts, users, IPC). |
| **cgroups (Control Groups)** | Kernel feature limiting how many resources (CPU, memory, PIDs) a container can *consume* (preventing noisy-neighbour DoS). |
| **Linux Capabilities** | Granular root privileges (e.g., `CAP_NET_BIND_SERVICE` to bind port 80) instead of all-or-nothing `root`. |
| **seccomp** | Secure Computing Mode; a kernel filter restricting which system calls (syscalls) a process can invoke. |
| **Distroless Image** | A minimal container image containing only the app and runtime dependencies—no shell, no package manager. |
| **Pod Security Standards (PSS)** | Kubernetes built-in security profiles (`Privileged`, `Baseline`, `Restricted`). |

## 6. Worked Example / Numerical
**Scenario:** Comparing CVE attack surface across three base images for a small Go/Node microservice (illustrative typical counts):
- **`ubuntu:latest` (~80 MB + full OS utilities):** ~65–120+ OS packages; frequently ships with **30+ Low/Medium/High CVEs** requiring constant rebuilds.
- **`alpine:latest` (~7 MB, `musl` + `apk`):** ~15 packages; typically **0–3 CVEs**, still includes `/bin/sh` and `apk`.
- **`gcr.io/distroless/static-debian12:nonroot` (~2 MB):** Contains **no shell, no package manager**, only `ca-certificates` and `/etc/passwd`; **near-zero OS CVEs** and eliminates interactive shell execution if RCE occurs.

## 7. Advantages, Disadvantages & Trade-Offs
| Control | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Distroless / Scratch Images** | Tiny size; minimal CVEs; no shell for attackers. | Harder to debug live pods (must use `kubectl debug` ephemeral containers instead of `kubectl exec -it sh`). |
| **Read-Only Root Filesystem** | Stops runtime binary tampering and webshell drops. | Apps writing temp/cache files must mount explicit `emptyDir` volumes (e.g., `/tmp`). |
| **MicroVMs (Kata / Firecracker)** | Hardware hypervisor isolation per pod (stronger than shared kernel). | Slight memory/startup overhead compared to standard Linux containers. |

## 8. Comparison Table
| Isolation Layer | Standard Linux Container | Hardened Container (`Restricted` PSS) | MicroVM (Firecracker / Kata) |
| :--- | :--- | :--- | :--- |
| **Kernel** | Shared host kernel | Shared host kernel | Dedicated lightweight guest kernel |
| **User Inside Container** | Often `root` (UID 0) | Forced non-root (`runAsNonRoot: true`) | Non-root + hypervisor boundary |
| **Capabilities / Syscalls** | Default Docker/containerd caps | `drop: ["ALL"]` + `seccomp` + `allowPrivilegeEscalation: false` | Hypervisor + guest kernel |
| **Best Use Case** | Dev/local testing (not prod) | Standard production microservices | Untrusted multi-tenant code execution (e.g., serverless/CI) |

## 9. Real-World Usage
- **Kubernetes Pod Security Admission (PSA):** Cluster admins label production namespaces with `pod-security.kubernetes.io/enforce: restricted`, automatically rejecting any pod that tries to run as root, escalate privileges, or mount host paths.
- **Multi-Stage Dockerfiles:** Build the application in a full SDK image (`golang:1.23`), then copy *only* the compiled binary into `gcr.io/distroless/static:nonroot`.
- **Runtime Behavioural Detection (Falco / Tetragon):** eBPF-based runtime sensors watch syscalls in real time and alert if a web-app container suddenly spawns `/bin/sh`, reads `/etc/shadow`, or makes unexpected outbound connections.

## 10. Common Misconceptions
- **"Containers are security sandboxes like VMs."** By default, containers share the host kernel; without non-root, dropped capabilities, and seccomp, container breakout risk is significant.
- **"Running `USER nonroot` in the Dockerfile guarantees non-root in Kubernetes."** A Kubernetes manifest can override `runAsUser: 0` unless enforced by Pod Security Admission (`runAsNonRoot: true`).
- **"Scanning the image once at build time is enough."** New CVEs are discovered daily; registries must continuously re-scan stored images and alert on newly vulnerable running digests.

## 11. Quick Revision
- **Containers share the host Linux kernel**—isolation depends on **namespaces** (visibility), **cgroups** (resource limits), **capabilities**, and **seccomp** (syscall filtering).
- Always use **minimal/distroless images**, **non-root users**, **read-only root filesystems**, and **dropped capabilities (`ALL`)**.
- Never run `--privileged` containers or mount `/var/run/docker.sock` inside untrusted workloads.
- Enforce **Kubernetes Pod Security Standards (`Restricted`)** via admission control, and reference images by immutable **`@sha256:` digest**.
- Use **eBPF runtime sensors** (like Falco) to detect anomalous syscalls or shell spawns in production.
- **1-Minute Spoken Interview Answer:** "Because containers share the host Linux kernel rather than running their own hypervisor, container security requires defence in depth across build, registry, runtime, and orchestrator layers. At build time, we use multi-stage builds with minimal or distroless images, scan for CVEs, and sign digests with tools like cosign. At runtime, we enforce non-root execution, read-only root filesystems, dropped Linux capabilities, and seccomp profiles—backed by namespaces and cgroups. In Kubernetes, we enforce the Restricted Pod Security Standard, lock down RBAC and NetworkPolicies, and monitor runtime syscalls with eBPF tools."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Linux namespaces and cgroups in container security?</summary>

- **Concise Answer (2–5 sentences):** **Namespaces** isolate what a container can *see*—giving it its own view of process IDs (PID), network interfaces, filesystem mounts, and users so it cannot inspect or interfere with host or sibling processes. **cgroups (Control Groups)** limit how many physical resources (CPU, memory, disk I/O, PIDs) a container can *use*, preventing one compromised or buggy container from starving the host node (Denial of Service).
- **Go Deeper:** Without cgroups memory/PID limits, a simple fork bomb or memory leak inside one container can crash the entire Kubernetes worker node.
- **Likely Follow-Up:** Does a standard container have its own kernel? No—it shares the host kernel, which is why kernel exploits and syscalls must be constrained.
- **Common Trap:** Confusing namespaces (visibility isolation) with cgroups (resource quotas).
</details>

<details>
<summary>2. [Basic] Why should containers never run as `root` (UID 0), and why is `privileged: true` so dangerous?</summary>

- **Concise Answer (2–5 sentences):** By default, UID 0 inside a container maps to UID 0 on the host kernel (unless user-namespace remapping is enabled). If an attacker exploits an app vulnerability and escapes the container, running as UID 0 gives them root privileges on the host. Setting `privileged: true` disables almost all isolation—granting all Linux capabilities and access to host devices (`/dev`), making container escape trivial.
- **Go Deeper:** Set `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, and `capabilities: { drop: ["ALL"] }` in the Kubernetes `securityContext`.
- **Likely Follow-Up:** What if a web server needs to bind to port 80 or 443? Either bind to an unprivileged port like `8080` behind a LoadBalancer/Ingress, or grant *only* `CAP_NET_BIND_SERVICE` while dropping all other capabilities.
- **Common Trap:** Thinking `root` inside a container is harmless because it's "inside a container."
</details>

<details>
<summary>3. [Basic] Why are "distroless" base images recommended for production containers?</summary>

- **Concise Answer (2–5 sentences):** Distroless images contain only your application binary and its minimal runtime dependencies—stripping out shells (`/bin/sh`), package managers (`apt`/`apk`), and utilities like `curl`. This dramatically reduces image size and the number of OS-level CVEs to patch, while making post-exploitation harder because an attacker cannot spawn an interactive shell.
- **Go Deeper:** Always build with a **multi-stage Dockerfile**: compile in a full builder stage, then `COPY --from=builder` into a `distroless:nonroot` final stage.
- **Likely Follow-Up:** How do you troubleshoot a crashing distroless pod if there's no shell? Use `kubectl debug` to attach an ephemeral debugging container to the pod's process namespace.
- **Common Trap:** Using `ubuntu:latest` or `node:20` (full Debian) in production just for convenience.
</details>

<details>
<summary>4. [Intermediate] Why is mounting `/var/run/docker.sock` inside a container considered equivalent to giving the container root access to the host?</summary>

- **Concise Answer (2–5 sentences):** `/var/run/docker.sock` is the control socket for the Docker daemon, which runs as `root` on the host. Any process inside a container that can talk to that socket can issue API calls to spawn a new `--privileged` container mounting the host's `/` root filesystem—giving the attacker immediate full control over the host node.
- **Go Deeper:** This frequently arises when teams run CI/CD agents (like Jenkins or GitLab Runner) in containers that need to build Docker images ("Docker-in-Docker").
- **Likely Follow-Up:** How do you build container images safely inside CI/CD without mounting `docker.sock`? Use rootless/daemonless builders like **Kaniko**, **BuildKit rootless**, or **Buildah** inside isolated ephemeral runners.
- **Common Trap:** Mounting `docker.sock` into an internet-facing or multi-tenant CI container.
</details>

<details>
<summary>5. [Intermediate] How do `seccomp` and `readOnlyRootFilesystem` harden a running container?</summary>

- **Concise Answer (2–5 sentences):** **`seccomp`** filters system calls at the Linux kernel boundary, blocking dangerous syscalls (like `ptrace`, `kexec_load`, or `reboot`) that normal applications never need, shrinking the kernel attack surface. **`readOnlyRootFilesystem: true`** mounts the container's root `/` as read-only so even if an attacker gains RCE, they cannot overwrite application binaries, install tools, or modify system files.
- **Go Deeper:** In Kubernetes, enabling `seccompProfile: { type: RuntimeDefault }` activates the container runtime's vetted default syscall allowlist (blocking ~40+ risky syscalls out of 300+).
- **Likely Follow-Up:** What if your app needs to write temporary files or logs? Mount a size-limited `emptyDir` volume at `/tmp` (with `noexec` if supported) and stream logs to `stdout`/`stderr` rather than local files.
- **Common Trap:** Leaving `seccomp` set to `Unconfined` (the historical Kubernetes default).
</details>

<details>
<summary>6. [Intermediate] Explain the difference between Kubernetes Pod Security Standards `Baseline` and `Restricted`.</summary>

- **Concise Answer (2–5 sentences):** The `Baseline` profile prevents known privilege escalations—blocking `privileged: true`, `hostNetwork`, `hostPID`, `hostPath` volumes, and dangerous capabilities. The `Restricted` profile builds on `Baseline` with strict hardening best practices: requiring `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `drop: ["ALL"]` capabilities, and a `RuntimeDefault`/`Localhost` seccomp profile.
- **Go Deeper:** Production application namespaces should enforce `Restricted`, reserving `Baseline` or `Privileged` strictly for audited system/CNI daemonsets in `kube-system`.
- **Likely Follow-Up:** What replaced the deprecated PodSecurityPolicy (PSP) in Kubernetes? Built-in **Pod Security Admission (PSA)** labels on namespaces, or policy engines like Kyverno and OPA Gatekeeper.
- **Common Trap:** Trying to configure deprecated `PodSecurityPolicy` objects on modern Kubernetes clusters (removed in v1.25).
</details>

<details>
<summary>7. [Advanced] Why should production Kubernetes deployments pin container images by `@sha256:` digest instead of mutable tags like `:v1.2` or `:latest`?</summary>

- **Concise Answer (2–5 sentences):** Container tags like `:latest` or `:v1.2` are mutable pointers in a registry; an attacker who compromises the registry or CI push key could overwrite `:v1.2` with a malicious image, and nodes with `imagePullPolicy: Always` would pull the tampered code. Pinning by immutable `@sha256:...` digest guarantees that the exact cryptographically hashed image scanned and signed in CI is what runs on every node.
- **Go Deeper:** In addition, `cosign` signatures and SLSA attestations bind to the immutable image digest, not the tag.
- **Likely Follow-Up:** How do you manage digest updates cleanly without manual copy-paste? Use GitOps automation (e.g., Renovate or ArgoCD Image Updater) to open PRs updating digests automatically.
- **Common Trap:** Using `:latest` in production, which breaks rollback predictability and signature verification.
</details>

<details>
<summary>8. [Advanced] When are standard Linux containers not isolated enough, and what alternatives exist?</summary>

- **Concise Answer (2–5 sentences):** When executing **untrusted multi-tenant code**—such as running arbitrary user-submitted functions, online code sandboxes, or multi-tenant CI builds—a shared host kernel is too risky because a single kernel zero-day can compromise co-located tenants. In those cases, use **microVMs** (like AWS **Firecracker** or **Kata Containers**) or user-space kernel sandboxes (**gVisor**), which add a hardware-virtualised or syscall-intercepting boundary per workload.
- **Go Deeper:** MicroVMs boot in ~100ms with minimal memory overhead while giving each workload its own isolated kernel.
- **Likely Follow-Up:** What is the trade-off of gVisor or Kata Containers? Slightly higher syscall/I/O latency and memory overhead compared to native Linux containers.
- **Common Trap:** Running untrusted user-submitted code in standard Docker containers on a shared host.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Review this Kubernetes `securityContext` and identify three security improvements:
```yaml
securityContext:
  privileged: false
  runAsUser: 0
  allowPrivilegeEscalation: true
```
- **Solution:**
  1. Change `runAsUser: 0` (root) to `runAsNonRoot: true` and a non-zero UID (e.g., `runAsUser: 10001`).
  2. Set `allowPrivilegeEscalation: false` (prevents `setuid` binaries from gaining privileges).
  3. Add `readOnlyRootFilesystem: true`, `capabilities: { drop: ["ALL"] }`, and `seccompProfile: { type: RuntimeDefault }`.

**Problem 2:** Why does a container running `nginx` on port `80` normally fail if you set `runAsNonRoot: true`? How do you fix it cleanly?
- **Solution:** Linux requires `CAP_NET_BIND_SERVICE` (or root) to bind ports `< 1024`. Fix it by configuring `nginx` to listen on port `8080` (unprivileged) and mapping the Kubernetes `Service` port `80 -> targetPort: 8080`, or by granting *only* `CAP_NET_BIND_SERVICE` while dropping `ALL` others.

## 14. Further Reading
- [NIST SP 800-190: Application Container Security Guide](https://csrc.nist.gov/publications/detail/sp/800-190/final)
- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- [CIS Docker & Kubernetes Benchmarks](https://www.cisecurity.org/cis-benchmarks)

---
**Navigation:** [Previous: Cloud IAM](./01-cloud-iam.md) | [Module Index](./README.md) | [Next: Network Segmentation](./03-network-segmentation.md)
