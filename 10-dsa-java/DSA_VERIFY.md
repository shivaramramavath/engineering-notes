# DSA with Java — Verification Log (`DSA_VERIFY.md`)

> Records compiled templates, unit tests, randomized brute-force stress tests (with seeds), and indicative max-constraint timings run in `E:\Learning\dsa-java-scratch\` on Oracle JDK `25.0.1+8-LTS-27`.

| Module / Batch | Verified Scope | Unit Tests | Stress Tests | Max-Input Timing (Indicative) |
| :--- | :--- | :---: | :---: | :--- |
| Phase 1 | `dsa.Toolbox` (`ListNode`, `TreeNode`, `Node`, `Pair`, `Interval`, `DSU`, `Trie`, graph builders) | Compiled `-Xlint:all` | — | — |
| Batch 1 (`00`, `01`, `03`) | `StressTestDemo`, `FastIOTest`, `Module01ToolboxVerify`, `ComplexityModuleTest` (6 problems + benchmarks) | All passed (`-Xlint:all`) | 2,000 cases/problem (`seed=42`) | `FastInput` 1M ints ~19ms; `int[]` vs `ArrayList` 1M ~1ms vs ~57ms |
| Batch 2 (`02-java-collections`) | `CollectionsPart1Test`, `Part2VerificationTest`, `CollectionsPart3SnippetsTest`, `CustomCollectionsTest` | All passed (`-Xlint:all`) | 2,000 cases/structure (`seed=42,99`) | `LinkedHashMapLRU` 100k ~13ms; `CircularIntDeque` 200k ~11ms |
