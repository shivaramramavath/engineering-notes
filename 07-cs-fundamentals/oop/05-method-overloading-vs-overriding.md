# Method Overloading vs. Method Overriding

> **Summary:** Method overloading defines multiple methods with the same name and different parameter lists in the same scope (resolved at compile time), while method overriding redefines an inherited parent method in a subclass with the same signature (resolved at runtime).

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Beginner |
| **Prerequisites** | [04 - Access Modifiers, `static`, and `final`](./04-access-modifiers-static-final.md) |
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
- **Method Overloading:** Creating two or more methods with the **same name** in the same class (or subclass) that have **different parameter lists** (number, types, or order of parameters). Return type alone cannot distinguish overloads.
- **Method Overriding:** Defining a method in a **subclass** with the **same name and parameter signature** as an instance method in its superclass, replacing the parent's behavior for instances of the subclass.

---

## 2. Why It Exists
- **Overloading** provides ergonomic APIs where callers can perform the same conceptual operation with different inputs (e.g., `log(String msg)`, `log(String msg, Exception err)`), avoiding awkward names like `logWithException`.
- **Overriding** enables **runtime polymorphism**: a subclass customizes or extends inherited behavior so callers can treat `Parent` and `Child` objects uniformly.

---

## 3. Intuition & Analogy
- **Overloading = One Restaurant Dish, Multiple Sizes:** Ordering `coffee()` (default medium), `coffee("Large")`, or `coffee("Large", "Oat Milk")` uses the same action name (`coffee`) with different parameters—the cashier knows which button to press the moment you place the order (compile time).
- **Overriding = Franchise Regional Menu:** Every `Restaurant` has a `makeSignatureDish()` method. If you walk into a `TacoBranch` vs. a `PizzaBranch`, the exact same request (`makeSignatureDish()`) produces tacos or pizza depending on which building you are actually standing in at runtime.

---

## 4. How It Works
```mermaid
flowchart TD
    Call["Method Call: obj.process(arg)"] --> CheckType{"Same signature as Parent?"}
    CheckType -->|"Different parameter list"| OL["Overloading (Compile-Time)"]
    OL --> OLRes["Compiler picks best match from static types of obj & arg"]
    CheckType -->|"Same parameter list in Subclass"| OR["Overriding (Run-Time)"]
    OR --> ORRes["JVM/vtable dispatches to actual runtime class of obj"]
```

**Rules of Overriding (Java/C#):**
1. **Signature:** Must have the exact same name and parameter types.
2. **Covariant Return Type:** The overriding method may return the same type or a **subtype** of the parent's return type (e.g., parent returns `Animal`, child returns `Dog`).
3. **Visibility:** Cannot be *more* restrictive than the parent method (can widen `protected` -> `public`, cannot narrow `public` -> `private`).
4. **Exceptions (Java checked exceptions):** Cannot throw broader checked exceptions than the overridden method.
5. **Non-overridable:** `private`, `static`, and `final` methods cannot be overridden.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Method Signature** | The method's name plus its parameter types and order (excludes return type in Java/C++). |
| **Covariant Return Type** | Allowing an overriding method to return a more specific subtype than the parent method's return type. |
| **`@Override` Annotation** | A compile-time check (Java) / `override` keyword (C++/C#) ensuring you actually override a parent method rather than accidentally overloading or misspelling it. |
| **Name Hiding (C++)** | In C++, declaring a method in a derived class with the same name as a base method *hides* all base overloads unless `using Base::method;` is specified. |
| **Widening Conversion** | Implicitly promoting a smaller primitive (`int` -> `long` -> `double`) during overload resolution. |

---

## 6. Worked Example / Numerical
Trace **overload resolution** (including widening/autoboxing) vs. **override dispatch**:

```java
class Calculator {
    void add(int a, int b)       { System.out.println("int, int"); }
    void add(long a, long b)     { System.out.println("long, long"); }
    void add(Integer a, Integer b) { System.out.println("Integer, Integer"); }
}

class Animal {
    Animal reproduce() { return new Animal(); }
    void speak() { System.out.println("..."); }
}

class Dog extends Animal {
    @Override
    Dog reproduce() { return new Dog(); } // Covariant return type!

    @Override
    public void speak() { System.out.println("Woof"); } // Widened visibility (package -> public)
}
```

**Trace:**
1. `calc.add(5, 10)`: Exact match `add(int, int)` wins over widening (`long`) and boxing (`Integer`).
2. If `add(int, int)` is removed: `calc.add(5, 10)` picks `add(long, long)` because **primitive widening** takes precedence over **autoboxing** (`Integer`) for backwards compatibility.
3. `Animal a = new Dog(); a.speak();`: Prints `"Woof"` via runtime overriding.
4. `Dog d = a.reproduce();`: Does **not** compile because `a` has static type `Animal`, whose `reproduce()` returns `Animal`—even though at runtime it returns a `Dog`.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Mechanism | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Overloading** | Clean, consistent method names; zero runtime overhead. | Ambiguous overloads with `null`, varargs, or autoboxing can confuse callers. |
| **Overriding** | Enables dynamic polymorphism and extensible frameworks (Template Method, Strategy). | Fragile base class risk; calling overridable methods from constructors causes bugs. |

---

## 8. Comparison Table
| Dimension | Method Overloading | Method Overriding |
| :--- | :--- | :--- |
| **Binding Time** | Compile time (static binding) | Run time (dynamic binding) |
| **Scope** | Same class (or subclass adding new signature) | Inheritance hierarchy (subclass redefines parent method) |
| **Parameters** | **Must differ** (count, types, or order) | **Must match** identically |
| **Return Type** | Can differ, but cannot differ *alone* | Same type or **covariant subtype** |
| **Access Modifier** | Any | Same or **less restrictive** (wider) |
| **`static` / `private` / `final`** | Can be overloaded | Cannot be overridden |
| **Polymorphism Type** | Compile-time (ad-hoc) | Run-time (subtype) |

---

## 9. Real-World Usage
- **Overloading:** `System.out.println(...)` has 10 overloads (`boolean`, `char`, `int`, `long`, `double`, `String`, `Object`, etc.) and `Arrays.sort(...)` is overloaded for every primitive and object array type.
- **Overriding:** Every Java class overrides `toString()`, `equals()`, and `hashCode()` from `Object`; Python classes override `__str__`, `__repr__`, and `__eq__`.

---

## 10. Common Misconceptions
1. **"You can overload a method just by changing its return type."**
   False. `int foo()` and `String foo()` in the same class will not compile—the compiler cannot tell which one you meant if you call `foo()` and ignore the return value.
2. **"Python supports Java-style method overloading."**
   False. In Python, defining two methods with the same name in a class simply **overwrites** the first definition with the second. Python uses default arguments, `*args/**kwargs`, or `@functools.singledispatch` instead.
3. **"Overriding can narrow a method's visibility."**
   False. Making an overridden `public` method `private` in a subclass violates the Liskov Substitution Principle—callers holding a `Parent` reference expect `public` access.
4. **"In Java, `private` methods are overridden if a subclass defines the same signature."**
   False. `private` methods are invisible to subclasses, so defining the same signature in a subclass creates a completely independent method.

---

## 11. Quick Revision
- **Overloading** = same name, **different parameters**, same scope, **compile-time** resolution.
- **Overriding** = same name, **same parameters**, subclass redefines parent, **run-time** resolution.
- Return type alone **cannot** overload a method; overriding allows **covariant return types**.
- Overriding cannot narrow visibility or throw broader checked exceptions.
- Always use `@Override` (Java) or `override` (C++/C#) so the compiler catches signature typos.
- **1-Minute Spoken Interview Answer:** "Method overloading and overriding are two forms of polymorphism. Overloading occurs when multiple methods share the same name but have different parameter lists, and the compiler resolves which one to call at compile time based on static types—return type alone cannot distinguish overloads. Overriding occurs when a subclass provides its own implementation of an inherited parent method with the exact same signature, and the runtime resolves it dynamically based on the actual object type. Overriding allows covariant return types and wider visibility, whereas `private`, `static`, and `final` methods cannot be overridden."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the key differences between method overloading and method overriding?</summary>

- **Concise Answer (2–5 sentences):** Overloading defines multiple methods with the same name and *different* parameter lists, resolved at compile time. Overriding redefines a parent class method in a subclass with the *same* parameter list, resolved at runtime via dynamic dispatch.
- **Go Deeper:** Overloading can change return types freely (as long as parameters differ) and works on `static` or `private` methods. Overriding requires the same or covariant return type, cannot narrow visibility, and does not apply to `static`, `private`, or `final` methods.
- **Likely Follow-Up:** *Can you overload `main()` in Java?* Yes, you can write `main(int x)`, though the JVM only invokes `public static void main(String[] args)` as the entry point.
- **Common Trap:** Saying overriding is resolved at compile time or overloading at runtime.
</details>

<details>
<summary>2. [Basic] Why can't you overload a method solely by changing its return type?</summary>

- **Concise Answer (2–5 sentences):** Because callers are not required to use a method's return value (e.g., `list.remove(0);`). If two methods have identical names and parameters and differ only in return type, the compiler has no way to determine which method to invoke at the call site.
- **Go Deeper:** At the bytecode/machine-code level (JVM), method descriptors *do* include the return type, which is why covariant return types work for overriding—but the Java/C++/C# *language* forbids overloading on return type alone to avoid call-site ambiguity.
- **Likely Follow-Up:** *What about changing only `static` vs. instance?* Also illegal—a static and instance method cannot share the same signature in the same class.
- **Common Trap:** Thinking the compiler inspects the variable type on the left-hand side of `=` to pick an overload.
</details>

<details>
<summary>3. [Basic] Why should you always use `@Override` in Java (or `override` in C++/C#)?</summary>

- **Concise Answer (2–5 sentences):** Using `@Override` instructs the compiler to verify that a matching method actually exists in a superclass or interface. Without it, a subtle typo in the method name or parameter type silently creates a brand-new overloaded method instead of overriding the parent method, causing hard-to-find runtime bugs.
- **Go Deeper:** For example, writing `public boolean equals(User other)` instead of `equals(Object other)` compiles without `@Override` and silently fails when `HashMap` or `List.contains()` calls `equals(Object)`. Adding `@Override` catches the bug immediately at compile time.
- **Likely Follow-Up:** *What happens in C++ if you forget `override` and mismatch `const`?* The derived function doesn't override the base virtual function, and base pointers keep calling the old base implementation.
- **Common Trap:** Treating `@Override` as purely optional documentation.
</details>

<details>
<summary>4. [Intermediate] What is a covariant return type, and why is it safe?</summary>

- **Concise Answer (2–5 sentences):** A covariant return type allows an overriding method in a subclass to declare a more specific return type (a subtype) than the parent method's return type. It is safe because any caller expecting the parent's return type (`Animal`) can seamlessly accept the subtype (`Dog`) without casting.
- **Go Deeper:** For example, `AnimalFactory.create()` returns `Animal`, while `DogFactory.create()` overrides it to return `Dog`. Callers using `DogFactory` directly get a `Dog` without a cast, while polymorphic callers using `AnimalFactory` still receive a valid `Animal`.
- **Likely Follow-Up:** *Are parameter types in overriding covariant or invariant?* Invariant in Java/C++/C#—changing a parameter type to a subtype creates an *overload*, not an override!
- **Common Trap:** Thinking covariant return types also apply to primitive types (e.g., `int` vs `long`—they do not, only reference subtypes).
</details>

<details>
<summary>5. [Intermediate] What happens when you pass `null` to overloaded methods?</summary>

- **Concise Answer (2–5 sentences):** The compiler selects the **most specific** overload type. If one overload takes `Object` and another takes `String`, `foo(null)` picks `foo(String)` because `String` is a subtype of `Object`. However, if two overloads are unrelated siblings (e.g., `String` and `Integer`), `foo(null)` fails to compile as an **ambiguous method call**.
- **Go Deeper:** To resolve ambiguity at the call site, cast `null` explicitly: `foo((String) null)`.
- **Likely Follow-Up:** *What if one overload takes `int` and another takes `Integer`?* `foo(null)` picks `Integer` because primitives cannot hold `null`.
- **Common Trap:** Assuming `foo(null)` always throws a `NullPointerException` or always fails to compile.
</details>

<details>
<summary>6. [Intermediate] Why can't an overriding method narrow the access modifier (e.g., `public` -> `protected`)?</summary>

- **Concise Answer (2–5 sentences):** Narrowing visibility violates substitutability (Liskov Substitution Principle). If a caller holds a `Parent` reference where `foo()` is `public`, it must be legal to call `p.foo()` even when `p` points to a `Child` instance at runtime.
- **Go Deeper:** Widening visibility (`protected` -> `public`) is completely safe because `Child` still honors everything `Parent` promised, plus allows broader access.
- **Likely Follow-Up:** *Why can't an overriding method in Java throw a new checked exception?* Same reason—callers catching `Parent`'s declared exceptions wouldn't be prepared for an unexpected checked exception at runtime.
- **Common Trap:** Thinking access modifiers are checked only on the runtime object rather than the static contract.
</details>

<details>
<summary>7. [Advanced] What is C++'s "name hiding" problem when overriding/overloading across inheritance?</summary>

- **Concise Answer (2–5 sentences):** In C++, if a `Derived` class defines a function `f(double)`, it **hides** all functions named `f` in `Base` (even `f(int)` with a different signature!). Unlike Java, C++ stops name lookup in the first scope where the name `f` is found.
- **Go Deeper:** To bring `Base`'s overloads into `Derived`'s scope for overload resolution, you must explicitly add `using Base::f;` inside `Derived`.
- **Likely Follow-Up:** *Does Java have this issue?* No—Java considers inherited methods and subclass methods together during overload resolution.
- **Common Trap:** Assuming C++ searches base classes for a better overload match when a derived class already defines one method with that name.
</details>

<details>
<summary>8. [Advanced] How does Java resolve `overload(int)` vs. `overload(long)` vs. `overload(Integer)` vs. `overload(int...)`?</summary>

- **Concise Answer (2–5 sentences):** Java follows a strict 4-phase overload resolution order to preserve backwards compatibility: (1) Exact match, (2) Primitive widening (`int` -> `long`), (3) Autoboxing/unboxing (`int` -> `Integer`), and (4) Varargs (`int...`). It stops at the earliest phase that yields a match.
- **Go Deeper:** Notice that Java will *not* widen and then box in one step (e.g., passing `int` to `Long` fails to compile because `int -> long -> Long` requires two conversions, whereas `int -> Integer -> Number/Object` works).
- **Likely Follow-Up:** *Why does widening beat autoboxing?* Because pre-Java 5 code didn't have autoboxing, so adding `Integer` overloads couldn't be allowed to change existing `long` call behavior.
- **Common Trap:** Thinking `int` autoboxes to `Integer` before widening to `long`.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Which method does `test(5)` call in Java?
```java
void test(long x) { System.out.println("long"); }
void test(Integer x) { System.out.println("Integer"); }
void test(int... x) { System.out.println("varargs"); }
```

<details>
<summary>Solution</summary>

Prints `long`. Primitive widening (`int` -> `long`) has higher priority than autoboxing (`Integer`) and varargs (`int...`).
</details>

**Problem 2:** Spot the bug in this Java class:
```java
class Point {
    int x, y;
    public boolean equals(Point other) {
        return this.x == other.x && this.y == other.y;
    }
}
```

<details>
<summary>Solution</summary>

`equals(Point)` **overloads** `Object.equals(Object)` instead of **overriding** it! Collections like `HashSet` and `ArrayList.contains()` call `equals(Object)`, so they will still use reference equality. Fix it by changing the parameter to `Object other` and adding `@Override`.
</details>

---

## 14. Further Reading
- [Oracle Java Tutorials — Overriding and Hiding Methods](https://docs.oracle.com/javase/tutorial/java/IandI/override.html)
- [Java Language Specification — Choosing the Most Specific Method](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.12.2)
- [cppreference — `override` specifier](https://en.cppreference.com/w/cpp/language/override)

---
**Navigation:** [Previous: Access Modifiers, `static`, and `final`](./04-access-modifiers-static-final.md) | [Module Index](./README.md) | [Next: Inheritance Types & Diamond Problem](./06-inheritance-types-and-diamond-problem.md)
