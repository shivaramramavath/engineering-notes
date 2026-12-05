# Multi-Tab Sync and Logout Everywhere

- Use a cross-tab channel (`BroadcastChannel` / `storage` event) so clicking **Logout** in Tab 1 immediately clears in-memory state and redirects Tab 2 and Tab 3 to `/login`.
- Also broadcast `"SESSION_REFRESHED"` / `"ORG_SWITCHED"` so other tabs drop stale query caches.
