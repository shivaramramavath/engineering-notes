# Library Management System (Low-Level Design)

> Object-oriented design of a multi-branch library management system separating abstract `Book` metadata from physical `BookItem` copies, supporting multi-criteria catalog search, reservation queues, fine calculation, and concurrency-safe checkouts.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces & core algorithms) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 20 minutes |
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
1. **Catalog & Copies:** Manage `Book` titles (ISBN, title, authors, subject) and physical `BookItem` copies (barcode, rack location, status: `AVAILABLE`, `LOANED`, `RESERVED`, `LOST`).
2. **Search:** Search books by title, author, subject, or publication date via composable criteria.
3. **Borrow & Return:** Members can borrow up to `MAX_BOOKS` (e.g., 5) for `MAX_DAYS` (e.g., 14); librarians or self-kiosks process checkouts and returns.
4. **Reservations & Waitlist:** If all copies of a book are loaned, members can reserve the title in FIFO order and receive notifications when a copy is returned.
5. **Fines & Penalties:** Compute overdue fines upon return using configurable policies (flat daily rate, tiered, or capped).

### Non-Functional Requirements
- **Strict Inventory Consistency:** A physical `BookItem` can never be checked out to two members simultaneously.
- **Fast Catalog Reads:** Search latency `< 20 ms` p99 even with millions of titles via inverted indexes.
- **10x / 100x Load & Spike Behavior:**
  - Under a **10x spike** (e.g., start-of-semester textbook rush), read-heavy catalog searches are served from an in-memory inverted index / read-through cache without locking checkout writes.
  - Under a **100x spike** (e.g., viral book club release or bot scraping `/search`), apply per-member rate limiting, paginate search results, and use per-`BookItem` optimistic/pessimistic locks so contention on one popular title does not block unrelated checkouts.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class LibrarySystem {
        -Catalog catalog
        -LoanRepository loanRepo
        -FinePolicy finePolicy
        +checkout(memberId, barcode) Loan
        +returnBook(barcode) FineReceipt
        +reserve(memberId, isbn) Reservation
    }
    class Catalog {
        -Map~String,Book~ byIsbn
        -Map~String,List~BookItem~~ itemsByIsbn
        +search(SearchSpec) List~Book~
    }
    class Book {
        -String isbn
        -String title
        -List~String~ authors
        -String subject
    }
    class BookItem {
        -String barcode
        -String isbn
        -RackLocation rack
        -BookStatus status
        -long version
    }
    class Member {
        -String memberId
        -AccountStatus status
        -int activeLoanCount
    }
    class Loan {
        -UUID loanId
        -String barcode
        -String memberId
        -LocalDate dueDate
        -LocalDate returnedDate
    }
    class Reservation {
        -UUID reservationId
        -String isbn
        -String memberId
        -Instant createdAt
        -ReservationStatus status
    }
    class FinePolicy {
        <<interface>>
        +calculateFine(dueDate, returnDate) Money
    }

    LibrarySystem --> Catalog
    LibrarySystem --> FinePolicy
    LibrarySystem o-- Loan
    LibrarySystem o-- Reservation
    Catalog *-- Book
    Book "1" o-- "many" BookItem
    Member "1" --> "many" Loan
```

**Legend:** `Book` holds bibliographic metadata; `BookItem` represents each physical barcode; `Reservation` targets an `isbn` (any copy), while `Loan` binds a specific `barcode`.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum BookStatus { AVAILABLE, RESERVED, LOANED, LOST }
public enum ReservationStatus { WAITING, FULFILLED, CANCELLED, EXPIRED }

public interface SearchSpecification {
    boolean matches(Book book);
}

public interface FinePolicy {
    BigDecimal calculateFine(LocalDate dueDate, LocalDate returnDate);
}

public interface NotificationService {
    void notifyBookAvailable(String memberId, String isbn, String barcode);
}

public interface LibraryService {
    Loan checkoutBook(String memberId, String barcode);
    BigDecimal returnBook(String barcode, LocalDate returnDate);
    Reservation reserveBook(String memberId, String isbn);
    List<Book> searchCatalog(SearchSpecification spec, int limit, int offset);
}
```

---

## 4. Design Patterns Used & Why

See [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md).

| Pattern | Where Applied | Why |
| :--- | :--- | :--- |
| **Specification** | `SearchSpecification` (`AndSpec`, `AuthorSpec`, `TitleSpec`) | Composes arbitrary search filters without exploding `Catalog` method signatures. |
| **Strategy** | `FinePolicy` (FlatDaily, Tiered, StudentDiscount) | Isolates fine rules from checkout/return orchestration. |
| **Observer** | `NotificationService` triggered on `returnBook` | Decouples waitlist fulfillment from email/SMS/push delivery channels. |
| **State** | `BookStatus` transitions on `BookItem` | Enforces valid transitions (`AVAILABLE -> LOANED -> RESERVED -> AVAILABLE`). |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    participant M as Member
    participant LS as LibrarySystem
    participant Cat as Catalog
    participant BI as BookItem
    participant NS as NotificationService

    M->>LS: returnBook(barcode)
    LS->>Cat: findItem(barcode)
    LS->>LS: compute fine via FinePolicy
    LS->>LS: close Loan; decrement member activeLoanCount
    LS->>Cat: pollNextWaitingReservation(isbn)
    alt waitlist non-empty
        Cat-->>LS: nextReservation
        LS->>BI: setStatus(RESERVED)
        LS->>NS: notifyBookAvailable(nextMember, isbn, barcode)
    else no waitlist
        LS->>BI: setStatus(AVAILABLE)
    end
    LS-->>M: FineReceipt
```

**Legend:** Returning a book atomically checks the ISBN waitlist before marking the `BookItem` `AVAILABLE`, preventing another walk-in user from grabbing a reserved copy.

---

## 6. Core Algorithms (Pseudocode / Java)

### Checkout with Member Quota & Item Lock
```java
public Loan checkoutBook(String memberId, String barcode) {
    Member member = memberRepo.findById(memberId);
    BookItem item = catalog.findItemByBarcode(barcode);

    // Lock ordering: always Member first, then BookItem to prevent deadlock
    synchronized (member) {
        if (member.getActiveLoanCount() >= MAX_BOOKS_ALLOWED) {
            throw new QuotaExceededException(memberId);
        }
        synchronized (item) {
            if (item.getStatus() == BookStatus.RESERVED) {
                Reservation head = reservationRepo.peekHead(item.getIsbn());
                if (head == null || !head.getMemberId().equals(memberId)) {
                    throw new BookReservedByAnotherMemberException(barcode);
                }
                head.markFulfilled();
            } else if (item.getStatus() != BookStatus.AVAILABLE) {
                throw new BookNotAvailableException(barcode, item.getStatus());
            }
            item.setStatus(BookStatus.LOANED);
            member.incrementLoanCount();
            return loanRepo.save(new Loan(barcode, memberId, LocalDate.now().plusDays(14)));
        }
    }
}
```

---

## 7. Extension Points

1. **Multi-Branch Inventory:** Add `branchId` to `BookItem` and allow inter-branch transfer states (`IN_TRANSIT`).
2. **Reservation Expiry:** Background scheduler (see [Task Scheduler](./10-task-scheduler-and-thread-pool.md)) expires `RESERVED` holds after 48 hours and promotes the next member in the queue.
3. **E-Book / Digital Lending:** Subclass or strategy for `DigitalLicense` with concurrent seat limits instead of physical `RackLocation`.

---

## 8. Concurrency & Thread-Safety Considerations

- **Consistent Lock Ordering:** Always acquire `Member` lock before `BookItem` lock (or in DB: `SELECT ... FOR UPDATE` ordered by entity type/ID) so concurrent checkouts/returns by two threads never deadlock.
- **Per-ISBN Waitlist Lock:** `ConcurrentHashMap<String, ConcurrentLinkedDeque<Reservation>>` isolates waitlist contention to a single popular ISBN.
- **100x Spike Mitigation:** Catalog search uses immutable snapshots or `ConcurrentHashMap` inverted indexes (`author -> Set<ISBN>`), completely lock-free with respect to checkout transactions.

---

## 9. Test Cases

| Category | Test Case | Expected Outcome |
| :--- | :--- | :--- |
| **Checkout** | Member with 0 loans checks out `AVAILABLE` copy | `Loan` created; `BookItem` is `LOANED`; `activeLoanCount == 1`. |
| **Quota** | Member with 5 active loans attempts 6th checkout | Throws `QuotaExceededException`; item stays `AVAILABLE`. |
| **Concurrency** | 10 threads simultaneously call `checkoutBook` on same `barcode` | Exactly 1 succeeds; 9 fail with `BookNotAvailableException`. |
| **Waitlist** | Copy returned while 2 members waiting | Item becomes `RESERVED` (not `AVAILABLE`); 1st member notified. |
| **Fine** | Book returned 5 days past `dueDate` at `$1.50/day` | `FineReceipt` total is `$7.50`. |

---

## 10. Interview Follow-Ups

<details>
<summary>1. Why separate `Book` and `BookItem` instead of a single `Book` class with a `quantity` integer?</summary>

A `quantity` integer cannot track which specific physical copy is damaged, which rack it sits on, or which barcode a member has overdue. Separating `Book` (bibliographic entity) from `BookItem` (physical instance) models real-world barcodes and per-copy state cleanly.
</details>

<details>
<summary>2. What if a reserved copy is never picked up by the notified member?</summary>

Store `reservedUntil` on the `Reservation` and schedule a delayed expiry job. When it fires, if the copy is still `RESERVED`, mark the reservation `EXPIRED` and promote the next waiting member (or set `AVAILABLE` if the queue is empty).
</details>

<details>
<summary>3. How do you prevent a member from reserving the same ISBN multiple times?</summary>

Enforce a uniqueness check (or DB unique partial index on `(member_id, isbn) WHERE status = 'WAITING'`) before appending to the waitlist.
</details>

<details>
<summary>4. How would you handle a 100x search spike during university course registration?</summary>

Serve `/search` from an inverted index (e.g., Elasticsearch or in-memory trie/map) with pagination (`limit`/`offset`), cache popular queries, and isolate read replicas from the transactional checkout database.
</details>

<details>
<summary>5. How do you handle a book lost by a member?</summary>

Transition `BookItem.status` to `LOST`, close the `Loan`, apply a replacement-cost penalty via `FinePolicy`, and if `Book` has zero remaining non-lost copies, notify/cancel open reservations.
</details>

---

**Navigation:** [Prev: Logger & Log Appender Framework](./11-logger-and-log-appender-framework.md) | [Module Index](./README.md) | [Next: Hotel Management & Room Booking](./13-hotel-management-and-room-booking.md)
