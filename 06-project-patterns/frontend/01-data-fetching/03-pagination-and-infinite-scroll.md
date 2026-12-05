# Pagination and Infinite Scroll

- **Backend Contract:** Keyset cursor `{ items: [...], nextCursor: "..." | NULL, hasMore: Boolean }` ([Keyset Pagination](../../data-access/04-read/03-keyset-pagination.md)).
- **UI Rules:** Deduplicate items by `id` when appending pages, disable the "Load More" trigger while `isFetchingNextPage` is true, and store active filters/cursor in **URL state** when shareability/back-button matters.
