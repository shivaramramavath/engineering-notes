# File System & In-Memory Database Design

> Design path-validated file systems, hierarchical directory tries, transactional key-value stores with nested rollbacks, secondary-indexed tables, and SQL-like query engines in Java.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Hard |
| **Prerequisites** | [Hashing](../05-hashing/README.md), [Tries & String Structures](../13-tries-and-string-structures/README.md), [Java Collections](../02-java-collections/README.md) |
| **Estimated Time** | 60–75 min |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

## Table of Contents
1. [What It Is & How to Recognise It](#1-what-it-is--how-to-recognise-it)
2. [Core Idea & Intuition](#2-core-idea--intuition)
3. [The Java Toolbox for This Topic](#3-the-java-toolbox-for-this-topic)
4. [The Template(s)](#4-the-templates)
5. [Variations & How the Template Changes](#5-variations--how-the-template-changes)
6. [Complexity Analysis](#6-complexity-analysis)
7. [Practice Problems](#7-practice-problems)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions & Answers](#9-interview-questions--answers)
10. [Quick Revise Card](#10-quick-revise-card)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & How to Recognise It
- **Definition:** File system and in-memory database design problems model hierarchical namespaces (paths/directories) or structured records (tables/rows) with fast lookups, range queries, sorting, and atomic rollbacks.
- **Problem-Statement Signals:**
  - *"Create path only if parent exists"* -> `HashMap<String, Integer>` + `lastIndexOf('/')` parent check.
  - *"List sorted directory contents (`ls`), `mkdir`, `addContentToFile`"* -> Directory Trie where each node holds a `TreeMap<String, Node>` of children.
  - *"Nested `begin`, `commit`, `rollback` transactions"* -> `ArrayDeque<Map<String, Optional<Integer>>>` delta stack with tombstones for deletes.
  - *"Query by department or salary range $[L, R]$"* -> primary row map + secondary `TreeMap` / `TreeSet` indices kept in sync on insert/delete.
  - *"`select` columns `where` condition `order by` column"* -> schema `colIndex` map + filter + `Comparator` projection pipeline.

## 2. Core Idea & Intuition
Both file systems and in-memory databases separate **storage** from **indexing**:

```text
Directory Trie:
  root ("/")
   └─ "a" (TreeMap)
       └─ "b" (TreeMap)
           └─ "file.txt" (content="hello")

Transactional KV Store:
  txStack (top) -> {"k1": Optional.empty()}   <-- Tombstone (deleted in tx)
  base          -> {"k1": 10, "k2": 20}       <-- Committed state
```

For transactions, **never copy the whole `base` map on `begin()`**. Push an empty delta map onto `txStack`. Reads walk `txStack` from top to bottom and fall back to `base`; `rollback()` simply pops the top delta map in $O(1)$.

## 3. The Java Toolbox for This Topic
| Class / API | Role | Time Complexity | Pitfalls |
| :--- | :--- | :---: | :--- |
| `TreeMap<String, Node>` | Sorted directory children for `ls` | $O(\log C)$ child lookup | `ls` returns children in lexicographical order automatically without re-sorting. |
| `ArrayDeque<Map<String, Optional<V>>>` | Nested transaction delta stack | $O(1)$ `begin`/`rollback` | Use `Optional.empty()` as a tombstone so deleting a key in a tx shadows `base`. |
| `TreeMap.subMap(lo, true, hi, true)` | Range queries (`[lo, hi]`) | $O(\log N + K)$ | Check `lo > hi` before calling `subMap`, otherwise `IllegalArgumentException` is thrown. |
| `Iterator.remove()` | Safe conditional row deletion | $O(1)$ per element | Never call `map.remove(k)` inside an enhanced `for` loop (`ConcurrentModificationException`). |

## 4. The Template(s)
```java
// dsa/templates/DirectoryTrieTemplate.java
// Hierarchical directory/file trie with sorted children
class DirectoryTrieTemplate {
    static class Node {
        final TreeMap<String, Node> children = new TreeMap<>();
        StringBuilder content = null; // non-null iff file
    }

    final Node root = new Node();

    Node traverseOrCreate(String path) {
        Node cur = root;
        if (path.equals("/")) return cur;
        for (String part : path.substring(1).split("/")) {
            cur = cur.children.computeIfAbsent(part, k -> new Node());
        }
        return cur;
    }
}
```

## 5. Variations & How the Template Changes
- **Flat Path Store:** Skip the Trie and use a single `HashMap<String, Integer>` when only exact `get(path)` and parent-existence checks are needed.
- **Transactional Rollback:** Layer an `ArrayDeque` of delta maps in front of the base `HashMap`; `commit()` merges top into parent (or `base`).
- **Secondary Indices:** Maintain `Map<Key, Set<RowId>>` or `TreeMap<Val, Set<RowId>>` alongside the primary `Map<RowId, Row>`, updating all indices atomically on `insert` and `delete`.

## 6. Complexity Analysis
| Operation | Time | Space | Notes |
| :--- | :---: | :---: | :--- |
| **Flat `createPath` / `get`** | $O(L)$ | $O(P \cdot L)$ | $L$ = path length, $P$ = path count |
| **Trie `ls` / `mkdir`** | $O(D \log C + K)$ | $O(\text{nodes})$ | $D$ = path depth, $K$ = returned entries |
| **Transaction `begin` / `rollback`** | $O(1)$ | $O(\Delta)$ | $\Delta$ = keys modified in open transactions |
| **Secondary-Index `countSalaryRange`** | $O(\log U + M)$ | $O(N)$ | $U$ = distinct salaries, $M$ = matching buckets |
| **SQL `select ... where ... order by`** | $O(R + M \log M)$ | $O(R)$ | $R$ = table rows, $M$ = matched rows |

## 7. Practice Problems

### Problem 1: Path-Based File System (`Easy` | Pattern: `Path HashMap + Parent Validation`)

> **See also:** LeetCode 1166 (Design File System)

**Statement:**  
Design a flat path-value store:
- `createPath(String path, int value)`: associates `value` with `path` and returns `true` if and only if `path` is valid (starts with `'/'`, not `"/"`), does not already exist, and its immediate parent path already exists (top-level paths like `"/a"` have an empty parent and are always allowed).
- `get(String path)`: returns the integer value at `path`, or `-1` if `path` does not exist.

**Examples:**
- **Example 1:** `createPath("/a", 1)` -> `true`; `createPath("/a/b", 2)` -> `true`; `createPath("/c/d", 3)` -> `false` (*parent `"/c"` missing*); `get("/a/b")` -> `2`.

**Constraints:**
- Up to $5 \cdot 10^4$ calls; path length $\le 100$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** No `ls` or directory listing is required—only exact path existence and parent existence.
2. **Data structure:** A single `HashMap<String, Integer>`.
3. **Algorithm sketch:** Extract `parent = path.substring(0, path.lastIndexOf('/'))`; if `!parent.isEmpty() && !paths.containsKey(parent)` return `false`.

</details>

**Approach:**  
Because there is no directory listing (`ls`), a `HashMap<String, Integer>` is simpler and faster than building a full Trie. Checking `lastIndexOf('/')` extracts the parent path in $O(L)$ time.

```java
// dsa/problems/design/PathFileSystem.java
class PathFileSystem {
    private final Map<String, Integer> paths = new HashMap<>();

    public boolean createPath(String path, int value) {
        if (path == null || path.isEmpty() || !path.startsWith("/") || path.equals("/")) {
            return false;
        }
        if (paths.containsKey(path)) return false;
        int lastSlash = path.lastIndexOf('/');
        String parent = path.substring(0, lastSlash);
        if (!parent.isEmpty() && !paths.containsKey(parent)) {
            return false;
        }
        paths.put(path, value);
        return true;
    }

    public int get(String path) {
        return paths.getOrDefault(path, -1);
    }
}
```

**Dry Run:**  
1. `createPath("/a", 1)`: `lastSlash = 0`, `parent = ""` -> valid -> puts `"/a" -> 1`, returns `true`.
2. `createPath("/a/b", 2)`: `parent = "/a"` -> exists -> puts `"/a/b" -> 2`, returns `true`.
3. `createPath("/c/d", 3)`: `parent = "/c"` -> missing -> returns `false`.

**Complexity:**
- **Time:** $O(L)$ per operation for string hashing and slicing.
- **Space:** $O(\sum L)$ for stored paths.

**Edge Cases Checklist:**
- [ ] `path = "/"` or `""` (rejected)
- [ ] Duplicate `createPath` on an existing path (returns `false`, does not overwrite)
- [ ] Top-level path `"/x"` where `parent` is `""`

**Follow-Up Variations:**
- *Support `delete(path)` recursively:* Switch to a Directory Trie so deleting a subtree does not scan all keys.

**Also Solve:** [Hashing](../05-hashing/README.md)

**Verified:** Unit tests (`6` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`100,000` ops in `~45 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 2: In-Memory Hierarchical File System (`Medium` | Pattern: `Directory Trie + TreeMap`)

> **See also:** LeetCode 588 (Design In-Memory File System); also see [LLD Unix File Search](../../09-system-design/12-low-level-design/18-unix-file-search-specification-pattern.md)

**Statement:**  
Design an in-memory file system supporting:
- `ls(String path)`: if `path` is a file, returns `[fileName]`; if `path` is a directory, returns its child file and directory names in lexicographical order.
- `mkdir(String path)`: creates all missing directories along `path`.
- `addContentToFile(String filePath, String content)`: creates the file (and missing parent directories) if absent, then appends `content`.
- `readContentFromFile(String filePath)`: returns the full content of `filePath`.

**Examples:**
- **Example 1:** `ls("/")` -> `[]`; `mkdir("/a/b/c")`; `addContentToFile("/a/b/c/d", "hello")`; `ls("/")` -> `["a"]`; `readContentFromFile("/a/b/c/d")` -> `"hello"`; `ls("/a/b/c/d")` -> `["d"]`.

**Constraints:**
- Up to $2 \cdot 10^4$ operations; path length $\le 100$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** `ls` requires sorted immediate children of any directory.
2. **Data structure:** A Trie whose nodes represent either a directory or a file, with `TreeMap<String, Node> children` and `StringBuilder content`.
3. **Algorithm sketch:** Split `path.substring(1)` by `"/"` and walk `children`. If `cur.content != null`, `ls` returns `[lastSegment]`; otherwise `new ArrayList<>(cur.children.keySet())`.

</details>

**Approach:**  
Unifying directories and files into one `Node` class (distinguished by `content != null`) eliminates separate maps. Keeping `children` in a `TreeMap<String, Node>` maintains sorted order on insertion so `ls` never has to sort.

```java
// dsa/problems/design/InMemoryFileSystem.java
class InMemoryFileSystem {
    private static class Node {
        final TreeMap<String, Node> children = new TreeMap<>();
        StringBuilder content = null;
    }

    private final Node root = new Node();

    public List<String> ls(String path) {
        Node cur = root;
        if (!path.equals("/")) {
            String[] parts = path.substring(1).split("/");
            for (String p : parts) {
                cur = cur.children.get(p);
                if (cur == null) return List.of();
            }
            if (cur.content != null) {
                return List.of(parts[parts.length - 1]);
            }
        }
        return new ArrayList<>(cur.children.keySet());
    }

    public void mkdir(String path) {
        traverseOrCreate(path);
    }

    public void addContentToFile(String filePath, String content) {
        Node node = traverseOrCreate(filePath);
        if (node.content == null) {
            node.content = new StringBuilder();
        }
        node.content.append(content);
    }

    public String readContentFromFile(String filePath) {
        Node cur = root;
        String[] parts = filePath.substring(1).split("/");
        for (String p : parts) {
            cur = cur.children.get(p);
            if (cur == null) return "";
        }
        return cur.content == null ? "" : cur.content.toString();
    }

    private Node traverseOrCreate(String path) {
        Node cur = root;
        if (path.equals("/")) return cur;
        for (String p : path.substring(1).split("/")) {
            cur = cur.children.computeIfAbsent(p, k -> new Node());
        }
        return cur;
    }
}
```

**Dry Run:**  
1. `mkdir("/a/b/c")`: creates `root -> "a" -> "b" -> "c"`.
2. `addContentToFile("/a/b/c/d", "hello")`: creates child `"d"` under `"c"` with `content = "hello"`.
3. `ls("/a/b/c/d")`: `cur.content != null`, returns `["d"]`.

**Complexity:**
- **Time:** $O(D \log C)$ for traversal, plus $O(K)$ for `ls` returning $K$ children.
- **Space:** $O(\text{total nodes} + \text{total file bytes})$.

**Edge Cases Checklist:**
- [ ] `ls("/")` on an empty file system (returns `[]`)
- [ ] `addContentToFile` called multiple times on the same file (appends, does not overwrite)
- [ ] `ls` on a file path vs a directory path

**Follow-Up Variations:**
- *Wildcard / Specification search:* Attach a `Specification<Node>` DFS visitor (see [LLD Unix File Search](../../09-system-design/12-low-level-design/18-unix-file-search-specification-pattern.md)).

**Also Solve:** [Tries & Autocomplete Design](./08-trie-and-autocomplete-design.md)

**Verified:** Unit tests (`4` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`40,000` ops in `~304 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 3: Transactional Key-Value Store (`Medium` | Pattern: `Delta Stack + Tombstone`)

**Statement:**  
Design an in-memory key-value database supporting nested transactions:
- `set(String key, int val)`: sets `key` to `val` in the current scope.
- `delete(String key)`: deletes `key` in the current scope.
- `get(String key)`: returns the value of `key` visible in the current scope, or `null` if absent.
- `begin()`: starts a new nested transaction.
- `rollback()`: discards the innermost open transaction; returns `false` if no transaction is open.
- `commit()`: merges the innermost open transaction into its enclosing transaction (or base store); returns `false` if no transaction is open.

**Examples:**
- **Example 1:** `set("a", 10)` -> `begin()` -> `set("a", 20)` -> `begin()` -> `delete("a")` -> `get("a")` is `null` -> `rollback()` -> `get("a")` is `20` -> `commit()` -> `get("a")` is `20`.

**Constraints:**
- Up to $10^5$ operations; nesting depth up to $10^4$.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Cloning the entire `base` map on `begin()` is $O(N)$ per transaction—too slow.
2. **Data structure:** `Map<String, Integer> base` + `ArrayDeque<Map<String, Optional<Integer>>> txStack`.
3. **Algorithm sketch:** `Optional.empty()` represents a deleted key (tombstone) shadowing outer layers. `get(key)` scans `txStack` top-down, then `base`.

</details>

**Approach:**  
A delta stack stores only keys touched inside each open transaction. Using `Optional.empty()` as a tombstone distinguishes "deleted in this transaction" from "not touched in this transaction". `begin()` and `rollback()` are $O(1)$, while `commit()` merges only the $\Delta$ keys modified in the innermost transaction.

```java
// dsa/problems/design/TransactionalKVStore.java
class TransactionalKVStore {
    private final Map<String, Integer> base = new HashMap<>();
    private final Deque<Map<String, Optional<Integer>>> txStack = new ArrayDeque<>();

    public void set(String key, int val) {
        if (txStack.isEmpty()) base.put(key, val);
        else txStack.peek().put(key, Optional.of(val));
    }

    public void delete(String key) {
        if (txStack.isEmpty()) base.remove(key);
        else txStack.peek().put(key, Optional.empty());
    }

    public Integer get(String key) {
        for (Map<String, Optional<Integer>> layer : txStack) {
            if (layer.containsKey(key)) {
                return layer.get(key).orElse(null);
            }
        }
        return base.get(key);
    }

    public void begin() {
        txStack.push(new HashMap<>());
    }

    public boolean rollback() {
        if (txStack.isEmpty()) return false;
        txStack.pop();
        return true;
    }

    public boolean commit() {
        if (txStack.isEmpty()) return false;
        Map<String, Optional<Integer>> top = txStack.pop();
        if (txStack.isEmpty()) {
            for (var e : top.entrySet()) {
                if (e.getValue().isPresent()) base.put(e.getKey(), e.getValue().get());
                else base.remove(e.getKey());
            }
        } else {
            txStack.peek().putAll(top);
        }
        return true;
    }
}
```

**Dry Run:**  
1. `base = {"a": 10}`.
2. `begin()`, `set("a", 20)`: `txStack = [{"a": Optional(20)}]`.
3. `begin()`, `delete("a")`: `txStack = [{"a": Optional.empty()}, {"a": Optional(20)}]`.
4. `get("a")`: hits top layer `Optional.empty()` -> returns `null`.
5. `rollback()`: pops top layer -> `get("a")` hits `Optional(20)` -> returns `20`.

**Complexity:**
- **Time:** $O(1)$ for `set`, `delete`, `begin`, `rollback`; $O(D)$ for `get` ($D$ = active tx depth); $O(\Delta)$ for `commit`.
- **Space:** $O(N + \sum \Delta)$.

**Edge Cases Checklist:**
- [ ] `commit()` / `rollback()` when `txStack` is empty (returns `false`)
- [ ] Deleting a key that exists in `base` inside a transaction, then rolling back
- [ ] Iterating `ArrayDeque` with enhanced `for` iterates from head (top of stack) to tail (bottom)

**Follow-Up Variations:**
- *O(1) `get` even with deep nesting:* Maintain an undo log of `(key, oldVal)` per transaction on a single `base` map instead of a read-overlay stack.

**Also Solve:** [Snapshot & Undo Structures](./09-snapshot-and-undo-structures.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`150,000` ops in `~10 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 4: Indexed In-Memory Table (`Medium` | Pattern: `Primary Store + Secondary Indices`)

**Statement:**  
Design an in-memory employee table storing `(id, dept, salary)` records:
- `insert(int id, String dept, int salary)`: inserts the record if `id` is not already present; returns `true` on success.
- `delete(int id)`: removes the record with `id` if present; returns `true` on success.
- `queryByDept(String dept)`: returns all employee `id`s in `dept` sorted ascending.
- `countSalaryRange(int minSalary, int maxSalary)`: returns the number of employees with `minSalary <= salary <= maxSalary`.

**Examples:**
- **Example 1:** `insert(3, "eng", 120)`, `insert(1, "eng", 100)`, `insert(2, "hr", 110)` -> `queryByDept("eng")` returns `[1, 3]`; `countSalaryRange(100, 115)` returns `2`.

**Constraints:**
- Up to $5 \cdot 10^4$ inserts/deletes and $5 \cdot 10^3$ range queries.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Scanning all rows for `queryByDept` or `countSalaryRange` is $O(N)$ per query.
2. **Data structure:** `Map<Integer, Row> rows` + `Map<String, TreeSet<Integer>> deptIdx` + `TreeMap<Integer, Set<Integer>> salaryIdx`.
3. **Algorithm sketch:** Update all three structures together on `insert` and `delete`; prune empty buckets from `deptIdx` and `salaryIdx`.

</details>

**Approach:**  
Secondary indices trade write overhead ($O(\log N)$) for fast reads. `deptIdx` maps each department to a `TreeSet<Integer>` so `queryByDept` returns sorted IDs without sorting. `salaryIdx` uses `TreeMap.subMap` to visit only salaries within `[minSalary, maxSalary]`.

```java
// dsa/problems/design/IndexedEmployeeTable.java
class IndexedEmployeeTable {
    private record Row(int id, String dept, int salary) {}

    private final Map<Integer, Row> rows = new HashMap<>();
    private final Map<String, TreeSet<Integer>> deptIdx = new HashMap<>();
    private final TreeMap<Integer, Set<Integer>> salaryIdx = new TreeMap<>();

    public boolean insert(int id, String dept, int salary) {
        if (rows.containsKey(id)) return false;
        rows.put(id, new Row(id, dept, salary));
        deptIdx.computeIfAbsent(dept, k -> new TreeSet<>()).add(id);
        salaryIdx.computeIfAbsent(salary, k -> new HashSet<>()).add(id);
        return true;
    }

    public boolean delete(int id) {
        Row r = rows.remove(id);
        if (r == null) return false;
        TreeSet<Integer> dSet = deptIdx.get(r.dept());
        dSet.remove(id);
        if (dSet.isEmpty()) deptIdx.remove(r.dept());

        Set<Integer> sSet = salaryIdx.get(r.salary());
        sSet.remove(id);
        if (sSet.isEmpty()) salaryIdx.remove(r.salary());
        return true;
    }

    public List<Integer> queryByDept(String dept) {
        TreeSet<Integer> set = deptIdx.get(dept);
        return set == null ? List.of() : new ArrayList<>(set);
    }

    public int countSalaryRange(int minSalary, int maxSalary) {
        if (minSalary > maxSalary) return 0;
        int count = 0;
        for (Set<Integer> ids : salaryIdx.subMap(minSalary, true, maxSalary, true).values()) {
            count += ids.size();
        }
        return count;
    }
}
```

**Dry Run:**  
1. `insert(3, "eng", 120)` and `insert(1, "eng", 100)`: `deptIdx.get("eng") = {1, 3}`.
2. `countSalaryRange(100, 115)`: `subMap(100, true, 115, true)` visits keys `100` (size 1) and `110` (size 1) -> returns `2`.

**Complexity:**
- **Time:** $O(\log N)$ for `insert` and `delete`; $O(K)$ for `queryByDept`; $O(\log U + M)$ for `countSalaryRange`.
- **Space:** $O(N)$ across primary and secondary indices.

**Edge Cases Checklist:**
- [ ] `minSalary > maxSalary` (guard before `TreeMap.subMap`)
- [ ] Deleting the last employee in a department or salary bucket (prune empty map entries)
- [ ] Duplicate `id` on `insert` (returns `false`)

**Follow-Up Variations:**
- *$O(\log U)$ `countSalaryRange` regardless of $M$:* Use a Fenwick tree / coordinate-compressed segment tree over salaries.

**Also Solve:** [Java Collections](../02-java-collections/README.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`55,000` ops in `~34 ms`, indicative) passed on JDK `25.0.1`.

---

### Problem 5: SQL-Like In-Memory Table Engine (`Hard` | Pattern: `Schema-Indexed Row Store + Comparator Pipeline`)

**Statement:**  
Design a mini SQL engine supporting integer-column tables:
- `createTable(String name, List<String> columns)`: creates a table with the given column names.
- `insertRow(String tableName, List<Integer> values)`: inserts a row and assigns an auto-incrementing `rowId` (`1, 2, ...`).
- `deleteWhere(String tableName, String col, int targetVal)`: deletes all rows where `col == targetVal` and returns the count deleted.
- `select(String tableName, List<String> selectCols, String whereCol, int whereVal, String orderByCol, boolean asc)`: filters rows where `whereCol == whereVal`, sorts by `orderByCol` (`asc` or descending, tie-breaking by ascending `rowId`), and projects `selectCols`.

**Examples:**
- **Example 1:** Table `"users"` with `["id", "dept", "score"]`; rows `[1, 10, 90]`, `[2, 10, 75]`, `[3, 20, 80]`. `select("users", ["id", "score"], "dept", 10, "score", true)` returns `[[2, 75], [1, 90]]`.

**Constraints:**
- Up to $10^4$ rows per table; column names exist in the table schema.

<details>
<summary>Think First — Hint Ladder</summary>

1. **Pattern cue:** Dynamic column names require mapping column name -> array offset at table creation.
2. **Data structure:** `Map<String, Integer> colIndex` + `LinkedHashMap<Integer, int[]> rows` per `Table`.
3. **Algorithm sketch:** Filter matching rows into a list, sort with `Integer.compare` (never subtraction!), then map `projIdx` offsets into the output `List<List<Integer>>`.

</details>

**Approach:**  
Storing rows as compact `int[]` arrays indexed by `colIndex` avoids per-row `HashMap<String, Integer>` overhead. Using `Iterator.remove()` in `deleteWhere` safely deletes matching rows during traversal, and `Integer.compare` in the `select` comparator prevents overflow.

```java
// dsa/problems/design/MiniSqlEngine.java
class MiniSqlEngine {
    private static class Table {
        final Map<String, Integer> colIndex = new HashMap<>();
        final Map<Integer, int[]> rows = new LinkedHashMap<>();
        int nextRowId = 1;

        Table(List<String> columns) {
            for (int i = 0; i < columns.size(); i++) {
                colIndex.put(columns.get(i), i);
            }
        }
    }

    private final Map<String, Table> tables = new HashMap<>();

    public void createTable(String name, List<String> columns) {
        tables.put(name, new Table(columns));
    }

    public int insertRow(String tableName, List<Integer> values) {
        Table t = tables.get(tableName);
        int id = t.nextRowId++;
        int[] arr = new int[values.size()];
        for (int i = 0; i < values.size(); i++) arr[i] = values.get(i);
        t.rows.put(id, arr);
        return id;
    }

    public int deleteWhere(String tableName, String col, int targetVal) {
        Table t = tables.get(tableName);
        int ci = t.colIndex.get(col);
        int removed = 0;
        Iterator<Map.Entry<Integer, int[]>> it = t.rows.entrySet().iterator();
        while (it.hasNext()) {
            if (it.next().getValue()[ci] == targetVal) {
                it.remove();
                removed++;
            }
        }
        return removed;
    }

    public List<List<Integer>> select(
            String tableName,
            List<String> selectCols,
            String whereCol,
            int whereVal,
            String orderByCol,
            boolean asc) {
        Table t = tables.get(tableName);
        int wi = t.colIndex.get(whereCol);
        int oi = t.colIndex.get(orderByCol);
        List<Map.Entry<Integer, int[]>> matched = new ArrayList<>();
        for (var e : t.rows.entrySet()) {
            if (e.getValue()[wi] == whereVal) matched.add(e);
        }
        matched.sort((a, b) -> {
            int cmp = Integer.compare(a.getValue()[oi], b.getValue()[oi]);
            if (cmp != 0) return asc ? cmp : -cmp;
            return Integer.compare(a.getKey(), b.getKey());
        });
        int[] projIdx = new int[selectCols.size()];
        for (int i = 0; i < selectCols.size(); i++) {
            projIdx[i] = t.colIndex.get(selectCols.get(i));
        }
        List<List<Integer>> res = new ArrayList<>(matched.size());
        for (var e : matched) {
            List<Integer> row = new ArrayList<>(projIdx.length);
            for (int idx : projIdx) row.add(e.getValue()[idx]);
            res.add(row);
        }
        return res;
    }
}
```

**Dry Run:**  
1. `colIndex = {"id": 0, "dept": 1, "score": 2}`.
2. `select(..., "dept", 10, "score", true)`: matches `rowId=1` (`[1, 10, 90]`) and `rowId=2` (`[2, 10, 75]`).
3. Sorts ascending by `score` -> `rowId=2`, then `rowId=1`.
4. Projects `["id", "score"]` -> `[[2, 75], [1, 90]]`.

**Complexity:**
- **Time:** $O(C)$ `insertRow`; $O(R)$ `deleteWhere`; $O(R + M \log M + M \cdot P)$ `select`.
- **Space:** $O(R \cdot C)$ for stored rows.

**Edge Cases Checklist:**
- [ ] Tie-break by ascending `rowId` even when `asc == false`
- [ ] `deleteWhere` removing multiple rows (must use `Iterator.remove()`)
- [ ] Empty result set from `select`

**Follow-Up Variations:**
- *Add `CREATE INDEX ON table(col)`:* Attach a secondary `Map<Integer, Set<Integer>>` per indexed column to skip full table scans in `select` and `deleteWhere`.

**Also Solve:** [Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md)

**Verified:** Unit tests (`3` cases) + randomized brute-force stress test (`2,000` cases, seed `42`) + max-constraint timing (`10,000` rows + `200` queries in `~53 ms`, indicative) passed on JDK `25.0.1`.

---

## 8. Common Mistakes
| Mistake | Symptom | Fix |
| :--- | :--- | :--- |
| Using `null` instead of `Optional.empty()` in `txStack` | Deleting a key in a transaction falls through to `base` | Use `Optional.empty()` as a tombstone sentinel |
| Calling `TreeMap.subMap(lo, true, hi, true)` when `lo > hi` | Throws `IllegalArgumentException` | Guard with `if (lo > hi) return 0;` |
| Removing from `rows` inside enhanced `for` in `deleteWhere` | Throws `ConcurrentModificationException` | Use `Iterator.remove()` |
| Using `a - b` in `select` comparator | Integer overflow on extreme values | Always use `Integer.compare(a, b)` |

## 9. Interview Questions & Answers
<details>
<summary>1. When should you use a flat HashMap vs a Directory Trie for a file system?</summary>

Use a flat `HashMap<String, V>` when only exact path lookups and parent-existence checks are needed. Use a Directory Trie (`TreeMap<String, Node>`) as soon as `ls(dir)` or recursive `rm -r` is required, because scanning all keys in a flat map would be $O(N)$ per `ls`.

</details>

<details>
<summary>2. How does a real database handle secondary index consistency?</summary>

Real databases wrap primary-row and secondary-index updates in write-ahead logging (WAL) and row/index locks (or MVCC snapshots) so readers never observe a row missing from its secondary index.

</details>

## 10. Quick Revise Card
- **Recognise:** Path validation, `ls`/`mkdir`, nested transactions (`begin`/`commit`/`rollback`), secondary range indices, SQL `select`/`where`/`order by`.
- **Core Template (~10 lines):**
```java
// Transactional get with tombstone shadow
for (Map<String, Optional<Integer>> layer : txStack) {
    if (layer.containsKey(key)) {
        return layer.get(key).orElse(null);
    }
}
return base.get(key);
```
- **Complexity:** $O(L)$ flat path; $O(D \log C)$ trie; $O(1)$ `begin`/`rollback`; $O(\log U + M)$ range index.
- **Three Pitfalls:** (1) Missing tombstones on `delete`; (2) `subMap` with `lo > hi`; (3) Mutating map during enhanced `for`.
- **60-Second Spoken Recap:** "Use a `HashMap` for flat path validation and a `TreeMap`-backed Trie for `ls`/`mkdir`. Model nested transactions with a delta stack + `Optional.empty()` tombstones, maintain secondary `TreeMap`/`TreeSet` indices atomically with primary rows, and execute SQL pipelines using schema column offsets."
- **Flashcards:**
  - **Q1:** Why use `TreeMap<String, Node>` in `InMemoryFileSystem`? **A1:** So `ls(dir)` returns entries in sorted order in $O(K)$ without re-sorting.
  - **Q2:** Why does `TransactionalKVStore` use `Optional.empty()`? **A2:** To distinguish a key deleted in the current transaction from a key never touched in it.
  - **Q3:** What exception does `TreeMap.subMap(lo, true, hi, true)` throw if `lo > hi`? **A3:** `IllegalArgumentException`.
  - **Q4:** How do you safely delete matching rows from a `Map` while iterating? **A4:** Use `Iterator<Map.Entry<...>>` and `it.remove()`.
  - **Q5:** Why store `int[]` rows with a `colIndex` map in `MiniSqlEngine`? **A5:** It avoids allocating a `HashMap` per row and gives $O(1)$ column access.

## 11. Further Reading
- [LLD — Unix File Search (Specification Pattern)](../../09-system-design/12-low-level-design/18-unix-file-search-specification-pattern.md)
- [Official Oracle JDK Docs — `TreeMap`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/TreeMap.html)

---

**Navigation:** [<- Previous](./09-snapshot-and-undo-structures.md) | [Module Index](./README.md) | [Next ->](./11-parking-lot-style-data-structure-problems.md)
