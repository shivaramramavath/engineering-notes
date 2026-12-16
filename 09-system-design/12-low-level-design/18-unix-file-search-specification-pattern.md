# Unix File Search — Specification Pattern (Low-Level Design)

> Object-oriented design of a composable, extensible file-system search engine (like Unix `find`) using the Specification, Composite, and Iterator patterns with symlink cycle detection and bounded resource usage.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces & core algorithms) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements (Functional & Non-Functional)](#1-requirements-functional--non-functional)
2. [Class Diagram (Mermaid)](#2-class-diagram-mermaid)
3. [Interfaces & Relationships (Java Sketches)](#3-interfaces--relationships-java-sketches)
4. [Design Patterns Used & Why](#4-design-patterns-used--why)
5. [Key Flows (Sequence Diagram)](#5-key-flows-sequence-diagram)
6. [Core Algorithms (Pseudocode / Java)](#6-core-algorithms-pseudocode--java)
7. [Extension Points](#7-extension-points)
8. [Concurrency & Thread-Safety Considerations](#8-concurrency--thread-safety-considerations)
9. [Test Cases](#9-test-cases)
10. [Interview Follow-Ups](#10-interview-follow-ups)

---

## 1. Requirements (Functional & Non-Functional)

### Functional Requirements
1. **Rich File Predicates:** Filter files/directories by `name` (exact, glob, regex), `extension`, `size` (`>`, `<`, `between`), `modifiedTime`, `owner`, and `isDirectory`.
2. **Boolean Composition:** Combine arbitrary predicates using `AND`, `OR`, and `NOT` (e.g., `(ext == ".log" AND size > 10MB) OR (name ~= "core.*" AND NOT modifiedWithin(7d))`).
3. **Traversal Controls:** Support `maxDepth`, `followSymlinks` (with cycle detection), and `prune` (skip entire subtrees like `.git` or `node_modules` early).
4. **Streaming Results:** Yield matching `FileEntry` objects lazily (via `Iterator` / `Stream`) instead of materializing millions of paths in RAM.

### Non-Functional Requirements
- **Open/Closed Extensibility:** Adding a new filter (e.g., `ContentHashFilter` or `PermissionFilter`) must require zero changes to `FileSearcher` or existing filters.
- **10x / 100x Load & Spike Behavior:**
  - Under a **10x directory-tree scale** (10M files in a monorepo), **lazy DFS/BFS iteration + early subtree pruning (`pruneSpec`)** keeps memory `O(depth)` (or `O(frontier)`) instead of `O(N)`.
  - Under a **100x concurrent search burst** (e.g., CI/CD runners or IDE agents firing hundreds of simultaneous searches), **bounded thread pools + per-request `maxResults` / `timeout` + OS page-cache-friendly sequential directory reads** prevent file-descriptor exhaustion and I/O thrashing.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class FileSearcher {
        -FileSystemAdapter fs
        +search(root, filter, options) Iterator~FileEntry~
    }
    class Specification~T~ {
        <<interface>>
        +isSatisfiedBy(T item) boolean
        +and(Specification~T~ other) Specification~T~
        +or(Specification~T~ other) Specification~T~
        +not() Specification~T~
    }
    class AndSpecification~T~ {
        -List~Specification~T~~ specs
        +isSatisfiedBy(T item) boolean
    }
    class OrSpecification~T~ {
        -List~Specification~T~~ specs
        +isSatisfiedBy(T item) boolean
    }
    class NotSpecification~T~ {
        -Specification~T~ inner
        +isSatisfiedBy(T item) boolean
    }
    class ExtensionSpec {
        -String ext
        +isSatisfiedBy(FileEntry) boolean
    }
    class MinSizeSpec {
        -long minBytes
        +isSatisfiedBy(FileEntry) boolean
    }
    class SearchOptions {
        +int maxDepth
        +boolean followSymlinks
        +Specification~FileEntry~ pruneSpec
    }

    FileSearcher --> Specification
    FileSearcher --> SearchOptions
    Specification <|.. AndSpecification
    Specification <|.. OrSpecification
    Specification <|.. NotSpecification
    Specification <|.. ExtensionSpec
    Specification <|.. MinSizeSpec
```

**Legend:** `Specification<T>` uses the Composite pattern (`And`, `Or`, `Not`) to build arbitrary boolean expression trees evaluated against `FileEntry`.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public record FileEntry(
    Path path,
    String name,
    long sizeBytes,
    boolean isDirectory,
    boolean isSymlink,
    Instant modifiedAt,
    Object fileKey // OS inode / unique file identifier for symlink cycle detection
) {}

@FunctionalInterface
public interface Specification<T> {
    boolean isSatisfiedBy(T item);

    default Specification<T> and(Specification<T> other) {
        return item -> this.isSatisfiedBy(item) && other.isSatisfiedBy(item);
    }
    default Specification<T> or(Specification<T> other) {
        return item -> this.isSatisfiedBy(item) || other.isSatisfiedBy(item);
    }
    default Specification<T> not() {
        return item -> !this.isSatisfiedBy(item);
    }
}

public record SearchOptions(
    int maxDepth,
    boolean followSymlinks,
    Specification<FileEntry> pruneDirectorySpec,
    int maxResults
) {}

public interface FileSearcher {
    Stream<FileEntry> search(Path root, Specification<FileEntry> filter, SearchOptions options);
}
```

---

## 4. Design Patterns Used & Why

See [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md).

| Pattern | Where Applied | Why |
| :--- | :--- | :--- |
| **Specification** | `Specification<FileEntry>` (`ExtensionSpec`, `MinSizeSpec`, `RegexNameSpec`) | Encapsulates each matching rule as a reusable, testable unit (Single Responsibility + Open/Closed). |
| **Composite** | `AndSpecification`, `OrSpecification`, `NotSpecification` | Combines leaf specs into arbitrarily nested boolean trees with short-circuit evaluation. |
| **Iterator / Lazy Stream** | `FileSearcher.search(...)` | Streams matches on demand without buffering millions of `FileEntry` objects in memory. |
| **Adapter** | `FileSystemAdapter` | Abstracts `java.nio.file.Files` vs. an in-memory mock filesystem for deterministic unit tests. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    participant C as Caller
    participant FS as FileSearcher
    participant OS as FileSystemAdapter
    participant Spec as CompositeSpec

    C->>FS: search(root, spec, options)
    FS-->>C: lazy Stream~FileEntry~
    loop while stack not empty & results < maxResults
        FS->>OS: listDirectory(dir)
        OS-->>FS: entries
        FS->>FS: check depth & inode cycle set
        alt pruneDirectorySpec matches
            FS->>FS: skip subtree
        else
            FS->>Spec: isSatisfiedBy(entry)
            Spec-->>FS: true/false
            opt true
                FS-->>C: yield entry
            end
        end
    end
```

**Legend:** `pruneDirectorySpec` runs *before* descending into a directory, avoiding wasted I/O on massive ignored folders like `node_modules`.

---

## 6. Core Algorithms (Pseudocode / Java)

### Iterative Cycle-Safe DFS with Pruning
```java
public List<FileEntry> searchBounded(Path root, Specification<FileEntry> filter, SearchOptions opts) {
    List<FileEntry> results = new ArrayList<>();
    Deque<Node> stack = new ArrayDeque<>();
    Set<Object> visitedInodes = new HashSet<>();

    FileEntry rootEntry = fs.stat(root);
    stack.push(new Node(rootEntry, 0));
    if (rootEntry.fileKey() != null) visitedInodes.add(rootEntry.fileKey());

    while (!stack.isEmpty() && results.size() < opts.maxResults()) {
        Node curr = stack.pop();
        FileEntry entry = curr.entry();

        if (filter.isSatisfiedBy(entry)) {
            results.add(entry);
        }
        if (!entry.isDirectory() || curr.depth() >= opts.maxDepth()) continue;
        if (opts.pruneDirectorySpec() != null && opts.pruneDirectorySpec().isSatisfiedBy(entry)) continue;

        for (FileEntry child : fs.listChildren(entry.path())) {
            if (child.isSymlink() && !opts.followSymlinks()) continue;
            if (child.isDirectory() && child.fileKey() != null && !visitedInodes.add(child.fileKey())) {
                continue; // symlink cycle detected
            }
            stack.push(new Node(child, curr.depth() + 1));
        }
    }
    return results;
}
```

---

## 7. Extension Points

1. **Cost-Based Short-Circuit Ordering:** Order `AndSpecification` children by evaluation cost (metadata checks like `size` and `extension` *before* expensive `Regex` or `ContentContainsSpec` file reads).
2. **Parallel Directory Walker (`ForkJoinPool`):** For multi-core SSDs, dispatch subdirectories to a bounded `ForkJoinPool` while keeping `visitedInodes` in a `ConcurrentHashMap.newKeySet()`.
3. **Query DSL Parser:** Add a `QueryParser` that compiles CLI flags (`-name "*.java" -a -size +1M`) into a `Specification<FileEntry>` tree.

---

## 8. Concurrency & Thread-Safety Considerations

- **Immutable Specifications:** Leaf and composite `Specification` objects hold immutable fields (`String ext`, `long minBytes`), making them 100% thread-safe and shareable across parallel worker threads.
- **File Descriptor & Memory Bounds:** Always close directory streams (`try (var stream = Files.newDirectoryStream(...))`) immediately after reading children to avoid `EMFILE` (too many open files) under deep trees or 100x concurrent searches.
- **100x Search Burst Protection:** Cap concurrent search workers with a semaphore/bounded pool and enforce `maxResults` + `searchTimeout` per request so runaway `/` searches cannot starve the host.

---

## 9. Test Cases

| Category | Test Case | Expected Outcome |
| :--- | :--- | :--- |
| **Composite Logic** | `(ext == "log" AND size > 1KB) OR name == "README.md"` | Matches `README.md` (any size) and `.log` files `> 1KB` only. |
| **Symlink Cycle** | Dir `A/B` symlinks back to `A` with `followSymlinks = true` | Terminates cleanly; `visitedInodes` prevents infinite loop. |
| **Subtree Pruning** | `pruneSpec = name == ".git"` | `.git` directory and all nested objects are never traversed. |
| **Max Depth** | `maxDepth = 1` on a 5-level tree | Returns only root and direct children. |
| **Permission Denied** | Unreadable directory encountered mid-walk | Logs/records warning and continues searching remaining accessible branches. |

---

## 10. Interview Follow-Ups

<details>
<summary>1. Why use the Specification pattern instead of passing a `SearchCriteria` POJO with optional fields?</summary>

A `SearchCriteria` POJO (`minSize`, `extension`, `namePattern`) only supports flat `AND` combinations. It cannot express `(A AND B) OR (C AND NOT D)` cleanly without turning into a messy query-builder. `Specification<T>` gives full boolean algebra while keeping each rule isolated.
</details>

<details>
<summary>2. How do you handle `ContentContainsSpec` (grep-like) without making searches 1000x slower?</summary>

Evaluate cheap metadata specs (`extension`, `size`, `modifiedAt`) first in `AndSpecification` so `ContentContainsSpec` only opens files that already pass metadata filters, and stream file bytes in chunks rather than loading entire files into memory.
</details>

<details>
<summary>3. How do you detect symlink cycles if the OS/filesystem does not expose inode numbers?</summary>

Resolve `path.toRealPath()` (canonical path) for every symlinked directory and track visited canonical paths in a `Set<Path>`. If a directory's canonical path is an ancestor of the current traversal path, skip it.
</details>

<details>
<summary>4. How would you parallelize traversal safely on a 16-core machine?</summary>

Use a `ForkJoinPool` (work-stealing) where each directory task lists its children, filters files, and forks subtasks for subdirectories down to a depth threshold. Protect `visitedInodes` with `ConcurrentHashMap.newKeySet()` and collect matches into a `BlockingQueue` for the caller's stream.
</details>

<details>
<summary>5. What happens if a directory contains 5 million files in a single flat folder?</summary>

`Files.list` / `readdir` streams entries incrementally rather than loading all 5M `FileEntry` objects into a `List`. Ensure the `FileSystemAdapter` uses a lazy `DirectoryStream` and that `maxResults` or pagination is enforced.
</details>

---

**Navigation:** [Prev: Snake and Ladder / Monopoly](./17-snake-and-ladder-or-monopoly.md) | [Module Index](./README.md) | [Next: Circuit Breaker & Retry Policy LLD](./19-circuit-breaker-and-retry-policy-lld.md)
