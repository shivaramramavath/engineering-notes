# Form Dirty Tracking and Wizards

- **Dirty Tracking:** Compare current form values against `initialValues` so navigation (`beforeunload` / router guard) warns only when unsaved changes exist, and reset dirty state after successful save.
- **Multi-Step Wizards:** Persist draft step data in client/URL/server draft state so refreshing Step 3 doesn't lose Steps 1–2; re-validate all steps server-side on final submission.
