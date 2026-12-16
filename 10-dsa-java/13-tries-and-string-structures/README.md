# Module 13: Tries & String Structures

> Master prefix trees, grid/stream Trie DP, bitwise XOR Tries, Suffix Arrays & Kasai LCP, KMP & Z-Algorithm, Manacher's palindrome radii, dual-modulus rolling hashing, and Aho-Corasick multi-pattern automata.

| Attribute | Value |
| :--- | :--- |
| **Module** | `13-tries-and-string-structures` |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [Module 07: Prefix Sums & Sorting](../07-prefix-sums-and-sorting/README.md), [Module 08: Binary Search](../08-binary-search/README.md), [Module 12: Trees](../12-trees/README.md) |
| **Notes** | 8 core notes (`00`–`07`) + 40 verified practice problems |
| **Java Version** | Java 17+ (verified on JDK 25.0.1 LTS) |
| **Status** | Complete |

---

## Learning Path

| # | Note | Core Concepts | Practice Problems |
| :---: | :--- | :--- | :--- |
| `00` | [Trie Implementation & Variations](./00-trie-implementation-and-variations.md) | Array vs `HashMap` Trie nodes, prefix counts, wildcard DFS, compressed radix ideas | P1–P5 (Easy -> Hard) |
| `01` | [Word Search & Prefix Problems](./01-word-search-and-prefix-problems.md) | Grid DFS + Trie pruning, reverse-suffix matching, DP segmentation, delimiter encoding | P1–P5 (Easy -> Hard) |
| `02` | [XOR Trie](./02-xor-trie.md) | Bitwise MSB-to-LSB Trie, max XOR pair, bounded XOR queries, offline sorting | P1–P5 (Easy -> Hard) |
| `03` | [Suffix Structures Overview](./03-suffix-structures-overview.md) | $O(N \log N)$ Suffix Array, Kasai $O(N)$ LCP, distinct substrings, Suffix Automaton concepts | P1–P5 (Easy -> Hard) |
| `04` | [KMP & Z-Algorithm](./04-kmp-and-z-algorithm.md) | Prefix function `pi[]`, Z-box `z[]`, periodicity `N - pi[N-1]`, prefix frequencies | P1–P5 (Easy -> Hard) |
| `05` | [Manacher & Palindromes](./05-manacher-and-palindromes.md) | Odd/even radii `d1`/`d2`, $O(1)$ palindrome queries, non-overlapping palindrome DP | P1–P5 (Easy -> Hard) |
| `06` | [String Hashing & Matching](./06-string-hashing-and-matching.md) | Dual-modulus `long` rolling hash, binary-search LCS/duplicate, chunked palindromes | P1–P5 (Easy -> Hard) |
| `07` | [Advanced String Problems](./07-advanced-string-problems.md) | Aho-Corasick DFA, reverse-BFS counting, `dictLink` DP, palindrome pairs, Booth's rotation | P1–P5 (Medium -> Hard) |

---

## Pattern Selection Cheat Sheet

| Signal in Problem | Pattern | Note |
| :--- | :--- | :---: |
| Prefix lookup, autocomplete, or wildcard dictionary search | Standard Trie / `HashMap` Trie | [`00`](./00-trie-implementation-and-variations.md) |
| Match many dictionary words on a 2D grid or character stream | Trie + Backtracking / Suffix Trie | [`01`](./01-word-search-and-prefix-problems.md) |
| Maximum XOR of two numbers or count pairs with `XOR < limit` | 31-bit Binary XOR Trie | [`02`](./02-xor-trie.md) |
| Count distinct substrings, longest repeated/common substring (deterministic) | Suffix Array + Kasai LCP | [`03`](./03-suffix-structures-overview.md) |
| Exact pattern match, string periodicity, or prefix-suffix borders | KMP `pi[]` / Z-Algorithm `z[]` | [`04`](./04-kmp-and-z-algorithm.md) |
| $O(N)$ longest palindrome, count all palindromes, $O(1)$ `isPal(l, r)` | Manacher `d1`/`d2` | [`05`](./05-manacher-and-palindromes.md) |
| $O(1)$ substring equality, longest duplicate/common substring via binary search | Dual-modulus rolling hash | [`06`](./06-string-hashing-and-matching.md) |
| Match $K$ patterns simultaneously, weighted word DP, or minimal cyclic shift | Aho-Corasick DFA / Booth's | [`07`](./07-advanced-string-problems.md) |

---

**Navigation:** [<- Previous Module](../12-trees/README.md) | [00: Trie Implementation ->](./00-trie-implementation-and-variations.md) | [Next Module ->](../14-graphs/README.md)
