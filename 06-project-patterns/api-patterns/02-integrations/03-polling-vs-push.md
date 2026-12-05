# Polling vs Push

- **Webhooks (Push):** Real-time updates, zero idle polling traffic—always pair with periodic **reconciliation polling** in case webhooks are missed or firewalls block delivery.
- **Polling:** Simpler behind NAT/firewalls; use `If-Modified-Since` / `ETag` / cursor `since` + backoff when idle.
