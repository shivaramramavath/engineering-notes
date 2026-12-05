# Create-If-Not-Exists in One Statement

> **Intent:** Enforce uniqueness and create a record in **1 database round trip** using `INSERT ... ON CONFLICT DO NOTHING RETURNING`, eliminating check-then-insert race conditions.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner → Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Check-Then-Act Race Explained](../00-foundations/01-check-then-act-race-explained.md), [Constraints as Source of Truth](../00-foundations/02-constraints-as-the-source-of-truth.md) |
| **Datastores** | PostgreSQL, MySQL, SQLite, MongoDB, DynamoDB, Redis |
| **Estimated Time** | 25 min |
| **Status** | Complete |

---

## 1. Problem & 2. Naive Approach
Checking `SELECT ... WHERE email = :e` before `INSERT` fails under concurrent requests: both see 0 rows and both insert (creating duplicates or crashing with `500` on unique violation).

```pseudo
FUNCTION naiveCreate(repo, email, id)
    IF CALL repo.existsByEmail(email) -> RETURN conflict()   // Round trip 1
    RETURN CALL repo.insert(id, email)                        // Round trip 2 (RACE!)
END FUNCTION
```

## 3. Forces & 4. The Pattern
Push uniqueness into a `UNIQUE` index and execute a single conditional insert:
```sql
INSERT INTO users (id, email)
VALUES (:id, :email)
ON CONFLICT (LOWER(email)) DO NOTHING
RETURNING id, email, created_at;
```
- **1 row returned** → created!
- **0 rows returned** → already existed!

## 5. Pseudocode & 6. Sequence
```pseudo
INTERFACE UserRepository
    FUNCTION insertIfAbsent(id, normalizedEmail) -> User OR NULL
END INTERFACE

FUNCTION registerEmail(repo, idGen, email)
    created = CALL repo.insertIfAbsent(CALL idGen.nextId(), LOWERCASE(TRIM(email)))
    IF created IS NULL -> RETURN status(409, "Already exists")
    RETURN status(201, created)
END FUNCTION
```

```mermaid
sequenceDiagram
    participant R1 as Req A
    participant R2 as Req B
    participant DB as SQL DB (UNIQUE email)
    R1->>DB: INSERT ... ON CONFLICT DO NOTHING RETURNING
    R2->>DB: INSERT ... ON CONFLICT DO NOTHING RETURNING
    DB-->>R1: 1 row (created)
    DB-->>R2: 0 rows (conflict)
```

## 7. Data Model & 8. Trace Table
```sql
CREATE TABLE users (id TEXT PRIMARY KEY, email TEXT NOT NULL);
CREATE UNIQUE INDEX uq_users_email ON users (LOWER(email));
```
| Step | Req A | Req B | Table | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT ... ON CONFLICT DO NOTHING` | — | `[A]` | Returns `A` (1 row) |
| 2 | — | `INSERT ... ON CONFLICT DO NOTHING` | `[A]` | Returns **0 rows** |

## 9. Round Trips, Locks & Observed Verification
- **Naive:** 2 round trips. **Fixed:** **1 round trip**.
- **Observed SQLite 3.50.4:** Two concurrent `sqlite3` connections running naive `SELECT` → `INSERT` produced `row_count_in_table = 2`. Running `INSERT INTO users_fixed (email) VALUES ('alice@example.com') ON CONFLICT(email) DO NOTHING RETURNING id, email` returned `(1, 'alice@example.com')` for connection 1 and `None` (0 rows) for connection 2.

## 10. Failure Modes & 11. Security
- Normalize (`LOWER(TRIM(email))`) before insert AND index on `LOWER(email)` so `"Alice@x.com"` and `"alice@x.com"` collide cleanly.
- On public signup, return uniform `202` rather than `409` to prevent user enumeration.

## 12. Datastore Variants
| Datastore | Pattern | Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | `INSERT ... ON CONFLICT DO NOTHING RETURNING *` | Returns 0 rows on conflict |
| **MySQL** | `INSERT IGNORE INTO ...` | `ROW_COUNT() = 1` vs `0`; burns `AUTO_INCREMENT` on conflict |
| **SQLite** | `INSERT ... ON CONFLICT DO NOTHING RETURNING *` | `ON CONFLICT` 3.24+, `RETURNING` 3.35+ |
| **MongoDB** | `insertOne` / `updateOne(..., { $setOnInsert }, { upsert: true })` | Catch `E11000` on unique index |
| **DynamoDB** | `PutItem` with `attribute_not_exists(PK)` | Throws `ConditionalCheckFailedException` |
| **Redis** | `SET key val NX` | Ephemeral unless persisted |

## 13. Test Checklist & 14. When NOT to Use
- Test: 2 concurrent requests with identical normalized email → exactly 1 row in DB.
- When you *must* return the existing row on conflict without a second query, use [Get-or-Create Returning the Row](./01-get-or-create-returning-the-row.md).

## 15. Summary
- One `UNIQUE` index + one `INSERT ... ON CONFLICT DO NOTHING RETURNING` = zero race conditions in 1 round trip.
