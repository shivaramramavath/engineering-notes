# Feature Flags in the UI

- Fetch evaluated flags once at bootstrap (`/config/flags`) into the client cache with safe `false` defaults if unreachable.
- Remember: hiding a UI button behind a flag is **not** authorization—the backend must enforce the same flag/permission!
