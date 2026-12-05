# Retry on Serialisation Failure and Deadlock

> **Intent:** Safely retry transactions aborted by PostgreSQL `40001` (`serialization_failure`) or `40P01` (`deadlock_detected`) / MySQL `1213` using bounded exponential backoff + jitter.

```pseudo
FUNCTION runWithTxRetry(db, work)
    FOR attempt FROM 1 TO 3
        TRY
            RETURN CALL db.inTransaction(work)
        CATCH err
            IF err.sqlState IN ["40001", "40P01"] AND attempt < 3
                SLEEP(RANDOM(5ms, 20ms * 2^attempt))
                CONTINUE
            END IF
            THROW err
        END TRY
    END FOR
END FUNCTION
```
- **Rule:** Never place non-idempotent external side effects (sending email, charging Stripe) inside a retried transaction—use an **Outbox** row instead!
