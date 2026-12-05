# The Client Is Never Authoritative

- Any user can open DevTools, replay `curl`, modify localStorage, or bypass disabled `<button disabled>` elements.
- **UI guards, hidden buttons, and client-side prices/roles are UX only**—the backend MUST recompute totals, enforce ownership/RBAC (`tenant_id`, `user_id`), and validate state transitions on every request.
