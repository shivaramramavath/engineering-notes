# Equality and Hashing in OOP

> **Summary:** Reference equality checks whether two variables point to the same object in memory, whereas value equality checks whether two objects are logically equivalent—and any class overriding equality must also maintain the `equals`/`hashCode` contract for hash-based collections.

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Intermediate |
| **Prerequisites** | [11 - Immutability](./11-immutability.md) |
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
- **Reference (Identity) Equality:** Checks if two references point to the **exact same object** at the same memory address (`a == b` in Java for objects; `a is b` in Python; `a === b` in JS).
- **Value (Structural/Logical) Equality:** Checks if two distinct instances represent the **same logical value** (`a.equals(b)` in Java; `a == b` in Python/C++).
- **Hashing (`hashCode()` / `__hash__()`):** Maps an object to an integer bucket index for $O(1)$ average-time lookup in hash tables (`HashMap`, `HashSet`, Python `dict`/`set`).

---

## 2. Why It Exists
By default, `Object.equals()` in Java (and `object.__eq__` in Python) compares **memory identity**. That breaks value objects:
- `new Money(10, "USD").equals(new Money(10, "USD"))` would return `false`!
- `map.get(new UserId("u1"))` would return `null` even though you inserted `new UserId("u1")`.

Overriding equality and hashing lets domain value objects work naturally in collections, caches, and assertions.

---

## 3. Intuition & Analogy
Think of a **library book catalog**:
- **Hash Code = Library Shelf / Section (Dewey Decimal):** Quickly narrows down *which shelf* to look on (`hashCode() % numBuckets`). Two different books can land on the same shelf (**hash collision**), which is fine!
- **Equals = Checking the Exact Title & ISBN:** Once you walk to that shelf, you check each book on the shelf with `.equals()` to find the exact match.
- **Why the Contract Matters:** If two books have the *same* ISBN (`a.equals(b) == true`) but different shelf numbers (`a.hashCode() != b.hashCode()`), you will look on the wrong shelf and falsely conclude the book isn't in the library!

---

## 4. How It Works
```mermaid
flowchart TD
    Q["hashMap.get(key)"] --> H["1. Compute key.hashCode()"]
    H --> B["2. Jump to bucket[hash % capacity]"]
    B --> L{"3. Bucket empty?"}
    L -->|"Yes"| N["Return null (not found)"]
    L -->|"No"| E["4. Scan bucket entries: check (e.hash == hash && e.key.equals(key))"]
    E -->|"Match found"| F["Return e.value"]
    E -->|"No match in bucket"| N
```

### The `equals()` Contract (5 Mathematical Properties)
1. **Reflexive:** `x.equals(x)` must be `true`.
2. **Symmetric:** `x.equals(y)` $\iff$ `y.equals(x)`.
3. **Transitive:** If `x.equals(y)` and `y.equals(z)`, then `x.equals(z)`.
4. **Consistent:** Repeated calls return the same result unless state changes.
5. **Non-null:** `x.equals(null)` must return `false` (never throw `NullPointerException`).

### The `equals()`–`hashCode()` Contract
- **Mandatory:** If `a.equals(b) == true`, then `a.hashCode() == b.hashCode()` **must** be `true`.
- **Not required in reverse:** If `a.hashCode() == b.hashCode()`, `a.equals(b)` may be `false` (a **hash collision**).
- *(In Python, defining `__eq__` without `__hash__` automatically sets `__hash__ = None`, making the class unhashable so you can't silently break `dict`/`set`!)*

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Reference Equality** | Comparing object identities/memory addresses (`==` in Java, `is` in Python). |
| **Value Equality** | Comparing logical state/fields (`equals()` in Java, `==` in Python). |
| **Hash Collision** | Two non-equal objects producing the same hash code and landing in the same bucket. |
| **Symmetry Violation** | Bug where `a.equals(b)` is `true` but `b.equals(a)` is `false` (often caused by naive `instanceof` in inheritance). |
| **Unhashable Type** | A mutable type (like Python `list` or `dict`) whose `__hash__` is `None` because its hash would change upon mutation. |

---

## 6. Worked Example / Numerical
Trace what goes wrong when overriding `equals()` **without** overriding `hashCode()` in Java:

```java
class Point {
    final int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Point p)) return false;
        return x == p.x && y == p.y;
    }
    // BUG: forgot to override hashCode()!
}
```

**Trace:**
```java
Point p1 = new Point(3, 4);
Point p2 = new Point(3, 4);
p1.equals(p2); // true!

Set<Point> set = new HashSet<>();
set.add(p1);   // Suppose Object.hashCode() for p1 is 1001 -> bucket 1
set.contains(p2); // Object.hashCode() for p2 is 2007 -> bucket 7 -> FALSE!
```
Even though `p1.equals(p2)` is `true`, `HashSet` looks in bucket `7`, never even calls `equals()`, and returns `false`!
**Fix:**
```java
@Override
public int hashCode() {
    return Objects.hash(x, y); // Both p1 and p2 produce the exact same hash!
}
```

---

## 7. Advantages, Disadvantages & Trade-Offs
| Choice | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Identity Equality (Default)** | $O(1)$ pointer comparison; never breaks if fields mutate; right for Entities (`Thread`, `Socket`). | Two distinct instances with identical data aren't equal. |
| **Value Equality (`equals` + `hashCode`)** | Natural semantics for Value Objects (`Money`, `Point`, `String`); works in `Set`/`Map`. | Must be kept in sync when fields are added; hard to preserve symmetry across subclassing; unsafe if key fields mutate. |
| **Java `record` / Python `@dataclass`** | Auto-generates correct `equals`, `hashCode`, and `toString` from components. | Includes all fields (cannot exclude transient/cached fields without overriding). |

---

## 8. Comparison Table
| Language | Identity Equality Operator | Value Equality Operator/Method | Hashing Method |
| :--- | :--- | :--- | :--- |
| **Java** | `==` (on object refs) | `.equals(Object o)` | `hashCode()` |
| **Python** | `is` | `==` (calls `__eq__`) | `__hash__()` |
| **C#** | `Object.ReferenceEquals(a, b)` | `.Equals(object)` / overloaded `==` | `GetHashCode()` |
| **JavaScript** | `===` (for objects: ref equality) | No built-in deep equality (custom or `JSON`/library) | `Map`/`Set` use SameValueZero (ref equality for objects) |
| **C++** | `&a == &b` (address comparison) | `operator==` | `std::hash<T>` specialization |

---

## 9. Real-World Usage
- **Caching & Deduplication:** `HashMap<CacheKey, Response>` and `HashSet<UserId>` rely entirely on consistent `equals` and `hashCode` to avoid duplicate work or missed cache hits.
- **Domain-Driven Design (DDD):** Distinguishes **Entities** (equal by unique `id`, e.g., `Order`) from **Value Objects** (equal by all attributes, e.g., `Address`, `Money`).
- **ORMs (Hibernate/JPA):** Careful `equals`/`hashCode` implementation (often using business key or `getClass()` check) is critical because proxy subclasses and transient `null` IDs can break `Set` membership.

---

## 10. Common Misconceptions
1. **"If `a.hashCode() == b.hashCode()`, then `a.equals(b)` must be `true`."**
   False. Different objects can have the same hash code (**hash collision**)—remember the Pigeonhole Principle: infinitely many possible `String`s map to $2^{32}$ `int` hash codes!
2. **"Always use `return 1;` as `hashCode()` to be safe."**
   Technically legal, practically catastrophic: every object lands in the exact same bucket, degrading `HashMap` from $O(1)$ to $O(N)$ linked-list/tree scans!
3. **"Comparing `String`s with `==` in Java works fine."**
   False. `==` compares reference identity; `new String("hi") == new String("hi")` is `false`. Always use `.equals()`.
4. **"You can easily override `equals()` in a subclass adding a new field while keeping `super.equals()` symmetric."**
   False! If `Point(1, 2).equals(ColorPoint(1, 2, RED))` is `true` (via `instanceof Point`), then `ColorPoint.equals(Point)` returning `false` breaks **symmetry**! Effective Java Item 10 recommends **composition over inheritance** (`ColorPoint` *has a* `Point` and `Color`) or `getClass() == o.getClass()` if subtype equality isn't needed.

---

## 11. Quick Revision
- **Reference equality** = same memory object (`==` in Java, `is` in Python); **Value equality** = same logical state (`equals()` in Java, `==` in Python).
- `equals()` must be **reflexive, symmetric, transitive, consistent, and non-null**.
- **Hash contract:** `a.equals(b)` $\implies$ `a.hashCode() == b.hashCode()`. Equal objects *must* have equal hash codes; equal hash codes do *not* imply equal objects.
- Always use the **exact same fields** in `equals()` and `hashCode()`, and keep them **immutable** if used as `Map`/`Set` keys.
- Use `getClass()` or `final` classes (or Java `record`) to avoid `equals()` symmetry/transitivity bugs with inheritance.
- **1-Minute Spoken Interview Answer:** "Reference equality checks whether two variables point to the exact same object in memory, like `==` on Java objects or `is` in Python, whereas value equality checks whether two objects represent the same logical state, like `.equals()` in Java or `==` in Python. Whenever you override `equals`, you must also override `hashCode` using the same fields so that equal objects always produce equal hash codes. Otherwise, hash-based collections like `HashMap` and `HashSet` will look in the wrong bucket and fail to find equal keys. Also, keys in hash collections should be immutable, because mutating a field after insertion strands the entry in the wrong bucket."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between `==` and `.equals()` in Java?</summary>

- **Concise Answer (2–5 sentences):** For primitives (`int`, `boolean`), `==` compares values. For object references, `==` checks **reference equality** (whether both variables point to the exact same heap object), whereas `.equals()` checks **value equality** (logical equivalence, if overridden; otherwise `Object.equals()` defaults to `==`).
- **Go Deeper:** In Python, the roles are reversed in syntax: `==` calls `__eq__()` (value equality), while `is` checks reference identity.
- **Likely Follow-Up:** *Why does `Integer.valueOf(100) == Integer.valueOf(100)` return `true` while `1000 == 1000` returns `false`?* Java caches `Integer` objects in `[-128, 127]` (`IntegerCache`), so `100` reuses the same cached object while `1000` allocates two distinct `Integer` instances! Always use `.equals()` on boxed wrappers.
- **Common Trap:** Using `==` to compare `String` or `Integer` objects.
</details>

<details>
<summary>2. [Basic] State the `equals()` and `hashCode()` contract and why it matters.</summary>

- **Concise Answer (2–5 sentences):** If `a.equals(b)` is `true`, then `a.hashCode()` must equal `b.hashCode()`. However, two unequal objects are allowed to have the same `hashCode()` (a collision). Violating this contract breaks `HashMap`, `HashSet`, and `Hashtable`, because they use `hashCode()` to pick a bucket before calling `equals()`.
- **Go Deeper:** Also, `hashCode()` must remain consistent across calls as long as fields used in `equals()` don't change.
- **Likely Follow-Up:** *What happens if you override `equals()` without `hashCode()`?* Two logically equal objects can get different default identity hash codes, causing `HashSet.contains()` and `HashMap.get()` to miss existing keys.
- **Common Trap:** Thinking `a.hashCode() == b.hashCode()` implies `a.equals(b)` is `true`.
</details>

<details>
<summary>3. [Basic] Why must `hashCode()` not use fields that aren't checked in `equals()`?</summary>

- **Concise Answer (2–5 sentences):** If `hashCode()` includes an extra field (say `createdAt`) that `equals()` ignores, two objects with the same `id` would be `equals() == true` yet have *different* `hashCode()` values, violating the contract and breaking hash collections.
- **Go Deeper:** The reverse is technically allowed (`hashCode()` using a *subset* of `equals()` fields, e.g., only `id`), though using the exact same fields gives better hash distribution.
- **Likely Follow-Up:** *What if `equals()` checks `Objects.equals(a, b)`?* Then `hashCode()` should use `Objects.hash(a, b)` (or `31 * hashA + hashB`).
- **Common Trap:** Generating `hashCode()` over all fields while `equals()` only compares `id`.
</details>

<details>
<summary>4. [Intermediate] Why does Java's `Objects.hash()` / standard `hashCode()` multiply by `31`?</summary>

- **Concise Answer (2–5 sentences):** `31` is an odd prime, which helps distribute bits evenly across hash buckets and reduces collisions when combining multiple fields (`31 * result + fieldHash`). Additionally, `31 * x` can be optimized by the compiler/JVM into a fast bit-shift and subtraction: `(x << 5) - x`.
- **Go Deeper:** Multiplying by an even number (like 32) would shift bits left and lose high-order information on overflow, increasing collisions.
- **Likely Follow-Up:** *What is the downside of `Objects.hash(a, b)` in hot loops?* `Objects.hash(Object... values)` allocates a varargs `Object[]` array and boxes primitives; performance-critical code computes `31 * a + b` directly.
- **Common Trap:** Thinking `31` is a magic requirement of the JVM rather than a well-chosen odd prime.
</details>

<details>
<summary>5. [Intermediate] How does Python handle `__eq__` and `__hash__`?</summary>

- **Concise Answer (2–5 sentences):** In Python, if a class defines `__eq__` without defining `__hash__`, Python automatically sets `__hash__ = None`, making instances unhashable (raising `TypeError: unhashable type` if added to a `set` or `dict`). This prevents the classic Java bug of silently breaking hash tables when overriding equality.
- **Go Deeper:** Built-in mutable containers (`list`, `dict`, `set`) are unhashable for this exact reason. Immutable `@dataclass(frozen=True)` automatically generates both `__eq__` and `__hash__`.
- **Likely Follow-Up:** *What happens if you force `__hash__` on a mutable Python class?* Mutating the object after inserting it into a `set` strands it in the wrong bucket, just like in Java.
- **Common Trap:** Assuming Python's `==` is always identity or forgetting that overriding `__eq__` disables `__hash__`.
</details>

<details>
<summary>6. [Intermediate] How does Java `HashMap` handle hash collisions?</summary>

- **Concise Answer (2–5 sentences):** When two keys have the same `hashCode()` (or map to the same bucket index), `HashMap` stores them in a linked list inside that bucket and uses `.equals()` to distinguish them. In Java 8+, if a single bucket's chain exceeds 8 entries (and table capacity is $\ge 64$), `HashMap` **treeifies** the bucket into a balanced Red-Black tree, bounding worst-case lookup to $O(\log N)$ instead of $O(N)$.
- **Go Deeper:** Treeification protects against hash-flooding Denial-of-Service attacks where an attacker sends thousands of colliding keys.
- **Likely Follow-Up:** *What happens if the key doesn't implement `Comparable` during treeification?* `HashMap` falls back to `System.identityHashCode` tie-breaking.
- **Common Trap:** Claiming `HashMap` lookup is *always* $O(1)$ worst-case without mentioning collisions.
</details>

<details>
<summary>7. [Advanced] Why is it impossible to add a value field in a subclass and keep `equals()` both symmetric and transitive across parent/child?</summary>

- **Concise Answer (2–5 sentences):** Suppose `Point(x, y)` and `ColorPoint(x, y, color)` extends `Point`. If `ColorPoint.equals(Point)` ignores `color` to stay symmetric with `Point.equals(ColorPoint)`, then `ColorPoint(1,2,RED).equals(Point(1,2))` is `true` and `Point(1,2).equals(ColorPoint(1,2,BLUE))` is `true`, yet `ColorPoint(1,2,RED).equals(ColorPoint(1,2,BLUE))` is `false`—violating **transitivity**!
- **Go Deeper:** This is a fundamental result in OOP (Effective Java Item 10). The two clean solutions are: (1) use `getClass() == o.getClass()` (so `ColorPoint` never equals `Point`), or (2) **favor composition over inheritance** (`ColorPoint` holds a `Point` field and a `Color` field, rather than extending `Point`).
- **Likely Follow-Up:** *When does `instanceof` in `equals()` still work with inheritance?* Only when subclasses add *behavior* without adding new value-equality state (or when the parent class is `final`/abstract with `equals` marked `final`).
- **Common Trap:** Writing `instanceof` in `equals()` on non-final classes with subclass state.
</details>

<details>
<summary>8. [Advanced] What is `System.identityHashCode(obj)` vs. `obj.hashCode()`?</summary>

- **Concise Answer (2–5 sentences):** `obj.hashCode()` invokes the class's possibly overridden hash method (based on logical state), whereas `System.identityHashCode(obj)` always returns the JVM's default identity-based hash code (the same value `Object.hashCode()` would return), ignoring any override.
- **Go Deeper:** `IdentityHashMap` uses `System.identityHashCode` and `==` instead of `hashCode()` and `.equals()`, which is useful for object-graph traversal (like serialization or deep-cloning) where you must distinguish two distinct instances that happen to have equal values.
- **Likely Follow-Up:** *Does `Object.hashCode()` return the raw memory address?* Not necessarily—because generational GCs move objects in memory, HotSpot typically generates a pseudo-random/thread-local number once and caches it in the object header!
- **Common Trap:** Claiming `Object.hashCode()` is literally the object's live RAM address.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Predict the output of this Java snippet:
```java
Integer a = 100, b = 100;
Integer c = 200, d = 200;
System.out.println((a == b) + " " + (c == d) + " " + c.equals(d));
```

<details>
<summary>Solution</summary>

Output: `true false true`
- `a == b` is `true` because `Integer` caches values in `[-128, 127]`.
- `c == d` is `false` because `200` is outside the cache, creating two distinct `Integer` objects.
- `c.equals(d)` is `true` because `Integer.equals` compares the underlying `int` values.
</details>

**Problem 2:** Fix the `equals()` and `hashCode()` implementation for a `User` class where two `User`s are equal if their `id` (a `String`) is equal:
```java
class User {
    private final String id;
    private String displayName;
    User(String id, String displayName) { this.id = id; this.displayName = displayName; }
}
```

<details>
<summary>Solution</summary>

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (o == null || getClass() != o.getClass()) return false;
    User user = (User) o;
    return Objects.equals(id, user.id);
}

@Override
public int hashCode() {
    return Objects.hash(id); // uses id only, matching equals()!
}
```
</details>

---

## 14. Further Reading
- [Oracle Java Docs — `Object.equals()` and `Object.hashCode()`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object))
- [Python Official Docs — Data Model (`__eq__` and `__hash__`)](https://docs.python.org/3/reference/datamodel.html#object.__hash__)
- [MDN — Equality comparisons and sameness in JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness)

---
**Navigation:** [Previous: Immutability](./11-immutability.md) | [Module Index](./README.md) | [Next: Design Principles & Link to 08-SOLID-Design-Patterns](./13-design-principles-link-to-08.md)
