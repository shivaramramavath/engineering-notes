# Module 05: Hashing & Hash-Based Patterns

> Turn $O(n^2)$ search, grouping, and prefix matching into $O(n)$ average time using frequency arrays, complement maps, canonical keys, prefix-sum hashing, rolling hashes, and custom $O(1)$ structures.

| Attribute | Value |
| :--- | :--- |
| **Module** | `05-hashing` |
| **Level** | Beginner to Advanced |
| **Prerequisites** | [Module 02: Java Collections](../02-java-collections/README.md), [Module 03: Complexity & Analysis](../03-complexity-and-analysis/README.md), [Module 04: Arrays & Strings](../04-arrays-and-strings/README.md) |
| **Notes** | 7 core notes (`00`–`06`) + 35 verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [Frequency Maps & Counting](./00-frequency-maps-and-counting.md) | Fixed-alphabet `int[]` vs `HashMap`, `merge`, `getOrDefault`, bucket sort on frequency | P1–P5 (Easy -> Hard) |
| `01` | [Two Sum Family & Complement Hashing](./01-two-sum-family.md) | One-pass complement lookup, pair/triplet counting, $k$-sum reduction (4Sum II) | P1–P5 (Easy -> Hard) |
| `02` | [Anagrams, Canonical Keys & Grouping](./02-anagrams-and-grouping.md) | 26-bucket difference, bijection arrays, count-signature keys, shift-invariant keys | P1–P5 (Easy -> Hard) |
| `03` | [Subarray Sum with HashMap](./03-subarray-sum-with-hashmap.md) | Prefix sum + `HashMap`, seeding `(0, -1)` vs `(0, 1)`, normalized negative modulo, 2D compression | P1–P5 (Easy -> Hard) |
| `04` | [Hashing with Sets & Deduplication](./04-hashing-with-sets-and-deduplication.md) | Sliding `HashSet`, set intersection, sequence root detection, bitmask sets, cyclic placement | P1–P5 (Easy -> Hard) |
| `05` | [Rolling Hash & Rabin-Karp](./05-rolling-hash-and-rabin-karp.md) | Polynomial rolling hash, 2-bit DNA packing, double-modulus hashing, binary search + hash | P1–P5 (Easy -> Hard) |
| `06` | [Designing Hash-Based Structures](./06-designing-hash-based-structures.md) | Separate chaining, swap-with-last `RandomizedSet`, `LRUCache`, `TimeMap`, `LFUCache` | P1–P5 (Easy -> Hard) |

---

## Hashing Pattern Selector

| Problem Signal | Go-To Pattern | Note |
| :--- | :--- | :---: |
| "Count occurrences / most frequent / unique frequencies" | `int[26]` or `HashMap<T, Integer>` + bucket sort | [`00`](./00-frequency-maps-and-counting.md) |
| "Find pair/triplet/tuple summing to target" | Complement `HashMap` (`target - x`) | [`01`](./01-two-sum-family.md) |
| "Group equivalent strings (anagrams, shifts, patterns)" | Canonical signature key in `HashMap<String, List<String>>` | [`02`](./02-anagrams-and-grouping.md) |
| "Contiguous subarray sum = $k$ or divisible by $k$ (with negatives)" | Running prefix sum + `HashMap` of counts/first index | [`03`](./03-subarray-sum-with-hashmap.md) |
| "Duplicates, consecutive sequences, $O(1)$ membership" | `HashSet` + root check (`!set.contains(x - 1)`) | [`04`](./04-hashing-with-sets-and-deduplication.md) |
| "Substring search, repeated substrings, longest duplicate" | Polynomial rolling hash (double-mod) | [`05`](./05-rolling-hash-and-rabin-karp.md) |
| "$O(1)$ insert/delete/getRandom or LRU/LFU eviction" | `HashMap` + `ArrayList` / doubly linked list | [`06`](./06-designing-hash-based-structures.md) |

---

**Navigation:** [<- Previous Module](../04-arrays-and-strings/README.md) | [00: Frequency Maps & Counting ->](./00-frequency-maps-and-counting.md) | [Next Module ->](../06-two-pointers-and-sliding-window/README.md)
