# Object-Oriented Programming Interview Question Bank

> **Target Count:** 108 graded `<details>` questions + 40 rapid-fire one-liners | **Editorial Importance:** Core / Common / Advanced

---

## 1. How to Structure Your Answer
1. **Direct Answer First:** State the definition, design rule, or outcome in 1–2 crisp sentences before diving into internals.
2. **Mechanism:** Explain how the compiler, runtime, or object model implements it (e.g., `vtable`/`vptr` dispatch, C3 MRO, RAII, type erasure, `hashCode`/`equals` contract) or give a concrete example.
3. **Trade-Offs ("It Depends"):** Name the deciding factors—coupling, testability, runtime overhead, extensibility, or language constraints—and call out common edge cases.

---

## 2. Rapid-Fire One-Liners

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 1 | What are the four pillars of OOP? | Encapsulation, Abstraction, Inheritance, and Polymorphism. |
| 2 | Class vs Object? | A class is a compile-time/static blueprint (type); an object is a runtime instance allocated with its own state. |
| 3 | Encapsulation vs Abstraction? | Encapsulation hides internal state and enforces invariants; abstraction exposes *what* an object does while hiding *how*. |
| 4 | What is `this` (or `self`)? | An implicit reference/pointer to the current receiver object on which a non-static method was invoked. |
| 5 | Static vs Instance member? | Static members belong to the class itself (one shared copy); instance members belong to each individual object. |
| 6 | Shallow Copy vs Deep Copy? | Shallow copy duplicates top-level fields and shares nested references; deep copy recursively clones all referenced objects. |
| 7 | Value Semantics vs Reference Semantics? | Value semantics copy the actual data on assignment; reference semantics copy only a pointer/handle to a shared object. |
| 8 | What is an Immutable Object? | An object whose state cannot be modified after construction (e.g., Java `String`, Python `tuple`). |
| 9 | What is a Constructor? | A special method invoked automatically at object creation to establish class invariants and initialise fields. |
| 10 | What is a Destructor? | A special method run when an object's lifetime ends to deterministically release acquired resources (C++ RAII). |
| 11 | Why should a base-class destructor be `virtual` in C++? | So `delete basePtr` dispatches to the derived destructor first; otherwise, derived resources leak (undefined behaviour). |
| 12 | What is RAII? | Resource Acquisition Is Initialisation—tying resource lifetime (memory, locks, sockets) to stack object scope. |
| 13 | What is Object Slicing? | Assigning a derived object *by value* to a base-type variable in C++, stripping away derived fields and `vtable` identity. |
| 14 | What is the Rule of Zero in C++? | Design classes without raw resource ownership (using smart pointers/containers) so no custom destructor or copy/move ops are needed. |
| 15 | High Cohesion vs Low Coupling? | High cohesion keeps related responsibilities together inside a module; low coupling minimises dependencies between modules. |
| 16 | What is the Law of Demeter? | Principle of Least Knowledge: an object should only talk to its immediate collaborators, avoiding chained calls like `a.getB().getC()`. |
| 17 | Inheritance ("is-a") vs Composition ("has-a")? | Inheritance reuses via subclassing (static, white-box); composition delegates to injected collaborators (dynamic, black-box). |
| 18 | What is the Fragile Base Class problem? | Subtle, seemingly safe changes in a superclass break subclasses because subclasses depend on base implementation details. |
| 19 | What is the Diamond Problem? | Ambiguity when a class inherits from two parents that share a common ancestor, resolved via `virtual` inheritance (C++) or MRO (Python). |
| 20 | Association vs Aggregation vs Composition? | Association = peer link; Aggregation = shared "has-a" (part outlives whole); Composition = exclusive "owns-a" (part dies with whole). |
| 21 | Method Overloading vs Method Overriding? | Overloading = same name, different parameters (compile-time); Overriding = subclass redefines parent method with identical signature (runtime). |
| 22 | Static (Early) vs Dynamic (Late) Binding? | Static binding resolves the target function at compile time; dynamic binding resolves it at runtime via `vtable` / method lookup. |
| 23 | What is a `vtable` and `vptr`? | `vtable` is a per-class table of virtual function pointers; `vptr` is a hidden per-object pointer to its class's `vtable`. |
| 24 | What is a Covariant Return Type? | An overriding method returning a more specific subtype than the overridden base method's return type. |
| 25 | What is Double Dispatch? | Selecting a method based on the runtime types of *two* objects (e.g., Visitor pattern), since standard OOP only dispatches on the receiver. |
| 26 | Interface vs Abstract Class? | An interface defines a capability contract ("can-do") with no instance state; an abstract class can hold state, constructors, and partial implementation. |
| 27 | What is a Marker Interface? | An empty interface with no methods (e.g., `Serializable`) used to tag a class with metadata for runtime/compiler checks. |
| 28 | What does "Program to an interface, not an implementation" mean? | Depend on abstract types/contracts rather than concrete classes so implementations can be swapped or mocked without changing callers. |
| 29 | What is the Single Responsibility Principle (SRP)? | A class should have only one reason to change—i.e., serve a single actor or cohesive responsibility. |
| 30 | What is the Open/Closed Principle (OCP)? | Software entities should be open for extension (new behaviour via polymorphism) but closed for modification of existing tested code. |
| 31 | What is the Liskov Substitution Principle (LSP)? | Subtypes must be behaviourally substitutable for their base types without altering correctness or breaking invariants. |
| 32 | What is the Interface Segregation Principle (ISP)? | Split fat interfaces into small, role-specific ones so clients aren't forced to depend on methods they don't use. |
| 33 | What is the Dependency Inversion Principle (DIP)? | High-level policy modules should depend on abstractions, not low-level concrete details. |
| 34 | What is Dependency Injection (DI)? | Passing a class's dependencies from the outside (constructor/setter) instead of instantiating them with `new` inside the class. |
| 35 | What is an Anemic Domain Model? | Domain objects that hold only data + getters/setters while all business logic lives in external service classes—essentially procedural code. |
| 36 | Java `==` vs `.equals()`? | `==` compares primitive values or object reference addresses; `.equals()` compares logical value equality (and must pair with `hashCode()`). |
| 37 | What is Type Erasure in Java Generics? | The compiler strips generic type parameters (`List<String>` -> `List`) at compile time and inserts casts, so generic types don't exist at runtime. |
| 38 | What is Python's MRO? | Method Resolution Order—the deterministic C3 linearisation order Python uses to search base classes during attribute/method lookup. |
| 39 | Why are mutable default arguments dangerous in Python? | Default arguments (`def f(x=[])`) are evaluated *once* at function definition time and shared across all subsequent calls. |
| 40 | How does `this` behave in JavaScript arrow functions vs regular functions? | Regular functions bind `this` dynamically based on the *call site*; arrow functions capture `this` lexically from the enclosing scope. |

---

## 3. Questions by Topic & Difficulty

### Topic 1: OOP Foundations, Classes & Objects

<details>
<summary>[Basic] 1. What is the difference between Encapsulation and Abstraction?</summary>

- **Concise Answer:** **Abstraction** hides implementation complexity by exposing only a simplified, relevant interface (*what* an object does). **Encapsulation** bundles data and behaviour together and restricts direct access to internal state to protect class invariants (*how* data is guarded).
- **Go Deeper:** Think of a car: the steering wheel and pedals are **abstraction** (you don't need to understand fuel injection to drive), while the locked engine bay and ECU validation preventing you from shifting directly from 100 km/h into Reverse are **encapsulation**. In code, a `BankAccount` class *abstracts* `withdraw(amount)` while *encapsulating* `private balance` so callers cannot set `balance = -500`.
- **Likely Follow-Up:** Can you have encapsulation without abstraction, or vice versa? Yes—exposing 20 public getters/setters for every field gives weak abstraction, and a pure `interface` gives abstraction without encapsulating any state.
- **Common Trap:** Treating them as synonyms, or claiming encapsulation just means "making fields private and adding getters/setters."
</details>

<details>
<summary>[Basic] 2. What is the difference between a Class and an Object, and where do they live in memory?</summary>

- **Concise Answer:** A **class** is a static blueprint defining structure (fields) and behaviour (methods); an **object** is a concrete runtime instance created from that blueprint. Class metadata and method bytecode live once in static/method memory, whereas each object instance is allocated (typically on the heap, or stack in C++) with its own copy of instance fields.
- **Go Deeper:** In the JVM, class metadata (method tables, static fields, constant pool) resides in **Metaspace**, while object instances live on the **Heap** with an object header (mark word + klass pointer) followed by instance fields. In C++, a class has zero runtime footprint unless it has `static` data or a `vtable`; objects can live on either the **Stack** (automatic storage) or **Heap** (`new`/`make_unique`).
- **Likely Follow-Up:** How does a method know *which* object's fields to read if methods are stored only once per class? The compiler passes an implicit `this` (or `self`) pointer as a hidden first argument to every non-static method.
- **Common Trap:** Saying "every object stores its own copy of all its methods in memory."
</details>

<details>
<summary>[Basic] 3. Explain Value Semantics vs Reference Semantics with an example.</summary>

- **Concise Answer:** Under **value semantics**, variables hold the actual data, so assignment and parameter passing create an independent copy. Under **reference semantics**, variables hold a pointer/reference to an object, so assignment copies the reference and both variables alias the same underlying instance.
- **Go Deeper:** In C++, `Point a = b;` copies `x` and `y` by value—mutating `a.x` never affects `b.x`. In Java, Python, and JavaScript, object variables use reference semantics: `a = b` makes both point to the same heap object, so `a.x = 10` mutates `b.x` too (unless the type is immutable like `String` or `int`).
- **Likely Follow-Up:** What are the trade-offs? Value semantics prevent aliasing bugs and improve CPU cache locality, while reference semantics avoid expensive copies of large objects and enable runtime polymorphism.
- **Common Trap:** Confusing "Java passes object references by value" with "pass by reference"—Java is strictly pass-by-value, where the *value* being copied is the reference itself.
</details>

<details>
<summary>[Basic] 4. What is the difference between Shallow Copy and Deep Copy?</summary>

- **Concise Answer:** A **shallow copy** creates a new top-level object and copies primitive fields, but copies *references* for nested objects—so original and copy share nested mutable state. A **deep copy** recursively duplicates every referenced object so the copy is completely independent.
- **Go Deeper:**
```text
Shallow Copy:  orig.items ──┐
                            ├──> [1, 2, 3]  (shared!)
               copy.items ──┘

Deep Copy:     orig.items ──> [1, 2, 3]
               copy.items ──> [1, 2, 3]     (independent!)
```
In Python, `copy.copy()` is shallow and `copy.deepcopy()` is deep. Deep copying must also track visited objects in a memo map to handle **cyclic object graphs** without infinite recursion.
- **Likely Follow-Up:** When is shallow copy actually preferred? When nested objects are **immutable** (e.g., `String`, `Integer`), because sharing immutable state is safe and avoids unnecessary allocations.
- **Common Trap:** Assuming `Object.clone()` in Java or spread syntax `{...obj}` in JavaScript performs a deep copy—both are shallow!
</details>

<details>
<summary>[Intermediate] 5. How do you design a truly Immutable Class, and why are immutable objects valuable?</summary>

- **Concise Answer:** To make a class immutable: (1) declare the class `final` (or prevent subclassing), (2) make all fields `private` and `final`/`readonly`, (3) provide no mutator methods, and (4) perform **defensive copies** for any mutable objects passed into the constructor or returned by getters.
- **Go Deeper:** If a `Person` class holds a `private final Date birthDate`, a caller who still holds the original `Date` reference could mutate it externally unless the constructor stores `new Date(birthDate.getTime())` and `getBirthDate()` returns a fresh copy. Immutable objects are inherently **thread-safe** (no synchronisation needed), safe as `HashMap`/`Set` keys, and easy to reason about.
- **Likely Follow-Up:** What is the downside of immutability? Every state change allocates a new object, which can increase GC pressure in tight loops (e.g., concatenating strings in a loop without `StringBuilder`).
- **Common Trap:** Forgetting defensive copies on mutable fields (like arrays, `List`, or `Date`) and thinking `final` on the field alone makes the object immutable.
</details>

<details>
<summary>[Basic] 6. Static vs Instance members: when should you use `static`?</summary>

- **Concise Answer:** **Static** members belong to the class and exist once per classloader/program, accessible without an instance; **instance** members belong to each object. Use `static` for stateless utility functions, constants, or factory methods—never for mutable shared state unless carefully synchronised.
- **Go Deeper:** Static methods cannot access instance fields or `this`, and in languages like Java/C++ they are **statically bound** (cannot be overridden polymorphically, only hidden). Overusing `static` for global mutable state creates hidden dependencies, breaks unit-test isolation, and prevents polymorphic mocking.
- **Likely Follow-Up:** Can a static method be overloaded? Yes, overloading is resolved at compile time by parameter signature.
- **Common Trap:** Saying "static methods can be overridden in subclasses"—they are *hidden*, not overridden, because dispatch uses the reference's compile-time type.
</details>

<details>
<summary>[Basic] 7. What is the difference between Identity and Equality?</summary>

- **Concise Answer:** **Identity** checks whether two references point to the exact same object in memory (`==` in Java, `is` in Python, `===` in JS). **Equality** checks whether two distinct objects represent the same logical value (`.equals()` in Java, `==` / `__eq__()` in Python).
- **Go Deeper:** Two `new String("abc")` objects have different **identities** (different heap addresses) but equal **values**. Value Objects (like `Money(100, "USD")`) are defined purely by value equality, whereas Entities (like `User(id=42)`) are often compared by their unique identifier.
- **Likely Follow-Up:** What happens if you override `.equals()` in Java without overriding `hashCode()`? Hash-based collections (`HashMap`, `HashSet`) will break: two equal objects may hash to different buckets and fail lookups.
- **Common Trap:** Using `==` for string/object value comparison in Java or `is` for string/integer comparison in Python (which only works accidentally for small interned/cached values).
</details>

<details>
<summary>[Intermediate] 8. How does OOP compare to Procedural Programming and Functional Programming?</summary>

- **Concise Answer:** **Procedural** separates data structs from functions that operate on them; **OOP** bundles data and behaviour into objects with encapsulated state and polymorphic dispatch; **Functional** treats computation as pure functions over immutable data, avoiding shared mutable state.
- **Go Deeper:** In the **Expression Problem**, OOP makes it easy to add new *data variants* (new subclasses implementing an interface) without touching existing code, whereas adding a new *operation* requires updating every class. FP/pattern-matching is the dual: easy to add new *operations*, harder to add new *variants*. Modern languages (Java, Kotlin, Python, Rust) blend OOP encapsulation with FP immutability and higher-order functions.
- **Likely Follow-Up:** When is OOP a poor fit? Pure data-transformation pipelines, heavy mathematical/scientific kernels, or tiny scripts where class hierarchies add ceremony without domain complexity.
- **Common Trap:** Claiming OOP is "always better" than procedural or FP instead of discussing the Expression Problem and state-management trade-offs.
</details>

<details>
<summary>[Intermediate] 9. What is a Class Invariant, and how do OOP constructs protect it?</summary>

- **Concise Answer:** A **class invariant** is a condition that must hold true for an object throughout its entire lifetime (e.g., `balance >= 0`, or `start <= end` in a `DateRange`). Constructors establish the invariant, private fields prevent external tampering, and public methods validate transitions so the invariant is never violated.
- **Go Deeper:** If `DateRange` exposes public `start` and `end` fields (or raw setters), a caller can set `start > end`, leaving the object in an invalid state. By making fields `private` and exposing `reschedule(newStart, newEnd)` that validates `newStart <= newEnd` atomically, the invariant is guaranteed.
- **Likely Follow-Up:** What happens if a constructor throws an exception before finishing? The object is never constructed/published, preventing a half-valid object from escaping.
- **Common Trap:** Exposing unvalidated setters for every private field, which completely defeats invariant protection.
</details>

<details>
<summary>[Intermediate] 10. What is the difference between a Value Object and an Entity in OOP?</summary>

- **Concise Answer:** An **Entity** has a distinct identity that persists across state changes (e.g., `Order`, `User` with `id`), while a **Value Object** has no identity and is defined solely by its attribute values (e.g., `Money`, `Address`, `Color`).
- **Go Deeper:** Value Objects should almost always be **immutable** and implement value-based equality (`equals`/`hashCode`). Two `Money(50, "USD")` instances are completely interchangeable; two `User` objects with the same name `"Alice"` are still different people if their `userId` differs.
- **Likely Follow-Up:** Why prefer Value Objects over raw primitives (like `double` for money or `String` for email)? To avoid **Primitive Obsession**—wrapping them in a Value Object centralises validation and currency/unit safety at the type level.
- **Common Trap:** Making Value Objects mutable, which causes aliasing bugs when shared across entities.
</details>

<details>
<summary>[Basic] 11. What is the implicit `this` (or `self`) pointer, and what happens inside a `static` method?</summary>

- **Concise Answer:** `this` is a hidden parameter passed by the compiler/runtime to every non-static method, pointing to the receiver object. `static` methods have no receiver object, so `this` does not exist inside them.
- **Go Deeper:** A method call `account.deposit(100)` compiles roughly to `Account_deposit(&account, 100)`. Because `static` methods lack a `this` pointer, they cannot read instance fields or call instance methods directly without an explicit object reference. In C++, marking a method `const` changes `this` from `T* const` to `const T* const`.
- **Likely Follow-Up:** Can `this` ever be `null` in C++ or Java? In Java, calling a method on `null` throws `NullPointerException` before entering the method; in C++, calling a non-virtual method on a `nullptr` is Undefined Behaviour (even if it "appears" to work when no fields are accessed).
- **Common Trap:** Thinking `this` is stored inside every object's memory layout—it is a parameter passed on the stack/register during method calls, not an object field.
</details>

<details>
<summary>[Advanced] 12. How is an object laid out in memory (padding, alignment, and object headers)?</summary>

- **Concise Answer:** Objects contain their instance fields aligned to CPU word boundaries (with **padding bytes** inserted between fields if needed), plus runtime metadata—such as a `vptr` in C++ (if polymorphic) or a **mark word + class pointer** header in managed runtimes like the JVM.
- **Go Deeper:** On a 64-bit system, a `char` (1 byte) followed by a `long` (8 bytes) in a C++ `struct` results in 7 bytes of internal padding so the `long` sits on an 8-byte boundary (16 bytes total). Reordering fields from largest to smallest minimises padding. In the JVM (HotSpot), every object also carries a 12–16 byte header for GC state, lock/hashcode bits, and class metadata.
- **Likely Follow-Up:** Why does alignment matter for performance? Misaligned reads can require two memory bus cycles or trigger hardware faults on strict architectures, and poor packing wastes L1/L2 cache lines.
- **Common Trap:** Assuming `sizeof(Class)` equals the sum of its field sizes without accounting for alignment padding or `vptr`.
</details>

---

### Topic 2: Constructors, Destructors & Lifecycle Management

<details>
<summary>[Basic] 13. What is Constructor Chaining, and in what order do constructors execute in an inheritance hierarchy?</summary>

- **Concise Answer:** Constructor chaining is when one constructor invokes another in the same class (`this(...)`) or its parent class (`super(...)`). Execution always runs **top-down**: base class fields and constructor run first, followed by derived class fields and constructor.
- **Go Deeper:** Base state must be valid before derived logic runs because the derived class may depend on inherited invariants. In Java, if you don't explicitly write `super(...)` or `this(...)`, the compiler inserts `super()` as the first line. In C++, base constructors run before member initialiser lists, which run before the constructor body.
- **Likely Follow-Up:** In what order do *destructors* run? Exact reverse (**bottom-up**): derived destructor first, then derived members, then base destructor.
- **Common Trap:** Thinking the derived constructor body executes before `super()`, or forgetting that calling `this(...)` and `super(...)` in the same constructor is illegal in Java.
</details>

<details>
<summary>[Basic] 14. Why and when would you make a Constructor `private`?</summary>

- **Concise Answer:** A `private` constructor prevents external code from calling `new` directly, forcing instantiation through controlled static factory methods, Builders, or a Singleton accessor—or preventing instantiation altogether for utility classes.
- **Go Deeper:** Common use cases: (1) **Utility classes** (`Math`, `Collections`) with only static methods, (2) **Static Factory Methods** (`Optional.of()`, `LocalDate.of()`) that give descriptive names or return cached/subtype instances, (3) **Builder pattern** where `Builder.build()` calls the private constructor, and (4) **Singleton** pattern.
- **Likely Follow-Up:** What happens if a class has a `private` constructor—can it be subclassed? Not externally (in Java/C#), because subclass constructors must call `super()`.
- **Common Trap:** Leaving a utility class with an implicit public default constructor instead of a `private` one (which allows meaningless `new MathUtils()` calls).
</details>

<details>
<summary>[Intermediate] 15. Why is a `virtual` Destructor mandatory in a polymorphic C++ base class?</summary>

- **Concise Answer:** Without a `virtual` destructor, deleting a derived object through a `Base*` pointer (`delete basePtr;`) invokes *only* `Base::~Base()` via static binding, skipping `Derived::~Derived()`, leaking derived resources, and causing **Undefined Behaviour**.
- **Go Deeper:** Marking `virtual ~Base() = default;` puts the destructor into the `vtable`. When `delete basePtr` executes, it looks up the runtime type's destructor via `vptr -> vtable`, runs `~Derived()`, and then chains up to `~Base()`. Note: in Java/C#, GC handles object memory and there are no C++-style destructors.
- **Likely Follow-Up:** Should *every* C++ class have a `virtual` destructor? No—only classes intended for polymorphic deletion via base pointers; otherwise you pay the memory cost of a `vptr` per object unnecessarily.
- **Common Trap:** Assuming C++ automatically chains to `~Derived()` just because the object was allocated with `new Derived()`.
</details>

<details>
<summary>[Intermediate] 16. Explain RAII (Resource Acquisition Is Initialisation) and why it matters.</summary>

- **Concise Answer:** **RAII** binds the lifecycle of a resource (heap memory, file handles, mutexes, sockets) to the lifetime of a stack-allocated object: the resource is acquired in the constructor and deterministically released in the destructor when the object goes out of scope.
- **Go Deeper:** Even if an exception is thrown mid-function, **stack unwinding** guarantees destructors of all local objects run, preventing resource leaks without repetitive `try/finally` blocks. Examples: `std::unique_ptr`, `std::lock_guard`, `std::fstream` in C++. Managed languages approximate RAII with `try-with-resources` (Java `AutoCloseable`), `using` (C# `IDisposable`), and `with` (Python context managers).
- **Likely Follow-Up:** Why can't Garbage Collection replace RAII for non-memory resources? GC is non-deterministic and only tracks memory pressure—you can run out of OS file descriptors or database connections long before GC runs.
- **Common Trap:** Thinking RAII is only about memory management; its biggest value is deterministic cleanup of locks, files, and network handles.
</details>

<details>
<summary>[Intermediate] 17. What is Object Slicing in C++, and how do you prevent it?</summary>

- **Concise Answer:** **Object slicing** occurs when a `Derived` object is copied or assigned **by value** into a `Base` variable (`Base b = derivedObj;`), silently discarding all `Derived`-specific fields and resetting `vptr` to `Base`'s `vtable`.
- **Go Deeper:** Because a `Base` stack variable only has enough bytes for `Base`, copying `Derived` into it literally slices off the extra derived members. Prevent it by: (1) passing polymorphic objects by **reference or pointer** (`const Base&`, `std::unique_ptr<Base>`), (2) deleting the base copy constructor/assignment if the base is polymorphic (`Base(const Base&) = delete;`), or (3) making base classes abstract.
- **Likely Follow-Up:** Does object slicing happen in Java or Python? No, because variables in Java/Python hold *references* to heap objects rather than storing objects inline by value.
- **Common Trap:** Passing polymorphic parameters by value (`void draw(Shape s)`) in C++ and wondering why `Circle::draw()` isn't called.
</details>

<details>
<summary>[Advanced] 18. Explain the Rule of Zero, Rule of Three, and Rule of Five in C++.</summary>

- **Concise Answer:** The **Rule of Three** states that if a class manually defines a destructor, copy constructor, or copy assignment operator, it likely needs all three. The **Rule of Five** adds move constructor and move assignment (C++11). The **Rule of Zero** says: avoid manual resource management altogether by using RAII wrappers (`unique_ptr`, `vector`), so you write *none* of the five.
- **Go Deeper:** If a class owns a raw `int*` and only defines `~MyClass()` without a copy constructor, the compiler-generated copy constructor performs a shallow pointer copy—leading to a **double free** when both objects destruct. Using `std::unique_ptr` or `std::vector` delegates ownership to well-tested types, giving Rule of Zero safety.
- **Likely Follow-Up:** What happens if you declare a custom destructor in C++11+? The compiler suppresses automatic generation of move operations (and deprecates implicit copy generation), potentially silently degrading moves into copies.
- **Common Trap:** Implementing a copy constructor without `operator=` (or vice versa), or forgetting self-assignment checks (`if (this == &other) return *this;`) in copy assignment.
</details>

<details>
<summary>[Intermediate] 19. What is the difference between a Copy Constructor and a Copy Assignment Operator?</summary>

- **Concise Answer:** A **copy constructor** creates a *brand-new* object from an existing one (`MyClass b = a;` or `MyClass b(a);`), while a **copy assignment operator** overwrites an *already-existing* object (`b = a;`), meaning it must first clean up `b`'s old resources.
- **Go Deeper:** Because `b` already exists during `b = a`, copy assignment must handle: (1) self-assignment (`a = a`), (2) releasing `b`'s previous resource, and (3) exception safety if allocating the new copy fails. The **Copy-and-Swap idiom** solves all three cleanly by taking the parameter by value (invoking the copy constructor) and swapping internals with `this`.
- **Likely Follow-Up:** Which one is called in `MyClass b = a;`? The **copy constructor** (initialisation syntax), NOT `operator=`, even though `=` appears!
- **Common Trap:** Assuming `MyClass b = a;` calls the assignment operator.
</details>

<details>
<summary>[Advanced] 20. Explain Move Semantics (`&&`) and why `noexcept` matters on move constructors.</summary>

- **Concise Answer:** **Move semantics** transfer ownership of internal resources (e.g., heap buffers) from a temporary/expiring **rvalue** (`T&&`) to a new object in $O(1)$ time instead of deep-copying. Marking move constructors `noexcept` allows containers like `std::vector` to move elements during reallocation instead of falling back to slow copies.
- **Go Deeper:** When `std::vector` grows its capacity, it must provide the **strong exception guarantee** (if moving element #5 throws, the old buffer must remain intact). If the element's move constructor is not `noexcept`, `std::vector` refuses to move and conservatively copies every element. After a move, the source object must be left in a **valid but unspecified state** (e.g., pointer set to `nullptr`) so its destructor runs safely.
- **Likely Follow-Up:** What does `std::move(x)` actually do at runtime? Nothing—it is purely a compile-time `static_cast<T&&>(x)` that marks `x` as eligible to be moved from.
- **Common Trap:** Thinking `std::move(x)` itself moves bytes, or forgetting to null out the source pointer in a custom move constructor.
</details>

<details>
<summary>[Intermediate] 21. Why is `finalize()` deprecated in Java, and what should you use instead?</summary>

- **Concise Answer:** `Object.finalize()` is unpredictable (may run late or never), slows down GC, can resurrect dead objects, and swallows exceptions—so it was deprecated in Java 9. Use **`try-with-resources`** (`AutoCloseable`) for deterministic cleanup, and `java.lang.ref.Cleaner` only as a last-resort safety net.
- **Go Deeper:** `AutoCloseable.close()` runs deterministically at the end of the `try` block, handles exceptions cleanly via suppressed exceptions (`getSuppressed()`), and releases OS handles immediately.
- **Likely Follow-Up:** How does `Cleaner` differ from `finalize()`? `Cleaner` uses `PhantomReference` on a dedicated thread without exposing `this`, preventing object resurrection.
- **Common Trap:** Relying on `finalize()` (or Python `__del__`) to close database connections or files.
</details>

<details>
<summary>[Basic] 22. What happens if you call a `virtual` (overridable) method inside a Constructor?</summary>

- **Concise Answer:** Calling an overridable method from a constructor is a dangerous anti-pattern: in **C++**, it dispatches to the *base* class version (because the derived part isn't constructed yet); in **Java/C#**, it dispatches to the *derived* override before the derived class's fields have been initialised!
- **Go Deeper:** In Java, if `Base()` calls `init()` and `Derived` overrides `init()` to read `this.name`, `this.name` will still be `null` (default zero-value) during `Base()`'s execution, causing subtle `NullPointerException`s. In C++, the `vptr` is updated step-by-step as each class layer constructs, so inside `Base()`, `vptr` points to `Base::vtable`.
- **Likely Follow-Up:** How do you safely let subclasses customise initialisation? Use a static factory method that constructs the object first and then calls `init()`, or pass configuration parameters into `super(...)`.
- **Common Trap:** Assuming virtual dispatch behaves identically across C++ and Java inside constructors.
</details>

<details>
<summary>[Intermediate] 23. What is a Copy-and-Swap Idiom, and what problem does it solve?</summary>

- **Concise Answer:** Copy-and-Swap implements `operator=` by taking the right-hand side **by value** (triggering the copy constructor), swapping `*this`'s internals with the local copy via a `noexcept` `swap()`, and letting the local copy's destructor clean up the old state.
- **Go Deeper:**
```cpp
MyClass& operator=(MyClass other) { // copy constructed
    swap(*this, other);              // noexcept swap
    return *this;                    // old state destroyed with `other`
}
```
This automatically guarantees **strong exception safety** (if copying fails, `*this` is untouched), handles **self-assignment** safely, and eliminates code duplication between copy constructor and copy assignment.
- **Likely Follow-Up:** What is the minor trade-off of Copy-and-Swap? It always allocates a new buffer even if `this` already had enough capacity to reuse.
- **Common Trap:** Writing `swap` without `noexcept`, which breaks exception-safety guarantees.
</details>

---

### Topic 3: Encapsulation, Access Control & Coupling/Cohesion

<details>
<summary>[Basic] 24. Compare `private`, `protected`, `public`, and package-private/internal access modifiers.</summary>

- **Concise Answer:** `private` restricts access to the declaring class only; `public` allows access everywhere; `protected` allows access to subclasses (and same package in Java); package-private (Java default) / `internal` (C#) restricts access to the same package/assembly.
- **Go Deeper:** A subtle cross-language gotcha: in **Java**, `protected` grants access to subclasses *and* any class in the same package, whereas in **C++ and C#**, `protected` grants access *only* to the class and its subclasses (not unrelated classes in the same namespace).
- **Likely Follow-Up:** Why avoid making fields `protected`? Protected fields become part of your class's public API to subclasses—you can't change or remove them without breaking external subclasses (Fragile Base Class).
- **Common Trap:** Thinking `protected` in Java blocks same-package non-subclasses.
</details>

<details>
<summary>[Intermediate] 25. Why are blind Getters and Setters considered an OOP anti-pattern?</summary>

- **Concise Answer:** Auto-generating getters and setters for every private field exposes internal representation, breaks encapsulation, and encourages an **Anemic Domain Model** where external callers pull data out, compute externally, and push it back in.
- **Go Deeper:** Instead of `order.setStatus("PAID"); order.setPaidAt(now);`, expose a meaningful domain method `order.markAsPaid(paymentReceipt)` that enforces business rules (e.g., cannot pay a cancelled order) and updates both fields atomically. This follows **"Tell, Don't Ask."**
- **Likely Follow-Up:** Are getters ever fine? Yes—read-only accessors on immutable Value Objects or DTOs at API boundaries are completely fine.
- **Common Trap:** Believing `private int x; public int getX(); public void setX(int x);` provides real encapsulation.
</details>

<details>
<summary>[Basic] 26. Explain High Cohesion vs Low Coupling with an example.</summary>

- **Concise Answer:** **Cohesion** measures how closely related the responsibilities inside a single class are (aim **high**). **Coupling** measures how strongly one class depends on the internals of another (aim **low**).
- **Go Deeper:** A `ReportGenerator` class that queries the DB, formats PDF, and sends emails has **low cohesion** (3 unrelated reasons to change). Splitting it into `ReportRepository`, `PdfFormatter`, and `EmailSender` injected via interfaces gives **high cohesion** and **low coupling**.
- **Likely Follow-Up:** Can you eliminate coupling completely? No—modules must collaborate; the goal is *loose* coupling via stable abstractions, not zero coupling.
- **Common Trap:** Mixing up the two terms (saying "high coupling and low cohesion").
</details>

<details>
<summary>[Intermediate] 27. What is the Law of Demeter (Principle of Least Knowledge), and what is a "Train Wreck"?</summary>

- **Concise Answer:** The **Law of Demeter** states that a method should only call methods on: `this`, its own fields, its parameters, or objects it creates—never reaching through an object's internals to talk to strangers (`a.getB().getC().doSomething()`, a "train wreck").
- **Go Deeper:** Train wrecks couple the caller to the entire internal navigation structure (`A -> B -> C`). Fix it by delegating: `a.performTask()`, letting `A` talk to `B` and `B` talk to `C`. Note: **Fluent builders/streams** (`list.stream().filter(...).map(...)`) are *not* Demeter violations because every call returns the same abstraction/stream type.
- **Likely Follow-Up:** What is the trade-off of strict Law of Demeter? Too many thin pass-through wrapper methods ("middle man" smell) if applied blindly.
- **Common Trap:** Flagging fluent APIs or Java Streams as Law of Demeter violations.
</details>

<details>
<summary>[Intermediate] 28. Explain "Tell, Don't Ask" and how it improves OOP design.</summary>

- **Concise Answer:** **"Tell, Don't Ask"** advises instructing an object to perform an action rather than querying its internal state (`if (obj.getState() == ...)`) and making decisions outside the object.
- **Go Deeper:** Asking an object for its state and branching externally scatters business rules across callers and creates tight coupling. Telling `cart.applyDiscount(coupon)` keeps the discount eligibility rules inside `Cart`, making them easy to unit test and impossible for callers to bypass.
- **Likely Follow-Up:** How does Tell, Don't Ask relate to polymorphism? Instead of asking `if (shape.getType() == CIRCLE)`, you tell `shape.draw()` and let dynamic dispatch pick the right behaviour.
- **Common Trap:** Thinking you can never query an object's state—UI rendering, serialisation, and logging legitimately read state.
</details>

<details>
<summary>[Advanced] 29. Rank the types of Coupling from worst to best.</summary>

- **Concise Answer:** From worst (tightest) to best (loosest): **Content Coupling** (modifying another module's private internals) > **Common Coupling** (shared global mutable state) > **Control Coupling** (passing flags to dictate another module's flow) > **Stamp Coupling** (passing a whole struct when only one field is needed) > **Data Coupling** (passing only needed primitives/interfaces).
- **Go Deeper:** **Control coupling** (`process(data, isAdmin=true)`) forces the caller to know the callee's internal branching; splitting into `processForUser` and `processForAdmin` or using Strategy removes it. **Stamp coupling** (`sendEmail(User user)` when only `user.email` is needed) unnecessarily ties `EmailService` to the `User` class.
- **Likely Follow-Up:** How does Dependency Injection reduce coupling? It replaces concrete instantiation coupling with **interface/data coupling**.
- **Common Trap:** Confusing Stamp Coupling (passing an unused fat object) with Data Coupling (passing only the required data).
</details>

<details>
<summary>[Intermediate] 30. What is Information Hiding, and how does it differ from simple access modifiers?</summary>

- **Concise Answer:** Coined by David Parnas, **Information Hiding** is the design principle of isolating *likely-to-change design decisions* (data structures, algorithms, storage format, third-party APIs) behind a stable module boundary—which goes beyond just marking fields `private`.
- **Go Deeper:** Even if all fields are `private`, returning a `ArrayList` instead of `List` leaks the concrete data structure decision. Information hiding means choosing return types, exceptions, and method signatures that don't betray *how* the module works internally (e.g., not leaking `SQLException` from a `UserRepository` interface).
- **Likely Follow-Up:** How do leaky abstractions violate Information Hiding? When callers must know internal quirks (like SQL connection timeouts or cache eviction) to use the interface correctly.
- **Common Trap:** Equating Information Hiding solely with the `private` keyword.
</details>

<details>
<summary>[Basic] 31. What are `friend` functions/classes in C++, and do they violate encapsulation?</summary>

- **Concise Answer:** A `friend` declaration in C++ grants a specific external function or class access to `private` and `protected` members. Used sparingly (e.g., `operator<<` for streams or tightly coupled helper classes), it *strengthens* encapsulation by avoiding `public` getters that would expose internals to everyone.
- **Go Deeper:** Note that friendship in C++ is **not symmetric** (if `A` befriends `B`, `B` doesn't befriend `A`), **not transitive** (`A`->`B`->`C` doesn't give `C` access to `A`), and **not inherited** by subclasses.
- **Likely Follow-Up:** What is the Java/C# equivalent? Package-private visibility in Java or `internal` (with `InternalsVisibleTo` for tests) in C#.
- **Common Trap:** Claiming `friend` is always bad—it's actually cleaner than making fields `public` just for `operator<<` or unit testing.
</details>

<details>
<summary>[Intermediate] 32. What is Temporal Cohesion, and why is it usually a code smell?</summary>

- **Concise Answer:** **Temporal cohesion** groups operations together solely because they execute at the same *time* (e.g., an `initAll()` method that opens a DB pool, loads config, and starts a metrics server), rather than because they share a domain responsibility.
- **Go Deeper:** Unlike **Functional cohesion** (all parts contribute to one well-defined task), temporal cohesion creates awkward dependencies—you can't test or reuse config loading without triggering DB connection setup.
- **Likely Follow-Up:** What is the worst form of cohesion? **Coincidental cohesion**—arbitrary grouping like a giant `MiscUtils` class.
- **Common Trap:** Thinking `AppStartup` orchestrating phases is bad—orchestration is fine if the *implementations* live in their own cohesive modules.
</details>

---

### Topic 4: Inheritance, Composition & Delegation

<details>
<summary>[Basic] 33. Why should you "Favour Composition over Inheritance"?</summary>

- **Concise Answer:** **Composition** ("has-a") delegates work to injected interfaces at runtime, giving loose black-box coupling and dynamic flexibility. **Inheritance** ("is-a") creates rigid compile-time white-box coupling where base-class changes can silently break subclasses.
- **Go Deeper:** Suppose you have `Stack extends ArrayList` (a classic real-world mistake in Java's legacy `java.util.Stack extends Vector`): callers can invoke `stack.add(0, x)` or `stack.remove(2)`, completely violating LIFO stack invariants! With composition (`private List<T> items`), `Stack` exposes *only* `push`, `pop`, and `peek`.
- **Likely Follow-Up:** When IS inheritance appropriate? When there is a genuine behavioural "is-a" relationship satisfying **Liskov Substitution**, and you need polymorphic substitutability or a controlled Template Method.
- **Common Trap:** Saying "never use inheritance"—inheritance of *interfaces* (subtyping) is essential for polymorphism; it's *implementation inheritance* that should be used cautiously.
</details>

<details>
<summary>[Intermediate] 34. What is the Fragile Base Class problem?</summary>

- **Concise Answer:** The **Fragile Base Class problem** occurs when seemingly safe internal changes to a superclass (like changing whether `addAll()` calls `add()` internally) break subclasses that override `add()` and depend on that internal call structure.
- **Go Deeper:** Classic example: `InstrumentedHashSet extends HashSet` overrides `add()` and `addAll()` to increment a `count` field. Because `HashSet.addAll()` internally calls `this.add()` for each element, calling `addAll()` double-counts every element! If a future JDK changes `HashSet.addAll()` not to call `add()`, the subclass breaks again.
- **Likely Follow-Up:** How do you prevent this? Either design classes explicitly for inheritance (documenting self-use, or using `final`/`sealed`), or use **Composition + Forwarding** (Decorator).
- **Common Trap:** Blaming the subclass author without recognising that implementation inheritance inherently exposes self-use coupling.
</details>

<details>
<summary>[Intermediate] 35. What is the Diamond Problem, and how do C++, Java, and Python solve it?</summary>

- **Concise Answer:** The **Diamond Problem** arises when class `D` inherits from both `B` and `C`, which both inherit from `A`—creating ambiguity over which copy of `A`'s state or overridden method `D` inherits.
- **Go Deeper:**
```text
      A
     / \
    B   C
     \ /
      D
```
- **C++:** Without `virtual`, `D` contains *two* separate `A` subobjects (`B::A` and `C::A`), causing ambiguity. **`virtual` inheritance** (`class B : virtual public A`) ensures `D` shares a single `A` instance, and `D` must explicitly override any conflicting virtual methods.
- **Java:** Disallows multiple class inheritance. For interfaces with conflicting `default` methods, the implementing class *must* explicitly override the method (and can choose `B.super.foo()`).
- **Python:** Resolves it deterministically using **C3 Linearization (MRO)**.
- **Likely Follow-Up:** Does `virtual` inheritance in C++ have any runtime cost? Yes—accessing virtual base members requires an extra pointer/offset indirection via the vtable/vbptr.
- **Common Trap:** Saying Java has no diamond problem at all—Java 8 introduced `default` methods in interfaces, which *can* create method-level diamond conflicts requiring explicit resolution.
</details>

<details>
<summary>[Advanced] 36. How does Python's C3 Linearization (MRO) work?</summary>

- **Concise Answer:** **C3 Linearization** computes a deterministic **Method Resolution Order (MRO)** list for every class that preserves: (1) children before parents, (2) left-to-right parent order as declared (`class D(B, C)`), and (3) **monotonicity** (a parent's MRO order is never inverted).
- **Go Deeper:** For `class D(B, C)` where `B(A)` and `C(A)`, the MRO of `D` is `[D, B, C, A, object]`. Notice `A` is checked *only after* both `B` and `C` (unlike naive depth-first search, which would check `A` before `C`). `super()` in Python doesn't mean "my parent"—it means **"the next class in `type(self).__mro__`"**! If a hierarchy cannot satisfy C3 constraints, Python raises a `TypeError: Cannot create a consistent method resolution order` at class definition time.
- **Likely Follow-Up:** How do you inspect a class's MRO in Python? `D.__mro__` or `D.mro()`.
- **Common Trap:** Thinking `super()` in Python always calls the immediate superclass rather than the next class in the runtime instance's MRO.
</details>

<details>
<summary>[Basic] 37. Explain the Square–Rectangle problem (Liskov Substitution violation).</summary>

- **Concise Answer:** Mathematically a square *is a* rectangle, but in OOP a mutable `Square extends Rectangle` violates **LSP** because `Rectangle` guarantees `setWidth()` and `setHeight()` are independent, whereas `Square` must couple them—breaking callers expecting `r.setWidth(5); r.setHeight(4); assert(r.area() == 20)`.
- **Go Deeper:** Behavioural subtyping (LSP) is about **contracts and invariants**, not real-world taxonomy. If `Rectangle` is **immutable** (no setters, only `area()`), then `Square` *can* safely be a subtype because no invariant is broken. Otherwise, both should implement a common `Shape` interface.
- **Likely Follow-Up:** What are the formal LSP rules for overriding methods? Preconditions cannot be strengthened, postconditions cannot be weakened, and invariants must be preserved.
- **Common Trap:** Trying to "fix" `Square` by overriding `setWidth()` to set both width and height—that *causes* the LSP violation!
</details>

<details>
<summary>[Basic] 38. What is the difference between Method Hiding and Method Overriding?</summary>

- **Concise Answer:** **Overriding** replaces an instance method in a subclass and uses **runtime polymorphism** (based on actual object type). **Hiding** occurs when a subclass defines a `static` method (or non-`virtual` method in C++) with the same signature—it is resolved at **compile time** based on the reference type.
- **Go Deeper:** If `Parent p = new Child();` and `foo()` is `static`, `p.foo()` calls `Parent.foo()` because static methods are bound to the reference type `Parent`, not the runtime `Child` instance. That's why `@Override` on a `static` method in Java is a compile error.
- **Likely Follow-Up:** What about fields in Java—can a subclass override a field? No, fields are always **hidden** (shadowed), never overridden, and are resolved by reference type at compile time.
- **Common Trap:** Calling `p.staticMethod()` on a `Parent p = new Child()` reference and expecting `Child`'s version to run.
</details>

<details>
<summary>[Intermediate] 39. When should you mark a class `final` (Java) or `sealed` (C#)?</summary>

- **Concise Answer:** Mark a class `final`/`sealed` when it was not designed for safe extension, when immutability/security invariants must be guaranteed (like `String`), or to enable compiler/JIT devirtualisation.
- **Go Deeper:** Joshua Bloch's rule (*Effective Java*): **"Design and document for inheritance, or else prohibit it."** Allowing arbitrary subclassing of classes that weren't built for it invites Fragile Base Class bugs and invariant bypasses. Java 17+ also added **`sealed` classes** (`sealed class Shape permits Circle, Rect`), which allow a *closed, known* set of subclasses—enabling exhaustive `switch` pattern matching.
- **Likely Follow-Up:** What is the difference between `final` and `sealed` in Java 17+? `final` allows *zero* subclasses; `sealed` allows *only* an explicitly listed set of subclasses (`permits`).
- **Common Trap:** Making every class open for inheritance "just in case" without designing protected extension points.
</details>

<details>
<summary>[Intermediate] 40. What are Mixins and Traits, and how do they differ from Inheritance?</summary>

- **Concise Answer:** **Mixins** and **Traits** are horizontal building blocks of reusable behaviour that can be composed into unrelated classes without forcing them into a shared "is-a" class hierarchy.
- **Go Deeper:** For example, `Loggable` or `SerializableMixin` can be mixed into both `Order` and `NetworkSocket`, which have no common domain parent. **Traits** (Rust, PHP, Scala) are typically stateless, explicitly resolve method conflicts, and often act as contracts; **Mixins** (Python, Ruby) can sometimes access/define state and rely on MRO/inclusion order.
- **Likely Follow-Up:** How are Java 8+ `default` methods on interfaces similar to Traits? They allow horizontal behaviour reuse across unrelated classes, though Java interfaces still cannot hold mutable instance state.
- **Common Trap:** Using mixins as a dumping ground for stateful logic that creates hidden MRO dependencies.
</details>

<details>
<summary>[Basic] 41. What is the Delegation Pattern, and how does it power Composition?</summary>

- **Concise Answer:** **Delegation** is when an object handles a request by forwarding it to a helper object (the delegate) instead of implementing the behaviour itself or inheriting it.
- **Go Deeper:** Unlike inheritance, delegation lets you swap the delegate at runtime (e.g., `Printer` delegating to `LaserPrintEngine` or `PdfPrintEngine`) and keeps the wrapper's public API clean (no leaked `ArrayList` methods). Some languages like **Kotlin** have first-class language support (`class MyList(inner: List<T>) : List<T> by inner`), eliminating boilerplate forwarding methods.
- **Likely Follow-Up:** What is the main drawback of manual delegation in Java/C++? Boilerplate forwarding methods when wrapping a large interface.
- **Common Trap:** Confusing delegation with simple helper function calls—true delegation passes a collaborator implementing a shared contract.
</details>

<details>
<summary>[Intermediate] 42. Compare Inheritance, Composition, and Aggregation in terms of object lifetimes.</summary>

- **Concise Answer:** In **Composition**, the whole exclusively owns the part and controls its creation and destruction (part dies with whole). In **Aggregation**, the whole holds a reference to an externally created part that can be shared and outlives the whole. **Inheritance** is a compile-time type relationship, not a runtime ownership link.
- **Go Deeper:** `Car` *composed of* `Engine` (if `Engine` is created inside `Car` and destroyed with it) vs `Team` *aggregates* `Player` (players are passed in and still exist if the `Team` is disbanded). In C++, composition is often represented by a value member (`Engine engine;`) or `std::unique_ptr<Engine>`, while aggregation is a raw/shared pointer or reference (`Player*` / `std::shared_ptr<Player>`).
- **Likely Follow-Up:** Why does this distinction matter in C++? Ownership determines who is responsible for `delete`ing memory—getting it wrong causes leaks or double-frees.
- **Common Trap:** Treating Aggregation and Composition as identical; the distinguishing factor is **exclusive ownership and lifetime coupling**.
</details>

<details>
<summary>[Intermediate] 43. Explain the Template Method Pattern and how it uses inheritance safely.</summary>

- **Concise Answer:** The **Template Method** pattern defines the skeleton of an algorithm in a `final` base-class method and defers specific variable steps to `protected abstract` (or hook) methods implemented by subclasses.
- **Go Deeper:** This is known as the **Hollywood Principle** ("Don't call us, we'll call you"). Because the invariant algorithm order lives in a `final` base method, subclasses cannot break the overall workflow—avoiding many Fragile Base Class pitfalls while reusing the outer structure.
- **Likely Follow-Up:** How does Template Method compare to Strategy? Template Method uses **inheritance** (compile-time, varies *steps* of an algorithm); Strategy uses **composition** (runtime, swaps the *entire* algorithm).
- **Common Trap:** Forgetting to mark the template method itself `final`, allowing subclasses to override the skeleton and break the invariant flow.
</details>

<details>
<summary>[Advanced] 44. What is the Curiously Recurring Template Pattern (CRTP) in C++, and why use it?</summary>

- **Concise Answer:** **CRTP** is a C++ idiom where `Derived` inherits from a base template parameterised by `Derived` itself (`class Derived : public Base<Derived>`), enabling **static polymorphism** at compile time without `vtable` overhead.
- **Go Deeper:** Inside `Base<T>`, calling `static_cast<T*>(this)->impl()` resolves directly to `Derived::impl()` at compile time, allowing full inlining and zero `vptr` memory overhead. It's widely used for static interfaces, mixin capabilities (like `std::enable_shared_from_this`), and high-performance numeric/expression-template libraries.
- **Likely Follow-Up:** What is the trade-off of CRTP vs `virtual` functions? CRTP has zero runtime dispatch cost, but `Base<Circle>` and `Base<Square>` are *unrelated types*—you cannot store them together in a `std::vector<Base*>` without a common non-template base.
- **Common Trap:** Thinking CRTP gives runtime polymorphism over heterogeneous collections.
</details>

---

### Topic 5: Polymorphism, Dispatch & Binding

<details>
<summary>[Basic] 45. Compare Compile-Time (Static) Polymorphism and Runtime (Dynamic) Polymorphism.</summary>

- **Concise Answer:** **Compile-time polymorphism** resolves which function/method to call during compilation (method/operator overloading, C++ templates/CRTP). **Runtime polymorphism** resolves the target method dynamically at execution time based on the actual object type (method overriding via `virtual` / interface dispatch).
- **Go Deeper:**
```text
Compile-Time:  add(int, int) vs add(double, double) -> compiler picks exact overload.
Runtime:       Shape s = new Circle(); s.draw();     -> runtime checks s's vtable -> Circle.draw().
```
Compile-time polymorphism has zero runtime overhead and enables inlining; runtime polymorphism enables plugin architectures, heterogeneous collections (`List<Shape>`), and late binding across compilation units.
- **Likely Follow-Up:** Which one is Java Generics? Parametric polymorphism (compile-time type checking via Type Erasure), distinct from subtype polymorphism.
- **Common Trap:** Calling method overloading "runtime polymorphism"—overloading is *always* resolved at compile time using the static parameter types!
</details>

<details>
<summary>[Intermediate] 46. How does a `vtable` (Virtual Method Table) and `vptr` work under the hood?</summary>

- **Concise Answer:** For every class with virtual methods, the compiler generates one read-only **vtable** containing function pointers to its virtual method implementations. Every object instance stores a hidden **`vptr`** pointing to its runtime class's vtable, so `obj->speak()` compiles to `(*(obj->vptr[slot]))(obj)`.
- **Go Deeper:** When `Dog` overrides `Animal::speak()`, `Dog`'s vtable replaces slot 0 with `&Dog::speak`, while keeping `&Animal::breathe` in slot 1 if not overridden. Thus, dynamic dispatch costs only **two extra memory reads** (load `vptr`, load `vtable[slot]`) plus an indirect `call`—and modern JITs (JVM HotSpot) **devirtualise and inline** monomorphic call sites to zero overhead.
- **Likely Follow-Up:** What is the memory cost of virtual methods? One `vptr` (8 bytes on 64-bit) added to *every* object instance, plus one `vtable` per class.
- **Common Trap:** Thinking every object carries its own full copy of the vtable (it only carries a *pointer* to the shared class vtable).
</details>

<details>
<summary>[Basic] 47. Can you overload a method by changing *only* its return type?</summary>

- **Concise Answer:** No, in Java, C++, and C#, changing *only* the return type does not create a valid overload and causes a compile error, because callers can ignore return values (`foo();`), making the call ambiguous.
- **Go Deeper:** Overload resolution inspects the **method name and parameter list** (number, types, and order of parameters). Note: in **overriding** (not overloading), subclasses *can* narrow the return type using **covariant return types**.
- **Likely Follow-Up:** What about `const` overloading in C++? In C++, `void get()` and `void get() const` *are* valid overloads because the implicit `this` parameter differs (`T*` vs `const T*`).
- **Common Trap:** Confusing covariant return types in *overriding* with return-type *overloading*.
</details>

<details>
<summary>[Intermediate] 48. What are Covariant Return Types and Contravariant Parameters?</summary>

- **Concise Answer:** A **covariant return type** allows an overriding method to return a *more specific subtype* than the base method (e.g., `DogShelter.adopt()` returning `Dog` when `Shelter.adopt()` returns `Animal`). **Contravariant parameters** would allow an override to accept a *more general supertype* (supported in type theory and some languages like TypeScript function types, though Java/C++ treat parameter changes as overloading).
- **Go Deeper:** Why is return-type covariance type-safe? Because any caller expecting an `Animal` from `Shelter.adopt()` receives a `Dog`, which *is an* `Animal` (LSP holds). Conversely, narrowing a parameter type in a subclass (accepting only `Poodle` instead of `Dog`) would violate LSP because callers holding a `Shelter` could pass a `Beagle`.
- **Likely Follow-Up:** Why are Java arrays covariant (`Dog[]` is an `Animal[]`) and why is that a known flaw? Assigning `animals[0] = new Cat()` into a `Dog[]` compiles cleanly and fails at runtime with `ArrayStoreException`—which is why Java Generics (`List<Dog>`) are **invariant** by default.
- **Common Trap:** Thinking `List<Dog>` is a subtype of `List<Animal>` in Java (it isn't; you need `? extends Animal`).
</details>

<details>
<summary>[Advanced] 49. What is Double Dispatch, and how does the Visitor Pattern implement it in single-dispatch languages?</summary>

- **Concise Answer:** **Single dispatch** (Java, C++, Python) selects a method using only the *receiver's* runtime type. **Double dispatch** selects behaviour based on the runtime types of *two* objects (`A` and `B`), implemented via the **Visitor Pattern** using two consecutive virtual calls (`element.accept(visitor)` -> `visitor.visitCircle(this)`).
- **Go Deeper:** If you write `collide(Shape a, Shape b)` in Java, `a.collideWith(b)` only dispatches on `a`'s runtime type; `b` is still statically typed as `Shape`! With Double Dispatch:
  1. `a.collideWith(b)` dispatches on `a` (say `Asteroid`).
  2. Inside `Asteroid.collideWith(Shape b)`, it calls `b.collideWithAsteroid(this)`—which dispatches on `b` (say `Spaceship`), now knowing *both* concrete types!
- **Likely Follow-Up:** What is the trade-off of the Visitor pattern? Adding a new *operation* (new Visitor) is easy, but adding a new *element type* requires updating every Visitor interface (the Expression Problem).
- **Common Trap:** Assuming overloaded methods like `visit(Circle)` and `visit(Square)` automatically dispatch at runtime when passed a `Shape` reference—overloads resolve at *compile time*!
</details>

<details>
<summary>[Basic] 50. What is a Pure Virtual Function (C++) / Abstract Method (Java/C#)? Can it have a body?</summary>

- **Concise Answer:** A **pure virtual / abstract method** declares a contract signature without requiring a default implementation, making the enclosing class **abstract** (cannot be instantiated) and forcing concrete subclasses to implement it. In C++, a pure virtual function (`= 0;`) *can* actually have a body, callable explicitly via `Base::foo()`.
- **Go Deeper:** In C++, giving a pure virtual destructor (`virtual ~Base() = 0;`) a body (`Base::~Base() {}`) is **mandatory** if you want an abstract base class with no other pure virtual methods, because derived destructors *always* chain to `Base::~Base()` at link time!
- **Likely Follow-Up:** What happens if a subclass fails to implement all inherited pure virtual methods? The subclass itself remains **abstract** and cannot be instantiated.
- **Common Trap:** Writing `virtual ~Base() = 0;` in C++ without providing an out-of-line definition, causing a linker error.
</details>

<details>
<summary>[Intermediate] 51. Compare Subtype Polymorphism, Parametric Polymorphism (Generics), and Ad-Hoc Polymorphism.</summary>

- **Concise Answer:** **Subtype polymorphism** uses inheritance/interfaces (`Animal` -> `Dog`); **Parametric polymorphism** writes type-agnostic code over type parameters (`List<T>`, C++ templates); **Ad-hoc polymorphism** provides distinct implementations per type (method/operator overloading, typeclasses).
- **Go Deeper:**
| Kind | Mechanism | Example |
| :--- | :--- | :--- |
| **Subtype** | Virtual dispatch / interfaces | `void draw(Shape s)` |
| **Parametric** | Generics / templates | `T max(T a, T b)` |
| **Ad-hoc** | Overloading / operator overloading | `print(int)` vs `print(String)` |
- **Likely Follow-Up:** How do Generics differ between Java and C++? Java uses **type erasure** (single compiled class); C++ uses **monomorphisation** (generates separate machine code per `T`).
- **Common Trap:** Treating "polymorphism" as meaning *only* method overriding.
</details>

<details>
<summary>[Intermediate] 52. What is Duck Typing, and how does it compare to Structural Typing and Nominal Typing?</summary>

- **Concise Answer:** **Nominal typing** (Java, C++) checks explicit type names/declarations (`implements Printable`). **Structural typing** (TypeScript, Go interfaces) checks at *compile time* whether an object has the required methods/fields. **Duck typing** (Python, JS, Ruby) checks at *runtime* when the method is actually called ("if it walks like a duck...").
- **Go Deeper:** Duck typing gives maximum flexibility (no shared base class needed for `file.read()` and `socket.read()`), but pushes missing-method errors from compile time to runtime (`AttributeError`). TypeScript and Go give the ergonomics of duck typing with compile-time safety via **structural subtyping**.
- **Likely Follow-Up:** How does Python add optional static duck typing? Via `typing.Protocol` (PEP 544), which lets `mypy`/`pyright` verify structural contracts statically.
- **Common Trap:** Confusing Python's runtime duck typing with Go/TypeScript's compile-time structural typing.
</details>

<details>
<summary>[Basic] 53. What is Operator Overloading, and why does Java omit it (while C++ and Python support it)?</summary>

- **Concise Answer:** **Operator overloading** lets user-defined types define custom behaviour for built-in operators (`+`, `==`, `[]`, `<<`), such as `Complex + Complex` or `Matrix * Matrix`. Java omits it (except `+` for `String`) to avoid hidden performance costs and confusing semantics where `a + b` might mutate state or perform expensive I/O.
- **Go Deeper:** In C++ and Python (`__add__`, `__eq__`), operator overloading makes mathematical, smart-pointer (`*`, `->`), and container (`[]`) types read naturally. Best practice: only overload operators when the mathematical/standard meaning is **unambiguous** and follows expected algebraic laws (e.g., `==` pairs with `!=`).
- **Likely Follow-Up:** Can you overload `&&` or `||` in C++? You *can*, but you shouldn't—overloaded `&&`/`||` lose **short-circuit evaluation** because both operands are evaluated as function arguments!
- **Common Trap:** Overloading `+` to mean something non-intuitive (like appending to a list while mutating the left operand).
</details>

<details>
<summary>[Advanced] 54. What is Devirtualisation in modern compilers/JITs?</summary>

- **Concise Answer:** **Devirtualisation** is a compiler/JIT optimisation that converts an indirect virtual call (`vptr -> vtable`) into a direct static call—and often **inlines** it—when it can prove only one concrete implementation is reachable at that call site.
- **Go Deeper:** In C++, marking a class or method `final` lets the compiler devirtualise calls statically (Whole Program Optimisation / LTO can also help). In the **JVM (HotSpot)**, even without `final`, the JIT tracks **Class Hierarchy Analysis (CHA)** and **Inline Caches (IC)**: if 100% of observed calls at a site are `ArrayList.get()`, it speculatively inlines `ArrayList.get()` guarded by a fast type check, falling back to `vtable` dispatch only if a `LinkedList` ever arrives.
- **Likely Follow-Up:** What is a megamorphic call site? A call site seeing 3+ concrete types; the JIT gives up speculative inlining and falls back to `vtable`/itable dispatch.
- **Common Trap:** Obsessing over `virtual` call overhead in Java/C# without realising the JIT inlines monomorphic/bimorphic calls automatically.
</details>

<details>
<summary>[Intermediate] 55. Why can't `static`, `private`, or `final` methods be overridden in Java?</summary>

- **Concise Answer:** `static` methods belong to the class (no `this` for dynamic dispatch); `private` methods aren't visible to subclasses (so a subclass method with the same name is an unrelated new method); and `final` methods explicitly prohibit overriding to preserve invariants or allow optimisations.
- **Go Deeper:** All three are resolved using **static (early) binding** at compile time (`invokestatic` or `invokespecial` bytecode in JVM), rather than `invokevirtual` / `invokeinterface`.
- **Likely Follow-Up:** Can a subclass define a `private` method with the exact same name as a `private` method in its parent? Yes—it compiles fine, is *not* an override, and `@Override` will fail to compile on it.
- **Common Trap:** Thinking a subclass's `private` method overrides the parent's `private` method.
</details>

<details>
<summary>[Intermediate] 56. Explain Multiple Dispatch vs Single Dispatch and how `instanceof` chains are an anti-pattern.</summary>

- **Concise Answer:** **Single dispatch** routes a call based on one object's runtime type; **multiple dispatch** (native in Julia, Clojure multimethods) routes based on *all* arguments' runtime types. Writing `if (a instanceof Circle) ... else if (a instanceof Square)` manually reimplements dispatch, violates OCP, and scatters type logic.
- **Go Deeper:** Replace `instanceof` chains with **polymorphic method calls** (`shape.draw()`), **Strategy**, or **Visitor** (if two runtime types must interact). The only clean place for `instanceof` / pattern matching is at **system boundaries** (deserialising DTOs or handling closed algebraic `sealed` hierarchies).
- **Likely Follow-Up:** When is `switch` on a `sealed` hierarchy better than virtual methods? When you have a fixed set of data shapes (like AST nodes) and frequently add new operations (Expression Problem).
- **Common Trap:** Using `instanceof` inside business logic instead of delegating to the object.
</details>

---

### Topic 6: Interfaces, Abstract Classes & Contracts

<details>
<summary>[Basic] 57. Compare Abstract Class vs Interface—when should you choose each?</summary>

- **Concise Answer:** Use an **interface** to define a pure capability contract ("can-do", e.g., `Comparable`, `PaymentGateway`) that unrelated classes can implement. Use an **abstract class** when closely related classes share common **state** (fields), constructors, and partial implementation ("is-a", e.g., `AbstractHttpServlet`).
- **Go Deeper:** A class can implement **many interfaces** but extend only **one abstract class** (in Java/C#). Interfaces promote looser coupling and easier mocking in tests; abstract classes are great for **Template Method** skeletons where shared protected state or constructor invariants exist.
- **Likely Follow-Up:** Since Java 8 added `default` methods to interfaces, why do abstract classes still exist? Interfaces still cannot have **mutable instance fields**, **constructors**, or `protected`/`private` shared state.
- **Common Trap:** Creating an abstract class with zero fields and all abstract methods when an interface is strictly more flexible.
</details>

<details>
<summary>[Intermediate] 58. Why were `default` and `static` methods added to Java Interfaces (Java 8)?</summary>

- **Concise Answer:** `default` methods allow interfaces to evolve (adding new methods like `List.sort()` or `Collection.stream()`) **without breaking** millions of existing implementing classes. `static` methods provide cohesive helper factories directly on the interface (e.g., `Comparator.comparing()`).
- **Go Deeper:** Before Java 8, adding `stream()` to `Collection` would have broken every custom `Collection` implementation in the world. `default` methods provide backward-compatible fallback implementations. If a class implements two interfaces with the *same* `default` method signature, Java forces the class to override it explicitly to resolve the diamond ambiguity.
- **Likely Follow-Up:** Do `default` methods turn interfaces into multiple-inheritance classes? No—they still cannot hold instance state (`this` has no fields), avoiding state-diamond issues.
- **Common Trap:** Using `default` methods to cram heavy business logic into interfaces instead of keeping them as clean contracts.
</details>

<details>
<summary>[Basic] 59. What is a Marker Interface, and when would you use Annotations instead?</summary>

- **Concise Answer:** A **Marker Interface** is an empty interface with zero methods (e.g., `java.io.Serializable`, `RandomAccess`) used to tag a class with a capability. Today, **Annotations** (`@Entity`, `@Deprecated`) are generally preferred for metadata unless you need **compile-time type checking** in method signatures.
- **Go Deeper:** A Marker Interface creates a *type*—meaning you can write `void save(Serializable obj)` and catch invalid types at compile time. Annotations cannot constrain method parameters at compile time without extra annotation processors, but they *can* carry configuration parameters (`@Table(name="users")`) and apply to fields/methods too.
- **Likely Follow-Up:** What is a well-known pitfall of `java.io.Serializable`? It is inherited by all subclasses even if they don't want to be serialised, and bypasses constructors during deserialisation.
- **Common Trap:** Using a marker interface when you actually need parameterised metadata (use an annotation) or vice versa.
</details>

<details>
<summary>[Basic] 60. What does "Program to an interface, not an implementation" mean?</summary>

- **Concise Answer:** Declare variable types, parameters, and return types using **abstract interfaces** (`List<String>`, `PaymentProcessor`) rather than concrete classes (`ArrayList<String>`, `StripeProcessor`), so callers depend only on the contract and implementations can be swapped freely.
- **Go Deeper:**
```java
// Bad: coupled to concrete implementation
ArrayList<String> users = new ArrayList<>();

// Good: coupled only to the List contract
List<String> users = new ArrayList<>();
```
This decouples modules, enables **Dependency Injection** and unit-test mocking, and lets you switch `ArrayList` to `LinkedList` or `CopyOnWriteArrayList` in one place without rippling changes.
- **Likely Follow-Up:** Should you create an `IFoo` interface for *every* single class in your codebase? No—if a class has only one implementation and is a pure value/entity or internal helper, premature interfaces add boilerplate without value (YAGNI).
- **Common Trap:** Creating 1:1 `UserService` + `UserServiceImpl` pairs everywhere when there's no polymorphism, testing boundary, or alternative implementation.
</details>

<details>
<summary>[Intermediate] 61. What is a Functional Interface (SAM), and how does it bridge OOP and FP?</summary>

- **Concise Answer:** A **Functional Interface** (Single Abstract Method / SAM) is an interface with **exactly one abstract method** (e.g., `Runnable`, `Comparator<T>`, `Predicate<T>`), allowing callers to pass **lambdas or method references** instead of verbose anonymous classes.
- **Go Deeper:** In Java, `@FunctionalInterface` asks the compiler to enforce the single-abstract-method rule (ignoring `default`, `static`, and `Object` methods). This lets classic OOP Strategy/Observer/Callback interfaces accept concise functional lambdas cleanly.
- **Likely Follow-Up:** Can a Functional Interface have `default` methods? Yes, as many as needed—only the count of *abstract* methods must be 1.
- **Common Trap:** Thinking a lambda in Java creates a completely untyped function—it is compiled into an instance of the target Functional Interface (via `invokedynamic`).
</details>

<details>
<summary>[Intermediate] 62. Explain the Interface Segregation Principle (ISP) with a concrete refactoring.</summary>

- **Concise Answer:** **ISP** states that no client should be forced to depend on methods it does not use; split large, "fat" interfaces into small, cohesive **role interfaces**.
- **Go Deeper:** If `SmartDevice` has `print()`, `scan()`, and `fax()`, a `BasicPrinter` is forced to implement `scan()` and `fax()` by throwing `UnsupportedOperationException` (which also violates LSP!). Refactor into `Printer`, `Scanner`, and `Fax`; `AllInOneMachine` implements all three, while `BasicPrinter` implements only `Printer`.
- **Likely Follow-Up:** How is ISP related to SRP? SRP is about cohesion on the *implementor's* side (one reason to change); ISP is about cohesion on the *client's* side (depend only on what you call).
- **Common Trap:** Confusing "small interfaces" with "one method per interface everywhere"—group methods that *always* change and are used together by the same client role.
</details>

<details>
<summary>[Intermediate] 63. How do Interfaces enable Dependency Inversion (DIP) and Plugin Architectures?</summary>

- **Concise Answer:** In **DIP**, the high-level module *owns and defines* the interface it needs (e.g., `NotificationSender`), and low-level modules (`EmailSender`, `SmsSender`) implement it—inverting the compile-time dependency arrow so business logic never imports infrastructure drivers.
- **Go Deeper:**
```text
Traditional:  OrderService ──imports──> MySQLDatabase
DIP:          OrderService ──uses──> OrderRepository (interface) <──implements── MySQLOrderRepository
```
Because `OrderService` only knows `OrderRepository`, you can swap MySQL for Postgres or an in-memory fake in tests without recompiling `OrderService`.
- **Likely Follow-Up:** Is DIP the same as Dependency Injection (DI)? No—**DIP** is the architectural *principle* (depend on abstractions); **DI** is the *wiring technique* (passing concrete implementations in via constructor/framework).
- **Common Trap:** Defining the interface in the *low-level* package and copying its exact method signatures—that still leaks low-level design up!
</details>

<details>
<summary>[Intermediate] 64. What are Explicit Interface Implementations (C#) / Name-Collision Resolution in Multiple Interfaces?</summary>

- **Concise Answer:** When a class implements two interfaces that declare identical method signatures with different semantics (e.g., `ICowboy.draw()` vs `IShape.draw()`), **C#** supports *explicit interface implementation* (`void ICowboy.Draw()`) so each is called only through its respective interface reference.
- **Go Deeper:** In **Java**, if two interfaces have the same signature `void draw()`, a single `public void draw()` in the implementing class satisfies *both*—which breaks if their contracts conflict! In **C++**, you can disambiguate via intermediate wrapper base classes or qualified calls (`obj.ICowboy::draw()`).
- **Likely Follow-Up:** What if two Java interfaces have `void draw()` and `int draw()` (same name & args, different return type)? A single class **cannot** implement both in Java—it's a compile error.
- **Common Trap:** Assuming identical method names in two interfaces always mean the same domain behaviour.
</details>

<details>
<summary>[Basic] 65. Can an Interface extend another Interface? Can an Abstract Class implement an Interface without implementing its methods?</summary>

- **Concise Answer:** Yes to both: an interface can `extend` one or more other interfaces to compose larger contracts, and an abstract class can `implements` an interface while leaving some or all methods unimplemented for its concrete subclasses.
- **Go Deeper:** Extending interfaces (`interface ReadWriteStream extends Readable, Writable`) is clean subtyping. An abstract class implementing an interface partially is useful when common boilerplate (e.g., `AbstractList` implementing `List`) can be shared while leaving `get()` and `size()` abstract.
- **Likely Follow-Up:** Can an interface `implement` a class? No—an interface cannot inherit state or concrete class implementations.
- **Common Trap:** Forgetting that an abstract class *does* have constructors, even though it cannot be directly instantiated with `new`.
</details>

<details>
<summary>[Advanced] 66. Compare Rust Traits / Go Interfaces vs Java/C# Interfaces.</summary>

- **Concise Answer:** **Java/C#** interfaces require explicit opt-in (`implements`) on the class definition and dispatch dynamically. **Go** interfaces are **implicit/structural** (any type with matching methods satisfies it automatically). **Rust traits** allow implementing external traits for external types (subject to orphan rules) and support both **static dispatch** (`impl Trait` / generics) and **dynamic dispatch** (`dyn Trait`).
- **Go Deeper:** Go's implicit interfaces let you define an interface *at the consumer* even for third-party structs you don't own. Rust's `dyn Trait` uses a **fat pointer** (data pointer + vtable pointer) instead of embedding a `vptr` inside every struct, so non-polymorphic usage pays zero memory overhead.
- **Likely Follow-Up:** What is the "orphan rule" in Rust traits? You can implement a trait for a type only if *either* the trait or the type is defined in your crate, preventing conflicting implementations.
- **Common Trap:** Assuming all languages store the `vptr` inside the object itself (Rust and Go store it in the fat pointer / interface value!).
</details>

---

### Topic 7: Object-Oriented Design, SOLID & Relationships

<details>
<summary>[Basic] 67. Explain the Single Responsibility Principle (SRP) using "Actors" rather than "one method."</summary>

- **Concise Answer:** **SRP** (Robert C. Martin) states that a class should have **only one reason to change**—meaning it should be responsible to **one actor** (stakeholder/business role), not literally "only one method."
- **Go Deeper:** An `Employee` class with `calculatePay()` (CFO/Payroll), `reportHours()` (COO/HR), and `save()` (CTO/DBA) has 3 actors. If Payroll changes overtime rules and accidentally alters a shared helper used by `reportHours()`, HR breaks! Splitting into `PayCalculator`, `HourReporter`, and `EmployeeRepository` isolates each actor's axis of change.
- **Likely Follow-Up:** Can SRP be taken too far? Yes—splitting a 3-method cohesive class into 3 single-method classes ("over-fragmentation") hurts readability without reducing coupling.
- **Common Trap:** Defining SRP as "a class should only do one thing / have one function."
</details>

<details>
<summary>[Intermediate] 68. How do you apply the Open/Closed Principle (OCP) in practice without over-engineering?</summary>

- **Concise Answer:** **OCP** means adding new behaviour by adding new classes/implementations (extension) rather than editing existing `if/else` or `switch` chains (modification)—typically using **interfaces + Strategy/Polymorphism** once a variation axis actually appears.
- **Go Deeper:** Example: `DiscountCalculator` taking a `DiscountPolicy` interface (`SeasonalDiscount`, `VipDiscount`) lets you add `BlackFridayDiscount` without touching `DiscountCalculator`. However, applying OCP to *every* possible future variation upfront creates speculative abstraction bloat ("YAGNI"). Wait until the **Rule of Three** or a known variation point before abstracting.
- **Likely Follow-Up:** Is it ever possible to make a system 100% closed to all modifications? No—you must choose *which* axes of change to close against based on domain likelihood.
- **Common Trap:** Creating 5 interfaces for a one-off requirement that never varies.
</details>

<details>
<summary>[Intermediate] 69. What are the three formal behavioural rules of the Liskov Substitution Principle (LSP)?</summary>

- **Concise Answer:** For `Subtype` to safely substitute `Base`: (1) **Preconditions cannot be strengthened** (accept at least everything `Base` accepts), (2) **Postconditions cannot be weakened** (deliver at least everything `Base` promises), and (3) **Class invariants must be preserved** (plus no unexpected new checked/semantic exceptions).
- **Go Deeper:** If `FileCache.get(key)` returns `null` on miss, a `StrictCache extends FileCache` that throws `KeyNotFoundException` on miss **weakens the postcondition / violates exception contract** and breaks callers. Similarly, if `Base.setAge(int)` accepts `0..150` and `Sub.setAge(int)` throws if `age < 18`, it **strengthens the precondition**.
- **Likely Follow-Up:** How does `ReadOnlyList extends List` violate LSP? Calling `add()` throws `UnsupportedOperationException`, breaking `List`'s contract.
- **Common Trap:** Thinking LSP is only about method signatures compiling cleanly—it's about **runtime behavioural contracts**.
</details>

<details>
<summary>[Basic] 70. Distinguish Association, Aggregation, and Composition with real-world examples.</summary>

- **Concise Answer:** **Association** is a general peer relationship (`Doctor` <-> `Patient`). **Aggregation** is a "has-a" whole-part relationship where parts can exist independently (`Library` o-- `Book`). **Composition** is an exclusive "owns-a" relationship where parts cannot exist without the whole (`Order` *-- `OrderLineItem`).
- **Go Deeper:** Test it with **deletion**: if you delete the `Library`, the `Book`s still exist (can move to another branch) -> **Aggregation**. If you delete an `Order`, its `OrderLineItem`s have no meaning on their own and are deleted -> **Composition**.
- **Likely Follow-Up:** How do you represent Composition vs Aggregation in code? Composition: whole creates/owns the part (`private final List<LineItem> items = new ArrayList<>()`) and never leaks mutable references. Aggregation: parts are passed in via constructor/setter (`Team(List<Player> players)`).
- **Common Trap:** Mixing up the UML diamond symbols: **filled diamond** (`*--`) = Composition (strong ownership), **hollow diamond** (`o--`) = Aggregation (shared).
</details>

<details>
<summary>[Intermediate] 71. Compare the Strategy Pattern vs Subclassing (Inheritance).</summary>

- **Concise Answer:** **Subclassing** bakes a behaviour variation into the class hierarchy at compile time (causing class explosion when combining dimensions). **Strategy** encapsulates each algorithm behind an interface and injects it via composition, allowing runtime swapping and independent combination.
- **Go Deeper:** Imagine `Duck` with `fly()` and `quack()`. Using inheritance for 3 fly modes x 3 quack modes requires **9 subclasses** (`FastFlySilentQuackDuck`, etc.). Using Strategy (`FlyBehaviour`, `QuackBehaviour`), you need only **3 + 3 = 6 small strategies** and 1 `Duck` class, and you can even swap `duck.setFlyBehaviour(new RocketFly())` at runtime.
- **Likely Follow-Up:** When is subclassing simpler than Strategy? When there is only one fixed axis of variation and subclasses need access to `protected` base state.
- **Common Trap:** Building deep multi-dimensional inheritance trees instead of composing orthogonal Strategies.
</details>

<details>
<summary>[Intermediate] 72. Compare the Decorator Pattern vs Subclassing.</summary>

- **Concise Answer:** **Subclassing** adds features statically at compile time. **Decorator** wraps an object implementing the *same interface* at runtime, stacking responsibilities dynamically (e.g., `new BufferedInputStream(new GzipInputStream(new FileInputStream(...)))`).
- **Go Deeper:** Decorators preserve the original interface, forward calls to the wrapped component, and add behaviour before/after delegation. Unlike inheritance, you can stack decorators in *any* order and count at runtime without creating $2^N$ subclasses.
- **Likely Follow-Up:** What is the downside of Decorator? Many small wrapper classes, harder debugging of deeply nested stacks, and object-identity breaks (`decorator != wrapped`).
- **Common Trap:** Confusing Decorator (same interface, adds behaviour) with Adapter (converts *different* interfaces).
</details>

<details>
<summary>[Intermediate] 73. What are the trade-offs of the Singleton Pattern, and why is it often called an anti-pattern?</summary>

- **Concise Answer:** **Singleton** guarantees a class has only one instance and a global access point, but it introduces **hidden global state**, couples callers to a concrete class (`Singleton.getInstance()`), and makes unit testing hard (state leaks between tests, impossible to mock cleanly).
- **Go Deeper:** Prefer **Dependency Injection** with a *single-instance scope* (e.g., Spring `@Service` or a single instance created in `main()` and passed via constructors). That gives you the *benefit* of one shared instance without global static coupling.
- **Likely Follow-Up:** When is a Singleton acceptable? Truly stateless utilities, hardware/OS singletons (logger sink, runtime config) if accessed behind an interface.
- **Common Trap:** Writing a naive lazy Singleton without thread safety (`if (instance == null) instance = new Singleton();`).
</details>

<details>
<summary>[Basic] 74. Factory Method vs Abstract Factory vs Builder: when do you use each?</summary>

- **Concise Answer:** **Factory Method** delegates creation of *one* product to a subclass/method (`createLogger()`). **Abstract Factory** creates *families* of related products (`WinButton` + `WinCheckbox` vs `MacButton` + `MacCheckbox`). **Builder** constructs *one complex object* step-by-step with many optional parameters.
- **Go Deeper:**
| Pattern | Focus | Solves |
| :--- | :--- | :--- |
| **Factory Method** | Single product polymorphism | Decouples creator from concrete class |
| **Abstract Factory** | Cohesive product families | Ensures UI/DB components match each other |
| **Builder** | Step-by-step construction | Replaces telescoping constructors (`new Pizza(a, b, null, true, false)`) |
- **Likely Follow-Up:** Can Builder also enforce immutability? Yes—`Builder.build()` validates all invariants and passes fields to a `private` constructor of an immutable class.
- **Common Trap:** Confusing Builder (constructs one complex object incrementally) with Abstract Factory (returns complete objects from a family immediately).
</details>

<details>
<summary>[Intermediate] 75. What is an Anemic Domain Model vs a Rich Domain Model?</summary>

- **Concise Answer:** An **Anemic Domain Model** consists of dumb data-bag classes (only fields + getters/setters) while all business logic lives in `*Service` classes. A **Rich Domain Model** places domain behaviour and invariant enforcement *inside* the domain objects themselves (`order.cancel()`, `account.transferTo()`).
- **Go Deeper:** Anemic models are essentially procedural programming dressed in class syntax—business invariants can be bypassed by any service calling `setStatus()`. Rich models align with true OOP (state + behaviour together) and Domain-Driven Design (DDD), while `*Service` classes only coordinate cross-entity workflows and infrastructure.
- **Likely Follow-Up:** When is an anemic data class actually appropriate? **DTOs** (Data Transfer Objects) at API/network boundaries, where the sole purpose is serialisation, not domain behaviour.
- **Common Trap:** Putting database/HTTP calls inside domain entities—keep domain objects pure and push I/O to repositories/services.
</details>

<details>
<summary>[Basic] 76. What is a God Object anti-pattern, and how do you refactor it?</summary>

- **Concise Answer:** A **God Object** is a massive class that knows too much and does too much (hundreds/thousands of lines, dozens of fields and dependencies), violating SRP and creating a maintenance bottleneck.
- **Go Deeper:** Refactor incrementally using **Extract Class**: group cohesive fields and methods into focused collaborators (e.g., `OrderPricing`, `InventoryValidator`, `NotificationDispatcher`), inject them into the original class as a facade so callers don't break, and then gradually migrate callers.
- **Likely Follow-Up:** How do you spot a God Object early? High LCOM (Lack of Cohesion of Methods), huge constructor parameter lists, and every feature PR touching the same file.
- **Common Trap:** Trying to rewrite a 3,000-line God Object from scratch in one PR instead of incremental Strangler/Extract Class refactoring.
</details>

<details>
<summary>[Intermediate] 77. Compare Adapter, Facade, and Proxy patterns.</summary>

- **Concise Answer:** All three wrap another object, but with different intents: **Adapter** *translates* an incompatible interface into the one a client expects; **Facade** *simplifies* a complex subsystem behind a clean high-level API; **Proxy** implements the *same* interface to control access (lazy loading, auth, caching, RPC).
- **Go Deeper:**
- `XmlToJsonAdapter` implements `JsonParser` and wraps `LegacyXmlParser` (interface conversion).
- `OrderFacade.placeOrder()` orchestrates `Inventory`, `Payment`, and `Shipping` (complexity hiding).
- `LazyImageProxy` implements `Image` and loads bytes from disk only on `draw()` (access control).
- **Likely Follow-Up:** How does Decorator differ from Proxy? Decorator *adds* stackable behaviour chosen by the caller; Proxy *controls access* and usually manages the real subject's lifecycle internally.
- **Common Trap:** Saying "Proxy and Decorator are the same because both wrap the same interface"—their *intent* and ownership differ.
</details>

<details>
<summary>[Intermediate] 78. What is the Observer Pattern, and what is the "Lapsed Listener" memory leak?</summary>

- **Concise Answer:** The **Observer Pattern** defines a one-to-many subscription where a `Subject` notifies registered `Observer`s on state changes. The **Lapsed Listener** leak happens when an observer is no longer needed, but the long-lived `Subject` still holds a strong reference to it—preventing Garbage Collection.
- **Go Deeper:** Fix lapsed listeners by: (1) explicitly calling `unsubscribe()` in lifecycle teardown (`close()`/`onDestroy()`), (2) storing observers via **`WeakReference`** (so GC can reclaim dead listeners), or (3) using scoped reactive streams (`takeUntil`).
- **Likely Follow-Up:** Push vs Pull model in Observer? Push sends the changed data in `update(event)`; Pull notifies `update(subject)` and lets the observer query only what it needs.
- **Common Trap:** Forgetting to unsubscribe listeners in UI/event-bus architectures.
</details>

<details>
<summary>[Intermediate] 79. What is Dependency Injection (Constructor vs Setter vs Field Injection)?</summary>

- **Concise Answer:** **Dependency Injection (DI)** supplies an object's collaborators from the outside. **Constructor injection** is preferred because dependencies are explicit, immutable (`final`), and guaranteed non-null at construction; **Setter injection** is for optional/reconfigurable dependencies; **Field injection** (`@Autowired` on private fields) hides dependencies and complicates unit testing without a DI container.
- **Go Deeper:** With Constructor Injection, `new OrderService(mockRepo, mockPayment)` works in plain unit tests in milliseconds with zero reflection or framework startup. Field injection forces you to use reflection or spin up the DI container just to construct the class, and makes circular dependencies (`A <-> B`) silently compile until runtime failure.
- **Likely Follow-Up:** How do you resolve a circular dependency (`A` needs `B` and `B` needs `A`)? Break the cycle by extracting the shared logic into a third class `C`, or using events/callbacks.
- **Common Trap:** Using field injection everywhere because it saves 3 lines of constructor code.
</details>

<details>
<summary>[Basic] 80. What is Cohesion vs Coupling in a Microservice or Package boundary context?</summary>

- **Concise Answer:** The same OOP principle scales up (**Common Closure Principle**): classes that change together for the same reason belong in the same package/module (**high cohesion**), while dependencies across packages should point toward stable abstractions (**low coupling**).
- **Go Deeper:** Grouping classes by *technical layer* (`controllers/`, `services/`, `models/`) often causes low feature cohesion—changing one feature touches 4 packages. Grouping by *domain feature* (`orders/`, `payments/`) keeps related changes local.
- **Likely Follow-Up:** What is the **Acyclic Dependencies Principle (ADP)**? The dependency graph between packages/modules must be a DAG (no cycles), otherwise independent builds and releases break.
- **Common Trap:** Applying OOP principles only at the single-class level and ignoring package/module boundaries.
</details>

---

### Topic 8: Language Gotchas & Internals (Java, C++, Python, JS/TS)

<details>
<summary>[Basic] 81. Explain the `equals()` and `hashCode()` contract in Java.</summary>

- **Concise Answer:** In Java, if `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` **must** be `true` (the converse is not required—hash collisions are allowed). Breaking this contract corrupts `HashMap`, `HashSet`, and `Hashtable` lookups.
- **Go Deeper:** `HashMap.get(key)` first computes `key.hashCode()` to locate the bucket, and *only then* checks `.equals()` inside that bucket. If two equal `Person("Alice")` objects return different `hashCode()`s (because you forgot to override `hashCode()`), `map.get(new Person("Alice"))` looks in the wrong bucket and returns `null`! Also: never mutate fields used in `hashCode()` while the object is a key in a `HashMap`.
- **Likely Follow-Up:** What are the 5 formal properties of `equals()`? Reflexive, Symmetric, Transitive, Consistent, and `x.equals(null) == false`.
- **Common Trap:** Using `instanceof` instead of `getClass()` carelessly in `equals()` with subclassing—a subclass adding a field can easily break **symmetry** (`parent.equals(child) == true` while `child.equals(parent) == false`).
</details>

<details>
<summary>[Intermediate] 82. How does Java Generics Type Erasure work, and what are its limitations?</summary>

- **Concise Answer:** Java implements generics via **Type Erasure**: the compiler checks type safety at compile time, then erases type parameters (`List<String>` becomes raw `List`, or `T` becomes its bound `Object`/`Comparable`) and inserts casts in bytecode.
- **Go Deeper:** Because type parameters don't exist at runtime: (1) you cannot write `new T()`, (2) you cannot write `if (obj instanceof List<String>)`, (3) you cannot create generic arrays `new T[10]`, and (4) you cannot overload `void foo(List<String>)` and `void foo(List<Integer>)` (same erased signature!).
- **Likely Follow-Up:** How does Java preserve backward compatibility with pre-Java-5 raw types? Type erasure was chosen *specifically* for binary compatibility so legacy `List` code and generic `List<String>` code share the exact same `.class` bytecode representation.
- **Common Trap:** Thinking `List<String>.class` exists or that `new ArrayList<String>()` knows its element type `String` at runtime.
</details>

<details>
<summary>[Basic] 83. Why is `String` immutable in Java, and how does the String Pool work?</summary>

- **Concise Answer:** `String` is `final` with a `private final` backing array so it can be safely cached in the **String Intern Pool**, shared across threads without locks, used safely as `HashMap` keys (cached `hashCode`), and trusted for security checks (file paths, class names, DB URLs).
- **Go Deeper:** String literals (`String a = "hi"; String b = "hi";`) point to the *same* interned instance in the String Pool, so `a == b` is `true` by coincidence—whereas `new String("hi")` allocates a separate heap object (`==` is `false`). Always compare strings with `.equals()`.
- **Likely Follow-Up:** Why use `StringBuilder` in loops? Repeated `+=` allocates a new `String` and copies all characters on every iteration ($O(N^2)$ total), whereas `StringBuilder` mutates an internal buffer in $O(N)$ amortised time.
- **Common Trap:** Relying on `==` to compare Strings because it happened to return `true` for two literals.
</details>

<details>
<summary>[Intermediate] 84. What are the rules for Checked vs Unchecked Exceptions when overriding a method in Java?</summary>

- **Concise Answer:** An overriding method **cannot throw broader checked exceptions** than the base method—it may throw the same checked exceptions, a narrower subtype, or none at all. **Unchecked** (`RuntimeException`) exceptions have no such restriction.
- **Go Deeper:** This directly enforces **LSP**: a caller catching `IOException` on `Base.read()` would break if `Sub.read()` suddenly threw a new checked `SQLException` that the caller isn't forced to handle.
- **Likely Follow-Up:** Can a subclass method omit `throws IOException` even if the parent declares it? Yes—throwing *fewer* exceptions is always safe for callers.
- **Common Trap:** Trying to add `throws Exception` in an override of a method that throws no checked exceptions.
</details>

<details>
<summary>[Intermediate] 85. In C++, what is the difference between `struct` and `class`, and what do `override` and `final` do?</summary>

- **Concise Answer:** In C++, `struct` and `class` are identical except for **default visibility**: `struct` defaults to `public` members and `public` inheritance, while `class` defaults to `private`. `override` (C++11) asks the compiler to verify a virtual method actually overrides a base method; `final` prevents further overriding or subclassing.
- **Go Deeper:** Always put `override` on overridden methods in C++: without it, a tiny signature mismatch (e.g., forgetting `const` or using `int` instead of `long`) silently creates a *brand-new* unrelated method instead of overriding the base method!
- **Likely Follow-Up:** Can a C++ `struct` have constructors, destructors, and virtual functions? Yes—everything a `class` can have.
- **Common Trap:** Thinking C++ `struct` is a plain C data-only aggregate with no methods (unlike C#, where `struct` is a value type on the stack and `class` is a reference type on the heap!).
</details>

<details>
<summary>[Intermediate] 86. Explain `const` correctness and the `mutable` keyword in C++.</summary>

- **Concise Answer:** Marking a C++ member function `const` (`int get() const`) promises not to modify the object's observable state (turning `this` into `const T*`), allowing it to be called on `const` references. `mutable` allows a specific field (like a `std::mutex` or lazy cache) to be modified even inside a `const` method.
- **Go Deeper:** `const` correctness distinguishes **bitwise constness** (no bytes modified) from **logical constness** (observable behaviour unchanged). Thread-safe getters often lock a `mutable std::mutex` inside a `const` method—that's the textbook valid use of `mutable`.
- **Likely Follow-Up:** Why pass read-only objects as `const T&` in C++? It avoids copying overhead *and* guarantees the callee cannot mutate the caller's object.
- **Common Trap:** Overusing `const_cast` to strip `const` off an object that was originally declared `const` (which is Undefined Behaviour if mutated).
</details>

<details>
<summary>[Intermediate] 87. In Python, what is the difference between `__new__` and `__init__`?</summary>

- **Concise Answer:** `__new__(cls, ...)` is a static method that **allocates and returns** the new object instance; `__init__(self, ...)` is an instance method that **initialises** the already-created object's attributes and returns `None`.
- **Go Deeper:** You almost always override `__init__`. You only override `__new__` when subclassing **immutable built-in types** (`int`, `str`, `tuple`) because by the time `__init__` runs, an immutable object is already constructed and cannot be altered—or when implementing Singletons/Flyweights that return an existing cached instance.
- **Likely Follow-Up:** What happens if `__new__` returns an instance of a *different* class? Python skips calling `__init__` on it!
- **Common Trap:** Returning a value from `__init__` (raises `TypeError`) or forgetting `super().__new__(cls)` inside `__new__`.
</details>

<details>
<summary>[Basic] 88. In Python, compare `@staticmethod`, `@classmethod`, and normal instance methods.</summary>

- **Concise Answer:** Instance methods receive `self` (the instance); `@classmethod` receives `cls` (the class) and supports polymorphic factory constructors across subclasses; `@staticmethod` receives neither `self` nor `cls` and is just a namespaced regular function.
- **Go Deeper:** Why prefer `@classmethod` for factory methods (`Date.from_string(...)`)? If `SubDate` inherits from `Date`, calling `SubDate.from_string(...)` passes `cls = SubDate`, returning a `SubDate` instance automatically—whereas a `@staticmethod` hardcoding `Date(...)` would return the wrong base type.
- **Likely Follow-Up:** When is `@staticmethod` still useful? Pure helper utilities logically scoped inside a class that don't depend on class or instance state.
- **Common Trap:** Using `@staticmethod` for factory constructors and breaking subclassing.
</details>

<details>
<summary>[Basic] 89. Why are mutable default arguments (`def add(item, target=[])`) a classic Python trap?</summary>

- **Concise Answer:** In Python, default argument expressions are evaluated **once at function definition time**, not on each call—so every invocation that omits `target` shares and mutates the exact same `list` object.
- **Go Deeper:** The idiomatic fix is using `None` as a sentinel:
```python
def add(item, target=None):
    if target is None:
        target = []
    target.append(item)
    return target
```
The same trap occurs with mutable **class attributes** (`class User: roles = []`) shared across all instances—use `self.roles = []` in `__init__` (or `field(default_factory=list)` in `@dataclass`).
- **Likely Follow-Up:** How does `@dataclass` prevent this? Python's `@dataclass` raises `ValueError: mutable default <class 'list'> for field ... is not allowed` at class creation time!
- **Common Trap:** Assigning `self.items.append(x)` when `items = []` was declared on the class body—it mutates the shared class-level list for *all* instances.
</details>

<details>
<summary>[Advanced] 90. What are `__slots__` and the Descriptor Protocol in Python?</summary>

- **Concise Answer:** Defining `__slots__ = ('x', 'y')` replaces each instance's dynamic `__dict__` hash table with a fixed-size C-like attribute array, cutting per-object memory significantly and speeding up attribute access. **Descriptors** (`__get__`, `__set__`, `__delete__`) are objects that customise attribute lookup—powering `@property`, `@classmethod`, `@staticmethod`, and ORM fields.
- **Go Deeper:** Without `__slots__`, every Python object carries a full `dict` (~100+ bytes overhead). With `__slots__`, you trade away the ability to dynamically attach arbitrary new attributes at runtime. Meanwhile, descriptors sit in the *class* dictionary; whenever `obj.attr` is accessed, Python checks if `type(obj).attr` has `__get__`/`__set__` (data descriptors even take precedence over `obj.__dict__`).
- **Likely Follow-Up:** What happens if a subclass of a `__slots__` class does *not* define `__slots__`? Python creates a `__dict__` on the subclass anyway, negating the memory savings for subclass instances.
- **Common Trap:** Assuming `__slots__` makes attributes private or read-only—it only fixes the allowed attribute names and removes `__dict__`.
</details>

<details>
<summary>[Intermediate] 91. How does JavaScript's Prototype Chain work, and is ES6 `class` different?</summary>

- **Concise Answer:** JavaScript uses **prototypal inheritance**: every object has an internal `[[Prototype]]` link to another object, and property/method lookup walks up that chain until found or `null`. ES6 `class` syntax is largely **syntactic sugar** over constructor functions and prototypes (with stricter rules like mandatory `new` and non-hoisted declarations).
- **Go Deeper:** When `dog.speak()` is called, JS checks `dog` directly, then `Dog.prototype`, then `Animal.prototype`, then `Object.prototype`. Methods defined inside `class Dog` live once on `Dog.prototype`, shared by all instances—not duplicated per object.
- **Likely Follow-Up:** What is the performance danger of mutating `Object.setPrototypeOf()` at runtime? It invalidates JS engine hidden classes (Inline Caches / Shapes in V8), deoptimising property access.
- **Common Trap:** Thinking ES6 `class` introduced Java-style class-based memory models to JavaScript.
</details>

<details>
<summary>[Intermediate] 92. Explain `this` binding in JavaScript (`call`, `apply`, `bind`, and Arrow Functions).</summary>

- **Concise Answer:** In regular JS functions, `this` is determined **dynamically at the call site** (whoever is left of the dot, or `undefined` in strict mode if detached). `call`/`apply`/`bind` explicitly set `this`. **Arrow functions** have no `this` of their own—they capture `this` **lexically** from the enclosing scope.
- **Go Deeper:** Classic bug: `const fn = button.onClick; fn();` loses `button` as `this`! Solutions: `button.onClick.bind(button)`, calling `() => button.onClick()`, or defining the handler as an arrow function inside the constructor/class field.
- **Likely Follow-Up:** Difference between `call`, `apply`, and `bind`? `call(thisArg, a, b)` invokes immediately with positional args; `apply(thisArg, [a, b])` invokes immediately with an array; `bind(thisArg)` returns a *new* bound function without invoking it.
- **Common Trap:** Using an arrow function as a prototype/object method (`obj = { x: 1, getX: () => this.x }`)—`this` captures the outer module/window scope, not `obj`!
</details>

<details>
<summary>[Intermediate] 93. How does TypeScript's Structural Typing affect OOP class hierarchies?</summary>

- **Concise Answer:** TypeScript uses **structural typing** ("duck typing at compile time"): two classes with identical public members are assignment-compatible even without `implements` or `extends`—unless they contain `private` or `protected` fields.
- **Go Deeper:** If `class Dog { name: string }` and `class Cat { name: string }`, `const d: Dog = new Cat();` compiles cleanly in TypeScript! Adding a `private id: number` field switches TypeScript to **nominal-like checking** for that class (the `private` member must originate from the same declaration).
- **Likely Follow-Up:** Are TypeScript `interface`s and `abstract` classes present at runtime? `interface` and `type` are **100% erased**; `abstract class` compiles to a regular JS constructor function.
- **Common Trap:** Expecting `instanceof MyInterface` to work in TypeScript (interfaces don't exist at runtime!).
</details>

<details>
<summary>[Basic] 94. What are Boxing and Unboxing, and why do they hurt OOP performance in Java/C#?</summary>

- **Concise Answer:** **Boxing** wraps a primitive value (`int`, `double`) into a heap-allocated object (`Integer`, `Double`); **unboxing** extracts the primitive back. Doing this inside loops or collections (`List<Integer>`) causes heap allocations, GC pressure, and pointer-chasing cache misses.
- **Go Deeper:** In Java, `Integer sum = 0; for (int i = 0; i < 1e6; i++) sum += i;` silently unboxes `sum`, adds `i`, and **boxes a brand-new `Integer` on every iteration** (1 million heap objects!). Use primitive `int sum = 0`, `IntStream`, or specialised primitive collections (`IntArrayList`).
- **Likely Follow-Up:** Why does `Integer.valueOf(100) == Integer.valueOf(100)` return `true` in Java, while `1000 == 1000` returns `false`? Java caches boxed `Integer` objects for `-128..127` (`IntegerCache`); outside that range, `new Integer` instances have different identities!
- **Common Trap:** Comparing `Integer` objects with `==` instead of `.equals()` because small test values (`-128..127`) passed!
</details>

<details>
<summary>[Intermediate] 95. In Python, how does attribute lookup order work between instance `__dict__`, class attributes, and `@property`?</summary>

- **Concise Answer:** Python resolves `obj.x` in a strict precedence order: (1) **Data descriptors** on `type(obj)` (like `@property` with setter), (2) **`obj.__dict__['x']`**, (3) **Non-data descriptors & class attributes** on `type(obj)` and its MRO, and (4) `__getattr__` fallback if not found.
- **Go Deeper:** Because `@property` is a data descriptor, `obj.x = 5` invokes the setter rather than writing into `obj.__dict__`. Conversely, reading a regular class attribute `obj.count` finds it in step 3, while `obj.count = 1` writes a *new* `'count'` key into `obj.__dict__` (shadowing the class attribute for that instance only!).
- **Likely Follow-Up:** What is the difference between `__getattr__` and `__getattribute__`? `__getattribute__` intercepts *every* attribute access; `__getattr__` is only called as a fallback when normal lookup fails with `AttributeError`.
- **Common Trap:** Expecting `obj.class_var += 1` on an immutable `int` class variable to update the class variable—it reads `Class.class_var` and creates a shadowed instance variable `obj.class_var`!
</details>

<details>
<summary>[Advanced] 96. Explain C++ Name Hiding (Shadowing) across Inheritance.</summary>

- **Concise Answer:** In C++, if a `Derived` class defines a function with the **same name** as a `Base` function (even with *different* parameters!), it **hides all overloads** of that name from `Base` during name lookup.
- **Go Deeper:**
```cpp
struct Base { void f(int); void f(double); };
struct Derived : Base { void f(std::string); };
Derived d;
d.f(42); // COMPILE ERROR: Base::f(int) is hidden!
```
Because C++ performs **name lookup before overload resolution**, it stops searching at `Derived` once it finds `f`. Fix it by bringing base overloads into scope with `using Base::f;`.
- **Likely Follow-Up:** Does Java do this? No—Java inherits all base overloads and performs overload resolution across the combined set.
- **Common Trap:** Assuming C++ automatically merges base and derived overloads with the same name.
</details>

---

### Topic 9: Concurrency, Immutability & Testing in OOP

<details>
<summary>[Intermediate] 97. What makes an Object Thread-Safe? Compare Stateless, Immutable, and Synchronised objects.</summary>

- **Concise Answer:** An object is **thread-safe** when concurrent access from multiple threads never corrupts its invariants without requiring external caller locking. The three main strategies are: (1) **Stateless** (no mutable fields—always thread-safe), (2) **Immutable** (state fixed at construction—safe to share freely), and (3) **Synchronised/Confined** (guarding mutable state with locks, atomics, or thread confinement).
- **Go Deeper:** Immutability is the cleanest concurrency strategy because reads require zero locking and zero memory-fence contention. When mutable state is unavoidable, encapsulate the lock *inside* the class (`private final Object lock = new Object()`) so callers can't forget to lock or deadlock on `this`.
- **Likely Follow-Up:** Why avoid `synchronized` on `this` or public lock objects? External code can also lock on `this`, creating unexpected **deadlocks** or lock contention.
- **Common Trap:** Thinking a class made of thread-safe fields (e.g., two `AtomicInteger`s) is automatically thread-safe for compound invariants (`check-then-act` or `a + b == 100`).
</details>

<details>
<summary>[Advanced] 98. Explain Double-Checked Locking (DCL) for Singleton and why `volatile` is mandatory.</summary>

- **Concise Answer:** **Double-Checked Locking** avoids acquiring a lock on every `getInstance()` call by checking `if (instance == null)` *before* and *after* acquiring the lock. **`volatile`** is mandatory (in Java 5+ / C++ `std::atomic`) to prevent **instruction reordering** from publishing a partially constructed object.
- **Go Deeper:** `instance = new Singleton()` has 3 steps: (1) allocate memory, (2) run constructor, (3) assign pointer to `instance`. Without `volatile`, the CPU/compiler may reorder (3) before (2)—meaning Thread B sees `instance != null` in the outer check and uses an uninitialised object! Even better in Java: use the **Initialization-on-Demand Holder Idiom** (`private static class Holder { static final Singleton INSTANCE = new Singleton(); }`) or an `enum` Singleton.
- **Likely Follow-Up:** Why is `enum` Singleton recommended in Java? It is thread-safe, concise, and immune to reflection and serialisation attacks.
- **Common Trap:** Writing DCL without `volatile` (broken before and even in modern Java/C++).
</details>

<details>
<summary>[Advanced] 99. What is Safe Publication, and how does `final` help in Java's Memory Model?</summary>

- **Concise Answer:** **Safe publication** ensures that when one thread creates an object and shares its reference with another thread, the second thread sees all fields initialised by the constructor rather than stale zero-values. In the Java Memory Model, **`final` fields** have special freeze semantics guaranteeing visibility after construction without extra locks—provided `this` doesn't escape during construction.
- **Go Deeper:** If a constructor registers `this` in a global listener list *before* finishing (`this` escape), another thread can read `final` fields before they are frozen! Other safe publication mechanisms: static initialisers, `volatile` references, `AtomicReference`, or fields guarded by a lock.
- **Likely Follow-Up:** What happens if a `final` field points to a mutable `HashMap`? The *reference* to the `HashMap` is safely published, but mutations to the map's entries after construction are *not* thread-safe.
- **Common Trap:** Starting a background thread or registering an event listener inside a constructor (`this` escape).
</details>

<details>
<summary>[Basic] 100. How do Interfaces and Dependency Injection make OOP code Unit-Testable?</summary>

- **Concise Answer:** By depending on **interfaces** injected via the constructor, a class can be tested in complete isolation by passing lightweight **test doubles** (fakes/stubs/mocks) instead of real databases, clocks, or payment APIs.
- **Go Deeper:** If `BillingService` calls `new StripeClient()` or `LocalDateTime.now()` directly, tests are slow, flaky, and time-dependent. Injecting `PaymentGateway` and `Clock` lets unit tests run deterministically in microseconds with zero network I/O.
- **Likely Follow-Up:** What is a "Seam" in legacy code (Michael Feathers)? A place where you can alter behaviour in tests without editing the production code—such as an injected interface or an overridable factory method.
- **Common Trap:** Using heavyweight reflection mocking frameworks (like PowerMock) to mock `static` or `new` calls instead of refactoring the design to inject dependencies.
</details>

<details>
<summary>[Intermediate] 101. Distinguish Stub, Mock, Fake, and Spy in OOP testing.</summary>

- **Concise Answer:** A **Stub** returns canned answers to calls; a **Fake** has a working lightweight implementation (e.g., in-memory `HashMap` repository); a **Mock** verifies *behaviour/interactions* (asserting a method was called with specific args); a **Spy** wraps a real object and records calls while delegating.
- **Go Deeper:**
| Test Double | Purpose | Example |
| :--- | :--- | :--- |
| **Dummy** | Passed to satisfy signature, never used | `null` or empty logger |
| **Stub** | Canned return values (state verification) | `clockStub.now()` returns fixed timestamp |
| **Fake** | Working shortcut implementation | `InMemoryUserRepo` using `Map` |
| **Mock** | Verifies expectations/calls (behaviour verification) | `verify(emailMock).send(user)` |
| **Spy** | Wraps real object + records invocations | Real list wrapped to count `add()` calls |
- **Likely Follow-Up:** Why do many senior engineers prefer **Fakes** and **Stubs** over heavy **Mocks**? Over-mocking couples tests tightly to internal method call sequences, making refactoring painful even when observable behaviour hasn't changed.
- **Common Trap:** Calling every test double a "mock."
</details>

<details>
<summary>[Basic] 102. Should you unit-test `private` methods directly? Why or why not?</summary>

- **Concise Answer:** No—test `private` methods indirectly through the class's **public API**. Testing private methods directly (via reflection or making them package-private solely for tests) couples tests to internal implementation details and breaks refactoring.
- **Go Deeper:** If a `private` method is so complex that it feels impossible to test through the public interface, that's a strong **design signal**: the logic likely belongs in its own cohesive collaborator class (e.g., `TaxCalculator`) with a clean public interface that can be injected and tested directly!
- **Likely Follow-Up:** What if a legacy class has a huge private method you need to cover before refactoring? Temporarily make it package-private/`internal` to pin down behaviour, extract it into a new class, and delete the temporary exposure.
- **Common Trap:** Using reflection in unit tests to invoke private methods.
</details>

<details>
<summary>[Intermediate] 103. What are the pitfalls of Java's `Cloneable` interface, and what should you use instead?</summary>

- **Concise Answer:** `Object.clone()` is widely considered broken: `Cloneable` has no `clone()` method (it's a magic marker), `super.clone()` bypasses constructors, it performs a **shallow copy** by default, and it conflicts with `final` fields. Use **Copy Constructors** (`new User(other)`) or **static factory methods** (`User.copyOf(other)`) instead.
- **Go Deeper:** A copy constructor gives you full compile-time type safety, works cleanly with `final` fields, doesn't throw `CloneNotSupportedException`, and lets you explicitly choose deep vs shallow copying per field.
- **Likely Follow-Up:** When is `clone()` still seen in Java? On **arrays** (`int[] copy = arr.clone();`), where array cloning is fast, type-safe, and does not throw `CloneNotSupportedException`.
- **Common Trap:** Implementing `Cloneable` and calling `super.clone()` on a class with mutable fields without deep-copying them.
</details>

<details>
<summary>[Intermediate] 104. How do `transient` fields and `serialVersionUID` work in Object Serialisation?</summary>

- **Concise Answer:** Marking a field `transient` excludes it from default binary serialisation (useful for passwords, caches, or non-serialisable handles like `Thread`/`Socket`). `serialVersionUID` is a version hash verifying that the sender and receiver share compatible class definitions during deserialisation.
- **Go Deeper:** During Java deserialisation, `transient` fields are initialised to their default zero-values (`null`, `0`, `false`)—so if your class has invariants on a transient field, you must restore it in `readObject()`. Also, default Java serialisation is a known **security risk** (deserialisation gadgets) and tightly couples binary payloads to class internals—prefer explicit **JSON/Protobuf DTOs** instead.
- **Likely Follow-Up:** What happens if you omit `serialVersionUID` and add a new field to the class later? The JVM auto-generates a new UID and throws `InvalidClassException` when reading older serialised data.
- **Common Trap:** Serialising domain entities directly over the wire instead of mapping to versioned DTOs.
</details>

<details>
<summary>[Intermediate] 105. How can Memory Leaks still happen in Garbage-Collected OOP languages (Java/Python/JS)?</summary>

- **Concise Answer:** GC only reclaims **unreachable** objects; a memory leak occurs when objects are no longer logically needed by the program but remain **strongly reachable** through forgotten references.
- **Go Deeper:** Common OOP causes: (1) **Unbounded static caches/maps**, (2) **Lapsed listeners/callbacks** registered on long-lived event buses, (3) **ThreadLocal** variables not cleared in thread pools, (4) **Unclosed resources** (`InputStream`, DB connections), and (5) **Inner classes / Closures** implicitly holding a strong reference to their outer `this` instance.
- **Likely Follow-Up:** How do non-static inner classes in Java cause leaks? Every non-static inner class (and anonymous `Runnable`) holds a hidden `this$0` reference to its enclosing outer object! Use `static` nested classes when outer state isn't needed.
- **Common Trap:** Believing "Java/Python has Garbage Collection, so memory leaks are impossible."
</details>

<details>
<summary>[Intermediate] 106. Why can `WeakReference` and `WeakHashMap` prevent OOP caching/listener leaks?</summary>

- **Concise Answer:** A **strong reference** prevents GC from reclaiming an object; a **`WeakReference`** allows GC to collect the object as soon as no strong references remain—ideal for canonicalising caches (`WeakHashMap`) and observer registries.
- **Go Deeper:** In `WeakHashMap<Key, Value>`, keys are held weakly: once a key has no external strong references, GC reclaims the key and the map entry is automatically purged. (Careful: never let the *Value* hold a strong reference back to the *Key*, or the key will never be collected!)
- **Likely Follow-Up:** Difference between `WeakReference` and `SoftReference` in Java? `WeakReference` is cleared aggressively on the next GC cycle; `SoftReference` is cleared only when the JVM is running low on memory (more suitable for memory-sensitive caches).
- **Common Trap:** Using `WeakHashMap` with `String` literals as keys—interned literals are strongly referenced by the String Pool forever, so they're never collected!
</details>

<details>
<summary>[Advanced] 107. How does Polymorphic Design help you avoid `switch` statements on Type Codes, and when is a `switch` actually better?</summary>

- **Concise Answer:** Replacing `switch (employee.type)` with `employee.calculatePay()` eliminates duplicated branching across the codebase and satisfies **OCP** when new employee types are added. However, a `switch` (especially exhaustive pattern matching on `sealed` types) is better when the set of types is **closed/fixed** and you frequently add new *operations* or cross-cutting serialisers.
- **Go Deeper:** This is the **Expression Problem** in practice:
  - **Many new types, fixed operations** -> OOP **Polymorphism** (`interface Shape { area(); draw(); }`).
  - **Fixed types, many new operations** -> **Visitor** or **Sealed-type Pattern Matching** (`switch (astNode) { case Add a -> ... }`).
- **Likely Follow-Up:** How do Java 21 / C# / Rust pattern matching improve `switch`? Exhaustiveness checking at compile time ensures you never forget a new `sealed` subtype!
- **Common Trap:** Dogmatically banning every `switch` statement even when working with closed ASTs or boundary DTOs.
</details>

<details>
<summary>[Basic] 108. How do you decide between Inheritance, Composition, Interface, and Static Utility for a new feature?</summary>

- **Concise Answer:** Use a **Static Utility** only for pure, stateless functions (`Math.max`). Use an **Interface** to define a swappable contract/capability. Use **Composition** by default to assemble behaviour from collaborators. Use **Inheritance** only when there is a strict behavioural **"is-a"** relationship satisfying **LSP** and sharing controlled base contracts.
- **Go Deeper:** Quick checklist in an interview:
  1. Does it need runtime polymorphism or test mocking? -> **Interface + Composition**.
  2. Does it have mutable state or invariants? -> **Class** (not static utility).
  3. Is `Sub` 100% substitutable for `Base` in all edge cases? -> If yes, **Inheritance** is valid; if no, **Composition**.
- **Likely Follow-Up:** What if two classes share 80% identical code? Don't force inheritance if they aren't the same domain concept—extract the shared 80% into a **composed helper object** that both classes delegate to!
- **Common Trap:** Using inheritance purely for **code reuse** ("I want `B` to reuse `A`'s helper methods") when `B` is not behaviourally an `A`.
</details>

---
**Navigation:** [Module Index](./README.md) | [Next: OOP Cheatsheets](../16-cheatsheets/00-oop-cheatsheets.md)
