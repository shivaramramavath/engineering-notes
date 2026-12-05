# Transaction Scope Minimisation

> **Intent:** Keep SQL transactions as short as possible—prepare CPU work (Argon2id hashing, JSON parsing, external API pre-checks) **before** `BEGIN`, and never make network/HTTP calls while holding a transaction open.

```pseudo
// ✅ Prepare outside TX, then execute short atomic TX
hash = CALL hasher.hash(password)       // 200 ms CPU outside DB TX!
TRANSACTION
    CALL userRepo.insert(id, email, hash)
    CALL outboxRepo.insert(event)
COMMIT
```
