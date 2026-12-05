# Optimistic Update and Rollback

> **Intent:** Update the UI immediately on user action (like toggling a Like or checking a Todo) while keeping a snapshot to roll back cleanly if the server rejects it.

```pseudo
FUNCTION toggleTodoOptimistic(cache, httpClient, todoId)
    snapshot = CALL cache.get("todos")
    CALL cache.update("todos", t -> IF t.id == todoId THEN { ...t, done: NOT t.done } ELSE t)

    res = CALL httpClient.patch("/todos/" + todoId, { version: snapshot.find(todoId).version })
    IF res.status >= 400
        CALL cache.set("todos", snapshot)      // Rollback!
        CALL notifyError("Could not save change")
    ELSE
        CALL cache.replaceItem("todos", res.data) // Sync authoritative server version
    END IF
END FUNCTION
```
- **When NOT to use:** Financial transfers, seat bookings, or irreversible deletes (show explicit `SUBMITTING` spinner instead).
