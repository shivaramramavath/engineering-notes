# Files and Directories

> **Summary:** A **file** is a named, persistent logical unit of stored data, and a **directory** is a special file that maps human-readable names to underlying file metadata structures (such as inodes).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Operating Systems Overview](../00-foundations/README.md) |
| **Interview Importance** | Editorial judgement: Core |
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
In an operating system, a **file** is an abstract logical container for a sequence of bytes (or records) stored on non-volatile media, identified by metadata such as size, ownership, permissions, timestamps, and block pointers. A **directory** (or folder) is a hierarchical namespace entry—implemented on disk as a specialized file—that maps file names to internal file identifiers (e.g., inode numbers in POSIX systems). Together, files, directories, and the Virtual File System (VFS) provide a uniform, device-independent interface (`open`, `read`, `write`, `close`, `stat`) over heterogeneous storage hardware.

## 2. Why It Exists
Raw disks and SSDs expose only flat arrays of fixed-size logical blocks (e.g., 512 B or 4 KiB sectors). Without a file and directory abstraction:
- Applications would have to track exact Logical Block Addresses (LBAs) and handle collisions manually.
- Multiple users and processes could not safely share storage with isolation and permissions.
- Renaming, growing, or deleting data would require manual bookkeeping of fragmented blocks.

The file system translates human-meaningful paths (`/var/log/app.log`) into physical block locations while enforcing access control and persistence guarantees.

## 3. Intuition & Analogy
Think of a **public library**:
- The **books** on the shelves are **file data blocks**—raw content stored wherever shelf space is available.
- The **library catalog** (index cards or computer database) is the **inode / metadata table**—it records each book's call number, author, page count, and exact shelf location.
- The **subject index / aisle signs** are **directories**—they map human-friendly titles to catalog IDs. Multiple index entries can point to the same catalog ID (**hard links**), or an entry can hold a note saying "see book at path X" (**symbolic link**).

## 4. How It Works
Opening `/home/user/notes.txt` involves path traversal through the VFS and directory entries, followed by updating per-process and system-wide kernel tables:

```mermaid
flowchart LR
    P["Process calls open('/home/user/notes.txt')"] --> VFS["VFS Path Lookup"]
    VFS --> Root["Root Dir '/' (inode 2)"]
    Root --> Home["Dir 'home' (inode 12)"]
    Home --> User["Dir 'user' (inode 48)"]
    User --> File["Entry 'notes.txt' -> inode 105"]
    File --> OpenTab["System-Wide Open File Table (offset, flags)"]
    OpenTab --> FDT["Per-Process FD Table (fd = 3)"]
```

### Key Kernel Data Structures for Open Files
1. **Per-Process File Descriptor (FD) Table:** Maps small integers (`0` stdin, `1` stdout, `2` stderr, `3+` opened files) to entries in the system-wide open file table.
2. **System-Wide Open File Table:** Tracks the current **file offset** (cursor), access mode (`O_RDONLY`, `O_WRONLY`), reference count, and pointer to the in-memory inode.
3. **In-Memory Inode / Vnode Table:** Caches file metadata (permissions, size, disk block pointers) and dirty flags.

### Directory Structures
- **Single-Level:** All files in one global directory (name collisions, no grouping).
- **Two-Level:** One directory per user (solves collisions, lacks user sub-grouping).
- **Tree-Structured:** Arbitrary hierarchy of subdirectories; standard in modern OSes.
- **Acyclic-Graph:** Allows shared files/subdirectories via **hard links** (multiple directory entries pointing to the same inode) and **symbolic (soft) links** (a special file containing a target path string). Cycle detection is required during traversal/deletion.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **File Descriptor (FD)** | A per-process non-negative integer handle referencing an entry in the system-wide open file table. |
| **Directory Entry (`dentry`)** | A mapping between a file name component and its underlying inode (or child directory). |
| **Hard Link** | A directory entry pointing directly to an existing inode; increments the inode's link count (`nlink`). |
| **Symbolic (Soft) Link** | A special file whose data payload is a pathname string pointing to another file or directory. |
| **VFS (Virtual File System)** | Kernel abstraction layer providing unified file operations (`open`, `read`, `write`) across diverse file systems (ext4, XFS, NFS). |
| **Mount Point** | An existing directory where another file system's root is attached into the unified directory tree. |
| **File Offset** | The byte position within an open file where the next `read` or `write` occurs. |

## 6. Worked Example / Numerical
Consider a process opening `notes.txt` (inode `105`, size `12,000` bytes) and calling `fork()`:
1. Before `fork()`, parent opens `notes.txt` -> gets `fd = 3` pointing to Open File Table entry `OFT#7` (offset = `0`, refcount = `1`).
2. Parent reads `1,000` bytes -> `OFT#7` offset becomes `1,000`.
3. Parent calls `fork()`:
   - Child inherits a copy of the parent's FD table, so child's `fd = 3` points to the **same** `OFT#7` (`refcount = 2`).
   - If child reads `500` bytes, `OFT#7` offset advances to `1,500` for **both** parent and child.
4. If instead the child calls `open("notes.txt")` independently:
   - Kernel allocates a **new** entry `OFT#8` (`offset = 0`, `refcount = 1`) pointing to the same in-memory inode `105`.
   - Parent and child now have independent file offsets (`1,000` vs `0`).

**Hard Link vs. Symlink Link-Count Trace:**
- Create `a.txt`: `inode 105`, `nlink = 1`.
- `ln a.txt b.txt` (hard link): `b.txt -> inode 105`, `nlink = 2`.
- `ln -s a.txt c.txt` (symlink): `c.txt -> inode 209` (type `symlink`, content `"a.txt"`), `inode 105` `nlink` stays `2`.
- `rm a.txt`: `inode 105` `nlink` drops to `1`. `b.txt` still works; `c.txt` becomes a **dangling symlink**.

## 7. Advantages, Disadvantages & Trade-Offs
- **Hierarchical Tree + Links:** Intuitive organization and sharing, but path resolution requires traversing multiple directories (mitigated by the kernel `dentry` cache).
- **Hard Links:** Zero extra indirection and data survives original name deletion, but cannot span across different mounted file systems (inode numbers are per-filesystem) and are disallowed for directories in POSIX to prevent cycles.
- **Symbolic Links:** Can cross file systems and point to directories, but incur extra path lookup overhead and can break (dangling links) if the target is moved or deleted.

## 8. Comparison Table
| Feature | Hard Link | Symbolic (Soft) Link |
| :--- | :--- | :--- |
| **Underlying Target** | Points directly to the target **inode number** | Stores the target **pathname string** |
| **Cross-Filesystem** | No (inode numbers are unique only per filesystem) | Yes (resolved via VFS path lookup) |
| **Directory Linking** | Disallowed in standard POSIX (avoids cycles) | Allowed |
| **If Original Deleted** | Data remains accessible via remaining hard links (`nlink > 0`) | Link becomes dangling (broken) |
| **Inode Allocation** | Shares the same inode as target | Allocates its own separate inode |

## 9. Real-World Usage
- **Linux VFS & `/proc/<pid>/fd`:** You can inspect any process's open file descriptors in `/proc/<pid>/fd`, which appear as symlinks to the underlying open files.
- **Shared Libraries (`.so` versioning):** Linux `/usr/lib/` uses symlinks like `libssl.so -> libssl.so.3` so applications link against a stable name while upgrades swap the target.
- **Atomic File Replacement:** Programs write a new config to `config.tmp` and call `rename("config.tmp", "config")`, which atomically updates the directory entry without readers ever seeing a half-written file.

## 10. Common Misconceptions
- **"Deleting a file (`unlink`) immediately erases its data blocks."** -> False. `unlink()` removes the directory entry and decrements `nlink`. The inode and data blocks are freed only when `nlink == 0` **and** no process holds an open file descriptor to that inode.
- **"A file's name is stored inside its inode."** -> False in POSIX/ext4. File names live in **directory entries**; inodes store metadata and block pointers. That is why one inode can have multiple names (hard links).
- **"Closing a file descriptor in a child process closes it in the parent."** -> False. `close(fd)` removes the per-process FD entry and decrements the Open File Table reference count; the parent's FD remains valid.

## 11. Quick Revision
- A **file** is a named byte stream with metadata (inode); a **directory** maps names to inode numbers.
- **VFS** decouples system calls (`open`, `read`, `write`) from specific on-disk file system implementations.
- Open files use three tables: **Per-Process FD Table** -> **System-Wide Open File Table** (offset, flags) -> **In-Memory Inode**.
- **Hard links** share an inode (`nlink++`), cannot cross mount points, and survive original-name deletion.
- **Symlinks** have their own inode storing a path string, can cross file systems, and break if the target is deleted.
- Disk space for an unlinked file is reclaimed only when `nlink == 0` and open FD reference count `== 0`.
- **1-Minute Spoken Interview Answer:** "A file is a logical unit of persistent storage identified by metadata like an inode, while a directory is a special file mapping human-readable names to inode numbers. When a process opens a file, the kernel traverses directories through the VFS, creates or reuses an entry in the system-wide open file table to track the current offset and access flags, and returns a per-process file descriptor integer. Hard links point directly to the same inode and increment its link count, whereas symbolic links are separate files storing a target path string, allowing cross-filesystem links at the cost of dangling if the target is deleted."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a file's metadata (inode) and a directory entry?</summary>

- **Concise Answer (2–5 sentences):** A directory entry (`dentry`) simply maps a human-readable file name to an inode number. The inode stores all other file metadata—size, permissions, owner, timestamps, link count, and pointers to data blocks—without storing the file name itself. Separating names from inodes allows multiple names (hard links) to reference the same file.
- **Go Deeper:** Because file names are stored in the parent directory's data, renaming a file within the same filesystem only modifies directory entries and does not touch the inode's data block pointers.
- **Likely Follow-Up:** Where are permissions checked when opening `/a/b/c.txt`? (Execute `x` permission is checked on directories `/`, `a`, `b` to traverse them, and `r`/`w` is checked on `c.txt`'s inode.)
- **Common Trap:** Claiming the file name is a field inside the inode.
</details>

<details>
<summary>2. [Basic] Distinguish between a hard link and a symbolic link.</summary>

- **Concise Answer (2–5 sentences):** A hard link is a directory entry that points directly to an existing inode number, sharing the exact same underlying file and incrementing its link count. A symbolic link is a separate file with its own inode whose content is a text path to the target. Hard links cannot span filesystems or link directories in POSIX, whereas symlinks can do both.
- **Go Deeper:** If you delete the original name of a hard-linked file, the data persists as long as at least one hard link remains. Deleting the target of a symlink leaves a broken (dangling) symlink.
- **Likely Follow-Up:** How can you tell two files are hard links of each other? (`ls -li` shows identical inode numbers.)
- **Common Trap:** Saying hard links copy the file's data blocks.
</details>

<details>
<summary>3. [Basic] What are the standard file access operations provided by an OS?</summary>

- **Concise Answer (2–5 sentences):** The core POSIX file operations are `open` (resolve path, check permissions, allocate FD), `read` and `write` (sequentially transfer bytes at the current offset), `lseek` (reposition the offset), `close` (release FD), and `unlink` (remove directory entry). Directories add `opendir`, `readdir`, `mkdir`, and `rmdir`.
- **Go Deeper:** `stat`/`fstat` retrieves inode metadata without reading file data, while `fsync` forces dirty data and metadata from kernel buffers to persistent storage.
- **Likely Follow-Up:** Why do we need `open()` before `read()`? (To amortize expensive path-traversal and permission checks once rather than on every `read()`.)
- **Common Trap:** Confusing `unlink()` (removing a name) with `close()` (releasing an open descriptor).
</details>

<details>
<summary>4. [Intermediate] Why does a deleted file sometimes continue consuming disk space?</summary>

- **Concise Answer (2–5 sentences):** Deleting a file via `rm` calls `unlink()`, which removes its directory entry and decrements the inode's `nlink` count. However, the kernel only frees the inode and data blocks when both `nlink == 0` and the in-memory open file reference count drops to zero. If a running process (like a web server holding a log file open) still has an open FD to it, the space remains allocated until that process closes the FD or exits.
- **Go Deeper:** This is a classic production issue when rotating logs without signaling the daemon (`SIGHUP` or `copytruncate`), causing `df` to show 100% disk full while `du` shows free space.
- **Likely Follow-Up:** How do you find such unlinked-but-open files on Linux? (`lsof +L1` lists open files with link count `< 1`.)
- **Common Trap:** Assuming `rm` immediately zeroes or frees disk blocks regardless of open handles.
</details>

<details>
<summary>5. [Intermediate] Explain the three-table architecture for open files and what happens across `fork()` vs. independent `open()`.</summary>

- **Concise Answer (2–5 sentences):** The kernel maintains a per-process File Descriptor (FD) table, a system-wide Open File Table (storing file offset, access mode, and refcount), and an in-memory Inode Table. After `fork()`, the child gets a copy of the parent's FD table pointing to the *same* Open File Table entry, so they share the file offset. Two independent `open()` calls by separate processes create *separate* Open File Table entries pointing to the same inode, giving each process an independent offset.
- **Go Deeper:** Sharing the Open File Table entry across `fork()` is why a parent and child writing to stdout don't overwrite each other's output at offset 0—the shared offset advances together.
- **Likely Follow-Up:** What does `dup2(oldfd, newfd)` do? (Makes `newfd` point to the same Open File Table entry as `oldfd`, used for shell I/O redirection.)
- **Common Trap:** Saying `fork()` gives the child a separate file offset.
</details>

<details>
<summary>6. [Intermediate] What is the Virtual File System (VFS) and why is it needed?</summary>

- **Concise Answer (2–5 sentences):** The VFS is an abstraction layer in the OS kernel that defines a common interface (`struct file_operations`, `inode_operations`) for all file systems. It allows user programs to use the exact same `open`/`read`/`write` system calls whether the underlying storage is ext4, XFS, FAT32, NFS over a network, or pseudo-filesystems like `/proc`.
- **Go Deeper:** VFS also implements common caching layers—the `dentry` cache (path lookups), inode cache, and page cache—so individual file system drivers don't have to reimplement them.
- **Likely Follow-Up:** What happens when you `mount` a USB drive at `/mnt/usb`? (VFS attaches the USB filesystem's root dentry to `/mnt/usb`, redirecting lookups under that path to the USB driver.)
- **Common Trap:** Thinking VFS is a separate on-disk format rather than an in-kernel software interface.
</details>

<details>
<summary>7. [Intermediate] Why are hard links to directories generally forbidden in POSIX?</summary>

- **Concise Answer (2–5 sentences):** Allowing arbitrary hard links to directories can create cycles in the directory graph (e.g., `/a/b` linking back to `/a`). Cycles break recursive tree-traversal tools (`find`, `tar`, `du`), complicate garbage collection of unreferenced subtrees, and make `..` (parent directory) ambiguous.
- **Go Deeper:** Only the kernel itself creates two special directory hard links per directory: `.` (pointing to itself) and `..` (pointing to its parent).
- **Likely Follow-Up:** How do symbolic links avoid this problem if they can link to directories? (Tools like `find` and `stat` treat symlinks as leaf files unless explicitly told to follow them with `-L`, and the kernel caps symlink dereference depth with `ELOOP`.)
- **Common Trap:** Saying directory hard links are forbidden because directories don't have inodes (they do!).
</details>

<details>
<summary>8. [Advanced] Why does `rename()` provide atomic file updates, and when can it fail to be atomic or O(1)?</summary>

- **Concise Answer (2–5 sentences):** Within the same filesystem, `rename(oldpath, newpath)` atomically updates directory entries to point `newpath` to `oldpath`'s inode and removes `oldpath`, without copying data blocks. However, if `oldpath` and `newpath` reside on *different* mounted filesystems, `rename()` fails with `EXDEV`, forcing user-space tools (like `mv`) to fall back to copying bytes and unlinking—which is neither atomic nor $O(1)$.
- **Go Deeper:** Even within the same filesystem, `rename()` only guarantees metadata atomicity if the new file's data was already flushed with `fsync()` beforehand; otherwise, a crash could leave `newpath` pointing to zeroed or stale data blocks.
- **Likely Follow-Up:** Why do editors write `file.tmp`, `fsync`, and then `rename`? (To prevent partial writes or empty files on crash.)
- **Common Trap:** Assuming `mv` is always an atomic metadata-only operation across mount points.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A process opens `data.bin` (`fd = 3`), reads 256 bytes, calls `dup2(3, 4)`, and then reads 128 bytes from `fd = 4`. What is the file offset after these operations, and how many Open File Table entries were created?
- **Solution:** Only **1** Open File Table entry is created (`open()`). `dup2(3, 4)` makes `fd = 4` reference the exact same Open File Table entry as `fd = 3`. Reading 256 bytes advances the shared offset to `256`; reading 128 bytes via `fd = 4` advances it to `256 + 128 = 384`.

**Problem 2:** You run `touch f1 && ln f1 f2 && ln -s f1 f3 && rm f1`. Which files (`f2`, `f3`) can still be read, and what is the link count of `f2`'s inode?
- **Solution:** `f2` can still be read because it is a hard link sharing `f1`'s inode; after `rm f1`, its inode link count drops from `2` to `1`. `f3` cannot be read (open fails with `ENOENT`) because it is a symbolic link storing the path `"f1"`, which no longer exists.

## 14. Further Reading
- [OSTEP Chapter 39: Interlude: Files and Directories](https://pages.cs.wisc.edu/~remzi/OSTEP/file-intro.pdf)
- [Linux `open(2)` Man Page](https://man7.org/linux/man-pages/man2/open.2.html)
- [Linux Kernel VFS Documentation](https://docs.kernel.org/filesystems/vfs.html)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Allocation Methods](./01-allocation-methods.md)
