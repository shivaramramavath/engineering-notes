# Logger & Log Appender Framework (Low-Level Design)

> Object-oriented design of an extensible, thread-safe logging framework (Log4j/Logback style) supporting hierarchical log levels, pluggable formatters and appenders, async ring-buffer batching, and non-blocking drop policies under 10x/100x log storms.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces & core algorithms) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements (Functional & Non-Functional)](#1-requirements-functional--non-functional)
2. [Class Diagram (Mermaid)](#2-class-diagram-mermaid)
3. [Interfaces & Relationships (Java Sketches)](#3-interfaces--relationships-java-sketches)
4. [Design Patterns Used & Why](#4-design-patterns-used--why)
5. [Key Flows (Sequence Diagram)](#5-key-flows-sequence-diagram)
6. [Core Algorithms (Pseudocode / Java)](#6-core-algorithms-pseudocode--java)
7. [Extension Points](#7-extension-points)
8. [Concurrency & Thread-Safety Considerations](#8-concurrency--thread-safety-considerations)
9. [Test Cases](#9-test-cases)
10. [Interview Follow-Ups](#10-interview-follow-ups)

---

## 1. Requirements (Functional & Non-Functional)

### Functional Requirements
1. **Log Levels:** Support `TRACE < DEBUG < INFO < WARN < ERROR < FATAL` with dynamic runtime threshold updates.
2. **Hierarchical Loggers:** Logger names like `com.app.payments.StripeClient` inherit level and appenders from parent (`com.app.payments` -> `com.app` -> `ROOT`) unless overridden.
3. **Multiple Appenders:** Route logs simultaneously to `ConsoleAppender`, `RollingFileAppender` (size/time-based rotation), or `HttpRemoteAppender`.
4. **Custom Layouts/Formatters:** Format `LogEvent` into PlainText, Pattern (`%d [%t] %-5p %c - %m`), or structured JSON.
5. **Async Logging:** Decouple application threads from slow disk/network I/O via an async appender.

### Non-Functional Requirements
- **Zero-Allocation / Low-Latency Hot Path:** Filtered-out logs (`DEBUG` when level is `INFO`) must cost `< 5 ns` (single volatile int check, no string formatting).
- **Thread-Safety & Non-Interleaved Output:** Concurrent threads writing to the same file must never interleave partial log lines.
- **10x / 100x Load & Log Storm Behavior:**
  - Under a **10x spike** (e.g., transient DB outage emitting 50k `ERROR` logs/sec), an async ring buffer batches disk writes (`fsync` amortized across batches) so application latency stays flat.
  - Under a **100x log storm** (e.g., infinite retry loop logging stack traces), a **bounded queue with level-aware shedding** drops `TRACE`/`DEBUG`/`INFO` first (preserving `ERROR`/`FATAL`) rather than blocking application threads on disk I/O or OOMing the JVM.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class LogManager {
        -ConcurrentMap~String,Logger~ registry
        -Logger rootLogger
        +getLogger(name) Logger
        +shutdown() void
    }
    class Logger {
        -String name
        -volatile LogLevel level
        -Logger parent
        -CopyOnWriteArrayList~Appender~ appenders
        -boolean additive
        +log(level, msg, args) void
    }
    class LogEvent {
        +long timestampNanos
        +LogLevel level
        +String loggerName
        +String threadName
        +String message
        +Throwable error
    }
    class Appender {
        <<interface>>
        +append(LogEvent) void
        +setLayout(Layout) void
        +close() void
    }
    class AsyncAppender {
        -BlockingQueue~LogEvent~ queue
        -List~Appender~ delegates
        -OverflowPolicy overflowPolicy
        -Thread flusher
    }
    class RollingFileAppender {
        -Layout layout
        -RotationPolicy rotationPolicy
        -ReentrantLock writeLock
    }
    class Layout {
        <<interface>>
        +format(LogEvent) String
    }

    LogManager *-- Logger : caches hierarchy
    Logger o-- Logger : parent
    Logger o-- Appender : dispatches
    Appender <|.. AsyncAppender
    Appender <|.. RollingFileAppender
    AsyncAppender o-- Appender : delegates batch
    RollingFileAppender --> Layout : formats via
    Appender ..> LogEvent : consumes
```

**Legend:** `LogManager` owns the singleton logger tree; `Logger` walks `parent` links when `additive == true`; `AsyncAppender` acts as a decorator/proxy over synchronous appenders.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum LogLevel {
    TRACE(10), DEBUG(20), INFO(30), WARN(40), ERROR(50), FATAL(60);
    private final int severity;
    LogLevel(int severity) { this.severity = severity; }
    public boolean isEnabled(LogLevel threshold) { return this.severity >= threshold.severity; }
}

public record LogEvent(
    long timestampEpochMs,
    LogLevel level,
    String loggerName,
    String threadName,
    String message,
    Throwable throwable,
    Map<String, String> mdcContext
) {}

public interface Layout {
    String format(LogEvent event);
}

public interface Appender extends AutoCloseable {
    void append(LogEvent event);
    void setFilter(LogFilter filter);
    void setLayout(Layout layout);
}

public interface LogFilter {
    boolean shouldLog(LogEvent event);
}

public interface RotationPolicy {
    boolean shouldRoll(long currentFileBytes, long fileCreatedAtMs);
    String nextArchiveName(String baseFileName, int index);
}
```

---

## 4. Design Patterns Used & Why

See [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md).

| Pattern | Where Applied | Why |
| :--- | :--- | :--- |
| **Singleton / Registry** | `LogManager` | Guarantees a single consistent logger hierarchy and clean shutdown hook across the process. |
| **Chain of Responsibility** | `Logger` -> `parent` hierarchy & `LogFilter` chain | Enables package-level overrides and composable filtering (e.g., PII redaction, rate-limiting). |
| **Strategy** | `Layout` (JSON, Pattern) & `RotationPolicy` (Size, Time) | Swaps output format or file rollover rules without touching appender I/O code. |
| **Decorator / Proxy** | `AsyncAppender` wrapping `Appender`s | Adds non-blocking buffering and batching transparently to any sink. |
| **Observer** | `Logger` notifying attached `Appender`s | Broadcasts a single `LogEvent` to console, file, and remote sinks independently. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    participant App as AppThread
    participant L as Logger
    participant P as ParentLogger
    participant AA as AsyncAppender
    participant Q as BoundedQueue
    participant F as FlusherThread
    participant RF as RollingFileAppender

    App->>L: info("Order {} paid", id)
    L->>L: check effectiveLevel <= INFO
    Note over L: Lazy format only if enabled
    L->>AA: append(LogEvent)
    AA->>Q: offer(event)
    alt queue full & level < ERROR
        AA-->>App: drop event; increment droppedCounter
    else accepted
        F->>Q: drainTo(batch, 256)
        F->>RF: append(batch)
        RF->>RF: lock; check RotationPolicy; write & flush
    end
```

**Legend:** Application threads never touch disk locks; `FlusherThread` drains batches (`drainTo`) to amortize syscalls and `writeLock` acquisition.

---

## 6. Core Algorithms (Pseudocode / Java)

### Effective Level Resolution & Lazy Formatting

```java
public void log(LogLevel level, Supplier<String> messageSupplier, Throwable t) {
    if (!level.isEnabled(getEffectiveLevel())) {
        return; // Fast path: no LogEvent allocation, no string interpolation
    }
    LogEvent event = new LogEvent(
        System.currentTimeMillis(),
        level,
        this.name,
        Thread.currentThread().getName(),
        messageSupplier.get(),
        t,
        MDC.snapshot()
    );
    Logger current = this;
    while (current != null) {
        for (Appender appender : current.appenders) {
            appender.append(event);
        }
        if (!current.additive) break;
        current = current.parent;
    }
}
```

### Level-Aware Shedding in `AsyncAppender`
```java
public void append(LogEvent event) {
    if (queue.offer(event)) return;
    // Queue is saturated (100x log storm)
    if (event.level().isEnabled(LogLevel.ERROR)) {
        // Evict one low-severity event if possible, or fall back to sync/drop metric
        droppedLowPriority.incrementAndGet();
        queue.poll(); // Best-effort make room
        if (!queue.offer(event)) droppedErrors.incrementAndGet();
    } else {
        droppedLowPriority.incrementAndGet(); // Never block caller on INFO/DEBUG
    }
}
```

---

## 7. Extension Points

1. **MDC (Mapped Diagnostic Context):** `ThreadLocal<Map<String, String>>` captured at `LogEvent` creation time so `traceId`/`requestId` survive the jump to `FlusherThread`.
2. **PII / Secret Scrubbing Filter:** Implement `LogFilter` or a `Layout` wrapper that masks credit cards/tokens via compiled regex before serialization.
3. **Token-Bucket Rate-Limiting Filter:** Deduplicate noisy identical exceptions (e.g., max 10 logs/sec per `(logger, exceptionClass)`) to survive retry storms.
4. **Disruptor / RingBuffer:** Swap `ArrayBlockingQueue` for a pre-allocated LMAX-style ring buffer to eliminate GC pressure from `LogEvent` allocation at >500k logs/sec.

---

## 8. Concurrency & Thread-Safety Considerations

- **Lock-Free Read Path:** `Logger.appenders` uses `CopyOnWriteArrayList` because appender reconfiguration is rare while `log()` calls happen millions of times per second.
- **Line Atomicity:** `RollingFileAppender` acquires a `ReentrantLock` around `write()` + `shouldRoll()` check so file rotation and line writes never interleave across threads.
- **Deadlock Avoidance:** Never hold `writeLock` while calling user `toString()` or `messageSupplier.get()`—evaluate message strings *before* acquiring any appender lock (`toString()` could itself call `logger.debug(...)` and deadlock).
- **Graceful Flush on Shutdown:** Register a JVM shutdown hook in `LogManager` that signals `AsyncAppender` to drain remaining queued events up to a bounded timeout (e.g., 2 seconds) before closing file descriptors.

---

## 9. Test Cases

| Category | Test Case | Expected Outcome |
| :--- | :--- | :--- |
| **Level Filtering** | Logger set to `WARN`, emit `INFO` and `ERROR` | `INFO` ignored (`Supplier` not invoked); `ERROR` logged. |
| **Hierarchy** | `ROOT=INFO`, `com.app=DEBUG`, `com.app.db` unset | `com.app.db` resolves effective level `DEBUG`. |
| **Concurrency** | 32 threads each log 10,000 lines to `RollingFileAppender` | Total 320,000 intact lines; zero corrupted/interleaved lines. |
| **Rollover** | Max file size `1KB`, write 5KB of logs | Active file `<= 1KB`; archived files `app.1.log`, `app.2.log` created. |
| **100x Spike** | Block `FlusherThread` and emit 50k `INFO` + 100 `ERROR` | App threads do not block; `droppedLowPriority > 0`; `ERROR`s prioritized. |

---

## 10. Interview Follow-Ups

<details>
<summary>1. Why pass `Supplier<String>` or parameterized `{}` templates instead of string concatenation?</summary>

`"User " + userId + " failed: " + payload.toString()` allocates strings and executes `toString()` *before* `logger.debug()` even checks if `DEBUG` is enabled. Parameterized messages or `Supplier<String>` defer formatting until after the `isEnabled()` check passes.
</details>

<details>
<summary>2. What happens to `ThreadLocal` MDC (like `traceId`) when using `AsyncAppender`?</summary>

Because `FlusherThread` is a different thread, reading `ThreadLocal` inside `Layout.format()` on the flusher would lose the caller's `traceId`. The caller thread must snapshot the MDC map into the immutable `LogEvent` *before* enqueuing it.
</details>

<details>
<summary>3. Under a 100x log storm, should `AsyncAppender` block the caller thread or drop logs?</summary>

For general application availability, **drop low-severity logs (`TRACE`/`DEBUG`/`INFO`)** and increment a `dropped_logs_total` metric. Blocking application threads on a full log queue causes cascading latency and thread-pool exhaustion across the entire service. (Audit/financial logs are an exception that require dedicated durable queues, not stdout/file appenders.)
</details>

<details>
<summary>4. How do you prevent `RollingFileAppender` from losing logs or corrupting files on crash?</summary>

Write UTF-8 bytes atomically per batch, flush OS buffers periodically (e.g., every 1s or N events rather than `fsync` per line), and use atomic `Files.move(..., ATOMIC_MOVE)` during rotation.
</details>

<details>
<summary>5. How would you support dynamic log-level changes in production without restarting?</summary>

Store `volatile LogLevel level` on each `Logger` (or recompute cached effective levels on mutation) and expose an admin endpoint / JMX / config-watcher callback that calls `LogManager.setLevel(loggerName, newLevel)`.
</details>

---

**Navigation:** [Prev: Task Scheduler & Thread Pool](./10-task-scheduler-and-thread-pool.md) | [Module Index](./README.md) | [Next: Library Management System](./12-library-management-system.md)
