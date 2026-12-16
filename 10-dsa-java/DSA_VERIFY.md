# DSA with Java — Verification Log (`DSA_VERIFY.md`)

> Records compiled templates, unit tests, randomized brute-force stress tests (with seeds), and indicative max-constraint timings run in `E:\Learning\dsa-java-scratch\` on Oracle JDK `25.0.1+8-LTS-27`.

| Module / Batch | Verified Scope | Unit Tests | Stress Tests | Max-Input Timing (Indicative) |
| :--- | :--- | :---: | :---: | :--- |
| Phase 1 | `dsa.Toolbox` (`ListNode`, `TreeNode`, `Node`, `Pair`, `Interval`, `DSU`, `Trie`, graph builders) | Compiled `-Xlint:all` | — | — |
| Batch 1 (`00`, `01`, `03`) | `StressTestDemo`, `FastIOTest`, `Module01ToolboxVerify`, `ComplexityModuleTest` (6 problems + benchmarks) | All passed (`-Xlint:all`) | 2,000 cases/problem (`seed=42`) | `FastInput` 1M ints ~19ms; `int[]` vs `ArrayList` 1M ~1ms vs ~57ms |
| Batch 2 (`02-java-collections`) | `CollectionsPart1Test`, `Part2VerificationTest`, `CollectionsPart3SnippetsTest`, `CustomCollectionsTest` | All passed (`-Xlint:all`) | 2,000 cases/structure (`seed=42,99`) | `LinkedHashMapLRU` 100k ~13ms; `CircularIntDeque` 200k ~11ms |
| Batch 3 (`04`, `05`) | `Arrays00Test`–`04Test`, `Note05`–`08Verify`, `Hashing00Test`–`06Test` (81 problems) | All passed (`-Xlint:all`) | 2,000 cases/problem (`seed=42`) | `0.01–122.72 ms` across max constraints |
| Batch 4 (`06`, `07`, `08`) | `twopointers/Note00–07Test`, `Verify00–06`, `binarysearch/Note00–06Test` (110 problems) | All passed (`-Xlint:all`) | 2,000 cases/problem (`seed=42`) | `0.01–69.58 ms` (sorting/intervals up to `469 ms`) |
| Batch 5 (`09`, `10`, `11`) | Linked Lists (40), Stacks & Queues (40), Heaps & PQ (35) — 115 problems | All passed (`-Xlint:all`) | 2,000 cases/problem (`seed=42`) | `0.01–259.1 ms` across max constraints |
| Batch 6 (`12`, `13`) | Trees (60), Tries & String Structures (40) — 100 problems | All passed (`-Xlint:all`) | 2,000 cases/problem (`seed=42`) | Verified up to $N=100{,}000$ |
| Batch 7 (`14`, `15`) | Graphs (75), Recursion & Backtracking (35) — 110 problems | All passed (`-Xlint:all`) | 2,000 cases/problem (`seed=42`) | `1.48–60 ms` across max constraints |
| Batch 8 (`16-dynamic-programming`) | Dynamic Programming (19 notes, 95 problems) | All passed (`-Xlint:all`) | 2,000 cases/problem (`seed=42`) | `0.00–112.76 ms` across max constraints |
| Batch 9 (`17`, `18`) | Greedy & D&C (35), Bit Manipulation & Math (60) — 95 problems | All passed (`-Xlint:all`) | 2,000 cases/problem (`seed=42`) | `0.00–181.40 ms` across max constraints |
| Batch 10 (`19`, `20`) | Advanced Data Structures (50), Design Problems (60) — 110 problems | All passed (`-Xlint:all`) | 2,000 cases/problem (`seed=42`) | `0.5–122 ms` across max constraints |
| Batch 11 (`21`–`24` + Root) | Snippet verifier (`S01`–`S22`), Mock Sets (14 problems), Extras (`03`–`06`), `lint_dsa.js` | All passed (`-Xlint:all`, 0 lint errors) | 2,000 cases/problem (`seed=42`) | `0.5–311 ms` total mock suite |
