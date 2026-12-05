# Delivery Acknowledgement and Ordering

- Assign a monotonic per-channel sequence number (`seq`) on the server; client deduplicates by `serverId`/`clientMessageId` and orders by `seq`.
