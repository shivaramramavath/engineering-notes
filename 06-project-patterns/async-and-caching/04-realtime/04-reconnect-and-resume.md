# Reconnect and Resume

- On reconnect, client sends `lastSeenSeq` (or SSE `Last-Event-ID`); server replays missed events from a bounded Redis Stream/DB query, or instructs client to do a fresh REST snapshot sync if too far behind.
