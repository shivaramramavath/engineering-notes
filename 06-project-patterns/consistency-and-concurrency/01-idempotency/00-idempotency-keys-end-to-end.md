# Idempotency Keys End-to-End

> **Intent:** Make non-idempotent `POST`/`PATCH` endpoints safe to retry across network drops and double-clicks using the `Idempotency-Key` header (`draft-ietf-httpapi-idempotency-key-header`).

## Pseudocode & State Machine
```pseudo
INTERFACE IdempotencyStore
    FUNCTION tryAcquire(key, reqHash, expiresAt) -> "ACQUIRED" | "IN_PROGRESS" | "MISMATCH" | CompletedRecord
    FUNCTION complete(key, statusCode, body)
    FUNCTION releaseOnTransientError(key)
END INTERFACE

FUNCTION handleIdempotentPost(store, hasher, clock, idempotencyKey, payload, work)
    reqHash = CALL hasher.sha256(CANONICAL_JSON(payload))
    state = CALL store.tryAcquire(idempotencyKey, reqHash, CALL clock.now() + HOURS(24))

    IF state == "IN_PROGRESS" -> RETURN status(409, "Request still in flight")
    IF state == "MISMATCH"    -> RETURN status(422, "Idempotency-Key reused with different payload")
    IF state IS CompletedRecord -> RETURN status(state.statusCode, state.body)

    TRY
        result = CALL work(payload)
        CALL store.complete(idempotencyKey, result.statusCode, result.body)
        RETURN result
    CATCH transientErr
        CALL store.releaseOnTransientError(idempotencyKey)
        THROW transientErr
    END TRY
END FUNCTION
```

## Trace Table
| Step | Request A (`k1`) | Request B (`k1` retry) | Store State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `INSERT k1 ('IN_PROGRESS')` | — | `k1: IN_PROGRESS` | A proceeds |
| 2 | — | `INSERT k1` conflicts | `k1: IN_PROGRESS` | B gets **`409 Conflict`** |
| 3 | Commits order + `k1 = COMPLETED (201)` | — | `k1: COMPLETED` | A gets `201` |
| 4 | — | Retries `k1` | `k1: COMPLETED` | B replays **`201`** (no duplicate order!) |
