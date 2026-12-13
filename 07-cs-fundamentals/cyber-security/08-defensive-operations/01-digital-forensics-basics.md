# Digital Forensics Basics

> **Summary:** The scientifically rigorous, legally defensible process of preserving, acquiring, analyzing, and documenting digital evidence to determine what happened during a security incident or crime without altering the original data.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Incident Response Lifecycle](./00-incident-response-lifecycle.md), [CIA Triad](../00-foundations/00-cia-triad.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–30 min |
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

**Digital Forensics** (including **DFIR** — Digital Forensics and Incident Response) is the discipline of identifying, preserving, acquiring, examining, and presenting digital artifacts from computers, mobile devices, networks, and cloud environments in a manner that maintains **integrity** and **admissibility**.

Core principles:
1. **Do not alter original evidence** (use write-blockers and work on verified copies).
2. **Collect from most volatile to least volatile** (RFC 3227 Order of Volatility).
3. **Prove integrity mathematically** using cryptographic hashes (e.g., SHA-256) at acquisition and before analysis.
4. **Maintain an unbroken Chain of Custody** documenting every person, transfer, and storage location.

---

## 2. Why It Exists

During an incident, normal system administration (opening files, rebooting, running antivirus scans, installing patches) modifies timestamps, overwrites unallocated disk blocks, and clears volatile memory. Without forensic discipline:
- **Root cause remains unknown:** Teams cannot prove *how* the attacker entered or *which* records were accessed.
- **Evidence is inadmissible:** Courts and regulators reject evidence if integrity or chain of custody cannot be proven.
- **False conclusions:** Unverified artifacts or altered timestamps can mislead investigators into blaming the wrong user or missing lateral movement.

---

## 3. Intuition & Analogy

Think of a **physical crime scene investigation**:
- You do not walk through a crime scene with muddy boots or move items before photographing them.
- You rope off the area (containment/preservation), photograph and bag evidence in tamper-evident seals (imaging + cryptographic hashing), log every handoff in an evidence ledger (chain of custody), and run lab tests on samples—never on the sole original exhibit without documentation.

---

## 4. How It Works

Digital forensics follows a structured pipeline aligned with **NIST SP 800-86** (*Guide to Integrating Forensic Techniques into Incident Response*) and **RFC 3227** (*Guidelines for Evidence Collection and Archiving*):

```mermaid
flowchart LR
    A["1. Identify & Preserve (Isolate, Write-Blocker)"] --> B["2. Acquire by Volatility (RAM -> Network -> Disk -> Logs)"]
    B --> C["3. Hash & Seal (SHA-256 + Chain of Custody)"]
    C --> D["4. Analyze Working Copy (Timeline, Artifacts, Memory)"]
    D --> E["5. Report & Present (Factual Findings, Scope)"]
```

### Order of Volatility (RFC 3227)

Collect evidence from the shortest-lived data to the longest-lived data:
1. **CPU registers and cache**
2. **Routing tables, ARP cache, process table, kernel statistics, and RAM (volatile memory)**
3. **Temporary file systems** (e.g., `/tmp`, swap/pagefiles)
4. **Non-volatile storage (local disks, SSDs)**
5. **Remote logging and monitoring data** (SIEM, syslog, cloud audit logs)
6. **Physical configuration, network topology, and archival backups**

### Write-Blocking & Bitstream Imaging

- **Hardware/Software Write-Blocker:** Intercepts write commands to the suspect drive so the OS cannot update access timestamps or mount metadata.
- **Bit-for-bit (forensic) image:** Copies every sector—including unallocated space and slack space—rather than just copying visible files (`cp` or `tar` misses deleted file remnants).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Chain of Custody** | A chronological, signed record of who collected, handled, transferred, stored, and analyzed each piece of evidence. |
| **Order of Volatility** | The prioritized sequence for collecting digital evidence from most ephemeral (RAM) to most persistent (backups/archives). |
| **Write-Blocker** | A hardware device or software driver that permits read-only access to storage media, preventing accidental writes. |
| **Forensic Image** | A bit-for-bit copy of a storage device (often stored in raw `dd` or E01 format) verified by cryptographic hashes. |
| **Cryptographic Hash** | A one-way digest (e.g., SHA-256) computed before and after acquisition to prove the copy is identical to the original. |
| **MACB Timestamps** | Filesystem metadata timestamps: **M**odified, **A**ccessed, **C**hanged/MFT-modified, and **B**orn (created). |
| **Slack Space** | Unused bytes between the end of a file's logical size and the end of its allocated filesystem cluster, which may contain remnants of prior data. |
| **Super-Timeline** | A unified chronological timeline merging filesystem, registry, event log, browser, and network timestamps to reconstruct events. |

---

## 6. Worked Example / Numerical

**Scenario:** A responder acquires a forensic image of a `256 GB` NVMe drive and computes its cryptographic hash to prove integrity.

```text
Drive capacity         = 256 GB (decimal) = 256,000,000,000 bytes
Sequential read speed  = 400 MB/s (through forensic write-blocker)
Acquisition time       = 256,000 MB / 400 MB/s = 640 seconds (~10 min 40 sec)

Original drive SHA-256 = e3b0c44298fc1c149afbf4c8996fb924...7852b855
Image file SHA-256     = e3b0c44298fc1c149afbf4c8996fb924...7852b855
```

Because both SHA-256 digests match bit-for-bit, any single-bit alteration (which would change ~50% of the 256 output bits due to the avalanche effect) is ruled out. All analysis is then performed on a *working copy* of the image, never the master evidence image.

**Why file-level copy fails:** Suppose a `1,500`-byte file is stored on a filesystem with `4,096`-byte clusters. It occupies 1 cluster (`4,096` bytes), leaving `4,096 - 1,500 = 2,596` bytes of **file slack space**. A file-level copy (`cp`) captures only `1,500` bytes; a forensic bitstream image captures all `4,096` bytes plus unallocated clusters.

---

## 7. Advantages, Disadvantages & Trade-Offs

| Approach | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Dead-box imaging (powered off + write-blocker)** | High integrity; zero risk of active malware interfering with acquisition. | Loses all volatile memory (RAM), active network sockets, and unlocked disk encryption keys. |
| **Live acquisition (running system)** | Captures RAM, running processes, decrypted volumes, and network state. | Leaves a small forensic footprint on the live OS (memory/process artifacts of the acquisition tool itself). |
| **Triage collection (targeted artifacts)** | Fast (minutes instead of hours); ideal for large fleets or cloud incidents. | May miss unallocated space or deleted artifacts outside the targeted paths. |

---

## 8. Comparison Table

| Dimension | File-Level Backup (`tar` / `cp`) | Forensic Bitstream Image (`dd` / `E01`) | Live Memory Dump (RAM) |
| :--- | :--- | :--- | :--- |
| **Scope** | Allocated, visible files only | Every sector (allocated, unallocated, slack) | Volatile memory (processes, keys, sockets) |
| **Preserves deleted data?** | No | Yes (until overwritten) | Yes (recently freed/in-memory artifacts) |
| **Modifies source metadata?** | Often updates Access timestamps | No (when used with write-blocker) | Minimal footprint from acquisition agent |
| **Primary use case** | Business data recovery | Disk forensics & legal evidence | Malware analysis, credential/key recovery |

---

## 9. Real-World Usage

- **Ransomware root-cause analysis:** Analysts inspect Windows Event Logs (`Security`, `PowerShell`, `RDP`), Prefetch/ShimCache, and memory dumps to determine how initial access occurred before rebuilding.
- **Insider-threat investigations:** HR and Legal rely on write-blocked disk images, USB connection logs, and unbroken chain-of-custody records to establish factual timelines.
- **Cloud forensics:** Responders snapshot cloud block volumes (`EBS`, persistent disks), copy them to a locked forensic VPC/account, and analyze them offline while preserving immutable cloud API audit logs.

---

## 10. Common Misconceptions

- **"MD5 is good enough for modern forensic verification."** — While legacy tools still display MD5 alongside SHA-256, MD5 is vulnerable to chosen-prefix collision attacks; modern forensics should always use **SHA-256** (or SHA-256 + SHA-1/MD5 for legacy compatibility).
- **"Deleting a file immediately erases it."** — False. Deleting a file usually removes only its directory/MFT pointer and marks clusters as unallocated; the data remains until overwritten (though SSD TRIM/garbage collection accelerates physical erasure).
- **"Timestamps on a file can never lie."** — False. Attackers can modify user-visible timestamps ("timestomping"), so analysts cross-check `$STANDARD_INFORMATION` against `$FILE_NAME` in NTFS and correlate with external logs.
- **"Digital forensics is only for law enforcement."** — False. Enterprise DFIR teams use forensic techniques daily for breach scoping, regulatory reporting, and root-cause remediation.

---

## 11. Quick Revision

- **Core rule:** Never analyze original evidence directly; acquire a bit-for-bit copy using a write-blocker and verify integrity with **SHA-256**.
- **Order of Volatility (RFC 3227):** Registers/Cache $\rightarrow$ RAM/Network/Process state $\rightarrow$ Temp files $\rightarrow$ Disk $\rightarrow$ Remote logs $\rightarrow$ Archives.
- **Chain of Custody:** Logs every handoff, date/time, and storage location to prove evidence was not tampered with.
- **Bitstream vs. File copy:** Only bitstream imaging captures unallocated space and slack space (where deleted artifacts reside).
- **Live vs. Dead forensics:** Live acquisition captures RAM and unlocked encryption keys; dead-box imaging maximizes disk stability.
- **1-Minute Spoken Interview Answer:** *"Digital forensics is the disciplined process of preserving, acquiring, and analyzing digital evidence without altering the original source. Following RFC 3227 and NIST SP 800-86, responders collect evidence in order of volatility—starting with RAM and active network state before disk and remote logs—use hardware or software write-blockers to prevent accidental writes, and compute cryptographic hashes like SHA-256 to prove bit-for-bit integrity. Every handoff is recorded in a Chain of Custody, and all investigation is done on verified working copies so findings remain accurate for both root-cause remediation and legal proceedings."*

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is Chain of Custody, and why does it matter?</summary>

- **Concise Answer (2–5 sentences):** Chain of Custody is the chronological documentation tracking who collected, accessed, transferred, and stored a piece of evidence from seizure to presentation. It matters because if there is an unexplained gap in custody, opposing counsel or regulators can argue the evidence may have been tampered with or contaminated, rendering it inadmissible or unreliable.
- **Go Deeper:** A proper log includes item ID, description, serial number, cryptographic hash, date/time (in UTC), signatures of releasing and receiving parties, and storage location.
- **Likely Follow-Up:** *Does Chain of Custody apply to cloud snapshots?* Yes—cloud evidence should also log who triggered the snapshot, IAM identity, timestamps, target account, and hash values.
- **Common Trap:** Thinking cryptographic hashes alone replace Chain of Custody; hashes prove integrity of bytes, while Chain of Custody proves provenance and handling.
</details>

<details>
<summary>2. [Basic] Why is RAM collected before disk storage during incident response?</summary>

- **Concise Answer (2–5 sentences):** Per RFC 3227's Order of Volatility, RAM is volatile and loses its contents as soon as power is removed or memory is overwritten. It often contains critical artifacts absent from disk, such as running processes, active network sockets, command histories, decrypted payloads, and disk-encryption keys. Disk storage is non-volatile and persists across power cycles.
- **Go Deeper:** In modern fileless or memory-resident attacks, the only artifact of the intrusion may reside in RAM.
- **Likely Follow-Up:** *What happens if the system has BitLocker or LUKS full-disk encryption enabled?* Capturing RAM while the system is running may allow recovery of the volume encryption key, whereas powering off locks the disk.
- **Common Trap:** Assuming disk imaging always comes first because disks hold more data.
</details>

<details>
<summary>3. [Basic] What does a forensic write-blocker do?</summary>

- **Concise Answer (2–5 sentences):** A write-blocker is a hardware device or software driver placed between an investigator's workstation and a suspect storage medium that permits read operations while blocking all write commands. This prevents the host operating system from mounting the drive read-write and altering timestamps, journal logs, or unallocated blocks.
- **Go Deeper:** Even plugging a USB drive into a standard OS without a write-blocker can trigger automatic indexing, thumbnail caching, or filesystem metadata updates.
- **Likely Follow-Up:** *If you only have a software write-blocker, is it still valid?* Hardware write-blockers are preferred for physical media, but verified software write-blockers or read-only mounts (`ro,noload`) are used when hardware blockers are unavailable.
- **Common Trap:** Confusing a write-blocker with an encryption or hashing tool.
</details>

<details>
<summary>4. [Intermediate] Why is a bit-for-bit forensic image required instead of copying files with `cp` or `tar`?</summary>

- **Concise Answer (2–5 sentences):** Standard file-copy utilities only read allocated files visible to the filesystem, completely skipping unallocated space, deleted file remnants, and file slack space. A bit-for-bit forensic image copies every physical sector of the drive, preserving deleted artifacts, filesystem metadata structures (like the NTFS MFT), and slack space for analysis.
- **Go Deeper:** Standard file copies can also alter source "Accessed" timestamps unless mounted strictly read-only, contaminating metadata.
- **Likely Follow-Up:** *What is slack space?* The unused portion of a filesystem cluster between the logical end of a file and the physical end of the cluster, which may retain fragments of previously deleted files.
- **Common Trap:** Thinking a full backup of `/home` or `C:\Users` is equivalent to a forensic image.
</details>

<details>
<summary>5. [Intermediate] How do SSDs with TRIM complicate traditional disk forensics compared to spinning HDDs?</summary>

- **Concise Answer (2–5 sentences):** On traditional HDDs, deleted files remain on platters until overwritten by new data. On SSDs with TRIM enabled, the OS notifies the SSD controller when blocks are deleted, and background garbage collection proactively erases those NAND pages—often making deleted-file recovery impossible within seconds or minutes.
- **Go Deeper:** Furthermore, SSD wear-leveling remaps logical block addresses (LBAs) to physical pages internally, meaning a standard OS-level read may not see over-provisioned blocks.
- **Likely Follow-Up:** *How does this change responder priorities?* It makes rapid live memory capture, remote log centralization, and immediate snapshots even more critical because deleted disk artifacts vanish quickly.
- **Common Trap:** Assuming deleted files on modern NVMe SSDs can always be carved days later just like on old HDDs.
</details>

<details>
<summary>6. [Intermediate] Why should investigators standardize all forensic timelines to UTC?</summary>

- **Concise Answer (2–5 sentences):** Incidents frequently span systems across multiple geographic regions, cloud availability zones, and local timezones, plus Daylight Saving Time transitions. Converting every artifact timestamp to UTC eliminates timezone offset errors and ensures events from firewalls, endpoints, and cloud logs align accurately in a super-timeline.
- **Go Deeper:** Investigators should also check for clock skew (drift) between devices using NTP logs before correlating sub-second events.
- **Likely Follow-Up:** *What is timestomping, and how do analysts detect it?* Timestomping is altering file timestamps to blend in; analysts detect it by comparing `$STANDARD_INFORMATION` timestamps against `$FILE_NAME` timestamps (which require kernel-level changes to spoof) and external log timelines.
- **Common Trap:** Mixing local browser timestamps with UTC server logs without normalizing offsets.
</details>

<details>
<summary>7. [Advanced] What are the trade-offs of live forensics versus dead-box forensics?</summary>

- **Concise Answer (2–5 sentences):** Dead-box forensics (imaging a powered-off drive via write-blocker) guarantees zero interference from active malware or OS processes, but permanently sacrifices RAM, active network state, and unlocked encryption keys. Live forensics captures volatile memory and decrypted state, but running acquisition tools leaves a minor footprint in RAM and requires trusting the running kernel (which a rootkit could potentially deceive).
- **Go Deeper:** In practice, responders perform targeted live triage first (RAM dump + network/process state) and then proceed to dead-box or snapshot-based disk acquisition.
- **Likely Follow-Up:** *Why might a kernel-mode rootkit affect live forensics?* A compromised kernel can hook system calls to hide processes or files from user-space triage tools, though raw physical memory acquisition can still reveal hidden kernel structures.
- **Common Trap:** Treating live and dead-box forensics as mutually exclusive rather than complementary steps.
</details>

<details>
<summary>8. [Advanced] How does forensic preservation work in ephemeral container or serverless environments?</summary>

- **Concise Answer (2–5 sentences):** Ephemeral containers and serverless functions vanish when terminated, taking local filesystem and memory state with them. Effective cloud forensics relies on pre-configured centralized logging (immutable stdout/stderr, API audit logs, VPC flow logs), pausing or snapshotting container filesystems (`docker commit` / `export` or node-level memory capture) before termination, and isolating the workload via network policies.
- **Go Deeper:** Because containers share the host kernel, capturing memory or eBPF/audit telemetry from the underlying host node is often necessary to inspect container activity.
- **Likely Follow-Up:** *What is the biggest mistake teams make with compromised Kubernetes pods?* Deleting the pod immediately so a Deployment spins up a fresh replica, wiping all in-container artifacts.
- **Common Trap:** Applying traditional physical-disk imaging expectations to stateless, ephemeral workloads.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** You arrive at a compromised workstation that is powered on, locked, and using full-disk encryption. Arrange the following actions in the safest forensic order:
- (A) Unplug the power cable
- (B) Capture a live memory (RAM) image if authorized/unlocked, or assess network isolation
- (C) Disconnect the network cable / isolate via EDR
- (D) Image the disk using a hardware write-blocker

<details>
<summary>Solution</summary>

1. **(C)** Isolate the host from the network first to stop active C2 communication or lateral movement without wiping volatile memory.
2. **(B)** Capture live RAM (and active network/process state) while the machine is still powered on and the encryption key is resident in memory.
3. **(A)** Power down cleanly or pull power (depending on playbook/volatility needs) once volatile data is secured.
4. **(D)** Remove the drive and acquire a bit-for-bit image through a hardware write-blocker, computing SHA-256 hashes before and after.

</details>

**Problem 2:** A filesystem uses `4,096`-byte clusters. A text file of `5,000` bytes is saved to disk. How many clusters does it occupy, and how many bytes of file slack space are created?

<details>
<summary>Solution</summary>

- **Clusters occupied:** $\lceil 5,000 / 4,096 \rceil = 2$ clusters (`8,192` bytes allocated).
- **Slack space:** `8,192 - 5,000 = 3,192` bytes of file slack space.

</details>

---

## 14. Further Reading
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final)
- [IETF RFC 3227: Guidelines for Evidence Collection and Archiving](https://datatracker.ietf.org/doc/html/rfc3227)
- [SANS Digital Forensics and Incident Response (DFIR) Resources](https://www.sans.org/digital-forensics-incident-response/)

---
**Navigation:** [Previous: Incident Response Lifecycle](./00-incident-response-lifecycle.md) | [Module Index](./README.md) | [Next: SOC and SIEM](./02-soc-and-siem.md)
