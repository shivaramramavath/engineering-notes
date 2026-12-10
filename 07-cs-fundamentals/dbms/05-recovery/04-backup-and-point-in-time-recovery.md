# Backup and Point-in-Time Recovery (PITR)

> **Summary:** Backups protect against catastrophic media loss and human error by copying database state to separate storage, while Point-in-Time Recovery (PITR) combines a physical base backup with archived WAL segments to restore a database to any exact timestamp or transaction.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Write-Ahead Logging](./00-write-ahead-logging.md), [Undo, Redo, and Checkpoints](./01-undo-redo-and-checkpoints.md) |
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
- **Database Backup:** An independent copy of database data (and/or schema) stored on separate fault-isolated media (e.g., object storage like S3, tape, or remote NAS) to recover from disk failure, corruption, or accidental deletion.
- **Point-in-Time Recovery (PITR):** A continuous recovery technique that restores a **physical base backup** and replays **archived Write-Ahead Log (WAL) segments** forward up to a chosen target—such as a specific timestamp, LSN, transaction ID, or named restore point—right *before* an accidental `DROP TABLE` or bad migration occurred.

## 2. Why It Exists
- **WAL Alone Cannot Survive Disk Destruction:** Crash recovery (ARIES/WAL) repairs inconsistent state on the *existing* data volume after a power loss; if the storage volume itself is destroyed or corrupted, local WAL is gone too.
- **Replication Alone Cannot Undo Human Error:** If an engineer runs `DELETE FROM users;` without a `WHERE` clause on the primary, replication faithfully propagates that `DELETE` to every replica in milliseconds. Only **PITR** lets you rewind to `14:02:59` before the mistake.
- **Meeting RPO and RTO Targets:** Combining scheduled base backups (bounding restore time / **RTO**) with continuous WAL archiving (minimizing data loss / **RPO**) achieves near-zero data loss without taking hourly full backups.

## 3. Intuition & Analogy
Imagine a security camera system:
- Taking a **daily full backup** is like taking a high-resolution photograph of a room every midnight.
- **Continuous WAL archiving** is like recording a continuous motion video from midnight onward.
- If someone accidentally knocks over a vase at `2:15 PM`, you don't have to settle for the midnight photo (losing 14 hours of work)—you load the midnight photo and fast-forward the video to `2:14:59 PM`, recovering the exact state one second before the accident.

## 4. How It Works
```mermaid
flowchart LR
    BB["Sunday 00:00 Base Backup (LSN 1000)"] --> W1["Archived WAL 1000–2000"]
    W1 --> W2["Archived WAL 2000–3000"]
    W2 -->|"Accidental DROP TABLE at 14:03 (LSN 2850)"| STOP["PITR Target: 14:02:59 / LSN 2849"]
    STOP -.->|"New Timeline ID = 2"| NEW["Restored DB Ready at LSN 2849"]
```

### Backup Types
1. **Physical vs. Logical:**
   - **Physical Backup:** Copies raw data files/blocks (`pg_basebackup`, `xtrabackup`, EBS snapshots). Fast to restore for large DBs, engine/version-specific.
   - **Logical Backup:** Exports SQL statements or CSVs (`pg_dump`, `mysqldump`). Portable across versions/OSes, allows single-table restore, but slow to dump/restore at terabyte scale.
2. **Full vs. Differential vs. Incremental:**
   - **Full:** Copies all data blocks. Fastest restore (1 artifact), slowest/largest backup.
   - **Differential:** Copies all blocks changed since the **last Full** backup. Restore needs `Last Full + Latest Differential`.
   - **Incremental:** Copies only blocks changed since the **last backup of any type** (Full or Incremental). Smallest/fastest backup, slowest restore (`Full + Incr1 + Incr2 + ...`).

### PITR Mechanics (PostgreSQL-style)
1. **Continuous Archiving:** Every completed WAL segment (e.g., 16 MB) is copied to durable off-host storage (`archive_command` / `pgBackRest` / `WAL-G`) before being recycled.
2. **Taking a Hot Base Backup:**
   - Engine calls `pg_backup_start()` (forces a checkpoint, records `START LSN`).
   - Copies all data files while the DB remains online (data files may be "fuzzy" because writes continue).
   - Calls `pg_backup_stop()` (records `STOP LSN`).
   - Any WAL between `START LSN` and `STOP LSN` is mandatory to make the fuzzy base backup consistent.
3. **Performing PITR:**
   - Restore the base backup to a clean data directory.
   - Configure `recovery_target_time` (or `lsn` / `xid`) and `restore_command` to fetch archived WALs.
   - Start the engine: it replays WAL from `START LSN` up to the target, **stops**, and opens on a **new Timeline ID** (so new WAL doesn't collide with the old timeline's future segments).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **RPO (Recovery Point Objective)** | Maximum acceptable amount of data loss measured in time (e.g., RPO = 5 minutes or 0 seconds). |
| **RTO (Recovery Time Objective)** | Maximum acceptable downtime required to restore service after an outage. |
| **Base Backup** | A physical snapshot of the database files that serves as the starting point for WAL replay in PITR. |
| **WAL Archiving** | Continuously copying completed WAL segments to durable external storage before the DB recycles them. |
| **Timeline ID** | Version counter incremented after a PITR restore to distinguish the new branch of database history from the old timeline. |
| **Hot (Online) Backup** | Backup taken while the database remains online and serving read/write traffic. |

## 6. Worked Example / Numerical
**Scenario:** A 2 TB database takes a **Full Backup** on Sunday (`2 TB`), and generates `100 GB/day` of unique changed blocks (and `150 GB/day` of WAL). Compare 1 week (Mon–Sat) storage & restore effort:
1. **Daily Full Backups:**
   - Storage for 7 days = $7 \times 2\text{ TB} = 14\text{ TB}$.
   - Restore on Saturday = read **1 artifact** (`2 TB`).
2. **Sunday Full + Daily Differential (Mon–Sat):**
   - Assuming 100 GB new changes accumulate daily: Mon=`100 GB`, Tue=`200 GB`, ..., Sat=`600 GB`.
   - Total storage = $2\text{ TB} + (100+200+300+400+500+600)\text{ GB} = 4.1\text{ TB}$.
   - Restore on Saturday = Sunday Full (`2 TB`) + Saturday Diff (`600 GB`) = **2 artifacts** (`2.6 TB`).
3. **Sunday Full + Daily Incremental (Mon–Sat):**
   - Each day copies only `100 GB`.
   - Total storage = $2\text{ TB} + 6 \times 100\text{ GB} = 2.6\text{ TB}$.
   - Restore on Saturday = Full + 6 Incrementals = **7 artifacts** (`2.6 TB` total).
4. **PITR to Wednesday 14:00 (from Sunday Full + Continuous WAL):**
   - Replay Sunday → Wednesday 14:00 WAL: $3.58\text{ days} \times 150\text{ GB/day} \approx 537\text{ GB}$ of WAL replayed on top of the `2 TB` base backup.

## 7. Advantages, Disadvantages & Trade-Offs
- **Physical + PITR:**
  - *Pro:* Very low RPO (seconds), fast restore for multi-TB databases, zero downtime during hot backup.
  - *Con:* Cannot easily restore a single deleted table without restoring the whole cluster to a staging instance first; tied to major DB version and OS architecture.
- **Logical Backups (`pg_dump` / `mysqldump`):**
  - *Pro:* Portable across major versions/clouds; easy to restore one table or schema.
  - *Con:* Slow on large databases (must parse/execute `INSERT`/`COPY` and rebuild all indexes); only captures a single point-in-time snapshot (no PITR between dumps).

## 8. Comparison Table
| Backup Strategy | Backup Speed | Storage Used | Restore Speed (RTO) | Data Loss (RPO) | Granular Table Restore? |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Logical (`pg_dump`)** | Slow | Medium (compressed SQL) | Very Slow (rebuilds indexes) | High (since last dump) | Yes |
| **Physical Full** | Medium | High | Fast | High (unless + WAL) | No (whole cluster) |
| **Physical Incremental** | Fast | Low | Moderate (chain of diffs) | High (unless + WAL) | No |
| **Base Backup + WAL (PITR)** | Fast (ongoing) | Medium | Fast–Moderate | **Very Low (seconds)** | No (restore to clone, then extract) |

## 9. Real-World Usage
- **PostgreSQL:** `pg_basebackup` + `archive_command` or dedicated tools like **pgBackRest** and **WAL-G** (supporting S3, incremental backups, parallel WAL push/fetch, and PITR).
- **MySQL:** **Percona XtraBackup** (hot physical backup) + **Binary Logs (`binlog`)** for PITR (`mysqlbinlog` replaying events up to a GTID or timestamp).
- **Cloud Managed DBs (AWS RDS, Cloud SQL):** Automated daily EBS/volume snapshots + continuous WAL/binlog shipping to S3/GCS, exposing a 1-click "Restore to Point in Time" UI (typically 5-minute RPO).

## 10. Common Misconceptions
- *"Replication is a backup."* — **False!** Replication protects against **hardware failure** (High Availability), not **logical corruption or human error** (`DROP TABLE` replicates immediately).
- *"If my backup script succeeds, my backups work."* — **False.** An untested backup is not a backup. Corrupt WAL archives, missing `archive_command` segments, or expired encryption keys are routinely discovered only during an outage unless automated restore drills run regularly.
- *"Logical dumps give consistent snapshots without locking, even across tables, if you just run `SELECT *`."* — Only if wrapped in a `REPEATABLE READ` / `SERIALIZABLE` snapshot transaction (`pg_dump` does this automatically; `mysqldump --single-transaction` does this for InnoDB).

## 11. Quick Revision
- **RPO** = max acceptable data loss (time); **RTO** = max acceptable recovery downtime.
- **Replication ≠ Backup:** Replication mirrors `DROP TABLE` instantly; backups + PITR let you rewind before it.
- **Physical backups** copy raw blocks (fast restore, whole-cluster); **Logical backups** export SQL (portable, slow at scale).
- **PITR = Base Backup + Archived WALs** replayed up to a target timestamp/LSN, branching onto a new **Timeline ID**.
- **Rule of thumb:** Always automate **restore verification tests**—not just backup creation.
- **1-Minute Spoken Interview Answer:** "Backups protect against media failure and human error—unlike replication, which immediately propagates accidental deletes. For production databases, we combine periodic physical base backups with continuous WAL archiving to enable Point-in-Time Recovery (PITR). If someone drops a table at 2:03 PM, we restore the latest base backup and replay archived WAL segments up to 2:02:59 PM, starting on a new timeline. This keeps our RPO down to seconds while bounding RTO via regular base backups."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why isn't a read replica or synchronous standby a substitute for backups?</summary>

- **Concise Answer (2–5 sentences):** A replica provides High Availability against hardware or node failure, not protection against human error, application bugs, or ransomware. Any destructive query like `DROP TABLE` or `DELETE` without a `WHERE` clause is immediately replicated to all standbys. Backups (especially with PITR) are isolated in time and storage so you can recover prior state.
- **Go Deeper:** Even delayed replicas (e.g., 1-hour lag) only give a tiny fixed window and don't protect against silent corruption discovered days later.
- **Likely Follow-Up:** How do you protect backups themselves from ransomware or accidental deletion? *Answer:* Immutable/WORM object storage (e.g., S3 Object Lock) in a separate account with restricted credentials.
- **Common Trap:** Saying "we have Multi-AZ replication, so we don't need backups."
</details>

<details>
<summary>2. [Basic] What is the difference between RPO and RTO?</summary>

- **Concise Answer (2–5 sentences):** **RPO (Recovery Point Objective)** is the maximum amount of data loss a business can tolerate, measured backward in time from the failure (e.g., "at most 5 minutes of data"). **RTO (Recovery Time Objective)** is the maximum acceptable downtime to restore the system and resume operations (e.g., "back online within 30 minutes").
- **Go Deeper:** Continuous WAL archiving lowers RPO (to seconds), while frequent base backups and fast storage/parallel restore tools lower RTO.
- **Likely Follow-Up:** If you take a nightly backup at 00:00 with no WAL archiving, what is your worst-case RPO? *Answer:* 24 hours.
- **Common Trap:** Swapping RPO (data loss) and RTO (downtime).
</details>

<details>
<summary>3. [Intermediate] Compare `pg_dump` (logical) vs. `pg_basebackup` (physical) backups.</summary>

- **Concise Answer (2–5 sentences):** `pg_dump` exports SQL/COPY statements at a consistent MVCC snapshot; it is portable across PostgreSQL major versions and lets you restore a single table, but restoring large databases is slow because all indexes must be rebuilt. `pg_basebackup` copies raw physical data blocks; it is much faster to restore at scale and supports PITR with WAL, but restores the entire cluster and requires the same major version and architecture.
- **Go Deeper:** Many teams run **both**: physical + PITR for disaster recovery, and periodic logical dumps for single-table recovery or cross-version migration.
- **Likely Follow-Up:** Does `pg_dump` block writes? *Answer:* No—it runs in a `REPEATABLE READ` transaction, though it holds an `ACCESS SHARE` lock that blocks `ALTER TABLE` / `DROP TABLE` DDL.
- **Common Trap:** Trying to use `pg_dump` together with WAL archiving for PITR—WAL replay only works on physical base backups.
</details>

<details>
<summary>4. [Intermediate] Compare Full, Differential, and Incremental backups.</summary>

- **Concise Answer (2–5 sentences):** A **Full** backup copies all data. A **Differential** backup copies everything changed since the last *Full* backup, so restoring requires only the Full + latest Differential. An **Incremental** backup copies only what changed since the last *any* backup (Full or Incremental), minimizing backup size/time but requiring the entire chain (`Full + Inc1 + Inc2 + ...`) to restore.
- **Go Deeper:** If one intermediate incremental backup is corrupted, all subsequent incrementals in that chain become unusable.
- **Likely Follow-Up:** Which strategy minimizes RTO? *Answer:* Full (1 step), followed by Differential (2 steps), then Incremental (N steps).
- **Common Trap:** Confusing Differential (since last Full) with Incremental (since last any backup).
</details>

<details>
<summary>5. [Intermediate] How can a hot physical backup copy data files while writes are happening without producing a corrupted backup?</summary>

- **Concise Answer (2–5 sentences):** The backup copies files that are internally inconsistent ("fuzzy") because pages change mid-copy. However, the engine records the `START LSN` (after a checkpoint) and `STOP LSN`, and requires replaying all WAL records generated between `START LSN` and `STOP LSN` (with Full-Page Writes or Doublewrite enabled) to bring every page to a consistent state before opening the database.
- **Go Deeper:** This is why `full_page_writes` *must* be enabled during a PostgreSQL online backup—if a page tears while `tar`/`cp` reads it during live writes, the full-page image in the WAL repairs it!
- **Likely Follow-Up:** What happens if a single WAL segment between `START LSN` and `STOP LSN` is missing? *Answer:* The base backup is unusable and cannot reach a consistent state.
- **Common Trap:** Thinking `pg_basebackup` freezes the database while copying files.
</details>

<details>
<summary>6. [Intermediate] What is a Timeline ID in PostgreSQL PITR, and why does it exist?</summary>

- **Concise Answer (2–5 sentences):** When you perform PITR to an earlier point in time, the restored database diverges from the original history. PostgreSQL increments the **Timeline ID** (e.g., from `1` to `2`) and prefixes new WAL segment filenames with the new timeline (`00000002...`), preventing new WAL files from overwriting or colliding with archived WAL files from the original timeline (`00000001...`).
- **Go Deeper:** Timeline history files (`00000002.history`) record the exact LSN where the branch occurred, allowing you to even restore to *another* point on Timeline 1 or Timeline 2 later.
- **Likely Follow-Up:** Does MySQL use Timeline IDs? *Answer:* MySQL uses binlog file sequences / GTID sets rather than PostgreSQL-style timeline IDs, though the concept of branching history after a PITR restore is the same.
- **Common Trap:** Forgetting that after PITR, you should take a fresh base backup on the new timeline for clean future recovery.
</details>

<details>
<summary>7. [Advanced] You have a 5 TB database and someone accidentally dropped a single 50 MB lookup table 10 minutes ago. What is the fastest safe way to recover it?</summary>

- **Concise Answer (2–5 sentences):** Do **not** overwrite the live 5 TB production database with a full PITR (that would lose 10 minutes of all other tables' writes and cause huge downtime). Instead, perform PITR to `11 minutes ago` on a **separate temporary/staging instance**, `pg_dump` (or export) only that 50 MB lookup table, and import it back into production.
- **Go Deeper:** In cloud environments with copy-on-write storage (like AWS Aurora or ZFS snapshots), spinning up the temporary PITR clone can take minutes rather than hours.
- **Likely Follow-Up:** What if the table has foreign-key references from live rows inserted in the last 10 minutes? *Answer:* Restore into a staging table first, reconcile any missing/new keys, and swap/insert carefully inside a transaction.
- **Common Trap:** Rolling back the entire production database for a single-table mistake.
</details>

<details>
<summary>8. [Advanced] How does MySQL PITR with `binlog` differ from PostgreSQL PITR with `pg_wal`?</summary>

- **Concise Answer (2–5 sentences):** PostgreSQL's `pg_wal` is a single physical/physiological WAL used for both crash recovery and PITR. MySQL InnoDB has an internal physical redo log (`#ib_redo`) for crash recovery, plus a separate **Binary Log (`binlog`)** recording logical/row-level committed transactions; MySQL PITR restores a physical backup (e.g., XtraBackup) and replays `binlog` events up to a timestamp or GTID.
- **Go Deeper:** Because `binlog` is logical/row-based, you can even inspect or selectively filter out a bad `DROP TABLE` statement when replaying `binlog` (though skipping events risks breaking downstream consistency if not careful).
- **Likely Follow-Up:** What is `sync_binlog = 1` + `innodb_flush_log_at_trx_commit = 1`? *Answer:* The "double 1" durability setting ensuring InnoDB redo log and MySQL binlog stay crash-consistent via internal two-phase commit.
- **Common Trap:** Assuming InnoDB's redo log (`#ib_redo`) can be archived and replayed for PITR like PostgreSQL's `pg_wal`—MySQL PITR uses the **binlog**, not `#ib_redo`.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A team takes a Full Backup every Sunday at 00:00 and archives WAL segments every 60 seconds (or when a 16 MB segment fills). On Thursday at 15:00, the primary disk array dies completely. What is the worst-case **RPO**?
   - **Solution:** Up to **60 seconds** (or whatever unarchived portion of the current active WAL segment was not yet shipped to external storage before the disk died—unless synchronous WAL streaming to a remote replica/archive was used, which yields RPO ≈ 0).
2. **Problem:** A `2 TB` database restores at `500 MB/s` from object storage, and WAL replay runs at `200 MB/s`. If the last base backup is 3 days old and `300 GB` of WAL accumulated since then, estimate the minimum **RTO** (ignoring startup/DNS switchover).
   - **Solution:** Base backup download = $2,048,000\text{ MB} / 500\text{ MB/s} = 4,096\text{ s} \approx 68.3\text{ min}$. WAL replay = $307,200\text{ MB} / 200\text{ MB/s} = 1,536\text{ s} \approx 25.6\text{ min}$. Total $\approx 94\text{ min}$.

## 14. Further Reading
- [PostgreSQL Documentation: Continuous Archiving and Point-in-Time Recovery (PITR)](https://www.postgresql.org/docs/current/continuous-archiving.html)
- [MySQL 8.4 Reference Manual: Point-in-Time (Incremental) Recovery](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery.html)
- [pgBackRest User Guide](https://pgbackrest.org/user-guide.html)

---
**Navigation:** [Previous: Shadow Paging](./03-shadow-paging.md) | [Module Index](./README.md) | Next: —
