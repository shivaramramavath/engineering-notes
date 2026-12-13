# Access Modifiers, `static`, and `final`

> **Summary:** Access modifiers control visibility boundaries (`private`, `protected`, `public`, package/internal), `static` binds members to the class rather than an instance, and `final` (or `const`/`sealed`) prevents reassignment, overriding, or inheritance.

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Beginner |
| **Prerequisites** | [03 - Abstract Class vs. Interface](./03-abstract-class-vs-interface.md) |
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
- **Access Modifiers:** Keywords that enforce encapsulation by restricting where a class, field, constructor, or method can be accessed:
  - `private`: Accessible only inside the declaring class.
  - Package-private (default in Java) / `internal` (C#): Accessible within the same package or assembly.
  - `protected`: Accessible within the declaring class, subclasses (and in Java, the same package).
  - `public`: Accessible from anywhere.
- **`static`:** Declares that a field, method, or nested class belongs to the **class itself** (shared across all instances) rather than to any individual object instance.
- **`final` (Java) / `sealed` + `readonly` (C#) / `final` + `const` (C++):** Restricts modification:
  - `final` variable/reference: Cannot be reassigned after initialization.
  - `final` method: Cannot be overridden by subclasses.
  - `final` class: Cannot be subclassed (inherited from).

---

## 2. Why It Exists
1. **Least Privilege & Encapsulation:** Exposing only the minimum necessary surface area (`private` by default, `public` only for stable contracts) lets you refactor internals without breaking callers.
2. **Shared Class-Level State & Helpers:** Constants (`PI`), instance counters, and stateless factory methods (`Math.max()`, `Integer.parseInt()`) don't need an object instance.
3. **Safety, Immutability & Optimization:** Marking classes/methods `final` prevents fragile subclass overrides (e.g., `String` in Java is `final` for security and caching) and lets compilers devirtualize/inline calls.

---

## 3. Intuition & Analogy
Think of a **company office building**:
- **`private`:** The CEO's personal safe—only the CEO's office (the class itself) can open it.
- **Package-private / `internal`:** The engineering floor badge—anyone in the same department (package/module) can enter.
- **`protected`:** A franchise operations manual—available to headquarters and any branch office (subclasses).
- **`public`:** The lobby reception desk—open to any visitor.
- **`static`:** The building's street address or main reception phone number—belongs to the building itself, not to any individual employee's desk.
- **`final`:** A laminated, tamper-proof sign bolted to the wall—you cannot swap it out or override it.

---

## 4. How It Works
```mermaid
flowchart LR
    subgraph SameClass["Declaring Class"]
        P1["private"]
        D1["default / package"]
        PR1["protected"]
        PU1["public"]
    end
    subgraph SamePkg["Same Package (different class)"]
        D2["default / package"]
        PR2["protected"]
        PU2["public"]
    end
    subgraph SubDiffPkg["Subclass (different package)"]
        PR3["protected"]
        PU3["public"]
    end
    subgraph World["Any Other Class"]
        PU4["public"]
    end
```

Memory & binding mechanics:
- **`static` fields** are allocated **once** per class (e.g., in JVM Metaspace / static data segment), not inside each object on the heap.
- **`static` methods** receive no `this` pointer, so they cannot access instance fields or instance methods directly, and they are **statically bound** at compile time (never overridden dynamically).
- **`final` references** freeze the *pointer/reference*, not the internal contents of a mutable object (`final List<String> list` cannot point to a new list, but `list.add("x")` still mutates the list!).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **`private`** | Visibility restricted strictly to the declaring class. |
| **`protected`** | Visibility granted to subclasses (and same package in Java). |
| **Package-Private / `internal`** | Visibility restricted to the same package (Java) or assembly (C#). |
| **`public`** | Unrestricted visibility across all packages/modules. |
| **`static`** | Binds a member to the class type rather than an object instance. |
| **`final` (Variable)** | Reference/primitive cannot be reassigned once initialized ("blank final" must be set in constructor). |
| **`final` (Method / Class)** | Prevents method overriding or class inheritance. |
| **Method Hiding** | Redefining a `static` method with the same signature in a subclass; resolved by static type, not runtime polymorphism. |

---

## 6. Worked Example / Numerical
Trace `static` vs. instance state, `final` reference mutability, and `static` method hiding in Java:

```java
class Counter {
    static int totalCreated = 0; // shared by all Counter objects
    final int id;                // assigned once per object
    final List<String> tags = new ArrayList<>(); // final reference, mutable list!

    Counter() {
        totalCreated++;
        this.id = totalCreated;
    }

    static String kind() { return "BaseCounter"; }
}

class FastCounter extends Counter {
    // Method HIDING, not overriding!
    static String kind() { return "FastCounter"; }
}
```

**Trace:**
1. `Counter c1 = new Counter();` -> `totalCreated = 1`, `c1.id = 1`.
2. `Counter c2 = new FastCounter();` -> `totalCreated = 2`, `c2.id = 2`. Both `c1` and `c2` see `Counter.totalCreated == 2`.
3. `c1.tags.add("urgent");` -> **Allowed!** `tags` reference is `final`, so `c1.tags = new ArrayList<>()` fails to compile, but mutating the `ArrayList` contents succeeds.
4. `c2.kind()` -> Prints `"BaseCounter"`! Because `kind()` is `static`, the compiler resolves it using `c2`'s **static type** (`Counter`), ignoring that `c2` holds a `FastCounter` at runtime.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Feature | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Strict Access (`private`)** | Maximizes encapsulation; minimizes blast radius of changes. | Unit testing private helpers directly is awkward (test via public API instead). |
| **`static` Members** | Zero per-instance memory overhead; convenient for constants and pure helpers. | Global mutable `static` state causes race conditions and breaks test isolation. |
| **`final` Classes/Methods** | Enables immutability, security, and JIT devirtualization. | Prevents mocking/proxying in older frameworks unless interfaces are used. |

---

## 8. Comparison Table
### Access Modifiers Across Java, C++, and Python
| Visibility Level | Java | C++ | Python (Convention) |
| :--- | :--- | :--- | :--- |
| **Class only** | `private` | `private` | `__name` (name mangling `_Class__name`, not enforced) |
| **Package / Assembly** | *(no keyword)* package-private | `friend` (explicit grant) | Module-level `_helper` convention |
| **Subclasses** | `protected` *(+ same package)* | `protected` | `_name` (single underscore convention) |
| **Everywhere** | `public` | `public` | Default (all attributes are public) |

### `static` vs. `final` (Java)
| Dimension | `static` | `final` |
| :--- | :--- | :--- |
| **Meaning** | Belongs to the class, not an instance | Cannot be reassigned / overridden / subclassed |
| **On a Field** | Shared single copy across all instances | Constant value or fixed reference (one assignment) |
| **On a Method** | Called on class; no `this`; cannot be overridden | Called on instance; cannot be overridden by subclasses |
| **On a Class** | Only valid on nested classes (no outer instance ref) | Top-level or nested class cannot be extended |

---

## 9. Real-World Usage
- **`public static final` Constants:** `Math.PI`, `Integer.MAX_VALUE` combine class-level sharing (`static`) with immutability (`final`).
- **`final` Value Classes:** `java.lang.String`, `java.time.LocalDate`, and `Integer` are `final` so malicious subclasses cannot mutate a `String` after a security check or hash-table insertion.
- **Static Nested Classes:** `Map.Entry` or `Builder` (`User.Builder`) are `static` nested classes so they don't hold a hidden reference to an enclosing instance (avoiding memory leaks).

---

## 10. Common Misconceptions
1. **"`final` makes an object immutable."**
   False. `final` only prevents reassigning the *variable/reference*. If the variable points to a mutable object (`ArrayList`, `Date`), its internal state can still be mutated.
2. **"`static` methods can be overridden in subclasses."**
   False. Redefining a `static` method in a subclass is **method hiding**, resolved at compile time by the reference's static type.
3. **"Python's `__private` attributes are truly inaccessible."**
   False. Python performs **name mangling** (`_ClassName__attr`), which prevents accidental subclass collisions, not intentional external access.
4. **"In Java, `protected` only allows access to subclasses."**
   False. Java's `protected` grants access to subclasses **and** to all classes in the **same package** (it is *less* restrictive than package-private).

---

## 11. Quick Revision
- Use the **most restrictive** access modifier possible (`private` -> package -> `protected` -> `public`).
- **`static`** members belong to the class, have no `this`, and are shared across all instances.
- **`final` variable** = cannot reassign reference (does *not* freeze mutable object contents).
- **`final` method** = cannot be overridden; **`final` class** = cannot be extended.
- Redefining a `static` method in a subclass is **method hiding**, not runtime overriding.
- Avoid mutable `static` fields—they act as global state and hurt thread safety and testability.
- **1-Minute Spoken Interview Answer:** "Access modifiers enforce encapsulation by controlling visibility—from `private` (class-only) to `protected` (subclasses) to `public` (everywhere). The `static` keyword binds a field or method to the class itself rather than any object instance, meaning static fields are shared across all instances and static methods have no `this` reference and use compile-time binding. Meanwhile, `final` restricts change: a `final` reference cannot be reassigned—though the object it points to can still be mutated if it's mutable—a `final` method cannot be overridden, and a `final` class cannot be subclassed."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between `private`, `protected`, and `public`?</summary>

- **Concise Answer (2–5 sentences):** `private` restricts access strictly to the declaring class. `protected` allows access from the declaring class and its subclasses (plus same-package classes in Java). `public` allows access from any code anywhere.
- **Go Deeper:** Keeping fields `private` lets you change internal data structures without breaking external callers or subclasses. Exposing `protected` fields creates coupling with subclasses.
- **Likely Follow-Up:** *What is the default visibility in Java vs. C++?* In Java, omitting a modifier gives **package-private** visibility; in C++, `class` members default to `private` while `struct` members default to `public`.
- **Common Trap:** Forgetting that Java's `protected` also grants access to non-subclass classes in the same package.
</details>

<details>
<summary>2. [Basic] Why can't a `static` method access non-static (instance) fields or use `this`?</summary>

- **Concise Answer (2–5 sentences):** A `static` method belongs to the class and can be called without creating any object instance (`Math.sqrt(9)`). Because there is no receiving object, there is no `this` reference and no instance fields to read or modify.
- **Go Deeper:** Conversely, an instance method *can* freely access `static` fields and methods because the class metadata is always loaded before any instance exists.
- **Likely Follow-Up:** *Why is `main()` `static` in Java and C#?* So the runtime JVM/CLR can invoke the entry point before any application objects are instantiated.
- **Common Trap:** Trying to call an instance helper from `main()` without first creating an object.
</details>

<details>
<summary>3. [Basic] Does marking a variable `final` make the object it references immutable?</summary>

- **Concise Answer (2–5 sentences):** No. `final` (or `const` in JavaScript, `readonly` in C#) only locks the variable binding so it cannot be reassigned to a different object. If the object itself is mutable (like an array or `ArrayList`), callers can still mutate its internal elements.
- **Go Deeper:** True immutability requires the class itself to have no mutators, `final` fields, and defensive copies of any mutable inputs (like `List.copyOf()`).
- **Likely Follow-Up:** *How does C++ `const` differ?* C++ `const` is transitive at the pointer/reference level: `const T* ptr` prevents mutating the `T` object through `ptr`, whereas `T* const ptr` prevents reassigning `ptr` itself.
- **Common Trap:** Confusing reference immutability (`final`) with deep object immutability.
</details>

<details>
<summary>4. [Intermediate] What is the difference between `final`, `finally`, and `finalize()` in Java?</summary>

- **Concise Answer (2–5 sentences):** `final` is a keyword that prevents variable reassignment, method overriding, or class inheritance. `finally` is a `try-catch` block that always executes for cleanup regardless of whether an exception was thrown. `finalize()` is a deprecated `Object` method once used before garbage collection, replaced by `try-with-resources` (`AutoCloseable`) and `Cleaner`.
- **Go Deeper:** `finalize()` was deprecated in Java 9 (and marked for removal in Java 18) because it was unpredictable, slowed GC, and could resurrect dead objects.
- **Likely Follow-Up:** *Is there any case where `finally` does not execute?* Yes—if the JVM exits via `System.exit()`, crashes, or if the thread is killed / stuck in an infinite loop inside `try`.
- **Common Trap:** Describing `finalize()` as a reliable destructor like C++'s `~ClassName()`.
</details>

<details>
<summary>5. [Intermediate] Explain method hiding vs. method overriding.</summary>

- **Concise Answer (2–5 sentences):** Overriding applies to instance methods and uses runtime polymorphism—the actual object's class determines which method runs. Method hiding happens when a subclass defines a `static` method with the same signature as a parent's `static` method; it is resolved at compile time based on the variable's declared (static) type.
- **Go Deeper:** In Java, you cannot put `@Override` on a `static` method—the compiler will reject it, reminding you it is hiding, not overriding.
- **Likely Follow-Up:** *Can you hide an instance method with a `static` method?* No, Java forbids changing an instance method to `static` (or vice versa) in a subclass.
- **Common Trap:** Expect `Parent p = new Child(); p.staticMethod();` to invoke `Child.staticMethod()`.
</details>

<details>
<summary>6. [Intermediate] Why are `String` and wrapper classes (`Integer`, `LocalDate`) declared `final` in Java?</summary>

- **Concise Answer (2–5 sentences):** Declaring `String` `final` guarantees immutability cannot be subverted by a malicious or buggy subclass. Because `String` is used for security checks (file paths, network hosts, classloading) and as `HashMap` keys (caching its `hashCode`), allowing subclasses to mutate its value would break security and hash-table invariants.
- **Go Deeper:** Making `String` `final` also enables **String Interning** (pooling literals) and safe sharing across threads without synchronization.
- **Likely Follow-Up:** *How do you extend behavior of a `final` class if you can't subclass it?* Use **composition** (wrap it in a class that holds a `String` field) or extension functions/helpers.
- **Common Trap:** Thinking `final` on `String` is only for performance.
</details>

<details>
<summary>7. [Advanced] Why should a nested class usually be `static` unless it genuinely needs a reference to its outer instance?</summary>

- **Concise Answer (2–5 sentences):** A non-static inner class implicitly holds a hidden reference (`OuterClass.this`) to its enclosing outer object. If the inner object outlives the outer object (for example, a callback or cached listener), it keeps the entire outer object alive and causes a memory leak. Making the nested class `static` eliminates that hidden reference.
- **Go Deeper:** Effective Java Item 24 ("Favor static member classes over nonstatic") highlights this exact memory leak risk. `Map.Entry` and `Builder` classes are `static` for this reason.
- **Likely Follow-Up:** *When is a non-static inner class appropriate?* When the inner object is conceptually tied to a specific outer instance, such as an `Iterator` over a specific collection instance.
- **Common Trap:** Thinking `static` on a nested class means there is only one instance of it—it just means it doesn't need an outer instance to be created.
</details>

<details>
<summary>8. [Advanced] How does `final` affect thread safety and memory visibility in the Java Memory Model (JMM)?</summary>

- **Concise Answer (2–5 sentences):** Under the Java Memory Model, `final` fields have special **freeze** semantics at the end of a constructor: once a constructor finishes normally, any thread that sees the object reference is guaranteed to see the initialized values of its `final` fields without needing `synchronized` or `volatile` (provided `this` did not escape during construction).
- **Go Deeper:** For non-`final` fields, without synchronization, another thread could observe a partially constructed object (seeing default `0`/`null` values due to CPU/compiler reordering). `final` guarantees safe publication of immutable objects.
- **Likely Follow-Up:** *What breaks this guarantee?* Letting `this` escape during the constructor (e.g., registering `this` in a global listener list before the constructor finishes).
- **Common Trap:** Assuming `final` only matters to the compiler and has no runtime memory-model guarantees.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Which lines below fail to compile in Java, and why?
```java
class Config {
    static int count = 0;
    final List<String> items = new ArrayList<>();

    static void printInfo() {
        System.out.println(count);       // Line A
        System.out.println(items.size()); // Line B
    }
    void addItem(String s) {
        items.add(s);                    // Line C
        items = new ArrayList<>();       // Line D
    }
}
```

<details>
<summary>Solution</summary>

- **Line A:** Compiles (`count` is `static`).
- **Line B:** **Fails to compile** (`items` is an instance field; cannot be referenced from a `static` method).
- **Line C:** Compiles (`final` allows mutating the `ArrayList` contents).
- **Line D:** **Fails to compile** (cannot reassign a `final` variable).
</details>

**Problem 2:** Predict the output:
```java
class A { static void show() { System.out.println("A"); } }
class B extends A { static void show() { System.out.println("B"); } }
// Caller:
A obj = new B();
obj.show();
```

<details>
<summary>Solution</summary>

Outputs `A`. Static methods are bound at compile time using the declared type `A`, not the runtime type `B` (method hiding).
</details>

---

## 14. Further Reading
- [Oracle Java Tutorials — Controlling Access to Members of a Class](https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html)
- [Oracle Java Tutorials — Understanding Class Members (`static`)](https://docs.oracle.com/javase/tutorial/java/javaOO/classvars.html)
- [Java Language Specification — `final` Field Semantics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.5)

---
**Navigation:** [Previous: Abstract Class vs. Interface](./03-abstract-class-vs-interface.md) | [Module Index](./README.md) | [Next: Method Overloading vs. Overriding](./05-method-overloading-vs-overriding.md)
