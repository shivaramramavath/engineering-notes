# CRUD with Conflict Semantics (`409`, `412`, `428`)

- Use **`428 Precondition Required`** (RFC 6585) when a `PUT`/`PATCH` omits a required `If-Match` header.
- Use **`412 Precondition Failed`** (RFC 9110) when `If-Match` does not match the current `ETag`.
- Use **`409 Conflict`** when a body `version` or domain state transition (`status = 'PENDING'`) fails.
