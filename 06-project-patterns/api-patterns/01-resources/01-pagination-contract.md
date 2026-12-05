# Pagination Contract

- Standardize response shape: `{ items: [...], pageInfo: { nextCursor: String OR NULL, hasMore: Boolean } }`.
- Clamp `limit` server-side (`MIN(requestedLimit, 100)`) and encode `(sortValue, id)` inside an opaque base64url cursor.
