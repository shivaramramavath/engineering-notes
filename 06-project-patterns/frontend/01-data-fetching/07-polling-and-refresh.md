# Polling and Refresh

- **Adaptive Polling:** Poll `GET /jobs/:id` every `2s → 4s → 8s` (backoff) while `status IN ["PENDING", "RUNNING"]`, and **stop immediately** on terminal state (`COMPLETED` / `FAILED`) or `404`.
- **Tab Visibility:** Pause polling when `document.hidden == true` (`visibilitychange`), and refresh once when the user returns to the tab.
- **Honor `Retry-After`:** Respect backend rate-limit / `202 Accepted` polling hints.
