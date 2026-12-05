# Anti-Pattern: Giant Transactions

- **Symptom:** Wrapping 100k bulk rows or Argon2id hashing + email sending inside one long `BEGIN ... COMMIT`.
- **Fix:** Prepare CPU work before `BEGIN`, batch in chunks of 500, defer side effects via Outbox.
