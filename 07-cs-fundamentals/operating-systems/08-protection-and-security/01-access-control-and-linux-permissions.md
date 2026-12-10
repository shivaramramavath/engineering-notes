# Access Control and Linux Permissions

> **Summary:** **Access control** governs which subjects (users/processes) may perform which operations on which objects (files/resources), implemented in Linux via **Discretionary Access Control (DAC)** (`rwx`, `setuid`, ACLs), **Capabilities**, and **Mandatory Access Control (MAC)** (SELinux/AppArmor).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Protection Rings and Privilege Levels](./00-protection-rings.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
**Access control** is the OS policy framework enforcing the **Principle of Least Privilege** across files, devices, and IPC objects:
- **DAC (Discretionary Access Control):** Resource owners decide who can access their objects. In Linux, this is classic **UGO (`user`/`group`/`other`) `rwx` bits**, special bits (`setuid`, `setgid`, `sticky`), and **POSIX ACLs**.
- **Linux Capabilities:** Splits all-powerful `root` (`UID 0`) into ~40+ granular privileges (e.g., `CAP_NET_BIND_SERVICE`, `CAP_SYS_ADMIN`).
- **MAC (Mandatory Access Control):** A system-wide security policy (e.g., **SELinux**, **AppArmor**) enforced by the kernel via **LSM (Linux Security Modules)** that even `root` or file owners cannot override.

## 2. Why It Exists
Multi-user and multi-service systems run untrusted or internet-facing processes (web servers, databases, user shells) on the same host. Without fine-grained access control:
- Any user could read `/etc/shadow` or overwrite system binaries.
- A compromised web server running as `root` would own the entire machine.
- Even DAC alone is insufficient if a user accidentally `chmod 777`s a sensitive file or a root-owned daemon is tricked into reading `/etc/passwd`—hence **Capabilities** and **MAC**.

## 3. Intuition & Analogy
Think of a **corporate office building**:
- **DAC (`rwx`):** Each employee owns their desk drawer and decides who gets a copy of their key (owner/team/everyone).
- **Capabilities:** Instead of giving the receptionist the *master building key* (`root`) just to unlock the front door at 8 AM, give them *only* the front-door badge (`CAP_NET_BIND_SERVICE`).
- **MAC (SELinux / AppArmor):** Building-wide security turnstiles programmed by the security team—even if an employee leaves their drawer unlocked (`chmod 777`), a visitor badge (`httpd_t`) is physically blocked from entering the payroll room!

## 4. How It Works

```mermaid
flowchart TD
    Req["Process (UID, GIDs, Caps, Security Context) requests open(file, mode)"] --> DAC{"1. DAC Check (Inode UID/GID/rwx + ACLs)"}
    DAC -->|Deny| EACCES["Return -EACCES"]
    DAC -->|Allow| MAC{"2. LSM / MAC Hook (SELinux / AppArmor)"}
    MAC -->|Deny| EACCES
    MAC -->|Allow| OK["Grant File Descriptor"]
```

### Linux `rwx` Bits & Special Modes (12-bit `mode`)
1. **Standard 9 bits:** `User (owner)` | `Group` | `Other`, each with `r (4)`, `w (2)`, `x (1)`.
   - **On Files:** `r` = read content, `w` = modify content, `x` = execute as program.
   - **On Directories:** `r` = list filenames (`ls`), `w` = create/delete/rename entries inside (requires `x` too!), `x` = **traverse** (`cd` into or access known path inside).
2. **Special 3 bits:**
   - **`setuid` (`4000`, `rws`):** Executing the binary sets the process's **Effective UID (EUID)** to the file owner's UID (e.g., `/usr/bin/passwd` runs as `root` temporarily to update `/etc/shadow`).
   - **`setgid` (`2000`, `rws`):** On binaries, sets EGID to file group; on directories, new files inherit the directory's group.
   - **`sticky` (`1000`, `rwt`):** On shared directories like `/tmp` (`1777`), users can create files, but **only the file owner, directory owner, or root can delete/rename** a file.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **DAC (Discretionary Access Control)** | Access policy where the object's owner controls its permissions (standard POSIX `rwx` & ACLs). |
| **MAC (Mandatory Access Control)** | Kernel-enforced central policy (SELinux, AppArmor) that restricts processes regardless of UID/DAC permissions. |
| **EUID / RUID / SUID** | Effective UID (used for permission checks), Real UID (who launched the process), Saved Set-UID (for dropping/restoring privilege). |
| **`umask`** | Per-process bitmask *subtracted* from default creation permissions (`0666` for files, `0777` for dirs). |
| **POSIX ACL** | Access Control Lists extending UGO `rwx` to specify permissions for arbitrary multiple users and groups. |
| **Linux Capabilities** | Granular kernel privilege flags (e.g., `CAP_NET_RAW`, `CAP_CHOWN`) replacing monolithic `root`. |

## 6. Worked Example / Numerical
**1. Calculating `chmod` and `umask`:**
- Suppose `umask = 0027` (`----w-rwx`):
  - New file (`touch data.txt`, base `0666`): `0666 & ~0027` = `0640` (`-rw-r-----`: owner rw, group r, other none).
  - New directory (`mkdir logs`, base `0777`): `0777 & ~0027` = `0750` (`drwxr-x---`).
- *(Note: `umask` is bitwise `base & ~mask`, NOT arithmetic subtraction! E.g., `0666 & ~0111 = 0666`, because files don't start with `x` bits anyway.)*

**2. Directory Traversal Permission Check:**
Suppose `/srv/app/secret.txt` has permissions:
- `/` (`0755`, root:root)
- `/srv` (`0711`, root:root) -> `other` has `--x` (execute, NO read!)
- `/srv/app` (`0755`, app:app)
- `/srv/app/secret.txt` (`0644`, app:app)
Can unprivileged user `bob` run:
- `ls /srv`? **No (`EACCES`)** — `bob` lacks `r` on `/srv`.
- `cat /srv/app/secret.txt`? **Yes!** — `bob` has `x` (traverse) on `/`, `/srv`, `/srv/app`, and `r` on `secret.txt`.

## 7. Advantages, Disadvantages & Trade-Offs
- **POSIX UGO `rwx`:** Simple, fast (fits in 12 bits of the inode), universal; **limit:** cannot express "allow Alice `rw` and Bob `r` without creating a new group" (needs POSIX ACLs).
- **`setuid` Binaries:** Convenient for tools like `sudo` and `passwd`, but dangerous if the binary has a bug—giving attackers full `root` EUID. Modern Linux prefers **file capabilities** (`setcap`) over `setuid root`.
- **MAC (SELinux / AppArmor):** Strongest defense-in-depth (confines even compromised root services), at the cost of policy complexity and administrative learning curve.

## 8. Comparison Table
| Mechanism | Who Controls Policy? | Granularity | Overrides `root`? | Overhead / Complexity |
| :--- | :--- | :--- | :---: | :--- |
| **POSIX `rwx` (DAC)** | File owner | Owner / Group / Other | No | Minimal |
| **POSIX ACLs (DAC)** | File owner | Per-user & per-group entries | No | Low |
| **Linux Capabilities** | Kernel / Admin (`setcap`) | ~40+ privilege flags per thread | Splits `root` | Low–Moderate |
| **AppArmor (MAC)** | Security admin (path-based) | Per-binary path rules | **Yes** | Moderate |
| **SELinux (MAC)** | Security admin (label-based) | Per-process & per-inode labels | **Yes** | High (strictest) |

## 9. Real-World Usage
- **Web Servers (`CAP_NET_BIND_SERVICE`):** Binding to port `80`/`443` traditionally required `root`. With `setcap 'cap_net_bind_service=+ep' /usr/sbin/nginx`, Nginx binds port 443 without full `root` privileges.
- **Containers (Docker / Kubernetes):** Containers drop most Linux capabilities by default (keeping only a small subset like `CAP_NET_BIND_SERVICE`, `CAP_CHOWN`, and dropping `CAP_SYS_ADMIN`, `CAP_NET_ADMIN`) and apply **AppArmor/SELinux** profiles.
- **`/tmp` Directory:** Uses `1777` (`drwxrwxrwt`) so every user can create temp files without being able to delete other users' temp files.

## 10. Common Misconceptions
- **"Having `w` permission on a file is required to delete it."** -> **False!** Deleting (`unlink`) or renaming a file modifies the **parent directory**, so it requires **`w` and `x` on the parent directory**—even if the file itself is `0444` (read-only)! (Unless the directory has the **sticky bit** set.)
- **"Read (`r`) permission on a directory lets you `cd` into it."** -> False. `r` only lets you list filenames (`readdir`); **`x` (execute/search)** is what lets you `cd` into it or access files inside it.
- **"`umask` uses arithmetic subtraction (`666 - 022`)."** -> False! `umask` uses bitwise `AND NOT` (`base & ~umask`). Subtracting `0111` from `0666` would wrongly give `0555`, whereas `0666 & ~0111 = 0666`.

## 11. Quick Revision
- **DAC (`rwx`)**: Owner-controlled; checks **Effective UID/GID** against inode permissions.
- **Directories:** `r` = list names, `w` = add/delete/rename entries, `x` = traverse/access entries.
- **Special bits:** `setuid` (4000, run as owner), `setgid` (2000, run as group / inherit dir group), `sticky` (1000, only owner/root can delete in shared dir like `/tmp`).
- **`umask`:** `effective_mode = base_mode & ~umask`.
- **Capabilities:** Break `root` into ~40+ discrete privileges (e.g., `CAP_NET_BIND_SERVICE`).
- **MAC (SELinux/AppArmor):** Kernel-enforced central policy checked *after* DAC; confines even compromised `root` processes.
- **1-Minute Spoken Interview Answer:** "Linux access control layers Discretionary Access Control, Capabilities, and Mandatory Access Control. Under DAC, the kernel checks a process's effective UID and GIDs against each inode's owner/group/other `rwx` bits and optional POSIX ACLs—where directory `x` means traverse and `w` controls creating or deleting entries inside that directory. Special bits add `setuid` for temporary privilege elevation and the `sticky` bit on `/tmp` so users can't delete each other's files. To avoid granting full `root` via `setuid`, Linux Capabilities split root into granular flags like `CAP_NET_BIND_SERVICE`. Finally, Mandatory Access Control via SELinux or AppArmor enforces kernel-level policies on top of DAC that even a compromised root daemon cannot bypass."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What do `r`, `w`, and `x` mean on a directory vs. a regular file in Linux?</summary>

- **Concise Answer (2–5 sentences):** On a regular file, `r` allows reading contents, `w` allows modifying contents, and `x` allows executing it. On a directory, `r` allows listing filenames (`ls`), `w` allows creating, deleting, or renaming entries inside it (when paired with `x`), and `x` allows **traversing** the directory (`cd` or resolving paths through it).
- **Go Deeper:** Notice that `r` without `x` on a directory lets you list filenames, but `stat()` on those files fails because you cannot traverse into the directory to read their inodes.
- **Likely Follow-Up:** Why can a user sometimes delete a read-only (`0444`) file? (Because `unlink()` modifies the *directory*, not the file's data—so only `w+x` on the parent directory is checked!)
- **Common Trap:** Thinking `x` on a directory means "execute all scripts inside."
</details>

<details>
<summary>2. [Basic] Explain `setuid`, `setgid`, and the `sticky` bit with real examples.</summary>

- **Concise Answer (2–5 sentences):** `setuid` (`4000`) runs an executable with the file owner's Effective UID rather than the caller's (e.g., `/usr/bin/passwd` running as `root` so users can update `/etc/shadow`). `setgid` (`2000`) runs with the file's group, or on a directory causes new files to inherit the directory's group. The `sticky` bit (`1000`) on shared directories like `/tmp` prevents users from deleting or renaming files they don't own.
- **Go Deeper:** Note that Linux intentionally ignores `setuid` on interpreted shell scripts (`#!/bin/bash`) because of race conditions between reading the shebang and opening the script.
- **Likely Follow-Up:** How does `passwd` know *which* user's password to change if its EUID is `root`? (It checks the process's **Real UID (`RUID`)**!)
- **Common Trap:** Thinking `sticky` bit on modern Linux files keeps binaries pinned in swap/RAM (that was a 1970s Unix behavior, obsolete today).
</details>

<details>
<summary>3. [Intermediate] How does `umask` work, and what permissions do `umask 0022` and `umask 0077` produce?</summary>

- **Concise Answer (2–5 sentences):** `umask` specifies permission bits to *mask out* (clear) when new files (`0666` base) or directories (`0777` base) are created, using `base & ~umask`. With `0022`, files get `0644` (`rw-r--r--`) and directories get `0755` (`rwxr-xr-x`). With `0077` (strict private mode), files get `0600` and directories get `0700`.
- **Go Deeper:** `umask` is a per-process attribute inherited across `fork()` and `exec()`.
- **Likely Follow-Up:** Why is `umask` a bitwise `AND NOT` instead of arithmetic subtraction? (If `umask` is `0011` and file base is `0666`, `0666 & ~0011 = 0666`, whereas arithmetic subtraction would wrongly turn `6` into `5`, removing `w` and adding `x`!)
- **Common Trap:** Saying `umask 0022` subtracts `0022` arithmetically.
</details>

<details>
<summary>4. [Intermediate] Distinguish between Discretionary Access Control (DAC) and Mandatory Access Control (MAC).</summary>

- **Concise Answer (2–5 sentences):** In **DAC**, the owner of a resource controls who can access it (e.g., `chmod`, `chown`, POSIX ACLs), and `root` bypasses all checks. In **MAC** (SELinux, AppArmor), a system-wide security policy defined by the administrator is enforced by the kernel on every access—even file owners and `root` processes cannot grant themselves permissions the MAC policy forbids.
- **Go Deeper:** In Linux, MAC hooks via LSM (Linux Security Modules) run *after* DAC succeeds, meaning both DAC and MAC must allow an operation.
- **Likely Follow-Up:** How do SELinux and AppArmor differ? (SELinux labels every inode and process with security contexts stored in extended attributes `xattr`, whereas AppArmor enforces rules based on file *paths*.)
- **Common Trap:** Thinking MAC replaces DAC (in Linux, MAC layers *on top* of DAC).
</details>

<details>
<summary>5. [Intermediate] What are Linux Capabilities, and why are they safer than `setuid root`?</summary>

- **Concise Answer (2–5 sentences):** Traditionally, `UID 0` (`root`) had all-or-nothing kernel power. Linux Capabilities split `root` privileges into ~40+ independent flags (such as `CAP_NET_BIND_SERVICE` to bind ports `< 1024` or `CAP_SYS_TIME` to set the clock). Granting a binary only the single capability it needs via `setcap` drastically limits the blast radius if that binary is compromised, compared to `setuid root`.
- **Go Deeper:** Beware of `CAP_SYS_ADMIN`—it has become a catch-all capability for dozens of powerful syscalls (mounting, namespaces, etc.) and is nearly equivalent to full `root`.
- **Likely Follow-Up:** How are capabilities stored on an executable binary? (In the file's extended attributes `security.capability`.)
- **Common Trap:** Treating `CAP_SYS_ADMIN` as a harmless minimal capability.
</details>

<details>
<summary>6. [Intermediate] Explain the difference between Real UID (`RUID`), Effective UID (`EUID`), and Saved Set-UID (`SUID`).</summary>

- **Concise Answer (2–5 sentences):** **RUID** identifies the user who started the process. **EUID** is the UID the kernel actually checks for file and resource permissions (normally equal to RUID, unless running a `setuid` binary). **SUID** saves the elevated EUID when a `setuid` program temporarily drops privileges to RUID so it can safely switch back later if needed.
- **Go Deeper:** Best practice for `setuid` programs is to drop EUID to RUID immediately after performing the privileged setup (e.g., opening a privileged socket or file) and permanently clear SUID if no longer needed.
- **Likely Follow-Up:** Which UID does `open()` check? (**EUID**.)
- **Common Trap:** Confusing `SUID` (Saved Set-User-ID in the process struct) with the `setuid` permission bit on an inode (often both abbreviated SUID in casual talk).
</details>

<details>
<summary>7. [Advanced] Why does `ls -l` show a `+` sign at the end of permissions (e.g., `-rw-r--r--+`), and how do POSIX ACLs interact with `chmod`?</summary>

- **Concise Answer (2–5 sentences):** The `+` indicates the file has **POSIX ACLs** (extended access control entries beyond standard UGO bits). In POSIX ACLs, the standard `group` permission bits actually display and act as the **ACL mask**—the maximum permissions any named user or named group ACL entry can receive. Running `chmod g-w` updates the ACL mask and restricts all ACL entries accordingly.
- **Go Deeper:** Standard `rwx` lives in the inode's `i_mode`, while POSIX ACLs are stored in inode extended attributes (`system.posix_acl_access`).
- **Likely Follow-Up:** What command inspects and modifies POSIX ACLs? (`getfacl` and `setfacl`.)
- **Common Trap:** Thinking `chmod` only affects the primary group when ACLs are present.
</details>

<details>
<summary>8. [Basic] What happens if a process already has an open file descriptor to `secret.txt`, and an admin runs `chmod 000 secret.txt`?</summary>

- **Concise Answer (2–5 sentences):** The process can **still read and write** using its existing file descriptor! Linux checks DAC permissions only during `open()` (when creating the Open File Table entry), not on every subsequent `read()` or `write()` syscall. Changing permissions or `chown`ing the file only affects *future* `open()` calls.
- **Go Deeper:** This is why privilege-dropping servers open privileged files/ports first, then drop EUID to `nobody`—keeping the already-open FDs usable.
- **Likely Follow-Up:** Does `revoke()` exist on Linux? (Standard Linux doesn't have BSD's `revoke(2)` for regular files, though `vhangup()` exists for TTYs.)
- **Common Trap:** Assuming `chmod 000` immediately cuts off processes that already hold an open FD.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given `umask 0037`:
1. What permissions will a newly created regular file (`touch a.txt`) and directory (`mkdir d`) receive?
2. Write the octal `chmod` command to set `setuid` + `rwxr-xr-x` on a binary.
- **Solution:**
  1. Regular file: `0666 & ~0037` = `0666 & 0740` = **`0640`** (`-rw-r-----`).
     Directory: `0777 & ~0037` = `0777 & 0740` = **`0740`** (`drwxr-----`).
  2. `setuid` (`4000`) + `0755` = **`chmod 4755 binary`**.

**Problem 2:** Directory `/opt/data` has permissions `0700` owned by `alice:devs`. Inside it, `report.txt` has permissions `0644` owned by `bob:devs`. Can `bob` read `/opt/data/report.txt`? Can `alice` delete `/opt/data/report.txt`?
- **Solution:**
  - Can `bob` read `report.txt`? **No (`EACCES`)**—even though `bob` owns `report.txt`, `bob` lacks `x` (traverse) permission on the parent directory `/opt/data` (`0700`, owned by `alice`).
  - Can `alice` delete `report.txt`? **Yes**—`alice` owns `/opt/data` and has `w+x` on it (and there is no sticky bit), which is all `unlink()` requires.

## 14. Further Reading
- [Linux `capabilities(7)` Man Page](https://man7.org/linux/man-pages/man7/capabilities.7.html)
- [Linux `credentials(7)` Man Page](https://man7.org/linux/man-pages/man7/credentials.7.html)
- [NIST RBAC & Access Control Concepts](https://csrc.nist.gov/projects/role-based-access-control)

---
**Navigation:** [Previous: Protection Rings and Privilege Levels](./00-protection-rings.md) | [Module Index](./README.md) | [Next: ASLR, NX, and Stack Protection Concepts](./02-aslr-nx-stack-protection-concepts.md)
