# Session Expiry UX

- Never wipe an unsaved 500-word form when a `401` fires!
- Preserve unsaved form state in memory/local draft, open an inline **re-authenticate modal** (or save draft before redirecting to `/login?returnTo=...`), and replay or resume cleanly once authenticated.
