# Graceful Shutdown and Visibility Timeouts

- On `SIGTERM`: stop claiming new jobs, wait up to `gracePeriod` (e.g., 25s) for in-flight jobs to finish and ACK, and let any unfinished jobs expire their `lease_until` / visibility timeout so another worker resumes them cleanly.
