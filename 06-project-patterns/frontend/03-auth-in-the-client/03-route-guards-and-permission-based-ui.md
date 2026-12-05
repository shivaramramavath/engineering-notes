# Route Guards and Permission-Based UI

- Route guards redirect `UNAUTHENTICATED` users to `/login?returnTo=...` (validate `returnTo` is a relative path to block open redirects!).
- Permission checks (`can("invoices:delete")`) hide/disable buttons for clean UX only—**never** as a security boundary.
