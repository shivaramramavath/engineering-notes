# Autosave and Batched Saves

- **Debounced Save:** Wait 800–1500 ms after the user stops typing, then send `PATCH` with `version` / `If-Match` and show `"Saving..."` → `"Saved at 14:02"`.
- **Single-Flight Serial Queue:** Never allow two `PATCH` requests for the same document to be in flight concurrently (a slower earlier `PATCH` could fail `version` check or arrive out of order); coalesce edits into a `pendingDirty` buffer while one save is active.
