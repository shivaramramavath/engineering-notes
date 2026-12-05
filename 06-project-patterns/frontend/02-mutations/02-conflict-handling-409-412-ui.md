# Conflict Handling (`409` and `412` UI)

- **Backend Contract:** Client sends `version` in body (or `If-Match: "<etag>"` header). Backend returns `409 Conflict` / `412 Precondition Failed` with the latest server record if stale.
- **UI Pattern:** Never silently overwrite! Present a clear conflict banner/diff: *"This item was updated by someone else while you were editing"* with **"Reload Latest"** and **"Overwrite Anyway"** (re-sending with the new `version`) actions.
