# In-Flight Request Sharing (Deduplication)

> **Intent:** When 4 components mount simultaneously and request `GET /me` or `GET /config`, fire **1 network request** and share the same pending response across all 4 subscribers.

```pseudo
STATE inFlight = MAP()

FUNCTION fetchDeduped(httpClient, key)
    IF inFlight.HAS(key) -> RETURN CALL AWAIT_SHARED(inFlight.GET(key))
    req = ASYNC CALL httpClient.get(key)
    inFlight.SET(key, req)
    TRY
        RETURN CALL AWAIT_SHARED(req)
    FINALLY
        inFlight.DELETE(key)
    END TRY
END FUNCTION
```
