# Classes, Objects, and Constructors

> **Summary:** A class is a blueprint defining structure and behavior, an object is a concrete runtime instance of that blueprint, and a constructor is the special initialization routine that establishes an object's valid initial state.

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Beginner |
| **Prerequisites** | [00 - OOP Fundamentals](./00-oop-fundamentals.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–25 min |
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
- **Class:** A template or user-defined type that declares **fields** (instance variables), **methods** (functions bound to instances), and **constructors**. In most languages, a class itself occupies metadata space once, not per instance.
- **Object (Instance):** A concrete allocation created from a class at runtime. Each object has its own copy of instance fields and a reference/pointer to its class's method table.
- **Constructor:** A special block or method invoked automatically during object creation (`new ClassName(...)`) to allocate/initialize fields, enforce invariants, and leave the object in a usable state.

---

## 2. Why It Exists
Without constructors and class blueprints:
1. **Partially Initialized Objects:** Callers could allocate a struct and forget to call an `init()` function, leading to null-pointer crashes or garbage values.
2. **Duplicated Setup Logic:** Every creation site would have to manually set default values and validate invariants.
3. **No Guaranteed Invariants:** Constructors act as the gatekeeper—if invalid arguments are passed, the constructor throws an exception before a broken object reference can escape.

---

## 3. Intuition & Analogy
Think of an **architectural blueprint** vs. a **house** vs. the **construction crew**:
- **Class = Blueprint:** Defines that every house has walls, a roof, and a front door. You cannot live in a blueprint.
- **Object = House:** A physical house built at a specific street address (`123 Maple St` and `125 Maple St` are two distinct objects from one blueprint).
- **Constructor = Construction & Inspection:** Sets up the foundation, wires the electricity, and refuses to hand over the keys if the building fails safety checks.

---

## 4. How It Works
When `new Car("Toyota", 2025)` executes in a typical class-based runtime (e.g., JVM or CLR):

```mermaid
flowchart TD
    A["1. Caller executes new Car('Toyota', 2025)"] --> B["2. Allocate memory on Heap for Car fields + header"]
    B --> C["3. Zero-initialize fields (null, 0, false)"]
    C --> D["4. Run superclass constructor (Object / Parent)"]
    D --> E["5. Execute field initializers & Car constructor body"]
    E --> F["6. Return reference to initialized Car object"]
```

Key constructor mechanics:
- **Default Constructor:** If you define *no* constructors, the compiler/runtime typically synthesizes a no-argument constructor. Once you define *any* constructor, the automatic default constructor is no longer generated (in Java/C++/C#).
- **Constructor Overloading:** Multiple constructors with different parameter lists allow flexible object creation (e.g., `Car(model)` delegating to `Car(model, 2026)`).
- **Constructor Chaining (`this(...)` / `super(...)`):** A constructor delegates to another constructor in the same class (`this(...)`) or parent class (`super(...)`) to avoid duplicating initialization logic.
- **Copy Constructor (C++):** Constructs a new object as a copy of an existing object (`Car(const Car& other)`), crucial when managing raw pointers/resources.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Instantiation** | The runtime process of allocating and initializing an object from a class. |
| **Default Constructor** | A zero-argument constructor provided automatically by the compiler when no constructors are declared. |
| **Parameterized Constructor** | A constructor accepting arguments to initialize an object's state. |
| **Constructor Chaining** | Calling one constructor from another (via `this(...)` or `super(...)`) to reuse initialization logic. |
| **Copy Constructor** | A constructor that initializes a new object by copying an existing instance of the same class. |
| **Private Constructor** | A constructor marked `private` to prevent external `new` calls (used in Singletons, factories, or utility classes). |
| **`this` / `self`** | An implicit reference inside instance methods and constructors pointing to the current object. |

---

## 6. Worked Example / Numerical
Trace **constructor chaining** and **initialization order** in a two-class hierarchy:

```java
class Vehicle {
    String type = "Generic";
    Vehicle(String type) {
        this.type = type;
        System.out.println("1. Vehicle constructor: " + this.type);
    }
}

class Car extends Vehicle {
    int year = 2020;

    Car(String type) {
        this(type, 2025); // chains to 2-arg constructor
        System.out.println("3. Car 1-arg constructor");
    }

    Car(String type, int year) {
        super(type);      // must run before Car body
        this.year = year;
        System.out.println("2. Car 2-arg constructor: " + this.year);
    }
}
```

**Execution Trace for `new Car("Sedan")`:**
1. Heap memory allocated for `Car` (`type = null`, `year = 0`).
2. `Car("Sedan")` calls `this("Sedan", 2025)`.
3. `Car("Sedan", 2025)` calls `super("Sedan")`.
4. `Vehicle` field initializer sets `type = "Generic"`, then `Vehicle("Sedan")` overwrites `type = "Sedan"` and prints: `1. Vehicle constructor: Sedan`.
5. `Car` field initializer sets `year = 2020`, then `Car("Sedan", 2025)` overwrites `year = 2025` and prints: `2. Car 2-arg constructor: 2025`.
6. Control returns to `Car("Sedan")`, printing: `3. Car 1-arg constructor`.
7. Reference to the fully initialized `Car` (`type="Sedan"`, `year=2025`) is returned.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Constructors** | Guarantee valid initial state; enforce required parameters at compile time. | Too many parameters ("telescoping constructors") hurt readability—use Builder or Factory instead. |
| **Constructor Chaining** | Eliminates duplicate validation/setup code across overloaded constructors. | Deep `super()` chains can make initialization order subtle if constructors call overridable methods. |
| **Private Constructors** | Enable static factory methods (`List.of(...)`) with descriptive names and caching. | Prevents direct subclassing outside the class. |

---

## 8. Comparison Table
| Feature | Constructor | Regular Method |
| :--- | :--- | :--- |
| **Purpose** | Initializes a newly allocated object | Performs behavior on an already-initialized object |
| **Name** | Must match class name (Java/C++/C#) or special name (`__init__` in Python, `constructor` in JS) | Any valid identifier |
| **Return Type** | None (not even `void` in Java/C++) | Must declare a return type (or `void`) |
| **Invocation** | Automatically called once via `new` (or instantiation) | Explicitly called via `obj.method()` any number of times |
| **Inheritance** | Not inherited; subclasses invoke parent constructors via `super()` / initializer list | Inherited by subclasses (unless `private`) |

---

## 9. Real-World Usage
- **Dependency Injection (DI):** Frameworks (Spring, ASP.NET Core, NestJS) prefer **constructor injection** because required dependencies are guaranteed non-null and can be stored in `final`/`readonly` fields.
- **Static Factory Methods over Constructors:** `LocalDate.of(2026, 12, 13)` or `Integer.valueOf(42)` use private/package constructors behind named factory methods to cache instances or clarify intent.
- **Resource Acquisition Is Initialization (RAII in C++):** Constructors acquire resources (file handles, mutex locks) and destructors release them deterministically.

---

## 10. Common Misconceptions
1. **"Constructors return the new object."**
   Technically, the `new` operator/runtime allocates the object and returns the reference; the constructor itself has no return type and simply initializes the already-allocated memory.
2. **"If I write a parameterized constructor, I still get a free default constructor."**
   False in Java, C++, and C#. Defining any explicit constructor suppresses the compiler-generated default constructor.
3. **"It is safe to call overridable methods inside a constructor."**
   Dangerous! In Java/C#, the subclass's fields have *not* been initialized yet when the superclass constructor runs, so calling an overridden method in the parent constructor can observe uninitialized (`null`/`0`) subclass fields. (In C++, virtual dispatch inside a constructor resolves to the *current* class's version, not the subclass's.)
4. **"In Python, `__init__` creates the object."**
   False. `__new__` allocates and returns the instance; `__init__` merely initializes it afterward.

---

## 11. Quick Revision
- A **class** is the blueprint; an **object** is a runtime instance with its own state.
- A **constructor** initializes a new object and enforces invariants before callers can use it.
- Defining a custom constructor suppresses the compiler's automatic no-arg default constructor.
- **Constructor chaining** (`this(...)` / `super(...)`) runs parent initialization before child initialization.
- Avoid calling overridable methods inside constructors to prevent reading uninitialized subclass state.
- **Private constructors** power Singletons, utility classes, and static factory methods.
- **1-Minute Spoken Interview Answer:** "A class is a blueprint defining fields and methods, while an object is a concrete runtime instance allocated from that blueprint. A constructor is a special initialization routine invoked during instantiation to set up valid initial state and enforce invariants before any reference escapes to the caller. Parent constructors always run before child constructors via chaining, and you should avoid calling overridable methods inside constructors because subclass fields aren't initialized yet."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a class and an object?</summary>

- **Concise Answer (2–5 sentences):** A class is a logical blueprint or type definition that specifies what fields and methods an entity will have. An object is a concrete instance of that class allocated in memory at runtime with actual values. You define a class once, and you can instantiate zero, one, or millions of objects from it.
- **Go Deeper:** A class is a compile-time/metadata construct (occupying memory once for its method table and static members), whereas each object occupies its own heap or stack space for its instance fields.
- **Likely Follow-Up:** *Can an object exist without a class?* Yes, in prototype-based languages like JavaScript, objects can be created directly with object literals `{}` without defining a class.
- **Common Trap:** Saying a class "takes up memory for every object" or confusing static class fields with instance fields.
</details>

<details>
<summary>2. [Basic] Why can't a constructor be declared `abstract`, `static`, or `final` (in Java)?</summary>

- **Concise Answer (2–5 sentences):** Constructors are not inherited by subclasses, so they cannot be overridden (`final` is meaningless) or left unimplemented for subclasses (`abstract` is meaningless). A constructor initializes a specific object instance (`this`), so marking it `static`—which belongs to the class with no `this` reference—is contradictory.
- **Go Deeper:** Subclasses *chain* to parent constructors via `super(...)`, which is different from inheriting and overriding a method.
- **Likely Follow-Up:** *Can a constructor be `private`?* Yes—private constructors are common for Singletons, static factory methods, and non-instantiable utility classes.
- **Common Trap:** Thinking subclasses inherit constructors from their parent class.
</details>

<details>
<summary>3. [Basic] What happens when you define a parameterized constructor without a no-argument constructor?</summary>

- **Concise Answer (2–5 sentences):** The compiler stops generating the implicit default (no-argument) constructor. Any code that tries to call `new ClassName()`—including serialization frameworks or subclasses calling implicit `super()`—will fail to compile unless you explicitly add a no-arg constructor.
- **Go Deeper:** Frameworks like Jackson, Hibernate, or JPA often require a no-arg constructor (at least `protected` or `package-private`) to instantiate objects via reflection before populating fields.
- **Likely Follow-Up:** *How do you fix a subclass compile error when the parent only has a parameterized constructor?* Explicitly call `super(args)` as the first statement in the subclass constructor.
- **Common Trap:** Assuming the compiler always provides a default no-arg constructor regardless of other constructors.
</details>

<details>
<summary>4. [Intermediate] What is constructor chaining, and in what order do constructors execute in an inheritance hierarchy?</summary>

- **Concise Answer (2–5 sentences):** Constructor chaining is when one constructor calls another constructor in the same class (`this(...)`) or its immediate superclass (`super(...)`). Execution always proceeds top-down from the root base class (`Object`) down to the most derived subclass, ensuring parent state is valid before child initialization runs.
- **Go Deeper:** In Java, either `this(...)` or `super(...)` must be the very first statement of a constructor (never both). In C++, base classes and member fields are initialized via the member initializer list in declaration order before the constructor body executes.
- **Likely Follow-Up:** *Why must `super()` run before the subclass constructor body?* Because the subclass's invariants may depend on the parent's fields already being initialized.
- **Common Trap:** Thinking the child constructor runs first and then calls the parent constructor at the end.
</details>

<details>
<summary>5. [Intermediate] Why is it dangerous to call an overridable method inside a constructor?</summary>

- **Concise Answer (2–5 sentences):** In languages like Java and C#, dynamic dispatch is already active during the parent constructor, so calling an overridable method invokes the subclass's override *before* the subclass's fields and constructor have executed. The override will see default zero/`null` values for its own fields, causing subtle bugs or `NullPointerException`s.
- **Go Deeper:** In C++, the language prevents this by resolving virtual calls inside a constructor to the class currently being constructed (not the derived class), because the derived vptr isn't installed yet. In Java/C#, you should only call `private`, `final`, or `static` helper methods from constructors.
- **Likely Follow-Up:** *How can you safely customize initialization in a base class?* Pass a configuration/strategy object into the constructor, or use a static factory method that calls an `init()` hook *after* construction completes.
- **Common Trap:** Assuming `this` inside a parent constructor only calls parent methods in Java/C#.
</details>

<details>
<summary>6. [Intermediate] What is a copy constructor, and when is a shallow copy unsafe?</summary>

- **Concise Answer (2–5 sentences):** A copy constructor creates a new object by copying the state of an existing object of the same class. A shallow copy simply copies field values—including pointers/references—so both objects end up sharing the same underlying mutable data or heap memory. If one object mutates or frees that shared resource, it corrupts the other (double-free in C++, unintended side effects in Java/Python).
- **Go Deeper:** In C++, the Rule of Three/Five states that if a class manages a resource (needing a custom destructor), it almost certainly needs a custom copy constructor and copy assignment operator performing a **deep copy** (or move semantics).
- **Likely Follow-Up:** *What is a defensive copy?* Creating a fresh copy of a mutable argument (like a `Date` or `List`) inside a constructor so the caller cannot mutate the object's internal state later.
- **Common Trap:** Assuming `=` or default copy constructors automatically deep-copy nested mutable objects.
</details>

<details>
<summary>7. [Advanced] Compare constructors vs. static factory methods—when should you prefer a static factory method?</summary>

- **Concise Answer (2–5 sentences):** Constructors always have the same name as the class, always allocate a new instance (except compiler optimizations), and can only return that exact class type. Static factory methods (e.g., `Optional.of()`, `Collections.unmodifiableList()`) can have descriptive names, cache/reuse existing instances, and return any subtype of the declared return type.
- **Go Deeper:** Joshua Bloch's *Effective Java* Item 1 highlights five advantages of static factories: named clarity, instance control (Flyweight/Singleton), returning subtypes (hiding implementation classes), varying the returned class based on input parameters, and reducing verbosity. The main trade-off is that classes without public/protected constructors cannot be subclassed.
- **Likely Follow-Up:** *What if a class has 10 optional constructor parameters?* Use the Builder pattern (or named/default parameters in Python/Kotlin) rather than telescoping constructors.
- **Common Trap:** Believing `new` is always better because it is standard syntax.
</details>

<details>
<summary>8. [Advanced] How does Python's `__new__` differ from `__init__`?</summary>

- **Concise Answer (2–5 sentences):** `__new__` is a static method responsible for actually creating and returning the new object instance, whereas `__init__` is an instance method called afterward to initialize the already-created object's attributes. You override `__new__` when subclassing immutable built-in types (like `int`, `str`, `tuple`) or implementing Singletons/instance caching, because by the time `__init__` runs, an immutable object cannot be altered.
- **Go Deeper:** If `__new__` returns an instance of a *different* class, `__init__` of the original class is not even invoked.
- **Likely Follow-Up:** *Does `__init__` return `self`?* No, `__init__` must return `None`; returning anything else raises a `TypeError`.
- **Common Trap:** Calling `__init__` "the constructor" without realizing `__new__` performs the actual allocation step.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** What does the following Java snippet print, and why?
```java
class Base {
    Base() { printValue(); }
    void printValue() { System.out.println("Base"); }
}
class Derived extends Base {
    int x = 42;
    void printValue() { System.out.println("x = " + x); }
}
// Caller: new Derived();
```

<details>
<summary>Solution</summary>

It prints `x = 0`!
1. `new Derived()` allocates memory (`x = 0`) and invokes `Base()`.
2. `Base()` calls `printValue()`, which dynamically dispatches to `Derived.printValue()`.
3. At this moment, `Derived`'s field initializer (`x = 42`) has **not** run yet, so `x` still holds its zero-initialized default `0`.
</details>

**Problem 2:** Design a `User` class that has 2 required fields (`id`, `email`) and 3 optional fields (`name`, `age`, `isVerified`) without writing 8 telescoping constructors.

<details>
<summary>Solution</summary>

Use constructor chaining with sensible defaults (or a Builder):
```pseudo
class User:
    private id: string
    private email: string
    private name: string
    private age: int
    private isVerified: bool

    constructor(id: string, email: string):
        this(id, email, "", 0, false)

    constructor(id: string, email: string, name: string, age: int, isVerified: bool):
        if id == "" or email == "": throw Error("Required")
        this.id = id
        this.email = email
        this.name = name
        this.age = age
        this.isVerified = isVerified
```
*(In Python/Kotlin, default parameter values solve this directly; in Java, the Builder pattern is preferred when optional fields grow.)*
</details>

---

## 14. Further Reading
- [Oracle Java Tutorials — Providing Constructors for Your Classes](https://docs.oracle.com/javase/tutorial/java/javaOO/constructors.html)
- [cppreference — Constructors and member initializer lists](https://en.cppreference.com/w/cpp/language/constructor)
- [Python Official Docs — Data Model (`__new__` and `__init__`)](https://docs.python.org/3/reference/datamodel.html#object.__new__)

---
**Navigation:** [Previous: OOP Fundamentals](./00-oop-fundamentals.md) | [Module Index](./README.md) | [Next: Encapsulation, Abstraction, Inheritance & Polymorphism](./02-encapsulation-abstraction-inheritance-polymorphism.md)
