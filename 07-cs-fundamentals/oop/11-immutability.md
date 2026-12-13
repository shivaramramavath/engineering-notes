# Immutability

> **Summary:** An immutable object is an object whose internal state cannot be modified after construction; any "modification" returns a new instance rather than mutating the original.

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Intermediate |
| **Prerequisites** | [10 - Generics (Parametric Polymorphism)](./10-generics-concept.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–20 min |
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
An **immutable class** guarantees that once an instance is constructed, its observable state **never changes** for its entire lifetime.
To make a class truly immutable in OOP (e.g., Java):
1. Declare the class `final` (or use private constructors + static factories) so subclasses cannot override methods to fake mutability.
2. Make all fields `private` and `final`.
3. Provide **no setter/mutator methods**.
4. Perform **defensive copying** for any mutable inputs in the constructor and any mutable fields returned by getters.

---

## 2. Why It Exists
Mutable objects shared across functions or threads are a major source of bugs:
1. **Race Conditions:** Two threads reading/writing the same mutable object corrupt state without locks.
2. **Spooky Action at a Distance:** Passing a mutable `Date` or `List` into another module lets that module mutate your object unexpectedly.
3. **Broken Hash Collections:** Mutating an object after inserting it as a `HashMap` key or `HashSet` element changes its `hashCode`, making it permanently lost inside the map!

Immutability eliminates all three classes of bugs by design.

---

## 3. Intuition & Analogy
Think of **printed currency ($20 bill)** vs. a **whiteboard**:
- **Mutable object = Whiteboard:** Anyone with a marker can erase `$20` and write `$50`. If two people read/write it simultaneously, you get chaos.
- **Immutable object = Printed $20 Bill:** You cannot change a `$20` bill into a `$25` bill by scribbling on it. To "add $5," you exchange it for a `$20` and a `$5` (a new value). Every person holding a `$20` bill knows its value will never silently change behind their back.

---

## 4. How It Works
```mermaid
flowchart LR
    C["Caller passes mutable List&lt;String&gt; tags"] -->|"1. Defensive copy in constructor"| I["Immutable Post { final title; final List copy }"]
    C -->|"2. Caller mutates original tags.add('hack')"| O["Original caller list changes"]
    I -->|"3. Post.getTags() returns unmodifiable view / copy"| R["Post's internal state remains intact"]
```

When an operation needs a "modified" version of an immutable object (like `LocalDate.plusDays(1)` or `String.toUpperCase()`), it leaves the original object untouched and returns a **new instance** with the updated state.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Immutable Object** | An object whose state cannot change after construction. |
| **Shallow Immutability** | Locking only top-level fields (`final List<T> items`), while the referenced object itself remains mutable. |
| **Deep Immutability** | Ensuring the object and *all* objects reachable from its fields are also immutable. |
| **Defensive Copy** | Copying a mutable parameter in a constructor (or return value in a getter) so external mutations cannot affect internal state. |
| **Structural Sharing** | Persistent data structure technique (e.g., Clojure, Scala) that reuses unchanged tree nodes when creating a new immutable version. |
| **Value Object** | A small immutable object representing a value (`Money`, `Point`, `LocalDate`) compared by state rather than identity. |

---

## 6. Worked Example / Numerical
Compare a **broken "immutable" class** vs. a **truly immutable class** in Java:

```java
// BROKEN: Looks immutable, but leaks mutable Date and List!
final class BrokenEvent {
    private final String name;
    private final Date date; // java.util.Date is MUTABLE!

    BrokenEvent(String name, Date date) {
        this.name = name;
        this.date = date; // Bug 1: no defensive copy
    }
    Date getDate() { return date; } // Bug 2: returns internal mutable ref
}
// Exploit:
// Date d = new Date();
// BrokenEvent e = new BrokenEvent("Launch", d);
// d.setTime(0);              // Mutates e's internal state!
// e.getDate().setTime(999);  // Mutates e's internal state!
```

Now the **truly immutable** version:

```java
final class SafeEvent {
    private final String name;
    private final Date date; // Better yet: use immutable java.time.Instant!

    SafeEvent(String name, Date date) {
        this.name = name;
        this.date = new Date(date.getTime()); // Defensive copy IN
    }

    String getName() { return name; } // String is already immutable

    Date getDate() {
        return new Date(date.getTime()); // Defensive copy OUT
    }
}
```
Even if the caller mutates `d` before or after, `SafeEvent.getDate()` always returns the original timestamp.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Thread Safety** | Inherently thread-safe; no locks or `synchronized` needed. | High-frequency mutations (e.g., `String` concatenation in a loop) allocate many short-lived objects. |
| **Correctness** | Invariants checked once in constructor; safe as `HashMap`/`HashSet` keys; safe caching of `hashCode`. | Requires builders or `withX()` copy methods when objects have many fields. |
| **Memory** | Safe to share/intern instances across the app (Flyweight). | Deep defensive copying of large collections can be costly (use immutable collections like `List.copyOf()`). |

---

## 8. Comparison Table
| Language Construct | Guarantees Deep Immutability? | Notes |
| :--- | :--- | :--- |
| **Java `final` variable** | No | Locks variable reassignment only; use `record` + `List.copyOf()` for immutable data. |
| **Java `record`** | Shallowly yes | Generates `private final` fields + no setters; still needs defensive copy for mutable fields like `Date`/`List`. |
| **JavaScript `const` / `Object.freeze()`** | `const`: No; `Object.freeze`: Shallow | `Object.freeze()` only freezes top-level properties; nested objects stay mutable unless frozen recursively. |
| **Python `tuple` / `@dataclass(frozen=True)`** | Shallowly yes | `tuple` cannot be rebound, but a `tuple` containing a `list` (`([1, 2],)`) still allows `t[0].append(3)`. |
| **C++ `const` object** | Enforces `const` methods | Prevents calling non-`const` methods; `mutable` keyword can still bypass for caches. |

---

## 9. Real-World Usage
- **`java.lang.String`, `java.time.*` (`LocalDate`, `Instant`), `BigDecimal`:** Core JDK value types are immutable, making them safe across threads, caches, and map keys.
- **Redux / React State Management:** State updates return new immutable objects so UI frameworks can detect changes via fast reference comparison (`prev !== next`).
- **Java `record` / Kotlin `data class` (`val`) / Python `@dataclass(frozen=True)`:** Modern languages provide first-class syntax for immutable value objects.

---

## 10. Common Misconceptions
1. **"Making all fields `private final` is enough for immutability."**
   False. If a `final` field points to a mutable object (`ArrayList`, `Date`, `int[]`), callers can mutate it unless you make defensive copies or use immutable types (`List.copyOf()`).
2. **"Creating new objects on every change is always too slow."**
   Often false. Modern generational GCs (JVM, V8) reclaim short-lived Young Gen objects in nanoseconds, and immutable objects avoid lock contention and defensive copying. Only tight loops (like `s += char` 100,000 times) need a mutable builder (`StringBuilder`).
3. **"JavaScript `Object.freeze(obj)` makes an entire nested JSON object immutable."**
   False. `Object.freeze` is **shallow**—nested objects inside `obj` can still be mutated.

---

## 11. Quick Revision
- **Immutable object:** State cannot change after construction; updates return a new instance.
- **4 rules in Java:** `final` class, `private final` fields, no setters, **defensive copies** for mutable inputs/outputs.
- **Benefits:** Inherently thread-safe, safe as `HashMap`/`HashSet` keys, failure-atomic (never left half-mutated), easy to reason about.
- **Shallow vs. Deep:** `final`, `const`, `record`, and `Object.freeze` are shallow unless nested fields are also immutable.
- Use mutable builders (`StringBuilder`) only during localized construction, then freeze into an immutable result.
- **1-Minute Spoken Interview Answer:** "An immutable object is one whose state cannot change after it is constructed—any operation that appears to modify it returns a new instance instead. To build one properly, you make the class `final` (so subclasses can't add mutators), mark all fields `private final`, omit setters, and defensively copy any mutable inputs or outputs. Immutability is prized in OOP because immutable objects are inherently thread-safe without locks, never corrupt `HashMap` keys, and eliminate unexpected side effects when shared across modules—with the trade-off of extra allocations during heavy incremental updates, which builders like `StringBuilder` solve."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the steps to create an immutable class in Java?</summary>

- **Concise Answer (2–5 sentences):** Make the class `final` (or use private constructors + static factories) so it cannot be subclassed, make all fields `private` and `final`, provide no setter methods, and perform defensive copying on any mutable objects passed into the constructor or returned by getters.
- **Go Deeper:** Using already-immutable types inside your class (like `String`, `Instant`, `List.copyOf()`) avoids repeated defensive copying in getters.
- **Likely Follow-Up:** *Why must the class be `final`?* If a class isn't `final`, a subclass could override a getter to return changing values or add mutable fields, breaking the caller's assumption of immutability.
- **Common Trap:** Forgetting defensive copies for mutable fields like `Date`, `List`, or arrays.
</details>

<details>
<summary>2. [Basic] Why is immutability important for thread safety?</summary>

- **Concise Answer (2–5 sentences):** Race conditions occur only when multiple threads share **mutable** state without synchronization. Because an immutable object's state never changes after construction, any number of threads can read it concurrently with zero locks, zero `synchronized` blocks, and zero risk of torn reads or inconsistent invariants.
- **Go Deeper:** In Java, `final` fields also carry JMM initialization-safety guarantees, ensuring threads see fully constructed field values as long as `this` didn't escape the constructor.
- **Likely Follow-Up:** *Are immutable objects free of all concurrency issues?* Almost—you still need safe publication (e.g., assigning the reference to a `volatile` or `final` field, or passing via a concurrent queue) if swapping between immutable snapshots.
- **Common Trap:** Thinking you still need `synchronized` getters on an immutable class.
</details>

<details>
<summary>3. [Basic] Why shouldn't you concatenate Strings with `+` in a large loop?</summary>

- **Concise Answer (2–5 sentences):** Because `String` is immutable, every `s = s + item` allocates a brand-new `String` and copies all previous characters, turning an $O(N)$ loop into $O(N^2)$ time and memory allocations. Use a mutable `StringBuilder` inside the loop and call `.toString()` once at the end.
- **Go Deeper:** Note that single-line concatenation (`"a" + b + "c"`) is automatically optimized by the Java compiler into `StringBuilder` / `invokedynamic`, whereas loop concatenation cannot always be hoisted.
- **Likely Follow-Up:** *What is the difference between `StringBuilder` and `StringBuffer`?* `StringBuffer` is synchronized (thread-safe, slower); `StringBuilder` is unsynchronized and preferred for local single-threaded building.
- **Common Trap:** Thinking `String` immutability means you can never build strings efficiently.
</details>

<details>
<summary>4. [Intermediate] What happens if you use a mutable object as a `HashMap` key and mutate it after `put()`?</summary>

- **Concise Answer (2–5 sentences):** Mutating a key after inserting it into a `HashMap` or `HashSet` changes its `hashCode()` (and `equals()`). The map still stores the entry in the *old* hash bucket, so future `get(key)` or `remove(key)` calls hash to the *new* bucket and fail to find it—effectively losing the entry and leaking memory.
- **Go Deeper:** This is a primary reason `String`, `Integer`, and `UUID` are immutable and widely used as map keys.
- **Likely Follow-Up:** *Can you use a Java `record` as a `HashMap` key?* Yes, as long as its components are immutable (e.g., `record Point(int x, int y) {}`), because `record` auto-generates value-based `equals` and `hashCode`.
- **Common Trap:** Assuming `HashMap` automatically re-indexes entries when a key object mutates.
</details>

<details>
<summary>5. [Intermediate] Explain the difference between shallow immutability and deep immutability.</summary>

- **Concise Answer (2–5 sentences):** Shallow immutability prevents reassigning an object's top-level fields (like `final List<Item> items` or JavaScript's `Object.freeze()`), but nested mutable objects can still be changed (`items.add(x)`). Deep immutability guarantees that the object and every object reachable through its fields are also immutable.
- **Go Deeper:** In Java, `Collections.unmodifiableList(list)` is only an unmodifiable *view*—if someone still holds a reference to the underlying `list`, mutations show through! `List.copyOf(list)` creates a truly unmodifiable snapshot copy.
- **Likely Follow-Up:** *Does Java's `record` guarantee deep immutability?* No—if a `record` holds a `List` or `int[]`, callers can mutate that `List` or array unless the compact constructor copies it via `List.copyOf()`.
- **Common Trap:** Confusing `Collections.unmodifiableList()` (a wrapper view) with an immutable copy.
</details>

<details>
<summary>6. [Advanced] What is "Failure Atomicity," and how does immutability provide it?</summary>

- **Concise Answer (2–5 sentences):** Failure atomicity means that if a method throws an exception, the object remains in the exact valid state it was in before the call. Immutable objects have failure atomicity for free: because they never mutate in place, a failed operation simply aborts before returning a new instance, never leaving an object half-updated.
- **Go Deeper:** Mutable objects must carefully validate all preconditions *before* mutating any field to achieve failure atomicity.
- **Likely Follow-Up:** *How do you mutate a complex immutable object ergonomically?* Using the **Wither pattern** (`date.withYear(2027)`) or `toBuilder()` (`user.toBuilder().email("new").build()`).
- **Common Trap:** Ignoring partial-mutation bugs when exceptions occur mid-method on mutable objects.
</details>

<details>
<summary>7. [Advanced] How do persistent (immutable) data structures avoid $O(N)$ copying on every update?</summary>

- **Concise Answer (2–5 sentences):** Persistent data structures use **structural sharing** (typically balanced trees or HAMTs with 32-way branching). When you insert or update one element, only the nodes along the path from the root to that leaf ($\log_{32} N$ nodes) are copied, while the rest of the tree is shared safely with the previous version because nothing is ever mutated.
- **Go Deeper:** This gives immutable collections near-$O(1)$ updates (e.g., $\log_{32}(1{,}000{,}000) = 4$ node copies) and powers languages like Clojure, Scala, and libraries like Immer/Immutable.js.
- **Likely Follow-Up:** *Why is structural sharing safe without locks?* Because shared subtrees are strictly immutable—neither the old version nor the new version can ever alter them.
- **Common Trap:** Assuming every immutable collection must copy all $N$ elements on every update.
</details>

<details>
<summary>8. [Advanced] What is String Interning, and how does it depend on immutability?</summary>

- **Concise Answer (2–5 sentences):** String Interning stores a single shared copy of each distinct string literal in a pool (e.g., Java's String Pool) so identical literals reuse the same heap object, saving memory. Interning would be catastrophic if strings were mutable, because changing one variable's string would silently corrupt every other variable sharing that pooled reference.
- **Go Deeper:** In Java, string literals `"hello"` are automatically interned, whereas `new String("hello")` allocates a distinct object outside the pool unless `.intern()` is called.
- **Likely Follow-Up:** *Why shouldn't you compare Strings with `==` in Java even if literals are interned?* Because runtime-computed or deserialized strings (`new String(...)`, `scanner.nextLine()`) are not guaranteed to be interned; always use `.equals()`.
- **Common Trap:** Relying on `==` for `String` comparison because `"abc" == "abc"` happened to return `true`.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Spot the immutability flaw in this Java `record` and fix it:
```java
public record Team(String name, List<String> members) {}
```

<details>
<summary>Solution</summary>

A caller can pass a mutable `ArrayList` to `new Team("Core", list)` and later mutate `list.add("Eve")`, changing `Team`'s contents! Fix it with a compact constructor using `List.copyOf()`:
```java
public record Team(String name, List<String> members) {
    public Team {
        members = List.copyOf(members);
    }
}
```
</details>

**Problem 2:** Design an immutable `Money` value class with `amount` and `currency` plus an `add(Money other)` method.

<details>
<summary>Solution</summary>

```pseudo
final class Money:
    private final amount: Decimal
    private final currency: String

    constructor(amount, currency):
        if amount < 0: throw Error("Negative money")
        this.amount = amount
        this.currency = currency

    public add(other: Money): Money:
        if this.currency != other.currency:
            throw Error("Currency mismatch")
        return new Money(this.amount + other.amount, this.currency)
```
</details>

---

## 14. Further Reading
- [Oracle Java Tutorials — A Strategy for Defining Immutable Objects](https://docs.oracle.com/javase/tutorial/essential/concurrency/imstrat.html)
- [MDN — `Object.freeze()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze)
- [Python Official Docs — `dataclasses` (`frozen=True`)](https://docs.python.org/3/library/dataclasses.html#frozen-instances)

---
**Navigation:** [Previous: Generics (Parametric Polymorphism)](./10-generics-concept.md) | [Module Index](./README.md) | [Next: Equality & Hashing Concept](./12-equality-and-hashing-concept.md)
