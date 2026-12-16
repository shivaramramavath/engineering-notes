# 04. Output-Based Java Snippet Questions

> 22 tricky, deterministic Java Collections & DSA snippets. Predict the exact stdout before expanding each `<details>` block.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [00. Collections Interview Questions](./00-collections-interview-questions-with-answers.md), [01. HashMap Deep-Dive](./01-hashmap-deep-dive-questions.md) |
| **Java Version** | Java 17+ (`SequencedCollection` in Q18 tagged `(Java 21+)`; all 22 snippets verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

**Verified:** All 22 snippets (`S01`–`S22`) compiled cleanly with `javac --release 25 -Xlint:all` (0 warnings) and exact stdout outputs verified on JDK `25.0.1+8-LTS-27`.

---

## Snippet 1: `Integer` Cache Range
```java
// Snippet 01: Integer cache [-128, 127]
Integer a = 127, b = 127;
Integer c = 128, d = 128;
System.out.println((a == b) + " " + (c == d) + " " + c.equals(d));
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
true false true
```
**Why:** `Integer.valueOf(int)` caches values in `[-128, 127]` inclusive, so `a` and `b` reference the same cached object (`a == b` is `true`). Outside `[-128, 127]`, `128` allocates two distinct `Integer` instances (`c == d` is `false`), while `c.equals(d)` compares values (`true`). Always compare boxed numbers with `.equals()` or unbox to `int`.

</details>

---

## Snippet 2: `Arrays.asList` Backed View
```java
// Snippet 02: Arrays.asList fixed-size array-backed list
String[] arr = {"A", "B", "C"};
List<String> list = Arrays.asList(arr);
list.set(1, "Z");
System.out.print(arr[1] + " ");
try {
    list.add("D");
} catch (UnsupportedOperationException e) {
    System.out.println("UOE");
}
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
Z UOE
```
**Why:** `Arrays.asList(arr)` returns a **fixed-size list backed directly by `arr`**. `list.set(1, "Z")` mutates `arr[1]`, while structural `add`/`remove` throws `UnsupportedOperationException`.

</details>

---

## Snippet 3: `List.subList` & `modCount`
```java
// Snippet 03: subList backed view and ConcurrentModificationException
List<Integer> list = new ArrayList<>(List.of(10, 20, 30, 40));
List<Integer> sub = list.subList(1, 3);
sub.set(0, 99);
System.out.print(list + " ");
list.add(50);
try {
    System.out.println(sub.size());
} catch (ConcurrentModificationException e) {
    System.out.println("CME");
}
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
[10, 99, 30, 40] CME
```
**Why:** `subList(1, 3)` is a live view over indices `[1, 3)`, so `sub.set(0, 99)` updates `list.get(1)`. Calling `list.add(50)` structurally modifies the parent `list`, invalidating `sub`'s expected `modCount` and causing `sub.size()` to throw `ConcurrentModificationException`.

</details>

---

## Snippet 4: `ArrayList.remove(int)` vs `remove(Object)`
```java
// Snippet 04: List.remove overload trap
List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
list.remove(1);
list.remove(Integer.valueOf(1));
System.out.println(list);
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
[3]
```
**Why:** `list.remove(1)` resolves to `remove(int index)` and removes index `1` (`2`), leaving `[1, 3]`. Then `list.remove(Integer.valueOf(1))` resolves to `remove(Object)` and removes the element `1`, leaving `[3]`.

</details>

---

## Snippet 5: Mutating a Key Inside `HashSet`
```java
// Snippet 05: Mutable key in HashSet
class Key {
    int id;
    Key(int id) { this.id = id; }
    @Override public int hashCode() { return id; }
    @Override public boolean equals(Object o) {
        return o instanceof Key k && k.id == id;
    }
}
Set<Key> set = new HashSet<>();
Key k = new Key(1);
set.add(k);
k.id = 2;
System.out.println(set.contains(k) + " " + set.contains(new Key(1)) + " " + set.size());
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
false false 1
```
**Why:** `k` was placed in the bucket for hash `1`. After `k.id = 2`:
- `set.contains(k)` hashes `2`, looks in bucket `2`, and returns `false`.
- `set.contains(new Key(1))` looks in bucket `1`, finds `k`, but `k.equals(new Key(1))` compares `2 == 1` $\to$ `false`.
- `set.size()` remains `1`: a ghost entry. Always keep `HashSet`/`HashMap` keys immutable.

</details>

---

## Snippet 6: `TreeSet` Deduplication via `Comparator`
```java
// Snippet 06: TreeSet equality uses compare(), not equals()
record Task(int priority, String name) {}
TreeSet<Task> set = new TreeSet<>(Comparator.comparingInt(Task::priority));
set.add(new Task(1, "Alpha"));
set.add(new Task(1, "Beta"));
set.add(new Task(2, "Gamma"));
System.out.println(set.size() + " " + set.first().name());
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
2 Alpha
```
**Why:** `TreeSet` determines key uniqueness exclusively via `compare(a, b) == 0`. Since `Task(1, "Alpha")` and `Task(1, "Beta")` have equal `priority`, `Beta` is treated as a duplicate key and rejected, even though `Alpha` and `Beta` are not `.equals()`.

</details>

---

## Snippet 7: `putIfAbsent` vs `computeIfAbsent`
```java
// Snippet 07: Map.putIfAbsent vs Map.computeIfAbsent
Map<String, Integer> map = new HashMap<>();
Integer r1 = map.putIfAbsent("a", 10);
Integer r2 = map.computeIfAbsent("b", k -> 20);
Integer r3 = map.computeIfAbsent("c", k -> null);
System.out.println(r1 + " " + r2 + " " + r3 + " " + map.containsKey("c"));
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
null 20 null false
```
**Why:**
- `putIfAbsent` returns the **previous** value (`null` because `"a"` was absent).
- `computeIfAbsent` returns the **current** (newly computed) value (`20`).
- When `computeIfAbsent`'s lambda returns `null`, no mapping is inserted (`map.containsKey("c")` is `false`).

</details>

---

## Snippet 8: `Map.merge` Returning `null`
```java
// Snippet 08: Map.merge removes key when remapping function returns null
Map<String, Integer> map = new HashMap<>();
map.merge("k", 1, Integer::sum);
map.merge("k", 2, Integer::sum);
System.out.print(map.get("k") + " ");
map.merge("k", 5, (oldVal, newVal) -> null);
System.out.println(map.containsKey("k") + " " + map.size());
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
3 false 0
```
**Why:** The first two `merge` calls accumulate `1 + 2 = 3`. When the remapping function returns `null`, `Map.merge` **removes** `"k"` from the map rather than storing a `null` value.

</details>

---

## Snippet 9: `LinkedHashMap` Access-Order LRU Eviction
```java
// Snippet 09: LinkedHashMap with accessOrder = true
Map<Integer, String> lru = new LinkedHashMap<>(4, 0.75f, true) {
    @Override
    protected boolean removeEldestEntry(Map.Entry<Integer, String> eldest) {
        return size() > 2;
    }
};
lru.put(1, "A");
lru.put(2, "B");
lru.get(1);
lru.put(3, "C");
System.out.println(lru.keySet());
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
[1, 3]
```
**Why:** `accessOrder = true` moves `1` to the tail on `lru.get(1)`, making `2` the eldest (head) entry. When `3` is inserted (`size == 3 > 2`), `removeEldestEntry` evicts `2`, leaving `[1, 3]`.

</details>

---

## Snippet 10: `Collections.unmodifiableList` vs `List.copyOf`
```java
// Snippet 10: Unmodifiable view vs immutable copy
List<String> base = new ArrayList<>(List.of("X", "Y"));
List<String> view = Collections.unmodifiableList(base);
List<String> copy = List.copyOf(base);
base.add("Z");
System.out.println(view.size() + " " + copy.size());
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
3 2
```
**Why:** `Collections.unmodifiableList(base)` is a read-only **view** over `base`, so mutations to `base` show through (`view.size() == 3`). `List.copyOf(base)` creates an independent immutable snapshot (`copy.size() == 2`).

</details>

---

## Snippet 11: Mixing Stack & Queue Methods on `ArrayDeque`
```java
// Snippet 11: ArrayDeque push (front) vs offer (back)
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1);
stack.push(2);
stack.offer(3);
System.out.println(stack.pop() + " " + stack.poll() + " " + stack.peek());
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
2 1 3
```
**Why:** `push` inserts at the **front** (`[2, 1]`), while `offer` inserts at the **back** (`[2, 1, 3]`). Both `pop()`, `poll()`, and `peek()` read/remove from the **front**, yielding `2`, then `1`, then `3`.

</details>

---

## Snippet 12: `PriorityQueue` Min-Heap Draining
```java
// Snippet 12: PriorityQueue min-heap peek and poll
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.addAll(List.of(5, 1, 3, 2));
System.out.print(pq.peek() + " ");
List<Integer> drained = new ArrayList<>();
while (!pq.isEmpty()) drained.add(pq.poll());
System.out.println(drained);
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
1 [1, 2, 3, 5]
```
**Why:** `PriorityQueue` is a min-heap by default, so `peek()` returns `1`. Repeated `poll()` extracts elements in ascending sorted order (whereas `pq.toString()` or `iterator()` would *not* be sorted).

</details>

---

## Snippet 13: `Arrays.binarySearch` Missing Key Encoding
```java
// Snippet 13: Arrays.binarySearch negative insertion point
int[] a = {10, 20, 30, 40};
int idx = Arrays.binarySearch(a, 25);
int ins = ~idx;
System.out.println(idx + " " + ins);
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
-3 2
```
**Why:** `25` is not in `a`; its insertion point is index `2` (between `20` and `30`). `Arrays.binarySearch` returns `-(insertionPoint) - 1 = -3`. Bitwise complement `~(-3)` recovers `2`.

</details>

---

## Snippet 14: `String` Constant Folding vs Runtime Concatenation
```java
// Snippet 14: String pool, compile-time folding, and intern()
String s1 = "java";
String s2 = "ja" + "va";
String part = "va";
String s3 = "ja" + part;
System.out.println((s1 == s2) + " " + (s1 == s3) + " " + (s1 == s3.intern()));
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
true false true
```
**Why:** `"ja" + "va"` is a compile-time constant expression folded to `"java"` in the string pool (`s1 == s2` is `true`). `"ja" + part` is evaluated at runtime, creating a new `String` object on the heap (`s1 == s3` is `false`). Calling `s3.intern()` returns the pooled `"java"` reference (`true`).

</details>

---

## Snippet 15: `HashMap` vs `ConcurrentHashMap` `null` Keys
```java
// Snippet 15: null key handling in HashMap vs ConcurrentHashMap
Map<String, String> hm = new HashMap<>();
hm.put(null, "ok");
System.out.print(hm.get(null) + " ");
Map<String, String> chm = new ConcurrentHashMap<>();
try {
    chm.put(null, "fail");
} catch (NullPointerException e) {
    System.out.println("NPE");
}
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
ok NPE
```
**Why:** `HashMap` allows one `null` key (hashed to bucket `0`). `ConcurrentHashMap` forbids both `null` keys and `null` values, immediately throwing `NullPointerException`.

</details>

---

## Snippet 16: `IdentityHashMap` Reference Equality
```java
// Snippet 16: IdentityHashMap uses == instead of equals()
String k1 = new String("key");
String k2 = new String("key");
Map<String, Integer> idMap = new IdentityHashMap<>();
idMap.put(k1, 1);
idMap.put(k2, 2);
System.out.println(idMap.size() + " " + idMap.get("key"));
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
2 null
```
**Why:** `k1`, `k2`, and the pooled literal `"key"` are three distinct `String` instances (`k1 != k2 != "key"`). `IdentityHashMap` uses reference equality (`==`), so `k1` and `k2` are stored as 2 separate entries, and `get("key")` finds neither (`null`).

</details>

---

## Snippet 17: `TreeMap` `NavigableMap` Boundary Methods
```java
// Snippet 17: TreeMap lowerKey, floorKey, ceilingKey, higherKey
TreeMap<Integer, String> tm = new TreeMap<>();
tm.put(10, "A");
tm.put(20, "B");
tm.put(30, "C");
System.out.println(tm.lowerKey(20) + " " + tm.floorKey(20) + " " + tm.ceilingKey(25) + " " + tm.higherKey(30));
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
10 20 30 null
```
**Why:** `lowerKey(20)` is strictly `< 20` (`10`), `floorKey(20)` is `<= 20` (`20`), `ceilingKey(25)` is `>= 25` (`30`), and `higherKey(30)` is strictly `> 30` (`null`).

</details>

---

## Snippet 18: `SequencedCollection.reversed()` Live View `(Java 21+)`
```java
// Snippet 18: (Java 21+) SequencedCollection reversed() is a backed view
List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
List<Integer> rev = list.reversed(); // Java 21+
rev.addFirst(99);                    // Java 21+
System.out.println(list + " " + rev);
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
[1, 2, 3, 99] [99, 3, 2, 1]
```
**Why:** In **(Java 21+)**, `list.reversed()` returns a **live reversed view** backed by `list` (not a copy). Calling `rev.addFirst(99)` appends `99` to the **end** of `list`.
*(Java 17 alternative: `list.add(99)` directly, or create a separate reversed copy with `var rev = new ArrayList<>(list); Collections.reverse(rev);`.)*

</details>

---

## Snippet 19: `Integer.MIN_VALUE` & `Integer.compare`
```java
// Snippet 19: Math.abs(Integer.MIN_VALUE) overflow vs Integer.compare
int min = Integer.MIN_VALUE;
System.out.println((Math.abs(min) < 0) + " " + Integer.compare(min, 1));
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
true -1
```
**Why:** In two's-complement 32-bit `int`, `-Integer.MIN_VALUE` overflows back to `Integer.MIN_VALUE` (`-2147483648 < 0` is `true`!). Meanwhile, `Integer.compare(min, 1)` safely returns `-1` without subtraction overflow.

</details>

---

## Snippet 20: `EnumSet` Iteration Order
```java
// Snippet 20: EnumSet always iterates in enum declaration order
enum Color { RED, GREEN, BLUE }
EnumSet<Color> set = EnumSet.of(Color.BLUE, Color.RED);
System.out.println(set);
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
[RED, BLUE]
```
**Why:** Regardless of the order passed to `EnumSet.of(...)`, `EnumSet` stores bits indexed by `ordinal()` and always iterates in **enum declaration order** (`RED`, then `GREEN`, then `BLUE`).

</details>

---

## Snippet 21: `BitSet.cardinality()` vs `BitSet.length()`
```java
// Snippet 21: BitSet cardinality (set bits) vs logical length (highest set bit + 1)
BitSet bs = new BitSet();
bs.set(1);
bs.set(4);
bs.set(4);
System.out.println(bs.cardinality() + " " + bs.length());
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
2 5
```
**Why:** `cardinality()` counts the number of `true` bits (`1` and `4` $\to$ `2`). `length()` returns the "logical size": `highestSetBitIndex + 1` (`4 + 1 = 5`).

</details>

---

## Snippet 22: `CopyOnWriteArrayList` Snapshot Iterator
```java
// Snippet 22: CopyOnWriteArrayList iterator sees snapshot at creation time
CopyOnWriteArrayList<Integer> list = new CopyOnWriteArrayList<>(List.of(1, 2));
Iterator<Integer> it = list.iterator();
list.add(3);
List<Integer> seen = new ArrayList<>();
while (it.hasNext()) seen.add(it.next());
System.out.println(seen + " " + list);
```
<details>
<summary>Answer &amp; Output</summary>

**Output:**
```text
[1, 2] [1, 2, 3]
```
**Why:** `CopyOnWriteArrayList.iterator()` captures a reference to the backing array at the moment the iterator is created. `list.add(3)` copies into a new array, so `it` finishes iterating `[1, 2]` without throwing `ConcurrentModificationException` and without seeing `3`.

</details>

---

**Navigation:** [<- Previous](./03-design-and-tradeoff-questions.md) | [Module Index](./README.md) | [Next ->](../22-mock-interviews-and-problem-sets/README.md)
