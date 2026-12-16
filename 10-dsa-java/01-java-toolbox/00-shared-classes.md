# 00 — Shared Classes (`dsa.Toolbox`)

> Single source of truth for `ListNode`, `TreeNode`, `Node`, `Pair`, `Interval`, `DSU`, `Trie`, graph builders, and common comparators reused across all `10-dsa-java/` modules.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [Module Index](./README.md) |
| **Estimated Time** | 25–35 min |
| **Java Version** | Java 17+ (`record`, `var`, `List.of`) — verified on JDK 25.0.1 LTS |
| **Status** | Complete |

## Table of Contents
1. [Why Define Shared Classes Once?](#1-why-define-shared-classes-once)
2. [Linked List & Tree Nodes (`ListNode`, `TreeNode`, `Node`)](#2-linked-list--tree-nodes-listnode-treenode-node)
3. [Value Records (`Pair`, `Interval`)](#3-value-records-pair-interval)
4. [Disjoint Set Union (`DSU`) & `Trie`](#4-disjoint-set-union-dsu--trie)
5. [Graph Adjacency List Builders](#5-graph-adjacency-list-builders)
6. [Common Comparators & Assertions](#6-common-comparators--assertions)
7. [Quick Revise Card](#7-quick-revise-card)

---

## 1. Why Define Shared Classes Once?

Every DSA topic—linked lists, trees, intervals, graphs, tries, and union-find—relies on the same small set of helper types. Defining them **once** in `dsa.Toolbox` (verified in `E:\Learning\dsa-java-scratch\src\main\java\dsa\Toolbox.java`) avoids repeating boilerplate in every problem note and guarantees every solution compiles against the exact same API.

---

## 2. Linked List & Tree Nodes (`ListNode`, `TreeNode`, `Node`)

```java
// dsa/Toolbox.java — ListNode, TreeNode, Node
public static class ListNode {
    public int val;
    public ListNode next;
    public ListNode() {}
    public ListNode(int val) { this.val = val; }
    public ListNode(int val, ListNode next) { this.val = val; this.next = next; }

    public static ListNode of(int... vals) {
        ListNode dummy = new ListNode(0);
        ListNode cur = dummy;
        for (int v : vals) {
            cur.next = new ListNode(v);
            cur = cur.next;
        }
        return dummy.next;
    }

    public static int[] toArray(ListNode head) {
        List<Integer> res = new ArrayList<>();
        while (head != null) {
            res.add(head.val);
            head = head.next;
        }
        return res.stream().mapToInt(Integer::intValue).toArray();
    }
}

public static class TreeNode {
    public int val;
    public TreeNode left;
    public TreeNode right;
    public TreeNode() {}
    public TreeNode(int val) { this.val = val; }
    public TreeNode(int val, TreeNode left, TreeNode right) {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}

public static class Node {
    public int val;
    public List<Node> neighbors = new ArrayList<>();
    public Node random;
    public Node next;
    public Node() {}
    public Node(int val) { this.val = val; }
}
```

- **`ListNode.of(1, 2, 3)`** builds a singly linked list in one line for unit tests; **`ListNode.toArray(head)`** converts it back to `int[]` for assertions.
- **`Node`** covers graph cloning (`neighbors`), random-pointer lists (`random`), and level-next trees (`next`).

---

## 3. Value Records (`Pair`, `Interval`)

Java 17 `record` types automatically generate `equals`, `hashCode`, `toString`, and accessor methods (`first()`, `second()`, `start()`, `end()`), making them ideal immutable keys and sortable value objects.

```java
// dsa/Toolbox.java — Pair & Interval records
public record Pair<A, B>(A first, B second) {}

public record Interval(int start, int end) implements Comparable<Interval> {
    @Override
    public int compareTo(Interval other) {
        int c = Integer.compare(this.start, other.start);
        return c != 0 ? c : Integer.compare(this.end, other.end);
    }
}
```

> **Guardrail:** Notice `Interval.compareTo` uses `Integer.compare(a, b)` rather than `a - b` so extreme bounds like `Integer.MIN_VALUE` and `Integer.MAX_VALUE` never overflow.

---

## 4. Disjoint Set Union (`DSU`) & `Trie`

- **`DSU`** uses **iterative path compression** in `find` (preventing `StackOverflowError` on deep trees) and **union by size**, achieving $O(\alpha(n))$ amortized per operation.
- **`Trie`** uses a fixed `TrieNode[26]` array for lowercase `'a'`–`'z'` strings with $O(L)$ `insert`, `search`, and `startsWith` (where $L$ is word length).

```java
// dsa/Toolbox.java — DSU & Trie
public static class DSU {
    private final int[] parent;
    private final int[] size;
    private int components;

    public DSU(int n) {
        parent = new int[n];
        size = new int[n];
        components = n;
        for (int i = 0; i < n; i++) {
            parent[i] = i;
            size[i] = 1;
        }
    }

    public int find(int x) {
        int root = x;
        while (parent[root] != root) root = parent[root];
        while (parent[x] != root) {
            int next = parent[x];
            parent[x] = root;
            x = next;
        }
        return root;
    }

    public boolean union(int a, int b) {
        int ra = find(a);
        int rb = find(b);
        if (ra == rb) return false;
        if (size[ra] < size[rb]) {
            int tmp = ra;
            ra = rb;
            rb = tmp;
        }
        parent[rb] = ra;
        size[ra] += size[rb];
        components--;
        return true;
    }

    public int components() { return components; }
    public int sizeOf(int x) { return size[find(x)]; }
}

public static class Trie {
    private static final class TrieNode {
        final TrieNode[] children = new TrieNode[26];
        boolean isEnd;
    }

    private final TrieNode root = new TrieNode();

    public void insert(String word) {
        TrieNode cur = root;
        for (int i = 0; i < word.length(); i++) {
            int idx = word.charAt(i) - 'a';
            if (cur.children[idx] == null) cur.children[idx] = new TrieNode();
            cur = cur.children[idx];
        }
        cur.isEnd = true;
    }

    public boolean search(String word) {
        TrieNode node = findNode(word);
        return node != null && node.isEnd;
    }

    public boolean startsWith(String prefix) {
        return findNode(prefix) != null;
    }

    private TrieNode findNode(String s) {
        TrieNode cur = root;
        for (int i = 0; i < s.length(); i++) {
            int idx = s.charAt(i) - 'a';
            if (idx < 0 || idx >= 26 || cur.children[idx] == null) return null;
            cur = cur.children[idx];
        }
        return cur;
    }
}
```

---

## 5. Graph Adjacency List Builders

```java
// dsa/Toolbox.java — Graph Builders
public static List<List<Integer>> buildUndirectedGraph(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>(n);
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) {
        adj.get(e[0]).add(e[1]);
        adj.get(e[1]).add(e[0]);
    }
    return adj;
}

public static List<List<Integer>> buildDirectedGraph(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>(n);
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) {
        adj.get(e[0]).add(e[1]);
    }
    return adj;
}

public static List<List<int[]>> buildWeightedGraph(int n, int[][] edges, boolean directed) {
    List<List<int[]>> adj = new ArrayList<>(n);
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) {
        adj.get(e[0]).add(new int[]{e[1], e[2]});
        if (!directed) adj.get(e[1]).add(new int[]{e[0], e[2]});
    }
    return adj;
}
```

---

## 6. Common Comparators & Assertions

### Safe Comparators
Never write `(a, b) -> a[0] - b[0]`. Always use `Integer.compare` / `Long.compare` or `Comparator.comparingInt`:

```java
// dsa/ToolboxComparators.java — Overflow-safe comparators
// 1. Sort int[] intervals by start ascending, then end ascending
Comparator<int[]> byStartThenEnd = Comparator
        .comparingInt((int[] a) -> a[0])
        .thenComparingInt(a -> a[1]);

// 2. Sort int[] by end ascending (classic greedy interval scheduling)
Comparator<int[]> byEndAsc = Comparator.comparingInt(a -> a[1]);

// 3. Max-heap of integers
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());

// 4. Min-heap of [distance, node] pairs for Dijkstra
PriorityQueue<long[]> dijkstraPq = new PriorityQueue<>(Comparator.comparingLong(a -> a[0]));
```

### Lightweight Test Assertions
`Toolbox` also provides `assertTrue`, `assertEquals(int, int, String)`, `assertEquals(long, long, String)`, and `assertArrayEquals(int[], int[], String)` so scratch tests run with zero external dependencies.

**Verified:** All `dsa.Toolbox` classes and methods (`ListNode`, `TreeNode`, `Node`, `Pair`, `Interval`, `DSU`, `Trie`, graph builders) compiled cleanly with `javac --release 25 -Xlint:all` and passed unit assertions on JDK `25.0.1`.

---

## 7. Quick Revise Card

- **Defined Once:** `ListNode`, `TreeNode`, `Node`, `Pair`, `Interval`, `DSU`, `Trie`, graph builders live in `dsa.Toolbox`.
- **Records:** `Pair<A, B>` and `Interval` give free `equals`, `hashCode`, and immutable fields.
- **DSU:** Iterative path compression + union by size = $O(\alpha(n))$ amortized without stack overflow.
- **Comparators:** Always `Integer.compare` / `Comparator.comparingInt`, never subtraction.

---

**Navigation:** [<- Previous](../00-start-here/README.md) | [Module Index](./README.md) | [Next ->](./01-numbers-overflow-and-math-utilities.md)
