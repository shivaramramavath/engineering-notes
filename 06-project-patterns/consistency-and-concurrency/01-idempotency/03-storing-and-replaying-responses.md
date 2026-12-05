# Storing and Replaying Responses

- Store `(response_code, response_body, content_type)` in `idempotency_keys` **inside the same ACID transaction** as the business mutation so the saved response and state change commit atomically.
- Never store sensitive raw credentials/tokens inside `response_body` if the table has broad read access.
