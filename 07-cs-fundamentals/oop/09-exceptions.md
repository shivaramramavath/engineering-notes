# Exceptions & Error Handling in OOP

> **Summary:** Exceptions represent abnormal runtime conditions as polymorphic objects, separating normal business flow from error-handling logic via structured `try-catch-finally` stack unwinding.

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Intermediate |
| **Prerequisites** | [08 - Object Lifecycle & Memory](./08-object-lifecycle-and-memory.md) |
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
An **exception** is an object (typically inheriting from a base `Throwable`/`Exception` class) representing an error or unexpected event that disrupts normal program execution.
- **`throw` / `raise`:** Signals an error and immediately transfers control up the call stack.
- **`try`:** Wraps code that might throw an exception.
- **`catch` / `except`:** Handles specific exception types polymorphically (catching a parent exception catches all its subclasses).
- **`finally`:** Executes cleanup code regardless of whether an exception occurred.

---

## 2. Why It Exists
Before exceptions, C-style functions returned **error codes** (`-1`, `NULL`, `errno`):
1. **Silent Ignoring:** Callers easily forgot to check return codes, letting corrupted state propagate.
2. **Cluttered Happy Path:** Every single function call needed `if (err != OK) return err;`, burying business logic in boilerplate.
3. **Constructor Limitation:** Constructors have no return value—they *cannot* return an error code, so throwing an exception is the only clean way to abort construction of an invalid object.

---

## 3. Intuition & Analogy
Think of a **hospital emergency escalation**:
- A nurse (`helperMethod()`) detects a critical issue and **throws** an emergency alert rather than trying to finish routine paperwork.
- The alert travels up the chain of command (**stack unwinding**) past intermediate rooms that don't handle it, until it reaches the specialist (**`catch` block**) trained for that exact emergency type.
- Regardless of how the emergency ends, the operating room is sterilized afterward (**`finally` / `try-with-resources`**).

---

## 4. How It Works
```mermaid
flowchart TD
    A["main() calls service()"] --> B["service() calls parseFile()"]
    B --> C["parseFile() throws FileNotFoundException"]
    C --> D{"parseFile has matching catch?"}
    D -->|"No"| E["Unwind parseFile stack frame (run finally/destructors)"]
    E --> F{"service() has matching catch?"}
    F -->|"No"| G["Unwind service stack frame"]
    G --> H{"main() catches IOException?"}
    H -->|"Yes (polymorphic match!)"| I["Execute main() catch block, then finally"]
```

**Java's Exception Hierarchy (`Throwable`):**
- **`Error`** (unchecked): Serious JVM/system failures (`OutOfMemoryError`, `StackOverflowError`)—applications should not catch these.
- **`Exception` -> `RuntimeException`** (unchecked): Programming bugs (`NullPointerException`, `IllegalArgumentException`, `IndexOutOfBoundsException`)—compiler does not force `try/catch`.
- **`Exception` (non-`RuntimeException`)** (checked): Recoverable external conditions (`IOException`, `SQLException`)—compiler forces caller to either `catch` or declare `throws`.

*(Note: C++, Python, C#, and JavaScript only have **unchecked** exceptions—no `throws` clause enforcement by the compiler.)*

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Stack Unwinding** | Popping call frames off the stack from the `throw` site up to the matching `catch` block, running `finally` blocks / C++ destructors along the way. |
| **Checked Exception** | Compile-time enforced exception (Java) that callers must explicitly handle or declare with `throws`. |
| **Unchecked Exception** | Runtime exception not enforced by the compiler (bugs or unrecoverable errors). |
| **Exception Chaining / Wrapping** | Catching a low-level exception (`SQLException`) and throwing a domain exception (`OrderSaveException(cause)`) while preserving the root stack trace. |
| **Resource Leak / `try-with-resources`** | Ensuring `AutoCloseable` resources close deterministically even when exceptions unwind the stack. |
| **Exception Swallowing** | Catching an exception in an empty `catch (Exception e) {}` block, silently hiding failures. |

---

## 6. Worked Example / Numerical
Trace **exception hierarchy matching**, **`finally`**, and **`try-with-resources`**:

```java
class Demo {
    static int test() {
        try {
            int x = 10 / 0; // throws ArithmeticException (subclass of RuntimeException)
            return 1;
        } catch (ArithmeticException e) {
            System.out.println("Caught specific");
            return 2;
        } catch (Exception e) {
            System.out.println("Caught general");
            return 3;
        } finally {
            System.out.println("Cleanup in finally");
        }
    }
}
```

**Execution Trace:**
1. `10 / 0` throws `ArithmeticException`. `return 1` is skipped.
2. `catch` blocks are checked **top-to-bottom**. `ArithmeticException` matches the first block -> prints `"Caught specific"`.
3. Before `return 2` actually returns to the caller, `finally` executes -> prints `"Cleanup in finally"`.
4. `test()` returns `2`.
*(Note: If you put `catch (Exception e)` **before** `catch (ArithmeticException e)`, Java fails to compile because the more specific `catch` is unreachable!)*

---

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Exceptions** | Separates error handling from happy path; impossible to silently ignore; works in constructors. | Capturing stack traces is expensive; hidden control-flow jumps can hurt readability. |
| **Checked Exceptions (Java)** | Documents recoverable failure modes in method signatures. | Boilerplate `throws` propagation; awkward inside lambdas/Streams (`Function<T,R>`). |
| **Result / Either Types (Rust/Go)** | Explicit in return type (`Result<T, E>`); zero stack-unwinding cost. | Verbose error-propagation boilerplate without `?` operator syntax. |

---

## 8. Comparison Table
| Feature | Checked Exception (Java) | Unchecked Exception (Java/Python/C++/C#) | Error Return / `Result<T, E>` (Go/Rust) |
| :--- | :--- | :--- | :--- |
| **Compile-Time Check?** | Yes (`try/catch` or `throws` required) | No | Yes (caller must inspect/unwrap `Result`) |
| **Typical Use Case** | Recoverable external I/O (`FileNotFound`) | Programming bugs (`NullPointer`, `ValueError`) | Expected domain/I/O failures without unwinding |
| **Performance Cost** | Fast on happy path; expensive when thrown (stack trace) | Fast on happy path; expensive when thrown | Uniform, predictable cost (no stack unwinding) |
| **Works in Constructors?** | Yes | Yes | No (must use factory functions) |

---

## 9. Real-World Usage
- **Global Exception Handlers (Spring `@ControllerAdvice`, Express/FastAPI middleware):** Domain exceptions bubble up from services and are mapped centrally to HTTP status codes (`NotFoundException` -> `404`, `ValidationException` -> `400`).
- **Exception Wrapping:** Repository layers catch vendor-specific `SQLException` and wrap it in a generic `DataAccessException` so business logic doesn't depend on SQL internals.
- **Custom Domain Exceptions:** `InsufficientFundsException`, `OrderAlreadyShippedException` carry structured context (`accountId`, `requiredAmount`) rather than raw strings.

---

## 10. Common Misconceptions
1. **"Exceptions are good for normal control flow (like breaking out of a loop or checking if a key exists)."**
   False. Constructing an exception captures the entire call stack (thousands of nanoseconds) and obscures intent. Use `Map.containsKey()` or `Optional` for expected cases; reserve exceptions for *exceptional* failures.
2. **"Putting `return` inside a `finally` block is harmless."**
   Dangerous! A `return` inside `finally` **silently discards** any exception thrown in `try` or `catch` and overrides their return values. Never `return` or `throw` inside `finally`.
3. **"Catching `Exception` (or `Throwable`) everywhere makes code safer."**
   False. Catching overly broad types hides bugs (like `NullPointerException` or `OutOfMemoryError`) and masks real failures. Catch the most specific exception you can actually recover from.
4. **"Checked exceptions are universally loved."**
   False. C#, Kotlin, Python, and TypeScript intentionally omitted checked exceptions because they create friction with higher-order functions and deep call chains.

---

## 11. Quick Revision
- Exceptions model errors as **polymorphic objects** and unwind the call stack to the nearest matching `catch`.
- **Checked exceptions** (Java) enforce handling at compile time for recoverable conditions; **unchecked exceptions** represent bugs or unrecoverable errors.
- Always order `catch` blocks from **most specific subclass to most general superclass**.
- Never swallow exceptions (`catch {}`), never use exceptions for normal control flow, and never `return` from `finally`.
- Use **`try-with-resources`** (Java) or **`with`** (Python) for deterministic resource cleanup.
- **1-Minute Spoken Interview Answer:** "Exceptions represent abnormal runtime conditions as objects, allowing error-handling code to be separated from the normal happy path via stack unwinding. In Java, exceptions split into checked exceptions (recoverable external issues enforced by the compiler) and unchecked `RuntimeException`s (programming bugs like null pointers) alongside `Error`s (JVM failures). Best practices are to throw specific domain exceptions, catch only what you can handle from most-specific to most-general, wrap low-level exceptions while preserving the root cause, use `try-with-resources` for cleanup, and never use exceptions for routine control flow."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Checked and Unchecked exceptions in Java?</summary>

- **Concise Answer (2–5 sentences):** Checked exceptions (subclasses of `Exception` excluding `RuntimeException`, like `IOException`) are verified at compile time—a method must either catch them or declare them with `throws`. Unchecked exceptions (`RuntimeException` and `Error` subclasses, like `NullPointerException`) are not checked by the compiler.
- **Go Deeper:** Use checked exceptions only for conditions the caller can reasonably recover from (e.g., retrying a missing file), and unchecked exceptions for programming errors or invalid preconditions (`IllegalArgumentException`).
- **Likely Follow-Up:** *Do Python, C#, or C++ have checked exceptions?* No—all exceptions in those languages are unchecked.
- **Common Trap:** Saying `RuntimeException` does not inherit from `Exception` (it *does* inherit from `Exception`, it's just treated specially by the compiler).
</details>

<details>
<summary>2. [Basic] What is the difference between `Error` and `Exception`?</summary>

- **Concise Answer (2–5 sentences):** Both inherit from `Throwable`, but `Error` indicates serious system/JVM-level failures (`OutOfMemoryError`, `StackOverflowError`) that an application generally cannot recover from. `Exception` represents application-level or I/O conditions that code can catch and handle.
- **Go Deeper:** Catching `Throwable` or `Error` is almost always a bug because trying to continue after an `OutOfMemoryError` leaves the application in an unpredictable state.
- **Likely Follow-Up:** *When might a framework legitimately catch `Throwable`?* At the top-level thread pool or request boundary solely to log the crash and prevent a worker thread from dying silently.
- **Common Trap:** Catching `Exception` and thinking it catches `OutOfMemoryError` (it doesn't—`Error` is a sibling of `Exception`).
</details>

<details>
<summary>3. [Basic] Why must `catch` blocks be ordered from most specific to most general?</summary>

- **Concise Answer (2–5 sentences):** Because exception matching uses polymorphism and evaluates `catch` blocks sequentially from top to bottom. If a general `catch (Exception e)` appears first, it catches every subclass too, making any subsequent `catch (FileNotFoundException e)` unreachable (a compile error in Java/C#).
- **Go Deeper:** Always catch specific exceptions first (`FileNotFoundException`), then broader parents (`IOException`), and avoid a catch-all unless at a top-level boundary.
- **Likely Follow-Up:** *Can one `catch` block handle multiple unrelated exceptions?* Yes—Java 7+ supports multi-catch: `catch (IOException | SQLException e)`.
- **Common Trap:** Putting `catch (Exception e)` above specific exceptions.
</details>

<details>
<summary>4. [Intermediate] How does `try-with-resources` improve on `try-finally` for closing resources?</summary>

- **Concise Answer (2–5 sentences):** `try-with-resources` automatically closes any `AutoCloseable` resource in reverse declaration order when the block exits, eliminating verbose `null`-check boilerplate in `finally`. Crucially, if both the `try` block and `close()` throw exceptions, `try-with-resources` preserves the primary `try` exception and attaches the `close()` exception as a **suppressed exception**, whereas `try-finally` would lose the original exception.
- **Go Deeper:** You can inspect suppressed exceptions via `e.getSuppressed()`. Python's `with` statement provides a similar guarantee via context managers (`__enter__`/`__exit__`).
- **Likely Follow-Up:** *What happens if you declare multiple resources in `try (A a = ...; B b = ...)`?* They are closed in reverse order (`b.close()`, then `a.close()`).
- **Common Trap:** Thinking `try-with-resources` is just syntax sugar with identical exception-masking behavior to `finally`.
</details>

<details>
<summary>5. [Intermediate] Why is swallowing exceptions (`catch (Exception e) {}`) an anti-pattern?</summary>

- **Concise Answer (2–5 sentences):** An empty `catch` block destroys the error signal and stack trace, allowing the program to continue running in a corrupted or partial state. Hours or days later, a mysterious failure appears far away from the root cause, making debugging nearly impossible.
- **Go Deeper:** At minimum, log the exception with context, rethrow it, or wrap it in a domain exception with the original `cause` attached (`throw new ServiceException("Failed", e)`).
- **Likely Follow-Up:** *Is there any case where ignoring an exception is acceptable?* Very rarely—for example, failing to close a read-only stream during cleanup when an earlier error is already being handled, and even then it should be documented/logged.
- **Common Trap:** Catching and printing `e.getMessage()` alone without the stack trace or cause.
</details>

<details>
<summary>6. [Intermediate] Why is it bad practice to use exceptions for normal control flow?</summary>

- **Concise Answer (2–5 sentences):** Throwing an exception is orders of magnitude slower than an `if` check because the runtime must capture a full stack trace and unwind stack frames. It also acts like a hidden `goto`, making control flow harder to read and reason about.
- **Go Deeper:** For example, calling `Integer.parseInt(str)` in a tight loop on non-numeric strings or indexing until `IndexOutOfBoundsException` wastes CPU. Use validation, `Optional`, or explicit bounds checks instead.
- **Likely Follow-Up:** *Are exceptions slow when nothing is thrown?* In modern JVMs/C++, entering a `try` block has near-zero overhead ("zero-cost exception handling" via exception tables); the cost is paid only when an exception is actually thrown.
- **Common Trap:** Thinking the `try` block itself slows down normal execution significantly.
</details>

<details>
<summary>7. [Advanced] What happens if a C++ destructor throws an exception during stack unwinding?</summary>

- **Concise Answer (2–5 sentences):** If an exception is already active and unwinding the stack, and a destructor invoked during that unwinding throws a *second* uncaught exception, C++ immediately calls `std::terminate()` and aborts the program. Because two exceptions cannot propagate simultaneously, C++ destructors should be `noexcept` and never let exceptions escape.
- **Go Deeper:** This is why destructors in C++ catch and log any cleanup errors internally rather than throwing.
- **Likely Follow-Up:** *What happens in Java if `finally` throws an exception while `try` already threw one?* Java doesn't abort—instead, the `finally` exception **replaces** and suppresses the original `try` exception (another reason to avoid throwing in `finally`).
- **Common Trap:** Assuming C++ handles double exceptions the same way Java's `finally` does.
</details>

<details>
<summary>8. [Advanced] Compare Exception-based error handling vs. `Result<T, E>` (Railway-Oriented) error handling.</summary>

- **Concise Answer (2–5 sentences):** Exceptions implicitly unwind the call stack and are invisible in return types (except Java checked exceptions), making error paths easy to miss in code review. `Result<T, E>` (used in Rust and functional OOP) encodes success or failure directly in the return type, forcing callers to handle errors explicitly with predictable, zero-unwinding performance.
- **Go Deeper:** Many modern Java/TypeScript services blend both: use `Result` / `Either` for expected business-rule failures (e.g., invalid coupon, insufficient balance) and reserve exceptions for truly unexpected infrastructure crashes.
- **Likely Follow-Up:** *Why don't constructors return `Result`?* Constructors only construct `T`; to return a `Result<T, E>`, you make the constructor private and expose a static `create()` factory returning `Result<T, E>`.
- **Common Trap:** Claiming one approach is universally superior without considering ergonomics vs. explicitness.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** What does this Java method return?
```java
int mystery() {
    try {
        return 10;
    } finally {
        return 20;
    }
}
```

<details>
<summary>Solution</summary>

It returns `20`! `finally` executes before `mystery()` returns to the caller, and a `return` inside `finally` overrides the pending `return 10` (and would even swallow any exception thrown in `try`). Never put `return` in `finally`.
</details>

**Problem 2:** Design a clean exception hierarchy for a payment service where callers need to handle `InsufficientFunds` differently from `GatewayTimeout`, while a global handler can catch any `PaymentException`.

<details>
<summary>Solution</summary>

```pseudo
class PaymentException extends RuntimeException
class InsufficientFundsException extends PaymentException (holds balance, required)
class GatewayTimeoutException extends PaymentException (holds gatewayName, retryable)
```
Callers can catch `InsufficientFundsException` specifically (prompt user), `GatewayTimeoutException` (retry), or `PaymentException` (log and return 500/502).
</details>

---

## 14. Further Reading
- [Oracle Java Tutorials — Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/)
- [Oracle — The `try-with-resources` Statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
- [Python Official Docs — Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html)

---
**Navigation:** [Previous: Object Lifecycle & Memory (Stack, Heap, GC)](./08-object-lifecycle-and-memory.md) | [Module Index](./README.md) | [Next: Generics (Parametric Polymorphism)](./10-generics-concept.md)
