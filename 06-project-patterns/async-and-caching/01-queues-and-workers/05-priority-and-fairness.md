# Priority and Fairness

- Separate queues (or weighted fair round-robin) for **interactive/urgent** jobs (password resets, OTPs) vs **bulk** jobs (100k nightly CSV exports) so one tenant's bulk export never starves password-reset emails.
