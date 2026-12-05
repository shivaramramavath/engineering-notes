# Frontend Patterns Q&A

<details><summary>1. Why does rotating refresh tokens on the backend require single-flight refresh on the frontend?</summary>
If 3 concurrent API calls get `401` and all send the same `R1` to `/refresh`, the first rotates `R1 -> R2` and the second triggers server-side reuse detection and revokes the user's session. Single-flight coalesces them into 1 `/refresh` call.
</details>

<details><summary>2. How do you prevent race conditions in search-as-you-type?</summary>
Debounce input (300 ms), cancel previous in-flight requests via a cancellation token, and ignore stale responses.
</details>
