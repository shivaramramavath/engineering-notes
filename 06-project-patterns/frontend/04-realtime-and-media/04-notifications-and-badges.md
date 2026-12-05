# Notifications and Badges

- Maintain `unreadCount` + paginated notification list; mark read optimistically and send `POST /notifications/mark-read` (`upToSeq`).
- Sync `unreadCount` across tabs via `BroadcastChannel`, and clear/re-sync on `visibilitychange` when returning from background.
