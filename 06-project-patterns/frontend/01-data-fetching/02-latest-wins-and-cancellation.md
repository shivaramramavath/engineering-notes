# Latest-Wins and Cancellation

> **Intent:** Prevent stale out-of-order responses ("race condition where typing `ab` then `abc` renders `ab`'s slower response last!") using request cancellation tokens or monotonic `requestId` checks.

```pseudo
STATE activeToken = NULL

FUNCTION loadTab(httpClient, tabId)
    IF activeToken IS NOT NULL -> CALL activeToken.cancel()
    token = NEW CancelToken()
    activeToken = token

    res = CALL httpClient.get("/items?tab=" + tabId, { cancelToken: token })
    IF token.isCancelled() -> RETURN   // Ignore stale response!
    CALL renderItems(res.data)
END FUNCTION
```
