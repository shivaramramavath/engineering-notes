# Single-Flight Token Refresh

> **Intent:** Coalesce concurrent `401` responses into **one** `/auth/refresh` request so rotating refresh tokens (server-side CAS) never trigger false-positive reuse revocations!

```pseudo
STATE inFlightRefresh = NULL

FUNCTION fetchWithAuth(httpClient, url, options)
    res = CALL httpClient.send(url, options)
    IF res.status != 401 -> RETURN res

    IF inFlightRefresh IS NULL
        inFlightRefresh = ASYNC CALL httpClient.post("/auth/refresh")
    END IF

    TRY
        refreshRes = CALL AWAIT_SHARED(inFlightRefresh)
    FINALLY
        inFlightRefresh = NULL
    END TRY

    IF refreshRes.status != 200
        CALL transitionToUnauthenticated()
        RETURN res
    END IF
    RETURN CALL httpClient.send(url, options)   // Retry original request once
END FUNCTION
```
- **Backend Pair:** [Atomic Refresh Rotation as CAS](../../auth/03-tokens/11-atomic-refresh-rotation-as-compare-and-swap.md).
