# Drag Reorder with Fractional Indexing

> **Intent:** Reorder an item in a 500-item list in **1 row update** (`O(1)`) instead of renumbering 500 rows (`position = 1..500`).

- Assign lexicographical/numeric fractional positions (`"a0"`, `"a1"`, `"a2"` or floats/BigInt gaps `1000, 2000, 3000`).
- Moving item X between `1000` and `2000` sets X's position to `(1000 + 2000) / 2 = 1500` — **1 `UPDATE` on 1 row**!
- When precision gap shrinks below threshold (`< 2`), trigger a background rebalance of that list.
