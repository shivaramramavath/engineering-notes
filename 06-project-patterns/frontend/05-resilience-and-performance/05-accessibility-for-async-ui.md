# Accessibility for Async UI

- Announce async status changes ("Saving...", "Saved", validation errors) via `aria-live="polite"` / `role="alert"`.
- Disable or mark `aria-busy="true"` during submission without stealing keyboard focus unexpectedly, and move focus to the error summary or first invalid field on failed submit.
