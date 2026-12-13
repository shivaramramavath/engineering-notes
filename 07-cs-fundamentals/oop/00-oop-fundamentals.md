# OOP Fundamentals

> **Summary:** Object-Oriented Programming (OOP) is a programming paradigm that organizes software around data (objects) and the behaviors (methods) that operate on that data, rather than around standalone functions and logic.

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Beginner |
| **Prerequisites** | Basic programming (variables, functions, control flow) |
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
**Object-Oriented Programming (OOP)** models a software system as a collection of interacting **objects**. Each object bundles:
- **State** (attributes, fields, or properties) representing what the object *knows*.
- **Behavior** (methods or member functions) representing what the object *does*.
- **Identity** representing what distinguishes one instance from another, even if their states are identical.

Instead of passing raw data structures to global procedures, callers send **messages** (invoke methods) to objects, which manage their own internal state and enforce their own invariants.

---

## 2. Why It Exists
Early **procedural programming** (e.g., C, Pascal) separated data (`struct`s) from the functions that manipulated them. As codebases grew to hundreds of thousands of lines:
1. **Uncontrolled State Mutation:** Any function could directly modify global or shared data structures, making invariants impossible to enforce.
2. **Ripple Effects on Change:** Changing a data structure's layout forced edits across every function that touched its fields.
3. **Poor Domain Mapping:** Complex domains (banking, GUIs, simulations) naturally consist of entities with state and behavior; procedural code scattered entity logic across unrelated files.

OOP solved these problems by co-locating data with the operations allowed on it and hiding internal representation behind well-defined interfaces.

---

## 3. Intuition & Analogy
Think of a **vending machine**:
- **State:** Current balance inserted, inventory counts per slot, selected item code.
- **Behavior:** `insertCoin(amount)`, `selectItem(code)`, `dispense()`, `refund()`.
- **Encapsulation / Boundary:** You cannot reach inside the machine to manually decrement the soda count or alter the internal balance counter. You interact strictly through the front panel buttons (the public interface), and the machine guarantees valid transitions (e.g., it will not dispense without sufficient funds).

---

## 4. How It Works
In OOP, execution proceeds via **message passing** (method calls) between objects rather than top-down procedural calls over global state:

```mermaid
flowchart LR
    C["Caller / Client"] -->|"1. deposit(100)"| A["BankAccount Object"]
    subgraph A["BankAccount Object"]
        S["State: balance = 500"]
        M["Method: deposit(amt)"]
        M -->|"2. Validate & update"| S
    end
    A -->|"3. Return new balance: 600"| C
```

1. A **class** (or prototype in prototype-based languages) defines the blueprint: what fields an object holds and what methods it exposes.
2. **Instantiation** allocates memory for an object and initializes its state.
3. **Message passing** invokes a method on a specific object reference (`account.deposit(100)`).
4. Inside the method, an implicit reference (`this` or `self`) points to the receiving object so the method reads and updates that specific object's state.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Object** | A runtime entity combining state (fields), behavior (methods), and unique identity. |
| **Class** | A compile-time or runtime blueprint defining the structure and behavior shared by a family of objects. |
| **State** | The current values stored in an object's fields at a given point in time. |
| **Behavior** | The set of operations (methods) an object exposes to callers. |
| **Identity** | The property that distinguishes an object from all other objects (typically memory address or unique handle), independent of state. |
| **Message Passing** | Invoking a method on an object, delegating *how* the operation executes to the receiver. |
| **Paradigm** | A fundamental style of structuring and reasoning about computer programs (e.g., procedural, OOP, functional). |

---

## 6. Worked Example / Numerical
Consider modeling a `BankAccount` in **procedural style** vs **OOP style**:

```pseudo
// Procedural: data and logic are separated; invariants can be bypassed
struct AccountData {
    id: string
    balance: float
}

function withdraw(acc: AccountData, amount: float):
    acc.balance = acc.balance - amount

// Buggy caller can bypass rules directly:
myAcc = AccountData("A1", 100.0)
myAcc.balance = -500.0   // Invalid state! Nothing stops this.
```

Now compare the **OOP** model:

```pseudo
class BankAccount:
    private id: string
    private balance: float

    constructor(id: string, initialBalance: float):
        if initialBalance < 0: throw Error("Initial balance cannot be negative")
        this.id = id
        this.balance = initialBalance

    public deposit(amount: float):
        if amount <= 0: throw Error("Deposit must be positive")
        this.balance = this.balance + amount

    public withdraw(amount: float):
        if amount <= 0 or amount > this.balance:
            throw Error("Invalid withdrawal")
        this.balance = this.balance - amount

    public getBalance(): float:
        return this.balance
```

**Trace:**
1. `acc1 = new BankAccount("A1", 100.0)` -> `acc1.balance` is `100.0`.
2. `acc2 = new BankAccount("A2", 100.0)` -> `acc2` has identical state to `acc1`, yet **distinct identity** (`acc1 != acc2` by reference).
3. `acc1.deposit(50.0)` -> `acc1.balance` becomes `150.0`; `acc2.balance` remains `100.0`.
4. `acc1.withdraw(200.0)` -> Rejected by `BankAccount` itself; invariant (`balance >= 0`) is preserved.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Modularity** | Clear boundaries between components; internal changes stay localized. | Over-engineering small scripts into dozens of classes adds boilerplate. |
| **Invariant Enforcement** | Objects guard their own state against invalid mutations. | Mutable shared objects can still cause subtle concurrency bugs if not synchronized. |
| **Domain Modeling** | Maps naturally to real-world and business entities (Order, User, Socket). | Not all problems are entity-centric (e.g., data pipelines, math transforms fit functional style better). |
| **Memory & Performance** | Polymorphic dispatch and object graphs enable flexible extensibility. | Object headers, heap allocations, and pointer chasing can hurt CPU cache locality compared to flat arrays (Data-Oriented Design). |

---

## 8. Comparison Table
| Dimension | Procedural Programming | Object-Oriented Programming (OOP) | Functional Programming (FP) |
| :--- | :--- | :--- | :--- |
| **Primary Unit** | Function / Procedure | Object (State + Behavior) | Pure Function & Immutable Value |
| **State Management** | Global or passed mutable structs | Encapsulated mutable/immutable state inside objects | Avoids mutable state; transforms values |
| **Data vs. Logic** | Strictly separated | Bundled together | Separated (data types + pure functions) |
| **Extensibility** | Add new functions; harder to add new data variants | Easy to add new types (subclasses); harder to add new operations across types | Easy to add new functions; algebraic data types |
| **Best Fit** | Systems utilities, OS kernels, embedded C | Enterprise domains, GUIs, simulations, SDKs | Data pipelines, compilers, concurrent/stateless services |

---

## 9. Real-World Usage
- **GUI Frameworks:** Buttons, windows, and text boxes are objects holding visual state (coordinates, text) and handling events (`onClick()`, `render()`).
- **Enterprise Backends (Java/C#/Python):** Domain entities (`Order`, `Invoice`, `PaymentGateway`) encapsulate business rules and interact via service interfaces.
- **Game Engines:** Entities, components, physics bodies, and cameras manage frame-by-frame state and respond to update messages.
- **Standard Libraries:** File handles, network sockets, and database connections wrap OS resources as objects with lifecycle methods (`open()`, `read()`, `close()`).

---

## 10. Common Misconceptions
1. **"OOP is only about inheritance."**
   False. Alan Kay (who coined the term) emphasized **messaging**, **local retention and protection of state (encapsulation)**, and **late binding**—not deep inheritance trees.
2. **"Using classes means you are writing OOP."**
   False. Writing a `Utils` class with 20 static methods operating on public data bags (anemic domain model) is procedural code wrapped in class syntax.
3. **"OOP and Functional Programming are mutually exclusive."**
   False. Modern languages (Java, Kotlin, Scala, Python, TypeScript) blend both: immutable objects, pure methods, and higher-order functions inside an object-oriented architecture.
4. **"OOP is always slower than procedural code."**
   False. Modern JIT compilers (HotSpot JVM, V8) inline virtual calls and optimize away allocations (escape analysis), though pointer-heavy object graphs can reduce cache locality in tight numeric loops.

---

## 11. Quick Revision
- OOP organizes software around **objects** bundling **state**, **behavior**, and **identity**.
- It emerged to solve global-state fragility and scattered logic in large procedural codebases.
- Objects communicate via **message passing** (method invocation) and protect their own **invariants**.
- A **class** is the blueprint; an **object** is a concrete runtime instance.
- OOP is not synonymous with inheritance; encapsulation and clear boundaries matter more.
- Modern systems combine OOP structure with functional practices (immutability, pure transformations).
- **1-Minute Spoken Interview Answer:** "Object-Oriented Programming is a paradigm that models software as interacting objects, where each object bundles its own state, behavior, and unique identity. It exists to manage complexity in large codebases by keeping data close to the logic that operates on it, enforcing invariants through encapsulation instead of exposing raw structs to global functions. While procedural code separates data and functions and functional programming favors immutable data with pure functions, OOP excels at modeling stateful domain entities and extensible plug-in architectures."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is Object-Oriented Programming, and what are its core building blocks?</summary>

- **Concise Answer (2–5 sentences):** OOP is a programming paradigm centered on objects that combine data (state) and the methods (behavior) that operate on that data. Its core building blocks are classes (blueprints), objects (runtime instances), and the four pillars: encapsulation, abstraction, inheritance, and polymorphism. Objects interact by sending messages (calling methods) rather than directly mutating each other's internals.
- **Go Deeper:** Every object has three characteristics: state (field values), behavior (exposed methods), and identity (distinctness from other instances). Organizing code around these units localizes change and lets each object enforce its own invariants.
- **Likely Follow-Up:** *Is JavaScript OOP without traditional classes?* Yes—OOP does not require classes; prototype-based languages (like JavaScript prior to ES6 class syntax) implement OOP by delegating directly from object to object.
- **Common Trap:** Listing only the four pillars without mentioning state, behavior, identity, or message passing.
</details>

<details>
<summary>2. [Basic] What is the difference between procedural programming and OOP?</summary>

- **Concise Answer (2–5 sentences):** Procedural programming decomposes a problem into a sequence of functions that operate on separate, often shared data structures. OOP decomposes a problem into objects that bundle state and behavior together, hiding internal data behind public methods. As a result, OOP makes it easier to enforce data invariants and localize changes when internal representations evolve.
- **Go Deeper:** In procedural C, changing a `struct` field requires auditing every function that reads or writes that field. In OOP, if fields are private, only the class's own methods need updating while callers continue using the same public API.
- **Likely Follow-Up:** *When would you still choose procedural style?* For low-level OS kernels, small CLI scripts, or tight numerical loops where flat arrays and minimal abstraction yield better cache locality.
- **Common Trap:** Claiming procedural code cannot be modular—C modules use opaque pointers (`FILE*`), which achieve encapsulation manually without language-level OOP syntax.
</details>

<details>
<summary>3. [Basic] What are state, behavior, and identity of an object?</summary>

- **Concise Answer (2–5 sentences):** State is the current data stored in an object's fields. Behavior is the set of operations the object can perform via its methods. Identity is what makes an object unique—two objects can have identical state and behavior yet remain distinct instances in memory.
- **Go Deeper:** For example, two `User` objects both named `"Alice"` with `age = 30` have identical state, but they are different objects if they have different identities (memory addresses or primary keys). Value objects (like `Money(10, "USD")`) often override equality to compare state rather than identity.
- **Likely Follow-Up:** *How do languages check identity vs. state equality?* In Java, `==` checks reference identity while `.equals()` checks logical state equality; in Python, `is` checks identity while `==` checks equality.
- **Common Trap:** Confusing state equality with object identity.
</details>

<details>
<summary>4. [Intermediate] Why is simply putting functions inside a class not true OOP?</summary>

- **Concise Answer (2–5 sentences):** Putting static utility functions inside a class or creating classes with only public getters/setters and no behavior ("anemic domain model") is just procedural programming using class syntax. True OOP requires objects to own both their data and the business rules that govern transitions of that data.
- **Go Deeper:** When a `OrderService` pulls raw fields out of an `Order` object, runs `if/else` logic, and sets fields back on `Order`, `Order` is just a passive struct. Moving `order.confirm()` or `order.cancel()` onto `Order` itself enforces invariants in one place.
- **Likely Follow-Up:** *What principle captures this?* "Tell, Don't Ask"—tell an object what to do rather than asking for its data and deciding externally.
- **Common Trap:** Assuming any code in Java or C# is automatically object-oriented.
</details>

<details>
<summary>5. [Intermediate] How do OOP and Functional Programming (FP) differ in handling state?</summary>

- **Concise Answer (2–5 sentences):** Traditional OOP encapsulates mutable state inside objects and controls how methods mutate it. FP avoids mutable state altogether, treating data as immutable values and expressing computation as pure functions that return new values without side effects. Modern OOP systems frequently adopt FP ideas—such as immutable value objects—to reduce concurrency bugs.
- **Go Deeper:** Mutable state makes reasoning about concurrent threads harder because two threads can interleave mutations on the same object. Immutable objects in OOP bridge both worlds: they provide object structure and polymorphism while remaining inherently thread-safe.
- **Likely Follow-Up:** *What is the Expression Problem?* OOP makes it easy to add new data types (subclasses) without changing existing code, whereas FP makes it easy to add new operations (functions) over fixed data types.
- **Common Trap:** Treating OOP and FP as strict opposites; most modern production codebases are multi-paradigm.
</details>

<details>
<summary>6. [Intermediate] What did Alan Kay mean by "message passing" in OOP?</summary>

- **Concise Answer (2–5 sentences):** Message passing means a caller sends a request to an object without knowing or caring about the receiver's internal implementation or concrete type. The receiving object decides *how* to fulfill the request—potentially dispatching to a subclass implementation at runtime. This decouples the sender from the receiver's internal representation.
- **Go Deeper:** In statically typed languages like Java or C++, message passing is implemented via virtual method dispatch (`obj.draw()`). In dynamic languages like Smalltalk or Ruby, objects literally look up message selectors at runtime and can even intercept unknown messages.
- **Likely Follow-Up:** *How does late binding relate to message passing?* Late (dynamic) binding resolves which method body to execute at runtime based on the receiver's actual type, enabling polymorphism.
- **Common Trap:** Thinking message passing in OOP literally means network queues like Kafka or RabbitMQ.
</details>

<details>
<summary>7. [Advanced] When can OOP hurt performance, and what is Data-Oriented Design?</summary>

- **Concise Answer (2–5 sentences):** OOP encourages heap-allocated objects connected by pointers, which can scatter related data across memory and cause CPU cache misses during tight loops. Virtual method calls can also inhibit inlining if the call site is megamorphic. Data-Oriented Design (DOD) counters this by organizing data into contiguous arrays (Structure of Arrays) to maximize CPU cache utilization.
- **Go Deeper:** In a game engine updating 100,000 particle positions, an `ArrayList<Particle>` (Array of Structures) requires dereferencing 100,000 heap pointers and pulling unused fields (color, name) into cache lines. Storing `float[] x, float[] y` contiguously lets the CPU prefetcher and SIMD instructions process positions at peak bandwidth.
- **Likely Follow-Up:** *Does this mean OOP shouldn't be used in games?* No—OOP/composition is used for high-level architecture, while hot inner loops use data-oriented layouts.
- **Common Trap:** Claiming OOP is "always slow" or ignoring cache locality when discussing performance.
</details>

<details>
<summary>8. [Advanced] Are languages without classes (like JavaScript prototypes or Go structs/interfaces) still object-oriented?</summary>

- **Concise Answer (2–5 sentences):** Yes, class-based inheritance is only one way to implement OOP. Prototype-based languages (JavaScript) create objects directly and share behavior via prototype delegation, while Go uses structs with receiver methods and structural interfaces to achieve encapsulation and polymorphism without classes or inheritance.
- **Go Deeper:** OOP is defined by its core properties—encapsulation, abstraction, and polymorphism—not by the `class` keyword. Go's implicit interface satisfaction (`io.Reader`) provides strong polymorphic decoupling even without `extends`.
- **Likely Follow-Up:** *What is duck typing?* In dynamic languages like Python, an object's suitability is determined by the presence of required methods/properties at runtime rather than its class hierarchy.
- **Common Trap:** Equating OOP strictly with class-based languages like Java and C++.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Identify what is wrong with this procedural-style class design and refactor it into proper OOP:
```pseudo
class Rectangle:
    public width: float
    public height: float

// External code:
r = new Rectangle()
r.width = -5
r.height = 10
area = r.width * r.height
```

<details>
<summary>Solution</summary>

The `Rectangle` class is just a passive data bag with public fields, allowing invalid negative dimensions and duplicating the area calculation externally. Refactor by encapsulating fields, validating in the constructor/setters, and moving `area()` onto the object:
```pseudo
class Rectangle:
    private width: float
    private height: float

    constructor(width: float, height: float):
        if width <= 0 or height <= 0:
            throw Error("Dimensions must be positive")
        this.width = width
        this.height = height

    public area(): float:
        return this.width * this.height
```
</details>

**Problem 2:** Given two objects `a = new User("Sam")` and `b = new User("Sam")`, explain why `a` and `b` have the same state but different identities, and name one scenario where you want equality based on identity vs. state.

<details>
<summary>Solution</summary>

`a` and `b` are two separate allocations in memory, so their **identities** differ (`a` is not `b`), even though their **state** (`name = "Sam"`) is identical.
- **Identity equality:** Comparing two `Thread` or `DatabaseConnection` objects (two separate connections with the same URL are still distinct resources).
- **State equality:** Comparing two `Money(50, "USD")` value objects (two $50 bills have the same value and are interchangeable).
</details>

---

## 14. Further Reading
- [Oracle Java Tutorials — Object-Oriented Programming Concepts](https://docs.oracle.com/javase/tutorial/java/concepts/)
- [MDN Web Docs — Object-oriented programming](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object-oriented_programming)
- [Python Official Docs — Classes](https://docs.python.org/3/tutorial/classes.html)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Classes, Objects & Constructors](./01-classes-objects-constructors.md)
