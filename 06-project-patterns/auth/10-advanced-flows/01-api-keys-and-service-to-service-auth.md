# API Keys & Service-to-Service Auth

> **Intent:** Issue, prefix, hash, scope, and rotate long-lived API keys without storing raw secrets or hitting the database on every request.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Backend |
| **Prerequisites** | [Token Hashing](../03-tokens/01-token-hashing.md), [Machine-to-Machine](../06-oauth/06-machine-to-machine.md) |
| **Datastores** | SQL, Redis (lookup cache + non-urgent `last_used_at`) |
| **Estimated Time** | 20 min |

---

## 1. Anatomy of a Production API Key
Format: `<prefix>_<keyId>_<secret>` (e.g. `live_k9f2a1_83b7c...`):
- **`prefix`**: Lets secret scanners detect leaked keys (`live_` vs `test_`).
- **`keyId`**: Public lookup ID (`INDEX`ed `PRIMARY KEY`) so verification does an $O(1)$ lookup by `keyId` and compares `SHA-256(secret)` in constant time.
- **Scopes & Expiry**: Bind every key to least-privilege scopes (`orders:read`) and optional `expires_at` / IP allow-list.
- **Non-urgent `last_used_at`**: Buffer in Redis (`HSET api_key_last_used <keyId> <ts>`) and flush periodically to SQL.

```pseudo
FUNCTION verifyApiKey(store, hasher, cache, presentedKey)
    parts = SPLIT(presentedKey, "_")
    IF LENGTH(parts) != 3 -> RETURN error(401, "Invalid API key")
    keyId = parts[1]
    secretHash = CALL hasher.sha256(parts[2])

    record = CALL cache.getOrLoad("apikey:" + keyId, 60s, () -> store.findActiveById(keyId))
    IF record IS NULL OR NOT CALL hasher.constantTimeEquals(record.secretHash, secretHash)
        RETURN error(401, "Invalid API key")
    END IF
    ASYNC CALL cache.recordLastUsed(keyId)
    RETURN ok(record)
END FUNCTION
```

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Passwordless Magic Links](./00-passwordless-magic-links.md) | [10 Advanced Flows](./README.md) | [Impersonation & Support Access](./02-impersonation-and-support-access.md) |
