# Linux Permissions, Users, and Identity

> **Summary:** Linux enforces Discretionary Access Control (DAC) using numeric UIDs/GIDs, `rwx` permission bits for user/group/other, special bits (`SUID`, `SGID`, `Sticky`), and `umask` defaults.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [Processes and Signals](./00-processes-and-signals.md), [Linux Permissions & ACLs](../08-protection-and-security/README.md) |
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
Linux identity and file access control rests on:
- **Users & Groups:** Numeric **UID** (`0` = `root`, `1–999` = system/service accounts, `1000+` = human users) and **GID** (primary + supplementary groups), mapped from names via `/etc/passwd` and `/etc/group` (with hashed passwords in `/etc/shadow`).
- **Permission Bits (`rwx`):** Three 3-bit octets on every inode for **User (owner)**, **Group**, and **Others**, plus 3 special bits (**SUID**, **SGID**, **Sticky**).
- **`umask`:** A per-process bitmask that strips default permissions when new files or directories are created.

---

## 2. Why It Exists
Unix was designed as a multi-user time-sharing OS where dozens of users and background daemons shared one machine. Without user isolation and file permissions, any user could read `/etc/shadow`, kill another user's processes, or overwrite `/bin/ls`. Separating `UID 0` (`root`) from unprivileged service accounts limits blast radius when a network service (like `nginx` or `postgres`) is compromised.

---

## 3. Intuition & Analogy
- **UID / GID = Employee Badge & Department:** Your badge number (UID) and team memberships (GIDs) determine which rooms you can enter.
- **Sticky Bit (`/tmp`) = Shared Office Whiteboard:** Anyone can write a new note on the shared board (`w` on directory), but only the person who wrote a specific note (or the building manager `root`) can erase it.

---

## 4. How It Works
```mermaid
flowchart LR
    Proc["Process (EUID, EGID, Supp GIDs)"] -->|"open('/var/log/app.log')"| Check1{"EUID == 0 (root)?"}
    Check1 -->|"Yes"| Allow["Bypass DAC (unless LSM/caps block)"]
    Check1 -->|"No"| Check2{"EUID == file.uid?"}
    Check2 -->|"Yes"| Owner["Use Owner (u) bits ONLY"]
    Check2 -->|"No"| Check3{"Any GID == file.gid?"}
    Check3 -->|"Yes"| Group["Use Group (g) bits ONLY"]
    Check3 -->|"No"| Other["Use Other (o) bits"]
```

### Permission Bits Meaning (Files vs Directories)
| Bit | Value | On a **File** | On a **Directory** |
| :-: | :-: | :--- | :--- |
| **`r`** | `4` | Read file contents | List filenames (`ls`) |
| **`w`** | `2` | Modify/truncate contents | Create, rename, or delete entries inside |
| **`x`** | `1` | Execute as a program/script | Traverse/enter (`cd`), access inodes inside |

### Special Bits (4th Leading Octal Digit)
| Bit | Octal | Symbol | On a **File** | On a **Directory** |
| :--- | :-: | :---: | :--- | :--- |
| **SUID** | `4000` | `s` (in `u`) | Process runs with **file owner's EUID** (e.g., `/usr/bin/passwd`) | Ignored on Linux |
| **SGID** | `2000` | `s` (in `g`) | Process runs with file group's EGID | New files inherit **directory's GID** (team sharing) |
| **Sticky** | `1000` | `t` (in `o`) | Ignored on Linux | Only file owner, dir owner, or `root` can delete/rename files (`/tmp`) |

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **RUID vs EUID** | Real UID (who started the process) vs Effective UID (used by kernel for permission checks). |
| **DAC** | Discretionary Access Control—owner decides `rwx` permissions on their own files. |
| **`umask`** | Bitmask subtracted (bitwise `~umask & default`) from `0666` (files) or `0777` (dirs) at creation. |
| **`/etc/passwd` & `/etc/shadow`** | World-readable user metadata vs root-only hashed password store. |
| **POSIX ACLs** | Extended access lists (`getfacl`/`setfacl`) allowing per-user/per-group rules beyond single `u/g/o`. |

---

## 6. Worked Example / Numerical
**Scenario:** Calculate the resulting permissions when a process creates a new file and a new directory under `umask 027` vs `umask 022`.
*(Formula: $\text{Effective} = \text{Base} \ \& \ \neg\text{umask}$; Base is `0666` for files and `0777` for directories.)*

1. **With `umask 022` (standard default):**
   - **New File:** `0666 & ~0022` = `0666 & 0755` = **`0644`** (`rw-r--r--`)
   - **New Directory:** `0777 & ~0022` = `0777 & 0755` = **`0755`** (`rwxr-xr-x`)
2. **With `umask 027` (strict group-only):**
   - **New File:** `0666 & ~0027` = `0666 & 0750` = **`0640`** (`rw-r-----`)
   - **New Directory:** `0777 & ~0027` = `0777 & 0750` = **`0750`** (`rwxr-x---`)

*(Note why bitwise AND-NOT matters: if `umask` is `0111` and base is `0666`, `0666 & ~0111 = 0666`, NOT `0555`—`umask` never removes a bit that wasn't in the base!)*

---

## 7. Advantages, Disadvantages & Trade-Offs
| Mechanism | Advantages | Disadvantages | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Classic `u/g/o` (`rwx`)** | Simple, fast (stored directly in inode), universally understood. | Can't grant access to two specific users without creating a new group (needs ACLs). | Trades fine-grained flexibility for simplicity. |
| **SUID Binaries** | Allows unprivileged users to perform specific privileged tasks (e.g., `passwd`, `sudo`). | A vulnerability in an SUID binary gives instant `root` privilege escalation. | Trades attack-surface minimisation for convenience (modern Linux prefers Capabilities). |

---

## 8. Comparison Table
| Feature | DAC (`chmod` / `rwx`) | POSIX ACLs (`setfacl`) | Capabilities (`setcap`) |
| :--- | :--- | :--- | :--- |
| **Granularity** | Single owner, single group, others | Arbitrary list of users and groups | Per-process kernel privilege bits |
| **Scope** | Files & directories | Files & directories | Process operations (ports < 1024, `ptrace`, etc.) |
| **Complexity** | Low (9+3 bits in inode) | Medium (extended attributes) | Medium (replaces monolithic SUID root) |

---

## 9. Real-World Usage
- **Least-Privilege Service Accounts:** Web servers (`www-data`), databases (`postgres`), and container images (`USER 10001:10001`) run as non-root UIDs so an RCE bug cannot overwrite `/etc` or read SSH keys.
- **`/tmp` (`1777` / `drwxrwxrwt`):** Every user can create temp files, but the Sticky bit prevents User A from deleting User B's temp files.

> **Practical Cross-Link:** For hands-on `chmod`, `chown`, `useradd`, `sudo`, and `umask` commands, see [Linux](../../../04-devops/linux/README.md).

---

## 10. Common Misconceptions
1. **"If `other` has `rwx` and `owner` has `---`, the owner can still read the file."** — False! The kernel checks the **first matching** category (Owner -> Group -> Other) and **stops**. If the owner has `---`, access is denied even if `other` is `rwx`!
2. **"To delete a file, you need write (`w`) permission on the file itself."** — False! Deleting a file modifies the **directory's** entry list, so you need `w` (and `x`) on the **parent directory**, regardless of the file's own permissions.
3. **"`chmod` uses subtraction for `umask`."** — False for odd digits: `umask` uses **bitwise `AND NOT`** (`base & ~umask`), never arithmetic subtraction.

---

## 11. Quick Revision
- Linux checks **EUID** (effective UID) first: `0` bypasses DAC; otherwise it matches **Owner -> Group -> Other** and stops at the first match.
- On **directories**: `r` = list names, `w` = create/delete/rename files inside, `x` = traverse (`cd` / access inodes).
- **SUID (`4000`)** runs executable as file owner; **SGID (`2000`)** on dirs inherits group; **Sticky (`1000`)** on `/tmp` blocks deleting others' files.
- **`umask`** masks out bits from `0666` (files) / `0777` (dirs) via `base & ~umask`.
- Deleting a file depends on **parent directory `w+x`**, not the file's own `w` bit.

- **1-Minute Spoken Interview Answer:** "Linux uses Discretionary Access Control based on numeric UIDs, GIDs, and `rwx` permission bits for owner, group, and others. When a process opens a file, the kernel checks its Effective UID: if it matches the file's owner, it evaluates only the owner bits and stops; otherwise it checks group, then other. On directories, `r` allows listing filenames, `w` allows creating or deleting entries, and `x` allows traversing into the directory—which is why deleting a file requires write permission on its parent directory, not the file itself. Special bits add SUID for running an executable with the owner's EUID, SGID on directories for group inheritance, and the Sticky bit on `/tmp` so users can't delete each other's files. New files get default permissions via `base & ~umask`."

---

## 12. Interview Questions with Answers
> 8 distinct graded questions (`[Basic]`, `[Intermediate]`, `[Advanced]`).

<details>
<summary>1. [Basic] Why can a user delete a read-only file (`0444`, owned by root) inside a directory they own with `0755`?</summary>

- **Concise Answer (2–5 sentences):** Deleting a file (`unlink()`) modifies the **parent directory's** mapping of filenames to inodes, not the file's contents. Because the user owns the directory with `rwx` (`w` + `x`), they are permitted to remove entries from that directory unless the directory has the **Sticky bit** (`1000`) set.
- **Go Deeper:** Note that `rm` interactively prompts if the file is unwritable, but `rm -f` or `unlink()` succeeds immediately.
- **Likely Follow-Up:** How do you prevent users from deleting each other's files in a shared `0777` directory like `/tmp`? *Set the Sticky bit (`chmod 1777 /tmp`).*
- **Common Trap:** Thinking `w` on the file itself controls deletion.
</details>

<details>
<summary>2. [Basic] What does `x` (execute) permission on a directory do?</summary>

- **Concise Answer (2–5 sentences):** On a directory, `x` means **search/traverse** permission: it allows a process to `cd` into the directory and access files/inodes inside it if it already knows their exact names. Without `x`, even if you have `r`, you can list filenames (`ls`) but cannot `stat()` their metadata or open any file inside.
- **Go Deeper:** Conversely, a directory with `--x` (execute only, no read) lets a user open `/dir/secret.txt` if they know the exact path, while hiding directory listings (`ls` fails).
- **Likely Follow-Up:** What happens if a directory has `rw-` (6) without `x`? *You can `ls` names, but `ls -l` shows `???` for metadata and you cannot `cd` or open files.*
- **Common Trap:** Thinking `x` on a directory means "execute all scripts inside."
</details>

<details>
<summary>3. [Intermediate] Explain the difference between Real UID (RUID), Effective UID (EUID), and Saved Set-UID (SUID).</summary>

- **Concise Answer (2–5 sentences):** **RUID** identifies who originally launched the process (used for accounting and sending signals). **EUID** is the identity the kernel actually checks for file permissions and privileges. When an unprivileged user runs an SUID-root binary (like `passwd`), RUID remains `1000`, EUID becomes `0` (root), and **Saved Set-UID** stores `0` so the program can temporarily drop privileges to `1000` and restore `0` only when needed.
- **Go Deeper:** Least-privilege programs like `sudo` or `sshd` drop EUID to the user's UID whenever they don't need root.
- **Likely Follow-Up:** Why did `/etc/shadow` replace storing hashes in `/etc/passwd`? *Because `/etc/passwd` must be world-readable (`644`) so tools like `ls` can map UIDs to usernames, whereas `/etc/shadow` is `0640` (`root:shadow`) to prevent offline password cracking.*
- **Common Trap:** Thinking `whoami` prints RUID; `whoami` prints **EUID**.
</details>

<details>
<summary>4. [Intermediate] If a file has permissions `0077` (`----rwxrwx`) owned by `alice:devs`, can `alice` read it?</summary>

- **Concise Answer (2–5 sentences):** **No.** When `alice` opens the file, the kernel sees `EUID == file.uid`, evaluates the **owner** bits (`---`), and immediately denies access (`EACCES`) without falling through to group or other bits.
- **Go Deeper:** Even if `alice` is in the `devs` group, the kernel's DAC algorithm checks `Owner -> Group -> Other` as mutually exclusive branches.
- **Likely Follow-Up:** What about `root` (`EUID 0`)? *`root` bypasses standard DAC read/write checks regardless of `0000` permissions (though `x` still requires at least one `x` bit set).*
- **Common Trap:** Assuming Linux takes the union (OR) of owner, group, and other permissions.
</details>

<details>
<summary>5. [Intermediate] Why is an SUID shell script (`#!/bin/bash`) ignored on modern Linux?</summary>

- **Concise Answer (2–5 sentences):** Linux intentionally ignores SUID/SGID bits on interpreted scripts (`#!`) because of a classic **TOCTOU (Time-of-Check to Time-of-Use)** race condition: between the kernel reading the `#!` interpreter and `/bin/bash` opening the script path, an attacker could swap a symlink to execute arbitrary commands as `root`.
- **Go Deeper:** Plus, shells are heavily influenced by environment variables (`IFS`, `PATH`, `LD_PRELOAD`), making SUID scripts notoriously unsafe. Use `sudo` rules or compiled wrappers instead.
- **Likely Follow-Up:** How does Linux handle `LD_PRELOAD` for SUID C binaries? *The dynamic linker (`ld.so`) ignores `LD_PRELOAD` and `LD_LIBRARY_PATH` whenever `AT_SECURE` is set (i.e., `RUID != EUID`).*
- **Common Trap:** Expecting `chmod +s myscript.sh` to run the script as root.
</details>

<details>
<summary>6. [Intermediate] How do Linux Capabilities improve upon SUID-root binaries?</summary>

- **Concise Answer (2–5 sentences):** An SUID-root binary grants **all** root powers (`EUID 0`), even if the binary only needs to bind port 80 or send ICMP ping packets. File capabilities (`setcap cap_net_raw+ep /bin/ping`) grant only the single narrow privilege bit needed, so a buffer overflow in `ping` won't yield full root access.
- **Go Deeper:** Similarly, web servers can be granted `CAP_NET_BIND_SERVICE` to bind port 80/443 without ever starting as root.
- **Likely Follow-Up:** Where are file capabilities stored? *In extended attributes (`security.capability`) on the file's inode.*
- **Common Trap:** Thinking `CAP_NET_BIND_SERVICE` is needed inside containers if you map host port 80 to container port 8080 (the app binds 8080 unprivileged).
</details>

<details>
<summary>7. [Advanced] Why can't you pass `chown` ownership of a file to another user as a non-root user on Linux?</summary>

- **Concise Answer (2–5 sentences):** Allowing unprivileged users to give away file ownership would let them bypass disk quotas (create a 10 GB file and `chown` it to someone else) or create an SUID binary owned by another user. Therefore, Linux requires `CAP_CHOWN` (typically `root`) to change a file's owner UID.
- **Go Deeper:** A regular user *can* change a file's **group** (`chgrp`) to another group they belong to, provided they own the file.
- **Likely Follow-Up:** How do you share a directory among a team of developers so new files stay group-writable? *Set the **SGID** bit (`chmod 2775 /shared`) so new files inherit the shared group, plus a `002` umask or default ACL.*
- **Common Trap:** Thinking file owners can always `chown` their own files to someone else.
</details>

<details>
<summary>8. [Advanced] What is the difference between `umask 027` and `chmod 027`?</summary>

- **Concise Answer (2–5 sentences):** `chmod 027` sets a file's exact permissions to `----w-rwx` (allowing others full access while blocking the owner!). `umask 027` is a **mask** that *subtracts* bits (`base & ~027`), resulting in `0640` for new files and `0750` for new directories.
- **Go Deeper:** `umask` only affects newly created files/directories during `open(O_CREAT)` or `mkdir()`; it never changes existing files.
- **Likely Follow-Up:** If a C program calls `open("f", O_CREAT, 0600)` with `umask 022`, what are the final permissions? *`0600 & ~0022 = 0600` (umask can only remove bits, never add them).*
- **Common Trap:** Confusing `umask` bits (bits to *remove*) with `chmod` bits (bits to *grant*).
</details>

---

## 13. Practice Problems with Solutions
**Problem 1:** Given `umask 026`:
1. What permissions does a newly created file (`base 0666`) get?
2. What permissions does a newly created directory (`base 0777`) get?

<details>
<summary>Solution</summary>

1. **New File:** `0666` (`110 110 110`) `& ~0026` (`111 101 001`) = `110 100 000` = **`0640`** (`rw-r-----`).
2. **New Directory:** `0777` (`111 111 111`) `& ~0026` (`111 101 001`) = `111 101 001` = **`0751`** (`rwxr-x--x`).

</details>

---

## 14. Further Reading
- [`inode(7)` — File Permissions & Mode Bits](https://man7.org/linux/man-pages/man7/inode.7.html)
- [`credentials(7)` — UID/GID/EUID](https://man7.org/linux/man-pages/man7/credentials.7.html)
- [`umask(2)` — Linux Manual Page](https://man7.org/linux/man-pages/man2/umask.2.html)

---
**Navigation:** [Previous: Processes and Signals](./00-processes-and-signals.md) | [Module Index](./README.md) | [Next: Init and systemd](./02-init-and-systemd-concept.md)
