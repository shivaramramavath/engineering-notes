# Consistency Risks in Caching

- Never use cache as the **source of truth** for permissions, balances, or stock.
- Accept bounded staleness (`TTL`) for read caches, or invalidate explicitly on commit + periodic TTL safety net.
